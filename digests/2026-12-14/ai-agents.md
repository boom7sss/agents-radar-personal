# OpenClaw 生态日报 2026-12-14

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-14 14:06 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

# OpenClaw 项目动态日报 — 2026-12-14

> 数据来源：github.com/openclaw/openclaw ｜ 统计窗口：过去 24 小时

---

## 1. 今日速览

过去 24 小时项目保持高度活跃：Issues 更新 500 条（新开/活跃 362、关闭 138），PR 更新 500 条（待合并 280、已合并/关闭 220），并发布 3 个版本（含 1 个 beta、1 个正式版、1 个 gateway-only `extended-stable`）。

版本节奏以“会话状态 + 权限一致性”为主线：beta 版聚焦 GPT-6.3 Astra 的 Persistent reasoning 稳定性，正式版修复群组工具/媒体权限跟随请求者、以及网关重启与中断投递的现场保留。

健康度方面，关闭率上升（Issues 关闭 138/500，PR 合并或关闭 220/500）是积极信号，但积压中仍有多个 P0/P1 历史缺陷（如 #203134、#90840、#121558）跨数月未解，且新报缺陷集中在 Windows 安装/更新链路与 Gateway 主线程阻塞，稳定性风险尚未收敛。

---

## 2. 版本发布

### v2026.12.12-beta.3
- **要点**：Persistent reasoning 增强——在开启/关闭 Persistent reasoning 切换时保持 GPT-6.3 Astra 会话持续响应；重新打开已压缩会话时恢复 deadline；压缩后将已完成的工具结果回投递至原始响应（#218793 等）。*(摘要在源数据中被截断)*
- **破坏性变更**：源材料未提及。
- **迁移注意**：beta 预发布版本，升级前建议在非生产网关上验证压缩后工具结果回投递行为。

### v2026.12.11（正式版）
- **要点**：群组工具与媒体权限在本轮次内跟随请求者（requester），覆盖 WhatsApp 与 Discord 的语音消息投递（#218339、#218492、#204121、#204120，致谢 @obviyus、@Yigtwxx）。
- **要点（截断）**：Gateway 重启与被中断的投递现在会保留进行中的工作。
- **迁移注意**：权限语义从“会话/群组维度”转向“本轮请求者维度”，依赖原权限继承逻辑的多用户群组场景需回归验证。

### v2026.11.33（gateway-only `extended-stable`）
- 官方定位为当前 `extended-stable`（等价 LTS）的 gateway-only 版本：基于 2026 年 11 月底的 OpenClaw 代码，叠加关键安全更新、可靠性与性能修复，以及新模型支持等特性。*(摘要截断)*
- **迁移注意**：长期稳定版用户可视为安全基线升级点。

---

## 3. 项目进展

> 说明：源数据中 PR 的 `评论数` 字段均为 `undefined`，此处列出当日已合并/关闭及高关注度待合并 PR。

**最新关闭**
- **#222439** `docs: check shared behavior across agent runtimes`（已关闭，size XS / P3）：更新并测试多个 agent runtime 的共享行为，背景是 Codex 丢弃了 bootstrap hook 提供的嵌套 AGENTS.md（#222417）。属贡献者引导，无运行时影响。

**值得关注的待合并修复（在推进中）**
- **#218281** `fix: keep saved MCP tool calls on the original operation`（P1，merge-risk: compatibility，waiting on author，Fixes #218184）：解决聊天中保存的工具调用在服务端新增同名操作后被错误路由到另一个操作的问题——典型的会话状态/消息完整性问题。
- **#222194** `fix: keep OpenAI tool calls streaming when arguments include citations`（size XS / P2）：OpenAI Responses 流在工具调用参数携带 URL 引用时中途失败，修复回放兼容性。
- **#222408** `fix: let manual compaction finish when a delivery message separates a tool call from its result`（P2，Fixes #222387）：投递确认消息插在工具调用与结果之间导致手动压缩重建历史失败。
- **#222433** `fix(slack): use corrected history for first mentions`（P2 / channel: slack）：Slack 首次提及使用过期摘要。
- **#221822** `fix: stop leftover commands when a hidden subagent finishes a follow-up`（Fixes #219242）与 **#222437** `fix: keep a stopped subagent from resuming when a service exits`（Fixes #222436）：一对子代理生命周期收尾修复。
- **#218546** `fix: keep invitation links pending until sign-in is ready`（security-sensitive-changed，merge-risk: auth-provider）：邀请链接在签发方尚未知晓收件人前即可进入登录流程，且收件人发布失败仍报成功。
- **#219285** / **#221377**：Linux 卸载清理旧 `clawdbot-gateway.service`；`doctor` 在 Gateway 重启后提供旧服务清理。
- **#219237** `fix: discover legacy-filename ClawHub skills after installation`（Closes #219184）：ClawHub 报安装成功但 `skills list/info` 找不到。
- **#216822** `fix(worktrees): keep managed worktrees recoverable when lossless removal hits a read-only directory`（Closes #216776）。
- **#219340** `fix(knowledge): keep Scribe status and recent run counts consistent`（proof: sufficient，ready for maintainer look）。
- **#211311** `improve: compress saved board widget documents`（proof: sufficient，ready for maintainer look）。
- **#222266** `refactor(tests): remove redundant tooling and gateway cases`（size XL）：测试代码量审计收尾。
- **#222438** `fix(acp): run configured ACP agents through ACP from the agent command`：`agents.entries.<id>.runtime.type: "acp"` 未通过 ACP 运行。
- **#214596** `fix: keep concurrent browser sessions from hijacking each other's implicit tab`（悬停：status needs proof，merge-risk: session-state）。

**整体判断**：今日推进以“会话/子代理状态一致性 + 权限与安装链路清理”为主，缺少单点重大特性合并；多数高分 PR 处于 `waiting on author`，维护者侧瓶颈比开发者侧更明显。

---

## 4. 社区热点

**讨论最活跃的 Issues（按评论数）**
1. [#116201](https://github.com/openclaw/openclaw/issues/116201)（59 评论，P2，maintainer）Realtime voice 会话可保留无界的 provider 与 consult 状态——资源上限以 item 计数/取消信号表达而非硬性所有权边界。
2. [#185111](https://github.com/openclaw/openclaw/issues/185111)（24 评论，P1）大会话上下文读取在应用 model-context limits 之前扫描整份 transcript；231,865-event 的 Telegram 会话反复触发 19–25 秒 `session context snapshot read`。
3. [#114414](https://github.com/openclaw/openclaw/issues/114414)（22 评论，P3）机器人自动生成的 Dated TODO sweep（2026-12-14 UTC），列出已过期的安全审查项。
4. [#102175](https://github.com/openclaw/openclaw/issues/102175)（21 评论，P2，👍1）长会话在 room-event、policy、queue、compaction 等边界处破坏 provider prompt cache 复用。
5. [#163029](https://github.com/openclaw/openclaw/issues/163029)（17 评论，P1）Gateway 启动后仍会成波次在 turn 中途重新加载外部插件，每次阻塞主线程 40–70 秒。

**高关注度 PR**
- [#214596](https://github.com/openclaw/openclaw/pull/214596)（size XL，Closes #206535）并发浏览器会话抢占隐式 tab。
- [#218846 系列中的 #218546](https://github.com/openclaw/openclaw/pull/218546)（security-sensitive-changed）邀请链接与登录时序。

**背后的诉求**：热点几乎全部指向同一根因族——**长会话/多会话并发下的状态边界与主线程阻塞**。用户要的不是新功能，而是“会话不互相污染、长会话不卡死、权限判定可预测”。这解释了为什么 #102175、#185111、#163029 都长期挂 P1/P2 却热度不减。

---

## 5. Bug 与稳定性

### P0 / 会话阻断
- **[#203134](https://github.com/openclaw/openclaw/issues/203134)** [P0, 2026.11.6] 正常 run 结束后 minutes 起会话卡在 `SQLite session entry changed before lifecycle upsert`，无外来写入方，**仅 Gateway 重启可清**。标签含 `clawsweeper:fix-shape-clear`（修复形态已明确）但 `no-new-fix-pr` → **尚无 fix PR**。

### P1（数据/消息丢失、崩溃循环、主线程阻塞）
- **[#196512](https://github.com/openclaw/openclaw/issues/196512)** Matrix E2EE：账户启动期间 reload/stop 导致 crypto store 进入 “unresolved unsafe final state”，此后每次启动失败（impact: data-loss / message-loss）。**无 fix PR**。
- **[#90840](https://github.com/openclaw/openclaw/issues/90840)** 子代理 `sessions_spawn mode="run"` 的原始 worker 输出直接投递给聊天用户，而非父代理摘要（regression，message-loss）。**无 fix PR**。
- **[#121558](https://github.com/openclaw/openclaw/issues/121558)** Cron 隔离运行把 claude-cli 的执行旁白（“Connected. Let me pull the daily summaries…”）拼接进公告消息。**有 linked PR**。
- **[#163029](https://github.com/openclaw/openclaw/issues/163029)** 外部插件 mid-turn 重载，40–70 秒主线程停顿（crash-loop）。
- **[#166641](https://github.com/openclaw/openclaw/issues/166641)** `web_fetch` 冷回退解析同步捕获无关插件，造成 Gateway liveness 停滞。**有 linked PR**。
- **[#211784](https://github.com/openclaw/openclaw/issues/211784)** [2026.12.1] cold transcript selection 每轮 5–130 秒，耗时全在 SQL/反序列化。
- **[#29387](https://github.com/openclaw/openclaw/issues/29387)**（👍5）`agentDir` 下的 bootstrap `.md` 文件被静默忽略，只注入 workspace 文件（session-state + security）。
- **[#46786](https://github.com/openclaw/openclaw/issues/46786)** `tools.elevated.enabled: true` 使所有 `exec` 调用路由到 gateway 主机而非沙箱（regression, security）。
- **[#152? 无]** —
- **[#185111](https://github.com/openclaw/openclaw/issues/185111)** 大会话上下文读取先扫全文再应用限制（P1）。

### P2 及回归
- **[#102175](https://github.com/openclaw/openclaw/issues/102175)** prompt cache 跨边界失效。
- **[#154104](https://github.com/openclaw/openclaw/issues/154104)** 4 个 Matrix E2EE 账户空闲时 ~50% CPU、~52 MB/min 写入（regression）。
- **[#99054](https://github.com/openclaw/openclaw/issues/99054)** Teams 移除/重加应用后保留旧 DM 会话历史（security）。**有 linked PR**。
- **[#51245](https://github.com/openclaw/openclaw/issues/51245)**（👍2）Telegram slash 会话解析为 `channel=(unknown)`，导致 elevated `allowFrom` 校验失败。**有 linked PR**。
- **[#204970](https://github.com/openclaw/openclaw/issues/204970)** `sessions search` 无法命中 cold transcripts，且排除逻辑有三处强制。
- **[#166769](https://github.com/openclaw/openclaw/issues/166769)** Code Mode JSON 空白循环耗尽输出上限并丢失参数诊断。
- **[#199713](https://github.com/openclaw/openclaw/issues/199713)** Control UI Plugins → Advanced 令移动端 Chrome 挂起。
- **[#199621](https://github.com/openclaw/openclaw/issues/199621)** 切换 “All owners” 静默恢复侧栏 agent 过滤。

### Windows / 安装链路（集中爆发）
- **[#200610](https://github.com/openclaw/openclaw/issues/200610)** 更新器保留的 `%TEMP%\openclaw-update-runtime-*` 路径超 MAX_PATH，标准工具无法删除，卸载残留。
- **[#199617](https://github.com/openclaw/openclaw/issues/199617)** 2026.11.5-beta.3 更新两次在验证 Scheduled Task 时失败（`gateway-stop-unverified`）。
- **[#185819](https://github.com/openclaw/openclaw/issues/185819)** Windows 快速开始完成 Codex 设备授权后激活失败（inactive harness runtime artifact）。
- **[#200747](https://github.com/openclaw/openclaw/issues/200747)** 大安装包触发 `npm EIDLETIMEOUT`（560s 失败 / 加长超时重试 462s 成功）。

### 今日关闭（正向）
- **[#138918](https://github.com/openclaw/openclaw/issues/138918)** macOS 上可见 OpenClaw 聊天标签页导致 WindowServer 持续高 CPU（Safari/Chrome）——**已关闭**。
- **[#147620](https://github.com/openclaw/openclaw/issues/147620)** Secret egress proxy 无法在 HTTP Basic 凭据内替换受保护哨兵，git-over-HTTPS 恒 401——**已关闭**。

**趋势**：P1/P0 中多数仍为 `clawsweeper:no-new-fix-pr`，即问题已可复现/已定位但缺修复提交；#138918、#147620 的关闭说明安全与前端渲染类问题在收敛，而**会话存储与 Gateway 主线程**仍是主要风险池。

---

## 6. 功能请求与路线图信号

- **[#10687](https://github.com/openclaw/openclaw/issues/10687)**（👍4）**完全动态的模型发现**（起于 OpenRouter）：当前模型选择实质是静态的，来自 Pi 内置生成目录。与 v2026.11.33 release 中提到的“新模型支持”方向一致，但该 issue 自 2026-02 未落地 → **需产品决策，短期概率中等偏低**。
- **[#137110](https://github.com/openclaw/openclaw/issues/137110)** Telegram `sendDice` 的 `dice` message-tool action，让 agent 掷原生动画骰子并从工具结果读取点数。属低风险工具面扩展，`linked-pr-open` → **有进入后续版本的可能**。
- **[#200692](https://github.com/openclaw/openclaw/issues/200692)** Home Assistant OS SSH add-on 安装可成功但**状态是 ephemeral**，请求提供受支持路径与文档。与 Windows 系列同为“部署面缺口”，文档类修复成本低 → **较可能被纳入**。
- **[#211410](https://github.com/openclaw/openclaw/issues/211410)** 运维无法从 Gateway 解除 retained automation blocker（`blocked`/`needs_attention`）。带 `fix-shape-clear` 标签，属可操作性缺口。
- **[#199621](https://github.com/openclaw/openclaw/issues/199621)**、**[#199713](https://github.com/openclaw/openclaw/issues/199713)** Control UI 侧栏过滤与移动端插件页挂起，指向前端一致性/性能债。

**路线图信号**：社区需求集中于“**模型提供方动态化**”与“**部署/运维可完成性**（Windows、Home Assistant、Gateway 运维动作）”，而非新增渠道。同时大量 PR 带有 `merge-risk: 🚨 compatibility` / `session-state`，说明下一版本更可能是**稳定性收敛版**而非特性版。

---

## 7. 用户反馈摘要

**真实痛点**
- **长会话性能断崖**：用户以 231,865-event 的 Telegram 会话实测，单次 context snapshot read 19–25 秒（#185111）；Matrix 4 账户空闲即 ~50% CPU、每分钟 52 MB 写入（#154104）；cold transcript selection 5–130 秒且时间全在 SQL（#211784）。用户反复强调 “sql only, no lock wait”，即排除部署问题后的纯代码热点。
- **权限判定不可预测**：`tools.elevated.enabled=true` 让全部 exec 走 gateway 主机（#46786）；Telegram slash 会话 `channel=(unknown)` 使 `allowFrom` 失效（#51245）；群组权限到底跟随会话还是跟随本轮请求者，v2026.12.11 才明确为后者。这是本轮版本修复的核心诉求来源。
- **静默失败与“报成功但没做”**：`agentDir` bootstrap 文件被无声忽略（#29387）；ClawHub 报安装成功但 skill 不可见（PR #219237 关闭 #219184）；邀请创建在收件人发布失败时仍报成功（PR #218546）；卸载报成功但旧 `clawdbot-gateway.service` 仍在运行（PR #219285）。
- **部署体验**：Windows 用户在更新验证、路径超 MAX_PATH 残留、npm 超时、Codex onboarding 激活四处连报，均由同一批报告者（DonnieFi）在同一天集中呈现，说明 Windows 安装链路是当前最薄弱面。
- **使用场景**：多子代理并行（“an agent and its parallel subagents” 共享浏览器 profile，PR #214596）；Cron 定时摘要投递（#121558）；Telegram/Teams/Slack/Matrix/WhatsApp 多通道私聊；自托管 Gateway + 插件生态 + ClawHub skill 分发。

**满意/不满意**
- 正面：v2026.12.11 的群组权限按请求者生效、welcome 对 @obviyus 与 @Yigtwxx 的致谢；v2026.11.33 作为 extended-stable/LTS 提供关键安全更新，为保守用户提供升级基线。
- 负面：同类问题跨版本反复（#163029 明确写 “despite #160658”）；多处 issue 标注 `stale`（#199617、#154104、#166769、#199621、#199713），说明用户反馈响应周期偏长。

---

## 8. 待处理积压

**长期高严重度、无 fix PR（优先提醒维护者）**
| Issue | 严重度 | 首次创建 | 状态 |
|---|---|---|---|
| [#203134](https://github.com/openclaw/openclaw/issues/203134) 会话卡在 lifecycle upsert，仅重启可清 | P0 | 2026-11-21 | `fix-shape-clear` 但无 fix PR |
| [#29387](https://github.com/openclaw/openclaw/issues/29387) `agentDir` bootstrap 文件被忽略 | P1 | 2026-02-28 | 10 个月未修，👍5 |
| [#46786](https://github.com/openclaw/openclaw/issues/46786) elevated 破坏 exec 沙箱路由 | P1 | 2026-03-15 | 9 个月未修 |
| [#51245](https://github.com/openclaw/openclaw/issues/51245) Telegram slash 权限判定失败 | P2 | 2026-03-20 | 有 linked PR，👍2 |
| [#90840](https://github.com/openclaw/openclaw/issues/90840) 子代理原始输出直投用户 | P1 | 2026-06-06 | 6 个月未修 |
| [#102175](https://github.com/openclaw/openclaw/issues/102175) prompt cache 跨边界失效 | P2 | 2026-07-08 | 需 security review |
| [#116201](https://github.com/openclaw/openclaw/issues/116201) Realtime voice 无界状态 | P2 | 2026-07-30 | 59 评论，需 live repro |
| [#121558](https://github.com/openclaw/openclaw/issues/121558) Cron 旁白污染公告消息 | P1 | 2026-08-10 | 有 linked PR，待产品决策 |
| [#166641](https://github.com/openclaw/openclaw/issues/166641) web_fetch 阻塞主线程 | P1 | 2026-10-07 | 有 linked PR |
| [#114414](https://github.com/openclaw/openclaw/issues/114414) Dated TODO sweep 过期项（含安全审查） | P3 | 2026-07-27 | 机器人自动生成，连续活跃 |

**处于 `status: 📣 needs proof` / `waiting on author` 的高价值 PR**
- [#214596](https://github.com/openclaw/openclaw/pull/214596) 并发浏览器会话抢占 tab（size XL，needs proof）— 若不补证据将长期悬置。
- [#218281](https://github.com/openclaw/openclaw/pull/218281) P1 MCP 工具调用错位（waiting on author，merge-risk: compatibility）。
- [#218546](https://github.com/openclaw/openclaw/pull/218546) 邀请链接登录时序（security-sensitive-changed）。
- [#220225](https://github.com/openclaw/openclaw/pull/220225) / [#220402](https://github.com/openclaw/openclaw/pull/220402) iOS 端 ClawHub 插件卡片与文件卡片缺失（均由 vyctorbrzezowski 提交，waiting on author）。

**维护者侧的三个动作建议（基于现有数据）**
1. 为 #203134（P0）指派 owner：标签已 `fix-shape-clear`，只差一份提交。
2. 对 `waiting on author` 的 XL PR 设置超时归档规则，避免评审队列被 280 个待合并 PR 稀释。
3. #114414 的 Dated TODO sweep 明确列出待移除的安全上下文别名（`sdk-untrusted-context-identifier-aliases`），建议在下一个 extended-stable 前清账。

---

*注：源数据中 Issues/PR 仅展示评论数最多的 30/20 条，PR 评论数字段缺失（`undefined`），因此 PR 热度判断以标签（P1/P0、size、proof、merge-risk、status）替代评论数；部分 release 摘要与 issue 描述在源数据中被截断，本报告仅转述可见内容。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析
**统计窗口：2026-12-14（过去 24 小时）｜数据来源：各项目 GitHub 社区动态摘要**

---

## 1. 生态全景

个人 AI 助手与自主智能体赛道已进入**"规模化部署后的治理期"**：项目活跃度整体高涨，但社区诉求几乎一致地从"能否实现某个功能"转向"长会话状态是否可预期、权限开关是否真的生效、静默失败是否可观测"。当日的安全类报告在 PicoClaw、NullClaw、IronClaw、CoPaw、ZeroClaw 五个项目同时集中出现，且多数由同一批贡献者（如 Android-Login-Analysis、Tardfyou）以代码行级引用提交，表明生态已有一批**专业安全审计型用户**，而项目的"文档承诺 vs 实际行为"落差成为最大信任损耗点。同时，OpenClaw（500 Issues / 500 PR）与 ZeroClaw（31 Issues / 50 PR）的项目体量与其余 10 余个项目可见一斑的 10–60 条日更新形成明显分层，**生态呈现"一大 + 多中 + 多长尾"结构**。多 project 复用同一网关、多渠道（Telegram/WhatsApp/Matrix/Slack/Teams）并发、子代理与定时任务等**生产级用法已成主流**，而非实验性场景。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/关） | PR 更新（待合并/合并关） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（362 / 138） | 500（280 / 220） | 3（beta.3、v2026.12.11、extended-stable） | ⚠️ 高活跃但风险未收敛：积压 P0 (#203134) 仅重启可解、无 fix PR；PR 队列 280 条、多数 `waiting on author` |
| **ZeroClaw** | 31（30 / 1） | 50（49 / 1） | 1（v0.9.1，533 commits / 77 contributors） | ⚠️ 高活跃、功能健康，但合并侧近乎停滞（49:1），S1 凭据泄露与 5 个月未解的紧急停止 p1 为痛点 |
| **CoPaw** | 33（23 / 10） | 30（25 / 5） | 0 | ⚠️ 高活跃、历史欠账集中清理，但报告速度 > 修复供给（10 高优 Bug 仅 2 条有 fix PR）；安全治理失效报告无回应 |
| **Hermes Agent** | 50（43 / 7） | 50（40 / 10） | 1（canary） | ⚠️ 高活跃、稳定性修复主线明确，但 4:1 待合并比、多条 P2 会话正确性问题积压数月 |
| **NanoBot** | 19（13 / 6） | 26（9 / 17） | 0 | ✅ 健康：合并量约为在途量 1.9 倍；3 条高危 Bug 今日无 PR，需 24h 内分级 |
| **NanoClaw** | 11（9 / 2） | 13（7 / 6） | 0 | ✅ 较健康：方向聚焦 OneCLI 网关升级（PR #4674），错误处理类隐式失败反复出现 |
| **LobsterAI** | 2（2 / 0） | 25（3 / 22） | 0 | ✅ 高合并密度：单日关闭 22 条；主风险为境外用户手机区号登录阻断（Issue #3389） |
| **PicoClaw** | 13（12 / 1） | 0 待合并 / 2 关闭 | 0 | ⚠️ 代码侧停滞、安全侧集中暴露：4 条安全/沙箱绕过报告，2 条 stale 关闭未解决 |
| **Moltis** | 0 | 6（1 / 5） | 0 | ✅ 低积压高动能，但单点依赖（6/6 PR 同作者 `penso`）、社区通道完全静默 |
| **NullClaw** | 5（5 / 0） | 1 待合并 / 0 | 0 | ❌ 代码侧停滞 + 安全披露渠道失效（GitHub PVR 未开启，HTTP 403） |
| **IronClaw** | 3（3 / 0） | 0 | 0 | ❌ 低代码活动、高安全信号：3 条 CWE 报告（默认 auto-approve 越权等）无人回应 |
| **TinyClaw / ZeptoClaw** | — | — | — | ⏸️ 过去 24 小时无活动 |

---

## 3. OpenClaw 在生态中的定位

**规模断层式领先**。OpenClaw 单日 Issues/PR 更新各 500 条（其余项目最高为 Hermes 的 50 条），并同日发布 3 个版本（含 `extended-stable` = LTS 等价物），在**版本节奏、贡献者规模、渠道覆盖面（WhatsApp/Discord/Telegram/Slack/Matrix/Teams）**上均无同级项目。

**技术路线差异**：
- **权限语义的显式演进** — v2026.12.11 将群组工具/媒体权限从"会话维度"改为"本轮请求者维度"，是当日唯一明确做出权限模型语义迁移的项目（迁移风险已在 release 中标注）。同类项目多以"默认允许"起步（NanoClaw #3532、NullClaw #1098 均报告空 `allow_from` 视为允许全部）。
- **压缩与持久推理能力最前沿** — beta.3 针对 GPT-6.3 Astra 的 Persistent reasoning 稳定性、压缩后工具结果回投递，属长会话工程的深水区；其余项目仍在解决"上下文窗口被静默压缩"（NanoBot #7313）或"prompt cache 跨边界失效"（OpenClaw #102175）这类基础问题。
- **网关稳定性是共同硬伤** — OpenClaw 的 Gateway 主线程阻塞（#163029，40–70 秒）、`web_fetch` liveness 停滞（#166641）、SQLite lifecycle upsert 挂死（#203134）与 Hermes 的"插件发现移出事件循环"（PR #168097）、NanoBot 的 exec PATH / 循环提示修复、CoPaw 的 workspace 单点脏数据拖垮启动（#9215）构成同一族问题。

**社区规模对比**：OpenClaw 的热点 Issue 评论数达 59（#116201 Realtime voice 无界状态）、24（#185111 大会话 19–25 秒 context read），并出现 231,865-event 的真实 Telegram 会话实测数据；相对地，CoPaw 最高 4 评论、NanoClaw 最高 4 评论、ZeroClaw 最高 8 评论。OpenClaw 的**用户量级与问题复杂度均高出一个数量级**，代价是维护者侧成为瓶颈（"waiting on author" 占比高，P0 长期无 fix PR）。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **安全开关"文档说有、实际不生效"** | PicoClaw (#3480/#3479/#3492/#3493/#3494/#3495)、NullClaw (#1096/#1098/#1100–1102)、IronClaw (#8179/#8180/#8181)、CoPaw (#9243/#9244)、ZeroClaw (#13331/#9390)、NanoBot (#7293) | exec deny/allow 仅在某开关为 true 时生效；hook fail-open；模型控制的 `confirmed=true` 覆盖审批；默认启用的 `global_auto_approve` 覆盖组织策略；沙箱后端不可用即降级放行 |
| **默认值是安全的主要缺口** | NanoClaw (#3532 新组默认获工具权限)、NullClaw (#1098 IRC 空 allow_from = 允许全部)、NanoBot (#7293 exec 守卫默认 false)、IronClaw (#8180 global_auto_approve 默认开) | 用户明确要求"默认拒绝"而非"默认允许"，属权限模型层面的共性设计债 |
| **长会话 / 并发会话的状态边界** | OpenClaw (#203134/#102175/#185111/#114414/#116201)、Hermes (#66704 busy-steer 竞态)、NanoBot (#7311 idle summary 残留)、PicoClaw (#3496–#3498 channel 并发)、ZeroClaw (#13324 未取消的 delegate worker) | "会话不互相污染、长会话不卡死、清理彻底"是共同底线要求；OpenClaw 明确"sql only, no lock wait" |
| **静默失败与报成功但没做** | OpenClaw (ClawHub 安装成功但不可见、邀请报成功、卸载残留)、NanoBot (#7314 MCP 结果变 `(no output)`、#7313 上下文静默压缩)、CoPaw (#9172 QQ 附件丢失无日志、#9077 usage=null 整体失败)、NanoClaw (#4410/#4409/#4642 错误归因错误)、NanoBot (#7296/#7295 代理变量被忽略) | 无提示的错误比显式报错更难排查，是被反复强调的痛点 |
| **配置语义不一致：同一参数不同入口行为不同** | Hermes (#143222/#81381 `max_in_progress` 在 gateway 生效、dashboard 不生效)、ZeroClaw (#13361/#13365–#13367 `timeout_secs` 三处硬编码)、NanoBot (#7313 fallbackModels 决定有效窗口) | 配置约束需在**所有代码路径**一致生效 |
| **子代理生命周期与主代理隔离** | OpenClaw (#90840 子代理原始输出直投用户、#221822/#222437 子代理收尾)、NanoBot (#7023/#7306 子代理重建为可提升后台会话)、NullClaw (#1096 subagent shell 跳过沙箱) | 子代理需有明确的生命周期、输出归属与沙箱覆盖 |
| **部署/安装链路完成度** | OpenClaw (Windows 4 连报：#200610 MAX_PATH、#199617 更新验证失败、#185819 激活失败、#200747 npm 超时)、CoPaw (#6380 HDD 更新 1.5 小时)、NanoBot (#6822 Docker 文件管理器)、PicoClaw (stale 清理)、ZeroClaw (#13333/#13332 构建重试与发布产物完整性) | Windows/HDD/Docker 自托管是真实主战场，更新与安装是当前最薄弱面 |
| **多 profile / 多 bot 网关** | Hermes (#160841 冷启动 45.8s、#141023 channel_directory 不刷新、#147377 Bot Chat 不可接管)、NanoClaw (#4674 OneCLI 网关升级)、OpenClaw (多用户群组权限) | 多租户并发是生产部署常态，串行冷启动与状态不可恢复是主要失控面 |
| **供应链与依赖健康** | ZeroClaw (#12505 chrono 无安全升级路径)、NanoClaw (#4679 signal-cli 版本落后、Dependabot 自动化)、PicoClaw (PR #3471 stale) | 已停止维护的依赖与过期的版本 pin 构成定时失效风险 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 通用多通道个人助手平台 + 插件/skill 生态（ClawHub）+ LTS 基线 | 追求生态完整度与稳定性的中高级用户/小团队 | 唯一提供 `extended-stable` gateway-only 版本；权限语义已演进至"本轮请求者维度"；持久推理 + 会话压缩深度工程化；PR 队列与评审流程重量级（标签体系含 proof/merge-risk） |
| **ZeroClaw** | Rust 实现 + v1.0.0 路线图 + runtime crate 拆分 + SecOps 集成（Wazuh） | 偏工程/安全的自托管者，多 agent 长期运行 | 结构化 tracker 驱动路线图（#12712/#12697）；crash-safe 与取消传播（#13324）；安全公告 GHSA 流程；**已进入 Rust 生态依赖治理** |
| **Hermes Agent** | gateway + Desktop 双端，Kanban 任务编排与并发上限治理 | 多 profile 生产部署、桌面重度用户 | Desktop 会话/项目通知按 profile+chat 作用域化（RPC 从 15 次降为 1 次）；canary 通道独立发布；桌面插件并行加载；benchmark 类反馈（FrontierHarness） |
| **NanoBot** | 学术背景（HKUDS）+ WebUI 打磨 + A2A 协议门槛 | 研究型用户、二次开发者 | 唯一有长期开放的 A2A 协议 PR (#216，近 10 个月)；子代理向 `AgentLoop` 后台会话收敛（净减 67 行）；apps 设置单一目录投影；WebUI 流式渲染精细化 |
| **CoPaw** | 个人 AI 助手 + 记忆检索体系（reranker / PowerContext）+ 托管平台入口 | 技术型自部署者与托管用户 | 会话存储插件化（#9154 XXL）、reranker 模型中心（#8472 XXXL）；依赖 agentscope 2.0.x 版本耦合；托管与 web app 双入口行为不一致（#9249） |
| **NanoClaw** | OneCLI 凭证网关为核心的多用户审批/连接器体系 | 需要凭证代理与审批流的多用户团队 | 网关版本 pin 决定连接器能力（Google Docs 编辑 scope 受制于 1.42.0）；依赖 Dependabot + 镜像机器人自动化；错误处理分支复杂 |
| **LobsterAI** | 桌面 PPT 原生创作 + 移动端（Android/iOS）远程控制与同步 | 需跨端协同的正式产出型用户（含境外用户） | 移动端与桌面端账号绑定；远程同步历史回填 + 发布回执去重；内置 DeepSeek Harness 引擎；Electron 43.9.2 / Node ≥24.22.3 要求 |
| **PicoClaw** | 轻量部署 + 多渠道（Telegram/WhatsApp）+ 厂商第三方 provider 接入 | 资源受限设备（旧 Android 手机）上的个人助手 | 语音助手 + MCP/TV 工具控制家电；provider 接入缺少规范化路径（LLMTR stale、AI/ML API 待议）；沙箱守卫覆盖不足 |
| **NullClaw** | 多渠道（含 IRC）+ 子代理 + MCP + Cron 调度 | 远程/多接入场景用户 | 与 PicoClaw 相似的守卫绕过问题模式；**安全披露流程未建立**（PVR 未开启） |
| **IronClaw** | kernel/approvals 策略层为主（NearAI） | 组织级策略约束场景 | `global_auto_approve` / `ApprovalPolicy` / `OrgPolicyConstraints` 层级优先级；`builtin_capability_policy.toml` 声明式策略 |
| **Moltis** | 原生桌面体验（去 WebView化）+ Sheprd Relay 移动配对 + 签名 beta 分发 | 首次使用门槛敏感的新用户 | Settings 全量原生化（16 页重构）、All-in-One 打包 gateway、CI 触发 prerelease；单作者冲刺 |
| **TinyClaw / ZeptoClaw** | 当日无活动 | — | 长尾项目，观测窗口内未启动反馈循环 |

---

## 6. 社区热度与成熟度

**活跃度分层（按 24h Issues+PR 更新量）**

| 层级 | 项目 | 判定 |
|---|---|---|
| **T0（500+）** | OpenClaw | 规模化运行；维护者侧瓶颈才是限制项（280 待合并，多个 P0 无 fix PR） |
| **T1（40–100）** | Hermes Agent（100）、ZeroClaw（81）、CoPaw（63） | 快速迭代但出口拥堵，均出现 4:1 至 49:1 的待合并/合并比 |
| **T2（15–40）** | NanoBot（45）、LobsterAI（27）、NanoClaw（24） | 合并吞吐健康（NanoBot 1.9×、LobsterAI 22 关闭） |
| **T3（<15，高热低产）** | PicoClaw（13）、NullClaw（6）、IronClaw（3）、Moltis（6） | 反馈密集但代码侧停滞或单点化 |
| **T4（静默）** | TinyClaw、ZeptoClaw | 无活动 |

**阶段判断**

- **快速迭代阶段（特性/架构在动）**：ZeroClaw（v0.9.1 + runtime 拆分 + v0.9.2 候选）、NanoBot（子代理重构、apps 单目录）、LobsterAI（PPT 原生 + 移动端 + 同步回填）、Moltis（原生化 + 分发流水线）、Hermes（gateway 健壮性批次）。
- **质量巩固阶段（补偿历史欠账）**：OpenClaw（权限语义迁移 + Windows/会话存储修缺）、CoPaw（集中关闭 10 条长期 Issue、v2.3.1 回归修补）、NanoClaw（OneCLI 升级 + 错误处理清理）、NanoBot（17 条合并多为体验/正确性修复）。
- **质量巩固赤字的信号**：NullClaw / IronClaw / PicoClaw 三者**合并侧为 0 或 1**，而安全报告持续累积（NullClaw #1096 跨 2 周、PicoClaw #3480/#3479 跨 2 周）。PicoClaw 与 NullClaw 出现**同一批审计者、同一类绕过模式**（首词检查、trim 不对称、basename 伪造、符号链接越界、空 allow_from），高度提示这类"轻量 claw 系"项目共享相似的守卫实现假设。

---

## 7. 值得关注的趋势信号

1. **"安全开关可执行性"正在成为智能体项目的准入线**。六个项目在同日被报告"文档描述的控制项对工具调用无效果"，覆盖 cron、exec、hook、审批卡片、紧急停止、沙箱后端降级。**对开发者的参考价值**：应立即把"意图确认型沙箱"改为"穷举白名单 + fail-closed"，并为每个开关建立对应回归测试，而不是依赖文档声明。

2. **默认允许（fail-open）设计正在集体付出代价**。NanoClaw #3532、NullClaw #1098、NanoBot #7293、IronClaw #8180 四处指向同一件事：默认值决定了攻击面。**参考价值**：把 `restrict_to_workspace`、exec deny list、group tool scope、auto-approve 的默认值改保守，并给出迁移告警，比事后加规则更有效。

3. **错误消息质量已是可量化的排障成本**。NanoClaw 把"首次启动任何错误"归因成"默认密码错"、把读取失败当作"没有网关"；NanoBot 把 MCP 结构化结果渲染为 `(no output)`、把 fallbackModels 静默压窗口；CoPaw 的附件失败无任何日志。**参考价值**：为所有外部依赖（MCP/网关/CLI/HTTP）建立"区分性错误码 + 单行可操作提示"的强制约定，失败不可静默。

4. **长会话与主线程阻塞是唯一的共性 P1 家族**。OpenClaw（231,865-event 会话 19–25 秒读取、40–70 秒插件重载）、Hermes（45.8 秒冷启动、万条 chat 触发全窗口重建）、ZeroClaw（长回复持 provider 锁）、CoPaw（30 秒流超时不重试）、NanoBot（压缩后工具结果回投递）说明**"会话存储与压缩管线"是下一个被反复重写的基础件**。**参考价值**：尽早把 transcript 读取改为有界分页 + 索引、把插件发现移出事件循环、把压缩与投递解耦（OpenClaw PR #222408 正是此路径）。

5. **状态清理与生命周期语义决定产品信任度**。`sessions.clear()` 残留旧摘要（NanoBot #7311）、子代理收尾后仍可继续（OpenClaw #221822/#222437）、停止的进程仍能开新 turn（Hermes #165877）、孤儿 transcript 行拖垮整个 workspace（CoPaw #9215）。**参考价值**：把"停止/清理/收尾"视为与"启动"同等的状态机转移，并针对脏数据做隔离降级而非全局崩溃。

6. **破坏性变更沟通不足是当日最强负向信号**。NanoBot #7184 用户指出功能移除仅体现在 changelog 一处小注记、无迁移指引。**参考价值**：为会话模型、权限语义、渠道默认行为的变更建立弃用周期（deprecation window）、迁移脚本与公告机制——否则社区将以流失响应。

7. **多租户/多 profile 网关是真实生产形态，也是最大失控面**。Hermes 四条 Issue、OpenClaw 群组权限语义、NanoClaw 凭证网关、ZeroClaw 多 agent 长期运行共同表明：**串行冷启动、"配置只在部分入口生效"、通道目录不刷新** 是规模化的三大障碍。**参考价值**：把 profile/chat 作用域化（Hermes PR #164611 从 15 次 RPC 降为 1 次）与并发上限的**全入口统一执行**作为设计前提，而非补丁。

8. **分发与运行环境门槛正在成为增长阻力**。Windows 安装链路四处连报（OpenClaw）、HDD 更新 1.5 小时（CoPaw #6380）、Docker 文件管理器缺口（NanoBot #6822）、旧 Android 手机语音助手场景（PicoClaw #3481）、境外号码无法登录（LobsterAI #3389）、macOS 本地工具 PATH 缺失（CoPaw #6831/#9212）。**参考价值**：让"首次成功"成为可测指标；增量更新、区号/身份入口多样性、按需加载工具链，直接影响留存。

9. **生态互操作需求已被提出但缺少落点**。NanoBot 的 A2A 协议 PR 挂起近 10 个月、PicoClaw 两家厂商主动请求成为命名 provider、ZeroClaw 的 Wazuh SecOps 集成与 OpenClaw 记忆迁移。**参考价值**：若希望智能体从"个人助手"演进为"可被编排的节点"，需要为协议接入与第三方 provider 给出明确规范与合入路径，长期悬挂会消耗贡献者信任。

10. **安全披露流程本身是基础设施**。NullClaw 多条报告记录 GitHub Private Vulnerability Reporting 未开启（HTTP 403）且无安全邮箱，被迫公开登记漏洞细节。**参考价值**：对任何具备工具执行能力的项目，此事应优先于任何 bug 修复——一个不可用的安全渠道会系统性地把软披露变成公开暴露。

---

**一句话结论**：2026-12-14 的生态图景是"**能力扩张已领先于治理成熟**"——OpenClaw 以断层规模定义参照系、ZeroClaw/CoPaw/Hermes 以高吞吐推进架构、NanoBot/LobsterAI/Moltis 以健康吞吐打磨体验，而 PicoClaw/NullClaw/IronClaw 暴露出的"安全开关不可执行 + 默认允许 + 合并停滞"组合，正是整个赛道在进入生产部署后必须共同偿还的债。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-14

> 数据来源：HKUDS/nanobot GitHub Issues / PRs（过去 24 小时）

---

## 1. 今日速览

- 今日项目活跃度**高**：19 条 Issue 更新（13 条新开/活跃、6 条已关闭）、26 条 PR 更新（9 条待合并、17 条已合并/关闭），合并量约为在途量的 1.9 倍，说明评审吞吐健康。
- 无新版本发布，但大量 WebUI 体验类与稳定性修复在今天落地，属于典型的"合并日"。
- 讨论焦点集中在**子代理（subagent）会话模型重构**（#7023 关闭、#7306 接续重建）以及 **Telegram 通道功能缺口**（同一作者一日内连开 5 条 Issue）。
- 稳定性方面出现两条值得警惕的中高严重度 Bug：MCP `structuredContent` 被丢弃（#7314）与 `fallbackModels` 静默压缩上下文窗口（#7313），均**尚无 fix PR**。
- 社区对"统一会话（Unified Sessions）被移除"的不满情绪明显（#7184，8 条评论），提示变更沟通方式需要改进。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

### 子代理架构重构落地
- **[PR #7023] [CLOSED] feat(agent,webui): unify subagents as foreground/background AgentLoop sessions**
  https://github.com/HKUDS/nanobot/pull/7023
  将子代理执行与 WebUI 会话管理收敛为单一的前台/后台 `AgentLoop` 会话模型，摘要显示净减少约 67 行生产代码。
- **[PR #7306] [OPEN] feat(agent,webui): rebuild subagents as promotable background sessions**
  https://github.com/HKUDS/nanobot/pull/7306
  作为 #7023 的替代方案，在 `main` 上从零重建，使子代理成为可直接在 `AgentLoop` 上执行的后台 `Session`（可提升为前台）。

### WebUI 体验与渲染修复
- **[PR #7308] [CLOSED] add paced Blur-in streaming text and live reading preview**
  https://github.com/HKUDS/nanobot/pull/7308
  解决流式回复在 WebSocket 分块到达时的抖动/突现问题，并在 `Appearance → Reading` 提供实时预览。
- **[PR #7312] [CLOSED] fix(webui): show code line numbers as the reply streams**
  https://github.com/HKUDS/nanobot/pull/7312
  修复多行代码块在流式输出时无行号、回复结束后行号出现导致约 36px 右移跳动的问题。
- **[PR #7310] [CLOSED] fix(webui): blend the Show more tab into the folded message**
  https://github.com/HKUDS/nanobot/pull/7310
  消除 "Show more" 折叠标签与上方正文之间的水平接缝。
- **[PR #7302] [CLOSED] fix(webui): hide stale workspaces from recent projects**
  https://github.com/HKUDS/nanobot/pull/7302
  文件夹选择器中出现 7 个同名 `workspace`（其中 6 个为已删除的测试目录），原有全路径去重无法过滤；新逻辑经网关侧校验后隐藏失效路径。
- **[PR #7301] [CLOSED] chore(webui): shorten the English automation label to "trigger"**
  https://github.com/HKUDS/nanobot/pull/7301
  "Triggered automatically" 占用时间戳旁大部分空间，英文标签缩短为 `trigger`，任务名保留在 hover/键盘聚焦及移动端菜单中。

### 执行环境与工具链修复
- **[PR #7305] [CLOSED] fix(exec): export a default PATH for Unix shell children**
  https://github.com/HKUDS/nanobot/pull/7305
  Unix 下 `exec` 过滤网关环境后未导出 `PATH`，导致 Bash 可借自身回退找到 `python3`，而 `/usr/bin/env python3` 或 Python 子进程找不到同一解释器。
- **[PR #7309] [CLOSED] fix(agent): prompt once when a shell command keeps returning the same result**
  https://github.com/HKUDS/nanobot/pull/7309
  命令反复成功返回相同结果而模型耗尽剩余步数时，由 runner 比较连续调用与结果、优先新用户输入，并判断是否给出提示，避免无效循环。

### 应用/插件目录单一数据源（进行中堆栈）
- **[PR #7300] [OPEN] fix(apps): keep independent plugins separate from CLI wrappers** https://github.com/HKUDS/nanobot/pull/7300
- **[PR #7303] [OPEN] feat(apps): project a single settings catalog in the gateway** https://github.com/HKUDS/nanobot/pull/7303
- **[PR #7304] [OPEN] refactor(webui): use the gateway catalog for Apps settings** https://github.com/HKUDS/nanobot/pull/7304

三者构成一条堆叠链（#7207 → #7300 → #7303 → #7304）：网关提供只读鉴权端点 `GET /api/settings/apps` 作为 CLI/MCP/插件投影的单一来源，WebUI 以一次请求打开 Apps 设置，取代原先两路独立计时响应的对账。此前 Apps 会因目录路径匹配而把独立插件误归到已安装 CLI 之下，可能隐藏用户自行添加的 MCP server 或 skill。

**整体进展评估**：今日合并的 17 条 PR 集中在"观测性可见的体验缺陷 + 关键执行环境正确性"，无破坏性变更；架构层面的净推进来自子代理模型收敛，但 #7306 仍在开放状态，尚未固化。

---

## 4. 社区热点

| 讨论 | 链接 | 要点 |
|---|---|---|
| **Issue #7184** [CLOSED] Unified Sessions broken（8 评论，当日最高） | https://github.com/HKUDS/nanobot/issues/7184 | 用户表示已使用 Unified Session 数月，功能被移除仅在版本 changelog 中以一处小注记说明；关闭时未给出替代方案。**诉求**：破坏性功能移除需要提前通知、迁移指引与弃用周期（deprecation window）。 |
| **PR #216** [OPEN] feat(a2a): Add A2A Protocol support（2026-02-06 创建，今日仍有更新） | https://github.com/HKUDS/nanobot/pull/216 | 长期开放的大型功能 PR：为 nanobot 增加 A2A 协议支持（A2A Server、Agent Card 等），使 nanobot 可被其他 A2A 智能体调用。标记 `conflict`，需要维护者做决策而非无限期悬挂。 |
| **Issue #7197** [CLOSED] web_search: optional objective（2 评论） | https://github.com/HKUDS/nanobot/issues/7197 | 让 `web_search` 向支持该参数的搜索提供方（内置 Keenable 起）传递可选 `objective`，即"智能体想达成什么"的简短描述，以提升检索相关性。已关闭，推测进入实现或评审。 |
| **PR #7023 / #7306** subagent 重构 | https://github.com/HKUDS/nanobot/pull/7023 · https://github.com/HKUDS/nanobot/pull/7306 | 关联 Linear 工单 NAN-638，是今日影响面最大的架构讨论。 |
| **Issue #7311** [OPEN] sessions.clear 残留 idle summary（1 评论） | https://github.com/HKUDS/nanobot/issues/7311 | 今日新开且已获得回应，属于会话状态污染类问题。 |

**背后诉求分析**：社区关注点正从"能不能用"转向"**长的、跨会话的、可预期的行为**"。Unified Sessions 抱怨、子代理会话化重构、idle summary 残留三者指向同一主题——用户把 nanobot 当作持续运行的个人助手，会话生命周期的语义一致性比单个功能更关键。

---

## 5. Bug 与稳定性

按严重程度排序。

### 🔴 高：数据静默丢失
- **[Issue #7314] [OPEN] MCP tool results with only `structuredContent` reach the model as "(no output)"**
  https://github.com/HKUDS/nanobot/issues/7314
  MCP 工具仅在 `structuredContent` 返回结果（`content: []`）时，`nanobot/agent/tools/mcp.py` 的 `MCPToolWrapper.execute` 只渲染常规内容，模型收到 `(no output)`，**数据被丢弃**。今日新开，0 评论，**无 fix PR**。影响所有仅返回结构化结果的 MCP 服务器。

### 🔴 高：配置导致的性能/可用性退化（静默）
- **[Issue #7313] [OPEN] `fallbackModels` silently clamps the effective context window to the smallest fallback preset**
  https://github.com/HKUDS/nanobot/issues/7313
  向 `agents.defaults.fallbackModels` 添加条目会把智能体的**有效上下文窗口**静默压缩到回退链中最小的那个窗口，启动无警告，`status` / `/model` 也无体现；大会话因此**无法触发压缩**（uncompactable）。今天新开，**无 fix PR**。这是配置语义与直觉相悖的典型陷阱，建议加启动告警与状态可见性。

### 🟠 中高：安全门形同虚设
- **[Issue #7293] [OPEN] exec deny/allow lists 与内置危险模式仅在 `restrictToWorkspace: true` 时生效**
  https://github.com/HKUDS/nanobot/issues/7293
  `exec` 命令守卫只在 `tools.restrictToWorkspace` 为 `true` 时运行。**默认值为 `false`**，此时内置危险命令列表、`denyPatterns`、`allowPatterns` 全部不检查，安全防护在默认配置下完全失效。**无 fix PR**，优先级应高于当前标注。

### 🟠 中：会话状态污染
- **[Issue #7311] [OPEN] `bot.sessions.clear()` 残留上一对话的 idle summary 到下一个 system prompt**
  https://github.com/HKUDS/nanobot/issues/7311
  `bot.sessions.clear(key)` 清空历史，但自动 idle compaction 生成的摘要仍留在下一次 system prompt 中，导致新会话继承无关上下文。今日新开，**无 fix PR**。

### 🟠 中：同一对话内回复被吞
- **[Issue #7278] [OPEN] 同对话 `message` 工具发送会抑制后续最终回复**
  https://github.com/HKUDS/nanobot/issues/7278
  智能体用 `message` 发一条进度更新后，Nanobot 将其视为本轮答案；完整最终回复被生成并保存，但**永不送达用户**。与上述 #7309（重复命令提示）同属"轮次结束判定"问题族。

### 🟡 中低：网络代理路径
- **[Issue #7296] [OPEN] 代理环境变量未同步进 `network.proxy`**
  https://github.com/HKUDS/nanobot/issues/7296
  `nanobot/config/network.py` 不处理 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` / `NO_PROXY`；通过环境变量配置代理（`useProxy: false`）的部署最终没有 `network.proxy`。
- **[Issue #7295] [OPEN] `NO_PROXY` 在共享代理路径被忽略**
  https://github.com/HKUDS/nanobot/issues/7295
  `nanobot/agent/tools/web.py:1164` 仍为 `mounts=None if proxy else httpx_env_proxy_mounts()`，配置了 `network.proxy` 后 `NO_PROXY` 被丢弃，包括本应直连的请求也走代理。

### 🟡 中低：回归与已修复项
- **[Issue #7284] [CLOSED] [Regression] WebUI 图片上传可见但无法转发引用**
  https://github.com/HKUDS/nanobot/issues/7284
  #6720 之后，agent 仍能"看到"WebUI 附件的 PNG，但不再获得可用于 `message.media` 的 source reference；网关仍在 `media` 中跟踪该上传。**回归问题，已关闭**（推测随今日 WebUI 修复一并处理）。
- **[Issue #7283 / #7285 / #7287] [CLOSED] 移动 WebUI 一组 3 条**（Android 竖屏 Language 子菜单被左边缘裁切；Android PWA 不遵守系统竖屏锁定；移动触屏不应显示 More tooltip 覆盖下方 `…` 控件）
  https://github.com/HKUDS/nanobot/issues/7283 · https://github.com/HKUDS/nanobot/issues/7285 · https://github.com/HKUDS/nanobot/issues/7287
  均由同一用户在 12-13 提交、次日关闭，移动端体验收敛迅速。

### ⏳ 长期在途的修复 PR
- **[PR #6427] [OPEN] [conflict] fix(tools): 跨 `exec_session` wait 迭代保留 stdin-closed 确认**
  https://github.com/HKUDS/nanobot/pull/6427
  `ExecSessionTool._wait` 只在首次轮询发 `input`/`close_stdin`，`manager.write` 从该次调用的 `close_stdin` 参数推导 `stdin_closed`，标志随首轮丢失。
- **[PR #6426] [OPEN] [conflict] fix(tools): 从沙箱 stderr 中剔除 xcrun 缓存拒绝噪声**
  https://github.com/HKUDS/nanobot/pull/6426
  原生 macOS 上 `/usr/bin/git` 是 xcrun shim，需访问被 seatbelt 有意阻止的 `xcrun_db` 缓存。

**小结**：#7314、#7313、#7293 三条高价值修复今日均无对应 PR，建议优先分配。#6426/#6427 已挂起近两个月且标记 `conflict`。

---

## 6. 功能请求与路线图信号

### 可能性较高（已有堆叠 PR 或明确实现路径）
- **Apps 设置单一目录**（#7300/#7303/#7304 堆叠链）：网关侧 `GET /api/settings/apps` + WebUI 单请求消费，收敛 CLI/MCP/插件投影。若堆叠链评审通过，下一版本大概率包含。
- **子代理可提升为后台会话**（#7306）：接续 #7023，含 NAN-638 工单上下文，属主干架构演进。
- **`web_search` 可选 `objective`**（#7197，已关闭）：对支持该参数的提供方开放，改动面小、收益直接，适合随功能版本发布。

### 中等可能（Telegram 通道功能批）— 同一作者 12-13 一日内提交 5 条
https://github.com/HKUDS/nanobot/issues/7290 · https://github.com/HKUDS/nanobot/issues/7289 · https://github.com/HKUDS/nanobot/issues/7294 · https://github.com/HKUDS/nanobot/issues/7291 · https://github.com/HKUDS/nanobot/issues/7292

| Issue | 请求 |
|---|---|
| #7290 | 向 Telegram 投递模型 reasoning（`BaseChannel.send_reasoning_delta`/`send_reasoning_end` 为 no-op，仅 `linear` 与 `websocket` 实现，Telegram 从未收到） |
| #7289 | 每轮把工具提示合并为一条消息（当前每个 tool hint 单独发送，一轮多次调用会产生消息爆发，见 `nanobot/channels/telegram/runtime.py:1226-1257`） |
| #7294 | 保留 reply/quote 上下文（只读 `message.reply_to_message`，`quote`、`external_reply` 丢失，见 `runtime.py:2025`） |
| #7291 | 自动生成 topic 标题（私人聊天的 forum topic 无名称时 Telegram 标记 `is_name_implicit` 并期望 bot 设置，但通道不看 topic 服务消息） |
| #7292 | 进度消息静默发送（`disable_notification=True`），避免每步都手机响铃；对标 Discord PR #6493 |

这组请求高度内聚：**Telegram 信息噪声控制 + 上下文完整性**，且 #7292 已有 Discord 侧同类先例，实现模式可复用。

### 探索性 / 需路线图决策
- **文件管理器**（[Issue #6822] [OPEN] [enhancement, priority: p2]，2026-11-27 创建，今日仍有更新）：Docker 部署下查看/下载文件非常不便，请求类似 hermes agent 的上传/下载文件管理器。**已积压 17 天无实质进展**，是明确的产品级能力缺口。
- **A2A 协议支持**（[PR #216]，自 2026-02-06 挂起）：若纳入，将显著改变 nanobot 的对外定位（从个人助手到可被编排的智能体节点），需要方向性表态。

---

## 7. 用户反馈摘要

**真实使用场景（来自 Issue 描述）**
- 社区中心活动排期起草（#7311）：用户用 nanobot 撰写 workshop 文案，说明其在**日常工作流类持续会话**中被真实使用，而非一次性问答。
- Docker 部署后管理文件（#6822）：把 nanobot 当自托管服务跑，对文件存取便利性有硬需求。
- Android 手机浏览器/PWA 上的 WebUI 日常使用（#7283/#7285/#7287）：移动端是实际主战场之一，"语言"子菜单被裁切、竖屏锁失效、浮层互扰直接损害可用性。
- macOS 上 `exec` 运行 git（#6426）、Unix 上 `exec` 调用 `python3`（#7305）：本地执行链路是高频路径，环境细节问题会被立即感知。

**不满意之处**
1. **破坏性变更沟通不足**：#7184 明确指出功能移除只体现在版本 changelog 的一处小注记里，用户甚至无法在更新前获知。这是今日最强负向信号。
2. **静默错误行为**：MCP 结果变 `(no output)`（#7314）、上下文窗口被悄悄压到最小值（#7313）、默认配置下 exec 安全列表不生效（#7293）——三者共性都是"没有任何提示"，比显式报错更难排查。
3. **工具提示噪声**：Telegram 每个 tool hint 一条消息、每条都触发通知（#7289/#7292），明显被当作日常困扰。
4. **WebUI 移动端细节打磨不足**（已快速响应）。
5. **会话清理不彻底**：#7311 中 `sessions.clear()` 后仍带上旧摘要，属于用户可明显察觉的逻辑错误。

**满意/正向信号（隐含）**
- 反馈质量高、复现步骤详尽（#7294、#7295、#7293 均给出文件行号），说明核心用户群熟悉代码且愿意贡献修复方案，是健康开源项目的特征。
- 移动端 3 条 UI Issue 均在提交次日关闭，迭代响应速度得到验证。

---

## 8. 待处理积压

### 🔴 长期开放、需决策
| 项 | 创建时间 | 状态 | 链接 |
|---|---|---|---|
| **PR #216** feat(a2a): A2A 协议支持 | 2026-02-06（挂起约 10 个月） | `conflict` | https://github.com/HKUDS/nanobot/pull/216 |
| **PR #6427** fix(tools): keep stdin-closed ack | 2026-10-24（约 7 周） | `conflict` | https://github.com/HKUDS/nanobot/pull/6427 |
| **PR #6426** fix(tools): drop xcrun cache-denial noise | 2026-10-24（约 7 周） | `conflict` | https://github.com/HKUDS/nanobot/pull/6426 |
| **Issue #6822** 文件管理器 | 2026-11-27（17 天，`priority: p2`） | OPEN，1 评论 | https://github.com/HKUDS/nanobot/issues/6822 |

**维护者关注建议**
1. **#216（A2A）**：已近一年无合并、持续 `conflict`。要么给出整合计划与评审人，要么明确拒绝并说明理由——长期悬挂既消耗贡献者信任，也让人无法判断路线图。
2. **#6426 / #6427**：两条均为系统性正确性修复（stdin 状态跨轮丢失、macOS 沙箱噪声），作者已给复现与根因，仅因冲突无法合并；建议 rebase 或由维护者接手，避免修复结论随代码漂移失效。
3. **#6822（文件管理器）**：积压最久的产品级请求，Docker 自托管场景高频；建议至少给出"接受 / 需要设计文档 / 暂不纳入"的明确表态。
4. **今日新开的三条高危 Issue**（#7314 / #7313 / #7293）尚无任何 PR 或评论，建议 24 小时内完成分级与分配，特别是 #7293 的默认配置安全问题。

---

*本日报仅基于所提供的 GitHub 数据生成；PR 评论数在源数据中为 `undefined`，故热点评级以 Issue 评论数与更新时间为准。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报（2026-12-14）

> 数据来源：Hermes Agent (github.com/nousresearch/hermes-agent) GitHub 数据
> 统计窗口：2026-12-14（过去 24 小时）

---

## 1. 今日速览

- **整体活跃度：高**。过去 24 小时共有 50 条 Issue 更新（新开/活跃 43，已关闭 7）与 50 条 PR 更新（待合并 40，已合并/关闭 10）；Issue 活跃与 PR 产出都处于较高水平。
- **重心在稳定性**。今日合并/关闭的 PR 集中在 gateway 事件循环阻塞、插件发现、关机清理、内存压力判定、重启通知重试等后端健壮性修复；桌面端方面有会话/项目通知的按 profile 与 chat 作用域优化。
- **积压风险突出**。待合并 PR 40 条，约为已合并/关闭 10 条的 4 倍；多条 2026-07 至 2026-10 期间创建的 Issue 至今仍处于打开状态，并持续有新评论，说明维护者响应能力与流入量之间存在明显缺口。
- **版本节奏**：发布 1 个 canary 版本（v1.0.3+canary.20261214T070524Z），属于 canary 通道构造版本，不建议生产环境跟进。

---

## 2. 版本发布

### canary.20261214T070524Z-v1.0.3
- **标签**：`canary.20261214T070524Z-v1.0.3`
- **标题**：Hermes Agent v1.0.3+canary.20261214T070524Z
- **发布日期**：2026-12-14
- **内容**：canary 预发布构建；发布说明提供 Hermes Desktop 下载表（macOS / Apple Silicon DMG 等），其余通道与架构条目在本日数据中被截断。
- **破坏性变更**：本日提供的材料中未声明任何破坏性变更。
- **迁移注意事项**：材料未给出迁移步骤。鉴于其为 canary 通道且构建时间戳为当日，建议仅在测试/预览环境验证，生产环境等待稳定版。相关配置迁移风险可参考今日关闭的 PR #168763（fleet v58 构建遗留的永久无效配置值修复，migration 59）。

---

## 3. 项目进展

今日已合并/关闭 10 个 PR，可识别的重要推进如下：

| PR | 类型 | 推进内容 |
|---|---|---|
| [#168097](https://github.com/NousResearch/hermes-agent/pull/168097) | fix(gateway) P2 | 将插件发现移出事件循环：bootstrap 期预取插件发现，新增异步访问器（`asyncio.to_thread`），入站 hook 与会话命令改走异步路径 → 直接缓解网关启动与请求卡顿 |
| [#168096](https://github.com/NousResearch/hermes-agent/pull/168096) | backend/local P2 | 用 watchdog 预算约束终端环境清理：按剩余关机预算限速、并行度受限，超时即停止调度 |
| [#168095](https://github.com/NousResearch/hermes-agent/pull/168095) | fix(gateway) P2 | 内存压力判定纳入 Swap：采集 `SwapTotal`/`SwapFree`，swap 余量低于 10% 视为至少 elevated，并在 status API 暴露该数据 |
| [#168094](https://github.com/NousResearch/hermes-agent/pull/168094) | fix(gateway) P2 | 对“欠发”的 restart 通知每 5 分钟重试（沿用 30 分钟 TTL），保留重连重放路径，关机时取消重试任务 |
| [#168763](https://github.com/NousResearch/hermes-agent/pull/168763) | fix(config) P2 | migration 59：对 fleet 专用构建遗留的四项永久无效配置值做修复，而非持续告警 |
| [#164611](https://github.com/NousResearch/hermes-agent/pull/164611) | perf(gateway,desktop) P2 | 会话/项目变更通知按 profile 与 chat 作用域化：由“空 payload + 全 profile 广播 + 15 次完整 RPC”降为“profile+chat + 单行 RPC”，树重建 0 次 |
| [#169794](https://github.com/NousResearch/hermes-agent/pull/169794) | fix(desktop) P3 | 多网关连接下切换网关时保留主 chat 归属，避免主网关后台更新被误判为第二网关来源 |

同时，Issue 侧今日关闭 7 条，包括可观测的稳定性修复闭环：
- [#143222](https://github.com/NousResearch/hermes-agent/issues/143222) Kanban dashboard `/dispatch` 端点绕过 `max_in_progress` / `max_in_progress_per_profile` 上限（13 条评论，已关闭）
- [#81381](https://github.com/NousResearch/hermes-agent/issues/81381) Kanban dashboard nudge 可突破 `max_in_progress` 运行上限（已关闭，与上条同源）
- [#147377](https://github.com/NousResearch/hermes-agent/issues/147377) 遗留 Bot Chat 行无法被任何 actor 接管、`message_agent` 永久 `not_found`（已关闭）
- [#169813](https://github.com/NousResearch/hermes-agent/issues/169813) Desktop 渲染层会话状态未做上界约束（已关闭）

**推进幅度评估**：本批合并以“后端稳健性 + 桌面可扩展性”为主线，属于预防性/降低故障面的改进；功能性新增有限（除插件目录升级类 chore PR 外）。项目健康度在稳定性方向明显改善，但合并吞吐低于流入。

---

## 4. 社区热点

**评论最多的 Issues：**

1. [#143222](https://github.com/NousResearch/hermes-agent/issues/143222) — 13 评论，1 👍，已关闭。Kanban dashboard 的 `POST /dispatch` 未传递 `max_in_progress` / `max_in_progress_per_profile`，两者默认 `None` 从而跳过上限校验。
   → **诉求**：并发上限对“所有入口”一致生效，而非仅 gateway 内嵌 dispatcher。
2. [#147377](https://github.com/NousResearch/hermes-agent/issues/147377) — 7 评论，已关闭。7 个 profile 中有 3 个的 canonical "Bot Chat" 行无法被接管、gateway 永不替换，`message_agent`/bot 中继投递每次都 `not_found`。
   → **诉求**：多 profile 登录态数据迁移的可修复性，错误状态不应“永久不可恢复”。
3. [#140507](https://github.com/NousResearch/hermes-agent/issues/140507) — 6 评论，1 👍，仍开放。Windows 11 + AMD Strix Halo（128GB 统一内存）上无法下载并运行本地大模型，未把统一内存能力纳入判定。
   → **诉求**：本地模型硬件探测需支持核显统一内存架构。
4. [#156124](https://github.com/NousResearch/hermes-agent/issues/156124) — 6 评论，开放。多 profile 安装下，后台 review 可修改被父会话视为“冻结输入”的共享 `skills.external_dirs` 文件，缺乏对自主写入的审批机制与 reviewer 选择（模型/回退槽/profile）。
   → **诉求**：自主写入的可审计与授权边界。
5. [#160841](https://github.com/NousResearch/hermes-agent/issues/160841) — 5 评论，开放。多 profile 复用网关时，冷启动按 bot 串行承担完整空闲 `getUpdates` 长轮询窗口，4 个 bot 启动 45.8s。
   → **诉求**：冷启动延迟随 profile 数线性恶化，需要并行化/去抖。
6. [#81381](https://github.com/NousResearch/hermes-agent/issues/81381) — 5 评论，1 👍，已关闭。与 #143222 同源，dashboard Nudge 突破并发上限。

**趋势判断**：热点高度集中在 **Kanban 并发上限执行**（两条闭环）与 **多 profile/多 bot 网关**（冷启动、channel 目录、会话归属、登录态迁移）两类系统性问题上。评论区显示用户对“配置约束只在部分代码路径生效”这一模式反应强烈——本次两条 Kanban 限流 Issue 的合并关闭是直接回应。

---

## 5. Bug 与稳定性

按严重程度排列（P2 为最高可见级别）：

**P2（今日活跃）**

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#160841](https://github.com/NousResearch/hermes-agent/issues/160841) | gateway 冷启动逐 profile 串行等待完整 Telegram 长轮询窗口，4 bot 启动 45.8s | 无可见 PR；同日 PR #168097 的“插件发现移出事件循环”属于同方向但非针对此问题 |
| [#169551](https://github.com/NousResearch/hermes-agent/issues/169551) | 凭据池中两条共享同一 key 的重复条目绕过“唯一凭据冷却”，一次瞬时 429 使整个池冷却 1 小时，新会话立即失败（今日新开） | 无可见 PR |
| [#167667](https://github.com/NousResearch/hermes-agent/issues/167667) | Prompt-cache keep-alive 重放的有效 prompt 更短，导致 Claude（经 OpenRouter）反复重写缓存 | 无可见 PR |
| [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) | `drive_preview` / `preview.act` 在复用本地 profile + 平铺布局下确定性拒绝：`"The in-app browser only takes actions in the session the user is looking at."` | 无可见 PR |
| [#141023](https://github.com/NousResearch/hermes-agent/issues/141023) | `gateway.multiplex_profiles: true` 下 `channel_directory.json` 不刷新，被服务 profile 的 Slack/Discord/Telegram 适配器缺失目录 | 无可见 PR |
| [#165877](https://github.com/NousResearch/hermes-agent/issues/165877) | 消息 `/stop` 停掉进程后，该进程仍可开启新一轮自动 turn 或产生误导性失败提示 | 无可见 PR |
| [#66704](https://github.com/NousResearch/hermes-agent/issues/66704) | `busy_input_mode: steer` 下 steer 与 turn 结束非原子竞争：steer 被静默丢失（turn 以 `interrupted_during_api_call` 结束），且过期驱逐可导致会话双跑；标记 `needs-repro` | 无可见 PR |
| [#132391](https://github.com/NousResearch/hermes-agent/issues/132391) | 完成尾段被截断或处于退避期时，launch 持续重新 exec store 解释器直至 E2BIG；带 `sweeper:risk-compatibility` 标记 | 无可见 PR |
| [#156609](https://github.com/NousResearch/hermes-agent/issues/156609) | 基准侧：FrontierHarness v1.1 中 Hermes verifier 通过数最高但排名 #5，其中 30 次通过被判定为“在线答案查找”而作废 | 无可见 PR |
| [#146725](https://github.com/NousResearch/hermes-agent/issues/146725) | Kanban worker 收到两次 task card（dispatcher 首条消息 + 强制首次 `kanban_show`），两份均留在上下文直至运行结束，造成上下文浪费 | 无可见 PR |

**P3（今日活跃）**

| Issue | 问题 | Fix PR 状态 |
|---|---|---|
| [#140507](https://github.com/NousResearch/hermes-agent/issues/140507) | Windows + AMD Strix Halo 128G 统一内存无法运行本地大模型 | 无可见 PR |
| [#169584](https://github.com/NousResearch/hermes-agent/issues/169584) | Windows cron tick 每次以控制台进程 spawn 一次性 runner，黑窗口闪烁（含 watchdog 任务约 850 次/天）（今日新开） | 无可见 PR |

**桌面端性能修复（PR 侧，已提出待合）**

- [#169841](https://github.com/NousResearch/hermes-agent/pull/169841)（P3）：>10,000 条 chat 时每条消息都触发 Desktop 全窗口重载 chat 列表与项目侧栏重建，约每 2 秒一次；PR 改为 gateway 侧收敛。
- [#169839](https://github.com/NousResearch/hermes-agent/pull/169839)（P2）：新建 chat 的首条消息被网关串行处理的若干后台查询（命令列表、模型列表、运行中进程等）阻塞。

**最严重的回归风险**：仅 #132391 被标注为兼容性风险 sweeper；**未在任何活跃 P2 上看到同日 fix PR**，这是当前最主要的稳定性缺口。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 可能性判断（基于已有 PR/提交方向） |
|---|---|---|
| cron `script_failure_policy`：预跑脚本非零退出时直接失败、不唤醒 agent | [#123441](https://github.com/NousResearch/hermes-agent/issues/123441) | 实现成本低、与现有 `wakeAgent: false` 门控同概念；但今日无相关 PR，短期不确定 |
| 维护态暂停（pause）并在健康重启后自动恢复 | [#147005](https://github.com/NousResearch/hermes-agent/issues/147005) | 与今日合并的 gateway 重启通知重试（#168094）、关机清理（#168096）同属运维健壮性集群，逻辑上互补；需注意 `hermes pause` 被定义为全局紧急停止的安全语义 |
| 后台 review 写入共享 skill 目录的审批机制 + reviewer 首选（模型/回退槽/profile） | [#156124](https://github.com/NousResearch/hermes-agent/issues/156124) | 涉及 agent 权限模型设计，属较大改动；无 PR |
| 人类 turn 在工具已给出可见回复时允许“静默结束” | [#139233](https://github.com/NousResearch/hermes-agent/issues/139233) | 与 #110952 后引入的静默标记告警直接相关，范围窄，适合作为参数化开关 |
| 每 turn hop 计时与首 token 耗时写入日志 | [#169840](https://github.com/NousResearch/hermes-agent/pull/169840)（已有 PR，待合） | **已具备 PR**，最可能进入下一个版本 |
| Desktop 磁盘插件并行加载、主题插件优先 | [#169161](https://github.com/NousResearch/hermes-agent/pull/169161)（已有 PR，待合） | **已具备 PR**；与今日合并的 #168097“插件发现移出事件循环”方向一致，合流概率较高 |
| Desktop Connections 用选定账号做连通性验证并试发未发送草稿 | [#169704](https://github.com/NousResearch/hermes-agent/pull/169704)（已有 PR，待合） | **已具备 PR**；解决“绿标 Connected 但未验证可读数据”的可见性问题 |
| 插件目录更新：`spanish-top-tech-companies` 1.10.0、OpenViking 2.1.2→3.0.2 | [#168787](https://github.com/NousResearch/hermes-agent/pull/168787)、[#166604](https://github.com/NousResearch/hermes-agent/pull/166604)（待合） | 常规目录维护，CI 通过即可合 |

---

## 7. 用户反馈摘要

**真实痛点（按出现频次）**

1. **配置约束执行不一致**：`max_in_progress` 在 gateway dispatcher 生效、在 dashboard nudge 不生效（#143222、#81381）。用户花费长期追踪并交叉引用同类问题，反映“同一个参数不同入口行为不同”是信任损耗的主要来源。
2. **多 profile / 多 bot 场景是主要失控面**：冷启动串行 45.8s（#160841）、`channel_directory.json` 不刷新（#141023）、Bot Chat 行不可接管（#147377）、桌面多网关切换时归属错乱（#169794）、多 profile 共享 skill 目录被后台 review 修改（#156124）。用户普遍已启用 `multiplex_profiles` / 多 bot 生产部署。
3. **Windows 体验问题具体且高频**：统一内存 GPU 不被识别导致无法跑本地模型（#140507）；cron 每次 spawn 闪黑窗、日均约 850 次（#169584）。
4. **成本与缓存不透明**：Prompt-cache keep-alive 反而造成重复缓存写入（#167667），直接冲击计费与延迟敏感的 OpenRouter/Claude 用户。
5. **上下文浪费**：Kanban worker 重复收到 task card 且两份常驻（#146725）。
6. **基准表现的双面反馈**：#156609 中 Hermes 的 verifier 通过数最高（正面能力信号），但 30 次因“联网查到公开答案”作废（负面评测信号），揭示了 agent 联网工具与任务约束之间的冲突。

**满意度信号**
- 桌面端有明显正反馈方向：会话/项目通知作用域化使树重建从多次降为 0（#164611），大 profile 侧栏重建（#169841）、首条消息排队（#169839）等性能修复被明确提出，说明“大规模聊天数”是已存在的实际使用形态。
- Kanban 并发上限两条 Issue 今日关闭，说明长期反馈最终获得处理。

**不满之处归纳**：Bug 从报告到关闭周期长（见第 8 节）；部分问题带 `needs-repro` 后长期停摆，用户需自行提供更多证据；配置类问题的“告警但不修复”模式（#168763 的描述所针对的模式）在校验上造成持续摩擦。

---

## 8. 待处理积压

**长期活跃但仍开放的 Issue（按创建时间排序）**

| 创建时间 | Issue | 备注 |
|---|---|---|
| 2026-07-18 | [#66704](https://github.com/NousResearch/hermes-agent/issues/66704) busy-steer 非原子 / 会话双跑（P2，`needs-repro`，带 session-state 与 message-delivery 风险标记） | 近 5 个月未结束，属会话正确性问题，影响面大 |
| 2026-08-07 | [#81381](https://github.com/NousResearch/hermes-agent/issues/81381) Kanban nudge 超并发上限（今日已关闭） | 已闭环，仅作历史参考 |
| 2026-09-26 | [#123441](https://github.com/NousResearch/hermes-agent/issues/123441) cron `script_failure_policy` | 小需求，长期无 PR |
| 2026-10-03 | [#132391](https://github.com/NousResearch/hermes-agent/issues/132391) launch 循环 re-exec → E2BIG（P2，兼容性风险） | 安装/更新链路，长期未修 |
| 2026-10-15 | [#139233](https://github.com/NousResearch/hermes-agent/issues/139233) 工具已回复时允许静默结束 | 低优先级但可参数化 |
| 2026-10-17 | [#140507](https://github.com/NousResearch/hermes-agent/issues/140507) Strix Halo 统一内存本地模型 | 硬件适配需求 |
| 2026-10-18 | [#141023](https://github.com/NousResearch/hermes-agent/issues/141023) `channel_directory.json` 不刷新 | 多 profile Slack/Discord/Telegram |
| 2026-10-22 | [#143222](https://github.com/NousResearch/hermes-agent/issues/143222) Kanban `/dispatch` 绕过上限（今日已关闭） | 已闭环 |
| 2026-10-30 | [#146725](https://github.com/NousResearch/hermes-agent/issues/146725) Kanban worker 重复卡片 | 上下文成本 |
| 2026-10-30 | [#147005](https://github.com/NousResearch/hermes-agent/issues/147005) 维护态暂停 + 自动恢复 | 运维需求 |
| 2026-11-13 | [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) `drive_preview` 确定性拒绝（P2） | 桌面浏览器工具核心路径受阻 |
| 2026-11-15 | [#156124](https://github.com/NousResearch/hermes-agent/issues/156124) skill 写入安全与 reviewer 选择 | 权限模型设计 |
| 2026-11-16 | [#156609](https://github.com/NousResearch/hermes-agent/issues/156609) FrontierHarness v1.1 排名与判罚 | 评测口径争议 |
| 2026-11-27 | [#160841](https://github.com/NousResearch/hermes-agent/issues/160841) 冷启动串行长轮询（P2） | 启动性能 |

**待合并 PR 积压提醒**
- 待合并 40 条 vs 已合并/关闭 10 条，队列压力明显。其中早期已提交且仍在等待的包括 [#166604](https://github.com/NousResearch/hermes-agent/pull/166604)（2026-12-09，插件目录更新）与 [#168787](https://github.com/NousResearch/hermes-agent/pull/168787)（2026-12-12）；两者均为低风险目录维护类，若长期滞留会持续消耗贡献者意愿。
- [#169814](https://github.com/NousResearch/hermes-agent/pull/169814) 为 bot 自动生成的格式修复（CI 通过即 squash 自动合并），可作为判断 CI 是否畅通的探针——若其长期未合，说明主干 CI 或队列本身存在堵塞。

**维护者建议关注顺序**
1. 会话正确性 P2：#66704（steer 竞争）与 #132391（launch 循环）——均为会话状态/兼容性风险，且已积压数月至两个多月。
2. 多 profile 网关系统性缺口：#160841（冷启动）、#141023（channel 目录）、#154823（桌面会话归属）三条共同指向 `multiplex_profiles` 的真实部署质量。
3. 成本类：#167667 影响 API 计费，建议优先确认。
4. 合并吞吐：优先清理目录/格式类低风险 PR，缩短贡献者反馈周期。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-14）

## 1. 今日速览

今日项目活跃度**偏高**，以 Issues 讨论为主、代码合入为辅：过去24小时共更新 13 条 Issue（12 条新开/活跃，1 条关闭）和 2 条已关闭 PR，无新版本发布。最显著的信号是 `Android-Login-Analysis` 与 `Tardfyou` 用户集中提交了多份安全与沙箱绕过报告（#3480、#3479、#3492、#3494 等），使“安全性”成为今日的主题。社区功能诉求仍集中在第三方服务集成（AI/ML API、WhatsApp Business 官方接口），驱动项目扩展 provider 与 channel 生态。同时，`LeonardoDiasRR` 在今日新开 4 个并发/生命周期相关 Bug，暴露 channels/manager 与 gateway 在重载与慢目标下的稳定性缺陷。整体看，项目功能扩展路径清晰，但安全与并发健壮性面临集中暴露，需维护者优先响应。

## 2. 版本发布

无新版本发布，因此省略本节。

## 3. 项目进展

今日有 2 条 PR 关闭，均非合并进主线的功能推进，而是清理积压：

- **PR #2363 [CLOSED] Fix WebSocket authentication and standardize header casing**（作者 nglmercer，创建 2026-04-05，更新 2026-12-14）  
  该 PR 涉及 WebSocket 鉴权修复与 header 大小写标准化，长期挂起后于今日关闭。链接：sipeed/picoclaw PR #2363
- **PR #3471 [CLOSED] [stale] feat(providers): add LLMTR as an OpenAI-compatible provider**（作者 knowhycodata，创建 2026-11-14，更新 2026-12-13）  
  为 `model_list` 引入 LLMTR 作为命名 OpenAI 兼容 provider（默认 API base 为 `https://llmtr.com/v1`）。该 PR 因 stale 状态被关闭，未合入。链接：sipeed/picoclaw PR #3471

**评估**：今日没有实质性功能或修复合入主线，项目代码层面向前推进有限；PR 处理偏向于清理而非交付。需注意两条关闭 PR 的关闭原因未明确标注为“已合并”，按数据概览归入“已合并/关闭”。

## 4. 社区热点

按评论数排序的今日活跃讨论：

- **Issue #3484 [OPEN] [Feature] Add AI/ML API as a named OpenAI-compatible provider**（3 评论，👍0）  
  作者 Lookoff-AIMLAPI 代表 aimlapi.com 团队，宣传其聚合 10,000+ 模型与 MCP 工具的 API、400k+ 用户，请求将 AI/ML API 作为命名 OpenAI 兼容 provider 接入。链接：sipeed/picoclaw Issue #3484  
  **诉求分析**：这是典型的厂商主动寻求生态接入，与已关闭的 #3471（LLMTR provider）同属一类需求，反映出用户希望在不覆盖既有 provider 配置的前提下使用多家 OpenAI 兼容端点。
- **Issue #3481 [CLOSED] [stale] Allow exact-name calls to deferred MCP tools**（3 评论，👍0）  
  来自实际使用场景：用户以 PicoClaw v0.3.1 在旧 Android 手机上作为语音助手运行时，将 TV MCP 工具设为 deferred 以保持 schema 不出现在无关请求中；但在真实“开电视”请求时遇到问题。链接：sipeed/picoclaw Issue #3481  
  **诉求分析**：deferred MCP 工具的按名精确调用是资源受限设备上的关键可用性需求，该 Issue 因 stale 被关闭而非解决。
- **Issue #3480、#3479**（各 2 评论，👍0）  
  均为 `Android-Login-Analysis` 提交的守卫/工作区限制绕过报告。链接：sipeed/picoclaw Issue #3480、sipeed/picoclaw Issue #3479

## 5. Bug 与稳定性

按严重程度排列（所有条目均无关联 fix PR 标注）：

**高严重度 — 安全守卫失效 / 沙箱绕过**

1. **Issue #3495 [OPEN] Security/Bug: Fail-Open HookManager.BeforeTool**（Tardfyou，2026-12-14）  
   指出 `pkg/agent/hooks.go:466-502,716-758` 忽略 `!ok`（hook 崩溃/错误/5s 超时）并继续执行（`HookActionContinue`），属于 fail-open，CWE-636、CWE-863。链接：sipeed/picoclaw Issue #3495
2. **Issue #3494 [OPEN] Security/Bug: ExecTool PTY write/send-keys Bypass & Unscoped globalSessionManager**（Tardfyou，2026-12-14）  
   `pkg/tools/shell.go:275-290,729-1112` 仅在 `action="run"` 时强制执行 `allowRemote` 与 `guardCommand`，`write`/`send-keys` 可注入任意内容，CWE-863。链接：sipeed/picoclaw Issue #3494
3. **Issue #3493 [OPEN] Security/Bug: Model-Controlled command_confirm: true + Hookless CronTool.ExecuteJob**（Tardfyou，2026-12-14）  
   `pkg/tools/cron.go:218-232,499-515,620-627` 信任 LLM 提供的 `command_confirm: true` 以覆盖 `allow_command = false`，CWE-862。链接：sipeed/picoclaw Issue #3493
4. **Issue #3480 [OPEN] [BUG] Guards cover less than the docs suggest**（Android-Login-Analysis，2026-11-29 创建，2026-12-13 更新）  
   三条守卫存在单路径失效：工作区限制不适用于 MCP 工具；子进程隔离不适用于 `edit_file`/`append_file`；exec 拒绝模式与引号处理的覆盖不足。链接：sipeed/picoclaw Issue #3480
5. **Issue #3479 [OPEN] [BUG] Workspace and path checks can be left**（Android-Login-Analysis，2026-11-29 创建，2026-12-13 更新）  
   在默认 `restrict_to_workspace: true` 下，路径检查仍可通过 allow-path 同级目录、符号链接目录、shell 前置 swap 以及 `.git` 指针绕过。链接：sipeed/picoclaw Issue #3479

**中严重度 — 并发与资源生命周期**

6. **Issue #3497 [OPEN] channels/manager: enqueue races worker-queue closure（send-on-closed-channel panic, message loss）**  
   向 channel worker 入队未考虑退休状态，队列可能在发送前被关闭（`UnregisterChannel` in `manager.go:2028`、`StopAll` 路径 `:1393`），可导致 panic 与消息丢失。链接：sipeed/picoclaw Issue #3497
7. **Issue #3496 [OPEN] channels/manager: unbounded outbound drain under the manager lock stalls all channels**  
   `UnregisterChannel`/`StopAll` 在持有全局 manager 锁（`m.m...`）时阻塞等待 `<-w.done`/`<-w.mediaDone`，无界 drain 会阻塞所有 channel。链接：sipeed/picoclaw Issue #3496
8. **Issue #3498 [OPEN] channels/manager: single dispatcher blocks inline on a slow destination**  
   每个出站流仅有一个 dispatcher goroutine，使用无 per-destination 超时或背压的阻塞 select，慢目标会延迟无关 channel。链接：sipeed/picoclaw Issue #3498
9. **Issue #3499 [OPEN] gateway: media store replaced on every reload orphans in-flight refs and leaves files behind**  
   `gateway.go` 在启动（`:445`）与重载（`:693`）时都会新建 `FileMediaStore`，导致在途任务持有的引用被孤立并遗留文件。链接：sipeed/picoclaw Issue #3499

**汇总 / 回归**

10. **Issue #3492 [OPEN] [BUG] Six settings that do not hold in v0.3.1**（Android-Login-Analysis，2026-12-13）  
    列出 v0.3.1 中六项未生效的设置，包括：工作区上下文文件可通过链接读到工作区外；`web_fetch` 的私有主机过滤不覆盖 exec；超时的 `before_tool` hook 放行调用；配置热重载执行了……（摘要截断）。链接：sipeed/picoclaw Issue #3492

**低严重度**：无单独列出的崩溃/回归项；Issue #3481（deferred MCP 工具精确名调用失败）已因 stale 关闭。链接：sipeed/picoclaw Issue #3481

## 6. 功能请求与路线图信号

- **OpenAI 兼容 provider 扩展（AI/ML API）** — Issue #3484，3 评论，厂商方主动对接；同类需求 LLMTR（PR #3471）刚因 stale 关闭，表明此类“命名 provider”接入存在持续需求但缺少稳定落地路径。链接：sipeed/picoclaw Issue #3484
- **WhatsApp Business Cloud API（Meta 官方）channel** — Issue #3487 [OPEN] [stale]（已于 2026-12-13 更新），指出 PicoClaw 当前仅支持两条非官方路径：`pkg/channels/whatsapp`（通用 WebSocket 桥接）与 `pkg/channels/whatsapp_native`（whatsmeow，个人号二维码配对），均未使用 Meta 官方接口。链接：sipeed/picoclaw Issue #3487
- **deferred MCP 工具的按名精确调用** — Issue #3481，已因 stale 关闭；需求来自旧 Android 手机上的语音助手场景，可能仍会以新 Issue 形式回归。链接：sipeed/picoclaw Issue #3481

**判断**：基于今日 PR 数据（0 条待合并），暂无证据表明上述任何功能已进入合并流程或下一版本计划；两条 stale 关闭的 provider 相关条目（PR #3471、Issue #3481）反而提示维护者需为这类“生态接入 + 可用性改进”需求建立更明确的处理机制。

## 7. 用户反馈摘要

- **使用场景**：旧 Android 手机上的语音助手以 PicoClaw v0.3.1 作为运行时，通过 MCP/TV 工具控制家电；这是资源受限设备上的实际部署场景（Issue #3481 作者 yxp5123-wq）。
- **主要不满 1 — 安全承诺与实现不一致**：多位用户（Android-Login-Analysis、Tardfyou）以代码行级引用报告守卫、隔离、hook、cron 确认等机制在不同路由上失效，核心痛点是“文档描述的防护覆盖面小于实际”。相关：#3480、#3479、#3492、#3493、#3494、#3495。
- **主要不满 2 — channels/manager 与 gateway 的健壮性**：用户 LeonardoDiasRR 在同一日内系统性地报告消息丢失、panic、全局锁阻塞与媒体文件遗弃四类问题，指向多 channel 并发与热重载路径的治理缺失。相关：#3496、#3497、#3498、#3499。
- **主要不满 3 — 生态接入路径不够清晰**：第三方服务方（AI/ML API 团队）主动请求成为命名 provider；WhatsApp 用户请求官方 Business Cloud API 支持，说明现有非官方桥接方式无法满足合规/生产需求。相关：#3484、#3487。
- **中立/推广性反馈**：Issue #3484 由厂商团队发布，含产品规模宣称（10,000+ 模型、400k+ 用户），属生态合作请求而非普通使用反馈。

## 8. 待处理积压

维护者需关注以下长期未响应或已 stale 但需求仍成立的重要条目：

- **PR #2363 [CLOSED]** — 创建于 2026-04-05，历时约 8 个月后于今日关闭的 WebSocket 鉴权与 header 大小写修复。若为 stale 清理而非替代修复，需确认 WebSocket 鉴权问题是否另行解决。链接：sipeed/picoclaw PR #2363
- **PR #3471 [CLOSED] [stale]** — LLMTR 命名 OpenAI 兼容 provider，创建 2026-11-14，因 stale 关闭；与活跃 Issue #3484 形成同类需求，建议合并处理或给出 provider 接入规范。链接：sipeed/picoclaw PR #3471
- **Issue #3481 [CLOSED] [stale]** — deferred MCP 工具精确名调用，创建 2026-11-29，因 stale 关闭但场景真实（旧设备语音助手）。链接：sipeed/picoclaw Issue #3481
- **Issue #3487 [OPEN] [stale]** — WhatsApp Business Cloud API channel，创建 2026-12-06，仅 1 评论且已标记 stale，尚无维护者回应迹象。链接：sipeed/picoclaw Issue #3487
- **Issue #3480 / #3479 [OPEN]** — 均由 Android-Login-Analysis 于 2026-11-29 创建，至 2026-12-13 仍活跃（各 2 评论），涉及沙箱与工作区绕过，属高风险长期挂起项。链接：sipeed/picoclaw Issue #3480、sipeed/picoclaw Issue #3479

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报 · 2026-12-14

> 数据来源：GitHub Issues / PR（过去 24 小时），项目地址：github.com/qwibitai/nanoclaw

---

## 1. 今日速览

今日项目保持高活跃度：Issues 11 条更新（9 条新开/活跃，2 条关闭）、PR 13 条更新（7 条待合并，6 条已合并/关闭），无新版本发布。

讨论焦点高度集中在 **OneCLI 凭证网关**（#4068、#4642、#3205、#3991、#4410、#4409 等多条 Issue 围绕它展开），并已出现升级至最新 OneCLI 的实质性 PR（#4674），显示这是当前最明确的工程推进方向。

修复层面有两项已关闭的关键 bugfix：#4660（防护拒绝后 Claude 会话需 `/clear` 才能恢复）与 #4484（更新切换前未检查快照磁盘空间），二者均已关闭。

稳定性方面新增 1 条今日新开 Bug（#4681，Teams 审批卡片所有者点击被拒），严重程度中高。

评分：活跃度 **高**，协作方向集中但存在长期未决设计分歧（见积压部分）。

---

## 2. 版本发布

无（过去 24 小时无新 Release）。

---

## 3. 项目进展

今日已关闭/合并的重要 PR：

| PR | 标题 | 状态 | 推进内容 |
|---|---|---|---|
| [#4660](https://github.com/nanocoai/nanoclaw/pull/4660) | fix(agent-runner): recover a Claude chat after a safeguard refusal | CLOSED | 修复防护拒绝后 Claude 会话卡死、必须手动 `/clear` 的问题：被拒的对话不再滞留在会话记录（transcript）中，避免 Claude Code 卡在回退会话上 |
| [#4484](https://github.com/nanocoai/nanoclaw/pull/4484) | fix(update): check snapshot space before cutover stops the service | CLOSED | 更新切换（cutover）现在先检查快照可用磁盘空间再停服务，且同一时间只允许一次 cutover；此前在停服务、杀掉 agent 之后才检查，失败时损失大 |
| [#4680](https://github.com/nanocoai/nanoclaw/pull/4680) | Fix whatsapp relink | CLOSED | WhatsApp 重新关联流程修复（摘要未提供细节） |

其他已关闭项为依赖维护类（Dependabot）：[#4645](https://github.com/nanocoai/nanoclaw/pull/4645)（dev-minor-patch 4 项）、[#4595](https://github.com/nanocoai/nanoclaw/pull/4595)（actions-minor-patch 2 项）、[#4593](https://github.com/nanocoai/nanoclaw/pull/4593)（container node 镜像 `e9f565d` → `be979e5`）。

在研（OPEN）的重要 PR：

- [#4674](https://github.com/nanocoai/nanoclaw/pull/4674) feat(add-onecli): upgrade to the latest OneCLI，含 bug 修复 —— 将 `/add-onecli` 从网关 1.45 迁移到当前 OneCLI（网关 3.3.1），并为已有安装提供升级路径；明确“不做重构，只保留新 OneCLI 所需变更”。该 PR 直接呼应 #4068 的版本固定问题。
- [#4682](https://github.com/nanocoai/nanoclaw/pull/4682) / [#4675](https://github.com/nanocoai/nanoclaw/pull/4675) agent-images 镜像刷新（`v2026.11.0-20261214T1022`、`v2026.11.0-20261213T1450`）。
- [#4678](https://github.com/nanocoai/nanoclaw/pull/4678)、[#4677](https://github.com/nanocoai/nanoclaw/pull/4677)、[#4643](https://github.com/nanocoai/nanoclaw/pull/4643)、[#4676](https://github.com/nanocoai/nanoclaw/pull/4676) 依赖升级（dev-minor-patch、actions、agent-runner-dev、Node 22.23.5-slim → 22.24.0-slim）。

整体推进评价：两条已关闭的核心 bugfix 都属于“用户可感知的可靠性/数据安全”层面（会话可用性、更新流程不误伤运行中 agent），具备实际价值；#4674 若落地，可一次性解决多条 OneCLI 相关 Issue 的根因。

---

## 4. 社区热点

按更新活跃度与讨论集中度排序（均为 2026-12-13/14 更新）：

1. [#4068](https://github.com/nanocoai/nanoclaw/issues/4068) — `[capability] Support OneCLI 2.x gateway (needed for Google Docs edit scope)`（4 条评论，今日更新）
   长期存在的版本固定问题：NanoClaw 将 OneCLI 网关固定在 1.42.0（`.claude/skills/add-onecli/versions.json`），该版本下 Google Docs 连接只能申请 `drive.fi...` 范围，无法满足编辑权限需求。背后诉求：**连接器权限要跟上云端 API 的实际需求**。对应 PR 已出现（#4674）。

2. [#3532](https://github.com/nanocoai/nanoclaw/issues/3532) — `add-*-tool per-agent scoping misses agents created later`（2 条评论）
   权限作用域漏洞：`/add-dial-tool` 会按 agent 授予/阻断（通过 OneCLI 网关规则），但**后创建的新组/新 agent 会默认拿到工具权限**。背后诉求：多用户场景下“默认拒绝”而非“默认允许”，属于安全模型问题。

3. [#4642](https://github.com/nanocoai/nanoclaw/issues/4642)、[#3991](https://github.com/nanocoai/nanoclaw/issues/3991)、[#4410](https://github.com/nanocoai/nanoclaw/issues/4410)、[#4409](https://github.com/nanocoai/nanoclaw/issues/4409)、[#3205](https://github.com/nanocoai/nanoclaw/issues/3205)（各 1 条评论）
   全部指向 OneCLI 集成的错误处理、分页与密钥分配。共同诉求：**OneCLI 层的故障模式过于隐晦或过于“宽容失败”**，导致问题被误判为别的原因或被静默放过。

社区反应数据方面，今日所有列出的 Issue / PR 均为 👍 0，未见明显投票集中；热点由评论数与更新频率驱动，而非点赞。

---

## 5. Bug 与稳定性

按严重程度排列：

**高**

- [#4681](https://github.com/nanocoai/nanoclaw/issues/4681)（OPEN，今日新开） — Teams 审批卡片所有者点击被拒，报错 "Only an approver can answer this"。原因：点击方 ID 与存储的审批方 ID 相差 `teams:` 前缀导致比对失败。**影响审批主流程，虽然点击者就是审批者本人。** 无 fix PR。
- [#4642](https://github.com/nanocoai/nanoclaw/issues/4642)（OPEN，`triage/unresolved`） — OneCLI 首次启动时的任何错误都被当作“默认密码错误”，与实际错误消息无关。**错误归因错误，会严重误导排障。** 无 fix PR。
- [#4409](https://github.com/nanocoai/nanoclaw/issues/4409)（OPEN） — `add-onecli` 复用已有网关时从未写入 `ONECLI_API_KEY`，导致审批客户端发出空 bearer token。**认证失败，影响审批链路；在 v2026.11.0-beta.3 与 main 上仍存在。** 无 fix PR。

**中**

- [#3532](https://github.com/nanocoai/nanoclaw/issues/3532)（OPEN） — 工具作用域对新创建 agent 失效，新组默认获得工具权限。属权限（安全）缺陷。无 fix PR。
- [#3991](https://github.com/nanocoai/nanoclaw/issues/3991)（OPEN，`triage/unresolved`） — `onecli agents/rules/secrets list` 不带 `--max` 时最多只返回 20 条。**大规模部署下会静默漏项。** 环境：NanoClaw 2.4.0、OneCLI CLI 2.2.5、网关 1.42.0。无 fix PR。
- [#4410](https://github.com/nanocoai/nanoclaw/issues/4410)（OPEN） — `add-onecli` 安装流程中，一次失败的 `onecli` 读取被当作“没有网关”，进而错误地进入安装器分支。v2026.10.0、v2026.11.0-beta.3 与 main 均存在。无 fix PR。

**已关闭（今日关闭）**

- [#4625](https://github.com/nanocoai/nanoclaw/issues/4625)（CLOSED） — 一次安全防护拒绝会让 Claude 会话一直卡住，直到有人发 `/clear`。场景：WhatsApp 群组中用户询问解锁旧智能音箱，触发安全防护。**已由 PR [#4660](https://github.com/nanocoai/nanoclaw/pull/4660) 修复。**
- [#4478](https://github.com/nanocoai/nanoclaw/issues/4478)（CLOSED，`triage/unresolved`） — `/update-nanoclaw` 在已停服务、杀掉 agent 之后才检查快照磁盘空间。环境：v2026.11.0-rc.2 / Linux。**已由 PR [#4484](https://github.com/nanocoai/nanoclaw/pull/4484) 修复**（改为先检查空间 + 单次 cutover 互斥）。

**依赖/集成时效性提醒（非崩溃类）**

- [#4679](https://github.com/nanocoai/nanoclaw/issues/4679)（OPEN，机器人自动开单，今日） — signal-cli 0.14.11 已发布，`setup/install-signal-cli.sh` 中 Linux pin 仍是 0.14.9；上游提示发布超过三个月的版本可能停止工作。**建议优先处理**，属潜在定时失效风险。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 关键点 | 落地可能性判断 |
|---|---|---|---|
| 支持 OneCLI 2.x / 最新网关 | [#4068](https://github.com/nanocoai/nanoclaw/issues/4068) | 现 pin 为 1.42.0，限制 Google Docs 编辑 scope | **高** —— 已有 PR [#4674](https://github.com/nanocoai/nanoclaw/pull/4674)（1.45 → 网关 3.3.1，含升级路径） |
| 组级持久化 OneCLI 密钥分配 | [#3205](https://github.com/nanocoai/nanoclaw/issues/3205) | 项目内部存在**两个互相矛盾**的 spawn 时密钥分配方向，尚未定论 | **低-中** —— 属设计分叉，需维护者先决策，无对应 PR |
| per-agent 工具作用域覆盖后建 agent | [#3532](https://github.com/nanocoai/nanoclaw/issues/3532) | 新组默认继承工具权限 | 中 —— 若 #4674 升级 OneCLI 网关，规则模型变化可能顺带使此问题更易处理 |
| OneCLI 列表分页/`--max` 行为修正 | [#3991](https://github.com/nanocoai/nanoclaw/issues/3991) | 默认仅 20 条 | 中-高 —— 依赖 OneCLI CLI/网关侧改动，随升级一起解决可能性大 |
| 审批方 ID 前缀归一化 | [#4681](https://github.com/nanocoai/nanoclaw/issues/4681) | `teams:` 前缀比对 | 高（改动小、影响明确） |

**判断**：下一版本最可能的主题是“OneCLI 网关升级 + 其配套错误处理清理”。若 #4674 合并，建议同步评估 #4642、#4409、#4410、#3991、#4068 是否已随之缓解或需追加补丁。

---

## 7. 用户反馈摘要

从 Issue 描述与评论可提炼的真实痛点：

- **配置与安装层的失败语义不可靠**（#4410、#4409、#4642）：用户反映失败会被“翻译”成错误原因（如统一判为默认密码错误、把读取失败当作没有网关、复用网关时不写 API key）。这是排障成本最高的一类反馈——**错误消息与实际原因不一致**。
- **权限模型默认开放**（#3532）：多用户部署中，用户明确指出新组会“default”获得工具权限，与预期不符。反映用户对**默认拒绝**的强预期。
- **规模上限被静默截断**（#3991）：CLI 列表默认 20 条且不提示，用户是在“as far as I can tell”的前提下自行摸索发现的，说明缺少可见的分页信号。
- **更新流程的操作风险**（#4478，已修）：用户反馈更新流程会先停服务、杀掉 agent 再检查磁盘空间，属高风险顺序；修复后该痛点消解。
- **安全防护与可用性的冲突**（#4625，已修）：在 WhatsApp 群组日常对话（询问解锁旧智能音箱）中触发安全防护后，整段会话不可用，必须手动 `/clear`。这是**普通使用场景被安全机制连带损伤**的典型案例。
- **渠道能力对齐需求**（#4068）：用户希望连接器权限能覆盖 Google Docs 编辑等真实工作流需求，当前被旧网关版本卡住。
- **平台能力差异**（#4681）：Teams 审批链路的 ID 前缀处理与其他渠道不一致，导致审批者本人被拒。属跨渠道一致性问题。

满意度侧信号：两条 bugfix 在数周内由报告转为 PR 并关闭（#4625 自 12-03 报告至 12-14 关闭；#4478 自 11-19 至 12-14），修复响应速度可视为积极。

---

## 8. 待处理积压（提醒维护者关注）

| 项目 | 创建日期 | 更新时间 | 说明 |
|---|---|---|---|
| [#3205](https://github.com/nanocoai/nanoclaw/issues/3205) | 2026-08-08 | 2026-12-13 | **最长积压（4 个月+）**。Issue 自述“存在两个相互矛盾的方向”且无裁定结论。OneCLI 是多用户凭证网关，密钥分配方向悬而未决会阻塞相关设计收敛，建议优先给出决策或标注 superseded。 |
| [#3532](https://github.com/nanocoai/nanoclaw/issues/3532) | 2026-08-25 | 2026-12-13 | 近 4 个月的权限作用域缺陷，涉及安全默认值，无 PR。 |
| [#3991](https://github.com/nanocoai/nanoclaw/issues/3991) | 2026-10-02 | 2026-12-13 | 静默截断 20 条列表，`triage/unresolved`，2 个月+ 无 PR。 |
| [#4679](https://github.com/nanocoai/nanoclaw/issues/4679) | 2026-12-14 | 2026-12-14 | **非积压但是时效风险**：signal-cli Linux pin 落后，上游提示旧版本可能停止工作，建议本周处理。 |
| [#4676](https://github.com/nanocoai/nanoclaw/pull/4676) | 2026-12-14 | 2026-12-14 | Node 镜像 22.23.5-slim → 22.24.0-slim，与已关闭的 [#4593](https://github.com/nanocoai/nanoclaw/pull/4593) 同类；注意 PR 间可能存在重复/冲突，建议合并时统一处理。 |
| [#4643](https://github.com/nanocoai/nanoclaw/pull/4643) | 2026-12-07 | 2026-12-14 | agent-runner-dev 依赖升级 PR 已挂 7 天未决，与 [#4678](https://github.com/nanocoai/nanoclaw/pull/4678) 同属 dev 依赖组，可考虑批量处理。 |
| [#4674](https://github.com/nanocoai/nanoclaw/pull/4674) | 2026-12-13 | 2026-12-14 | 规模较大的网关升级（1.45 → 3.3.1），需重点评审其升级路径与回滚方案；建议评审时对照 #4068/#4642/#3991 逐项确认覆盖范围。 |

---

**健康度小结**：项目响应速度快（新 bug 当日可达 PR 阶段），依赖维护自动化良好（Dependabot + 镜像刷新机器人持续运行），工程方向明确聚焦 OneCLI 升级。主要风险集中在：① 错误处理与默认权限这两类“隐式失败”问题反复出现且多为 `triage/unresolved`；② #3205 的设计分叉长期无裁定；③ OneCLI 相关 Issue 数量占比过高（11 条中 6 条），建议一次性系统梳理而非逐条修补。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报 · 2026-12-14

## 1. 今日速览

NullClaw 今日无新版本发布，也不存在任何已合并或被关闭的 PR/Issue；所有活动均为新增或补充更新的问题上报。过去 24 小时内 5 条 Issue 全部保持开启状态，其中 4 条为安全/沙箱相关的 bug 报告，1 条为新增的依赖升级 PR（Dependabot 自动发起，尚未合并）。活跃度评估：**中等偏活跃但偏向问题上报，代码合并侧处于停滞**。项目健康度信号不佳——连续两日出现多个绕过沙箱与权限边界的报告，且多个报告者指出仓库未开启 GitHub Private Vulnerability Reporting，安全披露渠道失灵，使本应私密处理的安全问题被迫公开登记。

## 2. 版本发布

今日无新版本发布（0 个）。现有的 Issues 多次提及 `v2026.5.29` 为最新发布版本，相关问题在该版本中仍可复现。

## 3. 项目进展

今日无已合并或已关闭的 PR（合并/关闭数：0）。唯一一条 PR 为待合并状态：

- **PR #1099** [OPEN] `ci(deps): bump alpine from 3.24 to 3.25 in the docker-images group`（dependabot[bot]，2026-12-14 创建/更新）— Dependabot 常规依赖升级，涉及 Docker 镜像组内 `alpine` 从 3.24 升至 3.25。
  链接：nullclaw/nullclaw PR #1099

项目整体前进幅度：**0**，今日无功能性代码落地。

## 4. 社区热点

今日无高评论量或高反应量的讨论（所有条目评论数 ≤ 1，👍 均为 0）。相对而言最受关注的是：

- **Issue #1096**（评论 1，其余为 0）— 讨论量为今日最高，但因跨日持续更新（创建于 2026-11-29，最后更新 2026-12-13），可视为当前最受关注的长期焦点。
  链接：nullclaw/nullclaw Issue #1096

背后的诉求：报告者集中指向同一诉求——**安全披露流程不可用**。Issue #1096、#1098、#1100、#1101、#1102 均明确说明按 `SECURITY.md` 尝试通过 GitHub Private Vulnerability Reporting 提交，但该功能未在仓库开启（#1102/#1101/#1100 明确记录返回 **HTTP 403**，且未列出安全邮箱），因此被迫以公开 Issue 形式提交“defensive code-…”性质的报告。社区的实际诉求是维护者先修复披露渠道，再处理具体漏洞。

## 5. Bug 与稳定性

按严重程度排列（今日无崩溃/回归类报告，全部为安全边界失效类缺陷；**均无对应 fix PR**）：

**高严重度**

1. **Issue #1098** [OPEN] `[bug] Bootstrap files follow links out of the workspace, an unavailable sandbox backend gives no sandbox, IRC treats empty allow_from as allow-all`（Android-Login-Analysis，2026-12-13；0 评论）— 三个独立问题：`AGENTS.md` 可经由指向工作区外的符号链接被读取；沙箱后端不可用时直接降级为“无沙箱”；IRC 将空的 `allow_from` 视为允许全部。危险组合：隔离失效 + 准入放宽同时发生。已公开，与 #1096 关联。
   链接：nullclaw/nullclaw Issue #1098

2. **Issue #1096** [OPEN] `[bug] Subagent shells skip the sandbox, the medium-risk command gate checks only the first word, and workspace_only does not cover the shell or MCP tool`（Android-Login-Analysis，创建 2026-11-29，更新 2026-12-13；1 评论）— 报告称三项配置限制在 `v2026.5.29`（截至 2026-11-29 的最新版本）中均未生效。属跨日未修复的持续风险。
   链接：nullclaw/nullclaw Issue #1096

3. **Issue #1102** [OPEN] `Security/Bug: Unbound ScheduleTool / CronScheduler Policy & Missing Sandbox`（Tardfyou，2026-12-14）— `ScheduleTool` / `CronScheduler` 策略未绑定且缺少沙箱隔离。
   链接：nullclaw/nullclaw Issue #1102

**中-高严重度**

4. **Issue #1100** [OPEN] `Security/Bug: Input Redirection Basename Spoofing`（Tardfyou，2026-12-14）— 输入重定向的 basename 可被伪造，可绕过基于文件名的路径检查。
   链接：nullclaw/nullclaw Issue #1100

5. **Issue #1101** [OPEN] `Security/Bug: Asymmetric Tool-Name Trim Bypass`（Tardfyou，2026-12-14）— 工具名 trim 处理不对称，可绕过基于工具名的策略匹配。
   链接：nullclaw/nullclaw Issue #1101

共性模式：四份 12 月报告中 #1100/#1101/#1102 由同一作者 Tardfyou 于同一天提交，指向**校验逻辑可被输入构造绕过**（首词检查、trim 不对称、basename 伪造）与**沙箱策略未覆盖特定工具/子代理**两类根因。修复优先级建议：沙箱/工作区边界（#1096、#1098、#1102）> 工具名与路径校验（#1101、#1100）。

## 6. 功能请求与路线图信号

今日**无明确的功能请求类 Issue**，全部条目的性质为安全缺陷修复请求。路线图信号来自隐含诉求：

- 恢复/启用 GitHub Private Vulnerability Reporting 或补充安全邮箱（#1096、#1098、#1100、#1101、#1102 共同前置条件）；
- 沙箱后端不可用时应 fail-closed 而非降级放行（#1098）；
- `workspace_only` / 策略配置需覆盖 shell、MCP 工具、子代理与调度器（#1096、#1102）。

结合当前仓库状态判断：唯一在途 PR 为 Docker 镜像的 `alpine` 版本升级，与上述安全议题无关，因此上述安全修复**尚无任何 PR 迹象**，纳入下一版本的可能性取决于维护者是否优先响应；若响应，最可能以补丁版本形式随 `v2026.5.29` 之后的下一个发布包含沙箱与校验相关修复。

## 7. 用户反馈摘要

从有限的 Issue 描述与唯一一条评论中可提炼：

- **痛点（高一致度）**：安全披露流程失效。报告者不得不反复说明“未启用 Private Vulnerability Reporting、无安全邮箱、被迫公开提交”，并标注为 defensive code 披露，说明贡献者在流程上被阻塞，进而造成漏洞细节公开化风险。
- **质疑点**：Issue #1096 指出三项“已配置的限制”不生效，反映用户对配置项有效性的信任受损——配置项存在却不实际生效，比缺失配置更难排查。
- **使用场景**：涉及远程/多渠道接入（IRC 通道）、子代理（subagent shell）、MCP 工具、定时任务（CronScheduler）等自动化执行路径，用户正在将这些入口用于实际工作流，因而对隔离与准入控制有强需求。
- **满意度信号**：其中一名报告者（#1096 创建者）已在该问题上持续跟进两周以上（11-29 创建，12-13 仍有更新），表明对项目仍保持投入；但同时也表明反馈长期未获修复。整体反馈情绪偏负面，集中于稳定性与安全性而非功能体验。

## 8. 待处理积压

需维护者优先关注：

1. **Issue #1096**（创建于 2026-11-29，更新 2026-12-13，已跨越约 2 周，1 评论，无 fix PR）— 积压最久且严重度最高的安全报告，含三项限制失效。若继续沉默，建议至少公开确认并给出处理计划。
   链接：nullclaw/nullclaw Issue #1096
2. **PR #1099**（2026-12-14 创建，待合并）— Dependabot 依赖升级，风险低但需合并与否的明确处理，避免 docker-images 组升级堆积。
   链接：nullclaw/nullclaw PR #1099
3. **仓库配置缺口（流程层面）** — 多个 Issue 一致表明 GitHub PVR 未启用且无安全邮箱（#1100/#1101/#1102 均记录 HTTP 403），建议作为最高优先级的管理动作先行处理，否则后续安全报告将继续公开化。
   链接：nullclaw/nullclaw Issue #1102

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报 · 2026-12-14

## 1. 今日速览

今日 IronClaw 处于“低代码活动、高安全信号”状态：24 小时内无 PR 更新、无新版本发布，仅新增 3 条 OPEN Issue，全部由同一作者 Tardfyou 提交，且全部为带有 CWE 编号的安全类缺陷报告。三条 Issue 均基于同一提交 `b0b999d`，指向内核/运行时与审批链路中的权限与转义处理问题，评论与点赞数均为 0，尚无维护者回应或 fix PR。整体活跃度为**中低（仅 Issue 层活跃，开发与发布层静默）**，但问题集中在审批门禁与工具执行边界，对项目安全性判断具有较高权重，建议优先响应。

## 2. 版本发布

今日无新版本发布（0 个 Release）。

## 3. 项目进展

今日无合并或关闭的 PR（PR 更新 0 条，待合并 0 条，已合并/关闭 0 条），项目代码主线未见推进记录。

## 4. 社区热点

今日三 条 Issue 评论数均为 0、点赞均为 0，无实质性讨论热度。按提交者与主题聚集度看，值得关注的是同源安全报告的集中提交：

| Issue | 主题 | 链接 |
|---|---|---|
| #8181 | `shell_core.rs` 单引号内反斜杠转义处理不一致 | [nearai/ironclaw Issue #8181](https://github.com/nearai/ironclaw/issues/8181) |
| #8180 | 默认启用的 `global_auto_approve` 覆盖 `ApprovalPolicy` 与 `OrgPolicyConstraints` | [nearai/ironclaw Issue #8180](https://github.com/nearai/ironclaw/issues/8180) |
| #8179 | `builtin.trace_commons.onboard` 绕过审批门禁，依赖模型控制的 `confirmed=true` | [nearai/ironclaw Issue #8179](https://github.com/nearai/ironclaw/issues/8179) |

诉求分析：三条报告的共同指向是“审批/策略约束在默认配置或特例路径下被绕过”，属于同一安全模型的一致性问题，更像是系统性安全审计成果（依据同提交、同 CWE 风格、同日集中提交）。

## 5. Bug 与稳定性

按严重程度排序（均为 **OPEN，无 fix PR，无评论**）：

1. **高 — #8180：默认启用的 `global_auto_approve` 覆盖审批策略与组织策略约束**
   - CWE-636（不安全默认失败）、CWE-863（授权不正确）
   - 涉及路径：`crates/kernel/ironclaw_approvals/src/auto_approve.rs:43,96-102`、`profile_gate.rs:391-399`
   - 影响：用户级 `global_auto_approve` 为默认开启（def...），可能使更高层级策略约束失效。
   - 链接：https://github.com/nearai/ironclaw/issues/8180

2. **中高 — #8179：`builtin.trace_commons.onboard` 豁免审批门禁，依赖模型控制的 `confirmed=true`**
   - CWE-862（缺少授权）
   - 涉及路径：`crates/app/ironclaw_composition/src/builtin_capability_policy.toml:50-60`、`trace_commons.rs:81-109,516-563`
   - 影响：审批确认语义由模型输出决定，削弱人工/策略侧把关。
   - 链接：https://github.com/nearai/ironclaw/issues/8179

3. **中 — #8181：`shell_core.rs` 单引号内反斜杠转义不匹配**
   - CWE-636、CWE-863
   - 涉及路径：`crates/kernel/ironclaw_host_runtime/src/first_party_tools/shell_core.rs:306-314,418,448`
   - 影响：`ShellQuot...` 上下文中将 `\` 作为转义字符处理，与 shell 语义不一致，可能导致命令解析偏差。
   - 链接：https://github.com/nearai/ironclaw/issues/8181

## 6. 功能请求与路线图信号

今日无新功能请求类 Issue，也无相关 PR。从 3 条安全报告可以推断的路线图信号是：**审批与策略执行层（`ironclaw_approvals`、`builtin_capability_policy`）以及首方工具 Shell 解析层**可能成为下一阶段的加固重点；但因无 PR 佐证，暂无法判断是否会被纳入下一版本。

## 7. 用户反馈摘要

今日 Issues 无评论，缺乏用户侧直接反馈。可提炼的信息仅限于报告者视角：报告者关注“默认配置安全性”“策略层级优先级”“模型输出与人工审批边界的混淆”这三类痛点，说明安全敏感用户对审批默认行为与例外路径的可预期性有明确要求。

## 8. 待处理积压

- 今日三条 Issue（#8179、#8180、#8181）均创建于 2026-12-14、当日更新，**尚未形成积压**，但均无人回应、无 fix PR，建议维护者在 24–48 小时内给出分级与修复计划，尤其是 #8180 的默认配置项问题。
- 数据中未提供更早期未关闭 Issue / PR 的清单，无法在本报告中列出长期滞留项；建议后续跑批纳入 OPEN 且超过 30 天无更新的 Issue/PR 列表。

**健康度提示**：本日无合并活动、无发布、无维护者回应，安全类 Issue 全部处于未确认状态，是当前项目健康度的主要风险点。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-14）

## 1. 今日速览

今日项目合并节奏明显放大：过去 24 小时 PR 更新 25 条，其中 22 条已合并/关闭、3 条待合并，新开/活跃 Issue 仅 2 条且无关闭、无新版本发布。合并内容集中在三大方向：Android/iOS 移动端登录与附件能力、DeepSeek Harness 内置引擎升级与凭据锁修复、远程同步（remote sync）的断线恢复与历史补齐。同时当日 PR 已回应昨日移动端 Issue 的部分痛点（新增六个手机区号），但企业级管理端开源、中国大陆以外登录受限等问题仍开放未决。整体活跃度评估：**高（维护者响应快、合并密度大），主要风险在移动端初期登录与远端连接的可用性细节**。

## 2. 版本发布

今日无新版本发布，Releases 为空。需注意两处版本相关动向（尚无正式发布产物）：

- Android `versionCode` 由 8 递增至 9，用户可见 `versionName` 保持 `1.0.2`，本次仅改动 `apps/android/app/build.gradle` 一行，未触及登录逻辑、依赖、签名或 Electron 代码，开源文件审计与提交前检查均通过。 [PR #3414](https://github.com/netease-youdao/LobsterAI/pull/3414)
- 内置 DeepSeek Harness 由 `0.2.2-rc.5` 升级至 `0.3.0-rc.2`，同步将 Electron 升至 `43.9.2`，开发环境要求 Node.js `>=24.22.3 <25`；该 PR 已基于 #3387 适配插件工作台，并合并 `release/2026.12.14` 分支中的 #3412 凭据锁恢复与只读复用补丁，共迁移 23 个版本补丁。该 PR 当前状态为 CLOSED。 [PR #3391](https://github.com/netease-youdao/LobsterAI/pull/3391)

迁移提示：上述升级涉及 Electron 与 Node.js 最低版本要求变化，后续如发布正式版，开发/构建环境需先满足 `Node.js >=24.22.3 <25`；数据源未提供正式版本说明或破坏性变更清单。

## 3. 项目进展

今日已合并/关闭的重要 PR 可分为四类：

**移动端登录与合规（直接对应社区反馈）**
- 支持 `+86、+886、+852、+853、+60、+65` 六个手机号区号用于短信登录，默认 `+86`；切换时保留输入并重新校验，列表避开键盘、前缀宽度固定；发送/重发/验证使用同一号码并按号码独立倒计时，页面重建恢复区号与倒计时，登录成功或退出清空验证码；iOS 补齐区号中英文文案，两端个人页与抽屉对国际号码做脱敏处理；无 Electron、IPC、存储结构或桌面运行时变更。 [PR #3411](https://github.com/netease-youdao/LobsterAI/pull/3411)
- 选择区号时收起键盘、浮层按安全区域定位以避免键盘动画导致列表翻转，重选当前区号可继续输入，取消时键盘保持收起；已在 Android 12 真机与 Android 15 模拟器通过 9 项登录回归（覆盖六个区号、取消、重选、号码保留、输入框位置和协议流程）。 [PR #3413](https://github.com/netease-youdao/LobsterAI/pull/3413)
- Android 登录页《个人信息处理规则》与《服务协议》默认不再自动勾选，符合外部审核指南要求（原文引用华为审核指南第 7.5 条）；拒绝后停留在登录页。 [PR #3409](https://github.com/netease-youdao/LobsterAI/pull/3409)

**移动端内容能力**
- 附件预览扩展：Android 通过 JZOfficeKit 0.20.0 本地预览 DOCX/XLSX/PPTX/CSV（支持切换工作表、查看 CSV 原文），旧版 DOC/XLS/PPT 继续走外部应用；Android 音频改用系统 MediaPlayer 与独立控件（拖动、±10 秒跳转、末尾重播、失焦或离页暂停）；两端对大于 2 MiB 的文本/代码/Markdown 做处理。 [PR #3410](https://github.com/netease-youdao/LobsterAI/pull/3410)

**桌面端 Agent 与远程协同**
- 原生演示文稿能力：从简述、源文件或模板创建可编辑幻灯片，保留页数、受众、布局与素材角色；支持个人模板预览与版本、将某个修订固定到项目。 [PR #3408](https://github.com/netease-youdao/LobsterAI/pull/3408)
- iOS 远程同步补齐授权历史：桌面端按授权范围分页扫描消息、工具与删除记录，保存扫描位置、隔离单条失败、优先处理近期消息，补传复用发布回执与版本检查；iOS 显示设备与会话进度、优先同步当前会话、对分页重叠去重，仅在版本与已加载内容一致且无更早页时显示"已到开头"。 [PR #3392](https://github.com/netease-youdao/LobsterAI/pull/3392)

**稳定性与体验修复**
- 浏览器宿主 `WebContents` 生命周期加固：引入 `liveWebContents()` 与 `pruneDestroyedPages()`，避免已清除/销毁引用在弹窗关闭、空闲休眠、标签读取时抛错，并恢复被分离的 DSH 轮次。 [PR #3406](https://github.com/netease-youdao/LobsterAI/pull/3406)
- 凭据锁恢复：`dsh-profile/` 中残留的 0 字节 `.credentials.yaml.lock` 会在取锁超时后反复阻塞内置 DSH 启动，即便磁盘上已有有效浏览器会话凭据记录；该 PR 修补此行为。 [PR #3412](https://github.com/netease-youdao/LobsterAI/pull/3412)
- 快捷键修复：`Ctrl+Shift++` 之类含加号的绑定在按 `+` 分割时丢失最后一个键，导致事件匹配与冲突检测失效、标签缺键；另一 PR 补充说明 Electron 会在录制器之前截获窗口缩放组合键。 [PR #3394](https://github.com/netease-youdao/LobsterAI/pull/3394) / [PR #3407](https://github.com/netease-youdao/LobsterAI/pull/3407)

**推进幅度**：单日内封闭了"国际区号缺失"这一移动端阻断性问题的 Android 侧实现，并补上审核合规与同步可靠性；桌面端则新增 PPT 原生创作这一独立能力线。项目在"开箱可用性"和"远程协同可信度"两条轴上各向前迈出一步。

## 4. 社区热点

今日无评论数突出的条目（数据源中 Issue 均为 1 条评论，PR 评论数为 `undefined`，👍 均为 0），热度仅能依议题相关性与覆盖面判断：

- [Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)（OPEN，作者 FreshWar）：iOS/Android 官方 App 首次启动登录页区号固定 `+86`，不可点击、无国家/地区选择器、无"其他方式登录"入口，非中国大陆号码（如 `+7`、`+65`）用户被卡在第一个界面。由于"连接手机"要求手机与电脑登录同一账号（应用内文案："手机与电脑登录同一账号，即可连接"），境外用户无法使用远程控制（远程会话、实时工具执行、远程审批、产物下载），而桌面端工作正常且项目为开源。背后诉求：**登录入口的国际可用性与账号绑定路径的多样性**。
- [Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395)（OPEN，作者 SummitHwangcn）：询问企业级管理端是否开源。背后诉求：**企业部署/管理侧的自建与合规可用性，希望确认开源边界**。
- [PR #3415](https://github.com/netease-youdao/LobsterAI/pull/3415)（OPEN，作者 fisherdaddy）：针对"含歧义的 WebSocket 关闭 + 设备查询失败会使桌面云同步无限期暂停"的修复，客户端现会在申请新 ticket 前重新检查当前设备，并遵守服务端重试提示与退避分散。这是当日唯一待合并的主要功能/稳定性 PR，与 #3392 同属远程同步可靠性主线，建议优先评审。

## 5. Bug 与稳定性

按影响面排序（均基于今日数据源）：

1. **严重 — 非中国大陆号码无法完成首次登录，远程控制整体不可用**（[Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)，OPEN）。无直接关联的 OPEN fix PR；但今日合并的 [#3411](https://github.com/netease-youdao/LobsterAI/pull/3411)（六区号）与 [#3413](https://github.com/netease-youdao/LobsterAI/pull/3413)（区号选择交互）覆盖了其中一部分，需确认是否仍缺"其他方式登录"入口及非列表国家号码的支持，并确认发版后能否关闭该 Issue。
2. **高 — 远程同步可能长期停滞**：[PR #3415](https://github.com/netease-youdao/LobsterAI/pull/3415)（OPEN）修复模糊 WebSocket 关闭叠加设备查询失败导致桌面云同步无限期暂停的问题，加入设备复查、服务端重试提示与退避。fix PR 已有但未合并。
3. **高 — 内置 DSH 因残留空锁文件无法启动**：0 字节 `.credentials.yaml.lock` 使取锁超时重复阻塞启动，即使已有有效凭据。修复在 [PR #3412](https://github.com/netease-youdao/LobsterAI/pull/3412)（CLOSED），并已并入 [PR #3391](https://github.com/netease-youdao/LobsterAI/pull/3391) 的升级批次。
4. **中 — 浏览器宿主 `WebContents` 已销毁引用抛错、DSH 轮次被分离**：修复在 [PR #3406](https://github.com/netease-youdao/LobsterAI/pull/3406)（CLOSED）。
5. **中 — 含加号快捷键丢失末键，事件匹配与冲突检测失效**：修复在 [PR #3394](https://github.com/netease-youdao/LobsterAI/pull/3394)（CLOSED），并在 [PR #3407](https://github.com/netease-youdao/LobsterAI/pull/3407)（CLOSED）中补充说明窗口缩放组合键冲突提示。
6. **中 — Android 登录页协议默认勾选触发外部审核不合规**：修复在 [PR #3409](https://github.com/netease-youdao/LobsterAI/pull/3409)（CLOSED）。

今日无崩溃类报告与回滚记录。

## 6. 功能请求与路线图信号

- **企业级管理端是否开源**（[Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395)）：纯咨询型需求，数据源中暂无对应 PR 或官方答复内容，短期内更可能需要"文档/边界说明"而非代码改动。
- **国际号码登录与替代登录方式**（[Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)）：已被 [#3411](https://github.com/netease-youdao/LobsterAI/pull/3411)、[#3413](https://github.com/netease-youdao/LobsterAI/pull/3413) 部分吸收，方向明确为"区号选择器 + 国际号码脱敏 + 短信登录一致性"。**高概率纳入下一版本**。
- **原生演示文稿创作与模板版本管理**（[PR #3408](https://github.com/netease-youdao/LobsterAI/pull/3408)）：已合并，属路线图级新能力（从简述/源文件/模板生成可编辑幻灯片、修订固定）。可作为下一版本的对外功能亮点候选。
- **文档/表格/演示本地预览与音频播放体验**（[PR #3410](https://github.com/netease-youdao/LobsterAI/pull/3410)）：能力扩展已合并，继续沿"移动端可用办公文件"方向推进。
- **远程同步历史回填与进度可视化**（[PR #3392](https://github.com/netease-youdao/LobsterAI/pull/3392) 已合并 + [PR #3415](https://github.com/netease-youdao/LobsterAI/pull/3415) 待合并）：构成"跨设备会话可追溯"路线，说明远程控制/远程审批类场景是当前投入重点。

## 7. 用户反馈摘要

数据源中 Issue 仅各有 1 条评论且未提供评论正文，以下提炼仅基于 Issue 描述：

- **痛点（境外用户）**：首次启动即被区号锁死，无国家/地区选择器、无"其他方式登录"，形成"登录失败 → 无法绑定手机 → 远程控制不可用"的连锁阻断；用户明确指出桌面端本身正常且项目开源，因此对移动端受限更感意外。 [Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
- **使用场景**：远程会话、实时工具执行、远程审批、产物下载——依赖"手机与电脑登录同一账号"的账号体系（引用了应用内文案），故登录方式单一直接放大为功能不可用。
- **关注点（企业/自建）**：对企业级管理端是否开源提出询问，反映部分用户正在评估在团队或企业环境中部署该项目的可行性。 [Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395)
- **正面信号**：用户以"桌面端工作正常""项目是开源的"作为前提来反馈问题，属于建设性报告；当日维护者已合并平台适配、同步回填、附件预览等多项改进，响应节奏对外可见。

## 8. 待处理积压

- [Issue #3389](https://github.com/netease-youdao/LobsterAI/issues/3389)（OPEN，创建 2026-12-13）：**已过 1 日仍开放**，虽已有 [#3411](https://github.com/netease-youdao/LobsterAI/pull/3411)/[#3413](https://github.com/netease-youdao/LobsterAI/pull/3413) 部分覆盖，建议维护者回复明确剩余范围（是否支持列表外国家号码、是否计划提供其他登录方式）与关闭条件；优先级高，涉及境外用户完全无法使用远程控制。
- [Issue #3395](https://github.com/netease-youdao/LobsterAI/issues/3395)（OPEN，创建 2026-12-14）：企业级管理端开源咨询，建议给出明确官方答复或在 README/文档中补充说明，避免重复提问。
- [PR #3415](https://github.com/netease-youdao/LobsterAI/pull/3415)（OPEN，创建 2026-12-14）：当日唯一待合并的同步可靠性修复，涉及远程控制阻塞场景，建议尽快评审合并以与 #3392 形成完整闭环。
- 数据源中另有 2 条待合并 PR 未在展示的 15 条中列出，数据源未提供其标题与内容，无法评估；已列出的 [#3405](https://github.com/netease-youdao/LobsterAI/pull/3405) 与 [#3404](https://github.com/netease-youdao/LobsterAI/pull/3404) 为无摘要、同日创建且已关闭的同名分支 PR（`Liuzhq/2026.12.10`），建议维护者清理或补充说明，以免噪声干扰外部观察者判断项目进展。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 · 2026-12-14

> 数据来源：github.com/moltis-org/moltis（过去 24 小时 GitHub 数据）

---

## 1. 今日速览

- 今日无 Issue 活动（新开/活跃 0、关闭 0），也没有新版本发布，工作重心完全集中在 **Desktop 桌面端与分发流水线**。
- 过去 24 小时共有 **6 条 PR 更新**：5 条已合并/关闭、1 条仍在待合并状态，全部由同一作者 `penso` 提交，属于典型的单点高吞吐冲刺。
- 关闭的 PR 覆盖了 Native Settings UI 重构（#1394）、桌面端新聊天按钮（#1392）、iPhone 经 Sheprd Relay 配对（#1391）、原生 onboarding 与富文本回复（#1389）以及 CI 签名 beta 发布（#1390）—— 一次围绕"桌面端 AI 助手首次使用体验 + 发布能力"的集中落地。
- 唯一仍处于 OPEN 的是 #1393（聊天回复的 Retry / Fork / Voice / 反馈动作），构成下一批桌面端体验增量。
- **活跃度评估：中等偏高**。提交量健康、推进方向清晰，但社区讨论面（Issue 与评论区）完全静默，外部反馈通道尚未被激活。

---

## 2. 版本发布

今日 **无新版本发布（Releases: 0）**，故无更新内容、破坏性变更或迁移注意事项需说明。

补充信号：刚合并的 PR #1390 将"main 通过 CI 后自动发布签名 beta"变成常态机制，后续 prerelease 的产出频率预计会提升 —— 目前只是通道就绪，尚无已发布产物。

---

## 3. 项目进展（已合并/关闭 PR）

**总体推进度：桌面端（Moonframe/Luau 原生应用 + macOS Swift 应用）从"可用"迈向"可分发、可自助上手"的关键一步。** 1 天内 5 条关闭，其中 3 条直接改动用户可见界面，1 条改动接入/配对能力，1 条改动交付流水线。

| # | 状态 | 内容 | 链接 |
|---|---|---|---|
| #1394 | CLOSED | 重构原生 Settings 窗口及全部 16 个管理页面，采用 Sheprd 风格、平台自适应 UI/UX；`settings-window` 切换为原生窗口 chrome（titlebar） | [PR #1394](https://github.com/moltis-org/moltis/pull/1394) |
| #1391 | CLOSED | 在 web onboarding 与 Remote Access（web UI + 新 macOS app）中加入实验性 Sheprd Relay；本地管理员可用二维码 + 匹配码配对一台 iPhone；Tailscale Serve 可独立保持启用 | [PR #1391](https://github.com/moltis-org/moltis/pull/1391) |
| #1389 | CLOSED | All-in-One 应用内打包 gateway，为新用户提供图文式原生 setup；检测到经典 Moltis 时可选择独立本地助手、沿用现有安装或连接远程服务器 | [PR #1389](https://github.com/moltis-org/moltis/pull/1389) |
| #1392 | CLOSED | 桌面侧栏 Recents 旁新增 `+` 按钮，复用现有 New chat 动作；标题仍控制列表展开 | [PR #1392](https://github.com/moltis-org/moltis/pull/1392) |
| #1390 | CLOSED | main 推送且 CI 通过后，为被测提交打出 GitHub prerelease：复用 tagged release 作业产出 universal Moltis Desktop DMG/ZIP、Swift macOS app ZIP、Linux AppImage 与多平台 CLI 二进制 | [PR #1390](https://github.com/moltis-org/moltis/pull/1390) |

**健康度提示**：合并速度快，但 5 条关闭项均无任何 👍 或评论记录，缺乏外部评审痕迹；且 #1391 明确带"实验性"标签，iPhone 配对路径的稳定性有待后续观察。

---

## 4. 社区热点

今日 **无实质性社区热点**：0 条 Issue，6 条 PR 的评论与反应数均为 0（评论数在数据中为 `undefined`，👍 均为 0）。

- 讨论热度最高的对象按提交时间排序，实质上是 #1394（Settings UI 大改，触及 16 个页面，影响面最大）与 #1391（引入新配对方式，最可能引发设备兼容类反馈）：
  - [PR #1394](https://github.com/moltis-org/moltis/pull/1394)
  - [PR #1391](https://github.com/moltis-org/moltis/pull/1391)

**诉求分析**：当前没有可见的用户发声渠道数据。PR 摘要反复出现的方向（All-in-One 打包、图文 onboarding、二维码配对、独立本地助手选项）表明维护者正自主推测用户门槛在"安装与首次配置"，但这一假设尚未获得社区数据验证。建议在 beta 发布通道打开后，主动引导早期用户在 Issue 区反馈。

---

## 5. Bug 与稳定性

今日 **无 Bug / 崩溃 / 回归问题报告**（Issues 新开 0 条），因此无 fix PR 需要跟踪。

需留意的潜在稳定性风险（来自已合并 PR 的自我标注，非今日报告的问题）：

- #1391 标注为 **experimental** 的 Sheprd Relay 配对流程，涉及 QR 码与匹配码校验，建议作为首批回归测试重点：[PR #1391](https://github.com/moltis-org/moltis/pull/1391)
- #1389 引入"All-in-One 应用 + 经典 Moltis 共存"的多种安装态分支，属于典型的多环境状态组合风险点：[PR #1389](https://github.com/moltis-org/moltis/pull/1389)
- #1390 使 prerelease 与 main 分支 CI 强绑定，若签名/打包作业回归，将直接影响交付链路：[PR #1390](https://github.com/moltis-org/moltis/pull/1390)

---

## 6. 功能请求与路线图信号

今日无用户提出的功能请求（0 条 Issue）。以下路线图信号全部来自 PR 内容本身，可作为下一版本预测依据：

- **聊天回复交互扩展（最高概率进入下一版本）**：#1393 处于 OPEN，为已完成回复新增 Retry、Voice、Fork 与反馈按钮（与 Copy 并列），并保持既有的 Moonframe agent chat、按回答隔离菜单与评分状态、保留 run ID 与存储索引。[PR #1393](https://github.com/moltis-org/moltis/pull/1393)
- **移动端协作**：iPhone 经 Sheprd Relay 的配对已落地（实验性），后续可能扩展设备范围或与 Tailscale Serve 的组合策略。[PR #1391](https://github.com/moltis-org/moltis/pull/1391)
- **桌面端原生化**：Settings 全量重构 + 原生窗口 chrome + 原生 onboarding + 富文本回复 + 共享聊天组织，趋势指向"去 WebView 化"的原生桌面体验。[PR #1394](https://github.com/moltis-org/moltis/pull/1394) / [PR #1389](https://github.com/moltis-org/moltis/pull/1389)
- **规范化的 beta 交付**：签名 prerelease 流水线就绪，意味着下一版本很可能以 beta 形式先发出。[PR #1390](https://github.com/moltis-org/moltis/pull/1390)

---

## 7. 用户反馈摘要

今日 **无可提炼的用户反馈**：Issue 为 0 条，PR 评论数为 `undefined`，所有 PR 的 👍 均为 0。

可用的间接信号仅为 PR 说明中的设计意图（前提而非反馈）：

- 为"已有经典 Moltis 安装"的用户提供三选一（独立本地助手 / 沿用现有安装 / 连接远程服务器），暗示维护者认为**多环境混用与迁移**是实际痛点；
- 为 Recents 增加 `+` 按钮并保持标题控制展开，暗示**新建会话入口**存在可发现性问题；
- 新增 Retry / Fork / Voice / 反馈按钮，暗示**单轮对话的可控性与复用**被视作核心体验缺口。

上述均为维护者视角推断，**尚未有真实用户满意/不满意数据支撑**。

---

## 8. 待处理积压

**唯一需要维护者明确行动项**：

- [PR #1393](https://github.com/moltis-org/moltis/pull/1393) — `feat(desktop): add retry, fork, voice and feedback actions to chat replies`（OPEN，作者 penso，创建与更新均为 2026-12-14）。同日其余 5 条已全部关闭，该条是唯一未处理项，且改动涉及 chat 菜单状态隔离、run ID 与存储索引保留等易回归逻辑，建议尽快完成评审或明确阻塞原因。

**长期未响应积压**：无。当前数据中不存在可识别的长期滞留 Issue 或 PR（今日 Issues 为 0，PR 全部创建于 12-13 至 12-14，最长等待不超过 1 天）。

---

### 项目健康度小结

- ✅ **交付动能强**：1 天内 5 条功能/流程 PR 关闭，覆盖 UI、接入、分发三条线。
- ✅ **积压极低**：无长期挂起项，唯一 OPEN PR 为新提交。
- ⚠️ **单点依赖明显**：今日 6/6 条 PR 均出自 `penso`，缺少多作者交叉评审。
- ⚠️ **社区通道静默**：0 Issue、0 评论、0 反应，无法验证方向是否符合真实用户需求 —— 随着签名 beta 通道（#1390）就绪，建议同步启动反馈引导机制。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (agentscope-ai/CoPaw) 项目动态日报 — 2026-12-14

---

## 1. 今日速览

项目今日维持高强度社区活跃：过去24小时共有 33 条 Issue 更新（23 条新开/活跃、10 条关闭）和 30 条 PR 更新（25 条待合并、5 条已合并/关闭），另有 0 个新版本发布。工作重心明显集中在 **v2.3.1 beta 系列的回归修复与稳定性修补**：Desktop 端 composer 输入框残留已发送文本、模型 usage 字段为 null 时校验失败、workspace 启动因孤儿记录整体失败等多个高严重性问题在今日集中显现。安全相关议题值得关注：两位用户在同一批报告（#9243、#9244）指出多项文档描述的治理与工具护栏配置实际未生效，这对一个定位为「个人 AI 助手」且具备工具调用能力的项目构成实质风险。总体评估：**活跃度高、事件驱动型修复多、但版本稳定性与安全治理成熟度是当前短板**——待合并 PR 积压达 25 条，其中多个涉及核心架构改动（会话存储插件化、PowerContext 记忆后端），合并节奏偏慢。

---

## 2. 版本发布

今日无新版本发布（0 个），无 Release 记录。以下相关信号可供下版节奏参考：

- PR #9262（已关闭）「chore: update the release notes for v2.3.1」，作者 cuiyuebing，创建/更新 2026-12-14 —— 说明 v2.3.1 的发布说明准备工作今日有动作，但该 PR 最终以关闭状态结案。
  [agentscope-ai/QwenPaw PR #9262](https://github.com/agentscope-ai/QwenPaw/pull/9262)
- 社区已在多个 Issue 中提及 `2.3.1b2` / `2.3.1b3` 版本号（如 #9125、#9249、#9259、#9253），显示 beta 阶段仍在迭代。

---

## 3. 项目进展

今日共 5 条 PR 以合并/关闭状态收尾，但需注意其中多为「未采纳即关闭」而非已合并：

| PR | 状态 | 内容与判断 |
|---|---|---|
| [#4866](https://github.com/agentscope-ai/QwenPaw/pull/4866) | CLOSED | 「Generate desktop icons from source」，从 `scripts/pack/assets/icon.svg` 打包时生成桌面图标，并新增 macOS safe-area 生成步骤以避免 Dock/Launchpad 图标过大（自 2026-06-01 起长期挂起，今日关闭） |
| [#9262](https://github.com/agentscope-ai/QwenPaw/pull/9262) | CLOSED | v2.3.1 发布说明更新 |
| [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263) | CLOSED（Close-and-review-later） | 「keep a session usable after a persisted hint block breaks Msg validation」——针对 100 次迭代上限后 hint 落入 user 消息导致 Msg 校验失败的降级修复，作者 lorenzozanee，size/M |
| — | — | 注：数据集仅展示评论数最多的 15 条 PR，另外 2 条合并/关闭未列出详情 |

**架构级推进（仍在评审中，尚未落地）：** 今日活跃的待合并 PR 中，多项属于大颗粒度能力建设，代表项目的下一步方向：

- [#9154 `feat(chats): support pluggable session storage`](https://github.com/agentscope-ai/QwenPaw/pull/9154)（size/XXL，Under Review，niceIrene）——通过插件扩展机制实现 workspace 级、可插拔的会话存储，SQLite 仍为默认后端，智能体可通过 `session_storage.backend` 选择 provider。
- [#8376 `feat(memory): support PowerContext prepared context and Artifact APIs`](https://github.com/agentscope-ai/QwenPaw/pull/8376)（size/XXXL，first-time-contributor，Under Review）——升级可选 PowerContext 记忆后端至 v1.6.2，暴露 prepared-context 与 Artifact API。
- [#8472 `feat(memory): add reranker model center with service test, multi-query precision history and auto-verify`](https://github.com/agentscope-ai/QwenPaw/pull/8472)（size/XXXL，Under Review）——在 Runtime Config → Memory & Retrieval 中新增 reranker 模型中心，对齐既有 Embedding 模型中心，并升级排序精度验证。
- 依赖类：[#8467 bump agentscope to 2.0.11](https://github.com/agentscope-ai/QwenPaw/pull/8467)（Under Review）、[#8786 bump reme-ai to 0.4.2.3](https://github.com/agentscope-ai/QwenPaw/pull/8786)（Under Review，用于修复 Windows 上 memry tag 索引无法重建导致 `/memory/tags`、`/memory/tag-files` 返回 503 的 #8580）。

**整体判断：** 今日没有重量级功能被真正合并进主干；向前推进的主要是「评审深化」而非「代码落地」。三张 XXXL/XXL 级别的记忆与会话架构 PR 已挂起 1–2 个月，是当前吞吐瓶颈。

---

## 4. 社区热点

**评论最活跃的 Issue（按评论数）：**

1. [#7660 [CLOSED] [Question]: Installation failed](https://github.com/agentscope-ai/QwenPaw/issues/7660) — 4 条评论，今日关闭。作者 cmhaoso，创建于 2026-09-10，历时约 3 个月才关闭。摘要为截图，无文字描述。
2. [#4182 [CLOSED] [Question]: 桌面版无法设置默认智能体](https://github.com/agentscope-ai/QwenPaw/issues/4182) — 3 条评论，今日关闭。作者 xtavoxing，创建于 2026-05-10（**积压约 7 个月**）。用户希望启动桌面版时使用自定义智能体，手动改 `C:\Users\Administrator\.qwenpaw\config.json` 中的 `"active_agent"` 无效，桌面 UI 也无对应设置入口。
3. [#8560 [CLOSED] [Bug]: Desktop window forced always-on-top (WS_EX_TOPMOST) in 2.3.0-beta.2，遮挡全屏应用](https://github.com/agentscope-ai/QwenPaw/issues/8560) — 3 条评论，今日关闭。作者 fzhhuze1，创建于 2026-11-03。
4. [#6775 [CLOSED] [Bug]: Malware Bytes 在 Windows 桌面版报 Trojan Loader](https://github.com/agentscope-ai/QwenPaw/issues/6775) — 3 条评论，今日关闭。作者 boktoday，创建于 2026-08-07（积压约 4 个月）。用户表示阿里安全漏洞报告页面过于晦涩，无法自行判断真假，已先卸载等待官方回应。
5. 3 条评论的活跃 open 项：[#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)（StreamIdleTimeoutError）、[#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)（QQ 通道附件静默丢失）、[#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)（usage 字段 null 校验失败）、[#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215)（workspace 启动被单条孤儿记录拖垮）。

**背后的诉求：** 今日高互动 Issue 的四个主题分别是——**（a）安装/可发现性门槛**（#7660、#4182 都卡在「怎么配、怎么切」）；**（b）桌面端渲染层与操作系统集成质量**（#8560 全屏遮挡）；**（c）信任与安全（#6775 杀软误报需要官方给出明确说明）**；**（d）后台服务的静默失败**（#9172 附件丢失无任何日志）。值得注意的是，4 条评论最多的 Issue 有 4 条是今日关闭的长期积压项，反映维护者在集中清理旧队列，但也说明响应时延中位数偏长。

**PR 方面：** 今日更新的 15 条 PR 评论数均为 `undefined`（数据源未提供），👍 均为 0，社区对 PR 的直接互动性较低。

---

## 5. Bug 与稳定性

**🔴 严重 — 安全治理失效（同一用户，同一批报告）**

- [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243)（OPEN，2 评论，Android-Login-Analysis，v2.3.0.post1，commit ee58cb1）：四项安全设置不生效——cron 任务绕过治理、`denied_tools` 无效、`agent.json` 的 `security` 段无效、`policy.yaml` 损坏。报告人明确声明「items 1-3 let...」并标注 Security considerations。**无关联 fix PR（报告人标注 Related PR(s): none）。**
- [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)（OPEN，2 评论，同作者/同版本）：Tool Guard 与治理规则失效三例——HIGH 级发现被覆盖、自定义规则漏掉 `append_file`、保存后的规则路径会位移。**无关联 fix PR。**

**🔴 严重 — 核心服务不可用**

- [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215)（OPEN，3 评论，hxx0611）：`transcript_catalog.db` 中单条孤儿行（`transcript_files` 指向已不存在的 `transcripts/<storage_id>.db`）导致**整个 workspace 无法启动**，该 agent 的所有请求均报 `sqlite3.OperationalError: unable to open database file`。**无 fix PR。** 属于典型的「一条脏数据击穿全局」韧性缺陷。
- [#9249](https://github.com/agentscope-ai/QwenPaw/issues/9249)（OPEN，2 评论，hxx0611，2.3.1b3）：同一 chunk 经两种 URL 加载时，打开历史会话整页白屏（`Cannot destructure property 'v'`）。平台托管入口 `https://<id>.qwenpaw.platform.agentscope.io/chat/<session_id>` 必现，而同一构建通过 web app 正常。**无 fix PR。** 这是**托管版专用**的崩溃。

**🟠 高 — 回合与消息流中断**

- [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)（OPEN，3 评论，li8380，2.3.1b2 / agentscope 2.0.10，provider `commandcode:deepseek-v4.1-flash`）：回合已输出部分内容后，上游流连续 30 秒无新内容即以 `MODEL_TIMEOUT` 终止，且因已有输出而不重试。**无 fix PR。**
- [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)（OPEN，3 评论，leemwood）：QQ 通道入站附件下载失败被静默吞掉——`plugins/qq/qwenpaw_channel_qq/media.py` 失败后无 ERROR/WARNING 日志，用户侧表现为「机器人装死」。**无 fix PR。**
- [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)（OPEN，3 评论，kellanfan，2.3.0.post1 / agentscope 2.0.10）：经 `agent2api` provider（`agent2api:deepseek-web`、`deepseek-web-flash`）时，usage 字段为 null 导致每个模型回合都以 `ValidationError` 失败。**无 fix PR。**
- [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195)（OPEN，2 评论，li8380，2.3.1-beta.2，`max_iters = 100`）：`IterationGate` 达到上限后绕过最终总结，唯一产出的助手文本就是 gate 自身的提示。**相关 PR #9263 今日已提交但被关闭（Close-and-review-later）**，其后继修复需关注。
- [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188)（OPEN，2 评论，0204zll，rev 3585145b0d04）：repeat-until 调度拒绝「UTC 截止时间 + 本地开始时间」组合（cron `ScheduleSpec.model_validate`）。

**🟠 高 — Desktop 端回归与配置错误**

- [#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259)（OPEN，2 评论，li8380，2.3.1-beta.3）：**回归**——composer 发送后保留已提交文本；会话路由切到新建会话时，文本从 localStorage 被还原回输入框。**已有 fix PR：[#9260 `fix(console): clear sent messages without losing newer drafts`](https://github.com/agentscope-ai/QwenPaw/pull/9260)**（zhaozhuang521，size/M，OPEN），处理「编辑后又回退」与「请求尚未被接受」两种条件。这是今日**唯一有明确修复 PR 对应的高优 Bug**。
- [#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253)（OPEN，2 评论，li8380，2.3.1b2）：内置 SiliconFlow（中国/国际）provider 硬编码 `api_key_prefix="sk-"`，导致官方 `pk-` 开头的 API key 被配置表单拒绝。**无 fix PR。**

**🟡 中 — 长期未修的功能性缺陷**

- [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)（OPEN，2 评论，jackicy9736，v2.1.0-beta.2）：macOS Apple Silicon 上后端 PATH 不含 `/opt/homebrew/bin`，本地 Whisper 始终显示 `ffmpeg: disabled`。创建 2026-08-08，**已积压 4 个月**。**已有候选 fix PR：[#9212 `fix(desktop): find locally installed tools missing from the launcher PATH`](https://github.com/agentscope-ai/QwenPaw/pull/9212)**（jinglinpeng，size/XS，OPEN）。

**稳定性趋势判断：** 今日 open Bug 中 6 条集中在「静默失败 / 无日志 / 单点脏数据放大为全局不可用」，加之 3 条 Beta 专属回归，说明 **v2.3.x 系列的容错设计与可观测性仍需加固**；而「无 fix PR」占比过高（约 9/10）意味着修复供给尚未跟上报告速度。

---

## 6. 功能请求与路线图信号

**用户侧明确提出的需求：**

- [#4086 [CLOSED] [Feature]: 备份功能后续可以设置某个时间自动备份吗？](https://github.com/agentscope-ai/QwenPaw/issues/4086) — 作者 william-linkci，创建于 2026-05-07，今日关闭（2 评论）。诉求是**定时自动备份**。该 Issue 表单中 Component 复选框全为未勾选，说明模板填写不完整。
- [#4182](https://github.com/agentscope-ai/QwenPaw/issues/4182) — 隐含需求：桌面端提供「切换 active agent」的 UI 入口（当前只能改 config.json 且不生效）。属于配置可发现性问题。
- [#6380 [CLOSED] 更新流程对机械硬盘用户不友好，耗时约 1.5 小时](https://github.com/agentscope-ai/QwenPaw/issues/6380) — 作者 lt91888，创建 2026-07-23，今日关闭（2 评论）。NAS/HDD 环境每次更新约 **1.5 小时**（SSD 仅 5–10 分钟），更新期间几乎不可用。用户提出的优化方向：**增量更新、避免全量重建依赖、pip 依赖缓存优化**。

**结合已有 PR 判断下一版本可能纳入的方向：**

1. **记忆与检索能力显著增强**（置信度较高，但合并时机存疑）：reranker 模型中心（#8472）+ PowerContext prepared-context/Artifact API（#8376）+ reme-ai 升级修复 Windows 记忆索引 503（#8786）。三条 PR 均处 Under Review 状态，作者为社区贡献者与固定维护者交叉，若合并将改变 Memory & Retrieval 的配置面。
2. **会话存储插件化**（#9154，size/XXL）——影响面最大，涉及 `session_storage.backend` 新配置项，属架构级变更，可能作为 v2.4 或后续小版本的 headline。
3. **启动性能优化**（[#8804 `perf(startup): speed up the first chat reply after launch`](https://github.com/agentscope-ai/QwenPaw/pull/8804)，jinglinpeng，size/L，自 2026-11-18 起 Under Review）——延迟加载 Anthropic/Gemini SDK，OpenAI 兼容 chat 启动时跳过两者导入。属低风险高收益改动，**建议优先合入**。
4. **核心依赖升级**（#8467 agentscope 2.0.11、#8786 reme-ai 0.4.2.3）——前者可一并解决多个与 2.0.10 相关的 Bug（#9125、#9077、#9195 报告的均为 agentscope 2.0.10 环境）。
5. **桌面图标规范化**（#9264 + 已关闭的 #4866）——版本外观一致性小修，属于低优先级。

**尚无人接手的用户需求：** 定时自动备份（#4086）、更新流程增量优化（#6380）、桌面端 active agent 设置 UI（#4182）——**三条今日关闭的 Issue 均未见对应的实现 PR**，存在「关闭即搁置」的风险，建议维护者明确标注 resolution 类型（wontfix / 转 ROADMAP / duplicate）以便用户理解。

---

## 7. 用户反馈摘要

**真实痛点：**

- **安装与首次配置摩擦大。** #7660「Installation failed」与 #4182 均卡在环境/配置环节，且 #4182 用户是「改了配置文件但不生效」这种最难自查的失败模式。
- **静默失败极其消耗信任。** #9172 用户原话式反馈是「机器人装死了」——附件下载失败既无日志也无可观测信号；#9125 中流式中断无重试、#9215 中单条脏数据拖垮整个工作区，用户难以定位责任边界。
- **杀软误报引发流失风险。** #6775 用户明确说「I'm uninstalling until I hear back from your team」；并抱怨官方安全漏洞报告页面「way too confusing」，说明**安全沟通文档对非中文用户不友好**。
- **Windows HDD/NAS 用户的更新体验断层。** #6380 指出 1.5 小时 vs 5–10 分钟的量级差异，并因「频繁 bugfix 迭代」而放大了等待成本。
- **macOS 桌面端与系统约定不符。** #8560 的 always-on-top 窗口遮挡全屏应用（浏览器 kiosk、全屏视频、无边框游戏、演示文稿），是明显的平台规范违背；#6831 的 PATH 问题让本地 Whisper 形同虚设。
- **模型供应商配置过脆。** #9253 中内置 provider 硬编码 `sk-` 前缀，直接把合法 `pk-` key 挡在门外；#9077 中 usage 字段 null 就整体失败，说明 schema 校验对上游 provider 的现实宽容度不足。

**使用场景观察：**

- 多通道接入是主流用法：QQ 私聊/群聊（#9172）、飞书（#4704）、Web console / 托管平台双入口（#9249）。
- 托管部署真实存在：`*.qwenpaw.platform.agentscope.io` 入口被用户日常使用，但同一构建在 web app 与托管入口表现不一致，说明**分发形态间的行为差异未被回归测试覆盖**。
- 深度自定义用户存在：`active_agent` 被指向自定义 agent（如 `PA_hai`）、provider 混用 `commandcode` / `agent2api` / SiliconFlow / PowerContext、`max_iters=100` 等参数被主动调优——用户群中有一批「技术型自部署者」，他们对配置语义的准确性与治理机制的有效性有高预期。

**满意之处（从「已关闭」类 Issue 推断）：** 今日关闭了 #7660、#4182、#8560、#6775、#4704（macOS Tahoe 26.5 飞书通道 SIGSEGV 崩溃）、#6430（startup hang）、#6380、#4086 等长期挂起项，表明维护者在**集中回收历史欠账**，其中 #4704 和 #6430 是实打实的崩溃/挂起修复。#4866 与 #9264 的组合则显示图标规范问题获得了持续跟进（#4866 关闭后由 #9264 以更小粒度重新提出）。

---

## 8. 待处理积压

**⏳ 长期挂起的 PR（建议维护者优先给出明确结论）：**

| PR | 挂起时长 | 说明 |
|---|---|---|
| [#8472](https://github.com/agentscope-ai/QwenPaw/pull/8472) reranker 模型中心 | 自 2026-10-28，约 **7 周**，size/XXXL | Under Review，评审负载最重的单项 |
| [#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) PowerContext APIs | 自 2026-10-22，约 **7.5 周**，size/XXXL | first-time-contributor，新人贡献长期未决可能影响留存 |
| [#8467](https://github.com/agentscope-ai/QwenPaw/pull/8467) bump agentscope 2.0.11 | 自 2026-10-28，约 **7 周**，size/M | 描述仍为模板占位文本，缺少必要说明，可能是阻塞原因 |
| [#9171](https://github.com/agentscope-ai/QwenPaw/pull/9171) fix(channels): scope channel config reloads and relax runtime SHA checks | 自 2026-12-09，size/**XXXL** | 修复 #9099，涉及「放松运行时全目录 SHA-256 校验」——**涉及完整性校验语义变更，需安全评审** |
| [#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) pluggable session storage | 自 2026-12-08，size/**XXL** | 架构级，需要设计层面讨论 |

**⏳ 长期未修的 OPEN Bug：**

- [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)（macOS PATH 导致 ffmpeg 不可用）— 自 **2026-08-08，约 4 个月**，固定用户报告 + 已有 XS 级 fix PR #9212，**属于「修复成本极低却长期未合」的典型**，建议今日内合入。
- [#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)（30 秒 watchdog 不重试）— 自 2026-12-08，仍需设计重试策略。
- [#9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)（usage 字段 null）— 自 2026-12-05，与 agentscope 2.0.11 升级（#8467）可能一并解决，**两条应联动处理**。
- [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) / [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244)（治理与 Tool Guard 失效）— 虽为新报告（2026-12-13），但影响面是**安全承诺是否可信**，无 fix PR、无维护者回复记录，建议列为最高优先级响应项。

**📌 需要补全的元数据：** 数据源中 PR 的评论数均为 `undefined`、所有 Issue/PR 的 👍 均为 0——若为采集缺失而非真实数据，建议后续日报补齐反应数据，以便区分「被广泛关注但沉默」与「未被看见」。

---

**健康度小结：** 提交与讨论量健康（24h 内 63 条 Issue/PR 更新），历史队列今日有明显清理动作（10 条 Issue 关闭），但呈现三个失衡：**（1）报告速度 > 修复供给**（10 条高优 Bug 中仅 1–2 条有明确 fix PR）；**（2）超大 PR 积压**（3 张 XXXL/XXL 挂起 7 周以上，形成评审瓶颈）；**（3）安全声明与实际行为不一致**（#9243/#9244 无回应），这是当前对项目信任度而言风险最高的一项。建议未来 48 小时内优先动作：回应 #9243/#9244、合入 #9212 与 #9260、复审 #8804，并对 #8376/#8472/#9154 给出明确的时间表或拆分合并策略。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-12-14

## 1. 今日速览

ZeroClaw 今日处于高强度推进状态：Issues 更新 31 条（30 条新开/活跃，仅 1 条关闭），PR 更新 50 条（49 条待合并，1 条关闭），并发布 v0.9.1 版本。发布内容涵盖 ZeroCode 的 turn steering、Telegram 群组信任机制，以及新增 8 个模型与网页搜索提供商，由 77 位贡献者提交 533 个 commit。PR 侧大量为当日新提的小型修复（provider 超时、doctor 探针、gateway 协议声明等），显示维护者正在快速消化发布后的边角问题。安全性议题明显活跃：MCP stdio 环境变量泄露（S1）、紧急停止机制失效、OTP 门控无效等高质量 issue 持续获得关注。整体活跃度高、健康度良好，但"待合并 PR 积压 + 多项 S1/高风险安全议题"是当前主要风险点。

## 2. 版本发布

**v0.9.1**（新功能版）

- **主要内容**：ZeroCode 中引入 turn steering（回合引导）；Telegram 群组信任机制；新增 8 个模型与网页搜索提供商。
- **规模**：533 个 commit，77 位贡献者。
- **安全修复**：修复了 shell 路径检查问题，对应安全公告 [GHSA-c465-588p-7gpc](https://github.com/zeroclaw-labs/zeroclaw/security/advisories/GHSA-c465-588p-7gpc)。
- **关联问题**：Issue [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) 指出 shell 路径检查仍存在竞态条件（race），并在同一直线上报告了 OTP `gated_actions`、`tool-freeze`/`domain-block`、`forbidden_commands` 四项文档化控制对工具调用无实际效果——说明本次修复可能只覆盖了部分攻击面，建议关注后续补丁。
- **发布流程瑕疵**：[#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) 报告 Stable 发布流水线在 notes 输出缺失时可能发布"仅验证用"的版本（v0.9.1 最初就只带了部分内容发布），维护者应核对发布产物完整性。
- **破坏性变更/迁移**：所提供材料未明确列出破坏性变更说明，无法确认。从 #13331 反馈看，如果此前依赖上述安全开关生效，需复核实际防护状态。

## 3. 项目进展

今日**仅 1 条 PR 被合并/关闭**（#13286，已关闭，未见合并标记，属关闭而非合入）：

- **[PR #13286 — feat(security): bind device OIDC grants to provider incarnations](https://github.com/zeroclaw-labs/zeroclaw/pull/13286)**（CLOSED，risk:high，size:XL）：这是 daemon 持有的设备 refresh 工作第 5 个切片，目标是在 provider 绑定变更时为 OIDC 授权建立持久化的回收机制（含崩溃恢复与迟到请求场景）。PR 体量大且标记为高风险，关闭原因所提供材料未说明，需维护者确认是否为合并关闭。

**今日新增并活跃的关键修复 PR**（均待合并，反映项目即时向前推进的方向）：

- [#13363 — fix(doctor): pass the alias uri when probing a model provider](https://github.com/zeroclaw-labs/zeroclaw/pull/13363)：直接对应今日新 issue [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361)（`models refresh` 无法探测自定义 uri 的 anthropic 系列别名），**已有 fix PR**。
- [#13367 — fix(providers): let timeout_secs raise the Codex streaming idle bound](https://github.com/zeroclaw-labs/zeroclaw/pull/13367)、[#13366 — honor configured Bedrock timeout_secs](https://github.com/zeroclaw-labs/zeroclaw/pull/13366)、[#13365 — honor configured Azure OpenAI timeout_secs](https://github.com/zeroclaw-labs/zeroclaw/pull/13365)：三项同一作者（kstanghere）的 provider 超时配置修复，补齐了此前 #10886 只覆盖 OpenAI-compatible / Responses 两个客户端的遗漏。
- [#13362 — fix(gateway): announce the scheme the listener actually serves](https://github.com/zeroclaw-labs/zeroclaw/pull/13362)：修正 TLS 启用时启动横幅与 quickstart 提示仍硬编码 `http://` 的问题。
- [#13317 — fix(memory): keep autosaved input from taking the recall slots](https://github.com/zeroclaw-labs/zeroclaw/pull/13317)：`memory.auto_save = true` 时，本轮输入被写入 `user_msg_*` 后因自匹配占据 recall 槽位，影响记忆召回质量。
- [#13121 — feat(channels): fold message text into outbound media captions](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)：Telegram/WhatsApp 出站图文消息由"媒体+文本两条"改为合并为媒体说明文字。
- [#13336 — fix(rpc): switch V4 agent models between turns](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)（v0.9.2 候选）：长期回复持有 provider 锁导致直接编辑超时，属于 #13258 的实现路径。
- [#13183 — fix(migration): import OpenClaw memory into a configured agent](https://github.com/zeroclaw-labs/zeroclaw/pull/13183)：`zeroclaw migrate openclaw` 把整批导入错误归属到 `default` 别名 agent，属于迁移数据正确性问题。
- 清理类：[#13364](https://github.com/zeroclaw-labs/zeroclaw/pull/13364) 移除无调用方的 `SessionStore::insert_for_prompt`，[#13360](https://github.com/zeroclaw-labs/zeroclaw/pull/13360) 移除无用的 `load_skills_with_open_skills_settings`——配合 [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) 的 runtime crate 拆分 tracker。

**评估**：合并侧今日几乎停滞（49 条待合并 vs 1 条关闭），新增修复质量高但入口拥堵；讨论核心集中在安全模型与 runtime 架构拆分，属于 v1.0.0 路线图的深水区工作。

## 4. 社区热点

按评论数排序：

1. **[Issue #12373 — Write-only WebUI credential management and scoped secret references](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)**（8 评论，👍0，2026-11-10 创建）
   - 诉求：WebUI 的凭据应为只写（write-only），并支持带作用域的 secret 引用。评论区内含"development dependency map (2026-12-10)"，明确把 secret backend/catalog、scoped credential grants、tool-permissions UI 及服务端强制契约列为共同基础。这已是社区就"凭据治理"持续一个多月的共识性讨论。
2. **[Issue #12712 — [Tracker]: Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)**（8 评论，👍1，2026-11-25 创建）
   - 诉求：以单个 tracker 承载发布顺序、目标日期与各版本目的，取代 FND-001 §6 的旧版本规划。这是社区判断"什么时候能到 1.0"的唯一权威入口，应持续跟踪其变更。
3. **[Issue #12697 — [Tracker]: Split zeroclaw-runtime into smaller crates](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)**（7 评论，👍1）
   - 诉求：拆分 `crates/zeroclaw-runtime`，并明确哪些模块留在其中。今日两条 PR（#13364、#13360）正是这一方向的落地清理。
4. **[Issue #9390 — emergency stop is a CLI-only state file that no runtime path reads](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)**（7 评论，bug, help wanted, docs, config, runtime, security, priority:p1, risk:high）
   - 诉求：紧急停止仅是个 CLI 状态文件，运行时路径根本不读取它，导致"停下来了但工具还在跑"。这是 2026-07-26 创建、至今仍未解决的 p1 高风险问题，讨论热度反映安全可信度焦虑。
5. **[Issue #12505 — Track replacement of unmaintained chrono and chrono-tz dependencies](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)**（6 评论，domain:deps）
   - 诉求：RUSTSEC-2026-0543（chrono）与 RUSTSEC-2026-0555（chrono-tz）被 cargo-deny 标记为"已停止维护且无安全升级路径"，需跟踪替换方案。
6. **[Issue #12447 — Wazuh investigation tool with scoped credentials, sanitized evidence and authenticated alert triggers](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)**（6 评论）
   - 诉求：以可选方式接入 Wazuh（原生 Rust 工具 + Rust SIEM helper + WebUI 连接管理 + 有界只读操作），并复用 ZeroClaw 现有的授权模型。反映安全运营（SecOps）场景的集成需求。
7. **[Issue #9802 — RFC: Complete emergency-stop enforcement for in-flight and network operations](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)**（5 评论，status:blocked，p1）
   - 诉求：让紧急停止能打断可取消的在途工具工作，并在共享网络出口边界统一执行 `network-kill` 与 `domain-block`。与 #9390 同一主线。

**背后的共同诉求**：社区最集中的关注点不是功能堆叠，而是**安全契约的可执行性**——凭据隔离（#12373、#12143）、紧急停止真正生效（#9390、#9802）、以及供应链依赖健康（#12505）。同时 v1.0.0 路线图与 runtime 拆分解耦是架构层面的预期管理。

## 5. Bug 与稳定性

按严重程度排列（S1 = 工作流阻塞 / 凭据泄露，S2 = 行为降级）：

| 级别 | 问题 | 链接 | Fix PR |
|---|---|---|---|
| **S1** | **MCP stdio 服务继承 daemon 全部环境变量**，包括通过 `ZEROCLAW_*` 覆写的 provider key、渠道 token 与审计签名密钥；而其他所有 spawner 都会清空环境并只转发白名单 | [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | 所提供材料中未见 |
| **S1** | 跨平台构建重试时，无关 target 的原生插件检查会拒绝本已成功 target 的留存归档 | [#13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333) | 未见 |
| **S2** | OTP `gated_actions` 从不索要验证码；emergency-stop 的 `tool-freeze` / `domain-block` 与 `forbidden_commands` 对工具调用均无效果；且 shell 路径检查可被竞态绕过 | [#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331) | 未见（v0.9.1 仅修复了公告所述的 shell 路径检查） |
| **S2** | Stable 流水线在 notes 输出缺失时可发布"仅验证用"的版本（v0.9.1 曾以此状态首次发布） | [#13332](https://github.com/zeroclaw-labs/zeroclaw/issues/13332) | 未见 |
| **S2** | 渠道 turn 超时后，并行 delegate worker 未被取消（orchestrator 丢弃 tool-loop future 却未取消其 cancellation token），仍继续运行 | [#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) | 未见 |
| **S2** | Forgejo Git 渠道在 `mention_only = true` 下静默丢弃 PR 会话评论中的 @ 提及（默认 30 秒轮询，评论传输已启用） | [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | 未见 |
| 回归/功能缺陷 | `zeroclaw models refresh` 无法探测设置了自定义 `uri` 的 anthropic 系列 provider 别名，报 `auth/access — API key prefix mismatch` 且从不拉取目录（同一别名在正常使用下可用） | [#13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361) | **有：[#13363](https://github.com/zeroclaw-labs/zeroclaw/pull/13363)** |

补充：PR [#13317](https://github.com/zeroclaw-labs/zeroclaw/pull/13317)（autosave 输入挤占 recall 槽位）、[#13362](https://github.com/zeroclaw-labs/zeroclaw/pull/13362)（TLS 下 banner 仍显示 `http://`）、[#13367](https://github.com/zeroclaw-labs/zeroclaw/pull/13367)/[#13366](https://github.com/zeroclaw-labs/zeroclaw/pull/13366)/[#13365](https://github.com/zeroclaw-labs/zeroclaw/pull/13365)（provider 超时配置未生效）均已在今日提交修复，属于稳定性收益明显的低风险改动。

**风险提示**：今日报告的 S1/S2 中，安全与 CI 相关条目均**无对应 fix PR**，且 #9390 / #9802 是长期未解决的同主题问题——安全边界的"文档说有、实际不生效"是目前对项目可信度威胁最大的模式。

## 6. 功能请求与路线图信号

- **[#13258 — Switch agent models and update live settings on V4 in v0.9.2](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)**（2 评论）：保持无关 agent 继续工作，同时 daemon 采纳受支持的变更，配合 `zeroclaw config set` 做受监督编辑。**对应 PR [#13336](https://github.com/zeroclaw-labs/zeroclaw/pull/13336) 已提交并明确标注 v0.9.2 候选**——纳入下一版本的可能性高。
- **[#10892 — Publish canonical config generations and track per-target apply results](https://github.com/zeroclaw-labs/zeroclaw/issues/10892)**（status:in-progress, status:accepted, priority:p2）：为后续 live-apply 消费方建立规范配置代次与逐目标结果账本（源自 #7897 已接受的方案）。是 #13258 的底层前提，属于 v0.9.2 之后的中期工作。
- **[#13217 — OpenAI-compatible images endpoint for `image_gen`（generation + edits，含自托管服务器）](https://github.com/zeroclaw-labs/zeroclaw/issues/13217)**（2026-12-10）：让 `image_gen` 通过运维配置的 `POST /v1/images/generations` / `/v1/images/edits` 工作，使自托管图像服务可与 fal.ai 并存。自托管诉求与 v0.9.1"新增 8 个 provider"的扩展方向一致，**具备近期纳入条件**，但未见 PR。
- **[#12373 — Write-only WebUI 凭据管理与带作用域 secret 引用](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)**：属讨论最密集的功能请求，但其开发依赖图显示受 secret backend/catalog、scoped credential grants、tool-permissions UI 三项基础工作约束，短期内难以整体落地；不过它与 #12143 的环境变量泄露问题在实践中高度耦合，安全修复可能推动该需求提前。
- **[#12447 — Wazuh investigation tool](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)**：明确要求"可选接入 + 有界只读操作 + 复用现有授权"，可作为安全集成模板，纳入 v1.0.0 生态扩展的候选。
- **[#9336 — Render TodoWrite plan events in web dashboard](https://github.com/zeroclaw-labs/zeroclaw/issues/9336)**（status:parking-lot, status:accepted）：渲染 gateway 已有的 plan WebSocket 事件，并加一层窄契约守卫防止服务端 chat frame 悄悄领先于第一方 TS 客户端。目前处于搁置池。
- **[#12077 — fill-translations 页面上下文 + 二次审读](https://github.com/zeroclaw-labs/zeroclaw/issues/12077)**：为翻译请求补上页面与相邻条目上下文，并在发布打 tag 前增加第二读者审读——属发布质量流程改进，成本低、可穿插进行。
- **[#12518 — 在原生 broker 达到对等能力后退役 Python SSH 任务助手](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)**（status:blocked）：技术债清理 tracker，目前被阻塞，作者请求维护者正式指派 assignee。
- **[#12505 — chrono / chrono-tz 替换跟踪](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)**：属依赖健康需求，无安全升级路径，需要明确替代方案与时间表。

**路线图信号**：#12712（v1.0.0 roadmap tracker）与 #12697（runtime 拆分 tracker）是判断版本节奏的两个权威锚点；v0.9.2 的可预期内容以 V4 配置/agent 模型热切换（#13258 + PR #13336）为主干，可能附带已标注 `follow-up` 的安全强制执行工作（#9802）。

## 7. 用户反馈摘要

**不满意 / 痛点**

- **安全开关"形同虚设"**：#13331 作者（Android-Login-Analysis）系统验证了四项文档化控制对工具调用完全无效，并指出 shell 路径检查存在竞态；#9390（belumume）以逐行核对 HEAD 的方式证明紧急停止只是无人读取的 CLI 状态文件。这是"文档承诺 vs 实际行为"落差引发的信任问题，且两条均为长期未解。
- **凭据向第三方代码泄露**：#12143（IftekharUddin）指出 MCP stdio 子进程拿到全部环境变量，而项目内其他所有 spawner 都已实现白名单——被报告者自己描述为"与其他路径不一致"的实现遗漏，放大了挫败感。
- **CI/发布流程不够稳健**：#13333 让无关 target 的构建校验互相污染；#13332 显示 v0.9.1 曾以"仅验证用"状态首次发布。均由 JordanTheJet 报告，反映维护者对发布链路的高标准与当前实现之间的差距。
- **配置与探测的不一致体验**：#13361 中，同一 anthropic 别名在正常使用时可用，但 `models refresh` 因 key 前缀守卫直接放弃探测——用户的直观感受是"工具在惩罚合法的自定义部署"。
- **超时配置被忽略**：Bedrock / Azure OpenAI / Codex 三处硬编码超时（#13366/#13365/#13367）说明 `timeout_secs` 的实际语义在不同 provider 之间不统一。

**使用场景**

- **自托管优先**：#13217 强调"自托管图像服务器与 fal.ai 并存"，#13361 涉及自定义 URI 的 provider 别名——典型的"我不想把流量发给公有云"部署形态。
- **多 agent 长期运行**：#13258 / #13336 的场景是长回复进行中运维想改某个 agent 的模型，但被 provider 锁阻塞——指向"daemon 常驻 + 多 agent 并行"的真实生产用法。
- **安全运营集成**：#12447 的 Wazuh 场景（只读有界操作 + 可选告警触发）与 #12505 的 RUSTSEC 跟踪，说明有用户在把 ZeroClaw 放进安全/合规链路。
- **多渠道与人机混合**：#13121（图文合并为 caption）、#13305（Forgejo PR 评论 @ 提及）、#11843（Nostr NIP-17 DM 回执）显示渠道覆盖面正在被用户按需推进。
- **遗留数据迁移**：#13183 的 openclaw 迁移把整批记忆错误归到 `default` 别名，说明有用户在做从 OpenClaw 到 ZeroClaw 的实际迁移，且已进入生产数据阶段。

**满意 / 正向信号**

- v0.9.1 的 533 commits / 77 contributors 规模本身说明贡献面在扩大（含 dependabot、外部与匿名贡献者）。
- 今天多条 issue 在数小时内获得作者自提修复（#13361 → #13363）、或由同一作者批量补齐同类遗漏（三个 provider 超时），维护与贡献循环响应快。
- 社区讨论（#12373、#12712、#12697）大量使用结构化 tracker 与依赖图，说明有活跃贡献者愿意参与架构级决策而非只报缺陷。

## 8. 待处理积压

**长期未解决的高优先级安全议题（最需维护者关注）**

- **[#9390 — emergency stop is a CLI-only state file that no runtime path reads](https://github.com/zeroclaw-labs/zeroclaw/issues/9390)**：2026-07-26 创建，已近 5 个月，标签含 priority:p1 / risk:high / help wanted，7 次评论，无 fix PR。与已 blocked 的 [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)（2026-08-07 创建）互为依赖，建议合并为单一可交付项并解除阻塞。
- **[#12143 — MCP stdio 继承 daemon 全部环境变量（S1）](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)**：2026-10-31 创建，凭据泄露至第三方代码，优先级应高于其当前讨论热度。
- **[#12505 — chrono / chrono-tz 无安全升级路径（RUSTSEC-2026-0543 / -0555）](https://github.com/zeroclaw-labs/zeroclaw/issues/12505)**：2026-11-17 创建，属供应链风险，需要有归属人给出替换时间表。
- **[#12373 — WebUI 只写凭据管理](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)**：讨论最热（8 评论）但依赖链长，建议至少先落地 secret backend/catalog 与 scoped credential grants 的最小切片，与 #12143 一起交付。

**长期阻塞的功能与 tracker**

- **[#10892 — 规范配置代次与逐目标应用结果账本](https://github.com/zeroclaw-labs/zeroclaw/issues/10892)**（status:in-progress, accepted, p2，2026-09-15 创建）：它是 v0.9.2 之后 live-apply 的前置条件，若持续停滞会拖住 #13258 的后续演进。
- **[#12518 — 退役 Python SSH 任务助手](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)**（status:blocked）：作者明示 GitHub 权限不足，**需要维护者代为设置 assignee**，否则该技术债清理无人推进。
- **[#9336 — 看板渲染 TodoWrite plan 事件](https://github.com/zeroclaw-labs/zeroclaw/issues/9336)**（status:parking-lot, 2026-07-24 创建，近 5 个月）：已被接受却停在搁置池，且涉及"服务端帧不得悄悄领先第一方客户端"的契约守卫，属于低成本但能防回归的补丁，建议排期。

**长期待合并的高风险 PR（49 条积压中的重点关注对象）**

- **[PR #12459 — feat(web): enable browser voice for OIDC sessions](https://github.com/zeroclaw-labs/zeroclaw/pull/12459)**：2026-11-15 创建，标注 status:blocked、risk:medium、size:M、**do-not-merge**；今日已更新维护分支（基线 updaté 到 master `e4cf0da`）。需明确阻塞原因或给出解封条件。
- **[PR #11999 — chore(deps): bump the actions-all group with 9 更新](https://github.com/zeroclaw-labs/zeroclaw/pull/11999)**：2026-10-23 创建（dependabot），标注 needs-maintainer-review、risk:high、size:S。包含 github/codeql-action 等 9 项 CI 依赖升级，长期悬置会让安全工具链落后。
- **[PR #13121 — feat(channels): 图文合并为 caption](https://github.com/zeroclaw-labs/zeroclaw/pull/13121)**（2026-12-07，size:L, risk:medium）：涉及 Telegram/WhatsApp 出站行为变更，需确认是否为预期的默认行为改变。
- **[PR #11843 — Nostr NIP-17 DM 回执反应](https://github.com/zeroclaw-labs/zeroclaw/pull/11843)**（2026-10-18，size:M）：已近两个月，功能范围清晰、风险 medium，建议给出接受或搁置结论。
- **[PR #13183 — OpenClaw 记忆迁移归属到已配置 agent](https://github.com/zeroclaw-labs/zeroclaw/pull/13183)**（2026-12-09，risk:high）：修复的是迁移数据错误归属，用户侧影响直接，建议优先审阅。
- **[PR #13336 — V4 agent 模型跨回合切换](https://github.com/zeroclaw-labs/zeroclaw/pull/13336)**（2026-12-13，size:XL, risk:high, needs-author-action）：v0.9.2 候选主干，等待作者响应；其进度直接决定下一版本节奏。

**总体提醒**：PR 侧 49:1 的待合并/合并比显示入口拥堵，建议维护者按 `size:S/XS` 的即时修复（#13360–#13367 系列、#13362、#13364）先行清理以释放队列，再处理 size:L/XL 的 #13336 与 #13286（需先确认关闭原因）。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*