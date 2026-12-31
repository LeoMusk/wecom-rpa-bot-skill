---
name: wecom-rpa-bot
description: Connect an AI Agent (Codex, Claude Code, WorkBuddy, OpenClaw, QClaw, Cursor, etc.) to local Windows Enterprise WeCom (企业微信) desktop RPA via YokoWeCom (企微AI销冠) + YoBot over localhost Streamable-HTTP MCP (22 tools at http://127.0.0.1:9933/mcp; zero Hook, zero DB read, supports external @微信 customers and groups, full 7x24 auto-reply control, search-based chat_with proactive text & file messaging, CRM contacts, and local chat history). Use for self-service MCP installation, pairing, controlling auto-reply, reading/sending WeCom chats, or managing WeCom customer records.
---

# 企微AI销冠 MCP Skill (`wecom-rpa-bot-skill` · v1.0)

Official Enterprise WeCom (企业微信) desktop RPA MCP skill by **[YoBot](https://yobot.yokoagi.com) ([YokoAI](https://www.yokoagi.com))**.
Turns any MCP-capable host (Codex / Claude Code / WorkBuddy / OpenClaw / QClaw / Cursor …) into a safe, controlled Enterprise WeCom operator backed by **YokoWeCom (`YokoWeCom.exe`) + YoBot** over localhost `http://127.0.0.1:9933/mcp` (zero Hook, zero WeCom DB read, zero memory injection, zero private protocol; runtime-only local history capture; human confirmation recommended before sensitive sends).

> **什么时候用本 Skill，而不是企微官方 API / `wecom-cli`？**
> - 需要操作 **外部 `@微信` 客户单聊 / 外部客户群**，或没有企微管理员自建应用权限时 → **用本 Skill**。
> - 需要通过自然语言开关 **7×24 AI 自动回复**、切换 YoBot 客服智能体、管理转人工挂起与本地客户通讯录时 → **用本 Skill**。
> - 完整 22 个工具清单、参数、调用示例与错误码见 [MCP 工具接口文档](references/mcp-tools.md)。

---

## 心智模型（Agent 执行前务必先理解）

1. **单进程三门面**：用户安装并打开「企微AI销冠（`YokoWeCom.exe`）」后，它在用户交互桌面（Windows Session 1）常驻端口 **9933**，同时提供：
   - **极简无边框桌面窗口**：顶部胶囊实时展示运行态，中间扁平列表查看会话/通讯录/挂起，底部一键启停与切换智能体/群 `@` 策略，右上角 **⚙ 设置 → 本地 MCP 接入** 可一键复制配置或重置令牌
   - **`http://127.0.0.1:9933/mcp`**：标准 Streamable-HTTP **MCP 端点**（主通道，Bearer Token 鉴权，暴露 **22 个**工具）
   - **`http://127.0.0.1:9933/api/health`** 与 **`/api/mcp/token`**：REST 辅助端点（仅用于本 Skill 的安装探测、就绪轮询与自动拉取本地配对令牌）
2. **v1.0 与 YoBot 协同**：鉴权（签名 `features.wecom` 企微授权）与自动回复 AI 客服智能体直接复用本机正在运行的 [YoBot](https://yobot.yokoagi.com)，无需再申请单独的激活码。
3. **Agent 绝不要自己 `spawn` 安装器或 `YokoWeCom.exe`**：沙箱/后台子进程会继承会话隔离或权限隔离，看不见用户的企业微信桌面窗口（Windows Session 1 / UIPI 边界）。安装器与桌面程序**必须由用户本人双击启动**，Agent 始终只做 `127.0.0.1:9933` 的网络客户端。
4. **端口与个微隔离**：企微固定端口 **9933**，个微 `wechat-rpa-bot-skill` 固定端口 **9922**，可同机同宿主并存互不冲突。
5. **保持窗口开启**：当前版本本地 MCP 随「企微AI销冠」窗口运行——**可点击右上角 `—` 最小化到任务栏，请勿确认退出窗口**（点击 `×` 会弹出「是否确认退出服务？」二次确认防误触；确认退出会停止本地 MCP，重新双击桌面图标「企微AI销冠」2 秒恢复）。

---

## 0. 端到端自助接入流程总览

```text
先探活 127.0.0.1:9933/api/health
  ├─ 已有 wecom_* MCP 工具可用 ──────────────────────────▶ 直接跳到 §4 执行业务
  ├─ 本地 9933 已响应但宿主未配 MCP ─────────────────────▶ 直接跳到 §3 取令牌并写配置
  └─ 本地 9933 无响应 ──▶ §1 核对前提 + 代下载安装器 ──▶ 用户双击安装并打开「企微AI销冠」
                          ──▶ §2 轮询 /api/health 至就绪 ──▶ §3 取令牌写配置 + 重载宿主
                          ──▶ §4 wecom_get_status 验活 ──▶ 使用 22 个企微 MCP 工具
```

---

## 1. 环境核对与安装器引导（仅当本地 9933 无响应时执行）

> **⚠️ 这一步由用户本人双击运行安装器，不是自动静默安装。**
> 请先一次性清楚告知用户：「企微自动化需要在您本机安装并运行桌面程序 **企微AI销冠（YokoWeCom）**，单用户目录安装、无需管理员提权弹窗。我可以先把安装器下载到您的下载目录，请您双击完成安装并打开软件。」

### 1.1 前置环境确认
1. **操作系统**：Windows 10 / 11（64 位，需 Microsoft Edge WebView2 运行时；Win11 已内置，缺失时安装器会自动提示并打开微软官方下载页）。
2. **企业微信桌面端**：支持 **4.1.x 与最新 5.0+** 客户端，已登录目标企微账号，且外观设为 **浅色（亮色）模式**（深色模式会降低本地视觉识别稳定度）。
3. **YoBot 客户端**：已从 [YoBot 官网](https://yobot.yokoagi.com) 安装并登录，确认已开通 **企微权限（`features.wecom`）**，且已在 YoBot 中配置好至少一个客服 AI 智能体。

### 1.2 下载并运行官方安装器 `YokoWeCom-setup.exe`
- **永久最新版直链**：<https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe>
- Agent 可代下载到用户 `Downloads` 目录（**下载后请用户亲自双击运行，Agent 不要自己执行 exe**）：

  - **Windows PowerShell**：
    ```powershell
    Invoke-WebRequest -Uri "https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe" -OutFile "$env:USERPROFILE\Downloads\YokoWeCom-setup.exe"
    ```
  - **Git Bash / curl.exe**：
    ```bash
    curl.exe -L -o "$USERPROFILE/Downloads/YokoWeCom-setup.exe" "https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe"
    ```

- 安装说明（告知用户）：
  1. 双击 `Downloads\YokoWeCom-setup.exe` → **无需 UAC 管理员确认**，自动装到 `%LOCALAPPDATA%\Programs\YokoWeCom\`，并创建桌面与开始菜单图标 **「企微AI销冠」**。
  2. 安装完成页默认勾选「启动企微AI销冠」，点击 Finish 即自动打开软件并在 `127.0.0.1:9933` 启动本地 MCP 服务（即使暂未开启自动回复开关，MCP 服务也已在线）。
  3. 告知用户：**「打开软件后无需回复我，我会自动检测到本地服务就绪并继续配对。」**

---

## 2. 检测本地 MCP 服务就绪（轮询健康检查）

> **Windows PowerShell 注意**：PowerShell 中 `curl` 是 `Invoke-WebRequest` 的别名，**不要**在 PowerShell 里写 `curl --noproxy`，请务必使用 **`curl.exe`** 或 **`Invoke-RestMethod`**，且本地地址绕过系统代理。

- **Windows PowerShell**：
  ```powershell
  curl.exe --noproxy '*' -s http://127.0.0.1:9933/api/health
  ```
- **Git Bash / Linux / macOS 风格 Shell**：
  ```bash
  curl --noproxy '*' -s http://127.0.0.1:9933/api/health
  ```

装完安装器后通常 2–5 秒即可响应；Agent 可每 ~3 秒轮询一次，最长 ~2 分钟。若始终无响应，提示用户双击桌面图标 **「企微AI销冠」** 启动窗口。

成功响应示例：
```json
{
  "ok": true,
  "status": "ok",
  "service": "wecom-rpa-mcp",
  "version": "0.2.0-beta.20",
  "toolset_version": "1.0",
  "mcp_enabled": true,
  "endpoint": "http://127.0.0.1:9933/mcp",
  "gate": "home",
  "yobot_connected": true,
  "auto_reply_active": false,
  "current_profile_id": "sales"
}
```

### 根据 `gate` 字段判断当前状态
| `gate` 值 | 含义 | Agent 引导动作 |
|---|---|---|
| `"home"` | YoBot 已连接且企微授权有效 | 全部 22 个工具立即可用，继续 §3 |
| `"checking"` | 刚启动正在探测 YoBot 与授权 | 等 2–3 秒再查一次 |
| `"agent"` | 本机未检测到运行中的 YoBot | 提示用户先启动并登录 [YoBot](https://yobot.yokoagi.com)；**仍可先完成 §3 MCP 配置** |
| `"unauthorized"` | 账号未开通企微权限（`features.wecom`） | 提示用户在 YoBot 刷新授权或扫码联系客服开通；**仍可先完成 §3 MCP 配置** |
| `"expired"` | 企微试用/授权已过期 | 提示用户在 YoBot 续费或联系客服延期后刷新授权 |
| `"error"` | 授权校验暂时不可用 | 提示用户检查网络与 YoBot 状态，接入后调用 `wecom_refresh_connection` |

---

## 3. 获取本地配对令牌并配置宿主 MCP

本地配对令牌随机生成并保存在 `%LOCALAPPDATA%\YokoWeCom\mcp_token.dat`（前缀 `yoko_wecom_mcp_`），**不是** YoBot 凭据或激活码，可随时在设置页「重置令牌」轮换。**即使 `gate != "home"` 也能先取令牌完成宿主装配。**

### 3.1 获取端点与令牌（二选一）

- **方式 A（推荐，Agent 自动拉取）**：
  - **Windows PowerShell**：
    ```powershell
    curl.exe --noproxy '*' -s -H "X-API-Key: yoko_test" http://127.0.0.1:9933/api/mcp/token
    ```
  - **Git Bash**：
    ```bash
    curl --noproxy '*' -s -H "X-API-Key: yoko_test" http://127.0.0.1:9933/api/mcp/token
    ```
  返回示例：
  ```json
  {
    "success": true,
    "endpoint": "http://127.0.0.1:9933/mcp",
    "token": "yoko_wecom_mcp_xxxxxxxxxxxxxxxx",
    "server_name": "wecom-rpa-mcp",
    "transport": "streamable-http",
    "auth_header": "Authorization: Bearer yoko_wecom_mcp_xxxxxxxxxxxxxxxx",
    "toolset_version": "1.0",
    "tool_count": 22
  }
  ```

- **方式 B（用户手动一键复制）**：
  提示用户在「企微AI销冠」窗口点右上角 **⚙ 设置 → 本地 MCP 接入**，直接点 **「复制 Codex 配置」** 或 **「复制通用配置」**。

### 3.2 按宿主写入配置（务必保留宿主已有的其他 MCP 服务）

- **Codex (`%USERPROFILE%\.codex\config.toml` 或 `~/.codex/config.toml`)**：
  ```toml
  [mcp_servers."wecom-rpa-mcp"]
  url = "http://127.0.0.1:9933/mcp"
  http_headers = { Authorization = "Bearer <token>" }
  ```

- **Claude Code CLI（命令行一键添加）**：
  ```bash
  claude mcp add --transport http wecom-rpa-mcp http://127.0.0.1:9933/mcp --header "Authorization: Bearer <token>"
  ```
  或写入 `.mcp.json` / `~/.claude.json`：
  ```json
  {
    "mcpServers": {
      "wecom-rpa-mcp": {
        "type": "http",
        "url": "http://127.0.0.1:9933/mcp",
        "headers": {
          "Authorization": "Bearer <token>"
        }
      }
    }
  }
  ```

- **WorkBuddy / OpenClaw / QClaw / Cursor / 通用 Streamable-HTTP 宿主 (`mcp.json`)**：
  ```json
  {
    "mcpServers": {
      "wecom-rpa-mcp": {
        "type": "streamableHttp",
        "url": "http://127.0.0.1:9933/mcp",
        "headers": {
          "Authorization": "Bearer <token>"
        }
      }
    }
  }
  ```
  > 提示：服务端同时兼容 `Authorization: Bearer <token>` 与 `X-Yoko-Token: <token>` 请求头；若宿主只支持其中一种，按宿主规范填写即可。

### 3.3 重载宿主并确认工具注册
保存配置后提示用户 **重启/重载宿主（或新开一个会话）**，确认 `tools/list` 中已注册全部 **22 个** `wecom_*` 工具。

---

## 4. 验活与高频业务工作流

完整 22 个工具参数与返回字段请按需阅读 [MCP 工具接口文档](references/mcp-tools.md)。

### 4.1 首次验活
1. 调用 `wecom_get_status`，确认：
   - `gate == "home"` 且 `yobot_connected == true`（若不是，按 §2 提示用户启动 YoBot 或刷新授权，然后调 `wecom_refresh_connection`）；
   - `wecom_window.online == true`（若为 `false`，请用户打开并登录企业微信桌面端）。
2. 调用 `wecom_list_agent_profiles` 查看当前可选的 YoBot 客服智能体列表。

### 4.2 控制 7×24 自动回复、群聊 `@` 策略与转人工挂起（核心能力）
- **开启自动回复**：调用 `wecom_start_auto_reply`（可直接传 `profile_id` 一步完成绑定并启动；启动时会对列表所有已读会话与历史/跨天消息建立基线，**绝不回溯补回启动前或昨天的旧消息**）。
- **关闭自动回复**：调用 `wecom_stop_auto_reply`（等待当前单步桌面动作安全收尾后停止）。
- **群聊被 `@` 才回复（默认开启）与配置修改**：调用 `wecom_update_settings` 调整绑定智能体、**`group_reply_mode`**（`"mention_only"` 默认仅被 `@` 时回复且自动忽略 `@所有人` / `"all"` 回复群内全部新消息 / `"off"` 仅回复单聊）、转人工话术（最多 3 条）或 V2 视觉配额（0–1000/小时），传 `restart_auto_reply: true` 可改完自动重启监听。
  - **跨企业自适应账号识别**：群聊出现 `@` 时按需自动识别当前登录企微用户名并缓存（可在 `wecom_get_status` 的 `self_names` 中查看），切换企业时自动失效刷新，同时自动剥离正文中的 `@己方` 并正确归属发言群成员昵称，避免 AI 把己方账号误认成客户。
- **临时转人工挂起**：调用 `wecom_suspend_session(target=..., source=...)` 暂停 AI 回复该会话；人工处理完调用 `wecom_resume_session(target=...)` 恢复 AI 接待。
- **单会话永久免打扰**：先查 `contact_id`，调用 `wecom_update_contact(contact_id=..., auto_reply_mode="muted")`。

### 4.3 扫描未读、读取上下文与带护栏主动发送
1. 调用 `wecom_list_live_sessions(unread_only=true)` 零点击扫描当前未读客户与群聊（返回字段含 `mentioned_me` 标识是否有人 `@我`）。
2. 调用 `wecom_read_chat_messages(target=..., source=...)` 读取消息并记下 `tail_fingerprint` 与 `has_user_draft`。
3. **发前向用户确认**目标客户（注意明确区分外部 `@微信` 客户 `source="wechat"` 与内部企微同事 `source="wecom"`）及发送内容。
4. 调用 `wecom_send_target_message` / `wecom_send_target_file`（推荐：按名称 + 必填 `target_type` 自动搜索切换并核验后主动发文字或本机文件）、`wecom_send_message` 或 `wecom_send_file`：
   - 跨屏主动触达指定客户或群聊优先用 `wecom_send_target_message`（发文字）或 `wecom_send_target_file`（发图片/视频/文档，可选附带 `message` 说明文字）；两者均强制要求 `target_type="wechat"|"wecom"|"group"` 并通过 `chat_with` 先匹配可见列表、未见则自动按 `Ctrl+F` 搜索并经二次标题+类型强核验后发送；
   - 同名联系人使用 `wecom_send_message` / `wecom_send_file` 时**务必传 `source`**（`"wechat"` / `"wecom"` / `"group"`）；
   - 回复特定上下文时传 `expected_tail_fingerprint` 防发前新消息插队；
   - 尽量传唯一 `idempotency_key` 防止网络/工具重试导致重复发送。

### 4.4 本地通讯录维护与每日复盘
- 调用 `wecom_list_contacts` / `wecom_list_contact_tags` / `wecom_get_contact_detail` 检索已沉淀客户（纯本地 SQLite，零桌面干扰）。
- 调用 `wecom_list_history_sessions` + `wecom_get_session_messages` 读取运行期间采集保存的聊天记录，总结意向客户、提取待办并调用 `wecom_update_contact` 回写本地标签与跟进备注。

---

## 5. 强制安全红线（Agent 必须遵守）

1. **发送前确认**：主动向客户或群聊发送文本/文件前，除非用户明确指令立即发送且目标与内容无歧义，否则先向用户展示目标（含微信/企微/群类型）与内容摘要并取得确认。
2. **`audit_pending` 严禁盲目重发**：若 `wecom_send_target_message` / `wecom_send_target_file` / `wecom_send_message` / `wecom_send_file` 返回 `status: "audit_pending"`（`delivery_state: "unknown"`），代表已提交发送但视觉回执暂未确认；**绝对禁止换一个 `idempotency_key` 重发**，必须先调用 `wecom_read_chat_messages` 核对窗口或请用户肉眼确认。
3. **人工优先**：返回 `blocked_user_draft`（输入框有未发送人工草稿）或 `human_input_preempted`（用户正在操作键鼠）时立即中止并如实告知用户，绝不清空或覆盖用户草稿。
4. **同名严格消歧**：返回 `blocked_ambiguous_target` 时，将 `candidates` 列表展示给用户，请用户确认 `source` 或 `conversation_id`。
5. **本机真实路径**：`wecom_send_target_file` / `wecom_send_file` 的 `file_path` 必须是企业微信所在 Windows 电脑上真实存在的绝对路径（图片 ≤ 20MB，视频/文档 ≤ 100MB），不能传云端/容器虚拟路径。

---

## 6. 生命周期、恢复、升级与卸载

| 场景 | 处理方式 |
|---|---|
| MCP 连接被拒（`127.0.0.1:9933` 不可达） | 引导用户双击桌面图标 **「企微AI销冠」** 打开窗口（打开后可最小化，**请勿点 `×` 关闭窗口**） |
| 桌面操作冲突（返回 `desktop_busy`） | 后台自动回复与 MCP 共用同一跨线程桌面锁，间隔 2–3 秒重试即可 |
| 令牌泄漏或重置后报 `401` | 在「企微AI销冠 → ⚙ 设置 → 本地 MCP 接入」点「重置令牌」或重新请求 `/api/mcp/token`，更新宿主配置并重载 |
| 升级到新版本 | 重新下载并双击运行最新版 `YokoWeCom-setup.exe`（安装器会自动关闭旧运行实例并覆盖升级，保留原有设置、通讯录与聊天记录） |
| 彻底停止或卸载 | 关闭「企微AI销冠」窗口即停止 MCP 与自动回复；卸载走 Windows「设置 → 应用 → 卸载『企微AI销冠』」（用户数据默认保留在 `%LOCALAPPDATA%\YokoWeCom\`）。**切勿在沙箱中尝试 `taskkill`** |

---

## 7. 维护备注

- **无主动推送**：v1.0 不向宿主推送实时事件；状态与未读消息按需通过 `wecom_get_status` / `wecom_list_live_sessions` 查询，7×24 实时接待由「企微AI销冠」内置 V2 运行时自动完成。
- **两套鉴权勿混淆**：`X-API-Key: yoko_test` 仅用于 setup 阶段请求 `GET /api/mcp/token`；正式调用 `POST /mcp` 必须使用获取到的 `Bearer yoko_wecom_mcp_...` 令牌。
- **个微与企微双端协同**：如需同时接入个人微信桌面端，请搭配 **[wechat-rpa-bot-skill](https://github.com/LeoMusk/wechat-rpa-bot-skill)**（监听端口 `9922`，与本技能的 `9933` 端口完全独立）。
