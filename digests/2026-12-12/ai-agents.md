# OpenClaw 生态日报 2026-12-12

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-12 14:48 UTC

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

# OpenClaw 项目动态日报 — 2026-12-12

## 1. 今日速览

项目今日处于**高活跃、高负载**状态：过去 24 小时 Issues 更新 500 条（新开/活跃 352，关闭 148），PR 更新 500 条（待合并 330，已合并/关闭 170），并连续发布 3 个版本（v2026.12.9、v2026.12.10、v2026.12.12-beta.1）。功能面上，GPT-6.3 Astra 在 ChatGPT 订阅下的会话支持、跨工具调用的持续推理能力，以及 “Learn from Notion” 知识导入是今日发布亮点。稳定性面压力明显：Gateway 内存泄漏、启动阻塞、更新超时等多条 P0/P1 级 crash-loop 问题今日仍在持续讨论且尚无 fix PR。整体看，项目迭代节奏健康，但**积压的长期稳定性缺陷**正成为社区讨论的重心。

## 2. 版本发布

### v2026.12.10（正式版）
- **ChatGPT 订阅可用 GPT-6.3 Astra**：内置 Codex runtime 已识别 GPT-6.3 Astra，不再报 “needs a newer Codex” 错误（#218618，致谢 @VictorSesma、@daniel-lxs）。
- 发布说明提到“让 GPT-6.3 Astra 在工具调用之间保持推理”，但**原文在此处被截断**，具体范围无法确认。
- 链接：openclaw/openclaw Release v2026.12.10

### v2026.12.12-beta.1（测试版）
- **Learn from Notion**：知识模块可通过 Notion Scribe 从 Notion 页面学习（#214877，关联 #206845，致谢 @gisk0、@jalehman、@chapati23）。
- **Google AI Ultra 订阅用户**可直接使用 Gemini 网页搜索，无需单独 API Key；已有搜索 API Key 的使用方式保持不变（原文后续被截断）。
- 链接：openclaw/openclaw Release v2026.12.12-beta.1

### v2026.12.9（正式版）
- 贡献记录：2,752 commits、1,745 PRs、201 个署名账号。发布说明与 changelog 内容一致，仅以两种格式呈现；正文链接在原数据中被截断。
- 链接：openclaw/openclaw Release v2026.12.9

> **破坏性变更与迁移注意事项**：所给材料中版本说明均被截断，未包含可确认的破坏性变更或迁移步骤，此处不作推断。建议维护者核对完整 changelog。

## 3. 项目进展

今日已合并/关闭 170 条 PR，其中与具体功能相关的可确认条目包括：

- **PR #209766（已关闭）** — 修复本地 closed-world（`openWorldHint: false`）MCP 工具通过 Tool Search 被调用时错误“污染”会话、导致 MEMORY.md/USER.md 被隔离的问题，关闭 #215603。链接：openclaw/openclaw PR #209766
- **PR #219341（已关闭）** — CI 侧修复：计时重构拆分任务后，校验 Doctor 专项覆盖。链接：openclaw/openclaw PR #219341
- **PR #219350（已关闭）** — 简化 daemon status 测试初始化，无运行时行为变化。链接：openclaw/openclaw PR #219350

**推进评估**：今日合并侧以中小型修复与 CI/测试治理为主；核心新功能（notion 知识导入、Bedrock 凭证恢复、Slack/Telegram 修复）仍处于待合并状态，项目向前推进主要体现在**版本节奏与发布工程**上，而非大规模功能落地。

## 4. 社区热点

| 条目 | 热度 | 核心诉求 |
|---|---|---|
| Issue #160959（P0，🦞 diamond lobster） | 92 评论 | 2026.9.6 起，大型外部插件捕获使 Gateway 事件循环阻塞数分钟；社区要求修复插件捕获阶段的回归。链接：openclaw/openclaw Issue #160959 |
| Issue #91588（P1，🦐） | 43 评论 | Gateway 内存泄漏，RSS 数天内从 350MB 涨至 15.5GB 导致反复 OOM；长期未解，是当前不满情绪的主要来源。链接：openclaw/openclaw Issue #91588 |
| Issue #159662（P2） | 31 评论 | `prepared-model-catalog.worker.js` 约 4–5GB/h 无界泄漏，且与 provider 无关，用户已完成冷重启复现与 provider 二分。链接：openclaw/openclaw Issue #159662 |
| Issue #187900（P1） | 29 评论 | Linux 上 `openclaw doctor` 所有模式均无限挂起。链接：openclaw/openclaw Issue #187900 |
| Issue #78308（P2，🦞，含 security 标签） | 20 评论 | 请求让 MCP 工具调用复用 `/approve` 频道审批管线（consent envelope），属安全治理诉求。链接：openclaw/openclaw Issue #78308 |

**分析**：热点几乎全部集中在**Gateway 生命周期与资源管理**（内存、事件循环、启动/更新阻塞），而非新功能。评论量最高的多为持续数月的旧 issue，说明用户对稳定性回归的耐心正在消耗，维护者评审成为瓶颈（多条标注 `needs-maintainer-review`）。

## 5. Bug 与稳定性

按严重程度排列（均标注 fix PR 状态）：

**P0**
- **#160959** — 大型插件捕获使 Gateway 阻塞数分钟（2026.9.6 回归）。**无 fix PR**，标记 `needs-maintainer-review`。
- **#209705** — Windows 升级至 2026.11.12 超时：校验+插件捕获约 65 分钟超出 60 分钟上限后回滚（可复现）。**无 fix PR**。

**P1**
- **#91588** — Gateway 内存泄漏至 15.5GB、反复 OOM。**无 fix PR**。
- **#187900** — `openclaw doctor` Linux 上无限挂起。**无 fix PR**。
- **#155563** — 2026.9.5 回归：agent turn 完成后 `service-child-relay`/anchor 与 MCP 子组未释放。**无 fix PR**。
- **#196512** — Matrix E2EE：账户启动期间 reload/stop 导致加密存储进入不可用状态（数据/消息丢失风险）。**无 fix PR**。
- **#182476** — Windows `update repair` 稳定失败于 `OPENCLAW_STATE_LEASE_LOST`。**无 fix PR**。
- **#117262** — 3 个并发写句柄导致 SQLite 争用、约 33s 事件循环停顿。**无 fix PR**。
- **#181120** — macOS Gateway 主线程阻塞于关闭 worker MessagePort，间歇无响应。**无 fix PR**。
- **#166894** — Windows 多 agent 安装下 Gateway 重启挂起 30 分钟至 2 小时。**无 fix PR**。
- **#157255** — lane 超时后 turn claim 未释放，会话卡死 90+ 分钟。**无 fix PR**。
- **#211784** — 2026.12.1 冷转录选择每轮 5–130s（纯 SQL，非锁等待）。**无 fix PR**。
- **#162497** — SQLite worker store 上限固定 64，约 64 个 agent 时每轮报 “temporary internal error”。已有清晰修复思路（`clawsweeper:fix-shape-clear`），**仍无 fix PR**。
- **#159499 / #160485** — Windows 启动慢：插件 registry 阶段占 175s、ready 约 220s；插件加载 CPU 密集，57.4s 属 3 个 channel 插件。**无 fix PR**。
- **#130209**（含 security）— 敏感值脱敏把 browser act `key` 参数也打码，模型看到 `Unknown key: "***"` 无法自我纠正。**无 fix PR**。
- **#162637** — 原生 Codex 完成交接在源提交前报 `SESSION_WORK_START_CHANGED`。**无 fix PR**。

**P2（含行为/状态类）**
- **#181662** — npm 更新期间 Gateway 停机约 19 分钟且逐版本变长。**无 fix PR**。
- **#186683** — `claude-cli` 在 surface 变化时提示缓存被全量重写。**有 source-repro，无 fix PR**。
- **#210881** — 2026.12.1 编辑被隔离的 MEMORY.md/USER.md 无法按文档恢复信任。**无 fix PR**。
- **#159799** — 字节上限的历史水合每轮滑动一个事件，破坏本地前缀缓存并静默丢上下文。**无 fix PR**。
- **#174895** — 存活的 Gateway state owner 被误判为 stale、锁文件被第二进程回收。**无 fix PR**。
- **#203398** — 子 agent 运行时浏览器标签从不设上限或清理。**无 fix PR**。

**已关闭**
- **#156705**（P1）— 配置 `gateway.roles` 时，自聊天频道创建的 cron `agentTurn` 任务报 “user profile not found”。已关闭。
- **#210901**、**#209747**（均为 curated memory 信任判定相关，含 security 标签）— 已关闭。

> **健康度观察**：今日上榜的高严重度 issue 中，**无一条具备已合并 fix PR**；多数仅有 `source-repro`，缺 `fix-shape` 与维护者评审。

## 6. 功能请求与路线图信号

- **MCP 审批管线（#78308，consent envelope）** — 让 MCP server 通过 `tools/call` 返回标准信封，接入现有 `/approve` 审批流。今日无对应实现 PR，且带 `needs-product-decision`/`needs-security-review`，短期落地概率低。链接：openclaw/openclaw Issue #78308
- **跨 PR 文档漂移检测（#209231）** — 指出现有 PR 评审与 Docs Agent 各见一片、无法发现累积性文档漂移，P3。链接：openclaw/openclaw Issue #209231
- **受信 agent 以本人身份开启顶层 worker 会话（PR #218777，待合并）** — 让独立会话使用 worker 自身权限，P2，带 `security-boundary` 与 `compatibility` 风险标记，需作者跟进。链接：openclaw/openclaw PR #218777
- **按 MCP server 配置“是否污染 turn”（#209747，已关闭）** — 与 #209766 的修复方向一致，可视为已收敛。
- **Notion 知识导入（#214877）** — 已在 v2026.12.12-beta.1 落地，配套修复 PR #218757（慢导入停止/重试）、#219340（Scribe 状态与最近运行计数一致）仍在审。链接：openclaw/openclaw PR #218757、openclaw/openclaw PR #219340

**判断**：下一版本最可能纳入的是**已在 beta 通道的特性配套修复**（Knowledge/Notion 系列）与**provider 兼容修复**（Bedrock IMDSv2 恢复、OpenRouter 多参考图）；结构性产品变更（MCP 审批、worker 顶层会话）仍处决策期。

## 7. 用户反馈摘要

- **痛点集中在“运行久了会坏”**：内存持续增长（#91588、#159662）、事件循环长停顿（#160959、#117262）、turn claim 不释放（#157255）——用户描述均带复现步骤与二分结果，属高质量报告，但等待周期以月计。
- **升级体验是第二大不满**：更新期间停机 19 分钟且逐版本变长（#181662）、Windows 更新超时回滚（#209705、#209712 类）、repair 丢失租约（#182476）。
- **平台差异明显**：Windows 与 Linux 用户反复报告启动慢、doctor 挂起（#159499、#160485、#187900），macOS 报告主线程阻塞（#181120）。
- **正面信号**：用户对 GPT-6.3 Astra 订阅直连、Gemini 网页搜索免 API Key、Notion 知识导入等“减少额外配置”的改动能直接感知；多条高质量 issue 由用户自行完成 provider 二分与源码定位，社区技术投入度高。
- **信任与安全相关反馈增多**：curated memory 的 untrusted 判定（#210901、#209747）、脱敏误伤工具参数（#130209）、MCP 工具污染会话（#78308）显示用户开始关注“agent 什么时候能写可信记忆”。

## 8. 待处理积压（提醒维护者关注）

| 条目 | 创建日期 | 积压时长 | 状态 |
|---|---|---|---|
| Issue #78308 — MCP 工具调用频道审批 | 2026-05-06 | 约 7 个月 | 20 评论，`needs-product-decision` + `needs-security-review`，无 fix PR |
| Issue #84662 — Codex app-server 将运行时上下文写入原生历史，导致 `response.create` 输入膨胀 | 2026-05-20 | 约 7 个月 | P1，`source-repro`，无 fix PR |
| Issue #91588 — Gateway 内存泄漏至 15.5GB | 2026-06-09 | 约 6 个月 | P1，43 评论，无 fix PR |
| Issue #117262 — SQLite 三写句柄致 33s 停顿 | 2026-08-01 | 约 4 个月 | P1，无 fix PR |
| Issue #130209 — 脱敏误伤 browser `key` 参数 | 2026-08-26 | 约 3.5 个月 | P1，含安全标签，`needs-live-repro` |
| Issue #155563 — 2026.9.5 子进程/MCP 组未释放 | 2026-09-22 | 约 3 个月 | P1 回归，无 fix PR |
| Issue #160959 — 插件捕获阻塞 Gateway | 2026-09-29 | 约 2.5 个月 | P0，92 评论，无 fix PR |
| PR #208983 — Codex/CLI 新会话统一有界交接（XL） | 2026-11-30 | 约 2 周 | 待合并，影响 session-state |

链接：openclaw/openclaw Issue #84662、openclaw/openclaw PR #208983

**建议**：P0/P1 且 `needs-maintainer-review` 的条目已形成明显的评审瓶颈，其中 #160959、#91588、#162497 具备明确复现与修复方向，优先安排评审的边际收益最高。

---
*说明：本日报仅基于所提供的 GitHub 数据生成；部分 release 正文、PR 评论数在原数据中缺失或被截断，相关处已标注，未作推断。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告
**数据日期：2026-12-12 ｜ 来源：7 个有活动的项目 + 4 个无活动项目**

---

## 1. 生态全景

当前生态呈明显的**哑铃型结构**：一端是 OpenClaw 这样单日 500 条 Issue/PR 更新、3 个版本连发的超大社区；另一端是 NanoClaw、PicoClaw、LobsterAI 等日更个位数到十余条的中小项目；NullClaw、IronClaw、TinyClaw、ZeptoClaw 今日完全静默。**共性技术重心已从"能否跑起来"转向"长时运行是否可靠"**——Gateway 内存泄漏、压缩失败、上下文丢失、会话恢复成为跨项目高频词，而非新功能。与此同时，**MCP 工具治理**（审批、权限、参数传递）和**多通道接入**（Telegram/Matrix/WhatsApp/Proton Mail）是全生态共同扩张的方向。值得注意的是，多个高优先级稳定性缺陷长期挂起（OpenClaw #91588 已 6 个月、#160959 已 2.5 个月，Hermes #527 已 9 个月），**维护者评审带宽而非代码产出，正成为生态级瓶颈**。

---

## 2. 各项目活跃度对比

| 项目 | Issue 更新（新开/活跃·关闭） | PR 更新（待合并·合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（352·148） | 500（330·170） | 3 个（v2026.12.9 / .12.10 / .12.12-beta.1） | 高活跃；**P0/P1 缺陷全部无 fix PR**，评审瓶颈严重 |
| **Hermes Agent** | 50（45·5） | 50（42·8） | 1 个 canary（无 changelog） | 活跃；待合并队列偏大（42/50），压缩优化已落地 |
| **ZeroClaw** | 29（关闭 5） | 50（仅 2 条关闭） | 无（v0.9.1 版本号已预置） | 高强度加固；S1 #8794 无 fix；老 Issue 消化慢 |
| **NanoBot** | 18（13 关闭） | 47（43 合并/关闭） | 无 | 清理效率高但集中于 WebUI；0.5.0 压缩回归未完全闭环 |
| **Moltis** | 0 | 22（20·2） | 无 | 单作者链式推进，Stacked PR 阻塞风险高 |
| **CoPaw** | 10（9·1） | 13（11·2） | 无 | 响应快（当日 Issue→PR）；11 条待合并形成压力 |
| **PicoClaw** | 2（1·1） | 9（3·6） | 无 | 中低活跃；以 stale 清理为主，修复去向不明 |
| **NanoClaw** | 2（均新开、0 评论） | 4（2·2） | 无 | 平稳偏冷；Proton Mail 通道推进中 |
| **LobsterAI** | 1（运营类申诉） | 0 | 2 个（2026.12.9 / .12.11） | 高频发版、代码协作零活跃、社区反馈极低 |
| NullClaw / IronClaw / TinyClaw / ZeptoClaw | 0 | 0 | 无 | 静默 |

> 注：OpenClaw 的 500/500 为数据源上限截断值，实际可能更高。

**关键对比**：OpenClaw 单日 Issue 更新量约为其余 6 个活跃项目总和的 **4.5 倍**；但合并/关闭量（170 PR）中可确认与核心功能相关的仅 3 条，说明**吞吐高但功能落地稀薄**。

---

## 3. OpenClaw 在生态中的定位

**优势**
- **规模断层领先**：单日 500 条 Issue + 500 条 PR 更新，远超 Hermes（50/50）、ZeroClaw（29/50）；贡献者基数从 v2026.12.9 的 201 个署名账号可侧面印证。
- **发布工程成熟**：同日三连发（正式版 ×2 + beta ×1），并有明确的 beta 通道承接新特性（Notion 知识导入、Gemini 搜索免 Key）——这是多数同类项目不具备的节奏。
- **模型前沿跟随最快**：v2026.12.10 即支持 GPT-6.3 Astra 订阅直连，与 NanoClaw #4670（pin Codex 0.177.1）同属"发布次日适配"，但 OpenClaw 是内置于核心 runtime 而非补丁式 pin。

**技术路线差异**
- OpenClaw 以 **Gateway 为中心**承载多插件、多渠道、多 agent，配套 `openclaw doctor`、`/approve` 审批频道、curated memory 等治理层——这是其稳定性问题的来源，也是其能力上限的来源。
- 对比 Hermes（同为网关型，但正补 RBAC 分级）、Moltis（虚拟 Mac 宿主 + 多端客户端）、PicoClaw/NanoClaw（更轻量的通道适配器路线），OpenClaw 的抽象层次最高。

**社区规模对比与隐忧**
- 热度条目评论数（#160959 92 条、#91588 43 条）远超同类最高值（Hermes #527 22 条、ZeroClaw #9779 11 条），但**头部讨论全是数月老 issue**，且 #160959、#91588 至今无 fix PR。
- 判断：OpenClaw 已跨越"社区驱动"进入"社区压力驱动"阶段——**规模优势正在转化为维护债务**，其评审瓶颈是所有项目中最突出的。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **长时运行的资源/生命周期管理** | OpenClaw（#91588 内存泄漏至 15.5GB、#160959 事件循环阻塞、#159662 4–5GB/h 泄漏）、NanoBot（#7178/#7177 长会话压缩硬失败）、Hermes（#167992 长会话输入延迟 90–360ms）、ZeroClaw（#8794 停止 agent 丢上下文） | 内存、事件循环、turn claim、压缩、上下文保真——**"运行久了会坏"是全生态第一痛点** |
| **MCP 工具治理与权限** | OpenClaw（#78308 consent envelope 接入 `/approve`）、NanoBot（#7196 CIMD OAuth、#7202 工具调用放宽）、CoPaw（#9191 MCP 权限面板 UX）、ZeroClaw（#12373/#12690/#12447 细粒度凭据授权） | 审批链路、凭据最小权限、授权交互可用性 |
| **多通道/多端一致性** | LobsterAI（8 个 IM 平台斜杠命令、iOS/Android 原生）、Hermes（Telegram/Discord/Slack/WhatsApp + RBAC）、NanoClaw（Proton Mail、Matrix）、PicoClaw（Telegram 代理 #3489）、NanoBot（WhatsApp #117） | "一次内容只出现一次"、通道对等、代理与容器化桥接 |
| **压缩（compaction）与上下文可靠性** | Hermes（#168687 后台预生成、#155151 压缩致重复行）、NanoBot（#7191 P1 修复）、ZeroClaw（#13267 无 embedder 时记忆不注入）、OpenClaw（#159799 水合破坏前缀缓存） | 压缩即时化 vs. 数据一致性，二者存在张力 |
| **变更管理与升级信任** | NanoBot（#7184 统一会话被移除仅 changelog 一笔、0.5.0 压缩行为变更未提示）、LobsterAI（云同步默认开启未说明）、Hermes（canary 无 changelog）、OpenClaw（release 正文截断） | 破坏性变更披露、迁移文档、功能下线需官方立场 |
| **模型热切换与订阅路由** | ZeroClaw（#13290 轮次间切换默认模型）、Hermes（#130747 订阅路由成本记 unknown）、OpenClaw（GPT-6.3 Astra 订阅直连） | 多 provider 成本可观测性与运行时切换 |

**最集中信号**：前三项（资源生命周期、MCP 治理、多通道）在 **4 个及以上项目**同时出现，可视为生态级需求。

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全功能个人 agent 平台：插件、多渠道、知识导入、curated memory | 重度个人用户与开发者 | Gateway 为核心，插件捕获 / 审批频道 / Doctor 诊断，抽象层最高 |
| **Hermes Agent** | 桌面端体验 + 网关多平台 + 压缩瞬时化 | 团队/多机部署 + 桌面用户 | 网关 + 桌面 TUI；正补 RBAC，A2A 协议支持（#78007），容器/s6 进程管理 |
| **ZeroClaw** | Rust 原生、安全加固（panic/密钥泄漏） | 安全敏感的自托管者 | Rust workspace 多 crate，`deny(string_slice)`、sops、embedder 可插拔记忆 |
| **NanoBot** | WebUI 打磨 + MCP 生态 + 渠道 | WebUI 为主的个人用户 | 高频小 PR 维护，单一贡献者集中提交（chengyongru），CIMD OAuth |
| **Moltis** | 虚拟 Mac 访客 + iOS/Android/桌面三端 | 需要"AI 操作真实机器"的高级用户 | 单作者 Stacked PR 链；单轮授权契约、SSH 隧道、Arm64 VM supervisor |
| **CoPaw** | 多 agent 并行协作 + 可插拔会话存储 | 开发者/集成方 | Console 运行时、base-path 部署、插件化 session storage |
| **PicoClaw** | 硬件厂商背景的轻量 agent | 嵌入式/自托管爱好者 | Web 渠道 + DeepSeek + Launcher Docker；债务清理为主 |
| **NanoClaw** | 通道适配器（Proton Mail、Matrix） | 隐私/自托管邮件用户 | 容器化 Bridge、arm64/x86 双架构，Codex 版本 pin |
| **LobsterAI** | 原生移动端 + 8 IM 平台 + 云同步 | 消费级用户 | 移动端优先，产品化程度最高，但仓库协作近乎为零 |

**架构光谱**：LobsterAI（产品化）→ OpenClaw/Hermes（平台化网关）→ CoPaw/Moltis（能力型边缘）→ NanoClaw/PicoClaw（轻通道）。安全基线最强的是 ZeroClaw，权限模型最细的是 Moltis（单轮 guest 授权）。

---

## 6. 社区热度与成熟度分层

**第一层：超大社区，快速迭代 × 质量巩固并存 — OpenClaw**
- 迭代节奏（3 版本/日）属快速迭代，但**当前工作重心实为质量巩固**：热点全在 Gateway 生命周期，无一条高严重度 issue 有已合并 fix。
- 成熟度矛盾：发布工程成熟，缺陷响应不成熟。

**第二层：中高活跃，功能扩展为主 — Hermes、ZeroClaw、NanoBot、CoPaw**
- **快速迭代**：Hermes（压缩瞬时化、i18n 系列 PR）、CoPaw（多 agent 并行 #9213、可插拔存储 #9154）、Moltis（虚拟 Mac 完整闭环）。
- **质量巩固**：ZeroClaw（panic/密钥加固为主、v0.9.1 酝酿）、NanoBot（WebUI 细节批次 + 压缩回归修复）。
- 共性：合并吞吐正常但**待合并队列普遍偏大**（Hermes 42、CoPaw 11、Moltis 20）。

**第三层：低活跃 / 静默 — PicoClaw、NanoClaw、LobsterAI、NullClaw、IronClaw、TinyClaw、ZeptoClaw**
- PicoClaw、NanoClaw 处**债务清理与单点推进**；LobsterAI 属**产品发版 ≠ 仓库活跃**的异类；其余四个完全静默。
- 风险信号：PicoClaw 出现"新 PR 快速陈旧化"循环（3 条待合并中 2 条已 stale）。

**结论**：生态更接近"**一超 + 多强 + 长尾休眠**"。真正处于健康快速迭代期的仅 Hermes、CoPaw 两家；OpenClaw 与 ZeroClaw 虽最活跃，但均处于"高投入加固、低功能产出"的防御性阶段。

---

## 7. 值得关注的趋势信号

1. **"长时运行可靠性"成为新竞争维度**。当各家基础能力趋同后，用户用数月级复现报告、provider 二分、源码定位来投票——OpenClaw #159662、ZeroClaw #13267 均体现用户已能自行缩小问题域。**开发者启示**：应把内存/事件循环/会话恢复纳入 CI 的长时压测，而非依赖用户发现回归。

2. **MCP 从"能连"进入"如何授权"阶段**。OpenClaw 的 consent envelope、ZeroClaw 的三条凭据授权 RFC、NanoBot 的 CIMD，指向同一个架构选择：**MCP 调用是否需要统一审批管线**。这将是未来半年 agent 安全模型的主要分歧点。

3. **压缩（compaction）是与"快"同等重要的"准"**。Hermes 让压缩从 10–40 秒变瞬时（#168687），但同期 #155151 出现重复 transcript 行；NanoBot 0.5.0 把优雅降级改成硬失败（#7177/#7178）。**启示**：压缩优化的收益正被一致性缺陷抵消，需要"预生成 + 幂等写入 + 排序修正"三者配套。

4. **变更管理成为社区信任的硬指标**。NanoBot 移除统一会话仅在 changelog 一笔（#7184）、LobsterAI 云同步默认开启未说明、Hermes canary 无 changelog——三条独立证据表明**功能下线/默认值变更的沟通质量正在直接影响留存**。建议把 release note 的"破坏性变更 + 迁移步骤"作为发版门槛。

5. **平台适配仍是最脆弱的工程面**。Windows（OpenClaw 更新超时/启动 220s、NanoBot SVG 400）、Linux（doctor 挂起）、macOS（launchd 多 profile 全解析到根 home #143930）、IPv6（CoPaw #9218 生成 `http://::1:18765`）反复出错。**启示**：跨平台默认值需按真实部署形态（多 profile、多机、代理、IPv6）设计，而非以单机开发环境为基准。

6. **贡献者摩擦影响生态扩张速度**。ZeroClaw #12518（GitHub 权限阻止贡献者更新 assignee）、PicoClaw stale 循环、Moltis 单作者 20 条 Stacked PR 的单点风险——**维护者带宽与协作机制正成为比代码质量更稀缺的资源**。对开发者而言，选择生态时应同时评估其 PR 评审延迟与分组合并策略。

---

*说明：本报告仅基于所提供各项目日报数据；标注"推断"或"待确认"处（如 release 正文截断、评论数缺失、修复是否真正进入代码库）均未作事实性断言。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-12

## 1. 今日速览

项目今日保持高强度维护节奏：过去 24 小时 Issues 更新 18 条（13 条关闭）、PR 更新 47 条（43 条合并/关闭），但新版本发布为 0。清理效率很高，但绝大多数关闭项是 WebUI 细节修复（由单一贡献者 chengyongru 集中提交），核心功能推进相对有限。最值得关注的是 0.5.0 引入的自动压缩回归：同一根因已出现两条 Issue（#7178 已关闭、#7177 仍开放）和一条 P1 修复 PR（#7191），说明该问题尚未在主线完全解决。整体健康度：活跃度高，维护响应快，但存在升级回归需重点盯防。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭的 PR 主要围绕 WebUI 打磨与若干功能性修复：

- **MCP OAuth 支持 CIMD**：#7196（关闭，修复 #7103）— 为不开放动态注册的远程 MCP 服务器提供 Client ID Metadata Document 支持，解决 `invalid_redirect_uri` 连接失败问题。这是今日功能价值最高的合并项。
- **MCP 工具调用放宽**：#7202（关闭）— 已知工具无需先搜索即可通过 `call_tool` 调用，修复 WebUI 中会话重命名等操作被错误拒绝。
- **SVG 文件读取修复**：#7203（关闭）与 #6135（关闭）— 将 SVG 按文本读取而非 base64 图像块，避免 Codex 返回 HTTP 400 导致整轮对话中断。
- **Cron 历史记录修复**：#7188（关闭，修复 #7153）— 计划任务 Dream 失败不再被记录为 `ok`。
- **WebUI 修复批次**：#7204、#7201、#7199、#7194、#7192、#7189、#7163、#7195、#7200 等 — 涵盖对话框布局、焦点样式、用量请求头处理、滚动位置保持、全局搜索覆盖未打开会话等，均为细节级改进。
- **内存压缩修复**：#7191（OPEN，priority: p1）— 当完整归档超出预算时改为压缩最长安全前缀，尚未合并，见下节。

整体推进幅度：以稳定性和交互细节为主，约十余项有效修复落地；核心架构级变更较少。

## 4. 社区热点

- **#4010 文本转语音 / 语音输出支持**（OPEN，4 评论，👍4）— https://github.com/HKUDS/nanobot/issues/4010
  用户指出 nanobot 已支持语音输入，但回复始终为文本，即使渠道原生支持语音消息。诉求明确：闭合对话回路。点赞数今日最高，是潜在的高呼声功能。
- **#117 WhatsApp 自有号码对话无响应（stale）**（OPEN，4 评论，👍1）— https://github.com/HKUDS/nanobot/issues/117
  自 2026-02 创建并标记 stale，今日仍有更新，说明长期未解且用户仍在等待。
- **#7184 统一会话（Unified Sessions）被移除**（CLOSED，1 评论）— https://github.com/HKUDS/nanobot/issues/7184
  用户明确表达不满：长期使用的功能被移除，且仅在版本变更日志中一条小注提及，缺乏迁移说明。这是社区信任层面的信号。
- **#7177 自动压缩超预算报错**（OPEN，👍1）与 **#7178 0.5.0 压缩回归**（CLOSED，3 评论）— https://github.com/HKUDS/nanobot/issues/7177 、 https://github.com/HKUDS/nanobot/issues/7178
  两者指向同一问题：0.4.2 的优雅降级在 0.5.0 变成硬失败，导致会话无法归档甚至整轮中断。

## 5. Bug 与稳定性

按严重程度排列：

1. **【高·回归】自动压缩硬失败**
   - #7177（OPEN）：在 `main` `a7c06ad33` 上，超预算压缩抛出 `ArchiveError` 并中断整轮，示例 `220646/213616`。**已有 P1 修复 PR #7191（待合并）**：https://github.com/HKUDS/nanobot/pull/7191
   - #7178（CLOSED）：0.4.2→0.5.0 升级后会话永久不可归档，长时运行 gateway + 128k 上下文本地 LLM 场景复现。**已关闭，但 #7177 表明问题在最新代码上仍存在，需确认修复是否真正覆盖。**
2. **【中】MCP `call_tool` 剥离动态参数** #7187（CLOSED）— https://github.com/HKUDS/nanobot/issues/7187
   参数在 WebSocket 发送前被 runner/client 剥离，导致 MCP 工具因缺参失败。已关闭。
3. **【中】读取 SVG 导致请求 400 中断** — 已由 PR #7203、#6135 修复。
4. **【中】Cron 历史误报成功** #7153（CLOSED）— 已由 PR #7188 修复。
5. **【中】WebUI 流式回复不再自动滚动** #7190（CLOSED）— https://github.com/HKUDS/nanobot/issues/7190
6. **【中】长时间运行报错** #7120（中文，CLOSED）— https://github.com/HKUDS/nanobot/issues/7120
   配合 Game-Anything harness 累计约 410 次命令、110 次查询后出现 `Task interrupted before a response was generated.`，属高负载下稳定性问题的信号。
7. **【低】模型预设编辑不生效** #7180、**通知条与工具栏重叠** #7181、**预设名 tooltip 常驻** #7179、**删除通知下方多余横条** #7185 — 均为 UI 层问题，已关闭。

## 6. 功能请求与路线图信号

- **语音输出** #4010（👍4，OPEN）：目前无对应 PR，但社区呼声最高，适合列入后续版本候选。
- **DeepInfra 作为内置 Provider** #7150（CLOSED）：补齐 OpenAI 兼容网关行列，降低 `provider: custom` 的配置门槛，**已关闭，很可能已纳入**。
- **MCP OAuth CIMD** #7103（CLOSED）：**已由 PR #7196 实现并合并**，确定进入下一版本。
- **俄语（ru）本地化** #7148（CLOSED）：覆盖 WebUI、渠道设置与命令菜单，**大概率已纳入**。
- **`web_search` 可选 `objective` 参数** #7197（OPEN）：从 Keenable provider 起步，尚无 PR，优先级待定。
- **以 CLI 编码智能体（`agy -p`、`codex -p`）作为图像生成后端** #7175（OPEN）：复用已有 CLI 凭据、免 API Key，思路实用，但无 PR，属中期候选。
- **统一会话回归** #7184：虽为 bug 形式，实质是请求恢复被移除的功能，建议明确给出官方立场。

## 7. 用户反馈摘要

- **满意度**：MCP 生态能力持续增强（CIMD、工具调用放宽）获得实际反馈闭环；WebUI 细节修复密集，说明交互质量在被认真对待。
- **核心痛点一：升级破坏信任**。0.5.0 的压缩行为变更未在升级说明中充分提示，导致长会话用户直接中断（#7178、#7177）。
- **核心痛点二：功能移除缺乏沟通**。统一会话被删仅在 changelog 一笔带过，资深用户（使用数月）表达明显失望（#7184），提示变更管理与迁移文档需加强。
- **使用场景**：WhatsApp 自有号码自聊（#117）、本地 LLM + 长时 gateway、128k 上下文（#7178）、通过 Game-Anything 驱动长任务（#7120）、多语言用户（俄语 #7148）。覆盖面广，长会话与渠道接入是稳定性压力最集中的方向。
- **能力缺口**：语音只进不出（#4010），是用户感知最直接的体验断层。

## 8. 待处理积压

- **#117 [stale] WhatsApp 自有号码对话无响应**（OPEN，创建于 2026-02-04，更新 2026-12-11）— https://github.com/HKUDS/nanobot/issues/117
  已近 10 个月仍为 stale，涉及 `whatsapp.js` 内部逻辑，建议维护者给出定性结论或明确不支持。
- **#4010 语音输出支持**（OPEN，创建于 2026-05-26，👍4）— https://github.com/HKUDS/nanobot/issues/4010
  高赞但长期无 PR 绑定，建议标记优先级或纳入路线图。
- **#7191 内存压缩 P1 修复**（OPEN）— https://github.com/HKUDS/nanobot/pull/7191
  直接对应仍开放的 #7177，属于当前最应优先合并的 PR。
- **#7197、#7175** 为今日新开且零评论的功能请求，建议尽快给出初步响应以维护社区参与度（#4010 的 4 条评论也显示语音方向讨论仍在延续）。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-12-12

## 1. 今日速览

项目维持高位活跃：过去 24 小时 50 条 Issue 更新（新开/活跃 45，关闭 5）、50 条 PR 更新（待合并 42，合并/关闭 8），并发布 1 个 canary 版本。当日工作的主战场是**桌面端体验**（会话排序/丢失、输入延迟、设置同步）与**网关稳定性**（适配器热替换、hook 超时刷新、进程死因可诊断），同时围绕压缩（compaction）与 i18n 出现的多个已合并 PR/待合并 PR。整体健康度：合并速度正常但待合并队列偏大（42/50），P1 级 Issues 仍有多项未闭合，需要维护者优先排期。

## 2. 版本发布

**v1.0.2+canary.20261212T065149Z（canary 频道，发布日期 2026-12-12）**
- 发布说明内容较短，仅包含构建下载表模板（Hermes Desktop / macOS Apple Silicon DMG 等），未公布具体变更条目、破坏性变更或迁移要求。
- 链接：Releases 页面见 `github.com/NousResearch/hermes-agent` Releases（标题：canary.20261212T065149Z-v1.0.2）。
- 提示：由于缺少变更清单，建议发布方补充 changelog；当前无法评估破坏性变更，canary 用户应视为预发布版本。

## 3. 项目进展

当日合并/关闭的 PR（8 条中可见 3 条，作者均为 teknium1，均标记 `ci-reviewed`）：

- **#168687 [CLOSED]** `feat(compression)`：默认开启 `compression.prepare_ahead`，压缩摘要后台预生成，并可在网关清理、Stop、重开之间复用——目标是让压缩"瞬时完成"，替代以往 10–40 秒等待。涉及 area/sessions、area/compression。
- **#168742 [CLOSED]** `feat(compression)`：普通 `/compress` 命令改为复用预生成的摘要，不再丢弃并重新付费生成第二次摘要。
- **#168415 [CLOSED]** `fix(cli,tui)`：静默后台进程（输出重定向到文件的进程，如 VNC server）在 Processes 面板不再永久显示 "starting"（真实案例持续 16 小时），修正为正确显示 running。

**评估**：当日合并集中在压缩体验与 TUI 状态显示，属于对用户可感知延迟的直接优化；桌面端会话排序等核心修复仍停留在待合并（#167264）。

## 4. 社区热点

按评论数与点赞数排序：

- **#527 [OPEN] 网关权限分级（RBAC）** — 22 评论、16 👍，全场热度最高。诉求：当前网关为"全权/全禁"二元授权模型，缺少 Owner/Admin/User/Guest 分级，涉及 Telegram/Discord/Slack/WhatsApp、auth、terminal 工具。标记 `needs-decision`、`sweeper:risk-security-boundary`。
  链接：`github.com/NousResearch/hermes-agent/issues/527`
- **#163051 [OPEN] Desktop 重设计缺陷追踪** — 13 评论。追踪 #152168（2026-12-02 合入并成为默认界面）之后的 bug、UX 问题与回归；背景是重设计切换引致的集中反馈。
- **#78007 [OPEN] A2A 长任务永不完成** — 11 评论。客户端超时 120s 小于服务端回复窗口 300s，且 raw-URL 调用无法调高；多机部署用户与 Discord 社群均有反馈。
- **#155151 [OPEN] P1：压缩导致 transcript 重复行** — 10 评论。同一 `message_uid` 与时间戳被写入两次并同时绘制，涉及 `hermes_state_messages` 相关代码。
- **#141919 [OPEN] ACP 重复输出最终响应** — 10 评论。注册 `transform_llm_output` 钩子后，流式回复被以同一 message id 完整渲染两次。

**背后诉求**：多用户/多平台部署的安全治理（#527）、长时任务的超时协调（#78007）、以及流式/压缩路径下"一次内容只出现一次"的一致性保证，是当前社群最集中的三类诉求。

## 5. Bug 与稳定性

按严重程度排列：

**P1**
- **#155151** 压缩重复 transcript 行（桌面端会话内容损坏，数据层仍完好）。无关联 fix PR。`issues/155151`
- **#151379** 桌面客户端从不发送 `client.capabilities`，导致远程连接下所有 clarify/approval/sudo 提示失效。无 fix PR。`issues/151379`

**P2（有 fix PR）**
- **#167264 [OPEN] PR** 桌面端 transcript 按显示位置而非 row id 排序——直接对应压缩后消息乱序/重复问题。`pull/167264`
- **#168746 / #168747 / #168749 [OPEN] PR** 网关：平台适配器先建新再退役旧（reconcile 重启）；shell hook 超时在配置重载后刷新（两个作者并行提交同一问题）。
- **#168634 [OPEN] PR** 为容器内网关死亡补全死因记录（s6 finish signal、5s reap 宽限、`replace_force_kill`），回应 2026-12-11 某 gateway 无死因退出。
- **#168745 [OPEN] PR** 分离 agent 与系统文件系统访问，修正容器/远程后端下项目上下文解析路径。

**P2（暂未见 fix PR）**
- **#168049** 多 profile（11 个、4 核）下每次 `gateway tickets/attach` 支付完整 home 启动维护，并行打开桌面端形成 44 秒突发。
- **#167992** 桌面端长会话（3.3M 字符、约 1910 行）真实 CJK IME 输入 90–360ms，合成 insertText 仅 0–11ms。
- **#161059** 桌面聊天面板中途丢失近期与压缩前轮次（state.db 数据完好）。
- **#68876** 切换 provider/model 后菜单、composer pill、会话绑定与实际请求不同步。
- **#143930** macOS launchd 多 profile 网关在 POSIX 更新暂停时全部解析到根 home，drain 请求全打到默认网关。
- **#138603** standalone 网关的 cron ticker 纳入所有 profile（启动日志显示 19 个 profile）。
- **#130747** `resolve_billing_route` 仅识别 `openai-codex` 一种订阅路由，其他订阅/免费额度路由记 `cost_status='unknown'`、成本为零。

**已关闭**
- #159715（Stop 后触发新的预压缩请求）、#166893（Windows 新 portal shell 玻璃模糊不可见）。

## 6. 功能请求与路线图信号

- **网关 RBAC（#527）**：标记 `needs-decision` 且获 16 👍，属高优先级设计决策，但当日无对应 PR，短期内难以进入下一版本。
- **桌面端身份展示（#146434）**：每个 agent 一个用户可见名称、内部用规范 ID；作者表示愿在设计确认后自行提交 PR，具备近期落地可能。
- **聊天列最大宽度（#134024）**：超宽屏可读性，P3、`needs-decision`。
- **Bot Mode 本地化 kickoff prompt（#91827）**：硬编码英文提示被归因为用户发言，P3。
- **i18n 相关已有 PR 在路上**：#168741（受保护指令审批提示本地化）、#154645（桌面硬编码文案走 catalog）、#154467（补全俄语 locale，尚缺 1,370 个 key）。**判断：i18n 是最可能随下一版本落地的功能线。**
- **插件目录更新**：#167341（eventmem 0.2.1→0.6.3/0.6.4）、#168704（zerofactory v1.4.1→v1.5.1，含封面与 6 张截图），生态目录维护活跃。

## 7. 用户反馈摘要

- **桌面重设计阵痛**：#163051 系统性追踪切换默认界面后的回归，用户反馈集中在会话显示（丢失、乱序、重复）与设置不同步。
- **性能痛点是"长会话"**：#167992 显示超大会话下输入延迟，且真实输入法路径远慢于合成输入；#168049 显示多 profile 服务端存在启动成本放大效应。
- **多机与团队场景受困于基础设施假设**：#78007（A2A 超时）与 #143930（launchd 全解析到根 home）反映多机/多 profile 部署的默认值不匹配实际使用。
- **成本可观测性不足**：#130747 用户指出订阅与免费额度路由被记为未知成本。
- **正面信号**：压缩瞬时化（#168687）与后台进程状态修正（#168415）直接回应了等待与状态误报问题；#161087 是一份来自 200 天单操作员部署的实践报告（预注册、冻结、UNKNOWN 规则），体现深度用户的投入。

## 8. 待处理积压

- **#527 网关 RBAC**（创建 2026-03-06，已 9 个月，22 评论、16 👍，`needs-decision`）：安全边界相关，长期悬置风险高，建议尽早给出设计裁定。
- **#78007 A2A 超时**（创建 2026-08-03，约 4 个月）：跨机长任务无法完成，属功能可用性硬伤。
- **#68876 / #138603 / #130747**（分别创建于 2026-07-21、2026-10-14、2026-10-01）：均有数月历史且无 fix PR。
- **PR #129389**（创建 2026-09-30）：区分文档路径与 shell 重定向的误报修复，已挂起两个多月，建议复审或关闭。
- **PR #154467 / #154645**（创建 2026-11-12）：i18n 相关，待合并队列中偏久，若有后续 i18n 工作应优先合入以免冲突。

*说明：以上所有条目均基于所提供数据；未提供的 changelog 细节、PR 评论数（数据中为 undefined）等内容未作推断。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-12-12）

## 1. 今日速览

今日 PicoClaw 无新版本发布，社区活动以积压清理为主：24 小时内 2 条 Issue 更新（1 开 1 关）、9 条 PR 更新（3 待合并、6 已合并/关闭），但合并/关闭的 PR 多为 `stale` 标记下的长期积压项（最早可追溯至 2026 年 2 月）。唯一新增动作是今日提交的 Telegram 代理修复 PR #3489。整体活跃度中等偏低，主要信号是维护者开始批量清理陈旧条目，而非推进新功能。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭的 6 条 PR 均为积压清理，实际功能推进有限：

- **#423 [CLOSED] WIP: 多智能体协作基础框架与共享上下文**（2026-02-18 创建）：包含共享上下文池、agent handoff 与发现工具，基于已合并的 #213、#131。作为 WIP 被关闭，需关注是否被拆分重提。
- **#1543 [CLOSED] 合并 PR #1520 #1519 #1518 #1515 #1517**（2026-03-14 创建）：聚合 Launcher Dockerfile、配置文档、Cron 服务与命令、Steering 规范等修复，属打包合并型 PR。
- **#2379 [CLOSED] Telegram codex orchestrator 功能**（2026-04-06 创建）。
- **#3476 [CLOSED] Web 聊天草稿更新与消息渲染隔离**：修复长会话输入卡顿（详见第 5 节）。
- **#3474 / #3473 [CLOSED] Dependabot 依赖升级**：aws-sdk-go-v2 1.42.0→1.48.0；azure-sdk-for-go azcore 1.22.0→1.24.0。

结论：项目今日在"清理债务"而非"新增能力"，多智能体框架与 Cron 相关改动能否落地仍需跟踪。

## 4. 社区热点

今日讨论量整体偏低（最高 3 条评论），热度排序：

1. **Issue #3475 [CLOSED] [stale]** Web 聊天输入卡顿 — 3 条评论，链接：sipeed/picoclaw Issue #3475。用户 momomobinx 反馈在 Windows Chrome 使用 Web 渠道、连接 Ubuntu 22.04 服务端、DeepSeek 模型时出现明显输入延迟。该 Issue 已关闭，同期对应修复 PR #3476 也已关闭，说明问题有闭环但处理路径走的是 stale 关闭而非合并修复。
2. **Issue #3484 [OPEN] [stale]** 新增 AI/ML API 作为命名 OpenAI 兼容 Provider — 2 条评论，链接：sipeed/picoclaw Issue #3484。诉求来自厂商侧（Lookoff-AIMLAPI），属生态接入型请求：主张一条 API 聚合 10,000+ 模型与 MCP 工具、称已有 40 万+ 用户。背后诉求是渠道分发与用户导入，而非终端用户痛点。

## 5. Bug 与稳定性

按严重程度排序：

1. **中 — Web 输入卡顿（Issue #3475）**：长 Web 会话中当推理与工具输出可见时，每次草稿编辑触发整页更新，导致历史消息重渲染、重复 Markdown 解析与语法高亮。已有对应修复 PR #3476（隔离草稿更新与消息渲染），但两者均已关闭，需确认修复是否实际进入代码库。
2. **中 — Telegram 附件下载未走代理（PR #3489，今日新开）**：Bot API 遵循 `settings.proxy`，但附件下载直连；修复方案为通过 `DownloadOptions` 传递渠道代理。该 PR 为今日唯一活跃开发动作，尚未合并。

今日无崩溃或回归问题报告。

## 6. 功能请求与路线图信号

- **AI/ML API 作为命名 OpenAI 兼容 Provider（Issue #3484，OPEN）**：厂商主动提交，接入成本低、符合既有 Provider 抽象。但标记 `stale` 且无对应 PR，纳入下一版本的概率取决于维护者对聚合型 Provider 的策略取向。
- **MiniMax-M4 直连 Provider 支持（PR #3485，OPEN）**：修复直连 MiniMax provider 在构造请求前丢弃 `thinking_level`、且在返回工具结果时剥离模型推理的问题，新增 M4 为可选预设。属明确的模型兼容性补齐，是本批待合并 PR 中最可能落地的一条。
- **多智能体协作框架（PR #423）**：已关闭的 WIP，其能力方向（共享上下文、handoff）若不在路线图内，短期内不会回归。

## 7. 用户反馈摘要

- **痛点**：真实用户反馈集中在 Web 端交互性能——长会话叠加推理/工具输出时输入明显卡顿，且发生于"服务端 Ubuntu + 客户端 Windows Chrome"的跨平台组合，提示渲染层问题而非网络问题。
- **使用场景**：Web 渠道 + DeepSeek 模型 + 服务端部署，是典型的个人自托管形态；另有 Telegram 用户依赖代理访问（由 PR #3489 侧面印证，代理配置已存在但覆盖不完整）。
- **满意度**：本批数据中无明确正面评价；厂商侧对 PicoClaw 的渠道价值持积极态度（主动请求接入），可视为生态认可信号。
- **不满意**：多个条目被标记 `stale` 后直接关闭（#3475、#3476、#3473/#3474），可能造成贡献者与用户"反馈被静默丢弃"的观感，建议对已关闭的修复类条目补充结论说明。

## 8. 待处理积压

- **PR #3483 [OPEN] [stale] DuckDuckGo 摘要与结果对齐修复**（2026-12-02 创建，更新 2026-12-11）：当前实现将链接与摘要分列表收集，首个结果无摘要时会导致文本错位到前一条结果。属 Web 搜索质量问题，修复明确、风险低，建议优先合并：sipeed/picoclaw PR #3483
- **PR #3485 [OPEN] [stale] MiniMax-M4 支持**（2026-12-04）：模型能力补齐，待评审。
- **Issue #3484 [OPEN] [stale] AI/ML API Provider 接入**（2026-12-02）：需维护者给出接受/拒绝的明确决策，避免长期挂起。
- **PR #3489 [OPEN] Telegram 代理修复**（2026-12-12）：今日新开，建议尽快评审，防止再次滑入 stale 队列。

**健康度提示**：待合并的 3 条 PR 中 2 条已带 `stale` 标签，存在"新 PR 快速陈旧化"的循环风险；建议为小型、低风险修复（#3489、#3483）设立快速通道，并对已 stale 关闭的 #3475/#3476 明确修复去向。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 — 2026-12-12

## 1. 今日速览

今日项目活跃度处于中低水平：过去 24 小时 2 条 Issue 更新、4 条 PR 更新、0 个新版本发布。两条新 Issue 均为当天创建，尚未获得任何评论或反应，处于待分诊状态。PR 方面 2 条关闭、2 条待合并，其中 Proton Mail 通道相关的一对 PR（#3726 / #4218）持续迭代并更新至 12-11，是当前最主要的功能推进方向。项目无回退版本，整体健康度平稳，但社区互动偏弱，需关注积压 PR 的评审节奏。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日关闭的 PR 提升了依赖链与容器基础层的安全性：

- **#4673 [CLOSED] chore(container): refresh Debian layer for Chromium 156.0.8078.149**
  https://github.com/nanocoai/nanoclaw/pull/4673
  仅更新 `APT_REFRESH`，将 Debian bookworm-security arm64 上的 `chromium` / `chromium-common` 从 156.0.8078.129 升至 156.0.8078.149（DLA-4982-1）。作者说明针对性 Dockerfile 与容器构建测试通过。
- **#4670 [CLOSED] fix(add-codex): pin Codex 0.177.1 so ChatGPT logins can use GPT-6.3 Astra**
  https://github.com/nanocoai/nanoclaw/pull/4670
  将 add-codex 的 `@openai/codex` 版本从 0.169.0 固定到 0.177.1，使使用 ChatGPT 登录的 Codex 组可运行 2026-12-11 发布的 GPT-6.3 Astra（`gpt-6.3-astra`）。

两项变更均为小范围、聚焦的维护性推进，属稳定性与兼容性层面的健康维护，不涉及架构级演进。

## 4. 社区热点

今日无高热讨论条目——所有 Issue/PR 的评论数与点赞数均未显示活跃数值。

需注意两点：

- **#4672 [OPEN] [bug] Matrix: every two-member room is treated as a DM**
  https://github.com/nanocoai/nanoclaw/issues/4672
  当日创建、0 评论，但涉及 Matrix 适配器的房间语义判定，可能影响使用 Matrix 通道的集成方，值得优先响应。
- **#4218 / #3726 Proton Mail 通道系列 PR**（均 12-11 更新）
  https://github.com/nanocoai/nanoclaw/pull/4218 · https://github.com/nanocoai/nanoclaw/pull/3726
  作者按此前评审意见将实现拆分为「适配器」与「skill」两半，显示出对评审反馈的积极响应，是今日实际协作热度最高的方向。背后诉求是：用户希望把 Proton Mail 作为对等通道接入 NanoClaw，并涵盖 arm64 / x86 双架构的容器化 Proton Mail Bridge。

## 5. Bug 与稳定性

按严重程度排列：

1. **#4672 [OPEN] [kind/bug] Matrix 两成员房间被误判为 DM**
   https://github.com/nanocoai/nanoclaw/issues/4672
   影响版本 v2026.11.0，Linux 平台，Matrix 适配器（`src/channels/matrix.ts`，自 cdf81429 后未变更）。问题在于适配器将每个两成员房间都视为私聊，导致仅含所有者与机器人的房间无法拥有独立 wiring。**暂无 fix PR。** 影响所有使用 Matrix 通道的部署，可作为分诊优先项。

2. **#4671 [OPEN] [kind/hardening] 安全加固跟进项**
   https://github.com/nanocoai/nanoclaw/issues/4671
   作者已确认非可利用漏洞、可公开讨论，内容为对 #4049 中某条评论的跟进。属加固范畴而非活跃漏洞，**暂无 fix PR**，严重程度低于 #4672。

今日未报告崩溃或回归问题。

## 6. 功能请求与路线图信号

- **Proton Mail 原生通道**（#4218 适配器 + #3726 `/add-proton-mail` skill，均 OPEN）
  尚未合并，但已按评审要求完成拆分与重组，是最接近落地的通道扩展功能，具备进入下一版本的可能。
- **Matrix 房间语义修正**（#4672）
  虽然是 Bug，但「每房间独立 wiring」的诉求本质上指向 Matrix 通道的配置能力增强，修复时可能伴随通道模型调整。
- **Codex / 模型版本跟随**（#4670 已关闭）
  反映出项目需要持续跟进上游模型发布，后续可能形成常态化版本 bump 节奏。

## 7. 用户反馈摘要

- **通道适配器正确性**：Matrix 用户反馈两成员房间的语义判定过于粗糙，导致无法为「所有者 + 机器人」房间做独立配置，属于实际使用中的阻塞性体验问题。
- **安全意识**：有贡献者主动按公开讨论流程提交加固跟进（#4671），显示社区对安全议题的参与意愿，但当前无可见评论互动。
- **通道可扩展性**：Proton Mail 需求持续存在，作者愿意按评审意见多轮拆分实现，说明用户对「自托管/隐私邮件作为一等通道」有明确场景诉求。
- 今日数据中无可提炼的满意度反馈或负面情绪集中点。

## 8. 待处理积压

- **#3726 [OPEN] feat(skills): add /add-proton-mail skill** — 创建于 2026-09-06，已存续约 3 个月，最近一次更新 12-11。
  https://github.com/nanocoai/nanoclaw/pull/3726
- **#4218 [OPEN] feat(channels): add native Proton Mail adapter via Proton Mail Bridge** — 创建于 2026-10-24，最近一次更新 12-11。
  https://github.com/nanocoai/nanoclaw/pull/4218
  两条 PR 相互依赖、跨度较长，建议维护者给出明确合并路径或分阶段合入计划，避免贡献者长期等待。
- **#4672 / #4671** — 当日新建但尚无任何分诊标签结论（均为 triage/unresolved），建议尽快推进分诊。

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

# LobsterAI 项目日报 · 2026-12-12

## 1. 今日速览

LobsterAI 今日发布两个版本（2026.12.9 与 2026.12.11），内容为原生 iOS/Android 客户端、全 8 个 IM 平台的斜杠命令、内联 Cowork 审批坞、统一子智能体委派，以及云同步与对话压缩的改进；2026.12.11 进一步加入内测更新与重启后 What's New 体验的重设计、自定义智能体云同步默认开启，并修复回合与会话恢复问题。代码侧无 PR 合并或关闭。社区侧仅 1 条 Issue 更新，为账号禁用申诉（#3386），属运营类问题，非代码缺陷。整体看，项目处于**高频发版、代码协作低活跃、社区反馈量极低**的状态；发布节奏健康，但工程侧当日无可见推进。

## 2. 版本发布

### LobsterAI 2026.12.11（2026.12.11）
主要内容：
- 重设计应用内更新流程与重启后的 What's New 页面
- 自定义智能体云同步改为默认
- 远程同步关键路径加速
- 回合（turn）与会话恢复能力增强
- 移动端与 iOS/Android v1.0.2 功能对齐

**潜在影响**：云同步默认开启，可能使未预期上传本地智能体配置的用户产生顾虑或数据流入；升级后建议确认同步开关与账号状态。
**破坏性变更 / 迁移注意事项**：发布说明中未明确提及。属推断：更新与 What's New 流程重设计可能改变重启后的交互路径；跨端版本对齐要求移动端同步升级至 v1.0.2 以保持一致性。

### LobsterAI 2026.12.9（2026.12.9）
主要内容：
- 推出原生 iOS 与 Android 配套应用
- 覆盖全部 8 个消息平台（IM）的跨平台斜杠命令
- 内联 Cowork 审批坞
- 统一子智能体委派
- 云同步与对话压缩（compaction）的大幅改进

**破坏性变更 / 迁移注意事项**：发布说明中未明确提及。跨 IM 平台命令语义统一、子智能体委派机制统一，可能影响既有自定义工作流的行为，建议升级后回归验证。

链接：netease-youdao/LobsterAI Releases

## 3. 项目进展

今日**无合并或关闭的 PR**，工程侧无可见的功能推进或修复落地。项目本日的前进主要体现为两个版本的发布，即上文所述的移动端、IM 集成、审批体验与同步/恢复能力的交付。

## 4. 社区热点

- **#3386 [OPEN] 申诉：账号被禁用，申请解封（uid 125095）** — 作者 muse-1-hub，创建与更新均为 2026-12-12，1 条评论，0 👍。
  链接：netease-youdao/LobsterAI Issue #3386

分析：这是今日唯一有互动的条目，属账号风控与申诉流程诉求，而非产品功能或缺陷讨论。用户反映在官方客户端授权后提示「账号已禁用」，且页面卡在「请稍候，正在跳转…」。其自述曾在本机第三方桌面客户端中调用服务，提示语提到「通过第三方网页或代理端连接，共享 3 级账号的服务质量较差」。背后诉求是：**第三方客户端/代理接入的边界与账号封禁判定规则不透明、申诉入口与响应时效不清晰**，同时授权跳转卡死本身就是体验问题。社区整体讨论热度极低。

## 5. Bug 与稳定性

今日无正式 Bug 报告。以下为 Issue #3386 中用户描述的现象（未经维护者确认）：

1. **中：授权后卡在「请稍候，正在跳转…」无法进入** — 发生在官方客户端授权之后，属登录/跳转流程可用性问题；无 fix PR。
2. **高（体验影响）：账号被禁用且提示指向第三方接入共享账号** — 影响正常使用，涉及风控策略与提示文案；无 fix PR，需运营/风控侧确认。

另需关注（来自 2026.12.11 发布内容，非用户报告）：本版专门针对「回合与会话恢复」与「远程同步关键路径」做增强，说明此前版本在这两方面存在性能或可靠性隐患；本次为改进性发布，未披露具体缺陷编号。

## 6. 功能请求与路线图信号

今日无明确的新功能请求。间接信号：
- **账号申诉与接入策略透明化**（#3386）：建议在客户端/官网提供明确的申诉入口、封禁原因说明与第三方接入政策页。目前无相关 PR，是否纳入后续版本无法判断。
- 从已发布内容看，近期路线重心为：原生移动端、跨 IM 统一命令、审批交互、子智能体委派、云同步与对话压缩。移动端版本对齐（v1.0.2）表明跨端同步迭代仍是主线。

## 7. 用户反馈摘要

来源仅 #3386（1 条评论，正文摘要可见）：
- **痛点**：官方客户端授权后被判定账号禁用；跳转页持续加载无法进入。
- **使用场景**：用户曾在本机第三方桌面客户端中调用 LobsterAI 服务，属于典型的「自带客户端/代理接入」用法。
- **不满意点**：封禁与提示信息把「第三方网页或代理端连接」与「共享 3 级账号服务质量较差」混在一起表述，用户难以判断自己触发了哪条规则；申诉渠道与处理时效不明确。
- 今日无正面反馈样本，样本量不足以评估整体满意度。

## 8. 待处理积压

今日数据仅覆盖单条 Issue，且为当日创建，不构成长期积压。#3386 仍为 OPEN 且仅有 1 条评论，建议维护者尽快给出受理结论（解封/维持/补充材料），避免账号类问题在公开仓库沉淀。

**维护者建议**：
1. 将账号封禁与申诉类问题引导至专用渠道，并在仓库 Issue 模板中注明，减少公开仓库噪音。
2. 排查「授权后卡在跳转页」是否为移动端 v1.0.2 / 2026.12.11 对齐过程中的回归。
3. 在发布说明中补充云同步默认开启的行为说明与关闭方式。

*说明：以上内容均基于提供的 GitHub 数据，发布说明中未披露的破坏性变更与迁移细节已标注为推断或未提及。*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 · 2026-12-12

## 1. 今日速览

今日 Moltis 处于高强度开发推进期：过去 24 小时 22 条 PR 更新，其中 20 条待合并、2 条已合并/关闭；无新版本发布，无 Issue 活动。全部可见 PR 均来自同一作者（penso），且大量存在 Stacked 依赖关系（如 #1381→#1383/#1384、#1369+#1372→#1377、#1373→#1378、#1377→#1379、#1375/#1378/#1382→#1384），呈现"大功能链式推进"而非并行社区协作的特征。项目短期主线明确：虚拟 Mac 访客（Virtual Mac guest）能力与多端客户端（iOS/Android/Desktop）连接管理。活跃度高但社区参与面窄，维护者需关注 PR 审核吞吐与单点依赖风险。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **22 条 PR 更新中 2 条合并/关闭**，但所给数据未列出这 2 条的具体编号与内容，无法确认具体推进；如需追踪，建议直接查看 PR 列表页。
- 待合并 PR 中，多条已形成清晰的落地路径：
  - 虚拟 Mac 链路：容量预留（#1369）→ 会话租约绑定（#1377）→ 引导安装与首次登录（#1379）→ 安装前校验（#1383）→ 单轮授权（#1381）→ Watch 界面管理（#1382）→ 单轮访客授权（#1384）。
  - 客户端链路：iOS 会话与审批恢复（#1368）、Android 原生客户端（#1370）、桌面端本地引导（#1378）与渠道引导（#1371）。
- 整体判断：项目正横向扩展"从桌面到移动端、从单机到虚拟 Mac 宿主"的连接与授权模型，属于架构层面的实质性推进，而非小修小补。

## 4. 社区热点

今日所有 PR 的评论数字段均为 `undefined`（数据缺失），且 👍 均为 0，无法客观排序"评论最多/反应最多"。仅按功能覆盖面看，以下 PR 影响面最大：

- [PR #1384](https://github.com/moltis-org/moltis/pull/1384) — 从 Watch 授权单轮访客对话，复用 #1381 的 admin-only `guest.send` 契约。
- [PR #1370](https://github.com/moltis-org/moltis/pull/1370) — Android 原生客户端，含流式会话、附件、Stop、作用域审批与可选通知。
- [PR #1368](https://github.com/moltis-org/moltis/pull/1368) — iOS 在主机切换与重连后恢复会话与审批。

背后诉求：用户希望 Moltis 在移动端具备与桌面端一致的可恢复会话与细粒度审批能力，并在虚拟 Mac 场景下把"AI 操作"限制在可控的单轮授权内。

## 5. Bug 与稳定性

今日无 Bug 类 Issue 报告，也无崩溃/回归问题记录。PR 摘要中涉及稳定性设计的点（非今日报告的 Bug）：

- 重连恢复：[#1368](https://github.com/moltis-org/moltis/pull/1368) 处理 iOS 重连后的历史与待审批恢复，含自动重连。
- 陈旧状态防护：[#1371](https://github.com/moltis-org/moltis/pull/1371) 用 connection generation 防止 stale save 写错服务器。
- 兼容降级：[#1384](https://github.com/moltis-org/moltis/pull/1384) 对旧网关保留 Watch 与普通聊天，不提供 guest send。

## 6. 功能请求与路线图信号

今日无 Issue 形式的功能请求，路线图信号主要来自 PR 链：

- **虚拟 Mac 访客能力**（#1369/#1377/#1379/#1381/#1382/#1383/#1384）：从容量预留、租约绑定到单轮授权的完整闭环，最可能成为下一版本的核心特性。
- **多端客户端**（#1368 iOS、#1370 Android、#1378 桌面引导）：跨平台会话与审批统一。
- **私有网关接入**（#1380）：通过可信 SSH 隧道接受已配置网关的 API key，默认远端地址 127.0.0.1:13131。
- **成本可见性**（#1375）：桌面端 Servers 页查询 DigitalOcean 基础费率并本地保存 review UUID，provider token 不入 review 与网关。
- **发布工程**（#1376）：签名并打包 arm64 虚拟 Mac supervisor，含 hardened runtime 与专用 entitlement。

上述均处于 OPEN 状态，是否纳入下一版本取决于审核与合并进度，暂无版本号或时间表信息。

## 7. 用户反馈摘要

今日无 Issue 评论数据，无法提炼真实用户痛点与满意度。从 PR 设计取向可间接读到维护者（penso）对使用场景的判断：

- 人类保留最终控制：首次登录需显式 human takeover，setup 期间限制远程输入（#1379）。
- 最小权限：guest.send 仅限 admin WebSocket、单轮、独立可信注册表，排除全局工具、会话 overlay、shell、steering 与队列重放（#1381）。
- 连接可靠性：切换服务器即丢弃凭据与待提交编辑（#1371）；凭据由 Android Keystore 保护（#1370）。

这些为设计意图，非用户反馈。

## 8. 待处理积压

数据未提供 PR 创建/更新跨度以外的历史信息，以下按 Stacked 链的"根部依赖"提示维护者优先关注（均为今日创建/更新，不构成长期积压，但属阻塞关键路径）：

- [PR #1369](https://github.com/moltis-org/moltis/pull/1369) — 宿主内存/磁盘/Mac slot 预留，为 #1377 等下游链的根部。
- [PR #1377](https://github.com/moltis-org/moltis/pull/1377) — 绑定 guest 租约与接管到网关会话，依赖 #1369+#1372。
- [PR #1381](https://github.com/moltis-org/moltis/pull/1381) — guest.send 授权契约，被 #1383、#1384 依赖。
- [PR #1373](https://github.com/moltis-org/moltis/pull/1373) / [PR #1375](https://github.com/moltis-org/moltis/pull/1375) / [PR #1378](https://github.com/moltis-org/moltis/pull/1378) / [PR #1382](https://github.com/moltis-org/moltis/pull/1382) — #1384 的上游栈。

风险提示：20 条待合并 PR 高度集中且相互堆叠，任一环节延迟会阻塞整条链；建议维护者优先评审根部 PR 并明确合并顺序。数据中未包含长期未响应的 Issue 或 PR，故无法评估历史积压。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-12）

## 1. 今日速览

过去 24 小时项目保持高强度维护节奏：10 条 Issue 更新（9 条新开/活跃、1 条关闭）、13 条 PR 更新（11 条待合并、2 条关闭），无新版本发布。Bug 报告占今日 Issue 的绝大多数（约 8 条），且多为针对 `main` 分支 `daf4fbcc`（2.3.1b3）的边界场景问题，说明测试与发布前验证正在暴露细节缺陷。同日多份针对性 fix PR 已提交（#9223、#9224、#9225、#9228 等），修复响应速度快，但 11 条 PR 待合并也显示合并通道存在压力。整体健康度：活跃度高、响应及时，但待合并积压与边界 Bug 密度值得关注。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日有 2 条 PR 关闭，均为“Close-and-review-later”状态，尚未合入主线：

- **#9227** [CLOSED] `fix(chats): tolerate a missing per-session transcript database at startup` — 针对 #9215，让工作区在 `transcript_catalog.db` 存在孤立记录（对应 `transcripts/<storage_id>.db` 文件缺失）时仍能启动。
  https://github.com/agentscope-ai/QwenPaw/pull/9227
- **#9226** [CLOSED] `fix(channels): stop replaying Date/Server on SDK WebSocket upgrade` — 处理 SDK 通道 ingress 在 `websocket.accept()` 时重放 worker 响应头导致的问题。
  https://github.com/agentscope-ai/QwenPaw/pull/9226

此外若干大型 PR 今日有更新但仍在评审中：#8719（Console 运行时 base-path，size/XXXL）、#9154（可插拔会话存储，size/XXL）。整体看，今日推进集中在缺陷修复与测试隔离，功能层面的实质性前进有限。

## 4. 社区热点

- **#9134 [OPEN] [Feature]: Multiple Chat Agents**（3 条评论，今日讨论最多）— 提议单个 agent 在一次请求中并行多次调用 `chat_agents` 工具，无需等待首个完成。作者 wheza99，创建于 2026-12-08，持续有讨论。
  https://github.com/agentscope-ai/QwenPaw/issues/9134
  同一诉求也体现在 **#9213** PR（引导并行前台委派，first-time-contributor）中，说明“多 agent 并行协作”是当前社区最集中的方向性诉求。
  https://github.com/agentscope-ai/QwenPaw/pull/9213
- **#9191 [OPEN] [enhancement] MCP Tools & Permissions UX**（2 条评论）— 抱怨 MCP 面板每切换一个开关就自动关闭，批量授权操作需反复重新展开。
  https://github.com/agentscope-ai/QwenPaw/issues/9191
  背后是对 MCP 工具治理可用性的真实使用痛点。

## 5. Bug 与稳定性

按严重程度排列（均基于今日数据）：

**高 — 导致不可用或消息不可恢复**
- **#9215** 工作区完全启动失败：`transcript_catalog.db` 中单条孤立记录即导致整个工作区无法启动。已有 PR **#9227**（已关闭待后续评审）。
  https://github.com/agentscope-ai/QwenPaw/issues/9215
- **#9216** 出站路由：`OUTBOUND_TARGET_UNKNOWN` 被 RPC 层降级为 `INTERNAL_ERROR`，且失败时丢弃 `meta["response_handle"]`，导致永久投递失败被无限重试、暂存消息无法重放。已有 PR **#9217**。
  https://github.com/agentscope-ai/QwenPaw/issues/9216

**中 — 接口/功能失效**
- **#9222** `qwenpaw chats create` 内联形式因发送空 `id` 返回 HTTP 422。已有 PR **#9223**（first-time-contributor）。
  https://github.com/agentscope-ai/QwenPaw/issues/9222
- **#9219** SDK 通道 WebSocket 升级返回 HTTP 500（worker 与 Uvicorn 均提供 Date 头）。已有 PR **#9228**；相关 #9226 已关闭。
  https://github.com/agentscope-ai/QwenPaw/issues/9219
- **#9218** 独立 Agent 在记录主机为 `::1` 时构造无效 API URL（`http://::1:18765`）。已有 PR **#9224**。
  https://github.com/agentscope-ai/QwenPaw/issues/9218

**中低 — 配置/测试污染**
- **#9220** `app --port 0` 后 Relay 目标仍停在端口 0，通道 ingress 缺少主机端口。
  https://github.com/agentscope-ai/QwenPaw/issues/9220
- **#9221** 被 mock 的 Hub CLI 启动在 pytest 进程中残留假 API 端点并污染工作区。已有 PR **#9225**。
  https://github.com/agentscope-ai/QwenPaw/issues/9221

**已关闭**
- **#8875** [CLOSED] MCP `streamable_http` 客户端将服务端 4xx 误报为“not connected”并拆毁会话（2.3.0.post1，Linux/Python 3.11）。
  https://github.com/agentscope-ai/QwenPaw/issues/8875

## 6. 功能请求与路线图信号

- **多 agent 并行调用**（#9134）— 有配套 PR #9213 在文档/技能层面引导模型发起并行 `chat_with_agent` 调用，较可能进入下一版本。
  https://github.com/agentscope-ai/QwenPaw/issues/9134
- **MCP 工具与权限 UX 优化**（#9191）— 目前仅有 Issue，无对应 PR，短期落地不确定。
  https://github.com/agentscope-ai/QwenPaw/issues/9191
- **可插拔工作区级会话存储**（PR #9154，Under Review）— 通过插件系统扩展，SQLite 仍为默认，配置项 `session_storage.backend`。属于架构级能力扩展，评审中。
  https://github.com/agentscope-ai/QwenPaw/pull/9154
- **反向代理下的运行时 base-path 部署**（PR #8719，Under Review，Fixes #8714）— 让 pip/uv/Docker 安装在 `/app/qwenpaw/web/` 子路径下正常发送资源与 API 请求。
  https://github.com/agentscope-ai/QwenPaw/pull/8719
- 附带两项 Provider 稳健性修复 PR：**#9210**（识别 STRATA 仅提示词的上下文溢出 400）、**#9214**（将内存守卫拒绝归类为可重试），可能较小成本合入。
  https://github.com/agentscope-ai/QwenPaw/pull/9210
  https://github.com/agentscope-ai/QwenPaw/pull/9214
- **macOS 本地 Whisper 找不到 Homebrew ffmpeg** 修复（PR #9212），面向桌面端 Apple Silicon 用户。
  https://github.com/agentscope-ai/QwenPaw/pull/9212

## 7. 用户反馈摘要

- **使用场景**：远端 MCP 服务与 legacy 握手（#8875）、反向代理子路径部署（#8719/#9214）、Docker/pip/uv 多种安装方式、QwenPaw Desktop（Finder 启动）、IPv6 绑定（`--host ::1`）、pytest 内集成测试（#9221）等，说明用户覆盖从个人桌面到服务器部署的多样环境。
- **不满意点**：边界条件导致整站不可用（#9215）、错误分类错误使永久失败被当作可重试（#9216）、CLI 文档化的内联用法实际报 422（#9222）、MCP 权限面板交互繁琐（#9191）、macOS 路径未包含 Homebrew bin（#9212）。
- **正面信号**：多位首次贡献者提交 fix（#9223、#9213），且从 Issue 到 PR 的响应往往在当日完成，社区协作闭环较快。

## 8. 待处理积压

- **PR #8719** — 自 2026-11-13 创建，已停留近一个月，规模 size/XXXL，仍处于 Under Review，是当前最久的大体量功能 PR。
  https://github.com/agentscope-ai/QwenPaw/pull/8719
- **PR #9154** — 2026-12-08 创建，size/XXL，会话存储架构变更，需维护者重点评审。
  https://github.com/agentscope-ai/QwenPaw/pull/9154
- **Issue #9134** — 2026-12-08 创建的功能请求，仅 3 条评论，尚未有维护者明确排期信号。
  https://github.com/agentscope-ai/QwenPaw/issues/9134
- 今日提交的 11 条待合并 PR 中，多数为当日新建的 XS/S 规模修复，建议优先批量评审合并，避免小型修复积压。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-12

## 1. 今日速览

项目今日处于**高强度维护状态**，单日 50 条 PR 更新、29 条 Issue 更新，但新增版本为 0。当日 PR 流呈现明显的"维护者集中提交"特征：JordanTheJet 一人提交了绝大多数高评论 PR，主题高度集中在字符串切片 panic 加固、密钥泄漏防护和配置持久化修复三条主线。同时，#13302 已将版本号预置为 v0.9.1，说明下一次发布正在酝酿中。整体健康度：**代码加固活跃，但积压的老 Issue 消化缓慢，社区贡献渠道存在摩擦**。

## 2. 版本发布

今日无新版本发布。需关注 PR #13302（chore(release): bump version to v0.9.1）已将工作区、安装器、软件包与稳定版文档指针更新为 0.9.1，版本 0.9.1 正在准备中。
链接：zeroclaw-labs/zeroclaw PR #13302

## 3. 项目进展

今日合并/关闭的 PR 仅 2 条（数据未列示具体编号），Issue 侧关闭 5 条，其中最重要的为 **#9779 [CLOSED]**（[sop] sops_dir 文档默认值未被守护进程遵守），该 P1 级问题经 11 条评论讨论后关闭，仓库 #13293 正进一步修复 SOP.md 步骤字段的有损保存问题。

推进中的主线包括：

- **字符边界 panic 加固**：PR #13300、#13299、#13298、#13297、#13296、#13295 构成一组系列修复，统一对多个 crate 启用 `deny(string_slice)`，并修复因 `panic = "abort"` 导致的多字节字符切片崩溃（涉及 providers、channels、zerocode、runtime、core 等）。
- **密钥泄漏防护**：PR #13289 移除 WeCom、DingTalk、webhook 错误中的含密 URL；PR #13288 使 Telegram bot token 不出现在错误与日志中。
- **配置一致性**：PR #13292 阻止保存与配对流程丢弃配置项；PR #13294 让工具通过加载器（含迁移链）读取 config.toml。

整体向前迈进的幅度**偏重于稳定性与安全性**，而非新功能交付。

## 4. 社区热点

- **#9779**（11 条评论，已关闭）——文档宣称 `sops_dir` 有默认值，但守护进程以 `is_some()` 门控整个 SOP 子系统，导致依赖默认配置的 SOP 静默不加载。反映"文档与实现不一致"的信任问题。
  链接：zeroclaw-labs/zeroclaw Issue #9779
- **#8794**（9 条评论，开放，S1 阻塞工作流）——Web 仪表盘在中途停止 agent 时，已产生的工具调用与思考内容从上下文中被抹除。
  链接：zeroclaw-labs/zeroclaw Issue #8794
- **#12712**（8 条评论，1 👍）——Roadmap to v1.0.0 追踪器，说明社区对版本节奏高度关注。
  链接：zeroclaw-labs/zeroclaw Issue #12712
- **#12690** Remote Files 工具 RFC（7 条评论）与 **#12373** 只写型 WebUI 凭据管理（7 条评论）——均出自同一贡献者，指向"细粒度凭据授权"的统一主题。

背后诉求：**上下文可靠性**与**最小权限凭据模型**是社区最强烈的两项期待。

## 5. Bug 与稳定性

按严重程度排列：

- **S1 / P1 — #8794**：停止 agent 导致工具调用与思考内容丢失（workflow blocked）。**目前未见对应 fix PR**。
  链接：zeroclaw-labs/zeroclaw Issue #8794
- **P1 / 高 — #10828**：`openai-codex --device-code` 使用过时的 OpenAI 设备授权端点返回 404（S3 标记，但 P1 优先级）。暂无 fix PR。
  链接：zeroclaw-labs/zeroclaw Issue #10828
- **P1 — #9661**：Gmail Push 通知被确认后消息被丢弃。暂无 fix PR。
  链接：zeroclaw-labs/zeroclaw Issue #9661
- **S2 — #13267**：默认无 embedder 时，每轮记忆注入从不返回已固化或已保存的核心/日常记忆。暂无 fix PR。
  链接：zeroclaw-labs/zeroclaw Issue #13267
- **S3 — #13246**：会话重置时若标题请求尚未完成，旧主题被写入已清空会话（属 #13174 新增代码，尚未进入 master）。
  链接：zeroclaw-labs/zeroclaw Issue #13246
- **稳定性加固（有 fix PR）**：PR #13295–#13300 系列修复多字节字符切片 panic；PR #13293 修复 SOP.md 有损保存；#13289/#13288 修复密钥泄漏。

## 6. 功能请求与路线图信号

- **#12690** 远程文件工具（原生 Rust，作用域内凭据授权）——已进入 RFC 讨论。
- **#12447** Wazuh 调查工具（只读操作、净化证据、认证告警触发）——与 #12690、#12373 共享凭据授权基础设施。
- **#13217** `image_gen` 的 OpenAI 兼容 images 端点（支持自托管）。
- **#12494** 每 agent 隔离的开发构建运行器 RFC（安全触发）。
- **#93266 → #9336** Web 仪表盘渲染 TodoWrite 计划事件（已 accepted，处于 parking-lot）。
- **#11119** 接收方裁量的会话消息实现追踪器（源自 RFC #11027）。

结合 PR 判断：**#13290**（在轮次之间切换 agent 默认模型）已进入实现，说明"运行中 agent 的模型热切换"最可能被纳入下一版本；凭据授权类需求（#12690/#12373/#12447）虽讨论活跃，但基础设施尚在铺设，短期内落地概率较低。

## 7. 用户反馈摘要

- **上下文完整性痛点突出**：用户（#8794）明确表示中途停止 agent 后"整段思考与工具调用不被计入上下文"，直接影响工作流可行性。
- **默认配置不可信**：#9779 中用户指出文档承诺的默认值未被实现遵循，"静默失败"比报错更难排查，是高优先级 P1 的根因。
- **记忆功能体验割裂**：用户 mov-xound-glitch 连续提交 #13267、#13268、#13269 三条 Issue，围绕"无 embedder 时记忆不注入""WebSocket 会话无法退出记忆固化""固化结果不可观测"，反映多数默认用户（不使用 embedding）的记忆体验存在系统性缺口。
- **贡献者流程摩擦**：#12518 中维护者需把正式 assignee 设为贡献者账号，因"GitHub 拒绝贡献者账号更新 assignee 的权限"，暴露出社区贡献参与流程上的实际阻碍。

## 8. 待处理积压

- **#9336**（创建于 2026-07-24，已 accepted，处于 parking-lot）——TodoWrite 计划事件渲染，积压已逾四个月。
  链接：zeroclaw-labs/zeroclaw Issue #9336
- **#9661**（创建于 2026-08-02，P1，status:blocked）——Gmail Push 通知丢弃问题持续未解。
  链接：zeroclaw-labs/zeroclaw Issue #9661
- **#12518**（status:blocked，follow-up）——原生 broker parity 后退役 Python SSH 任务助手；维护者需响应 assignee 权限请求。
  链接：zeroclaw-labs/zeroclaw Issue #12518
- **#12505**（domain:deps）——替换已停止维护的 chrono / chrono-tz 依赖（RUSTSEC-2026-0543、RUSTSEC-2026-0555），供应链风险需跟进。
  链接：zeroclaw-labs/zeroclaw Issue #12505
- **#12319**（domain:deps）——跟踪原生 XMPP 引入的重复 crate 豁免，属长期维护债。

---

**健康度小结**：当日维护者投入集中在 panic 与密钥两类"高杠杆安全债务"，节奏良好；但 S1 级 #8794 与多条 P1 Issue 仍无 fix PR，且部分老 Issue 停留在 parking-lot / blocked 状态超过四个月，建议下一周期优先安排 #8794 与 #9661 的修复资源。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*