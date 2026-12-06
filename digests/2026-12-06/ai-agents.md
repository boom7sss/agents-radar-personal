# OpenClaw 生态日报 2026-12-06

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-06 18:44 UTC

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

# OpenClaw 项目日报 — 2026-12-06

## 1. 今日速览

项目今日处于**高活跃维护状态**：过去 24 小时 Issues 更新 500 条（已关闭 369 条，占比约 74%），PR 更新 500 条（已合并/关闭 271 条），并发布 1 个 `extended-stable` 版本。积压清理速度明显，但仍有 229 个 PR 待合并、131 条新开/活跃 Issue。今日 P0 级问题集中在**数据安全与状态一致性**方向（SQLite WAL 损坏、会话延续阻塞、更新通道失败），同时多条安全相关 fix PR 在同一天提交。整体来看，维护吞吐健康，但核心可靠性问题尚未收敛。

## 2. 版本发布

**v2026.10.35** — `extended-stable`（当前相当于 LTS）发布

- **定位**：仅面向 Gateway 的 extended-stable 版本，基于 2026 年 10 月末的 OpenClaw 代码线。
- **内容**：关键安全更新、可靠性与性能修复，以及新模型支持等功能。
- **破坏性变更**：所给材料未提及。
- **迁移建议**：材料未提供具体迁移说明；仅注明该版本为保持稳定的 backport 通道。
- 链接：[openclaw/openclaw Releases](https://github.com/openclaw/openclaw/releases)

## 3. 项目进展

今日合并/关闭 271 个 PR，以下为重点（材料中展示为 CLOSED 的条目）：

- **[CLOSED] #214000** — 修复 Google Live Talk 在回复结束后模型再次说话时会话被关闭的问题（`Realtime provider output has no live response owner.`），关联 #211068、#213216。修复实时语音链路的会话稳定性。
  [链接](https://github.com/openclaw/openclaw/pull/214000)
- **[CLOSED] #214142** — macOS Gateway 在 LaunchAgent 配置省略 `RunAtLoad`/`KeepAlive` 时保持手动启动，避免隐式开启登录自启与自动重启。关闭 #214135。
  [链接](https://github.com/openclaw/openclaw/pull/214142)
- **Issues 侧关闭**：#149361（WebUI 性能与稳定性 Umbrella）、#124306（exec 审批卡片未提示挂载点风险）、#181084（35k 事件大会话导致 SQLite 快照读取缓慢）、#187350（插件元数据快照每次启动全量扫描，6,495 文件耗时 58s）、#188593（SQLite 快照回收始终失败）、#183497（OpenAI 兼容 API 会话生命周期控制）等。这些关闭显示 WebUI 性能、启动性能和存储层问题进入收尾阶段。

整体推进方向：**实时语音/会话状态稳定**、**桌面端启动行为**、**WebUI 与会话存储性能**三条线同步收敛。

## 4. 社区热点

- **#149361 [CLOSED] WebUI 性能与稳定性 Umbrella**（51 条评论，今日评论最多）— 跨桌面与移动端的 WebUI 性能/稳定性问题索引，含复现证据与修复方案，小修复分批合入。反映用户对 WebUI 卡顿与重连的持续关注，今日关闭标志阶段性收口。
  [链接](https://github.com/openclaw/openclaw/issues/149361)
- **#150635 [OPEN] 短期记忆保留策略导致 nightly 淘汰，dreaming deep 阶段永不 promote**（34 条评论）— 短期 recall 存储达到 512 条上限后，dreaming 深阶段无法提升任何内容。属于记忆系统核心行为路径。
  [链接](https://github.com/openclaw/openclaw/issues/150635)
- **#207162 [OPEN][P0] SQLite WAL sidecar inode 在活跃 Gateway 下被替换，B-tree 损坏并 SIGKILL**（24 条评论，Linux ext4）— 生产环境现场报告，影响数据完整性。
  [链接](https://github.com/openclaw/openclaw/issues/207162)
- **#194664 [OPEN][P0] Codex 受保护延续阻塞所有后续消息，而 session Stop 显示无活跃 run**（12 条评论）— 发布阻塞级 UX 问题。
  [链接](https://github.com/openclaw/openclaw/issues/194664)
- **#214065 [OPEN][P0] Control UI 连接模型/服务时应提供匹配的已保存 Secrets**（7 条评论，当日新开）— 由 roboclaw-bot 提交。
  [链接](https://github.com/openclaw/openclaw/issues/214065)

**背后诉求**：记忆系统的“保留—提升”语义正确性、SQLite 存储层在真实部署下的稳健性、以及 Control UI 作为主要操作面的完整度，是目前社区关注度最高的三大主题。

## 5. Bug 与稳定性

按严重程度排列：

**P0**
- **#207162 [OPEN]** SQLite WAL sidecar inode 在活跃 Gateway 下被替换 → B-tree 损坏与 SIGKILL（2026.11.10，Linux ext4）。标签含 `impact:data-loss`、`impact:crash-loop`，暂无 fix PR。
  [链接](https://github.com/openclaw/openclaw/issues/207162)
- **#194664 [OPEN]** Codex 受保护延续阻塞所有后续对话，且 Stop 报告无活跃 run（2026.11.1）。标签 `impact:ux-release-blocker`，暂无 fix PR。
  [链接](https://github.com/openclaw/openclaw/issues/194664)
- **#211931 [OPEN]** Control UI 发起的更新在 npm 安装下报 “No Git release is available for this channel”，CLI 路径正常（2026.12.04 报告）。暂无 fix PR。
  [链接](https://github.com/openclaw/openclaw/issues/211931)
- **#214065 [OPEN]** Control UI Secrets 复用能力缺失（功能请求，标 P0）。
  [链接](https://github.com/openclaw/openclaw/issues/214065)

**P1**
- **#133296 [OPEN]** `secrets configure` 将共享 auth-profile 引用错误路由到 agent store，待安全审查。
  [链接](https://github.com/openclaw/openclaw/issues/133296)
- **#193150 [OPEN]** Dreaming Promotion cron 无运行进度输出，被 stuck-session 恢复机制误判并 abort（abort 实际不取消）多 agent 环境下每夜发生。
  [链接](https://github.com/openclaw/openclaw/issues/193150)
- **#135628 [OPEN]** context-engine turn outbox 因孤立 “admitted” 行被永久饿死，只有原 session 能回收。
  [链接](https://github.com/openclaw/openclaw/issues/135628)

**P2（含回归/状态错误）**
- **#138528 [OPEN]** stuck-session 恢复在 `abort()` 时丢弃 `blocked_tool_call` 分类，cron 被 exec 审批门杀死后无原因记录。
  [链接](https://github.com/openclaw/openclaw/issues/138528)
- **#137710 [OPEN]** 原生 Codex 完成记录已写入，但不能唤醒 `sessions_yield` 父会话。有 `linked-pr-open`。
- **#158144 [OPEN]** claude-cli 长会话固定在被周限额的 Anthropic profile，不回退到 `auth.order` 下一个 profile，`impact:auth-provider`。
  [链接](https://github.com/openclaw/openclaw/issues/158144)
- **#194164 [OPEN]** Gateway 启动后记忆索引不自动开始，需首次 `memory_search` 才创建 indexing manager（2026.10.10）。
  [链接](https://github.com/openclaw/openclaw/issues/194164)
- **#209164 [OPEN]** Memory provenance 对单次不可信写入直接移除整份 `USER.md`/`MEMORY.md`，建议改为隔离该变更而非整文件，待安全审查。影响 `session-state`、`security`。
  [链接](https://github.com/openclaw/openclaw/issues/209164)

## 6. 功能请求与路线图信号

- **#138990 [OPEN]** 前台 WebChat 长任务的可执行检查点与有界让出（配置静默时间/工具调用预算后发布状态并让出）。待产品决策，与 #213820（WebChat 投影重建期间保持响应）方向一致，可能进入下一版本。
  [链接](https://github.com/openclaw/openclaw/issues/138990)
- **#184803 [OPEN]** Talk 实时通话中关闭/替换“口头任务回执”的开关（GPT-Live 场景）。P3，待产品决策。
  [链接](https://github.com/openclaw/openclaw/issues/184803)
- **#209164 [OPEN]** Memory provenance 改为“隔离变更而非隔离文件”——已有明确 fix 形状与复现，待安全审查，**较可能纳入后续版本**。
- **#214065 [OPEN]** Control UI 连接 provider 时提供匹配的已保存 Secrets——当日新开即标 P0，且已 `ready for maintainer look` 的相邻 PR 较多，可能较快推进。
  [链接](https://github.com/openclaw/openclaw/issues/214065)
- **#164965 [OPEN]** voice-call 增加通话语言设置（当前经典通话固定 en-US 识别与 `<Say>`）。P2，待产品决策。
  [链接](https://github.com/openclaw/openclaw/issues/164965)
- **#179292 [OPEN]** 可选启用使用预算契约，按表面（agent/channel/cron/subagent）归集 token 成本并提供可执行预算钩子。P2，待产品决策。
  [链接](https://github.com/openclaw/openclaw/issues/179292)

**今日相关 fix PR 信号**：安全方向有 #214178（沙箱启动检查限制在工作区内，`impact:security`）、#214165（生成 ACP agent 时保留会话权限）、#214155（workspace-only Claude CLI agent 读取已安装 skill）；工具缓存方向有 #214173（延迟工具调用时保持 prompt cache 热）；更新器方向有 #214081（缩短旧版本升级时 Doctor 耗时，实测 278s）、#213705（node-only 安装的 CLI 更新路径）。

## 7. 用户反馈摘要

- **WebUI 体验**：Umbrella #149361 与 #149727（测量滚动补偿触发额外历史加载）显示桌面/移动端在长会话、重连场景下仍有卡顿与多余加载，属高频抱怨区。
- **大库升级后不可用**：PR #213820 描述 98 GB agent 数据库、约 20 个恢复轮次加转录回填时，WebChat 请求失败约 **23 分钟**，是当前最影响使用连续性的现场痛点之一。
- **升级过程冗长**：#214081 记录在 2026.9.7 升级中 `post-plugin doctor` 耗时 **278 秒**。
- **记忆系统“用户信任”问题**：#209164 指出单次不可信写入剥夺整份 `USER.md`/`MEMORY.md` 的上下文，用户希望**粒度更细的隔离**；#150635 与 #193150 显示 dreaming/记忆提升链路在真实多 agent 部署中行为不可预期。
- **鉴权配置摩擦**：#158144 中长会话被锁死在已达周限额的 profile，用户期望按 `auth.order` 自动切换；#133296 的共享/独立 store 混淆增加了 secrets 管理风险。
- **移动端离线行为**：多条 Android/iOS PR（#214158、#213885）源于“离线排队消息重连后误发/误示重试”的真实场景，用户对离线队列语义敏感。

## 8. 待处理积压

以下为**创建时间久、评论多、仍 OPEN 且无新 fix PR** 的重要条目，建议维护者优先分诊：

- **#150635**（2026-09-17 创建，34 条评论）— dreaming 深阶段永不 promote，P2，`no-new-fix-pr`。
  [链接](https://github.com/openclaw/openclaw/issues/150635)
- **#138990**（2026-09-05，15 条评论）— WebChat 前台检查点策略，stale，待产品决策。
- **#184803**（2026-10-26，13 条评论）— Talk 口头回执开关，P3，stale。
- **#173599**（2026-10-16，12 条评论）— macOS 26 翻译选择器下 iMessage 隐藏 edit 操作，stale，有 linked PR。
- **#133296**（2026-08-30，P1，9 条评论）— Secrets 路由到错误 store，**待安全审查**，长期未推进。
  [链接](https://github.com/openclaw/openclaw/issues/133296)
- **#158144**（2026-09-25，P2，9 条评论）— claude-cli 会话鉴权不回退，待安全审查。
- **#164965**（2026-10-04，9 条评论）— 通话语言设置，stale，待产品决策。
- **#135628**（2026-09-01，P1，7 条评论）— context-engine outbox 饿死，长期存在。
  [链接](https://github.com/openclaw/openclaw/issues/135628)

**PR 侧提醒**：待合并 PR 达 229 个；#214158（Android 停止消息的 Retry）、#214170（移动端模型/effort/speed 布局）、#214169（Linux Quick Chat 草稿收件人保持）均处 `waiting on author` 或 `needs proof`，需作者补证据方可推进。

---
*数据来源：OpenClaw GitHub 仓库，统计截至 2026-12-06。本报告仅基于所提供的 Issues/PR/Release 摘要，未对未列出的条目作推断。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-06）

## 1. 生态全景

今日生态整体呈"少数高活跃、多数静默"的极化格局：OpenClaw、Hermes Agent、ZeroClaw、CoPaw 四个项目维持高提交量，而 NanoClaw、IronClaw、PicoClaw、LobsterAI 处于低活跃或单事件状态，NullClaw、TinyClaw、Moltis、ZeptoClaw 过去 24 小时无活动。共同瓶颈不在"发现问题"，而在"合并吞吐"——Hermes Agent 49 条待合并仅 1 条关闭、CoPaw 14 条 PR 零合并、ZeroClaw 47 条待合并，评审通道成为生态位的普遍短板。技术焦点集体转向**安全边界与状态一致性**：凭证不落地、沙箱不可绕过、会话历史不被误删，成为跨项目的高频议题。与此同时，PicoClaw 出现社区自建 fork 并公开质疑"仓库无人维护"，是今日唯一触及项目可持续性叙事的信号。

---

## 2. 各项目活跃度对比

| 项目 | Issues（今日更新） | PR（今日更新） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（关闭 369，约 74%） | 500（合并/关闭 271，待合并 229） | v2026.10.35 `extended-stable` | 高活跃、吞吐健康；P0 可靠性问题未收敛 |
| **NanoBot** | 1（#7019 新 Bug） | 27（合并/关闭 20，待合并 7） | 无 | 高活跃、合并率高；WebUI 改动集中于单一作者 |
| **Hermes Agent** | 50（活跃 42，关闭 8） | 50（待合并 49，关闭 1） | 无 | 高活跃但**合并通道严重拥堵**，稳定性欠账多 |
| **PicoClaw** | 5（多为 stale 回活跃） | 3（关闭 2 维护性，在途 1） | 无 | 低活跃、**项目可持续性存疑**（社区 fork 公告） |
| **NanoClaw** | 2 新开，0 关闭 | 1 新开，0 合并 | 无 | 低活跃、零落地，onboarding 薄弱 |
| **IronClaw** | 1 新开（Provider 提案，0 评论） | 0 | 无 | 静默期，无功能推进 |
| **LobsterAI** | 1（#3306 阻塞 Bug） | 2 新开，0 合并 | 无 | 低活跃，"报障—修复"闭环待验证 |
| **CoPaw** | 5（全部 OPEN，3 Bug） | 14（**零合并**） | 无 | 高提交、零合并；**CI 全局故障 #9095** |
| **ZeroClaw** | 16（活跃 12，关闭 4） | 50（合并/关闭 3，待合并 47） | 无 | 高活跃但合并慢；安全主线演进积极 |
| **NullClaw / TinyClaw / Moltis / ZeptoClaw** | 无活动 | 无活动 | 无 | 静默 |

> 数据均来自各项目日报所列 24 小时窗口统计。OpenClaw 各项数量级显著高于其余项目。

---

## 3. OpenClaw 在生态中的定位

**规模优势**：OpenClaw 今日 Issues 与 PR 更新各 500 条、合并/关闭 271 条、并产出唯一的正式版本（`extended-stable` LTS 通道）。其余高活跃项目 PR 更新量在 14–50 条区间且多数零合并。OpenClaw 是唯一同时具备**大规模输入与高合并吞吐**的项目。

**技术路线差异**：OpenClaw 覆盖面最宽——实时语音（Google Live Talk 会话稳定性）、桌面端 LaunchAgent 行为、WebUI、迁移到 SQLite 存储层、记忆系统（dreaming / recall / provenance）、Control UI 等多子系统并行。其他项目多为更窄的切口：ZeroClaw 聚焦运行时 crate 拆分与凭证作用域、Hermes Agent 聚焦多平台消息投递确定性、CoPaw 聚焦会话存储与 Console。

**质量挑战同源**：OpenClaw 的 P0 问题（#207162 SQLite WAL inode 损坏、#194664 Codex 延续阻塞、#211931 更新通道失败）与 Hermes、CoPaw 的存储/会话类 Bug 指向同一类架构风险——**状态一致性与存储层稳健性在真实部署下尚未收敛**。OpenClaw 的优势是问题被更早、更大规模地暴露并被分类（`impact:data-loss`、`impact:crash-loop` 等标签体系成熟）。

**社区规模**：仅从评论数看，OpenClaw 单条 Issue 可达 51 条评论（#149361）、34 条（#150635），远超其他项目最高热度（ZeroClaw RFC 18 条、Hermes 13 条），社区参与度领先一个量级。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **凭证与权限安全边界** | ZeroClaw（#12422 作用域化凭证，牵引 7+ 实现 PR）、OpenClaw（#133296 Secrets 路由错误、#209164 记忆 provenance 隔离）、Hermes（配置密钥脱敏、账单按机器隔离）、PicoClaw（#3479/#3480 沙箱逃逸与文档不符） | 凭证不对 Agent 落地、审批不可绕过、错误粒度隔离而非整文件删除 |
| **会话 / 存储状态一致性** | OpenClaw（SQLite WAL 损坏、快照读取慢）、Hermes（`fallback_providers` 静默丢弃）、CoPaw（`2.3.1b2` 转录膨胀 30×、`full_history` 饱和）、ZeroClaw（#11711 裁剪永久删历史）、LobsterAI（#3306 回合归属失败卡 `reconciling`） | 历史不被误删/膨胀、恢复流程正确收敛、跨重启状态可预期 |
| **多 Provider 兼容与回退** | NanoBot（#7019 Groq 拒绝 `reasoning_content`）、Hermes（#165097 fallback 空链、#158734 kimi 参数丢失）、IronClaw（#8176 请求新增 Provider）、PicoClaw（#3471 LLMTR provider） | 会话历史需按 provider 隔离/清洗，回退链必须可靠 |
| **长上下文 / 内存与性能** | OpenClaw（98 GB 库升级后 WebChat 失败约 23 分钟）、NanoBot（#7014 覆盖索引、#7020 分片免复制）、Hermes（#158941 APU 显存预算误用） | 大库升级可用性、查询延迟、硬件探测准确性 |
| **无人值守 / 后台 Agent 行为** | ZeroClaw（#10968 无人值守轮次绕过审批，S0）、Hermes（#150542 webhook 拒绝 `[SILENT]`）、OpenClaw（#193150 dreaming cron 被误判 abort） | 后台任务的审批门、静默语义与进度可见性 |
| **CI / 评审基础设施** | CoPaw（#9095 全仓库 `pull_request_target` 启动失败）、Hermes / ZeroClaw（大批待合并积压） | 评审通道畅通本身成为健康度前提 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 架构特征（据材料） |
|---|---|---|---|
| **OpenClaw** | 全栈个人助手：语音、桌面、WebUI、记忆、Control UI | 自托管重度用户 | 多子系统 + SQLite 存储 + Gateway + 插件体系；LTS 通道 |
| **NanoBot** | WebUI 工作台体验与性能打磨 | 桌面工作台用户 | 网关侧 SQLite 覆盖索引优化，性能瓶颈已从渲染转后端查询 |
| **Hermes Agent** | 本地/边缘推理、多平台消息投递（Matrix/Discord/WhatsApp） | 远程无人值守部署、APU 边缘设备用户 | 多 provider fallback、gateway 重启治理、browser_vault |
| **ZeroClaw** | 安全治理与运行时架构 | 企业部署、合规敏感场景 | Rust 系（`zeroclaw-runtime` crate 拆分）、操作员管理凭证、A2A 协议 |
| **CoPaw** | Console 设置、会话历史/存储 | 多 IM 绑定（QQ）用户 | `2.3.1-beta.2` 存储迁移、ResponseCompression 中间件、CDP 浏览器 |
| **PicoClaw** | 嵌入式/低成本设备语音助手 + MCP | 老 Android 设备、电视控制 | Go（`agent_*.go`）、whatsmeow WhatsApp、deferred MCP 控 schema 体积 |
| **LobsterAI** | 桌面端（DSH）+ 插件体系 | 桌面插件用户 | 进程内 Cordis 插件、会话状态机 `reconciling` |
| **NanoClaw** | 首次启动 / onboarding | 新手 Linux 部署者 | onecli 集成、`.env` 配置预填 |

**关键分野**：ZeroClaw 与企业安全合规最贴近；PicoClaw 在资源受限硬件上定位最独特（schema 体积是硬约束）；OpenClaw 覆盖面最广但不是最专注；Hermes 是多平台投递一致性投入最深的项目。

---

## 6. 社区热度与成熟度

**第一层 · 快速迭代但合并滞后**：OpenClaw（合并吞吐最高，但 P0 未清）、Hermes Agent（功能扩张快、稳定性欠账多、49 待合并）、ZeroClaw（安全主线成组推进，47 待合并、多条 XL）、CoPaw（14 PR 零合并 + CI 故障）。这一层是社区贡献动能最强、但评审能力构成天花板的一组。

**第二层 · 质量巩固 / 打磨期**：NanoBot（20/27 合并，集中在 WebUI 可用性与性能，无新能力扩张）、LobsterAI（阻塞 Bug 与修复同日出现，等待验证）。特征是增量集中在体验而非功能。

**第三层 · 低活跃 / 可持续性存疑**：PicoClaw（5/8 更新带 stale，两条高危安全 Bug 进入 stale，社区 fork 公告 #3417）、NanoClaw（零落地）、IronClaw（静默）。PicoClaw 的 stale 机制正在把安全与治理问题一并边缘化，是成熟度倒退信号。

**第四层 · 静默**：NullClaw、TinyClaw、Moltis、ZeptoClaw。

**成熟度判据**：OpenClaw 与 ZeroClaw 具备较成熟的问题分类（impact 标签、S0–S3 分级、`needs-decision`/`sweeper:*`），NanoBot 评审流程规范（Playwright 前后对比截图）但存在单作者依赖；CoPaw 的 CI 故障说明其基础设施脆性高于代码本身。

---

## 7. 值得关注的趋势信号

1. **安全语义的"文档—实现一致性"正成为信任关键**。PicoClaw #3479/#3480 以"文档承诺 vs 实际行为"逐条列逃逸路径报障，用户按默认配置信任了它——这类不一致比普通 bug 更损伤信任。对开发者的启示：**默认配置的安全承诺必须有测试覆盖，沙箱/manifest 边界应视为产品契约而非实现细节**。

2. **凭证模型从"存储密钥"转向"作用域化授权"**。ZeroClaw RFC #12422（18 条评论）的核心是"授权 Agent 执行任务而不暴露底层凭证"，牵引出 Authorization Token、Vault 预置、浏览器凭据独立授权等成组 PR。企业订阅策略禁用 API Key（#7342）进一步推动身份型认证。这是**从 API-Key-centric 到 capability-based 的迁移信号**。

3. **状态机语义正确性被前置为 P0 级问题**。OpenClaw 的 `reconciling` 卡死、Hermes 的 `fallback_providers` 静默丢弃、LobsterAI 的 `sharedTurn`/`foreignInput` 误判、ZeroClaw 的裁剪永久删历史——**会话/回合/记忆的状态机是当前 bug 密度最高的区域**，且多为"静默失败"（无报错、只是不对），排障成本高。

4. **"会膨胀的数据"与"会误删的数据"双向受关注**。CoPaw `history.db` 203 MB → 6.0 GB（30×）、OpenClaw 98 GB 库升级 23 分钟不可用，与 ZeroClaw 裁剪永久删除历史形成两极。**存储层的保留策略、迁移路径与回收机制是升级事故高发点**，建议任何 schema 变更都配套迁移回滚与磁盘预算告警。

5. **无人值守 Agent 的审批与静默语义尚未标准化**。ZeroClaw #10968（后台轮次绕过审批，S0）、Hermes #150542（webhook 拒绝 `[SILENT]`）、OpenClaw #193150（cron 被 stuck-session 恢复误杀）说明：**cron/heartbeat/headless 路径的审批与错误分类是设计缺口**，与"交互式"路径行为不一致。

6. **CI 与评审吞吐本身已成为生态健康度的瓶颈变量**。CoPaw #9095 一条全仓库工作流故障即可能导致 14 条 PR 无法评审；Hermes/ZeroClaw 的大批 `needs-decision`/`needs-author-action` 积压。对开发者的参考：**合并通道是按提交量设计的，而非按评审能力设计**，需要显式 p2 合入窗口与 stale 豁免策略（尤其对安全类条目）。

7. **多 Provider 混用是真实工作流，但会话历史未做 provider 边界处理**。NanoBot #7019（Groq 拒绝含 `reasoning_content` 的历史）是典型：用户在 `fallback_models` / `/model switch` 后遭遇失败。**provider 间消息格式差异应在历史层做清洗或标注**，这是可复用组件（provider 适配层）的机会。

---

*说明：本报告所有数据与判断均来自各项目 24 小时日报快照；未见 fix PR 的条目仅代表快照范围内未发现对应项，不等同于不存在。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-06

## 1. 今日速览

今日 NanoBot 仓库呈高强度合并节奏：27 条 PR 更新中 20 条已合并/关闭、7 条仍待合并，且几乎全部集中单日完成，说明维护与评审吞吐处于高位。Issues 侧仅 1 条新增 Bug（#7019），属跨 provider 兼容问题，噪声低但需关注。无新版本发布，今日工作以 WebUI 体验打磨、性能优化和清理为主，而非核心能力扩展。整体活跃度评估：**高，健康度良好**，风险点是 WebUI 相关 PR 高度集中于单一贡献者，以及大量 `priority: p2` 待合并 PR 的评审积压。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日推进以 WebUI、性能与工程清理三条线为主，已合并/关闭的重要 PR：

- **#7017** 合并 NAN-625（多面板工作台 UX）与 NAN-626（顶栏导航与信息架构），并附带 ContextGraph 与 Liquid Glass 细节打磨 — HKUDS/nanobot PR #7017
- **#7014** 让 WebUI 会话列表由覆盖索引（covering indexes）提供，解决 #6997 之后仍存在的 SQLite 读耗时达数秒问题 — HKUDS/nanobot PR #7014
- **#6997** 降低聊天、设置与导航的渲染开销（#6989 的 WebUI 后续），在不缩短过渡、不删选项的前提下减少交互开销 — HKUDS/nanobot PR #6997
- **#7016** 移除已确认的死路径与过期 UI 资源，包括 11 种语言中已不再渲染的落地建议与旧批量归档对话框文案 — HKUDS/nanobot PR #7016
- **#7015** 实现 NAN-627：文档附件卡显示真实文件名，拒绝非文本 PDF/Office 预览，并加固临时聊天防护 — HKUDS/nanobot PR #7015
- **#7012** 修复 NAN-623：改进配对弹窗、频道安装预览与设置体验 — HKUDS/nanobot PR #7012
- **#7011** 实现 NAN-624：composer 权限下拉改为自解释标签（如 Workspace 级）并加内联说明 — HKUDS/nanobot PR #7011
- **#7013** TUI 在终端重启后经 OSC 7577 恢复原活动会话，仅限支持 Program Resume Protocol 的本地原生 TUI — HKUDS/nanobot PR #7013
- **#7021** 仅调整会话标题提示词：主任务明确后为未命名聊天命名，最终回复前在标题失实时重命名，未改动工具、权限或提示词投递 — HKUDS/nanobot PR #7021
- **#7026** 更新过期的微信群 2 邀请图（新图有效期至 2026-12-13）— HKUDS/nanobot PR #7026

**推进幅度评估**：本轮增量集中在可用性与性能而非新能力，WebUI 完成一轮体系化整备；核心网关与渠道逻辑改动有限。

## 4. 社区热点

今日数据中所有 PR 的评论数与点赞均为空值或 0，Issues 仅 #7019 有 1 条评论，**尚无可判定的高讨论热点**。相对最值得关注的两条：

- **Issue #7019**（[bug] Groq 在历史含其他 provider 的 reasoning_content 时请求失败）— 唯一有评论的讨论，且涉及多 provider 混用场景 — HKUDS/nanobot Issue #7019
- **PR #7023**（[webui, feature] 在会话内启动并归档已保存聊天）— 今日待合并 PR 中唯一的功能类提案，标 `priority: p2` — HKUDS/nanobot PR #7023

**背后诉求**：一是多 provider 回退/切换（`fallback_models`、`/model switch`）的会话历史需做 provider 间隔离或清洗；二是用户希望工作台会话可独立调度与归档，减少手工整理成本。

## 5. Bug 与稳定性

按严重程度排列：

1. **中高 — Issue #7019**（OPEN，**暂无 fix PR**）：Groq 的 OpenAI 兼容端点会拒绝携带 `reasoning_content` 的 assistant 消息；当 Groq 与其他 provider 混用（作为 `fallback_models` 条目或经 `/model switch` 切换后），会话历史会触发请求失败。这是跨 provider 组合下的功能性中断，影响回退链可靠性 — HKUDS/nanobot Issue #7019
2. **低 — PR #7025**（OPEN，本身即修复）：设置页非可点击行仍带整行 hover/active 与 `focus-within` 背景，造成误导性可点击暗示 — HKUDS/nanobot PR #7025
3. **低 — PR #7024**（OPEN，本身即修复，NAN-639）：顶栏视图切换时 Liquid Glass 边缘丢失、胶囊光学对齐不一致 — HKUDS/nanobot PR #7024
4. **已修复关闭**：#7012（配对弹窗与频道安装预览）、#7011（权限标签语义）、#7015（附件预览与临时聊天防护）、#7021（会话标题提示词）— 均已合入或关闭。

今日未见崩溃或回归类报告。

## 6. 功能请求与路线图信号

- **多 provider 互操作**（#7019 隐含）：需要按 provider 过滤或剥离 `reasoning_content`，否则回退与切换链路不可靠。属兼容性刚需，**建议优先于 p2 类 WebUI 项**。
- **会话级任务调度与归档**（#7023，OPEN，p2）：`start_session(title, task)` 启动已保存聊天，并能归档已完成会话而不打乱工作台布局 — HKUDS/nanobot PR #7023
- **终端会话恢复**（#7013，已关闭）：OSC 7577 恢复活动聊天，目前限于支持该协议的终端，后续可能扩展终端覆盖面。
- **长消息分片性能**（#7020，OPEN）：避免每次分片复制剩余未读后缀，改为在原串上保留位置并只搜索下一块 — HKUDS/nanobot PR #7020
- **顶栏面包屑对齐**（#7022，OPEN）：与首页标识居中对齐 — HKUDS/nanobot PR #7022

**路线判断**：下一版本大概率吸收 #7020、#7022、#7024、#7025 这批小颗粒改进；#7023 视评审进度而定；#7019 若无人接手，会成为多 provider 用户的持续痛点。

## 7. 用户反馈摘要

- **痛点（真实使用场景）**：用户在配置 `fallback_models` 或执行 `/model switch` 后遭遇 Groq 请求失败，说明"多 provider 混用 + 会话历史延续"是实际工作流，而当前历史未做 provider 边界处理（#7019）。
- **交互困惑**：设置页非可点击行出现 hover/焦点高亮，让用户误以为可点（#7025）；权限标签 `Default Permission` / `Full Access` 语义不清，需改为自解释标签并加内联描述（#7011）——反映权限边界对用户不可见是实际顾虑。
- **性能体感**：打开 Chats 面板或结束一轮对话时出现卡顿，根因在网关侧 SQLite 读取耗时（#7014 与 #6997 系列），说明瓶颈已从浏览器渲染转移到后端查询。
- **附件与预览**：文档附件卡未显示真实文件名、非文本 PDF/Office 被错误预览，影响辨认与使用（#7015）。
- **满意度信号**：多条 WebUI 改进 PR 附带 Playwright/Chromium 前后对比截图，作者自测流程规范；但因评论数为空，**无法从评论中提炼正面反馈**。

## 8. 待处理积压

今日数据未提供各条目的历史积压时长，以下为当前**待合并且值得维护者关注**的 7 条 OPEN PR：

- HKUDS/nanobot PR #7023 — `start_session` / 会话归档（feature, p2）
- HKUDS/nanobot PR #7024 — NAN-639 胶囊对齐与 Liquid Glass 边缘修复（p2）
- HKUDS/nanobot PR #7025 — 设置页多余 hover/焦点高亮修复（p2）
- HKUDS/nanobot PR #7020 — 长消息分片免复制（perf）
- HKUDS/nanobot PR #7022 — 顶栏面包屑与首页标识居中
- HKUDS/nanobot Issue #7019 — Groq `reasoning_content` 兼容问题，**无关联 fix PR，建议优先指派**

**健康度提示**：今日 20/27 条 PR 为关闭态，且 WebUI 相关改动（#7011–#7017、#7021、#7023–#7025）几乎全部来自同一作者，存在单点依赖与评审盲区风险；同时大量条目标 `priority: p2`，建议明确 p2 的合入窗口，避免待合并队列继续累积。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-06

> 数据来源：github.com/nousresearch/hermes-agent（基于提供的 Issues / PRs / Releases 快照）

---

## 1. 今日速览

过去 24 小时项目保持**高活跃度**：Issues 更新 50 条（新开/活跃 42，已关闭 8），PR 更新 50 条（待合并 49，已合并/关闭仅 1），无新版本发布。合并侧极度拥堵——近 50 条 PR 中仅 1 条关闭，说明审核吞吐已成为主要瓶颈。Bug 类 Issue 占比显著，集中在网关稳定性、会话状态、消息投递与桌面端离线等"可用性"问题；同时出现多条安全相关 PR（配置密钥脱敏、账单/凭据按机器隔离）。整体看，项目处于**功能扩张快、稳定性欠账多、合并通道偏窄**的状态。

---

## 2. 版本发布

无新版本发布，本节略。

---

## 3. 项目进展

今日合并/关闭量极低，可见的关闭条目以 PR 为主：

- **#165101 [CLOSED]** `fix(cron): retry transient Windows contention when reading jobs.json` — 处理 Windows 下 `atomic_replace` 写入瞬间读取 `jobs.json` 触发 Errno 13/32/33 的竞态，属小而明确的稳定性修复。https://github.com/NousResearch/hermes-agent/pull/165101

Issues 侧今日关闭 8 条，可见的包括 #141208（Matrix E2EE 双客户端）、#141567（网关重启循环 33h）、#145519（SQLite 1 MiB 扫描上限）、#139711（`target_busy` 误报）、#140638（WhatsApp 重试判定）、#139354（插件平台附件）、#149552（Kanban 4,000 字符截断）等，覆盖网关、投递、插件与 Kanban 多个子系统。

**整体评估：** 修复面在推进，但**合并吞吐严重不足**（49 条待合并 vs 1 条关闭），是当前项目健康度最需要关注的指标。

---

## 4. 社区热点

按评论数排序的高热度条目：

| 条目 | 类型 | 评论 | 核心诉求 |
|---|---|---|---|
| [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) | Bug / local-models | 13 | Linux AMD APU iGPU 显存预算误用全部系统内存（1.87x 高估 → `ErrorDeviceLost`），设备探测结果被 discrete-only 类型丢弃 |
| [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) | Feature / memory | 10 👍2 | 讨论内置记忆"无人值守整合"的显式 opt-in，同时保留审批门 |
| [#141208](https://github.com/NousResearch/hermes-agent/issues/141208) | Bug / Matrix（已关闭） | 8 | `hermes send` 在网关外启动第二个 E2EE 客户端，污染同一设备 crypto store |
| [#142640](https://github.com/NousResearch/hermes-agent/issues/142640) | Bug / browser_vault | 6 | 组合式过期日期 `<select>`（MM/YYYY）无法被选中 |
| [#155069](https://github.com/NousResearch/hermes-agent/issues/155069) | Bug / 仪表盘 | 6 | Skills/Tools 页在长耗时抓取期间持锁超时 |
| [#85427](https://github.com/NousResearch/hermes-agent/issues/85427) | Bug / Discord | 6 | "typing…"指示器双所有者生命周期与清理竞态 |

**分析：** 热点呈现两类诉求——(1) **本地/边缘推理的硬件适配**（#158941，APU 用户群体对本地模型预算准确性高度敏感）；(2) **多平台消息投递的确定性**（Matrix/Discord/WhatsApp 一系列同族问题）。#106919 是少数高 👍 的功能讨论，反映用户对"自主记忆整理"既期待又要求可控。

---

## 5. Bug 与稳定性

按严重程度排列（标注 fix PR 状态）：

**P1**
- [#141567](https://github.com/NousResearch/hermes-agent/issues/141567)（已关闭）网关重启循环 33h、9,152 次重启——上电遗留 `host-gateway` 记录经 PID 复用被判"存活"。**已关闭，未见对应 fix PR 在本快照中。**

**P2（影响核心可用性）**
- [#158941](https://github.com/NousResearch/hermes-agent/issues/158941) AMD APU 显存预算高估 → 加载即 `ErrorDeviceLost`。**无 fix PR。**
- [#164170](https://github.com/NousResearch/hermes-agent/issues/164170) Desktop "Backend offline"：四类独立卡死（404 不触发 fallback、learning-graph 全局锁、sqlite 连接池耗尽、300s code_exec）。**无 fix PR。**
- [#165097](https://github.com/NousResearch/hermes-agent/issues/165097) `fallback_providers` 归一化后为空链时被静默丢弃。**无 fix PR；但 PR [#133676](https://github.com/NousResearch/hermes-agent/pull/133676) 涉及动态多供应商 fallback，方向相关。**
- [#150542](https://github.com/NousResearch/hermes-agent/issues/150542) Webhook 触发运行拒绝 `[SILENT]` 并报"unexpected silence"错误。**无 fix PR。**
- [#158734](https://github.com/NousResearch/hermes-agent/issues/158734) kimi-k3 经 kimi-coding 供应商时，带参延迟工具调用参数到达为 `{}`。**无 fix PR。**

**P3**
- [#142640](https://github.com/NousResearch/hermes-agent/issues/142640) browser_vault 组合过期选择器失败。无 fix PR。
- [#155069](https://github.com/NousResearch/hermes-agent/issues/155069) 仪表盘持锁超时。无 fix PR。
- [#85427](https://github.com/NousResearch/hermes-agent/issues/85427) Discord typing 指示器同族竞态。无 fix PR。
- [#147723](https://github.com/NousResearch/hermes-agent/issues/147723) 移动端聊天气泡文本被裁切。无 fix PR。

**结论：** 今日报告的 P1/P2 问题基本处于"已定位、无 fix PR"状态，修复供给明显落后于问题发现速度。

---

## 6. 功能请求与路线图信号

| 需求 | 条目 | 关联 PR | 入库可能性判断 |
|---|---|---|---|
| 记忆整合显式 opt-in | [#106919](https://github.com/NousResearch/hermes-agent/issues/106919) | 无直接 PR | 高关注（👍2）、标记 `needs-decision`，倾向进入设计讨论 |
| A2A 跨 owner 的**请求级**同意规则 | [#159584](https://github.com/NousResearch/hermes-agent/issues/159584) | 无 | 安全类，已被 `type/security` 标注，可能进中长期路线 |
| 共享持久浏览器 profile（`browser.user_data_dir`） | [#165036](https://github.com/NousResearch/hermes-agent/issues/165036) | 无 | 明确场景（远程 VM 用户），可行性较高 |
| 多供应商动态启发式 fallback | — | [#133676](https://github.com/NousResearch/hermes-agent/pull/133676) | PR 已开，标记 `needs-decision` |
| Discord `$<profile>` 消息路由 | — | [#159794](https://github.com/NousResearch/hermes-agent/pull/159794) | PR 已开，多 profile 场景实用 |

---

## 7. 用户反馈摘要

- **本地推理用户（APU/边缘设备）**：显存预算与硬件探测不一致，导致能跑的模型跑不起来，体验挫败（#158941）。
- **远程/无人值守部署用户**：希望无需 VNC 就能配置共享浏览器 profile（#165036）；对 webhook 自主运行无法静默返回不满（#150542）。
- **多平台消息用户**：Matrix/Discord/WhatsApp 上出现"消息实际已送达却报错""重试不可达""typing 卡住"等不一致，核心痛点是**投递状态不可信**（#141208、#140638、#139711、#85427）。
- **Kanban 重度用户**：任务体被静默截断至 4,000 字符并被覆盖，担心状态损坏（#149552，已关闭）。
- **记忆功能用户**：既想要自动化，又强调默认保留审批门（#106919，👍2）。

---

## 8. 待处理积压

长期未响应/推进缓慢的重要条目：

- [#85427](https://github.com/NousResearch/hermes-agent/issues/85427)（创建 2026-08-13）Discord typing 生命周期问题族，活跃近 4 个月仍 OPEN，P2 且标记 `sweeper:risk-message-delivery`。
- [#106919](https://github.com/NousResearch/hermes-agent/issues/106919)（创建 2026-09-09）记忆整合 opt-in 讨论持续近 3 个月，`needs-decision`。
- [#133676](https://github.com/NousResearch/hermes-agent/pull/133676)（创建 2026-10-06）动态多供应商 fallback PR，`needs-decision` + `sweeper:risk-compatibility`，已挂起约 2 个月。
- [#130097](https://github.com/NousResearch/hermes-agent/pull/130097)（创建 2026-10-01）worktree 技能信任继承 PR，挂起约 2 个月。
- 合并通道本身：**49 条待合并 PR**，建议维护者优先清理 `needs-decision` 与 `sweeper:*` 标记的长期项，否则新提交将持续堆积。

---

*说明：本日报所有事实均来自所提供快照；未在快照中出现的 fix PR 状态标注为"无 fix PR"，仅表示当前可见数据范围内未发现对应项。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 — 2026-12-06

## 1. 今日速览

PicoClaw 今日处于**低活跃、低风险、但项目健康度存疑**的状态：无新版本发布，无新合并的功能性 PR，Issues/PRs 更新以既有条目的 stale 标记回活跃为主。当日 8 条更新（5 Issues + 3 PRs）中，有 **5 条被标记为 stale**，说明大量讨论来自长期沉寂条目的重新活跃，而非新增开发投入。已合并/关闭的 2 个 PR 均为维护性改动（上游同步、CI 调整），不涉及新功能。最值得关注的信号是 Issue #3417 中社区成员宣布自行维护 fork，并指出原仓库"appears to be unmaintained"——这是对项目可持续性的直接质疑。

## 2. 版本发布

无新版本发布。

（上下文参考：Issue #3481 提及用户当前使用 **v0.3.1** 作为运行环境。）

## 3. 项目进展

今日关闭的 2 个 PR 均为非功能增量：

- **#2810 [CLOSED] Sync with upstream/main (1095 commits) + forward-port magicform customizations**
  https://github.com/sipeed/picoclaw/pull/2810
  同步上游约 1095 个提交（上次同步点为 `7ea7bb0`），并将 6 个定制提交前向移植到上游重构后的布局（agent loop 拆分为 `agent_*.go`、工具目录重组）。该 PR 从 2026-05-07 持续到 2026-12-06 才关闭，属于长期积压项的清理，反映的是第三方 fork 的同步工作，而非主干功能推进。

- **#2516 [CLOSED] chore(ci): disable scheduled sync-rebase trigger**
  https://github.com/sipeed/picoclaw/pull/2516
  移除 sync-rebase workflow 的每日 cron 触发，保留 `workflow_dispatch` 手动触发；无代码变更、无 CI 影响。

**整体评估**：项目今日在功能层面**前进了约 0**。两个关闭项属于维护债清理，待合并队列仍有 1 个（#3471）。

## 4. 社区热点

按评论数排序：

1. **#3417 [OPEN] [stale] [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw** — 7 条评论（今日最高）
   https://github.com/sipeed/picoclaw/issues/3417
   作者 afjcjsbx 表示原仓库"目前似乎无人维护"，社区仍有显著需求，因此建立并积极维护 fork。**这是今日最重要的信号**：它把"项目是否还活着"从猜测变成了公开议题，7 条评论表明社区对此有真实分歧或关切。

2. **#3481 [OPEN] [stale] [Feature] Allow exact-name calls to deferred MCP tools** — 2 条评论
   https://github.com/sipeed/picoclaw/issues/3481

3. **#3480 / #3479 [OPEN] [stale] [BUG]** — 各 1 条评论，均由同一作者 `Android-Login-Analysis` 提交
   https://github.com/sipeed/picoclaw/issues/3480
   https://github.com/sipeed/picoclaw/issues/3479

**诉求分析**：热点集中在两端——一端是**项目治理与可持续性**（#3417），另一端是**安全边界与 MCP 能力**（#3479/#3480/#3481）。后者由同一用户在两天内连续提交，指向对沙箱/权限模型的系统性审查，而非零散报障。

## 5. Bug 与稳定性

今日无新报告的 bug（两条 bug 均创建于 2026-11-29，今日仅因 stale 标记重新更新）。按严重程度：

- **高 — #3480 [OPEN] [stale] [BUG] Guards cover less than the docs suggest**
  https://github.com/sipeed/picoclaw/issues/3480
  三类防护存在"单边生效"问题：`restrict_to_workspace` 不作用于 MCP 工具；子进程隔离不作用于 `edit_file` / `append_file`；exec 拒绝规则可被引号方式绕过。**安全语义与文档不符**，属文档-实现一致性缺陷，影响面跨工具与 exec 两条路径。

- **高 — #3479 [OPEN] [stale] [BUG] Workspace and path checks can be left**
  https://github.com/sipeed/picoclaw/issues/3479
  在默认 `restrict_to_workspace: true` 下，文件工具的路径检查仍可通过 allow-path 同级路径、符号链接目录、shell 执行前的 swap、以及 `.git` 指针逃逸工作区。**这是沙箱逃逸类问题**，与 #3480 同源。

**Fix PR 状态**：两条均**无对应 fix PR**，且均带 stale 标记，存在被自动关闭的风险。建议维护者优先处理，因默认配置即受影响。

## 6. 功能请求与路线图信号

- **#3487 [OPEN] [Feature] WhatsApp Business Cloud API (official Meta) channel**（今日新建，0 评论）
  https://github.com/sipeed/picoclaw/issues/3487
  现有两条 WhatsApp 路径均为非官方实现：`pkg/channels/whatsapp`（通用 WebSocket 桥）与 `pkg/channels/whatsapp_native`（whatsmeow，个人号扫码配对），均未走 Meta 官方通道。诉求明确（合规/稳定性），但**无对应 PR**，短期内纳入版本的可能性低。

- **#3481 [OPEN] [stale] [Feature] Allow exact-name calls to deferred MCP tools**
  https://github.com/sipeed/picoclaw/issues/3481
  场景具体：v0.3.1 在老 Android 手机上跑语音助手，TV 的 MCP 工具保持 deferred 以控制 schema 体积，但实时请求中无法按精确名调用。这是**延迟加载机制与可用性之间的设计缺口**，实现成本应较低。

- **#3471 [OPEN] [stale] feat(providers): add LLMTR as an OpenAI-compatible provider**
  https://github.com/sipeed/picoclaw/pull/3471
  为 `llmtr` 增加命名 provider，默认 API base `https://llmtr.com/v1`，避免覆盖其他 provider 配置。**这是今日唯一在途功能 PR**，改动范围小、模式已有先例，是下一版本最可能落地的功能项。

## 7. 用户反馈摘要

- **"项目是否还在维护"是核心不满**：#3417 明确以"仓库目前似乎无人维护"为前提发起 fork，且有 7 条评论参与讨论。这比任何单个 bug 更能反映用户信心问题。
- **真实使用场景偏嵌入式/低成本设备**：#3481 的用户在**老 Android 手机**上跑语音助手，并用 MCP 控制电视——说明 PicoClaw 的实际部署环境是资源受限设备，schema 体积和延迟加载是硬需求，而非优化项。
- **安全预期落空**：#3479/#3480 的作者以"文档承诺 vs 实际行为"的对照方式报障，逐条列出逃逸路径，说明用户按文档设置了默认安全配置并信任它——这类不一致比普通 bug 更损伤信任。
- **渠道覆盖不足**：#3487 指出 WhatsApp 仅有两个非官方路径，用户希望走 Meta 官方 Cloud API，反映对**合规与生产可用性**的诉求。

## 8. 待处理积压

需维护者关注的高优先级长期项：

| 条目 | 类型 | 创建时间 | 积压时长 | 风险 |
|---|---|---|---|---|
| [#3417](https://github.com/sipeed/picoclaw/issues/3417) 社区 fork 公告 | Issue | 2026-10-06 | 约 2 个月 | 治理/声誉，7 条评论，**建议官方正式回应** |
| [#3479](https://github.com/sipeed/picoclaw/issues/3479) 工作区路径逃逸 | Bug | 2026-11-29 | 7 天 | 安全，默认配置受影响，无 fix PR |
| [#3480](https://github.com/sipeed/picoclaw/issues/3480) 防护覆盖不全 | Bug | 2026-11-29 | 7 天 | 安全，与 #3479 同源 |
| [#3481](https://github.com/sipeed/picoclaw/issues/3481) deferred MCP 精确调用 | Feature | 2026-11-29 | 7 天 | 有明确用户场景，实现成本低 |
| [#3471](https://github.com/sipeed/picoclaw/pull/3471) LLMTR provider | PR | 2026-11-14 | 22 天 | 唯一在途功能 PR，已 stale |

**健康度提示**：今日 8 条更新中 5 条带 `[stale]`，且两条高危安全 bug 已进入 stale 状态。stale 机制正在把安全类问题与治理类问题一并边缘化，建议对 `[BUG]` 与安全相关条目**豁免自动 stale**，并对 #3417 给出官方立场——否则社区 fork 的叙事会持续自我强化。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 — 2026-12-06

## 1. 今日速览

今日项目活跃度偏低，共有 3 条变更（2 条新 Issue、1 条新 PR），全部处于待处理状态，无合并、无关闭、无新版本发布。两条 Issue 均由同一用户 FlorianHeigl 提交，集中在首次启动/setup 体验与错误处理上，指向 onboarding 环节的薄弱点。唯一 PR（#4640）针对 Claude 会话在 safeguard 拒绝后"污染后续轮次"的问题，属于会话稳定性修复。整体看，今日无代码落地，社区讨论集中在少数独立报告者上，项目健康度平稳但维护响应速度值得关注。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无合并或关闭的 PR，项目代码层面无向前推进。唯一待合并 PR #4640 尚未评审：

- **#4640 [OPEN] fix: recover Claude sessions after safeguard refusals** — 作者 sanketpatel32
  链接: nanocoai/nanoclaw PR #4640
  修复思路：Claude 的 safeguard 拒绝被当作终端 SDK 结果，导致 stale-session 恢复逻辑不会触发，被拒绝的轮次残留在 resumed transcript 中并污染同一会话的后续轮次。该 PR 旨在阻止单次拒绝影响后续对话。若合入，将改善会话连续性稳定性，但截至今日仍待评审。

## 4. 社区热点

今日所有条目评论数与反应数均为 0，"最热"仅以内容重要性衡量：

- **Issue #4642 [OPEN] [bug] onecli error handling/propagation has some issues** — 作者 FlorianHeigl
  链接: nanocoai/nanoclaw Issue #4642
  诉求：首次启动时 onecli 的任何错误都被统一归类为"默认密码错误"，不区分实际错误信息，导致用户被误导、难以定位真实问题。
- **Issue #4641 [OPEN] please read .env during setup** — 作者 FlorianHeigl
  链接: nanocoai/nanoclaw Issue #4641
  诉求：希望在 setup/首次启动时读取 `NANOCLAW_DEFAULT_MODEL`、base URL 等 `.env` 配置并预填对话框，避免配置出错后反复手动重填。

两条 Issue 共同指向"首次启动体验"这一主题，且出自同一用户，说明 onboarding 流程对新手不友好。

## 5. Bug 与稳定性

按严重程度排列：

1. **中高 — Issue #4642：onecli 错误处理/传播缺陷**
   链接: nanocoai/nanoclaw Issue #4642
   影响：首次启动时 onecli 的任何错误都被判为默认密码错误，错误信息被掩盖，误导排障。影响版本/提交 `e6c005e`，平台 Linux。**目前无 fix PR。**

（注：PR #4640 涉及 Claude 会话稳定性，但以 PR 形式提交，非今日新报 Issue，见第 3 节。）

## 6. 功能请求与路线图信号

- **setup 阶段读取 `.env` 预填配置（Issue #4641）**
  链接: nanocoai/nanoclaw Issue #4641
  属于 setup/UX 改进型请求，实现成本相对低、收益明确（减少重复输入与配置错误）。目前无对应 PR，纳入下一版本的可能性取决于维护者对 onboarding 的优先级判断。

暂无其他功能请求，也无 PR 与上述请求直接对应。

## 7. 用户反馈摘要

基于今日 2 条 Issue 的正文（均无评论）：

- **痛点一：错误信息失真。** 用户反馈 onecli 启动错误一律显示为密码错误，无法根据真实报错排查（#4642）。
- **痛点二：setup 重复劳动。** 用户表示 setup 出问题时需反复手动重新输入配置，体验"很挫败"（"very frustrating"）；期望从 `.env` 读取 `NANOCLAW_DEFAULT_MODEL` 与 base URL 自动预填（#4641）。
- **使用场景：** Linux 平台首次启动部署（#4642 明确标注 Host platform 为 Linux）。
- **态度：** 反馈整体为建设性请求，未表达对核心功能的否定。

## 8. 待处理积压

今日数据未提供长期未响应条目的时长信息，仅能提示以下需维护者关注：

- **Issue #4642** 与 **Issue #4641**：均为 2026-12-06 新建、0 评论、0 反应，尚未获维护者回应。
- **PR #4640**：新建待评审，尚无评论，涉及会话稳定性，建议优先安排评审以确认修复方向。

> 说明：本次数据仅覆盖过去 24 小时，无法据此判断更长期的历史积压情况；如需识别陈年 Issue/PR，建议补充按创建时间排序的完整列表。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报 · 2026-12-06

## 1. 今日速览

今日项目活跃度**偏低**：过去24小时仅有 1 条 Issue 更新（新开 0 条关闭，仅 1 条新开），PR 更新为 0 条，无新版本发布。唯一动态是社区用户提交的 LLM Provider 接入类功能请求（Issue #8176），无代码提交或合并活动。项目当日无任何功能推进或缺陷修复，处于静默状态，未见稳定性风险信号。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

今日无合并/关闭的 PR，项目功能推进量为 **0**。无 Issue 被关闭，无 Release 产出，代码主线当日无可见变化。

## 4. 社区热点

今日仅 1 条 Issue，且评论数为 0、👍 为 0，尚无实际讨论热度：

- **[#8176 [OPEN] feat: add OpenAny as a built-in OpenAI-compatible LLM provider](https://github.com/nearai/ironclaw/issues/8176)**
  作者 siopenany，创建并更新于 2026-12-06，0 评论、0 反应。
  诉求：请求将 OpenAny 作为一等公民加入内置 Provider 目录（`crates/domains/ironclaw_llm/assets/providers.json`），与 io.net、Together、MiniMax 并列。OpenAny 被描述为连接业务与智能体的 B2A（Business-to-Agent）Gateway。

**分析**：该请求本质是希望扩展 IronClaw 的 OpenAI 兼容 Provider 生态，接入方式与现有第三方 Provider 采用同一配置增量的轻量路径，技术成本相对可控。但提出者与提案对象同名（siopenany / OpenAny），存在供应商自我推广性质，维护者需在接入标准（合规、SLA、文档、密钥管理）上保持一致门槛。

## 5. Bug 与稳定性

今日无 Bug、崩溃或回归问题报告（0 条）。稳定性方面无风险信号。

## 6. 功能请求与路线图信号

今日功能请求共 1 条：

- **Provider 目录扩展（Issue #8176）**：新增 OpenAny 为内置 OpenAI 兼容 LLM Provider。
  **纳入下一版本的可能性判断**：当前无任何关联 PR，也无维护者回应，处于提案初始阶段。由于改动点为静态 Provider 清单（`providers.json`）加一条条目，若维护者认可其 B2A Gateway 定位与兼容性，落地难度较低；但今日无代码信号，暂**无法判断**是否进入下一版本，需等待维护者表态。

## 7. 用户反馈摘要

今日 Issues 无评论，可提炼的信息仅来自 Issue #8176 正文：

- **使用场景**：用户希望通过 B2A Gateway（Business-to-Agent）将业务系统与智能体连接，并期望该能力以“内置 Provider”方式直接可用，而非外部自定义配置。
- **痛点指向**：现有内置 Provider 目录（io.net、Together、MiniMax 等）未覆盖其服务，用户希望获得与既有 Provider 同等的“一等公民”体验。
- 今日无满意度/不满意度类反馈数据。

## 8. 待处理积压

今日数据仅覆盖 24 小时窗口，未提供长期未响应 Issue/PR 的清单，**无法据此判断积压情况**。建议维护者关注：

- **[#8176](https://github.com/nearai/ironclaw/issues/8176)** 目前 0 评论、0 反应，若持续无回应，可视为新增的待响应项。

---

**健康度小结**：当日项目处于低活跃静默期，无发布、无合并、无缺陷，稳定性无异常；唯一增量是一条尚未获得社区与维护者互动的 Provider 接入提案，建议在下一工作日给予初步回应以维持社区参与度。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报（2026-12-06）

## 1. 今日速览

项目今日活跃度偏低但方向集中：过去 24 小时仅 1 条 Issue、2 条 PR 更新，无新版本发布。核心事件是一条桌面端“每会话只能发送一次消息”的阻塞性 Bug（#3306）与其对应修复 PR（#3307）同日出现，作者相同（dcn-autotest-team），形成“报障—修复”闭环。另一条 PR #3305 属体验小改进。当日无任何 PR 被合并或关闭，Bug 仍处于待验证状态，项目健康度取决于 #3307 的评审与合入速度。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无已合并或已关闭的 PR，项目代码主干未向前推进。两项待合并工作：

- **#3307** `fix(dsh): settle desktop turns that contain plugin-injected context` —— 修复插件注入上下文导致回合归属判定失败的根因，与 #3306 直接对应，是恢复桌面端连续对话能力的关键改动。[链接](https://github.com/netease-youdao/LobsterAI/pull/3307)
- **#3305** `fix(dsh): open web-only plugins from settings` —— 为无内嵌面板的 web-only 插件（如 DS Harness Remote）在设置行中增加“Open in full DSH view”入口，修复 #3289。[链接](https://github.com/netease-youdao/LobsterAI/pull/3305)

## 4. 社区热点

今日整体讨论量极低，互动数据有限：#3306 为唯一有评论的条目（1 条评论），两条 PR 的评论数均为 `undefined`，全部条目 👍 均为 0，暂无显著社区热点。

- **#3306**（1 条评论）：桌面端阻塞性 Bug 报告，附主进程日志片段。[链接](https://github.com/netease-youdao/LobsterAI/issues/3306)

诉求分析：报告者（dcn-autotest-team）附带了可复现日志与内部状态（`runStatus: 'reconciling'`），偏工程化反馈而非普通用户求助，说明桌面端会话状态机的稳定性是当前关注焦点。

## 5. Bug 与稳定性

| 严重程度 | 条目 | 状态 | Fix PR |
|---|---|---|---|
| **高（阻塞核心功能）** | #3306 插件注入的会话上下文行导致回合归属失败；桌面会话每条只能发送一次消息，第二条发送失败并提示“这次任务的执行或模型设置尚未确认……”；日志显示 `[SessionCommand] Blocked by pending recovery { action: 'submit', runStatus: 'reconciling' }` | OPEN，2026-12-06 创建 | 已有：#3307（OPEN，待合并） |

按摘要推断的根因：插件（进程内 Cordis 插件）注入的上下文以 `user/message` 行写入会话日志，`source` 为 `{ kind: 'plugin:<name>', form: 'recall' }` 且无 `rpcId`；`inspectRemoteTurn()` 不识别此类被动上下文投影，进入 `claim()` 的 else 分支，将回合标记为 `sharedTurn` + `foreignInput`，导致真实回合无法正常结算，会话卡在 `reconciling`。该问题会使桌面端连续对话不可用，建议优先评审合入。

## 6. 功能请求与路线图信号

今日无独立功能请求类 Issue。可识别的路线图信号来自 #3305：web-only 插件在设置中存在但无法打开，说明插件体系正朝“远程/仅 Web 插件”形态扩展，插件入口的一致性与可发现性可能进入后续迭代。该改动范围小、关联既有 Issue #3289，具备较快合入可能。[链接](https://github.com/netease-youdao/LobsterAI/pull/3305)

## 7. 用户反馈摘要

今日可提炼的反馈来自 #3306：

- **痛点**：桌面端连续对话被“待恢复”状态阻断，第二条消息无法提交，用户被迫新建任务；错误提示“请稍后重试或新建任务继续”指向恢复流程未正确收敛。
- **使用场景**：桌面端会话中启用/使用插件注入上下文（`form: 'recall'`）后进行多轮对话。
- **满意度**：报告未表达对产品的正面或负面总体评价，仅聚焦该阻塞问题。
- 今日无其他 Issue 评论可供归纳。

## 8. 待处理积压

根据所供数据，无法识别长期未响应的积压项：今日所有条目均为 2026-12-06 当日创建与更新，数据中未包含更早的历史 Issue/PR。

需维护者关注的在办事项：

- **#3307** 待评审合并，直接影响 #3306 的修复进度。[链接](https://github.com/netease-youdao/LobsterAI/pull/3307)
- **#3305** 待评审合并，关联 #3289。[链接](https://github.com/netease-youdao/LobsterAI/pull/3305)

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

# CoPaw 项目动态日报 — 2026-12-06

> 数据说明：本次数据仅覆盖过去 24 小时（5 条 Issue 更新、14 条 PR 更新、0 个新版本）。所有条目均基于所提供材料，未提供的数据（如 PR 评论数）不作推断。

---

## 1. 今日速览

项目今日处于**高活跃、零合并**状态：24 小时内产生 14 条 PR 更新和 5 条 Issue 更新，但没有任何 PR 合并或关闭，也没有新版本发布，说明社区提交热度高而维护侧评审吞吐今日为零。Issue 侧 5 条全部为开启状态，其中 3 条为 Bug，尤其 `2.3.1-beta.2` 相关的两起（转录存储膨胀约 30 倍、`full_history=true` 导致后端饱和）指向同一 beta 版本的存储/会话层风险。CI 基础设施出现全仓库 `pull_request_target` 工作流启动失败，可能阻塞 PR 评审流程，是当前最需优先处理的项目健康度问题。整体判断：**社区贡献动能充足，但评审与合并节奏停滞，叠加 CI 故障，短期吞吐存在下滑风险。**

---

## 2. 版本发布

无新版本发布（最新 Releases 为空）。当前讨论集中在 `2.3.1-beta.2`（`2.3.1b2`）上，但该版本本周期内未发布新补丁。

---

## 3. 项目进展

**今日无合并或关闭的 PR**，14 条 PR 全部处于待合并状态。以下为当日新提交、与已知 Issue 关联较明确的 PR，反映维护方向：

- **#9094** `fix(reload): drain pathless history stores instead of raising` — 声称关闭 #8969（渠道配置保存后未热重载工作区）。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9094)
- **#9090** `fix(chats): guard optimistic history cursors and cap resume retries` — 修复 #9071，避免乐观 UUID 触发 `400 Invalid history cursor` 并限制 resume 重试。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9090)
- **#9087** `fix(mission): escape glob special chars in git exclude patterns` — 关闭 #9025，修复含 `[lang]`、`#docs`、`!notes` 等特殊字符的项目目录名生成 git exclude 时被当作 glob 解析的问题。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9087)
- **#9088** `fix(browser): preserve explicit timeout=0 in wait handlers` — 关闭 #9015，修复显式 `timeout=0` 被 `or 30_000.0` 静默替换的问题。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9088)
- **#9091** `fix(browser): ignore unsupported Linux URL handlers` — 修复 Linux 上 `kfmclient` 等 URL handler 被误识别为 Chromium 可执行文件、导致 Playwright 启动失败的问题。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9091)
- **#9082** `feat(console): add welcome appearance settings page` — 实现 #8732 的第一部分（欢迎语/描述覆盖）。[链接](https://github.com/agentscope-ai/QwenPaw/pull/9082)
- **#9081 / #9083** 两条 PR 均针对 `ResponseCompressionMiddleware` 扩展对 `application/javascript` 与 `text/css` 的压缩（#9081 关闭 #9080）。[#9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) · [#9083](https://github.com/agentscope-ai/QwenPaw/pull/9083)
- **#9089 / #9084** 两条文档 PR 同时针对 #9075，补充 `connect_cdp` 所需的 `cdp_url` 字段与 `avatar`/`guest` 身份说明。[#9089](https://github.com/agentscope-ai/QwenPaw/pull/9089) · [#9084](https://github.com/agentscope-ai/QwenPaw/pull/9084)

> 注：数据中存在若干**重复/竞争性 PR**（#9081 与 #9083 功能重叠；#9089 与 #9084 修复同一 Issue），维护者需择一合并，否则将产生冲突与评审浪费。

---

## 4. 社区热点

按本材料可见的评论数排序：

1. **Issue #9061**（3 条评论，今日最高）— 转录存储膨胀问题：[链接](https://github.com/agentscope-ai/QwenPaw/issues/9061)
2. **Issue #8969**（2 条评论）— 渠道配置保存未热重载：[链接](https://github.com/agentscope-ai/QwenPaw/issues/8969)

其余 Issues 各 1 条评论，PR 评论数未提供。所有 Issue 的 👍 均为 0，暂无明显社区投票信号。

**诉求分析**：今日讨论集中在**升级后的数据规模与配置一致性**——用户最关心的是升级 `2.3.1-beta.2` 后磁盘占用暴涨与配置热重载失效，而非新功能。这提示社区当前处于"持稳"心态，升级风险评估优先于尝鲜。

---

## 5. Bug 与稳定性

按严重程度排列：

| 级别 | Issue | 摘要 | 是否有 fix PR |
|---|---|---|---|
| **严重** | [#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061) | `2.3.1b2` 按会话转录存储比 legacy 大约 30×：203 MB `history.db` 迁移后变 6.0 GB，单会话 5.7 GB。长效实例升级即触发。 | 未见对应 PR |
| **严重** | [#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086) | 无界的 `full_history=true` 使后端饱和，大型 QQ 绑定会话无法通过 `/new` 恢复。版本 `2.3.1b2`，`app/chats/api.py` 与上游 main 逐字节一致。 | 未见对应 PR |
| **高（基础设施）** | [#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) | 自 2026-12-02 17:10 UTC 起，所有 `pull_request_target` 工作流启动即 `startup_failure`、0 个 job，影响每个 PR。 | 未见对应 PR |
| **中** | [#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969) | 保存渠道配置返回 HTTP 200，但运行中的 Scroll 工作区仍用旧配置（回归自 #8532）。 | 有：#9094 |

**稳定性观察**：#9061 与 #9086 均锁定 `2.3.1-beta.2`，且均涉及会话历史/存储层，存在**同一架构改动的共同根因可能**，建议合并排查。#9095 的 CI 故障与 PR 零合并在时间上重叠，可能是评审停滞的直接原因。

---

## 6. 功能请求与路线图信号

本周期仅 1 条新功能请求，另有 1 条通过 PR 落地的既有需求：

- **[#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085)** `[enhancement]` 定时任务「目标会话ID」下拉仅显示裸 UUID，且聊天列表右键「复制对话 ID」复制的是对话条目 `id` 而非真正的 `session_id`。请求下拉显示对话名称、并支持查看/复制 `session_id`。涉及 Core/Backend。**暂无对应 PR，可纳入下一版本候选。**
- **#8732 → PR [#9082](https://github.com/agentscope-ai/QwenPaw/pull/9082)** 欢迎页外观设置（欢迎语与描述自定义）已提交第一切片，若评审通过，预计进入下一版本的 Console 设置中心。

---

## 7. 用户反馈摘要

从 Issues 评论提炼（仅基于摘要可见信息）：

- **升级代价是核心痛点**：长效实例用户升级到 `2.3.1b2` 后磁盘占用从 203 MB 膨胀至 6.0 GB，用户在 Issue 中直接记录了 legacy 与新存储的对照数据，反映其对迁移安全性的担忧。([#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061))
- **配置"看起来成功、实际未生效"**：渠道配置保存返回 200 但运行工作区未切换，属于信任感损耗型问题。([#8969](https://github.com/agentscope-ai/QwenPaw/issues/8969))
- **会话恢复路径失效**：使用 `full_history=true` 的大型 QQ 会话在 `/new` 后无法恢复，直接影响重度 IM 用户的可用性。([#9086](https://github.com/agentscope-ai/QwenPaw/issues/9086))
- **UI 可识别性不足**：定时任务配置中 UUID 无法辨识、复制到错误 ID，属日常操作摩擦。([#9085](https://github.com/agentscope-ai/QwenPaw/issues/9085))

**满意度信号**：本周期无正向反馈或 👍 投票；用户投入大量精力提交版本号、提交哈希、可复现步骤，说明反馈质量较高但耐心正在被 beta 稳定性消耗。

---

## 8. 待处理积压

- **PR [#7066](https://github.com/agentscope-ai/QwenPaw/pull/7066)** `[first-time-contributor, Under Review]` `fix(drivers): persist rotated refresh_token for OAuth2 auth-code providers` — 创建于 **2026-08-16**，至今约 **112 天**未合并，且为首次贡献者 PR，长期挂起可能影响新人留存。
- **PR [#8133](https://github.com/agentscope-ai/PQwenPaw/pull/8133)**（原文链接见 [QwenPaw #8133](https://github.com/agentscope-ai/QwenPaw/pull/8133)）`[Under Review, size/XL]` `fix(console): repair CJK emphasis boundaries in chat Markdown` — 创建于 **2026-10-08**，约 **59 天**未合并；XL 标注提示评审成本高，但中文渲染问题对 CJK 用户影响直接。
- **CI 阻塞**：[#9095](https://github.com/agentscope-ai/QwenPaw/issues/9095) 若持续，将使上述积压与今日 14 条 PR 均无法完成有效评审，建议作为最高优先级处理。

---

**健康度小结**：社区贡献（14 PR/日）与反馈质量处于健康水平，但合并吞吐为 0、CI 全局失败、且两条 beta 严重数据类 Bug 尚无修复 PR，三者叠加构成短期风险。建议维护者优先恢复 `pull_request_target` 工作流，再集中处理 `2.3.1b2` 存储层问题并清理 #9081/#9083、#9089/#9084 的重复 PR。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-06

## 1. 今日速览

项目今日保持高活跃度但合并节奏偏慢：过去 24 小时 16 条 Issue 更新（新开/活跃 12、关闭 4）、50 条 PR 更新，仅 3 条合并/关闭，47 条待合并，PR 队列积压明显。讨论核心集中在身份与凭证安全（#12422 RFC 及其系列实现 PR）、运行时架构拆分（#12697）与无人值守 Agent 的审批绕过问题（#10968）。修复面有实质进展：Provider、OIDC、网关健康检查、会话存储等多项缺陷被关闭或提交修复。整体健康度：安全治理演进积极，但高优先级合并吞吐量是当前主要风险。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭记录有限（3 条 PR、4 条 Issue），推进点如下：

- **Gemini 输出 token 上限修复**（PR #12851，已关闭）：原生 Gemini 此前固定发送 `generationConfig.maxOutputTokens = 8192`，忽略别名配置的 `max_tokens`；工厂现已传入既有别名值。链接：zeroclaw-labs/zeroclaw PR #12851
- **网关启动期健康检查回归已关闭**（Issue #12766，S1）：启动时 MCP 工具列表连接导致 `/health` 无响应、存活探针反复重启 daemon 的问题已关闭。链接：zeroclaw-labs/zeroclaw Issue #12766
- **ACP 会话时间戳重写已关闭**（Issue #11675，S3）：替换裁剪后转录时 `acp_messages`/`acp_tool_calls` 的 `created_at` 被重写，已关闭。链接：zeroclaw-labs/zeroclaw Issue #11675
- **代码清理**：删除未被调用的 `resolve_thinking_from_message` 与 `ResolvedThinking`（Issue #12722，已关闭）。链接：zeroclaw-labs/zeroclaw Issue #12722

总体推进幅度有限：今日关闭项以中小型修复和清理为主，47 条待合并 PR 中多条为 XL 规模的安全相关改动，尚未进入主干。

## 4. 社区热点

- **#12422 RFC：操作员管理的服务凭证作用域化使用**（18 条评论，今日最热）：目标是让操作员授权 Agent 对某服务执行任务，而不暴露底层凭证。该 RFC 已牵引出成组实现 PR（#12490 scoped Authorization Token、#12408 Web 凭证管理、#12482/#12481 OpenBao/外部云 Vault 预置、#12517 凭证目录、#12659 SSH 密码/TOTP 绑定 Vault 授权、#12596 浏览器凭据与 TOTP 独立授权），是当前最大的安全设计主线。链接：zeroclaw-labs/zeroclaw Issue #12422
- **#11711 会话裁剪永久删除旧轮次**（5 条评论，S2）：长对话超出上下文预算触发裁剪后，旧轮次从会话存储中被永久删除。涉及数据丢失，值得优先关注。链接：zeroclaw-labs/zeroclaw Issue #11711
- **#12697 拆分 zeroclaw-runtime 为更小 crate 的 Tracker**（5 条评论，1 👍）：协调模块归属与拆分顺序，属长期架构债治理。链接：zeroclaw-labs/zeroclaw Issue #12697

诉求共性：社区关注点正从功能扩展转向**安全边界（凭证不落地、审批不可绕过）与运行时可维护性**。

## 5. Bug 与稳定性

按严重程度排列：

- **S0 · #10968（已关闭）**：无人值守轮次（cron、heartbeat、headless SOP、spawn_subagent）未构建 `ApprovalManager`，导致风险配置工具审批静默失效。属安全风险，今日已关闭，但需确认修复 PR 是否随批次落地。链接：zeroclaw-labs/zeroclaw Issue #10968
- **S2 · #11711（OPEN，持续活跃）**：会话裁剪永久删除历史轮次，数据丢失风险，未见关联 fix PR。链接：zeroclaw-labs/zeroclaw Issue #11711
- **S2 · #13094（OPEN，新报）**：工具参数 schema 清理在 `anyOf`/`oneOf` 简化后丢弃同级 `type` 及约束，可能导致 Provider 侧校验行为降级。暂无 fix PR。链接：zeroclaw-labs/zeroclaw Issue #13094
- **S3 · #12817（OPEN）**：Windows 平台 `commands::update::tests::windows_runtime_tests` 中两个锁交换测试偶发 os error 32（共享冲突）。暂无 fix PR。链接：zeroclaw-labs/zeroclaw Issue #12817
- **质量修复待合并**：PR #12992 修复工具调用流接缝处的空白规范化问题（dashboard 实时气泡拼接）。链接：zeroclaw-labs/zeroclaw PR #12992

## 6. 功能请求与路线图信号

- **身份认证扩展**：#7342 请求 Azure OpenAI 支持基于身份的认证（部分订阅策略禁用 API Key），与凭证安全主线一致，但自 2026-06 开放且仅 2 条评论，优先级 p2。链接：zeroclaw-labs/zeroclaw Issue #7342
- **Telegram 细粒度信任**：#13088 提议 `trusted_groups` 支持仅信任单个 forum topic（`chat_id:thread_id`），昨日新开、今日已有 2 条评论，规模较小，进入下一版本的可能性较高。链接：zeroclaw-labs/zeroclaw Issue #13088
- **多 Agent 安全边界**：#11667（委派轮次是否继承调用方命令策略）、#12287（peer-relay 链 A→B→A 需有限跳数）均属 Agent 间协作的隔离与成本控制，与 #10391 的 bounded delegate target 关联。链接：zeroclaw-labs/zeroclaw Issue #11667 / Issue #12287
- **入站 A2A 流式与任务生命周期 RFC**：#11891 指出入站实现与 A2A spec §3.1 的差距，属架构级重构提案。链接：zeroclaw-labs/zeroclaw Issue #11891
- **配置健壮性**：#13107（今日新开）建议移除从未实现的 `runtime.kind = "cloudflare"`，并让未知 runtime kind 报配置错误而非静默回退到 `native`。链接：zeroclaw-labs/zeroclaw Issue #13107
- **路线图 Tracker**：#10341 持续跟踪 Goal Mode V1/V2 实现批次。链接：zeroclaw-labs/zeroclaw Issue #10341

## 7. 用户反馈摘要

- **安全策略与现实部署冲突**：Azure 订阅策略禁止 API Key 认证，用户需要身份型认证（#7342）——反映企业环境对凭证形态有硬约束。
- **Agent 不应持有原始凭证**：操作员希望以最小权限授权 Agent 访问服务（#12422 的 18 条评论），说明部署方对凭证外泄的担忧是真实痛点。
- **数据可靠性隐忧**：会话裁剪导致历史丢失（#11711）影响长对话与审计场景。
- **消息渠道精细控制需求**：Telegram 群组场景下，用户希望对单个 topic 授权而非整群（#13088）。
- **配置容错期望**：`runtime.kind` 静默回退会掩盖误配置（#13107），用户期望显式报错。
- **认证互通问题**：#13115 提到基于 fosite 的发行方（如 Pocket ID）在 RFC 7662 introspection 返回无类型令牌，导致 dashboard 登录被拒，属互操作性抱怨。链接：zeroclaw-labs/zeroclaw PR #13115

## 8. 待处理积压

- **PR #12490**（2026-11-16 创建，XL）：scoped Authorization Token 凭证，RFC #12422 的核心实现，仍在等待新必选 CI。链接：zeroclaw-labs/zeroclaw PR #12490
- **PR #11869**（2026-10-19 创建，XL）：任务级 SSH 传输复用，标注 `needs-maintainer-review`，已超一个半月未合并。链接：zeroclaw-labs/zeroclaw PR #11869
- **PR #12408 / #12438 / #12418 / #12482 / #12481 / #12517 / #12596 / #12659**：均出自同一作者，构成凭证/SSH/浏览器安全的大批 XL 改动，多数带 `needs-author-action`，建议维护者批量评审以免形成合并瓶颈。链接：zeroclaw-labs/zeroclaw PR #12408
- **Issue #11711**（2026-10-13 创建，S2）：会话历史永久删除，开放近两个月仍未修复，属最高优先级积压项。链接：zeroclaw-labs/zeroclaw Issue #11711
- **Issue #7342**（2026-06-07 创建）：Azure OpenAI 身份认证，已 `status:accepted` 但长期无实现 PR。链接：zeroclaw-labs/zeroclaw Issue #7342
- **Issue #10341**（2026-08-25 创建）：Goal Mode 路线图 Tracker，需定期同步进度以避免失去可见性。链接：zeroclaw-labs/zeroclaw Issue #10341

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*