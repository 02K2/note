# Hermes Agent 安装与配置日志

> 安装日期：2026-06-17
> 环境：Windows 11，PowerShell (base)

---

## 一、安装依赖

```text
(base) PS D:\ineffa> irm https://hermes-agent.nousresearch.com/install.ps1 | iex

+---------------------------------------------------------+
|             * Hermes Agent Installer                    |
+---------------------------------------------------------+
|  An open source AI agent by Nous Research.              |
+---------------------------------------------------------+

-> Installing managed uv into C:\Users\1139\AppData\Local\hermes\bin ...
[OK] Managed uv installed (uv 0.11.21 (5aa65dd7a 2026-06-11 x86_64-pc-windows-msvc))
-> Checking Python 3.11...
-> Python 3.11 not found, installing via uv...
[OK] Python installed: Python 3.11.15
-> Checking Git...
[OK] Git found (git version 2.51.0.windows.1)
-> Set HERMES_GIT_BASH_PATH=D:\software\git\Git\bin\bash.exe
-> Checking Node.js (for browser tools)...
[OK] Node.js v22.12.0 found
-> Checking ripgrep (fast file search)...
-> Checking ffmpeg (TTS voice messages)...
-> Installing ripgrep for faster file search and ffmpeg for TTS voice messages via winget...
[OK] ripgrep installed
[OK] ffmpeg installed
```

## 二、克隆仓库（SSH 失败 → HTTPS 回退）

```text
-> Installing to C:\Users\1139\AppData\Local\hermes\hermes-agent...
-> Configuring git for Windows compatibility...
-> Trying SSH clone...
Cloning into 'C:\Users\1139\AppData\Local\hermes\hermes-agent'...
Host key verification failed.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
-> SSH failed, trying HTTPS...
Cloning into 'C:\Users\1139\AppData\Local\hermes\hermes-agent'...
remote: Enumerating objects: 5890, done.
remote: Counting objects: 100% (5890/5890), done.
remote: Compressing objects: 100% (5567/5567), done.
remote: Total 5890 (delta 140), reused 5627 (delta 140), pack-reused 0 (from 0)
Receiving objects: 100% (5890/5890), 51.47 MiB | 1.08 MiB/s, done.
Resolving deltas: 100% (140/140), done.
Updating files: 100% (5138/5138), done.
[OK] Repository ready
```

## 三、虚拟环境与依赖安装

```text
-> Creating virtual environment with Python 3.11...
Using CPython 3.11.15
Creating virtual environment at: venv
Activate with: venv\Scripts\activate
[OK] Virtual environment ready (Python 3.11)
-> Installing dependencies...
-> Trying tier: hash-verified (uv.lock) ...
Resolved 223 packages in 5ms
      Built hermes-agent @ file:///C:/Users/1139/AppData/Local/hermes/hermes-agent
Prepared 97 packages in 53.79s
Installed 97 packages in 2.58s
 + agent-client-protocol==0.9.0
 + aiohappyeyeballs==2.6.1
 + aiohttp==3.13.4
 + aiosignal==1.4.0
 + annotated-doc==0.0.4
 + annotated-types==0.7.0
 + anyio==4.12.1
 + attrs==25.4.0
 + certifi==2026.5.20
 + cffi==2.0.0
 + charset-normalizer==3.4.4
 + click==8.3.1
 + colorama==0.4.6
 + croniter==6.0.0
 + cryptography==46.0.7
 + defusedxml==0.7.1
 + distro==1.9.0
 + fastapi==0.133.1
 + fire==0.7.1
 + frozenlist==1.8.0
 + google-api-core==2.30.3
 + google-api-python-client==2.194.0
 + google-auth==2.49.2
 + google-auth-httplib2==0.3.1
 + google-auth-oauthlib==1.3.1
 + googleapis-common-protos==1.73.0
 + h11==0.16.0
 + hermes-agent==0.16.0 (from file:///C:/Users/1139/AppData/Local/hermes/hermes-agent)
 + httpcore==1.0.9
 + httplib2==0.31.2
 + httptools==0.7.1
 + httpx==0.28.1
 + httpx-sse==0.4.3
 + idna==3.15
 + jinja2==3.1.6
 + jiter==0.13.0
 + jsonschema==4.26.0
 + jsonschema-specifications==2025.9.1
 + markdown==3.10.2
 + markdown-it-py==4.0.0
 + markupsafe==3.0.3
 + mcp==1.26.0
 + mdurl==0.1.2
 + multidict==6.7.1
 + oauthlib==3.3.1
 + openai==2.24.0
 + packaging==26.0
 + pathspec==1.1.1
 + pillow==12.2.0
 + prompt-toolkit==3.0.52
 + propcache==0.4.1
 + proto-plus==1.27.2
 + protobuf==6.33.5
 + psutil==7.2.2
 + pyasn1==0.6.3
 + pyasn1-modules==0.4.2
 + pycparser==3.0
 + pydantic==2.13.4
 + pydantic-core==2.46.4
 + pydantic-settings==2.13.1
 + pygments==2.19.2
 + pyjwt==2.13.0
 + pyparsing==3.3.2
 + python-dateutil==2.9.0.post0
 + python-dotenv==1.2.2
 + python-multipart==0.0.27
 + pytz==2025.2
 + pywin32==311
 + pywinpty==2.0.15
 + pyyaml==6.0.3
 + referencing==0.37.0
 + requests==2.33.0
 + requests-oauthlib==2.0.0
 + rich==14.3.3
 + rpds-py==0.30.0
 + ruamel-yaml==0.18.17
 + ruamel-yaml-clib==0.2.15
 + simple-term-menu==1.6.6
 + six==1.17.0
 + sniffio==1.3.1
 + socksio==1.0.0
 + sse-starlette==3.3.2
 + starlette==1.0.1
 + tenacity==9.1.4
 + termcolor==3.3.0
 + tqdm==4.67.3
 + typing-extensions==4.15.0
 + typing-inspection==0.4.2
 + tzdata==2025.3
 + uritemplate==4.2.0
 + urllib3==2.7.0
 + uvicorn==0.41.0
 + watchfiles==1.1.1
 + wcwidth==0.6.0
 + websockets==15.0.1
 + yarl==1.22.0
 + youtube-transcript-api==1.2.4
[OK] Main package installed (hash-verified via uv.lock)
[OK] Baseline imports verified in venv
[OK] All dependencies installed
```

## 四、Node.js 依赖（部分失败）

```text
-> Using npm.cmd (PowerShell execution policy blocks npm.ps1)
-> Installing Node.js dependencies (browser tools)...
[!] Browser tools npm install failed -- exit code 1
-> Run manually later: cd "C:\Users\1139\AppData\Local\hermes\hermes-agent"; npm install
-> Installing TUI dependencies...
[OK] TUI dependencies installed
```

## 五、环境变量与配置文件初始化

```text
-> Setting up hermes command...
[OK] Added to user PATH: C:\Users\1139\AppData\Local\hermes\hermes-agent\venv\Scripts
[OK] Set HERMES_HOME=C:\Users\1139\AppData\Local\hermes
[OK] hermes command ready
-> Setting up configuration files...
[OK] Created C:\Users\1139\AppData\Local\hermes\.env from template
[OK] Created C:\Users\1139\AppData\Local\hermes\config.yaml from template
[OK] Created C:\Users\1139\AppData\Local\hermes\SOUL.md (edit to customize personality)
[OK] Configuration directory ready: C:\Users\1139\AppData\Local\hermes
```

## 六、内置技能同步（73 个）

```text
-> Syncing bundled skills to C:\Users\1139\AppData\Local\hermes\skills ...
Syncing bundled skills into ~/.hermes/skills/ ...
  + apple-notes
  + apple-reminders
  + findmy
  + imessage
  + macos-computer-use
  + claude-code
  + codex
  + hermes-agent
  + opencode
  + architecture-diagram
  + ascii-art
  + ascii-video
  + baoyu-infographic
  + claude-design
  + comfyui
  + design-md
  + excalidraw
  + humanizer
  + manim-video
  + p5js
  + popular-web-designs
  + pretext
  + sketch
  + songwriting-and-ai-music
  + touchdesigner-mcp
  + jupyter-live-kernel
  + kanban-orchestrator
  + kanban-worker
  + dogfood
  + himalaya
  + codebase-inspection
  + github-auth
  + github-code-review
  + github-issues
  + github-pr-workflow
  + github-repo-management
  + gif-search
  + heartmula
  + songsee
  + youtube-content
  + evaluating-llms-harness
  + weights-and-biases
  + huggingface-hub
  + llama-cpp
  + serving-llms-vllm
  + audiocraft-audio-generation
  + segment-anything-model
  + obsidian
  + airtable
  + google-workspace
  + maps
  + nano-pdf
  + notion
  + ocr-and-documents
  + powerpoint
  + teams-meeting-pipeline
  + arxiv
  + blogwatcher
  + llm-wiki
  + polymarket
  + research-paper-writing
  + openhue
  + xurl
  + hermes-agent-skill-authoring
  + node-inspect-debugger
  + plan
  + python-debugpy
  + requesting-code-review
  + simplify-code
  + spike
  + systematic-debugging
  + test-driven-development
  + yuanbao

Done: 73 new, 0 updated, 0 unchanged. 73 total bundled.
[OK] Skills synced to C:\Users\1139\AppData\Local\hermes\skills
[OK] Bootstrap marker written: C:\Users\1139\AppData\Local\hermes\hermes-agent\.hermes-bootstrap-complete
```

---

## 七、配置向导 ⭐ 关键步骤

```text
-> Starting setup wizard...

┌─────────────────────────────────────────────────────────┐
│             ⚕ Hermes Agent Setup Wizard                │
├─────────────────────────────────────────────────────────┤
│  Let's configure your Hermes Agent installation.       │
│  Press Ctrl+C at any time to exit.                     │
└─────────────────────────────────────────────────────────┘
```

### 7.1 选择 Full Setup

```
  How would you like to set up Hermes?
  Select by number, Enter to confirm.

  (●)  1. Quick Setup (Nous Portal) — free OAuth login, no API keys, model + tools (recommended)
  (○)  2. Full setup — configure every provider, tool & option yourself (bring your own keys)

  Choice [default 1]: 2           ← 选 2，需要用自己的 API key
```

### 7.2 推理服务商：小米 MiMo

```
◆ Inference Provider
  Choose how to connect to your main chat model.

  Current model:    anthropic/claude-opus-4.6
  Active provider:  none

  Select provider:（31 个可选服务商 + 自定义）

  Choice [default 1]: 9           ← 选 9，Xiaomi MiMo

No Xiaomi MiMo API key configured.
XIAOMI_API_KEY (or Enter to cancel): **********
API key saved.

Base URL [https://api.xiaomimimo.com/v1]: https://token-plan-sgp.xiaomimimo.com/v1
                                          ↑ 使用新加坡节点而不是默认 URL
  Found 6 model(s) from models.dev registry

  Select default model:

  (●)  1. mimo-v2.5-pro-ultraspeed
  (○)  2. mimo-v2.5
  (○)  3. mimo-v2-omni
  (○)  4. mimo-v2-flash
  (○)  5. mimo-v2-pro
  (○)  6. mimo-v2.5-pro

  Choice [default 1]:              ← 直接回车，选 ultraspeed
Default model set to: mimo-v2.5-pro-ultraspeed (via Xiaomi MiMo)
```

### 7.3 终端后端：保持本地

```
◆ Terminal Backend

  (○)  1. Local - run directly on this machine (default)
  (○)  2. Docker - isolated container
  (○)  3. Modal - serverless cloud sandbox
  (○)  4. SSH - run on a remote machine
  (○)  5. Daytona - persistent cloud dev environment
  (●)  6. Keep current (local)

  Choice [default 6]:              ← 直接回车，保持本地

✓ Applied recommended defaults:
    Max iterations: 150
    Tool progress: all
    Compression threshold: 0.50
    Session reset: never
```

### 7.4 消息平台

```
◆ Messaging Platforms（24 个可选平台）

  12. Weixin / WeChat   → 选中
   9. Feishu / Lark     → 选中
```

#### 飞书配置

```
─── 🪽 Feishu / Lark Setup ───

  扫码自动创建机器人（推荐）

  Open this URL in Feishu / Lark on your phone:
  https://open.feishu.cn/page/launcher?user_code=2SF9-YUY3&from=hermes&tp=hermes

✓   Bot created: 02的智能助手              ← 机器人名称

  DM 授权方式：DM 配对审批（推荐）
  群聊处理：仅响应 @提及（推荐）

✓ 🪽 Feishu / Lark configured!
    App ID: cli_aab81ee467391cb1
    Domain: feishu
    Bot: 02的智能助手
```

#### 微信配置

```
─── 💬 Weixin / WeChat Setup ───

  扫码登录

请使用微信扫描以下二维码：
https://liteapp.weixin.qq.com/q/7GiQu1?qrcode=a40e4fb6bff75f342cca56aee6d285a&bot_type=3
（终端二维码渲染失败: No module named 'qrcode'，请直接打开上面的二维码链接）

微信连接成功，account_id=c191a98b98b4@im.bot

  DM 授权方式：DM 配对审批（推荐）

  ⚠ 注意：iLink bot 身份（@im.bot）通常无法被邀请进普通微信群，iLink 不会向
    大多数 bot 账号推送群事件——DM 是唯一可靠通道。

  群聊处理：禁用群聊（推荐）

  Use your Weixin user ID as the home channel? Y
✓   Home channel set to o9cq80_n-HV-9P1vaIn4dmQfIkLQ@im.wechat

✓ Weixin configured!
    Account ID: c191a98b98b4@im.bot
    User ID: o9cq80_n-HV-9P1vaIn4dmQfIkLQ@im.wechat
```

### 7.5 Gateway 服务

```
Install the gateway as a Scheduled Task service? [Y/n]: n   ← 不安装自启，先手动跑
   You can install later: hermes gateway install
   Or run in foreground:  hermes gateway
```

---

## 八、工具配置

### 8.1 CLI 工具总览

```
Tools for 🖥️  CLI

[✓]  1. 🔍 Web Search & Scraping
[✓]  2. 🌐 Browser Automation
[✓]  3. 💻 Terminal & Processes
[✓]  4. 📁 File Operations
[✓]  5. ⚡ Code Execution
[✓]  6. 👁️  Vision / Image Analysis
[ ]  7. 🎬 Video Analysis       （需要视频模型，未开）
[✓]  8. 🎨 Image Generation
[ ]  9. 🎬 Video Generation     （未开）
[ ] 10. 🐦 X (Twitter) Search  （未开）
[ ] 11. 🧠 Mixture of Agents   （未开）
[✓] 12. 🔊 Text-to-Speech
[✓] 13. 📚 Skills
[✓] 14. 📋 Task Planning
[✓] 15. 💾 Memory
[ ] 16. 🧩 Context Engine      （未开）
[✓] 17. 🔎 Session Search
[✓] 18. ❓ Clarifying Questions
[✓] 19. 👥 Task Delegation
[✓] 20. ⏰ Cron Jobs
[✓] 21. 📨 Cross-Platform Messaging
[ ] 22. 🏠 Home Assistant      （未开）
[ ] 23. 🎵 Spotify             （未开）
[ ] 24. 🤖 Yuanbao             （未开）
[✓] 25. 🖱️  Computer Use (macOS)

  直接回车确认，保留默认
```

### 8.2 各工具服务商选择

```
--- 🌐 Browser Automation ---
  选 1 Local Browser [★ recommended · free]
  此处遇到 GBK 编码报错，npm install 没拉起，重试后选 7 Skip

--- 🖱️ Computer Use (macOS) ---
  macOS-only → 自动跳过

--- 🎨 Image Generation ---
  选 7 Skip（暂不需要）

--- 🔊 Text-to-Speech ---
  选 1 Microsoft Edge TTS [★ recommended · free]

--- 🔍 Web Search & Scraping ---
  选 4 DuckDuckGo (ddgs) [free · no key]
  → 安装 ddgs 包，无需 API key，有服务端限速
```

### 8.3 工具可用性总结

```
◆ Tool Availability Summary
5/10 tool categories available:

 ✓ Vision (image analysis)
 ✗ Mixture of Agents (missing OPENROUTER_API_KEY)
 ✗ Web Search & Extract (missing EXA_API_KEY, TAVILY_API_KEY, etc.)
 ✗ Browser Automation (missing npm install)
 ✗ Image Generation (missing FAL_KEY or OPENAI_API_KEY)
 ✓ Text-to-Speech (Edge TTS)
 ✗ Skills Hub (GitHub) (missing GITHUB_TOKEN)
 ✓ Terminal/Commands
 ✓ Task Planning (todo)
 ✓ Skills (view, create, edit)

⚠ 需要补充 API key 的后续运行 hermes setup tools 配置
```

### 8.4 安装完成

```text
┌─────────────────────────────────────────────────────────┐
│              ✓ Setup Complete!                          │
└─────────────────────────────────────────────────────────┘

📁 All your files are in ~/AppData\Local\hermes/:

   Settings:  C:\Users\1139\AppData\Local\hermes\config.yaml
   API Keys:  C:\Users\1139\AppData\Local\hermes\.env
   Data:      C:\Users\1139\AppData\Local\hermes/cron/, sessions/, logs/

📝 To edit your configuration:

   hermes setup          Re-run the full wizard
   hermes setup model    Change model/provider
   hermes setup terminal Change terminal backend
   hermes setup gateway  Configure messaging
   hermes setup tools    Configure tool providers

   hermes config         View current settings
   hermes config edit    Open config in your editor
   hermes config set <key> <value>

🚀 Ready to go!

   hermes              Start chatting
   hermes gateway      Start messaging gateway
   hermes doctor       Check for issues
```

---

## 九、安装后手动补充操作

### 9.1 授权所有用户 + 指定白名单

```powershell
hermes config set GATEWAY_ALLOW_ALL_USERS true

hermes config set WEIXIN_ALLOWED_USERS "o9cq80_n-HV-9P1vaIn4dmQfIkLQ"

hermes config set FEISHU_ALLOWED_USERS "ou_26d87c7c619978a358df9d3d93777436"
```

### 9.2 数据从 C 盘迁移到 D 盘

```powershell
# 1. 先剪切 C:\Users\1139\AppData\Local\hermes → D:\ineffa\hermes
# 2. 创建目录符号链接
cmd /c mklink /d "C:\Users\1139\AppData\Local\hermes" "D:\ineffa\hermes"

# 结果：
# C:\Users\1139\AppData\Local\hermes <<===>> D:\ineffa\hermes
```

### 9.3 已知问题备忘

- **Browser tools npm install 报 GBK 编码错误**：`chcp 65001` 切换 UTF-8 后再 `hermes setup`
- **二维码无法在终端渲染**：缺 `qrcode` 包，`pip install qrcode` 或直接打开链接扫码
- **SSH clone 失败**：新机器没配 SSH key，自动回退到 HTTPS，不影响安装
