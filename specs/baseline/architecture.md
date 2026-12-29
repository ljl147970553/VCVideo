# VCVideo 总体技术架构

| 项目 | 内容 |
| --- | --- |
| 项目名称 | VCVideo |
| 文档性质 | 总体技术架构。先于最终需求规格和技术规格。不写应用代码，不改仓库 |
| 依据 | `/cursor/stores/bc-90c22500-875e-4748-81fd-c48c9b4ec1a4/docs/requirements-v0.2.md`、`/cursor/stores/bc-90c22500-875e-4748-81fd-c48c9b4ec1a4/docs/phase-1-plan.md`、`/cursor/stores/bc-90c22500-875e-4748-81fd-c48c9b4ec1a4/docs/phase-1-technical-design.md`，以及本次用户决策 |
| 运行形态 | Java Spring Boot 单体；Maven 多模块；一个可启动应用；一个 Git 工程目录 |
| 存储 | 业务数据 MySQL；媒体与导出文件使用本机文件目录；不使用 Redis |
| 登录 | 微信登录 |
| 租户 | 启用多租户 |
| 产品边界 | 一期只做知识口播；静帧加动效；三道确认门；只导出；含偏好记忆、全程进度和生成日志 |
| 不在本文选定 | 模型厂商、云厂商、对象存储产品、预算金额 |

---

## 1. 系统上下文与运行形态

### 1.1 上下文

```
浏览器
  │  HTTPS
  ▼
vcvideo-boot（唯一 Spring Boot 进程，同时提供前端静态资源）
  ├── MySQL                 业务表、会话、作业、审计、配置、成本、日志
  ├── 本机文件目录           静帧、音频、字幕文件、成片、时间轴 JSON
  ├── 微信登录               换取本系统会话
  └── 外部能力接入           LLM / 文生图 / TTS / ASR / 内容审核
                             接入点来自配置；业务文本允许发给外部模型
```

外部消费者不登录本系统。发布不在本系统内发生。系统输出是导出文件。

### 1.2 单体内部形状

进程内保持一个编排 Agent，加合并后的领域模块。编排 Agent 是唯一有权推进任务主状态的模块。领域模块执行本领域作业并返回结果，不决定下一道确认门，不把偏好草稿写成长期记忆。

```
vcvideo-boot
  ├─ 静态前端（Vue 3）
  └─ HTTP
       └─ vcvideo-agent-orchestrator
            ├─ vcvideo-identity
            ├─ vcvideo-production
            ├─ vcvideo-media
            ├─ vcvideo-governance
            └─ vcvideo-integration
```

v1 所有后端模块打进同一个可启动包，共享一个 JVM 和一个 MySQL 实例。模块边界靠 Maven 依赖和接口约束。并发冲突用 MySQL 乐观锁处理，不用 Redis，也不用分布式锁。

### 1.3 信息落在哪里

| 信息种类 | 存放 | 说明 |
| --- | --- | --- |
| 租户、账号、微信身份、角色、任务授权、登录会话 | MySQL | `vcvideo-identity` |
| 任务、脚本、分镜、镜头、确认、步骤、生成日志 | MySQL | `vcvideo-production` |
| 静帧、音频、字幕、时间轴、成片、质检、导出的元数据与文件路径 | MySQL | `vcvideo-media` |
| 媒体文件正文 | 本机文件目录 | MySQL 只存相对路径、内容类型、字节数、校验和 |
| 审核、偏好、成本、配置、审计 | MySQL | `vcvideo-governance` |
| 外部作业号、调用记录、文件写入 | 领域表 + 本机文件 | `vcvideo-integration` 不拥有业务表 |
| 模型密钥 | 配置中的密钥引用 | 不明文展示 |

---

## 2. 工程与模块

工程根目录即唯一 Git 工程，构建工具固定为 Maven。根 `pom.xml` 聚合下列模块。Java 包根为 `com.vcvideo`。

### 2.1 当前模块

| 模块 | 类型 | 职责 |
| --- | --- | --- |
| `vcvideo-api` | 契约 | 对外 HTTP 请求/响应、错误码、分页。包：`com.vcvideo.api` |
| `vcvideo-contract` | 契约 | 模块间接口、命令/查询、领域事件。包：`com.vcvideo.contract` |
| `vcvideo-common` | 公共 | 租户上下文、账号上下文、错误、ID、时钟、脱敏。包：`com.vcvideo.common` |
| `vcvideo-agent-orchestrator` | Agent | 状态机、步骤推进、确认门、失败分流、取消、恢复。包：`com.vcvideo.agent.orchestrator` |
| `vcvideo-identity` | 领域 | 租户、微信登录、会话、角色、任务成员、授权判定。包：`com.vcvideo.identity` |
| `vcvideo-production` | 领域 | 任务、解析、脚本、分镜、镜头、确认记录、步骤进度、生成日志。包：`com.vcvideo.production` |
| `vcvideo-media` | 领域 | 上传、静帧、配音、字幕、时间轴、合成、质检、成片、导出。包：`com.vcvideo.media` |
| `vcvideo-governance` | 领域 | 内容审核、人工复核、偏好记忆、成本、配置、审计。包：`com.vcvideo.governance` |
| `vcvideo-integration` | 基础设施 | 本机文件存储端口、外部模型能力端口。包：`com.vcvideo.integration` |
| `vcvideo-web` | 前端 | Vue 3 + TypeScript + Vite。包目录：`vcvideo-web/` |
| `vcvideo-boot` | 启动 | 唯一 Spring Boot 应用，装配后端模块并托管前端构建产物。包：`com.vcvideo.boot` |

### 2.2 旧模块到新模块

| 旧模块 | 新模块 |
| --- | --- |
| `video-agent-api` | `vcvideo-api` |
| `video-agent-contract` | `vcvideo-contract` |
| `video-agent-common` | `vcvideo-common` |
| `agent-orchestrator` | `vcvideo-agent-orchestrator` |
| `domain-identity`、`domain-audit` | `vcvideo-identity` 负责身份与授权；审计表改由 `vcvideo-governance` 持有 |
| `domain-task`、`domain-script`、`domain-storyboard`、`domain-confirm`、`domain-progress` | `vcvideo-production` |
| `domain-visual`、`domain-audio`、`domain-render` | `vcvideo-media` |
| `domain-review`、`domain-preference`、`domain-cost`、`domain-config`、`domain-audit` | `vcvideo-governance` |
| `infra-storage`、`infra-model` | `vcvideo-integration` |
| `video-agent-boot` | `vcvideo-boot` |
| （无） | `vcvideo-web` |

合并后，一个模块仍只通过接口被调用，并且只访问自己拥有的表。`vcvideo-production` 内部可以同时持有任务表和脚本表，因为它们同属一个模块；其他模块不得直接读写这些表。

### 2.3 允许的依赖方向

```
vcvideo-boot
  → vcvideo-agent-orchestrator
  → vcvideo-identity、vcvideo-production、vcvideo-media、vcvideo-governance
  → vcvideo-integration
  → vcvideo-api、vcvideo-contract、vcvideo-common
  → 打包时纳入 vcvideo-web 的构建产物

vcvideo-agent-orchestrator → vcvideo-contract、vcvideo-common
vcvideo-identity / production / media / governance
  → vcvideo-contract、vcvideo-common
  → 需要时调用 vcvideo-integration 的端口
vcvideo-integration → vcvideo-contract、vcvideo-common
vcvideo-api / contract / common → 不依赖领域、Agent、boot
vcvideo-web → 只通过 HTTP 调用 boot，不依赖 Java 模块
```

禁止：领域模块依赖另一领域模块的实现包；跨模块访问表、Mapper、Repository；编排器直接写领域表；领域模块依赖编排器实现类。

领域之间不直接互调。编排器按状态机调用各方接口，并把上游产物 ID 放进下游命令。

---

## 3. 前端

前端采用 Vue 3 + TypeScript + Vite，作为同一仓库中的 `vcvideo-web` 模块。开发时 Vite 把 API 代理到 boot。交付时前端构建产物放入 boot 的静态资源目录，由同一 Spring Boot 进程提供页面和接口。不做复杂剪辑器，不做多轨时间轴编辑。

| 路由 | 页面 | 作用 |
| --- | --- | --- |
| `/login` | 登录 | 微信登录入口；登录成功后进入任务列表 |
| `/tasks` | 任务列表 | 按状态查看本租户内有权看到的任务 |
| `/tasks/new` | 创建任务 | 填写主题或文章、时长、比例、语种、风格、音色、禁用词、品牌要求、是否使用偏好记忆 |
| `/tasks/:id/script` | 脚本确认 | 查看脚本、编辑、退回、确认 |
| `/tasks/:id/storyboard` | 分镜和素材确认 | 查看镜头、静帧、上传替换、退回、确认 |
| `/tasks/:id/progress` | 进度和日志 | 任务进度、步骤状态、按镜头步骤、生成日志 |
| `/tasks/:id/final` | 成片确认和导出 | 预览成片、退回点名镜头、确认、导出下载 |
| `/preferences` | 偏好记忆 | 查看、改正、停用、删除当前账号自己的记忆；处理待确认草稿 |
| `/admin/config` | 管理配置 | 系统管理员维护能力接入、规格默认值、行业名单、密钥引用是否已配置 |

页面只调用 HTTP API。进度页每 2 秒请求一次进度和步骤；日志在进入页面时加载，并随进度刷新一并拉取最新一页。

---

## 4. v1 进程内调用与后续 Spring Cloud

每个领域对外只暴露 `vcvideo-contract` 中的接口。v1 由 Spring 注入本地实现。后续拆分时，领域模块改为独立服务并继续实现同一接口；编排器改为远程客户端。命令和查询字段语义不变。

v1 即遵守：参数可序列化；写操作带 `idempotencyKey`；文件只传相对路径；跨模块不共享数据库事务。

一次跨模块推进的顺序：

1. `vcvideo-production` 用 `row_version` 校验并写入本次转移意图。
2. 调用目标领域完成本地事务。
3. 调用生产模块更新步骤和日志。
4. 确认任务主状态。

第 2 步成功而第 4 步失败时，恢复任务按已保存产物和幂等键继续，不重提已成功的外部调用。乐观锁冲突时，调用方重新读取后再试，最多 3 次；仍冲突则把该写请求返回冲突错误。

---

## 5. 编排、状态机、进度、日志、偏好、成本

状态机规则在 `vcvideo-agent-orchestrator`。`video_task.status` 由 `vcvideo-production` 持久化，只有编排器能请求转移。任务状态、镜头状态、确认门、取消规则以计划第 4 节为准。

进度和日志由 `vcvideo-production` 持有。每一步开始、等待、成功、失败、跳过、取消时更新 `task_step` 并追加 `generation_log`。进度比例以 MySQL 计算。前端每 2 秒刷新。

偏好记忆由 `vcvideo-governance` 持有。确认退回或显式不满后写不满记录并生成草稿；用户确认后才写入长期记忆。任务提交时冻结创建人的有效记忆快照。

成本由 `vcvideo-governance` 只追加写入。任务总成本等于该任务成本记录金额之和。

重启后，boot 每 15 秒扫描非终态任务。已有外部作业号的调用只查询，不重新提交。作业行的 `heartbeat_at` 超过 45 秒未更新，视为执行中断，由恢复扫描接手查询或按失败规则处理。

---

## 6. 多租户、微信登录与授权

### 6.1 租户

每个业务行都带 `tenant_id`。会话中的租户来自登录结果，请求体里的租户 ID 一律忽略。查询和写入都带当前 `tenant_id`。跨租户 ID 即使猜中也返回不存在。

系统管理员可以管理本租户的配置。跨租户平台运营台不在一期范围。新租户由部署时写入的首个租户管理员创建；创建流程的产品细节留到需求规格，本文只要求表和授权按租户隔离。

### 6.2 微信登录

登录页跳转微信授权。boot 用授权码换取微信身份，按 `tenant` 绑定策略找到或创建本租户账号，写入 `wechat_openid`、`wechat_unionid`，再创建 `login_session`。会话有效期 8 小时，滑动续期：每次有效请求把过期时间延后，但不超过首次登录后 24 小时。退出登录把会话标为失效。

微信应用的 AppId、密钥引用可配置。本文不展开微信开放平台的产品选型以外的厂商决策；登录方式已定为微信登录。

### 6.3 授权

顺序：校验会话 → 校验租户 → 校验角色是否允许该操作 → 若不是本租户管理员或系统管理员，再校验 `task_member`。偏好接口只使用当前会话账号。查看他人偏好正文的接口不提供。

---

## 7. 强制人工复核

任务进入强制人工复核，当下面任一条件成立：

1. 创建人或有编辑权限的角色把任务标记 `force_human_review = true`。
2. 行业打标结果命中当前租户配置的行业名单。

行业打标在需求解析步骤执行：编排器调用 LLM，同步返回行业标签列表，写入任务。默认名单为：

| 配置值 | 含义 |
| --- | --- |
| `medical` | 医疗 |
| `finance` | 金融 |
| `legal` | 法律 |
| `education` | 教育 |
| `drugs` | 药品 |
| `health_products` | 保健品 |
| `investment_advice` | 投资建议 |

名单保存在配置项 `review.forceHumanIndustries`，租户可改。打标失败时，任务不自动视为命中，但保留创建时的手工标记；失败原因写入生成日志。

强制人工复核生效后，即使自动审核为通过或警告但可继续，在脚本确认、分镜和素材确认、成片确认、导出之前，仍须各有一条审核人员结案为通过或警告但可继续的记录。结案只由本租户审核人员执行。

---

## 8. 模型能力与接入方式

业务文本、不满说明、脚本、字幕和审核所需内容允许发给外部模型。配置项 `dataEgress.allowExternalModel` 固定为允许。厂商不选定，只保留能力槽：`llm`、`imageGeneration`、`tts`、`asr`、`contentModeration`。每个槽配置 `baseUrl`、`modelId`、`secretRef`、`timeoutMs`、`maxRetries`。

| 一期功能 | 能力槽 | 接入方式 | 说明 |
| --- | --- | --- | --- |
| 需求解析 | LLM | 同步 | 一次返回解析字段和行业标签 |
| 脚本生成、改写、重新生成 | LLM | 流式 | 页面可展示生成中文本；结束后落脚本版本 |
| 分镜生成 | LLM | 同步 | 返回镜头列表 |
| 静帧文生图 | 文生图 | 异步作业 + 轮询 | 提交后保存外部作业号，每 3 秒查询，直到成功或失败 |
| 任务内上传 | 无模型 | 本地文件写入 | 上传后做类型、大小检查；内容审核见下 |
| 上传文件与生成静帧的内容审核 | 内容审核 | 同步 | 图片审核 |
| 输入、脚本、分镜文案、字幕、标题审核 | 内容审核 | 同步 | 文本审核 |
| 配音 | TTS | 同步 | 按镜头调用，返回音频和时长；若带时间戳则一并保存 |
| 字幕时间轴（TTS 未给时间戳时） | ASR | 同步 | 对当前镜头音频做识别或对齐 |
| 配音审核 | 内容审核 | 异步作业 + 轮询 | 音频审核每 3 秒查询 |
| 成片审核 | 内容审核 | 异步作业 + 轮询 | 视频审核每 3 秒查询 |
| 偏好理解 | LLM | 同步 | 把不满说明收成草稿 |
| 技术质检、动效合成、导出 | 无外部模型 | 本机处理 | 使用本机文件和本地处理，不调用上表能力槽 |

流式只用于脚本生成类 LLM 调用。异步作业必须保存外部作业号。同步调用超时：LLM 60 秒，TTS 60 秒，ASR 60 秒，文本或图片审核 30 秒。异步轮询间隔 3 秒；单次外部作业最长等待 10 分钟，超时记该步失败。

---

## 9. 规格默认值

下列默认值可被租户配置覆盖。任务提交时把最终值写入任务行。

| 项 | 默认值 | 配置键 |
| --- | --- | --- |
| 默认语种 | 中文 `zh-CN` | `locale.default` |
| 默认可选比例 | `9:16`、`16:9`、`1:1` | `spec.allowedAspectRatios` |
| 创建任务默认比例 | `9:16` | `spec.defaultAspectRatio` |
| `9:16` 分辨率 | `1080x1920` | `spec.resolutionByRatio` |
| `16:9` 分辨率 | `1920x1080` | `spec.resolutionByRatio` |
| `1:1` 分辨率 | `1080x1080` | `spec.resolutionByRatio` |
| 帧率 | `30` | `spec.fps` |
| 字幕安全区 | 画面四边各内缩 5% | `spec.safeInsetRatio` |

---

## 10. 时间与超时

| 项 | 取值 |
| --- | --- |
| 进度页刷新间隔 | 2 秒 |
| 外部作业轮询间隔 | 3 秒 |
| 作业心跳写入间隔 | 10 秒 |
| 作业心跳超时 | 45 秒 |
| 恢复扫描间隔 | 15 秒 |
| 登录会话有效期 | 8 小时，滑动续期，最长 24 小时 |
| 确认等待 | 不自动确认、不自动退回；页面仍按 2 秒刷新状态 |
| 乐观锁冲突重试 | 最多 3 次 |
| 下载响应 | 登录会话有效期内，经鉴权接口输出本机文件，不另发长期外链 |
| 同步 LLM / TTS / ASR 超时 | 60 秒 |
| 同步审核超时 | 30 秒 |
| 异步作业最长等待 | 10 分钟 |
| 幂等记录保留 | 7 天 |

---

## 11. MySQL 表

约定：主键 `id CHAR(36)`；业务表含 `tenant_id CHAR(36) NOT NULL`；需要并发更新的表含 `row_version INT NOT NULL`；时间 `DATETIME(3)` UTC；InnoDB，utf8mb4。只追加表不做业务覆盖更新。每张表只属于一个模块。

### 11.1 `vcvideo-identity`

**`tenant`**：`id` PK，`name`，`status`，`created_at`，`updated_at`，`row_version`。索引：`uk_tenant_name (name)`。

**`account`**：`id` PK，`tenant_id`，`display_name`，`status`，`wechat_openid`，`wechat_unionid`，`created_at`，`updated_at`，`row_version`。索引：`uk_account_tenant_openid (tenant_id, wechat_openid)`，`idx_account_unionid (wechat_unionid)`。

**`role_binding`**：`id` PK，`tenant_id`，`account_id`，`role_code`，`created_at`。`role_code`：`ADMIN` / `OPERATOR` / `EXPERT` / `REVIEWER` / `SYSADMIN` / `VIEWER`。索引：`uk_role_binding (tenant_id, account_id, role_code)`。

**`task_member`**：`id` PK，`tenant_id`，`task_id`，`account_id`，`created_at`。索引：`uk_task_member (tenant_id, task_id, account_id)`，`idx_task_member_account (tenant_id, account_id)`。

**`login_session`**：`id` PK，`tenant_id`，`account_id`，`expires_at`，`absolute_expires_at`，`revoked`，`created_at`，`last_seen_at`，`row_version`。索引：`idx_session_account (tenant_id, account_id, expires_at)`。

### 11.2 `vcvideo-production`

**`video_task`**：`id` PK，`tenant_id`，`creator_account_id`，`status`，`input_type`，`input_text`，`target_duration_sec`，`aspect_ratio`，`resolution`，`fps`，`locale`，`style_code`，`voice_code`，`banned_words`，`brand_requirement`，`force_human_review`，`industry_tags`，`force_human_review_effective`，`use_preference_memory`，当前各对象版本号，`current_step_key`，`resume_review_node`，`fail_step_key`，`fail_reason`，`canceled_at`，`row_version`，`created_at`，`updated_at`。索引：`idx_task_tenant_status (tenant_id, status, updated_at)`，`idx_task_creator (tenant_id, creator_account_id, created_at)`。

**`task_event`**：`id` PK，`tenant_id`，`task_id`，`from_status`，`to_status`，`event_type`，`shot_id`，`actor_account_id`，`fail_reason`，`created_at`。索引：`idx_task_event (tenant_id, task_id, created_at)`。

**`parse_result`**：`id` PK，`tenant_id`，`task_id`，`audience`，`goal`，`key_facts`，`risk_notes`，`industry_tags`，`created_at`。索引：`uk_parse_task (tenant_id, task_id)`。

**`script_version`**：`id` PK，`tenant_id`，`task_id`，`version_no`，`title`，`hook`，`body`，`cta`，`estimated_duration_sec`，`risk_notes`，`citations`，`create_reason`，`created_by`，`created_at`。索引：`uk_script_version (tenant_id, task_id, version_no)`。

**`storyboard_version`**：`id` PK，`tenant_id`，`task_id`，`version_no`，`script_version_no`，`created_at`。索引：`uk_storyboard_version (tenant_id, task_id, version_no)`。

**`shot`**：`id` PK，`tenant_id`，`shot_id`，`task_id`，`storyboard_version_no`，`sequence_no`，`estimated_duration_ms`，`actual_duration_ms`，`voiceover`，`subtitle_text`，`visual_description`，`visual_prompt`，`asset_type`，`visual_asset_id`，`transition_code`，`motion_code`，`status`，`version_no`，`row_version`，`created_at`，`updated_at`。索引：`uk_shot_ver (tenant_id, shot_id, version_no)`，`idx_shot_task (tenant_id, task_id, storyboard_version_no, sequence_no)`。

**`confirm_record`**：`id` PK，`tenant_id`，`task_id`，`gate`，`object_type`，`object_version_no`，`actor_account_id`，`role_code`，`decision`，`comment_text`，`change_note`，`created_at`。索引：`idx_confirm (tenant_id, task_id, gate, created_at)`。

**`task_step`**：`id` PK，`tenant_id`，`task_id`，`step_key`，`shot_id`（任务级步骤填空字符串），`status`，`attempt_count`，`fail_reason`，`started_at`，`ended_at`，`row_version`。索引：`uk_task_step (tenant_id, task_id, step_key, shot_id)`。

**`generation_log`**：`id` PK，`tenant_id`，`task_id`，`step_key`，`event_type`，`result`，`summary`，`shot_id`，`actor_account_id`，`object_type`，`object_version_no`，`created_at`。索引：`idx_generation_log (tenant_id, task_id, created_at, id)`。

**`orchestration_command`**：`id` PK，`tenant_id`，`idempotency_key`，`task_id`，`command_type`，`status`，`created_at`，`updated_at`。索引：`uk_orch_cmd (tenant_id, idempotency_key)`。

### 11.3 `vcvideo-media`

路径列均为相对存储根目录的路径，不再使用对象存储键。

**`visual_asset`**：`id` PK，`tenant_id`，`task_id`，`shot_id`，`source_type`，`file_path`，`content_type`，`byte_size`，`checksum`，`prompt_text`，`original_filename`，`version_no`，`created_by`，`created_at`。索引：`idx_visual_task (tenant_id, task_id, shot_id)`，`uk_visual_path (tenant_id, file_path)`。

**`task_attachment`**：`id` PK，`tenant_id`，`task_id`，`attachment_type`，`file_path`，`content_type`，`byte_size`，`checksum`，`original_filename`，`created_by`，`created_at`。索引：`idx_attachment_task (tenant_id, task_id, attachment_type)`。

**`audio_asset`**：`id` PK，`tenant_id`，`task_id`，`shot_id`，`voiceover_version`，`file_path`，`duration_ms`，`timestamp_json`，`version_no`，`created_at`。索引：`uk_audio (tenant_id, shot_id, version_no)`。

**`subtitle_cue`**：`id` PK，`tenant_id`，`task_id`，`shot_id`，`cue_index`，`text`，`start_ms`，`end_ms`，`audio_asset_id`，`version_no`，`created_at`。索引：`idx_subtitle (tenant_id, shot_id, version_no, cue_index)`。

**`timeline_version`**：`id` PK，`tenant_id`，`task_id`，`version_no`，`timeline_json`，`file_path`，`created_at`。索引：`uk_timeline (tenant_id, task_id, version_no)`。

**`final_cut_version`**：`id` PK，`tenant_id`，`task_id`，`version_no`，`timeline_version_no`，`file_path`，`duration_ms`，`resolution`，`fps`，`aspect_ratio`，`created_at`。索引：`uk_final_cut (tenant_id, task_id, version_no)`。

**`quality_check_record`**：`id` PK，`tenant_id`，`task_id`，`final_cut_version_no`，`passed`，`fail_items_json`，`created_at`。索引：`idx_qc (tenant_id, task_id, created_at)`。

**`export_record`**：`id` PK，`tenant_id`，`task_id`，`final_cut_version_no`，`mp4_path`，`subtitle_path`，`timeline_path`，`actor_account_id`，`created_at`。索引：`idx_export (tenant_id, task_id, created_at)`。

**`async_job`**：`id` PK，`tenant_id`，`task_id`，`shot_id`，`capability`，`external_job_id`，`status`，`heartbeat_at`，`poll_count`，`row_version`，`created_at`，`updated_at`。索引：`uk_async_ext (tenant_id, capability, external_job_id)`，`idx_async_heartbeat (status, heartbeat_at)`。

### 11.4 `vcvideo-governance`

**`review_record`**：`id` PK，`tenant_id`，`task_id`，`review_node`，`object_type`，`object_version_no`，`result`，`risk_location`，`human_closed`，`actor_account_id`，`created_at`。索引：`idx_review (tenant_id, task_id, review_node, created_at)`。

**`dissatisfaction_event`**：`id` PK，`tenant_id`，`account_id`，`task_id`，`object_type`，`object_id`，`object_version_no`，`shot_id`，`comment_text`，`source`，`created_at`。索引：`idx_dissat_task (tenant_id, task_id, created_at)`。

**`preference_draft`**：`id` PK，`tenant_id`，`account_id`，`dissatisfaction_id`，`scope`，`polarity`，`statement_text`，`status`，`row_version`，`created_at`，`updated_at`。索引：`idx_draft (tenant_id, account_id, status)`。

**`preference_memory`**：`id` PK，`tenant_id`，`account_id`，`scope`，`polarity`，`statement_text`，`source_task_id`，`source_object_type`，`source_object_version_no`，`source_dissatisfaction_id`，`status`，`created_at`，`corrected_at`，`corrected_by`，`row_version`。索引：`idx_memory (tenant_id, account_id, status)`。

**`preference_memory_event`**：`id` PK，`tenant_id`，`memory_id`，`account_id`，`action`，`before_statement`，`after_statement`，`created_at`。索引：`idx_memory_event (tenant_id, memory_id, created_at)`。

**`task_preference_snapshot`**：`id` PK，`tenant_id`，`task_id`，`creator_account_id`，`enabled`，`created_at`。索引：`uk_snapshot_task (tenant_id, task_id)`。

**`task_preference_snapshot_item`**：`id` PK，`tenant_id`，`snapshot_id`，`memory_id`，`scope`，`polarity`，`statement_text`。索引：`idx_snapshot_item (tenant_id, snapshot_id)`。

**`cost_record`**：`id` PK，`tenant_id`，`task_id`，`shot_id`，`capability`，`external_job_id`，`usage_amount`，`usage_unit`，`unit_price_snapshot`，`amount`，`is_retry`，`after_cancel`，`created_at`。索引：`idx_cost_task (tenant_id, task_id, created_at)`。

**`model_call_record`**：`id` PK，`tenant_id`，`task_id`，`idempotency_key`，`capability`，`external_job_id`，`status`，`error_class`，`created_at`，`updated_at`，`row_version`。索引：`uk_model_call (tenant_id, idempotency_key)`。

**`app_config`**：`id` PK，`tenant_id`（平台级配置可用固定空值以外的平台租户号，一期按租户配置），`config_key`，`config_value`，`secret_ref`，`updated_by`，`updated_at`，`row_version`。索引：`uk_app_config (tenant_id, config_key)`。

**`audit_log`**：`id` PK，`tenant_id`，`actor_account_id`，`action`，`target_type`，`target_id`，`result`，`client_ip`，`created_at`。索引：`idx_audit_actor (tenant_id, actor_account_id, created_at)`，`idx_audit_target (tenant_id, target_type, target_id, created_at)`。

---

## 12. 本机文件存储

v1 使用本机文件目录，根路径配置为 `storage.localRoot`。`vcvideo-integration` 提供存储端口：写入、读取、计算校验和、按相对路径打开。`vcvideo-media` 只依赖该端口。以后若改接对象存储，只替换端口实现，领域表继续保存相对路径或届时增加的对象键列，不改任务状态机。本文不选定云对象存储产品。

相对路径：

```
{tenantId}/tasks/{taskId}/{objectType}/{objectId}/v{versionNo}/{filename}
```

`objectType`：`visual`、`audio`、`bgm`、`subtitle`、`timeline`、`finalcut`、`export`。

写入顺序：先写临时文件，成功后原子改名为最终路径，再由 `vcvideo-media` 写入 MySQL。MySQL 写入失败时保留文件，由恢复任务按路径核对。下载走鉴权接口，按会话和租户校验后输出文件流。

多实例部署时，各实例必须挂载同一 `storage.localRoot`。该前提写入部署说明。

---

## 13. 接口契约与幂等

对外 HTTP 类型放在 `vcvideo-api`。写接口要求有效会话和 `Idempotency-Key`，以 `orchestration_command` 的唯一键为准。

模块间契约示例：`IdentityApi`、`ProductionApi`、`MediaApi`、`GovernanceApi`、`StoragePort`、`ModelPort`。命令携带 `tenantId`、`taskId`、`idempotencyKey`、对象版本号和偏好快照 ID。

---

## 14. 安全、审计、配置、可观测性

密钥接口只返回是否已配置。生成日志不写密钥，不写成本金额。审计记录登录、确认、退回、审核结案、导出、取消、配置变更、偏好删除。应用日志带 `tenantId`、`taskId`、`stepKey`、`accountId` 并脱敏。健康检查覆盖 MySQL 和 `storage.localRoot` 可写。指标后端可配置。预算金额和超预算动作不设默认值。

---

## 15. 部署

交付一个 `vcvideo-boot` 进程。多实例时共享同一 MySQL 和同一文件根目录，靠 `row_version` 避免同一任务被并发写坏。前端静态资源随 boot 一起发布。数据库迁移按模块维护，禁止一个模块的迁移脚本修改其他模块的表。

---

## 16. 与一期边界的对应

| 边界 | 落点 |
| --- | --- |
| 知识口播、静帧加动效 | `vcvideo-media` 只做静帧和合成，不设视频生成能力槽 |
| 三道确认门 | `vcvideo-production` 的确认记录 + 编排器等待态 |
| 只导出 | `vcvideo-media` 导出 |
| 镜头级重试 | 镜头状态 + 只重做指定 `shotId` |
| 偏好记忆 | `vcvideo-governance` |
| 进度与日志 | `vcvideo-production` |
| 一个编排器 | 仅 `vcvideo-agent-orchestrator` |

---

## 17. 本文已采用、但仍建议确认的假设

1. 对象存储留空，按协调说明解释为 v1 使用本机文件目录，并保留存储端口以便以后替换。
2. “业务文本可以发给外部模型”按协调说明采用。配置固定为允许。
3. 默认比例采用 `9:16`，并同时提供 `16:9` 与 `1:1`，均可配置。
4. 新租户的开通方式只要求租户隔离，具体开通流程留给需求规格。
5. 多实例必须共享同一文件根目录。
6. 微信登录的租户归属：同一微信身份进入其已绑定的租户；未绑定账号的开通规则留给需求规格。
