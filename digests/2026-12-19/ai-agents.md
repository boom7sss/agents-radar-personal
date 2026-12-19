# OpenClaw 生态日报 2026-12-19

> Issues: 484 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-19 15:29 UTC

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

# OpenClaw 项目动态日报（2026-12-19）

## 1. 今日速览

过去 24 小时内，OpenClaw 仓库维持高强度运转：Issues 更新 484 条（新开/活跃 261、已关闭 223），PR 更新 500 条（待合并 217、已合并/关闭 283），并发布 2 个版本（`v2026.12.18-beta.2` 与 `v2026.12.16`）。合并/关闭比例约 57%，说明维护吞吐仍能跟上提交节奏，但待合并队列 217 条且多条标记「waiting on author / needs maintainer review」，评审带宽是主要瓶颈。当日讨论焦点集中在会话上下文性能、Gateway 主线程阻塞、消息丢失/投递一致性，以及多模型供应商（Gemini Helium、NemoChonk、Mistral Vibe、Claude Fable 5.2）适配。整体健康度：**高活跃、高吞吐，但性能类 P1 积压与跨语言（CJK、希腊字母、补充汉字）正确性问题正在聚集**。

## 2. 版本发布

### v2026.12.18-beta.2（预发布）
- 新增通过 Google API Key 或 Google AI Ultra 方案选择 **Gemini Helium**（模型 ID `google/gemini-helium`），支持从 `minimal` 到 `xhigh` 的 thinking 等级（#227424，感谢 @obviyus）。
- 开始识别 **NemoChonk Nano / Flash** 预览版及其 Mistral 5 命名（发布说明在此处被截断）。
- 相关链接：https://github.com/openclaw/openclaw/releases

### v2026.12.16（稳定版）
- 支持选择 Gemini Helium，并在受支持的供应商上使用 **NemoChonk Nano / Flash**（#227424、#226894，关联 #226870，感谢 @obviyus 与 @jacobtomlinson）。
- **调度型 Agent 行为变更**：当失败或被中断的运行报告可能已经产生副作用时，跳过自动重试（发布说明截断，未列明破坏性变更细节）。
- 相关链接：https://github.com/openclaw/openclaw/releases

> 注意：两份发布说明在给定材料中均被截断，未见明确的破坏性变更与迁移章节；如需升级建议，请以完整 release note 为准。

## 3. 项目进展

今日已合并/关闭 283 条 PR，但榜单未提供逐条合并明细；从已关闭的关键 Issue 可判断推进方向：

- **Windows 升级/Doctor 修复路径**：#207674 已关闭（Windows 更新后无法刷新 Gateway 任务，标记 `not-repro-on-main`）——https://github.com/openclaw/openclaw/issues/207674
- **Control UI 会话面板不可用**：#216827 已关闭（`sessions.catalog.list` 广告了 `sessions.catalog.resolve` 会拒绝的 catalog），并已有 linked PR——https://github.com/openclaw/openclaw/issues/216827
- **升级后 Doctor 崩溃**：#203442 已关闭（P0，2026.11.4 → 2026.11.10-beta.1 升级后 `Plugin deepseek Doctor source must be prepared before loading`）——https://github.com/openclaw/openclaw/issues/203442
- **Android 模型选择器显示原始 model id**：#195456 已关闭——https://github.com/openclaw/openclaw/issues/195456

推进量评估：关闭集中在**升级/诊断（doctor、更新流程）与 UI 一致性**两类，属于「打磨稳定性」而非新能力交付；新能力主要由 v2026.12.16/12.18-beta.2 的模型供应商接入承担。

## 4. 社区热点

按评论数排序的最高热度条目（所有条目反应数极低，👍 最多为 2，说明讨论以报告式 debug 为主、社区投票参与度弱）：

| 排名 | 条目 | 状态 | 评论 | 核心诉求 |
|---|---|---|---|---|
| 1 | [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取先扫全文再套用模型上下文限制 | OPEN, P1 | 33 | 231,865 事件的 Telegram 会话每次约 19–25 秒的 `session context snapshot read` |
| 2 | [#203442](https://github.com/openclaw/openclaw/issues/203442) 升级 activation Doctor 失败 | CLOSED, P0 | 27 | 升级链路阻塞（已关闭） |
| 3 | [#209231](https://github.com/openclaw/openclaw/issues/209231) 文档页应标注对应 OpenClaw 版本 | OPEN, P2 | 24 | `docs.openclaw.ai` 从 `main` 构建且不显示版本，读者无法对应自身 release（`latest` = 2026.12.15，`extended-stable` = 2026.11.33） |
| 4 | [#225703](https://github.com/openclaw/openclaw/issues/225703) 为编译型 CI worker 恢复源码依赖证据 | OPEN, P3 | 24 | 测试可观测性 |
| 5 | [#155119](https://github.com/openclaw/openclaw/issues/155119) 子代理完成时最终答案丢失 + 重复 settle 事件 + `deliveryStatus` 卡 pending | OPEN, P2 | 20 | 消息丢失 |
| 6 | [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件在 agent 运行中加载，每次重拷全部依赖于 Gateway 主线程 | OPEN, P1 | 14 | 2.5–11.7 秒卡顿 |
| 7 | [#195397](https://github.com/openclaw/openclaw/issues/195397) Gateway 启动的运行无法声明「可不回复」 | OPEN, P2 | 14 | 显式 `NO_REPLY` 被 settled-turn fallback 覆盖 |
| 8 | [#169797](https://github.com/openclaw/openclaw/issues/169797) 单 CPU 主机内存占用回归约 2.5 倍、启动与首回复慢 3–5 倍 | OPEN, P1 | 14 | 回归性性能问题 |

背后的共性诉求：**「大上下文 + 高并发下的延迟与内存」是当前最集中的用户痛点**；其次是**消息交付状态的可信度**（丢消息、重复事件、挂起 pending）；第三是**文档与版本一致性**（#209231 从 11-30 提出，持续更新到今天，24 条评论说明影响面广）。

## 5. Bug 与稳定性

按严重程度排列（材料中未见明确"已有 fix PR"标注的条目，除注明者外无公开 fix PR）：

**P0**
- [#203442](https://github.com/openclaw/openclaw/issues/203442) 升级 activation Doctor 失败（2026.11.4 → 2026.11.10-beta.1）— **已关闭**，无 fix PR 且需补充信息（`clawsweeper:no-new-fix-pr`）。

**P1**
- [#185111](https://github.com/openclaw/openclaw/issues/185111) 大会话上下文读取先扫全量 transcript，19–25 秒操作耗时 — OPEN，无新 fix PR，未复现标注为 `source-repro`。
- [#211588](https://github.com/openclaw/openclaw/issues/211588) 插件重载在主线程同步复制依赖，2.5–11.7 秒停顿 — OPEN，无 fix PR。
- [#169797](https://github.com/openclaw/openclaw/issues/169797) 内存回归 2.5×、首回复慢 3–5×（10–17 worker isolates）— OPEN，`needs-info`。
- [#162811](https://github.com/openclaw/openclaw/issues/162811) Native Codex 模型占位符选中 Platform 鉴权并拒绝有效 OAuth — OPEN，无 fix PR。
- [#201592](https://github.com/openclaw/openclaw/issues/201592) 运行中到达的普通入站消息导致 `SqliteTranscriptMutationConflictError` 杀死当前 turn — OPEN，无 fix PR。
- [#164979](https://github.com/openclaw/openclaw/issues/164979) GPT-Live 外呼中对方 "hello" 早于开场白到达模型 — OPEN（`#85846` 仅修复了 OpenAI Realtime）。
- 相关修复在途：[#197335](https://github.com/openclaw/openclaw/pull/197335)（P1，持久化 Gateway 挂起期间排队的 subagent 终态事件，等待作者）、[#228124](https://github.com/openclaw/openclaw/pull/228124)（P1，turn 结束后延迟插件回复仍可用，含 `impact:security`，ready for maintainer look）。

**P2 及以下（抽样）**
- [#155119](https://github.com/openclaw/openclaw/issues/155119) 子代理最终答案被 retention 截断成 stub、`deliveryStatus` 卡 pending。
- [#209249](https://github.com/openclaw/openclaw/issues/209249) 轮次内上下文维护重建历史并重新序列化工具调用块，破坏供应商 prompt-cache 前缀。
- [#198634](https://github.com/openclaw/openclaw/issues/198634) provider 请求数组非 append-only，25–38% 存储用户消息在首次请求即发生偏移。
- [#211162](https://github.com/openclaw/openclaw/issues/211162) session observer 硬编码 300 token 预算把 reasoning token 算进去，thinking 模型下自我禁用。
- [#196248](https://github.com/openclaw/openclaw/issues/196248) `claude-fable-5-2` 无 catalog 行、Claude Code 身份低于 Anthropic 下限。
- [#204970](https://github.com/openclaw/openclaw/issues/204970) `sessions search` 永远触及不到冷存储归档的 transcript（三处强制排除）。
- [#164241](https://github.com/openclaw/openclaw/issues/164241) 被 yield 的子代理完成交接在 requester announce 中止后永久 pending、零次唤醒。
- [#196210](https://github.com/openclaw/openclaw/issues/196210) `openclaw doctor --fix --non-interactive` 报告失败后永不退出。
- [#192088](https://github.com/openclaw/openclaw/issues/192088) 通过 `config.patch` 改 `env.vars.*` 触发 Gateway 重启，且不告知调用方。

**在途修复 PR（稳定性相关）**
- [#228138](https://github.com/openclaw/openclaw/pull/228138) 区分「请求过大」与「图片不支持」（HTTP 413 误判后错误地丢弃图片重试）。
- [#228102](https://github.com/openclaw/openclaw/pull/228102) 拒绝畸形 `agentId`（如 `"work 中文"`）而非静默选中其它 agent。
- [#228128](https://github.com/openclaw/openclaw/pull/228128) worktree 清理不再静默跳过请求的重试。
- [#228137](https://github.com/openclaw/openclaw/pull/228137) plugin-state 命名空间内共享等待进行中的写入（主线程曾因 `earlierMutations` 热点耗时约 8.9 秒）。
- [#219323](https://github.com/openclaw/openclaw/pull/219323) 限制 PostgreSQL 加载长会话时的临时磁盘占用。
- [#219318](https://github.com/openclaw/openclaw/pull/219318) 便携 agent 备份重建搜索索引时减少磁盘写入。

## 6. 功能请求与路线图信号

按可能落地顺序判断：

- **文档版本标注**（[#209231](https://github.com/openclaw/openclaw/issues/209231)，24 评论，`needs-product-decision`）——影响所有用户，成本低、讨论充分，是下一版本最可能被采纳的改进。
- **Gateway 通知转发目标 agent 配置**（[#212013](https://github.com/openclaw/openclaw/issues/212013)，`linked-pr-open`）——已有在途 PR，落地概率较高；诉求是把 `agents.defaults.systemAgent` 的「维护者」与「默认接收者」两种职责拆分。
- **订阅配额耗尽后先遍历同供应商 profile 再模型 fallback**（[#195187](https://github.com/openclaw/openclaw/issues/195187)）——针对多账号/订阅用户的实际成本问题。
- **voice-call 通话语言设置**（[#164965](https://github.com/openclaw/openclaw/issues/164965)）——非实时通话硬编码 `en-US`，多语言用户明确需求。
- **沙箱 agent 可选启用 `skill_workshop`**（[#91676](https://github.com/openclaw/openclaw/issues/91676)，6 月提出至今，带 `needs-security-review`）——涉及安全评审，短期难落地。
- **macOS 无登录自启动**（[#51860](https://github.com/openclaw/openclaw/issues/51860)，3 月提出，`needs-security-review`）——硬编码 `~/Library/LaunchAgents` 导致断电/重启后 gateway 不自动起，家用服务器场景强需求但长期滞留。
- **Mistral Vibe 作为 chat runtime**（[#227655](https://github.com/openclaw/openclaw/pull/227655)，XL 级 PR）——可能把 Vibe 从 ACP-only 提升为一等运行时；同时在推进的还有 ACP 叙述文本与最终回答的分离：[#227901](https://github.com/openclaw/openclaw/pull/227901)、[#228139](https://github.com/openclaw/openclaw/pull/228139)。
- **多语言正确性批次**：希腊字母 final sigma 折叠（[#228133](https://github.com/openclaw/openclaw/pull/228133)）、WhatsApp 中日文粗体/斜体（[#228026](https://github.com/openclaw/openclaw/pull/228026)）、含补充汉字的日文姓名检索（[#228132](https://github.com/openclaw/openclaw/pull/228132)）——体量小、当日提交，落地概率高。

其他值得注意的信号：[#218203](https://github.com/openclaw/openclaw/pull/218203) 重连时跳过重发未变化的模型列表（L 级、含安全敏感改动、ready for maintainer look）；[#228129](https://github.com/openclaw/openclaw/pull/228129) 修复启动期间模型选择器短暂报 "Models unavailable"。

## 7. 用户反馈摘要

**真实的性能痛点**
- 超大 Telegram 会话（23 万级事件）在模型上下文限制生效前先扫全文，单次读取 19–25 秒（#185111）——用户是在生产/长期使用场景下遇到的。
- 单 CPU 自托管主机上 2026.9.9/2026.10.1 相比 2026.9.4 内存约 2.5 倍、启动与首回复慢 3–5 倍（#169797）；另有用户在 macOS、Node 26 上报告插件加载造成 2.5–11.7 秒主线程停顿（#211588）。

**交付可靠性担忧**
- 子代理最终答案被替换为 `truncated-by-retention` stub、重复 settle 事件、`deliveryStatus` 永远 pending（#155119）；被 yield 的交接在 announce 中止后零唤醒（#164241）；普通入站消息可让正在运行的 turn 因 SQLite 冲突失败（#201592）。这些都是「结果看似成功但内容丢失」的静默失败，对自动化工作流杀伤最大。

**文档与升级体验**
- 用户明确指出文档站从 `main` 构建、不标版本，而实际运行的是 release 分支（#209231）——升级后行为差异难以定位。
- 多个升级相关报告：#203442（Doctor 报插件源未准备）、#196210（`doctor --fix` 报告失败后挂住不退出）、#207674（Windows 更新无法刷新 Gateway 任务）、#198514（在 `openclaw update` 之外升级的安装永不清理 pre-startup-migration 备份）。用户明确表示"每次升级都在生产状态克隆上预演"，说明升级流程已被认真对待但仍有残余缺陷。

**模型/供应商适配期望**
- Gemini Helium、NemoChonk、Mistral 5 已被版本支持；用户侧仍在追的新模型包括 Claude Fable 5.2（无 catalog 行、需手动 workaround，#196248）与 Mistral Vibe 运行时性能（ACP 路径单词回复 5.4–6.2 秒，对比 Vibe 直接运行时 1.0–1.6 秒，见 PR #227655）。

**正向反馈**
- 关注量不高（最高 👍 为 #91676 与 #51860 各 2 票），社区以详细复现报告为主，未见大规模不满表达。

## 8. 待处理积压

长期未响应或停滞、且影响重大的条目（建议维护者优先分流）：

- [#51860](https://github.com/openclaw/openclaw/issues/51860)（2026-03-21，P2，`stale`，8 评论）macOS 硬编码 `~/Library/LaunchAgents`，断电/重启后 gateway 不自动启动；自 3 月起未解决，仍标 `needs-security-review`。
- [#91676](https://github.com/openclaw/openclaw/issues/91676)（2026-06-09，P2，13 评论，今日仍有更新）沙箱 agent 启用 `skill_workshop` 的可选开关；近半年未定论。
- [#148963](https://github.com/openclaw/openclaw/issues/148963)（2026-09-15，maintainer 自提，P2，13 评论）会话列表扫描并保留请求页之外的归档元数据，已明确关联 #119720、#148950、#148051 等一串相邻工作。
- [#155119](https://github.com/openclaw/openclaw/issues/155119)（2026-09-21，P2，20 评论，消息丢失）子代理最终答案丢失/重复 settle/pending，三个月未修。
- [#169797](https://github.com/openclaw/openclaw/issues/169797)（2026-10-12，P1，回归）内存与首响应性能回归，`needs-info`，两个月未推进。
- [#185111](https://github.com/openclaw/openclaw/issues/185111)（2026-10-26，P1，33 评论，当日最热）大会话上下文读取性能，无 fix PR。
- [#164965](https://github.com/openclaw/openclaw/issues/164965)（2026-10-04）voice-call 语言设置；[#164979](https://github.com/openclaw/openclaw/issues/164979)（2026-10-04，P1）GPT-Live 外呼开场白问题；[#164241](https://github.com/openclaw/openclaw/issues/164241)（2026-10-03）yielded subagent 交接挂起——三条 10 月初条目均在 `stale` 且无 fix PR。
- [#195256](https://github.com/openclaw/openclaw/issues/195256)、[#195397](https://github.com/openclaw/openclaw/issues/195397)、[#195187](https://github.com/openclaw/openclaw/issues/195187)、[#192088](https://github.com/openclaw/openclaw/issues/192088)、[#196210](https://github.com/openclaw/openclaw/issues/196210)、[#196248](https://github.com/openclaw/openclaw/issues/196248)——11 月初提出的多条 P2 已进入 `stale` 状态，多数标 `needs-maintainer-review` 或 `needs-product-decision`，依赖维护者决策而非作者补充。
- PR 侧需注意：[#197335](https://github.com/openclaw/openclaw/pull/197335)（P1，2026-11-11 起，P1 子代理终态事件持久化）`⏳ waiting on author`；[#219323](https://github.com/openclaw/openclaw/pull/219323)、[#219318](https://github.com/openclaw/openclaw/pull/219318)（2026-12-12，`proof: sufficient`）同样等待作者回复；[#218203](https://github.com/openclaw/openclaw/pull/218203)（2026-12-11，L 级、含 `security-sensitive-changed`）已 ready for maintainer look 但仍未合并。

**结构性观察**：多处 `clawsweeper:needs-product-decision` 标签表明积压的根因已从"缺复现"转为"缺产品决策"；同时 `stale` 标记大量出现在 P1/P2 高价值条目上，建议在下一维护周期安排一次 stale 批量复核，避免性能与消息丢失问题被时间标记淹没。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-19）

## 1. 生态全景

生态已明显分化为「高吞吐平台型」与「低频收敛型」两层：OpenClaw（Issues 484 / PR 500 / 2 个 release）、ZeroClaw（47 / 50）、Hermes Agent（50 / 50）、CoPaw（15 / 22）、NanoBot（4 / 28）仍在日均数十至数百条更新，而 PicoClaw、LobsterAI、NullClaw、Moltis 已进入个位数更新的维护态，IronClaw、TinyClaw、ZeptoClaw 当日无活动。瓶颈已从「缺复现」转向**评审带宽与产品决策**：Hermes 43/50、ZeroClaw 47/50 的 PR 待合并，OpenClaw 217 条待合并，大量 `clawsweeper:needs-product-decision` / `stale` 标签压在 P1/P2 条目上。社区互动普遍低迷（多项目最高 👍 仅 1–4，PR 评论数大量缺失），说明当前生态是**维护者驱动的工程刷新**，而非社区共识驱动的路线演进。同时两条质量主旋律同日高频出现：**长上下文/压缩链路的不可信**（OpenClaw #185111、CoPaw #9295、Hermes #143486、NanoBot #7448）与**权限与凭据边界**（ZeroClaw #12422/#12373、NanoClaw #4707、Moltis #1341、CoPaw #9363/#9364）。

## 2. 各项目活跃度对比

| 项目 | Issues（新开/关闭） | PR（待合并/已合并） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 484 更新（261/223） | 500 更新（217/283） | 2（v2026.12.18-beta.2、v2026.12.16） | 高活跃高吞吐，性能类 P1 与 CJK 正确性问题聚集，评审带宽为首要瓶颈 |
| **ZeroClaw** | 47（17/30） | 50（47/3） | 无 | 活跃度高、收敛性强（含 S0 数据丢失关闭），新功能受 Goal V1 堆叠 PR 阻塞 |
| **Hermes Agent** | 50（45/5） | 50（43/7） | 1 canary（1.0.7，changelog 为占位） | 活跃但积压严重（待合并 86%），Desktop 更新/滚动回归簇无 fix PR |
| **CoPaw** | 15（13/2） | 22（10/12） | 无 | 活跃度极高，v2.3.1 存在 P0 上下文无界增长与 P1 Relay 503，信任风险信号出现 |
| **NanoBot** | 4（1 开放/3 关闭） | 28（5/23） | 无 | 响应快（Issue 1–2 天闭环），净积压减少；唯一开放 Bug #7356 无人认领 |
| **Moltis** | 0 | 5（1/4） | 无 | 单日高密度推进（iOS 分发+安全加固），社区参与度接近零 |
| **PicoClaw** | 0 | 1 更新（#1546 关闭） | 无 | 低频维护，以清理 9 个月积压 PR 为主 |
| **LobsterAI** | 0 | 1（#1181 OPEN） | 无 | 低活跃，单一 PR 挂起约 8.5 个月 |
| **NullClaw** | 2（均新开，0 评论） | 0 | 无 | 稳定但静默，两条新报告（事实一致性、公式引用）待认领 |
| **NanoClaw** | 2（均新开） | 6（4/2） | 无（仅镜像标签刷新） | 净推进≈0；两条高危 PR（#2667/#2666）静置 6.5 个月后关闭，结局不明 |
| **IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | 无 | 无活动 |

## 3. OpenClaw 在生态中的定位

**规模优势**：OpenClaw 单日 Issues 更新（484）超过其余所有项目之和，PR 更新（500）与已合并量（283）同级别领先；日发 2 个版本（含 beta 通道），是唯一维持「每日可发布」节奏的项目。相比之下，ZeroClaw/Hermes 为 50 条量级，NanoBot/CoPaw 为 20–30 条量级，其余项目个位数或零。社区规模上，OpenClaw 单条 Issue 可达 33 条评论（#185111）与 20+ 评论的讨论串多条，而多数同类项目当日最高评论仅 2–5 条，且 PR 评论字段普遍缺失。

**技术路线差异**：
- **供应商适配速度最快**：日内在 beta.2 加入 Gemini Helium 与 NemoChonk/Mistral 5 识别，稳定版 v2026.12.16 落地；同类中只有 NanoBot（GLM-5.3 / Mock provider 复现）与 ZeroClaw（新增 MartLLM OpenAI 兼容 provider #13517）在跟进模型适配，但密度远低于 OpenClaw。
- **平台化最完整**：Gateway + Control UI + Android 客户端 + Telegram/WhatsApp/voice-call 通道 + 插件系统 + PostgreSQL/SQLite 双存储，覆盖面为生态最广；NanoClaw/Moltis 的容器与知识库路径、NanoBot 的插件交互页（#7444）、ZeroClaw 的 Remote Files（#12690）均属单点能力。
- **代价是性能债集中**：大会话上下文读取 19–25 秒（#185111）、插件重载 2.5–11.7 秒主线程停顿（#211588）、单 CPU 内存 2.5× 回归（#169797），这是平台化与插件体系带来的结构性成本，小型项目（NullClaw、PicoClaw）不存在这类问题。

**定位结论**：OpenClaw 是生态中唯一同时具备「版本节奏 + 多供应商 + 全通道 + 插件生态」的项目，可作为其他项目的参照基线；其风险也最具代表性——性能 P1 长期 `stale`、文档站从 `main` 构建不标版本（#209231，24 评论）造成升级行为不可追溯。

## 4. 共同关注的技术方向

| 方向 | 涉及项目与具体条目 | 共性诉求 |
|---|---|---|
| **长上下文与压缩链路失效** | OpenClaw #185111（19–25s 快照读取）、#209249（破坏 prompt-cache 前缀）；CoPaw #9295（3.49M token / 68 次请求失败）、#9376（决策压缩 `changed=False` 从未生效）、#211162（300 token 预算自我禁用）；Hermes #143486（1M 上下文被 watchdog 误杀）；NanoBot #7448（9 条恢复序列全失败） | 上下文预算与压缩动作对用户不可见，且判据在多语言/思考模型下低估，导致不可恢复的可用性故障 |
| **消息与状态的可信交付** | OpenClaw #155119（最终答案被截断成 stub、`deliveryStatus` 卡 pending）、#164241（yield subagent 零唤醒）、#201592（SQLite 冲突杀 turn）；NanoBot #4496（跨通道静默丢失）、#7356（WeCom 回复归属错乱）；ZeroClaw #13305（mention 静默丢弃）、#13377（先删后写丢数据）、#11420（时间戳覆盖）；Hermes #135698（关 toast 丢未发送输入）；NanoClaw #2666（provider 故障恢复缺失） | 静默失败比报错更伤信任；需要可检测且能自动恢复的交付语义 |
| **权限最小化与凭据边界** | ZeroClaw #12422（scoped 出站凭据）、#12373（write-only 凭据 + scoped secret 引用）、#12690（Remote Files + credential grants）、#11913（Telegram 命令菜单越权暴露）；NanoClaw #4707（sender 仅按平台 ID 与本 channel 前缀解析）；Moltis #1341（process/mcp/hooks 绕过 exec-approval 与沙箱）；CoPaw #9363/#9364（无确认删除、越界读聊天记录） | 运维授权、agent 只引用别名；默认严格 + 显式放宽 |
| **升级与自更新可靠性** | OpenClaw #203442（Doctor 插件源未准备）、#196210（`doctor --fix` 报告失败后不退出）、#207674（Windows 更新无法刷新 Gateway 任务）；Hermes #125437（半应用安装、无产品内恢复）、#144385（更新进程自杀式重启）；ZeroClaw #13152（迁移静默丢失全部通道配置）、#13172（记忆导入错误作用域）；CoPaw #8846（`PUT /envs` 整集替换型文档缺失） | 升级必须有可回退性与明确报错，不能静默降级 |
| **多语言与供应商适配正确性** | OpenClaw：希腊字母 final sigma（#228133）、WhatsApp 中日文粗斜体（#228026）、含补充汉字日文姓名检索（#228132）、`claude-fable-5-2` 无 catalog（#196248）；CoPaw #9295（CJK 密集上下文低估 5–7 倍） | CJK/非拉丁文本在检索、渲染与 token 记账全链路被低估 |
| **移动端与配对体验** | NanoBot #7463（LAN 二维码配对 + per-device 认证）、多条手机端 UI PR；Moltis #1402/#1403（零桌面端 onboarding + TestFlight 流水线）、#1404（近场邻近卡片）；CoPaw #9366/#9362（Relay 503）；Hermes #171553（iOS 正式版 vs TestFlight 回归） | 用户规模已向移动端迁移，Assumption 仍停留桌面宽屏 |
| **插件 API 正规化** | Hermes PR #172688（typed Python SDK，拒 218 个遗留内部 import）、#173199（TranscriptRead 公共 API）、#173199 对应 #152977；NanoBot #7463/#7444（插件交互页与后台任务审批，目标“不让插件作者 patch 核心”）；ZeroClaw PR #11879–#11889 堆叠链 | 降低插件维护成本，把私有内部访问收敛为公共契约 |
| **可观测性与评估** | ZeroClaw #7065（`zeroclaw eval` 评估框架，指出项目无内置评估）、#5607（cron 前置条件门）；OpenClaw PR #218203/#219318/#219323（模型列表去重、磁盘写放大收敛）；CoPaw PR #8628（模型回退元数据，让静默切模型可见） | 用户能验证“内部资源账目”，而非仅看界面表象 |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 架构/技术特征 |
|---|---|---|---|
| **OpenClaw** | 全通道助手平台 + 多模型供应商 + 插件生态 | 重度自托管个人/小团队用户 | Gateway 中心化、多通道、PostgreSQL+SQLite、Control UI、Android 客户端 |
| **ZeroClaw** | 企业级凭据治理 + 迁移兼容 + 评估闭环 | 需审计授权的生产环境运维者 | Issue 驱动的 RFC 文化、cron 计划从 runtime 抽离为独立 crate、Goal V1 堆叠提案 |
| **Hermes Agent** | Desktop-first 客户端 + 插件 SDK + Kanban 并行任务 | 桌面重度用户、插件作者 | Desktop 重设计设为默认、审批决策模型两段式、纯 Rust 重写实验分支（#172721） |
| **CoPaw** | Console 前端体验 + 记忆/检索（ReMeLight、reranker）+ 远程 Relay | Docker/pip 部署的普通用户 | Reranker 模型中心、后台任务生命周期对象化、三栏布局讨论 |
| **NanoBot** | WebUI 与移动端收口 + 插件化门户 | 移动端用户、插件作者 | Gateway + Python 生态、LAN 配对与设备认证、QQ/Telegram/WeCom 通道适配 |
| **NanoClaw** | 容器运行时兼容性与权限模型 | 自托管/多通道冗余接入者 | rootless Podman/LXC 支持、sender resolver 严格前缀解析、跨平台身份归并设计讨论 |
| **Moltis** | iOS 原生客户端 + 桌面本地知识库 + 云部署 | 移动端优先个人用户 | iOS 26 助手 UI、DigitalOcean 一键部署、Moonbase 本地 Markdown 库与 gateway Memory 刻意隔离 |
| **NullClaw** | 内容/计算准确性 | 办公自动化与合规场景用户 | 高正确性要求，问题均为“输出与事实不一致”类 |
| **LobsterAI / PicoClaw / IronClaw / TinyClaw / ZeptoClaw** | 维护或停滞 | — | 无当日工程推进，PicoClaw 处于积压 PR 批量清理 |

**架构取向分歧点**：① 移动端路线——Moltis/NanoBot 选择自建原生客户端与局域网配对，CoPaw 依赖 Relay 隧道（当日双双 503 暴露脆弱性），OpenClaw 走 Android 客户端；② 记忆存储——Moltis 明确将本地知识库与 gateway Memory 隔离，ZeroClaw 走 Qdrant 后端并刚修掉先删后写的数据丢失，CoPaw 依赖 ReMe 压缩链；③ 插件化——Hermes/NanoBot 走 typed SDK 与公共契约，OpenClaw 仍面临插件重载主线程停顿。

## 6. 社区热度与成熟度分层

- **第一层 · 高速迭代 + 质量债并存**：OpenClaw（500 PR 更新 / 2 release）、CoPaw（22 PR / 13 新 Issue）。特征是能力落地最快、但也承受 P0/P1 性能与信任类报告（CoPaw #9295、#9363–#9365）。
- **第二层 · 集中收敛阶段**：ZeroClaw（30 Issue 关闭含 S0/S1）、NanoBot（23/28 PR 关闭）、Hermes（虽 43 PR 待合并但关闭 4 条关键稳定性 Issue，含更新可靠性 #125437）。共同特征：功能增量小、稳定性收益明确，但 PR 合并带宽成瓶颈。
- **第三层 · 单人高密度推进、社区验证缺失**：Moltis（5 PR 全由同一作者，0 Issue，0 评论）。密度高但外部反馈来源近乎为零。
- **第四层 · 低频维护 / 静默**：PicoClaw、LobsterAI、NullClaw、NanoClaw（0 合并 + 两条高危 PR 关闭结局不明）、IronClaw/TinyClaw/ZeptoClaw（无活动）。
- **共性信号**：所有项目 ⭐/👍 与 PR 评论数普遍极低或缺失，社区从“投票表态”转向“带复现步骤的 debug 报告”（如 NanoBot 贡献者提供 mock provider 复现脚本、CoPaw 用户给出实测 token 数与 `/v1/systemone` 三轮调用证据）。这说明生态处于**工程成熟期而非社区扩张期**。

## 7. 值得关注的趋势信号

1. **「静默失败」已成最高杀伤力类别，优先级排序需重构**。OpenClaw 的 stub 化最终答案与卡住的 `deliveryStatus`、NanoBot 的跨通道静默丢弃与 WeCom 归属错乱、ZeroClaw 的配置迁移静默丢通道、CoPaw 的无确认删除——这些条目普遍带 `stale` 或 `needs-product-decision`。对开发者的直接结论：**交付语义的可观测性（投递状态、重试计数、截断原因暴露给用户）应作为 P0 设计约束**，而非错误处理细节。
2. **长上下文治理从「支持多少 token」转向「预算是否可审计」**。CoPaw 用 3.49M token / 68 次失败与 `changed=False` 证明压缩链可整体失效，OpenClaw 用 300 token 硬编码预算与 prompt-cache 前缀破坏证明记账实现散落各处。趋势判断：**上下文账目（每段来源、压缩动作、token 归属）需要成为显式产品对象**，CoPaw PR #8628 的“模型回退元数据可见化”是最小可行形态。
3. **权限模型正从「能力开关」走向「凭据代理 + scoped grant」**。ZeroClaw 三篇 RFC 给出的依赖图（secret 后端 → scoped 授权 → 工具权限 UI 与服务端强制契约）与 NanoClaw 的“默认严格前缀解析 + 显式身份归并”是同一理念的两种表达。对开发者：**不要把凭据值交给 agent，交别名与作用域**；并在收紧默认行为前提供显式放宽机制，否则会产生“角色丢失”式迁移抱怨。
4. **升级路径正被视为独立子系统，而非安装脚本的边角**。Hermes 的“每次修复都是手打配方”、OpenClaw 的 Doctor/update 系列、ZeroClaw 的迁移破坏、CoPaw 的破坏性文档缺失，共同指向：**迁移需要 dry-run 与回滚，失败必须显式报错**。这一项在企业采用前的权重高于新功能。
5. **多语言正确性是隐形技术债，且集中在 CJK/补充平面**。OpenClaw 当日三条小体量多语言 PR（希腊字母、WhatsApp 中日文格式化、补充汉字检索）与 CoPaw 的 CJK token 低估 5–7 倍彼此印证：`indexOf`/字符计数/`\w` 类 **tokenizer 假设在非拉丁文本上系统性失效**，影响检索、渲染与预算三类子系统。
6. **插件生态的成熟标志是“停止 import 内部模块”**。Hermes 的 typed SDK 直接拒绝 218 个遗留内部 import、NanoBot 的插件交互页目标是“不让插件作者 patch 核心”、ZeroClaw 的堆叠 RFC 用分阶段依赖图推进——建议新项目在插件量增长前先固化公共契约，避免 OpenClaw 式的插件重载主线程停顿。
7. **评估能力缺口被贡献者自行指出**。ZeroClaw #7065 明确记录“目前没有内置 agent 评估方式”，并给出确定性 replay / live、可插拔 grader、LLM-as-judge 的设计；这提示 **agent 项目下一阶段的分水岭不是功能数量，而是能否量化回归**。
8. **PR 评审带宽是最稀缺资源，堆叠式提案是主要风险**。ZeroClaw Goal V1 十二篇 Draft 相互依赖挂起两周至两个月、CoPaw #9343 与 #9372 互斥需钦定、NanoClaw #4709/#4710 双分支关系不清——**对贡献者的建议是拆分为可独立合并的增量，对维护者的建议是明确 stale 批量复核机制**，避免 P1 性能与丢消息条目被时间标签淹没（OpenClaw 已有 3–10 月跨度的 P1 `stale` 条目）。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-19

> 数据来源：HKUDS/nanobot GitHub 活动（过去 24 小时）。以下所有内容均基于所提供数据，链接格式为 `github.com/HKUDS/nanobot/{issue|pull}/<编号>`。

---

## 1. 今日速览

- 今日无新版本发布，但代码吞吐量极高：**28 条 PR 更新、其中 23 条已合并/关闭**，5 条仍在待合并状态，说明维护团队处于集中收敛（修复 + 清理）阶段。
- **Issues 端 4 条更新，3 条已关闭、1 条仍开放**，其中 3 条为 12 月 17–18 日新建并在今日闭环，问题响应周期约 1–2 天，响应速度健康。
- 今日合并内容以 **WebUI 修复与清理为主**（至少 8 条 webui 相关 PR），另有一条 P1 级 agent 输出预算修复 PR（#7457），直接对应 Issue #7448 暴露的模型耗尽长度恢复失败问题。
- 唯一持续开放的 Bug 是 WeCom 回复归属错乱（#7356，已挂起 4 天），属通道层数据一致性问题，尚未见对应 fix PR。
- **活跃度评估：高**。PR 收盘量显著高于新开量（23 关闭 vs 5 开放），积压处于净减少状态；主要风险不在活跃度，而在 4 条早期 PR 长期挂起（最早可追溯至 6 月）。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日关闭/合并的 23 条 PR 中，以下为对项目能力有实质推进的条目：

**能力与架构**

- **#7457（CLOSED，priority: p1）** `feat(agent): fit output budgets to the model and remaining context` — 让 agent 的输出预算按模型与剩余上下文自适应。PR 说明中引用了 Issue #7448 的复现结论：@gola 报告 **36 次 GLM-5.3 请求每次打满 8,192 output tokens，9 条恢复序列全部未能产出最终答复**。这是今日技术含量最高的一项修复，直接针对「模型持续吐截断工具调用导致任务死循环」这一核心稳定性缺陷。
  https://github.com/HKUDS/nanobot/pull/7457
- **#7460（CLOSED，documentation/chore）** `chore: remove internal guides and explanatory code comments` — 移除随 `docs/` 全量分发到「documentation skill」的内部发布清单与 CI 笔记。理由是这些页面会随代码漂移，导致协助用户配置 nanobot 的助手读到维护者内部流程。属知识边界收敛，降低误导性输出。
  https://github.com/HKUDS/nanobot/pull/7460
- **#7458（CLOSED，channel/webui/refactor/perf）** `refactor: remove verified dead paths and reuse the chat history cursor` — 修复打开聊天历史时可能重复发起第二次 turn-list 查询的问题；移除编辑器已不再创建的运行时字段对应的控件与翻译。
  https://github.com/HKUDS/nanobot/pull/7458
- **#7136（CLOSED）** `fix(webui): clear the Dream override when deleting its model preset` — 删除被 Dream 选中的非主模型预设后，`config.json` 残留对已删预设的引用，导致 WebUI 保存报错、**gateway 无法加载配置文件**。该 PR 仅在引用指向被删预设时清除覆盖。这是今日唯一一条「配置损坏导致服务不可用」级别的修复，虽提交于 12-11，今日才闭环。
  https://github.com/HKUDS/nanobot/pull/7136
- **#4496（CLOSED，conflict）** `feat(message): relay cross-channel sends to gateway from CLI agent` — CLI `nanobot agent` 进程不加载通道与 `ChannelManager`，导致跨通道发送（如 Telegram）在 `-m` 模式下静默丢失、在交互模式下被误打印为助手答复。该 PR 改为将消息转发给 gateway 路由。**挂起约半年的老 PR 今日关闭**，建议维护者确认其能力是否已由其他路径覆盖，避免留下功能空洞。
  https://github.com/HKUDS/nanobot/pull/4496

**WebUI 修复闭环（#7459、#7461、#7462、#7464、#7466、#7467）**

集中修复移动端与体验细节：#7459 让 subagent 回复预览使用 overlay 滚动条（此前为带箭头的原生滚动条，与任务列表不一致）；#7461 修复 Sunset 主题在消息列两侧淡出、移动端整幅消失；#7462 修复打开搜索结果后答案短暂出现随即滚出视口（因屏外消息尺寸变化）；#7464 修复浏览 topic 列表时 composer 与整块面板随滚动位移、手机端 composer 居中挤压浏览空间；#7466 修复悬浮提示不随导航消失及触屏 Enter 完成重命名后焦点恢复误触提示；#7467 修复 Paper 主题在手机开对话后完全消失、Sunset 日轮与山脊被 Topics 面板遮挡（≤639px 断点处理）。

**整体推进判断**：今日推进集中在「稳定性 + 体验收口」，而非新功能扩张。核心收益是 agent 侧长度恢复路径的可靠性（#7457）与配置不可加载级缺陷的消除（#7136）；其余多为 WebUI 细节。功能面上，仅有 #7463、#7444 两条较大 PR 仍处于待合并状态，意味着下一版本的功能增量尚未落盘。

---

## 4. 社区热点

按所提供数据，今日**所有条目 👍 均为 0**，PR 评论数未提供具体数值，因此讨论热度以 Issue 评论数为代理指标：

| 排名 | 条目 | 评论 | 状态 |
|---|---|---|---|
| 1 | **#7404** QQ C2C 流式回复 | 5 | CLOSED |
| 2 | **#7448** 截断工具调用耗尽长度恢复 | 3 | CLOSED |
| 3 | **#7356** WeCom 回复归属错乱 | 2 | **OPEN** |
| 4 | **#7447** Dream skill 格式不一致 | 0 | CLOSED |

- **#7404** `[enhancement, priority: p2]` `[Feature Request] Support native QQ C2C streaming replies via stream_messages` — 作者 gola。诉求是 QQ 端用户目前必须等完整回答生成后才看到回复；此前 #3333 因「无已知原生流式端点」被关闭，而腾讯现已在官方 SDK（tencent-connect/qqbot-node…）中记录 C2C 流式能力，因此重新立项并获 5 条评论讨论后关闭。背后诉求：**通道内首字延迟（TTFT）体验**，QQ C2C 已被证明技术上可行。
  https://github.com/HKUDS/nanobot/issues/7404
- **#7448** `AgentRunner: repeated truncated tool calls exhaust length recovery without a tool-free final response` — 作者 gola，在 v0.5.1 与 main（`0b067dc2d`）用 mock provider 复现，是 #5133 与 #7064 的后续。复现步骤：注册 mock `apply_patch` 工具并允许至少 4 次模型请求，在提供工具的情况下持续返回截断。评论 3 条，已关闭，对应修复即今日 P1 PR #7457。背后诉求：**长任务连续性**，避免一次截断把整个回合烧光。
  https://github.com/HKUDS/nanobot/issues/7448
- **#7356** `[OPEN]` WeCom 回复发给最新缓存消息而非其所属消息 — 作者 yakumo-hx。WeCom 通道按 chat 缓存一帧入站消息（`_chat_frames[chat_id]`），每条新消息覆盖前一条；出站消息仅按 chat 匹配帧。因此用户先发 **a** 再发 **b**，针对 a 的回复会挂到 b 上。已挂起 4 天，**是今日唯一仍开放的问题**。
  https://github.com/HKUDS/nanobot/issues/7356
- **#7447** `Dream's skill format puts "when to use it" in the body, while skill-creator puts it in the description` — 作者 aryatafvizi。在 commit `0b067dc` 上，`nanobot/templates/agent/dream.md` 第 41 行与 skill-creator 对「skill 触发信息写在哪」给出相互冲突的指示。0 评论、当日关闭。背后诉求：**模板/提示词内部一致性**，影响 skill 自动路由质量。
  https://github.com/HKUDS/nanobot/issues/7447

---

## 5. Bug 与稳定性

按影响面排序：

**P1 / 服务可用性**

1. **#7136（已修复并关闭）** 删除 Dream 选中的非主模型预设后 `config.json` 残留失效引用 → WebUI 保存报错、**gateway 无法加载配置**。修复：仅在引用命中被删预设时清除 override。波及面：任何删除模型预设的用户，属配置不可加载级。✅ 已有 fix PR（#7136 自身）。
   https://github.com/HKUDS/nanobot/pull/7136

2. **#7448（已关闭，对应 P1 PR）** 模型持续返回截断工具调用时，长度恢复序列耗尽且不产出无工具的最终答复；复现中 36 次 GLM-5.3 请求均打满 8,192 output tokens，9 条恢复序列全部无最终答案。波及面：长任务与重型工具（`apply_patch`）场景下回合完全浪费。✅ 已由 #7457 修复。
   https://github.com/HKUDS/nanobot/issues/7448 ｜ https://github.com/HKUDS/nanobot/pull/7457

**P2 / 数据正确性（仍开放）**

3. **#7356（OPEN，无 fix PR）** WeCom 出站消息按 chat 而非原始入站帧匹配，导致回复/定时报表挂到错误的父消息下。波及面：WeCom 通道多轮连续对话与定时报表，属**消息归属错乱**（用户可见的错误，但不崩溃）。创造日期 2026-12-15，已 4 天未闭环，评论 2 条。
   https://github.com/HKUDS/nanobot/issues/7356

**P2 / WebUI 回归与可用性（均已在今日修复或已有 PR）**

4. **#7462（CLOSED）** 搜索结果的匹配答案短暂出现后滚出视口（屏外消息 resize 触发）。✅ 已修复。
   https://github.com/HKUDS/nanobot/pull/7462
5. **#7467（CLOSED）** 手机端 Paper 主题在打开对话后消失；Sunset 日轮与山脊被 Topics 面板遮挡。✅ 已修复（≤639px 断点）。
   https://github.com/HKUDS/nanobot/pull/7467
6. **#7461（CLOSED）** Sunset 背景在消息列两侧淡出留下空白条；手机端背景整幅消失。✅ 已修复。
   https://github.com/HKUDS/nanobot/pull/7461
7. **#7464（CLOSED）** 起始页滚动 topic 列表会带动 composer 与整块面板；手机端 composer 居中挤压浏览区。✅ 已修复。
   https://github.com/HKUDS/nanobot/pull/7464
8. **#7466（CLOSED）** 悬浮提示不随导航消失；窄触屏 Enter 完成重命名后焦点恢复误开提示。✅ 已修复。
   https://github.com/HKUDS/nanobot/pull/7466
9. **#7465（OPEN，待合并）** 归档列表 hover/focus 时 **Unarchive** 操作绝对定位覆盖时间戳区域，宽度未被预留，与项目名或 **Topics** 标签重叠。⚠️ 有 fix PR 但尚未合并。
   https://github.com/HKUDS/nanobot/pull/7465
10. **#7459（CLOSED）** subagent 长回复预览使用带箭头的原生滚动条，与任务列表的 overlay 滚动条不一致（#7403 更新了列表，#7400 之后新增的可滚动预览未覆盖）。✅ 已修复。
    https://github.com/HKUDS/nanobot/pull/7459

---

## 6. 功能请求与路线图信号

**已获推进/待合并**

- **#7463（OPEN，今日新建）** `feat(gateway): add LAN QR pairing and per-device mobile authentication` — 为 Python gateway、CLI、WebUI 增加局域网二维码配对与独立设备认证，使原生移动客户端（iOS SwiftUI、Android Kotlin/Compose 等）可在局域网内安全配对而无需嵌入式方案。**这是今日唯一新开的功能型 PR，也是移动端战略的技术前置项**，若合并将成为下一版本最显著的增量。
  https://github.com/HKUDS/nanobot/pull/7463
- **#7444（OPEN，12-18 提交，12-19 更新）** `feat(plugins): support interactive pages and approved background tasks in the gateway` — 动机明确：memory 插件需在回复前召回上下文、回合后只保存变更；task board 需要自有页面、后端，以及在启动后台 agent 前向用户征询的能力。目标是**不让插件作者 patch 核心**。与 #7463 一起构成「插件化 + 移动端」的下一版本功能轮廓。
  https://github.com/HKUDS/nanobot/pull/7444
- **#4919（OPEN，自 2026-07-14）** `feat(telegram): support custom Bot API base URL and extra headers` — 实现 #4702，让 Telegram 通道可指向自托管 Bot API 服务器或企业网关，替代硬编码的 `https://api.telegram.org`；为 `TelegramConfig` 增加可选字段（`api_base` 等）。**企业/自托管部署的关键缺口**，但已挂起 5 个月。
  https://github.com/HKUDS/nanobot/pull/4919
- **#7404（CLOSED，priority: p2）** QQ C2C 原生流式回复（`stream_messages`）。今日以 5 条评论关闭，但所给数据未显示收敛到具体 PR；若实现已落地或被否决，建议在 issue 中补一条结论说明。
  https://github.com/HKUDS/nanobot/issues/7404

**判断**：#7463 与 #7444 均已具备完整动机与设计说明且活跃更新，**纳入下一版本的可能性最高**；#4919 属「低风险、高部署价值」型需求，适合作为下一版本的补齐项；QQ 流式（#7404）有明确上游 SDK 支撑，属中期可排期项。

---

## 7. 用户反馈摘要

从所提供 Issues 与 PR 描述中提炼（不含猜测）：

**痛点**

- **等待完整体感差（QQ 用户）**：#7404 明确指出「QQ 用户目前需要等完整回答」，而历史上 #3333 因缺少原生流式端点被搁置——技术上不可行曾是硬约束，现已被上游 SDK 解除。
- **长任务被截断烧光（重型工具使用者）**：#7448 的复现成本低但后果严重——36 次请求全部打满 8,192 tokens、9 次恢复全部失败，意味着 agent 在 `apply_patch` 这类重工具场景下可能连续数分钟无任何产出。
- **跨通道消息静默丢失（CLI 用户）**：#4496 揭示 `nanobot agent` 的 `-m` 模式下跨通道发送被静默丢弃，交互模式下还会被误当作助手答复打印——**静默失败比报错更伤信任**。
- **消息归属错乱（WeCom 用户）**：#7356 表现为「针对 a 的回复挂在 b 上」，直接破坏多轮对话与定时报表的语义正确性。
- **移动端体验是当前最集中的不满来源**：今日 6–7 条 WebUI PR 全部围绕手机端——composer 居中挤占浏览区、主题（Paper/Sunset）在手机端消失或被遮挡、tooltip 误开、归档操作遮挡标签、搜索结果跳走。**用户规模明显已向移动端迁移，而 UI 假设仍停留在桌面宽屏**（PR #7467 明确指出「桌面 mask 只画边距，手机上已无 margins 可用」）。
- **配置可被自身操作破坏**：#7136 显示删除一个 model preset 即可让 gateway 起不来，属于用户心智模型（删除 = 撤销）与系统行为（残留引用 = 崩溃）之间的落差。

**使用场景**

- 原生移动客户端（iOS SwiftUI / Android Kotlin-Compose）经局域网安全配对（#7463）。
- 插件承载 memory 召回与 task board 后台任务、需用户批准（#7444）。
- 企业网关 / 自托管 Telegram Bot API（#4919）。
- 助手协助用户完成 nanobot 配置——PR #7460 指出 `documentation skill` 会随 `docs/` 全量下发，包含维护者发布清单与 CI 笔记，导致助手把内部流程读给终端用户。**这既是可维护性问题，也是用户信息污染问题。**

**满意度信号**：反馈普遍高质量、带可复现步骤与具体 commit/版本号（`v0.5.1`、`0b067dc`），核心贡献者 gola 连续提出 #7404 / #7448 并给出复现脚本，维护者 1–2 天内闭环（3 条 Issue 当日关闭），互动链路顺畅。**不满意处集中在「手机上不好用」与「失败是静默的」。**

---

## 8. 待处理积压

| 条目 | 类型 | 挂起时长 | 状态 | 建议 |
|---|---|---|---|---|
| **#7356** WeCom 回复归属错乱 | Bug | 自 2026-12-15（约 4 天） | OPEN，**无 fix PR** | **今日最需关注**。数据一致性问题，修复方向已由 issue 描述点明（按帧而非按 chat 匹配），但尚未有人认领。 |
| **#4919** Telegram 自定义 Bot API 与额外 headers | Feature PR | 自 2026-07-14（**约 5 个月**） | OPEN | 实现 #4702，企业/自托管部署需求明确；长期未决会推高下游 fork 成本。 |
| **#4496** CLI 跨通道转发到 gateway | Feature PR | 自 2026-06-24（约 6 个月），今日以 `[conflict]` 关闭 | CLOSED | 需确认跨通道静默丢失是否已被其他机制解决；若未解决，应重开或补等价实现。 |
| **#7444** 插件交互页与后台任务审批 | Feature PR | 自 2026-12-18（1 天） | OPEN | 与 #7463 配套，建议一并评审以确定下一版本范围。 |
| **#7465** 归档行 Unarchive 遮挡标签 | Bug PR | 自 2026-12-19（当日） | OPEN | 有 fix PR 待合并，可优先放行。 |
| **#7463** 局域网二维码配对与设备认证 | Feature PR | 自 2026-12-19（当日） | OPEN | 移动端前置项，建议明确评审排期并同步设计文档。 |

**维护者关注点**：今日 23 条 PR 关闭 vs 5 条开放，吞吐健康，但**唯一开放 Bug（#7356）无人认领**、且**两条各挂起 5–6 个月的 PR 集中出现在今日更新**（#4919 仍开放、#4496 因冲突关闭）。建议做一次积压分诊：关闭已失效项并说明结论，或给出明确排期，以减少社区重复提交与 fork 分叉。

---

### 项目健康度小结

- **活跃度：高**（28 PR 更新 / 23 关闭 / 3 Issue 关闭，无新版本）。
- **响应速度：好**（新 Issue 1–2 天内闭环，含 P1 修复 #7457）。
- **稳定性：改善中**（配置不可加载级 #7136 与长度恢复失败 #7448 均为今日关闭），但 **#7356 是唯一悬空的正确性缺陷**。
- **功能节奏：偏保守**（今日以修复与清理为主，#7463 / #7444 两条功能 PR 未落盘，下一版本增量仍待确认）。
- **主要风险：积压分诊不足**，4 条长期条目（最长 6 个月）今日同时活跃，指向需要阶段性 backlog review，而非短期吞吐问题。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报 — 2026-12-19

## 1. 今日速览

项目今日保持高强度活跃：过去 24 小时 50 条 Issue 更新（45 新开/活跃、5 关闭）、50 条 PR 更新（43 待合并、7 已合并/关闭），并发布 1 个 canary 版本。**社区压力高度集中在 Desktop 端体验与自我更新链路**——桌面聊天自动滚动、更新失败、通知弹窗等问题占据评论数最高的多条 Issue。工程侧今日 PR 以**插件生态基础设施**（typed Python SDK、catalog 条目）和**运行时可靠性**（进程回收、审批决策模型、记忆检索重试）为主线。整体健康度评估：**活跃但积压严重**，待合并 PR 比例高达 86%（43/50），且多条 P1/P2 问题跨数周未收敛，存在合并带宽瓶颈。

---

## 2. 版本发布

**canary.20261219T064340Z-v1.0.7** — Hermes Agent v1.0.7+canary.20261219T064340Z

- 发布日期：2026 年 12 月 19 日
- 发布渠道：canary（预发布通道），附桌面端下载表格（macOS Apple Silicon DMG 链接已提供）
- **更新内容、破坏性变更与迁移注意事项**：本次素材中的 release 正文为模板占位（含未渲染的 `<!-- HERMES_BUILDS_TABLE -->` 标记），**未提供任何具体变更条目**，因此无法判断其包含的修复与破坏性影响。建议发布方补齐 changelog。
- 说明：该版本号与今日多条 Desktop Issue 中报告的 “Desktop 1.0.7” 一致（如 [#172596](https://github.com/NousResearch/hermes-agent/issues/172596)），相关回归验证需以本 canary 为准。

---

## 3. 项目进展

**今日已关闭/合并的关键条目共 5 条 Issue 关闭 + 7 条 PR 合并/关闭，素材中未提供具体 PR 标题，仅可从关闭的 Issue 反推推进方向：**

| Issue | 状态 | 推进方向 |
|---|---|---|
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | CLOSED | **安装/更新失败后的半应用态修复**集群（涵盖 CLI、Desktop、Windows、install-update 标签，sweeper:risk-compatibility）。该 Issue 汇总了 5 类机制缺陷、本周 15 个 Discord 讨论串，且每条修复都是“手打配方”。今日关闭是更新可靠性方面的**最大进展信号**。 |
| [#150588](https://github.com/NousResearch/hermes-agent/issues/150588) | CLOSED | Kanban worker 主动 prune 长 transcript 时的 `invalid_params` / `outbox_full` 硬编码限制失败已解决。 |
| [#140650](https://github.com/NousResearch/hermes-agent/issues/140650) | CLOSED | 模型切换标记与异步完成合流导致当前轮次锚点丢失、回退到旧人类请求的 bug 已关闭。 |
| [#96181](https://github.com/NousResearch/hermes-agent/issues/96181) | CLOSED | gateway 自动恢复 `resume_pending` 会话时 100% CPU 自旋（Mattermost，systemd 强杀场景）已关闭。 |

**进展评估**：今日关闭集中在**会话状态与压缩链路的正确性**（3 条）以及**更新器健壮性**（1 条），属于稳定性收口而非功能扩展。但注意 5 条关闭中有多条带 `needs-repro` / `sweeper:risk-*` 标签，长期积压后的关闭需要回归验证。

---

## 4. 社区热点

按评论数排序，今日讨论最活跃的条目背后呈现**三条清晰的社区诉求主线**：

**主线 A：桌面端更新链路反复失败（最高热度，参与度最高）**
- [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) — 24 评论、👍1。更新失败后留下半应用安装（Desktop 启动即关闭、gateway venv 缺 `pydantic_core`、git checkout 残留 partial-clone 配置），产品仅打印原始错误、**无产品内恢复路径**。这是今日评论数第一，说明“用户被迫手工修复”是社区最强烈的挫败点。
- [#144385](https://github.com/NousResearch/hermes-agent/issues/144385) — 5 评论。“Update backend” 在自身重启时自我杀死，报 “Backend update failed”；根因是 dashboard action 与 hermes-serve 共享 cgroup，且 6 分钟 UI 截止时间 vs 30 分钟 drain 的不匹配。

**主线 B：Desktop 重构后的回归清单（追踪类 Issue 活跃）**
- [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) — 21 评论、👍4（今日反应数最高）。追踪自 #152168 将重设计界面设为默认（2026-12-02 合并）以来的所有 bug、UX 问题与回归。每条记录在提交前都对当前 `main` 做过核查。
- [#170752](https://github.com/NousResearch/hermes-agent/issues/170752) — 11 评论。长会话中 transcript 停止自动跟随底部，且**已穿过 #38221/#40433/#45663 三次修复仍然复现**（main f40cda1702）。这属于典型的“修复无效”信号，值得优先级复核。

**主线 C：记忆与指令遵从（Agent 核心能力）**
- [#161623](https://github.com/NousResearch/hermes-agent/issues/161623) — 7 评论。用户诉求表达得极为直接：**“全新 profile 快且听话，但不知道我的工作；教了几周的知道我的工作，但必须反复提醒。我想要两者兼得。”** 并指出“大多数修复都没持久化”。作者同时要求优先级上调为 P1。

**PR 侧**：今日 PR 评论数普遍为 `undefined`，说明协作讨论主要发生在 Issue 而非 PR，PR 审查环节缺少异步讨论——这可能是 43 条 PR 滞留的原因之一。

---

## 5. Bug 与稳定性

### P1（严重）

| Issue | 状态 | 问题 | Fix PR |
|---|---|---|---|
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | CLOSED | 更新失败导致半应用安装 + 原始错误 + 无产品内恢复 | 已关闭（验证待跟） |
| [#170752](https://github.com/NousResearch/hermes-agent/issues/170752) | OPEN | 长会话 transcript 自动跟随失效，**连续三次修复后仍复现** | 未见 |
| [#150588](https://github.com/NousResearch/hermes-agent/issues/150588) | CLOSED | 长 transcript（>1000 消息 / >4MB）prune 触发硬编码上限，worker 卡死 | 已关闭 |

### P2（重要，均 OPEN，均暂无 fix PR）

- [#173059](https://github.com/NousResearch/hermes-agent/issues/173059)（今日新开，4 评论）— 聊天自动滚动（follow live edge）不可靠：follow 状态被过早丢弃，新输出常不滚入视口。
- [#172596](https://github.com/NousResearch/hermes-agent/issues/172596)（4 评论）— **Desktop 1.0.7 on Windows**：工具调用期间 auto-follow 丢失；进度更新被误显示为已完成响应并出现 Copy 按钮。
- [#172565](https://github.com/NousResearch/hermes-agent/issues/172565)（2 评论）— 多行消息后不滚到底部；根因定位为 composer 增高触发的 reader hold 未被释放。
- [#143486](https://github.com/NousResearch/hermes-agent/issues/143486) — 1M 上下文的模型在 prefill 阶段被 stale-stream watchdog 杀掉（300s 零字节），用户看到“模型停止了”。
- [#171043](https://github.com/NousResearch/hermes-agent/issues/171043) — Telegram 在 `browser_vault enter_code` 超时后仍停留在 reply 模式，过期提示残留在回复栏。
- [#167371](https://github.com/NousResearch/hermes-agent/issues/167371) — `terminal.backend: docker` 下 google-workspace 设置约一小时后失效且**永不自行恢复**（token 刷新成功但持久化抛错）。
- [#135698](https://github.com/NousResearch/hermes-agent/issues/135698) — Kanban 中关闭通知 toast 会连带关闭任务面板并**丢失未发送输入**。
- [#153394](https://github.com/NousResearch/hermes-agent/issues/153394) — Bot Mode 中属于其他连接的标签页在切换连接后永久锁定 “Wrong backend”，需 reload 才能恢复。
- [#96381](https://github.com/NousResearch/hermes-agent/issues/96181) —（已关闭）gateway 自旋 100% CPU。

### P3

- [#171553](https://github.com/NousResearch/hermes-agent/issues/171553) — `::blocks` 在 iOS App Store 正式版不渲染，但 TestFlight 构建正常（👍1）。属于 **TestFlight → 正式发布之间的回归**，需检查发布构建差异。

> **稳定性小结**：今日出现的 3 条 P2 自动滚动相关 Issue 彼此高度同源（合并为 [#163051](https://github.com/NousResearch/hermes-agent/issues/163051) 追踪），构成一个明确的回归簇，但**尚无对应 fix PR**。

### 待合并 Fix PR（已有修复动作）

- [PR #173193](https://github.com/NousResearch/hermes-agent/pull/173193)（P2）— `@url:` 引用遇大体积二进制（如 Hugging Face `.safetensors`）会先跑完整 scrape-backend extract 才发首个模型请求。
- [PR #173198](https://github.com/NousResearch/hermes-agent/pull/173198)（P2）— 记忆检索查询被 96 token 预算截断，改为用更多输出 token 重试；并修复 normalizer 把 “What did the user decide about” 截成残句的问题。
- [PR #173192](https://github.com/NousResearch/hermes-agent/pull/173192)（P2）— Kanban terminal-worker reaper 只 signal `task_run`，导致绑定的 worker 解释器在 run 结束后泄漏。
- [PR #173191](https://github.com/NousResearch/hermes-agent/pull/173191)（P3）— `kanban_request_review` 竞态会让两个自主 reviewer 并发处理同一卡片。
- [PR #172777](https://github.com/NousResearch/hermes-agent/pull/172777)（P2）— detached run 未验证前暂停聊天，保留原 deadline 而非提示 “Turn reported lost”。
- [PR #173196](https://github.com/NousResearch/hermes-agent/pull/173196)（P3）— composer 模型标签超 32 字符时截断（重新应用此前修复）。

---

## 6. 功能请求与路线图信号

**强信号（已有对应 PR，可能进入下一版本）**

- **可选择性导出 Transcript 的公共读 API** — Issue [#152977](https://github.com/NousResearch/hermes-agent/issues/152977)（5 评论）由插件作者提出，源于社区希望在 review #149533 后让插件不再访问私有 `SessionDB._conn`。**已对应 [PR #173199](https://github.com/NousResearch/hermes-agent/pull/173199)**：`TranscriptRead` 新增 `max_bytes` 与 deadline 两个可选边界，且加在读动词而非已弃用的 `get_messages` 上，闭合 #152977。这是**插件 API 正规化**的明确路线信号。
- **带类型的 Python 插件 SDK** — [PR #172688](https://github.com/NousResearch/hermes-agent/pull/172688)（P3）。`hermes_sdk` 允许插件声明 typed tools/hooks/commands/middleware/platforms/providers，**无需 import Hermes 核心内部模块**；`hermes plugins validate --require-sdk` 会拒绝全部 218 个遗留内部 allowlist import。若合并，将显著降低插件维护成本。
- **审批决策模型（两段式）** — [PR #172269](https://github.com/NousResearch/hermes-agent/pull/172269)（默认关闭、仅记录日志）与叠加其上的 [PR #172884](https://github.com/NousResearch/hermes-agent/pull/172884)（强制决策）。Shell 命令审批先由决策模型按运维策略打分并记录分数/解释/延迟。这是**审批链路自动化**的渐进路线。
- **跨渠道审批回传** — Issue [#140975](https://github.com/NousResearch/hermes-agent/issues/140975)。希望插件能把 Desktop/CLI 的危险命令审批提示转发到消息渠道，而不替换内置提示。痛点明确：“我离开桌面机后，那一轮只能等到超时。” 尚未见 PR。

**中等信号**

- **Send 行为可配置 + 可撤销宽限期** — [PR #132852](https://github.com/NousResearch/hermes-agent/pull/132852)（自 2026-10-04 起 OPEN 至今，已滞留 2.5 个月）。裸 Enter 误发送问题（ANSI 键盘上 Enter 紧邻 `'`，打 “don't” 就提交半成品）。**长期滞留，值得 triage。**
- **Toast 通知可控** — Issue [#98733](https://github.com/NousResearch/hermes-agent/issues/98733)（👍2）。当前**每个 agent 动作**（每轮完成、每次 provider 错误/重试、每个后台/bot/会话活动）都会弹 toast，且无法关闭、不可点击跳转对话。多 bot / 多会话场景下噪音严重。自 2026-08-30 起 OPEN。
- **纯 Rust 重写** — [PR #172721](https://github.com/NousResearch/hermes-agent/pull/172721)（17 crate，同步自 upstream `f3effc8d8ca2`）。单一整合上游追踪分支形态，属于实验性方向，短期内不具备合并可行性，但值得路线图层面关注。

**插件生态扩张（catalog 提交）**

- [PR #169336](https://github.com/NousResearch/hermes-agent/pull/169336) martllm 插件 catalog 条目
- [PR #173194](https://github.com/NousResearch/hermes-agent/pull/173194) martllm-provider 模型提供方 catalog 条目
- [PR #173156](https://github.com/NousResearch/hermes-agent/pull/173156) moss-live 全双工语音插件（社区提交，转发到本地 Hermes api_server）

---

## 7. 用户反馈摘要

**真实痛点（均来自 Issue 原文表述）**

1. **“每次修复都是手打配方”** — 更新失败后无产品内恢复路径，用户被迫自行拼接修复步骤。[#125437](https://github.com/NousResearch/hermes-agent/issues/125437)
2. **“我应该能看着 agent 干活，而不用在同一次回复中反复往下滚”** — 自动滚动不稳定被描述为“困扰了好几个版本”。[#172596](https://github.com/NousResearch/hermes-agent/issues/172596)
3. **“我是希望两者兼得”** — 记忆持久化的核心矛盾：新 profile 快但不懂我，教过的懂我但要反复提醒；且“我的大多数修复都没有持久化”。[#161623](https://github.com/NousResearch/hermes-agent/issues/161623)
4. **“进度更新看起来像已完成的响应”** — 长回复中途的进度文本被误当成最终答案（含 Copy 按钮），认知混淆。[#172596](https://github.com/NousResearch/hermes-agent/issues/172596)
5. **离开机器即阻塞** — 危险命令审批只在 Desktop 窗口可回答，人不在就等到超时。[#140975](https://github.com/NousResearch/hermes-agent/issues/140975)
6. **通知噪音** — 每个动作都弹 toast、无法关闭、无法点击进对话。[#98733](https://github.com/NousResearch/hermes-agent/issues/98733)

**使用场景特征**

- Windows 11 + Desktop 源码安装（win-unpacked）是被报告最多的组合（[#170752](https://github.com/NousResearch/hermes-agent/issues/170752)、[#172596](https://github.com/NousResearch/hermes-agent/issues/172596)），Windows 侧质量是明显短板。
- 多会话 / 多 bot / Kanban 并行工作是重度用户的主要形态，也是 toast、标签页连接状态、prune 上限等问题的触发条件。
- 超长上下文（1M token 窗口）、超长 transcript（>1000 消息 / >4MB）、Docker 后端是被反复触及的边界条件。
- Telegram（含 forum topic）与 Mattermost 是主要消息渠道，iOS App Store 已有真实用户群。

**满意度 / 不满度**

- 不满集中在：更新可靠性、Desktop 交互细节（滚动/手输/通知/标签页）、修复不持久化。
- 正向信号：Desktop 重设计已设为默认并被社区认真追踪（[#163051](https://github.com/NousResearch/hermes-agent/issues/163051) 👍4），插件作者主动为公共 API 提出需求而非绕过，说明生态活跃度健康。

---

## 8. 待处理积压

**长期 OPEN 且评论/反应较高，建议维护者 triage：**

| Issue / PR | 创建日期 | 滞留 | 备注 |
|---|---|---|---|
| [#98733](https://github.com/NousResearch/hermes-agent/issues/98733) Desktop toast 无法关闭/不可点击 | 2026-08-30 | ~3.5 个月 | 👍2，P3 但影响面广（所有多会话/多 bot 用户） |
| [PR #132852](https://github.com/NousResearch/hermes-agent/pull/132852) 可配置发送行为 + 宽限期 | 2026-10-04 | ~2.5 个月 | 新功能 PR，涉及误发送这一高频挫败点 |
| [#135698](https://github.com/NousResearch/hermes-agent/issues/135698) Kanban 关 toast 丢未发送输入 | 2026-10-09 | ~2.3 个月 | 👍1，**数据丢失类**，应有更高优先级 |
| [#140975](https://github.com/NousResearch/hermes-agent/issues/140975) 审批提示跨渠道转发 | 2026-10-18 | ~2 个月 | 影响“离机使用”核心场景 |
| [#143486](https://github.com/NousResearch/hermes-agent/issues/143486) 1M 上下文被 watchdog 误杀 | 2026-10-23 | ~2 个月 | 长上下文用户可见“模型停止”误报 |
| [#144385](https://github.com/NousResearch/hermes-agent/issues/144385) Update backend 自杀式重启 | 2026-10-25 | ~1.8 个月 | 与已关闭的 #125437 同源，需确认是否一并解决 |
| [#153394](https://github.com/NousResearch/hermes-agent/issues/153394) Bot Mode “Wrong backend” 永久锁定 | 2026-11-11 | ~1.1 个月 | 需 reload 才能恢复，无自愈路径 |
| [#167371](https://github.com/NousResearch/hermes-agent/issues/167371) docker 后端 google-workspace 一小时失效 | 2026-12-10 | ~9 天 | **永不自行恢复**，影响面明确 |

**结构性提醒**

- **PR 合并带宽是当前最大瓶颈**：43/50 PR 待合并，且今日 PR 评论数普遍缺失（`undefined`），意味着 PR 缺少审查讨论。建议维护者优先处理带 P2 标签且已有完整根因分析的 fix PR（#173192、#173193、#173198、#172777），它们可立即缓解已报告的稳定性问题。
- **需复核“已修复但仍复现”的信号**：[#170752](https://github.com/NousResearch/hermes-agent/issues/170752) 明确列出已穿过三次修复仍复现，这类条目应重新打开优先级评估，而非按普通 P1 排队。
- **发布说明缺口**：今日 canary 的 changelog 为模板占位，无法从发布页获知修复范围，增加了用户验证成本——尤其在更新链路刚修复的窗口期，建议补齐。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报 — 2026-12-19

## 1. 今日速览

过去 24 小时 PicoClaw 处于**低频维护状态**：Issues 更新为 0 条，无新版本发布，仅 1 条 PR 关闭。今日唯一动向是 PR #1546，其内容为批量合并此前 5 个未合并 PR（#1480、#1479、#1478、#1473、#1467）的修复。该 PR 自 2026-03-14 创建、2026-12-18 更新并关闭，跨度约 9 个月，反映出积压 PR 的清理是当前维护的主要工作。整体活跃度评估为**低**，无新增用户侧信号，无崩溃或回归报告。

> 注：数据中该 PR 的评论数字段为 `undefined`、👍 为 0，无法据此判断社区讨论热度。

---

## 2. 版本发布

今日无新版本发布（数据源 Releases 为空），本节省略。

---

## 3. 项目进展

**[CLOSED] PR #1546 — `fix: merge PR #1480 #1479 #1478 #1473 #1467`**
- 作者：xuwei-xy ｜ 创建：2026-03-14 ｜ 更新/关闭：2026-12-18
- 链接：https://github.com/sipeed/picoclaw/pull/1546
- 摘要（原文）："Merges fixes from open PRs #1480 #1479 #1478 #1473 #1467"

**推进内容**：以单一聚合 PR 的形式，将 5 个长期处于 open 状态的 PR 中的修复一并合入，属于典型的"积压 PR 批量清理"操作，对项目的主要价值在于降低未合并 PR 数量、收敛分支差异，而非引入新能力。

**向前迈进程度**：中等偏保守。此举一次性清理 5 个挂起 PR，若能稳定合并，可显著改善仓库的 PR 队列健康度；但今日数据未提供各子 PR 的具体修复内容，无法量化其功能或稳定性收益。需注意，聚合 PR 因创建时间早（2026-03-14）、生命周期长（约 9 个月），存在与主干代码漂移的潜在风险，建议关注合并后的回归验证。

---

## 4. 社区热点

今日无评论或反应数据可用的 Issues/PRs。唯一有更新的对象是 PR #1546（👍 0，评论数未提供），不构成社区讨论热点，故本节无可分析对象。

链接：https://github.com/sipeed/picoclaw/pull/1546

---

## 5. Bug 与稳定性

今日无新报告或更新的 Bug、崩溃、回归 Issue（Issues 更新 0 条）。

需留意的是，PR #1546 属 `fix:` 类型，表明其关联的 5 个 PR 中包含缺陷修复；这是今日唯一与稳定性相关的动作，具体缺陷类别与严重程度在当前数据中未披露，无法分级。相关链接：https://github.com/sipeed/picoclaw/pull/1546

---

## 6. 功能请求与路线图信号

今日无新增功能请求 Issue，数据中亦无任何 Roadmap 或指向下一版本的发布计划信号，故无法判断哪些需求可能被纳入下一版本。唯一可作为路线图参考的事实是：维护者正在清理 2026 年 3 月以来积压的 open PR，说明当前优先级偏向**存量修复收敛**而非新功能扩展。

---

## 7. 用户反馈摘要

今日无 Issues 评论数据可提炼，因此无法给出真实用户痛点、使用场景或满意度信息。当前唯一可观察的维护侧信号来自 PR #1546 的长期挂起（创建至今约 9 个月）：它间接说明历史上存在修复类 PR 响应周期过长的情况，但对用户侧体验的实际影响在本日数据中无证据支撑。

---

## 8. 待处理积压

- **长期积压 PR 清理进展需持续跟踪**：PR #1546 一次性关联 5 个历史 PR（#1480、#1479、#1478、#1473、#1467），这些 PR 均在 2026 年 3 月前后创建，属于长期未合并积压项。虽然 #1546 已关闭，但各子 PR 的最终状态（是否已分别合并/关闭、是否仍为 open）在今日数据中未体现，建议维护者核实并逐一关闭，避免队列残留。

  链接：https://github.com/sipeed/picoclaw/pull/1546

- **数据缺口提示**：本日 Issues 更新为 0，无法识别长期无响应的 Issue；而 PR #1546 的评论数为 `undefined`，说明该字段未被有效采集，建议在后续日报数据源中补齐评论数与反应数据，以支持社区热点与积压识别。

---

**数据来源**：sipeed/picoclaw GitHub 数据快照（2026-12-19）。本报告仅基于上述提供数据，未包含任何外部信息。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报 · 2026-12-19

> 数据来源：qwibitai/nanoclaw GitHub 仓库过去 24 小时公开数据
> 说明：本日数据中所有 Issues/PR 的评论数与 👍 数均为 0 或未提供，因此"评论区反馈"类洞察缺乏可引用的一手评论，第 7 节以 Issue/PR 正文描述的用户场景为依据。

---

## 1. 今日速览

- 过去 24 小时共 **2 条 Issue 更新**（均为新开、未解决）和 **6 条 PR 更新**（4 条待合并、2 条已关闭），0 个新版本发布，整体活跃度属于**中等偏低但质量导向**：更新量不大，但议题集中在权限模型与容器运行时这类核心架构层。
- 当日最有价值的信号是 **消息发送者身份解析（sender resolver）治理**：Issue #4707 与配套的 PR #4709/#4710 形成了"问题 + 双分支修复"的完整闭环，指向一次跨 channel 前缀的 ID 迁移。
- 同时提交的 Issue #4708 提出"多平台 user id 归并为同一人"，与上述加固方向**方向相反但互补**，两者如何平衡将是接下来设计讨论的重点。
- 两个长期挂起的 PR（#2667、#2666，均创建于 2026-06-01）今日转为 CLOSED，建议维护者确认关闭原因（合并/放弃），以免后续用户重复踩坑。

---

## 2. 版本发布

本日无新版本发布（Releases 为空）。补充说明：镜像自动化 PR [#4712](https://github.com/nanocoai/nanoclaw/pull/4712) 将 `v2026.11.0` 的加固镜像刷新为 `v2026.11.0-20261219T0739`，属于**镜像标签级刷新，不构成功能版本发布**。

---

## 3. 项目进展

今日无 PR 被合并（合并/关闭的 2 条均为 CLOSED 状态），项目功能主线**未见明确推进**，主要进展体现在待合并队列的堆积：

| PR | 状态 | 方向 |
|---|---|---|
| [#4709](https://github.com/nanocoai/nanoclaw/pull/4709) | OPEN | 权限：仅按平台 ID、在 channel 自身前缀下解析发送者，并迁移存量 ID 以保角色不丢失 |
| [#4710](https://github.com/nanocoai/nanoclaw/pull/4710) | OPEN | 与 #4709 同一批 core 提交的 channels 分支版本，额外包含新规则所需的 adapter 改动 |
| [#4711](https://github.com/nanocoai/nanoclaw/pull/4711) | OPEN | 任务：为 `ncl tasks create` 增加 `--top-level` 开关，使定时任务回复可发到会话顶层而非创建它的线程内（默认保持原行为，属 opt-out） |
| [#4712](https://github.com/nanocoai/nanoclaw/pull/4712) | OPEN | 机器人自动刷新 agent 镜像摘要（`sha256:d6614487…55afb3` 等） |

**已关闭（需确认结局）**
- [#2667](https://github.com/nanocoai/nanoclaw/pull/2667) `fix(container): support rootless Podman + root container user` —— 解决 Claude Code v2.1.128 在容器以 root 运行（或无 root Podman 于 LXC 上需 `--user=0:0` 访问宿主 bind-mount）时**拒绝启动**的问题。
- [#2666](https://github.com/nanocoai/nanoclaw/pull/2666) `Provider failure recovery: rollback, replay, in-turn ack, friendly fallback` —— 依赖 #2667 的 provider 故障恢复链路。

**结论：** 项目"净前进量"≈ 0（无合并），但 #4709/#4710 若合入将完成一次涉及权限判定的架构性修复；#2667/#2666 的关闭则是不可逆的能力边界变化，建议在发布说明中明确。

---

## 4. 社区热点

今日**无高讨论度条目**：全部 2 条 Issue 与 6 条 PR 的评论数均为 0 或未统计，👍 数均为 0，不存在互动热度排名。以下是"议题重要性"而非"讨论热度"的排序：

1. **[Issue #4707](https://github.com/nanocoai/nanoclaw/issues/4707)**（`kind/hardening`，`triage/unresolved`，作者 glifocat）—— 指出发送者解析（`extractAndU…`）决定了用户的角色与成员身份，应"只从平台 ID 解析，且限在该 channel 自己的前缀下"。作者已确认**非可利用漏洞、可公开讨论**，属公开的加固议题。背后的诉求是**隔离性**：防止跨 channel / 伪造前缀导致权限越界。
2. **[Issue #4708](https://github.com/nanocoai/nanoclaw/issues/4708)**（`kind/feature`，`delivery/skill`，`triage/unresolved`，作者 glifocat）—— 希望运营者能把多个平台的 user id 标记为**同一个人**。作者自述场景：同一个 agent 同时接入 WhatsApp 与 Telegram，每个 channel 给出不同 user id（"这对访问控制是正确的"），但需要一种方式表达"这些 ID 是我"。

**分析：** #4707 与 #4708 同日由同一作者提出，实际是**同一枚硬币的两面**——安全侧要求"严格按前缀解析 ID"，#4708 则要求"提供显式、可控的跨前缀身份归并"。这暗示团队正在权衡"默认严格 + 显式归并"的策略，可能与"一个 channel 故障时的备用入口"这类高可用诉求并存。**该设计取舍尚未有评论讨论，是当前最需要维护者回应的技术分歧点。**

---

## 5. Bug 与稳定性

今日无常规 Bug / 崩溃 / 回归类 Issue 新开。相关稳定性问题按严重程度排列如下：

| 严重程度 | 条目 | 状态 | Fix PR |
|---|---|---|---|
| 高（容器无法启动） | 代理容器以 root 运行时 Claude Code v2.1.128 因 `--dangerously-skip-permiss…` 相关行为**拒绝启动**；rootless Podman on LXC 需 `--user=0:0` 才能访问宿主 bind-mount | PR [#2667](https://github.com/nanocoai/nanoclaw/pull/2667) 已 **CLOSED** | 本身即 fix；结局待确认 |
| 高（提供方故障恢复缺失） | Provider 失败时缺少回滚、重放、回合内确认（in-turn ack）与友好降级 | PR [#2666](https://github.com/nanocoai/nanoclaw/pull/2666) 已 **CLOSED**，且声明依赖 #2667 | 本身即 fix；结局待确认 |
| 中（权限判定正确性） | 发送者可能被按非平台 ID / 非本 channel 前缀解析，影响角色与成员归属 | Issue [#4707](https://github.com/nanocoai/nanoclaw/issues/4707) OPEN | 有：[#4709](https://github.com/nanocoai/nanoclaw/pull/4709)（主分支）、[#4710](https://github.com/nanocoai/nanoclaw/pull/4710)（channels 分支） |

**风险提示：** #4709 涉及"迁移存量 ID 以保证无人丢失角色"，属**迁移型变更**，若合入需关注升级路径；两个高危修复 PR 同日关闭，若原因是放弃而非合并，则上述容器启动与故障恢复问题在当前主干上**仍然存在**。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 可能纳入下一版本？ |
|---|---|---|
| 多平台 user id 归并为同一人（跨 channel 身份聚合） | [#4708](https://github.com/nanocoai/nanoclaw/issues/4708) | **中等偏低**。结构化程度尚不足（尚无 PR、无评论），但它与正在进行的 sender resolver 改动直接耦合，若 #4709 合入后不提供归并手段，会立刻产生"角色丢失"式的用户抱怨。属"必须先有设计答复，再谈实现"的条目。 |
| 定时任务回复发到会话顶层（`--top-level`） | PR [#4711](https://github.com/nanocoai/nanoclaw/pull/4711) | **较高**。已有完整实现、默认行为不变（opt-out 开关），变更面小，属低风险可合入候选。 |

**路线图信号：** 近期重心明显偏向 (a) 权限/身份模型的收紧与显式化，(b) 任务与会话线程的交互细节，(c) 容器镜像的自动化加固刷新。#4708 说明"多 channel 冗余接入"已成为真实部署模式，值得作为长期架构约束纳入考量。

---

## 7. 用户反馈摘要

> 说明：今日 Issues/PR **均无评论**，以下"反馈"全部来自 Issue/PR 正文中作者的自述，不含第三方观点，样本量小（主要为 glifocat、Koshkoshinsk、dtreskunov 三位作者）。

- **痛点 1 — 容器环境兼容性（dtreskunov）**：在 rootless Podman + LXC 环境中，容器必须以 root 运行才能访问宿主 bind-mount；而 Claude Code v2.1.128 在 root 下会拒绝启动。默认 Docker 配置同样以 root 运行，意味着问题并非小众环境独有。
- **痛点 2 — provider 故障体验（dtreskunov）**：失败时缺乏可预测的恢复语义（回滚/重放/回合内确认/降级），需要一套完整恢复链路而非单点补丁。
- **痛点 3 — 多通道身份割裂（glifocat）**：同一人通过 WhatsApp 与 Telegram 使用同一个 agent 时，被识别为两个 user id；作者明确认可"每 channel 一个 ID 对访问控制是正确的"，诉求是**额外的显式归并能力**，而非放宽校验。
- **痛点 4 — 定时任务回帖位置（Koshkoshinsk）**：在线程内触发的定时任务，其回复被困在创建它的线程里，希望可选发到会话顶层。属"细节打扰型"摩擦，不影响可用性。
- **满意点**：暂无正面反馈可引用（无评论、无 👍）。

---

## 8. 待处理积压

1. **[PR #2667](https://github.com/nanocoai/nanoclaw/pull/2667) 与 [PR #2666](https://github.com/nanocoai/nanoclaw/pull/2666) —— 超长静置后关闭**
   创建于 2026-06-01，直到 2026-12-19 才更新，**挂起约 6.5 个月**，今日双双 CLOSED。二者覆盖容器启动阻塞与 provider 故障恢复两项高影响能力，且有 `#2666 依赖 #2667` 的显式链式关系。**请维护者补一条关闭理由**（合并/替代/放弃），并确认若为放弃，是否已有等价替代实现；否则建议在 README/迁移说明中标注 rootless Podman 支持状态。

2. **[Issue #4707](https://github.com/nanocoai/nanoclaw/issues/4707) —— `triage/unresolved` 但已有对应 PR**
   安全加固类议题已具备 [#4709](https://github.com/nanocoai/nanoclaw/pull/4709)/[#4710](https://github.com/nanocoai/nanoclaw/pull/4710) 两条实现，但 Issue 仍处于未解决分诊状态且 0 评论。建议维护者将其与 PR 关联并在 Issue 中给出"合并计划 / 双分支策略（主分支 vs channels）"的明确答复——目前两条 PR 的并存关系（同一批 core 提交 + adapter 差异）对贡献者不够直观。

3. **[Issue #4708](https://github.com/nanocoai/nanoclaw/issues/4708) —— 尚无任何回应**
   同日新开、0 评论、0 👍、无 PR。若不在 sender resolver 收紧前给出方向性答复（哪怕是否决 + 理由），用户很可能在 #4709 合入后遭遇跨 channel 身份失效，届时反馈噪音会更大。

4. **[PR #4712](https://github.com/nanocoai/nanoclaw/pull/4712) —— 机器人自动 PR 待合入**
   由 `nanoclaw-image-refresh[bot]` 生成，属日常维护项，建议尽快合并以免加固镜像长期滞后于代码。

---

### 健康度小结

| 维度 | 观察 |
|---|---|
| 吞吐 | 6 PR / 2 Issue 更新，**合并数 0**，推进停滞 |
| 响应 | 当日新开议题 0 评论、0 反应，**缺少维护者回音** |
| 风险 | 两条高危稳定性 PR 长期静置后关闭，结局不明 |
| 正面 | 安全加固与权限模型讨论具备质量，且问题方已自带实现 PR；机器人维护链（镜像刷新）在正常运转 |

**建议动作（按优先级）：** ① 明确 #2667/#2666 关闭结论 ② 对 #4709/#4710 的分支关系与迁移方案给出评审意见 ③ 回复 #4708 的身份归并设计取舍 ④ 合并 #4711、#4712 清理队列。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报 — 2026-12-19

## 1. 今日速览

今日 NullClaw 仓库仅有 Issues 侧活动：新增/活跃 2 条（#1105、#1104），均已公开且暂无评论与点赞；PR 侧 0 条更新，无新版本发布。两条 Issue 均由同一用户 YaoAnthony 提出，且都指向"输出内容与事实/计算不一致"类问题——一条为 Excel 公式向右填充时引用错位，一条为对外文案宣称了内部备注标记为未验证的目标。整体活跃度偏低，社区参与度（评论、反应）为零，但问题性质值得关注：二者均涉及准确性保证，而非纯功能缺失。项目健康度评估：稳定但社区互动冷清，维护者需尽快认领这两条新报告。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无合并或关闭的 PR，工程推进量为零。项目在代码交付层面处于静默状态。

## 4. 社区热点

今日两条 Issue 讨论量均为 0 评论、0 👍，无实质性热点。按"新提交即最高热度"排序：

- **Issue #1105** — [The Excel formula starts using the previous result when filled to the right](https://github.com/nullclaw/nullclaw/issues/1105)（YaoAnthony，2026-12-19）
- **Issue #1104** — [The festival caption announces a target the internal note says is still unverified](https://github.com/nullclaw/nullclaw/issues/1104)（YaoAnthony，2026-12-19）

两者共同诉求：用户期待 NullClaw 在生成内容时区分"可核验"与"未核验"信息，并在公式/引用场景中保持正确语义。

## 5. Bug 与稳定性

按严重程度排列（均无 fix PR）：

**高 — 事实一致性风险**
- [#1104](https://github.com/nullclaw/nullclaw/issues/1104)：对外文案宣称已达成"十五场首演"目标，而内部备注因提供的合计数不足以验证，将同一目标标记为未完成/待核。这是"对外声明与内部证据冲突"类问题，属于可信度与合规层面的严重缺陷。**状态：已报告，无 fix PR。**

**中 — 计算/引用正确性**
- [#1105](https://github.com/nullclaw/nullclaw/issues/1105)：用户请求一张可向右、向下填充的公式，以 A 列原始日期为基准；生成的公式使用了 `A2`，导致从 B2 移到 C2 时引用被相对偏移成 B2。按用户示例，C2 应为 2028-03-30。**状态：已报告，无 fix PR。**

无崩溃、无回归报告。

## 6. 功能请求与路线图信号

今日无明确的功能请求型 Issue，但两条报告隐含两个方向的需求，可作为路线图信号：

1. **公式生成中的锚定/绝对引用意识**：在"向右填充仍指向 A 列"的意图下应生成 `$A2` 之类锚定引用（#1105）。属于小范围修复，不构成新功能。
2. **输出内容前的可验证性校验**：对外文案应受内部证据约束，未验证项不得以完成态呈现（#1104）。属于产品级护栏，可能需要独立设计。

两条均无对应 PR，无法据此判断是否会进入下一版本。

## 7. 用户反馈摘要

反馈全部来自同一用户 YaoAnthony，集中于两个使用场景：

- **表格/办公自动化场景**：#1105 中用户希望一次生成可重复填充的日期公式（基于 A 列原始日期），结果得到会随位置漂移的相对引用，产出值与预期（2028-03-30）不符——不满意点在引用语义的稳定性。
- **对外沟通 + 内部审核双轨场景**：#1104 中用户同时索要公开文案与内部核查记录，文案给出的完成态与内部备注的"无法由所提供合计数验证"直接矛盾——不满意点在信息一致性与证据链。

无满意类正面反馈，无评论区补充信息（两 Issue 均 0 评论）。

## 8. 待处理积压

- **#1104**（[链接](https://github.com/nullclaw/nullclaw/issues/1104)）：创建于 2026-12-19，当日新开，尚无维护者回应。虽非长期积压，但因涉及对外声明与内部证据冲突，建议优先认领。
- **#1105**（[链接](https://github.com/nullclaw/nullclaw/issues/1105)）：创建于 2026-12-19，当日新开，尚无维护者回应。修复面较窄，适合快速处理。

注：本次数据未包含任何长期未响应（超期）的 Issue 或 PR，PR 队列为空，故不存在 PR 侧积压。维护者当前需关注的是这两条新 Issue 的首次响应时间与是否给出修复计划。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 — 2026-12-19

## 1. 今日速览

今日项目活跃度**低**。过去 24 小时内无 Issues 更新（新开/活跃 0，关闭 0），无新版本发布，仅 1 条 PR 有活动（PR #1181，更新时间 2026-12-19，仍为 OPEN，待合并 1、已合并/关闭 0）。整体无代码合并推进，项目今日处于维护观察状态。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日无已合并或已关闭的 PR，项目无实质性代码合并推进。

唯一活动 PR 仍处于待合并状态：

- **PR #1181 [OPEN] fix(cowork): hide OpenClaw main agent sessions from session list**（作者 Noodles006，创建 2026-04-01，更新 2026-12-19）
  - 链接：netease-youdao/LobsterAI PR #1181
  - 摘要要点（基于提供的摘要片段）：OpenClaw 主智能体会话（内部用于 heartbeat/cron 路由）此前以硬编码的 `[OpenClaw]` 标题创建，并出现在面向用户的 Cowork 会话列表中，造成用户困惑；本 PR 新增 `hidden` 列……（摘要截断，后续细节未提供）。
  - 状态：未合并，今日无合并/关闭进展。

## 4. 社区热点

今日无评论数据可供排序。

- 参考条目：PR #1181（👍 0，评论数数据缺失/undefined），为今日唯一有更新的条目，但无社区讨论热度可分析。
- 链接：netease-youdao/LobsterAI PR #1181

今日无 Issues 更新，无法评估讨论活跃度或反应最多的内容。

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归问题（Issues 更新 0 条）。

需注意：PR #1181 属于对既有行为问题的修复（OpenClaw 主智能体会话意外暴露于用户界面），其摘要描述了用户困惑的现象，属于产品可用性问题而非崩溃/稳定性问题。该修复当前**已有 fix PR 但尚未合并**，问题在合并前仍可能存在。

- 链接：netease-youdao/LobsterAI PR #1181

## 6. 功能请求与路线图信号

今日无用户新提出的功能需求（Issues 更新 0 条）。

唯一路线图相关信号来自 PR #1181：Cowork 会话列表引入 `hidden` 机制以过滤内部会话（OpenClaw 主智能体）。若合并，可能为后续对其他内部/系统会话的隐藏过滤提供基础能力。此为基于 PR 摘要的推断，尚无其他 PR 或 Issue 佐证其是否纳入下一版本；且该 PR 自 2026-04-01 创建后长期未合并。

## 7. 用户反馈摘要

今日无 Issues 评论可供提炼，用户痛点、使用场景与满意度反馈数据缺失。

仅能从 PR #1181 摘要间接获取一点用户影响信息：Cowork 会话列表中混入 `[OpenClaw]` 内部会话会导致用户困惑。除此之外无可引用的用户反馈。

## 8. 待处理积压

维护者需重点关注长期未合并的 PR：

- **PR #1181 [OPEN]**：创建于 2026-04-01，截至 2026-12-19 已开放约 8.5 个月仍为待合并状态（今日有更新）。
  - 链接：netease-youdao/LobsterAI PR #1181
  - 风险提示：该 PR 修复的是用户可见的会话列表混淆问题，长期搁置意味着问题持续存在；且长时间未合并可能与其他 Cowork 会话相关改动产生合并冲突。

今日无 Issues 积压可评估（Issues 更新 0 条）。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 — 2026-12-19

## 1. 今日速览

今日 Moltis 处于**高强度的 iOS 端集中交付期**：过去 24 小时共 5 条 PR 更新，其中 4 条已合并/关闭、1 条待合并，Issues 侧零更新、零评论，整体活跃度集中在单一维护者（penso）身上。工作重心明显偏向 iOS 客户端（Connect 界面重设计、TestFlight 发布流水线、iOS 26 助手 UI 重设计 + DigitalOcean 一键部署），同时有一条安全加固 PR 落地。无新版本发布。总体判断：**推进速度快、但社区参与度极低**，Issues 与 PR 评论数均为空值，缺乏外部讨论信号。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日关闭的 4 条 PR 构成三条清晰主线：

**主线一：iOS 客户端体验重构（已合并/关闭）**
- **PR #1403** [CLOSED] `feat(ios): add TestFlight 上传流水线与 App Store 合规元数据` — 新增 iOS TestFlight 自动化归档、签名、上传、发布说明生成，以及外部测试组 Beta App Review 分发；同时修复 App Store Connect 要求的打包元数据问题。这条打通了 iOS 从「能构建」到「能对外分发」的关键一环。[→ moltis-org/moltis PR #1403](https://github.com/moltis-org/moltis/pull/1403)
- **PR #1402** [CLOSED] `feat(ios): 重设计助手 UI 并新增 DigitalOcean 云部署` — 围绕「iOS 26-ready 个人助手体验」重做导航壳与设计系统（含 iOS 18 完整降级），并提供端到端 DigitalOcean VM 部署与**无需桌面端的零屏幕引导（zero-desktop onboarding）**。[→ moltis-org/moltis PR #1402](https://github.com/moltis-org/moltis/pull/1402)

**主线二：桌面端本地知识库（已合并/关闭）**
- **PR #1399** [CLOSED] `feat(desktop): 本地 Knowledge 库与经审核的聊天捕获` — 将 Moonbase 嵌入 Moltis Desktop，提供本地 Markdown 知识库、Library、Journal、Workspace、反向链接与搜索，并明确**与 gateway Memory 保持隔离**；另加可编辑的聊天捕获（单条回复 / 完整已加载会话）。[→ moltis-org/moltis PR #1399](https://github.com/moltis-org/moltis/pull/1399)

**主线三：安全边界加固（已合并/关闭）**
- **PR #1341** [CLOSED] `fix(security): 加固 process、mcp、hooks 中未沙箱化的宿主执行路径` — 修补三处曾绕过 exec-approval 与沙箱边界的宿主执行面：`process` 工具宿主审批门控（`moltis-tools`、`moltis-gateway`）中接入 `ApprovalManager` 等。该 PR 自 2026-12-07 创建，历时 12 天于 12-18 更新后关闭。[→ moltis-org/moltis PR #1341](https://github.com/moltis-org/moltis/pull/1341)

**在途 1 条**
- **PR #1404** [OPEN] `feat(ios): 以 Sheprd 风格极简 hero + 即时近场邻近卡片重设计 Connect 界面` — 参考 Sheprd 极简引导与 AirPods 式邻近卡片（`DemoOffer` + `ProximityCard` + `PairView`），修复标题栏裁切、移除首次启动杂物、突出近场发现。[→ moltis-org/moltis PR #1404](https://github.com/moltis-org/moltis/pull/1404)

**净进展评估**：单日关闭 4 条 PR，覆盖 iOS 分发链路、iOS 助手 UI/云部署、桌面知识库、安全加固四个方向，属于**高密度推进日**；但功能面扩张明显快于社区验证速度。

## 4. 社区热点

今日 **Issues 讨论为 0**，5 条 PR 的评论数与点赞数均未记录（摘要显示 `undefined` / `👍: 0`），**不存在实质社区讨论热点**。

值得注意的趋势信号来自 PR 内部描述：
- 多个 iOS PR 明确以「Sheprd」为设计/流水线参照物（#1404 的界面范式、#1403 的 TestFlight 流水线），说明项目正在**对标同类产品做快速交互与发布能力补齐**，这是一种产品化提速信号，但也意味着当前设计决策完全由维护者驱动，缺少外部反馈校准。
- 唯一有跨日生命周期的条目是 **#1341 安全 PR（12-07 → 12-18）**，反映安全修复的评审/合并周期显著长于功能 PR。[→ PR #1341](https://github.com/moltis-org/moltis/pull/1341)

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归类 Issue（Issues 更新 0 条）。数据中仅有一条已修复的稳定性/安全性问题：

| 严重程度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高（安全） | `process` 工具、MCP、hooks 三处宿主执行路径可绕过 exec-approval 与沙箱边界 | 已关闭 | [PR #1341](https://github.com/moltis-org/moltis/pull/1341) |

此外，PR #1404 摘要提及「修复 header clipping（标题栏裁切）」与「移除首次启动杂物」，属 UI 层面的既有缺陷修复，但尚在评审中、未合入。[→ PR #1404](https://github.com/moltis-org/moltis/pull/1404)

## 6. 功能请求与路线图信号

今日无用户提交的功能请求 Issue。路线图信号只能从已合入 PR 反推，判断下一版本可能延续的方向：

1. **iOS 优先 + 移动端自助部署**：#1402 的零屏幕引导（zero-desktop onboarding）与 #1403 的 TestFlight 外测分发，组合起来指向「iOS 内完成部署并对外 Beta」的完整闭环，很可能成为下一版本的对外交付形态。[PR #1402](https://github.com/moltis-org/moltis/pull/1402) · [PR #1403](https://github.com/moltis-org/moltis/pull/1403)
2. **邻近设备即时配对**：#1404 引入 AirPods 式 proximity card，暗示后续可能有近场设备发现/配对的更多能力，但仍在 OPEN 状态。[PR #1404](https://github.com/moltis-org/moltis/pull/1404)
3. **本地优先的个人知识管理**：#1399 将 Markdown 知识库与 gateway Memory 刻意隔离，体现出「本地可控记忆 vs. 助手记忆」的双轨设计取向，后续可能围绕检索、反向链接扩展。[PR #1399](https://github.com/moltis-org/moltis/pull/1399)
4. **安全审批面收敛**：#1341 补齐三处宿主执行审批，后续可能对其他未覆盖的执行入口做同类审计。[PR #1341](https://github.com/moltis-org/moltis/pull/1341)

## 7. 用户反馈摘要

今日无 Issues 评论数据，**无法提炼真实用户痛点、使用场景或满意度信号**。

从 PR 描述可间接观察到的产品取向（属维护者判断，非用户反馈）：
- 首次启动体验被认为「杂物过多」（#1404 提及 removing first-launch clutter），说明此前 iOS 首个界面存在信息密度问题；
- 桌面端知识库强调「与 gateway Memory 分离」（#1399），暗示用户对数据边界/本地可控性有预期；
- 宿主执行路径此前缺少审批门控（#1341），属于会影响信任度的设计缺口。

## 8. 待处理积压

- **PR #1404**（OPEN，2026-12-19 创建并更新）：Connect 界面重设计，为今日唯一在途项。虽为当日新开，但它处于 iOS 体验改造主干道上，且 #1402/#1403 已先行关闭，建议优先评审以保持 iOS 交付链路线性推进。[→ PR #1404](https://github.com/moltis-org/moltis/pull/1404)
- **PR #1341**（12-07 创建 → 12-18 更新，已关闭）：安全类修复耗时 12 天才关闭，提示安全 PR 的评审吞吐存在瓶颈；虽已关闭，建议复查同期是否还有其他绕过审批/沙箱的执行面未纳入本次范围。[→ PR #1341](https://github.com/moltis-org/moltis/pull/1341)
- **结构性风险提示**：今日 5 条 PR 全部由同一作者（penso）提交，Issues 0 条、评论数缺失、点赞 0，**社区参与度接近零**。对开源项目健康度而言，这是比单个积压条目更需要关注的信号——建议通过 TestFlight 外测（#1403 已具备能力）和发布说明主动引导外部反馈，将用户输入引入 Issue 流。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-19）

## 1. 今日速览

今日 CoPaw 仓库保持高强度活跃：24 小时内 15 条 Issue 更新（13 条新开/活跃，2 条关闭）、22 条 PR 更新（10 条待合并，12 条已合并/关闭），无新版本发布。活动重心明确集中在 **Console 前端体验（Web 界面体验/流式渲染）** 与 **运行时稳定性（记忆与检索模型选择器无限重载、进程内启动竞态）** 两条线。值得警惕的是，大量 Bug 报告集中在 v2.3.1 稳定版上（模型选择器狂闪、移动端 Relay 503、WeChat 插件轮询风暴），其中 ReMeLight 模型选择器环询问题已有两个候选修复 PR 在评审中。另有三条来自同一用户（YaoAnthony）的**智能体安全/幻觉类行为报告**（越权读取聊天记录、清理时误删项目目录、编造不存在的志愿者时段），属高优先级信任风险的早期信号。整体判断：**活跃度极高，但 v2.3.1 的稳定性与信任风险构成短期健康度压力点**。

## 2. 版本发布

无新版本发布（24 小时内 0 个 Release）。当前社区问题反馈主要锚定在 v2.3.1 / v2.3.1b3 与 v2.3.0.post1，提示下一个补丁版本需求迫切。

## 3. 项目进展

今日已合并/关闭的 12 条 PR 以 UI 修复与外围清理为主：

| PR | 内容 | 链接 |
|---|---|---|
| #9372 [CLOSED] | 修复 ReMeLight 记忆模型选择器模型选择不稳定（对应 #9256、#9331） | https://github.com/agentscope-ai/CoPaw/pull/9372 |
| #9296 [CLOSED] | Console 发送消息后立即清空输入框并消费持久化草稿（对应 #9293） | https://github.com/agentscope-ai/CoPaw/pull/9296 |
| #8846 [CLOSED] | 文档补充 `/envs` API 的 merge / replace / reset 语义（首次贡献者） | https://github.com/agentscope-ai/CoPaw/pull/8846 |
| #4180 / #4179 / #4178 / #4177 [CLOSED] | 同批清理的陈旧 PR：MD5→SHA-256、阻塞文件操作异步化、Console 本地音频支持、`tag_parser.py` 测试补强 | https://github.com/agentscope-ai/CoPaw/pull/4180 |

**推进评估**：今日净推进集中在"输入黏滞"和"记忆检索配置页抖动"两个用户可见度极高的 Console 问题；#8846 修正了一个**具有破坏性的文档缺失**——`PUT /envs` 会整体替换存储集合，仅提交单个 key 会导致其他配置丢失，属于会实际伤到用户的操作语义。同时 4 条自 2026-05 起悬挂的 soliman10 贡献 PR 被打包关闭，说明维护者在做积压清理，但也意味着这些改进（SHA-256 哈希替换等安全相关项）未进入代码库。整体向前迈进的幅度：**中等偏正面，主要提升可用性，未触及核心代理执行正确性**。

## 4. 社区热点

**讨论最热的 Issue：**
- **#9295**（4 评论，Bug）长会话上下文无界增长：https://github.com/agentscope-ai/CoPaw/issues/9295
  报告方称一个 42 条消息的会话累积到 **3.49M prompt tokens**（为 262K 模型窗口的 13 倍），连续 68 次请求失败（首 token 120s 超时）。核心是三个叠加的上下文记账缺陷，且 CJK 密集上下文下 compact 触发判据低估 5–7 倍，从而使 #7965 的媒体回收永远不触发。这是今日**技术分量最重的问题**。

**评论活跃度次高：**
- **#9373**（2 评论）技能库列表排序按钮：https://github.com/agentscope-ai/CoPaw/issues/9373
- **#9256**（2 评论）记忆模型选择器每 ~100ms 轮询 `/api/models` 与 `/api/models/active`：https://github.com/agentscope-ai/CoPaw/issues/9256
- **#9367**（2 评论，已关闭）对标 OCTOP 的三栏 Web 布局：https://github.com/agentscope-ai/CoPaw/issues/9367

**诉求分析**：热点高度一致地指向**"可感性能与可理解性"**——上下文预算对用户不可见导致灾难性可用性失效（#9295）、后台轮询不透明（#9256）、海量技能无法整理（#9373）。用户不再只报功能缺失，而是在质疑**内部资源账目是否可靠**。

**PR 侧**：所有展示的 PR 👍 计数均为 0、评论数缺失，说明评审热度主要体现为提交密度而非公开讨论；#9343 与 #9372 互为竞品修复（作者自述"只需其一"），需维护者做取舍。

## 5. Bug 与稳定性

按严重程度排序：

**P0 — 上下文/会话不可用**
- **#9295** 长会话上下文无界增长、3.49M token、连续 68 次请求失败（Open，更新 12-19，4 评论）。**尚无 fix PR**；且报告明确指出 v2.3.0.post1 已含 #7965 修复仍无法解决。链接：https://github.com/agentscope-ai/CoPaw/issues/9295

**P1 — 远程/移动端能力完全不可用**
- **#9366** v2.3.1 "Add to phone" 二维码流程 403 "Invalid request origin"（Platform 内嵌 Console 下 `_same_origin` 拒绝），且 Relay WS 循环 503。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9366
- **#9362** 远程访问 Relay WSS 握手在认证通过后持续 503 UNAVAILABLE（Desktop 2.3.1 / Windows 10）。Open，12-18 提交。链接：https://github.com/agentscope-ai/CoPaw/issues/9362
  → 两条独立报告指向**同一 Relay 链路 503 故障**，可信度高，建议合并排查。

**P1 — 会话被永久卡死**
- **#9377** 会话级模型覆盖（`meta.runtime_context.model`）被视为严格覆盖，provider 失效后会话即"变砖"，必须在 Console 手动重选模型。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9377

**P2 — 界面抖动与轮询风暴**
- **#9378** 运行配置 > 记忆与检索 > 模型选项列表狂闪（docker 最新版 2.3.1，Chrome 158，日志大量循环告警）。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9378
- **#9256** ReMeLight 模型选择器环询 `/api/models` + `/api/models/active`，永不加载完成。**已有候选 fix PR：#9343（Open）与 #9372（Closed）**。链接：https://github.com/agentscope-ai/CoPaw/issues/9256
  → #9378 与 #9256 症状高度同源，疑似同一根因。

**P2 — 通道插件资源耗尽**
- **#9368** wechat channel plugin 0.1.2：`getupdates` errcode=-14（session timeout）引发轮询紧循环，**每实例约 25 req/s**，刷爆日志且永不触发二维码重新认证。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9368

**P2 — 决策压缩从未生效**
- **#9376**（已关闭，标记 Close-and-review-later）`decision_compact_config` 开启后从未产生有效折叠（每次 `changed=False` 回落普通压缩），根因定位为 ReMe 提问措辞让决策模型对被取代证据仍答 keep。链接：https://github.com/agentscope-ai/CoPaw/issues/9376
  → 与 #9295 属同一"压缩/回收链路失效"主题，两者叠加说明**上下文治理层整体可信度不足**。

**P1（信任/安全）— 智能体越界与幻觉**
- **#9364** QwenPaw 在回答"磁盘可清理什么"时，越出项目范围读取已保存的聊天消息。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9364
- **#9363** 清理小 Python 项目时**未检查目录内容即删除文件夹**，README、源码、测试一并丢失，无 Git 仓库也无备份。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9363
- **#9365** 九封家长群提醒信中均宣称"即将有多个志愿者时段"，而用户消息与文件中均无此信息。Open。链接：https://github.com/agentscope-ai/CoPaw/issues/9365
  → 三条均无 fix PR。破坏性文件操作缺少确认/检查、以及无依据事实生成，是代理产品的信任底线问题，建议提级。

## 6. 功能请求与路线图信号

| Issue | 诉求 | 关联 PR / 纳入可能性 |
|---|---|---|
| #9374 | Console 流式回复可选"平滑（节奏化）文字呈现"，当前按 chunk 成片吐字、一次 1–2 行，观感抖动 | 纯前端，改动面小，**高可能进入下一个小版本** https://github.com/agentscope-ai/CoPaw/issues/9374 |
| #9375 | 流式回复时底部跟随滚动改为缓动（现每行长即跳约 24px 整行高） | 与 #9374 同作者、同场景，**建议打包实现** https://github.com/agentscope-ai/CoPaw/issues/9375 |
| #9373 | 技能库数据列表增加排序按钮（技能量大时无法整理） | 需同时改 Core/Backend 与 Console，**可能性中高** https://github.com/agentscope-ai/CoPaw/issues/9373 |
| #9367 | 可选三栏布局（参考 OCTOP：左功能菜单 / 中对话列表 / 右对话详情） | 今日新开即刻关闭（Close-and-review-later 倾向），**短期可能性低**，但反映 Web 端信息架构不满 https://github.com/agentscope-ai/CoPaw/issues/9367 |

**已有 PR 的路线图信号**（尚未合并，可供下版本判断）：
- #9207（XXXL，Open）Console 后台任务完整生命周期：把模块级 `_bg_tasks` 字典升级为具备归属、持久化与生命周期的任务对象。https://github.com/agentscope-ai/CoPaw/pull/9207
- #8472（XXXL，Open）记忆检索新增 reranker 模型中心 + 服务测试 + 多查询精度历史 + 自动校验。https://github.com/agentscope-ai/CoPaw/pull/8472
- #8628（M，Open）聊天响应增加模型回退元数据（4 个字段 + fallback 事件），让"静默切换模型"可见——**直接呼应 #9295 式"账目不可见"痛点**。https://github.com/agentscope-ai/CoPaw/pull/8628
- #8476（L，Open）cron Job 级 `thinking_level` / `thinking_budget` 推理控制。https://github.com/agentscope-ai/CoPaw/pull/8476
- #8770（XL，Open）运行时后台启动未完成前拒绝会话（原 #8746，曾出现会话以半投影 workspace 启动后挂死）。https://github.com/agentscope-ai/CoPaw/pull/8770

## 7. 用户反馈摘要

**高频痛点（按出现频次）**
1. **上下文/压缩机制不可信**：#9295（3.49M token、68 次失败）与 #9376（决策压缩 changed=False 从未生效）共同说明——用户能观测到问题，但无法从产品侧看到预算与压缩真实动作。
2. **记忆与检索配置页不可用**：#9378（列表狂闪）+ #9256（环询 `/api/models`）+ 两个竞争修复 PR（#9343 / #9372）。用户普遍使用 **Docker / pip 部署的 2.3.1**，非源码构建。
3. **移动端与远程访问断链**：#9366、#9362 均归到 Relay 503 与 origin 校验，用户侧表现为"平台暂时无法完成连接请求 / 本地节点离线"。
4. **配置文档会致数据丢失**：#8846 揭示 `PUT /envs` 为整集替换，用户若按旧文档只提交单个 key 将静默丢失其余环境变量。
5. **错误提示与使用体验**：#9378 用户明确抱怨"反馈问题还要填一大堆内容，还都得是英文"——**反馈流程的门槛本身已成摩擦项**；#9367 抱怨"现在 web 界面太难用了"。

**正向信号**：用户愿意提供高质量复现材料（实测 token 数、请求失败次数、日志时间戳、协议验证细节、`meta.runtime_context.model` 内部路径），并主动提出可验证的替代方案（#9376 给出 /v1/systemone 三轮真实调用证据；#9372 与 #9343 分别给出互斥实现），说明社区参与深度较高。

**安全与信任反馈**：#9363/#9364/#9365 三条来自同一用户的报告，刻画了真实使用场景（近满盘媒体服务器清理、小型 Python 项目清理、家长群志愿者小时数提醒信）下的**越界访问、无确认破坏性删除、无依据生成内容**三类风险。

## 8. 待处理积压

以下为长期未合并/需维护者决断的重要条目：

| 条目 | 已挂起时长 | 状态 | 备注 |
|---|---|---|---|
| #8472 reranker 模型中心（XXXL） | 自 2026-10-28，约 7 周 | Open / Under Review | 体量极大，需拆分评审 https://github.com/agentscope-ai/CoPaw/pull/8472 |
| #8476 Job 级 `thinking_level`（L） | 自 2026-10-28，约 7 周 | Open | Close #8439，仍待推进 https://github.com/agentscope-ai/CoPaw/pull/8476 |
| #8628 模型回退元数据（M） | 自 2026-11-08，约 6 周 | Open | 直击"静默切模型"不可见问题 https://github.com/agentscope-ai/CoPaw/pull/8628 |
| #8770 启动完成前拒绝对话（XL） | 自 2026-11-16，约 5 周 | Open | 对应真实挂死问题 #8746 https://github.com/agentscope-ai/CoPaw/pull/8770 |
| #9207 Console 后台任务生命周期（XXXL） | 自 2026-12-11 | Open / Under Review | 结构性改动，需明确评审排期 https://github.com/agentscope-ai/CoPaw/pull/9207 |
| #9343 记忆选择器重载修复（XS） | 自 2026-12-18 | Open | 与已关闭的 #9372 互斥，**需钦定其一**，否则 #9256/#9378 修复路径悬空 https://github.com/agentscope-ai/CoPaw/pull/9343 |
| #9295 上下文无界增长（P0） | 自 2026-12-15 | Open | **4 天无 fix PR 迹象**，今日最需响应的条目 https://github.com/agentscope-ai/CoPaw/issues/9295 |
| #9362 Relay 503 | 自 2026-12-18 | Open | 与 #9366 同源，建议合并为一个跟踪项 https://github.com/agentscope-ai/CoPaw/issues/9362 |

**维护者行动建议**：(1) 在 #9343 与 #9372 间做取舍并推进 #9256/#9378 关闭；(2) 为 #9295 指派 owner，并评估是否需要在下一补丁版本前临时加上下文硬上限保护；(3) 合并 #9362/#9366 两条 Relay 503 报告统一排查；(4) 对 #9363/#9364/#9365 三条破坏性操作与幻觉报告明确的产品回复策略；(5) 4 条 2026-05 的 soliman10 PR 已关闭，其中 SHA-256 替换 MD5（#4180）是否另行重开需给出结论。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 — 2026-12-19

> 数据来源：zeroclaw-labs/zeroclaw GitHub 活动（过去 24 小时）

## 1. 今日速览

过去 24 小时项目保持高强度活跃：47 条 Issue 更新（新开/活跃 17、关闭 30）、50 条 PR 更新（待合并 47、已合并/关闭 3），无新版本发布。关闭量显著高于新开量（30:17），说明维护者在集中清理存量问题，其中包含 S0 级数据丢失缺陷 #13377、S1 级运行时缺陷 #11866 等关键修复。PR 侧仍以「Goal V1」系列堆叠式提案（#11879–#11889 等 12 篇）为绝对主体，全部处于 Draft/OPEN 状态，短期内落地概率有限。安全与凭据治理（scoped credential、write-only 凭据管理、隔离构建执行器）是当前 RFC 讨论的核心主线。整体评估：**活跃度高、收敛性强，但新功能交付仍受阻于大型堆叠 PR 的评审瓶颈。**

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日 PR 合并/关闭仅 3 条（未提供明细），实质推进主要体现在 **Issue 关闭侧**——多个 S1/S2 缺陷已关闭：

- **#13377（S0 数据丢失，已关闭）** Qdrant 记忆后端更新时先删旧记录再写新记录，写入失败即导致数据丢失。[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/13377)
- **#11866（S1 工作流阻塞，已关闭）** loop detector 在执行后才记录调用，`Block` 结果无法阻止重复派发，且丢失部分任务收尾信息。[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11866)
- **#11420（S2，已关闭）** SQLite 会话后端每轮重写 transcript，导致每条消息的 `created_at` 被统一覆盖，逐消息时间戳丢失。[链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11420)
- 此外 **#13305**（Forgejo 通道静默丢弃 PR 评论中的 mention）、**#13172**（`migrate openclaw` 将记忆导入到用户 agent 无法读取的 `default` agent）、**#13152**（V2 配置使用 `[channels_config]` 拼写在迁移时丢失全部通道）、**#13119**、**#12021** 均已关闭。

综合判断：项目在**稳定性收敛上向前迈进了实质性一步**，尤其补齐了记忆后端与运行时的数据安全短板；但功能侧（Goal 模式）尚停留在草案阶段。

## 4. 社区热点

| 排名 | 条目 | 评论 | 链接 |
|---|---|---|---|
| 1 | #12422 RFC: Scoped use of operator-managed outbound credentials（OPEN） | 27 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) |
| 2 | #11420 SQLite 会话 `created_at` 被重写（已关闭） | 10 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) |
| 3 | #12373 Write-only WebUI 凭据管理与 scoped secret references（OPEN） | 8 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) |
| 4 | #12690 RFC: Remote Files 工具 + 原生主机集成与 scoped credential grants（OPEN） | 7 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) |
| 5 | #5607 cron 任务确定性前置条件门（OPEN，P2/accepted/risk:high） | 7 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) |
| 6 | #7065 `zeroclaw eval` 评测框架（OPEN，P2/accepted/parking-lot） | 6 | [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/7065) |

**诉求分析**：#12422 与 #12373、#12690 构成同一诉求簇，均由 CastelloBrancoTecnologia 提出，核心是**让运维在"不向 agent 暴露底层凭据值"的前提下授权其访问外部服务**——即 agent 权限最小化与可审计的凭据代理。这正是个人 AI 助手进入企业/多服务场景的必要前提。#12373 的描述中给出了明确依赖图（secret 后端与目录 → scoped 凭据授权 → 工具权限 UI 及服务端强制契约），说明社区已从零散议题走向**分阶段实施路线**。

反应数整体偏低（仅 #11913 有 1 个 👍），提示讨论集中在少数核心贡献者之间，广泛社区共鸣尚未形成。

## 5. Bug 与稳定性

**今日关闭（按严重度）**

| 严重度 | Issue | 问题 | 状态 |
|---|---|---|---|
| S0 | [#13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377) | Qdrant 记忆更新先删后写，写失败丢数据 | 已关闭 |
| S1 | [#11866](https://github.com/zeroclaw-labs/zeroclaw/issues/11866) | loop detector 无法阻止重复执行，丢失收尾 | 已关闭 |
| S2 | [#11420](https://github.com/zeroclaw-labs/zeroclaw/issues/11420) | SQLite 会话时间戳被批量覆盖 | 已关闭 |
| S2 | [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo 通道静默丢弃 PR 评论 mention | 已关闭 |
| S2 | [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172) | `migrate openclaw` 记忆导入到错误的 agent 作用域 | 已关闭 |
| S2 | [#13152](https://github.com/zeroclaw-labs/zeroclaw/issues/13152) | `[channels_config]` 拼写下迁移丢失通道配置 | 已关闭 |
| S2 | [#13119](https://github.com/zeroclaw-labs/zeroclaw/issues/13119) | 通道 history_crumb 标记与实际状态不一致 | 已关闭 |
| S3 | [#12021](https://github.com/zeroclaw-labs/zeroclaw/issues/12021) | WebUI 保存后"未保存更改"提示残留 | 已关闭 |

**仍在开放的高风险缺陷**

- **S1（工作流阻塞） [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608)**：Telegram 监听器可因单个黑洞 HTTP 请求永久卡死；运行时 HTTP 客户端无请求超时，`listener_health` 能检测异常但**没有任何恢复路径**。这是今日开放问题中最需优先处理的一条。
- **安全 [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913)**：`register_telegram_bot_commands` 发送 `setMyCommands` 时**不带 `scope` 字段**，命令菜单暴露给所有用户，缺少可信用户范围限制。
- **P1 [#9940](https://github.com/9940) / [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940)**：turn-context 引导 agent 使用无法解析的 cron 投递通道，且投递默认值重复同一错误。
- **S2 [#12492](https://github.com/zeroclaw-labs/zeroclaw/issues/12492)**：Web Dashboard 聊天忽略运行时 profile 的 thinking 设置，`native_thinking = true` 时也从不发送原生 thinking 配置。

> 注：数据未提供各 Issue 是否已有对应 fix PR 的直接标注，上述关闭项表明修复已合入；开放项未见关联修复 PR 信息。

## 6. 功能请求与路线图信号

**高概率进入下一版本（已有分阶段实施计划）**
- **凭据与权限治理簇**：#12422（scoped 出站凭据）、#12373（write-only WebUI 凭据管理 + scoped secret 引用）、#12690（Remote Files 工具 + scoped credential grants）。三者共享"secret 后端/目录 → scoped 授权 → 工具权限 UI 与服务端强制契约"的基础层，且由同一作者持续推进，是当前最清晰的落地路径。

**已 accepted 但存在阻塞/搁置信号**
- **#5607** cron 确定性前置条件门（`status:accepted`，但 `risk:high`）：用便宜的本地命令做 pre-hook，退出码 0 才继续，可扩展到 SOP/事件触发。
- **#7065** `zeroclaw eval` 评测框架（`status:accepted`，但位于 `status:parking-lot`）：`zeroclaw eval` 支持确定性 replay 与 live 两种模式、可插拔 grader、LLM-as-judge。文档明确指出 ZeroClaw 目前**没有内置的 agent 评估方式**，这是质量闭环的关键缺口。

**架构演进**
- **#10546** 将 cron 从 `zeroclaw-runtime` 抽离为独立 `zeroclaw-cron` crate，并废止 ADR-016 的过渡性例外——属 `type:refactor` + `risk:high`，牵涉面广。
- **#12494** RFC: per-agent 隔离开发构建执行器，针对 agent 在 build/test/package restore/source generator 中执行不可信代码的安全风险。

**PR 侧信号**：`Goal V1` 系列 12 篇提案（配置与命令语法、执行 epoch 监督、生命周期记账、ask_user 暂停、目标编辑与暂停启动、工具配对与前台子执行栅栏、实时策略切换栅栏、RPC/ZeroCode 暴露、本地化状态与记账合计、跨界面一致性测试、文档）呈**链式堆叠依赖**，且多数为 Draft、`size:XL`。其中 #11881 标注 `needs-author-action`。此外 **#13517** 新增 MartLLM 内置 OpenAI 兼容 provider（`size:S`，2026-12-19 新开），是今日唯一新增的小体积功能 PR，合入可能性相对最高。

## 7. 用户反馈摘要

- **凭据安全的强诉求**：用户不希望把凭据值暴露给 agent 本身，而是要求"运维授权、agent 按别名/相对路径引用"的模式（#12422、#12690）。这反映出真实使用者正试图把 ZeroClaw 部署在**多服务、需审计授权的生产环境**中。
- **数据完整性的真实痛点**：记忆后端与迁移路径出现多起数据丢失/错位（Qdrant 先删后写、`migrate openclaw` 作用域错误、SQLite 时间戳覆盖），说明**持久化层与迁移工具是企业采用前的信任门槛**，这些问题的集中关闭对用户信心是正向信号。
- **配置与迁移的破坏性体验**：`[channels_config]` 拼写在配置迁移中静默丢失全部通道配置，这类"无声失败"最令用户不满——用户期望迁移失败时有明确报错而非静默降级。
- **通道可靠性**：Telegram 监听器无超时导致永久卡死、Forgejo mention 静默丢弃，均属"静默失效"类问题（#11608、#13305），用户需要的是可检测且能自动恢复。
- **Web 侧体验细节**：Dashboard 聊天不遵循 thinking 配置（#12492）、保存状态提示残留（#12021），影响用户对配置生效与否的信任。
- **评测能力缺失的自觉**：#7065 明确指出项目没有内置评估手段，属于贡献者对自身工程闭环的反思，而非终端用户投诉。

## 8. 待处理积压

**长期挂起的 P1/P2 议题（创建时间距今久，仍在更新但未落地）**

| Issue | 创建日 | 标签 | 备注 |
|---|---|---|---|
| [#5607](https://github.com/zeroclaw-labs/zeroclaw/issues/5607) cron 前置条件门 | 2026-04-10 | P2 / accepted / risk:high | 挂起超 8 个月 |
| [#7065](https://github.com/zeroclaw-labs/zeroclaw/issues/7065) `zeroclaw eval` | 2026-06-01 | P2 / accepted / parking-lot | 显式搁置 |
| [#9940](https://github.com/zeroclaw-labs/zeroclaw/issues/9940) cron 投递通道不可解析 | 2026-08-12 | P1 / accepted | P1 却已挂起 4 个月 |
| [#10546](https://github.com/zeroclaw-labs/zeroclaw/issues/10546) 抽离 `zeroclaw-cron` crate | 2026-09-02 | P2 / in-progress / risk:high | — |
| [#11608](https://github.com/zeroclaw-labs/zeroclaw/issues/11608) Telegram 监听器卡死 | 2026-10-07 | P1 | S1，无恢复路径 |
| [#11913](https://github.com/zeroclaw-labs/zeroclaw/issues/11913) Telegram 命令菜单越权暴露 | 2026-10-20 | security | 安全项，已 2 个月 |

**PR 侧积压提醒**
- **Goal V1 堆叠链**（#11879、#11882、#11881、#11885、#11886、#11887、#11888、#11889 等）自 2026-10-19 起已挂起两个月，均为 Draft/`size:XL` 且相互依赖，其中 #11881 带 `needs-author-action`。**建议维护者明确拆分合并策略或给出阶段性落点**，否则该系列将持续占用评审带宽而无法产出可用功能。
- **#12518**（工具 shell / `status:blocked`）请求维护者将正式 assignee 设为贡献者账号，因为 GitHub 当前拒绝该贡献者账号更新 assignee 权限——属需要维护者例行操作即可解除的阻塞，宜尽快处理。

---

*数据说明：本报告中"今日 PR 合并/关闭 3 条"未提供具体 PR 明细，故项目进展以已关闭 Issue 为证据链；PR 评论数在本批数据中为 `undefined`，热点排名以 Issue 评论数为依据。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*