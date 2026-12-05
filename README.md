# Vinez

**One AI engineering execution center. On call for your whole team.**
*一套 AI 工程能力，整个团队随时调用。*

---

## English

**Send a request in your team chat. Vinez keeps working until it’s delivered.**

<p align="center">
  <sub>Just say what needs doing. Which task, which project — its call, not yours.</sub>
  <br />
  <img src="https://vinez.ai/imgs/im-mobile-en.png" width="330" alt="A team chat thread: someone asks Vinez to look into duplicate order postings, Vinez opens task #128, reports the root cause, asks which fix to take, and delivers after a one-line answer" />
</p>

Vinez is the AI engineering execution center for teams. It turns your team’s engineering work into persistent, governed tasks and coordinates AI agents to carry them through to delivery. Every member can assign work, collaborate, and take over from chat, web, or the app — no one has to install, configure, or maintain their own agents.

### Getting started

Your whole team shares one Vinez server: install it once on an always-on computer, and every task runs there. Teammates assign work from chat, or connect from a browser or the app — they install nothing.

**Let AI install it.** On the computer that will be the server, open Claude Code, Codex, or any other AI tool that can run commands there, and send it:

```text
Following https://vinez.ai/install.md, set up this machine as my team’s Vinez server and import the code repositories I work on. When a step needs me to do something in a platform console, stop and tell me what to do.
```

It handles the install, the health check and importing projects; for the chat app, it walks you through creating the bot and getting its credentials. Or do it yourself:

**1. Install with one command.** Pick an always-on computer your team can reach to be the server (macOS or Linux; on Windows, use WSL2) and run:

```bash
curl -fsSL https://vinez.ai/install.sh | sh
```

When it finishes, your browser opens with you already signed in, right on the setup page:

- **Get an agent ready** — no Claude Code or Codex yet? One click installs it. No official account? Enter a key for a model service such as DeepSeek or Kimi instead.
- **Import projects** — it lists the code folders you’ve already used on this computer; tick the ones you want.

That’s enough to start creating tasks in the browser. To upgrade later, run `vinezd upgrade` or run the install command again.

**2. Connect your chat app.** WeCom, Feishu, Slack and DingTalk are supported. Create a bot on the platform and enter its credentials in the web app under *System status → Chat channels* — step by step in [Connect a chat channel](https://vinez.ai/channels?lang=en). No public IP or domain needed. From then on, teammates just message the bot; they install nothing.

**3. Optional: watch it work.** Open the web app to see what’s waiting for your answer, the whole team’s board, each task’s live terminal and file changes — or take over yourself. Desktop and mobile apps are on the [download page](https://vinez.ai/download?lang=en) (iOS: [App Store](https://apps.apple.com/app/id6806147128)); pair them from *My devices* in the web app.

Full walkthrough: [Getting started guide](https://vinez.ai/guide?lang=en).

<p align="center">
  <sub>Open it and start with what involves you — anything waiting for your answer sits at the top.</sub>
  <br />
  <img src="https://vinez.ai/imgs/activity-en.png" width="820" alt="The Activity page: tasks waiting for your answer at the top, recent progress on your other tasks below" />
</p>

<p align="center">
  <sub>The whole team’s work on one board.</sub>
  <br />
  <img src="https://vinez.ai/imgs/board-en.png" width="820" alt="The Vinez board: every task your team has in flight or finished, in five columns" />
</p>

<p align="center">
  <sub>One task, one page: what it delivered, what you said back and forth, which files it changed.</sub>
  <br />
  <img src="https://vinez.ai/imgs/timeline-en.png" width="820" alt="A task’s conversation page: the delivery report, the messages back and forth, and a summary of file changes" />
</p>

**Links:**

- Website: <https://vinez.ai>
- Download & docs: <https://vinez.ai/download>
- Releases: this repository’s [Releases](https://github.com/seastart/vinez/releases)
- Feedback: this repository’s [Issues](https://github.com/seastart/vinez/issues)

This repository only distributes release artifacts (per-platform binaries and client installers); the source code is not yet public. Use is subject to the [Terms of Use](https://vinez.ai/terms).

---

## 中文

**在你们的办公 IM 里发一句需求，Vinez 持续执行到交付。**

<p align="center">
  <sub>说一句要做的事就行 —— 建哪个任务、归哪个项目，都是它自己判的</sub>
  <br />
  <img src="https://vinez.ai/imgs/im-mobile.png" width="330" alt="聊天群里的一轮往来：有人让 Vinez 查重复入账，它建了任务 #128、报出根因、停下来问该走哪种修法，得到一句回答后交付" />
</p>

Vinez 是面向团队的 AI 工程执行中枢：装在一台常开机器上的服务端（`vinezd`），把整个团队的工程需求变成持续、可治理的任务，再编排 AI agent 执行到交付。成员从聊天、Web 或 App 都能发起、协作、随时接管——不必各自安装、各自配置，也不必各自维护一套 agent。

### 安装和使用

全队共用一台 Vinez 服务器：在一台常开的电脑上装一次，任务都在它上面跑。同事在聊天里派活，或者用浏览器、App 连上来，自己什么都不用装。

**让 AI 帮你装。** 在要当服务器的那台电脑上打开 Claude Code、Codex 或其他能执行命令的 AI 工具，把这段话发给它：

```text
参考 https://vinez.ai/install.md ，帮我把这台机器装成团队的 Vinez 服务器，并导入我常用的代码仓库。需要我去平台后台操作的步骤，停下来告诉我怎么做。
```

它会完成安装、体检和导入项目；接聊天工具时，会带你走一遍建机器人、拿凭据的步骤。也可以自己动手：

**1. 一行命令装好。** 挑一台团队都能连上的常开电脑当服务器（macOS 或 Linux；Windows 可以用 WSL2），执行：

```bash
curl -fsSL https://vinez.ai/install.sh | sh
```

装完浏览器会自动打开，已经替你登录好，直接进入设置页：

- **准备 agent**：还没装 Claude Code 或 Codex，点一下就装；没有官方账号，也可以填一个 DeepSeek、Kimi 等模型服务的 key。
- **导入项目**：页面会列出这台电脑上用过的代码目录，勾选导入即可。

做完这两步，就能在网页上新建任务了。以后升级执行 `vinezd upgrade`，或重新执行一次安装命令。

**2. 接入聊天工具。** 支持企业微信、飞书、Slack、钉钉。在平台上建一个机器人，把凭据填进网页的「系统状态 → 聊天通道」即可，各家的步骤见[接入聊天通道](https://vinez.ai/channels)。不需要公网 IP，也不需要域名。之后同事在聊天里给机器人发消息就能派活，什么都不用装。

**3. 可选：看它干活。** 打开网页，能看到哪些任务在等你回答、全队的看板、每个任务的实时终端和文件改动，也可以自己接手。桌面与手机客户端见[下载页](https://vinez.ai/download)（iOS：[App Store](https://apps.apple.com/app/id6806147128)），在网页「我的设备」里配对即可。

完整说明见官网[使用指南](https://vinez.ai/guide)。

<p align="center">
  <sub>打开先看跟你有关的：在等你回答的排在最上面。</sub>
  <br />
  <img src="https://vinez.ai/imgs/activity.png" width="820" alt="动态页：在等你回答的任务排在最上面，下面是最近有进展的任务" />
</p>

<p align="center">
  <sub>全队的活，一块看板看完。</sub>
  <br />
  <img src="https://vinez.ai/imgs/board.png" width="820" alt="Vinez 任务看板：团队里所有正在进行和已经完成的任务，五列一屏看完" />
</p>

<p align="center">
  <sub>一个任务，一页看完：交了什么、来回说过什么、改了哪些文件。</sub>
  <br />
  <img src="https://vinez.ai/imgs/timeline.png" width="820" alt="任务的对话页：交卷报告、往来消息与改动概况" />
</p>

**链接：**

- 官网：<https://vinez.ai>
- 下载与文档：<https://vinez.ai/download>
- 版本发布：本仓库 [Releases](https://github.com/seastart/vinez/releases)
- 问题反馈：本仓库 [Issues](https://github.com/seastart/vinez/issues)

本仓库仅用于分发发布成果物（各平台二进制、客户端安装包），源代码暂未开放。使用即表示同意[使用条款](https://vinez.ai/terms)。
