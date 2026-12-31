# 企微AI销冠 MCP 工具接口参考（`v1.0` · 共 22 个工具）

[返回项目 README](../README.md) · [Agent 安装引导 SKILL.md](../SKILL.md) · [YoBot 官网](https://yobot.yokoagi.com)

| 项目 | 说明 |
|---|---|
| 适用范围 | 外部 AI Agent（Codex / Claude Code / WorkBuddy / OpenClaw / QClaw / Cursor 等）通过 MCP 调用「企微AI销冠（YokoWeCom）」本地能力 |
| 工具总数 | 默认 **22 个**，实际以连接后 `tools/list` 返回的清单与 `inputSchema` 为准 |
| 传输方式 | MCP Streamable HTTP（`POST /mcp`，JSON-RPC 2.0，支持协议版本 `2025-03-26` 与 `2024-11-05`） |
| 默认端点 | `http://127.0.0.1:9933/mcp`（与个微 `9922` 端口隔离） |
| 鉴权方式 | `Authorization: Bearer <本地配对令牌>`（同时兼容 `X-Yoko-Token: <令牌>`） |
| Setup 端点 | `GET /api/health`（无鉴权）、`GET /api/mcp/token`（请求头带 `X-API-Key: yoko_test`） |

### 更新记录

| 文档版本 | 日期 | 对应客户端版本 | 更新内容 |
|---|---|---|---|
| 1.7 | 2026-12-31 | `YokoWeCom 0.2.0-beta.20` | 全面适配最新企业微信 5.0+ 客户端并保持 4.1.x 双代际兼容（隔离 5.0 独立智能助理窗口，适配 5.0 蓝色选中行、内嵌搜索弹窗与新版资料卡，无缝迁移旧版联系人数据）；新增两阶段智能追答（Smart Follow-up SSE：秒回安抚 + 技能/接口查询后拟人间隔追答，内置人工接管与新消息抢占保护）；新增一屏可见上下文动态补齐与多模态 OCR 容错对齐（像素级 `dHash` 缓存 + `seed`/`incremental`/`gap_fill` 三档增量同步，自动补齐内置智能助理/手机端/MCP 主动发送的中间上下文且零重复灌入）；修复企微 5.0 未读红色数字角标擦边粘连会话标题等细节 |
| 1.6 | 2026-12-30 | `YokoWeCom 0.2.0-beta.17` | 修复同模板多群/同部门会话名称碰撞与角标粘连（严格区分阿拉伯数字/中文序号/字母/区域/方向/姓名差异，剥离列表与头部粘连的 `外部`/`部门`/`全员`/`内部`/`.BOT` 角标并自动晋升完整窗口标题，防止传错群名与回切串群）；加固灰底多行长气泡与 VLM 语义读取后的群聊 `@所有人` 拦截及自发回声防重兜底 |
| 1.5 | 2026-12-28 | `YokoWeCom 0.2.0-beta.16` | 兼容企微 5.0 消息左对齐/紧凑无头像模式（自发浅蓝气泡、自发截图与自发文件卡精准识别与右侧失败感叹号检测，消除回执误判与重复回复）；新增防截屏安全弹窗/远程桌面锁屏黑屏静默保护与静态遮挡冷却（避免高频抢焦点盲点窗口）；温和化桌面窗口激活与拟人粘贴发送节奏 |
| 1.4 | 2026-12-28 | `YokoWeCom 0.2.0-beta.15` | 新增 `wecom_send_target_file` 跨屏搜索主动发文件工具（共 22 个工具，必填 `target_type` + `chat_with` 自动搜索切会话、二次核验标题与类型后发送本机图片/视频/文档，支持附言、短会话全高度回执确认与剪贴板历史格式兜底）；修复桌面设置页一键复制 MCP 配置（原生 Win32 剪贴板直写与回读校验 + 顶层反馈） |
| 1.3 | 2026-12-25 | `YokoWeCom 0.2.0-beta.14` | 新增 `wecom_send_target_message` 跨屏搜索主动发消息工具（共 21 个工具，内置 `chat_with` 可见列表匹配 → 拟人 `Ctrl+F` 搜索弹窗解析 → 必填 `target_type` 个微/企微/群聊强隔离 → 二次切换标题+类型核验）；全面升级会话列表视觉定位容错（搜索框顶锚定、九宫格/白底头像恢复、分带 RGB 差分与 10 秒红点巡检）；优化手扶鼠标微抖容忍、MCP 入口静置缓冲与短会话全高度回执确认 |
| 1.2 | 2026-12-24 | `YokoWeCom 0.2.0-beta.10` | 优化群聊被 `@` 回复（兼容中文 OCR 无空格 `@` 匹配、选中群 `[有人@我]` 透传、企微原生 `@我` 高亮胶囊识别、群成员发言归属与 `@己方` 剥离）、启动全列表基线与跨天历史消息防补回；全面升级极简无边框扁平界面与防误触退出二次确认弹窗 |
| 1.1 | 2026-12-24 | `YokoWeCom 0.2.0-beta.8` | 新增群聊被 `@` 才回复配置（`group_reply_mode`，默认 `mention_only` 且自动忽略 `@所有人`）、跨企业自适应用户名识别（`self_names`）与实时会话 `mentioned_me` 标记 |
| 1.0 | 2026-12-23 | `YokoWeCom 0.2.0-beta.7` | 首发完整 20 个企微 MCP 工具：含自动回复启停、YoBot 智能体配置、人工挂起/恢复、实时会话扫描、聊天读/发、本地通讯录 CRM 与本地聊天记录复盘 |

---

## 通用调用约定

- **返回结构**：每次 `tools/call` 同时在 `result.content[0].text`（JSON 字符串）与 `result.structuredContent`（JSON 对象）中返回结果；顶层均含 `ok: boolean`，失败时含 `code` 与中文 `message`（此时 MCP 响应 `isError: true`）。
- **授权门控**：除 `wecom_get_status`、`wecom_refresh_connection` 外，其余 20 个工具均要求 `gate == "home"`（YoBot 已连接且 `features.wecom` 企微授权有效）。未满足时返回 `{ ok: false, gate, code, expires_at, message }`。
- **单次 `tools/call` JSON-RPC 示例**：
  ```json
  {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "wecom_start_auto_reply",
      "arguments": { "profile_id": "sales" }
    }
  }
  ```

---

## 工具总览（22 个）

| 序号 | 分类 | 工具名 | 是否写入/操作桌面 | 一句话用途 |
|---:|---|---|:-:|---|
| 1 | 诊断配置 | `wecom_get_status` | 仅截屏探测 | 查全局状态（YoBot/授权/自动回复/窗口/挂起数） |
| 2 | 诊断配置 | `wecom_refresh_connection` | 只读刷新 | 立即刷新 YoBot 连接、智能体列表与企微授权 |
| 3 | 诊断配置 | `wecom_list_agent_profiles` | 只读 | 查询 YoBot 可绑定的客服 AI 智能体列表 |
| 4 | 诊断配置 | `wecom_update_settings` | 写配置 | 修改绑定智能体、群聊 `@` 策略、转人工话术、V2 视觉每小时配额 |
| 5 | 自动回复 | `wecom_start_auto_reply` | 启停控制 | 开启 7×24 自动回复（可选一步指定 `profile_id`） |
| 6 | 自动回复 | `wecom_stop_auto_reply` | 启停控制 | 安全暂停/关闭自动回复 |
| 7 | 自动回复 | `wecom_list_suspended_sessions` | 只读 | 查看转人工挂起列表与发送待核对列表 |
| 8 | 自动回复 | `wecom_suspend_session` | 写状态 | 手动挂起指定会话交给人工处理 |
| 9 | 自动回复 | `wecom_resume_session` | 写状态 | 将挂起会话恢复为 AI 自动接待 |
| 10 | 实时会话 | `wecom_list_live_sessions` | 内存截屏 | 零点击扫描当前可见会话列表与红点未读 |
| 11 | 实时会话 | `wecom_read_chat_messages` | 桌面读取 | 读取当前或指定会话可见聊天记录与 `tail_fingerprint` |
| 12 | 实时会话 | `wecom_send_message` | 桌面发送 | 带目标/草稿/指纹/幂等/回执护栏发送纯文本消息 |
| 13 | 实时会话 | `wecom_send_target_message` | 搜索切换+发送 | 强制 `target_type` + `chat_with` 自动搜索切会话、二次核验并主动发消息 |
| 14 | 实时会话 | `wecom_send_file` | 桌面发送 | 发送本机图片/视频/文档（可选附言） |
| 15 | 实时会话 | `wecom_send_target_file` | 搜索切换+发文件 | 强制 `target_type` + `chat_with` 自动搜索切会话、二次核验并主动发本机文件 |
| 16 | 通讯录 | `wecom_list_contacts` | 本地只读 | 按类型/标签/关键词查询本地通讯录 |
| 17 | 通讯录 | `wecom_list_contact_tags` | 本地只读 | 查询企微标签与本地标签统计 |
| 18 | 通讯录 | `wecom_get_contact_detail` | 本地只读 | 查看客户/群聊完整档案与最近交互记录 |
| 19 | 通讯录 | `wecom_update_contact` | 本地写入 | 更新本地自定义标签、备注与单会话静音策略 |
| 20 | 通讯录 | `wecom_refresh_contact_profile` | 本地标记 | 标记单聊客户下次访问时补采企微个人资料卡 |
| 21 | 本地记录 | `wecom_list_history_sessions` | 本地只读 | 查询运行期间已留存聊天记录的活跃会话列表 |
| 22 | 本地记录 | `wecom_get_session_messages` | 本地只读 | 读取运行期间采集保存的本地聊天记录用于复盘 |

---

## 一、状态诊断、授权与 YoBot 智能体配置（4 个）

### 1. `wecom_get_status`
查询企微AI销冠全局运行状态（授权免检，任何状态均可调用）。
- **参数**：无
- **关键返回字段**：
  - `gate`：`"home"` | `"checking"` | `"agent"` | `"unauthorized"` | `"expired"` | `"error"`
  - `yobot_connected`：布尔，YoBot 本机服务是否已连接
  - `expires_at`：Unix 秒时间戳（企微授权到期时间）
  - `auto_reply_active` / `auto_reply_requested` / `worker_state`：自动回复当前运行态
  - `confirmed_replies`：本次运行累计确认回复数
  - `current_profile_id` / `available_profiles_count`：当前绑定的 YoBot 客服智能体
  - `group_reply_mode`：群聊自动回复策略（`"mention_only"` 默认仅被 `@` 回复且忽略 `@所有人` | `"all"` | `"off"`）
  - `self_names`：按需自动识别的当前登录企微用户名/群别名列表（切换企业自动刷新）
  - `transfer_phrases`：当前转人工触发话术列表
  - `vision_assist`：V2 视觉辅助限流配置
  - `visible_sessions_count` / `suspended_count`：可见会话数与人工挂起数
  - `wecom_window`：`{ online, hwnd, pid, size, dpi, nav_expanded, has_active_chat, is_obscured, human_recently_active }`

### 2. `wecom_refresh_connection`
立即重新检查 YoBot 连接、可用智能体与企微签名授权状态（对应界面「重新检查」，授权免检）。
- **参数**：无
- **返回**：同 `wecom_get_status`，额外包含 `refreshed: true`。

### 3. `wecom_list_agent_profiles`
获取 YoBot 中可供企微自动回复绑定的 AI 客服智能体列表。
- **参数**：无
- **返回**：`{ ok, current_profile_id, profiles: [{ id, name, selected }], total }`

### 4. `wecom_update_settings`
更新企微自动回复配置。修改时默认会先安全等待当前桌面事务结束并暂停监听。
- **参数**：
  - `profile_id` *(string, 可选)*：要绑定的 YoBot 智能体 ID
  - `group_reply_mode` *(enum: `"mention_only"` | `"all"` | `"off"`, 可选)*：群聊自动回复策略（默认 `"mention_only"` 仅被 `@` 时回复且忽略 `@所有人`）
  - `transfer_phrases` *(string[], 可选)*：转人工触发话术，最多 3 条，单条 ≤ 200 字，传 `[]` 关闭
  - `vision_max_requests_per_hour` *(integer, 可选, 0..1000)*：V2 视觉辅助每小时上限，`0` 为关闭视觉辅助仅跑本地快路径
  - `restart_auto_reply` *(boolean, 可选, 默认 `false`)*：保存成功后是否自动重新启动自动回复监听
- **示例**：
  ```json
  {
    "profile_id": "sales",
    "group_reply_mode": "mention_only",
    "transfer_phrases": ["为您转人工处理", "稍后由专人联系您"],
    "vision_max_requests_per_hour": 100,
    "restart_auto_reply": true
  }
  ```

---

## 二、自动回复总控与转人工挂起管理（5 个）

### 5. `wecom_start_auto_reply`
开启企微 7×24 自动回复监听。启动时会以当前可见聊天建立基线，仅接待新到达的客户消息，不会重复回复旧消息。
- **参数**：
  - `profile_id` *(string, 可选)*：启动前同步绑定到指定 YoBot 智能体（一步完成绑定 + 开启）
- **返回**：`{ ok, already_running, profile_id, worker_state, auto_reply_requested, message }`

### 6. `wecom_stop_auto_reply`
关闭 / 暂停企微自动回复监听，安全收尾当前桌面动作后停止。
- **参数**：无
- **返回**：`{ ok, was_active, worker_state, auto_reply_active, message }`

### 7. `wecom_list_suspended_sessions`
查看当前所有已转人工挂起（AI 暂停回复）的会话列表，以及处于发送待核对（`待核对`）阻塞态的会话列表。
- **参数**：无
- **返回**：`{ ok, suspended_sessions, suspended_count, blocked_review_sessions, blocked_count }`

### 8. `wecom_suspend_session`
手动将指定会话挂起交给人工处理（AI 停止回复该会话，不影响其他会话；桌面端「挂起」Tab 实时可见）。
- **参数**：
  - `target` *(string, 必填)*：`conversation_id` 或准确会话名称
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*：同名消歧
- **返回**：`{ ok, already_suspended, handoff_id, conversation_id, title }`

### 9. `wecom_resume_session`
将已挂起的会话恢复为 AI 自动接待（对应桌面端「恢复接待」）。核验当前会话后仅接待恢复之后的新消息。
- **参数**：
  - `target` *(string, 必填)*：`handoff_id`（优先推荐）、`conversation_id` 或会话名称
- **返回**：`{ ok, handoff_id, title }`

---

## 三、实时会话扫描、窗口读消息与主动发送（6 个）

### 10. `wecom_list_live_sessions`
通过纯内存截屏扫描企微桌面端当前可见的会话列表（不抢焦点、不动鼠标，自动过滤官方推送号）。
- **参数**：
  - `unread_only` *(boolean, 可选, 默认 `false`)*：仅返回带红点未读的会话
  - `limit` *(integer, 可选, 1..50, 默认 25)*
- **返回示例**：
  ```json
  {
    "ok": true,
    "nav_expanded": false,
    "has_active_chat": true,
    "sessions": [
      {
        "conversation_id": "v2_...",
        "title": "Alex@微信",
        "display_name": "Alex",
        "kind": "direct",
        "friend_source": "wechat",
        "unread": true,
        "mentioned_me": false,
        "selected": true,
        "summary": "在吗？报价多少",
        "time": "10:30",
        "reply_state": "已识别"
      }
    ],
    "total": 1
  }
  ```

### 11. `wecom_read_chat_messages`
读取企微指定会话的当前可见聊天消息快照。
- **参数**：
  - `target` *(string, 必填)*：传 `"current"` 可零点击直接读当前窗口，或传准确会话名称 / `conversation_id`
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*：同名消歧（如 `Alex` vs `Alex@微信`）
  - `tail_count` *(integer, 可选, 1..20, 默认 12)*
- **关键返回字段**：
  - `conversation_id`, `verified_title`, `kind`, `friend_source`
  - `at_latest`：布尔，当前是否处于最新消息底部
  - `has_user_draft`：布尔，企微输入框是否存在未发送人工草稿
  - `latest_sender`：`"customer"` | `"self"` | `"none"`
  - `tail_fingerprint`：底部消息指纹，可传入 `wecom_send_message.expected_tail_fingerprint` 做防竞态校验
  - `messages`：`[{ index, direction, side, kind, text, has_red_exclamation }]`

### 12. `wecom_send_message`
向企微指定外部 `@微信` 客户、企微好友或群聊发送纯文本消息。内置标题 + `@微信` 强核验、人工草稿保护、人工键鼠让权、幂等防重与视觉回执确认。
- **参数**：
  - `target` *(string, 必填)*：`"current"`、准确会话名称或 `conversation_id`
  - `message` *(string, 必填)*：要发送的纯文本内容（非空）
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*：同名时务必传入
  - `expected_tail_fingerprint` *(string, 可选)*：若发前出现新消息导致指纹变化，返回 `blocked_context_changed` 阻断发送
  - `idempotency_key` *(string, 可选)*：自定义幂等键，同 key 重试不会重复发送
- **典型返回**：
  - 成功：`{ ok: true, status: "sent", delivery_state: "sent", receipt_verified: true, work_id, conversation_id, verified_title }`
  - 幂等命中：`{ ok: true/false, duplicate_prevented: true, status, idempotency_key, previous_result }`
  - 回执未确认：`{ ok: false, status: "audit_pending", delivery_state: "unknown", receipt_verified: false, retryable: false }`（**严禁重发，先核对窗口**）

### 12b. `wecom_send_target_message`（推荐：跨屏自动搜索定位 + 类型强核验主动发消息）
通过底层 `chat_with` 状态机（先在当前可见会话列表匹配，未见则模拟人工 `Ctrl+F` 搜索并解析弹窗结果），切换到指定类型的目标会话并经二次标题与类型强核验通过后主动发送纯文本消息。
- **参数**：
  - `target` *(string, **必填**)*：目标会话准确名称、备注名或 `conversation_id`（不支持 `"current"`）
  - `target_type` *(enum: `"wechat"` | `"wecom"` | `"group"`, **必填**)*：目标会话类型——`"wechat"`=个微外部好友（`@微信`），`"wecom"`=企微联系人（同事或外部企微），`"group"`=群聊。可见列表、搜索弹窗与切换后二次校验均强制校验此类型
  - `message` *(string, **必填**)*：要发送的纯文本内容（非空）
  - `idempotency_key` *(string, 可选)*：自定义幂等键，同 key 重试不会重复发送
- **典型返回**：
  - 成功：`{ ok: true, status: "sent", delivery_state: "sent", receipt_verified: true, work_id, conversation_id, verified_title, target_type, switched_via: "current" | "visible_list" | "search" }`
  - 未找到 / 类型不符 / 候选歧义：`{ ok: false, code: "not_found" | "blocked_type_mismatch" | "blocked_ambiguous_target" | "blocked_target_mismatch", target, target_type, candidates? }`

### 13. `wecom_send_file`
向企微指定客户或群聊发送本机图片、视频或文档（PDF/Word/Excel/TXT 等），可选附带说明文字。
- **参数**：
  - `target` *(string, 必填)*：`"current"`、准确会话名称或 `conversation_id`
  - `file_path` *(string, 必填)*：企微所在电脑上真实存在的绝对路径（图片 ≤ 20MB，视频/文档 ≤ 100MB）
  - `message` *(string, 可选)*：文件确认发送后追加发送的说明文字
  - `media_kind` *(enum: `"auto"` | `"image"` | `"video"` | `"file"`, 默认 `"auto"`)*
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*
  - `idempotency_key` *(string, 可选)*：防重幂等键
- **返回**：`{ ok, status, delivery_state, receipt_verified, media_kind, file_name, caption_status, work_id, conversation_id, verified_title }`

### 13b. `wecom_send_target_file`（推荐：跨屏自动搜索定位 + 类型强核验主动发文件）
通过底层 `chat_with` 状态机（先匹配可见会话列表，未见则模拟人工 `Ctrl+F` 搜索并解析弹窗结果），切换到指定类型的目标会话并经二次标题与类型强核验通过后，发送企微所在电脑上的真实本机文件（图片/视频/文档等），可选附带说明文字。
- **参数**：
  - `target` *(string, **必填**)*：目标会话准确名称、备注名或 `conversation_id`（不支持 `"current"`）
  - `target_type` *(enum: `"wechat"` | `"wecom"` | `"group"`, **必填**)*：目标会话类型——`"wechat"`=个微外部好友（`@微信`），`"wecom"`=企微联系人，`"group"`=群聊
  - `file_path` *(string, **必填**)*：本机真实存在的绝对路径（图片 ≤ 20MB，视频/文档 ≤ 100MB；发前毫秒级预检，路径无效不会触碰企微窗口）
  - `message` *(string, 可选)*：文件确认发出后紧接着自动发送的说明文字（附言）
  - `media_kind` *(enum: `"auto"` | `"image"` | `"video"` | `"file"`, 可选, 默认 `"auto"`)*
  - `idempotency_key` *(string, 可选)*：自定义幂等防重键，防重试重复发文件
- **典型返回**：
  - 成功：`{ ok: true, status: "sent", delivery_state: "sent", receipt_verified: true, media_kind, file_name, caption_status, work_id, conversation_id, verified_title, target_type, switched_via: "current" | "visible_list" | "search" }`
  - 校验/定位阻断：`{ ok: false, code: "invalid_media:..." | "not_found" | "blocked_type_mismatch" | "blocked_ambiguous_target" | "blocked_target_mismatch", ... }`

---

## 四、客户与群聊通讯录管理（5 个，纯本地 SQLite）

### 14. `wecom_list_contacts`
查询本地已沉淀的客户与群聊通讯录（不触碰企微窗口）。
- **参数**：
  - `source_filter` *(enum: `""` | `"wechat"` | `"wecom"` | `"group"`, 可选)*
  - `tag` *(string, 可选)*：按企微标签或本地自定义标签筛选
  - `query` *(string, 可选)*：按昵称、备注、电话、公司、本地备注模糊检索
  - `limit` *(integer, 可选, 1..300, 默认 100)*
- **返回**：`{ ok, contacts, total, tags }`

### 15. `wecom_list_contact_tags`
查询所有企微原生标签与本地自定义标签及关联客户数。
- **参数**：无
- **返回**：`{ ok, tags: [{ tag, count }], total }`

### 16. `wecom_get_contact_detail`
查看单个客户或群聊的完整档案与最近 30 条记录。
- **参数**：
  - `contact_id` *(string, 可选)*：联系人 UUID（优先推荐）
  - `target` *(string, 可选)*：未传 `contact_id` 时按名称/备注匹配
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*：配合 `target` 消歧
- **返回**：`{ ok, contact, messages }`

### 17. `wecom_update_contact`
更新客户本地运营字段（自定义标签、本地备注、单会话自动回复策略）。
- **参数**：
  - `contact_id` *(string, 必填)*
  - `local_tags` *(string[], 可选)*：覆盖写入本地自定义标签（最多 20 个，刷新企微资料卡不会覆盖）
  - `local_note` *(string, 可选)*：本地跟进备注（最多 500 字）
  - `auto_reply_mode` *(enum: `"follow_global"` | `"muted"`, 可选)*：设为 `"muted"` 可单会话永久静音
- **返回**：`{ ok, contact }`

### 18. `wecom_refresh_contact_profile`
标记指定单聊客户在下次进入其聊天窗口时重新补采企微个人资料卡（刷新企微标签、原昵称、企业、手机号、添加时间与来源）。
- **参数**：
  - `contact_id` *(string, 必填)*
- **返回**：`{ ok, contact_id, message }`

---

## 五、本地聊天记录查询与复盘总结（2 个）

### 19. `wecom_list_history_sessions`
按最近活跃时间倒序查询本地已采集保存消息的会话列表。
- **参数**：
  - `source_filter` *(enum: `""` | `"wechat"` | `"wecom"` | `"group"`, 可选)*
  - `query` *(string, 可选)*
  - `limit` *(integer, 可选, 1..200, 默认 50)*
- **返回**：`{ ok, sessions: [{ contact_id, conversation_id, display_title, kind, friend_source, message_count, replied_count, last_summary, last_seen_at, last_reply_at, auto_reply_mode }], total }`

### 20. `wecom_get_session_messages`
读取指定客户或群聊运行期间本地留存的聊天记录（不回抓接入前历史），供 Agent 做客户需求总结与待办提取。
- **参数**：
  - `contact_id` *(string, 可选)*
  - `target` *(string, 可选)*
  - `source` *(enum: `"wechat"` | `"wecom"` | `"group"`, 可选)*
  - `limit` *(integer, 可选, 1..200, 默认 50)*
- **返回**：`{ ok, contact_id, conversation_id, display_title, kind, friend_source, messages, total }`

---

## 六、典型组合调用示例

1. **检查并一步开启自动回复**：
   `wecom_get_status` → `wecom_list_agent_profiles` → `wecom_start_auto_reply(profile_id="sales")`
2. **巡检未读外部微信客户并带防竞态指纹回复**：
   `wecom_list_live_sessions(unread_only=true)` → `wecom_read_chat_messages(target="Alex", source="wechat")` → 向用户确认回复内容 → `wecom_send_message(target="Alex", source="wechat", message="...", expected_tail_fingerprint="<fp>", idempotency_key="reply-20261223-01")`
3. **每日销售复盘并沉淀本地 CRM**：
   `wecom_list_history_sessions(source_filter="wechat")` → 逐个调用 `wecom_get_session_messages(contact_id=...)` → 归纳意向等级 → `wecom_update_contact(contact_id=..., local_tags=["高意向"], local_note="本周五复访报价")`

---

## 七、常见错误码与处置建议

| 错误码 / 状态 | 含义 | Agent 推荐处理 |
|---|---|---|
| `gate_agent` | 本机未检测到运行中的 YoBot | 提示用户先启动并登录 YoBot，随后调用 `wecom_refresh_connection` |
| `entitlement_expired` / `gate_unauthorized` | 未开通企微权限或试用已过期 | 提示用户在 YoBot 刷新授权或联系客服开通 |
| `desktop_busy` | 企微桌面正在执行自动回复或其他发送操作 | 间隔 2–3 秒重试 |
| `human_input_preempted` | 检测到用户正在操作键鼠 | 立刻让权，告知用户等操作空闲后再发 |
| `blocked_user_draft` | 企微输入框已有未发送人工草稿 | 绝不覆盖，请用户先处理输入框草稿 |
| `blocked_ambiguous_target` | 会话列表存在同名候选（如 `Alex` 与 `Alex@微信`） | 展示 `candidates` 请用户确认 `source` 或 `conversation_id` |
| `blocked_context_changed` | 发送前该会话出现新消息，与 `expected_tail_fingerprint` 不符 | 先调用 `wecom_read_chat_messages` 读取新消息再决定是否回复 |
| `audit_pending` | 已提交发送但视觉回执未能明确确认 | **禁止重发**，先调用 `wecom_read_chat_messages` 核实窗口或请用户确认 |
| `workspace_obscured` / `no_active_chat_open` | 企微窗口被弹窗遮挡或停留在右侧空白欢迎页 | 提示用户保持企微主窗口可见并切到消息页，或传入具体 `target` |
| `invalid_media:*` | 文件不存在、不是绝对路径或超大小限制 | 核实该文件确实位于企微所在 Windows 本机且路径无误 |
