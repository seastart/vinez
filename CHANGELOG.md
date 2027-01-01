# Changelog / 更新日志

User-facing changes in each release. Downloads are on the [Releases](https://github.com/seastart/vinez/releases) page.

每个版本中用户能感知到的变化。安装包见 [Releases](https://github.com/seastart/vinez/releases) 页面。

## v0.6.0 — 2027-01-01

### Added

**Before upgrading, back up your Vinez database.** Returning to v0.5.1 requires restoring that backup. Changes made after the backup will be lost on restore.

- Set up a Feishu or WeCom bot by scanning a QR code under System status → Chat channels. Existing Feishu apps can get missing permissions the same way.
- Chat channels now show why the last notification wasn't sent. You can also send yourself a test message.

### Changed

- **Saving a file or merging a branch on the web no longer runs the project's Git hooks**, such as pre-commit checks. Run required checks in CI. Commits made by agents are not affected.
- Any member's agent can now update shared project rules to match its own code changes, and maintainers are notified. Changes to how the team works still go in as suggestions.
- The app stays signed in on paired devices you keep using, instead of signing out after 90 days.
- When a subtask has newer results, the parent task sees them the next time you message it.
- Boundary alerts from the same task are combined into one.

### Fixed

- Security: closed several ways a project's Git settings could get around file write protection, and stopped passing Vinez's own credentials to agents.
- Claude Code tasks using Zhipu GLM now continue on their own when the 5-hour limit resets.
- Claude Code tasks no longer pause for 2 minutes when a risky command is blocked.
- Long messages containing tabs, such as text pasted from a spreadsheet, no longer arrive out of order on older Claude Code versions.
- Codex reports now use headings, lists and tables instead of one long block of text.
- Agents no longer write a second, slightly different report in the terminal after submitting one.

---

### 新增

**升级前请备份 Vinez 数据库。** 如需退回 v0.5.1，必须同时恢复该备份。恢复后，备份时间之后的改动会丢失。

- 飞书、企业微信可以扫码创建机器人，在“系统状态 → 聊天通道”里操作。已有的飞书应用也能扫码补全权限。
- 聊天通道会显示最近一次通知没发出去的原因，也可以给自己发一条测试消息。

### 变更

- **在网页上保存文件、合并分支时，不再运行项目的 Git hook**（如 pre-commit 检查）。必须执行的检查请放到 CI 里。agent 自己的提交不受影响。
- 所有成员的 agent 都可以让项目共享规则跟上自己改的代码，改完会通知维护者。要改变团队做法的，仍然只能提建议。
- 已配对的设备只要一直在用，App 就不会再满 90 天掉登录。
- 子任务有了新结果，你下次给父任务发消息时，它就能看到。
- 同一任务的越界提醒会合成一条。

### 修复

- 安全：堵住了几种借项目 Git 配置绕过文件写保护的途径，Vinez 自己的凭据也不再传给 agent。
- Claude Code 接智谱 GLM 时，5 小时额度恢复后任务会自动继续。
- Claude Code 的危险命令被拦下时，任务不再干等 2 分钟。
- 修复旧版 Claude Code 上，带制表符的长消息（如从表格里粘贴的内容）文字顺序错乱的问题。
- Codex 的报告会用标题、列表和表格排版，不再挤成一大段。
- agent 交付报告后，不再在终端里另写一份略有出入的报告。

## v0.5.1 — 2026-12-24

### Changed

- Smart routing can turn off model thinking for faster replies. Use Test connection on System status.
- If you've linked several chat apps, web task updates go only to the one you used last.
- Rule suggestions from the same task are combined into one.

### Fixed

- Tasks stopped by a usage limit now continue after you change the API key or switch model providers.
- If an old session can't continue on the new provider, your next message starts a new one from the task's history.
- Codex tasks on third-party providers no longer appear to be running after the quota or balance runs out.
- "Notifies" on a task now includes people who were asked to follow it.

---

### 变更

- 智能路由可以关掉模型思考，响应更快。在系统状态页点“测试连接”即可。
- 绑了多个聊天软件的人，网页任务的通知只发到最近用的那个。
- 同一任务提的规则建议会合成一条。

### 修复

- 任务因额度用完停下后，换 key 或换模型服务商就能继续。
- 旧会话在新服务商上接不上时，回一句话就会按任务记录开新会话接着做。
- Codex 接第三方服务时，额度或余额用完不再一直显示“运行中”。
- 任务的“通知到”补上了被请来关注的人。

## v0.5.0 — 2026-12-22

### Added

**Before upgrading, back up your Vinez database.** Returning to v0.4.4 requires restoring that backup. Changes made after the backup will be lost on restore.

- Bring someone into a task: ask a colleague to follow it, or hand it over so the agent works on their behalf. Use the ⋯ menu on the task page, or just say so in chat.
- New Team manager role: sees every project and manages members. Editing a project still needs a grant, and system settings stay with superadmins.
- Project members: see who can edit, who is read-only and who maintains the shared rules. Managers can change access right there.
- Tasks stopped by a subscription limit continue on their own when Claude's limit resets, when Codex's 5-hour limit resets, or after you switch accounts.
- Superadmins can check Claude and Codex subscription limits on System status or with `/usage` in chat.

### Changed

- **Shared project rules are now protected by default.** Only superadmins and members with "Maintain Harness" can have agents edit `AGENTS.md`, `CLAUDE.md`, Skills and agent settings. Other members' agents send suggestions to Team feedback instead. To let more people edit them, turn on "Maintain Harness" under the project's Members.
- Tasks from read-only members no longer start if file write protection is unavailable on the server.

### Fixed

- Agents working for read-only members are now told not to change the project through another copy or push to its remote repository.
- Messages sent while an agent is starting up no longer occasionally get stuck in the queue.

---

### 新增

**升级前请备份 Vinez 数据库。** 如需退回 v0.4.4，必须同时恢复该备份。恢复后，备份时间之后的改动会丢失。

- 请人参与任务：可以请同事关注，也可以把任务转交给他，之后 agent 以他的身份干活。在任务页「⋯」菜单里操作，或在聊天里直接说。
- 新增「团队管理员」角色：能看全部项目、管理成员。改项目仍需授权，系统设置仍归超级管理员。
- 项目页新增「成员」：谁能改、谁只读、谁维护共享规则一目了然，管理员可直接调整。
- 因订阅额度用完而停下的任务会自动继续：Claude 额度重置、Codex 的 5 小时额度重置，或换了账号之后。
- 超级管理员可在系统状态页，或在聊天里发 `/usage`，查看 Claude 和 Codex 的订阅额度。

### 变更

- **项目共享规则默认受保护。** 只有超级管理员和勾选了「维护 Harness」的成员，能让 agent 修改 `AGENTS.md`、`CLAUDE.md`、Skills 和 agent 配置。其他成员的 agent 改为提建议，进入「团队反馈」。要放开给更多人，在项目的「成员」里勾选「维护 Harness」。
- 服务器的文件写保护不可用时，只读成员的任务不再启动。

### 修复

- 只读成员的 agent 现在会被明确告知：不能通过另一份副本修改项目，也不能推送到远端仓库。
- 修复 agent 启动期间收到的消息偶尔卡在队列里、没有送达的问题。

## v0.4.4 — 2026-12-17

### Added

**Before upgrading, back up your Vinez database.** Returning to v0.4.3 requires restoring that backup. Changes made after the backup will be lost on restore.

- Team overview shows tasks, token usage and pending replies by project, member and date range.
- Open deliveries from Activity. Set up daily or weekly tasks by choosing days and a time.
- Search keyboard shortcuts by action or key combination. Toggle line wrapping in file previews.

### Changed

- First-time setup opens before client updates finish syncing. It skips tools that are ready and lets you change the initial admin password, try a first task or jump to chat channel settings.
- The board highlights tasks awaiting a reply. On phones, search results span all columns.
- Project files, search and Git share one toolbar. Tasks waiting to start open in Conversation.
- Members see all their feedback by default. Administrators see open feedback first.
- System status puts capacity near the top. Sign-in, device pairing and personal settings are easier to navigate.
- Unlinked users can get their member ID by messaging the bot privately.

### Fixed

- Selecting a project on iPad no longer closes the new task dialog.
- On Android, task controls stay on one line and long questions leave room to reply.
- Schedule previews and run times now follow the server’s time zone.
- Upgrades preserve access to installed commands. Model setup flags incompatible addresses, and chat commands accept a space after the slash.
- Boundary alerts no longer misattribute commits pushed by another vinez server.

---

### 新增

**升级前请备份 Vinez 数据库。** 如需退回 v0.4.3，必须同时恢复该备份。恢复后，备份时间之后的改动会丢失。

- 团队概览可按项目、成员和日期区间查看任务、Token 用量和待回复事项。
- 可在动态页直接查看交付。新建定时任务可按天或按周选择执行时间。
- 快捷键可按功能或组合键搜索，文件预览可切换自动换行。

### 变更

- 首次安装无需等客户端更新包下载完就能开始设置。引导页自动跳过已就绪的工具，可直接修改初始管理员密码、试派第一条任务或打开聊天通道配置。
- 看板突出待回复任务，手机搜索可跨列查看结果。
- 项目页合并文件、搜索和 Git 导航。尚未启动的任务打开后先显示对话。
- 成员默认看到自己提交的全部反馈，管理员优先看到待处理反馈。
- 系统状态页优先显示执行容量，登录、设备配对和个人设置的操作更清晰。
- 尚未绑定账号的成员可私聊机器人获取自己的成员 ID。

### 修复

- 修复 iPad 选择项目时新建任务窗口意外关闭的问题。
- 修复 Android 新建任务时操作栏换行、展开长问题后回复框被挤压的问题。
- 定时任务的预览和执行时间统一按服务器时区显示。
- 升级后保留已安装命令的查找路径。模型配置会提示不兼容的地址，聊天命令允许在斜杠后加空格。
- 修复多台 vinez 共用仓库时，越界提交告警认错任务和发起人的问题。

## v0.4.3 — 2026-12-13

Upgrade from the web, filter Activity by project, plus a round of routing and stability fixes.

### Added

- System status: "Check for updates" and one-click "Upgrade", with confirmation; if the new version fails to start, it rolls back automatically.
- Activity: filter task cards by project; each project header links to its activity.

### Changed

- The home page always opens Activity, for admins and no-login mode too.

### Fixed

- After switching agent accounts, resumed tasks no longer exit immediately.
- Chat routing: tasks mentioned by number in a message, a quoted message or a clarification reply are now considered, instead of a project name overriding them.
- A mistyped command in a task's chat thread gets a hint instead of being sent to the agent and interrupting its work.
- "Organize" actually updates the project summary, and picks up the product name from the README.
- Chat replies follow the language you use on the web, instead of the server's system language.
- Task conversation page no longer jumps when scrolling up; Activity loads much faster.
- Upgrade and install no longer fall back to GitHub when DNS is slow on mainland networks.
- Desktop and mobile apps: pairing errors are translated, and pasting a web address explains what to copy instead.

---

一句话：网页上就能升级，「动态」可按项目筛选，外加一轮路由与稳定性修复。

### 新增

- 系统状态页：「检查更新」与「一键升级」，升级前二次确认；新版本起不来会自动回滚。
- 「动态」：可按项目筛选任务卡；项目头加了「动态 →」入口。

### 变更

- 首页一律打开「动态」，超管与免登录模式也是。

### 修复

- 换 agent 账号后，续跑的任务不再一启动就退出。
- 聊天路由：消息、引用的消息或澄清回复里提到的任务号会被纳入考虑，不再被项目名越过。
- 在任务对话线里打错命令，会收到提示，而不是发给 agent、打断它手上的活。
- 「整理」真的会更新项目简介，也能读到 README 里的产品名。
- 聊天回执跟随你在网页上用的语言，不再按服务器的系统语言。
- 任务对话页往上滚不再跳动；「动态」页加载快了很多。
- 升级与安装：国内网络 DNS 偏慢时不再误回退到 GitHub。
- 桌面与手机客户端：配对报错有了英文；粘进网页地址时会说明该复制哪一行。

## v0.4.2 — 2026-12-05

Small fixes and polish on top of 0.4.1, plus Android readiness for Google Play.

### Added

- Activity: a card waiting on your answer now has an "Answer" button that jumps straight to the question.
- My devices: each device now shows its app version and operating system.
- Task timeline: shows when the agent got stuck on a model API error.

### Changed

- Chat-started tasks no longer get a placeholder title from a greeting; the title is written once the first real request arrives.
- Activity: outbound messages are labeled "System" or "Delivery".

### Fixed

- Phone browsers: the project and agent pickers in "New task" couldn't be changed.
- Task overview: "Changes" no longer lists unrelated uncommitted files in the project workspace.
- Desktop app on older macOS: PDF preview works again.
- Web: the Activity page refreshes as soon as it becomes visible again; the "Show more" arrow on questions pointed the wrong way.
- Android: native libraries are aligned to 16 KB pages, as Google Play requires.

---

一句话：在 0.4.1 基础上的小修小补，并为安卓上架 Google Play 做好准备。

### 新增

- 「动态」：在问你的卡片尾部多了「去回答」，一点直接跳到提问处。
- 「我的设备」：每台设备显示 App 版本和操作系统。
- 任务时间线：agent 卡在模型接口报错上时会标出来。

### 变更

- 从聊天发起的任务不再拿一句开场白当占位标题，第一句正事进来后再起标题。
- 「动态」：发出去的消息标上「系统」或「交付」。

### 修复

- 手机浏览器：「新建任务」里的项目和 agent 下拉选不了。
- 任务概况：「改动」不再把项目工作区里不相干的未提交文件算进来。
- 老版本 macOS 上的桌面客户端：PDF 预览恢复正常。
- 网页：「动态」页重新看得见时立刻刷新；提问正文「展开全文」的箭头方向反了。
- 安卓：原生库按 16 KB 内存页对齐，满足 Google Play 的要求。

## v0.4.1 — 2026-12-02

Lighter and steadier: the desktop app and web pages use much less battery, and tasks no longer get stuck when a chat app has connection trouble.

### Added

- System status: a new "Outbound connections" section lists everywhere this vinez connects to with your current settings, and how to turn each one off.
- If a task has been quiet for a long time while the agent waits on something, vinez now asks the agent how it's going, so a stuck task no longer sits silently for hours.
- The Activity page now also shows tasks that other tasks handed off.
- Android: the pairing screen links to the privacy policy.

### Changed

- Desktop app and web: much lower battery use. Pages stop updating while minimized, covered or locked, and long task pages stay smooth.
- Web: reply boxes now have the text on top and the buttons below, and grow as you type. The right column of the Activity page is wider on large screens.
- Phone browsers no longer show the system notification switch, since they can't show those notifications. On phones, use your chat app.
- Model services: the DeepSeek preset now uses a model DeepSeek still offers.

### Fixed

- When a chat app (e.g. Slack) had connection trouble, finishing tasks could hang for minutes and new messages weren't delivered.
- Desktop app: opening a delivered file, attachment or image in your browser showed an error.
- Answering vinez's "which one did you mean?" more than 10 minutes later created an empty task instead of continuing your request.
- A message held back while you had unsent text in the terminal is now delivered as soon as you clear that text.
- Web: text typed in a task's message box is no longer lost when you switch away; the first tap on a button now always works; on a slow network the board no longer shows only a few tasks; PDFs that wouldn't preview in some apps now open.
- App: connecting from another network no longer fails after vinez restarts.

---

一句话：更轻、更稳——桌面客户端和网页耗电大幅降低，聊天工具连接出问题时任务不再跟着卡住。

### 新增

- 系统状态：新增「对外连接」，按当前设置列出这台 vinez 会连到哪些地方、每一项怎么关。
- agent 等着某件事、任务却长时间没动静时，vinez 会主动问 agent 进展，卡住的任务不再一声不吭挂几个小时。
- 「动态」页也会显示由别的任务派生出来的任务。
- 安卓：配对页加了隐私政策链接。

### 变更

- 桌面客户端和网页：耗电大幅降低。最小化、被遮挡或锁屏时页面不再刷新，长任务的页面也更流畅。
- 网页：回复框统一为文字在上、按钮在下，随输入内容长高；「动态」页右栏在大屏上更宽。
- 手机浏览器不再显示系统通知开关（手机浏览器弹不出这类通知），手机上请用聊天工具接收。
- 模型服务：DeepSeek 预置改用 DeepSeek 目前仍在提供的模型。

### 修复

- 聊天工具（如 Slack）连接出问题时，任务交付可能卡住好几分钟，新消息也送不进去。
- 桌面客户端：在浏览器里打开交付的文件、附件或图片时报错。
- vinez 问「你指的是哪个」，过了 10 分钟再回答时会建出一个空任务，而不是接着原来的需求办。
- 你在终端里留着没发出的半句话时，别人发来的消息会先排着；现在清掉那半句话就立刻送达。
- 网页：在任务输入框打字后切走不再丢字；点按钮第一下也总能生效；弱网下看板不再只显示一两条任务；部分应用里打不开预览的 PDF 现在能看了。
- App：vinez 重启后，从别的网络连回来不再失败。

## v0.4.0 — 2026-11-30

From a personal tool to a team workspace: set up entirely in the browser, read-only project members, an Activity home page, and agents that can hand work to other projects.

### Added

- Setup in the browser: after `vinezd install` your browser opens and you're signed in as admin with a one-time link, no password to copy. A setup page then walks you through the rest: install Claude Code or Codex with one click, connect a model service, and import the projects found in your recent Claude Code sessions, or create an empty one. Over ssh or without a desktop, the link is printed instead.
- Model services: run agents on DeepSeek, Kimi, GLM, Alibaba Cloud Bailian or any compatible endpoint, set up on the web for both Claude Code and Codex. vinez keeps the key itself and never edits your own Claude Code or Codex settings.
- Read-only project members: they can browse the project and start tasks that look things up or answer questions, but those tasks can't change the project's files, and they can't direct a colleague's task.
- Agents can hand off work that belongs to another project as a new task in that project. When it finishes, its result is sent back to the original task.
- Web: a new "Activity" page, now the home page for team members. Questions waiting for your answer are listed on their own (pinned to the right on wide screens) and can be answered in place; below, each of your tasks gets one card with its latest updates and whether the agent is working right now.
- IM: `/todo` lists the tasks waiting for your answer, with the question. Reply `#N <your answer>` to answer.
- Task page: the message timeline is now a "Conversation" tab next to Terminal, Changes and Replay, and it opens by default unless the agent is working. When the agent is waiting for your answer, its question is highlighted and the message box turns into a reply box. On wide screens an overview column shows who started the task, who gets notified, what was delivered, which files changed, and the attachments you sent.
- System notifications on the desktop app and in the browser: turn them on in "My settings" to get a notification when a task asks you something, and optionally when one of your tasks finishes or fails. Browsers only allow this on https or localhost addresses; on phones, keep using your chat app.
- Web: "My settings" for language, light/dark theme, font size and content width. ⌥C opens "New task" from anywhere, with the project preselected and your draft kept if you close it.
- Claude Code: when a background subagent hits Claude Code's built-in safety prompt (e.g. a risky `rm -rf`), the task shows "has a question" and the command is sent to you in IM. Reply "allow" to approve; any other reply denies it and is passed on to the agent. It is denied if no one replies within 60 minutes. Previously such a task silently hung until someone opened its terminal.
- Desktop app: a "Bypass local proxy for cross-network connections" option in the connection indicator. Turn it off if your company requires all traffic to go through its VPN.

### Changed

- Claude Code deletes session history after 30 days. A task older than that now picks up again when you reply: a new session starts with the task's full record, instead of an error asking you to start over.
- Web: searching on the board or in the "Jump to task" box (⌥T) now also matches what was said in the task and its results, the same as `/search` in IM. Tasks found this way show the matching line.
- IM: asking "which task was the one where we discussed the icons?" now searches your past tasks for that clue instead of showing your whole task list. `/search` also matches what was said in a task, and multiple words must all match.
- IM: when you send an image or file first and type the message afterwards, vinez now waits up to 60 seconds for the text instead of 10.
- Computer use: a task that stops using the desktop releases it after 60 seconds so other tasks can take over, and the screen won't lock from inactivity while an agent is using it.
- Scheduled tasks: each run is told which task the previous run was, so jobs like "what changed since yesterday" compare against the right one.
- Web: agent results are labeled "Done" / "Not done" instead of "Submitted"; markdown tables span the full text width.
- IM notifications: "done", "has a question", "paused" and "reclaimed" now start with an icon like the others; in direct chats, notifications posted into a thread no longer @-mention you.
- IM notifications: vinez's own credentials (channel secrets and tokens, API keys) are masked if an agent's message happens to include them.

### Fixed

- A task could hang when a subagent and the main agent asked a question at the same time.
- A task stayed "Done" while the agent kept working on a message that arrived just as it finished.
- A task started right before vinez restarted was reported as failed instead of being started again.
- Preview links went dead a few seconds after the task finished; they now last as long as the preview itself.
- Links through the jump host could reach the wrong service after a reconnect ("Client sent an HTTP request to an HTTPS server").
- WeCom: the bot could stay offline after a network drop or sleep until vinez was restarted. Slack disconnects are now reported too.
- When you add to a task from another thread, the reply now goes to the task's original thread, with a link left in the new one.
- Agent messages that number groups as `1)` `2)` … no longer get renumbered into one continuous list, in IM and on the web.
- Web: files in another project's repo that you have access to no longer show "path out of bounds".
- Web: the image viewer no longer drifts while zooming; the timeline no longer jumps to the bottom while you scroll up; the "disconnected" banner clears by itself; on phones the "New task" dialog stays above the keyboard.
- Changing the admin password on the web now completes "Change the initial password" in the setup checklist.
- Desktop app on Windows and macOS: with a proxy such as Clash in TUN mode, connecting from another network now goes peer-to-peer instead of through a slow relay, and a direct connection recovers by itself after a brief relay outage.
- App: pairing a new device no longer locks out already-paired devices for the next 10 minutes.
- Desktop app (macOS): dragging files into the reply box works again.
- macOS: `vinezd install` and `vinezd upgrade` failed with `Bootstrap failed: 5: Input/output error` on Macs that had run an earlier version's install or uninstall (or had vinezd turned off under Login Items).

---

一句话：从个人工具到团队工作台——在浏览器里完成安装引导、项目只读成员、「动态」首页、agent 能把别的项目的活派出去。

### 新增

- 浏览器里完成安装引导：`vinezd install` 装完自动打开浏览器，用一次性链接直接以管理员身份登录，不用抄密码。接着引导页带你做完剩下的事：一键安装 Claude Code 或 Codex、接模型服务、从最近的 Claude Code 会话里找出项目勾选导入，或新建一个空项目。ssh 登录或没有图形界面时改为打印这条链接。
- 模型服务：在网页上让 Claude Code 和 Codex 接 DeepSeek、Kimi、GLM、阿里云百炼或任意兼容地址。密钥由 vinez 自己保管，不改你本机 Claude Code / Codex 的设置。
- 项目只读成员：能浏览项目、派查询和问答类任务，但这些任务改不了项目里的文件，也不能指挥同事的任务。
- agent 遇到属于别的项目的活，可以在那个项目里新建一个任务交出去，那边做完结果自动送回原任务。
- 网页：新增「动态」页，作为团队成员的首页。等你回答的问题单独列出（宽屏钉在右侧），可就地回答；下面每个你参与的任务一张卡，带最近动静，也看得出 agent 此刻在不在干活。
- IM：`/todo` 列出在等你回答的任务和问题原文，回「#N 答复」即可回答。
- 任务页：消息时间轴改为「对话」标签，与终端、改动、回放并列，agent 不在干活时默认打开。agent 在等你回答时问题高亮、输入框变成回复框。宽屏多一列概况：谁发起的、通知谁、交付了什么、改了哪些文件、你发过的附件。
- 网页：「我的设置」可调语言、日间/夜间主题、字号、内容宽度。⌥C 随处新建任务，预选项目，关掉对话框草稿还在。
- Claude Code：后台子 agent 撞上 Claude Code 内置的危险命令确认（如有风险的 `rm -rf`）时，任务显示「有问题要你回答」，命令发到 IM。回「允许」放行，回别的即拒绝并把这句话转给 agent；60 分钟没人回则拒绝。此前这种任务会一直挂着，直到有人打开它的终端。
- 桌面客户端：连接指示里新增「跨网连接绕过本机代理」开关。公司要求所有流量必须走 VPN 时可以关掉。

### 变更

- Claude Code 的会话记录只保留 30 天。超过 30 天的任务，现在回一句话就能接着干：按任务完整记录起一个新会话，不再报错让你重新派活。
- 网页：看板搜索框和「跳到任务」浮层（⌥T）也会搜任务里说过的话和交卷报告，与 IM 的 `/search` 一致；这样搜出来的任务会显示命中的那句话。
- IM：问「之前我们探讨过图标的是哪个任务来着」这类话，会按线索搜过往任务，不再回一整张任务列表。`/search` 也会匹配任务里说过的内容，多个词须同时命中。
- IM：先发图片或文件、再打字说明时，最多等 60 秒（原来 10 秒）等你把话打完再处理。
- 操作桌面（computer use）：任务停手 60 秒就让出桌面给别的任务，agent 操作桌面期间屏幕不会因闲置而锁上。
- 定时任务：每次运行会告诉 agent 上一次运行是哪个任务，「跟昨天比有什么变化」这类活能对照上正确的那一次。
- 网页：agent 的结果标为「已完成」/「未完成」，不再是「已提交」；markdown 表格铺满正文宽度。
- IM 通知：「已完成」「有问题要你回答」「停在这儿了」「进程已回收」也和其他通知一样带上图标；单聊里投进话题的通知不再 @ 你。
- IM 通知：agent 的消息里如果带出了 vinez 自己的凭据（各通道的 secret / token、API key），推送前会被隐去。

### 修复

- 子 agent 和主 agent 同时提问时任务会卡死。
- 刚交卷时进来一条消息、agent 接着干活，任务却一直显示「已完成」。
- vinez 重启前一刻刚起的任务被报失败，现在会重新开始。
- 预览链接在任务结束几秒后就打不开，现在与预览本身同寿。
- 经跳板机的链接在重连后可能指到错的服务（报「Client sent an HTTP request to an HTTPS server」）。
- 企微：断网或睡眠恢复后机器人可能一直离线到重启 vinez。Slack 断开现在也会报出来。
- 从另一个话题追加到已有任务时，回复回到任务原来的话题，新话题里留一条带链接的指路。
- agent 用 `1)` `2)` 分组编号的消息不再被续成一整串编号，IM 与网页都是。
- 网页：你有权限的其他项目仓库里的文件不再报「路径越界」。
- 网页：图片查看器缩放时不再往外飘；往上翻看对话时不再被拽回底部；「连接已断开」横幅恢复后自己消失；手机上新建任务对话框不再被键盘挡住。
- 在网页上改掉 admin 密码后，首次使用清单里的「修改初始密码」会显示已完成。
- 桌面客户端（Windows、macOS）：开着 Clash 等代理的 TUN 模式时，从别的网络连回来也能点对点直连，不再绕中转变慢；中转短暂中断后直连也能自己恢复。
- App：配对新设备后，已配对的设备不再在接下来 10 分钟里连不上。
- 桌面客户端（macOS）：拖文件进回复框恢复正常。
- macOS：装过或卸载过旧版本的 Mac（或在「登录项」里关掉过 vinezd），`vinezd install` / `vinezd upgrade` 会报 `Bootstrap failed: 5: Input/output error` 装不上。

## v0.3.9 — 2026-11-09

Scheduled work that agents set up themselves, a dedicated-account install on macOS, your own relay for the app, and full-screen files and diffs on the web.

### Added

- Agents can schedule work inside vinez: check back on a task later, start a new task on a recurring schedule, or run a command on a schedule without an agent. You no longer have to install anything by hand. Scheduled check-backs can be cancelled on the web without touching the task.
- Recurring tasks include the run time in their title.
- macOS: vinez can run under a dedicated account that never logs in to the desktop (`sudo vinezd install --system --user <account>`).
- The app can connect from other networks through a relay you host yourself.
- Web: files and diffs can go full screen, every diff has "Open in files", and ⌥T jumps to a task.
- Replays of running tasks now update as the task goes, and long sessions load faster.
- Slack: tables, headings and lists in messages now display properly.

### Changed

- The `builtin_cross_network` setting is now `app_cross_network` (`builtin` / `off` / your own relay address). If vinez won't start after upgrading, rename it in `~/.vinez/config.yaml` (`on` → `builtin`, `off` → `off`).
- The task sidebar uses the same filters as the board, and its finished group shows only the 6 most recently opened tasks.

### Fixed

- Questions and analysis tasks close once answered, instead of staying open waiting for you.
- A message the system recognizes as a follow-up goes to that task, instead of asking you to confirm.
- Feishu: files attached to rich-text messages are no longer dropped.
- The changes panel no longer freezes when a project has a very large number of untracked files.
- In the desktop and mobile apps, confirmation prompts now actually ask before going ahead.
- Android app: links open in the system browser.
- Delivery links no longer go through the jump host when you're already on the same network.
- macOS: Claude Code signed in with a credentials file is no longer reported as not logged in.
- The connection indicator no longer stays on "checking" forever.

---

一句话：agent 能自己约定时任务；macOS 支持专用账户安装；App 可走自建中继；网页上的文件与 diff 可全屏。

### 新增

- agent 可以在 vinez 里约定时任务：过一阵回来复查任务、按周期新建任务，或按周期直接执行命令（不起 agent）。不用再手工安装任何东西。约好的复查可在网页上单独取消，任务本身不受影响。
- 周期任务的标题带上本次运行时刻。
- macOS：vinez 可以跑在从不登录桌面的专用账户下（`sudo vinezd install --system --user <账户>`）。
- App 从别的网络连回来时，可以走你自己搭的中继。
- 网页：文件与 diff 可全屏，所有 diff 处都能「在文件区打开」，⌥T 跳到任务。
- 运行中任务的回放会跟着实时更新，长会话打开更快。
- Slack：消息里的表格、标题、列表能正常显示了。

### 变更

- 配置项 `builtin_cross_network` 改名为 `app_cross_network`（取值 `builtin` / `off` / 自建中继地址）。升级后若 vinez 起不来，在 `~/.vinez/config.yaml` 里手动改名即可（`on` → `builtin`，`off` → `off`）。
- 任务栏与看板筛选对齐，「已结束」组只放最近打开的 6 个。

### 修复

- 查询、分析类任务答完即结束，不再挂着等你定夺。
- 被判定为追加的消息直接进那个任务，不再反问你确认。
- 飞书：富文本消息里的附件不再丢。
- 项目里未跟踪文件特别多时，改动面板不再卡死。
- 桌面与手机客户端里，二次确认会真的先问你再执行。
- 安卓 App：链接交给系统浏览器打开。
- 已在同一网络内时，交付链接不再绕跳板机。
- macOS：用凭据文件登录的 Claude Code 不再被判为未登录。
- 连接指示不再一直停在「正在检测」。

## v0.3.8 — 2026-11-02

DingTalk support, agents that can operate the Mac desktop, your own MCP servers in tasks, and fixes for setups using a company gateway or local models.

### Added

- DingTalk is now supported as a chat app, alongside WeCom, Feishu and Slack.
- On macOS, agents can see and operate desktop apps (screenshots, clicks, typing) for work that has no command line. You can see where it's pointing, and it waits while you're using the mouse or keyboard.
- MCP servers you've set up for Claude Code or Codex, globally or in a project, are now available in tasks.
- File preview: single-clicking a file opens it in a preview tab that the next click replaces; double-click it or start editing to keep it open.

### Changed

- Adding a project: the import button now says exactly what will be imported, subfolders are no longer all selected by default, and pressing Enter in the path box browses there instead of importing.
- The root folder and your home folder can no longer be added as a project.
- Previews an agent left running are stopped 3 days after the task is finished.
- Changing someone's password now tells you it will sign them out of all their apps and clients.

### Fixed

- New Claude Code tasks start about 30 seconds sooner.
- Claude Code connected through a company gateway: the health check no longer says "not logged in", and chat messages are routed again.
- Codex using a gateway key or local models (Ollama, LM Studio) is no longer reported as not logged in.
- Linux: tasks could fail to start after a network share on the machine went offline, until vinez was restarted.
- If you're watching a task's terminal on the web, others in the chat still get notified when it finishes.
- Telling an agent its result looks good no longer closes the task and drops what you said next; tasks close only when you clearly say you're done.
- Quoting your own earlier message no longer creates an empty new task.
- Tasks in a project folder that was moved (with a link left in its place) can be resumed again.
- Opening a Codex task's page no longer cancels the question the agent is waiting on.
- Slack and Feishu: if an attachment can't be downloaded you're now told, and brief network hiccups are retried.
- The client no longer reports a lost connection as "session expired, please pair again".

---

DingTalk 接入、agent 可操作 Mac 桌面、任务里可用你自己配的 MCP，以及公司网关 / 本机模型配法下的若干修复。

### 新增

- 支持钉钉，与企微、飞书、Slack 并列。
- macOS 上 agent 可以看见并操作桌面应用（截屏、点击、打字），处理没有命令行的活；能看到它指向哪里，你在用鼠标键盘时它会等你停手。
- 你给 Claude Code 或 Codex 配的 MCP（全局或项目级）现在在任务里也能用。
- 文件预览：单击文件以预览 tab 打开，再单击别的文件原地替换；双击或开始编辑即固定。

### 变更

- 添加项目：导入按钮直说要导入什么，子目录默认不再全选，地址框回车改为「去那儿看看」而不是直接导入。
- 根目录与家目录不能再被添加为项目。
- agent 留下的预览在任务结束满 3 天后自动停掉。
- 修改他人密码时会提示：此人所有 App 与客户端都将退出登录。

### 修复

- 新建 Claude Code 任务启动快了约 30 秒。
- 通过公司网关使用 Claude Code 时，体检不再报「未登录」，聊天消息也恢复路由。
- Codex 使用网关密钥或本机模型（Ollama、LM Studio）时不再被判为未登录。
- Linux：机器上的网络共享掉线后任务可能起不来，直到重启 vinez。
- 你在网页上盯着任务终端时，聊天里的其他人照常收到完成通知。
- 对 agent 的结果说「可以」不再结束任务、吞掉你后面的话；只有明确说收工才会结束。
- 引用自己先前的消息不再建出一个空任务。
- 项目目录被挪走（原地留了链接）后，任务可以重新续跑。
- 打开 Codex 任务页面不再取消 agent 正在等的提问。
- Slack 与飞书：附件下载失败时会告诉你，短暂的网络抖动会自动重试。
- 客户端连不上时不再显示成「登录已失效，请重新配对」。

## v0.3.7 — 2026-10-28

Agents can look up past tasks, easier code reading in file preview, a connection indicator in the client, and a fix for Feishu bots that silently stopped receiving messages.

### Added

- Agents can look up past tasks by number or keyword, so "see task 3210" or "the one we did before" just works.
- File preview: ⌘/Ctrl+click a name to jump to where it's defined, see who last changed each line, and go back/forward anywhere in the app.
- In a task's thread, commands vinez doesn't recognize go straight to the agent working on that task.
- The client's top bar shows your connection status and speed, and when it can't connect directly it tells you what's likely wrong.
- The active-task button in the project header opens the task directly, or lets you pick one when there are several; the board link is always there, even with no active tasks.

### Changed

- Tasks interrupted for more than an hour (e.g. the machine was down overnight) no longer pick up where they left off on their own; they pause and ask you what to do. Short interruptions still resume automatically.
- Without a chat app connected, links to delivered files now appear in the task's conversation.

### Fixed

- Feishu: the bot could stay online but stop receiving messages; it now recovers on its own.
- A closed task could still carry out leftover work afterwards.
- A task that failed right at startup was marked as failed; it now starts again, and replying "continue" retries under the same task number.
- Codex tasks no longer leave a process running in the background.
- The app no longer stays disconnected after vinez restarts on the server.
- The desktop client on the same machine as vinez stays connected when you switch networks.
- Replying "no" when vinez guesses which task you mean no longer adds your message to that task anyway; replies in a thread whose request never became a task no longer go to an unrelated task.
- Attachments and notes sent along with an answer to vinez's question are no longer lost.
- The task's Changes panel no longer misses changes when a task works on the same repository in two places.
- Feishu: numbered options in an agent's question no longer show as a/b/c.
- Logs no longer fill up with repeated reconnect warnings during long network outages.

---

**agent 可查过往任务、文件预览更便于读代码、客户端加连接指示，以及修复飞书机器人静默收不到消息。**

### 新增

- agent 可按任务号或关键词查过往任务，「参考任务 3210」「之前做过的那个」直接可用。
- 文件预览：⌘/Ctrl+点击名称跳到定义处、查看每行最后由谁改的，全站统一后退/前进。
- 任务话题里发 vinez 不认识的命令，直接交给该任务的 agent。
- 客户端顶栏显示连接状态与速度，直连不上时提示可能的原因。
- 项目头的活跃任务入口直达任务，多个时弹清单选；没有活跃任务时看板入口也常驻。

### 变更

- 任务被中断超过 1 小时（如机器隔夜宕机）不再自动接着干，改为停下来问你怎么办；短中断照旧自动续跑。
- 未接聊天软件时，交付的文件链接会出现在任务对话里。

### 修复

- 飞书：机器人可能显示在线却收不到消息，现在能自动恢复。
- 已关闭的任务之后仍可能执行残留的操作。
- 刚启动就出错的任务被判失败；现在会自动重新开始，回「继续」可在同一任务号下重来。
- Codex 任务不再在后台留下常驻进程。
- 服务器上的 vinez 重启后，App 不再一直连不上。
- 与 vinez 在同一台电脑上的桌面客户端，换网络后不再断连。
- vinez 猜测你指的是哪个任务时回「不是」，消息不再仍被追加进那个任务；原请求没建成任务的话题里回复，不再落进无关任务。
- 回答 vinez 提问时附带的附件与说明不再丢失。
- 任务在同一仓库的两处干活时，改动面板不再漏掉改动。
- 飞书：agent 提问里的编号选项不再显示成 a/b/c。
- 长时间断网时，日志不再刷屏重复的重连告警。

## v0.3.6 — 2026-10-19

Tasks resume on their own after a daemon restart, HTML preview, task status on Feishu/Slack threads, and a security fix for the web login.

### Added

- Tasks interrupted by a daemon restart continue automatically.
- Preview HTML files in the project workspace, as if the folder were served locally (best for simple pages).
- Feishu replies to a task in a topic thread by default.
- Slack threads and Feishu topics show the task's status as an emoji on the root message.
- Quick open (⌥P), go to line (⌥L) and find in file now have buttons, so they work on phones too.
- The macOS client's title bar blends into the page, giving more vertical space.

### Changed

- The iOS app now requires iOS 15.0 or later.

### Fixed

- Security: a page served from another port on the same host could act with your login.
- WeCom: messages containing terminal color codes could drop the WeCom connection.
- Cross-network connections no longer break when the daemon machine runs a proxy in TUN mode (e.g. Clash).
- If the daemon starts while the network is down, paired devices stay paired and cross-network access returns on its own once the network is back.
- Feishu: the connection recovers by itself when Feishu revokes its token early.
- Feishu: replies in a topic no longer re-post the root message (and its images).
- Feishu: commands sent in the main chat stay there; `/bind` replies with the code directly.
- An image sent in a task's thread no longer goes to a different task.
- Replying to a question after the agent's process was reclaimed now delivers the original question along with your answer.
- An agent waiting for a background command is no longer flagged as stalled.
- Markdown previews no longer show a blank page on older WebKit.
- Terminal: full-width punctuation from Chinese input methods types correctly; clicking no longer starts a selection or needs a second tap.
- Ctrl+Enter to send no longer opens a context menu in the macOS client.
- The client no longer hangs on "Connecting…" when you quit while offline; pairing errors are clearer and translated.
- The task initiator on board cards is no longer cut down to "…".
- Top-bar buttons in the client stay clickable while a page is loading, and double-clicking the title bar no longer selects text.

---

**daemon 重启后任务自动续跑、HTML 预览、飞书/Slack 话题上显示任务状态，以及一处网页登录态的安全修复。**

### 新增

- 被 daemon 重启打断的任务自动续跑。
- 项目工作台里可直接预览 HTML 文件，效果等同在所在目录起一个本地服务（适合简单页面）。
- 飞书默认在话题里回复任务。
- Slack thread 与飞书话题的根消息上用表情显示任务状态。
- 快速打开（⌥P）、跳到行（⌥L）、文件内查找补上按钮，手机上也能用。
- macOS 客户端标题栏融入页面，竖向空间更大。

### 变更

- iOS App 最低要求 iOS 15.0。

### 修复

- 安全：同一主机其他端口上的页面可冒用你的登录态。
- 企微：带终端颜色码的消息可能掐断企微连接。
- daemon 机器开着 TUN 模式代理（如 Clash）时，跨网连接不再失效。
- daemon 启动时网络不通，已配对设备不再失联，网络恢复后跨网入口自动重新可用。
- 飞书：token 被提前作废时自动恢复连接。
- 飞书：话题内回复不再重贴根消息（及其中的图片）。
- 飞书：主会话里发的命令留在主会话；`/bind` 直接回复配对码。
- 发在任务话题里的图片不再归到另一个任务。
- agent 进程被回收后再回答它的提问，回复会连同原提问一起送达。
- agent 等后台命令跑完时，不再被当成卡住。
- 旧版 WebKit 上 Markdown 预览不再白屏。
- 终端：中文输入法的全角标点能正常输入；单击不再误触划选、也不用点两下。
- macOS 客户端里 Ctrl+Enter 发送后不再弹出右键菜单。
- 断网时退出客户端不再卡在「正在连接…」；配对报错更清楚，并有英文。
- 看板卡片上的发起人不再被挤成「…」。
- 页面加载时客户端顶栏按钮可正常点击，双击标题栏不再选中文字。

## v0.3.5 — 2026-10-10

Workspace search, a swipeable image viewer, faster remote connections, and a Slack stability fix.

### Added

- Full-text search across the project workspace (⌥⇧F).
- Find in page (⌘F / Ctrl+F) in the desktop client; in a file preview it searches only that file.
- Images in file previews, Markdown, session replay, the task timeline and feedback can be browsed left/right in the viewer.
- Switching back to the board returns you to the list or task you were last on.
- Audio and video remember their playback position when you switch tabs.
- `vinezd pair` issues a pairing code on the server itself, with an optional validity period.

### Changed

- Clients connected through the relay switch back to a direct connection as soon as one becomes reachable.
- Closing a file tab returns to the one you viewed before it.

### Fixed

- Slack: a dropped connection could crash the daemon.
- Slack: attachment downloads only send the bot token to Slack's own domains.
- Relative links in Markdown previews no longer open a blank page.
- Videos can go full screen in the macOS client.
- Opening a Markdown file from search scrolls to the matching line.
- The file path in previews no longer overlaps on phones.

---

**工作区全文搜索、可左右翻看的图片查看器、异地连接更快，以及一处 Slack 稳定性修复。**

### 新增

- 项目工作台支持全文搜索（⌥⇧F）。
- 桌面客户端支持页内查找（⌘F / Ctrl+F）；在文件预览里只搜当前文件。
- 文件预览、Markdown、会话回放、任务时间线与反馈里的图片，可在查看器中左右翻看。
- 从别的页面切回看板时，回到上次停留的列表或任务。
- 切换 tab 后，音视频记住播放位置。
- `vinezd pair` 可在服务器本机签发配对码，并可指定有效期。

### 变更

- 经中继连接的客户端，一旦直连可用就自动切回直连。
- 关掉文件 tab 后，回到之前看过的那一个。

### 修复

- Slack：连接中途断开可能导致 daemon 崩溃。
- Slack：下载附件时，bot token 只发往 Slack 自己的域名。
- Markdown 预览里的相对链接不再打开白屏。
- macOS 客户端里视频可以全屏。
- 从搜索结果打开 Markdown 文件，会滚到命中的那一行。
- 手机上文件预览的路径不再叠字。

## v0.3.4 — 2026-10-02

Fixes for tasks that could hang or stop mid-work, plus audio/video and diagram previews in the web UI.

### Added

- Preview audio and video files in the project workspace.
- Mermaid diagrams in Markdown render, with full-screen zoom and copy/download as an image.
- Images in file previews and Markdown open full screen.
- Refreshing the file tree, Git panel or Changes panel also reloads the file or diff you are viewing.

### Fixed

- Codex: when the quota ran out, a task could sit in "running" for hours without telling you.
- Replying "looks fine" while the agent was still working could stop it mid-task.
- A message with an attachment could get stuck in the agent's input box and never be sent.
- A follow-up to a finished task continues that task, instead of starting a new one.
- Task numbers on separate lines now address every one of them.
- Copy works when the web UI is opened over plain http on the LAN.
- Switching between file tabs returns you to where you were reading, instead of the top.
- App: dropdown options needed two clicks while a Chinese input method was active.
- App: over a poor cross-network connection the first screen could load forever; it now shows an error with a Reload button.
- App: with a system proxy (e.g. Clash) running, an unreachable server address was not skipped in favor of a working one.

---

**修掉几处会让任务挂住或半途被停的问题，网页上能预览音视频和图表。**

### 新增

- 项目工作台可以预览音视频文件。
- Markdown 里的 mermaid 图会渲染，可全屏缩放、复制或下载为图片。
- 文件预览与 Markdown 里的图片可点开全屏查看。
- 刷新目录树、Git 面板或「文件改动」时，正在看的文件或 diff 一并重新加载。

### 修复

- Codex：额度用完后，任务可能一直停在「进行中」几个小时，不给任何提示。
- agent 还在干活时回一句「看过了，没问题」，可能把它半途停掉。
- 带附件的消息可能卡在 agent 的输入框里，一直没发出去。
- 给已完成的任务补一句话，会接着那个任务做，不再另开新任务。
- 分行写的多个任务号，现在每个都会收到。
- 局域网 http 访问网页时，复制不再失效。
- 在文件 tab 之间切换，回来时停在刚才读到的位置，不再回到顶部。
- App：开着中文输入法时，下拉选项要点两下才选中。
- App：跨网络连接质量差时，首屏可能一直加载不完；现在会提示失败并给出「重新加载」按钮。
- App：开着系统代理（如 Clash）时，连不上的服务器地址不会被跳过、换用能连上的那个。

## v0.3.3 — 2026-09-24

A stability fix for Slack, fewer duplicate notifications, and you can now message a task from the web UI at any time.

### Added

- **Message a task from the web UI at any time** — not only when the agent is asking; no need to switch to the terminal.
- The message timeline shows who said what, instead of labeling every message "me".
- `/list` shows tasks waiting on you first, with a count per status on the first line.
- Code blocks in Markdown have a copy button.
- Switching between editing and previewing a file keeps your place.

### Fixed

- Slack: a connection fault could crash the whole daemon.
- Notifications could arrive once per bound chat app instead of once, after replying from the web UI.
- Replying "looks good" to an agent's question closed the task before the agent could wrap up (e.g. commit).
- A file too large for WeCom to deliver is reported to you, instead of being treated as a message.
- Large WeCom attachments no longer use memory in proportion to file size.
- The board's last column is renamed "Cancelled / Failed" — cancelled tasks were always there.

---

**Slack 的一处稳定性修复、重复通知收敛，网页上任何时候都能给任务补一句话。**

### 新增

- **网页上任何时候都能给任务补一句话** —— 不必等 agent 提问，也不必再绕去终端。
- 消息时间线标出是谁说的，不再一律标「我」。
- `/list` 先列等你处理的任务，首行给出各状态计数。
- Markdown 代码块右上角加了复制按钮。
- 文件在编辑与预览之间来回切换，不再丢掉位置。

### 修复

- Slack：一次连接故障可能把整个 daemon 带崩。
- 在网页上回过话之后，通知会按你绑定的聊天通道各收一份，现在只收一份。
- agent 提问时回一句「没问题了」，任务会在 agent 收尾（如提交代码）之前被关掉。
- 企微送不来的超大文件会告诉你，不再被当成一句话处理。
- 企微大附件的内存占用不再随文件大小增长。
- 看板最后一列改叫「取消 / 失败」——被取消的任务一直在这列里。

## v0.3.2 — 2026-09-15

Files in the project workspace are now editable from the web UI, plus a round of fixes for message delivery between you and the agent.

### Added

- **Edit files in the project workspace** — click Edit on any text file; saving commits that one file, attributed to you.
- Markdown preview: images render, YAML frontmatter shows as a file-info block, and unsaved drafts are previewed (labeled as such).
- Adding a project: browse and pick the directory instead of typing an absolute path.
- File tree: Refresh / Collapse all stay pinned at the top; the active file tab scrolls into view.

### Fixed

- Long messages sent to an agent could be silently truncated — it received only the tail.
- Codex: an answer you gave could be lost if the agent's turn had already ended.
- Codex: when the model is at capacity, the real reason is reported instead of a generic "check your login" hint.
- A batch of messages forwarded into chat is handled as one request, no longer split across several tasks.
- Two messages sent seconds apart in the same chat thread no longer create a duplicate task.
- Long Chinese text was rejected as "binary" on save.

---

**项目工作台的文件可以直接在网页上改了**，其余是人与 agent 之间消息投递的若干修复。

### 新增

- **在项目工作台里编辑文件** —— 文本文件上点「编辑」，保存即以你的名义提交这一个文件。
- Markdown 预览：图片能显示了、YAML frontmatter 单独呈现为文件元信息、未保存的草稿也能预览（并标明看的是草稿）。
- 添加项目时点着选目录，不必手打绝对路径。
- 文件树的「刷新 / 全部折叠」固定在顶部；激活的文件 tab 自动滚进视野。

### 修复

- 发给 agent 的长消息可能被静默截断，它只收到末尾一段。
- Codex：agent 那一轮已经结束时，你回的话会丢。
- Codex：模型额度占满时报出真实原因，不再提示「检查登录态」。
- 转发进聊天的一批消息按一件事处理，不再裂成几个任务。
- 同一条聊天线里相隔几秒连发两句，不再建出重复的任务。
- 中文长文保存时被判成二进制。

## v0.3.1 — 2026-09-09

**The iOS app is now on the App Store.** Plus a round of fixes across the web UI and clients.

### Added

- **iOS app on the App Store** — see the [download page](https://vinez.ai/download). The Android APK still ships via GitHub Releases.
- Web file tabs: close others / to the right / to the left / all (right-click a tab, or the ⋯ at the end of the tab bar).
- Manual refresh for the project file tree.
- Stale worktrees are swept on a timer (hourly; `VINEZ_WORKTREE_SWEEP_INTERVAL`, `0` disables).
- `install.sh` follows the system language (English / Chinese).

### Fixed

- Keystrokes typed into the web terminal while an agent is still starting are no longer lost.
- `/list` in chat sorts by recent activity, so a long-running task waiting on you stays visible.
- Windows client: "About Vinez" did nothing.
- iOS permission prompts follow the system language.
- System status page: settings layout and localized hints.

### Other

- Android APK: 142MB → ~54MB (arm64 only).
- Public-facing docs (repo README, LICENSE, offline package README, website terms & privacy) are now English first.

---

**iOS App 已上架 App Store**，其余是网页与客户端的若干修补。

### 新增

- **iOS App 已上架 App Store**，见[下载页](https://vinez.ai/download)；Android 仍从 GitHub Releases 取 APK。
- 网页文件 tab 批量关闭：关闭其他 / 右侧 / 左侧 / 全部（tab 上右键，或点 tab 条右端的 ⋯）。
- 项目工作台文件树支持手动重取。
- 陈旧 worktree 定时自动清理（默认每小时，`VINEZ_WORKTREE_SWEEP_INTERVAL` 可调、置 0 关闭）。
- 安装脚本 `install.sh` 按系统语言中英双语。

### 修复

- agent 启动期间你在网页终端敲的字不再丢。
- 聊天里的 `/list` 按最近有动静排序，正等你回话的长任务不会被挤出列表。
- Windows 客户端「关于 Vinez」点了没反应。
- iOS 权限说明跟随系统语言。
- 系统状态页设置区块布局与多语言提示。

### 其他

- Android APK 从 142MB 降到约 54MB（只保留 arm64）。
- 对外文档（仓库首页、LICENSE、离线包 README、官网条款与隐私页）统一英文在前。

## v0.3.0 — 2026-09-05

**首个公开版本。** 一套 AI 工程能力，整个团队随时调用。

Vinez 是装在团队一台常开机器上的服务端（`vinezd`）：成员从聊天、网页或终端发一句工程需求，
它在正确的项目环境里持续执行到交付，需要人时主动来问。

### 服务端

- 一行装完并注册成常驻服务：`curl -fsSL https://vinez.ai/install.sh | sh`，
  随后 `vinezd install` / `info` / `doctor` 管常驻、看入口、体检环境。
- 支持 macOS 与 Linux（Apple Silicon / Intel / x86_64 / arm64 四个包）；联网一行装完，内网/无外网机器解压同一个包 `./vinezd install` 即可。
- 任务在隔离的 git worktree 里由 coding agent 执行，**终端全程可写**——想自己上手就直接在网页终端里敲。
- 支持 Claude Code 与 Codex CLI 两种执行 agent；只装了其中一个的机器开箱即跑（默认值按本机实况自适应）。
- 聊天通道已接**企业微信、飞书、Slack** 三家，各自凭据独立，配了哪个起哪个；一个都不配也能用（本地模式）。
- 智能路由把一条消息判成「对谁、做什么」，认得对话线、任务号与项目，判不准会来问一句。
- 网页看板：任务分派与跟进、项目工作台、文件与 git 面板、会话回放、token 用量、成员与权限。
- 免费版可同时进行 5 个任务（成员、项目、通道均不限）；需要更多并行可导入扩容包，
  见 [容量与授权](https://vinez.ai/download)。

### 客户端

- **桌面客户端**：macOS（通用包，Apple Silicon 与 Intel 同一个 `.dmg`）与 Windows。Dock / 任务栏常驻，内嵌控制台与本机安全代理。
  - Windows 安装包这一版暂未做代码签名，首次运行需点「更多信息 → 仍要运行」。
  - 四端（macOS / Windows / Android / iOS）均支持点对点跨网直连：不装 VPN、不开公网端口，在任何网络下都能连回自己团队那台服务端。
- **Android / iOS App**：出门在外收到「有问题需要你回答」，掏出手机看现场、回一句让它接着跑。
  首次进入用聊天里的 `/bind` 配对码登录，不必另开账号密码。
- 手机与 macOS 客户端在任何网络下都能连上自己团队那台服务端：不装 VPN、不开公网端口。
- 桌面与 Android 客户端会自己从团队的服务端拿更新（下载后校验签名再安装，签名不符即拒绝）；iOS 走 App Store。

### 安全

- agent 进程有 OS 级写边界（macOS Seatbelt），拒绝写「发起人无权项目」的目录，并护住 Vinez 自身状态。
- 越界提交出口检测：跨项目的改动会被归因到发起人并告警。
- 全部产物随发布提供 SHA256 校验和；macOS 包已签名并经 Apple 公证。
