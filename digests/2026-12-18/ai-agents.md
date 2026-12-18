# OpenClaw 生态日报 2026-12-18

> Issues: 390 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-18 16:17 UTC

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

# OpenClaw 项目动态日报 · 2026-12-18

> 数据来源：OpenClaw (github.com/openclaw/openclaw) GitHub 数据。本文所有事实均来自所提供的材料；PR 是否已合并以材料标注的状态为准，部分摘要因原文截断而不完整。

---

## 1. 今日速览

- 项目活跃度**极高**：过去 24 小时 Issues 更新 390 条（新开/活跃 267、已关闭 123），PR 更新 500 条（待合并 229、已合并/关闭 271），今天还发布了 2 个版本。
- 今日的节奏是“修复质量问题并改善升级与安装体验”：高优先级问题集中在更新/Doctor 流程、Windows npm 全局安装和长会话状态，而不是核心对话能力。
- 版本方面，发布的是 2026.12.18-beta.1，属于 beta 通道；同时发布了 2026.12.15 稳定版。近期改动涉及“Knowledge/记忆导入”、“iPhone Side Chat”、“ACP 中途纠偏”等用户可感知功能。
- 社区讨论重点是 Prompt-cache 前缀被反复重写、更新时 Gateway 长时间停机、消息投递丢失或重复，以及更新激活失败，触及发布阻塞级问题。
- 健康度评价：**提交活跃度与问题优先级较高（P0/P1 多项明确标注 ux-release-blocker / crash-loop），但修复 PR 尚未覆盖核心问题**，短期内升级流程和消息投递链路的稳健性是主要风险。

---

## 2. 版本发布

### 2.1 v2026.12.18-beta.1（beta）
[Releases] openclaw 2026.12.18-beta.1

- **Knowledge 与记忆迁移**：可切换到 Knowledge，并一次性导入每个 agent 已保存的记忆；也可只对选中 agent 导入 LanceDB 记忆（#223912、#215320，致谢 @daniel-lxs）。
- **会话与工具审批**：会话创建者可一次性批准 guest 的工具调用，或允许该工具的后续调用（原文摘要在此处截断，具体范围无法确认）。
- 值得注意：与该版本同日的 PR [#226980](https://github.com/openclaw/openclaw/pull/226980) 指出“Settings → Memory → Switch to Knowledge 后无法导入既有笔记”（报错为 “an explicit person/agent grant is required”），状态为等待作者。**切换到 Knowledge 后的导入链路可能有残留缺陷**，建议在 beta 验证时重点回归导入、权限授权与回滚。

### 2.2 v2026.12.15（稳定通道）
[Releases] openclaw 2026.12.15

- **iPhone Side Chat**：可在 iPhone 上打开 Side Chat，针对已保存的会话提问，而不打断 agent 当前工作（#220405，关联 #220404，致谢 @vyctorbrzezowski）。
- **ACP 中途纠偏**：ACP agent 工作时可发送纠正；若 agent 支持 steering，则可在当前轮次内响应（#218270）。
- 迁移注意事项：所提供材料未给出破坏性变更清单和具体升级迁移步骤，仅能从问题中判断升级风险集中在 `openclaw update`、`openclaw doctor` 流程（见下节）。

---

## 3. 项目进展

**重要提示**：所提供材料中展示的 PR 列表为“评论数最多的 20 条”，全部标记为 OPEN 或 CLOSED，材料未标注其中任何合并条目；500 条 PR 更新里确有 271 条“已合并/关闭”，但材料没有列出具体编号。为避免虚构，这里只列出今日明确处于关闭或推进状态、且与关键问题相关的条目。

- **关闭**：[PR #227212](https://github.com/openclaw/openclaw/pull/227212) `chore(perf): retire completed developer comparisons` — 移除绑定旧实现的性能对比脚本，避免开发者在复现性能调查时触发 `ReferenceError: completionCheck is not defined`。
- **已关闭问题**：[Issue #159094](https://github.com/openclaw/openclaw/issues/159094)（2026.9.6 Gateway 持有 state-lifecycle lease 但内部 worker 报另一个进程持有该 lease；macOS）今日更新为 CLOSED，属于 session-state/message-loss 类问题。
- **进行中的关键修复**（均标记 OPEN）：
  - [#227153](https://github.com/openclaw/openclaw/pull/227153) 过期 session 即使上次运行 `failed`、`killed` 或 `timeout` 也会被重置（状态 ready for maintainer look，proof sufficient）。
  - [#227247](https://github.com/openclaw/openclaw/pull/227247) 将定向唤醒通知作为顶层消息投递，针对消息丢失问题（impact: message-loss）。
  - [#227242](https://github.com/openclaw/openclaw/pull/227242) 备份归档排除 state 目录下的 `.pnpm-store/` 可重装缓存，缩短备份与校验时间。
  - [#227188](https://github.com/openclaw/openclaw/pull/227188) 远程测试采集保留源码来源信息（关联 #225703）。
  - [#227197](https://github.com/openclaw/openclaw/pull/227197) 仓库默认分支不是 main/master 时，session diff 仍锚定 HEAD。
  - [#227240](https://github.com/openclaw/openclaw/pull/227240) 拒绝无法表示的 `--agent` id（如中文、emoji），不再静默回落到 main 的终端工具权限（安全相关）。
  - [#226989](https://github.com/openclaw/openclaw/pull/226989) 离线记忆重建在 Ctrl+C/SIGTERM 后不再继续覆盖已发布索引（兼容性合并风险被标记）。
- **整体推进幅度**：今日进展以工具链、CI、备份/恢复、memory 索引稳健性为主，没有大型架构级能力的合并证据；对发布可用性的直接改善仍然有限。

---

## 4. 社区热点

按评论数与问题级别排序（全部 OPEN，除标注）：

| 排名 | 条目 | 评论 | 级别/标签 | 诉求 |
|---|---|---|---|---|
| 1 | [#143017](https://github.com/openclaw/openclaw/issues/143017) Prompt-cache: 持久会话重写前缀的 5 种方式（实测 21.3M cache-write tokens） | 28 | P2，impact:other | 长会话成本管理：持久会话反复重写 prompt 前缀，导致大量缓存写入 token 消耗；报告基于 949 次生产抓包 |
| 2 | [#203442](https://github.com/openclaw/openclaw/issues/203442) 升级激活 Doctor 失败 “Plugin deepseek Doctor source must be prepared before loading” | 27 | **P0**，ux-release-blocker，needs-info | 2026.11.4 升级到 2026.11.10-beta.1 后，`openclaw doctor` 步骤失败；文档/流程缺少升级指引 |
| 3 | [#181662](https://github.com/openclaw/openclaw/issues/181662) npm update 期间 Gateway 停机约 19 分钟且随版本递增 | 25 | P2，not-repro-on-main，impact:crash-loop | 在 Ubuntu 24.04 + systemd user service 下，`openclaw update` 激活阶段使 Gateway 长时间停止服务 |
| 4 | [#150238](https://github.com/openclaw/openclaw/issues/150238) Skill Workshop Experience Review 超大 session 的上下文预算/跳过策略 | 22 | P2，stale，needs-product-decision，linked-pr-open | 缺少受支持的上下文保护开关 |
| 5 | [#155119](https://github.com/openclaw/openclaw/issues/155119) Subagent 完成时最终答案丢失（truncated-by-retention）+ 重复 settle 事件 + deliveryStatus 卡 pending | 20 | P2，impact:message-loss | 子代理结果的保留与投递链路可靠性 |
| 6 | [#209231](https://github.com/openclaw/openclaw/issues/209231) 文档页标注适用版本并按代码校验功能页 | 20 | P2，diamond lobster | docs.openclaw.ai 由 `main` 构建且不显示版本，读者运行的是 release 通道，行为描述可能不符 |
| 7 | [#183048](https://github.com/openclaw/openclaw/issues/183048) Outbound queue 缺少 CLI 检查/结算 `unknown_after_send` 条目 | 19 | P2，needs-product-decision | Slack 投递失败（channel_not_found）后缺少可操作的恢复路径，无持久标记 |
| 8 | [#167609](https://github.com/openclaw/openclaw/issues/167609) Code Mode 将 guest 脚本 TypeError 报为 code internal_error | 19 | P2 | 错误分类不清，靠 failurePhase 才能区分宿主与 guest 失败 |

**诉求归纳**：社区最集中的痛点是三类问题：一是可观测性不足（错误分类、投递状态、诊断信息）；二是升级期可用性（激活与 Doctor 流程、无文档指引）；三是成本不确定（prompt cache 写入、长会话上下文控制）。另外，文档与发行版不同步已被明确指认，并给出了 526 个 commit 的比对依据。

---

## 5. Bug 与稳定性

按严重程度排列（**fix PR 状态**依据材料中标注的 `clawsweeper:no-new-fix-pr`、`linked-pr-open` 等标签；未标注者记为“材料未显示已确认修复 PR”）。

### P0 / 发布阻塞级
- [#203442](https://github.com/openclaw/openclaw/issues/203442) 升级激活 Doctor 失败，Plugin deepseek 的来源必须事先准备（2026.11.4 → 2026.11.10-beta.1）；ux-release-blocker，needs-info，**无修复 PR**。
- [#213334](https://github.com/openclaw/openclaw/issues/213334) Windows 上 npm 全局安装迁移到 managed release 后，更新归属检测失败（regression）；**无修复 PR**。
- 同类更新/安装问题：[#207674](https://github.com/openclaw/openclaw/issues/207674)（Windows 更新与 Doctor 无法在 Scheduler 权限被拒后刷新 Gateway 任务，not-repro-on-main）；[#181662](https://github.com/openclaw/openclaw/issues/181662)（更新期 Gateway 长时间停机，停机时间每个版本递增，not-repro-on-main）。

### P1
- [#211588](https://github.com/openclaw/openclaw/issues/211588) agent 运行期间加载插件会在 Gateway 主线程同步复制并哈希每个插件包及完整依赖闭包，造成 2.5–11.7 秒卡顿（2026.12.1，macOS/Node 26.14）；crash-loop；**无修复 PR**。相关但不相同：[#181784](https://github.com/openclaw/openclaw/issues/181784) 提议用 content-addressed store 复用已验证插件源，跨重启免重复拷贝（needs-security-review）。
- [#162811](https://github.com/openclaw/openclaw/issues/162811) 原生 Codex 模型占位符会选中 Platform auth，拒绝有效 OAuth（impact:auth-provider）。
- [#162087](https://github.com/openclaw/openclaw/issues/162087) 2026.9.7 回归：升级前创建的 account-mode 定时 announce 任务报 “account X is unavailable”（归属 DM 会话缺少 ownerOrigin，并存在 direct-key 解析缺口）；impact:security 与 message-loss，needs-security-review。

### P2
- 投递丢失/重复：[#196802](https://github.com/openclaw/openclaw/issues/196802)（Matrix 返回 429 但消息实际已投递，agent 重发造成房间消息重复；标签 `fix-shape-clear`，有 open 关联 PR 线索但无明确修复 PR）；[#155119](https://github.com/openclaw/openclaw/issues/155119)（subagent 最终答案丢失与 deliveryStatus 卡 pending）；[#183048](https://github.com/openclaw/openclaw/issues/183048)（Slack outbound 的 `unknown_after_send` 无 CLI 可结算）。
- 迁移/模式一致性：[#211218](https://github.com/openclaw/openclaw/issues/211218) 2026.12.1 升级后 GitHub publication 查询缺失的 `verified_email_json` 列，SQLite schema 与代码不一致（source-repro）。
- 性能：[#171831](https://github.com/openclaw/openclaw/issues/171831) Windows 2026.10.2 相比 2026.9.4 的回归：启动耗时 320s 对 55s、事件循环每轮阻塞 112s、pluginState.register 事务耗时 173s；[#182143](https://github.com/openclaw/openclaw/issues/182143) memory search sqlite-vec KNN 对每个候选重算 `vec_distance_cosine`，650 向量索引约 1 秒/查询（有 open 关联 PR）。
- 会话与压缩：[#197374](https://github.com/openclaw/openclaw/issues/197374) 长会话压缩静默退化：120s 空闲超时小于配置的压缩预算，质量校验不给出原因；[#203582](https://github.com/openclaw/openclaw/issues/203582) `chat.inject` 写入的 note 在会话里可见但模型看不到，自动化开场会话第一条回复在缺少上下文的情况下作答；[#167862](https://github.com/openclaw/openclaw/issues/167862) `before_agent_finalize` 的 revise 在发生任意工具调用后被忽略，被插件拒绝的草稿仍被定稿（`fix-shape-clear`）。
- UI/交互：[#199713](https://github.com/openclaw/openclaw/issues/199713) 移动 Chrome 打开 Control UI Plugins → Advanced 后卡死；[#192688](https://github.com/openclaw/openclaw/issues/192688) 群聊空最终回复会发出 “OpenClaw couldn't finish this request” 而不是保持静默。
- 本地模型：[#213239](https://github.com/openclaw/openclaw/issues/213239) 与 [#213262](https://github.com/openclaw/openclaw/issues/213262) 本地 llama.cpp Gemma 场景下 Automations 欢迎流程反复失败或循环至 32k token 上限，且未创建任务。

### 已关闭
- [#159094](https://github.com/openclaw/openclaw/issues/159094)（state-lifecycle lease 归属冲突）今日关闭。

**稳定性小结**：更新、安装、激活流程集中出现多个 P0/P1 问题，且大多没有修复 PR；消息投递链路出现多处丢失或重复问题，并有部分修复 PR 在推进。若 beta 版本发布在即，建议把 #203442、#213334、#181662 视为必须通过回归验证的三项。

---

## 6. 功能请求与路线图信号

| 需求 | 规模 | 现状信号 | 纳入下一版本的判断 |
|---|---|---|---|
| [切换知识后端并导入既有记忆](https://github.com/openclaw/openclaw/pull/226980) | 已有 PR，P2，security 与 compatibility 双风险 | beta 版本已宣布 Knowledge 切换与批量导入，PR 指出首次导入的授权校验失败 | **最可能尽快实现**，但需解决权限授予，否则 beta 用户会在首步受阻 |
| [用 Gemini Embedding 2 索引 PDF](https://github.com/openclaw/openclaw/pull/227226) | PR，P2，needs proof，extensions: google/memory-core | 当前 memory search 会跳过额外路径中的 PDF，需先转 Markdown 从而丢失图表等视觉信息 | 中期；受插件矩阵与兼容性影响 |
| [Linux 桌面端记住每个 Gateway 的麦克风授权](https://github.com/openclaw/openclaw/pull/226452) | PR，P2，security-boundary，extensions: linux-node | 重启后重复弹权限请求，缺少“信任某个 Gateway”的机制 | 需要安全评审；若获原则同意，下一阶段处理 |
| [memory FTS 增加 CJK bigram 分词器](https://github.com/openclaw/openclaw/issues/170997) | 有 open 关联 PR，diamond lobster | trigram 无法匹配 2 字中文查询，unicode61 不切分 CJK | 中文/CJK 用户明确缺口，具备实现条件 |
| [文档页显示适用版本并按代码校验](https://github.com/openclaw/openclaw/issues/209231) | needs-product-decision | 有 526 个 commit 的比对依据 | 若采纳文档方案，可作为下个文档版本的一部分 |
| [Skill Workshop 超大会话的上下文预算/跳过策略](https://github.com/openclaw/openclaw/issues/150238) | 有 open 关联 PR，stale | 该功能设计上复用前台会话上下文与 prompt cache 前缀 | 与 prompt cache 成本问题呼应，建议产品决策 |
| [Workboard 恢复 Add to Workboard 菜单入口、从会话 chip 直达卡片](https://github.com/openclaw/openclaw/issues/183966) | needs-product-decision | 2026.9.2 起移除 | 属于体验回归类请求 |
| [Gateway 设置手机通知转发目标 agent/session](https://github.com/openclaw/openclaw/issues/212013) | 有 open 关联 PR | `agents.defaults.systemAgent` 混合了 Gateway 维护者角色与默认归属角色 | 符合多 agent 运维诉求 |
| [备份排除 .pnpm-store](https://github.com/openclaw/openclaw/pull/227242) | PR，P2 | 直接降低备份与校验耗时 | 小改动，通过概率高 |

---

## 7. 用户反馈摘要

- **升级过程是整个项目最大的不满来源**。多位用户描述的现象一致：`openclaw update` 之后进入 Doctor 激活失败或 Gateway 长时间停止。#181662 给出 Ubuntu 24.04 + systemd user service 的量化数据（停机约 19 分钟且随版本增加）；#213334、#207674 说明 Windows 上的归属检测与任务刷新都会出错。用户需要的是一套受支持、可回滚且有文档的升级路径。
- **消息可靠性通过真实渠道暴露**。Slack 的 `channel_not_found` 后条目停在 `unknown_after_send` 且无 CLI 可处理（#183048）；Matrix 429 造成重复发送（#196802）；Telegram 群聊中空回复会向群内公开发出失败提示（#192688）。共同诉求是错误状态可查、可结算、可重放。
- **长久会话相关问题的累积效应**：#143017 用生产抓包说明持久会话会改写前缀，累计 21.3M cache-write token 的测量结果；#197374 描述压缩在长会话静默退化、质量校验不提供原因的原因；#155119 说明 subagent 答案被 retention 截断却仍报成功。用户能忍受能力边界，但无法容忍无提示的降级。
- **文档与发行版脱节带来的判断偏差**（#209231）：读者运行 `latest`、`extended-stable`，文档却描述 `main` 的行为，导致“按文档配置却不生效”。
- **本地与自托管用户处于不利位置**：本机 llama.cpp Gemma 场景下 Automations 反复失败、循环到 32k token（#213239、#213262）；Windows 迁移路径出错（#171831 表明 Windows 性能回归：启动 320s 对 55s；#199713 表明移动 Chrome 卡死），自托管用户会优先考虑稳定性。
- **正面的地方**：Side Chat（iPhone 不打断 agent 工作）与 ACP 中途 steering 纠偏是版本亮点；这两项功能回应了“长任务中如何插话”的高频抱怨，属于方向正确的投入。

---

## 8. 待处理积压

重点关注：**问题较严重但长期没有修复 PR，或缺信息、缺产品决策**。

| 条目 | 创建 | 停留天数（至 2026-12-18） | 主要阻碍 |
|---|---|---|---|
| [#143017](https://github.com/openclaw/openclaw/issues/143017) Prompt-cache 前缀重写 | 2026-09-09 | 100 天 | not-repro-on-main，无修复 PR，有大批量提交标签 |
| [#150238](https://github.com/openclaw/openclaw/issues/150238) Skill Workshop 上下文预算 | 2026-09-16 | 93 天 | 标记为 stale，等待产品决策 |
| [#155119](https://github.com/openclaw/openclaw/issues/155119) Subagent 结果丢失 | 2026-09-21 | 88 天 | 等待维护者审查并补充信息 |
| [#162087](https://github.com/openclaw/openclaw/issues/162087) 9.7 定时 announce 回归 | 2026-09-30 | 79 天 | 安全评审与产品决策 |
| [#162811](https://github.com/openclaw/openclaw/issues/162811) Codex 占位符认证 | 2026-10-01 | 78 天 | P1，auth-provider，无修复 PR |
| [#167609](https://github.com/openclaw/openclaw/issues/167609) Code Mode 错误分类 | 2026-10-09 | 70 天 | 等待产品决策，source-repro 已有 |
| [#167862](https://github.com/openclaw/openclaw/issues/167862) finalize revise 被忽略 | 2026-10-09 | 70 天 | fix-shape-clear，等待维护者审查 |
| [#170997](https://github.com/openclaw/openclaw/issues/170997) CJK bigram 分词器 | 2026-10-13 | 66 天 | 有 open 关联 PR，等待产品决策 |
| [#171831](https://github.com/openclaw/openclaw/issues/171831) Windows 性能回归 | 2026-10-14 | 65 天 | crash-loop，无修复 PR，需在更新版本上复测（原文注明未验证 2026.10.3） |
| [#181662](https://github.com/openclaw/openclaw/issues/181662) 升级期 Gateway 长停机 | 2026-10-23 | 56 天 | not-repro-on-main，但有多位用户复现 |
| [#182143](https://github.com/openclaw/openclaw/issues/182143) sqlite-vec KNN 重算距离 | 2026-10-24 | 55 天 | 有 open 关联 PR |
| [#181784](https://github.com/openclaw/openclaw/issues/181784) 插件源 content-addressed 复用 | 2026-10-23 | 56 天 | 标记为 stale，需要安全评审 |
| [#183048](https://github.com/openclaw/openclaw/issues/183048) outbound queue 无 CLI | 2026-10-25 | 54 天 | 等待产品决策 |
| [#183966](https://github.com/openclaw/openclaw/issues/183966) Workboard 菜单入口 | 2026-10-25 | 54 天 | 等待产品决策 |
| [#197374](https://github.com/openclaw/openclaw/issues/197374) 长会话压缩静默退化 | 2026-11-11 | 37 天 | 标记为 stale，需要实时复现 |

**给维护者的建议（基于以上问题类别）**
1. **升级流程**：集中处理 #203442、#213334、#181662、#207674，这些是发布阻塞问题，而且目前都显示 not-repro-on-main 或缺少信息；建议增加升级演练环境与可回滚路径说明，降低升级失败成本。
2. **消息投递**：把 #183048 中的“未知发送后缺少 CLI 处理”补齐，与 #196802、#227247 联动验证。
3. **长会话成本与上下文**：#143017、#197374、#150238 共享同一原因（前缀重写与压缩预算），建议合并做一次产品决策，而不是继续单独归档为 stale。
4. **信息补齐**：#203442、#155119、#199713、#227231 都处于 needs-info 或 needs-environment 状态，可提供最小化复现模板，减少来回等待。
5. **文档版本标注**：#209231 的实现成本相对低，收益覆盖所有 release 通道用户。
6. **CJK 与本地模型的稳定性**：#170997 与 #213239、#213262、#199713 反映非英文与非云端用户场景受到的关注较少，建议纳入兼容性测试矩阵。

---

*说明：本报告所引数字、标签、版本号与描述性结论均来自所提供的 GitHub 数据快照；PR 摘要与 release 说明中原文截断之处已明确标注，未作补全。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比分析（2026-12-18）

## 1. 生态全景

生态整体处于"高强度并行迭代、质量债务集中暴露"的阶段：OpenClaw、Hermes Agent、CoPaw、ZeroClaw 四个项目当日 PR 更新分别达 500、50、32、50 条，属最高活跃档；NanoBot、NanoClaw、LobsterAI 维持中高节奏并有版本或成组修复落地；PicoClaw、Moltis、NullClaw 处于维护消化或静默期，IronClaw、TinyClaw、ZeptoClaw 当日无活动。健康度分化明显：交付活跃的项目普遍呈现"新功能引入速度高于回归消化速度"，OpenClaw 与 Hermes 的升级/安装链路、CoPaw 的 2.3.x 部署回归、NanoClaw 的容器泄漏构成各自主要风险。社区反馈的共性焦点已从"能力有无"转向"上下文与 token 成本预算、升级可靠性、消息投递可观测性"三类工程问题。另一个生态信号是记忆能力正在插件化：NanoBot（#7432 Hindsight）、NanoClaw（#4702 Hindsight skill）、CoPaw（#8882 引用计数归档）三方在同一天提出记忆后端可替换诉求。

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/活跃·关闭） | PR 更新（待合并·已合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 390（267·123） | 500（229·271） | 2（2026.12.18-beta.1；2026.12.15 稳定） | 极高活跃；P0/P1 集中且多数无 fix PR，升级与投递链路是主要风险 |
| **Hermes Agent** | 50（48·2） | 50（46·4） | 2（v1.0.7 聚合 148 PR；canary 滚动） | 高活跃交付期；桌面重构回归消化落后于新功能引入 |
| **ZeroClaw** | 10（3·7） | 50（41·9） | 0 | 良好偏活跃；关闭率 70%，但 41 条待合并含 12 段 Draft 依赖链 |
| **CoPaw** | 24（18·6） | 32（29·3） | 0 | 高活跃但合并吞吐偏慢（29:3）；2.3.x 升级回归为主要风险 |
| **NanoBot** | 11（6·5） | 25（7·18） | 0 | 良好；合并率高、响应及时，存在 7/8 月老 PR 积压 |
| **NanoClaw** | 7（6·1） | 12（10·2） | 0 | 中等偏高；修复闭环好，但 4 条带 `follows-guidelines` 的 PR 超 30 天未合并 |
| **LobsterAI** | 0 | 10（2·8） | 1（2026.12.17） | 良好；修复闭环率高，但用户侧 Issues 信号空白、安全 PR 滞留 3.5 个月 |
| **Moltis** | 3 新开 | 3 关闭（均 feat(desktop)） | 0 | 中等偏低；桌面端推进积极，3 条模型/UI 类新 Issue 零响应 |
| **PicoClaw** | 1（1·0） | 2（1·1） | 0 | 偏低·维护消化期；唯一活跃 Issue 为 fail-open 安全隐患且无 fix PR |
| **NullClaw** | 0 | 1（1·0） | 0 | 稳定但静默；仅 1 条当日新建 PR |
| **IronClaw / TinyClaw / ZeptoClaw** | 0 | 0 | 0 | 当日无活动 |

## 3. OpenClaw 在生态中的定位

**规模优势是量级性的**：OpenClaw 当日 Issues 更新 390 条，是第二名 Hermes（50）的约 7.8 倍；PR 更新 500 条，是 ZeroClaw/Hermes（各 50）的 10 倍。NanoClaw、PicoClaw、NullClaw、Moltis 等项目在命名与形态上与 OpenClaw 同族（LobsterAI 的 PR 标签直接含 `area: openclaw`，其内部 heartbeat/cron 路由即使用 OpenClaw 主 agent 会话），OpenClaw 事实上承担了**参照实现**的角色。

**优势**：唯一同时维持稳定通道与 beta 通道的项目（2026.12.15 稳定 / 2026.12.18-beta.1），且当日合并/关闭 271 条 PR；Issue 体系带分级标签（P0/P1、`ux-release-blocker`、`impact:message-loss`、`crash-loop`），问题可追踪性优于多数同类。

**技术路线差异**：OpenClaw 是唯一覆盖 Gateway、Desktop、Mobile（iPhone Side Chat）、ACP（Agent Client Protocol，含 steer 中途纠偏）与插件矩阵的项目，功能面最宽；代价是问题维度也最分散——同日同时存在更新激活（#203442）、Windows 安装归属（#213334）、插件加载卡顿（#211588，2.5–11.7 秒主线程阻塞）、prompt-cache 成本（#143017，21.3M cache-write tokens）四类不同层面的问题。

**短板**：社区规模大但修复跟不上——P0 级 #203442、#213334 与 P1 级 #211588 均无 fix PR；同时出现了其他项目未见的**文档与发行版脱节**问题（#209231：docs 由 `main` 构建、不显示适用版本，而用户跑的是 release 通道，附 526 个 commit 比对依据），这是生态规模扩大后的治理成本。

## 4. 共同关注的技术方向

| 方向 | 涉及项目与具体诉求 |
|---|---|
| **上下文 / token 预算治理** | CoPaw #9323（89 个技能目录 22.6k 字符，超过全部工作区提示词之和）、#9361（两个字的确认词注入约 1.4 万字符无关记忆）、#6286（内置工具描述 8–10k tokens/请求）、#8312（压缩失败致 `CONTEXT UNFIT` 任务中断）；OpenClaw #150238（Skill Workshop 上下文预算）、#143017（持久会话前缀重写）、#197374（压缩静默退化）；Hermes #167307（max_tokens 提到 131,072 超服务端 65,536）；NanoBot #7450（Ctrl+F 只查前 320 字符）、#7445（128 字符查询截断） |
| **升级 / 安装可靠性** | OpenClaw #203442（P0 Doctor 激活失败）、#213334（Windows 归属检测回归）、#181662（Gateway 停机约 19 分钟且随版本递增）、#207674、#211218（SQLite schema 不一致）；Hermes #172490（1.0.5→1.0.6 后 macOS kanban worker 约 1 秒退出）；CoPaw #9318（严格校验拒绝既有 `hub.yaml` 并移除 GPU 直通）、#9336（同工作区 2.3.0.post1 正常、2.3.1 报 readonly database）、#9283/#9319（容器或镜像升级抹掉插件依赖） |
| **消息投递可观测性与可结算** | OpenClaw #183048（`unknown_after_send` 无 CLI 可处理）、#196802（Matrix 429 后重复发送）、#155119（subagent 答案被截断仍报成功）、#192688（群聊空回复发出失败提示）；Hermes #151269（Enter 后切会话丢 prompt）、#154216；NanoClaw #4703/#4704（线程回复 + 已删除线程降级已合并）；ZeroClaw #11553（附件与文本被渠道拆散）；LobsterAI #3474（工具预览被当作回复）、#3478（O(N²) 重发布） |
| **记忆后端可替换 / 插件化** | NanoBot **PR #7444**（gateway 中运行授权扩展，提供"响应前召回 + 落库后保存"两钩子）+ #7432（Hindsight 后端提案）；NanoClaw #4702（Hindsight 作为 skill）；CoPaw #8882（引用计数归档模型）；OpenClaw v2026.12.18-beta.1（Knowledge 切换与批量导入）+ #226980（首次导入授权校验失败）；Moltis #1399（本地 Knowledge vault 与 gateway Memory 保持隔离） |
| **默认失败语义（安全 / 静默失败）** | PicoClaw #3495（`BeforeTool` 拦截器报错或超时时 fail open 放行工具调用）；Hermes #159540（OAuth 失效后静默回退模型，耗尽 USD 20.81）、#77423（`search_files` 静默返回 0）、#160847；OpenClaw #227240（不可表示的 `--agent` id 静默回落到 main 的终端工具权限）；CoPaw #9345（隐藏 headline 行泄露已脱敏密码）；LobsterAI #2590（MCP stdio 无 shell 元字符校验） |
| **模型行为可信度 / 过程保真** | Moltis #1398（声称已更新文件但无实际编辑）、#1400（会议纪要截止日期错误）；CoPaw #9352（丢失休息日后回复声称模板本如此）；NanoBot #7398/#7402（已返回两文件只呈现一个；空文件被编造内容）；Hermes #172643（旧 turn 告警误导用户） |
| **消息队列 / steering 交互语义** | NanoBot #7388（`queueMode` steer/followup 可配置，"口述 2–3 段希望排队"）；CoPaw #9286（统一会话消息、steering 与执行控制，size/XXXL）；OpenClaw #227247（定向唤醒通知作为顶层消息投递）、#218270（ACP 中途纠偏）；NanoBot #5152（子代理部分完成标记） |
| **CJK / 非英文与非云端部署** | OpenClaw #170997（trigram 无法匹配 2 字中文，需 bigram 分词器）、#213239/#213262（本地 llama.cpp Gemma 下 Automations 循环至 32k token）、#199713；CoPaw #9336（exFAT 外置盘）、#9335（Windows WinError 5 竞态）；NanoClaw #4392/#4395（跨 agent 与跨会话消息归属）；ZeroClaw #13472（Piper TTS 无法对接自有 HTTP server） |

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构要点 |
|---|---|---|---|
| **OpenClaw** | 全栈个人助手平台：Gateway + Desktop + iPhone Side Chat + ACP + 插件矩阵 + Knowledge | 平台方 / 需要长期驻留与多端接力的重度个人用户 | 单一 monorepo，含 state 生命周期 lease、prompt-cache 前缀管理、LanceDB 记忆；问题面最宽、治理成本最高 |
| **Hermes Agent** | 桌面优先的多 profile / Kanban / Goals / cron 工作流 | 使用 Desktop 做日常任务编排的个人与团队 | v1.0.7 一次聚合 148 PR；在途工作集中于 turn-boundary 与 streaming 隔离、多 worker 资源隔离（#172624 每 worker 独立 Browser 标签页） |
| **CoPaw** | 技能与插件生态（89 技能、PawApp）、Mission Mode、Docker Hub provisioner + GPU 直通 | 多技能、长期运行的本地/自托管重度实例 | ReMe 记忆召回（已有 `min_score`/`expand_links` 未启用预算）、严格 `extra="forbid"` 配置校验、ACP 与原生消息通道 |
| **ZeroClaw** | Rust 运行时 + Goal V1 执行框架 + 多渠道（Signal）/ MCP / TTS providers | 关注架构可维护性与本地推理链路的贡献者与自托管用户 | 12 段 Draft 提案栈（执行纪元、前台 turn 边界、RPC/ZeroCode 暴露、策略切面围栏）；`zeroclaw-runtime` 拆 crate 为唯一正反馈 tracker |
| **NanoBot** | Agent 核心可读性重构 + WebUI 打磨 + 插件钩子 | 使用 WebUI/TUI 的开发者与 QQ 等渠道用户 | 循环/运行器圈复杂度治理（`_run_core` 115、`_run_agent_loop` 70 → 拆分）、`ModelRuntimeResolver` 统一模型选择、`_nanobot_session_preset` 规范键 |
| **NanoClaw** | 发送者身份与权限模型、任务调度与容器生命周期、通道线程回复 | 边缘自托管（Raspberry Pi OS arm64 + Docker + systemd user service）与多通道冗余接入 | 以 agent group 为权限边界；身份解析只从适配器上报平台 id 出发并使用所属通道前缀；镜像流水线自动刷新 |
| **LobsterAI** | 内容创作（可视优先 PPT 套件）+ 多端（Electron / Android / iOS / HarmonyOS）+ DSH 插件工作台 + 原生 `/goal`、`/plan` | 面向内容生产与多端用户，依赖 POPO 等国内通道 | 远程同步 + 跨设备桌面会话权限；同步重发布去重；POPO 语音消息解析 |
| **Moltis** | 本地 Markdown Knowledge vault + 聊天捕获 + 虚拟 Mac 私有控制台 | 桌面端个人知识沉淀用户 | Moonbase 嵌入（知识库与 gateway Memory 隔离）；Moonframe 52 个界面的样例数据预览 |
| **PicoClaw** | Hooks / ToolInterceptor 扩展管控层 | 遵循严格安全校验的自托管用户 | `HookManager.BeforeTool` 的 fail-open/fail-closed 语义待定；`whatsapp_native` 渠道适配 |
| **NullClaw** | 窄而清晰：web_search providers | 极简使用者 | Zig 实现；provider 归属头对齐既有约定 |

## 6. 社区热度与成熟度

**第一层：极高频迭代，质量债务同步累积**
- **OpenClaw**：PR 500、Issues 390、双通道发版。功能覆盖面最广，但 P0 无 fix PR 且升级链路多位用户复现（#181662 有 Ubuntu 24.04 + systemd 量化数据）——**发布风险与规模正相关**。
- **Hermes Agent**：Issues 50 中 48 活跃、20 评论的 Desktop 重构 tracker（#163051）为讨论中枢。用户自带复现步骤、提交哈希与已测试补丁（#151269、#172490、#171390、#159540），调试能力最强，但"静默失败"（丢 prompt、无告警返回 0）感知强度接近 P1。

**第二层：高吞吐但合并吞吐受限，主攻稳定性收敛**
- **CoPaw**：29 待合并对 3 合并；2.3.x 升级回归集中出现，任务中断级缺陷 #8312 已滞留约 2 个月且 6 评论。首次贡献者 PR #8628 滞留 40 天。
- **ZeroClaw**：缺陷关闭率 70%，但 41 条待合并含独一功能线 Goal V1 的 12 段 Draft 依赖链，单段阻塞传导全栈；关闭缺陷无对应 PR 关联，外部难以评估落地。

**第三层：中等规模、修复闭环健康**
- **NanoBot**：25 PR 中 18 已合关，当日 5 条 Issue 关闭；核心 Agent 去耦与 WebUI 打磨并行；7/8 月老 PR（#5152、#5405）为唯一结构性问题。
- **NanoClaw**：当日最完整的一组"问题—修复"闭环（#4697→#4699、#4698→#4700），另有同日四件套围绕发送者身份解析（#4707/#4708/#4709/#4710）；瓶颈在评审带宽而非贡献质量。
- **LobsterAI**：8/10 合并关闭，版本落地 DSH 工作台与鸿蒙端；但 Issues 零更新与安全 PR（#2590）滞留 3.5 个月，需区分"确实无问题"与"反馈渠道不畅"。

**第四层：维护消化期 / 静默期**
- **PicoClaw**：唯一活跃 Issue 为安全默认值问题，2 评论、无 fix PR；#1546 关闭但 5 个子修复最终状态待核实。
- **Moltis**：3 条 `feat(desktop)` 全部合入，但 3 条新 Issue（虚假完成、日期幻觉、Wayland 缺窗口控件）当日零响应。
- **NullClaw**：仅 1 条 provider 归属头 PR。
- **IronClaw / TinyClaw / ZeptoClaw**：当日无活动。

## 7. 值得关注的趋势信号

1. **上下文预算成为规模化使用的第一瓶颈**。CoPaw 用具体数字给出了临界点证据：#9323 中 89 个启用技能的目录约 22.6k 字符，超过该实例全部工作区提示词文件之和（约 15.2k）；#6286 中 22 个内置工具的描述每请求消耗 8–10k tokens；#9361 中两个字的确认词可注入约 1.4 万字符无关记忆。OpenClaw #143017 用 949 次生产抓包量化持久会话前缀重写的成本（21.3M cache-write tokens）。**建议**：把"记忆召回预算、技能目录预算、工具描述预算"作为一个专题统一治理，而非分散归档为 stale。

2. **升级路径是当前最集中的口碑风险点**。四个项目独立出现同一模式：OpenClaw（#203442/#213334/#181662/#207674）、Hermes（#172490）、CoPaw（#9318/#9336/#9283/#9319）、ZeroClaw 归类于缺陷类。共同特征是"升级后既有工作区、配置或插件运行时被重置"，且报告者均给出前后版本对照。**建议**：把升级路径回归测试设为发布门槛，并提供可回滚路径与文档化指引（OpenClaw #203442 明确指认文档缺失升级指引）。

3. **失败语义正在从"隐式降级"转向"必须显式"**。PicoClaw #3495 主张拦截器异常时应 fail closed 或至少显式可配置；Hermes #159540 对静默模型回退导致 USD 20.81 消耗的容忍度极低，期望显式报错而非替代；OpenClaw #227240 要求拒绝不可表示的 `--agent` id 而非静默回落到 main 权限。**建议**：为所有降级路径（模型回退、权限回落、并行委派、TTS 重试）设计显式信号与可结算状态。

4. **记忆层正在脱离核心、走向插件接口**。NanoBot PR #7444 显式设计了两个记忆钩子点（模型响应前召回上下文、回合落库后仅保存变更），并与 #7432（Hindsight，MIT 可自托管）方向契合；NanoClaw #4702 以 skill 形式提出同一诉求；CoPaw #8882 把问题推进到归档语义（引用计数 + 状态变更，引 README "Never forgets" 承诺对照用户"不断忘记且陈旧条目堆积"的反馈）；Moltis #1399 则选择本地 Markdown 并与 gateway Memory 隔离。**判断**：记忆后端的接口契约可能成为下一阶段可插拔能力的竞争焦点。

5. **可观测性是最廉价的高收益改进**。OpenClaw 明确指出社区三大痛点之一为可观测性不足（错误分类 #167609、投递状态 #183048、诊断信息），且文档与发行版不同步（#209231）已被单独指认；CoPaw #6286 与 #9323 都提供完整的数据；Hermes 用户反复批评"无警告、无回退"。**建议**：把错误分类、投递结算 CLI、状态查询与文档版本标注列为稳定性工作项，投入产出比高于新增功能。

6. **模型行为可信度开始被单独追踪**。Moltis #1398（虚假完成）与 #1400（日期幻觉）、CoPaw #9352（对自身输出的错误断言）、NanoBot #7398/#7402（漏项与编造）表明用户已把 agent 当作文件与任务的**实际操作者**，而非问答工具。**建议**：引入"动作确认 + 来源校验"类加固，并把这组问题合并为统一的高优先级追踪项。

7. **steering / 队列语义趋于统一**。NanoBot #7388 要求 steer/followup 可配置（源于"口述 2–3 段希望排队而非打断"），CoPaw #9286 把 steering 扩展至原生消息通道并恢复 Console 队列，OpenClaw #218270 已在 ACP 落地中途纠偏、#227247 把定向唤醒通知作为顶层消息投递。**判断**："agent 忙碌时新输入如何处理"正在成为跨项目共同收敛的交互原语。

8. **评审带宽而非贡献质量是新兴瓶颈**。NanoClaw 4 条超 30 天 PR 全部带 `follows-guidelines`；CoPaw #7992/#7993（XS/S 级）挂 3 个月、首次贡献者 PR #8628 挂 40 天；ZeroClaw #10407 挂 113 天、Goal 栈 60 天。**建议**：优先合入 XS/S 级 PR 以释放"新贡献者被接纳"的信号，对大型 Draft 依赖链采用"逐段合入特性分支再整体收敛"的评审策略，避免单段阻塞全栈。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 · 2026-12-18

> 数据来源：HKUDS/nanobot GitHub 仓库过去 24 小时事件（Issues 11 条、PR 25 条、版本发布 0 个）

## 1. 今日速览

- 项目保持高强度开发节奏：24 小时内 25 条 PR 更新，其中 18 条已合并/关闭，7 条仍在待合并，无新版本发布。
- Issues 侧 11 条更新，6 条新开/活跃、5 条已关闭，主要集中在 Agent 运行时可靠性（工具调用截断、MCP 兼容）和工具行为正确性（`list_dir`、cron）。
- WebUI 是今日 PR 的主战场，由一位贡献者集中推进了主题样式、Hero 视图整合、Ctrl+F 修复与 SWR 缓存四类改动；核心 Agent 层则完成了循环/运行器的可读性重构。
- 同时出现多个高质量外部信号：QQ C2C 流式回复、Hindsight 记忆后端、DeepSeek Search 查询长度上限等，指向"平台能力补齐 + 可插拔记忆"两条演进方向。
- 健康度评估：维护响应及时（多数 Issue 当日即获 1–2 条评论并关闭），但老 PR 积压（7 月/8 月提交的 #5152、#5405 今日仍在更新）需要关注。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

**已合并/关闭的核心改动（按影响面排序）：**

- **[PR #7437](https://github.com/HKUDS/nanobot/pull/7437) refactor(agent)**：重写 `nanobot/agent/loop.py` 与 `runner.py` 核心路径的可读性，针对 `_run_core`（圈复杂度 115）、`_run_agent_loop`（70）等深层嵌套闭包编排做拆分，降低后续改动的回归风险。
- **[PR #7441](https://github.com/HKUDS/nanobot/pull/7441) refactor(agent,session)**：移除 `AgentLoop` 与 `SessionModelPreset` 中的 legacy model/provider 转发属性，模型/提供商/预设选择统一由 `ModelRuntimeResolver` 负责，会话预设迁移至规范键 `_nanobot_session_preset`。
- **[PR #7440](https://github.com/HKUDS/nanobot/pull/7440) fix(tools)**：修复 `list_dir` 将仅含名为 `build` / `dist` 文件的目录误报为空，忽略列表仅作用于目录而非文件——直接闭环 Issue [#7396](https://github.com/HKUDS/nanobot/issues/7396)。
- **[PR #7450](https://github.com/HKUDS/nanobot/pull/7450) fix(webui)**：Ctrl+F 此前只过滤 prompt 标签与前 320 字符，导致无法检索助手回复；现统一匹配范围。
- **[PR #7451](https://github.com/HKUDS/nanobot/pull/7451) fix(webui)**：自动触发回复与 fallback 徽标由文本改为图标（含 `cron` / `local_trigger` / `trigger` 来源图标）。
- **[PR #7446](https://github.com/HKUDS/nanobot/pull/7446) feat(clock,webui,tui)**：内置 `clock` 工具在 WebUI ReasoningShell / TrajectoryTimeline 与 TUI 中改为展示本地时间、等待进度与中断状态，替代原始输出。
- **[PR #7442](https://github.com/HKUDS/nanobot/pull/7442)**：为 Paper / Sunset 主题添加仅限 hero 区域的微动效，兼容 `prefers-reduced-motion` 与 forced-colors。
- **[PR #7449](https://github.com/HKUDS/nanobot/pull/7449)**：主题背景延伸至 Settings、Apps/Skills/Channels、Automations、Remote Connections 页面。
- **[PR #7452](https://github.com/HKUDS/nanobot/pull/7452)**：纯前端重构，将 `/overview` 与空白 New Chat（`#/new`）统一到 Hero 页面（`WelcomeThreadViewport` + `HeroThemeScene` + `ThreadComposer`）。
- **[PR #7443](https://github.com/HKUDS/nanobot/pull/7443) chore**：扩展 agent/贡献者导航地图并增加边界漂移防护，保持 `AGENTS.md` 不变以避免每轮 prompt 膨胀。
- **[PR #6032](https://github.com/HKUDS/nanobot/pull/6032) CLOSED**：WebUI 本地可信扩展面（从本地目录发现带 `extension.json` 清单的扩展）今日关闭，标签包含 conflict。

**仍在待合并的 7 条中，重点两条：**

- **[PR #7453](https://github.com/HKUDS/nanobot/pull/7453)** fix(webui)：在 Settings 与 Chat 视图间引入按客户端作用域的 SWR 缓存，消除加载骨架闪烁与重复网络请求。
- **[PR #7444](https://github.com/HKUDS/nanobot/pull/7444)** feat(plugins)：在 gateway 中运行显式授权的扩展，为记忆插件提供"模型响应前召回上下文 + 回合落库后仅保存变更"两个钩子点——这是把记忆系统做成插件的前置能力。

**整体推进度**：本日以"WebUI 体验打磨 + Agent 核心去耦"为主，功能面净增有限但基础结构明显更清晰；插件/记忆钩子（#7444）与 WebUI 缓存（#7453）如能合并，将是下一阶段的可感知改进。

## 4. 社区热点

按评论数排序（今日均无 👍 反应）：

1. **[Issue #7388](https://github.com/HKUDS/nanobot/issues/7388) — configurable queueMode（steer / followup），5 条评论，OPEN**  
   诉求：当前会话正在处理一轮时，再发消息会中断进行中的回合（`steer` 行为）；用户口述 2–3 段内容时希望排队而非打断。这是交互语义层面的设计议题，讨论热度最高，可能影响 `AgentLoop` 的消息分发路径。

2. **[Issue #7404](https://github.com/HKUDS/nanobot/issues/7404) — 原生 QQ C2C 流式回复，4 条评论，OPEN，priority: p2**  
   诉求：QQ 用户目前必须等待完整答案。此前 #3333 因"无原生流式端点"被关闭，而腾讯现已在官方 `qqbot-node` SDK 中记录 C2C 流式能力（`stream_messages`）。属于随上游平台能力变化而"重新可行"的需求。

3. **[Issue #7434](https://github.com/HKUDS/nanobot/issues/7434) — MCP 工具调用对未实现 ping 的服务器硬失败，2 条评论，已关闭**  
   触发条件：服务器工具未声明 `readOnlyHint`/`idempotentHint` 且不实现 `ping`（返回 -32601）时，工具从未被真正调用即报 `MCP tool call failed: McpError`。当日关闭，属生态兼容性热点。

4. **[Issue #7448](https://github.com/HKUDS/nanobot/issues/7448) — AgentRunner 连续截断工具调用耗尽长度恢复，2 条评论，OPEN**  
   在 v0.5.1 与 main（`0b067dc2d`）上以 mock provider 复现；是 #5133、#7064 的后续，说明长度恢复路径仍存在边界缺陷。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高 | **[#7448](https://github.com/HKUDS/nanobot/issues/7448)** AgentRunner：重复截断的工具调用会耗尽长度恢复流程，最终无法产出不带工具调用的最终回复（已复现于 v0.5.1 与 main） | OPEN | 未见 |
| 高 | **[#7434](https://github.com/HKUDS/nanobot/issues/7434)** MCP：未实现 `ping` 的服务器所有工具调用硬失败，工具实际从未执行 | CLOSED（当日） | Issue 中未列明对应 PR |
| 中 | **[#7445](https://github.com/HKUDS/nanobot/issues/7445)** DeepSeek Search 硬编码 128 字符查询上限，而官方 API 接受 1–10,000 Unicode 字符的合法查询，长查询被拒 | OPEN | 未见 |
| 中 | **[#7433](https://github.com/HKUDS/nanobot/issues/7433)** 重复启用已启用的 cron 任务会改变截止时间：间隔任务被推迟；已到期但尚未派发的一次性提醒不会按预期派发 | CLOSED（当日） | 未见 |
| 低 | **[#7396](https://github.com/HKUDS/nanobot/issues/7396)** `list_dir` 将仅含名为 `build`/`dist` 的普通文件的目录报告为空（可能遮蔽如 `script/build` 的构建脚本） | CLOSED | ✅ **[PR #7440](https://github.com/HKUDS/nanobot/pull/7440)** |
| 低 | **[PR #7450](https://github.com/HKUDS/nanobot/pull/7450)** WebUI Ctrl+F 检索不到助手回复及长 prompt 320 字符之后的内容 | 已关闭 | 自身即修复 |

**稳定性判断**：无崩溃/数据损坏类问题；两个高严重度项都集中在"MCP 与模型输出的异常边界处理"，且均已由用户给出可复现步骤，维护者当日已响应其中一项。

## 6. 功能请求与路线图信号

| 需求 | 链接 | 纳入下一版本的可能性判断 |
|---|---|---|
| 会话 `queueMode`（steer/followup 可配置） | [#7388](https://github.com/HKUDS/nanobot/issues/7388) | 中高：讨论最多、改动局限于消息分发，但需先定语义，尚未见实现 PR |
| QQ C2C 原生流式回复（`stream_messages`） | [#7404](https://github.com/HKUDS/nanobot/issues/7404) | 中：上游 SDK 已有能力，属通道适配类工作，标 p2 |
| 可选 Hindsight 记忆后端（MIT 开源、可自托管或走云） | [#7432](https://github.com/HKUDS/nanobot/issues/7432) | 中：与 **[PR #7444](https://github.com/HKUDS/nanobot/pull/7444)** 的插件钩子（响应前召回 / 落库后保存）方向高度契合，若 #7444 合并可作为首个落地案例 |
| 手动触发型 Skill（仅用户显式调用，不被模型自动选用） | **[PR #5405](https://github.com/HKUDS/nanobot/pull/5405)** | 中：针对部署/发布等有副作用的 skill，需 `always: true` 之外的显式用户模式 |
| 最终回复附"本轮未调用工具"提示 | [#7402](https://github.com/HKUDS/nanobot/issues/7402) | 低（已关闭）：与 #7398 同属"幻觉式回答/漏项"问题 |
| 完整列举时保留所有返回文件名 | [#7398](https://github.com/HKUDS/nanobot/issues/7398) | 低（已关闭） |
| skill 触发信息位置不一致（Dream 要求放正文 vs skill-creator 要求放 description） | [#7447](https://github.com/HKUDS/nanobot/issues/7447) | 中：模板冲突，修复成本低；指向 `dream.md` 第 41 行与 `skill-creator` 指令，属提示词一致性维护 |
| WebUI 本地可信扩展面 | **[PR #6032](https://github.com/HKUDS/nanobot/pull/6032)** | 不明：今日以 `conflict` 标签关闭 |

## 7. 用户反馈摘要

- **被"过度保守的默认行为"困扰**：`list_dir`（[#7396](https://github.com/HKUDS/nanobot/issues/7396)）、DeepSeek 查询 128 字符截断（[#7445](https://github.com/HKUDS/nanobot/issues/7445)）、WebUI Ctrl+F 只查前 320 字符（[PR #7450](https://github.com/HKUDS/nanobot/pull/7450)）——用户反复指出"工具说明/文档的假设与实际能力不一致"。
- **回答内容保真度**：两名用户在同一批反馈（[#7398](https://github.com/HKUDS/nanobot/issues/7398)、[#7402](https://github.com/HKUDS/nanobot/issues/7402)）中描述了相似痛点——工具已返回完整结果（两个文件），助手只呈现其中一个；或助手声称"以下为 `docs/AGENTS.md` 内容"而文件实际为空即编造段落。用户需要可核验的过程信号。
- **交互预期**：多段指令输入场景希望排队而非打断（[#7388](https://github.com/HKUDS/nanobot/issues/7388)），说明真实使用场景偏向"连续口述/批量追加指令"。
- **上游平台变化驱动的诉求**：QQ 用户因等待完整答案而产生体验落差（[#7404](https://github.com/HKUDS/nanobot/issues/7404)），且用户主动引用了腾讯官方 SDK 文档，属高质量外部线索。
- **生态接入意愿**：用户自荐 Hindsight（[#7432](https://github.com/HKUDS/nanobot/issues/7432)）并明确对比"nanobot 目前是基于文件的记忆 + Dream"，反映项目记忆层已形成明确的插件化需求。
- **贡献者视角**：agent/贡献者导航文档的摩擦被单独作为 chore 提出（[PR #7443](https://github.com/HKUDS/nanobot/pull/7443)），维护者在 PR 中显式守住"不给每轮 prompt 增加膨胀"的底线。

## 8. 待处理积压

- **[PR #5152](https://github.com/HKUDS/nanobot/pull/5152)（创建 2026-07-28，今日仍有更新）**：`fix(subagent)` 为部分完成的子代理结果加标记，在多个后台子任务归属同一父回合时附加 `subagent_remaining_count` 并在仍有未完成通知时显示提示。标签含 `regression`，已挂置近 5 个月，建议维护者明确合入或关闭。
- **[PR #5405](https://github.com/HKUDS/nanobot/pull/5405)（创建 2026-08-16，今日仍有更新）**：manual-only skill 调用模式，带 `documentation`/`feature`/`test` 标签，已挂置 4 个月。
- **[PR #6032](https://github.com/HKUDS/nanobot/pull/6032)（创建 2026-10-04，今日关闭）**：WebUI 本地可信扩展面，因 `conflict` 关闭；若该方向仍被需要（与 #7444 的插件网关思路相关），建议重开或给出替代方案。
- **[Issue #7432](https://github.com/HKUDS/nanobot/issues/7432)（创建 2026-12-17，0 评论 0 反应）**：Hindsight 记忆后端提案目前无人回应，考虑到它与 PR #7444 的强相关性，值得维护者给出方向性答复。
- **[Issue #7445](https://github.com/HKUDS/nanobot/issues/7445) / [#7448](https://github.com/HKUDS/nanobot/issues/7448) / [#7447](https://github.com/HKUDS/nanobot/issues/7447)**：今日新开且均为 0 评论，其中 #7448 是高严重度运行时缺陷，附有明确复现脚本与 commit 指向（`0b067dc2d`），建议优先排期。

---

**维护者行动建议（基于以上数据）**：① 为 #7448 建立回归测试（mock provider + 重复截断）；② 对 #7444 与 #7432 给出组合结论，明确记忆插件的接口契约；③ 清理 #5152 / #5405 两条长期挂置 PR；④ 统一 skill 触发信息的模板约定（#7447），避免 Dream 与 skill-creator 指令冲突持续影响技能质量。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-18

## 1. 今日速览

项目处于高活跃交付期：过去 24 小时有 50 条 Issue 更新（48 条新开/活跃，2 条关闭）与 50 条 PR 更新（46 条待合并，4 条已合并/关闭），并发布 2 个版本。v1.0.7 作为补丁版一次性打包了自 v1.0.6 以来合并的 148 个 PR，同时 canary 渠道在 12 月 18 日继续滚动构建，说明主干开发与稳定发版并行推进。议题结构上，桌面端（Desktop）重构后的回归问题与 gateway/会话/语音链路的缺陷是今日绝对主线，多个 P2 级 Bug 集中在同一时间段被重新激活。没有 P0 级事故，但有 2 个 P1/P2 级、涉及计费与静默降级的风险类议题仍在持续收到关注（#159540、#167307）。整体健康度：交付节奏稳定、社区响应活跃（多条 Issue 评论数 5–20），但回归问题消化速度落后于新功能引入速度，是当前主要风险点。

## 2. 版本发布

**v1.0.7（2026-12-17）** — 补丁版本，将自 v1.0.6 以来合并的 148 个 PR 汇总为一个稳定版本，覆盖全部渠道：桌面应用（macOS .dmg/.zip、Windows 安装器、Linux AppImages）、Microsoft Store 应用、CLI、Docker 与 Hermes Cloud。
- 破坏性变更：发布说明中未标注。
- 迁移注意事项：发布说明中未提供专门迁移指引；但社区已报告与 1.0.6 升级相关的启动失败问题（见下节 #172490），建议升级前核查。

**canary.20261218T064609Z-v1.0.6（2026-12-18）** — 预发布滚动构建，附桌面端各平台下载表格（macOS Apple Silicon DMG 等）。

## 3. 项目进展

今日数据中「已合并/关闭」的 PR 为 4 条，但所展示的 15 条热门 PR 均为 OPEN 状态，因此可确认的推进信息主要来自 v1.0.7 的版本聚合（148 个 PR 已完成落地）。以下为即将进入主干的重点在途 PR，可用于判断下个版本能力边界：

| PR | 内容 | 链接 |
|---|---|---|
| #172609 | Agent：阻止被中断的流在下一轮回复中「接管」输出，修复 Stop 之后延迟流污染下一次回答、串用 turn 身份的问题（`area/streaming`，P2） | [PR #172609](https://github.com/nousresearch/hermes-agent/pull/172609) |
| #172588 | 流式 Chat Completions 在断连与重试时保留已上报的用量，涉及 `area/billing` | [PR #172588](https://github.com/nousresearch/hermes-agent/pull/172588) |
| #172643 | Gateway：压缩后把重试提示限定在当前 turn，避免旧 turn 的「动作可能已执行」告警误导用户 | [PR #172643](https://github.com/nousresearch/hermes-agent/pull/172643) |
| #172303 | 压缩过程中保持 bot 委派（`message_agent`）任务为 in-flight 任务 | [PR #172303](https://github.com/nousresearch/hermes-agent/pull/172303) |
| #172624 | Desktop：并行 worker 各获独立 Browser 标签页，避免多 worker 争抢同一页面 | [PR #172624](https://github.com/nousresearch/hermes-agent/pull/172624) |
| #172358 | Kanban：ready 卡片因 per-profile 上限被延后时写入 board 事件，避免卡片看起来「卡死」 | [PR #172358](https://github.com/nousresearch/hermes-agent/pull/172358) |
| #172506 | Gateway：把 scale-to-zero 的持久任务检查改为走存储接口，替换对 `state.db` 的裸 `sqlite3` 查询 | [PR #172506](https://github.com/nousresearch/hermes-agent/pull/172506) |
| #172159 | Toolsets：显式空的 `platform_toolsets.<platform>: []` 不再被插件 toolset 合并穿透 | [PR #172159](https://github.com/nousresearch/hermes-agent/pull/172159) |

**推进方向总结**：今日在途工作高度集中于「流式回复的会话隔离与状态一致性」「压缩/重试的 turn 边界」「多 worker 并行时的资源隔离」三条主线，属于典型的大重构（turn-boundary/streaming）收尾阶段工作。

## 4. 社区热点

**#163051（20 评论，👍4）** — *Tracker: Desktop redesign — bugs, UX problems and regressions since #152168*
https://github.com/nousresearch/hermes-agent/issues/163051
桌面新界面于 2026-12-02 成为默认后持续累积的 bug/UX 回归汇总贴，作者为 teknium1，每条记录均对照当前 `main` 复核。它是今日讨论量最高的议题，也是整个桌面端问题的入口。

**#171166（9 评论，👍2）** — Android 移动端「Send Voice Message」以普通文件附件（`voice-message-<uuid>.m4a`, `audio/mp4`）送达 gateway，从未走 STT
https://github.com/nousresearch/hermes-agent/issues/171166

**#153927（7 评论，👍2）** — CLI 附加到 Telegram 等消息平台创建的会话后，所有转发的斜杠命令被 `slash.exec` 以原始 `permission_denied` 拒绝（非本地会话源）
https://github.com/nousresearch/hermes-agent/issues/153927

**#151269（7 评论，👍1）** — 按 Enter 后立刻切换聊天会静默丢弃已提交的 prompt（报告者称当天丢失 3–4 次提交，并附测试过的修复）
https://github.com/nousresearch/hermes-agent/issues/151269

**#145200（7 评论）** — `hermes profile rename` 后 Bot Chat 回执仍绑定旧 profile，Desktop 无法打开重命名 bot 的聊天（`profile_mismatch`）
https://github.com/nousresearch/hermes-agent/issues/145200

**#171390（4 评论，👍2）** — Desktop 聊天视图停止自动跟随最新回复，reader-hold 在布局取整与输入框增长时被锁死（自 a04d75b4a2 起的回归，部分修复不足）
https://github.com/nousresearch/hermes-agent/issues/171390

**#172568（5 评论，当日新建）** — 开启 Live voice 后每条助手回复被顺序播放两次（两次 take，seed 略有差异），在 Desktop(Windows) 与 Mobile(Android) 均复现，重启不恢复
https://github.com/nousresearch/hermes-agent/issues/172568

**诉求分析**：热点并非分散的功能争论，而是高度集中在「桌面端重构后的体验回退」（四席）与「跨端输入链路断裂」（语音输入 2 项、CLI/会话权限 1 项）。用户对**静默失败**（消息被丢弃、文件被当作纯附件、无告警返回 0 结果）表现出明显更强的负面反应，这类问题虽为 P2，但用户感知强度接近 P1。

## 5. Bug 与稳定性

**P1（Windows）**
- **#156780** — Windows Startup-folder 方式安装的 gateway 在 exits 75 后不会重启（`schtasks` 拒绝创建计划任务时走该 fallback 路径）。**未见 fix PR**。https://github.com/nousresearch/hermes-agent/issues/156780

**P2 — 升级回归**
- **#172490** — 从 1.0.5 升级到 1.0.6 后，macOS 上所有 kanban managed worker 在 `owner_admitted` 后约 1 秒以 code 1 退出，报错「worker policy must bind before runtime imports」。**当日新建，未见 fix PR**。与 v1.0.7 升级路径直接相关。https://github.com/nousresearch/hermes-agent/issues/172490
- **#171390** — Desktop 自动跟随失效（回归 a04d75b4a2，部分修复 4596a3ebbf 不足）。**未见完整 fix PR**。https://github.com/nousresearch/hermes-agent/issues/171390

**P2 — 数据/计费风险**
- **#159540** — Nous Portal OAuth  refresh token 失败后，运行时从 `deepseek/deepseek-v4.1-flash-1017` **静默回退**到 `anthropic/claude-fable-5.2`，耗尽 USD 20.81 充值额度。标记 `needs-repro`、`area/billing`。**未见 fix PR**。https://github.com/nousresearch/hermes-agent/issues/159540
- **#167307** — 截断工具调用的重试会把 `max_tokens` 提到 131,072，超过本地 OpenAI 兼容服务的 65,536 上限；随后 400 被误报为「This chat is too long」，而实际对话仅约 18k token。**未见 fix PR**。https://github.com/nousresearch/hermes-agent/issues/167307
- **#172588（PR）**：断连/重试时保留已上报用量，与 billing 相关，属同方向在途修复。https://github.com/nousresearch/hermes-agent/pull/172588

**P2 — 消息丢失与恢复**
- **#151269** — Enter 后立即切会话丢 prompt（报告者附带测试过的修复，待维护者采纳）。https://github.com/nousresearch/hermes-agent/issues/151269
- **#172609（PR）**：修复 Stop 后延迟流污染下一轮回答 — 与流式稳定性直接相关。https://github.com/nousresearch/hermes-agent/pull/172609
- **#142960（PR）**：CLI 侧恢复 native receipts 与外部 turn 显示（自 2026-10-22 长期在途）。https://github.com/nousresearch/hermes-agent/pull/142960

**P2 — 语音/媒体链路**
- **#171166** — Android 语音消息被当作纯文件附件，未走 STT。https://github.com/nousresearch/hermes-agent/issues/171166
- **#172568** — TTS 每次响应重复播放两次。https://github.com/nousresearch/hermes-agent/issues/172568

**P2 — 工具与权限**
- **#153927** — CLI 附加到消息平台会话时斜杠命令全部 `permission_denied`。https://github.com/nousresearch/hermes-agent/issues/153927
- **#154216** — Desktop 连远程后端时，会话在重连/恢复后回退为 `source='tui'` 且 `user_id=None`。https://github.com/nousresearch/hermes-agent/issues/154216
- **#77423** — `search_files` 在 `target="files"` 传非 glob 模式时静默返回 0 结果，无告警无 fallback。https://github.com/nousresearch/hermes-agent/issues/77423
- **#160847** — 终端 lifecyle guard 因 >1 MiB 扫描上限与 heredoc 路径误解析，静默阻断正常命令。https://github.com/nousresearch/hermes-agent/issues/160847
- **#169538** — 并发的 dashboard MCP 测试会取消健康的冷探测，导致 HTTP 500（v1.0.2 首次观察，v1.0.3 复现）。https://github.com/nousresearch/hermes-agent/issues/169538
- **#97597** — Feishu adapter 无条件传 `extra_ua_tags`，`lark-oapi < 1.6.8` 时硬崩（TypeError）；`feishu` extra 未做版本约束。已标 `duplicate`。https://github.com/nousresearch/hermes-agent/issues/97597

**P2 — 设置与状态持久化**
- **#145297** — Desktop 插件启用/卸载仍用 30s 默认 RPC 超时，实测后端耗时 60–69s，界面无反馈。https://github.com/nousresearch/hermes-agent/issues/145297
- **#168067** — SSH/WSL 连接下取消固定的聊天会整体「复活」，连接范围切换到 stale 的 port-keyed pin 列表。https://github.com/nousresearch/hermes-agent/issues/168067

## 6. 功能请求与路线图信号

| Issue/PR | 需求 | 判断 | 链接 |
|---|---|---|---|
| #172495 | 提供读取 cron/routine **完整 prompt** 的内置工具，以便让 agent 编辑已有 cron（目前只能列表） | 当日新建、4 评论；属小而明确的工具缺口，配合 #169843 的 cron 持久化会话投递方向，较可能被纳入下一版本 | [Issue #172495](https://github.com/nousresearch/hermes-agent/issues/172495) |
| #58603 | 在 `hermes auth` 中将 Groq 与 Cerebras 识别为 provider（当前报 "Unknown provider"） | 2026-07-05 创建，长期开放，实现成本低但积压时间长 | [Issue #58603](https://github.com/nousresearch/hermes-agent/issues/58603) |
| #169843（PR） | Webapp/PWA 与移动端 **Web Push 通知** + cron 任务的持久化会话报告 | 已进入 PR 阶段，跨 `area/webapp`、`area/sessions`、cron，是该方向最成熟的一项 | [PR #169843](https://github.com/nousresearch/hermes-agent/pull/169843) |
| #170089（PR） | `hermes goals`：把报告、看板卡片与定时任务关联到 goal，度量真实进展，退役 goal 时不中断共享工作 | 与 #172631 的 Desktop goal 简报续读形成一组，goal 体系正在成形 | [PR #170089](https://github.com/nousresearch/hermes-agent/pull/170089) |
| #172631（PR） | Desktop 可从 goal 关联的任意聊天恢复上次阅读的简报 | 同上，属 goal 工作流的 UX 收尾 | [PR #172631](https://github.com/nousresearch/hermes-agent/pull/172631) |
| #163290（PR） | 委派路由支持**常驻指令与工具上限**（受 Muse Code 启发），避免子 agent 继承父 agent 全部工具 | 安全性加分项，与多 worker 隔离的 #172624 同向 | [PR #163290](https://github.com/nousresearch/hermes-agent/pull/163290) |
| #164604（PR） | Gateway access groups：按 Discord 服务器把用户/角色映射到 profile | 面向多租户 bot 运营场景 | [PR #164604](https://github.com/nousresearch/hermes-agent/pull/164604) |
| #172640（PR） | 识别 Gemini Helium 及其最小 thinking floor，正确处理 thinking effort、工具调用、成本追踪与超时 | 新模型适配，代码在当日提交 | [PR #172640](https://github.com/nousresearch/hermes-agent/pull/172640) |

## 7. 用户反馈摘要

- **最强烈的痛点是「静默丢失」**：#151269 报告者明确写出「今天丢失 3–4 次提交」，并自附修复测试；#77423 指出 `search_files` 在参数不合法时静默返回 0 结果、「无警告、无回退」；#160847 批评终端 guard 在良性原因下阻断命令时「没有用户可据以行动的标注说明」。用户能接受失败，但难以接受无提示的失败。
- **升级恐惧正在形成**：#172490 报告者给出了精确的版本与提交号对比（1.0.5 `dfc78bef` → 1.0.6 `5b65d74c`）与完整 traceback，属于高质量报障，反映出部分用户（macOS + kanban managed worker）升级即不可用。
- **成本失控的敏感性**：#159540 描述已选模型在 OAuth 失效后被静默切换，产生 USD 20.81 消耗；用户对「静默模型回退」的容忍度极低，期望显式报错而非替代。
- **跨端一致性诉求**：语音相关两类现象（#171166 移动端语音消息不当附件、#172568 TTS 双播）同时出现在 Android 移动端与 Windows Desktop，用户期望同一份会话在两端行为一致。多条相关议题都提到「跨 gateway/应用重启仍然存在」，说明不是缓存脏数据。
- **长期用户的挫败感**：#153927（2026-11-11）与 #145200（2026-10-26）均已被反复确认但未修复，且都涉及「CLI → 平台会话」「profile 重命名 → Bot Chat 回执」这类二等公民路径；#145297 指出成功后「一分钟后那一行才翻转，且没有解释」。
- **正面的社区贡献**：多条 Issue 自带复现步骤、版本号、提交哈希乃至已测试的修复补丁（#151269、#172490、#171390、#159540），说明核心用户群具备调试能力，维护者采纳这些补丁可显著降低修复成本。

## 8. 待处理积压

按「长期未闭合 + 影响面大 + 至少 3 条评论/明确复现」排序，建议维护者本周重点关注：

1. **#58603** — Groq/Cerebras 未被识别为 provider（2026-07-05 创建，6 评论，跨 `area/auth`、`area/config`）。已开放 5 个多月。https://github.com/nousresearch/hermes-agent/issues/58603
2. **#142960（PR）** — CLI 恢复 native receipts 与外部 turn 显示，2026-10-22 创建，仍 OPEN，是原生输入恢复两个「canonical gap」的收口。https://github.com/nousresearch/hermes-agent/pull/142960
3. **#97597** — Feishu adapter 硬崩（`lark-oapi < 1.6.8`）且 `feishu` extra 未做版本约束，2026-08-29 创建，已标 `duplicate` 与多个 sweeper 风险标签，但 4 条评论仍在增加。https://github.com/nousresearch/hermes-agent/issues/97597
4. **#77423** — `search_files` 非 glob 模式静默返回 0，2026-08-03 创建，属 agent 工具可信度问题。https://github.com/nousresearch/hermes-agent/issues/77423
5. **#145200** — profile rename 后 Bot Chat 回执 `profile_mismatch`，2026-10-26 创建，7 评论，Desktop 无法打开重命名 bot 的聊天。https://github.com/nousresearch/hermes-agent/issues/145200
6. **#145297** — Desktop 插件开关/卸载 30s RPC 超时，实测 60–69s，2026-10-27 创建。https://github.com/nousresearch/hermes-agent/issues/145297
7. **#153927** — CLI 附加消息平台会话时斜杠命令全部被拒（2026-11-11，7 评论，👍2）。https://github.com/nousresearch/hermes-agent/issues/153927
8. **#160847** — 终端 lifecycle guard 静默阻断（2026-11-27）。https://github.com/nousresearch/hermes-agent/issues/160847
9. **#159540** — 静默模型回退导致计费消耗，标记 `needs-repro`，需要复现环境协助才能推进。https://github.com/nousresearch/hermes-agent/issues/159540
10. **#163051** — Desktop 重构回归 tracker（2026-12-02 起，20 评论），本身非缺陷但应作为 v1.0.8 的验收清单驱动收敛。https://github.com/nousresearch/hermes-agent/issues/163051

**数据说明**：本日报仅基于所提供的 GitHub 数据生成。PR 条目未提供评论数（显示为 undefined），故社区热度排序以 Issue 为准；「已合并/关闭的 4 条 PR」未在展示清单中出现，无法逐条列出，因此第 3 节以在途 PR 与 v1.0.7 的 148 PR 聚合作为进展依据。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-12-18

## 1. 今日速览

- 今日整体活跃度**偏低**：过去 24 小时仅 1 条 Issue 更新（新开/活跃 1，关闭 0）、2 条 PR 更新（待合并 1，已合并/关闭 1），无新版本发布。
- 唯一活跃 Issue [#3495](https://github.com/sipeed/picoclaw/issues/3495) 指向一个安全/稳定性隐患：`HookManager.BeforeTool` 在拦截器报错或超时时「fail open」，直接返回 `HookActionContinue` 放行工具调用。
- PR 侧一进一出：长期挂起的合并型 PR [#1546](https://github.com/sipeed/picoclaw/pull/1546)（整合 #1480/#1479/#1478/#1473/#1467）已关闭；`whatsapp_native` 405 修复 PR [#3488](https://github.com/sipeed/picoclaw/pull/3488) 仍为 OPEN 且被标记 `[stale]`。
- 今日没有任何功能发布或版本里程碑推进，项目处于**维护消化期**；需要关注的是：关闭的 #1546 是否已真正落地、以及 hooks 放行行为的修复排期。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

| PR | 状态 | 作者 | 创建 | 更新 | 说明 |
|---|---|---|---|---|---|
| [#1546](https://github.com/sipeed/picoclaw/pull/1546) `fix: merge PR #1480 #1479 #1478 #1473 #1467` | CLOSED | xuwei-xy | 2026-03-14 | 2026-12-18 | 将 5 个 open PR 的修复合并到一处 |

- **#1546 今日关闭**，是今日唯一实质性的 PR 动作。该 PR 从 2026-03-14 创建，历时约 9 个月在今日更新/关闭，属于长周期积压项的清理。其摘要仅说明「Merges fixes from open PRs #1480 #1479 #1478 #1473 #1467」，未给出具体改动与验证结果，因此**无法确认这 5 个修复是否已进入主干**；从状态为 CLOSED 而非明确的合并记录看，建议维护者确认对应修改是否有替代 PR 承接，否则这 5 个修复存在回落为未处理的风险。
- 今日**无新增功能 PR、无非破坏性变更说明**，项目整体向前的推进量在本次数据中接近于零，主要价值在于存量合并请求的收敛。

## 4. 社区热点

- **Issue [#3495](https://github.com/sipeed/picoclaw/issues/3495)**（2 条评论，0 👍，创建 2026-12-14，更新 2026-12-17）是今日唯一有评论的条目，也是讨论度最高的 Issue。标题明确指向 fail-open 行为：当注册在 `HookManager.BeforeTool` 上的 `ToolInterceptor` 返回错误或超时，`BeforeTool` 忽略失败并返回 `HookActionContinue`，使得工具调用继续执行；而摘要中被截断的部分提示这与「健康拦截器」的行为不一致。
  - **背后诉求**：hooks 属于扩展/管控层（用于审计、拦截、策略校验），用户期望的是**默认拒绝（fail closed）或至少显式可配置**的语义，而不是静默放行。这是一个关于**安全默认值 vs. 可用性权衡**的经典诉求，对个人 AI 助手类项目尤为敏感，因为工具调用往往直接触及本机文件与命令。
- **PR [#3488](https://github.com/sipeed/picoclaw/pull/3488)**（OPEN，标记 `[stale]`）是今日另一个被更新的条目，反映 whatsapp 渠道的持续不可用问题，用户侧的关注点是「修复能否及时合入」。
- 两条 PR 的评论数在数据中均缺失（`undefined`），👍 数均为 0，说明**社区互动强度整体很弱**，今日并无高热度争论。

## 5. Bug 与稳定性

按严重程度排序：

1. **[高] Hook 拦截器异常时 fail open** — [#3495](https://github.com/sipeed/picoclaw/issues/3495)（OPEN）
   - 触发条件：`BeforeTool` 上的 `ToolInterceptor` 抛错或超时。
   - 影响：拦截器失效时工具调用被放行，管控/安全策略在最需要生效的时刻反而失效。
   - Fix PR：**暂无**，由 Tardfyou 于 2026-12-14 报告，已有 2 条评论但尚无修复提交。
2. **[中] `whatsapp_native` 返回 405 Client Outdated** — PR [#3488](https://github.com/sipeed/picoclaw/pull/3488)（OPEN，`[stale]`）
   - 影响：该渠道无法正常连接，属功能可用性缺陷（非崩溃）。
   - Fix PR：**有候选修复 PR 但尚未合并**，且已被自动/人工标记 stale，存在被搁置风险。

今日无新增崩溃类或回归类 Bug 报告。

## 6. 功能请求与路线图信号

- 今日**无新增功能请求（feature request）类 Issue**。
- 与路线图相关的可观察信号仅有一条：#3495 隐含的对 hooks 语义的需求——即需要一个「拦截器失败时默认拦截」的策略，可能表现为新增配置项（fail-open / fail-closed 开关）或对 `BeforeTool` 默认行为的修正。这是一个小范围、低风险的行为约定变更，**具备进入下一维护版本的合理性**；但由于本次数据中不存在对应 PR，是否纳入暂无证据。
- 渠道兼容性方面，#3488 的修复若合并，属于「恢复已有功能」而非新特性，不会改变路线图方向。

## 7. 用户反馈摘要

- 从 #3495 的 2 条评论及正文可提炼的痛点：用户依赖 interceptor 做前置管控，实际遇到的是**错误被吞掉、调用仍放行**，导致「以为有钩子保护、实际没有」的隐性风险；诉求是失败语义可预期。
- 从 #3488 可提炼的使用场景：通过 `whatsapp_native` 接入 WhatsApp 的用户受到客户端版本校验（405 Client Outdated）影响，期待维护者持续跟进上游协议变化。
- 本次数据未包含评论正文与任何点赞/负面情绪指标（全部 PR 👍 为 0，Issue 👍 为 0），因此**无法量化整体满意度**，以上仅基于摘要与标签推断，不代表社区全貌。

## 8. 待处理积压

- **PR [#3488](https://github.com/sipeed/picoclaw/pull/3488)**（`whatsapp_native` 405 修复）：创建于 2026-12-10，已标 `[stale]`，需决定合并、请求修改或关闭，避免有效修复永久悬挂。
- **PR [#1546](https://github.com/sipeed/picoclaw/pull/1546)**：虽已 CLOSED，但其承接的 [#1480](https://github.com/sipeed/picoclaw/pull/1480)、[#1479](https://github.com/sipeed/picoclaw/pull/1479)、[#1478](https://github.com/sipeed/picoclaw/pull/1478)、[#1473](https://github.com/sipeed/picoclaw/pull/1473)、[#1467](https://github.com/sipeed/picoclaw/pull/1467) 五个 PR 的最终状态需要核对，确认修复没有因关闭合并 PR 而丢失。
- **Issue [#3495](https://github.com/sipeed/picoclaw/issues/3495)**：作为唯一有实质风险说明的活跃 Issue，尚无 fix PR 且无维护者明确的处置结论，建议尽快给出取舍（修复默认行为 / 提供开关 / 明确文档化当前语义）。

---

**数据说明**：本报告全部结论基于所提供的数据快照；PR 评论数字段缺失、摘要文本存在截断（#3495 与 #3488 均未完整展示），相关判断已标注为待核实。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-18

## 1. 今日速览

- 过去 24 小时共 19 宗变更：7 条 Issue 更新（6 活跃/新开，1 关闭）、12 条 PR 更新（10 待合并，2 已合并/关闭），无新版本发布。
- 活跃度评估：**中等偏高**。新提交流集中在三条主线——消息发送者解析与权限模型（#4707/#4709/#4710）、任务调度与容器生命周期（#4697/#4698/#4699/#4700）、以及通道/线程回复语义（#4703/#4704）。
- 唯一关闭的 Issue 是 [onecli 错误处理缺陷 #4642](https://github.com/nanocoai/nanoclaw/issues/4642)；当日关闭的 PR（#4703、#4704）均为 Slack/Teams 通道线程回复相关，随后出现针对"已删除线程"的后续修复表示，通道能力正在快速打磨。
- 出现两条机器人自动提交的加固镜像刷新 PR（[#4701](https://github.com/nanocoai/nanoclaw/pull/4701)、[#4705](https://github.com/nanocoai/nanoclaw/pull/4705)），说明 agent 镜像供应链流水线在正常运转。
- 风险信号：多条修复 PR 仍处于 OPEN 状态，且已存在从 11 月中旬挂起的旧 PR（#4392、#4395、#4416），评审带宽可能成为瓶颈。

## 2. 版本发布

无新版本发布，今日无破坏性变更或迁移注意事项需要传达。

## 3. 项目进展

今日已合并/关闭的 2 条 PR，均来自同一作者，围绕"任务回复的线程语义"：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#4703](https://github.com/nanocoai/nanoclaw/pull/4703) `feat(tasks): answer a task in the thread it was asked from` | CLOSED | 从聊天线程创建的定时任务，回复回投到原线程而非频道顶层；原线程失效时回退一次到频道顶层。 |
| [#4704](https://github.com/nanocoai/nanoclaw/pull/4704) `feat(channels): tell a send into a deleted thread apart` | CLOSED | 为 Slack / Teams 适配器提供"已删除线程"分类器，使任务回复在源线程被删时可回退到频道顶层。 |

**整体判断**：这两条构成一组完整功能——先建立"回复回原线程"的语义，再补上线程被删除时的降级路径。对多通道用户而言，这是可感知的交互质量提升。但"向前迈进的量"有限：今日的核心工作量仍堆积在未合并的 PR 队列（10 条待合并），当日净推进主要体现在这一条线程回复特性上。

## 4. 社区热点

今日**评论数为 0 的占绝大多数**，互动数据整体冷淡，唯一有互动记录的是已关闭的 Issue：

- [#4642 [CLOSED] onecli 错误处理/传播存在问题](https://github.com/nanocoai/nanoclaw/issues/4642) — 2 条评论，0 👍，作者 FlorianHeigl，2026-12-06 创建，12-17 更新。
  诉求核心：首次启动时 onecli 返回的**任何**错误都被当作"默认口令错误"，与实际错误信息无关，导致用户拿不到真实失败原因。这是一个典型的"错误分类吞掉诊断信息"问题，属于可观测性而非功能性故障。

其余高关注度变更虽无评论，但聚集度明显，可视为"作者侧热点"：

- 同一作者 glifocat 在 12-18 一天内同时提交 Issue [#4707](https://github.com/nanocoai/nanoclaw/issues/4707)、Issue [#4708](https://github.com/nanocoai/nanoclaw/issues/4708)、PR [#4709](https://github.com/nanocoai/nanoclaw/pull/4709) 与 PR [#4710](https://github.com/nanocoai/nanoclaw/pull/4710)，四者围绕同一条设计主线——**发送者身份解析**。这构成今日最集中的设计议题。
- 同一作者 drsmk238 在 12-17 提交两条 Issue（#4697、#4698）并配套提交两条 fix PR（#4699、#4700），形成"问题—修复"闭环齐全的一组，显示他具备完整的报障与修复能力，是当前项目的高价值贡献者。

## 5. Bug 与稳定性

按严重程度排列：

**高 —— 容器泄漏 / 资源不受管**
- [#4697 Waking a closed task session spawns a container that the sweep never stops](https://github.com/nanocoai/nanoclaw/issues/4697)（OPEN，main@9acb292e，Linux / Raspberry Pi OS arm64）
  现象：一次性任务的容器持续运行并闲置超过一天，清理（sweep）从未停止它。
  ✅ **已有 fix PR**：[#4699 `fix(host): a wake never leaves a container running for a closed session`](https://github.com/nanocoai/nanoclaw/pull/4699) — 唤醒不再为已关闭会话启动无人监管的容器，且关闭后到达的回答仍能送达 agent。这是今日最值得优先观看的一条。

**中 —— CLI 状态显示错误（误导性状态）**
- [#4698 `ncl tasks list` 将已完成的一次性任务显示为 pending](https://github.com/nanocoai/nanoclaw/issues/4698)（OPEN，main@9acb292e，同上平台）
  现象：任务已完成，但直到下一次 host sweep 才更新状态。
  ✅ **已有 fix PR**：[#4700 `fix(tasks): list and get see runs that finished since the last sweep`](https://github.com/nanocoai/nanoclaw/pull/4700) — 容器 ack 后即判定为完成，不再依赖后续 sweep。
  影响面：会让用户误以为任务仍在排队，可能在自动化脚本中造成重复触发。

**中 —— 错误信息被吞（已关闭）**
- [#4642 onecli 首次启动错误一律被判为口令错误](https://github.com/nanocoai/nanoclaw/issues/4642)（CLOSED，2 条评论）
  已关闭，但摘要显示问题成立；建议确认是否有对应 PR 落地，避免"关了但没修"。

**中 —— 跨会话回复被误读（旧 PR 未合并）**
- [#4392 `send_message` 会把目的地 agent 的消息盖上另一段对话的戳](https://github.com/nanocoai/nanoclaw/pull/4392)（PR 针对 bug，2026-11-15 创建，OPEN，今日仍在更新）
  问题：A 问 B，B 的回复返回时会带错来源，导致 agent 把兄弟会话的已回复消息当成未回复。已挂起超过一个月。

**中 —— 跨会话上下文复制显示不清**
- [#4395 `ncl sessions history` 未把跨会话副本标记出来](https://github.com/nanocoai/nanoclaw/pull/4395)（PR 针对 bug，2026-11-15 创建，OPEN，今日更新）
  问题：agent 会把兄弟会话已送达的回复当作未应答消息。

**中低 —— WhatsApp 审批回复识别不全**
- [#4416 `answerPendingQuestion` 仅在全条回复恰好等于命令时匹配](https://github.com/nanocoai/nanoclaw/pull/4416)（PR 针对 bug，2026-11-16 创建，OPEN，今日更新）
  问题：`/approve` 后带备注、或前置 RTL 控制符的回复被当作普通聊天，审批卡无法应答。

## 6. 功能请求与路线图信号

**信号强 —— 发送者身份与权限模型（最可能进入下一版本）**
- Issue [#4707 [hardening] 仅按平台 id、并在通道自身前缀下解析消息发送者](https://github.com/nanocoai/nanoclaw/issues/4707)（OPEN，glifocat，2026-12-18）
  理由：谁发的消息决定其 roles 与 memberships，因此发送者解析（`extractAndU…`）是权限边界问题；作者明确声明非可利用漏洞、可公开讨论。
  📌 **同日已有配套 PR**：[#4709（主干）](https://github.com/nanocoai/nanoclaw/pull/4709) 与 [#4710（channels 分支侧）](https://github.com/nanocoai/nanoclaw/pull/4710)。#4709 说明解析只从适配器上报的平台 id 出发、始终使用消息所属通道前缀，并**迁移已有 id 以保证无人丢失角色**；#4710 复用了同一批核心提交并加了适配器改动。三者同日齐发，落地概率高。

**信号中 —— 多通道身份合并**
- Issue [#4708 [capability] 允许运维者把多个 user id 标记为同一个人](https://github.com/nanocoai/nanoclaw/issues/4708)（OPEN，glifocat，2026-12-18）
  场景：一个 agent 同时服务 WhatsApp 与 Telegram，兼作通道降级备份。各通道给出不同 user id，对访问控制正确，但与"同一个人"的期望冲突。属于身份模型的下游需求，需等 #4707/#4709 的权限模型定型后再做，短期内不会进版。

**信号中 —— 长期记忆作为 skill（生态集成请求）**
- Issue [#4702 [capability] Hindsight 长期记忆作为 skill](https://github.com/nanocoai/nanoclaw/issues/4702)（OPEN，benfrank241，2026-12-17）
  提案方即 Hindsight 作者，介绍其为 MIT 开源、可自托管或走云的 agent 记忆系统；指出 NanoClaw 现有记忆基于 Markdown 文件。这是来自外部项目作者的集成请求，属于 `delivery/skill` 类别。

**信号中 —— 新模型供应商 skill**
- PR [#4442 `feat(skills): add /add-antigravity with its own payload`](https://github.com/nanocoai/nanoclaw/pull/4442)（OPEN，2026-11-17，kennethleungty）
  新增 `/add-antigravity` 供应商 skill，让 agent group 跑在 Google Antigravity CLI（`agy`）与 Gemini 模型上，可通过 `ncl groups config update --provider antigravity…` 逐组切换。这是"供应商可插拔"路线延续，已挂起一个月。

**文档缺口 —— 会阻塞贡献者**
- Issue [#4706 `self-customize` skill 文档描述的 builder 工作流无法改动 runner 源码](https://github.com/nanocoai/nanoclaw/issues/4706)（OPEN，aryatafvizi，2026-12-18）
  `container/skills/self-customize/SKILL.md` 中"Workflow: Code Changes via Builder Agent"一节与 RSS 示例所描述的源码修改，在当前提交的代码中不受支持。**这是本次日报中对项目健康度最有价值的负向信号**：官方 skill 文档引导了不可行的路径，会浪费新贡献者时间并产出无效 Issue/PR。

## 7. 用户反馈摘要

从各 Issue 正文（今日多数无评论，故以描述者自述为准）提炼：

**真实痛点**
1. **诊断信息被吞**：FlorianHeigl（#4642）反馈 onecli 首启时所有错误都被归因为口令错误——用户无法区分是密码错、网络错还是依赖缺失。
2. **同一人被识别为多人**：glifocat（#4708）用 WhatsApp + Telegram 双通道接入一个 agent，"每个通道给我一个不同 user id"，而他的诉求正是"一个通道挂了还有另一个入口"——即把多通道同时当冗余用，此时身份割裂直接削弱冗余价值。
3. **记忆可迁移性**：benfrank241（#4702）指出 NanoClaw 记忆是 Markdown 文件，其 Hindsight 提供另一套记忆方案，隐含诉求是记忆后端可替换。
4. **文档与代码脱节**：aryatafvizi（#4706）按官方 skill 文档尝试改 runner 源码，发现当前提交不支持。

**使用场景画像**
- 边缘/低配自托管：drsmk238 的复现环境为 Raspberry Pi OS（Debian 13）+ arm64 + Docker 29 + systemd user service，并指定 `main@9acb292e`。说明 NanoClaw 已实际部署在树莓派这类长期在线、低算力的家庭服务器上，"容器不退出"（#4697）在此环境下尤其伤——直接暴露为长期资源占用。
- 多通道协同：WhatsApp / Telegram / Slack / Teams 均被真实使用；glifocat 强调权限与成员关系，Koshkoshinsk 关注线程回复位置。

**满意/不满意**
- 不满意点集中在：可观测性（错误归因）、资源治理（无人监管容器）、状态一致性（CLI 显示滞后）、文档准确性。
- 未观察到对功能本身的正面评价或负面情绪；今日数据以问题报告为主，缺少公开的用户满意度信号。

## 8. 待处理积压（提醒维护者关注）

| 条目 | 时长 | 说明 |
|---|---|---|
| [#4392 `fix(agent-runner): send_message stamps the destination agent's own message`](https://github.com/nanocoai/nanoclaw/pull/4392) | 2026-11-15 创建，**33 天未合并** | 带 `follows-guidelines` 与 `PR: Fix` 标签，今日仍在更新（无冲突、无弃用迹象）。跨 agent 通信已损一月，建议优先评审。 |
| [#4395 `fix(cross-session-context): mark cross-session copies in ncl sessions history`](https://github.com/nanocoai/nanoclaw/pull/4395) | 2026-11-15 创建，**33 天** | 同样带 `follows-guidelines`，与 #4392 同作者、同主题域（跨会话回复语境），建议打包评审。 |
| [#4416 `fix(whatsapp): answer a question from "/option"…`](https://github.com/nanocoai/nanoclaw/pull/4416) | 2026-11-16 创建，**32 天** | WhatsApp 审批卡应答失效，影响核心交互路径。 |
| [#4442 `feat(skills): add /add-antigravity with its own payload`](https://github.com/nanocoai/nanoclaw/pull/4442) | 2026-11-17 创建，**31 天** | 涉及 containers / providers / setup-installation / skills 多域，评审成本高但价值明确。 |
| [#4706 self-customize skill 文档失效](https://github.com/nanocoai/nanoclaw/issues/4706) | 今日新开 | 虽非积压，但属"低成本高收益"修复项：改一段文档即可阻止后续贡献者走错路，建议当日或次日处理。 |

**流程观察**：4 条超过 30 天的 PR 均为社区贡献且带 `follows-guidelines` 标签，说明瓶颈不在贡献质量而在评审带宽。另需注意 #4709 与 #4710 为同一改动的双分支版本（core commits 相同、适配器不同），合并时需明确哪一个作为落地点，避免重复合入或测试覆盖遗漏。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报 · 2026-12-18

## 1. 今日速览

- 项目今日活跃度**偏低**：24 小时内新增/活跃/关闭 Issue 0 条，无版本发布，无 PR 合并或关闭。
- 唯一动态是 1 条处于 OPEN 状态的 PR #1103，且为当日创建、当日更新，尚待审查。
- 今日变更集中在 `web_search` 工具的 Perplexity 请求归属头，属小幅增强，不涉及核心架构或破坏性变更。
- 因无任何 Issue 记录、评论与反应数据（PR 评论数为 undefined，👍 为 0），今日不存在可量化的社区讨论热度。
- 整体健康度：**稳定但静默**，适合维护者利用空窗期清理积压与推进 PR 审查。

## 2. 版本发布

无（过去 24 小时无新版本发布，亦无历史 Releases 记录可引）。

## 3. 项目进展

今日**无已合并/关闭的 PR**，项目未产生可确认的功能推进或缺陷修复。

唯一待审查项：

- **PR #1103 [OPEN] feat(web_search): add X-Pplx-Integration header to Perplexity requests**
  - 作者：qirh ｜ 创建/更新：2026-12-18 ｜ 链接：nullclaw/nullclaw PR #1103
  - 内容：在 `src/tools/web_search_providers/perplexity.zig` 中为 Perplexity Search API 请求添加 `X-Pplx-Integration: nullclaw` 归属标识头。
  - 参照实现：沿用 `src/providers/openrouter.zig` 向 OpenR...(原文截断) 发送归属头（`HTTP-Referer` / `X-Title`）的既有模式。
  - 性质：一致性/可观测性改进，改动面收敛于单一 provider 文件，风险较低。

## 4. 社区热点

今日**无社区热点**：Issues 更新 0 条，PR 评论数与反应数均为 0（PR #1103 👍: 0）。

可评估的潜在诉求只有 PR #1103 一条——让各 provider 的请求携带可识别的集成归属头，便于服务端区分客户端来源。该诉求目前仅由单一贡献者提出，尚无社区响应。

- 链接：nullclaw/nullclaw PR #1103

## 5. Bug 与稳定性

今日**无 Bug、崩溃或回归问题报告**（Issues 更新 0 条，无 fix PR）。

- 严重程度：无（不适用）。
- 说明：不可据此推断项目无潜在缺陷，仅表示当日无公开报告。

## 6. 功能请求与路线图信号

今日**无 Issues 层面的新功能请求**。可识别的路线图信号仅来自 PR #1103：

- **信号**：为上游 API（Perplexity Search）补充归属/署名头，与 OpenRouter 的 `HTTP-Referer` / `X-Title` 做法保持风格统一。
- **判断依据**：PR 摘要明确说明是"matching how openrouter.zig sends attribution headers"，属对齐既有约定的增量特性，非新功能路线。
- **可能纳入下一版本**：若被审查通过，该改动可在下次发布中合入；具体版本号无数据支撑。

## 7. 用户反馈摘要

今日**无用户反馈可提炼**：Issues 区域为空，PR 无评论（评论数 undefined）。

- 真实用户痛点、使用场景、满意/不满意评价：**数据缺失**，本次报告不作推断。

## 8. 待处理积压

今日数据仅包含 1 条 PR 且为当日新建，**无法识别长期未响应的重要 Issue 或 PR**，亦无超期项可量化。

需关注项：

- **PR #1103**（OPEN，2026-12-18 创建）：唯一在途改动，建议维护者安排审查，避免堆积为新的积压项。
  - 链接：nullclaw/nullclaw PR #1103

> 数据说明：本次日报仅基于所提供的 2026-12-18 GitHub 数据快照；Issues 总数、PR 评论数、历史 Releases 等信息在源数据中为空或未提供，相关部分按缺失处理，未作补充推断。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-12-18

> 数据来源：netease-youdao/LobsterAI GitHub 活动（过去 24 小时）

---

## 1. 今日速览

- **活跃度：中高。** 过去 24 小时无 Issue 新开/活跃/关闭，但 PR 活动密集：10 条 PR 更新，其中 8 条已合并/关闭、2 条仍待合并。
- 发布新版本 **2026.12.17**，引入 DeepSeek Harness `0.3.0-rc.3` 与 Electron `43.9.2`，并带来 DSH 插件工作台、原生 `/goal` 与 `/plan` 模式、侧边栏终端标签、可视优先 PPT 创作套件、开源鸿蒙伴生 App 及跨设备桌面会话权限等能力。
- 今日关闭的 PR 高度集中在**远程同步稳定性**、**移动端（Android/iOS/鸿蒙）体验**、**会话恢复与目标轮次限制**三条主线，多为修复型提交，未见新增 Issue，说明社区反馈正处于低潮期，团队进入修复与打磨阶段。
- 需关注：两条长期挂起的 PR（#2590 安全加固、#1181 会话列表隐藏）今日被重新触及，前者已挂三个月余。
- 整体健康度良好：发布节奏明确、修复闭环率高（8/10），但 Issues 互动为空白，用户侧信号缺失。

---

## 2. 版本发布

### LobsterAI 2026.12.17 — [Release 页面](https://github.com/netease-youdao/LobsterAI/releases)

**更新内容（依据 release notes）：**

| 类别 | 内容 |
|---|---|
| 运行时升级 | DeepSeek Harness `0.3.0-rc.3`、Electron `43.9.2` |
| Agent 能力 | DSH 插件工作台；原生 `/goal`、`/plan` 模式 |
| 桌面端 | 侧边栏内置终端标签；原生可视优先 PPT 创作套件 |
| 跨端 | 开源鸿蒙（HarmonyOS）伴生 App |
| 权限与同步 | 跨设备桌面会话权限 |

**破坏性变更与迁移注意事项：**
- 官方 release notes 中**未声明任何破坏性变更**，也未给出迁移步骤。
- 需自行留意的风险点（基于本次变更的性质推断）：
  - DeepSeek Harness 为 `0.3.0-rc.3`，属 **release candidate** 预发布版本，插件工作台的行为与插件契约可能仍会变动。
  - Electron 主版本升级至 `43.9.2`，桌面端需关注原生模块与系统权限（跨设备会话权限为新引入能力）的兼容表现。
  - 鸿蒙伴生 App 为新开源组件，属首次对外提供，建议关注首次连接的配对与权限授予流程。
- 建议：升级前备份会话数据；如需稳定基线可暂留上一版本，等待 `0.3.0` 正式版。

---

## 3. 项目进展

今日 8 条 PR 被合并/关闭，聚焦三条主线：

**A. 远程同步链路稳定性（关键修复）**
- [#3478](https://github.com/netease-youdao/LobsterAI/pull/3478) `fix(remote)`: 打破同步重发布、对账与日志监听三类循环。具体做法是从 `run.updated`、`approval.updated`、`question.updated` 的本地去重哈希中剥离会话级 `controlVersion`，避免无关控制编辑触发未变更历史 run/decision 的 **O(N²) 重复发布**。—— 这是本次最具性能价值的修复。
- [#3477](https://github.com/netease-youdao/LobsterAI/pull/3477) `fix(remote)`: 合并活跃同步期间的写入（同时尊重紧急命令与注册退避），在新会话轮询前等待本地快照稳定；手动停止意图在终端清理后仍被保留。

**B. 移动端体验与预览**
- [#3474](https://github.com/netease-youdao/LobsterAI/pull/3474): 修复 Android/iOS/鸿蒙思考档位选中行错位、iOS Quick Look 显示原始文件名；Electron 主进程在远程同步检查期间让出事件循环；移动端不再把工具输出预览当作回复，并过滤 POPO 回复中的 DeepSeek 内部推理内容。
- [#3476](https://github.com/netease-youdao/LobsterAI/pull/3476): 离线 HTML 预览在可选远程资源不可用时保留本地样式与图片；处理带引号的 CSS 路径与 `srcset` URL 中的逗号；iOS 预览允许同源 HTML base URL 以加载相对资源；审批与问答等待窗口延长至**一小时**。
- [#3472](https://github.com/netease-youdao/LobsterAI/pull/3472): 在已有桌面会话中确认模型切换、按需解释变更、调整推理深度时保持选择器开启；改进 Android 平板布局；优先连接已连接的电脑。
- [#3475](https://github.com/netease-youdao/LobsterAI/pull/3475) `chore(android)`: 版本号 `1.0.3 (10)`，仅改动 `apps/android/app/build.gradle` 两处字段，**未在本地构建 Android 安装包**。

**C. DSH 会话与目标/计划能力**
- [#3473](https://github.com/netease-youdao/LobsterAI/pull/3473): 切换会话时保留计划评审反馈；修复 DSH 重复注册工作区导致的对话中断并支持远程会话恢复；创建目标时遵守用户指定的轮次上限；鸿蒙端用 Preview Kit 预览 Office 文件。验证含 16 项鸿蒙附件预览与图库测试。

**D. 消息通道**
- [#3479](https://github.com/netease-youdao/LobsterAI/pull/3479) `feat(popo)`: 解析 POPO 语音消息（`msgType: 141` 或缺省 `audioInfo` 载荷，含 JSON 字符串形式的 `audioInfo`/`quoteInfo`），优先使用 POPO 服务端 `voiceConten…`。

**净推进：** 8 个 PR 中 7 条为修复型、1 条为小功能（POPO 语音），加上一个新版本。项目在功能面（DSH 工作台、鸿蒙端、PPT 套件）完成了一次较大跨越，随后以同步与移动端稳定性修复收尾。

---

## 4. 社区热点

今日无 Issues 讨论，PR 评论区数据（评论数在数据源中为 `undefined`）与点赞数均为 **0**，**无实质社区互动热点**。

仅有的"关注度"信号来自两条被重新触及的老 PR：

- [#2590 · OPEN](https://github.com/netease-youdao/LobsterAI/pull/2590) — 作者 TimotheeHolland，创建于 **2026-09-01**，今日更新。[area: main, area: openclaw] `fix(security)`: 加固 MCP stdio 命令与外部 URL 边界。摘要指出：MCP 的 stdio 命令与参数会从表单、JSON 导入与配置同步流入 DSH MCP 规格，**未做 shell 元字符或命令路径校验**；渲染进程提供的 URL 亦**未经校验**直接传入 `shell.openExternal`。—— 这是两个明确的注入面/逃逸面，涉及本地命令执行与外部协议唤起风险。
- [#1181 · OPEN, stale](https://github.com/netease-youdao/LobsterAI/pull/1181) — 作者 Noodles006，创建于 **2026-04-01**，今日更新。`fix(cowork)`: 隐藏 OpenClaw 主 agent 会话。背景是内部用于 heartbeat/cron 路由的 main agent session 以硬编码 `[OpenClaw]` 标题出现在用户可见的 Cowork 会话列表中，造成困惑；修复方式是新增 `hidden` 字段。

**诉求分析：** 两条均为"该合未合"的开放 PR，其中 #2590 属安全议题且已滞留三个多月，应被视为维护者优先级问题而非社区热度问题。

---

## 5. Bug 与稳定性

今日 **Issues 报告中无新增 Bug/崩溃/回归条目**（Issues 更新 0 条）。以下稳定性问题均由今日 PR 摘要体现，均已附带修复：

| 级别 | 问题 | Fix PR | 状态 |
|---|---|---|---|
| 高 | 同步重发布与日志监听形成循环，`controlVersion` 触发 O(N²) 历史 run 重复发布（性能退化，长时间会话可能明显拖慢） | [#3478](https://github.com/netease-youdao/LobsterAI/pull/3478) | 已关闭 |
| 高 | 远程同步写入未被合并、手动停止意图丢失、新会话轮询前快照不稳定 | [#3477](https://github.com/netease-youdao/LobsterAI/pull/3477) | 已关闭 |
| 中 | DSH 重复注册工作区导致对话中断；远程会话无法恢复 | [#3473](https://github.com/netease-youdao/LobsterAI/pull/3473) | 已关闭 |
| 中 | 移动端将工具输出预览误当作回复；POPO 回复中泄漏 DeepSeek 内部推理内容 | [#3474](https://github.com/netease-youdao/LobsterAI/pull/3474) | 已关闭 |
| 中 | 离线 HTML 预览中本地样式/图片丢失；带引号 CSS 路径与 `srcset` 逗号解析失败 | [#3476](https://github.com/netease-youdao/LobsterAI/pull/3476) | 已关闭 |
| 低 | Android/iOS/鸿蒙思考档位选中行错位；iOS Quick Look 不显示原始文件名 | [#3474](https://github.com/netease-youdao/LobsterAI/pull/3474) | 已关闭 |
| 低 | 目标创建未遵守用户指定轮次上限；计划评审反馈在会话切换时丢失 | [#3473](https://github.com/netease-youdao/LobsterAI/pull/3473) | 已关闭 |
| 待处理（潜在高危） | MCP stdio 命令/参数缺少 shell 元字符与路径校验；`shell.openExternal` 接收未校验 URL | [#2590](https://github.com/netease-youdao/LobsterAI/pull/2590) | **OPEN，未见修复合并** |

---

## 6. 功能请求与路线图信号

今日无 Issues 形式的功能请求。以 PR 与 release 为信号：

**已在路线中落地（本版本）**
- DSH 插件工作台 + 原生 `/goal`、`/plan` 模式 → 表明"目标驱动 + 计划评审"成为一等公民（[#3473](https://github.com/netease-youdao/LobsterAI/pull/3473) 修复了目标轮次与计划评审的落实细节）。
- 侧边栏内置终端标签、可视优先 PPT 创作套件 → 偏向生产力内容创作。
- 开源鸿蒙伴生 App → 第四端（Electron/Android/iOS/鸿蒙）齐备，鸿蒙侧能力正被补齐（Preview Kit 预览 Office、16 项附件/图库测试）。

**下一版本可能延续（有明确代码支撑）**
1. **POPO 语音与引用音频转写** — [#3479](https://github.com/netease-youdao/LobsterAI/pull/3479) 已关闭合并，语音消息解析与服务端 `voiceContent` 优先策略刚落地，后续大概率继续打磨引用、转写回退与多通道一致性。
2. **移动端审批/问答等待窗口延长至 1 小时** — [#3476](https://github.com/netease-youdao/LobsterAI/pull/3476) 从交互角度说明"人不在电脑前但仍需批准"是真实需求，可预期远程审批的推送/超时策略会继续演进。
3. **远程会话恢复与跨设备会话权限** — [#3473](https://github.com/netease-youdao/LobsterAI/pull/3473)、[#3472](https://github.com/netease-youdao/LobsterAI/pull/3472) 的"优先连接已连接电脑"、[#3477](https://github.com/netease-youdao/LobsterAI/pull/3477) 的稳定快照，均指向多设备会话接力是持续投入方向。
4. **安全边界加固（待定）** — [#2590](https://github.com/netease-youdao/LobsterAI/pull/2590) 涉及 MCP 命令校验与外部 URL 白名单，虽未合并，但属于下一版本应有项。

---

## 7. 用户反馈摘要

**数据限制说明：** 今日 Issues 更新为 0 条，全部 PR 的评论数与点赞数在数据源中为 `undefined`/`0`，因此**无法从 Issues 评论中提炼真实用户痛点**。以下为基于 PR 摘要可反推的需求与痛点（非一手用户原话）：

- **痛点 1：消息被"误解"。** 过滤 POPO 回复中的 DeepSeek 内部推理内容、阻止移动端把工具预览当作回复（[#3474](https://github.com/netease-youdao/LobsterAI/pull/3474)）——说明工具输出与模型推理一度混入面向用户的消息流，影响可信度。
- **痛点 2：离线与弱网场景。** 远程资源不可用时离线 HTML 预览丢失本地样式与图片（[#3476](https://github.com/netease-youdao/LobsterAI/pull/3476)）——移动端阅读场景实际存在网络受限情形。
- **痛点 3：多端一致性与布局。** 三端思考档位选中行错位、iOS Quick Look 以临时名显示文件、Android 平板布局（[#3474](https://github.com/netease-youdao/LobsterAI/pull/3474)、[#3472](https://github.com/netease-youdao/LobsterAI/pull/3472)）——跨端 UI 一致性是用户可感知的主要摩擦点。
- **痛点 4：会话列表噪声。** 内部 `[OpenClaw]` main agent 会话出现在 Cowork 列表导致困惑（[#1181](https://github.com/netease-youdao/LobsterAI/pull/1181)）——暴露内部实现细节给终端用户。
- **痛点 5：长会话性能。** O(N²) 重发布（[#3478](https://github.com/netease-youdao/LobsterAI/pull/3478)）暗示历史较长的会话存在同步开销问题。
- **满意信号：** 语音消息转写、PPT 套件、鸿蒙端等新能力由团队主动交付，但**缺乏用户侧反馈数据以评估满意度**。

---

## 8. 待处理积压

仅 2 条 PR 处于 OPEN，均需维护者决策：

| PR | 停留时长 | 内容 | 建议 |
|---|---|---|---|
| [#2590](https://github.com/netease-youdao/LobsterAI/pull/2590) `[area: main, area: openclaw] fix(security)` | 创建 2026-09-01，今日更新，**约 3.5 个月未合并** | MCP stdio 命令/参数无 shell 元字符与路径校验；`shell.openExternal` 接收未校验 URL | **高优先级**。属安全加固，建议优先评审合并，或至少给出评审结论与替代方案；今日被更新说明仍有人关注，不应继续悬置 |
| [#1181](https://github.com/netease-youdao/LobsterAI/pull/1181) `[stale] fix(cowork)` | 创建 2026-04-01，今日更新，**约 8.5 个月未合并**，已标记 stale | 为内部 OpenClaw main agent 会话加 `hidden` 字段，避免出现在用户 Cowork 列表 | 改动面小、影响明确，建议二次确认是否与当前会话列表实现冲突后合并，或明确关闭并记录原因，避免 stale 长期堆积 |

**维护者关注点：**
1. 安全类 PR 滞留过久是当前最大风险项。
2. 今日 Issues 零更新，需区分"确实无问题"与"反馈渠道不畅"；建议核对 Issues 模板与引导，确认用户反馈是否正通过其他渠道进入。
3. [#3475](https://github.com/netease-youdao/LobsterAI/pull/3475) 明确记载"未在本地构建 Android 安装包"，Android `1.0.3 (10)` 的构建与验证链路宜尽快补做确认。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 — 2026-12-18

## 1. 今日速览

Moltis 今日整体活跃度中等偏低：过去 24 小时仅有 6 条 Issue/PR 更新（3 条新开 Issue、3 条已关闭 PR），无新版本发布。全部 3 条 PR 均已合并/关闭，且均由 maintainer `penso` 提交，集中落在桌面端（Moltis Desktop）的 Knowledge vault、Moonframe 设置预览和虚拟 Mac 控制三个方向，说明客户端生态是当前开发重心。社区侧新增 3 条 Issue 全部处于 OPEN 状态、0 评论、0 👍，尚无维护者公开回应，其中 2 条（#1400、#1398）为模型行为类问题，需纳入稳定性观察。

## 2. 版本发布

今日无新版本发布。最近可参考的桌面版为 Issue #1401 中提到的 `20261023.01` AppImage，以及当前 `main` 分支 `f3c88de`。

## 3. 项目进展

今日 3 条 PR 全部已关闭/合并，全部来自 `penso`，均属桌面端新功能：

- **[#1399] feat(desktop): add a local Knowledge vault and reviewed chat capture** — 将 Moonbase 嵌入 Moltis Desktop，提供本地 Markdown 知识库，包含 Library、Journal、Workspace、反链与搜索；知识库与 gateway Memory 保持隔离；新增可编辑的聊天捕获（单条回复或整段已加载对话）。这是今日对产品能力增量最大的一笔。
- **[#1397] feat(desktop): add standalone Moonframe settings preview** — 在 `apps/desktop/examples/settings` 下新增独立设置预览，审阅者可用样例数据试用 52 个界面；不带 gateway 即可运行，改动仅存于内存，不影响生产桌面代码路径。属于开发者/审阅体验改进。
- **[#1396] feat(desktop): add private virtual Mac control and in-memory Watch previews** — Watch 可展示运行中的虚拟 Mac，本地操作员可打开私有控制台（无需安装介质）；Swift 包暴露 `MachineHost`，Moltis 专属路径、介质与安装指引放在 CLI 中。属于桌面端沙箱/预览能力扩展。

**净推进评估：** 三条均已合入，桌面端在「本地知识库 + 聊天内容沉淀」、「设置页可视化审阅」、「虚拟 Mac 私有控制」三个方向同时前进一步；但三者均为 `feat(desktop)`，无核心 gateway/模型侧修复，模型行为类问题的进展待后续观察。

## 4. 社区热点

今日所有 Issue/PR 评论数与 👍 数均为 0（PR #1399/#1397/#1396 评论字段为 `undefined`），**无实质讨论热点**。按内容权重看，最值得关注的三条是：

- [Issue #1399](https://github.com/moltis-org/moltis/pull/1399)（CLOSED，本地 Knowledge vault + 聊天捕获）
- [Issue #1397](https://github.com/moltis-org/moltis/pull/1397)（CLOSED，Moonframe 设置预览）
- [Issue #1396](https://github.com/moltis-org/moltis/pull/1396)（CLOSED，虚拟 Mac 控制）

背后诉求：维护者明显在推动桌面端从「聊天前端」向「可审阅、可沉淀、可隔离环境运行」的个人 AI 助手客户端演进。

## 5. Bug 与稳定性

今日 3 条新 Issue 均为 Bug/缺陷报告，**均无对应 fix PR**，均为 0 评论待处理：

| 严重度 | Issue | 描述 | 状态 |
|---|---|---|---|
| **中（模型行为，需关注）** | [#1398](https://github.com/moltis-org/moltis/issues/1398) | `[Model]` Agent 声称已更新用户 tracker 文件，但实际未产生任何编辑 —「虚假完成」类问题，直接影响用户信任与文件数据一致性 | OPEN，无 fix PR |
| **中（模型行为）** | [#1400](https://github.com/moltis-org/moltis/issues/1400) | `[Model]` 会议纪要给出错误截止日期：晚一天，或出现用户从未设定的日期 — 幻觉型日期生成，可能污染用户日程与任务 | OPEN，无 fix PR |
| **中（UI 可用性）** | [#1401](https://github.com/moltis-org/moltis/issues/1401) | Desktop（Linux/Wayland）主聊天窗口缺少最小化/最大化/关闭控件；在 `20261023.01` AppImage 与当前 `main`（`f3c88de`）均可复现（Fedora、GNOME Wayland/Mutter、x86_64） | OPEN，无 fix PR |

稳定性小结：无崩溃/回归级严重故障，但 #1398 与 #1400 同属「模型输出不可信」模式（虚假动作确认 + 日期幻觉），建议合并为一个更高优先级的模型行为追踪项；#1401 为桌面端窗口管理在不同平台/合成器下的一致性问题，影响 Linux 用户基本窗口操作。

## 6. 功能请求与路线图信号

今日 Issues 中未出现显式功能请求（3 条均为缺陷报告）。路线图信号主要来自已合入 PR：

- **本地知识库 + 聊天捕获（#1399）** 已落地，且明确要求与 gateway Memory 隔离，后续大概率沿「本地文件 / Memory」双轨继续迭代（搜索、反链已在其中）。
- **Moonframe 设置预览（#1397）** 显示 UI 体系正在向可独立审阅、示例数据驱动的方向发展，52 个界面规模意味着一轮较大范围的设置页重构。
- **虚拟 Mac 与 Watch（#1396）** 打开了「本地可隔离运行环境 + 私有控制台」的方向，可能成为后续个人 AI 助手端侧能力（沙箱执行、预览）的基础设施。

可纳入下一版本的候选：针对 #1398/#1400 的模型行为加固（动作确认/日期来源校验）；针对 #1401 的 Linux Wayland 窗口控件修复。二者均为小范围、目标清晰的改动，适合作为下一个小版本的稳定化内容，但目前均无对应 PR。

## 7. 用户反馈摘要

今日 3 条 Issue 评论数均为 0，无评论可提炼。从 Issue 正文可得到的真实痛点：

- **平台覆盖与体验一致性**：#1401 报告者在 Fedora + GNOME Wayland（Mutter，x86_64）下使用 Moltis Desktop AppImage，说明 Linux/Wayland 是实际使用场景，但窗口级控件缺失导致基础操作受阻；报告者同时验证了 `main` 分支，反馈质量较高。
- **信任度问题**：两位真实用户（均为 `YaoAnthony`）分别报告 agent 虚报文件更新（#1398）和会议纪要日期错误（#1400），指向「AI 声称已完成 vs. 实际未生效」与「凭空生成日期」两类高感知风险，属于满意度敏感区。
- **使用场景**：会议纪要生成（#1400）、tracker 文件维护（#1398）、桌面端聊天与文件操作（#1401），显示用户正把 Moltis 当作文档/任务的实际操作者，而不仅是问答工具。

整体满意度信号：功能面推进积极（桌面端三项新特性合入），但模型行为类报告集中出现且无人回应，若不及时跟进可能影响信任。

## 8. 待处理积压

今日数据窗口内（全部创建于 2026-12-18）尚无长期未响应的条目；需提醒维护者关注的是当日新开且零响应的三条 Issue，它们已构成回应缺口：

- [#1398](https://github.com/moltis-org/moltis/issues/1398) — Agent 虚报已更新 / 无实际文件编辑（模型行为，无响应）
- [#1400](https://github.com/moltis-org/moltis/issues/1400) — 会议纪要截止日期错误（模型行为，无响应）
- [#1401](https://github.com/moltis-org/moltis/issues/1401) — Linux/Wayland 桌面主窗口缺少最小化/最大化/关闭控件（桌面 UI，无响应）

建议动作：为 #1398/#1400 添加模型行为类标签并合并追踪；对 #1401 确认是否与近期桌面端窗口/框架改动相关。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 · 2026-12-18

> 数据源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 数据。注：以下 Issue/PR 链接按数据中提供的仓库路径（agentscope-ai/QwenPaw）标注。

---

## 1. 今日速览

- **活跃度高**：过去 24 小时 Issues 更新 24 条（新开/活跃 18，已关闭 6）、PR 更新 32 条（待合并 29，已合并/关闭 3），无新版本发布。
- **主线是"稳定性收敛"**：2.3.x 系列升级后暴露的一批环境相关回归（Docker Hub 配置、exFAT 工作区、Windows 会话创建、插件依赖被容器重建清空）成为今日焦点，且多数已出现对应修复 PR。
- **上下文与记忆管理是社区最大共同痛点**：长期记忆 Archived 设计、上下文压缩失效、技能目录 token 开销、自动记忆召回无预算等 Issue 相互印证，指向"提示词/上下文注入缺乏预算与门控"的系统性诉求。
- **新增 PR 多为中小规模修复**（size/XS–M）；另有 3 个 XXXL/XXL 级在途 PR（#9207 后台任务生命周期、#9286 跨通道会话消息与执行控制、#9356 Creator 2.1.1）值得持续观察。
- **健康度评估**：PR 待合并数（29）显著高于合并数（3），其中多个 Issue 已有对应 PR（#9318→#9355、#9345→#9350、#9330→#9348），响应链路正常，但合并吞吐偏慢，存在积压风险。

---

## 2. 版本发布

无新版本发布。

---

## 3. 项目进展

今日已合并/关闭的 PR 共 3 条：

| PR | 状态 | 推进内容 |
|---|---|---|
| [#9349](https://github.com/agentscope-ai/QwenPaw/pull/9349) `fix(acp): hide internal scroll headlines` (size/S) | CLOSED（Under Review） | 隐藏 ACP 客户端收到的内部 scroll headline（`⟦ … ⟧`），修复可见回答已脱敏、隐藏行却泄露完整密码的问题（对应 Issue #9345）。 |
| [#9348](https://github.com/agentscope-ai/QwenPaw/pull/9348) `fix(console): add box-sizing border-box to quoteResponse container` (size/XS, first-time-contributor) | CLOSED（Under Review） | 为 `.quoteResponse` 增加 `box-sizing: border-box`，修复宽内容（如 Markdown 表格）溢出消息宽度（对应 Issue #9330，该 Issue 已关闭为 invalid）。 |

> 说明：数据中仅显示上述 2 条 PR 的关闭状态，第 3 条已合并/关闭 PR 未在展示列表中披露。整体看，今日合并吞吐有限，进展主要体现在**安全/隐私相关修复的落地**（隐藏 headline 泄露）以及**小规模 UI 修正**。

**在途高价值 PR（尚未合并，建议关注）：**

- [#9355](https://github.com/agentscope-ai/QwenPaw/pull/9355) `feat(hub): support NVIDIA GPU passthrough for Docker runtimes` — 直接修复 #9318，为严格校验（`extra="forbid"`）的 `HubConfig` 增加 `runtime.docker.gpu` 支持，恢复 GPU 直通能力。
- [#9350](https://github.com/agentscope-ai/QwenPaw/pull/9350) `fix(acp): strip hidden scroll headlines before sending updates to ACP clients` — 与已关闭的 #9349 同来源修复（Fixes #9345），两者并存需维护者确认取舍。
- [#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356) `feat(creator): release 2.1.1 with cut-aware planning, async images` (size/XXL) — Creator 2.1.1 增量发布，含 cut-aware planning 与异步图片生成。
- [#9358](https://github.com/agentscope-ai/QwenPaw/pull/9358) `feat(chats): allow a dedicated model for automatic chat titles` — 回应 #9354，为 `auto_title_config` 增加可选 `model` 槽位，未设置时沿用现行行为。
- [#9360](https://github.com/agentscope-ai/QwenPaw/pull/9360) `fix(mcp): retry stdio drivers after the first connection times out` — 保留原有启动 deadline，后台重试首次连接，解决 stdio MCP server 一旦错过启动期限就永久断连的问题。
- [#9133](https://github.com/agentscope-ai/QwenPaw/pull/9133) `fix(providers): recover interrupted model streams` — 当模型已输出正文/推理内容后上游中断或断连时，复用现有重试上限与退避策略恢复，避免该轮直接终止。
- [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) (size/XXXL, WIP) `feat(runtime): unify session messaging, steering and execution control` — 统一"agent 忙碌时新任务到达"的处理逻辑，将 steering 扩展至原生消息通道并恢复 Console 可操作队列。
- [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) (size/XXXL) `feat(console): complete the background task lifecycle` — 将模块级 `_bg_tasks` 字典升级为具备归属与完整生命周期的持久化任务对象。

---

## 4. 社区热点

按评论数排序的活跃讨论：

1. **[#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882)（6 评论，OPEN）`[Design] Reference-counted archival for long-term memory: stale entries as status changes, not deletions`**
   提出以"引用计数 + 状态变更"替代删除来处理长期记忆过期条目，引用 README "Never forgets" 承诺与 #7571 用户反馈（"不断忘记重要内容，同时陈旧条目堆积"），认为两者同源。**诉求**：记忆系统需要可审计的归档语义，而非粗暴删除。
2. **[#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)（6 评论，OPEN）`[Bug]: 上下文控制失效，导致任务中断`**
   2.2.2 上出现 `CONTEXT UNFIT: context compaction could not fit the active request into the model input window`，压缩未能将请求塞入上下文窗口，任务直接中断。**诉求**：上下文压缩策略需有兜底能力。
3. **[#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286)（3 评论，CLOSED）`Feature Request: Support disabling or customizing built-in tool descriptions`**
   指出 22 个内置系统工具的完整描述每轮全量加载，每请求消耗约 8,000–10,000 tokens。**诉求**：减少固定提示词开销。
4. **[#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318)（3 评论，OPEN）2.3.0 拒绝含 `runtime.docker.gpu` 的既有 `hub.yaml`（"Extra inputs are not permitted"）并移除 GPU 直通** — 升级即破坏既有配置，已有 fix PR #9355。
5. **[#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253)（3 评论，CLOSED）SiliconFlow 内置 provider 硬编码 `api_key_prefix="sk-"`，拒绝官方 `pk-` 开头的 API key** — 已关闭，配置表单层面的兼容性缺陷。
6. **[#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)（3 评论，OPEN）容器重建清空 `/app/venv` 中 pip 安装的 `qwenpaw-creator` 依赖，插件永久 `failed`** — 与 #9319 同源，是当日被反复验证的部署痛点。

**分析**：热点集中在两处。其一是**上下文/token 预算治理**（#8882、#6286 以及下述 #9323、#9361），说明用户已把 CoPaw 用于长期、多技能、多轮的实例，"固定提示词开销"和"记忆召回无门控"正在成为规模化使用的主要摩擦。其二是**升级/部署路径的健壮性**（#9318、#9283、#9319、#9336），2.3.x 的严格校验与容器/插件依赖布局变更让既有部署在升级后集中失效。

---

## 5. Bug 与稳定性

按严重程度排列（数据中均无 👍 反应，严重度依据影响面与是否中断任务判断）：

### 高 — 数据/功能中断或安全泄露

| Issue | 现象 | Fix PR |
|---|---|---|
| [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312)（OPEN，6 评论） | 上下文压缩失败导致 `MODEL CONTEXT LENGTH EXCEEDED`，任务中断（2.2.2，`codemode-flash`） | 未见对应 PR；已跨越约 2 个月未解决 |
| [#9336](https://github.com/agentscope-ai/QwenPaw/issues/9336)（OPEN） | 2.3.1 在 macOS 外置 **exFAT** 盘上的工作区无法启动，`transcript_store` 报 "attempt to write a readonly database"；2.3.0.post1 在同一工作区正常 → **升级回归** | 未见 PR |
| [#9345](https://github.com/agentscope-ai/QwenPaw/issues/9345)（OPEN） | ACP 客户端收到隐藏 headline 行，泄露了可见回答中已脱敏的完整密码 | **已有**：[#9350](https://github.com/agentscope-ai/QwenPaw/pull/9350)、[#9349](https://github.com/agentscope-ai/QwenPaw/pull/9349)（后者已关闭） |
| [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318)（OPEN） | 2.3.0 严格校验拒绝 `runtime.docker.gpu`，并丢失 GPU 直通；从 `2.2.2.post1` 升级即触发 | **已有**：[#9355](https://github.com/agentscope-ai/QwenPaw/pull/9355) |
| [#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505)（OPEN，2 评论） | Mission Mode 无限派生子会话，服务端无迭代上限，仅因 LLM 账户余额耗尽才停止 | 未见 PR；属成本失控风险 |

### 中 — 部署/插件可用性

| Issue | 现象 | Fix PR |
|---|---|---|
| [#9283](https://github.com/agentscope-ai/QwenPaw/issues/9283)（OPEN，3 评论）/#9319（OPEN） | 容器重建 / 运行时镜像升级会重置 `/app/venv` 或重建 `workspace/plugin_runtime`，导致 `qwenpaw-creator` 等 PawApp 依赖丢失并长期 `failed` | 未见 PR；两条同源，建议合并处理 |
| [#9335](https://github.com/agentscope-ai/QwenPaw/issues/9335)（OPEN，2 评论） | Windows 上创建会话（如插件调用 `ChatManager.get_or_create_chat()`）间歇性失败，`PermissionError(13)`/WinError 5；根因指向单文件 `chats.json` 的裸 `os.replace` 竞态 | 未见 PR |
| [#9359](https://github.com/agentscope-ai/QwenPaw/issues/9359)（OPEN，2.3.2b1） | Mission worker prompt 与 fork worktree 隔离冲突，且 `git commit -am` 不会暂存新文件 | 未见 PR |
| [#9357](https://github.com/agentscope-ai/QwenPaw/issues/9357)（OPEN，2.3.2b1） | Mission controller prompt 未说明如何暂停以等待用户输入 | 未见 PR |

### 低 — 交互与输出瑕疵

| Issue | 现象 | Fix PR |
|---|---|---|
| [#9330](https://github.com/agentscope-ai/QwenPaw/issues/9330)（CLOSED，invalid） | `quoteResponse` 容器缺 `box-sizing: border-box`，宽内容溢出消息宽度 | [#9348](https://github.com/agentscope-ai/QwenPaw/pull/9348)（已关闭） |
| [#9352](https://github.com/agentscope-ai/QwenPaw/issues/9352)（OPEN） | 训练日历丢失赛前休息日，且回复声称模板本就这样（2.3.0b1） | 未见 PR |
| [#9148](https://github.com/agentscope-ai/QwenPaw/issues/9148)（CLOSED） | 旧 tool result 二次截断会让 `read_file` 跳过未见的行内剩余内容 | 已关闭 |
| [#6966](https://github.com/agentscope-ai/QwenPaw/issues/6966)（CLOSED） | Telegram `/new` 只清内存上下文、不轮换 session ID，`scroll history.db` 使上下文无限增长 | 已关闭 |

**稳定性观察**：今日 **2.3.x 升级相关回归占 bug 的多数**（#9318、#9336、#9283、#9319），共同点是"升级后既有工作区/配置/插件运行时被重置"。建议在 2.3.x 补丁版本中把 "升级路径回归测试" 作为发布门槛。#9253（SiliconFlow key 前缀硬编码）已关闭，属配置兼容性问题，风险有限。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 关联 PR | 纳入下一版本的可能性 |
|---|---|---|---|
| **自动记忆召回的触发门槛与注入预算**：`auto_memory_search` 对每条用户消息无条件触发，无最短长度/确认词门槛，注入无 token/字符预算，链接默认展开每方向 10 条；实测两个字的确认词可注入约 1.4 万字符无关记忆 | [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361)（OPEN，今日新开） | 无 | 信号强、实现面小（暴露 ReMe 已有 `min_score`/`expand_links` + 加门限与预算），**下一补丁版本可期** |
| **技能目录（level-1 元数据）预算/诊断/按需加载**：89 个启用技能时 `<agent-skills>` 目录约 22.6k 字符，已超过该实例全部工作区提示词文件之和（约 15.2k）；建议加预算统计、描述长度 lint、可选分级加载（默认行为不变） | [#9323](https://github.com/agentscope-ai/QwenPaw/issues/9323) | 无 | 提案设计已较完整且强调默认行为不变，**适合作为 opt-in 特性进入近版本** |
| **按需/可定制的内置工具描述加载**：22 个内置工具全量描述约 8,000–10,000 tokens/请求 | [#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286)（已 CLOSED） | 无 | 已关闭但需求与 #9323 同源，建议路由为同一"提示词开销治理"专题 |
| **长期记忆的引用计数归档模型** | [#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) | 无 | 属设计提案，涉及记忆存储语义变更，**建议先收敛设计再排期** |
| **为自动会话标题生成指定独立模型**（`auto_title_config.model`） | [#9354](https://github.com/agentscope-ai/QwenPaw/issues/9354) | **[#9358](https://github.com/agentscope-ai/QwenPaw/pull/9358)** 已提交 | **已落地待合并**，未设置时沿用现行模型，向后兼容，合入风险低 |
| **定时任务的 per-job `thinking_level` 覆盖**：让只需工具的流水线任务免付完整推理延迟与 token | [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626)（OPEN，2026-11-08） | 即该 PR 本身 | 沿 "成本可控" 主线，但已挂起 40 天，需推进评审 |
| **模型回退可观测性**：在 chat 响应元数据与 fallback 事件中暴露实际应答的模型 | [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628)（OPEN，2026-11-08） | 即该 PR 本身 | 诊断价值明确，同样处于长期待评审状态 |

**路线图判断**：#9354/#9358 是"Issue 与 PR 同日成对"的典型案例，最快可见落地的中小功能。更值得作为专题推进的是**上下文与提示词预算治理**（#9323 + #9361 + #6286），三者合计逻辑闭环：技能目录预算、记忆召回预算、工具描述预算——若打包处理，可直接缓解 #8312 的 `CONTEXT UNFIT` 压力面。

---

## 7. 用户反馈摘要

**真实痛点（按出现频次）**

1. **"承诺与现实不符"的信任摩擦**：#8882 直接引用 README "Never forgets" 承诺，对照用户实际感受是"不断忘记重要内容、陈旧条目却堆积"；#9352 则是指出模型丢失模板中的休息日后，**回复还声称模板本来如此**——用户对"模型对自己的输出做出错误断言"的容忍度很低。
2. **固定 token 开销挤压有效上下文**：#6286（8–10k tokens 工具描述/请求）、#9323（22.6k 字符技能目录 > 15.2k 工作区提示词）、#9361（1.4 万字符无关记忆注入）构成一组强证据，说明多技能、长期运行实例已到临界点。
3. **升级即坏的部署焦虑**：#9318（严格校验拒绝既有 `hub.yaml` 并移除 GPU 直通）、#9336（同工作区 2.3.0.post1 正常、2.3.1 报 readonly database）、#9283/#9319（容器/镜像升级抹掉插件依赖）——用户明确给出"前后版本对照"作为证据，属可复现的升级回归，最影响口碑。
4. **Windows 与其他文件系统可用性**：#9335（WinError 5，重试即可成功，属概率性竞态）、#9336（exFAT 不支持）。
5. **成本失控担忧**：#6505 指出 Mission Mode 无服务端子会话上限，"只有余额耗尽才会停"——对重度用户是硬性风险。

**使用场景**

- 长期运行的个人实例、启用大量技能（89 个）的多技能工作区（#9323）。
- Docker Hub provisioner + GPU 直通的本地部署（#9318、#9319）。
- ACP 客户端集成（`qwenpaw acp`）与原生消息通道（Telegram、WeCom）（#9345、#6966、#7992）。
- Mission Mode 多子会话并行任务执行与 fork worktree 隔离开发流（#6505、#9359、#9357）。
- PawApp/插件生态（`qwenpaw-creator`）与 Console 前端插件加载（#9283、#9351）。

**满意/不满意**

- *满意信号*：用户对特性的期望值已相当高（默认开启自动记忆召回、Provider 自动回退、Mission Mode 等），说明功能广度获认可；首个贡献者持续提交小修复（#9348 first-time-contributor）。
- *不满意信号*：一是**升级破坏既有部署**；二是**模型在回答中对自身造成的错误进行错误陈述**（#9352）；三是**沉默的上下文膨胀与成本**（#8312、#6505、#9361）。三者共同指向"可预测性与可观测性"诉求。

---

## 8. 待处理积压

按滞留时间与影响面排序，建议维护者优先分流：

| 条目 | 类型 | 停留时长 | 备注 |
|---|---|---|---|
| [#6505](https://github.com/agentscope-ai/QwenPaw/issues/6505) Mission Mode 子会话无迭代上限，仅余额耗尽才停 | bug，OPEN | 创建 2026-07-27（约 5 个月），2 评论 | **成本失控风险，长期无 fix PR**，建议至少给出服务端 cap 的临时措施 |
| [#6286](https://github.com/agentscope-ai/QwenPaw/issues/6286) 内置工具描述每请求 8–10k tokens | enhancement，已 CLOSED | 创建 2026-07-20 | 建议与 #9323/#9361 合并为"提示词预算"专题跟踪，避免诉求流失 |
| [#6966](https://github.com/agentscope-ai/QwenPaw/issues/6966) Telegram `/new` 不轮换 session ID | bug，已 CLOSED | 创建 2026-08-13 | 建议确认修复以何种形式（代码/文档）落地 |
| [#7992](https://github.com/agentscope-ai/QwenPaw/pull/7992) `fix(wecom): stop treating prose containing a pipe as a markdown table` (size/S) | PR，OPEN | 创建 2026-09-26（约 3 个月） | 小体量修复，评审成本低，**建议加快合入** |
| [#7993](https://github.com/agentscope-ai/QwenPaw/pull/7993) `fix(i18n): add two missing error strings` (size/XS) | PR，OPEN | 创建 2026-09-26（约 3 个月） | 两个 i18n key 在**所有** locale 文件缺失，界面直接渲染 key；XS 级修复却挂 3 个月 |
| [#8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) `feat(crons): per-job thinking_level override` (size/M) | PR，OPEN | 创建 2026-11-08（约 40 天） | 与成本优化主线一致 |
| [#8628](https://github.com/agentscope-ai/QwenPaw/pull/8628) `feat(providers): add model fallback metadata` (size/M, first-time-contributor) | PR，OPEN | 创建 2026-11-08（约 40 天） | **首次贡献者 PR 滞留 40 天**，对社区士气影响较大 |
| [#8312](https://github.com/agentscope-ai/QwenPaw/issues/8312) 上下文压缩失败致任务中断 | bug，OPEN | 创建 2026-10-18（约 2 个月），6 评论（当日最高之一） | 高评论 + 长滞留 + 任务中断，建议标注优先级并关联上下文预算专题 |
| [#9286](https://github.com/agentscope-ai/QwenPaw/pull/9286) 统一会话消息/steering/执行控制 (size/XXXL, WIP) | PR，OPEN | 创建 2026-12-15 | 超大改动，建议拆分或明确评审分工与目标分支 |
| [#9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) 后台任务生命周期 (size/XXXL) | PR，OPEN | 创建 2026-12-11 | 同上；与 #9286 存在职责重叠，建议协调 |

**给维护者的三条建议**

1. **优先清理 3 个月以上的 XS/S 级 PR**（#7992、#7993），合入成本最低、收益最直接，也能释放"新贡献者可被接纳"的信号（尤其是 #8628 这类首贡献者 PR）。
2. **把 2.3.x 升级回归打包为一个补丁版本主题**：#9318（已有 PR #9355）、#9336、#9283/#9319，并补上升级路径回归测试。
3. **设立"上下文与提示词预算"专题**，收拢 #9323、#9361、#6286、#8312、#8882，避免同一根因被分散讨论成一串独立 Issue。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-18

> 数据来源：ZeroClaw (github.com/zeroclaw-labs/zeroclaw) GitHub 活动数据
> 当日统计：Issues 更新 10 条（新开/活跃 3，已关闭 7）｜PR 更新 50 条（待合并 41，已合并/关闭 9）｜新版本 0 个

---

## 1. 今日速览

项目当日处于**高吞吐的维护节奏**：PR 侧 50 条更新、其中 9 条已合并/关闭，但仍有 41 条待合并，说明评审队列压力集中在长期 Draft 提案栈上。Issues 侧关闭率高达 70%（7/10），且关闭项中包含两条 S2 级运行时缺陷（并发内存配额、delegate 工作线程未取消）和一条 S1 级 Gemini 工具调用故障，表明维护者在快速消化稳定性债务。功能侧仍未出现新的用户需求入口，当日唯一新开 Issue 是 Piper TTS 协议不兼容的 bug；路线图讨论热度主要集中在零散但低频的两条 OPEN Issue（runtime 拆分 tracker 与跨渠道消息合并）。**整体健康度：良好偏活跃**——代码流转快、缺陷回收积极，但 41 条待合并 PR 的评审带宽与依赖链（VRURG 的 Goal V1 12 段提案栈）是主要风险点。

---

## 2. 版本发布

当日 **0 个新版本发布**，无 Release 条目。

---

## 3. 项目进展

当日已合并/关闭的 PR 中，可见的代表性变更是内存子系统的可观测性修复：

- **[PR #13442](https://github.com/zeroclaw-labs/zeroclaw/pull/13442) [CLOSED] fix(memory): report zero re-embeddings without assuming nothing is missing**（作者 yakumo-hx，2026-12-16 创建，2026-12-18 更新）
  - 变更范围：`memory` / `tests` / `memory:backend` / `cli`，标签 `risk:low`、`size:S`
  - 内容：修正 `zeroclaw memory reindex` 的输出语义——原先打印 `✓ FTS rebuilt. No embeddings to fill in (either everything is already embedded or the backend has no embedder con...)`，把"零条重嵌入"直接当作"没有缺失项"，会掩盖真实缺口。此为 CLI 提示准确性问题，不涉及数据迁移。
  - 评估：低风险、小体量，属于用户可感知体验的工具链修正，推进幅度有限但价值明确。

**合并/关闭规模**：9 条 PR 已落地；同时 Issues 侧 7 条关闭构成当日实际推进的主要部分（见第 5 节）。项目整体向前推进的边际增量集中在**缺陷收敛**，而非功能扩张。

---

## 4. 社区热点

当日讨论最活跃的条目（按评论数排序）：

**① [Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) [OPEN] [Tracker]: Split zeroclaw-runtime into smaller crates** — 评论 7，👍 1
- 作者 JordanTheJet｜2026-11-23 创建，2026-12-18 更新｜标签：`runtime`、`domain:architecture`、`status:no-stale`、`type:tracker`
- 摘要：作为 roadmap/epic tracker，协调将 `crates/zeroclaw-runtime` 拆分为更小 crate，并界定哪些模块应继续留在其中；用于承载待决事项及其执行顺序。
- 诉求分析：这是全项目当前唯一获得正反应的 OPEN Issue，反映贡献者对**单体 runtime crate 的可维护性焦虑**。讨论持续近一个月仍在更新，说明拆分边界本身存在争议。

**② [Issue #11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553) [OPEN] [Feature]: Merge split inbound messages reliably (per-channel debounce and attachment-preserving batches)** — 评论 5
- 作者 GaijinSystems｜2026-10-06 创建，2026-12-18 更新｜标签：`enhancement`、`channel`、`config`、`channel:core`、`priority:p2`、`status:accepted`、`risk:medium`、`channel:signal`
- 摘要：部分渠道会把一次用户操作拆成多条入站消息。Signal 会把转发的文件与其附带的评论作为两条独立消息发送；全局 debounce 可合并它们，但默认关闭、按到达时间衡量。
- 诉求分析：已被 `status:accepted` 标记，是当日唯一"已接受但未实现"的功能请求，距今已 73 天。真实痛点是**附件与文本的语义关联被渠道协议拆散**，属跨渠道体验一致性问题。

**③ PR 侧热点**：展示的 15 条 PR 均无评论数据，讨论热度为零；活跃度表现为**数量而非互动**。值得注意的是 vrurg 维护的一条 12 段依赖链提案栈在同日集体更新（详见第 6 节与第 8 节）。

---

## 5. Bug 与稳定性

按严重程度降序排列（Severity 取自 Issue 原文标注）：

**S1 · workflow blocked**

| Issue | 状态 | 组件 | 问题 | Fix PR |
|---|---|---|---|---|
| [#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458) | CLOSED（2026-12-16 创建，12-17 更新） | tools / `provider:gemini` | 使用 Gemini + prompt-based tool calling 时，模型有时返回 `<tool_call>` 对象并把工具参数直接放在顶层，这些顶层参数被静默丢弃而非解析 | 未在数据中出现对应 PR，Issue 已关闭 |

**S2 · degraded behavior**

| Issue | 状态 | 组件 | 问题 | Fix PR |
|---|---|---|---|---|
| [#13412](https://github.com/zeroclaw-labs/zeroclaw/issues/13412) | CLOSED（12-15 创建，12-18 更新） | memory | 配额检查与写入是分离步骤，写入时不再复检；两个并发 store 写入同 category/namespace 的新 key 可突破 `max_entries_per_category` / `max_entries_per_namespace` | 未在数据中出现对应 PR，Issue 已关闭 |
| [#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324) | CLOSED（12-13 创建，12-18 更新） | runtime/daemon | channel turn 超时后，orchestrator 丢弃 tool-loop future 却未取消其 cancellation token，导致 parallel delegate workers 继续运行 | 未在数据中出现对应 PR，Issue 已关闭 |
| [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) | **OPEN**（12-17 创建，12-17 更新，0 评论） | provider / TTS | `PiperTtsProvider`（`crates/zeroclaw-providers/src/tts.rs`）说 OpenAI speech 协议，向 `/v1/audio/speech` 发 OpenAI 风格请求，无法对接 Piper 自己的 HTTP server；无 `uri` 时默认 `http://127.0.0.1:500...` | 无 |

**S3 · minor**

| Issue | 状态 | 组件 | 问题 | Fix PR |
|---|---|---|---|---|
| [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | CLOSED（12-03 创建，12-18 更新） | web dashboard | Live Logs 页面首个 `/api/logs` 请求失败后，列表在错误提示旁保持空白，且不再发起后续请求，需手动刷新才能恢复 | 未在数据中出现对应 PR，Issue 已关闭 |

**协议/解析类缺陷（无 Severity 标注）**

| Issue | 状态 | 组件 | 问题 | Fix PR |
|---|---|---|---|---|
| [#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426) | CLOSED（12-16 创建，12-17 更新） | tool:mcp | Streamable HTTP MCP 传输层把 notification 当作 response：`parse_jsonrpc_response_text`（`mcp_transport.rs:1821`）直接反序列化第一个 JSON-RPC 消息，未区分通知与响应 | 未在数据中出现对应 PR，Issue 已关闭 |

**稳定性判读**：当日 5 条缺陷中 4 条已关闭，收敛速度健康。但数据中未出现对应的 fix PR 编号，无法确认是否已有代码级修复落地。**唯一未处理的高价值缺陷是 [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)**——`piper` TTS 家族实际上无法与 Piper 官方 HTTP server 通信，属功能不可用而非降级，且评论区为空，尚无维护者响应迹象。

---

## 6. 功能请求与路线图信号

**用户侧新需求**
- 当日无新增功能请求 Issue。仅有两条历史 OPEN 需求持续活跃：
  - [#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)（per-channel debounce + 保留附件的消息合批，`status:accepted`、`priority:p2`）
  - [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)（runtime crate 拆分，epic tracker）

**代码侧路线图信号 —— Goal V1 提案栈**

维护者 vrurg 在同日集体更新了一组编号连续、彼此以 Draft 提交哈希相互依赖的 Goal V1 提案（数据中可见第 5–12 段），这是判断下一版本方向的最强信号：

| PR | 标题（节选） | 提案段位 | 状态 |
|---|---|---|---|
| [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882) | feat(goal): supervise execution epochs and deferred controls | 5/12 | Draft（依赖 #11881） |
| [#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883) | feat(matrix): host Goal controls at foreground turn boundaries | 6/12 | Draft（依赖 #11882） |
| [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884) | feat(rpc): expose Goal commands to RPC and ZeroCode clients | 7/12 | Draft（依赖 #11883） |
| [#11885](https://github.com/zeroclaw-labs/zeroclaw/pull/11885) | feat(goal): fence live policy cutovers | 8/12 | Draft |
| [#11886](https://github.com/zeroclaw-labs/zeroclaw/pull/11886) | feat(goal): enforce tool pairing and foreground child fences | 9/12 | Draft |
| [#11887](https://github.com/zeroclaw-labs/zeroclaw/pull/11887) | feat(goal): project localized status and accounting totals | 10/12 | Draft |
| [#11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888) | test(goal): cover cross-surface Goal conformance | 11/12 | Draft |
| [#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889) | docs(goal): document lifecycle and component ownership | 12/12 | Draft |

此外，[#12973](https://github.com/zeroclaw-labs/zeroclaw/pull/12973)（fix(goal): preserve successful fallback after Anthropic rejection）、[#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995)（feat(goal): edit objectives and start paused）、[#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092)（fix(goal): collect small post-publication fixes）、[#13371](https://github.com/zeroclaw-labs/zeroclaw/pull/13371)（pause on `ask_user` 并让 ZeroCode 用户选择答案）、[#13373](https://github.com/zeroclaw-labs/zeroclaw/pull/13373)（fix(goal): give worker turns the ordinary session context）构成该栈的顶层增量，均标记 Draft。

**判断**：Goal 执行框架（执行纪元监管、前台 turn 边界、RPC/ZeroCode 暴露、工具配对与策略切面围栏、本地化状态与结算、跨面一致性测试、生命周期文档）是当前**唯一具备完整分阶段交付形态**的功能线，若评审通过，高度可能构成下一版本的主要内容。但 12 段提案全部 Draft 且强依赖链，短期内落地可能性受限。

另有一条长期独立提案 [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)（feat(sessions): add persistent session prompt attachments，`size:XL`、`risk:high`，创建于 2026-08-27），实现 opt-in 的 SQLite 四种有界 prompt 集合、归属单个持久 Chat session，重启保留、整会话重置/删除/TTL 清理时移除。与 #11553 的"附件与消息合批"需求属同一问题域，值得联动评估。

---

## 7. 用户反馈摘要

基于 Issues 正文与评论数量提炼（当日 Issue 评论数普遍为 0–1，深度反馈有限）：

**主要痛点**
1. **多渠道协议差异导致语义丢失**——Signal 将转发的文件与附带评论拆成两条消息发送，而全局 debounce 默认关闭且按到达时间度量，用户在真实场景中会看到"文件在上一句、说明在下一句"的割裂体验（[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)）。
2. **模型侧协议适配脆弱**——Gemini 在 prompt-based tool calling 下返回顶层参数时被静默丢弃，S1 级别阻塞工作流（[#13458](https://github.com/zeroclaw-labs/zeroclaw/issues/13458)）；MCP Streamable HTTP 传输把 JSON-RPC notification 误判为 response（[#13426](https://github.com/zeroclaw-labs/zeroclaw/issues/13426)）。两条均指向"对第三方返回格式的假设过于乐观"。
3. **自托管/本地推理链路不通**——`PiperTtsProvider` 用了 OpenAI 协议的请求格式，无法与 Piper 自有 HTTP server 对话（[#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)）。这是本地化、离线部署用户的核心诉求场景。
4. **超时与取消语义不完整**——channel turn 超时后 delegate worker 仍在跑，用户会遇到"已超时但仍占用资源/继续执行"的幽灵行为（[#13324](https://github.com/zeroclaw-labs/zeroclaw/issues/13324)）。
5. **错误状态缺少自愈**——Web 控制台首个请求失败后 Live Logs 永久空白、需手动刷新（[#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958)），属于监控面板可用性问题，直接影响运维信任度。

**满意度信号**
- 唯一正反应（👍 1）出现在架构类 tracker 上，说明核心贡献者对可维护性投入持认可态度。
- 多条 S2/S1 缺陷在 1–3 天内被关闭，响应速度是用户体验层面的正向因素。

**不满意信号**
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) 创建当日零评论、无响应，本地 TTS 用户当前无可行绕行方案。

---

## 8. 待处理积压

**① 长期未落地的已接受需求**
- **[#11553](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)** — `status:accepted`、`priority:p2`，2026-10-06 创建，**已积压 73 天**。它是当日唯一带 `status:accepted` 且 `channel:core` 的开放功能请求，建议维护者明确排期或降级状态，避免"已接受"标记失去信号价值。

**② 长期 Draft 的大型 PR**
- **[#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)** — `size:XL`、`risk:high`，2026-08-27 创建，**已挂起 113 天**。涉及持久会话 prompt 附件，与 #11553 同域，是当日可见样本中存续最久的 OPEN PR。
- **Goal V1 提案栈**（[#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)–[#11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889)）— 均创建于 2026-10-19，**已 60 天**。12 段中可见 8 段，格式高度统一（Draft、`size:XL`、跨大量组件标签、逐段依赖前序提交哈希）。这种形态使任何一段的评审阻塞都会传导至整栈。

**③ 架构级长期开放追踪**
- **[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)** — `status:no-stale`，创建 25 天，评论 7、👍 1。作为 runtime 拆分 epic，其决策直接决定后续所有 runtime 相关 PR 的落点，建议尽早固化拆分边界。

**④ 当日新开未响应**
- **[#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)** — 创建当日 0 评论，S2 且实际为功能不可用，建议优先 triage。

**维护者关注建议**
1. 41 条待合并 PR 与 12 段 Goal 提案栈的评审带宽是当前最大瓶颈；建议对 Draft 依赖链采用"逐段合并到特性分支再整体收敛"的评审策略，避免单段阻塞全栈。
2. 当日 5 条关闭缺陷在数据中均无对应 PR 记录，建议在关闭时统一关联修复 PR，以便外部读者评估修复落地情况。
3. `#11553` 与 `#10407` 应一并决策，两者解决的是同一类"消息/会话上下文碎片化"问题。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*