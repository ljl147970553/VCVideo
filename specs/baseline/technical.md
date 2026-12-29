# VCVideo 一期技术规格

| 项目 | 内容 |
| --- | --- |
| 项目 | VCVideo |
| 规格性质 | 初始基线技术规格。实现以本文和 `specs/baseline/architecture.md` 为准 |
| 需求 | `specs/baseline/requirements.md` |
| 冲突处理 | 与架构冲突时以架构为准 |

---

## 1. 工程

- 构建：Maven 多模块，根目录一个 Git 工程。
- 后端：Java Spring Boot 单体。
- 前端：Vue 3 + TypeScript + Vite，模块目录 `vcvideo-web/`。
- 启动：`vcvideo-boot` 打包前端产物并提供 HTTP。
- 包根：`com.vcvideo`。
- 数据库：MySQL。
- 文件：本机目录 `storage.localRoot`。
- 不使用 Redis。
- 并发：MySQL `row_version` 乐观锁，冲突最多重试 3 次。
- 以后拆分目标：Spring Cloud。v1 使用同一套 `vcvideo-contract` 接口做进程内调用。

模块：

| 模块 | 职责 |
| --- | --- |
| `vcvideo-api` | HTTP 请求响应类型 |
| `vcvideo-contract` | 模块间接口 |
| `vcvideo-common` | 租户与账号上下文、错误、脱敏 |
| `vcvideo-agent-orchestrator` | 唯一编排 Agent，拥有状态机 |
| `vcvideo-identity` | 租户、微信登录、会话、角色、任务成员 |
| `vcvideo-production` | 任务、脚本、分镜、确认、步骤、生成日志 |
| `vcvideo-media` | 静帧、音频、字幕、时间轴、合成、质检、导出、异步作业 |
| `vcvideo-governance` | 审核、偏好、成本、配置、审计 |
| `vcvideo-integration` | 本机文件端口、模型能力端口 |
| `vcvideo-web` | 前端 |
| `vcvideo-boot` | 启动与静态资源 |

领域模块不得互相依赖实现，不得访问其他模块的表。编排器是唯一能请求任务主状态转移的模块。

---

## 2. 前端页面

| 路由 | 页面 |
| --- | --- |
| `/login` | 微信登录 |
| `/tasks` | 任务列表 |
| `/tasks/new` | 创建任务 |
| `/tasks/:id/script` | 脚本确认 |
| `/tasks/:id/storyboard` | 分镜和素材确认 |
| `/tasks/:id/progress` | 进度和日志 |
| `/tasks/:id/final` | 成片确认和导出 |
| `/preferences` | 偏好记忆 |
| `/admin/config` | 管理配置 |

进度页每 2 秒请求进度和步骤，并刷新最新日志页。

---

## 3. 模型能力槽

厂商不写死。配置槽：`llm`、`imageGeneration`、`tts`、`asr`、`contentModeration`。每槽包含 `baseUrl`、`modelId`、`secretRef`、`timeoutMs`、`maxRetries`。`dataEgress.allowExternalModel` 为允许。

| 功能 | 能力槽 | 方式 |
| --- | --- | --- |
| 需求解析与行业打标 | LLM | 同步，超时 60 秒 |
| 脚本生成、改写、重生成 | LLM | 流式，超时 60 秒 |
| 分镜生成 | LLM | 同步，超时 60 秒 |
| 文生图 | 文生图 | 异步作业 + 每 3 秒轮询，最长 10 分钟 |
| 文本和图片审核 | 内容审核 | 同步，超时 30 秒 |
| 配音 | TTS | 同步，超时 60 秒 |
| 无时间戳时的字幕对齐 | ASR | 同步，超时 60 秒 |
| 音频和成片审核 | 内容审核 | 异步作业 + 每 3 秒轮询，最长 10 分钟 |
| 偏好理解 | LLM | 同步，超时 60 秒 |
| 合成、质检、导出 | 无 | 本机处理 |

异步作业必须保存 `external_job_id`。恢复时只查询，不重复提交。

---

## 4. 时间

| 项 | 值 |
| --- | --- |
| 进度刷新 | 2 秒 |
| 作业轮询 | 3 秒 |
| 心跳写入 | 10 秒 |
| 心跳超时 | 45 秒 |
| 恢复扫描 | 15 秒 |
| 会话 | 8 小时滑动，最长 24 小时 |
| 幂等记录保留 | 7 天 |

---

## 5. 本机文件

相对路径：`{tenantId}/tasks/{taskId}/{objectType}/{objectId}/v{versionNo}/{filename}`。

先写临时文件，再原子改名，再写 MySQL。下载接口校验会话和租户后输出文件流。多实例必须共享同一 `storage.localRoot`。存储端口以后可替换为对象存储实现，本基线不选定对象存储产品。

---

## 6. HTTP 接口

写接口需要有效会话和 `Idempotency-Key`。租户取自会话。

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| `GET` | `/api/auth/wechat/start` | 开始微信登录 |
| `GET` | `/api/auth/wechat/callback` | 微信回调并建立会话 |
| `POST` | `/api/auth/logout` | 退出 |
| `GET` | `/api/tasks` | 任务列表 |
| `POST` | `/api/tasks` | 创建草稿 |
| `PATCH` | `/api/tasks/{taskId}` | 修改草稿 |
| `POST` | `/api/tasks/{taskId}/submit` | 提交 |
| `GET` | `/api/tasks/{taskId}` | 任务详情 |
| `POST` | `/api/tasks/{taskId}/cancel` | 取消 |
| `POST` | `/api/tasks/{taskId}/confirm` | 确认或退回 |
| `POST` | `/api/tasks/{taskId}/reviews/{reviewId}/close` | 审核结案 |
| `POST` | `/api/tasks/{taskId}/shots/{shotId}/retry` | 单镜头重试 |
| `POST` | `/api/tasks/{taskId}/shots/{shotId}/asset` | 上传或替换静帧 |
| `POST` | `/api/tasks/{taskId}/dissatisfactions` | 提交不满 |
| `GET` | `/api/tasks/{taskId}/progress` | 进度 |
| `GET` | `/api/tasks/{taskId}/steps` | 步骤 |
| `GET` | `/api/tasks/{taskId}/logs` | 日志 |
| `GET` | `/api/tasks/{taskId}/costs` | 成本 |
| `POST` | `/api/tasks/{taskId}/export` | 导出 |
| `GET` | `/api/tasks/{taskId}/files/{kind}` | 鉴权下载 |
| `GET` | `/api/preference-drafts/{draftId}` | 查看自己的草稿 |
| `POST` | `/api/preference-drafts/{draftId}/commit` | 确认写入记忆 |
| `POST` | `/api/preference-drafts/{draftId}/discard` | 丢弃草稿 |
| `GET` | `/api/me/preferences` | 自己的记忆 |
| `PATCH` | `/api/me/preferences/{memoryId}` | 改正记忆 |
| `POST` | `/api/me/preferences/{memoryId}/disable` | 停用 |
| `POST` | `/api/me/preferences/{memoryId}/enable` | 启用 |
| `DELETE` | `/api/me/preferences/{memoryId}` | 删除 |
| `GET` | `/api/admin/config` | 读取配置，不返回密钥全文 |
| `PUT` | `/api/admin/config` | 更新配置 |
| `POST` | `/api/admin/accounts` | 登记微信 openid 与角色 |

---

## 7. 模块接口

`IdentityApi`、`ProductionApi`、`MediaApi`、`GovernanceApi`、`StoragePort`、`ModelPort`。命令携带 `tenantId`、`taskId`、`idempotencyKey`、对象版本号、偏好快照 ID。跨模块不共享数据库事务。推进顺序：生产模块乐观锁占用 → 目标领域本地事务 → 更新步骤和日志 → 确认任务主状态。

---

## 8. 表

约定：主键 `id CHAR(36)`；业务表含 `tenant_id`；更新表含 `row_version`；时间 `DATETIME(3)` UTC；InnoDB utf8mb4。每张表只属于一个模块。

### 8.1 `vcvideo-identity`

- `tenant`：`id`，`name`，`status`，`created_at`，`updated_at`，`row_version`。`uk_tenant_name (name)`
- `account`：`id`，`tenant_id`，`display_name`，`status`，`wechat_openid`，`wechat_unionid`，`created_at`，`updated_at`，`row_version`。`uk_account_tenant_openid (tenant_id, wechat_openid)`
- `role_binding`：`id`，`tenant_id`，`account_id`，`role_code`，`created_at`。`uk_role_binding (tenant_id, account_id, role_code)`
- `task_member`：`id`，`tenant_id`，`task_id`，`account_id`，`created_at`。`uk_task_member (tenant_id, task_id, account_id)`
- `login_session`：`id`，`tenant_id`，`account_id`，`expires_at`，`absolute_expires_at`，`revoked`，`created_at`，`last_seen_at`，`row_version`

### 8.2 `vcvideo-production`

- `video_task`：任务全部业务字段，含 `force_human_review`、`industry_tags`、`force_human_review_effective`、`use_preference_memory`、`row_version`
- `task_event`、`parse_result`、`script_version`、`storyboard_version`、`shot`、`confirm_record`、`task_step`、`generation_log`、`orchestration_command`

`shot.asset_type` 只允许 `GENERATED_STILL`、`UPLOADED_STILL`。`task_step` 唯一键 `(tenant_id, task_id, step_key, shot_id)`。`orchestration_command` 唯一键 `(tenant_id, idempotency_key)`。

### 8.3 `vcvideo-media`

文件列名使用 `file_path` 或 `mp4_path` / `subtitle_path` / `timeline_path`。

- `visual_asset`、`task_attachment`、`audio_asset`、`subtitle_cue`、`timeline_version`、`final_cut_version`、`quality_check_record`、`export_record`、`async_job`

`async_job` 含 `external_job_id`、`heartbeat_at`、`poll_count`、`row_version`。

### 8.4 `vcvideo-governance`

- `review_record`、`dissatisfaction_event`、`preference_draft`、`preference_memory`、`preference_memory_event`、`task_preference_snapshot`、`task_preference_snapshot_item`、`cost_record`、`model_call_record`、`app_config`、`audit_log`

`preference_memory` 按 `(tenant_id, account_id)` 隔离。`app_config` 唯一键 `(tenant_id, config_key)`。默认写入 `locale.default=zh-CN`、`spec.defaultAspectRatio=9:16`、`review.forceHumanIndustries=medical,finance,legal,education,drugs,health_products,investment_advice`。

字段级细节与 `specs/baseline/architecture.md` 第 11 节一致。实现时按该节建表；若架构与本文列名冲突，以架构为准。

---

## 9. 默认规格

| 项 | 默认 |
| --- | --- |
| 语种 | `zh-CN` |
| 比例 | `9:16` |
| 分辨率 | `9:16`=`1080x1920`，`16:9`=`1920x1080`，`1:1`=`1080x1080` |
| 帧率 | 30 |
| 安全区 | 四边内缩 5% |

---

## 10. 安全与恢复

授权顺序：会话 → 租户 → 角色 → 任务成员。密钥只存 `secret_ref`。boot 每 15 秒恢复非终态任务。`heartbeat_at` 超过 45 秒视为中断。健康检查覆盖 MySQL 和 `storage.localRoot` 可写。
