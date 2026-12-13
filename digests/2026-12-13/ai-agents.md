# OpenClaw 生态日报 2026-12-13

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-13 13:28 UTC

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

# OpenClaw 项目日报 · 2026-12-13

> 数据窗口：过去 24 小时。以下所有结论均来自所给 GitHub 数据，未补充外部信息。

## 1. 今日速览

过去 24 小时项目维持高强度运转：Issues 更新 500 条（新开/活跃 317、关闭 183），PR 更新 500 条（待合并 137、已合并/关闭 363），合并关闭吞吐约为待合并存量的 2.6 倍，说明维护者清理速度跑得比新增快，积压未恶化。当日发布 `v2026.12.12-beta.2`，核心是 GPT-6.3 Astra 与内置 Codex 运行时集成。社区讨论仍高度集中在稳定性问题（崩溃循环、消息丢失、会话状态、内存占用），且多个 P0/P1 老问题在今日关闭，健康度呈"高活跃 + 持续收敛"态势。

## 2. 版本发布

**v2026.12.12-beta.2**（预发布版）

- 亮点：可在 OpenClaw 支持的路径上使用 **GPT-6.3 Astra**，搭配内置 **Codex 运行时**，并选择 Persistent reasoning；OpenClaw 保留 Astra 支持上下文与速度设置。
- 关联 PR/Issue：#218671、#218618、#218616、#218626（相关 #218613、#218621），致谢 @VACInc、@VictorSes。
- 破坏性变更：发布说明未提及。
- 迁移注意事项：发布说明未提及。因属 beta 版本，建议先在非生产环境验证 Codex 运行时链路（参见下文 #194664 相关 Codex 续接问题、#204135 订阅路由采样问题）。

## 3. 项目进展

今日合并/关闭的 363 条 PR 中，所给列表里可见的主要工作：

- **大规模源码注释清理（refactor）**：vincentkoc 连续关闭多组清理 PR，围绕 #215294 推进：
  - UI 聊天页运行时与 fixtures（分片 9/13–12/13）已关闭（#221272、#221273、#221274、#221275），#221276（13/13）仍开放：https://github.com/openclaw/openclaw/pull/221276
  - 扩展插件清理，#221244、#221245、#221246、#221247、#221248、#221249 均已关闭。
  - 该项目描述统一为"保持现有行为与公共接口不变"，属低风险洁净度改进，但数量密集，需关注 #221209 提到的"源码清理遗留空分支导致 lint 失败"。
- **仍有开放中的实质修复**：
  - #221209 fix(ci)：清理源码清理留下的空分支、恢复 lint：https://github.com/openclaw/openclaw/pull/221209
  - #219439 perf(sessions)：聊天归档后跳过不必要的元数据读取：https://github.com/openclaw/openclaw/pull/219439
  - #220633 fix：进度更新在答案到达前修正为最终文本：https://github.com/openclaw/openclaw/pull/220633
  - #221213 Inbox 批量忽略提及时的重复查找优化：https://github.com/openclaw/openclaw/pull/221213

整体判断：项目向前迈进主要体现在**代码洁净度与性能微优化**，功能性大改动今日以开放 PR 形式积压，未见合入证据。

## 4. 社区热点

- **#192547 [OPEN][P2] 受限 ARM64 主机上的 Gateway 启动内存** — 32 条评论，今日评论最多。1 GiB cgroup 下 Gateway 能就绪但首个真实模型响应前即 OOM。反映低配/嵌入式部署是真实活跃场景：https://github.com/openclaw/openclaw/issues/192547
- **#119720 [CLOSED][P1] 同步 agent 持久化阻塞 Gateway 事件循环** — 30 条评论，已关闭。长期性能主线问题收敛：https://github.com/openclaw/openclaw/issues/119720
- **#48003 [CLOSED][P1] steer 模式不在回合中途注入消息** — 22 条评论、4 个 👍，交互模式的核心行为缺陷，已关闭：https://github.com/openclaw/openclaw/issues/48003
- **#194664 [CLOSED][P0] Codex 受保护续接阻断所有后续对话** — 14 条评论，与今日 beta 的 Codex 集成方向直接相关，已关闭：https://github.com/openclaw/openclaw/issues/194664
- **#196883 [OPEN] 语音/低延迟调用方空闲 5 分钟后付出约 12 秒延迟** — 语音桥接场景的核心诉求，建议将 worker 空闲退役设为可配置或增加 keep-warm：https://github.com/openclaw/openclaw/issues/196883

背后诉求：社区最关注的是**真实部署形态下的可用性**（ARM 低内存、高延迟网络、语音实时性），而非新功能。

## 5. Bug 与稳定性

按严重程度排序（P0 最高）：

| 级别 | Issue | 状态 | 问题 | Fix PR |
|---|---|---|---|---|
| P0 | #213334 | OPEN | Windows 上 npm 全局安装迁移到托管发布后，更新归属检测失败（回归，release-blocker） | 未见 |
| P0 | #142770 | OPEN | 2026.9.3 更新失败遗留前向迁移的 Workshop 状态，无法回滚到 9.2；WebChat ACP 绑定缺 conversationId | 未见 |
| P1 | #121558 | OPEN | Cron 隔离运行把 run narration 混进广播消息（需产品决策） | 有 linked PR |
| P1 | #101793 | OPEN | Signal 渠道非流式场景下，同一回合中工具调用前的助手文本被静默丢弃 | 无新 fix PR |
| P1 | #193150 | OPEN | memory-core Dreaming Promotion cron 无进度输出，被卡住会话恢复误判中止（且中止实际不取消） | 未见 |
| P1 | #200148 | OPEN | macOS 上进程内 /restart（SIGUSR2）在 gateway close 失败后永久挂起，launchd 不重启 | 未见 |
| P1 | #206030 | OPEN | 迁移后回收无法排空转录积压 → 会话 DB 降级 → 渠道消息被拒 | 未见 |
| P1 | #192524 | OPEN | 2026.10.10 起，经 auth: aws-sdk 的定时 agentTurn 一律被拒 | 有 linked PR |
| P1 | #142610 | OPEN | Meet 语音咨询持续报 "Gateway is draining" | 有 linked PR |
| P2 | #212210 | OPEN | 慢链路被心跳/UI/iOS 误判为断开，高延迟网络重连风暴 | 未见 |
| P2 | #202741 | OPEN | Telegram 原生 message.send 带附件报会话不存在，附件只在 GUI 渲染 | 未见 |
| P2 | #203582 | OPEN | chat.inject 备注模型不可见，首轮回复"盲答" | 未见 |

今日关闭的稳定性问题（值得肯定）：#194664（P0）、#119720、#48003、#89257、#142922、#204283、#141191（P0）、#193736。**净评估：高严重度问题关闭数多于新开可见数，但 P0 级 #213334、#142770 仍开放且无 fix PR，是当前最大风险点。**

## 6. 功能请求与路线图信号

- **ARM64/Linux 官方伴生构建（.deb + AppImage）** — #138279 今日以 stale 关闭；但 #192547 的 ARM64 内存问题仍活跃，说明需求未被真正消化，可能以其他形式回流：https://github.com/openclaw/openclaw/issues/138279
- **身份感知代理登录（Cloudflare Access 为参考实现）** — #136686 今日 stale 关闭，同日 #136686 与 #216369（Doctor-free 更新）均关闭，提示维护团队在收缩非核心路线：https://github.com/openclaw/openclaw/issues/136686
- **可配置 worker 空闲退役 / keep-warm** — #196883 仍开放且被标为需产品决策，结合 #212210 心跳误判问题，**低延迟与长连接健壮性是最可能进入下一版本的信号**。
- **Nextcloud Talk 房间请求-应答投递（PR #217798，XL 规模）** — 若合入将扩展渠道能力，目前需补证据：https://github.com/openclaw/openclaw/pull/217798
- **Codex 续接去重（PR #215017）** — 修复子 agent 答案重复发送，闭合 #156070：https://github.com/openclaw/openclaw/pull/215017

## 7. 用户反馈摘要

- **部署环境受限**：ARM64、1 GiB cgroup、无 swap、单 CPU 下的 OOM（#192547）与 amd64-only 产物（#138279）并存，反映用户大量运行在边缘/迷你主机上。
- **消息可靠性是最大不满**：跨渠道的消息丢失/错序反复出现（#48003、#101793、#121558、#202741、#206030、#142610），用户对"GUI 显示正常但外部渠道收不到"尤其敏感。
- **长时间会话退化**：#209573 报告单会话 17 天累积 79,127 条活跃转录事件（约 5.4 万条消息），每回合全量水合导致延迟递增且 `/new` 无法缓解，是重度用户的明确痛点。
- **网络与实时性**：#212210（约 400 ms RTT、尖峰 10 s 的链路）与 #196883（语音调用空闲后 12 秒延迟）表明远程办公与语音场景下的体验仍不稳定。
- **运维摩擦**：#216369 反映自动 `openclaw doctor` 会触发端点安全系统告警，托管主机操作员希望有更可控的更新路径。

## 8. 待处理积压

长期存在且对用户影响大的开放项：

- **#142770（P0，创建 2026-09-09，约 3 个月未解）** — 更新失败后不可回滚的升级链问题，无 fix PR，建议优先排期。
- **#192547（P2，创建 2026-11-04）** — 评论最多但仍在开放，ARM64 内存预算需明确结论。
- **#142610（P1，创建 2026-09-08）** — 语音咨询持续失败，已有 linked PR 但长期未合并。
- **#193150（P1，自 2026-10.6 起复现）** — Dreaming Promotion 误中止，跨多个版本未修。
- **#121558、#101793（P1）** 均标注需产品决策/维护者评审，卡在决策侧而非实现侧。
- **#215017（PR，OPEN，"waiting on author"）** 标记 `merge-risk: security-boundary`，需谨慎推进：https://github.com/openclaw/openclaw/pull/215017

**健康度小结**：吞吐健康、清理积极；风险集中在两个无 fix PR 的 P0 与若干长期悬置的 P1 产品决策项。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析（2026-12-13）

## 1. 生态全景

生态整体处于"高吞吐 + 分化"阶段：OpenClaw、ZeroClaw、NanoBot、Hermes Agent 四个项目单日 PR 更新均达 50–64 条量级，但收敛能力差异显著（NanoBot 合并 59 条 vs ZeroClaw 合并仅 2 条）。今日最大共同信号是**稳定性回归集中爆发**——NanoBot 一次性修复 14 项回归（#7252）、Hermes 发布 v1.0.3 汇总约 372 个补丁 PR、OpenClaw 关闭多个 P0/P1 老问题，说明主流项目都刚经历一轮快速功能扩张、正进入回归消化期。技术焦点趋同于三条主线：多渠道消息投递可靠性（Slack/Telegram/飞书/邮件/Mattermost 等）、记忆子系统的一致性与可控性、以及 MCP/多 provider 抽象的质量。与此同时，NullClaw、IronClaw、TinyClaw、ZeptoClaw 四个项目 24 小时零活动，与活跃项目形成明显断层，生态头部效应正在固化。

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新增/活跃/关闭） | PR 更新（待合并/合并关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（317 / 183） | 500（137 / 363） | v2026.12.12-beta.2 | 吞吐健康、清理积极；风险为两个无 fix PR 的 P0（#213334、#142770） |
| **NanoBot** | 22（16 关闭） | 64（59 合并/关闭） | 无 | 高强度收敛期，修复闭环健康；回归集中提示验证能力滞后 |
| **Hermes Agent** | 50（0 关闭） | 50（46 / 4） | v1.0.3 + 2 个 canary | 活跃度高但**今日零关闭**，积压持续累积，长尾 P2 滞留 2–4 个月 |
| **ZeroClaw** | 12（0 关闭） | 50（48 / 2） | 无 | **高吞吐低收敛**，积压扩大；含 1 条 S0 数据丢失风险（#13308） |
| **CoPaw** | 6（0 关闭） | 9（7 / 2） | 无 | 中等活跃，无重大回归，两个 Bug 均已有 fix PR |
| **Moltis** | 0 | 22（21 / 1） | 无 | 开发推进型，21 条待合并 PR 高度集中于单一作者，评审瓶颈 |
| **NanoClaw** | 1（0 关闭） | 2（2 / 0） | 无 | 活跃度低，合并管线停滞，升级类工作（OneCLI 2.x vs 3.x）待决策 |
| **PicoClaw** | 2（1 / 1） | 6（3 / 3） | 无 | 小步修复 + 清积压；实质 fix PR（#3491、#3490）待合并 |
| **LobsterAI** | 0 | 2（1 / 1） | 无 | 社区静默，工程侧小步推进 |
| **NullClaw / IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | 无 | 24 小时零活动 |

> 注：OpenClaw 与 Hermes、ZeroClaw 的 PR 总量统计口径不同（OpenClaw 为更新总数含关闭项），跨项目对比时以"合并/关闭数与待合并数之比"更能反映收敛速度：NanoBot（59/5≈11.8）、OpenClaw（363/137≈2.6）明显优于 ZeroClaw（2/48≈0.04）。

## 3. OpenClaw 在生态中的定位

**规模优势明显**：单日 Issue 500 条更新、PR 500 条更新，是第二名 ZeroClaw（12+50）与 Hermes（50+50）的 5–10 倍量级，是当前生态中社区体量最大的项目，已具备"平台型"特征而非单点工具。

**技术路线差异**：
- OpenClaw 是唯一今日发布 **模型级新能力** 的项目（GPT-6.3 Astra + 内置 Codex 运行时 + Persistent reasoning），即在模型接入层做深度集成，而其他项目今日主线均在修复与渠道打磨。
- 其渠道覆盖最广（Signal、Telegram、Meet 语音、Nextcloud Talk 在途），并已进入 ARM64 边缘部署、1 GiB 内存、语音低延迟等高难度真实场景，暴露的问题也更"硬核"。
- 与其他项目相比，OpenClaw 的 PR 中已出现大规模源码洁净度清理（#215294 系列），说明其工程化成熟度领先一个身位。

**相对短板**：P0 级 #213334（Windows 更新归属检测回归，release-blocker）与 #142770（升级不可回滚，已挂 3 个月）无 fix PR，是生态中当前最重的未解风险；而 NanoBot/Hermes 的关闭率更高，说明小体量项目在响应速度上有优势。

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **多渠道消息投递可靠性** | OpenClaw、NanoBot、ZeroClaw、CoPaw、Hermes | OpenClaw 多 Issue（#101793 工具调用前文本被丢弃、#202741 附件仅 GUI 渲染、#206030 迁移后消息被拒）；NanoBot Slack `@handle` 误投递（#7255）、飞书附件失败误报 sent（#7256）；ZeroClaw Forgejo mention 静默丢弃（#13305）；CoPaw Discord 代码块分块错乱（#8871） |
| **记忆子系统一致性与可控性** | ZeroClaw、OpenClaw、NanoBot | ZeroClaw 记忆问题最密集（#13308 跨 agent 误删、#13309 快照键误切、#13267 无 embedder 不注入、#13268/PR #13318 召回开关）；OpenClaw 长会话 17 天 79,127 条转录事件水合退化（#209573）；NanoBot Dream 误提交用户文件（#7253） |
| **"失败被记录为成功"的静默失败** | NanoBot、Hermes、OpenClaw、ZeroClaw | NanoBot #7256/#7257/#7253；Hermes #96355 任务未满足 schema 仍返回 completed、#158952 交付与存储回复不一致；OpenClaw #193150 卡住会话误判中止；ZeroClaw #13305 静默丢弃 |
| **MCP / provider 抽象质量** | NanoBot、CoPaw、Hermes、Moltis | NanoBot 动态工具参数被剥离（#7187、#7266 同根因）、OAuth 登出（#7267）、Cloudflare 预设；CoPaw llama.cpp GPU 控制（PR #8649）；Hermes `hermes mcp login` 支持头部门控代理（#167899）；ZeroClaw Keenable objective 透传（#13301） |
| **自托管部署与低延迟** | OpenClaw、Hermes、CoPaw、NanoClaw | OpenClaw ARM64 1 GiB OOM（#192547）、语音空闲 12 秒延迟（#196883）；CoPaw `--port 0` 副作用（#9220）、官方移动端缺失（#7976）；NanoClaw OneCLI 版本锁定限制 Google Docs 编辑 scope（#4068） |
| **配置约束真正生效** | OpenClaw、NanoBot、Hermes、ZeroClaw | NanoBot Telegram allowlist 无法启动（#7213）；Hermes ACP 未遵循 `agent.disabled_toolsets`（#169244）；ZeroClaw 仅设置 vision 时才包裹 VisionOverrideProvider（#12816）；OpenClaw Doctor-free 更新诉求（#216369） |

## 5. 差异化定位分析

| 维度 | 代表项目与特征 |
|---|---|
| **平台型全渠道助手** | **OpenClaw**：功能面最宽（模型集成 + 多渠道 + 语音 + 扩展插件），面向边缘设备到生产部署的全谱系，社区规模最大，工程成熟度最高，但也承担最重的兼容性包袱。 |
| **多模型/多 provider 编排** | **NanoBot**、**CoPaw**：NanoBot 走 OpenAI 兼容 provider 即插即用路线（SandBase、AI/ML API 请求），CoPaw 深挖本地模型运行时（llama.cpp GPU 控制、离线图像工具）；二者均强调成本/隐私可配置。 |
| **桌面优先 + 深度会话体验** | **Hermes Agent**：Desktop 渲染层是今日缺陷密度最高区域，也是修复最快处（v1.0.3 覆盖 .dmg/.zip/AppImage/Microsoft Store），目标用户是长会话流式输出重度用户；桌面端投入远超其他项目。 |
| **安全运维 / 企业集成** | **ZeroClaw**：Wazuh SIEM 集成（#12447）、Gitea/Forgejo 对等、私有 Web 聊天频道自托管，目标用户是自建 forge 与安全运维团队。 |
| **垂直网关集成** | **NanoClaw**：围绕 OneCLI 网关（Google Docs scope），定位为第三方能力桥接层，体量小、决策依赖上游版本。 |
| **嵌入式 / 小硬件** | **PicoClaw**：Sipeed 出品，工具链（skills 导入、fileutil 并发、DuckDuckGo 抓取）偏轻量，中文 i18n 真实使用（#3490 多字节字符截断）。 |
| **插件生态可治理** | **LobsterAI**：DSH 插件工作台 + 运行时治理（健康清单、按需工具披露、试点回滚、敏感工具审批），方向偏"插件可审计"。 |

**架构关键差异**：OpenClaw/ZeroClaw 采用 Rust 网关（配置写入并发、生命周期守卫议题重），NanoBot/CoPaw 偏 Python 事件循环（Chat Completions 事件 2.960ms→0.462ms 优化），Hermes 为全渠道安装器打包（单次汇总 372 PR）。语言与运行时差异直接决定了各自问题域：Rust 项目卡在并发与配置持久化，Python 项目卡在事件处理与参数序列化。

## 6. 社区热度与成熟度

**第一梯队（快速迭代，日 PR 50+）**
- **NanoBot**：最健康的"报告—修复"闭环（16 Issue 关闭 / 59 PR 合并），修复质量高（14 项原子提交批量回归修复），但集中回归提示合并快于验证。
- **ZeroClaw**：吞吐最高但收敛最差（48 待合并 vs 2 合并），评审带宽是瓶颈，S0 数据丢失风险待确认。
- **Hermes Agent**：发布节奏稳定（v1.0.3 + 2 canary），但**今日 0 关闭**、评论最多的 Issue 平均开放 2–4 个月，长尾滞留是满意度隐患。
- **OpenClaw**：吞吐与清理并重（363 合并/关闭），进入"功能扩张后期 + 洁净度治理"阶段。

**第二梯队（中等活跃，质量巩固）**
- **CoPaw**：体量适中，Bug 均有 fix PR 在推进，建设性反馈氛围。
- **Moltis**：21 条待合并 PR 单一作者长依赖链，评审瓶颈而非需求缺失。
- **NanoClaw**：合并管线停滞，升级目标（2.x vs 3.x）待协调，进入决策等待期。

**第三梯队（小步清理 / 静默）**
- **PicoClaw**：清 2026-03 老 PR 积压（#1551、#1560 跨 9 个月才关闭），实质 fix PR 待合入，中文 i18n 是隐藏亮点。
- **LobsterAI**：Issues 零活动，插件治理方向有价值但社区信号缺失。
- **NullClaw / IronClaw / TinyClaw / ZeptoClaw**：零活动，生态边缘化。

## 7. 值得关注的趋势信号

1. **"静默失败"正在成为信任头号杀手**：NanoBot、Hermes、OpenClaw、ZeroClaw 四项目今日都出现"失败被记录为成功"类反馈——飞书附件丢失标 sent、cron 未执行标 ok、schema 校验失败标 completed、mention 被丢无提示。对开发者的启示：**失败路径的可观测性应作为一等公民**，错误必须显式冒泡而非降级为成功状态。

2. **记忆子系统从"能存"转向"可删、可召回、可关闭"**：ZeroClaw 一日四条记忆 Issue 覆盖误删、误切、不注入、不该写四类缺陷；NanoBot Dream 误提交用户文件；OpenClaw 长会话水合退化。趋势是**记忆的默认策略受质疑，opt-in 式精细开关（auto_recall、consolidate_memory、summary_model）成为明确诉求**。

3. **"默认全开"策略遭遇成本与隐私反弹**：CoPaw 用户要求后台摘要模型可配置、离线图像处理不调外部 API；ZeroClaw 要求可选屏蔽个人证件号码（#13287）、关闭自动记忆 token 开销。用户已从"功能越多越好"转向"我能控制花多少 token、什么数据不出本地"。

4. **自托管 / 边缘部署是真实主流，而非长尾**：OpenClaw 的 ARM64 1 GiB OOM、无 swap 场景，ZeroClaw 默认 `embedding_provider = "none"` 的本地零依赖部署，CoPaw 移动端自建连接需求（用户已自制安卓客户端"填补空缺"），NanoClaw 自托管网关——**边缘与自建环境的测试覆盖不足是系统性缺口**。

5. **Provider / 工具抽象层的"参数剥蚀"模式反复出现**：NanoBot #7187 与 #7266 症状高度相似（工具参数在到达执行层前被剥离）、Hermes `session.title` 契约未注册（#169154）、ZeroClaw VS Code provider 新会话 ID（#6965）。建议维护者将**工具参数贯穿链路的契约测试**纳入 CI。

6. **"下游 fork 用上游同步换功能"暴露结构化风险**：PicoClaw #2810 显示下游 fork 需做 1095 提交级上游同步 + 6 个定制提交前向移植（适配 agent loop 拆分、tools 重组），说明**重构对下游的破坏性成本或被低估**，核心架构变更时应同步提供迁移指引。

7. **未响应的"商业合作式请求"需明确表态**：PicoClaw #3484（AI/ML API 主动集成）、NanoBot #7219（SandBase）显示第三方生态主动上门，长期 stale 悬置会成为生态信号噪音——**接受或拒绝都应及时公开**。

8. **移动端缺口正在被第三方客户端填补**：CoPaw 用户自制非官方安卓客户端并呼吁官方维护（#7976），Moltis 已并行推进 Android（#1370）与 iOS（#1368）原生客户端。对仍是纯 Web/桌面形态的项目，**移动接入是明显的用户留存风险点**。

---

**对技术决策者的一句话建议**：选型上，OpenClaw 适合需要全渠道 + 模型深度集成但能承担高运维复杂度的场景；NanoBot 是当前修复闭环与 provider 扩展性最均衡的选项；ZeroClaw 面向安全运维与自建 forge 团队但需掂量评审积压；若核心诉求是桌面长会话体验，Hermes 的 v1.0.3 是最新稳定基线。对开发者而言，本日最有价值的工程教训是：**把"失败必须显式失败"和"参数贯穿链路契约测试"作为默认设计原则**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-13

## 1. 今日速览

项目今日处于**高强度收敛期**：22 条 Issue 与 64 条 PR 更新中，关闭/合并分别达 16 条与 59 条，处理积压的效率显著。当日主体工作是整批回归与边界问题修复（如 #7252 一次性修掉 14 项回归），而非新功能扩张。社区贡献者结构清晰：Mr-Coquin 与 yakumo-hx 提出大量问题，chengyongru 与 Re-bin 承接修复，形成较健康的“报告—修复”闭环。无新版本发布，说明修复尚在主干累积、等待打包。整体健康度良好，但集中出现的回归问题提示近期合并速度略快于验证能力。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭的 PR 以修复类为主，另有少量性能与体验优化：

- **批量回归修复**：[#7252](https://github.com/HKUDS/nanobot/pull/7252) 针对 `a6f37a00b..8ecd68d35` 区间的白盒审计结果，以 14 个原子提交修复 14 项回归与边界问题，涉及 agent、工具、MCP 与 provider 层，是今日覆盖面最大的推进。
- **渠道修复**：[#7272](https://github.com/HKUDS/nanobot/pull/7272) Slack DM 收件人歧义（安全类，p1）、[#7273](https://github.com/HKUDS/nanobot/pull/7273) 飞书附件上传失败误报已发送、[#7271](https://github.com/HKUDS/nanobot/pull/7271) 邮件无主题时忽略关闭自动回复。
- **记忆与调度**：[#7269](https://github.com/HKUDS/nanobot/pull/7269) 避免 Dream 提交用户已暂存文件；[#7270](https://github.com/HKUDS/nanobot/pull/7270) 修复名为 heartbeat/dream 的用户定时任务被内置例程吞掉。
- **MCP 体验**：[#7274](https://github.com/HKUDS/nanobot/pull/7274) 支持不删除服务器即可登出 OAuth 账号，并新增 Cloudflare 预设。
- **WebUI**：[#7265](https://github.com/HKUDS/nanobot/pull/7265) 页面刷新/重连后恢复进行中的回复；[#7277](https://github.com/HKUDS/nanobot/pull/7277) 修复引用选区高亮圆角丢失。
- **性能**：[#7263](https://github.com/HKUDS/nanobot/pull/7263) 降低会话恢复检查点复制开销；[#7259](https://github.com/HKUDS/nanobot/pull/7259) TUI 空闲重绘从 1.6 秒 47 帧降至 0 帧；[#7261](https://github.com/HKUDS/nanobot/pull/7261) Chat Completions 事件处理耗时由 2.960 ms 降至 0.462 ms。

整体看，项目在稳定性与渠道可靠性上明显前进，新功能层面以 MCP 账号管理为亮点。

## 4. 社区热点

- [#7219 Add SandBase as a built-in provider](https://github.com/HKUDS/nanobot/issues/7219)（3 评论，已关闭）— 用户希望接入 OpenAI 兼容的第三方推理平台，反映“多 provider 即插即用”是核心诉求。
- [#7216 A real browser for the agent, with live view and takeover in WebUI](https://github.com/HKUDS/nanobot/issues/7216)（3 评论，已关闭）— 指向验证码、登录、2FA 等真实网页任务痛点，并要求用户可视化接管。
- [#7187 bug(mcp): call_tool schema strips dynamic arguments](https://github.com/HKUDS/nanobot/issues/7187)（3 评论，已关闭）— MCP 动态工具参数被剥离，属于影响可用性的功能缺陷，讨论热度高。
- [#7267 MCP: sign out of an OAuth server without removing it](https://github.com/HKUDS/nanobot/issues/7267)（2 评论，已关闭）— 对应 PR #7274 已合并，响应速度快。
- [#7213 Telegram groupPolicy=allowlist 启动失败](https://github.com/HKUDS/nanobot/issues/7213)（2 评论，已关闭）— 配置契约与类型定义不一致的典型问题。

讨论热点集中在 **MCP 集成质量**与**渠道配置一致性**两条主线，说明用户已进入较深入的生产使用阶段。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 高（安全） | [#7255](https://github.com/HKUDS/nanobot/issues/7255) Slack `@handle` 可能投递给显示名相同的其他成员，且错误收件人被缓存后持续接收消息 | 已有 fix PR [#7272](https://github.com/HKUDS/nanobot/pull/7272) |
| 高（可用性） | [#7177](https://github.com/HKUDS/nanobot/issues/7177) 超预算自动压缩抛 `ArchiveError`，直接终止整轮对话而非降级 | 已关闭；相关补偿见 [#7276](https://github.com/HKUDS/nanobot/pull/7276)（待合并，处理“摘要过大无法保存”） |
| 中 | [#7187](https://github.com/HKUDS/nanobot/issues/7187) MCP `call_tool` 动态参数在 WebSocket 发送前被剥离 | 已关闭 |
| 中 | [#7266](https://github.com/HKUDS/nanobot/issues/7266) cron 工具 `message` 参数被剥离，`action=add` 必然失败（nanobot 0.3.5） | **仍开放，暂无 fix PR** |
| 中 | [#6844](https://github.com/HKUDS/nanobot/issues/6844) `mimo-v2.6-flash` 下数组形式 `type` 的工具 schema 导致参数不可用 | **仍开放** |
| 中 | [#7257](https://github.com/HKUDS/nanobot/issues/7257) 名为 heartbeat/dream 的定时任务不执行但记录为 ok | 已有 fix PR [#7270](https://github.com/HKUDS/nanobot/pull/7270) |
| 中 | [#7256](https://github.com/HKUDS/nanobot/issues/7256) 飞书纯附件消息上传失败仍记为 sent | 已有 fix PR [#7273](https://github.com/HKUDS/nanobot/pull/7273) |
| 中 | [#7254](https://github.com/HKUDS/nanobot/issues/7254) 无 Subject 邮件绕过 `autoReplyEnabled: false` | 已有 fix PR [#7271](https://github.com/HKUDS/nanobot/pull/7271) |
| 中 | [#7253](https://github.com/HKUDS/nanobot/issues/7253) Dream 自动提交连带提交用户已暂存文件 | 已有 fix PR [#7269](https://github.com/HKUDS/nanobot/pull/7269) |
| 低 | [#7213](https://github.com/HKUDS/nanobot/issues/7213) Telegram `group_policy` 类型仅接受 open/mention，选择 allowlist 后无法启动 | 已关闭 |

值得注意：#7266 与 #7187 症状高度相似（工具调用参数在到达执行层前被剥离），建议合并排查。

## 6. 功能请求与路线图信号

- **Agent 真实浏览器 + WebUI 实时接管**（[#7216](https://github.com/HKUDS/nanobot/issues/7216)）：诉求明确（CAPTCHA、登录、2FA），但改动面大，未见对应 PR，短期落地可能性低。
- **Docker 可选构建组**：[#7214](https://github.com/HKUDS/nanobot/issues/7214)（ffmpeg / Node.js / yt-dlp）与 [#7215](https://github.com/HKUDS/nanobot/issues/7215)（无头 LibreOffice 与字体）。二者提议为 opt-in 的 `office` 等构建组，改动隔离性好，较易纳入下一版本。
- **WebUI 全尺寸文档预览**（[#7218](https://github.com/HKUDS/nanobot/issues/7218)，标记 priority: p2，仍开放）：与 #7215 组合可形成“生成—预览”闭环。
- **文件管理器**（[#6822](https://github.com/HKUDS/nanobot/issues/6822)，自 2026-11-27 起开放）：Docker 部署下查看/上传/下载文件不便，需求真实但尚无 PR。
- **内置 SandBase provider**（[#7219](https://github.com/HKUDS/nanobot/issues/7219)）：与 #6965 暴露的 provider 层问题（默认模型存在下线日期、`xai_grok` 每请求生成新会话 ID、两套 maxTokens 路径不一致）共同指向 provider 抽象需要一次系统性整理。
- **web_search 可选 objective 参数**（[#7197](https://github.com/HKUDS/nanobot/issues/7197)）：小范围增量，已关闭，落地成本低。
- **俄语本地化**（[#7220](https://github.com/HKUDS/nanobot/issues/7220)）：已关闭，i18n 体系已被验证可扩展。

## 7. 用户反馈摘要

- **生产部署摩擦**：用户以 Docker 部署后，缺乏文件管理与文档预览/转换能力，日常使用被迫频繁跳出 WebUI（#6822、#7215、#7218）。
- **Agent 能力天花板**：仅抓取 HTML 无法完成“登录后找发票”类任务，用户希望有人工接管的兜底路径（#7216）。
- **静默失败最伤信任**：多条反馈（#7256、#7257、#7253）的核心不满不是功能缺失，而是**失败被记录为成功**——飞书附件丢失仍标 sent、定时任务未执行仍标 ok、Dream 误提交用户文件。
- **配置契约不一致**：WebUI 提供的选项在后端类型中被拒绝（#7213），属于典型的用户可感知“配置无效”。
- **MCP 使用深度上升**：OAuth 账号切换、动态工具参数、无效输出误触发重连（[#7264](https://github.com/HKUDS/nanobot/pull/7264)）等反馈，说明用户已在多 MCP 服务器的真实场景中运行。
- 所有条目 👍 均为 0–1，反映当前社区规模下“点赞”并非主要信号，**评论与提交质量**更能代表参与度。

## 8. 待处理积压

- [#6965 Default model has a shutdown date; xai_grok sends a new conv id per request; two maxTokens paths](https://github.com/HKUDS/nanobot/issues/6965) — 创建于 2026-12-03，仍开放。涉及默认模型下线风险与 provider 行为不一致，**时间敏感**，建议优先排期。
- [#6844 Tool calls unusable with array-form parameter type (mimo-v2.6-flash)](https://github.com/HKUDS/nanobot/issues/6844) — 创建于 2026-11-30，仍开放，影响特定 provider 下的全部工具调用，属阻断级兼容问题。
- [#6822 文件管理器](https://github.com/HKUDS/nanobot/issues/6822) — 创建于 2026-11-27，仍开放，跨版本持续被提及但无 PR 承接。
- [#7266 cron `message` 参数被剥离](https://github.com/HKUDS/nanobot/issues/7266) — 今日新开，但所属模式（参数剥离）已在 #7187 出现过，建议合并为一个根因追踪项。
- 待合并 PR 共 5 条，其中 [#7276](https://github.com/HKUDS/nanobot/pull/7276)（压缩摘要过大时重试）与 [#7023](https://github.com/HKUDS/nanobot/pull/7023)（子智能体信号统一、WebUI 内联打开子会话，创建于 2026-12-06）值得维护者尽快给出结论，后者积压较久且改动方向影响架构。

---
*注：本日报仅基于所提供的 GitHub 数据生成；PR 评论数在数据源中为 `undefined`，故未作评论热度排序依据。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报（2026-12-13）

## 1. 今日速览

项目今日维持高强度开发节奏：24 小时内 50 条 Issue 更新（全部为开放/活跃，零关闭）、50 条 PR 更新（46 条待合并、4 条合并/关闭），并发布 3 个版本（v1.0.3 正式版及两个 canary 快照）。社区侧以 Bug 讨论为主，评论最多的 Issue 集中在 `delegate_task` 状态误报、Desktop 消息渲染与折叠、macOS 网关重启等稳定性问题，未见重大功能级议题。PR 侧以维护者 teknium1 当日提交的一批修复为主，覆盖 Desktop 消息 ID 稳定性、认证插件隔离、cron 生命周期守卫与安装 E2E，表明团队正在消化 v1.0.2→v1.0.3 的回归面。整体活跃度评估：**高**，但健康度存在隐忧——今日关闭 Issue 为 0，积压压力继续累积（多条 8–11 月 Issue 仍在更新但未解决）。

## 2. 版本发布

- **v1.0.3（稳定版，2026-12-12）**：补丁版本，将 v1.0.2 以来合并的约 372 个 PR 汇总发布，覆盖桌面应用（macOS .dmg/.zip、Windows 安装器、Linux AppImage）、Microsoft Store 应用、CLI、Docker 及 Hermes Cloud 全渠道。
- **canary.20261213T065224Z-v1.0.3（2026-12-13）** 与 **canary.20261212T203744Z-v1.0.3（2026-12-12）**：基于 v1.0.3 的灰度构建，发布说明为构建表格，未披露具体变更。

数据中未提及破坏性变更或迁移注意事项；v1.0.3 为 patch 汇总发布，建议以各渠道安装器升级。

## 3. 项目进展

今日合并/关闭的 PR 共 4 条，均为修复类：

- **[CLOSED] #168362 fix(desktop): keep transcript message IDs stable across history page shifts** — 加载更早消息时不再重命名已可见回复（ID 由 `-1-assistant` 变为 `-3-assistant` 导致 React 重渲染）。与当日新开的 #169243 指向同一根因，属 Desktop 渲染稳定性关键推进。
- **[CLOSED] #169221 fix(vision): use POSIX paths for sandbox image reads** — 修复 Windows 主机向 Linux 沙箱命令注入反斜杠导致 `vision_analyze` 失败（关联 #168963），并启用 `set -o pipefail`。

待合并队列中值得关注的新增修复：#169243（Desktop 打开聊天时错误闪现与重载）、#169233（Claude Code 登录不再被内置 anthropic provider 借用）、#169241（cron 守卫不再误拒大型 JS bundle 的本地 npm CLI）、#169244（ACP 会话遵循 `agent.disabled_toolsets`）。

整体判断：项目正快速收敛 v1.0.x 系列的回归缺陷，但对新功能的推进有限，今日进展主要体现在修复与打磨。

## 4. 社区热点

- **#96355 `delegate_task` 在 output_schema 校验失败时仍返回 completed**（9 条评论，创建于 2026-08-27，跨 3 个多月仍开放）— https://github.com/NousResearch/hermes-agent/issues/96355 。诉求核心是智能体编排的**状态可信度**：schema 校验已识别失败，任务状态却未同步，直接影响下游自动化。
- **#167593 [Desktop] 回答后接后台进程通知时，首个回答被折叠进 "Worked for" 并消失**（8 条评论）— https://github.com/NousResearch/hermes-agent/issues/167593 。用户担心**内容丢失**，属感知严重度高的 UI 缺陷。
- **#153226 macOS `hermes update` 重启网关绕过 launchd 与 osascript、丢失本地网络访问（`Errno 65`）**（5 条评论）— https://github.com/NousResearch/hermes-agent/issues/153226 。涉及更新流程后网关不可用。
- 另有 #136826（Desktop 不刷新外部替换的 bot 头像）、#80136（TTS 单位/符号扩展硬编码英文，法语语音读作 "percent"）各 5 条评论，均为 8–10 月提出、至今仍在讨论。

分析：热点高度集中于**长尾未解的 P2 级问题**，而非新功能争论。评论数最高的 Issue 平均已开放 2–4 个月，反映修复排期与社区预期的差距。

## 5. Bug 与稳定性

按严重程度（P1 → P3）排列：

**P1**
- **#167355 ErrorBoundary 未同步 #164458 的 useClientLookup Key-not-found 修复，持久化消息 ID 仍致渲染崩溃** — https://github.com/NousResearch/hermes-agent/issues/167355 。今日无对应 fix PR。
- **#167358 Desktop v1.0.0 以列表位置键控 transcript 消息，导致部分回复缺失、隐藏中间答案与 useClientLookup 双重卸载崩溃** — https://github.com/NousResearch/hermes-agent/issues/167358 。**已有 fix PR：#168362（已关闭）与 #169243（待合并）**。
- **#164405 网关在轮次中途重启后，消息平台会话被 unknown_execution 栅栏无限期暂停，需 `/discard` 恢复** — https://github.com/NousResearch/hermes-agent/issues/164405 。无 fix PR。

**P2（代表性）**
- #96355 delegate_task 状态误报（见上），无 fix PR。
- #167593 Desktop 回答被折叠（见上），无 fix PR。
- #153226 macOS 更新后网关丢失本地网络，无 fix PR。
- #158952 文件变更校验器脚注在会话持久化之后追加，导致交付回复与存储回复不一致 — https://github.com/NousResearch/hermes-agent/issues/158952 。
- #156423 `ProviderProfile.fetch_models` 在 gzip 编码的 /models 响应上崩溃（Kimi Coding Plan）— https://github.com/NousResearch/hermes-agent/issues/156423 。
- #168505 `browser_exec` 在 Windows + `use_real_profile: true` 下挂起 420 秒（CDP 握手不完成）— https://github.com/NousResearch/hermes-agent/issues/168505 。
- #101408 Desktop WebSocket 1006 断连重连后单个会话脱离网关，输入静默丢失 — https://github.com/NousResearch/hermes-agent/issues/101408 。
- #169029 Desktop `/reasoning full|clamp` 被 invalid_params 拒绝（命令帮助与规范处理器不一致）— https://github.com/NousResearch/hermes-agent/issues/169029 。今日新开。
- #169154 `session.title` 声明于网关 RPC 契约却未注册到 `GatewaySessionControls.handlers()` — https://github.com/NousResearch/hermes-agent/issues/169154 。今日新开。
- #88284 `x_search` 不重试 HTTP 429 且省略 `x_search_calls`，无源回答看似实时 — https://github.com/NousResearch/hermes-agent/issues/88284 。
- #161708 WhatsApp 群聊 poll 投票无法送达 clarify（发送者取自 poll 创建者）— https://github.com/NousResearch/hermes-agent/issues/161708 。

**P3**
- #149921 随包配置模板自身创建的空 section 触发每次启动告警 — https://github.com/NousResearch/hermes-agent/issues/149921 。**已有 fix PR：#134835（待合并）**。

判断：Desktop 渲染层是今日缺陷密度最高的区域（P1 两条、P2 多条），但也是修复推进最快处。

## 6. 功能请求与路线图信号

- **#156124 更安全的 background-review 技能写入 + 一等公民的评审者选择（模型/回退槽/配置文件）**（P3，4 条评论）— https://github.com/NousResearch/hermes-agent/issues/156124 。诉求为多配置文件安装下的自主写入审批与外部目录可见性。今日无对应实现 PR，短期纳入可能性较低。
- 与 #169244（ACP 遵循 `agent.disabled_toolsets`）同属**配置约束真正生效**主题，此类修复可能被吸收进下一补丁版本。
- #169232 feat(desktop): 失活目标一键忽略 — https://github.com/NousResearch/hermes-agent/pull/169232 。已有 PR 待合并，**下个版本落地概率高**。
- #167899 `hermes mcp login` 支持头部门控代理（Cloudflare Access 服务令牌、API 网关密钥）— https://github.com/NousResearch/hermes-agent/pull/167899 。已开源 PR，属企业部署场景的实用增强。

## 7. 用户反馈摘要

**核心痛点**
- **状态与内容不可信**：任务被标为完成但实际未满足 schema（#96355）；交付回复与存储回复不一致（#158952）；无源搜索结果缺少调用记录（#88284）。
- **错误信息不可操作**：#147620 汇总 Discord 支持中的"痛点簇"——错误卡片只呈现通用提示，真正原因（模型不存在、SSH 后端丢失、压缩下限、回退 401/404）藏在日志或调试包中 — https://github.com/NousResearch/hermes-agent/issues/147620 。
- **多会话/多端一致性**：Desktop 断连后单会话脱管并静默丢弃输入（#101408）；外部替换的头像永不刷新（#136826）；v1.0.0 中以位置键控消息导致回复丢失（#167358）。
- **国际化缺失**：TTS 语音语言为法语时仍以英文展开单位符号（#80136）。
- **平台细节**：Windows 上浏览器执行挂起、插件清理遇 WinError 32；macOS 更新后网关失去本地网络访问。

**使用场景**：多配置文件/多 bot 安装、桌面端长会话与流式输出、消息平台（Discord、WhatsApp）网关运维、后台评审与委派子智能体、企业代理下的 MCP 接入。

**满意度信号**：数据未提供明确正面反馈；间接看，v1.0.3 单次汇总约 372 个 PR，且用户持续在旧 Issue 下追加复现与细节，说明深度使用与投入度较高。

## 8. 待处理积压

建议维护者优先关注以下长期未决且今日仍有活动的事项：

- **#96355**（2026-08-27 创建，9 条评论，P2，needs-repro）— 已超三个月，为全站评论最多 Issue，建议明确结论或复现路径。
- **#80136**（2026-08-06 创建，5 条评论）— i18n 类问题积压近四个月。
- **#101408**（2026-09-02 创建，3 条评论）— 带 `sweeper:risk-session-state`、`sweeper:risk-message-delivery` 风险标记，涉会话状态与消息投递。
- **#134835**（2026-10-08 创建，待合并）— 消除配置健康检查误报的 fix PR 已挂起两个月。
- **#145055**（2026-10-26 创建，待合并）— 限制启动期 git 探测的 fix PR 亦长期待审。
- **#146362**（2026-10-29 创建，待合并）— Windows 长路径下配置克隆失败的修复仍待合并。
- **#147620**（2026-11-01 创建）— 来自每周 pain miner 的 UX 缺口汇总，涉六个支持线程，尚无 fix PR。

**健康度提示**：今日 0 条 Issue 关闭，而新增/活跃 50 条、待合并 PR 46 条。若关闭速率持续低于新增速率，即使发布节奏稳定，社区满意度也可能因长尾缺陷滞留而下降。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-12-13）

## 1. 今日速览
过去24小时项目维持中等活跃：2 条 Issue 更新（1 活跃、1 关闭）、6 条 PR 更新（3 待合并、3 已关闭/合并），无新版本发布。今日有两条实质性的修复 PR（#3491、#3490）在持续更新，均聚焦并发写入与技能导入的边界问题。同时有两条来自 2026-03 的老 PR（#1551、#1560）被关闭，属于积压清理。整体看，项目处于"小步修复 + 积压清理"阶段，核心贡献者活跃但社区功能讨论热度有限（👍 普遍为 0）。

## 2. 版本发布
过去24小时无新版本发布（Releases 为空），本节略。

## 3. 项目进展
今日关闭/合并的 3 条 PR 主要为历史积压清理，未见新功能并入主干：

- **#1551 [CLOSED]** `fix: merge PR #1428 #1422 #1417` — 合并三个早期开放 PR 的修复。作者 xuwei-xy，创建于 2026-03-14。
  链接: sipeed/picoclaw PR #1551
- **#1560 [CLOSED]** `fix: merge PR #1312 #1311 #1308` — 同样为捆绑合并三个早期 PR 的修复。
  链接: sipeed/picoclaw PR #1560
- **#2810 [CLOSED]** `Sync with upstream/main (1095 commits) + forward-port magicform customizations` — 从 upstream/main 同步约 1095 个提交（上次同步点 `7ea7bb0`），并将其 6 个定制提交前向移植到上游重构后的布局（agent loop 拆分为 `agent_*.go`、tools 重组等）。作者 nuestraai，创建于 2026-05-07。
  链接: sipeed/picoclaw PR #2810

**评估**：合入内容以清理和下游同步为主，项目主干功能推进有限；真正的新修复仍停留在待合并状态（见下）。

## 4. 社区热点
今日评论最多的条目（各 3 条评论）为两条 Issue，是讨论焦点：

- **#3484 [OPEN] [stale] [Feature] Add AI/ML API as a named OpenAI-compatible provider** — 由 AI/ML API 团队（Lookoff-AIMLAPI）提出，希望将 aimlapi.com 作为具名 OpenAI 兼容 provider 接入（自称聚合 10,000+ 模型与 MCP 工具、400k+ 用户）。诉求本质是**商业合作式集成请求**，关注点为用户凭 AI/ML API key 即可开箱使用。
  链接: sipeed/picoclaw Issue #3484
- **#3477 [CLOSED] [stale] Telegram channel: attachment download bypasses settings.proxy and connects directly** — 用户 vervolk 报告 Telegram 频道下载附件时绕过 `settings.proxy` 直连，仅有 Bot API 客户端（telego）走代理，在仅能经代理访问 api.telegram.org 的网络环境下失败。已于今日关闭（GitHub 未显示关联 fix PR）。
  链接: sipeed/picoclaw Issue #3477

**诉求分析**：一条是生态方希望借 provider 集成获客，一条是真实用户的代理可用性问题。两条均带 `[stale]` 标签，说明曾长期未被响应后又被推动。

## 5. Bug 与稳定性
按影响程度排列：

| 严重度 | 问题 | 状态 | 是否有 Fix PR |
|---|---|---|---|
| 高 | **#3477** Telegram 附件下载绕过 `settings.proxy` 直连，导致仅有代理可达 api.telegram.org 的网络下附件功能不可用 | 已关闭（已关闭，未见关联 fix PR） | 未见 |
| 中 | **#3491** 同目录并发写入偶发 `file exists` 错误（同一进程内两个 goroutine 看到相同时间戳，临时文件冲突） | OPEN，2026-12-13 更新 | 是，PR #3491 本身即修复（fix(fileutil)），待合并 |
| 中 | **#3490** 技能描述含 342 个中文字符时从 `picoclaw skills list` 消失；Web 导入在 1,024 字节处截断，可能切出半个 UTF-8 字符 | OPEN，2026-12-13 更新 | 是，PR #3490 本身即修复（改为按 rune 计数），待合并 |
| 低-中 | **#3483** DuckDuckGo 结果中标题/URL 无 snippet 时，链接与摘要分别收集导致错位，第二条结果文本可能挂到第一条下 | OPEN，2026-12-12 更新 | 是，PR #3483 本身即修复，待合并 |

**评估**：今日聚焦的两个 fix PR（#3491、#3490）都是较扎实的边界条件修复，尤其 #3490 的多字节字符问题对中文用户影响直接；建议优先评审合入。

## 6. 功能请求与路线图信号
- **#3484 AI/ML API 作为具名 OpenAI 兼容 provider**：结合已有 PR 判断，仓库已有"具名 OpenAI 兼容 provider"的抽象，接入成本偏配置层；但属于第三方商业集成，是否纳入下一版本取决于维护者对生态请求的取舍，目前仅有 Issue、无实现 PR，**纳入下一版本可能性中等偏低**。
- 间接信号：PR #2810 显示存在下游 fork（nuestraai/magicform）在做 1095 提交级的上游同步与定制前向移植，反映**下游对上游重构（agent loop 拆分、tools 重组）的适配成本**，提示维护者关注结构变更对下游的破坏性。

## 7. 用户反馈摘要
- **代理/网络环境痛点**（#3477）：用户 vervolk 的场景是"api.telegram.org 仅能经代理访问"的受限网络；痛点是代理配置在频道附件下载路径上未生效，属配置一致性缺口。
- **中文/i18n 真实使用**（#3490）：技能描述含大量中文字符导致条目"消失"，说明有真实中文用户在用技能导入与列表功能，且此前按字节计数对多字节文本不友好。
- **第三方生态主动上门**（#3484）：AI/ML API 团队主动提集成，侧面反映 PicoClaw 在 AI 聚合场景中具备被集成价值；其"400k+ 用户""10,000+ 模型"为对方自述，未独立核实。
- 满意/不满意：本日数据中未见明确正面评价，反馈集中在具体缺陷，属于偏"修 bug"型社区氛围。

## 8. 待处理积压
- **#3484 [OPEN] [stale]**（创建 2026-12-02，已讨论 3 条但仍 stale）— 生态合作型请求，建议维护者明确表态接受或拒绝，避免公开 Issue 长期悬置。
  链接: sipeed/picoclaw Issue #3484
- **#3491 / #3490 / #3483 [OPEN]** — 三条有实质修复、待合并的 PR，其中 #3490、#3491 均在 2026-12-13 仍有更新，建议尽快安排评审合入，避免重蹈 #1551/#1560 那类跨 9 个月才关闭的积压覆辙。
  链接: sipeed/picoclaw PR #3491 | sipeed/picoclaw PR #3490 | sipeed/picoclaw PR #3483
- **#3477 已关闭但未见关联 fix PR** — 需维护者确认代理绕过问题是否真正解决，否则可能以"关闭未修复"形式回流为新 Issue。
  链接: sipeed/picoclaw Issue #3477

---
*数据来源：sipeed/picoclaw GitHub 过去24小时动态。所有指标、标题、作者、日期均取自给定数据，未作推断补充。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-13

## 1. 今日速览

今日项目活跃度偏低但方向集中：全天无新版本发布，无 PR 合并或关闭，1 条 Issue 与 2 条 PR 仅有状态更新。核心议题围绕 OneCLI 网关版本升级——Issue #4068 请求支持 OneCLI 2.x，而 PR #4674 已进一步提出直接迁移至 OneCLI 3，二者在升级目标上存在版本落差，需维护者协调。另有一条核心模块稳定性修复 PR #4467 处于待合并状态。整体健康度：无新增崩溃类问题，但合并管线停滞，积压的升级类工作正在累积。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无 PR 合并或关闭，项目代码主线未向前推进。当前有 2 条 PR 待合并：

- **#4674** `feat(add-onecli): move to OneCLI 3`（作者 guyb1，2026-12-13 新建）：将 `/add-onecli` 从 OneCLI 1.45 迁移至 OneCLI 3，并为既有安装提供经过测试的升级路径。该 PR 自述 OneCLI 3 以新机制替换了 agents、secrets 与 grants。这是今日唯一的新增 PR，表明社区已主动越过 Issue #4068 的 2.x 诉求，直接推进到 3.x。
  链接：https://github.com/nanocoai/nanoclaw/pull/4674

- **#4467** `[area/core] fix: drain host sweep before shutdown`（作者 foxsky，2026-11-18 创建，2026-12-13 更新）：关闭期间停止调度 host sweep，并在关闭流程继续前排空在途的 sweep 工作，附带生命周期与关闭测试（自述 52 个测试、覆盖 8 个文件通过）。该 PR 已开放约 25 天仍未合并。
  链接：https://github.com/nanocoai/nanoclaw/pull/4467

## 4. 社区热点

今日唯一有评论记录的条目为 **Issue #4068**（3 条评论），是全天讨论焦点：

- **#4068** `[capability] Support OneCLI 2.x gateway (needed for Google Docs edit scope)`（作者 Philabuster，创建于 2026-10-09，更新于 2026-12-13，评论 3，👍 0）：指出 NanoClaw 将 OneCLI 网关锁定在 1.42.0（`.claude/skills/add-onecli/versions.json`，截至 2026-10-09 `main` 分支仍为该锁定版本），该版本下 Google Docs 连接仅请求 `drive.fi...`（摘要截断）权限，无法满足 Google Docs 编辑所需的 scope。
  链接：https://github.com/nanocoai/nanoclaw/issues/4068

**诉求分析**：用户真实需求是获得 Google Docs 的**编辑**能力，而当前锁定的网关版本在 OAuth scope 上受限。该 Issue 已开放逾两个月，今日重新活跃，说明升级诉求持续存在。值得注意的是，Issue 请求 2.x，而 PR #4674 直接跳到 3.x，升级跨度与兼容策略需要明确决策。

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归问题。稳定性相关动向仅有一条待合并修复：

- **#4467**（核心模块，关闭流程时序问题）：属于关闭阶段资源排空的健壮性修复，非用户可见崩溃。**已有 fix PR，待合并。**
  链接：https://github.com/nanocoai/nanoclaw/pull/4467

## 6. 功能请求与路线图信号

- **OneCLI 网关升级（Google Docs 编辑 scope）**：#4068 提出功能缺口，PR #4674 已给出实现方案。两者合并可能性较高，但需先解决版本目标分歧（2.x vs 3.x）及 1.42.0 / 1.45 锁定版本不一致的问题——Issue 称锁定 1.42.0，PR 称锁定 1.45，维护者应核对 `versions.json` 实际状态。
  链接：https://github.com/nanocoai/nanoclaw/issues/4068 ｜ https://github.com/nanocoai/nanoclaw/pull/4674

## 7. 用户反馈摘要

基于今日可见材料（Issue #4068 摘要及其 3 条评论，评论正文未提供）：

- **痛点**：集成的第三方网关版本过旧，导致 OAuth 授权范围不足，Google Docs 仅能获得受限的 drive 权限，无法完成编辑类工作流。
- **使用场景**：用户通过 NanoClaw 的 `/add-onecli` 技能接入 OneCLI，并将其用于 Google Docs 连接。
- **满意度信号**：Issue 开放两月余未解决，且今日被重新触及，反映升级滞后带来的持续不满；PR #4674 强调"tested upgrade path"，侧面说明社区对既有安装平滑迁移的顾虑。

（注：评论具体内容未在数据中给出，以上仅基于摘要与元数据推断。）

## 8. 待处理积压

- **#4467**（PR，开放约 25 天，2026-11-18 创建）：核心模块关闭流程修复，已有测试覆盖，长期未合并，建议维护者优先 review。
  链接：https://github.com/nanocoai/nanoclaw/pull/4467
- **#4068**（Issue，开放逾 2 个月，2026-10-09 创建）：OneCLI 版本锁定导致 Google Docs 编辑能力缺失，需维护者明确升级路线（2.x 或 3.x）并同步 `versions.json`。
  链接：https://github.com/nanocoai/nanoclaw/issues/4068
- **#4674**（PR，今日新建）：OneCLI 3 迁移，建议与 #4068 一并评审，避免重复或冲突的升级方案。
  链接：https://github.com/nanocoai/nanoclaw/pull/4674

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

# LobsterAI 项目日报（2026-12-13）

## 1. 今日速览

今日项目整体活跃度偏低：过去 24 小时 Issues 无任何新建、活跃或关闭记录，社区讨论进入静默期。PR 层面有 2 条更新，其中 1 条保持开放（#3388，文件选择器默认定位至会话工作区），1 条已关闭（#3387，DSH 插件工作台与运行时治理）。同时，过去 24 小时内没有新版本发布。项目今日的推进主要来自 PR 侧的修复与功能整合，Bug 反馈和新需求信号在公开渠道中缺失。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

**今日关闭：#3387 feat(dsh): add plugin workbench and runtime governance**（作者 fisherdaddy，2026-12-12 创建）
链接：netease-youdao/LobsterAI PR #3387

该 PR 为 DSH 引入了三块能力：
- 插件工作台导航；
- 本地独立 DSH 插件导入；
- 插件运行时治理控制，包括健康检查清单、按会话按需披露工具、分阶段试点更新与回滚、敏感工具审批。

从摘要看，这是一次面向插件生态可管理性的较大规模合入，直接提升了插件运行时的可观测性与安全边界（敏感工具审批、试点更新回滚）。由于该 PR 当前状态为 CLOSED，日报数据未明确标注是被合并还是直接关闭，建议维护者或读者在 PR 页面确认合并状态后再将其计入已发布能力。

**今日新增：#3388 fix(dialog): open file pickers in the session workspace**（作者 cowdedroyal，2026-12-13 创建，仍为 OPEN）
链接：netease-youdao/LobsterAI PR #3388

该修复让"添加文件"对话框在当前会话工作区可用时默认从该目录启动，并在 Cowork 与 side-chat 两处入口都传入工作区、携带可选的默认路径。它关联修复 Issue #3375（该 Issue 今日无更新记录）。这是一个典型的使用体验修复，尚未合并。

## 4. 社区热点

今日无 Issues 更新，两条 PR 的评论数在数据中均为 undefined、👍 均为 0，没有可量化的社区讨论热度。从内容相关性看，唯一被 PR 引用的条目是 Issue #3375（由 #3388 修复），但该 Issue 今日无活动。整体而言，今日不存在社区热点。

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归 Issue。

唯一相关的修复线索是 PR #3388 所修复的 Issue #3375：文件选择器未在会话工作区打开。从描述看，这属于交互缺陷而非崩溃类问题，严重程度偏低，且已有 fix PR（#3388，待合并）。由于该 Issue 本身未在今日数据中出现，无法进一步评估影响范围。

## 6. 功能请求与路线图信号

今日无新功能请求 Issue。

从 PR 侧可读到两个方向性信号：
- **插件生态治理**：#3387 引入插件工作台、本地插件导入与运行时治理（健康清单、按需工具披露、分阶段试点更新与回滚、敏感工具审批）。若该 PR 确已合并，说明项目正在把插件从"可安装"推进到"可治理、可审计"的阶段，这可能是后续版本的稳定方向。
- **会话工作区一致性**：#3388 让文件操作与当前会话工作区对齐，反映产品在多会话（Cowork、side-chat）场景下对上下文一致性的持续打磨。

两者都不构成明确的下版本承诺，需结合维护者的版本计划判断。

## 7. 用户反馈摘要

今日无 Issues 评论数据，无法提炼新的用户痛点或满意度信号。

仅从 PR #3388 的动机可间接推断一个使用场景：用户在多会话（Cowork、side-chat）中执行"添加文件"操作时，期望文件选择器直接落在当前会话的工作目录，而不是让用户手动导航。这属于工作流顺畅度类的体验诉求。

## 8. 待处理积压

- **PR #3388**（OPEN，2026-12-13 创建）：当日新建，尚不构成积压，但需关注评审进度，且其关联的 Issue #3375 需在合并后同步关闭。链接：netease-youdao/LobsterAI PR #3388
- 今日数据未提供长期未响应的 Issue 或 PR 清单，无法识别更早的积压项。建议维护者补充查询长期无更新的开放条目，以评估积压健康度。

---

**健康度小结**：Issues 侧 24 小时零活动，社区互动信号缺失；PR 侧有 1 条关闭、1 条新增修复，工程侧维持小步推进。今日无发布、无 Bug 报告，稳定性面上无负面信号，但社区活跃度偏低，值得关注是否存在反馈渠道流失或项目进入低互动周期。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-13）

## 1. 今日速览

今日 Moltis 项目 **Issues 零更新**，但 **PR 更新达 22 条**，其中 21 条待合并、仅 1 条已关闭，**无新版本发布**。所有列出的 15 条主要 PR 中评论数与点赞数均未记录（显示为 undefined / 0），说明今日缺乏公开讨论热度，PR 活动高度集中在作者 `penso` 的连续堆叠提交上。整体活跃度评估为 **开发推进型、社区互动偏低**：代码合并流转速度尚可，但评审与用户反馈环节几乎静默。

## 2. 版本发布

今日无新版本发布（数据中 Releases 为空），本节省略。

## 3. 项目进展

今日唯一合并/关闭的 PR 是 **#1387 [CLOSED] feat: integrate Moltis v2 desktop, guests, relay, mobile sessions and deployment**（作者 penso，2026-12-12 创建并关闭）。
- 链接：moltis-org/moltis PR #1387
- 内容：将 #1366 至 #1385 的 Moltis v2 路线图与实现整合到单一分支做统一评审，摘要提及本地网关打包桌面应用等。
- 意义：这是 v2 路线图的集成性节点，一次性承载 desktop、guests、relay、mobile sessions 与 deployment 多条主线，是项目向前推进最实质的一步。需注意该 PR 摘要提到「每个原始 head 都是本分支的祖先」，表明其为分支整合而非功能增量，实际功能落地仍取决于下方大量待合并的堆叠 PR。

## 4. 社区热点

数据中所有展示 PR 的评论数均为 undefined、点赞数均为 0，**今日无真正意义上的讨论热点**。相对而言，以下 PR 覆盖范围最广、潜在影响最大：

- **#1387 [CLOSED] Moltis v2 集成**：单日最大范围整合，链接见上。
- **#1374 [OPEN] Verify Moltis pairing, reconnect and streamed chat through Sheprd relays**（moltis-org/moltis PR #1374）：覆盖 GraphQL 会话查询与 WebSocket 流式对话，涉及端到端链路验证。
- **#1370 [OPEN] feat(android): open server-owned sessions from a native client**（moltis-org/moltis PR #1370）：新增原生 Android 客户端，含凭据保护、流式对话、附件、停止、审批与通知。

分析：热点缺失本身值得关注——22 条 PR 中有 21 条待合并且几乎全由同一作者提交，堆叠依赖关系密集（如 #1384 依赖 #1382，二者又依赖 #1381/#1383 等）。这意味着 **评审瓶颈** 而非需求缺失才是当前的主要风险。

## 5. Bug 与稳定性

按涉及影响面排列：

- **中高：#1388 [OPEN] fix(msteams): resolve single-tenant OAuth and JWT tenant consistently**（moltis-org/moltis PR #1388）
  - 问题：单租户 Microsoft Teams 机器人在仅配置 `tenant_id`、未复制 `oauth_tenant` 时，令牌获取失败并报 `AADSTS700016`（应用未在 'Bot Framework' 目录中找到）。属于可复现的鉴权配置类故障。
  - 已有 fix PR：**是**（即本 PR）。

- **低（防御性）：#1385 [OPEN] fix(desktop): guard cloud estimates and recheck saved Droplet identity**（moltis-org/moltis PR #1385）
  - 问题：针对云端估算与已保存 Droplet 身份的一致性做防护，摘要明确「DigitalOcean 访问保持只读，不新增开通或购买按钮」，属稳健性加固而非线上故障。
  - 已有 fix PR：**是**。

今日无 Issues 报告，故无新增崩溃或回归记录。

## 6. 功能请求与路线图信号

今日无用户 Issues 形式的功能请求；路线图信号全部来自 PR 标题与摘要，可归纳为四条主线，**很可能进入 v2 交付范围**：

1. **虚拟 Mac / Guest 体系**：#1381（将 guest 工具绑定到单次授权对话）、#1382（从 Watch 管理安装与启动）、#1383（启动前校验安装与引导前提）、#1384（从 Watch 授权单次 guest 轮次）、#1369（启动前预留内存、磁盘与 Mac 槽位）。链接：moltis-org/moltis PR #1381 / #1382 / #1383 / #1384 / #1369
2. **多端客户端**：#1370（Android 原生客户端）、#1368（iOS 跨主机切换与会话/审批恢复）。
3. **桌面与通道引导**：#1371（在所选 Moltis 服务器上引导通道）、#1378（本地一键配置与虚拟 Mac 控制绑定）、#1380（SSH 私有网关验证与桌面 profile 恢复，摘要提到 `127.0.0.1:13131`）、#1389（应用图标与新手引导吉祥物视觉刷新）。
4. **私有网关与中继**：#1374（Sheprd 中继链路验证）、#1380（SSH 私有网关）。

判断：这些 PR 以堆叠形式相互依赖，建议维护者优先打通底层的 #1369 / #1381 / #1383，以解锁上层桌面与多端能力。

## 7. 用户反馈摘要

今日 Issues 与 PR 评论数据均缺失（评论数为 undefined、点赞为 0），**无法提炼真实用户痛点或满意度信号**。可间接观察到的使用场景来自 PR 摘要本身，而非用户反馈：单租户 Teams 部署的鉴权配置（#1388）、通过 SSH 访问私有网关并恢复已保存桌面 profile（#1380）、iOS 服务器切换后恢复历史与待审批项（#1368）、Android 端凭据保护与按需通知（#1370）。建议维护者主动在相关 PR 征求外部部署方验证。

## 8. 待处理积压

**今日数据未提供各 PR 的创建时长统计，无法据此认定「长期未响应」条目。** 仅从日期可见，除 #1389、#1388 为 2026-12-13 创建外，其余主要 PR 均创建或更新于 2026-12-12，均属近两日新提交，尚不构成积压。需提醒维护者关注的是**结构性风险**：

- 21 条待合并 PR 高度集中于单一作者 `penso`，且形成长依赖链（#1378→#1373、#1382→#1378、#1383→#1381、#1384→#1382、#1385→#1380、#1380→#1375），任何底层 PR 受阻都会连带阻塞上层。
- #1387 虽已关闭，但其声称整合的 #1366–#1385 系列多为待合并状态，合并状态与集成结论之间的一致性建议复核。

链接汇总：moltis-org/moltis PR #1387 / #1388 / #1389

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-13）

> 数据来源：CoPaw（github.com/agentscope-ai/CoPaw）GitHub 数据。注：Issue/PR 链接在原数据中标注为 `agentscope-ai/QwenPaw`，以下沿用原始链接标识。

## 1. 今日速览

- 项目今日无新版本发布，处于持续迭代、非发版节奏。
- 24 小时内共有 6 条 Issue 更新（全部为新开/活跃，0 关闭）与 9 条 PR 更新（7 条待合并、2 条合并/关闭），活跃度中等偏上，以修复与小型功能为主。
- 今日工作集中在四类：CLI/通道启动稳定性（`--port 0`、WebSocket 握手）、Console 前端交互与测试稳定性、插件生态（图片编辑工具）、以及本地模型运行时控制。
- 社区诉求以"能力可控性/可配置性"与"官方移动端"为代表，反映出项目从功能扩张进入体验打磨阶段。
- 无阻塞性重大回归；已出现的两个 Bug 均有对应的修复 PR 在推进或已提交。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

今日有 2 条 PR 合并/关闭，均为小体量修复，属于稳定性维护而非功能推进：

- **PR #8871 [CLOSED] fix(channels): keep Discord code fences balanced at chunk boundaries** — 修复 Discord `chunk_text` 在分块边界处的代码围栏状态判断错误（在决定是否 flush 之前就切换了围栏状态），导致代码块渲染错乱。作者：thejesh23。链接：[#8871](https://github.com/agentscope-ai/QwenPaw/pull/8871)
- **PR #9235 [CLOSED] test(console): stabilize ToolsPage load-recovery dialog-close specs** — 修复 Console 单测中两个 dialog-close 用例的间歇性超时（`role="dialog"` 未卸载）。作者：lorenzozanee。链接：[#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235)

**整体评价**：今日合并量偏低，项目向前推进有限；但待合并队列中有体量较大的功能型 PR（见第 6 节），后续合并节奏值得关注。

## 4. 社区热点

按评论数与反应数排序：

- **Issue #9231 [Feature]: Make scroll continuation-summary model configurable（评论 3，今日最活跃）** — 当前 continuation-summary 硬绑定在对话自身模型上，而其他后台任务已可配置模型；用户希望新增 `summary_model` 槽位或复用 `decision_model`。作者：feng183043996。链接：[#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231)
  - **诉求分析**：反映用户对"后台任务用哪个模型"的细粒度成本/质量控制需求，与本地/多模型部署场景直接相关。
- **Issue #9236 [Feature]: Offline image edit tool（评论 2）** — 请求新增离线 `image-edit` 插件，对工作区图片做缩放、裁剪、旋转、格式转换与压缩，不调用外部图像 API。作者：rezian33。链接：[#9236](https://github.com/agentscope-ai/QwenPaw/issues/9236)
- **Issue #7976 [Feature]: Official QwenPaw mobile app / 希望尽快推出官方移动端（评论 2，👍 1，今日唯一有 👍 的条目）** — 用户希望官方推出并维护至少 Android 端应用，用于在手机上安全连接自建服务完成对话与常用管理；作者表示已自制非官方安卓客户端，但认为不应替代官方长期维护。链接：[#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976)
  - **诉求分析**：自托管场景下的移动端接入是明确缺口，用户已在自行填补，存在被第三方客户端分流的风险。

## 5. Bug 与稳定性

按严重程度排列（均无明确崩溃，属功能缺陷/CI 稳定性问题）：

| 严重度 | Issue | 问题 | 状态 |
|---|---|---|---|
| 高 | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) `app --port 0` 后 Relay 目标端口仍为 0、通道入口无宿主端口 | 在 `main@daf4fbc` 复现；`--port 0` 被接受且 Uvicorn 正常选端口，但启动期初始化的两个消费者在绑定前读取了地址 | **已有 fix PR**：[#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230)（在独立启动时先发布已绑定端口） |
| 中 | [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) AI Code Review 在推送与 PR 关闭后遗留待审批，30 天后触发失败通知 | `pr-ai-review.yml` 工作流缺陷 | 暂无对应 PR |
| 中 | [#9232](https://github.com/agentscope-ai/QwenPaw/issues/9232) Console CI 中两个 ToolsPage load-recovery 测试等待 dialog 关闭超时 | 在 #8719 的 `db49665` 观察到，`main` 为 `daf4fbc` | **已有 fix PR**：[#9235](https://github.com/agentscope-ai/QwenPaw/pull/9235)（今日已关闭） |
| 补充 | PR [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) fix(channels): WebSocket 升级时重复 `Date` 头导致握手 HTTP 500 | worker 自带 `Date` 时 Uvicorn 追加第二个 | 待合并 |

**结论**：暂未发现严重崩溃或大规模回归；`--port 0` 问题影响自托管部署体验，修复已在路上。

## 6. 功能请求与路线图信号

今日 6 条 Issue 中 3 条为功能请求，结合已有 PR 判断：

| 需求 | 对应 PR / 状态 | 纳入下一版本可能性评估 |
|---|---|---|
| 可配置 continuation-summary 模型（#9231） | 无对应 PR，有 3 条讨论 | 改动面小、诉求明确，具备进入近期版本的条件 |
| 离线 image-edit 工具（#9236） | **已有 PR [#9237](https://github.com/agentscope-ai/QwenPaw/pull/9237)**（first-time-contributor，size/XL），同作者 | 插件形态、可独立合入，进入近期版本可能性较高 |
| 官方移动端（#7976） | 无 PR | 属长期路线图级别投入，短期难以落地 |

其他与路线图相关的重要待合并 PR：

- **PR #8649 [Under Review, size/L] feat(local-models): llama.cpp GPU controls and runtime auto-update** — 属于三 PR 系列中的第一个（顺序：本 PR → #8647 managed M... → 第三个），负责 llama.cpp GPU 控制与运行时自动更新，需最先合并。自 2026-11-09 起持续在审。链接：[#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)
- **PR #9233 [size/L] feat(backup): make conversation history optional** — 当前备份工作区必然包含对话历史，大历史实例下即使用户只想迁移配置也要快照/压缩/解压会话数据；该 PR 使历史成为可选。链接：[#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233)
- **PR #9213 [first-time-contributor, size/S] docs(agents): guide parallel foreground delegation** — 当请求包含面向不同已配置 agent 的独立任务时，工具描述与中英文协作技能将提示模型在同一回合为每个目标发起一次 `chat_with_agent` 调用。链接：[#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213)

## 7. 用户反馈摘要

- **精细化控制诉求（#9231）**：用户清楚区分"对话模型"与"后台任务模型"，希望后台摘要不再强制消耗对话模型，体现成本与质量的权衡需求。
- **离线/隐私优先诉求（#9236）**：明确要求"不调用任何外部图像 API"的本地图像处理，说明存在对数据不出本地的使用场景。
- **自托管移动接入缺口（#7976）**：用户为个人需求自制非官方安卓客户端，同时主动呼吁官方维护，说明官方客户端缺失已被用户感知并自行填补，用户对"官方长期维护"有明确期待。
- **部署可用性摩擦（#9220）**：`--port 0` 这类常见部署方式在启动后期才暴露副作用，影响自托管体验。
- **自动化流程噪声（#9234）**：CI/AI Review 流程在 PR 关闭 30 天后仍产生失败通知，对维护者构成干扰。

整体情绪偏建设性：用户以详细复现步骤与配套 PR 的方式反馈，未见对核心功能的强烈不满。

## 8. 待处理积压

- **PR #8649（llama.cpp GPU 控制与运行时自动更新）** — 自 2026-11-09 创建，至今约一个月仍处 Under Review，且是与其他两个 PR 组成系列的合并前置项，积压会连带阻塞后续 PR。建议维护者优先给出审阅结论。链接：[#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)
- **Issue #7976（官方移动端）** — 创建于 2026-09-24，距今近三个月，今日再次更新但无维护者明确路线图回应，建议至少给出官方立场（是否纳入规划、是否认可社区非官方客户端）。链接：[#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976)
- **Issue #9234（AI Code Review 遗留待审批）** — 已明确问题与触发路径，但今日无对应 fix PR，且延迟 30 天才暴露，建议尽快排期。链接：[#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234)
- 提示：数据中 PR #8871 创建于 2026-11-23、#8649 创建于 2026-11-09，均属较长在线周期条目；#8871 今日已关闭，无需再跟。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-13

## 1. 今日速览

项目今日维持高强度开发节奏：过去 24 小时 12 条 Issue 全部处于新开/活跃状态、无一关闭，PR 侧 50 条更新中 48 条待合并、仅 2 条合并或关闭，且无新版本发布。活跃度评估为**高吞吐、低收敛**——投入以修复与功能提案为主，但合并速率明显滞后于提交速率，积压呈扩大趋势。当日新开 Issue 中记忆系统相关占 3 条（#13267、#13308、#13309），其中 #13308 被标记为 S0 数据丢失/安全风险，是今日最需优先关注的信号。PR 侧围绕“私有 Web 聊天频道”“记忆召回控制”“配置写入校验”形成多个平行工作流，说明核心维护方向正集中在会话通道与记忆子系统。

> 说明：数据中未提供 Issues/PRs 的总量、合并周期等基线指标，以下活跃度判断仅基于今日快照的相对结构。

## 2. 版本发布

无新版本发布（过去 24 小时 Releases 数为 0），本节省略。

## 3. 项目进展

今日合并/关闭的 PR 共 2 条，但所提供明细（评论数最多的 15 条摘录）中均为 OPEN 状态，未列出这 2 条已合并/关闭 PR 的具体内容，因此无法说明其推进的具体功能或修复。可确认的进展信号来自待合并队列中已成熟的工作：

- **#13318 feat(memory): per-agent 关闭自动记忆召回**：新增 `[agents.<alias>.memory] auto_recall`（默认 `true`），对应 Issue #12891 的提案。（https://github.com/zeroclaw-labs/zeroclaw/pull/13318）
- **#13317 fix(memory): 防止自动保存的输入占用召回槽位**：修复 `memory.auto_save=true` 时本轮用户输入以 `user_msg_*` 形式写入并挤占召回结果的问题。（https://github.com/zeroclaw-labs/zeroclaw/pull/13317）
- **#13310 fix(memory): SQLite 不再静默覆盖被取代的记忆**：修复键复用导致旧文本被覆盖但 `superseded_by` 链接残留的问题，与今日 Issue #13308 属同一问题域。（https://github.com/zeroclaw-labs/zeroclaw/pull/13310）
- **#13311 fix(channels): 从 pull_request_url 读取 Gitea PR 评论编号**：为 `GiteaComment` 增加 serde 默认字段。（https://github.com/zeroclaw-labs/zeroclaw/pull/13311）
- **#13313 / #13315 / #13316 私有 Web 聊天频道系列（MVP、Markdown 渲染、历史保留窗口）**：同一作者提交的三件套，构成一条完整的新通道落地路径。（https://github.com/zeroclaw-labs/zeroclaw/pull/13313）

整体判断：今日“向前迈进”主要体现为记忆子系统的问题收敛（3 个修复/增强 PR 与 3 个 Issue 相互呼应），但均未合并，实际落地量为零。

## 4. 社区热点

按今日可见评论数排序：

| 条目 | 类型 | 评论 | 状态 |
|---|---|---|---|
| #9284 config flush 覆盖并发写入 | Bug | 7 | OPEN，已接受，risk:high |
| #12447 Wazuh 调查工具集成 | Feature | 5 | OPEN |
| #12816 仅在设置 vision 时包裹 VisionOverrideProvider | Enhancement | 2 | OPEN |
| #13267 无 embedder 时记忆注入失效 | Bug | 2 | OPEN |
| #12041 Gitea/Forgejo 功能与 GitHub 对齐 | Enhancement | 1 | OPEN |

- **#9284**（https://github.com/zeroclaw-labs/zeroclaw/issues/9284）：`RpcDispatcher::flush_config` 分三步刷新脏配置，存在并发写覆盖风险；该 Issue 自 2026-07-23 创建，讨论持续近 5 个月，是今日跨度最长、讨论最充分的话题。背后诉求是**配置持久化的并发安全性**。
- **#12447**（https://github.com/zeroclaw-labs/zeroclaw/issues/12447）：Wazuh SIEM 调查集成，诉求为“最小权限凭证 + 证据脱敏 + 只读有界操作 + 可选告警触发”，指向安全运维场景下的真实生产需求。
- **#12041**（https://github.com/zeroclaw-labs/zeroclaw/issues/12041）：Gitea/Forgejo 通道与 GitHub 通道功能不对等，与今日 #13305、PR #13311 构成同一痛点簇，社区对自托管 forge 的支持期待明确。
- PR 侧评论数字段为 `undefined`，无法据此排序；仅能依据提交密度判断，#13313/#13315/#13316 系列与 #12744/#13141 文档配套组合值得关注。

## 5. Bug 与稳定性

按严重程度排列：

1. **S0｜#13308 `memory clear` 误删其他 agent 同键记忆**（https://github.com/zeroclaw-labs/zeroclaw/issues/13308）
   SQLite 后端下两个 agent 可使用同一 key，而 `zeroclaw memory clear` 仅按 key 删除，造成跨 agent 数据丢失。**已有相关 fix PR #13310**（https://github.com/zeroclaw-labs/zeroclaw/pull/13310），但后者描述聚焦“静默覆盖被取代记忆”，两方面是否完全覆盖需维护者确认。

2. **S2｜#9284 配置 flush 覆盖并发写入**（https://github.com/zeroclaw-labs/zeroclaw/issues/9284）
   `crates/zeroclaw-runtime/src/rpc/dispatch.rs:539-547`（master `f75b36a27`）。标签含 priority:p1 / risk:high / status:accepted。相关 PR #10499“校验持久化配置写入”可能涉及同一代码路径（https://github.com/zeroclaw-labs/zeroclaw/pull/10499），但未标注为该 Issue 的 fix。

3. **S2｜#13267 默认无 embedder 时核心/每日记忆永不注入**（https://github.com/zeroclaw-labs/zeroclaw/issues/13267）
   默认 `embedding_provider = "none"`（关键词召回）下，整合与 agent 自存的记忆不会进入会话。**无明确 fix PR**；PR #13317 处理的是相邻但不同的问题（召回槽位被自身输入占用）。

4. **S2｜#13305 Forgejo Git 通道静默丢弃 PR 评论中的 mention**（https://github.com/zeroclaw-labs/zeroclaw/issues/13305）
   条件为 `mention_only = true` + 评论传输开启 + 默认 30 秒轮询。**已有 fix PR #13311**（https://github.com/zeroclaw-labs/zeroclaw/pull/13311）。

5. **S2｜#13309 含快照键标题行的笔记在恢复时被拆成两段记忆**（https://github.com/zeroclaw-labs/zeroclaw/issues/13309）
   `MEMORY_SNAPSHOT.md` 以 `` ### 🔑 `key` `` 行分隔记忆，正文中出现同样格式即被误切。**无 fix PR**。

另有非严格缺陷类项目：#12979 修复“终端会话状态写入失败被丢弃导致会话卡在运行态”（https://github.com/zeroclaw-labs/zeroclaw/pull/12979）、#12174 修复 Lark markdown 分块未按 UTF-8 边界切分（https://github.com/zeroclaw-labs/zeroclaw/pull/12174），二者均为待合并状态。

## 6. 功能请求与路线图信号

- **私有 Web 聊天频道**：#13313（MVP）已提交实现并配套 #13315（Markdown）、#13316（历史保留窗口），完整度高，**最有可能成为下一版本的用户可见功能**。诉求是脱离第三方消息平台、在自有机器上自托管对话入口。（https://github.com/zeroclaw-labs/zeroclaw/pull/13313）
- **记忆召回可控化**：#13268 提议 `/ws/chat` 增加 `consolidate_memory=false` 查询参数并复用频道路径的 20 字符下限（https://github.com/zeroclaw-labs/zeroclaw/issues/13268）；与 #13318 的 per-agent `auto_recall` 开关方向一致，后者已具 PR，纳入概率较高。
- **隐私脱敏**：#13287 提议可选屏蔽发往模型提供方的个人证件号码（https://github.com/zeroclaw-labs/zeroclaw/issues/13287）。当前无实现 PR，属新方向。
- **Vision 精细控制**：#12816 要求仅在设置 `vision` 时才包裹 `VisionOverrideProvider`，回归自 #9720（https://github.com/zeroclaw-labs/zeroclaw/issues/12816），实现成本低，易被接纳。
- **Gitea/Forgejo 对等**：#12041 与 #13305 及 PR #13311 形成合力，短期以补齐 payload 字段为主（https://github.com/zeroclaw-labs/zeroclaw/issues/12041）。
- **安全工具集成**：#12447 Wazuh 集成（https://github.com/zeroclaw-labs/zeroclaw/issues/12447），涉及权限模型与证据脱敏设计，周期较长。
- **Web 搜索参数透传**：#13301 允许模型向 Keenable 提供方传可选 `objective`（https://github.com/zeroclaw-labs/zeroclaw/issues/13301），改动局部。

## 7. 用户反馈摘要

- **记忆子系统的信任问题最集中**：#13267、#13308、#13309、#13268 四条同日活跃，共同指向“记忆写入了却读不出来”“删错了”“存进去被切坏”“不该写的时候写了”四类体验缺陷，说明默认无 embedder 的部署形态（即零外部依赖的本地部署）是实际主流使用场景，但该路径测试覆盖不足。
- **自托管 forge 用户被明显冷落**：Gitea/Forgejo 用户在 #12041 中指出文档只覆盖 issue 评论、issue/PR 事件等有限事件类型；#13305 进一步显示 mention 在 PR 评论中被静默丢弃——失败无提示这一特性放大了挫败感。
- **成本/隐私顾虑驱动配置诉求**：auto_save 与自动记忆召回带来的 token 开销与噪音（#13268、#12816），以及工具输出原文直达模型提供方（#13287），反映出用户对“默认全开”策略的普遍不安，倾向 opt-in 式精细开关。
- **Windows 环境适配**：#12140 指出默认 `forbidden_paths` 直接套用 Unix 密文路径并硬编码英文 `C:\Windows`、`Program Files`，对非英文 Windows 与实际配置迁移场景失效（https://github.com/zeroclaw-labs/zeroclaw/pull/12140）。
- 今日数据未包含 Issue 评论正文，以上痛点归纳自各 Issue 正文与 PR 描述，未涵盖用户对功能的主观满意度表述。

## 8. 待处理积压

- **#9284**（2026-07-23 创建，142 天）p1 + risk:high 的并发写入缺陷，讨论 7 轮仍未见对应 fix PR，建议优先指派。（https://github.com/zeroclaw-labs/zeroclaw/issues/9284）
- **#10499**（2026-08-31 创建，104 天）配置持久化写入校验，标签含 `needs-author-action`，长期停滞且与 #9284 同域，是打通 #9284 的关键。（https://github.com/zeroclaw-labs/zeroclaw/pull/10499）
- **#12041**（2026-10-26 创建，48 天）Gitea/Forgejo 功能对等，属结构性需求，尚无对应实现 PR。（https://github.com/zeroclaw-labs/zeroclaw/issues/12041）
- **#12140**（2026-10-31 创建，43 天）Windows 密文路径覆盖，risk:high，仍待合并。（https://github.com/zeroclaw-labs/zeroclaw/pull/12140）
- **#12744 / #13141 组合**（2026-11-26 / 12-08）无 shell 传参执行技能，依赖 #13141 的 ADR-016 记录先落地，二者均带 `risk:high` 与 `needs-author-action`，存在互相阻塞风险。（https://github.com/zeroclaw-labs/zeroclaw/pull/12744、https://github.com/zeroclaw-labs/zeroclaw/pull/13141）
- **#13103** Dependabot 的 web 依赖 7 项 minor/patch 升级，自 12-06 起挂起 7 天，属低风险可快速清理项。（https://github.com/zeroclaw-labs/zeroclaw/pull/13103）

**维护者提示**：今日 PR 待合并 48 条而合并仅 2 条，且前 15 条中多条带 `needs-author-action` 或依赖链关系。建议本周优先 (1) 合并 #13311、#13317、#13310 三件小而明确的修复以关闭对应 Bug，(2) 对 #9284 给出明确处理路径，(3) 拆分推进 #13313 系列以免长链 PR 阻塞评审带宽。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*