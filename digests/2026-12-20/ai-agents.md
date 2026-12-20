# OpenClaw 生态日报 2026-12-20

> Issues: 451 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-20 15:42 UTC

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

# OpenClaw 项目动态日报 · 2026-12-20

## 1. 今日速览

OpenClaw 今日维持高活跃度：24 小时内 Issues 更新 451 条（新开/活跃 253、关闭 198），PR 更新 500 条（待合并 269、已合并/关闭 231），无新版本发布。讨论焦点高度集中在**会话上下文读取性能、Gateway 内存与崩溃循环、Prompt 缓存失效、以及"agent 无法读取其所运行版本文档"**这几条主线上。多个 P0/P1 级问题获得关闭或推进（如 Windows 更新挂起、gateway-active-work 死锁、Telegram ask_user 挂死），但仍有 4 个 P0 级 Issue 处于 OPEN 状态，是当前健康度的主要风险点。评论区持续有大量"测试加固"类小 PR 涌入（roboclaw-bot 为主），说明项目正在为大规模发布做回归防线建设。

## 2. 版本发布

今日无新版本发布。（最新提及的版本为 2026.12.15，见于 macOS 升级相关 Issue 与 PR。）

## 3. 项目进展

今日关闭/合并的 PR 以**测试覆盖率加固**和**局部 bug 修复**为主，未见大型功能合入：

- **PR #228837 [CLOSED]** `fix(qa): catch incomplete plugin installation sweeps` — 防止插件安装扫描在分片丢失完成标记时误判通过。https://github.com/openclaw/openclaw/pull/228837
- **PR #228834 [CLOSED]** `fix(tooling): catch hidden reload changes and conflicting video cues` — 测试加固。https://github.com/openclaw/openclaw/pull/228834
- **PR #228832 [CLOSED]** `fix(ui): catch stale wiki previews after switching context` — 覆盖切换 agent/客户端/读权限后的 wiki 预览陈旧问题。https://github.com/openclaw/openclaw/pull/228832
- **PR #228828 [CLOSED]** `fix(providers): catch buffering while a stream consumer pauses` — 防止 provider 传输在消费者暂停时无界预读。https://github.com/openclaw/openclaw/pull/228828
- **PR #228826 [CLOSED]** `fix(trajectory): catch duplicate writes after a lost SQL reply` — 覆盖 SQL 回复丢失后的重复写入场景。https://github.com/openclaw/openclaw/pull/228826
- **PR #228868 [CLOSED]** `refactor: remove implied blocked-event assertion` — 清理冗余断言。https://github.com/openclaw/openclaw/pull/228868

**Issue 侧的重要关闭**：
- **Issue #169844 [CLOSED, P0]** Windows 控制台 UI 更新卡在 "Activating"、计划任务被禁用、gateway 停止的问题已关闭。https://github.com/openclaw/openclaw/issues/169844
- **Issue #138409 [CLOSED, P0]** `gateway-active-work` drain 将 controller 会话计入阻塞、导致插件更新死锁的问题已关闭。https://github.com/openclaw/openclaw/issues/138409
- **Issue #140085 [CLOSED, P0]** Telegram `ask_user` 工具永不投递并无限挂死的问题已关闭。https://github.com/openclaw/openclaw/issues/140085
- **Issue #144739 [CLOSED, P2]** npm 更新时以旧版本运行于新 schema 候选状态的问题已关闭。https://github.com/openclaw/openclaw/issues/144739

**整体推进幅度评估**：今日净进展体现为"质量与稳定性收敛"而非功能扩张——三个 P0 关闭显著改善了发布阻断面，但新开的 P0/P1 仍需消化，整体项目健康度处于"高活跃、稳定性承压"状态。

## 4. 社区热点

按评论数排序的讨论热点：

| 条目 | 评论 | 状态 | 焦点 |
|---|---|---|---|
| [Issue #185111](https://github.com/openclaw/openclaw/issues/185111) | 35 | OPEN, P1 | 大会话上下文读取先扫描完整 transcript 再套用模型上下文限制；231,865 事件 Telegram 会话每次耗时 19–25 秒 |
| [Issue #192547](https://github.com/openclaw/openclaw/issues/192547) | 34 | OPEN, P2 | ARM64 受限主机（1 GiB cgroup）上 Gateway 启动内存过载，首次模型响应前 OOM |
| [Issue #209231](https://github.com/openclaw/openclaw/issues/209231) | 34 | OPEN, P2 | 系统提示称 docs.openclaw.ai 为安装文档镜像，但站点服务 main 分支，导致 agent 读到本版本不支持的设置 |
| [Issue #181662](https://github.com/openclaw/openclaw/issues/181662) | 26 | OPEN, P2 | `npm update` 期间 Gateway 停机约 19 分钟，且每次发布停机时间增长 |
| [Issue #50093](https://github.com/openclaw/openclaw/issues/50093) | 23 | OPEN, P1 | WhatsApp Web 断线重连后不补发断线窗口内的群消息（消息丢失） |
| [Issue #150238](https://github.com/openclaw/openclaw/issues/150238) | 22 | OPEN, P2 | Skill Workshop 体验回顾缺少超大会话的上下文预算/跳过策略 |

**诉求分析**：
- **文档与安装版本不一致（#209231、#228483、#228500）形成集群**：三者同日活跃，核心矛盾是 agent 被引导去读一个与其安装版本不匹配、且沙箱/文件工具拒绝访问的文档路径。这是"自指型 agent"特有的信任问题——agent 依据错误文档行动，用户看到的是"设置被安装拒绝"。
- **性能与资源瓶颈成主线**：大 transcript 扫描（#185111）+ 受限 ARM64 内存（#192547）+ 更新停机（#181662）三项合计 95 条评论，指向"规模化部署下的运维痛点"，而非单点功能缺失。
- **消息可靠性**：WhatsApp 断线补发（#50093）与多处 message-loss 相关问题持续有讨论，反映用户将 OpenClaw 作为常驻消息网关使用。
- **PR 侧**：尚无高评论数 PR，最新 PR 多为 0 评论（数据中评论数字段为 undefined），说明讨论热度集中在 Issue 而非代码评审。

## 5. Bug 与稳定性

**P0（发布阻断 / 崩溃循环）— 仍 OPEN，均无 fix PR**：

- **Issue #146791 [P0]** App Store iOS 2026.9.2 能配对并建立 node/operator 连接，但从不发布 `push.apns.register`，Gateway 无法发推送测试或唤醒应用。标签含 `clawsweeper:no-new-fix-pr`。https://github.com/openclaw/openclaw/issues/146791
- 另有 **Issue #138409**、**Issue #140085** 已关闭（见第 3 节），P0 存量减少 2 个。

**P1（重要行为/崩溃问题）**：

- **Issue #185111 [P1]** 大会话上下文读取先全量扫描再套限额，单次 19–25 秒。无 fix PR。https://github.com/openclaw/openclaw/issues/185111
- **Issue #211588 [P1]** 2026.12.1 上 agent 运行期间的插件加载在 Gateway 主线程同步复制/哈希全部依赖闭包，造成 2.5–11.7 秒停顿。无 fix PR。https://github.com/openclaw/openclaw/issues/211588
- **Issue #133296 [P1]** `secrets configure` 未保留 auth-profile 候选来源，导致共享 auth-profile 引用被路由到 agent 专属存储（安全影响）。https://github.com/openclaw/openclaw/issues/133296
- **Issue #50093 [P1]** WhatsApp 断线窗口消息永不投递/记录。https://github.com/openclaw/openclaw/issues/50093

**P2（回归与数据/状态问题）**：

- **Issue #211218** 2026.12.1 升级后 GitHub 发布工具因 `verified_email_json` 列缺失而失败（live SQLite schema 落后）。https://github.com/openclaw/openclaw/issues/211218
- **Issue #198373 [regression]** prompt-cache：轮次之间历史被重写（assistant tool-call id 重新生成），OpenAI 兼容路由下 cache read 跌至约 1%。https://github.com/openclaw/openclaw/issues/198373
- **Issue #209249** 轮次中上下文维护重建会话历史并重新序列化 tool-call 块，使 provider 的 append-only 前缀缓存失效。https://github.com/openclaw/openclaw/issues/209249
- **Issue #177989 [regression]** 2026.10.4/10.5 上 Kimi Code 反复重复工具调用、过度轮询后台进程。https://github.com/openclaw/openclaw/issues/177989
- **Issue #228483** `tools.fs.workspaceOnly` agent 被指示读取其 read 工具拒绝访问的本地文档路径。**当天新建**。https://github.com/openclaw/openclaw/issues/228483
- **Issue #228500** 沙箱 agent 无法读取已安装文档（沙箱只挂载 skills 为只读，未挂载 docs）。**当天新建**。https://github.com/openclaw/openclaw/issues/228500
- **Issue #196505** `memory index --force` 在语料超大时以 `worker task capacity reached` 中止而非重试（~864 MiB 语料永不完成）。https://github.com/openclaw/openclaw/issues/196505
- **Issue #196210** `openclaw doctor --fix --non-interactive` 完成后报失败且永不退出。https://github.com/openclaw/openclaw/issues/196210
- **Issue #198334** 2026.11.1 更新修复在 Doctor 收尾阶段失败。https://github.com/openclaw/openclaw/issues/198334
- **Issue #198826** `automations` 工具的每个 action 被自身 outputSchema 拒绝。https://github.com/openclaw/openclaw/issues/198826
- **Issue #198050** 已恢复的工具告警行程静默 cron 运行被标记为失败并重复上报。https://github.com/openclaw/openclaw/issues/198050
- **Issue #198388** WebChat 进度 `message.send` 继承 Telegram DM-topic 的复合 threadId 而失败。https://github.com/openclaw/openclaw/issues/198388
- **Issue #155868** agent 触发的运行使用缩减工具集，导致跨 agent 消息进入热会话时全量 prompt-cache miss。https://github.com/openclaw/openclaw/issues/155868
- **Issue #195256** 最终回复与 message-tool 发送去重后，usage footer 仍作为独立消息发出。https://github.com/openclaw/openclaw/issues/195256

**已关闭的稳定性问题**：Issue #169844（Windows 更新挂起，P0）、#138409（插件更新死锁，P0）、#140085（ask_user 挂死，P0）、#181662 相关更新停机仍在 OPEN、#144739（旧版本跑新 schema）。

**已有 fix PR 的相关项**（PR 仍 OPEN，需评审）：
- **PR #227811** `fix(macos): let upgrades repair the gateway after a startup configuration error` — 针对 Mac 升级后 gateway 因 `Agent deletion journal missing` 停止。https://github.com/openclaw/openclaw/pull/227811
- **PR #228401** `fix(whatsapp): update mixed-case accounts in place during setup` — WhatsApp 账号设置。https://github.com/openclaw/openclaw/pull/228401
- **PR #228859** `fix(google): migrate saved adaptive thinking on non-2.5 models to prior levels` — 迁移持久化的 `adaptive`/`auto` thinking 设置。https://github.com/openclaw/openclaw/pull/228859
- **PR #164734** `fix(cli): invalidate Gateway-cached MCP runtimes on mcp reload` — 关闭 #164642。https://github.com/openclaw/openclaw/pull/164734
- **PR #228863** `Back off failed worker disk-space probes instead of warning every minute` — 关闭 #228862。https://github.com/openclaw/openclaw/pull/228863
- **PR #228870** `fix(slack): keep the original bot message in DM reply context`。https://github.com/openclaw/openclaw/pull/228870
- **PR #225456** `fix(cron): keep failure alerts with reports in last-used chats`。https://github.com/openclaw/openclaw/pull/225456
- **PR #198175** `fix(voice-call): keep long prepared statements from cutting calls short`。https://github.com/openclaw/openclaw/pull/198175

## 6. 功能请求与路线图信号

- **Issue #116052 [P2, 3 👍]** MCP OAuth 支持**预注册客户端**（authorization_code），当前 `openclaw mcp login` 只支持 Dynamic Client Registration。安全/认证相关，有 `needs-security-review` 与 `needs-product-decision` 标签，尚需产品决策，短期纳入可能性中等。https://github.com/openclaw/openclaw/issues/116052
- **Issue #137110 [P3]** Telegram `sendDice` 的 `dice` message-tool action。低优先级，已有 `linked-pr-open`，可能随小版本进入。https://github.com/openclaw/openclaw/issues/137110
- **Issue #167341 [P2]** 允许运维覆盖已分类模型请求失败的用户可见文案（当前为固定英文句子）。涉及本地化，长期有价值但属产品决策项。https://github.com/openclaw/openclaw/issues/167341
- **Issue #150238 [P2]** Skill Workshop 体验回顾的上下文预算/跳过策略。有 `linked-pr-open`，是今日 open 的较成熟功能请求。https://github.com/openclaw/openclaw/issues/150238
- **Issue #50093 [P1]** WhatsApp 重连后消息回填。属消息可靠性基础设施，配合 `impact:message-loss`，建议优先。https://github.com/openclaw/openclaw/issues/50093

**可能进入下一版本的信号（有 PR 支撑）**：
- **PR #227655 [OPEN, rating: 🐚 platinum hermit, waiting on maintainer]** `feat: add native Mistral Vibe chat runtime` — 新增可选 `vibe` runtime 以复用会话而非每次 follow-up 重启 Vibe。这是今日唯一带 `proof: sufficient` 与高评级的新功能 PR，若维护者推进，最有可能成为下一版本的功能点。https://github.com/openclaw/openclaw/pull/227655
- **PR #228801 [OPEN, needs proof]** `feat(acp): run coding sessions with independent Throng verification` — ACP 编码会话引入独立验收（Throng 0.6.0），标记 `merge-risk: 🚨 compatibility`，需补充证明。https://github.com/openclaw/openclaw/pull/228801
- **PR #187893 [OPEN, 自 2026-10-29]** `docs: propose retained protection and native Codex coding lane` — 提案性质，关联多个 Issue，尚无明确合入路径。https://github.com/openclaw/openclaw/pull/187893

## 7. 用户反馈摘要

**核心痛点**：

1. **Agent 自指文档的信任断裂**：三个独立用户（含 kitiyeung 连开 #228483、#228500）指出 agent 被系统提示引导去读外部站点或本地路径的文档，而实际工具/沙箱权限拒绝访问，或站点服务的是 main 而非安装版本。用户描述："我们持有 `read` 但无 shell 的 agent 无法读取它运行版本的文档"。
2. **规模化会话的性能坍缩**：231,865 事件的 Telegram 会话每次快照读取 19–25 秒；`memory index` 在 ~864 MiB 语料下永不完成而同样构建索引 ~205 MiB 仅需 1.6 分钟（#196505）。用户对比数据非常具体，指向缺少有界/增量处理。
3. **升级即事故**：多位用户报告升级路径断裂——停机约 19 分钟且逐版本增长（#181662）、升级后 schema 缺列导致 GitHub 发布失败（#211218）、Doctor 收尾失败（#198334）、`doctor --fix --non-interactive` 报告失败后不退出（#196210）。用户 JoernHoppe 明确表示他们在生产副本上预演每次升级，说明这是有成熟运维流程的用户。
4. **Prompt 缓存成本问题**：两位用户独立报告缓存前缀被破坏——tool-call id 重新生成使 cache read 跌至 ~1%（#198373）、轮次中上下文维护重建历史（#209249）、跨 agent 消息进入热会话时全量 miss（#155868）。这直接关联 API 成本，是重度用户的敏感指标。
5. **资源受限部署**：vincentkoc 报告 1 GiB cgroup 下 Gateway 能就绪但在首次真实模型响应前 OOM（#192547），签名式运维复现（Node 24.22.1、单 CPU、无 swap）。
6. **消息投递可靠性**：WhatsApp 断线窗口消息丢失（#50093）、cron 已恢复告警被误报失败并重复（#198050）、WebChat 进度回复失败（#198388）。用户将 OpenClaw 作为常驻消息网关，投递语义是底线。
7. **模型互通回归**：Kimi Code 在 2026.10.4/10.5 反复重复工具调用、过度轮询后台进程（#177989）；OpenAI 兼容第三方路由（DeepSeek via ProxyAPI）缓存失效。

**使用场景画像**：长期运行的消息网关（Telegram / WhatsApp / Slack / Nextcloud Talk）、跨 agent 协作与 `sessions_send`、沙箱化 agent（`tools.fs.workspaceOnly`）、生产环境预演升级、受限 ARM64 主机与低内存 cgroup 部署、voice-call 与 cron 自动化。

**满意度**：未见明确的满意度表述；关闭的 P0（Windows 更新、插件死锁、ask_user 挂死）表明维护响应在收敛，但反馈以缺陷报告为主。

## 8. 待处理积压

以下条目长期未推进且被标记为"无新 fix PR"或停滞，建议维护者优先分流：

**P0/P1 长期 OPEN**：
- **Issue #146791 [P0, 自 2026-09-13，无 fix PR]** iOS APNs 中继注册从未发布，`clawsweeper:no-new-fix-pr` + `needs-maintainer-review`。已逾 3 个月。https://github.com/openclaw/openclaw/issues/146791
- **Issue #50093 [P1, 自 2026-03-19，无 fix PR]** WhatsApp 断线消息回填，已逾 9 个月，标签含 `needs-product-decision` 与 `needs-live-repro`。https://github.com/openclaw/openclaw/issues/50093
- **Issue #133296 [P1, 自 2026-08-30，无 fix PR]** 共享 auth-profile 引用被路由至 agent store（安全/认证），`needs-security-review`。https://github.com/openclaw/openclaw/issues/133296
- **Issue #185111 [P1, 自 2026-10-26，无 fix PR]** 大会话上下文读取性能，35 条评论为今日最高，但无 fix PR。https://github.com/openclaw/openclaw/issues/185111

**长期停滞（`stale`）的高价值项**：
- **Issue #116052 [P2, 自 2026-07-29]** MCP OAuth 预注册客户端，3 👍（今日条目中最高），`needs-product-decision` + `needs-security-review`。https://github.com/openclaw/openclaw/issues/116052
- **Issue #150238 [P2, 自 2026-09-16]** Skill Workshop 上下文预算策略，已有 `linked-pr-open` 但停滞。https://github.com/openclaw/openclaw/issues/150238
- **Issue #167341 [P2, 自 2026-10-08]** 失败文案运维覆盖。https://github.com/openclaw/openclaw/issues/167341
- **Issue #155868 [P2, 自 2026-09-22]** agent 触发的运行使用缩减工具集导致缓存全量 miss。https://github.com/openclaw/openclaw/issues/155868
- **Issue #196505 [P2, 自 2026-11-10]** memory index 语料超限中止，`needs-info` + `needs-maintainer-review`。https://github.com/openclaw/openclaw/issues/196505
- **Issue #196210 [P2, 自 2026-11-09]** `doctor --fix --non-interactive` 不退出（`impact:crash-loop`）。https://github.com/openclaw/openclaw/issues/196210
- **Issue #198334 [P2, 自 2026-11-13]** Doctor 收尾阶段更新修复失败。https://github.com/openclaw/openclaw/issues/198334
- **Issue #198050 [P2, 自 2026-11-13]** 已恢复告警的静默 cron 被误判失败。https://github.com/openclaw/openclaw/issues/198050
- **Issue #198388 [P2, 自 2026-11-13]** WebChat 进度回复继承 Telegram 复合 threadId。https://github.com/openclaw/openclaw/issues/198388
- **Issue #198826 [P2, 自 2026-11-14]** `automations` 工具拒绝自身 payload。https://github.com/openclaw/openclaw/issues/198826

**PR 积压**：
- **PR #164734 [OPEN, 自 2026-10-04]** `fix(cli): invalidate Gateway-cached MCP runtimes on mcp reload`，标记 `security-review-required`，已逾 2 个月。https://github.com/openclaw/openclaw/pull/164734
- **PR #187893 [OPEN, 自 2026-10-29]** retained protection / Codex coding lane 提案。https://github.com/openclaw/openclaw/pull/187893
- **PR #198175 [OPEN, 自 2026-11-13, stale]** voice-call 长准备语句导致通话中断，`proof: sufficient` 但 `waiting on maintainer`。https://github.com/openclaw/openclaw/pull/198175
- **PR #227655 [OPEN, waiting on maintainer]** Mistral Vibe 原生 runtime，`proof: sufficient` + `🐚 platinum hermit`，建议优先评审。https://github.com/openclaw/openclaw/pull/227655
- **PR #225456 [OPEN, waiting on author]** cron 失败告警与报告同处。https://github.com/openclaw/openclaw/pull/225456

---

**数据说明**：本文所有事实均来自所提供 GitHub 数据快照；PR 评论数字段在源数据中为 `undefined`，故未列具体评论数。链接使用 `openclaw/openclaw` 仓库路径格式（源数据为编号形式）。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析报告

**数据窗口：2026-12-20（单日快照）**

---

## 1. 生态全景

个人 AI 助手/自主智能体开源生态已进入"**规模化运维期**"，而非早期功能扩张期。头部项目 OpenClaw（451 Issue 更新 / 500 PR 更新）与 ZeroClaw（42 / 50）今日的主要工作是把关闭量做到高于新增量——ZeroClaw 关闭 28 条 Issue、OpenClaw 关闭 198 条，讨论焦点从"要什么功能"转向"在真实部署下不崩、不丢消息、不烧钱"。生态内部已出现明显分层：OpenClaw 承载最大规模的长尾生产反馈，Hermes Agent、CoPaw、NanoBot 走"高响应、小步快修"路线，Moltis 在 iOS/本地虚拟化上做产品化跃迁，而 PicoClaw、LobsterAI、NanoClaw 及 NullClaw/IronClaw/TinyClaw/ZeptoClaw 等同日处于低频或零活动。最一致的横向信号是：**多渠道消息网关 + 长时运行 + 受限资源**已成为该品类的默认使用方式，可靠性与可观测性取代能力清单成为竞争焦点。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新开/活跃 · 关闭） | PR 更新（待合并 · 合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 451（253 · 198） | 500（269 · 231） | 无 | 高活跃、稳定性承压；4 个 P0 曾 OPEN，今日关闭 3 个 P0；仍有 1 个 P0（#146791）逾期 3 个月无 fix PR |
| **Hermes Agent** | 50（48 · 2） | 50（45 · 5） | **3 个**（v1.0.8 + 2 canary） | 发版活跃但合入瓶颈；PR 关闭率仅 10%，v1.0.8 打包 416 个 PR 却推迟说明至 v1.1.0，可追溯性不足 |
| **ZeroClaw** | 42（14 · 28） | 50（42 · 8） | 无（v0.9.1 收尾中） | 收敛优于扩张；关闭量 2 倍于新增；解除 CI 死锁（#12320）与退役 Lucid 后端（#9644）两项关键阻塞 |
| **Moltis** | 1（1 · 0） | 27（1 · 26） | 无 | 批量合入、质量良好；虚拟 Mac 访客链路（#1372–#1383）与 iOS 产品化（#1404/#1406/#1407）形成闭环 |
| **CoPaw** | 10（8 · 2） | 6（5 · 1） | 无 | 高响应、小步快修；3 个 Bug 当日配 fix PR（#9380/#9381/#9383）；大型 PR #9165（XXXL）挂 11 天，PR #8804 挂 32 天 |
| **NanoBot** | 24（8 · 16） | 13（4 · 9） | 无 | 关闭率 67%，健康；单人（yakumo-hx）密集审计 + 快速修复；**Issue 与 PR 无交叉引用**，可追溯性弱 |
| **NanoClaw** | 0 | 3（2 · 1） | 无 | 稳态维护日；无缺陷修复、无版本产出；数据域名 `nanocoai/nanoclaw` 与 `qwibitai/nanoclaw` 不一致，评论区缺失 |
| **LobsterAI** | 2（2 · 0 关闭） | 1（1 · 0） | 无 | 低活跃、问题集中；2 个新 Bug 均无 fix PR；安全类 PR #3122 已 stale 30 天 |
| **PicoClaw** | 0 | 1（0 · 1，stale） | 无 | 近乎停滞；唯一更新为 stale 清理（#3485 MiniMax-M4 支持被关闭），净推进为 0 |
| **NullClaw / IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | 无 | 过去 24 小时无活动 |

*注：OpenClaw PR 评论数字段在源数据中为 `undefined`，NanoClaw 同理；CoPaw 部分 PR 合并状态字段缺失。*

---

## 3. OpenClaw 在生态中的定位

**规模差距是数量级的。** OpenClaw 单日 451 条 Issue 更新 / 500 条 PR 更新，是第二名 Hermes Agent（50 / 50）的 9–10 倍，是 ZeroClaw（42 / 50）的 10 倍以上，是 CoPaw、NanoBot 的 45 倍以上。其单日关闭 198 条 Issue 的吞吐量超过除 Hermes Agent 外所有项目单日 Issue 更新总和。今日 6 条合并/关闭的 PR 以测试加固为主（`fix(qa)` / `fix(tooling)` / `fix(providers)`），大量由 roboclaw-bot 提交——这反映项目已建立自动化回归防线，进入"为大版本发布建防线"的阶段，而非依靠人工逐条评审。

**技术路线差异：**
- **OpenClaw** 是唯一出现"**自指型 agent 信任问题**"集群的项目（#209231、#228483、#228500），核心矛盾是系统提示引导 agent 去读 docs.openclaw.ai（服务 main 分支）或本地路径，而实际版本不匹配、沙箱拒绝访问。这是 agent 深度自我文档化 + 强沙箱化的必然产物，也是其他项目尚未暴露的问题面。
- **OpenClaw 强调多 agent 协作与跨渠道网关**：Telegram、WhatsApp、Slack、Nextcloud Talk、WebChat、voice-call、cron 全部在同一个 runtime 内，代价是单点故障面极广（今日 P2 列表中 12 条跨渠道状态问题）。
- **对照组**：NanoBot 主打 9 个渠道适配（WeCom/Email/Matrix/Telegram/QQ/WhatsApp/Feishu/Mattermost）的健壮性；ZeroClaw 走向"多租户、最小权限、可审计的 agent 平台"；Moltis 则押注 iOS 端 + macOS 虚拟化工作流；Hermes Agent 押注跨端语音（GPT-Live）与多路本地 profile。

**社区规模对比的关键观察：** OpenClaw 的热点评论量为 23–35 条且附带具体复现数据（231,865 事件会话 19–25 秒、~864 MiB 语料永不完成 vs ~205 MiB 仅 1.6 分钟、升级停机 19 分钟），用户群体中已出现"在生产副本上预演每次升级"的成熟运维者（JoernHoppe）、以及给出 Node 24.22.1 / 单 CPU / 无 swap 的签名式复现者（vincentkoc）。相比之下 Hermes Agent 最高评论 23 条（桌面壳 tracker）、ZeroClaw 最高 8 条（凭证作用域）、NanoBot 最高 3 条、Moltis/LobsterAI 为 0–1 条。**OpenClaw 用户的技术深度与运维成熟度目前无同类可比。**

---

## 4. 共同关注的技术方向

### ① Prompt 缓存失效 / 前缀破坏 —— 唯一跨 2 个头部项目独立报告的问题
- **OpenClaw**：#198373（assistant tool-call id 重新生成，OpenAI 兼容路由下 cache read 跌至 ~1%，标 regression）、#209249（轮次中上下文维护重序列化 tool-call 块）、#155868（agent 触发运行使用缩减工具集导致热会话全量 miss）
- **ZeroClaw**：#11703（`mcp.deferred_loading=true` 时 `tool_search` 激活延迟工具改变系统提示词，击穿缓存）
- **价值**：这是重度用户最敏感的直接 API 成本指标，两家独立发现说明"动态工具集 / 动态上下文"与"append-only 前缀缓存"本质上冲突，需要架构级解法（缓存友好的工具集快照 + 显式失效语义）。

### ② 失败被记录为成功（静默失效）—— 跨 3 个项目的观测性缺陷
- **NanoBot**：4 条 Bug 同模式（#7353 WhatsApp 超限附件未发送却记 `sent`、#7359 Matrix 房间拒收仍记已发送、#7354 Bedrock 失败工具调用标 `toolResult` + `status:"success"`、#7358 tool call ID 复用导致结果丢失）
- **ZeroClaw**：#10782（channel 回复意图预检丢弃 LLM usage，分类器成本从未记录）
- **OpenClaw**：#198050（已恢复告警的静默 cron 被误判失败并重复上报）、#195256（去重后 usage footer 仍作为独立消息发出）
- **其他**：NanoBot PR #6533 修复 DeepSeek `insufficient_system_resource`/`aborted` 被当作正常完成，致不完整答案保存为正式回复；Hermes Agent #171167（GPT-Live 声称开工但任务从未到达会话）
- **价值**：agent 的"自述状态"与"真实系统状态"之间存在系统性落差，是所有长期运行 agent 的核心可信度问题。

### ③ 会话/资源标识符缺少唯一性维度（缓存键设计缺陷）
- **NanoBot**：#7372（Feishu 同名文件互覆）、#7374（WeCom 同名文件落到同一路径）、#7373（QQ 同名附件共用 `.part`）、#7356（WeCom 出站回复错绑最新缓存帧）——4 条同一根因家族
- **OpenClaw**：#198388（WebChat 进度 `message.send` 继承 Telegram DM-topic 复合 threadId）
- **Hermes Agent**：#173608（本地会话缓存策略与 receipt 失同步）
- **价值**：按"会话 id / 文件名"而非"唯一 id + 版本"做索引，在用户做版本对比这一合理用法下直接产生数据错误。

### ④ 升级即事故（迁移与状态兼容性）
- **OpenClaw**：#181662（`npm update` 停机约 19 分钟且逐版本增长）、#211218（升级后 live SQLite schema 落后缺列）、#198334（Doctor 收尾阶段更新修复失败）、#196210（`doctor --fix --non-interactive` 报失败且不退出，`impact:crash-loop`）、#144739（旧版本运行于新 schema 候选态）
- **Hermes Agent**：#138672（macOS `hermes update` 通过 `git cat-file --batch` 管道死锁，0% CPU 永久挂起，超时机制不生效，积压 67 天）；对应社区已提出 PR #173412（只读 saved-state 兼容性预检 + 不安全则阻断更新）
- **ZeroClaw**：#8800（Windows 端口残留致新 daemon 无法启动）
- **价值**：升级路径断裂是最能摧毁自部署用户信任的失效模式，且两家头部项目都未解决。

### ⑤ 受限资源与规模化的有界处理缺失
- **OpenClaw**：#192547（1 GiB cgroup / ARM64 上 Gateway 就绪但首次模型响应前 OOM）、#185111（大会话先全量扫描 transcript 再套限额，单次 19–25 秒）、#196505（~864 MiB 语料下 `memory index --force` 以 `worker task capacity reached` 中止而非重试）、#211588（agent 运行期插件加载在主线程同步复制/哈希全部依赖，2.5–11.7 秒停顿）
- **Hermes Agent**：#173568（本地 ollama 全新会话即被 `context_overflow` 预检拦截）、#147660（`hermes-session-reset-policy` 对 `source=gui` 会话永不触发，致 compaction 循环）
- **价值**：缺少增量/有界处理是"规模化即性能坍缩"的直接原因。

### ⑥ 工具调用 / 策略可控性（审批、拦截、作用域）
- **ZeroClaw**：#12373（只写式 WebUI 凭证 + 作用域密钥引用，8 条评论为今日全生态最高技术讨论）驱动 6 个配套 PR（#12408/#12481/#12482/#12490/#12596/#12659），覆盖 OpenBao 与外部云 vault 供给、作用域 Authorization Token、浏览器用户名密码与 TOTP 独立作用域、SSH 密码/TOTP 绑定 vault 授予
- **OpenClaw**：#133296（`secrets configure` 未保留 auth-profile 候选来源，共享引用被路由到 agent 专属存储，标 `needs-security-review`）；#116052（MCP OAuth 预注册客户端，3 👍 为今日项目内最高）
- **NanoBot**：#7477/#7478（AgentHook 只能观察不能阻断，用户同时在多会话中执行不同工具权限策略；同一诉求被提交两次）
- **CoPaw**：#9165（单会话内切换内置 agent / Codex / Claude Code Harness，XXXL）
- **价值**：权限模型缺位已成为多会话场景的硬阻断；ZeroClaw 已形成"issue 提纲 + PR 分片"的成熟推进模式，是生态内该方向最前线的项目。

### ⑦ 消息投递可靠性（"常驻网关"是底线）
- **OpenClaw**：#50093（WhatsApp 断线窗口群消息永不投递，P1，积压 9 个月，含 `needs-live-repro` + `needs-product-decision`）、#209231 相关多处 message-loss
- **ZeroClaw**：#11553（Signal 转发文件与其附带评论被拆成两条，请求按渠道 debounce + 保留附件的批量合并）、#11608（Telegram 监听器被单个"黑洞"HTTP 请求永久卡死，无请求超时）
- **NanoBot**：#7357（Telegram 流式长回复最终编辑返回 "Message is not modified" 时丢失首块之后全部内容）、#7378（Matrix 登录失败后 channel status 仍为 `running` 但无 sync task）
- **价值**：用户把 agent 当作常驻消息网关，投递语义是产品底线而非优化项。

### ⑧ Agent 自我文档 / 提示词即产品
- **OpenClaw**：#209231（docs 站点服务 main 而非安装版本）、#228483（`tools.fs.workspaceOnly` agent 被指示读其 read 工具拒绝的本地路径）、#228500（沙箱只挂载 skills 未挂载 docs，agent 读不到已安装文档）——三条同日活跃形成集群
- **Hermes Agent**：#145386（`browser_exec` pinned quick-reference 只讲 `new_tab` 从不提 `close_tab()`，导致标签页与内存持续累积，标签仅 `type/docs`，54 天未处理）
- **ZeroClaw**：#9940（turn-context 引导 agent 使用无法解析的 cron 投递通道名，P1、`status:accepted` 但自 8 月仍 OPEN）
- **价值**：提示词/工具文档的质量直接决定 agent 行为正确性，且这类修复成本极低却长期滞留在低优先级队列。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | Moltis | CoPaw | NanoBot |
|---|---|---|---|---|---|---|
| **功能侧重** | 全渠道常驻网关 + 多 agent 协作 | 跨端应用（Desktop/Store/Android/iOS）+ 语音 | 多租户平台化 + 凭证/权限治理 | iOS 产品化 + 本地虚拟化 | 多执行后端（Codex / Claude Code / 内置） | 9 渠道适配健壮性 + WebUI |
| **目标用户** | 成熟运维的长期自托管者（生产副本预演升级） | 桌面重度多 profile 用户、移动端自托管者 | 团队/多租户场景，需最小权限与审计 | 移动端与本地零配置用户 | 需要多 agent 编排的个人/技术用户 | 多渠道消息自动化用户（邮件/协同） |
| **技术架构特征** | 单一 runtime 内覆盖渠道/cron/voice/sandbox；Gateway 为中心 | 会话状态机（`state.db`、`publish_local_session`、receipt 同步）+ 插件上下文注入 | 密钥后端 + 作用域凭证授予 + 工具权限 UI 与服务端强制契约 | Apple silicon Virtualization.framework 监督进程，访客绑定 WebSocket 会话 | ReMe 记忆子系统 + 决策压缩 + Harness 抽象 | provider/渠道双适配层 |
| **今日主线** | 质量与稳定性收敛（3 个 P0 关闭 + 测试加固 PR 洪流） | 416 PR 集中发版 + 桌面壳回归 | CI/后端阻塞解除 + 凭证分片推进 | 虚拟 Mac 访客全链路合入 + iOS Connect 重设计 | 稳定性小步快修 + 记忆架构提案 | 渠道层消息语义正确性 |
| **治理/安全信号** | `needs-security-review`（#116052、PR #164734） | OAuth provider 健康通知 PR #173111 | 最激进：6 个凭证 PR、`risk:high` 密集、Landlock 检测缺陷 #13382 | CodeQL 批量修复 #1353（13 天关闭） | — | 未见安全类议题 |
| **可追溯性** | 高（P0/P1/P2 分级 + 标签完备） | 中高（HADESK/HACORE 编号、issues 交叉引用存在） | 中高（`priority` / `risk` / `size` 标签体系完备） | 中（PR 堆叠分支依赖，评审记录少） | 中（PR 合并状态字段缺失） | **弱**（16 条关闭 Bug 无一关联 fix PR） |

**关键架构分岔：**
- **"单 runtime 全渠道"（OpenClaw）**：能力广度最大化，代价是故障面最大化（今日 P2 列表几乎覆盖所有渠道与子系统）。
- **"平台化 + 权限治理"（ZeroClaw）**：押注 agent 从单机工具演进为团队基础设施，是唯一形成"issue 提纲 → 6 个分片 PR 同日推进"成熟模式的项目。
- **"端侧产品化"（Moltis / Hermes Agent）**：Moltis 用签名 supervisor + 访客会话绑定 + 人工接管登录构成完整闭环，Apple silicon 专属；Hermes Agent 覆盖面更广（Desktop/Docker/Store/Cloud）但合入吞吐落后（45 待合并 vs 5 关闭）。
- **"执行层抽象"（CoPaw）**：把 Harness 抽象出来（内置 / Codex / Claude Code 可切），路线最接近"agent 运行时编排层"。

---

## 6. 社区热度与成熟度

**第一层：大规模生产反馈 + 质量巩固（OpenClaw）**
451 Issue / 500 PR / 当日关闭 198 Issue + 231 PR。特征是 PR 内容以测试加固为主、无大型功能合入，同时仍有 4 个 P0 历史存量，#146791（iOS APNs 注册从未发布）已逾期 3 个月且 `clawsweeper:no-new-fix-pr`。**成熟度最高，但稳定性承压，属"规模驱动的质量攻坚期"。**

**第二层：高迭代 + 明确路线图（Hermes Agent / ZeroClaw / Moltis）**
- Hermes Agent：3 个 Release、416 PR 打包，但 PR 合入率 10%，`#163051` 桌面壳 tracker 23 条评论形成"合入瓶颈 ↔ 回归堆积"的负反馈环。
- ZeroClaw：关闭量大于新增量（28 vs 14），今日解除 CI 死锁与退役高危后端，是唯一在"质量 + 治理"两条线同时推进的项目；42 条待合并 PR 中大量 `size:XL` + `risk:high`，评审吞吐是下一个瓶颈。
- Moltis：26 条 PR 批量关闭形成虚拟 Mac 闭环，v2 roadmap 支柱落地；无 Issue 讨论（评论/点赞全 0），社区互动最弱但执行效率最高。

**第三层：高响应小步快修（NanoBot / CoPaw）**
- NanoBot：67% 关闭率，单人密集审计 + 快速修复的健康闭环，但讨论热度极低（最高 3 条评论）、Issue-PR 无交叉引用，**成熟度被流程规范拖累**。
- CoPaw：3 个 Bug 当日配 fix PR，响应速度最优；但长期积压明确（#8882 记忆归档 26 天、PR #8804 性能 32 天、PR #9165 XXXL 11 天），评审带宽是短板。

**第四层：低活跃 / 待观察（NanoClaw / LobsterAI / PicoClaw）**
- NanoClaw：稳态维护日，3 条 PR 均为功能增量，无缺陷修复；数据字段缺失（评论 `undefined`）与仓库名不一致影响分析可靠性。
- LobsterAI：2 个新 Bug（Windows 托盘空闲占用 2.3 核持续 22 小时、重启后运行模式无法切换）均无 fix PR；安全类 PR #3122 已 stale 30 天，涉及凭据泄露防护长期悬置，**响应时延需关注**。
- PicoClaw：唯一更新为 stale 关闭（#3485 MiniMax-M4 支持），净推进为 0。**频繁 stale 关闭会使带明确问题描述的增强 PR 失去记录，长期损伤贡献者意愿。**

**第五层：零活动** — NullClaw、IronClaw、TinyClaw、ZeptoClaw 过去 24 小时无活动，无法从本日快照判断其状态（可能为低频维护或已停滞）。

---

## 7. 值得关注的趋势信号

**① Prompt 缓存的架构冲突已公开化，需要产品级而非补丁级解法。**
OpenClaw 与 ZeroClaw 独立报告同类问题（#198373、#209249、#155868 / #11703），根因都是"动态上下文/动态工具集"与"append-only 前缀缓存"的结构性冲突。OpenClaw 用户实测 cache read 跌至 ~1%，用户（含 DeepSeek via ProxyAPI 路由）直接以 API 成本为敏感指标投诉。**对其他项目的参考价值**：任何做延迟工具加载、缩减工具集、轮次中上下文维护的设计，都必须显式定义缓存失效语义，否则成本会随工具生态扩张线性恶化。

**② "失败冒充成功"是本日最高频的用户不满，指向 agent 可观测性的系统缺陷。**
NanoBot 4 条、ZeroClaw 1 条、OpenClaw 2 条、Hermes Agent 1 条，其特征是外部 state 与真实投递结果脱钩（记 `sent` 却未发送、标 `success` 却调用失败、声称开工却未交付任务）。**参考价值**：agent 自身的工具返回值不足以为系统状态背书；需要在 provider/渠道层建立独立的结果审计通道，才能让用户（和上层策略）判断真实执行结果。

**③ 权限模型从"能做什么"转向"以什么身份、在什么作用域下做"。**
ZeroClaw 是最清晰的前沿：只写式凭证（WebUI 不可读回明文）+ 按工具/按认证类型（密码 vs TOTP）独立作用域 + OpenBao/外部云 vault 供给 + 共享 auth-profile 来源保留（OpenClaw #133296 同向诉求）+ AgentHook 阻断能力（NanoBot #7477）。用户场景明确为"团队想让 agent 访问邮件 CLI、浏览器登录、SSH 目标，但不愿给一把万能钥匙"。**参考价值**：单纯的 tool allowlist 已不足，最小权限、作用域凭证与用户可理解的授权 UI 是下一代门槛。

**④ 升级与状态兼容性是最具破坏性的失效模式，且尚无行业标准做法。**
OpenClaw 五条升级相关 Issue 并存（停机 19 分钟、schema 缺列、Doctor 失败不退出、收尾阶段失败、旧版本跑新 schema），Hermes Agent 的 `hermes update` 管道死锁积压 67 天，ZeroClaw 的 Windows 端口残留致 daemon 无法重启。同时 Hermes Agent 社区已自发提出 PR #173412（只读 saved-state 预检 + 不安全则阻断更新）——**这是生态内首次出现的"升级前兼容性预检"提案**，值得其他项目跟踪。**参考价值**：自部署 agent 持有大量持久化状态（会话、凭证、记忆、cron），升级可逆性与预检能力应被视为一等公民。

**⑤ "常驻消息网关"语义推动投递可靠性成为底线要求。**
断线补发（OpenClaw #50093 积压 9 个月）、黑洞请求致监听器永久卡死（ZeroClaw #11608）、流式编辑失败丢后续分块（NanoBot #7357）、channel status 显示 running 但无 sync task（NanoBot #7378）、碎片化入站消息的按渠道 debounce 合并（ZeroClaw #11553，`status:accepted`）。**参考价值**：投递语义（至少一次 / 去重 / 顺序 / 重试退避）需要显式建模，而非由各渠道适配层隐式决定；缺少统一语义会在多轮对话中表现为"引用归属错误"（NanoBot #7356/#7355，WeCom/Email 两例）。

**⑥ 有界/增量处理是规模化 deploy 的公共欠账。**
大 transcript 扫描 19–25 秒（#185111，35 条评论为今日全生态最高）、1 GiB cgroup 下首次模型响应前 OOM（#192547）、~864 MiB 语料内存索引永不完成（#196505）、主线程同步加载插件 2.5–11.7 秒（#211588）、gateway 启动内存过载。**参考价值**：长时运行 + 受限主机（ARM64、低内存 cgroup、无 swap）已是真实部署形态，任何 O(n) 全量扫描或全依赖闭包哈希都会成为事故点。

**⑦ 单会话内多执行后端成为新竞争维度。**
CoPaw #9165（内置 agent / Codex / Claude Code 可切，XXXL，挂 11 天）、OpenClaw PR #227655（Mistral Vibe 原生 runtime，`proof: sufficient` + `platinum hermit`，今日唯一高评级新功能 PR）、PR #228801（ACP 编码会话引入独立 Throng 验收，`merge-risk: 🚨 compatibility`）。**参考价值**：agent 正在从"单一运行时"演化为"运行时编排层"，Harness 抽象与验收/证明机制（proof）将成为差异化点；但大体积 PR 的评审带宽已成为生态共性瓶颈。

**⑧ 治理性需求（可审计、可回滚）开始与功能需求同权。**
ZeroClaw #3672（工作区文件与内存变更历史，`risk:high`，自 2026-03 积压 9 个月，背景是项目主动鼓励 agent 自我修改 `AGENTS.md` 等文件）、CoPaw #8882（README 承诺 "Never forgets" 与用户"老忘事、旧条目越堆越多"的体感落差，提案用引用计数归档替代删除，7 条评论）、CoPaw #9368（wechat 插件鉴权失效后 25 req/s 空转且不触发重认证，用户无自恢复路径）。**参考价值**：当 agent 被赋予自我修改能力与长期记忆，审计/回滚/引用计数等状态治理能力必须同步具备，否则"记忆"会成为既不可信也不可清理的负债。

**⑨ 流程规范是隐藏的生态短板。**
本日多个项目暴露同类问题：NanoBot 16 条关闭 Bug 无 fix PR 关联、PR #6688 以 `conflict` 关闭但缺陷可能仍在；NanoClaw 评论字段 `undefined` 且仓库域名不一致；CoPaw PR 合并状态字段缺失；Hermes Agent v1.0.8 打包 416 PR 却推迟说明至 v1.1.0。**参考价值**：外部观察者与后续维护者都依赖 Issue↔PR 交叉引用与发版说明；这些"非代码"投入直接决定社区审计能力与贡献者留存。

---

*数据说明：本报告全部结论基于 2026-12-20 各项目 GitHub 数据快照。OpenClaw、NanoClaw 的 PR 评论数字段在源数据中为 `undefined`，CoPaw 部分 PR 合并状态字段缺失，故相关排序与合并判定受限。NanoClaw 源数据仓库域名（`nanocoai/nanoclaw`）与项目标识（`qwibitai/nanoclaw`）不一致，CoPaw 源数据链接以 `agentscope-ai/QwenPaw` 形式呈现，均按原文保留并已标注。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-20

## 1. 今日速览

过去 24 小时 NanoBot 活跃度处于**高位**：Issues 更新 24 条（新开/活跃 8，关闭 16），PR 更新 13 条（待合并 4，已合并/关闭 9），无新版本发布。今日的绝对主线是**多渠道适配层（Channel）的健壮性修复**——WeCom、Email、Matrix、Telegram、QQ、WhatsApp、Feishu、Mattermost 均有 Bug 关闭，且绝大多数由同一位报告者 yakumo-hx 集中提交并解决，呈现出"密集审计 + 快速修复"的健康闭环。与此同时，WebUI 侧有 5 个前端修复 PR 在今日收尾，说明维护重心正从核心运行时向交互层扩散。唯一值得注意的结构性缺口是：**几乎所有 Bug 修复都未附带显式标注的单独 fix PR**，修复路径主要依赖 PR 摘要而非 Issue 关联，外部观察者难以追溯。综合判断：项目响应速度快、社区反馈通道通畅，但 Issue 与 PR 的交叉引用规范仍有较大提升空间。

## 2. 版本发布

无新版本发布，本日不适用。

## 3. 项目进展

今日合并/关闭方向主要分成四类：

**A. 渠道层消息语义正确性（高价值修复）**
- [PR #6533](https://github.com/HKUDS/nanobot/pull/6533) `fix(providers): report DeepSeek generation interruptions` — DeepSeek Chat Completions 的 `insufficient_system_resource` / `aborted` 中断此前被当作正常完成，导致不完整答案被保存为正式回复。修复后显式上报中断。这是本日**对回答可信度影响最大的一项**，横跨 10 月底至今日才收尾，修复周期约 51 天。
- [PR #6688](https://github.com/HKUDS/nanobot/pull/6688) `fix(goal): block goals after terminal execution failures` — 目标在模型用尽恢复尝试后仍显示为 active，部分答案掩盖了失败。修复将终止失败原因与展示文本分离。此 PR 标记 `conflict`，最终以关闭处置，**建议维护者确认是否被其他提交覆盖**。
- [PR #7471](https://github.com/HKUDS/nanobot/pull/7471) `fix(web): allow DeepSeek search queries up to 10,000 characters` — 解除此前 128 字符的本地硬限制，对齐 DeepSeek 官方 API 上限。此前带多关键词与 `site:` 过滤的组合查询会被静默拒绝。

**B. WebUI 交互稳定性（5 个 PR 同批推进）**
- [PR #7481](https://github.com/HKUDS/nanobot/pull/7481) — 修复从 New topic 页发送首条消息时输入框跳到底部（`attached` 响应过快打断 Chromium 过渡动画）。
- [PR #7480](https://github.com/HKUDS/nanobot/pull/7480) — 修复刚保存的会话 30 分钟后从 Active topics 消失的问题；现在用户发送后即开始 8 小时活跃窗口。
- [PR #7479](https://github.com/HKUDS/nanobot/pull/7479) — 治理 CI 测试抖动：四个 gallery 交互共用 5s 用例、实测 5,170ms；主分支此前为 1,688/1,689 通过。
- [PR #7472](https://github.com/HKUDS/nanobot/pull/7472) — 竖屏下 Sunset 主题与 Topics 展开的视觉/动画打磨。
- [PR #7465](https://github.com/HKUDS/nanobot/pull/7465)、[PR #7468](https://github.com/HKUDS/nanobot/pull/7468) — 归档行操作按钮遮挡标签、图标菜单点击时跳动一像素的定位问题。

整体向前推进量评估：**中等偏上**。核心代理可信度（PR #6533/#6688）与 WebUI 稳定性同时收敛，但功能层新增有限（仅 PR #7471 的可搜索长度放松属于能力扩展）。

## 4. 社区热点

今日无任何评论数超过 3 条或获得 👍 的讨论，社区互动呈"**单人密集报告、他人低参与**"形态。按热度排序：

| 排名 | 条目 | 评论 | 链接 |
|---|---|---|---|
| 1 | #7356 [OPEN] WeCom 回复错绑最新缓存消息 | 3 | [Issue #7356](https://github.com/HKUDS/nanobot/issues/7356) |
| 2 | #7355 [CLOSED] Email 回复引用指向同批次第二封信 | 2 | [Issue #7355](https://github.com/HKUDS/nanobot/issues/7355) |
| 3 | #7354 [CLOSED] Bedrock 失败工具调用被标为 success | 2 | [Issue #7354](https://github.com/HKUDS/nanobot/issues/7354) |
| 4 | #7358 [CLOSED] 同轮内工具调用 ID 复用导致结果丢失 | 2 | [Issue #7358](https://github.com/HKUDS/nanobot/issues/7358) |
| 5 | #7478 / #7477 AgentHook 拒批工具调用（重复提交） | 1 / 0 | [Issue #7478](https://github.com/HKUDS/nanobot/issues/7478) · [Issue #7477](https://github.com/HKUDS/nanobot/issues/7477) |

**诉求分析：**
- **#7356（唯一仍 OPEN 的高评论 Bug）**：WeCom 按 `chat_id` 缓存入站消息帧并覆盖，出站消息仅按会话挑选帧，导致用户先发 a 后发 b 时，对 a 的回复被挂到 b 上。**这是本日优先级最高的未关闭问题**，影响多轮对话中的引用正确性，且同类"仅按会话/名称索引导致串档"的模式在 #7372/#7374 中重复出现，指向一个系统性的缓存键设计缺陷。
- **#7354 与 #7358** 组合起来指向同一类风险：**工具调用结果的可信状态在跨 provider/跨响应转换中丢失**。失败被冒充成功，或结果被错误丢弃，两者都会让代理"以为自己成功了"。
- **#7477/#7478 AgentHook 拒批能力**：由 West-support 提出，用户同时运行多个会话且各会话策略不同（有的可自由调工具、有的只能回答、少数敏感工具需拦截），当前 AgentHook 只能观察不能阻断。同一诉求在今日**被提交两次**（#7478 已关、#7477 仍开），建议维护者合并去重。

## 5. Bug 与稳定性

按严重程度分级（本日所有 Bug 均由 yakumo-hx 提交，且**均无显式关联的 fix PR** 标注）：

### 严重（数据/结果错误、可由外部触发导致代理行为错误）
| Issue | 问题 | 状态 | 链接 |
|---|---|---|---|
| #7354 | Bedrock 工具调用失败却以 `toolResult` + `status: "success"` 回传模型，代理会基于错误前提继续推理 | CLOSED | [Issue #7354](https://github.com/HKUDS/nanobot/issues/7354) |
| #7358 | provider 在同一轮内复用 tool call ID（如每次响应从 `call_0` 起），导致工具结果被丢弃 | CLOSED | [Issue #7358](https://github.com/HKUDS/nanobot/issues/7358) |
| #7373 | QQ 两个同名附件并发下载共用 `report.csv.part`，第一条消息拿到第二个文件、第二条什么都拿不到 | CLOSED | [Issue #7373](https://github.com/HKUDS/nanobot/issues/7373) |
| #7372 | Feishu 富文本中两个同名文件互相覆盖，两条消息都指向较新版本 | **OPEN** | [Issue #7372](https://github.com/HKUDS/nanobot/issues/7372) |
| #7374 | WeCom 先后发送同名文件，两条入站消息落到同一本地路径 | **OPEN** | [Issue #7374](https://github.com/HKUDS/nanobot/issues/7374) |
| #7356 | WeCom 出站回复错绑到最新缓存帧，回复归属错误 | **OPEN** | [Issue #7356](https://github.com/HKUDS/nanobot/issues/7356) |

> ⚠️ 注：#7372/#7374/#7356 三条 OPEN 问题属于**同一根因家族**（按会话或文件名做缓存键，缺少唯一性/版本维度），建议以统一方案一并修复，而非逐渠道修补。

### 中等（功能静默失效、状态机错误）
| Issue | 问题 | 状态 | 链接 |
|---|---|---|---|
| #7353 | WhatsApp 定时消息仅含超限附件时未发送，却记为 `sent` 并清空 payload | CLOSED | [Issue #7353](https://github.com/HKUDS/nanobot/issues/7353) |
| #7359 | Matrix 附件-only 投递在房间拒收 file event 时仍记为已发送 | CLOSED | [Issue #7359](https://github.com/HKUDS/nanobot/issues/7359) |
| #7378 | Matrix 密码登录失败后 channel status 仍为 `running`，但无 sync task，机器人静默不工作 | CLOSED | [Issue #7378](https://github.com/HKUDS/nanobot/issues/7378) |
| #7377 | 网关重启后，已 claim 但从未启动的本地触发被标记为 failed（队列一次 claim 20 条） | CLOSED | [Issue #7377](https://github.com/HKUDS/nanobot/issues/7377) |
| #7375 | `postAction: "move"` 批次中首个 MOVE 失败，批次内其余消息永不移动 | CLOSED | [Issue #7375](https://github.com/HKUDS/nanobot/issues/7375) |
| #7357 | Telegram 流式长回复在最终编辑返回 "Message is not modified" 时丢失首个分块之后全部内容 | CLOSED | [Issue #7357](https://github.com/HKUDS/nanobot/issues/7357) |
| #7355 | 同一发送者两封邮件同批到达，回复 A 的 `In-Reply-To`/`References` 指向 B，邮件客户端串线程 | CLOSED | [Issue #7355](https://github.com/HKUDS/nanobot/issues/7355) |

### 轻微（命令识别、配置校验）
| Issue | 问题 | 状态 | 链接 |
|---|---|---|---|
| #7379 | Mattermost 已有回复的线程中首次 `@bot /trigger` 被当普通消息处理，需重发一次才生效 | CLOSED | [Issue #7379](https://github.com/HKUDS/nanobot/issues/7379) |
| #7376 | Email 配置校验在 `postAction="move"` 且 `postActionMoveMailbox` 为空时报 `can_enable: true`，启用后启动失败 | CLOSED | [Issue #7376](https://github.com/HKUDS/nanobot/issues/7376) |
| #7476 | Telegram 私聊开启 topics 时，typing 指示器出现在主对话框而非当前话题（`send_chat_action` 未传 `message_thread_id`） | OPEN | [Issue #7476](https://github.com/HKUDS/nanobot/issues/7476) |

**稳定性趋势判断**：16 条关闭 / 24 条更新 = **67% 关闭率**，处理吞吐健康。但需关注模式：**多达 4 条 Bug 的共同特征是"失败被记录为成功"**（#7353、#7359、#7354、#7358），这是投递与工具链观测性的系统性弱点，仅修单个渠道无法根治。

## 6. 功能请求与路线图信号

| 请求 | 内容 | 相关 PR | 纳入下一版本可能性 |
|---|---|---|---|
| **AgentHook 拒批工具调用** [#7477](https://github.com/HKUDS/nanobot/issues/7477) (OPEN) / [#7478](https://github.com/HKUDS/nanobot/issues/7478) (CLOSED) | 让 AgentHook 能拒绝/终止工具调用，实现按会话的策略隔离（自由调工具 / 仅回答 / 敏感工具需拦截） | 未见对应 PR | **中高**。诉求清晰、场景真实（长期运行的个人代理、多会话并发），且 #7478 已被关闭，可能已转入实现讨论 |
| **插件系统：交互页面 + 需审批的后台任务** [PR #7444](https://github.com/HKUDS/nanobot/pull/7444) (OPEN) | 记忆插件需在回复前召回、回合后只保存变更；任务板需自有页面与后端，并在启动后台代理前征询用户 | 自身即 PR | **高**。这是本日唯一 OPEN 的 `feat` 类 PR，若合并将与 #7477 的审批诉求形成天然呼应 |
| **OpenRouter 原生图像生成 API** [PR #5718](https://github.com/HKUDS/nanobot/pull/5718) (OPEN) | OpenRouter 已提供原生 Images API，需接入以保持兼容并暴露更多图像生成能力 | 自身即 PR | **中**。已开放 3 个多月（2026-09-09 起）仍未合并，需评估是否被阻塞 |
| **Telegram 自动话题标题可选模型预设** [#7475](https://github.com/HKUDS/nanobot/issues/7475) (OPEN) | `generate_topic_title` 当前跑在对话主模型上，用于标题摘要属浪费；在 thinking 模型上还易失败 | 未见对应 PR | **中**。改动面小、收益明确，适合作为下一版本的"顺手优化" |
| **桌面托管窗口使用系统通知** [PR #7205](https://github.com/HKUDS/nanobot/pull/7205) (OPEN) | Settings → Notifications 新增 System notifications，使用 app 权限状态而非浏览器权限 | 自身即 PR | **中**。已开放 8 天，与桌面端体验相关 |
| **社区资源指引（第三方 API 试用额度）** [#7469](https://github.com/HKUDS/nanobot/issues/7469) (CLOSED) | 建议在 onboarding 的 Settings → Models 环节补充可选的无偿社区资源指针 | — | **低**。已关闭，属文档/治理类建议 |
| **DeepSeek 搜索查询长度放开** | 128 → 10,000 字符 | [PR #7471](https://github.com/HKUDS/nanobot/pull/7471) ✅ 已合并 | 已落地 |

**路线图信号**：本日需求集中于两条线——**「代理行为可控性」**（#7477 AgentHook 拒批 + PR #7444 后台任务审批）与**「成本/可靠性优化的模型路由」**（#7475 标题用小模型）。结合 PR #6533（DeepSeek 中断上报）与 #6688（终止失败阻断目标），可判断维护者正把重心放在**让代理的失败可被观测、并被策略拦截**上，这与上述需求方向一致。

## 7. 用户反馈摘要

**真实使用场景**
- **长期运行的多会话个人代理**（West-support，#7477/#7478）：用户同时维持多个对话，为每个对话设定不同工具权限——有的允许自由执行，有的仅可回答，少数敏感工具需拦截。现状是"只能观察不能阻断"，说明**权限模型缺位已成为多会话场景的硬阻断**。
- **邮件工作流自动化**（#7355、#7375、#7376）：用户在真实收发邮件投递链路上运行 NanoBot，关心线程归属正确性与 `postAction: move` 批处理的原子性。
- **跨版本文件比对**（#7372、#7374）：用户把同一文件名的两个版本（旧/新 `report.csv`）留在同一对话中要求对比，期望"两条消息各自保留各自的附件"——这是被现有去重/缓存策略破坏的**合理核心用法**。
- **iOS/桌面端 UI 细节**（#7481、#7480、#7472）：用户在竖屏与移动端使用 WebUI，对动画、Active 分组时效、主题视觉敏感。

**不满意点（按出现频次）**
1. **"什么都没发生，但系统说成功了"** —— 失败被记为 `sent`/`success`（#7353、#7359、#7354、#7358），用户无法从外部 state 判断真实投递结果。**这是本日出现 4 次的最高频不满。**
2. **同名资源冲突** —— QQ / Feishu / WeCom 三个渠道的附件按文件名落盘，互相覆盖或串档（#7373、#7372、#7374）。
3. **跨渠道的"首条消息/首次尝试失败、重试才成功"** —— Mattermost `/trigger` 首次无效（#7379）、Telegram 长回复丢失后段（#7357）、Matrix 登录失败后状态仍显示运行中（#7378）。

**满意/认可点**：报告者在多条 Issue 中给出精确到文件与行号的定位（如 #7375 指向 `runtime.py` L248-L279、#7476 指出 `_typing_loop` 未传 `message_thread_id`），并在 PR 中附上 CI 运行链接与测试数据（PR #7479 记录 1,688/1,689 通过与 5,170ms 实测）。**这是对项目代码质量与可审计性的信任表现**，也是维护者高效批量修复的前提。本日无用户对响应速度的负面反馈。

## 8. 待处理积压

**优先级高 — 需立即关注**
1. **[Issue #7356](https://github.com/HKUDS/nanobot/issues/7356)** — 唯一仍 OPEN 且评论最多（3 条）的 Bug。WeCom 回复归属错误，与 OPEN 的 #7372/#7374 同源，建议合并为一个"渠道缓存键唯一性"修复批次。
2. **[Issue #7372](https://github.com/HKUDS/nanobot/issues/7372)** / **[Issue #7374](https://github.com/HKUDS/nanobot/issues/7374)** — Feishu / WeCom 同名附件覆盖，OPEN 状态，均涉及用户数据正确性（对比场景下会读到错误版本）。

**优先级中 — 长期悬挂，建议给出明确结论**
3. **[PR #5718](https://github.com/HKUDS/nanobot/pull/5718)** `feat(provider): support OpenRouter native image generation API` — 自 2026-09-09 开放，今日仍有更新，**已积压约 102 天**。OpenRouter 已切换至原生 Images API，若不合并可能导致图像生成能力与上游服务不兼容。这是本日**积压最久的实质功能 PR**，建议至少给出明确的合并/关闭计划。
4. **[PR #7205](https://github.com/HKUDS/nanobot/pull/7205)** `feat(webui): use system notifications in managed desktop windows` — 开放 8 天，属桌面端体验改进。
5. **[PR #7444](https://github.com/HKUDS/nanobot/pull/7444)** `feat(plugins): support interactive pages and approved background tasks in the gateway` — 开放 2 天，但**它是当前唯一 OPEN 的 `feat` 类 PR，且承载插件生态的关键能力**（交互页面 + 后台任务前置审批），建议优先评审以配合 #7477 的审批诉求。

**流程类提醒（非单条 Issue，但影响项目健康度）**
6. **#7477 / #7478 重复提交** — 同一诉求被提交两次（一开一关），建议维护者合并去重，避免维护者与用户双方重复沟通。
7. **PR #6688 标记 `conflict` 后关闭** — `fix(goal): block goals after terminal execution failures` 是实质缺陷修复，以 conflict 关闭需确认其结论是否已由其他提交覆盖，否则**该 Bug 可能仍然存在**。
8. **Issue 与 PR 缺少交叉引用** — 本日 16 条关闭的 Bug 中，无一在数据中呈现明确的 fix PR 关联，外部观察者与后续维护者难以溯源源码级修复。建议在关闭 Issue 时统一引用 PR 编号。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-20

## 1. 今日速览

Hermes Agent 今日维持高强度活跃：过去 24 小时 Issues 更新 50 条（新开/活跃 48、关闭 2），PR 更新 50 条（待合并 45、已合并/关闭仅 5），并发布 3 个版本（v1.0.8 正式补丁 + 2 个 canary 构建）。v1.0.8 一口气合入了自 v1.0.7 以来的 416 个 PR，覆盖 CLI、桌面端、Microsoft Store、Docker 与 Hermes Cloud，属于"积压集中释放"型发布，但完整策划说明被推迟到 v1.1.0。当前活跃度集中在桌面端重构回归（#152168 后续）与会话/网关状态一致性两类问题上，PR 吞吐明显落后于 Issue 流入（45 待合并 vs 5 关闭），积压压力上升。

## 2. 版本发布

### v1.0.8（正式版，2026-12-19）
链接：https://github.com/NousResearch/hermes-agent/releases

- **内容**：将自 v1.0.7 起合并的 **416 个 PR** 汇总为一个补丁版本，范围涵盖 CLI、桌面应用、Microsoft Store、Docker 分发与 Hermes Cloud。
- **说明文档**：官方明确"完整策划版本说明将在 v1.1.0 中给出"，本版 release notes 仅为汇总性描述，并附 Desktop 下载表（macOS Apple Silicon DMG 等）。
- **破坏性变更 / 迁移注意事项**：所提供材料未列出任何破坏性变更或迁移步骤；因 notes 被推迟至 v1.1.0，建议使用方以 v1.1.0 说明为准再行核对兼容性。
- **风险提示**：416 个 PR 打包进入补丁版且缺乏逐条说明，用户排查回归的难度较高，这与今日大量桌面端回归 Issue 同时出现的情况相符。

### canary.20261220T080916Z-v1.0.8（2026-12-20）
链接：https://github.com/NousResearch/hermes-agent/releases
- 基于 v1.0.8 的当日 canary 构建，提供 Hermes Desktop 下载（macOS Apple Silicon DMG 等），材料未列出具体变更条目。

### canary.20261220T064359Z-v1.0.7（2026-12-20）
链接：https://github.com/NousResearch/hermes-agent/releases
- 基于 v1.0.7 的当日 canary 构建，同样仅提供构建产物下载信息。

## 3. 项目进展

今日已合并/关闭的 PR 仅 **5 条**（占今日 PR 更新的 10%），且所提供材料未展示这 5 条的具体标题与摘要，因此无法逐条归因。可确认的项目推进事实是：

- **v1.0.8 的发版落地**：416 个已合并 PR 完成打包与分发（含 Desktop / Store / Docker / Cloud 渠道），这是今日最大的实际推进量。
- **待合并队列水位高**：45 条 PR 待合并，其中多条为 P2 级修复（见下文），说明修复产能充足但合入环节是瓶颈。

## 4. 社区热点（按评论数/反应数）

| Issue | 评论 | 👍 | 主题 |
|---|---|---|---|
| [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) Desktop redesign tracker | 23 | 4 | 新版桌面壳的 Bug/UX/回归总 tracker |
| [#171167](https://github.com/NousResearch/hermes-agent/issues/171167) iOS GPT-Live 无 agent handoff | 17 | 7 | 手机端语音请求未传到 Hermes 会话 |
| [#119190](https://github.com/NousResearch/hermes-agent/issues/119190) 图片轮次注入上下文被当作"用户原话" | 9 | 0 | 转录污染 / 会话状态风险 |
| [#154823](https://github.com/NousResearch/hermes-agent/issues/154823) `drive_preview` 恒拒绝 | 9 | 0 | 分屏+多路 profile 下内置浏览器不可用 |
| [#138672](https://github.com/NousResearch/hermes-agent/issues/138672) macOS 更新永久挂起 | 9 | 0 | `git cat-file --batch` 管道死锁 |

**分析**：
- **#163051 是今日的"元问题"**：它是针对 #152168（新桌面界面成为默认）之后所有回归的汇总 tracker，评论数最高（23），说明新版桌面壳的体验回归是当前社区最大公约数的痛点，单点修复（如 #173590 分隔条偏移、#169317 聊天列表不稳定、#173482 Retry 闪烁）都挂在同一根因线上。
- **#171167（👍 7，为今日最高反应数）** 指向 iOS 端 GPT-Live 语音链路：能听到指令、声称开始工作，但任务从未到达 Hermes 会话；叠加 #172541（Android GPT-Live 因 `session.input_audio.mute` 缺 frameless 重命名报 `invalid_value`），**GPT-Live 跨端语音接力是目前用户感知最强的新功能短板**。
- **#119190** 属长期悬而未决的状态类 Bug（自 2026-09-22，由 #118911 修复引入），今日仍有 9 条讨论，代表"修复引入新缺陷且长期未收敛"的典型风险面。

## 5. Bug 与稳定性（按严重程度）

### P2 — 会话状态 / 数据风险（建议优先）
- **[#119190](https://github.com/NousResearch/hermes-agent/issues/119190)**（OPEN，2026-09-22）：带图片的轮次把 memory prefetch 与 `pre_llm_call` 插件上下文塞进用户消息 `content`，导致每个转录里"注入内容像用户说的话"。标签含 `sweeper:risk-session-state`。无 Fix PR。
- **[#173608](https://github.com/NousResearch/hermes-agent/issues/173608)**（OPEN，今日新开）：本地会话缓存策略与 receipt 失同步时，Bot Chat 注册表查询卡死在 `storage_unavailable`（`publish_local_session` 拒绝采用而非采纳）。无 Fix PR。
- **[#173476](https://github.com/NousResearch/hermes-agent/issues/173476)**（OPEN，今日新开）：网关重启后 `/model` 无参调用显示 config.yaml 默认值，而实际轮次仍用会话级覆盖 —— 展示与实际行为不一致，易误导用户。无 Fix PR。
- **[#147660](https://github.com/NousResearch/hermes-agent/issues/147660)**（OPEN，2026-11-01）：`hermes-session-reset-policy` 对 dashboard/desktop/mobile（`source=gui`）会话从不触发，应用会话膨胀进入 compaction 循环。无 Fix PR。
- **[#157167](https://github.com/NousResearch/hermes-agent/issues/157167)**（OPEN，2026-11-18）：被 `idle_timeout_seconds` 停掉的 stdio MCP server，其工具会从 Cron 任务中丢失。无 Fix PR。
- **[#173568](https://github.com/NousResearch/hermes-agent/issues/173568)**（OPEN，今日新开）：本地 ollama 自定义 provider 的全新会话即被 `context_overflow` 预检拦截（已声明 `context_length`、工具集最小化）。无 Fix PR。
- **[#173610](https://github.com/NousResearch/hermes-agent/issues/173610)**（OPEN，今日新开）：网关清理压缩会让"已读"会话重新出现未读点，且无新回复。无 Fix PR。

### P2 — 平台 / 网关可用性
- **[#138672](https://github.com/NousResearch/hermes-agent/issues/138672)**（OPEN，2026-10-14）：macOS 上 `hermes update` 在 "Fetching updates..." 后永久挂起（0% CPU），`git cat-file --batch` 子进程管道死锁，超时机制不生效。**无 Fix PR；积压 67 天。**
- **[#148767](https://github.com/NousResearch/hermes-agent/issues/148767)**（OPEN，2026-11-04）：Windows 上候选路径名为 `nul` 时 `complete.path` 在 `ntpath.relpath` 抛 `ValueError`，整条 WS 请求被丢弃，客户端无任何补全响应。无 Fix PR。
- **[#154823](https://github.com/NousResearch/hermes-agent/issues/154823)**（OPEN，2026-11-13）：多路本地 profile + 平铺布局下，`drive_preview` / `annotate_preview` 确定性拒绝（"只在用户正在看的会话中操作"），内置浏览器实际不可用。无 Fix PR。

### P2 — 客户端交互（新版桌面壳回归）
- **[#173590](https://github.com/NousResearch/hermes-agent/issues/173590)**（OPEN，今日新开）：开关内置 Browser 后右侧面板分隔条位置漂移。无 Fix PR（关联 #170971）。
- **[#169317](https://github.com/NousResearch/hermes-agent/issues/169317)**（OPEN，2026-12-13）：Windows 1.0.x 桌面壳聊天列表跨重启不稳定 —— 取消置顶的会话会回来、行顺序变化。无 Fix PR。
- **[#167548](https://github.com/NousResearch/hermes-agent/issues/167548)**（OPEN，2026-12-10）：仓库无 `origin/HEAD` 时分支行仍假定默认分支为 `main`，菜单提供指向不存在分支的 "Switch to main"。无 Fix PR。

### P2 — 语音 / 移动端
- **[#171167](https://github.com/NousResearch/hermes-agent/issues/171167)**（OPEN，2026-12-16）：iOS 官方 App 下 GPT-Live 声称开工但 Hermes 会话收不到任务（明确选择 GPT-Live 而非 Follow host 时复现）。无 Fix PR。
- **[#172541](https://github.com/NousResearch/hermes-agent/issues/172541)**（OPEN，2026-12-18）：Android 1.0.0（versionCode 65）进入 GPT-Live 时报 `invalid_value: 'session.input_audio.mute'`，缺 frameless wire 重命名。无 Fix PR。

### 今日已有 Fix PR 支撑的缺陷（P2/P3）
- **Quick Entry Windows 卡顿** → **[PR #173653](https://github.com/NousResearch/hermes-agent/pull/173653)**：改为只捕获所选窗口缩略图，不再为每个打开窗口取全尺寸缩略图。
- **桌面卡在分屏 / Settings 返回错误页面** → **[PR #173419](https://github.com/NousResearch/hermes-agent/pull/173419)**：修复聊天分屏无法回收、设置导航跳回无关页面（HADESK-1136 / HADESK-998，标注 Fixes #171669）。
- **语音通话结束丢弃已捕获语音** → **[PR #173621](https://github.com/NousResearch/hermes-agent/pull/173621)**：在静音保持到期前或静默转写期间按 End，会丢弃该次语音（Fixes #166440）。
- **桌面转录重复气泡** → **[PR #127282](https://github.com/NousResearch/hermes-agent/pull/127282)**（2026-09-29 起长期待合并）：同一助手回复连续渲染两次而 `state.db` 只有一行。
- **正常切换聊天时 Retry 闪烁** → **[PR #173482](https://github.com/NousResearch/hermes-agent/pull/173482)**（P3）。
- **存库选择器漏出零消息空壳会话** → **[PR #160178](https://github.com/NousResearch/hermes-agent/pull/160178)**（2026-11-25 起待合并）。

## 6. 功能请求与路线图信号

| 需求 | Issue/PR | 判断 |
|---|---|---|
| iOS 语音引擎选择器补齐（Gemini Live / Grok Voice / ElevenLabs）并让 Follow host 遵循宿主 live 模式 | [#169214](https://github.com/NousResearch/hermes-agent/issues/169214)（P3，👍 2） | 与 #171167 / #172541 同属"跨端语音能力对齐"主线；无对应 PR，短期看是体验补丁而非版本特性 |
| Android 推送改用 UnifiedPush 或开源客户端 | [#173591](https://github.com/NousResearch/hermes-agent/issues/173591)（P2，今日新开） | 诉求明确（FCM 单一传输在受限网络不可用）；无 PR，属战略级依赖优化 |
| Android 自托管接入需双端 Tailscale、占满 VPN 槽位、缺少中文 UI | [#171551](https://github.com/NousResearch/hermes-agent/issues/171551)（P3） | 自托管移动端路径可用性诉求；无 PR |
| 自有状态兼容性预检（只读 saved-state 扫描、`--check-state-compat`、不安全则阻断更新） | **[PR #173412](https://github.com/NousResearch/hermes-agent/pull/173412)**（HACORE-893 Slice 1） | **最可能进入下一版本**：直接对应"416 PR 大补丁缺迁移说明"带来的升级风险 |
| 实时 OAuth provider 健康通知 + 一键刷新（CLI/TUI/Desktop 统一） | **[PR #173111](https://github.com/NousResearch/hermes-agent/pull/173111)**（OpenAI Codex / Anthropic / Nous Portal） | 覆盖面广、跨三端，具备版本特性量级 |
| 插件目录扩充（keel-trade、dada-page、nexus 0.22.95 重钉） | [#173649](https://github.com/NousResearch/hermes-agent/pull/173649)、[#173646](https://github.com/NousResearch/hermes-agent/pull/173646)、[#173557](https://github.com/NousResearch/hermes-agent/pull/173557) | 生态侧增量为常态节奏，合入门槛低 |
| skin 横幅图 + 会话提示优化状态展示（TUI） | [#173505](https://github.com/NousResearch/hermes-agent/pull/173505) | 堆叠在 `feat/skills-context-optimiza…` 之上，需等待底层特性合入 |
| 韩语语言包 0.4.12 对齐 1.0.8 字符串 | [#173658](https://github.com/NousResearch/hermes-agent/pull/173658) | i18n 跟进型，低风险 |
| Azure 签名的 Windows PM 归档发布（CI） | [#173420](https://github.com/NousResearch/hermes-agent/pull/173420)、配套 [#173433](https://github.com/NousResearch/hermes-agent/pull/173433) 跳过未用签名工具 / 复用解包输入 | 发布工程提速，降低 Windows 构建耗时（材料称 Electron 曾每次重拷 369 MiB） |

## 7. 用户反馈摘要

**不满意的地方**
- **新桌面壳回归是首要抱怨**：#163051 汇总了 redesigned interface 成为默认后针对经典壳的 Bug、UX 问题与回归，23 条评论且逐行对照当前 `main` 校验过 —— 用户正在承担升级即踩雷的成本。
- **GPT-Live 语音链路"看起来成功、实际失败"**：iOS 上能听到、能回应、却不交付任务（#171167）；Android 上直接以 `invalid_value` 报错无法进入 live 模式（#172541）。用户明确区分了"显式选 GPT-Live"与"Follow host"两种路径，说明期望行为已被清楚理解，缺失的是实现。
- **移动端自托管成本高**：#171551 用户表示"能用且喜欢"，但双端 Tailscale、占用唯一 VPN 槽位、阻断代理应用、无中文 UI，构成离家用场景下的实际障碍。
- **Android 推送单点依赖**：#173591 指出 FCM 只能通过 `hermes-mobile-app-connector` 的托管中继，在 Google 推送基础设施不可达的环境下直接不可用。
- **本地模型"开箱即挂"**：#173568 全新 CLI 会话对接本地 ollama（qwen3.5:9b，`num_ctx` 32768 / 尝试 49152）立即 `context_overflow`，用户已显式声明 `context_length` 并最小化工具集，说明预检逻辑与用户配置脱节。
- **工具行为与文档不符**：#145386 反映 `browser_exec` 的 pinned quick-reference 只讲 `new_tab` 用于"首次导航"，从不提 `close_tab()`，导致每次调用都在累积标签页与内存 —— 属"提示词即产品"类缺陷。
- **升级链路卡死**：#138672 的 macOS 用户面对 0% CPU 的永久挂起无任何自救路径（超时机制不生效）。

**满意/可用的地方**
- #171551 用户明确表示自托管移动端方案"能用、喜欢"；GPT-Live / 语音体验本身被描述为正常工作的部分（#171167 中音频正常）。

**场景画像**：多路本地 profile + 平铺多会话的桌面重度用户（#154823）、Windows 分支/仓库工作流用户（#167548）、离线或受限网络自托管用户（#171551、#173591）、本地模型用户（#173568）、Cron + MCP 自动化用户（#157167）。

## 8. 待处理积压（提醒维护者）

**长期未关闭的 Issue（无 Fix PR）**
- **[#119190](https://github.com/NousResearch/hermes-agent/issues/119190)**（2026-09-22，90 天）：图片轮次注入上下文污染转录，被 runner 标记 `sweeper:risk-session-state` 却仍 OPEN，是会话状态类风险中最老的一条。
- **[#138672](https://github.com/NousResearch/hermes-agent/issues/138672)**（2026-10-14，67 天）：macOS `hermes update` 管道死锁。升级路径不可用属阻断级问题，但已积压两月余。
- **[#145386](https://github.com/NousResearch/hermes-agent/issues/145386)**（2026-10-27，54 天）：`browser_exec` 助手摘要缺失 `close_tab()` 说明，标签仅为 `type/docs`，改动成本低但 54 天未处理。
- **[#147660](https://github.com/NousResearch/hermes-agent/issues/147660)**（2026-11-01，49 天）：`hermes-session-reset-policy` 对 `source=gui` 会话失效导致 compaction 循环。
- **[#148767](https://github.com/NousResearch/hermes-agent/issues/148767)**（2026-11-04，46 天）：Windows `nul` 候选名导致整条 WS 请求丢弃。
- **[#154823](https://github.com/NousResearch/hermes-agent/issues/154823)**（2026-11-13，37 天）：`drive_preview` 在多路 profile 平铺布局下恒失败。

**长期待合并的重要 PR**
- **[#127282](https://github.com/NousResearch/hermes-agent/pull/127282)**（2026-09-29，**82 天待合并**）：修复桌面转录重复气泡，涉及 `desktop/sessions` 与 `area/streaming`，且带 `sweeper:risk-session-state` 标记；长期悬置会持续影响转录一致性。
- **[#160178](https://github.com/NousResearch/hermes-agent/pull/160178)**（2026-11-25，25 天）：隐藏零消息空壳会话行，直接影响 resume 选择器可用性。

**结构性风险提示**
- 今日 PR 关闭率仅 10%（5/50），待合并队列 45 条且含 4 条当日产出的 P2 桌面修复（#173653、#173419、#173621 等）。若合入吞吐不能提升，桌面端回归修复会继续在队列中排队，与 23 条评论的 #163051 tracker 形成互相强化的负反馈。
- v1.0.8 把 416 个 PR 及其说明推迟到 v1.1.0，导致当前版本**可追溯性不足**；PR #173412（saved-state 只读兼容性预检 + 阻断不安全更新）与这一缺口高度互补，建议纳入 v1.1.0 优先评审。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-20）

数据来源：github.com/sipeed/picoclaw。统计窗口为过去 24 小时。

---

## 1. 今日速览

- 过去 24 小时内，Issues 更新为 **0 条**（新开/活跃 0，已关闭 0）；PR 更新为 **1 条**，且该 PR 已处于关闭（`[stale]`）状态；新版本发布为 **0 个**。
- 今日唯一变动是 PR #3485 被标记为 stale 并关闭，项目没有新提案。
- 从活跃度看，项目今日处于**低位、近乎停滞**的状态：没有新增讨论、没有代码合并、没有发布；Issue 列表为空，说明没有在 Issue 通道上报告新 Bug，或报告没有进入统计范围。
- 项目健康度提示：单日无进展并不代表项目衰退，但一个“仅有 1 条更新，且是 stale 清理”的日子说明维护者处理新提案的速度可能跟不上提交量。建议关注积压 PR 的响应策略。

---

## 2. 版本发布

过去 24 小时内没有新版本发布，也无 Release 数据。

---

## 3. 项目进展

今日没有合并（merged）的 PR，因此**项目功能没有向前推进**。唯一的 PR 更新在技术上是**关闭而非合并**：

- **#3485 [CLOSED] [stale] feat: support MiniMax-M4 in the direct provider**
  作者 octo-patch | 创建 2026-12-04 | 更新 2026-12-19 | 👍 0 | 评论数未提供
  链接：sipeed/picoclaw PR #3485
  作者提出的问题（据 PR 摘要）：直连 MiniMax provider 在构建 MiniMax-M4 请求时丢弃了 `thinking_level`，并在返回工具结果时剥离了模型的推理内容（reasoning）；作者为此新增了 MiniMax-M4 的可选（opt-in）预设及建议配置。

**评估**：该 PR 想解决的是一个明确的行为问题（推理级别和思维链丢失），但它在 stale 自动清理中被关闭，没有合并。这意味着 MiniMax-M4 支持的缺口**仍然存在**；如果该能力仍被需要，需要有人重新提交或恢复这条 PR。推进幅度为 **0**。

---

## 4. 社区热点

今日没有“讨论活跃”的热点：Issues 更新 0 条，仅有的 PR 评论数和 👍 数都没有形成热度（👍 0，评论数未记录）。

仅有可引用的条目：

- PR #3485（CLOSED, stale）：sipeed/picoclaw PR #3485

**背后的诉求分析**：该 PR 反映出一条细分但真实的诉求，即**用户希望直连 MiniMax 通道在完整保留推理链路的前提下运行 MiniMax-M4**（包括 `thinking_level` 传递和工具调用返回时的 reasoning 保留）。这属于“provider 兼容性 + 推理可见性”的需求组合，并非纯新增模型列表。由于它是 stale 关闭，而且没有可见讨论，**没有任何证据表明维护者已给出接受或拒绝的明确结论**，这是今日最值得维护者回应的单点。

---

## 5. Bug 与稳定性

今日没有 Issue 报告的 Bug、崩溃或回归（Issues 更新 0 条）。以下是由 PR 摘要反映的**已知行为缺陷，它们没有被 Issues 正式追踪，也没有已确认的 fix PR**：

| 严重程度 | 问题描述 | 来源 | Fix 状态 |
|---|---|---|---|
| 中 | 直连 MiniMax provider 在构建 MiniMax-M4 请求时丢弃 `thinking_level`，导致无法控制模型推理力度 | PR #3485 sipeed/picoclaw PR #3485 | 曾有修复提交，但 PR 以 stale 关闭，**未合并** |
| 中 | 返回工具结果时，MiniMax-M4 的 reasoning 被剥离，导致工具调用链路中的推理过程不可见 | PR #3485 sipeed/picoclaw PR #3485 | 同上，**未合并** |

**判断**：这两点会被用户感知为“模型行为不符合预期”（推理级别不生效、思维链丢失），属于功能正确性问题，并非崩溃。严重程度为中等；目前没有已合并的修复。

---

## 6. 功能请求与路线图信号

今日没有新的功能请求（Issues 0 条）。唯一的路线图信号来自已关闭的 PR：

- **MiniMax-M4 直连支持**（以 opt-in 预设形式及其建议配置）——signal: sipeed/picoclaw PR #3485

**纳入下一版本的可能性评估**：低至中。这次并没有一次活跃讨论促成了 PR 合并；恰恰相反，它被 stale 清理关闭。若维护者仍认可 MiniMax-M4 的价值，需要在稳定通道重新提交，或在 Issue 中登记以保留追踪。**提醒**：频繁的 stale 关闭会让“带明确问题描述的增强 PR”失去记录，长期会损伤贡献者意愿。

---

## 7. 用户反馈摘要

由于今日 Issues 更新为 0，且 PR 评论数未提供，**没有可提炼的用户评论数据**。唯一可归因的用户反馈来自 PR #3485 作者的自述：

- **痛点**：直连 provider 通道对推理参数 `thinking_level` 不传递，并且在工具结果中去除 reasoning。这影响使用 MiniMax-M4 进行有推理深度要求的任务，也影响对思维链可观察性的需求：调试或审计时看不到模型推理。
- **使用场景**：配置直连 MiniMax provider，并通过工具调用进行多步任务，需要模型在调用之间保持推理上下文。
- **满意度信号**：👍 0，没有任何正面反馈记录。

---

## 8. 待处理积压

- **PR #3485（已 stale 关闭，未合并）** — sipeed/picoclaw PR #3485
  自 2026-12-04 创建至 2026-12-19 更新，历时约 15 天未合并，最终被判定 stale 并关闭。请维护者明确以下之一：① 是否接受 MiniMax-M4 直连支持；② 若接受，是否给出实现方向（例如 `thinking_level` 的传递语义、工具结果是否应保留 reasoning）；③ 若拒绝，说明理由以便贡献者停止重复提交。
- **统计中 Issue 列表为空**：建议确认是真实没有积压，还是数据抓取问题，因为两者对维护优先级判断的影响不同。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-20

> 数据来源：NanoClaw (github.com/qwibitai/nanoclaw) GitHub 活动数据。今日共抓取 Issue 更新 0 条、PR 更新 3 条、版本发布 0 个。注：所供数据中部分 PR 链接域名为 `nanocoai/nanoclaw`，与项目标识 `qwibitai/nanoclaw` 不一致，以下按原文标注，阅读时请以实际仓库为准。

---

## 1. 今日速览

- 今日项目处于**低频活跃状态**：无新版本、无 Issue 动态，仅 3 条 PR 有更新（2 条待合并、1 条已关闭）。
- 三条 PR 分别指向三个不同方向：**技能生态扩展**（远程 MCP 技能）、**GitHub 通道鉴权重构**（GitHub App）、**任务调度输出控制**（`--top-level`）。
- 整体看是**功能增量 + 集成能力打磨**的一日，没有缺陷修复类 PR，也没有版本发布，项目健康度无异常信号，但版本节奏偏平缓。
- 合并/关闭吞吐为 1 条，且该 PR 从创建（12-18）到关闭（12-19）仅 1 天，说明小粒度 PR 的流转速度较快。
- 社区互动信号薄弱：所有 PR 的评论数与点赞数均为 0 或未采集到数据，暂无热点讨论。

---

## 2. 版本发布

今日无新版本发布，本节省略。

---

## 3. 项目进展

### 已关闭 PR（1 条）

**PR #4711 [CLOSED] feat(tasks): add `--top-level` flag to post task replies outside their origin thread**
作者：Koshkoshinsk | 创建 2026-12-18 | 更新 2026-12-19
链接：nanocoai/nanoclaw PR #4711

- 在 `ncl tasks create` 上新增**可选的 `--top-level` 开关（opt-out）**，使在线程内被要求的定时任务回复可以投递到会话顶层，而非默认回到创建该任务的线程中。
- 摘要里明确标注「Default (...)」即**默认行为保持不变**，属于向后兼容的增量能力，不构成破坏性变更。
- 意义：修正了「定时任务回复被锁在原始线程内、会话主消费面看不到」的体验问题，是任务调度子系统在输出路由上的一次精细化调整。
- 该 PR 处于 CLOSED 状态，数据未说明是合并关闭还是未合入即关闭，**合入与否需以仓库记录为准**。

### 待合并 PR（2 条）

**PR #4714 [OPEN] feat(skills): add `/add-spork-tool` keyless remote MCP skill**
作者：droplister | 创建/更新 2026-12-20
链接：nanocoai/nanoclaw PR #4714

- 仿照已有的 `/add-tavily-tool` 新增 `/add-spork-tool` 技能，为 NanoClaw 的 agent group 提供对 Spork 托管的**远程 MCP 沙箱**的**免密钥（keyless）**访问（端点 `https://mcp.spork.run/try`，每周 10 次免费额度）。
- 同时给出通过 **OneCLI vault** 升级到完整权限版本的路径。
- 意义：延续项目「技能即插件」的扩展路线，且以零配置试用降低 agent 接入外部工具的门槛。

**PR #4713 [OPEN] feat(github): authenticate as a GitHub App**
作者：amarcin-ai | 创建/更新 2026-12-19
链接：nanocoai/nanoclaw PR #4713

- 让 GitHub 通道以 **GitHub App** 身份运行，回复以 `<app-slug>[bot]` 形式发布，从而**无需再申请第二个用户账号**。
- PR 摘要中的问题陈述指出：当前工厂（factory）**只读取 `GITHUB_TOKEN`**，导致通道能力受限（摘要在此处截断，后续细节未提供）。
- 意义：这是通道鉴权模型的结构性改进，直接影响 GitHub 通道在真实团队场景中的可用性。

**进度评估**：今日项目净推进约 1 个已关闭事项 + 2 个在途功能，均属功能增量，无缺陷修复、无版本产出。考虑到 PR 数量少、无 Issue 流入，本日属于**稳态维护日**。

---

## 4. 社区热点

今日 3 条 PR 的**评论数与点赞数均为 0 / 未采集到有效数据**，无任何 Issue 更新，因此**不存在讨论活跃或反应集中的热点对象**。

- 若以「话题关注潜力」排序，可优先观察：
  1. PR #4714 远程 MCP 技能（关乎技能生态与外部服务接入）— nanocoai/nanoclaw PR #4714
  2. PR #4713 GitHub App 鉴权（关乎无需双账号的团队使用场景）— nanocoai/nanoclaw PR #4713
  3. PR #4711 任务顶层回复（关乎多线程会话中的任务可见性）— nanocoai/nanoclaw PR #4711

**诉求分析（基于 PR 动机，而非评论）**：三条变更共同指向同一个信号——用户侧的摩擦点集中在**「接入成本」与「身份/上下文归属」**：免密钥降低外部工具试用门槛；GitHub App 消除额外账号；`--top-level` 解决回复归属错位。这类「去摩擦」需求是当前项目演进的主线。

---

## 5. Bug 与稳定性

今日**无 Bug、崩溃或回归类报告**（Issues 更新 0 条，PR 中亦无 fix 类提交），无需按严重程度排列，也无 fix PR 可标注。

- 需要留意的两点（属待确认，非已确认缺陷）：
  - PR #4713 摘要指出 GitHub 通道「只读取 `GITHUB_TOKEN`」为当前限制，是一个**功能局限而非崩溃**，尚无独立 Issue 记录。
  - 两条 OPEN PR 均无评论/审核记录，**尚无维护者反馈信号**。

---

## 6. 功能请求与路线图信号

本周报期间无用户直接提出的新功能 Issue；以下为 PR 呈现的路线图信号：

| 方向 | 载体 | 判断 |
|---|---|---|
| 技能生态扩展（技能模板化 + 免密钥试用） | PR #4714（OPEN） | 与既有 `/add-tavily-tool` 形成模式化复用，**最有可能延续并被纳入后续版本**；依赖 Spork 外部服务与 10 次/周免费额度 |
| 通道身份模型（GitHub App 替代 PAT） | PR #4713（OPEN） | 属集成能力升级，若合并可能伴随通道配置方式变化（如新增 App 凭据字段），**需关注配置迁移说明** |
| 任务输出路由（顶层 vs 线程） | PR #4711（CLOSED） | 默认行为不变的增量开关，**风险低**；能否进入下一版本取决于其关闭状态是已合入还是被拒 |

**纳入下一版本的预判（基于现有材料，非确定结论）**：无版本发布节奏可对照，无法判断发布窗口；仅从 PR 形态看，#4714 与 #4713 均处于 OPEN 且无审核互动，**短期内落地概率难以评估**。

---

## 7. 用户反馈摘要

今日**无任何 Issue 评论被采集**，因此无法从评论中提炼真实用户痛点、满意度或使用场景。本节可用的唯一「反馈替代信号」来自 PR 作者的问题陈述：

- **接入门槛**：外部工具需要密钥是试用阻力 → PR #4714 以 keyless 远程 MCP + OneCLI vault 升级路径应对。
- **多账号负担**：GitHub 通道需要第二个用户账号 → PR #4713 以 GitHub App 身份解决。
- **上下文归属**：线程内触发的定时任务回复只在原线程可见 → PR #4711 以 `--top-level` 解决。

以上均为**贡献者视角的问题描述，未经用户评论验证**，不应视为已确认的用户舆情。

---

## 8. 待处理积压

数据中**仅包含最近 3 条 PR，未提供更早的未响应 Issue/PR 清单**，因此无法识别长期悬置项。可从今日数据中提示的待关注点：

- **PR #4713**（OPEN，创建 2026-12-19，评论 0）：已跨日未合并、无审核记录，建议维护者跟进反馈 — nanocoai/nanoclaw PR #4713
- **PR #4714**（OPEN，创建 2026-12-20）：当日新建，观察窗口尚短 — nanocoai/nanoclaw PR #4714
- **PR #4711**（CLOSED，更新 2026-12-19）：关闭原因未在数据中体现，建议确认是否已合入，以免功能被误判为已交付 — nanocoai/nanoclaw PR #4711
- **数据一致性提醒**：所供 PR 链接域名为 `nanocoai/nanoclaw`，与项目标识 `qwibitai/nanoclaw` 不符；同时 3 条 PR 的评论数显示为 `undefined`。建议在后续抓取中修正仓库归属与评论字段，否则热点分析与积压识别将持续失效。


</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报（2026-12-20）

## 1. 今日速览

- 过去24小时项目活跃度**偏低**：新版本发布 0 个，PR 合并/关闭 0 条，仅 2 条新 Bug Issue 和 1 条陈旧 PR 被更新。
- 无任何代码改动落地，今日项目**功能推进量为零**；唯一 PR 活动是对一条已带 `stale` 标记的文档/技能类 PR 的刷新。
- 新增的两个 Bug 均来自真实使用场景，涉及**运行稳定性**（Windows 托盘空闲 CPU 占用）与**核心交互回归**（重启后运行模式无法切换），对用户体验影响较直接。
- 尚无对应的 fix PR 出现，两个 Bug 均处于 OPEN 状态，需维护者优先分流。
- 总体判断：**今日无进展但问题集中度高**，建议关注两个新 Bug 的响应时延。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日**无合并或关闭的 PR**，项目整体向前推进量为 0。

唯一 PR 活动为 [PR #3122](https://github.com/netease-youdao/LobsterAI/pull/3122)，状态仍为 OPEN，仅在 2026-12-20 有更新，未产生合并。

## 4. 社区热点

今日讨论热度整体很低，无高评论/高反应条目。

- [Issue #3481](https://github.com/netease-youdao/LobsterAI/issues/3481) — Windows 托盘空闲时主进程高 CPU 占用。评论 1 条、👍 0，是今日**唯一有互动**的条目。诉求：用户希望应用在“最小化到托盘、完全空闲”时不具备不可忽视的系统资源开销；该 Issue 描述详尽（含复现步骤、进程级占用对比），说明报告者具备较强技术能力，期望得到可定位的排查路径。
- [Issue #3480](https://github.com/netease-youdao/LobsterAI/issues/3480) — 重启后运行模式无法切换。评论 0、👍 0，暂无互动，但涉及“新建任务”主流程，属于**阻塞型体验问题**，建议尽快响应。
- [PR #3122](https://github.com/netease-youdao/LobsterAI/pull/3122) — 评论数未记录（`undefined`）、👍 0，无有效讨论。

## 5. Bug 与稳定性

按严重程度排列：

**高 — [Issue #3480] 重启后新建任务无法切换运行模式**（[链接](https://github.com/netease-youdao/LobsterAI/issues/3480)）
- 表现：菜单可正常打开并列出全部模式，但点击「PTC 模式」「标准模式」等非默认模式后无任何效果，菜单关闭后勾选仍停留在「LobsterAI 默认」；输入框底部不出现已选模式状态胶囊。
- 连带问题：用户在「高级运行模式 → 新建会话默认模式」中保存的 `PTC 模式` 在重启后不生效，新任务仍以默认模式创建；需离开新建任务页再返回才可能恢复。
- 性质：重启触发的**回归/持久化失效**，直接影响核心任务创建链路。
- Fix PR：**无**。

**中 — [Issue #3481] Windows 托盘空闲时主进程持续占用约 2 个 CPU 核心**（[链接](https://github.com/netease-youdao/LobsterAI/issues/3481)）
- 表现：Windows 11 x64（16 逻辑核），最小化到系统托盘、完全空闲挂机时，Electron 主进程（PID 不变）持续占用整机 CPU 约 14~15%（约 2.3 核），已连续 22 小时未停。
- 对照数据：渲染进程、GPU 进程、网络进程、utility 进程以及 DSH / MCP 子进程空闲时均 ≤0.02%，可将问题范围锁定在主进程侧的轮询/定时逻辑。
- 影响：笔记本续航、后台常驻场景的资源浪费。
- Fix PR：**无**。

## 6. 功能请求与路线图信号

今日**无明确的功能请求类 Issue**。两条新 Issue 均为缺陷报告。

从信号角度可推断的隐含需求：
- Issue #3480 指向「高级运行模式 → 新建会话默认模式」的**配置持久化**能力需被验证与加固，这可能被纳入下一版本的修复范围。
- Issue #3481 指向托盘常驻场景的**空闲功耗治理**，属于长期健康度议题。

现有唯一 PR [#3122](https://github.com/netease-youdao/LobsterAI/pull/3122) 的方向是加固内置 YoudaoNote 技能的 API Key 配置方式（避免明文凭据进入对话、命令行参数、shell 历史与进程参数），属安全增强，但已带 `stale` 标记，纳入下一版本的可能性偏低，除非维护者主动重新推动。

## 7. 用户反馈摘要

- **真实痛点 1（资源占用）**：Issue #3481 报告者给出了进程级细粒度对比数据，痛点明确——应用“空闲但仍在后台烤 CPU”，怀疑主进程存在未正确停摆的循环。该报告质量较高，可作为排查优先级参考。
- **真实痛点 2（配置与交互不一致）**：Issue #3480 反映运行模式选择后“菜单关闭即无效果”，且用户主动保存的默认模式在重启后失效，属于**用户已做出设置但系统未遵守**的信任损耗场景。
- 使用场景覆盖：Windows 桌面常驻/托盘挂机（#3481）、重启后的任务创建流程（#3480）。
- 今日**无满意类反馈**，也无对已修复内容的确认。
- 由于两条 Issue 评论数分别为 1 和 0，可提炼的评论级反馈有限，上述摘要以 Issue 正文为主。

## 8. 待处理积压

- [PR #3122](https://github.com/netease-youdao/LobsterAI/pull/3122) — 创建于 **2026-11-20**，至今约 **30 天**未合并，标签包含 `area: docs`、`area: skills`、`stale`。内容为阻止 YoudaoNote 明文 API Key 泄露到对话/命令行/shell 历史/进程参数。**提醒**：涉及凭据安全，建议维护者给出明确结论（合并、要求修改或关闭），而非长期悬置。
- [Issue #3481](https://github.com/netease-youdao/LobsterAI/issues/3481) 与 [Issue #3480](https://github.com/netease-youdao/LobsterAI/issues/3480) 虽为今日新开，但均**尚无 fix PR**，其中 #3480 影响核心流程，建议优先分流并补充标签。

*注：本报告数据均来自给定 GitHub 概览，未补充外部信息。*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-20）

## 1. 今日速览

今日项目活跃度极高，以大规模 PR 收口为主要特征：过去 24 小时共有 27 条 PR 更新，其中 26 条已合并/关闭，仅 1 条处于待合并状态（#1409），呈现明显的批量合入节奏。工作重心集中在两条主线：iOS 端产品化（Connect 页重设计、6 类网关设置接入、DigitalOcean 一键部署加固）与 macOS 虚拟 Mac 访客（Virtualization.framework）工作流的连续堆叠合入（#1372–#1383 等）。版本发布侧今日无新版本；Issue 侧仅有 1 条新开 Bug（#1410），社区互动量偏低（评论与点赞均为 0）。整体健康度良好，但单一 Bug 指向工具调用链路被会话元数据污染，属需优先确认的正确性问题。

## 2. 版本发布

今日无新版本发布，无更新内容、破坏性变更或迁移注意事项。

## 3. 项目进展

今日合并/关闭的 26 条 PR 分属五个功能集群：

**① 安全与配置修复**
- PR #1353 [CLOSED] `fix(security): resolve open CodeQL security scanning alerts`：处理路径处理、DOM 渲染、子进程参数构造、webhook 载荷反序列化、加密 nonce 初始化与凭据传输等方面的 CodeQL 扫描告警。
  https://github.com/moltis-org/moltis/pull/1353
- PR #1405 [CLOSED] `fix(tools,docs): allow shared config/data workspace writes and document MCP stdio policy`：解决 #1341 遗留的两项 Greptile 评审意见，允许 `MOLTIS_CONFIG_DIR` 与 `MOLTIS_DATA_DIR` 重叠时进行工作区写入，并补充 MCP stdio 策略文档。
  https://github.com/moltis-org/moltis/pull/1405

**② iOS 端产品化（今日最大推进量）**
- PR #1406 [CLOSED] `refactor(ios): share settings rows and document the gateway design system`：新增含 11 张 iPhone 样机的视觉指南，将 33 个 Web 设置目标映射到 6 类网关分类，并抽取共享设置行组件。
  https://github.com/moltis-org/moltis/pull/1406
- PR #1407 [CLOSED] `feat(ios): wire 6-category gateway settings into live app and Demo Mode`：将 6 类网关设置接入实际应用与 Demo Mode，并隐藏 Connect 页上空闲的附近扫描状态条（Bonjour 发现改为静默后台运行，仅在发现网关或本地网络权限触发时显示）。
  https://github.com/moltis-org/moltis/pull/1407
- PR #1404 [CLOSED] `feat(ios): redesign Connect screen with nearby proximity card and offline Demo Mode`：重设计 `ConnectView` 起始页（`DemoOffer` + `ProximityCard` + `PairView`），新增离线 Demo Mode，修复头部裁切问题。
  https://github.com/moltis-org/moltis/pull/1404
- 待合并：PR #1409 [OPEN] `feat(ios): harden DigitalOcean cloud-init and add 6-step post-deploy onboarding`：加固 iOS DigitalOcean 一键部署 cloud-init 栈，用 6 步原生 iOS 上手向导替换最小化部署后弹层，与 Web 端上手流程对齐。
  https://github.com/moltis-org/moltis/pull/1409
- 网站侧：PR #1408 [CLOSED] `style(website): refresh OpenGraph and Twitter social preview cards`：使用更新后的 3D macOS/iOS 应用图标重做 OG/Twitter 预览卡，替换旧的 18 标签墙布局。
  https://github.com/moltis-org/moltis/pull/1408

**③ 虚拟 Mac 访客工作流（v2 路线图连续堆叠合入）**
这一串 PR 均创建于 2026-12-12、于 12-19 集体关闭，说明 v2 roadmap（#1366）下的 guest 堆叠分支已集中落地：
- PR #1372 [CLOSED] `feat(virtual-mac): supervise a macOS guest outside the desktop process`：新增基于 Apple silicon Virtualization.framework 的监督进程，独立于客户端持有运行中的 VM。
  https://github.com/moltis-org/moltis/pull/1372
- PR #1376 [CLOSED] `feat(desktop): sign and bundle the arm64 virtual Mac supervisor`：为含 arm64 桌面切片的 All-in-One 包构建、签名（hardened runtime + 专用 entitlement）并打包 supervisor，含 DMG 挂载环境验证。
  https://github.com/moltis-org/moltis/pull/1376
- PR #1377 [CLOSED] `feat(virtual-mac): bind guest leases and takeover to gateway sessions`：网关按需使用签名侧 helper，将每个访客绑定到活动 WebSocket 会话。
  https://github.com/moltis-org/moltis/pull/1377
- PR #1378 [CLOSED] `feat(desktop): guide local setup and bind virtual Mac controls to chat`：All-in-One 配置可在 onboarding 前进入"服务已停止"视图；两个入口分别提供 macOS 上的 **Use this Mac** 与其它平台的 **Use this computer**，并在启动过程中展示进度。
  https://github.com/moltis-org/moltis/pull/1378
- PR #1379 [CLOSED] `Provision a virtual Mac guest agent and open first login under human control`：本地 helper 命令在显式人工接管后接入 Virtualization.framework 控制台，setup 打开期间远程输入受限。
  https://github.com/moltis-org/moltis/pull/1379
- PR #1381 [CLOSED] `feat(guests): bind virtual Mac tools to one authorized chat turn`：新增显式管理端 WebSocket `guest.send`，并在独立可信注册表中排除全局工具、会话叠加层、shell 命令、steering 与队列重放。
  https://github.com/moltis-org/moltis/pull/1381
- PR #1383 [CLOSED] `feat(guests): verify virtual Mac install and boot prerequisites before startup`：启动前校验虚拟 Mac 安装与启动前置条件（堆叠于 #1381，内含已验证的 #1369 磁盘叠加层）。
  https://github.com/moltis-org/moltis/pull/1383

**④ 端到端连通性验证**
- PR #1374 [CLOSED] `Verify Moltis pairing, reconnect and streamed chat through Sheprd relays`：通过 Sheprd 中继以真实 GraphQL 会话查询与流式 WebSocket chat turn 进行探测，使用上游 relay/tunnel 库与全新测试身份。
  https://github.com/moltis-org/moltis/pull/1374

**推进幅度评估**：虚拟 Mac 访客从"能跑 VM"到"签名分发—会话绑定—权限收敛—前置校验—人工接管登录"形成了完整闭环，是本周最实质的架构性推进；iOS 端从设计系统文档到 Connect 重设计、设置接入完成一次产品化跃迁，但最后一个上线环节（#1409）尚未合并。

## 4. 社区热点

今日社区互动数据整体冷淡：所有可见 Issue/PR 的评论数与点赞数均为 0（PR 评论字段在数据中未返回）。因此热点判定基于议题重要性而非互动量：

- **Issue #1410 [OPEN]**：今日唯一新开议题，唯一有实质争议性的技术报告，详见下节。
  https://github.com/moltis-org/moltis/issues/1410
- **PR #1409 [OPEN]**：今日唯一待合并 PR，也是唯一悬而未决的功能入口，直接决定 iOS 6 步上手向导与 DigitalOcean 一键部署加固能否进入主线。
  https://github.com/moltis-org/moltis/pull/1409
- **PR #1353 [CLOSED]**：安全批量修复型 PR，虽然今日才关闭，但创建于 12-07、历时 13 天，是长期挂起后收口的事项，涉及凭据传输与 DOM 渲染等敏感面。
  https://github.com/moltis-org/moltis/pull/1353

**背后诉求**：Issue #1410 反映的是工具调用/协议解析层的"字段污染"问题；PR #1409 反映的是 iOS 端与 Web 端体验不对等（post-deploy 只有最小化弹层）；PR #1353 反映的是维护流程中安全扫描告警的清理滞后。

## 5. Bug 与稳定性

**严重（高）— Issue #1410 [OPEN] `[bug] Tool call function.name replaced by session metadata — "unknown tool: _accept_language"`**
作者 dicenest，创建与更新均为 2026-12-20，评论 0，👍 0。
问题描述：工具调用的 `function.name` 字段被会话元数据覆盖，导致报错 `unknown tool: _accept_language`。这意味着模型发起的工具调用在解析/路由阶段被错误字段填充，任何依赖 `function.name` 的工具派发路径都可能受影响，属于工具调用正确性层面的核心缺陷。作者已确认使用最新版本并检索过既有 bug issue。
- 是否已有 fix PR：**未标注**。今日 27 条 PR 更新中，无任何 PR 标题或摘要指向该问题；今日 PR 主题集中于 iOS、虚拟 Mac、安全与社交卡片。
- 建议：这是今日唯一新开 Bug，且为工具调用链路问题，建议维护者优先复现并定位字段覆盖来源（会话元数据注入点）。
  https://github.com/moltis-org/moltis/issues/1410

其余 Bug、崩溃、回归报告：今日无。安全面方面，#1353 与 #1405 已关闭，相关告警与遗留评审意见均已处理。

## 6. 功能请求与路线图信号

今日无新的功能请求类 Issue。路线图信号全部来自已合入 PR 与 v2 roadmap（#1366）下的 guest 工作流：

- **可能纳入下一版本的**：PR #1409（iOS DigitalOcean cloud-init 加固 + 6 步部署后上手向导）已处于 OPEN 且为今日唯一待合并项，与已关闭的 #1406/#1407/#1404 构成完整 iOS 体验链，是最接近发布的候选。
  https://github.com/moltis-org/moltis/pull/1409
- **v2 方向已明确的**：虚拟 Mac 访客能力（Apple silicon 专属，含签名 supervisor、会话级访客租约、人工接管登录、启动前置校验）已在 #1372–#1383 系列集体关闭，是 v2 roadmap 的核心支柱之一。
  https://github.com/moltis-org/moltis/pull/1366
- **平台对齐信号**：PR #1378 引入的 "Use this Mac" / "Use this computer" 双入口，显示路线图正向"本地零配置启动"与跨平台引导一致性演进。
  https://github.com/moltis-org/moltis/pull/1378

## 7. 用户反馈摘要

今日 Issues 评论数为 0，PR 评论数在数据中未返回，因此无用户批评/赞扬类互动内容可提炼。可确认的用户侧信息仅来自 Issue #1410 提交者自述：

- **痛点**：工具调用名称被会话元数据替换后报出 `unknown tool: _accept_language`，表现为工具无法被识别与调用。对依赖多工具派发的个人 AI 助手场景而言，此类"名称被污染"会直接阻断任务执行。
- **使用场景**：用户已使用最新版本、在提交前检索过既有 bug issue，说明其处于积极跟进版本更新的日常使用状态。
- **满意/不满意**：此条为唯一负面反馈，且暂无维护者回复。

（来源：https://github.com/moltis-org/moltis/issues/1410）

## 8. 待处理积压

- **Issue #1410**（创建与更新均为 2026-12-20，评论 0）：虽非长期积压，但作为今日唯一 Bug 且已超出 24 小时无任何响应（无评论、无 fix PR 关联），建议维护者当日给出复现确认与定位说明。
  https://github.com/moltis-org/moltis/issues/1410
- **PR #1409**（2026-12-20 更新，OPEN）：今日唯一未合并项，且是 iOS 上手链路与 DigitalOcean 部署加固的收口 PR，长时间挂开会阻塞 iOS 端体验一致性目标。
  https://github.com/moltis-org/moltis/pull/1409
- **PR #1353 的关闭时延提示**：该安全修复 PR 创建于 2026-12-07、关闭于 2026-12-20，历时 13 天，涉及凭据传输、加密 nonce 初始化、webhook 载荷反序列化等敏感面。建议复盘此类安全类 PR 的受理周期，避免高敏修复长期悬置。
  https://github.com/moltis-org/moltis/pull/1353
- **堆叠 PR 的合入节奏**：#1372/#1374/#1376/#1377/#1378/#1379/#1381/#1383 均创建于 2026-12-12、集中于 12-19 关闭，表明基于私有堆叠分支（如 `v2/guest-base`）的长链路合入存在一周以上的批量滞留。建议在流程上关注堆叠分支的可追溯性与分批合入节奏，以降低单次大范围 landing 的风险。

---
*数据说明：本报告仅基于所提供 GitHub 数据，PR 评论数字段在源数据中为 undefined（未返回），故社区互动部分无法提供评论数排序；所有结论均可回溯至上述 GitHub 链接。*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-20）

## 1. 今日速览

CoPaw 今日无版本发布，但社区活跃度处于中高水平：24 小时内 10 条 Issue 更新（8 条新开/活跃、2 条关闭）、6 条 PR 更新（5 条待合并、1 条关闭）。新开 Issue 集中在**运行稳定性**（插件轮询死循环、后台任务取消残留、模型覆盖失效）与**安装/路径处理**（pip 版本前置、附件路径特殊字符）两类具体故障，且多已由第一贡献者当日提交对应 fix PR。同时，社区出现两项体量较大的功能信号：跨平台实时 Computer Use（#9382）与单会话内切换执行 Harness（#9165，size/XXXL）。整体看项目处于**高响应、小步快修**的健康状态，但长期挂起的性能类 PR（#8804）和超大型 PR（#9165）尚无合并迹象，需关注评审带宽。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日唯一关闭的 PR：
- **PR #7054 [CLOSED]** `feat(chrome): support remote bridge endpoint for LAN/network browsers` — 作者 cillins，创建于 2026-08-15，历经约四个月评审后关闭。该 PR 旨在解除 Chrome 插件的 **loopback-only** 限制（`require_bridge_endpoint()` 在服务端绑定非回环地址时抛 `BridgeEndpointUnavailable`），以支持局域网/网络浏览器场景。该需求直接关系到远程访问与多设备使用，建议维护者说明关闭原因（合并/替代/放弃），否则相关诉求可能在后续 Issue 中重复出现。
  - https://github.com/agentscope-ai/QwenPaw/pull/7054

**待合并中的高价值 PR（尚未合入，故不计入已推进量）：** #9165（单聊天内切换 Harness）、#8804（启动后首次回复提速）、#9380/#9381/#9383（修复类小 PR）。

## 4. 社区热点

**评论最活跃 Issue：#8882 [enhancement][Design] 长期记忆的引用计数归档机制（7 条评论）**
- https://github.com/agentscope-ai/QwenPaw/issues/8882
- 作者 tanbopiao，创建于 2026-11-24，今日仍有更新，是当前讨论周期最长的设计议题。诉求核心：README 承诺 "Never forgets"，但 #7571（8 条评论）反映用户实际体感是"该记的记不住、旧条目不断堆积"。提案主张把过期记忆条目当作**状态变更**而非**删除**，用引用计数归档，从而同时解决"遗忘"与"膨胀"两个症状。这是本次数据中唯一带明确设计方案的 enhancement，指向记忆子系统的根本性改造。

**次活跃：#9377 会话级模型覆盖失效导致对话"卡死"（4 条评论）**
- https://github.com/agentscope-ai/QwenPaw/issues/9377
- 行为：会话保存的模型选择（`meta.runtime_context.model`，存于 `workspaces/<agent>/chats.json`）被当作**强制覆盖**；当该 provider 被禁用或槽位失效后，对话无法继续，用户必须回到 Console 重新选模型。属于可复现的可用性缺陷，影响 v2.3.1 用户。

**今日新开且值得关注的设计型 Issue：#9382 Computer Use 实时交互模式（1 条评论）**
- https://github.com/agentscope-ai/QwenPaw/issues/9382

**唯一带反应量的 Issue：#9368（👍 1）** — wechat 插件轮询死循环，见下节。

## 5. Bug 与稳定性

按影响程度排序：

**高 — 后台任务取消后残留待处理工作，#9384**
- 版本 2.3.2b1（源码 commit b00e36b0）。背景 fork 路径**先注册 pending worktree 再提交子任务**；当任务 API 以 HTTP 4xx 拒绝请求时，取消路径丢失提交响应，被拒绝的工作仍留在 pending 状态。存在资源泄漏与状态不一致风险。
- 无 fix PR：https://github.com/agentscope-ai/QwenPaw/issues/9384

**高 — wechat 频道插件 0.1.2 会话超时触发轮询死循环，#9368（👍 1）**
- 版本 2.3.1（Windows 11 AMD64、Python 3.12），插件 `wechat-0.1.2.zip`。`getupdates` 返回 `errcode=-14`（session timeout）后进入 tight-loop，**每实例约 25 req/s**，日志被刷爆，且**始终不触发二维码重新认证**。既有请求放大，也有用户无法自行恢复的问题。
- 无 fix PR：https://github.com/agentscope-ai/QwenPaw/issues/9368

**中高 — 会话级模型覆盖失效阻塞对话，#9377**
- 见社区热点。无 fix PR：https://github.com/agentscope-ai/QwenPaw/issues/9377

**中 — 父目录含 `#`、`?` 或字面 `%20` 时上传附件路径丢失，#9289**
- 在上游 `a726a3f2` 复现；上传本身成功，但 Console 预览返回 404，或发送给智能体的附件路径与实际不符（URL 编码二次处理问题）。
- **已有 fix PR：#9381** `fix(files): preserve special characters in attachment paths`（size/S，Jack4A，今日提交）
  - https://github.com/agentscope-ai/QwenPaw/issues/9289
  - https://github.com/agentscope-ai/QwenPaw/pull/9381

**中 — 源码安装无法安装 Creator：pip 缺失或低于 26.2.2，#9379**
- 源码安装说明未声明 `pip >= 26.2.2` 前置条件；插件安装器可能通过 `ensurepip` 引导旧版 pip，导致失败且报错信息不含可操作指引。
- **已有 fix PR：#9380**（first-time-contributor, size/XS）：在五种语言 README 中补充 `pip>=26.2.2` 前置说明、为 unsafe-pip 报错加上针对当前 Python 可执行文件的升级命令并补测试
  - https://github.com/agentscope-ai/QwenPaw/issues/9379
  - https://github.com/agentscope-ai/QwenPaw/pull/9380

**中 — exFAT 卷上新 SQLite 库初始化失败，#9383**
- PR 描述：受影响的 exFAT 卷上，新建 SQLite 文件在首次写入后 inode 变化，同一连接后续写入被拒（`SQLITE_READONLY_DBMOVED`），导致 catalog 创建与切换到 WAL 失败。属平台/文件系统相关稳定性问题。
- 待合并 fix PR：https://github.com/agentscope-ai/QwenPaw/pull/9383

**已关闭（今日不再阻塞）：**
- **#9376 [CLOSED]** 决策压缩从未生效：`decision_compact_config` 开启后每次 `changed=False` 并回落普通压缩；根因指向 ReMe 的提问措辞使决策模型对"应裁掉"的证据也回答 keep（实测环境 v2.3.1 + ReMe 0.4.2.0 + NeoHorse-Jev-4B）。标记为 `Close-and-review-later`。
  - https://github.com/agentscope-ai/QwenPaw/issues/9376
- **#8745 [CLOSED]** PawApp 移动端三合一体验问题（session 隔离造成误导、发送报错、输入法遮挡输入框），v2.3.0，创建于 2026-11-14。
  - https://github.com/agentscope-ai/QwenPaw/issues/8745

## 6. 功能请求与路线图信号

1. **长期记忆引用计数归档（#8882，enhancement + Design）** — 已有明确设计方案雏形，关联 #7571。若采纳将改动记忆压缩/生命周期核心逻辑，属中高风险改动；目前**无对应 PR**，是下一版本最可能被讨论纳入的架构类需求。
   - https://github.com/agentscope-ai/QwenPaw/issues/8882
2. **Skydive 风格实时 Computer Use（#9382，Feature）** — 请求跨 Windows/macOS/Linux 的**可选开启**实时交互模式：增量动作、连续本地屏幕捕获 + 智能关键帧选择、用户即时介入。范围跨三平台，实现成本高，短期更像路线图议题而非下一版本内容。
   - https://github.com/agentscope-ai/QwenPaw/issues/9382
3. **单会话内切换执行 Harness（PR #9165，size/XXXL）** — 允许同一聊天在**内置 agent、Codex 与 Claude Code** 之间切换；Console 按聊天存储 Harness 与模型选择；可选 Harness 插件自提供连接与模型配置。该 PR 已挂起 11 天（创建于 2026-12-09），与 #9377 暴露的"会话级模型/环境选择"问题同一层，但体量极大，合并节奏不确定。
   - https://github.com/agentscope-ai/QwenPaw/pull/9165
4. **MCP 文档补充零鉴权远程示例（#9385，Docs）** — 请求在 MCP 文档的 `https://api.example.com/mcp` 占位符旁增加一个**免鉴权、可实时验证**的 Streamable HTTP MCP 示例，降低新用户上手成本。低成本、易落地。
   - https://github.com/agentscope-ai/QwenPaw/issues/9385

**判断：** 下一版本最可能包含的是已配好 PR 的修复项（#9381 路径编码、#9380 pip 前置、#9383 exFAT）与 #9385 文档补充；#8882、#9382、#9165 更可能停留在讨论/评审阶段。

## 7. 用户反馈摘要

- **承诺与体感落差**：#8882 引用 README 的 "Never forgets" 与用户实际反馈的"老忘事、旧条目越堆越多"，是当前最明确的产品层面不满，指向长期记忆质量而非崩溃。
- **卡在无法自助恢复的状态**：#9377（必须回 Console 重选模型）、#9368（永不触发二维码重认证）说明两类故障的共同点是**用户缺乏自恢复路径**——前者要求跳转 Web 控制台，后者连重新认证入口都不出现。
- **安装门槛摩擦**：#9379 显示源码安装路径缺少 pip 版本前置说明，且错误提示不含修复命令，对新贡献者/自部署用户不友好。
- **平台与文件系统边界问题**：#9289（URL 特殊字符）、#9383（exFAT + SQLite/WAL）表明用户真实环境覆盖到 Windows、exFAT 卷、含特殊字符的目录等非主流配置，边缘场景测试仍有缺口。
- **移动端体验集中反馈**：#8745 将 PawApp 三类问题合并提交（会话隔离误导、发送报错、输入法遮挡），反映移动端输入与状态提示是其薄弱环节；该 Issue 今日已关闭。
- **差异化/多工具协作需求**：#9382、#9165 显示部分用户希望 CoPaw 成为**多执行后端（内置 agent / Codex / Claude Code）与跨平台实时控制**的统一入口，而非单一 agent 运行时。

## 8. 待处理积压

- **#8882 长期记忆归档（OPEN，创建于 2026-11-24，已 26 天，7 条评论）** — 讨论最充分的设计议题，但没有维护者明确表态，存在持续发酵风险。
  - https://github.com/agentscope-ai/QwenPaw/issues/8882
- **PR #9165 `feat(harness): switch execution Harnesses within a chat`（OPEN，size/XXXL，创建于 2026-12-09，已 11 天）** — 规模最大、评审成本最高的待合并 PR，长期滞留会影响贡献者预期与相关需求的排期判断。
  - https://github.com/agentscope-ai/QwenPaw/pull/9165
- **PR #8804 `perf(startup): speed up the first chat reply after launch`（OPEN，size/L，创建于 2026-11-18，已 32 天）** — 内容明确且有用户价值（按需导入 Anthropic/Gemini/Playwright，使 OpenAI 兼容文本聊天无需加载这些依赖），但已挂起超一个月，是积压时间最长的性能改进。
  - https://github.com/agentscope-ai/QwenPaw/pull/8804
- **PR #7054 于今日关闭（创建于 2026-08-15）** — 关闭原因未在数据中体现；由于它关联局域网/远程浏览器访问的明确诉求，建议给出公开说明或替代方案，避免需求反复。
  - https://github.com/agentscope-ai/QwenPaw/pull/7054
- **#9376 以 `Close-and-review-later` 关闭** — 根因（ReMe 提问措辞导致决策模型总是 keep）看起来尚未修复，属"待复审"型关闭，需排期挂账以免丢失。
  - https://github.com/agentscope-ai/QwenPaw/issues/9376

---

**数据说明**：本日报仅基于所提供的 CoPaw GitHub 数据（10 条 Issue、6 条 PR、无 Release）。PR 列表中数据未提供评论数与合并状态细节（部分字段为 undefined），因此仅对数据中明确标记 OPEN/CLOSED 与规模标签的条目作出判断。链接沿数据原文以 `agentscope-ai/QwenPaw` 仓库名呈现（部分 Issue 摘要中出现 `agentscope-ai/QwenPaw` / 标题文本中的项目名差异为源数据原样）。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-20

## 1. 今日速览

- 过去 24 小时 Issue 活动 42 条（新开/活跃 14，关闭 28），PR 活动 50 条（待合并 42，已合并/关闭 8），无新版本发布。
- **关闭量（28）显著高于新开量（14）**，说明维护团队正处于批量收敛技术债与 P1/P2 Bug 的清理阶段，积压消化速度良好。
- 讨论热度集中在**凭证/密钥作用域管理**这一条主线：Issue #12373 以 8 条评论居首，且与之相关的 PR #12481、#12482、#12490、#12408、#12596、#12659 等大批同作者（CastelloBrancoTecnologia）PR 在同日集体被同步到同一 master 基线，呈现明显的"大主题分片推进"特征。
- 稳定性方面今日关闭了多个 S1/S2 级阻塞缺陷（MCP 连接毒化、Telegram 监听器卡死、Windows 端口残留、CI 安全卡点），项目健康度在**工程质量与安全加固**方向上改善明显。
- 风险点：42 条待合并 PR 中大量为 `size:XL`、`risk:high` 标记，评审吞吐可能成为瓶颈。

## 2. 版本发布

无。今日无新 Release。值得注意的是 Issue #12320 提及的 `release:v0.9.1` 标签与 #9644"在 v0.9.1 中退役 Lucid 内存后端"已在关闭队列中，表明 v0.9.1 的发布前清理工作正在收尾。

## 3. 项目进展

今日合并/关闭 8 个 PR，其中最重要的两个：

- **PR #10407（已关闭，`size:XL`，vrurg）** — `feat(sessions): add persistent session prompt attachments`。为持久化 Chat 会话新增最多 4 个有界 SQLite prompt 附件，内容可在下一主轮次送达 provider 并在重启后存活。该 PR 标签覆盖 channel、gateway、provider、runtime、skills、tool、web、cli 等几乎所有子系统，是一次**跨层架构级合并**，也是今日对项目前进幅度贡献最大的一笔。
  https://github.com/zeroclaw-labs/zeroclaw/pull/10407
- **PR #11805（已关闭，VladimirLewisII）** — `fix(cli): verify the named-pipe server before sending authorization edits on Windows`。闭合了 Issue #11325（Windows 上 CLI 授权修改无法生效）的链路，属身份与访问控制主线的一个实际落地。注意其摘要说明该分支堆叠在 #11313 之上，仅两个 Windows commit 需要审阅。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11805

配套关闭的 Issue 中，**#9644（退役 Lucid 内存后端，`risk:high`）** 与 **#12320（CI Security job 因 RUSTSEC-2026-0459 在所有构建失败，S1）** 的关闭尤其关键：前者消除了一个每次 store/recall 都会外发调用的架构负担，后者解除了"所有 PR 无法合并、合并队列无法落地"的 CI 死锁。

## 4. 社区热点

按评论数排序的活跃讨论：

| 排名 | Issue | 状态 | 评论 | 话题 |
|---|---|---|---|---|
| 1 | #12373 | OPEN | 8 | 只写式 WebUI 凭证管理 + 作用域密钥引用 |
| 2 | #11553 | OPEN | 6 | 各渠道可靠合并碎片化入站消息 |
| 3 | #9644 | CLOSED | 6 | v0.9.1 退役 Lucid 内存后端 |
| 4 | #11703 | CLOSED | 5 | 延迟工具激活破坏 prompt 缓存 |
| 5 | #10807 | CLOSED | 5 | MCP 连接被一次失败恢复永久毒化 |
| 6 | #12005 | CLOSED | 5 | PowerShell 方言拒绝含裸 `@` 的命令 |
| 7 | #3672 | OPEN | 4 | 工作区文件与内存变更历史 |
| 8 | #9940 | OPEN | 4 | turn-context 引导 agent 使用无法解析的 cron 投递通道 |

- #12373 https://github.com/zeroclaw-labs/zeroclaw/issues/12373
- #11553 https://github.com/zeroclaw-labs/zeroclaw/issues/11553
- #9644 https://github.com/zeroclaw-labs/zeroclaw/issues/9644
- #11703 https://github.com/zeroclaw-labs/zeroclaw/issues/11703
- #10807 https://github.com/zeroclaw-labs/zeroclaw/issues/10807
- #12005 https://github.com/zeroclaw-labs/zeroclaw/issues/12005
- #3672 https://github.com/zeroclaw-labs/zeroclaw/issues/3672
- #9940 https://github.com/zeroclaw-labs/zeroclaw/issues/9940

**诉求分析**：#12373 的摘要本身是一张"开发依赖图"——它指出共享底座是**密钥后端/目录 + 作用域凭证授予 + 工具权限 UI 与其服务端强制契约**。这与当日 6 个同作者凭证类 PR（#12481 OpenBao 供给、#12482 外部云 vault、#12490 作用域 Authorization Token、#12408 Web 管理、#12596 浏览器用户名/密码与 TOTP 独立作用域、#12659 SSH 密码/TOTP 绑定 vault 授予）形成呼应，说明社区正在推动 ZeroClaw 从"单机 agent"向"多租户、可审计、最小权限的 agent 平台"演进。这是当前最强的路线图信号。

**观察**：所有热点 Issue 的 👍 数均为 0。热度完全由评论驱动，说明项目更依赖深度技术辩论而非投票表态，也意味着"群体需求强度"缺少量化信号，维护者需依靠评论内容判断优先级。

## 5. Bug 与稳定性

按严重程度排列（今日有活动者）：

**S1 — 工作流阻塞**

- **#10807 [CLOSED]** MCP 连接被一次失败恢复尝试永久毒化。HTTP/SSE MCP 服务器在工具调用期间短暂不可达（容器重启、systemd 重启、代理重载、笔记本休眠）后，连接即不可恢复。`risk:high`、`tool:mcp`。已关闭。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10807
- **#11608 [CLOSED]** Telegram 监听器可被单个"黑洞"HTTP 请求永久卡死；运行时 HTTP 客户端无请求超时，`listener_health` 能检测到陈旧但无任何机制恢复通道。`priority:p1`。已关闭。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11608
- **#12320 [CLOSED]** `Security` 作业在每次构建失败（RUSTSEC-2026-0459，libsqlite3-sys 0.38.2 / bundled SQLite 3.53.2），导致 `CI Required Gate` 连带失败，**任何 PR 都无法合并**。`release:v0.9.1`。已关闭——今日解除的最关键阻塞。
  https://github.com/zeroclaw-labs/zeroclaw/issues/12320

**S2 — 行为降级**

- **#8800 [CLOSED]** Windows 11：zeroclaw 进程被杀后端口残留（僵尸 LISTENING/CLOSE_WAIT），新 daemon 无法启动。`priority:p1`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/8800
- **#9940 [OPEN]** turn-context 指示 agent 使用一个无法解析的 cron 投递通道；`delivery.channel` 接受别名通道 id 且 cron 投递解析正确，但运行时给 agent 的提示用了错误的通道名，且投递默认值重复同一错误。`priority:p1`、`status:accepted`，**仍开放**。
  https://github.com/zeroclaw-labs/zeroclaw/issues/9940
- **#10782 [CLOSED]** channel 回复意图预检丢弃 LLM usage，导致分类器成本/配额从未被记录。
  https://github.com/zeroclaw-labs/zeroclaw/issues/10782

**S3 — 次要（成本/体验）**

- **#11703 [CLOSED]** 启用 `mcp.deferred_loading = true` 时，通过 `tool_search` 激活延迟工具会改变系统提示词并击穿 prompt 缓存（成本问题）。`agent:prompt`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11703
- **#11917 [OPEN]** Web chat 在收到第一次回复之前收不到 `cron_result` 等实时事件。`gateway/api`。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11917

**安全相关的开放修复 PR**

- **PR #13382 [OPEN]** `fix(sandbox): landlock is unavailable where the kernel will not enforce it`。`LandlockSandbox` 在内核完全未实现 Landlock 时仍报告自身"可用"，且 Linux 上自动检测会优先选择 Landlock。`security`、`risk:high`、`needs-author-action`。
  https://github.com/zeroclaw-labs/zeroclaw/pull/13382
- **PR #11869 [OPEN]**、**#12438 [OPEN]** — SSH 传输复用与原生 Rust task broker，均标记 `risk:high`、`size:XL`、`needs-author-action` / `needs-maintainer-review`。

整体判断：今日关闭的缺陷覆盖了 MCP、Telegram、Windows 端口、CI 四个不同层面，**修复质量方向健康**；但 #9940（P1、已 accepted 但未关闭，创建于 8 月）与 #11917 值得追踪。

## 6. 功能请求与路线图信号

**高置信度——已有配套 PR 支撑**

1. **作用域凭证与密钥管理（最强信号）**。Issue #12373（OPEN，8 评论）+ PR #12408 / #12459 / #12481 / #12482 / #12490 / #12517 / #12596 / #12659。覆盖 WebUI 管理、OpenBao 与外部云 vault 供给、HTTP Authorization Token、浏览器与 SSH 的独立密码/TOTP 作用域。**若这批 PR 能通过评审，几乎确定会进入 v0.9.x 主线**；关键在于 #12373 摘要强调的服务端强制契约与工具权限 UI 必须先落地。
   https://github.com/zeroclaw-labs/zeroclaw/issues/12373

2. **碎片化入站消息的可靠合并**（#11553，OPEN，6 评论）。Signal 会把转发文件与其附带评论作为两条独立消息送达，全局 debounce 默认关闭且按到达时间而非按用户动作计量。请求的是**按渠道的 debounce + 保留附件的批量合并**。`status:accepted`、`priority:p2`。
   https://github.com/zeroclaw-labs/zeroclaw/issues/11553

**中等置信度**

3. **Web 托管文档上传**（#12181，OPEN）。作为 #9488 Phase 2 的首个 Web 切片：文档存于 `<data_dir>/attachments`，通过不透明 `FileId` 经 `RuntimeIngress` 引用，默认关闭。设计约束清晰，落地门槛较低。注意此 Issue 与已合并的 PR #10407（会话 prompt 附件）在概念上互补。
   https://github.com/zeroclaw-labs/zeroclaw/issues/12181

4. **工作区文件与内存变更历史**（#3672，OPEN，4 评论）。项目设计明确鼓励 agent 自我修改（模板写着"This file is yours to evolve"，`AGENTS.md` 指示把行为变更写回文件），但缺少审计/回滚能力。`tool:file`、`tool:memory`、`risk:high`，创建于 2026-03，**已积累 9 个月**，是与凭证作用域并列的另一条治理性需求。
   https://github.com/zeroclaw-labs/zeroclaw/issues/3672

**已落地或接近落地（可作为参照）**

- Matrix 会话可按线程/会话作用域共享历史（#8541，CLOSED）
- Telegram 与 Slack 流式草稿中展示模型推理（#11743，CLOSED）
- OpenAI 支持按 runtime-profile 的 thinking level（#12054，CLOSED）
- 原生 Zulip 通道（PR #12230，OPEN，`channel-zulip` 纳入 `channels-full`，支持事件队列长轮询入站 + REST 出站、DM/群 DM/stream topic、`mention_only`）
  https://github.com/zeroclaw-labs/zeroclaw/pull/12230

## 7. 用户反馈摘要

**痛点（不满意）**

- **安全边界不够细**：多份 Issue 指向 agent 可以持有并在无约束前提下使用凭证。#12373 明确要"只写式"凭证管理——用户不希望 WebUI 能读回密钥明文；#12490 / #12596 / #12659 都要求按工具、按认证类型（密码 vs TOTP）分别授权。这反映的现实场景是：团队想让 agent 访问邮件 CLI、浏览器登录、SSH 目标，但不愿给出一把万能钥匙。
- **渠道可靠性**：Signal 转发文件+评论被拆成两条（#11553）、Telegram 单个网络黑洞即永久卡死（#11608）、Windows 上进程退出后端口不放（#8800）。用户的实际环境是**长时运行 + 不稳定的网络与容器编排**，而非理想化的稳定链路。
- **不可观测与不可逆**：prompt 缓存被击穿（#11703）、分类器成本未计入 usage（#10782）、agent 自我修改无历史记录（#3672）。用户关心的是**账单可见性与行为可追溯性**。
- **平台一致性**：PowerShell 方言对含裸 `@` 的参数直接拒绝，导致已加入白名单的邮件 CLI 不可用（#12005，Window

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*