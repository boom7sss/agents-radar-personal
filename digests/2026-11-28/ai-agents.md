# OpenClaw 生态日报 2026-11-28

> Issues: 268 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-11-28 18:15 UTC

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

# OpenClaw 项目日报 · 2026-11-28

## 1. 今日速览

项目今日维持高强度运转：24 小时内 Issues 更新 268 条（新开/活跃 170、关闭 98），PR 更新 500 条（待合并 263、已合并/关闭 237），并发布 v2026.12.1-beta.1 预发布版本。重心明确落在**更新与升级链路重构**（prepared-release 更新路径、无停机包更新、prompt cache 复用）以及 **Gateway 内存/启动稳定性**两个方向。合并活动以测试基建清理（vincentkoc 系列）和 iOS 界面修复（vyctorbrzezowski 系列）为主，属于稳健推进而非大功能落地。需关注的高风险信号包括多个 P0/P1 级升级失败的残留问题、Gateway 内存增长与启动内存问题，以及大量 P2/P3 级长期开放 Issue 的积压压力。整体健康度：**活跃度高、维护负载重、升级可靠性仍是主要风险面**。

## 2. 版本发布

### v2026.12.1-beta.1

来源提供的 Release 说明中仅可见部分内容，以下为其中列出的要点：

- **Updates（更新机制）**：Git 安装改为使用 prepared releases（预置发布包）与常驻 launcher；包更新可在不停止正在提供服务的 Gateway 的情况下完成准备。（#203194, #203497，致谢 @obviyus）
- **Prompt caching**：compaction 在跨路由时复用热 prompt cache，且为只读（原文在此处截断，后续细节未提供）。

**破坏性变更 / 迁移注意事项**：提供的材料未说明任何破坏性变更或迁移步骤，无法确认。鉴于该版本重构了更新路径（prepared release、常驻 launcher、无停机包更新），建议在正式环境升级前先在测试实例验证，并关注下方第 5 节中与更新激活、回滚相关的历史 Issue。该版本为 beta.1 预发布，非稳定版。

## 3. 项目进展

今日已合并/关闭的 PR 共 237 条，提供的 20 条 PR 明细中可明确识别的关闭项为：

- **#207534 [CLOSED] fix: show provider refusals after tool work** —— 修复工具执行后 provider 拒绝完成回合时，界面仅显示 "No answer was returned" 而隐藏拒绝原因的问题，使用户能看到回合终止原因及工具动作已执行的提示。链接：openclaw/openclaw PR #207534

其余可见 PR 均为 OPEN 状态，主要构成为：
- **测试基建清理**（vincentkoc，#207655、#207644、#207646、#207643、#207652、#207651、#207658）：移除未使用的 fixture 参数与不可达分支，无用户可见变化，属于降低测试维护成本的持续性清理。链接：openclaw/openclaw PR #207646
- **iOS 体验修复**（vyctorbrzezowski，#207480、#207474、#207471、#207467、#207488、#207641）：Provider 账户详情、侧栏未读/运行指示器对齐、Ultrafast 双闪电标识、聊天菜单玻璃圆底、长消息展开保持阅读位置、搜索结果位置稳定与归档项排序。链接：openclaw/openclaw PR #207474
- **Web UI 终端面板**：agent 打开的终端不再被默认会话列表遮挡（#207654）；**templates 子命令 JSON 的 `ok` 字段统一**（#207653，关闭 #198852）；**CLI 回合续跑**：工具向自身聊天投递消息后回合继续（#207645，关闭 #207616）；**网关插件重载测试时限隔离**（#207647）。链接：openclaw/openclaw PR #207654

**整体推进评估**：今日合并侧以低风险清理与前端/客户端打磨为主，重大功能推进主要体现在仍在讨论/开发中的更新链路重构（Issue #204775），尚未在本次数据中体现为已合并的 PR。

## 4. 社区热点

1. **#204775 [OPEN] Design: prepared-release updates (state, ownership and plan)** —— 66 评论，今日讨论最活跃。追踪 `main` 分支更新路径的设计与落地状态，目标是让用户从 Control UI 点击 Update 或运行 `openclaw update` 即可完成更新。链接：openclaw/openclaw Issue #204775
   - **背后诉求**：社区对更新流程的可靠性、状态/所有权语义与可回滚性高度关注，此 Issue 实质是更新体系重构的"设计中枢"。

2. **#197083 [OPEN][P0] Post-install Doctor WAL publication verification leaves 11.3 update partially finalized** —— 41 评论。npm 从 2026.11.1 升级到 2026.11.3 后新核心被激活，但 post-install Doctor 报 `SQLite WAL commit publication could not be verified`，且更新器以 `state-migrated-no-rollback` 拒绝回滚。链接：openclaw/openclaw Issue #197083
   - **背后诉求**：升级后处于"半完成"状态且无法回滚，是典型的发布阻断级 UX 问题。

3. **#178359 [OPEN][P1] doctor --fix --non-interactive 15+ 分钟无输出挂起（2026.10.3, macOS）** —— 33 评论，标记为 crash-loop。链接：openclaw/openclaw Issue #178359

4. **#192547 [OPEN][P2] Reduce Gateway startup memory on constrained ARM64 hosts** —— 30 评论。Gateway 在 1 GiB 内存限制下可进入 ready，但在首次真实模型响应前即 OOM。链接：openclaw/openclaw Issue #192547

5. **#50093 [OPEN][P1] WhatsApp: Backfill missed messages after reconnection** —— 21 评论。WhatsApp Web 断连重连后，断连窗口内群组消息既不投递也不记录。链接：openclaw/openclaw Issue #50093

**分析**：热点高度集中在"**升级/运维可靠性**"与"**内存约束下的可运行性**"，二者都是自托管个人助手场景的核心体验门槛；消息通道（WhatsApp、Telegram）的消息丢失类问题则长期占据高优先级讨论。

## 5. Bug 与稳定性

按严重程度排列（P0/P1 在前）：

| 级别 | Issue | 问题 | 是否有 fix PR |
|---|---|---|---|
| P0 | #197083 | 2026.11.3 升级后 Doctor WAL 校验失败，更新处于半完成且拒绝回滚（ux-release-blocker） | 标注 `no-new-fix-pr` |
| P0 | #190563 | 无法恢复暂停的 Codex 会话："Provider review no longer matches the native thread"（回归，ux-release-blocker） | `no-new-fix-pr` |
| P1 | #178359 | `doctor --fix --non-interactive` 挂起 15+ 分钟无输出（crash-loop） | `no-new-fix-pr` |
| P1 | #50093 | WhatsApp 重连后不补投断连期间消息（message-loss） | `no-new-fix-pr` |
| P1 | #181432 | 2026.10.5 基线 RSS ~1.9 GB、SQLite 事务超时（message-loss / crash-loop） | `needs-info` |
| P1 | #181662 | npm 更新期间 Gateway 停机约 19 分钟，且逐版本恶化 | `no-new-fix-pr` |
| P1 | #195497 | v2026.11.1 Gateway 进程 17 小时内存涨至 ~3G（crash-loop） | `no-new-fix-pr` |
| P1 | #200148 | 2026.11.3 macOS 进程内 `/restart` (SIGUSR2) 永久挂起，端口关闭但 pid 存活，launchd 不重启 | `no-new-fix-pr` |
| P1 | #206669 | Windows SQLite 完整性检查 worker 存活不退出，每次启动等待 300s（回归） | `no-new-fix-pr` |
| P1 | #203442 | 2026.11.4 → 2026.11.10-beta.1 激活时 Doctor 报插件未准备 | `no-new-fix-pr` |
| P2 | #92473 | 模型 fallback 提示泄漏到外部用户可见渠道 | `no-new-fix-pr` |
| P2 | #138528 | stuck-session 恢复丢弃 blocked_tool_call 分类，cron 中止无原因 | `fix-shape-clear` |
| P2 | #163107 | HEIC `view_image` 无外部转换器时失败，每次尝试残留 ~250–400 MB RSS | `no-new-fix-pr` |
| P2 | #200781 | 2026.11.5 Control UI Sessions 侧栏只渲染 agent 头，无会话行 | `no-new-fix-pr` |
| P2 | #191855 | macOS 26.3 上更新器误报 EACCES，state capture 在 root 属主 `.fseventsd` 上拒绝 | `linked-pr-open` |
| P2 | #207576 | Memory Wiki 提示"仪表盘重建中"，但 wiki doctor 报告 vault 健康 | `fix-shape-clear` |
| P2 | #207486 | 隔离调度 agentTurn 请求的 exec 能力被拒，却上报 status ok | `needs-info` |

**小结**：修复 PR 覆盖率明显不足——上表 P0/P1 共 10 项中 9 项标注 `no-new-fix-pr`，仅 #191855、#138528、#207576 有 `linked-pr-open` / `fix-shape-clear` 信号。更新链路（#197083、#181662、#203442、#191855）与内存问题（#181432、#195497、#192547）是最需优先处置的两簇。

## 6. 功能请求与路线图信号

- **#204775 prepared-release 更新设计**：与 v2026.12.1-beta.1 中的 "prepared releases + 常驻 launcher + 无停机包更新" 直接对应，已进入落地阶段，是最确定的下一版本候选方向之一。链接：openclaw/openclaw Issue #204775
- **#76493 SecretRef 对象支持 `mcp.servers[].env`**（15 评论，👍6，今日👍最高）：当前 schema 仅允许 `string|number|boolean`，拒绝 SecretRef，阻碍安全最佳实践。已有 `needs-security-review` / `needs-product-decision` 标记，属路线图高价值项。链接：openclaw/openclaw Issue #76493
- **#138990 前台 WebChat 长任务的强制 checkpoint 与有界让出**：为长时 agent 运行提供静默时间/工具调用预算后的状态发布与让出策略，与"可观测性/可控性"方向一致。链接：openclaw/openclaw Issue #138990
- **#107433 `openclaw backup` 支持清单化的有意省略**（9 评论）：对受保护/可重建运行时路径做 fail-closed 处理，涉及安全审查。链接：openclaw/openclaw Issue #107433
- **#137110 Telegram `sendDice` 支持**（11 评论，`linked-pr-open`）：已有开放 PR 关联，可能性较高。链接：openclaw/openclaw Issue #137110
- **#130247 Cron 结束条件（`--until` / `--max-runs`）与累计运行计数**（12 评论）：调度器缺少终止语义。链接：openclaw/openclaw Issue #130247

**判断**：更新链路（#204775）已在 beta 中体现，确定性最高；#137110 有 linked PR；#76493、#107433 因需安全审查，短期落地不确定性较大；#138990、#130247 仍处产品决策阶段。

## 7. 用户反馈摘要

- **升级是最集中的不满来源**：用户反复报告升级后 Gateway 长时间停机（#181662 约 19 分钟且逐版本恶化）、半完成状态无法回滚（#197083）、误报权限错误（#191855）、激活后 Doctor 失败（#203442），以及离线更新在 Gateway 停止后于 media-persistence 阶段失败（#158373）。核心诉求是"可预期、可回滚、不停机"的更新体验。
- **资源受限环境是真实使用场景**：用户在 1 CPU、无 swap、1 GiB cgroup 的 ARM64 主机上运行 Gateway（#192547），也在 Ubuntu 24.04 + systemd 用户服务上遭遇 17 小时涨至 3G 的内存增长（#195497），以及升级后基线 RSS 从 ~300 MB 升至 1.89 GB（#181432）。
- **消息通道的可靠性诉求**：WhatsApp 断连期间群组消息完全丢失且无记录（#50093），对以消息通道为入口的个人助手是根本性缺陷。
- **CLI/运维工具的"卡死"体验**：`doctor --fix --non-interactive` 无输出挂起 15 分钟以上（#178359）、进程内 `/restart` 后 pid 存活但端口关闭且 launchd 不重启（#200148），用户对"无反馈的长时间等待"反应强烈。
- **控制台与可观测性细节**：Sessions 侧栏无会话行（#200781）、Memory Wiki 提示重建中而 doctor 报告健康（#207576）、模型 fallback 内部提示泄漏至外部渠道（#92473）。
- **多语言体验**：已关闭的 #79223 反映 Dream Diary 输出恒为英文，非英文工作区用户得到混合语言内容。
- **正向信号**：v2026.12.1-beta.1 的 prompt cache 跨路由复用与只读 compaction、以及 #207534 让 provider 拒绝原因可见，均直接回应用户对"可解释性"的期待。

## 8. 待处理积压

以下为长期开放、且与高优先级影响绑定的项，建议维护者优先安排：

- **#50093**（创建 2026-03-19，21 评论，P1，message-loss）：WhatsApp 重连补投，开放逾 8 个月，仍 `no-new-fix-pr`。链接：openclaw/openclaw Issue #50093
- **#76493**（创建 2026-05-03，15 评论，👍6，diamond lobster）：SecretRef 支持，涉及安全审查与产品决策，已积压近 7 个月。链接：openclaw/openclaw Issue #76493
- **#112638**（创建 2026-07-22，14 评论，diamond lobster）：`session.maintenance` enforce 模式下 thread/channel 条目豁免回收，导致存储无界增长。链接：openclaw/openclaw Issue #112638
- **#107433**（创建 2026-07-14，9 评论）：backup 有意省略清单，需安全审查。链接：openclaw/openclaw Issue #107433
- **#130247**（创建 2026-08-26，12 评论，标记 stale）：Cron 无结束条件与累计计数。链接：openclaw/openclaw Issue #130247
- **#138528**（创建 2026-09-04，11 评论，stale，diamond lobster）：stuck-session 恢复丢弃 blocked_tool_call 分类，导致 cron 中止无原因可查。链接：openclaw/openclaw Issue #138528
- **#158144**（创建 2026-09-25，7 评论）：claude-cli 长会话锁定到已达周限的 Anthropic profile，每回合降级 fallback 而不切换下一 auth.order profile。链接：openclaw/openclaw Issue #158144
- **#178359**（创建 2026-10-20，33 评论，P1 crash-loop）：doctor 挂起，评论数高但无 fix PR。链接：openclaw/openclaw Issue #178359
- **#181662 / #181432**（均创建 2026-10-23，P1）：更新停机时长恶化与基线内存暴涨，均无 fix PR。链接：openclaw/openclaw Issue #181662

**健康度提示**：今日 500 条 PR 更新中 263 条待合并，而多项 P0/P1 缺陷标注 `no-new-fix-pr`，说明维护带宽更多流向迭代与清理而非缺陷收敛，建议对 P0 项（#197083、#190563）建立明确的修复归属。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析
**数据日期：2026-11-28｜样本：12 个项目（9 个有活动，3 个静默）**

---

## 1. 生态全景

个人 AI 助手开源生态正处于**"功能竞赛转向运维可靠性竞赛"的分水岭**：头部项目（OpenClaw、Hermes Agent、ZeroClaw）日 PR 吞吐达 45–500 条，但新一轮高频 Issue 已从"缺功能"转向"升级半完成、会话卡死、内存暴涨、状态假绿"等**生产可用性缺陷**。同时，单一 gateway/常驻进程 + 多 profile 共享的部署形态成为主流真实用法，把事件循环阻塞与跨重启一致性推为共同技术债。生态另一端，PicoClaw 出现社区自建 fork 公告、多个 Tail 系项目（NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw）零活动，显示**长尾项目正快速沉寂、维护带宽向头部集中**。整体呈现"三档分化：高吞吐头部 / 小步打磨中段 / 静默长尾"。

---

## 2. 各项目活跃度对比

| 项目 | Issues（开/关） | PR（待合并/合并关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 268（170 开 / 98 关） | 500（263 / 237） | v2026.12.1-beta.1 | 活跃度极高；升级可靠性为主要风险，P0/P1 多为 `no-new-fix-pr` |
| **Hermes Agent** | 50（49 / 1） | 50（44 / 6） | v0.23.5 + canary | 高吞吐但**关闭率 2%、合并率 12%**，积压固化预警；P1 网关修复已在 PR 队列 |
| **ZeroClaw** | 8（7 / 1） | 45（44 / 1） | 无 | 缺陷响应有效（1 个 S1 闭环），但**合入吞吐远落后提出速度** |
| **CoPaw** | 7 | 7（含 1 合并/关闭） | 无 | 中等偏上；Bug 报告质量高，Windows 桌面端问题集中且无 fix PR |
| **NanoBot** | 5（全开） | 2（1 / 1） | 无 | 中等偏活跃；3 条 Bug 均无 fix PR，修复链路未闭环 |
| **NanoClaw** | 4（3 / 1） | 6（5 / 1） | 无 | 中等；无高危未修缺陷，5 个修复 PR 长期待合并 |
| **PicoClaw** | 3（2 / 1） | 6（1 / 5） | 无 | 偏低；**社区 fork 公告**，主要风险在维护响应与路线透明度 |
| **LobsterAI** | 0 | 2（均 CLOSED，无合并记录） | 无 | 低—中；社区静默，净增量不可确认 |
| NullClaw / IronClaw / TinyClaw / Moltis / ZeptoClaw | 无活动 | 无活动 | 无 | 静默 |

---

## 3. OpenClaw 在生态中的定位

**社区规模绝对领先**：日 Issues 更新 268 条、PR 更新 500 条，约为次活跃者（Hermes 50/50、ZeroClaw 8/45）的一个数量级。其单日讨论最热 Issue（#204775，66 评论）已超过多数项目全月评论总和，是生态事实上的参照系与议题定义者。

**技术路线差异**：
- **更新链路自研重构**——OpenClaw 将"prepared releases + 常驻 launcher + 无停机包更新 + prompt cache 只读复用"作为核心专题（#204775、v2026.12.1-beta.1），这是其他项目尚未系统化的能力；对比 Hermes 的零停机升级请求（#71023）仍停在 needs-decision。
- **Gateway 内存约束**——OpenClaw 直面 1 GiB cgroup / ARM64 受限主机场景（#192547、#181432），把资源可运行性当作一等公民；这在其 P0/P1 缺陷表中占比显著。
- **稳健推进风格**——合并侧以测试基建清理（vincentkoc 系列）与 iOS 打磨为主，功能落地偏保守。

**短板对照**：OpenClaw 的"高强度运转"伴随维护带宽错配——P0/P1 共 10 项中 9 项 `no-new-fix-pr`，而 Hermes/ZeroClaw 均已见 P1 修复 PR 及 S1 闭环（如 ZeroClaw #12188、Hermes #150927）。即 **OpenClaw 在规模与议题领导力上领先，但在缺陷收敛速度上正被中段项目追赶**。

---

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **升级/更新可靠性** | OpenClaw、Hermes、PicoClaw | 不停机升级、可回滚、半完成状态可恢复：OpenClaw #197083（WAL 校验失败拒绝回滚）、#181662（停机 19 分钟且逐版本恶化）；Hermes #71023（`hermes update` 杀死 subagent）；PicoClaw 升级路径不透明 |
| **Gateway/事件循环稳定性** | OpenClaw、Hermes、ZeroClaw | 内存增长与同步 I/O 阻塞：OpenClaw #195497（17h 涨至 3G）、#192547；Hermes P1 修复 PR #150927/#157896（21 profile、每日 4 次 watchdog 杀进程）；ZeroClaw #12766（启动期 /health 无响应被探针重启） |
| **Provider 兼容层契约** | ZeroClaw、NanoBot、PicoClaw | 逐 provider 验证：ZeroClaw #12104（OpenAI Responses）、#12774（OpenRouter）工具结果图像附件被降级为纯文本；NanoBot #6825（Gemini OpenAI-compat 流式 tool_calls 合并）、#6817（Claude 路径缓存标记丢失）；PicoClaw #238（Claude 空工具名 400）、废弃的 #1158（Anthropic 原生协议） |
| **凭证/密钥管理** | NanoClaw、OpenClaw | 外部密钥源与单一可信源：NanoClaw #4584→#4586（HashiCorp Vault 直连凭证网关消除双重注册）；OpenClaw #76493（SecretRef 支持 `mcp.servers[].env`，当前 schema 拒绝） |
| **会话状态跨重启一致性** | Hermes、ZeroClaw、NanoClaw | 会话/投递状态不可失真：Hermes #157169（FIFO 永久卡死）、#134092（`delivery_queued` 悬挂）；ZeroClaw #12187（轮次规范化永久污染会话）；NanoClaw #4587（发送失败误记为已送达） |
| **"假绿"状态信号** | ZeroClaw、OpenClaw、NanoClaw | 健康/成功反馈与实际不符：ZeroClaw #12767（MCP 缺失但 /health 绿）、#12782（supersede 静默成功）；OpenClaw #207576（Memory Wiki 提示重建但 doctor 报健康）；NanoClaw #4583（安装器配置错误） |
| **工具规模化与分层暴露** | NanoBot、OpenClaw | NanoBot #6824（每次请求发送全部工具定义成本高、通用搜索又隐藏整库）、#1012（子代理可配置工具）；OpenClaw #138990（长任务强制 checkpoint 与有界让出） |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全能个人助手 + 更新/内存工程化 | 自托管重度用户、受限硬件部署者 | 常驻 launcher + prepared release；Gateway 中心化；跨路由 prompt cache 复用 |
| **Hermes Agent** | 统一网关多 profile 生产部署 | 多配置共享单 gateway 的运维者（21 profiles/VPS） | 单一 gateway 进程聚合 CLI/TUI/Desktop/机器人/cron/Kanban |
| **ZeroClaw** | 多 provider 兼容 + RPC 契约 | 自动化客户端集成方 | Rust 实现；RPC 拒绝原因稳定化、桌面 computer-use 协议 |
| **CoPaw** | Console 前端体验 + 本地模型 GPU 控制 | 桌面端中文用户、MCP 配置者 | Tauri/WebView2 内嵌前端；llama.cpp GPU 三件套（PR #8649 单点阻塞） |
| **NanoBot** | 多模型兼容 + 视觉输入 + MCP 工具发现 | 接 Gemini/Claude 兼容端点的开发者 | 技能统一 CRUD（#3137）；按服务器目录发现工具（#6824） |
| **NanoClaw** | 凭证网关 + WhatsApp 通道 | 依赖 Vault 的个人助手运维者 | OneCLI 凭证网关 + HashiCorp Vault 集成诉求 |
| **PicoClaw** | Anthropic 协议 + 新 provider 接入 | 网络受限 / 代理环境用户 | Go 实现；代理一致性缺陷（#3477） |

---

## 6. 社区热度与成熟度

**三档分层：**

- **快速迭代档（高吞吐、缺陷与新功能并行）**：OpenClaw、Hermes Agent、ZeroClaw。三者 P0/P1/S1 缺陷仍在持续冒出（OpenClaw #197083/#190563；Hermes 网关事件循环；ZeroClaw 当日新增 2 个 S1），但修复链路形态不同——ZeroClaw 已见 S1 闭环，Hermes 有 P1 修复 PR 队列，OpenClaw 则 9/10 项 `no-new-fix-pr`。

- **质量巩固档（小步修复、前端打磨为主）**：CoPaw、NanoClaw、NanoBot。共同特征是当日无大功能落地，焦点在 Console 渲染、邮箱轮询、WhatsApp 时序等体验与稳定性；修复 PR 存在但长期待合并（NanoClaw 三个 PR 挂起 6 天、CoPaw #7211 逾 3 个月）。

- **维护风险档**：PicoClaw（#3417 社区自建 fork 公告 + 3 月批量 PR 集中关闭）；LobsterAI（社区静默、2 PR 均为关闭态无合并记录）。

- **静默长尾**：NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw 零活动，提示生态正加速向头部收敛。

---

## 7. 值得关注的趋势信号

1. **"生产可用性"取代"功能广度"成为竞争焦点**。多项目最高优先级缺陷均为运维层：升级半完成不可回滚（OpenClaw #197083）、每日 watchdog 杀进程（Hermes #157896 现场 81 卡状态未知）、会话永久污染（ZeroClaw #12187）。**对开发者的启示**：更新路径的可回滚性与事件循环的 I/O 隔离，应作为 agent 框架的一等架构约束，而非事后补丁。

2. **"状态不可信"是反复出现的设计反模式**。静默成功与假绿信号横跨四项目：ZeroClaw #12767（/health 绿但 MCP 缺失）、#12782（supersede 静默成功）、NanoClaw #4587（失败记为已送达）、CoPaw #8969（HTTP 200 但配置未生效）。**启示**：健康检查与投递确认必须有 fail-closed 语义与可观测断言，避免"绿色假象"。

3. **Provider 兼容层需要逐 provider 回归矩阵**。ZeroClaw（OpenAI Responses、OpenRouter）与 NanoBot（Gemini、Claude 兼容端点）独立报告同类症状——工具结果中的图像附件被降级为纯文本、流式 tool_calls 拼接错误、缓存标记丢失。**启示**：多模态工具输出与 OpenAI 兼容层应抽象为统一序列化层并建回归集，而非各 provider 各自修补。

4. **凭证管理正从应用层外溢到基础设施层**。NanoClaw #4586 要求 Vault 作为唯一可信源消除双重注册、OpenClaw #76493 要求 schema 接受 SecretRef。**启示**：agent 的密钥解析需支持外部密钥管理器的引用语义，安全最佳实践正成为路线图高价值项（但均伴随 `needs-security-review`，落地周期长）。

5. **工具数量膨胀催生"分层暴露"架构需求**。NanoBot #6824 直陈"全量发送太贵、通用搜索又隐藏整库导致模型转调 shell"的双输困境，与 #1012 子代理专用工具集、OpenClaw #138990 长任务预算让出形成呼应。**启示**：下一阶段 agent 框架的差异化点在**工具检索与上下文预算管理**，而非工具数量本身。

6. **贡献者基础设施摩擦被低估**。CoPaw #8968（Windows 全量 pytest 挂起）与 #8965/#8966 三个首次贡献者 PR 同现，ZeroClaw 报告人主动标注 Rust 版本与 flake 工具链——高质量外部贡献存在，但测试基建的可运行性直接决定转化率。

---

*说明：本报告严格基于所提供 2026-11-28 各项目日报数据；PR 评论数缺失、PR 关闭未区分合并/放弃、部分 Release 说明截断等情况均已在对应项目处标注，未作推断性补全。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-11-28

## 1. 今日速览
过去24小时项目保持小幅活跃：5 条 Issue 更新（全部为新开/活跃）、2 条 PR 更新（1 条待合并、1 条已关闭），无新版本发布。今日讨论集中在模型兼容性（Gemini、Claude 经 OpenAI 兼容端点）与视觉输入稳定性，共 3 条 Bug 报告，均尚无对应 fix PR。功能侧，MCP 工具目录发现 PR 待合并，显示项目在多工具生态集成上持续投入。整体健康度：中等偏活跃，但 Bug 修复响应链路尚未形成闭环。

## 2. 版本发布
无新版本发布。

## 3. 项目进展
- **[CLOSED] PR #3137** `feat(skills): Add unified manage_skill tool for skill CRUD operations`（作者 power88）
  https://github.com/HKUDS/nanobot/pull/3137
  该 PR 以统一的 `manage_skill` 工具替换分散的文件系统式技能操作，内置技能只读，写操作被限制在特定范围。状态为 CLOSED 且带 `conflict` 标签，数据未说明是否为合并关闭，需维护者确认最终处置方式。
- **[OPEN] PR #6824** `feat(mcp): discover tools from a connected server directory`（作者 chengyongru，标签 enhancement/performance/feature/priority: p2）
  https://github.com/HKUDS/nanobot/pull/6824
  针对"每次请求都发送全部工具定义成本高、而用通用搜索隐藏整个库又导致模型转去调用 shell"的矛盾，提出按已连接服务器目录发现工具。与今日 Issue #1012（子代理可配置工具）方向一致，反映项目正推进工具/能力的分层暴露机制。

## 4. 社区热点
今日整体评论量低（单条最多 3 条评论），未见高反应（👍 均为 0）讨论。
- **Issue #1012** `Add subagent profiles with configurable tools and skills`（评论 3，stale）
  https://github.com/HKUDS/nanobot/issues/1012
  诉求：当前所有子代理共享同一模型与工具、无预加载技能，无法定义研究型、编码型等专用子代理。该 Issue 创建于 2026-02-22、已标记 stale，但今日仍有更新，说明需求长期存在却缺维护者跟进。
- **Issue #6805** `Vision: large inbound images fail silently`（评论 2）
  https://github.com/HKUDS/nanobot/issues/6805
  用户以 iPhone 典型照片（约 4032×3024、约 4 MB JPEG）复现，上传成功但随后失败，涉及 provider 502 后无图静默重试。反映真实多模态使用场景下的可靠性缺口。

## 5. Bug 与稳定性
按影响范围排序，均无 fix PR 关联：

1. **高 — Issue #6825** `Gemini OpenAI-compat tool-call failures`
   https://github.com/HKUDS/nanobot/issues/6825
   经 Gemini `v1beta/openai/chat/completions` 时，流式并行 `tool_calls` 被合并进槽位 0；压缩后历史以 `tool_calls` 开头触发 400。直接影响工具调用会话，属功能性中断。

2. **中高 — Issue #6805** `Vision: 大图静默失败`
   https://github.com/HKUDS/nanobot/issues/6805
   provider 502 后静默去掉图片重试，用户无感知降级；请求新增可配置最大图片尺寸/更强降采样。

3. **中 — Issue #6817** `History cache_control marker dropped after textless tool call (Claude OpenAI-compatible path)`
   https://github.com/HKUDS/nanobot/issues/6817
   历史以无文本的 assistant tool call 结尾时，历史 `cache_control` 断点丢失，仅首条保留。属成本/缓存效率类回归，不中断功能。

4. **低 — Issue #6827** `WebUI/TUI: 粘贴的路径转附件后丢失原位`
   https://github.com/HKUDS/nanobot/issues/6827
   如"A.png 不变，仅改 B.png"被拆为两个附件并丢失指代位置。属交互体验缺陷，今日新开，暂无评论。

## 6. 功能请求与路线图信号
- **子代理专业化（Issue #1012）**：可配置工具与预加载技能的子代理档案。PR #6824 的"按需发现工具"思路与其互补，但 Issue 已 stale 近 9 个月，进入下一版本的可能性取决于维护者是否重新排期。
- **视觉输入可配置上限（Issue #6805）**：可配置最大图片尺寸与更强降采样，属明确的工程化增强，实现成本较低。
- 今日无新提交的功能类 PR 直接对应上述任一请求。

## 7. 用户反馈摘要
- **多模型兼容痛点突出**：用户将 NanoBot 接入 Gemini、Claude 的 OpenAI 兼容端点，暴露出流式工具调用拼接、空文本工具调用后的缓存标记、上下文压缩后请求格式三类问题，指向"兼容层需按 provider 逐一验证"的现实需求。
- **多模态可靠性**：普通手机照片级别的输入即可触发静默失败，用户期望可见的错误提示与可调参数，而非无提示降级。
- **工具规模化的成本焦虑**：PR #6824 描述用户不希望"每次请求都发送全部工具定义"，也不接受"整个库被通用搜索隐藏"，反映工具数量增长后的检索与成本平衡诉求。
- **交互细节**：WebUI/TUI 中路径转附件丢失上下文位置，影响多图编辑类对话的可读性。
- 今日评论量少，未观察到正面满意度反馈或明确的负面情绪集中表达。

## 8. 待处理积压
- **Issue #1012**（stale，创建 2026-02-22，至今约 9 个月）
  https://github.com/HKUDS/nanobot/issues/1012
  子代理档案需求明确、今日仍有评论，但长期未推进，建议维护者给出接受/拒绝或拆分结论。
- **PR #3137**（CLOSED，conflict，创建 2026-04-14）
  https://github.com/HKUDS/nanobot/pull/3137
  技能 CRUD 统一化方向与今日 PR #6824 的工具治理主题相关，建议确认是否因冲突关闭以及是否重新提交。
- **Issue #6805**（创建 2026-11-25，评论 2）
  https://github.com/HKUDS/nanobot/issues/6805
  高影响视觉问题尚无 fix PR，建议优先安排响应。

---
数据来源：HKUDS/nanobot GitHub Issues/PR 更新（2026-11-28）。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-11-28

## 1. 今日速览

项目维持高强度运转：24 小时内 50 条 Issue 更新（49 新开/活跃、仅 1 关闭）与 50 条 PR 更新（44 待合并、6 合并/关闭），同时发布 2 个版本。活动高度集中在 gateway 会话状态、投递一致性与 cron 生命周期等稳定性主线上，说明当前处于"统一网关（#106742）合并后"的持续收尾期。Issue 关闭率极低（2%）、PR 合并率偏低（12%），积压压力明显，维护压力预警。新增 P1 级 PR 集中在 gateway 事件循环阻塞问题，是当前最值得关注的健康度风险点。

## 2. 版本发布

**v0.23.5（2026-11-27，正式版）**
- 性质：补丁版本，将 v0.23.4 以来约 338 个已合并 PR 汇总为稳定发布。
- 覆盖渠道：GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker、Hermes Cloud。
- 破坏性变更：发布说明未提及。
- 迁移注意：该窗口的完整整理版说明将随 v0.24.0 提供；v0.23.5 本身说明较简略。

**canary.20261128T064458Z-v0.23.5（2026-11-28，金丝雀）**
- 基于 v0.23.5 的每日金丝雀构建，含 Hermes Desktop 下载表（macOS Apple Silicon DMG 等）。
- 属预发布通道，不建议生产环境采用。

## 3. 项目进展

今日合并/关闭的 PR 中可见的关键项：

- **#57400（CLOSED）** `fix(steer): prevent false-positive prompt injection warnings from STEER_CHANNEL_NOTE`：修复模型在工具输出中发现"仿冒指令"时反复生成可见注入告警、在上下文中累积的问题。属 agent 核心提示构建层修正，带 sweeper:blast-massive 风险标签，影响面较大。
- **#83729（CLOSED，Issue）** Desktop 中历史会话重启后打开为空白线程（后端数据完好，新建窗口可恢复）——长期挂起的 P2 桌面端问题得到关闭。

整体看，今日合并量小（6 条），项目向前推进主要依赖此前已并入 v0.23.5 的约 338 个 PR；当日增量以修复提交为主，方向聚焦网关与桌面端稳定性，而非新能力交付。

## 4. 社区热点

- **#143547（90 条评论，P2）** 统一网关 #106742 合并后的遗留问题追踪：CLI、TUI、Desktop、API server、编辑器、消息机器人、cron、Kanban 等全部本地会话集中到单一 gateway 进程后出现的一系列问题。
  链接：https://github.com/NousResearch/hermes-agent/issues/143547
  分析：这是当前社区讨论的绝对中心。诉求是希望维护方给出系统性的迁移后稳定性清单与优先级，而非零散修复。

- **#134092（11 条评论）** cron 任务在 Bot Chat 投递已完成后仍停留在 `delivery_queued` 状态。
  链接：https://github.com/NousResearch/hermes-agent/issues/134092

- **#134779（9 条评论）** 短 CJK 查询的 `session_search` 会走 LIKE 回退扫描全量消息，SQLite 操作可能超出工具超时（实测约 420 秒）。
  链接：https://github.com/NousResearch/hermes-agent/issues/134779

- **#150969（7 条评论）** 插件中心为无关安装重复解析目录（list 93 秒 / RPC 30 秒超时）。
  链接：https://github.com/NousResearch/hermes-agent/issues/150969

- **#71023（7 条评论，👍1）** 实时升级需求：`hermes update` 会杀死所有运行中的 subagent。
  链接：https://github.com/NousResearch/hermes-agent/issues/71023

共同诉求：多配置（profiles）长期运行、共享网关的部署形态已成为真实主流用法，但会话状态、投递确认、资源清理在这些场景下缺乏可靠性保证。

## 5. Bug 与稳定性

按严重程度排列：

**高（P1，已有 fix PR）**
- **gateway 事件循环阻塞**：PR #150927 将 worker claim/verify 移出事件循环；PR #157896 修复 Kanban worker 收据路径存活性问题（现场报告：单网关服务 21 个 profile，每日 4 次 exit-75 watchdog 杀进程，81 张卡执行状态未知）；PR #157895 移除 launch-home 身份检查中未缓存的两处 `Path.resolve()` 系统调用。三者为同一作者提交的一组 P1 修复。
  链接：https://github.com/NousResearch/hermes-agent/pull/150927

**中（P2，部分有 fix PR）**
- **#157169** 网关重启后会话 FIFO 永久卡死，残留的 `unknown` 准入使 `_claim_next` 持续抛 `unknown_execution`。无对应 PR。
- **#161060（今日新开）** `session_search` 对短 CJK token 强制 LIKE OR 扫描并按时间倒序，日文查询几乎只返回最新会话。与 #134779 同源。无 PR。
- **#148857** 主模型限流期间，会话停留在最后一个 fallback 而不回退到已恢复的高优先级路由。**已有 PR #161164**（turn 开始时按优先级重选可用路由）。
- **#161193（今日新开）** Desktop 内置浏览器把 `ERR_ABORTED (-3)` 当作加载失败并遮挡页面。**同 PR 即修复**。
- **#161186（今日新开）** `weixin` / `qqbot` 插件触发 PM venv 重建及 Windows 约 1 GB uv-cache 拷贝。**同 PR 即修复**。
- **#157671** Windows 上 GNU `whoami` 遮蔽 System32 版本，导致 Desktop 启动失败（`service_identity_unverified`）。
- **#154083** Node 26.12.1 需升级至 26.13.1 以吸收 2026-11-11 安全发布。**有 PR**。
- **#142743** v0.22.3–v0.23.5 Docker 全新 profile 下 gateway 因 `unsafe_control_permissions` 崩溃重启循环。
- **#136657** 插件平台的路由行在每次网关重启时被丢弃（路由索引先于平台注册加载）。
- **#143104** 持久 Docker 沙箱中 `$HERMES_HOME/sandboxes/` 未受保护，disk-cleanup 会删除 `test_*` 文件。
- **#130413** 多路复用网关从不清理被服务 profile 的媒体缓存（TTS 音频、图像、溢出文件无限增长）。
- **#98488** A2A 入站任务触发危险命令门时把审批面板渲染到不存在的终端，阻塞满 `approvals.timeout`（默认 300 秒）。
- **#142352** Dashboard `/sessions` 冷加载空白，点击侧栏后正常。

**低（P3）**
- **#83665** CLI 状态栏仅按 model ID 反查别名，跨 provider 同名模型会显示错误别名。

**趋势**：稳定性问题的核心矛盾是同步 I/O 落在 gateway 事件循环上，以及会话/投递状态的跨重启一致性。P1 修复已在 PR 队列中但尚未合并。

## 6. 功能请求与路线图信号

- **#71023 零停机升级**（P3，needs-decision，👍1）：`hermes update` 不应杀死运行中的 subagent。与自动化/长任务场景直接相关，但 7 月以来仍在决策状态，未见实现 PR，短期落地概率低。
- **#104141 `pre_finish` 钩子**（P3，needs-decision）：现有 `pre_verify` 仅在编辑本地文件后触发，普通文本收尾（如 `git push` 后）无插件介入点。属插件生态能力补全。
- **#147462 密钥轮换中断会话**（P2，👍1）：`launch_credentials_unavailable` 拒绝后没有受支持的继续路径，所有已开会话被搁置。
- **PR #160739**（P3）：ACP 客户端通过 `session/set_config_option` 按会话设置 `reasoning_effort`，已含测试（tests/acp 299 通过）。成熟度较高，较可能近期合并。
- **插件目录扩张**：#159726 Mosaic（设计参考引擎，v0.5.0 固定 commit）、#153664 IV Studio（本地视频/图片，MIT，Plugin Hackathon 提交）、#161188 unkernel（基于 wasm Linux 内核的本地无守护终端后端）。均为 P3 目录条目，提交频率显示插件生态正活跃扩张。

**下一版本（v0.24.0）预判**：上述 P1 网关修复与 #161164 的 fallback 逻辑最可能进入 v0.24.0；功能类请求多以 needs-decision 悬置，短期内更可能看到修复而非新能力。

## 7. 用户反馈摘要

- **部署形态**：多 profile 共享单一 gateway 是明确的主流生产用法（#147462 自装于 `/usr/local/lib/hermes-agent`；#157896 现场为 21 profiles / 单 VPS）。
- **可靠性痛点**：会话"永久卡死"与执行状态"未知"是用户最不能容忍的问题——前者阻断工作流（#157169），后者让 Kanban 卡片失去可追踪性（#157896 现场 81 张卡阻塞）。
- **性能痛点**：插件目录解析（93 秒 list）、CJK 会话搜索（420 秒超时）都已达到不可用级别，且集中在"长期使用、数据量增长后"才暴露，说明缺少规模化场景测试。
- **跨平台摩擦**：Windows 上 `whoami` 遮蔽（#157671）、venv 重建与 1 GB 缓存拷贝（#161186）、WSL/外部管理环境下的 `pip install` 失败（#13548）——Windows 与安装路径是满意度的明显短板。
- **正面信号**：插件 Hackathon 与插件目录提交活跃，说明开发者生态对项目仍有较强参与意愿。

## 8. 待处理积压

- **#13548**（2026-04-21 创建，P3，文档类）：`pip install -e '.[acp]'` 在 externally-managed-environment 下失败，ACP 安装说明缺失。已挂起逾 7 个月，属低成本高收益的文档修复。
  链接：https://github.com/NousResearch/hermes-agent/issues/13548
- **#71023**（2026-07-24 创建，needs-decision，👍1）：零停机升级，4 个月无决策结论。
- **#98488**（2026-08-30 创建，P2，needs-decision）：A2A 审批阻塞 300 秒，3 个月未决。
- **#57400**（2026-07-02 创建，今日关闭）：提示注入误报修复耗时近 5 个月才关闭，反映高风险标签 PR 的评审周期偏长。
- **结构性提示**：近 24 小时内 49 条 Issue 新开/活跃、仅 1 条关闭，而 44 条 PR 待合并——维护者应警惕关闭速率与合并速率同时偏低导致的积压固化，建议优先清理 needs-decision 类与 P1 修复 PR。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-11-28）

## 1. 今日速览

项目今日活跃度偏低但信息量集中：24 小时内 3 条 Issue 更新（2 条活跃/新开、1 条关闭）、6 条 PR 更新（仅 1 条待合并、5 条已合并/关闭），无新版本发布。最主要的信号是 #3417 的 "Active Fork" 公告——维护者社区公开讨论仓库疑似停止维护并转向 fork，这比任何单个 Bug 都更影响项目健康度。技术侧，追踪数月的 Anthropic 原生协议 PR #1158 与 Claude 工具名空值修复 #238 被关闭，同期又有一批 3 月提交的批量合并 PR 被集中关闭，显示维护方在做积压清理但并非按功能整合。Telegram 附件下载绕过代理（#3477）是今日新报的实现缺陷，目前无对应 fix PR。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭/合并的 PR 以"清账"性质为主，实质功能推进有限：

- **#238 fix(claude): resolve empty tool name in Claude API requests**（已关闭，作者 pHequals7）— 修复使用 Claude/Anthropic 作为 LLM provider 时的 400 Bad Request：`ToolCall` 在 OpenAI 格式下将工具名存于 `Function.Name`，而 `claude_provider.go` 读取的是恒为空的 `tc.Name`。这是对 Claude 通路可用性的直接修复。链接：sipeed/picoclaw PR #238
- **#1158 feat: add anthropic-messages protocol**（已关闭，作者 hyperwd，Fixes #269）— 新增 `anthropic-messages` 协议前缀以支持 Anthropic 原生 Messages API（`/v1/messages`）。该 PR 创建于 2026-03-06，历时约 8 个月后关闭；从今日状态无法判断其为合并还是弃用，若为弃用则 #269 描述的"仅支持原生 API 格式的服务无法使用"问题仍存在。链接：sipeed/picoclaw PR #1158
- **#1555 / #1558 / #1546**（均已关闭，作者 xuwei-xy）— 三个批量合并 PR，分别汇总 #1390/#1389/#1383/#1381、#1344/#1342/#1341/#1331、#1480/#1479/#1478/#1473/#1467，均为 2026-03-14 创建。此次集中关闭属于积压清理，未体现新的功能增量。链接：PR #1555 · PR #1558 · PR #1546

整体判断：今日进展主要体现为积压条目状态收敛，项目功能面的向前推进幅度有限。

## 4. 社区热点

- **#3417 [OPEN] [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw**（6 条评论，今日更新，7 天以上无新评论被标记 stale）— 今日讨论最集中的条目。作者 afjcjsbx 称仓库"当前看起来无人维护"，而社区需求仍在，因此建立并积极维护 fork 以延续项目。诉求明确：社区需要一个有响应能力的上游或明确的继任方案。链接：sipeed/picoclaw Issue #3417
- **#3454 [CLOSED] 模型标识校验建议将未知 provider 前缀小写化**（5 条评论）— 围绕模型编辑表单中非 picoclaw 已知 provider 前缀（如大小写敏感上游的 `ACME/gpt-4o-mini`）触发的告警提示展开，讨论涉及校验逻辑对上游命名空间的兼容性，今日关闭。链接：sipeed/picoclaw Issue #3454
- **#3471 [OPEN] feat(providers): add LLMTR as an OpenAI-compatible provider**（唯一待合并 PR，今日更新）— 将 `llmtr` 作为命名 OpenAI 兼容 provider 加入，避免覆盖其他 provider 配置，catalog 默认 API base 为 `https://llmtr.com/v1`。链接：sipeed/picoclaw PR #3471

## 5. Bug 与稳定性

按严重程度排列：

1. **高 — #3477 [OPEN] Telegram 渠道附件下载绕过 `settings.proxy` 直连**（作者 vervolk，2026-11-27，1 条评论）— 附件（图片、文件）下载走直连，仅 Bot API 客户端（telego）使用代理。后果：在仅能通过代理访问 `api.telegram.org` 的网络环境中，Bot 消息可用但附件下载失败。属于配置契约被违反的实现缺陷，影响特定网络环境下的功能完整性。**目前无 fix PR。** 链接：sipeed/picoclaw Issue #3477
2. **中 — #3454 模型 ID 校验误报**（已关闭）— 对大小写敏感的上游模型命名空间给出小写化建议，可能导致用户按提示修改后模型 ID 失效。今日已关闭，未见对应 fix PR 记录。链接：sipeed/picoclaw Issue #3454
3. **中 — Claude 工具调用 400 错误**（#238，已关闭）— 空工具名导致请求失败，已有修复 PR 并已关闭。链接：sipeed/picoclaw PR #238

## 6. 功能请求与路线图信号

- **Anthropic 原生协议支持**：需求由 #269 提出、#1158 承载实现。两项今日均处于关闭状态，是否纳入主线不明确；结合 #238 的 Claude 通路修复，Anthropic 兼容能力是社区持续关注方向，但当前状态需要维护者明确表态。
- **新 provider 接入（LLMTR）**：#3471 是唯一处于 OPEN 待合并的 PR，若合并将扩展 OpenAI 兼容 provider 目录，属低风险增量特性，是最可能进入下一版本的功能项。链接：sipeed/picoclaw PR #3471
- **代理一致性**：#3477 提出的不只是 Bug，也隐含"所有出网路径应统一遵循 `settings.proxy`"的设计诉求，值得作为配置层规范纳入路线图。链接：sipeed/picoclaw Issue #3477

## 7. 用户反馈摘要

- **维护状态是首要痛点**：#3417 的 6 条评论集中反映社区对仓库响应速度的担忧，并已出现自建 fork 的实际行动，属于项目健康度的关键风险信号。
- **网络受限环境是真实使用场景**：#3477 表明用户在有代理依赖的网络中部署 Telegram 渠道，且已在生产使用中遇到附件下载失败。
- **用户会接入非标准/大小写敏感的上游模型命名空间**：#3454 显示实际使用中存在 `ACME/gpt-4o-mini` 这类自定义前缀，内置校验的假设与实际用法不符。
- **对 Claude/Anthropic 兼容性有明确期待**：#238 与 #1158 分别从故障修复和协议扩展两侧反映该需求。

## 8. 待处理积压

- **#3417**（创建 2026-10-06，已标记 stale，今日仍有更新）— 社区 fork 公告与维护状态问题，是最需要维护者正面回应的一条：明确项目是否继续维护、是否接受社区接续。链接：sipeed/picoclaw Issue #3417
- **#3471**（创建 2026-11-14，已两周未合并）— 唯一待合并 PR，体量小、风险低，建议优先评审以释放"PR 能被处理"的信号。链接：sipeed/picoclaw PR #3471
- **#1158**（创建 2026-03-06，历时约 8 个月关闭）— 长时间挂起的实质性功能 PR，其关闭结论（合并或弃用）应公开说明，避免 #269 的支持诉求反复回流。链接：sipeed/picoclaw PR #1158
- **批量合并 PR #1546 / #1555 / #1558**（均创建 2026-03-14，今日关闭）— 合计涉及 12 个被引用的修复 PR，建议确认其中修复是否已通过其他途径落地，否则相关缺陷可能仍然存在。链接：PR #1546 · PR #1555 · PR #1558

---

**健康度提示**：今日无版本、无新功能合入、仅 1 条 PR 处于可合并状态，同时出现社区 fork 公告与大规模积压关闭。项目当前的主要风险不在技术缺陷，而在维护响应能力与路线透明度。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-11-28

## 1. 今日速览

项目今日保持中等活跃：24 小时内 4 条 Issue 更新（3 开 / 1 关）、6 条 PR 更新（5 待合并 / 1 关闭），无新版本发布。凭证网关（credential gateway）成为当日最集中的议题——同一作者围绕外部密钥管理器（HashiCorp Vault）提交了 1 个关闭和 1 个新开的能力类 Issue。另有一条根因相同的凭证 Issue 被关闭，但由同一问题重新表述出的 #4586 仍处于开放状态，需关注是否属于重复跟踪。修复类 PR 集中在 WhatsApp 通道可靠性、邮箱（mailbox）轮询效率与安装流程时序，整体属于稳定性打磨而非新功能推进。

## 2. 版本发布

今日无新版本发布。最近版本为 v2026.11.0（据 Issue #4582、#4583 引用），另有机器人 PR #4585 提交镜像刷新 `v2026.11.0-20261128T0454`，尚待合并。

## 3. 项目进展

今日无 PR 合并记录，唯一关闭的 PR 是功能类大 PR：

- **#4210 [CLOSED] feat: add llmman local-model support**（作者 ericcurtin，创建 2026-10-23，更新 2026-11-27）
  链接: nanocoai/nanoclaw PR #4210
  该 PR 通过 `/add-llmman-provider`（经 `ANTHROPIC_BASE_URL` 将 agent group 指向 llmman）和 `/add-llmman-tool` 增加本地模型选项。状态为 CLOSED 而非合并，说明该方向暂未落地，本地模型接入能力仍缺失。

整体评估：项目今日在功能层面无实质向前推进，进展主要体现在 5 个待合并修复 PR 的持续迭代（详见第 5、8 节）。

## 4. 社区热点

今日无高评论或高反应条目，所有 Issues/PRs 的 👍 均为 0，评论数最多为 1。相对热度集中在凭证网关议题：

- **#4584 [CLOSED] 与 #4586 [OPEN]：让外部密钥管理器中的凭证可经凭证网关使用**
  链接: nanocoai/nanoclaw Issue #4584 ／ nanocoai/nanoclaw Issue #4586
  两者由同一作者 mshirel 在同日提出，诉求一致：运维者把密钥保存在 HashiCorp Vault 等外部密钥管理器时，当前必须在使用中的凭证网关 OneCLI 里二次注册，否则 agent（如个人助手 "Tanx"）会因取不到凭证而反复中断。#4584 被关闭后以 #4586 重新提出（措辞更通用、面向运维者视角），实质是同一需求的换代跟踪。背后诉求明确：消除凭证双重注册，让 Vault 作为唯一可信源。

## 5. Bug 与稳定性

按严重程度排列：

1. **高 · WhatsApp 发送失败被误记为已送达** — PR #4587（OPEN，作者 drsmk238，今日新建）
   链接: nanocoai/nanoclaw PR #4587
   已连接的 `sock.sendMessage` 抛错时，`sendRawMessage` 仍将文本推入内存记录，导致拒绝的发送被当作投递成功。属于消息投递正确性问题，已附修复 PR，建议优先评审。

2. **中 · 根因化 Docker 场景下安装器写入错误的服务单元** — Issue #4583（OPEN，作者 carstenf，v2026.11.0 及 main）
   链接: nanocoai/nanoclaw Issue #4583
   在 rootless Docker 主机上，`setup/service.ts` 写入的 user unit 未携带用户 Docker endpoint，随后转而建议对系统 socket 执行 setfacl。影响安装体验与权限安全边界，暂无 fix PR。

3. **中 · 网关 webhook 服务器监听端口 0，受限回环防火墙无法放行** — Issue #4582（OPEN，作者 carstenf，v2026.11.0 及 main）
   链接: nanocoai/nanoclaw Issue #4582
   `src/channels/chat-sdk-bridge.ts` 中 `server.listen(0, '127.0.0.1', …)` 绑定随机回环端口，与限制回环的宿主防火墙冲突。暂无 fix PR。

4. **低 · 三项待合并修复（均已 OPEN，均为 kind/bug）**
   - PR #4535：邮箱轮询跳过已完成历史（作者报告长会话历史约 42k 条），链接: nanocoai/nanoclaw PR #4535
   - PR #4534：清理超时 `ncl` 调用遗留的回复（CLI 30 秒超时后到达的宿主回复滞留），链接: nanocoai/nanoclaw PR #4534
   - PR #4533：setup 在确认 WhatsApp 链接前等待凭证写入完成（Baileys 可能先开 socket），链接: nanocoai/nanoclaw PR #4533

## 6. 功能请求与路线图信号

- **外部密钥管理器直连凭证网关（#4584 → #4586）**：今日最明确的能力需求，目前已关闭旧条目、重开新条目，尚无可关联的实现 PR。考虑到该项直接阻断 agent 持续运行，具备进入下一版本的合理性，但当前无代码推进迹象。
- **本地模型支持（PR #4210）**：llmman 接入以 CLOSED 收尾，短期不太可能进入下一版本，除非后续重新提交。
- 其它待合并 PR 均属缺陷修复（WhatsApp 通道、邮箱、setup），不含新功能。

## 7. 用户反馈摘要

- **凭证场景痛点（mshirel）**：个人助手类 agent 依赖 Vault 中托管的凭证，因 OneCLI 只注入自身注册的密钥而频繁中断；运维侧被迫重复登记，希望外部密钥管理器成为单一来源。（#4584、#4586）
- **部署场景痛点（carstenf）**：rootless Docker + 非 docker 组用户是真实存在的部署形态，当前安装器在该场景下配置不正确且给出不安全的权限建议；同时受限回环防火墙环境与随机端口监听不兼容。（#4583、#4582）
- **长会话与超时场景（CutSnake01）**：实际使用中出现长 DM（约 4.2 万条历史）轮询开销问题，以及 `ncl` 30 秒超时后遗留回复占用消息批次的问题；另有 setup 在 Baileys 尚未完成凭证写入时报成功的情况。（#4535、#4534、#4533）
- 今日无明确的满意类反馈或高赞条目，反馈以缺陷报告为主。

## 8. 待处理积压

以下 PR 创建于 2026-11-22，已挂起约 6 天且今日仅有更新、无评审结论，建议维护者关注：

- **PR #4533** fix(setup): wait for WhatsApp credentials before confirming a link — nanocoai/nanoclaw PR #4533
- **PR #4534** fix(mailbox): retire replies left behind by timed-out ncl calls — nanocoai/nanoclaw PR #4534
- **PR #4535** fix(mailbox): skip completed history when polling for new messages — nanocoai/nanoclaw PR #4535

另需确认 **#4584 → #4586** 是否为重复跟踪：若 #4586 意在取代 #4584，应在条目中明确标注，避免后续重复讨论。

**健康度小结**：暂无高危未修复缺陷（WhatsApp 投递问题已有 PR），Issues 体量小、无社区争议；主要风险在于 5 个修复 PR 长期待合并、以及凭证网关这一阻塞性需求缺乏实现进展。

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

# LobsterAI 项目日报（2026-11-28）

## 1. 今日速览

今日项目活跃度:**低—中等**。过去 24 小时内 Issues 零更新、零发版,社区讨论侧几乎静默;唯一的推进来自 2 条 PR 被关闭(均非合并态),且均由同一贡献者 fisherdaddy 提交。两条 PR 覆盖面较广(renderer / main / openclaw / cowork / im / docs),说明工作重心在插件生态兼容与 IM 接入安全加固,而非社区驱动的迭代。整体健康度平稳,但**缺少合并与社区互动信号**,建议关注关闭 PR 的实际去向。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无已合并 PR。2 条 PR 状态均为 **[CLOSED]**,因数据未标明合并结论,以下仅按其描述归纳推进方向,不对是否落地作判断:

- **PR #3242** — `feat(dsh): add plugin ecosystem compatibility and external session sync`
  作者 fisherdaddy,提出 DSH 插件生态兼容(thin host protocol boundary + full-view escape hatch)与外部 DSH 会话同步,包括消费 `session/modelCatalog` 做动态插件模型目录。涉及 renderer/main/openclaw/cowork/docs 多区域。
  链接:netease-youdao/LobsterAI PR #3242
- **PR #3241** — `fix(im,dsh): harden Telegram/Discord access control and throttle streaming updates`
  作者 fisherdaddy,为 Telegram/Discord 增加 fail-closed 的私聊与群组 allowlist(`access-policy.mjs`),调整默认 `dmPolicy`,并对流式更新做节流。
  链接:netease-youdao/LobsterAI PR #3241

**进展评估**:两条 PR 一为功能面(插件生态/会话同步),一为安全与稳定性面(IM 访问控制/流控),方向互补。但由于均为关闭态且无合并记录,项目"向前迈进"的净增量今日无法确认。

## 4. 社区热点

今日无 Issues 更新;两条 PR 的评论数与点赞数均为空/0(数据中评论显示为 `undefined`),不存在讨论活跃或高反应条目。**今日无社区热点**。

## 5. Bug 与稳定性

今日无新报告 Issue,亦无崩溃/回归记录可评估严重程度。稳定性相关的唯一动作是 PR #3241 中主动加固 Telegram/Discord 访问控制与流式更新节流,属**预防性加固**而非 bug 修复;该 PR 非合并态,如相关风险重要需另行跟进。

## 6. 功能请求与路线图信号

今日无用户侧功能请求。仅可从 PR 推断两条潜在路线图信号:

- **插件生态兼容 + 外部会话同步**(PR #3242):若落地,意味着对 DSH 插件体系的开放与跨会话协同能力,是较重的架构性功能。
- **IM 渠道安全基线**(PR #3241):fail-closed 访问策略与流控若成为默认行为,可能影响现有 Telegram/Discord 用户的默认配置体验(默认 `dmPolicy` 变更需在发布说明中提示)。

是否纳入下一版本:因两 PR 均为关闭态,建议维护者明确其合并结论与后续计划。

## 7. 用户反馈摘要

今日共 0 条 Issues、无有效评论数据,**无法提炼用户痛点、使用场景或满意度**。建议在后续有 Issue 活动时补充此项。

## 8. 待处理积压

今日数据未提供长期未响应的存量 Issue/PR 列表,无法识别积压项。可关注的即时事项:

- PR #3242、#3241 均处于 CLOSED 且无评论记录,建议维护者确认关闭原因(合并/替代/放弃)并在 PR 中留痕,避免贡献者与用户对落地状态产生误解。
  链接:netease-youdao/LobsterAI PR #3242 / PR #3241

---

*说明:本报告仅基于所提供的 GitHub 数据生成;评论数显示为 `undefined`、PR 关闭未区分合并与放弃等情况,均已在文中如实标注,未作推断性补全。*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报 · 2026-11-28

## 1. 今日速览

今日项目维持中等偏上活跃度：24 小时内 7 条 Issue、7 条 PR 更新，无新版本发布。Bug 修复与功能迭代并行——1 个 Windows 平台双问题 Issue 已关闭，1 个 Console 可访问性 PR 已合并/关闭；同时新增 2 个当日开设的 Bug（#8968、#8969）和 3 个首次贡献者 PR（#8964、#8965、#8966）。值得注意的是，Windows Desktop（Tauri/WebView2）相关前端问题在今日明显集中（表格溢出、粘贴图片截断、日期格式硬编码），Console 渲染层稳定性是当前主要摩擦点。无破坏性变更信号。

> 说明：以下条目标题、编号与链接均按所提供数据原样呈现。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭的 PR 与 Issue 各 1 条，属质量改善型推进，无大型功能落地。

- **PR #8854 [CLOSED]** fix(console): make conversation history keyboard focusable
  https://github.com/agentscope-ai/QwenPaw/pull/8854
  将 SDK 的反向消息滚动区改为具名、可聚焦区域，使用户可用方向键/翻页键滚动会话，同时不干扰输入框与嵌套控件的焦点行为。属可访问性与交互体验改进，size/S。

- **Issue #8627 [CLOSED]** Checkpoint 服务在 Git 长路径前缀下失败 + 微信通道卡在 DEPENDENCY_ENVIRONMENT_AMBIGUOUS（Windows，2.3.0-beta.2）
  https://github.com/agentscope-ai/QwenPaw/issues/8627
  Windows 环境（LongPathsEnabled=1）下的依赖环境误判问题已关闭，涉及 Checkpoint 服务与微信通道初始化。未提供修复 PR 信息，关闭方式以数据为准不做推断。

整体前进幅度：今日以小型修复和积压清理为主，核心新功能（本地模型 GPU 控制、自定义决策模型端点）仍处于待合并状态，项目功能面未发生实质位移。

## 4. 社区热点

- **#8845 [OPEN]** Console: markdown 表格溢出消息气泡且无法横向滚动（评论 5，👍 1，创建 2026-11-20，持续 8 天）
  https://github.com/agentscope-ai/QwenPaw/issues/8845
  今日讨论最活跃、唯一获得 👍 的 Issue。用户诉求明确：溢出列"实际不可见"，属于渲染可用性缺陷而非美观问题。

- **#8627 [CLOSED]** Windows 长路径 + 微信通道依赖环境歧义（评论 4）
  https://github.com/agentscope-ai/QwenPaw/issues/8627
  已关闭但讨论量居次，反映 Windows 桌面端环境探测逻辑的长期痛点。

- **#8732 [OPEN]** 设置中心新增"外观"页：欢迎页头像、问候语、布局位置与背景自定义（评论 2）
  https://github.com/agentscope-ai/QwenPaw/issues/8732
  与 **#8929 [OPEN]** MCP 配置页增加 header 表单（评论 2，中文提出）  https://github.com/agentscope-ai/QwenPaw/issues/8929
  两者均指向"设置中心/配置页"的完善需求：前者为个性化，后者为 MCP 认证易用性（当前需手改原生 JSON）。

背后诉求归纳：社区焦点集中在 **Console 前端渲染质量** 与 **配置界面的自助化程度**，而非底层模型能力。

## 5. Bug 与稳定性

按严重程度排列（依据所给描述，不含未提供的证据）：

| 级别 | 条目 | 描述 | 是否有 fix PR |
|---|---|---|---|
| 高 | **#8969 [OPEN]** Saving channel config fails to hot-reload the default Scroll workspace after #8532 | 通道配置保存返回 HTTP 200，但运行中的 Scroll workspace 仍使用旧配置——即"保存成功但未生效"，属 #8532 引入的回归 | 未提供 |
| 高 | **#8967 [OPEN]** Windows Desktop (Tauri/WebView2)：聊天消息锚点硬编码中文日期格式、粘贴图片附件被截断为 `C:\`、宽 markdown 表格被裁剪且无滚动条 | 单条 Issue 聚合三个桌面端缺陷，环境为 v2.3.1b1 / Windows 11 26H2；粘贴图片路径截断可能影响附件可用性 | 未提供 |
| 中 | **#8968 [OPEN]** Windows ACP stdin-close 集成测试在全量 pytest 中挂起 | `test_subprocess_active_pipe_close_exits_cleanly[False]` 卡死，影响贡献者本地测试流程 | 未提供 |
| 中 | **#8845 [OPEN]** Markdown 表格溢出消息气泡、无法横向滚动 | 与 #8967 中表格裁剪问题同源迹象（均为宽表格渲染），持续 8 天未修 | 未提供 |
| 已关闭 | **#8627 [CLOSED]** Windows 长路径前缀 + 微信通道 DEPENDENCY_ENVIRONMENT_AMBIGUOUS | 已关闭 | 关闭方式未提供 |

要点：今日报告的 2 个新 Bug（#8968、#8969，均为同日创建、评论 1）全部由同一贡献者 xiaoyesoso 基于 `0853f0ca` 干净上游提交提出，定位精确、可复现，质量较高；#8969 明确标注为 #8532 之后的回归，建议优先排期。

## 6. 功能请求与路线图信号

- **#8732 [OPEN]** [enhancement] 设置中心新增"外观"页（欢迎头像/问候语/布局位置/背景色或样式）
  https://github.com/agentscope-ai/QwenPaw/issues/8732
  摘要明确表示"多数底层组件已存在"，落地成本疑似较低，具备进入下一版本的可行性。

- **#8929 [OPEN]** [enhancement] MCP 配置页增加 header 表单
  https://github.com/agentscope-ai/QwenPaw/issues/8929
  中文用户提出，痛点具体（大量 MCP 需 header 认证）。目前无对应 PR，尚处需求阶段。

已进入 PR 阶段、可能影响下一版本的能力：

- **PR #8649 [OPEN]** feat(local-models): llama.cpp GPU 控制与运行时自动更新（size/L，Under Review，创建 2026-11-09）
  https://github.com/agentscope-ai/QwenPaw/pull/8649
  与 #8647 组成三件套特性，本 PR 排第一、基于 `main` 先行合并，属路线图中体量最大的在途工作。

- **PR #8928 [OPEN]** feat(models): 支持自定义决策模型端点（first-time-contributor，Under Review，size/S）
  https://github.com/agentscope-ai/QwenPaw/pull/8928
  解除 resolver 仅接受 TypeSafe 与管理式本地运行时的限制，使自定义模型可被选为默认决策模型。

- **PR #8966 [OPEN]** fix(code-mode): 跨派生轮次隔离执行 toolkit 上下文（first-time-contributor，size/M）
  https://github.com/agentscope-ai/QwenPaw/pull/8966
  `run_code` 内执行脚本工具时 `_execution_toolkit` 与 `current_script_tool_call` 状态跨轮泄漏，属 Code Mode 正确性修复。

- **PR #8965 [OPEN]** fix(crons): 为 cron 动作解析默认 workspace（first-time-contributor，size/S，Fixes #8960）
  https://github.com/agentscope-ai/QwenPaw/pull/8965
  修复 cron 路由访问已不存在的 `MultiAgentManager._workspaces` 属性。

- **PR #8964 [OPEN]** fix(console): 提交前取消聊天（size/S）
  https://github.com/agentscope-ai/QwenPaw/pull/8964
  修复会话模型加载期间点击 Stop 导致 composer 卡在等待状态、SDK 本地 abort 回调未被调用的时序问题。

## 7. 用户反馈摘要

- **配置体验不足**：#8929 用户指出"很多 MCP 都需要 header 认证，但配置页不支持，需要转到原生 json 配置，不够友好"——真实诉求是减少手写 JSON。
- **个性化缺失**：#8732 用户希望在设置中心集中定制空态聊天页（头像、问候语、布局、背景），暗示现有分散实现已存在但入口不统一。
- **桌面端可信度**：#8967 一条 Issue 同时暴露日期格式硬编码、图片路径截断、表格裁剪，说明 Tauri/WebView2 内嵌前端与后端服务的渲染一致性存在问题，影响用户对桌面版的日常信任。
- **保存语义不清**：#8969 的"HTTP 200 但配置未生效"是最易挫伤用户的情形——成功反馈与实际状态不一致。
- **贡献者体验**：#8968 显示 Windows 贡献者跑全量 pytest 会挂起，直接抬高外部贡献门槛；与此同时今日出现 3 个首次贡献者 PR，说明参与意愿存在，基础设施摩擦值得消除。
- **前端讨论热度**：#8845 获 1 个 👍、5 条评论，是今日唯一有正向反应的条目，佐证渲染可用性是用户最在意的点。

## 8. 待处理积压

- **PR #7211 [OPEN]** fix(runtime): prevent injected context from persisting（first-time-contributor，Under Review，ready-for-human-review，size/L）
  https://github.com/agentscope-ai/QwenPaw/pull/7211
  创建于 2026-08-21，至今逾 3 个月仍在 open。修复 `HookContext.inject_context()` 注入的系统级提醒被错误写入持久化会话存储的问题（语义上属"内部提醒被当成用户历史"）。已标记 ready-for-human-review，建议尽快安排人工评审。

- **PR #8649 [OPEN]** llama.cpp GPU 控制 + 三件套首件（创建 2026-11-09，已近 20 天）
  https://github.com/agentscope-ai/QwenPaw/pull/8649
  由于它是 #8647 的前置依赖，"merge first"的顺序约束会使整组特性被单点阻塞，需关注评审进度。

- **Issue #8845 [OPEN]** Markdown 表格溢出（创建 2026-11-20，8 天，👍 1，5 评论）
  https://github.com/agentscope-ai/QwenPaw/issues/8845
  社区参与度最高的在途 Issue，尚无关联 fix PR，且与 #8967 的宽表格裁剪问题同源，合并处理可一次覆盖两个报告。

- **Issue #8732 [OPEN]** 外观页功能请求（创建 2026-11-14，14 天）
  https://github.com/agentscope-ai/QwenPaw/issues/8732
  已获 2 条评论但无维护者结论或对应 PR，建议给出纳入/不纳入的明确答复。

---

**健康度小结**：今日项目无版本压力，Bug 报告质量高且定位到具体提交（#8969 指向 #8532 回归），首次贡献者活跃（3 个新 PR），社区参与集中在 Console 前端。主要风险为：Windows 桌面端问题在多个 Issue 中反复出现且缺少 fix PR、#7211 积压超三个月、以及 #8649 单点阻塞一组特性。所有结论均以上述所供数据为限，未提供的修复状态与合并方式不作推断。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 · 2026-11-28

## 1. 今日速览

项目今日维持高强度开发节奏：过去 24 小时 45 条 PR 更新中仅 1 条被合并/关闭，44 条仍待合并，PR 积压继续扩大；Issues 侧 8 条更新（7 开/活跃、1 关闭），新报告的 Bug 集中在 MCP 启动容错与 provider 图像附件处理两条主线。最值得关注的信号是 #12187（渠道缓存轮次规范化污染会话，S1）已关闭并对应 PR #12188 同步关闭，S1 级故障链路得到闭环；但同日新增 #12766（网关启动期 /health 无响应导致探针重启守护进程，S1）与 #12774（OpenRouter 丢弃工具结果图像附件，S1），严重级别问题仍在持续冒出。整体健康度评估：缺陷响应链路有效，但合入吞吐显著落后于提出速度，是当前主要风险。

## 2. 版本发布

无新版本发布（0 个 Release）。

## 3. 项目进展

今日唯一被关闭的 PR：

- **#12188 [CLOSED] fix(channels): keep a tool-result envelope intact when a follow-up turn follows it**（作者 SwenChan）
  https://github.com/zeroclaw-labs/zeroclaw/pull/12188
  修复 `normalize_cached_channel_turns()` 将 `user` 轮合并进前一条 `role=tool` 轮的问题——工具内容是结构化结果信封，不应被并入用户轮。该 PR 与 Issue #12187 同日关闭，S1 级"会话被永久污染"缺陷形成完整闭环。

其他进展均为待合并状态，未见新合入。其中体量较大、推进方向明确的待合并 PR 包括：

- **#12782 fix(memory): enforce owner-scoped supersession for named agents**（今日新建，size:M）——修复具名 SQLite 路径上显式 `supersede` 调用落到 no-op 默认实现、行 ID 正确却静默成功的问题。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12782
- **#12663 refactor(hardware): remove the unreachable Raspberry Pi LED tools**（size:L）——对应 Issue #12662 的清理提案。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12663
- **#12615 refactor(core): delete source files no crate compiles**（size:L）——删除无 crate root 可达的约 70 个 `.rs` 文件，降低评审负担。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12615
- **#11884 feat(rpc): expose Goal commands to RPC and ZeroCode clients**（size:XL，Draft 7/12）——仍为提案草稿，且说明中提到父提交 `e78af2cf23` 未通过整代码独立评审。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11884

判断：今日"向前迈进的净增量"实际为 1 项已闭环修复 + 1 项新提交的内存正确性修复；大量精力沉淀在待审 PR 队列中。

## 4. 社区热点

Issues 侧评论数普遍较低（最多 3 条），未出现高热度讨论；PR 侧评论区数据缺失（显示为 undefined），以下按关注面与影响范围选取：

- **#12187 [CLOSED] 渠道缓存轮次规范化污染会话**（3 条评论，今日最高）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12187
  诉求核心：严格 provider 对消息序列合法性要求高，一次错误的轮次合并会让整个会话永久不可用，用户只能弃会话重开。属于"后果不可逆"类问题，因此讨论虽少但优先级高。

- **#11005 [OPEN] Stable RPC denial reasons and localized selector denials**（2 条评论）
  https://github.com/zeroclaw-labs/zeroclaw/issues/11005
  源于 #10259 评审中提出的非阻塞警告（#8289 第 3 阶段），诉求是把 RPC 授权拒绝拆成"稳定机器标识 + 本地化人类可读消息"，并完成 selector 拒绝信息的本地化。反映的是自动化客户端与服务端错误处理之间的契约稳定性需求。

- **#11015 [OPEN] [Tracker] Desktop computer-use protocol and spike implementation**（1 条评论，跟踪型 Issue）
  https://github.com/zeroclaw-labs/zeroclaw/issues/11015
  承接 #6909 桌面计算机使用能力落地，属路线图级协调项。

背后趋势：今日讨论量虽低，但话题集中在**多 provider 兼容性契约**与**安全/可观测性接口规范化**两条长期主线上，而非新功能呼声。

## 5. Bug 与稳定性

按严重程度排列（S1 为工作流阻断，S2 为行为降级）：

**S1**
- **#12766 [OPEN] gateway 启动期不响应 /health，MCP 工具列举连接期间导致存活探针重启守护进程**（gateway/api，回归未知；master @ d4a5d2afd，0.9.0；首次出现于 v0.8.7）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12766
  尚无对应 fix PR。与 #12767 同源（同一报告人、同一版本线索），建议合并排查。
- **#12774 [OPEN] OpenRouter 丢弃声明的工具结果图像附件**（provider；`OpenRouterModelProvider::convert_messages` 只读取 `role = "tool"` 的 `"content"` 字符串）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12774
  尚无 fix PR。与 #12104 属同类缺陷，具备合并修复条件。
- **#12187 [CLOSED] 渠道缓存轮次规范化把用户轮并入 role=tool 信封，在严格 provider 上永久污染会话**
  https://github.com/zeroclaw-labs/zeroclaw/issues/12187
  **已有 fix PR #12188，且已关闭。**

**S2**
- **#12767 [OPEN] 渠道启动时 MCP 瞬时失败（HTTP 429/503、连接拒绝）导致 agent 无 MCP 工具直至重启，且 /health 仍为绿色**
  https://github.com/zeroclaw-labs/zeroclaw/issues/12767
  尚无 fix PR。该问题与 #12766 共同揭示：健康检查信号失真（假绿）与启动期阻塞是一组耦合缺陷。
- **#12104 [OPEN] OpenAI Responses 丢弃工具结果图像附件**（原生工具结果携带的声明图像附件被序列化为纯文本 `function_call_output`）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12104
  尚无 fix PR，今日仍有更新（status:in-progress）。

小结：今日新增 2 个 S1、1 个 S2，仅 1 个 S1 完成闭环。provider 图像附件丢失已在 OpenAI（#12104）与 OpenRouter（#12774）两处复现，建议作为统一抽象层缺陷优先修复。

## 6. 功能请求与路线图信号

- **#11015 [Tracker] 桌面计算机使用协议与首个 spike 实现**（status:accepted，risk:high，type:tracker）
  https://github.com/zeroclaw-labs/zeroclaw/issues/11015
  已是已接受状态，承载协议与首个实现切片。相关 PR 侧未见对应实现分支，短期更可能作为路线图协调项而非下一版本内容。

- **#11005 RPC 拒绝原因稳定化与本地化**
  https://github.com/zeroclaw-labs/zeroclaw/issues/11005
  标签含 status:accepted、priority:p2、follow-up、risk:high，属已接受的非阻塞改进，纳入下一版本的可能性较高。

- **#12662 [enhancement] 移除 zeroclaw-hardware 中不可达的 Raspberry Pi LED 工具**（今日 0 评论）
  https://github.com/zeroclaw-labs/zeroclaw/issues/12662
  **已有对应 PR #12663**（size:L），是最可能近期落地的一项。

- **PR #12596 feat(browser): 独立授予用户名/密码与 TOTP 访问权限**（size:XL）
  https://github.com/zeroclaw-labs/zeroclaw/pull/12596
  依赖 #12517、#12438、#12266，范围决策由 RFC #12422 持有。依赖链较长，短期难以合入，但代表浏览器自动化权限模型的方向性演进。

- **PR #11845 feat(dashboard): 展示 OpenRouter 信用余额**（size:L）
  https://github.com/zeroclaw-labs/zeroclaw/pull/11845
  凭证保持在服务端、遵循已配置的代理行为——与今日 #12774 的 provider 缺陷形成互补：OpenRouter 是近期投入明显的集成方向。

## 7. 用户反馈摘要

基于 Issues 正文与评论数量提炼（评论原文有限，以下以问题陈述为主）：

- **不可逆故障最伤害体验**：#12187 的用户描述指向"一次缓存的轮次归一化就让会话永久不可用"，且只在严格 provider 上触发，具有隐蔽性与不可恢复性。这类问题对个人助手场景尤为致命，因为对话历史本身就是核心资产。
- **静默成功是反复出现的反模式**：#12782 描述的 `supersede` 在行 ID 正确时"返回成功但实际未生效"，以及 #12767 中 MCP 工具缺失但 `/health` 仍为绿色，本质相同——系统给出错误的健康/成功信号，用户与运维都被误导。
- **provider 兼容层存在系统性缺口**：#12104（OpenAI Responses）与 #12774（OpenRouter）独立报告、症状一致：工具结果中的图像附件被降级为纯文本。用户显然在依赖多模态工具输出，当前实现让这部分内容无声丢失。
- **部署环境真实压力**：#12766/#12767 来自同一报告人 `tw-360vier`，版本线索为 master @ d4a5d2afd (0.9.0) 且"首次出现于 v0.8.7"，说明这是长期存在、在实际运行中（MCP 服务 429/503 属常态）被反复触发的部署级问题，而非边缘用例。报告人主动标注 Rust 版本与 flake 工具链，反馈质量较高。
- **满意度/不满意度**：数据中未出现正面满意度表达；负面情绪集中在"故障不可恢复"与"状态不可信"两类，而非性能或功能缺失。

## 8. 待处理积压

需要维护者关注的长期未响应/长期未合入项：

- **#11015**（创建 2026-09-20，跟踪型，今日仅 1 条评论）与 **#11005**（同为 2026-09-20 创建）——均已超两月，仍为已接受但未落地状态，建议给出阶段性排期或明确降级。
  https://github.com/zeroclaw-labs/zeroclaw/issues/11015
  https://github.com/zeroclaw-labs/zeroclaw/issues/11005
- **#11884 Goal V1 提案 7/12**（创建 2026-10-19，size:XL，长期 Draft，父提交未通过整代码独立评审）——12 个分片中仅此一件，建议明确该系列的推进节奏或终止判断。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11884
- **#12459 feat(web): enable browser voice for OIDC sessions**（创建 2026-11-15，标签含 `status:blocked` 与 `do-not-merge`）——已阻塞近两周，建议给出阻塞原因与解除条件。
  https://github.com/zeroclaw-labs/zeroclaw/pull/12459
- **#11845 OpenRouter 信用余额仪表盘**（创建 2026-10-18，已约 6 周待合并）——属低风险展示类改动，长期挂起收益/成本比不佳。
  https://github.com/zeroclaw-labs/zeroclaw/pull/11845
- **PR 队列整体**：44 条待合并、今日仅关闭 1 条。建议维护者优先处理两类：一是与已关闭 S1 Issue 配套的修复（避免同类缺陷复现），二是 #12760、#12777、#12462 等 size:XS/S 的小改动，用低评审成本换取队列长度快速下降。

---
*本日报所有内容均基于所提供的 GitHub 数据生成；PR 评论数在数据源中缺失，相关排序依据影响范围与标签而非热度指标。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*