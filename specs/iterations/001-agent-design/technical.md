# 迭代 001：编排 Agent 技术增量

| 项目 | 内容 |
| --- | --- |
| 迭代 | `001-agent-design` |
| 规格性质 | 相对基线的技术增量。不改写 `specs/baseline/` |
| 需求 | `specs/iterations/001-agent-design/requirements.md` |
| 基线 | `specs/baseline/architecture.md`、`specs/baseline/technical.md`、`specs/baseline/requirements.md` |
| 冲突处理 | 与基线冲突时，以已确认基线为准 |
| 产品范围 | 不增加模块、表、能力槽或页面 |

运行形态仍是基线规定的 Java Spring Boot 单体、进程内契约调用、MySQL、本机文件目录、乐观锁，且不使用 Redis。模块名单、HTTP 路径、表归属和超时取值沿用基线。

---

## 1. 编排器职责

`vcvideo-agent-orchestrator` 是单一编排 Agent。它执行状态机规则，按基线主路径发出领域命令，并在三道确认门、人工复核、审核拦截、脚本退回、分镜退回、镜头返工处停下。

内部职责仍在这一个模块内，不新增 Agent：

| 内部职责 | 作用 |
| --- | --- |
| 命令入口 | 接收 boot 转来的写命令和恢复扫描。先按幂等键识别重复命令 |
| 授权核对 | 调用 `IdentityApi`，按会话、租户、角色、任务成员的顺序核对 |
| 状态机 | 根据当前状态和本次事件，算出下一状态，或拒绝本次动作 |
| 步骤驱动 | 决定本步调用哪一个领域接口，并带上上游产物 ID、对象版本和偏好快照 ID |
| 等待闸门 | 在确认等待、人工复核、拦截、退回修改、镜头返工处停止自动推进 |
| 恢复 | 处理非终态任务。已有外部作业号只查询。心跳超时按中断处理 |

编排器负责：

- 决定任务主状态的每一次合法转移，并向 `ProductionApi` 请求持久化。
- 决定当前步骤键，以及步骤在开始、等待、成功、失败、跳过、取消时的状态。
- 在确认门前检查对象版本、审核是否允许继续、强制人工复核是否已结案、操作角色是否允许该门。
- 把审核四态分流到下一步、`WAITING_HUMAN_REVIEW` 或 `REVIEW_BLOCKED`。
- 把单镜头失败和可定位的质检失败分流到 `SHOT_REPAIR`。
- 提交时要求治理模块冻结偏好快照，并把快照 ID 放进后续生成命令。
- 不满发生后启动 `preference_collect`。任务主状态仍由确认门和生成结果决定。

编排器不拥有领域表，不签发登录会话，不保存脚本或媒体正文，不写审核记录和偏好记忆，不直接调用 `StoragePort` 或 `ModelPort`。

解析与行业打标由编排器发起，由 `vcvideo-production` 调用 LLM 并落库。基线架构中的“编排器调用 LLM”按这个进程内顺序实现：编排器只通过 `ProductionApi` 发起该步骤。

一次跨模块推进仍按基线顺序：

1. `vcvideo-production` 用 `row_version` 校验并写入本次转移意图。
2. 目标领域完成本地事务。
3. 生产模块更新步骤和日志。
4. 确认任务主状态。

跨模块不共享数据库事务。第 2 步成功而第 4 步失败时，恢复按已保存产物和幂等键继续，不重提已成功的外部调用。乐观锁冲突时重新读取后再试，最多 3 次。

---

## 2. 校验交接

编排器只接收结构化校验结果，不读取生成正文或媒体内容来做通过或退回判断。

| 校验 | 执行模块 | 调用 | 返回给编排器 | 编排器随后动作 |
| --- | --- | --- | --- | --- |
| 文本、图片、音频、成片内容审核 | `vcvideo-governance` | 治理模块调用 `ModelPort` 的内容审核能力 | 四态结果和风险位置 | 通过或警告但可继续且复核门满足，则进入下一步或确认等待。拦截则 `REVIEW_BLOCKED`。需人工复核则 `WAITING_HUMAN_REVIEW` |
| 人工复核结案 | 审核人员提交，治理模块保存记录 | 编排器核对结案人角色和当前等待节点 | 结案四态 | 通过或警告但可继续则回到触发节点之后。拦截则 `REVIEW_BLOCKED` |
| 技术质检 | `vcvideo-media` | 媒体模块读取成片并按基线阈值检查 | 通过或失败，以及能否定位到镜头 | 通过则进入成片内容审核。可定位则 `SHOT_REPAIR`。不能定位且重试次数用尽则 `FAILED` |
| 三道确认门 | 有权限角色提交，生产模块保存确认记录 | 编排器核对版本、审核结果、复核结案和角色 | 确认或退回 | 确认通过后才发出下一阶段命令。退回进入对应修改态或镜头返工 |
| 上传类型和大小 | `vcvideo-media` | 媒体模块检查文件 | 通过或失败 | 失败则该镜头静帧不能绑定 |
| 提交字段和接入配置 | 编排器 | 读取任务字段和治理模块中的配置是否齐全 | 齐全或缺失 | 缺失则保持 `DRAFT` |
| 授权 | `vcvideo-identity` | `IdentityApi` | 允许或拒绝 | 拒绝则本次命令不进入状态机 |
| 版本和乐观锁 | 写入方领域模块 | 各模块本地事务 | 成功或冲突 | 版本不一致则拒绝。冲突最多重试 3 次 |

内容审核和技术质检分开。技术质检失败不写成审核拦截。编排器在对应校验返回之前，不启动下一段生成。

---

## 3. 命令与返回

编排器接受两类输入：boot 转来的写命令，以及恢复扫描给出的非终态任务。写命令带有效会话和 `Idempotency-Key`。租户取自会话。

跨模块命令至少携带 `tenantId`、`taskId`、`idempotencyKey`、操作账号、对象版本号。生成类步骤还携带 `preferenceSnapshotId`。镜头步骤携带 `shotId`。

领域模块返回 `SUCCEEDED`、`FAILED`、`ACCEPTED` 或冲突。`ACCEPTED` 必须带 `externalJobId`。编排器要求媒体模块保存该作业号，再按 3 秒间隔查询，最长 10 分钟。

编排器对调用方返回是否接受、当前任务状态、当前步骤键和拒绝原因。返回内容不含密钥、成本金额、他人偏好正文和本机绝对路径。

---

## 4. 模块交互

页面只调用 `vcvideo-boot`。boot 把写命令交给编排器。编排器只调用 `vcvideo-contract` 中的 `IdentityApi`、`ProductionApi`、`MediaApi`、`GovernanceApi`。领域模块需要模型或本机文件时，调用 `vcvideo-integration`。领域模块之间不直接互调。

等待确认期间，页面每 2 秒经 boot 查询进度、步骤和日志。这些查询读取生产模块已保存的记录，不推动状态机。

下面四张时序图描述一条任务从提交到导出的调用和返回。图中的 `orchestrator` 即 `vcvideo-agent-orchestrator`。提交之后的自动推进，都重复“生产模块乐观锁占用、目标领域本地事务、更新步骤和日志、确认主状态”。

### 4.1 提交到脚本确认

```mermaid
sequenceDiagram
    autonumber
    participant Web as vcvideo-web
    participant Boot as vcvideo-boot
    participant Orch as orchestrator
    participant Id as identity
    participant Prod as production
    participant Gov as governance
    participant Integ as integration

    Web->>Boot: POST 创建或提交任务
    Boot->>Orch: 写命令
    Orch->>Id: IdentityApi 校验会话、租户、角色、任务成员
    Id-->>Orch: 账号与授权结果
    Orch->>Prod: 读取任务并核对必填项
    Prod-->>Orch: 任务草稿
    Orch->>Gov: 读取接入配置并冻结偏好快照
    Gov-->>Orch: 快照 ID
    Orch->>Prod: 写入转移意图 INPUT_REVIEWING
    Prod-->>Orch: 占用成功
    Orch->>Gov: 审核输入文本
    Gov->>Integ: ModelPort 文本审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 审核结果
    Orch->>Prod: 更新步骤和日志，确认主状态 PARSING
    Prod-->>Orch: 状态已确认
    Orch->>Prod: 解析并写行业标签
    Prod->>Integ: ModelPort LLM 解析
    Integ-->>Prod: 解析字段和行业标签
    Prod-->>Orch: 解析完成
    Orch->>Prod: 更新步骤，确认 SCRIPT_GENERATING
    Prod-->>Orch: 状态已确认
    Orch->>Prod: 生成脚本，带快照 ID
    Prod->>Integ: ModelPort LLM 流式生成
    Integ-->>Prod: 脚本文本
    Prod-->>Orch: 脚本版本号
    Orch->>Prod: 更新步骤，确认 SCRIPT_REVIEWING
    Prod-->>Orch: 状态已确认
    Orch->>Gov: 审核当前脚本版本
    Gov->>Integ: ModelPort 文本审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 通过或警告但可继续
    Orch->>Prod: 确认 WAITING_SCRIPT_CONFIRM，步骤 WAITING_HUMAN
    Prod-->>Orch: 已停在脚本确认
    Orch-->>Boot: 当前状态和步骤
    Boot-->>Web: 任务状态
```

### 4.2 脚本确认到分镜和素材确认

```mermaid
sequenceDiagram
    autonumber
    participant Web as vcvideo-web
    participant Boot as vcvideo-boot
    participant Orch as orchestrator
    participant Id as identity
    participant Prod as production
    participant Media as media
    participant Gov as governance
    participant Integ as integration

    Web->>Boot: POST 确认当前脚本版本
    Boot->>Orch: 确认命令
    Orch->>Id: IdentityApi 核对确认角色
    Id-->>Orch: 允许
    Orch->>Prod: 核对脚本版本和审核是否允许继续
    Prod-->>Orch: 版本一致
    Orch->>Prod: 写入确认记录，确认 STORYBOARD_GENERATING
    Prod-->>Orch: 状态已确认
    Orch->>Prod: 按已确认脚本生成分镜
    Prod->>Integ: ModelPort LLM 分镜
    Integ-->>Prod: 镜头列表
    Prod-->>Orch: 分镜版本号和镜头 ID
    Orch->>Prod: 更新步骤，确认 ASSET_PREPARING
    Prod-->>Orch: 状态已确认
    Orch->>Media: 按镜头生成静帧，带快照 ID
    Media->>Integ: ModelPort 文生图，并写入本机文件
    Integ-->>Media: 外部作业号，随后返回图片路径
    Media-->>Orch: 静帧 ID
    Orch->>Gov: 图片内容审核
    Gov->>Integ: ModelPort 图片审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 图片审核结果
    Orch->>Prod: 每个镜头已绑定静帧后，确认 STORYBOARD_REVIEWING
    Prod-->>Orch: 状态已确认
    Orch->>Gov: 审核分镜文案和静帧
    Gov->>Integ: ModelPort 文本和图片审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 通过或警告但可继续
    Orch->>Prod: 确认 WAITING_STORYBOARD_CONFIRM
    Prod-->>Orch: 已停在分镜和素材确认
    Orch-->>Boot: 当前状态
    Boot-->>Web: 任务状态
```

### 4.3 分镜确认到合成

```mermaid
sequenceDiagram
    autonumber
    participant Web as vcvideo-web
    participant Boot as vcvideo-boot
    participant Orch as orchestrator
    participant Id as identity
    participant Prod as production
    participant Media as media
    participant Gov as governance
    participant Integ as integration

    Web->>Boot: POST 确认当前分镜版本和静帧
    Boot->>Orch: 确认命令
    Orch->>Id: IdentityApi 核对确认角色
    Id-->>Orch: 允许
    Orch->>Prod: 写入确认记录，确认 AUDIO_GENERATING
    Prod-->>Orch: 状态已确认
    Orch->>Media: 按镜头配音，带快照 ID
    Media->>Integ: ModelPort TTS，并写入音频文件
    Integ-->>Media: 音频、时长、时间戳
    Media-->>Orch: 音频 ID
    Orch->>Prod: 全部镜头音频成功后确认 TIMELINE_ALIGNING
    Prod-->>Orch: 状态已确认
    Orch->>Media: 按配音时长写时间轴和字幕
    Media->>Integ: 无时间戳时 ModelPort ASR；读写本机文件
    Integ-->>Media: 对齐结果或文件读写结果
    Media-->>Orch: 时间轴版本号
    Orch->>Prod: 确认 AUDIO_REVIEWING
    Prod-->>Orch: 状态已确认
    Orch->>Gov: 审核配音和字幕
    Gov->>Integ: ModelPort 音频审核和文本审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 通过或警告但可继续
    Orch->>Prod: 确认 RENDERING
    Prod-->>Orch: 状态已确认
    Orch->>Media: 合成成片
    Media->>Integ: StoragePort 读取静帧和音频，写入成片
    Integ-->>Media: 成片相对路径
    Media-->>Orch: 成片版本号
    Orch->>Prod: 确认 QUALITY_CHECKING
    Prod-->>Orch: 状态已确认
    Orch-->>Boot: 当前状态
    Boot-->>Web: 任务状态
```

### 4.4 质检到导出

```mermaid
sequenceDiagram
    autonumber
    participant Web as vcvideo-web
    participant Boot as vcvideo-boot
    participant Orch as orchestrator
    participant Id as identity
    participant Prod as production
    participant Media as media
    participant Gov as governance
    participant Integ as integration

    Orch->>Media: 对当前成片做技术质检
    Media->>Integ: StoragePort 读取成片
    Integ-->>Media: 成片文件
    Media-->>Orch: 质检通过或失败
    Orch->>Prod: 质检通过后确认 FINAL_REVIEWING
    Prod-->>Orch: 状态已确认
    Orch->>Gov: 审核成片视频
    Gov->>Integ: ModelPort 视频审核
    Integ-->>Gov: 审核四态
    Gov-->>Orch: 通过或警告但可继续
    Orch->>Prod: 确认 WAITING_FINAL_CONFIRM
    Prod-->>Orch: 已停在成片确认
    Web->>Boot: POST 确认当前成片版本
    Boot->>Orch: 确认命令
    Orch->>Id: IdentityApi 核对确认角色
    Id-->>Orch: 允许
    Orch->>Prod: 写入成片确认记录
    Prod-->>Orch: 确认已保存
    Web->>Boot: POST 导出
    Boot->>Orch: 导出命令
    Orch->>Id: IdentityApi 核对导出权限
    Id-->>Orch: 允许
    Orch->>Prod: 确认 EXPORTING
    Prod-->>Orch: 状态已确认
    Orch->>Media: 导出 MP4、字幕、时间轴 JSON
    Media->>Integ: StoragePort 写出导出文件
    Integ-->>Media: 相对路径
    Media-->>Orch: 导出记录
    Orch->>Prod: 确认 COMPLETED
    Prod-->>Orch: 终态已确认
    Orch-->>Boot: 导出结果
    Boot-->>Web: 可下载的文件入口
```

审核拦截、人工复核、退回和镜头返工使用同一套调用关系：治理模块或媒体模块返回结果，编排器更新状态并停下，等待人或重试命令。

---

## 5. 与基线的关系

| 基线已有 | 本迭代补上的技术说明 |
| --- | --- |
| 一个编排器，拥有状态机 | 内部职责、命令输入、结构化返回 |
| 内容审核、技术质检、三道确认门 | 校验由谁执行，结果如何交回编排器 |
| 模块依赖方向和进程内契约 | 一条任务的调用和返回时序 |
| 进度、偏好、恢复、乐观锁 | 不改基线取值和表结构 |

实现仍以 `specs/baseline/` 的模块、接口、表和状态名为准。本文件只规定编排器如何使用它们。
