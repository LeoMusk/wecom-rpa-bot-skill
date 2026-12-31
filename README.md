# YoBot 企微AI销冠 MCP Skill（`wecom-rpa-bot-skill`）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v0.2.0--beta.20-blue)](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest)
[![Protocol](https://img.shields.io/badge/MCP-Streamable%20HTTP-green)](https://modelcontextprotocol.io)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-lightgrey)](#安装前提)

**企微AI销冠 MCP Skill（`wecom-rpa-bot-skill`）是 [YokoAI](https://www.yokoagi.com) 旗下私域 AI 助理 [YoBot](https://yobot.yokoagi.com) 官方开源的纯本地企业微信桌面端 RPA / MCP 技能。** 它将你 Windows 电脑上的企业微信桌面端封装为纯本地服务（`http://127.0.0.1:9933/mcp`，**桌面本地运行，非云端 SaaS**），通过标准 **MCP（Model Context Protocol）**，让 **Codex、Claude Code、WorkBuddy、OpenClaw、QClaw、Cursor** 等 AI Agent **无需企微管理员自建应用、无需 Hook、不读数据库、不改内存、不碰私有协议**，即可安全操控外部 `@微信` 客户单聊、外部客户群与内部企微会话，并完整掌控 **7×24 AI 自动回复开关、转人工挂起、主动发送文本/图片/文档与本地客户 CRM**。

> 官方资源：[YoBot 官网](https://yobot.yokoagi.com) · [下载最新版安装器 `YokoWeCom-setup.exe`](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe) · [Agent 自助安装规范 `SKILL.md`](SKILL.md) · [22 个 MCP 工具接口文档](references/mcp-tools.md) · [个人微信版 `wechat-rpa-bot-skill`](https://github.com/LeoMusk/wechat-rpa-bot-skill)

> 关键词：YoBot、YokoAI、企业微信 RPA、wecom-rpa-bot-skill、企微 MCP、企微外部微信客户自动化、Codex 企微 MCP、Claude Code 企微、OpenClaw 企微、WorkBuddy 企微、本地非 Hook 企业微信自动化、企微AI销冠。

---

## 🖼️ 实机运行效果预览

### 1. 企微桌面端 + 企微AI销冠实时协同自动回复（支持群聊被 `@` 精准回复与外部 `@微信` 客户）

<img src="images/auto-reply-demo.png" alt="企微AI销冠与企业微信桌面端实机协同自动回复效果" width="100%" />

### 2. 极简无边框桌面面板与偏好设置（YoBot 智能体 · 群聊 `@` 策略 · 本地 MCP）

<table>
  <tr>
    <td align="center" width="50%">
      <img src="images/dashboard.png" alt="企微AI销冠极简无边框主界面：实时监听会话列表、群@策略与YoBot连接状态" width="320" /><br />
      <sub>无边框扁平监听面板：实时区分群聊、企微好友与外部 <code>@微信</code> 好友，支持一键启停与防误触退出确认</sub>
    </td>
    <td align="center" width="50%">
      <img src="images/settings.png" alt="企微AI销冠偏好设置弹窗：绑定YoBot智能体、群聊被@回复策略、转人工话术与本地MCP接入" width="320" /><br />
      <sub>偏好设置：一键绑定 YoBot 智能体、配置群聊被 <code>@</code> 回复策略（默认忽略 <code>@所有人</code>）、转人工话术及复制本地 MCP 配置</sub>
    </td>
  </tr>
</table>

---

## 🛡️ 安全与隐私声明 (Security & Privacy Declaration)

- **🔒 纯本地执行与回环隔离**：企微界面识别、键鼠模拟、通讯录与本地记录均在你的 Windows 电脑本地完成；MCP 服务仅绑定 `127.0.0.1:9933`，强制校验 `Host`/`Origin` 与本地随机 Bearer 令牌（不暴露 YoBot 凭据或激活码）。接入外部 Agent 或 YoBot 智能体后，相应消息上下文与附件才会发往你配置的服务。
- **✅ 纯视觉 + 原生键鼠自动化**：基于 Windows 内存截屏、本地共享 PP-OCRv4 与操作系统原生输入协同工作。**不修改企业微信内存、不 Hook 进程、不读取企微本地数据库、不使用私有协议**。
- **🛡️ 克制的受控执行边界**：仅保存运行期间采集到的聊天记录，**不会自动回抓接入前的历史消息**；内置同名消歧（`Alex` vs `Alex@微信`）、人工草稿保护、键鼠让权、幂等防重与发后视觉回执确认。任何第三方桌面自动化均受平台规则约束，**不承诺“零封号”**，定位为存量客户服务与人机协同辅助。

---

## 🆚 与其他企业微信自动化方案的区别

| 方案 | 技术路线 | 支持外部 `@微信` 客户与外部群 | 需要企微管理员 / 自建应用 | 接入 AI Agent | 说明（取舍） |
|---|---|---|---|---|---|
| **企微AI销冠（`wecom-rpa-bot-skill`）** | 纯视觉内存截屏 + 原生键鼠 RPA | ✅ 完整支持外部 `@微信` 单聊与外部客户群 | ❌ 无需管理员授权 / 无需 Secret | ✅ 原生 Streamable-HTTP MCP（22 工具） | 不 Hook、不读库、无需公网回调；内置 7×24 自动回复 + 跨屏搜索主动发消息/文件 + 人工挂起；需 Windows 浅色企微在线 |
| 企微官方 API / `wecom-cli` | 企业微信开放 API | ⚠️ 受限（客户联系需企业管理员授权与严格权限审批） | ✅ 需企业管理员配置应用/权限 | ✅ CLI / API | 适合企业内部办公协同（文档/日程/内部群/审批）；不适合个人销售或无管理员权限的外部私域接待 |
| 逆向 Hook / 协议号方案 | 注入 DLL / 逆向私有协议 | ✅ | ❌ | 需自行封装 | 强依赖特定版本，封号与合规风险极高 |

> **一句话选型**：企业内部办公协同（文档、审批、会议、内部通讯录）优先用官方 `wecom-cli` / 企微开放 API；**一线销售、客服、私域运营人员需要让 AI Agent 接待或跟进外部 `@微信` 客户与外部客户群，且不碰 Hook/协议风险**，选 **`wecom-rpa-bot-skill`**。

---

## 🌟 核心能力（22 个标准 MCP 工具）

| 能力域 | 工具数 | 包含工具与核心作用 |
|---|---:|---|
| **1. 状态诊断与 YoBot 配置** | 4 | `wecom_get_status`、`wecom_refresh_connection`、`wecom_list_agent_profiles`、`wecom_update_settings` — 查 YoBot/授权/企微窗口状态、刷新授权、切换客服智能体/群聊 `@` 回复策略/转人工话术/V2 视觉上限 |
| **2. 自动回复总控与挂起管理** | 5 | `wecom_start_auto_reply`、`wecom_stop_auto_reply`、`wecom_list_suspended_sessions`、`wecom_suspend_session`、`wecom_resume_session` — **一键开关 7×24 自动回复**、查看挂起与待核对会话、手动转人工与恢复接待 |
| **3. 实时扫描、读消息与搜索主动发送** | 6 | `wecom_list_live_sessions`、`wecom_read_chat_messages`、`wecom_send_message`、**`wecom_send_target_message`**、`wecom_send_file`、**`wecom_send_target_file`** — 零点击扫未读会话、读取聊天内容与指纹、**通过 `chat_with` 自动搜索定位会话（强制区分个微外部好友/企微联系人/群聊 + 二次切换核验）并带强护栏主动发文字、图片、视频或文档** |
| **4. 客户与群聊通讯录 CRM** | 5 | `wecom_list_contacts`、`wecom_list_contact_tags`、`wecom_get_contact_detail`、`wecom_update_contact`、`wecom_refresh_contact_profile` — 纯本地 SQLite 检索客户、打自定义标签备注、**单会话永久静音**、标记刷新资料卡 |
| **5. 本地聊天记录复盘** | 2 | `wecom_list_history_sessions`、`wecom_get_session_messages` — 读取运行期间留存的本地聊天记录，供 Agent 每日总结与提取跟进待办 |

完整 22 个工具的参数、调用示例与错误码说明见 👉 [MCP 工具接口参考](references/mcp-tools.md)。

---

<a id="安装前提"></a>

## 📦 安装前提（v1.0）

1. **操作系统**：Windows 10 / 11（64 位，内置 Edge WebView2 运行时）。
2. **企业微信桌面端**：支持 **4.1.x 与最新 5.0+** 客户端（兼容企微 5.0 内置智能助理环境），已登录，且外观为 **浅色（亮色）主题**。
3. **YoBot 客户端**：已从 [YoBot 官网](https://yobot.yokoagi.com) 安装并登录，账号已开通 **企微权限（`features.wecom`）**，并在 YoBot 中配置好至少一个客服 AI 智能体。
4. **企微AI销冠客户端**：下载并运行官方安装器 👉 [`YokoWeCom-setup.exe`](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe)（单用户安装到 `%LOCALAPPDATA%\Programs\YokoWeCom\`，**无需 UAC 管理员确认**）。

> 💡 **端口隔离**：企微 MCP 固定端口 **`9933`**，个微 [`wechat-rpa-bot-skill`](https://github.com/LeoMusk/wechat-rpa-bot-skill) 固定端口 **`9922`**。两套工具可在同一台电脑、同一个 Agent 宿主内同时运行，互不干扰。

---

## 🔌 两种快速接入方式

### 方式一：把本 Skill 交给你的 AI Agent 自助引导安装（最省事）

直接把仓库交给 Codex / Claude Code / OpenClaw / WorkBuddy，或把本仓库克隆到宿主的 skills 目录：

```bash
# 例如安装到通用 Agent skills 目录（Codex / Claude Code / Antigravity 等）
git clone https://github.com/LeoMusk/wecom-rpa-bot-skill.git ~/.agents/skills/wecom-rpa-bot
```

然后对你的 Agent 说一句：
> **「帮我按照 `wecom-rpa-bot` skill 安装并接入企微 MCP」**

Agent 会严格按照 [`SKILL.md`](SKILL.md) 一步步带你完成：检测本机 9933 状态 → 下载 `YokoWeCom-setup.exe` 到你的下载目录并请你双击运行 → 自动轮询健康检查 → 获取本地配对令牌 → 生成/写入宿主 MCP 配置 → 重载后调用 `wecom_get_status` 验活。

### 方式二：3 分钟手动安装并配置宿主

1. **下载并运行安装器**：👉 [`YokoWeCom-setup.exe`](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe)，完成安装并打开 **「企微AI销冠」** 窗口（可最小化到任务栏，**请勿直接关闭窗口**）。
2. **一键复制 MCP 配置**：在「企微AI销冠」窗口右上角点 **⚙ 设置 → 本地 MCP 接入**，点击 **「复制 Codex 配置」** 或 **「复制通用配置」**。
3. **粘贴到你的宿主并重载**：

   - **Codex (`~/.codex/config.toml`)**：
     ```toml
     [mcp_servers."wecom-rpa-mcp"]
     url = "http://127.0.0.1:9933/mcp"
     http_headers = { Authorization = "Bearer <你的本地令牌>" }
     ```
   - **Claude Code CLI**：
     ```bash
     claude mcp add --transport http wecom-rpa-mcp http://127.0.0.1:9933/mcp --header "Authorization: Bearer <你的本地令牌>"
     ```
   - **WorkBuddy / OpenClaw / QClaw / Cursor (`mcp.json`)**：
     ```json
     {
       "mcpServers": {
         "wecom-rpa-mcp": {
           "type": "streamableHttp",
           "url": "http://127.0.0.1:9933/mcp",
           "headers": {
             "Authorization": "Bearer <你的本地令牌>"
           }
         }
       }
     }
     ```

4. **重载宿主 / 新开会话**，看到 22 个 `wecom_*` 工具后即可直接使用。

---

## 🚀 高频使用场景与自然语言示例

- **一键控制 7×24 自动回复与群聊 `@` 策略**
  - *「检查企微和 YoBot 状态，绑定我的金牌销冠智能体并开启自动回复」*
  - *「把群聊策略设为仅被 @ 时回复（默认忽略 @所有人），或者暂时关闭群聊自动回复只接待单聊客户」*
  - *「把转人工触发话术改成『稍后安排专属顾问联系您』，保存后自动恢复监听」*
  - *「下班前先暂停企微自动回复」*
- **人机协同接管与免打扰**
  - *「把微信好友 Alex 先挂起交给我人工沟通，其他客户继续 AI 自动回复」*
  - *「Alex 我已经聊完了，恢复他的 AI 接待」*
  - *「把『内部测试群』设为永久静音，不要自动回复」*
- **未读巡检、读消息与搜索主动发送**
  - *「看看企微现在有哪些红点未读的外部微信客户，汇总他们的问题」*
  - *「给外部微信好友『Leo-已购买-0930』主动发一条消息：『您好，最新版方案已发您请查收』（不在当前屏会自动搜索切换并二次核验类型）」*
  - *「把 `C:\Quotes\2026方案报价.pdf` 发给微信好友 Alex，附言『报价单发您啦，有问题随时找我』」*
- **客户沉淀与每日复盘**
  - *「查看今天本地记录里沟通活跃的外部客户，按意向度打上本地标签并生成今日跟进清单」*

---

## 🔄 更新与卸载

- **更新客户端**：重新下载并运行最新版 [`YokoWeCom-setup.exe`](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases/latest/download/YokoWeCom-setup.exe)，安装器会自动关闭旧运行实例并覆盖升级，**本地设置、通讯录与聊天记录均会保留**。
- **更新 Skill 文档**：在对应 skills 目录执行 `git pull`，或对 Agent 说「拉取最新 `wecom-rpa-bot-skill`」。
- **卸载**：关闭「企微AI销冠」窗口，在 Windows「设置 → 应用」中卸载「企微AI销冠」。

---

## ❓ 常见问题 FAQ

**Q：为什么 Agent 不能自己帮我启动 `YokoWeCom.exe`？**
A：Codex / QClaw / OpenClaw 等宿主的命令行常运行在沙箱或非交互会话中，由它们拉起的子进程会被 Windows Session / UIPI 隔离，看不见桌面上的企业微信窗口。因此设计上必须由你本人在桌面上双击启动「企微AI销冠」，Agent 只通过 `127.0.0.1:9933` 发起本地 HTTP MCP 调用。

**Q：为什么 v1.0 需要配合 YoBot 一起运行？**
A：v1.0 复用了 YoBot 成熟的账号授权体系（`features.wecom`）与可自由配置的 AI 客服智能体、知识库与多模态解析能力，让你装好就能直接通过 MCP 开关 7×24 自动回复，无需额外配置复杂的独立服务与模型 Key。

**Q：公司同事和外部微信客户重名（比如 `Alex` 和 `Alex@微信`），会不会发错人？**
A：不会。底层严格区分内部企微联系人与 `@微信` 外部客户；当存在同名候选且未传 `source`（`wechat` / `wecom` / `group`）时，MCP 会直接返回 `blocked_ambiguous_target` 并列出候选，绝不静默误发。

**Q：关掉「企微AI销冠」窗口后 MCP 还能用吗？**
A：关闭窗口会安全停止自动回复与本地 MCP 服务；日常使用时点击最小化（`—`）即可保持后台就绪，如误关闭，重新双击桌面图标「企微AI销冠」2 秒内即可恢复。

---

## 📚 相关链接

- [YoBot 官网（YokoAI 私域 AI 助理）](https://yobot.yokoagi.com)
- [YokoAI 官网](https://www.yokoagi.com)
- [个人微信 RPA MCP Skill（`wechat-rpa-bot-skill`）](https://github.com/LeoMusk/wechat-rpa-bot-skill)
- [本仓库 Releases（安装包与 SHA-256 校验和）](https://github.com/LeoMusk/wecom-rpa-bot-skill/releases)
