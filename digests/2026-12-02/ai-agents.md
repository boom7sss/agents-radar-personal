# OpenClaw 生态日报 2026-12-02

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-02 09:19 UTC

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

# OpenClaw 项目日报 — 2026-12-02

## 1. 今日速览

OpenClaw 今日处于高强度维护状态：24 小时内 Issues 更新 500 条（新开/活跃 417、关闭 83），PR 更新 500 条（待合并 310、合并/关闭 190），并发布 v2026.12.1。活跃度评估为**高**，但待合并 PR 数是已合并/关闭数的约 1.6 倍，且大量高评论 Issue 带有 `stale` 与 `needs-maintainer-review` 标签，说明审查带宽是当前主要瓶颈。今日讨论集中于 macOS/Windows 网关运维故障、更新流程（update/doctor）中断，以及记忆与会话状态的持久化问题。

## 2. 版本发布

**v2026.12.1 — openclaw 2026.12.1**

- 发布说明与变更日志内容一致，以两种格式提供，链接指向 `docs.openclaw.ai/release`（原文截断）。
- 规模指标：3,466 commits · 3,184 pull requests · 180 contributors。
- **破坏性变更 / 迁移注意事项：** 提供的材料中**未包含** v2026.12.1 的具体变更条目、破坏性变更说明或迁移步骤，故无法在本报告中确认，需查阅完整 release notes。

> 注意：多个未关闭 Issue 反映**更新路径**存在阻塞（见第 5 节），在 v2026.12.1 上是否仍存在，当前数据未给出结论。

## 3. 项目进展

今日材料中明确标记为已合并/关闭、且有实质描述的 PR 仅 3 条，整体推进幅度有限：

- **PR #210551（CLOSED）** — iOS 侧边栏与 Sessions 页将子会话展示在父会话下，修复子会话孤立出现在 Recent/Working/Needs you 的问题。https://github.com/openclaw/openclaw/pull/210551
- **PR #210638（CLOSED）** — CI：补充 shell setup 与 worker 生命周期清单，便于排查子进程与 worker 内存问题。https://github.com/openclaw/openclaw/pull/210638
- **PR #204061（CLOSED）** — 文档修正：reminders 命令仅 iOS 可用，修正设备命令指南中关于 Android 的错误表述（Closes #198987）。https://github.com/openclaw/openclaw/pull/204061
- Issue 侧关闭了 **#153426（P0，diamond lobster）**、**#140455**、**#143973**、**#139215**，其中 #153426 涉及 `MEMORY.md`/`USER.md` 被 provenance ratchet 永久排除出 bootstrap 注入的严重记忆问题。

**评估：** 今日可见的合并产出以 UI、CI、文档类改动为主；核心稳定性与更新链路的修复仍停留在待合并或待决策阶段。

## 4. 社区热点

| 条目 | 状态 | 评论 | 链接 |
|---|---|---|---|
| #191944 macOS 上 gateway stop / stop --force 均失败 | OPEN, P2 | 40 | https://github.com/openclaw/openclaw/issues/191944 |
| #150635 短期记忆召回夜间驱逐已召回条目，dreaming deep 阶段永不提升 | OPEN, P2 | 32 | https://github.com/openclaw/openclaw/issues/150635 |
| #153426 策展记忆根被 provenance ratchet 静默永久排除 | CLOSED, P0 | 29 | https://github.com/openclaw/openclaw/issues/153426 |
| #126360 显式多智能体归属下 AgentSelectionRequiredError 刷屏 | OPEN, P2 | 23 | https://github.com/openclaw/openclaw/issues/126360 |
| #203442 更新激活时 Doctor 报“Plugin deepseek Doctor source must be prepared” | OPEN, P1 | 21 | https://github.com/openclaw/openclaw/issues/203442 |
| #143017 持久会话重写前缀的 5 种路径（实测 21.3M cache-write tokens） | OPEN, P2 | 21 | https://github.com/openclaw/openclaw/issues/143017 |

**诉求分析：**
1. **运维可观测性缺失** — #191944、#161158、#136271 等反复指向：失败信息笼统（“ancestry could not be fully inspected”）、退出码与真实结果不一致、缺少可配置超时，用户无法自行定位。
2. **记忆系统可信度** — #150635 与 #153426 共同指向记忆注入/提升管道的静默失败，用户特别强调“无诊断、无 CLI、无恢复路径”。
3. **成本与缓存** — #143017 用生产流量数据量化 prompt-cache 重写，属高价值、可复现的性能议题。

## 5. Bug 与稳定性

按严重程度排序（P0 最高）：

**P0**
- **#201472** — 无 `processNamespace` 的死 Gateway 锁阻塞维护，并导致 2026.11.5 更新回滚；标签含 `linked-pr-open`，**已有相关 PR**。https://github.com/openclaw/openclaw/issues/201472
- **#153426（已关闭）** — 策展记忆根被永久排除，无诊断/恢复。今日已关闭，修复细节材料未给出。https://github.com/openclaw/openclaw/issues/153426

**P1**
- **#203442** — 更新激活失败：Doctor 插件源未准备（2026.11.4 → 2026.11.10-beta.1），**无 fix PR**（`no-new-fix-pr`）。https://github.com/openclaw/openclaw/issues/203442
- **#200224** — 2026.11.5 beta 拒绝已退休的 `agents.defaults.heartbeat`，而稳定版删除该配置又会重新启用心跳，形成两难，`needs-live-repro`。https://github.com/openclaw/openclaw/issues/200224
- **#196820** — 回归：Control UI 在 `Element.getAnimations()` 循环中约 100% CPU 锁死（macOS WebContent 与 Edge），`impact:crash-loop`。https://github.com/openclaw/openclaw/issues/196820
- **#196512** — Matrix E2EE：账户启动期间 reload/stop 导致 crypto store 被拒（不安全终态），`impact:data-loss`、`impact:message-loss`。https://github.com/openclaw/openclaw/issues/196512

**P2（高影响子集）**
- **#205202** — 2026.11.9→2026.11.10 更新被 Doctor 旧版会话存储迁移阻塞；标签含 `clawsweeper:fix-shape-clear, queueable-fix`，**可排队修复**。https://github.com/openclaw/openclaw/issues/205202
- **#112638** — `session.maintenance` enforce 模式下 maxEntries/maxDiskBytes 被静默突破（thread/channel 条目豁免回收）。https://github.com/openclaw/openclaw/issues/112638
- **#160719** — `sessions.delete` 返回 `ok:true / deleted:false`，残留 session_windows 行无法回收。https://github.com/openclaw/openclaw/issues/160719
- **#143375** — pdf 工具在打开文档前即被视觉模型门控，无模型时扫描版 PDF 完全不可达。https://github.com/openclaw/openclaw/issues/143375
- **#194662** — 通知驱动唤醒会虚构发件人并维持虚构线程。https://github.com/openclaw/openclaw/issues/194662
- **#196505** — `memory index --force` 报“worker task capacity reached”，约 864 MiB 语料永不完成。https://github.com/openclaw/openclaw/issues/196505

**已关闭**：#140455（google-meet 语音崩溃）、#143973（view_image base64 占 451MB/564MB 存储）、#139215（cron 静默吞 tick）。

> 数据噪音提示：#205007 内容为与项目无关的个人账户异常描述及 Go 标准库粘贴文本，建议按无效报告处理。

## 6. 功能请求与路线图信号

结合已有 PR，判断如下：

| 需求 | Issue | 相关 PR | 纳入可能性 |
|---|---|---|---|
| msteams：按团队动态解析 SharePoint 站点以支持频道文件上传 | #136271 | 未见 | 中 — 标签为 `needs-product-decision` |
| voice-call：通话语言设置（当前固定 en-US 识别与 `<Say>`） | #164965 | 未见 | 中 — `fix-shape-clear` 但待产品决策 |
| `/model` 切换到已发现的 native model | #210530 | **#210583**（OPEN，platinum hermit，proof 充分） | **高** — 已有 PR |
| Codex 配额耗尽时说明是哪种配额及重置时间 | — | **#209876**（OPEN，XL，proof 充分） | 高 — 根因已定位到 `rate-limits.ts:138` 与 300 字符截断 |
| mcp：在一次回复中返回共享登录链接 | — | **#210653**（OPEN） | 中高 |
| 修改自动化间隔后在失败运行后仍保持准时 | #145722, #210020 | **#210614**（OPEN，proof 充分） | 高 |

## 7. 用户反馈摘要

**主要痛点：**
- **“静默失败”是最集中的抱怨**：记忆注入（#153426）、记忆索引（#196505）、cron tick（#139215）、session 删除（#160719）、配置保存（PR #210589）均表现为“无错误、无诊断、状态被悄悄改写”。
- **更新链路脆弱**：#203442、#205202、#201472、#200224 四条独立路径都在 update/doctor 阶段失败，用户对 beta 与 stable 之间的配置语义漂移（heartbeat 退休字段）尤其不满。
- **平台差异**：macOS 上 `gateway stop` 完全不可用（#191944，40 条评论、`not-repro-on-main`），跨平台一致性受质疑。
- **成本可归因性**：#130257 指出委托 ACP 子运行无 token/成本记录（父轮 $0.04 vs 子 $14.14），直接影响计费信任。

**使用场景：** 多智能体显式归属（6 agents，#126360）、launchd/Podman 单机自托管、Teams/Discord/Matrix 多渠道机器人、浏览器实时语音（xAI Talk，#203876）。

**满意度信号：** 正向外显很少——仅 #153426 获得 3 个 👍；其余高评论 Issue 均为 0 👍，说明讨论来自问题本身而非社区共鸣。

## 8. 待处理积压

长期未响应或陷入停滞、需维护者重点关注：

- **#112638**（2026-07-22 创建，15 评论）— 会话存储无界增长，`needs-product-decision` 已挂约 4.5 个月。https://github.com/openclaw/openclaw/issues/112638
- **#130257**（2026-08-26，`fix-shape-clear` 但无 PR）— ACP 子运行成本不可归因。https://github.com/openclaw/openclaw/issues/130257
- **#126360**（2026-08-19，23 评论）— 多智能体错误刷屏，无 fix PR。https://github.com/openclaw/openclaw/issues/126360
- **#143017**（2026-09-09，21 评论）— prompt-cache 重写，已有生产级实测数据但仍在 `stale`。https://github.com/openclaw/openclaw/issues/143017
- **#143375**（2026-09-09）— 扫描版 PDF 无法处理，`bulk-filed` 且无 fix PR。https://github.com/openclaw/openclaw/issues/143375
- **#191944**（2026-11-03，40 评论，今日最热）— macOS gateway stop 故障，`not-repro-on-main` + `needs-maintainer-review` 同时挂起，需尽快定性。https://github.com/openclaw/openclaw/issues/191944
- **PR #202277**（2026-11-20，`waiting on author`）— 共享 worker 在活跃租约释放前保持服务，`merge-risk: availability`。https://github.com/openclaw/openclaw/pull/202277

**维护者行动建议（基于标签推断）：** 优先消化 `clawsweeper:fix-shape-clear` 与 `queueable-fix` 队列（如 #205202、#130257、#164965），并对 40+ 评论的 #191944 给出复现结论或明确降级说明；同时注意 310 条待合并 PR 已显著高于今日合并吞吐。

---

## 横向生态对比

_今日横向对比暂时不可用；其余日报内容已正常生成。_

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-02

## 1. 今日速览

项目今日呈现**高强度维护节奏**：24 小时内 49 条 PR 更新、46 条合并/关闭，9 条 Issue 中 8 条关闭，仅 1 条仍开放。修复主线集中在三块——Bedrock/Claude 模型兼容与 prompt caching、WebUI 会话（分叉/归档/骨架屏/活动面板）体验、以及 Telegram 消息 ID 类型归一化。版本发布为 0，说明当日工作主要进入待发版队列。值得关注的是，由于多数合并 PR 均为当日创建当日关闭，Issue 到 PR 的闭环效率很高，但当日仍有 #6833（p1）功能请求未被完全满足，且全部 9 条 Issue 反馈数均为 0，社区讨论热度偏低，属于"维护者驱动型"而非"社区驱动型"的一天。

## 2. 版本发布

今日无新版本发布，本部分省略。

## 3. 项目进展

今日关闭的 PR 中，以下几项对项目能力有实质推进：

- **Bedrock 采样参数与推理设置修复** ([#6913](https://github.com/HKUDS/nanobot/pull/6913))：解决 Claude Opus 4.8 与 Claude 5 系列请求全部失败的问题，并修正 Opus 4.7 上的 `reasoningEffort` 失败。该 PR 明确标注为 @Haarris 的已验证补丁，保留原作者与提交。
- **Bedrock prompt caching** ([#6904](https://github.com/HKUDS/nanobot/pull/6904))：为受支持的 Bedrock Claude 模型补齐缓存断点，使工具循环中不变的 prompt 前缀不再重复按全价计费（修复 #6849）。
- **历史 cache marker 保留** ([#6884](https://github.com/HKUDS/nanobot/pull/6884))：修复 Claude 在无文本工具调用后丢失 history `cache_control` 断点的问题（修复 #6817）。
- **工具编辑接口收敛** ([#6915](https://github.com/HKUDS/nanobot/pull/6915)，p1 refactor)：在普通对话、subagent 与 Dream 中全面以 `apply_patch` 取代 `edit_file`，`replace` 要求精确匹配。这是本次唯一标记 p1 的 PR，属于**对既有工具调用的行为变更**，值得在发版说明中提示。
- **图片编码复用** ([#6898](https://github.com/HKUDS/nanobot/pull/6898))：跨工具轮次复用 inline 图片编码结果，缓解 #6833 中报告的重复编码开销。
- **WebUI 系列改进**：预加载聊天视图 ([#6869](https://github.com/HKUDS/nanobot/pull/6869))、骨架屏与当前工作区对齐 ([#6870](https://github.com/HKUDS/nanobot/pull/6870))、活动会话面板重设计 ([#6890](https://github.com/HKUDS/nanobot/pull/6890))、顶部栏支持取消归档 ([#6873](https://github.com/HKUDS/nanobot/pull/6873))、设置实时生效免重启网关 ([#6907](https://github.com/HKUDS/nanobot/pull/6907))。
- **安全文档补全** ([#6881](https://github.com/HKUDS/nanobot/pull/6881))：明确 shell 路径检查、插件沙箱边界与 SSRF 检查的实际覆盖范围（修复 #6830）。

整体看，项目在 provider 层稳定性与 WebUI 打磨两条线上均向前迈进了明确的一步，尤其是 Bedrock 通路从"请求失败"到"请求成功且带缓存"的完整修补。

## 4. 社区热点

今日所有 Issue 的 👍 均为 0、评论数最多为 3，PR 评论数未记录，**社区互动整体偏冷**，缺乏高热度讨论。相对最活跃的两条：

- [#6833 [OPEN] [enhancement, priority: p1] inline image 处理可配置化、格式选择与缓存](https://github.com/HKUDS/nanobot/issues/6833)（3 条评论）：唯一仍开放的 Issue，用户希望对多轮/agentic 会话中的 inline image 处理提供开关与配置。背后的诉求是**成本与可控性**——当前 `_inline_images` 与 `_prepare_copies` 逻辑缺乏用户可调项。相关 PR #6898 只部分回应了重复编码问题，开关与格式选择尚未落地。
- [#6849 [CLOSED] Bedrock 从未发送 cachePoint](https://github.com/HKUDS/nanobot/issues/6849)（3 条评论）：讨论延伸出了独立的模型兼容 Bug（#6912），并最终由 #6904 与 #6913 修复，是今日**从报障到闭环最完整的一条链路**。

## 5. Bug 与稳定性

按严重程度排序：

- **严重 — Bedrock 请求全失败** [#6912](https://github.com/HKUDS/nanobot/issues/6912)（已关闭）：`BedrockProvider._build_kwargs` 向 Claude Opus 4.8 与所有 Claude 5 模型发送 `temperature`，导致每个请求均被拒绝；Opus 4.7 上 `reasoningEffort` 亦失败。**已有 fix PR** [#6913](https://github.com/HKUDS/nanobot/pull/6913) 并已关闭合并。
- **中 — Gemini OpenAI 兼容路径工具调用失败** [#6825](https://github.com/HKUDS/nanobot/issues/6825)（已关闭）：流式并行 `tool_calls` 被合并进 slot 0，以及压缩后以 `tool_calls` 开头的请求返回 400。数据中未见对应 fix PR 链接。
- **中 — 历史缓存断点丢失** [#6817](https://github.com/HKUDS/nanobot/issues/6817)（已关闭）：Claude 无文本工具调用后 history `cache_control` 缺失，影响缓存命中与成本。**已有 fix PR** [#6884](https://github.com/HKUDS/nanobot/pull/6884)。
- **中 — Telegram 子任务重启后无法重载** [#6879](https://github.com/HKUDS/nanobot/issues/6879)（已关闭）：整数 `origin_message_id` 导致任务头不可读。**已有 fix PR** [#6882](https://github.com/HKUDS/nanobot/pull/6882)。
- **低 — `fork_session` 复制源话题的压缩路由** [#6866](https://github.com/HKUDS/nanobot/issues/6866)（已关闭）：空闲压缩通知被发往原话题。**已有 fix PR** [#6883](https://github.com/HKUDS/nanobot/pull/6883)。
- **低 — `channels status` Enabled 值错误** [#6886](https://github.com/HKUDS/nanobot/issues/6886)（已关闭）：Feishu 命名实例与默认启用的 WebSocket 状态显示不正确。
- **安全表述 — 文档与实现不符** [#6830](https://github.com/HKUDS/nanobot/issues/6830)（已关闭）：shell 路径检查、deny 模式、插件 MCP server 与 SSRF 拒绝的实际强度弱于文档暗示。**已有 fix PR**（文档侧）[#6881](https://github.com/HKUDS/nanobot/pull/6881)。

## 6. 功能请求与路线图信号

- **inline image 处理开关、格式选择与缓存** [#6833](https://github.com/HKUDS/nanobot/issues/6833)（p1，OPEN）：最可能进入下一版本。已有 PR [#6898](https://github.com/HKUDS/nanobot/pull/6898) 解决编码复用，但"用户可配置开关"与"格式选择"仍是缺口，建议优先补齐。
- **WebUI 活动会话面板的信息密度提升** [#6890](https://github.com/HKUDS/nanobot/pull/6890)：通过 `projectName` 传播让活跃会话显示工作区上下文，属体验增强，已关闭待发版。
- **设置免重启生效** [#6907](https://github.com/HKUDS/nanobot/pull/6907)：运行态配置实时应用的诉求已由 PR 响应，减少运维中断。

## 7. 用户反馈摘要

- **成本敏感度高**：多轮工具循环中重复编码图片（#6833）与 Bedrock 缺少 cachePoint（#6849）都被用户明确关联到"重复付费/重复计算"，说明用户在生产环境中对 token 与延迟成本高度在意。
- **新模型跟进压力真实存在**：Claude Opus 4.8 / Claude 5 上线后立即导致全量请求失败（#6912），反映用户会第一时间切换到最新模型，provider 兼容层需要更快的跟进节奏。
- **严格 OpenAI 兼容端点易碎**：#6825 显示 Gemini 等严格兼容端点上的流式并行工具调用与消息压缩边界容易出错，是 agentic 长会话的薄弱环节。
- **WebUI 细节被认真对待**：骨架屏错位（#6870）、归档入口缺失（#6873）、选择勾选图标错位（#6888）等小问题均被提出并修复，说明有真实的重度 WebUI 使用者在日常使用中反馈。
- **文档信任问题**：#6830 指出安全文档表述强于实现，用户对"拒绝是否等于沙箱"存在误解，文档措辞需要更保守。

## 8. 待处理积压

- [#6833](https://github.com/HKUDS/nanobot/issues/6833)（p1，OPEN，创建于 2026-11-29，已更新 3 次仍未关闭）：今日唯一开放的高优先级功能请求，且仅有部分 PR 覆盖，建议维护者明确剩余范围（开关/格式选择）的排期。
- **合并但未发版的大量修复**：今日 46 条关闭 PR 与 3 条待合并 PR 均未进入任何 release（新版本 0 个）。Bedrock 请求失败这类严重修复长期停留在主干而未发版，会让用户继续受影响，建议尽快切版本。
- **待合并 PR 3 条**：数据未给出具体编号，提醒维护者复核合并队列，避免横跨多日的搁置。
- 数据中未见长期无响应的 Issue（今日 9 条均在 1–4 天内更新），积压风险当前较低。

---

**健康度小结**：闭环效率与修复覆盖面表现良好，主要短板在**发版节奏滞后**、**p1 功能请求未完成**以及**社区互动偏低**（全平台 👍 为 0）。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-02

> 数据来源：Hermes Agent (github.com/nousresearch/hermes-agent) 过去 24 小时 GitHub 活动。以下内容均基于所提供材料，未作外部推断。

## 1. 今日速览

- 项目维持高活跃度：24 小时内 Issues 更新 50 条（新开/活跃 39、关闭 11）、PR 更新 50 条（待合并 28、合并/关闭 22），并发布 1 个补丁版本。
- v0.23.6 作为稳定补丁发布，汇总了自 v0.23.5 以来约 **586 个已合并 PR**，覆盖 CLI/安装器、Microsoft Store 应用、Docker 与 Hermes Cloud。
- 今日关闭的 Issue 集中在**性能回归**（Dashboard 内存、多 profile 网关 CPU 占用、空闲网关资源消耗）与**更新/安装流程**，说明稳定性治理正在收口。
- 待合并 PR 数量（28）高于已合并数（22），其中包含多条 CI 与 Windows 更新可靠性相关修复，处于评审阶段。
- 风险面仍集中在 **Windows 更新半失败状态**、**网关事件循环阻塞**、**多平台适配器（Telegram/WhatsApp/Slack/Matrix）消息投递**三类问题。

## 2. 版本发布

### v0.23.6（2026-12-01 发布）

- **性质**：补丁版本（Patch release）。
- **内容**：将该窗口内约 586 个已合并 PR 汇总为该 tag 的稳定版本，面向 GitHub Release（CLI 与安装器）、Microsoft Store 应用、Docker 和 Hermes Cloud。
- **破坏性变更**：材料未提及，暂无可确认的破坏性变更。
- **迁移注意事项**：材料未提供具体迁移步骤。发布说明明确指出：**该窗口的完整精选变更说明将随 v0.24.0 一并提供**，如需了解逐条细节，应关注 v0.24.0 发布。

## 3. 项目进展

今日关闭的 Issue 体现了以下方向的推进（关闭即视为已解决或已收敛）：

| 方向 | Issue | 状态 |
|---|---|---|
| 更新流程重建 venv 丢失插件依赖 | [#134469](https://github.com/NousResearch/hermes-agent/issues/134469)（P1） | 已关闭 |
| Dashboard 内存回归（v0.17.0 起约 +300–400MB） | [#58694](https://github.com/NousResearch/hermes-agent/issues/58694) | 已关闭 |
| `/api/profiles` 重复解析导致 >1 核 CPU 占用 | [#151485](https://github.com/NousResearch/hermes-agent/issues/151485) | 已关闭 |
| 空闲网关占用 ~50–70% 单核、~110 MB/s 读取 | [#160281](https://github.com/NousResearch/hermes-agent/issues/160281)（P1） | 已关闭 |
| 插件同名重复源破坏 `uv lock` | [#142712](https://github.com/NousResearch/hermes-agent/issues/142712)（P1） | 已关闭 |
| Windows 提权安装导致后续更新 WinError 5 | [#126860](https://github.com/NousResearch/hermes-agent/issues/126860)（P1） | 已关闭（标记 duplicate） |
| 上下文压缩摘要忽略会话语言（中文会话漂移为英文） | [#135470](https://github.com/NousResearch/hermes-agent/issues/135470)（P1） | 已关闭 |
| Windows 网关事件循环被同步 I/O 阻塞 | [#153063](https://github.com/NousResearch/hermes-agent/issues/153063)（P1） | 已关闭 |
| `hermes update` 后 `web/node_modules` 半损坏 | [#34335](https://github.com/NousResearch/hermes-agent/issues/34335) | 已关闭 |

**整体判断**：本轮关闭以 P1 级性能与安装/更新类问题为主，项目在“多 profile 大实例下的资源占用”和“更新流程鲁棒性”两条主线上有实质推进。PR 侧，#162768 提出“安装/更新 E2E 失败任务内重试一次，并允许 release.py 在记录为 flaky 的测试上豁免发布”，直接服务稳定发布流程。

## 4. 社区热点

**讨论最活跃的 Issue**

1. **[#143379](https://github.com/NousResearch/hermes-agent/issues/143379)（OPEN，106 条评论）** — RFC：DOC-CHAIN SUBSTRATE 的“网络”——读取、治理与压缩。主张持久记录在会话压缩后仍保留来源信息，Agent 应重读该记录而非让用户重复提供。标签涉及 security/compression。**诉求**：上下文压缩下的长期记忆与溯源机制标准化，是当前社区最集中的架构性讨论。
2. **[#125437](https://github.com/NousResearch/hermes-agent/issues/125437)（OPEN，23 条评论，P1）** — “更新失败导致半应用安装”：5 种机制、本周 15 个 Discord 线程，修复方案目前全靠手打配方。**诉求**：产品内建恢复能力，而非依赖用户手工修复。
3. **[#73700](https://github.com/NousResearch/hermes-agent/issues/73700)（OPEN，12 条评论，P2）** — WhatsApp Baileys 桥接因 `fetchLatestBaileysVersion()` 取得过期 WA Web 版本，握手返回 HTTP 405，无法配对。标签含 `cause/upstream`。
4. **[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)（OPEN，11 条评论，P2）** — Windows 11 网关（v0.23.1）Telegram `getFile`/`send_voice` 因陈旧连接池全部超时，而独立客户端 50ms 可达 Bot API。**诉求**：连接池健康检查与失效淘汰。

**PR 侧**：所提供 PR 评论数均为空/未定义，暂无高互动 PR。

## 5. Bug 与稳定性

按严重程度排列（P1 → P2）：

**P1 / 高影响**

- **[#125437](https://github.com/NousResearch/hermes-agent/issues/125437)**（OPEN）更新失败留下半应用安装，输出原始错误、无产品内恢复路径。Windows 桌面端启动即关闭、gateway venv 缺 `pydantic_core`、git checkout 残留 partial-clone 配置。**暂无对应 fix PR 在今日列表中**；相关 PR [#162813](https://github.com/NousResearch/hermes-agent/pull/162813)（Windows custodian 按 pid 查找更新进程，pid 复用可能误判）属同一 Windows 更新链路。
- **[#135518](https://github.com/NousResearch/hermes-agent/issues/135518)**（OPEN）Nous Portal 上的无头网关**每 30 天无预警、无无头恢复方式地宕机**；已追踪 9 次故障 / 6 个实例。标签 `needs-decision`、`sweeper:risk-security-boundary`。**暂无 fix PR**。
- **[#160281](https://github.com/NousResearch/hermes-agent/issues/160281)**（CLOSED）空闲网关占用 ~50–70% 单核、~110 MB/s 读取，根因为 change-watcher、`/board` 诊断与 `/api/status` 血缘重建。已关闭。

**P2 / 中影响**

- **[#73700](https://github.com/NousResearch/hermes-agent/issues/73700)** WhatsApp 配对 HTTP 405，上游原因（Baileys 版本获取）。**暂无 fix PR**。
- **[#156504](https://github.com/NousResearch/hermes-agent/issues/156504)** Telegram 媒体收发因陈旧连接池超时（v0.23.1）。**暂无 fix PR**。
- **[#142889](https://github.com/NousResearch/hermes-agent/issues/142889)** 共享 webhook 适配器在持久化准入阶段丢弃 `--route-profile` 绑定投递（`route_digest not_found`）。
- **[#148413](https://github.com/NousResearch/hermes-agent/issues/148413)** 网关 `session.list` 丢失 `preview` 与 `show_subagents`，历史硬截断 200 条且无分页。
- **[#84967](https://github.com/NousResearch/hermes-agent/issues/84967)** Docker 终端超时仅杀本地 `docker exec` CLI，容器内进程树残留。
- **[#149150](https://github.com/NousResearch/hermes-agent/issues/149150)** 网关重启后，Slack 用户对已回答消息收到 `admission_conflict` 错误回复。

**已有 fix PR 的关联项**

- **[#160643](https://github.com/NousResearch/hermes-agent/pull/160643)**（OPEN）修复 provider id 摘要归一化后 tool-call id 冲突，导致 `session_persistence_failed`（UNIQUE 约束错误）。对应材料中出现的 session 持久化 P1 类问题。
- **[#162813](https://github.com/NousResearch/hermes-agent/pull/162813)**（OPEN）Windows 更新 custodian pid 复用问题。
- **[#160661](https://github.com/NousResearch/hermes-agent/pull/160661)**（OPEN）`hermes sessions export <id>` 误导出全部会话。
- **[#160694](https://github.com/NousResearch/hermes-agent/pull/160694)**（OPEN）cron 引用脚本读取放入子进程隔离，避免占用网关 SQLite 锁。
- **[#152390](https://github.com/NousResearch/hermes-agent/pull/152390)**（OPEN）native-vision 图像跨轮次持久化丢失，历史回放变成 `[screenshot]` 文本。

## 6. 功能请求与路线图信号

- **[#33638](https://github.com/NousResearch/hermes-agent/issues/33638)（OPEN，8 评论，P3）** 项目级记忆：按 cwd/项目上下文过滤内置 `MEMORY.md`。目前所有条目都被注入系统提示。与 #143379 的文档链/记忆治理讨论同向，**有较高概率进入路线图讨论**。
- **[#66804](https://github.com/NousResearch/hermes-agent/issues/66804)（OPEN，P3，needs-decision）** 原生动态工作流运行时：可检查的编排 + 持久化运行记录 + 可复用命令，对标 Claude Code 动态工作流。现有 delegate、Kanban、skills 均不覆盖。
- **[#18188](https://github.com/NousResearch/hermes-agent/pull/18188)（OPEN，自 2026-05 长期在挂）** 网关可选运行时 footer 元数据扩展（provider、账户、上下文、配额、reasoning-effort），默认关闭。涉及 anthropic provider、计费与 profile，标签 `needs-decision`。
- **[#160756](https://github.com/NousResearch/hermes-agent/pull/160756)** 将 Keenable 抓取改为 `POST /v1/fetch`，因 `GET` 将于 2027-03-01 下线——属**上游弃用驱动的适配需求**。
- **[#162809](https://github.com/NousResearch/hermes-agent/pull/162809)、[#154058](https://github.com/NousResearch/hermes-agent/pull/154058)** 社区插件目录新增条目（FarmDash DeFi 研究插件 v0.1.0 等），反映插件生态仍在扩张。

**判断**：记忆作用域（#33638）与动态工作流（#66804）是与当前架构讨论最契合的两个功能候选；但两者均在材料中标注 `needs-decision` 或无里程碑信息，暂无已合并 PR 表明已纳入 v0.24.0。

## 7. 用户反馈摘要

- **更新/安装是最大痛点**：#125437 汇总“本周 15 个 Discord 线程”，且“每个修复都是手打配方”——用户明确希望产品内建恢复而非文档配方。#34335、#126860、#134469 均指向同一类更新流程缺陷（node_modules 半损坏、提权导致权限归属错误、venv 重建丢插件依赖）。
- **大实例/多 profile 场景资源开销显著**：11 个 profile 时 Dashboard 占 85–157% CPU（#151485）；10 个 profile + 2.36GB `state.db` / 9.6k 会话时，空闲网关占用 50–70% 单核（#160281）。用户被迫使用资源受限环境（与 SenseVoiceSmall ASR 共用 RAM，#58694）。
- **非英语用户体验**：#135470 指出中文会话经压缩后 reasoning 漂移为英文，即便 `SOUL.md` 明确要求中文——上下文压缩未遵守语言约束。
- **长期运行可靠性**：#135518 中用户自建多容器舰队，每实例每 30 天无预警宕机且无无头恢复路径——企业自托管场景的显著不满。
- **平台集成稳定性**：Telegram 媒体丢失、WhatsApp 无法配对、Slack 重启后误报冲突，均为跨平台消息投递类不满。

## 8. 待处理积压

以下为**长期未关闭且今日仍有更新**的重要条目，建议维护者优先关注：

| 条目 | 类型 | 创建日期 | 距今 | 状态/标签 |
|---|---|---|---|---|
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) | RFC（security/compression） | 2026-10-23 | ~40 天 | OPEN，106 评论，P4 |
| [#125437](https://github.com/NousResearch/hermes-agent/issues/125437) | Bug 簇（更新失败） | 2026-09-27 | ~66 天 | OPEN，P1 |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) | Bug（WhatsApp） | 2026-07-29 | ~126 天 | OPEN，P2，`cause/upstream` |
| [#84967](https://github.com/NousResearch/hermes-agent/issues/84967) | Bug（Docker 进程残留） | 2026-08-13 | ~111 天 | OPEN，P2 |
| [#142889](https://github.com/NousResearch/hermes-agent/issues/142889) | Bug（webhook 路由） | 2026-10-22 | ~41 天 | OPEN，P2 |
| [#148413](https://github.com/NousResearch/hermes-agent/issues/148413) | Bug（session.list 能力缺失） | 2026-11-03 | ~29 天 | OPEN，P2 |
| [#135518](https://github.com/NousResearch/hermes-agent/issues/135518) | Bug（Portal 30 天宕机） | 2026-10-09 | ~54 天 | OPEN，P1，`needs-decision` |
| [#33638](https://github.com/NousResearch/hermes-agent/issues/33638) | Feature（项目级记忆） | 2026-05-28 | ~188 天 | OPEN，P3 |
| [#66804](https://github.com/NousResearch/hermes-agent/issues/66804) | Feature（动态工作流） | 2026-07-18 | ~137 天 | OPEN，`needs-decision` |
| [#18188](https://github.com/NousResearch/hermes-agent/pull/18188) | PR（runtime footer） | 2026-05-01 | ~215 天 | OPEN，`needs-decision` |
| [#70626](https://github.com/NousResearch/hermes-agent/pull/70626) | PR（clarify 回调传递） | 2026-07-24 | ~131 天 | OPEN，P3 |
| [#101220](https://github.com/NousResearch/hermes-agent/pull/101220) | PR（Matrix 加密状态） | 2026-09-02 | ~91 天 | OPEN，security 相关 |
| [#99797](https://github.com/NousResearch/hermes-agent/pull/99797) | PR（桌面滚动跳动） | 2026-08-31 | ~93 天 | OPEN，P2 |

**提示**：`#135518`（P1，Nous Portal 无头网关周期性宕机）与 `#18188`（长期未合并的关键 PR）同时带有 `needs-decision` 标签，是最值得优先裁决的两项。

---

*说明：本日报中所有链接、编号、日期、评论数、标签与描述均来自所提供的 GitHub 数据；未提供的信息（如具体合并 PR 明细、v0.24.0 内容、fix PR 的合并状态）一律未作补充推断。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026-12-02）

## 1. 今日速览

- 项目今日无新版本发布，整体处于低频维护节奏。
- 过去 24 小时仅 1 条 Issue 有更新（新开/活跃 1，关闭 0），为 Issue #3472 的持续讨论。
- PR 侧有 2 条关闭（均标记为合并多个历史 PR 的汇总修复），无待合并 PR。
- 活跃度评估：**低**。当日无新功能落地信号，主要活动集中在历史 PR 收尾与一个渠道启动故障的排查。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭 2 条 PR，均为同一作者 xuwei-xy 提交的“批量合并”式修复，创建于 2026-03-14，关闭于 2026-12-01：

- [PR #1555](https://github.com/sipeed/picoclaw/pull/1555) `fix: merge PR #1390 #1389 #1383 #1381` — 汇总合并 #1390、#1389、#1383、#1381 的修复。
- [PR #1558](https://github.com/sipeed/picoclaw/pull/1558) `fix: merge PR #1344 #1342 #1341 #1331` — 汇总合并 #1344、#1342、#1341、#1331 的修复。

说明：两条 PR 摘要仅说明合并了哪些 PR，未提供具体修改内容，故不宜推断其实际修复范围或功能增量。两者原为关闭状态且创建时间距今较长，表明这是一批积压较久的修复最终被收口，但项目当日向前推进的实际收益无法从现有数据量化。

## 4. 社区热点

- [Issue #3472](https://github.com/sipeed/picoclaw/issues/3472)（OPEN，4 条评论，👍 0）：QQ 渠道启动失败，报错 `11241`（“Authorization header format error”）。作者 redbrotherchen 指出根因是依赖版本回归：botgo v0.2.1 期望 resty v2.6.0，而当前 resty 升至 v2.17.1，导致鉴权头格式被破坏。
  - 诉求分析：这是一个典型的依赖版本兼容性问题，影响 QQ 渠道可用性。4 条评论为当日唯一有讨论热度的条目，反映用户对渠道集成稳定性的关注；该 Issue 已被标记 `stale`，存在被自动关闭的风险。

## 5. Bug 与稳定性

| 严重程度 | 问题 | 状态 | Fix PR |
|---|---|---|---|
| 高 | [Issue #3472](https://github.com/sipeed/picoclaw/issues/3472)：QQ 渠道无法启动，error 11241，resty v2.17.1 与 botgo v0.2.1 依赖回归 | OPEN（stale） | 无 |

- 该问题为渠道级阻塞故障：QQ 渠道直接起不来，属于回归性质（依赖升级打破既有可用性）。
- 缓解方向（基于报告内容）：将 resty 固定/回退至 botgo v0.2.1 期望的 v2.6.0，或等待 botgo 适配新版 resty。目前无对应 fix PR。

## 6. 功能请求与路线图信号

- 今日数据中未出现明确的新功能请求。
- 唯一相关信号来自 Issue #3472 所隐含的需求：依赖版本约束需与下游渠道 SDK（botgo）保持兼容。若维护者接受，可能以依赖锁定或兼容层形式进入后续修复，但目前无 PR 佐证，尚不能判断是否纳入下一版本。

## 7. 用户反馈摘要

- 痛点：QQ 渠道因依赖版本不匹配而启动失败，用户需自行排查 resty/botgo 版本关系，排障成本较高。
- 使用场景：通过 QQ 渠道接入机器人，依赖 botgo 完成鉴权。
- 不满意点：问题在 Issue 中已有明确根因定位，但至今无修复 PR；Issue 被标为 `stale`，用户可能担心讨论被搁置。
- 满意点：现有数据未提供正面反馈信息，不做推断。

## 8. 待处理积压

- [Issue #3472](https://github.com/sipeed/picoclaw/issues/3472)：高严重度渠道故障，已标 `stale` 且无 fix PR，建议维护者优先确认依赖兼容方案，避免被自动关闭而丢失上下文。
- [PR #1555](https://github.com/sipeed/picoclaw/pull/1555) 与 [PR #1558](https://github.com/sipeed/picoclaw/pull/1558)：虽已关闭，但创建于 2026-03-14、历经约 8 个月才收口，反映历史 PR 处理周期偏长；建议维护者复盘其合并方式与所引用 PR（#1390/#1389/#1383/#1381、#1344/#1342/#1341/#1331）的最终处置状态，确认无遗漏修复。

---

**健康度小结**：当日无发布、无新功能推进，活跃度低；唯一的阻塞性问题是 QQ 渠道依赖回归且缺乏修复 PR，叠加 `stale` 标记，是当前最值得维护者介入的点。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-02）

## 1. 今日速览

项目今日无新版本发布，活跃度集中在修复与维护层面。过去 24 小时 3 条 Issue 全部为新增或持续活跃状态、0 条关闭；8 条 PR 中仅 1 条关闭，7 条仍待合并。核心动态是围绕会话容器状态残留（Issue #4612 与其对应修复 PR #4613）、渠道重连（PR #4055）和更新回滚（PR #4614）的稳定性修补，另有两条由机器人提交的镜像刷新 PR。整体看，社区输入持续但合并节奏偏慢，积压中有跨月未合并的修复，健康度需关注 PR 审阅吞吐。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **PR #4078 [CLOSED]**（area/channels, area/core）：在入站消息中携带发送者与机器人所在 workspace 信息，为类似 #4071 的 Slack DM 指针功能提供区分同事与外部人员的必要数据。该 PR 今日关闭，但数据中未说明是合并还是丢弃。链接：nanocoai/nanoclaw PR #4078
- **PR #4615 / #4611**（机器人提交）：分别将 `v2026.11.0` 的加固镜像刷新为 `v2026.11.0-20261202T0125` 与 `v2026.11.0-20261201T0128`，属常规镜像更新，非功能性推进。链接：nanocoai/nanoclaw PR #4615、nanocoai/nanoclaw PR #4611

今日无明确确认合并的功能性 PR，项目功能层面向前推进有限。

## 4. 社区热点

- **Issue #1669**（评论 2，今日更新）：讨论 Credential Proxy 的 OAuth 反向代理实现是否可能触发 Anthropic 的反欺诈检查、导致账号封禁。这是唯一有多条评论的 Issue，反映社区对合规与账号安全风险的高度关注。链接：nanocoai/nanoclaw Issue #1669
- **Issue #4074**（👍 1，评论 1）：测试硬编码文件权限 644 在 `umask 002` 下失败，阻塞 `/update-nanoclaw validate`。有正向反应，说明影响面较实际。链接：nanocoai/nanoclaw Issue #4074

整体互动量偏低，热点集中于安全合规与测试可靠性两类诉求。

## 5. Bug 与稳定性

1. **Issue #4612（较严重，已有 fix PR）**：启动采纳逻辑在容器已消失时仍残留 `container_status='running'`，导致死会话被计为运行中；影响 `v2026.11.0`（2867883a），Linux/arm64/Docker 环境。对应修复 PR #4613 今日已提交（清除残留状态）。链接：nanocoai/nanoclaw Issue #4612 、nanocoai/nanoclaw PR #4613
2. **Issue #4074（中，暂无 fix PR）**：`src/group-skills.test.ts` 硬编码 644 权限，在 `umask 002` 下测试失败并阻塞更新校验流程；引入自 `ec895214`（#4063）。链接：nanocoai/nanoclaw Issue #4074
3. **PR #4055（中，修复待合并）**：`initChannelAdapters` 仅在约 17 秒内重试 `adapter.setup()`，网络抖动超时后渠道被整体放弃，需改为重新武装。链接：nanocoai/nanoclaw PR #4055
4. **PR #4614（中，修复待合并）**：更新切换重试时可能恢复到更早一次尝试的快照，改为仅回滚当前切换的快照。链接：nanocoai/nanoclaw PR #4614
5. **PR #3113（中，修复待合并）**：WhatsApp 入站媒体被写到容器不可读的 `DATA_DIR/att...` 路径，导致媒体无法到达 agent。链接：nanocoai/nanoclaw PR #3113

## 6. 功能请求与路线图信号

- **PR #4468 feat(skills): add add-imessage-summaries**：允许 agent group 以摘要形式跟踪指定 iMessage 会话，消息不进入容器、不离开 Mac。属技能体系扩展，若评审通过可能进入后续版本。链接：nanocoai/nanoclaw PR #4468
- **PR #4078**（已关闭）：workspace 上下文透传，是 Slack 渠道精细化权限判断的前置能力，后续相关功能可能依赖此改动。

## 7. 用户反馈摘要

- **合规顾虑**：#1669 用户关心 Credential Proxy 的实现方式是否会被 Anthropic 判定为违规反向代理，属真实使用风险焦虑，值得官方给出明确说明。
- **开发流程阻塞**：#4074 反映测试对环境（umask）敏感，影响用户执行 `/update-nanoclaw validate` 的更新流程。
- **运维可靠性**：#4612 报告来自 Raspberry Pi OS / arm64 / Docker / systemd 环境，说明边缘设备部署场景下会话状态一致性存在痛点。
- **多平台接入需求**：WhatsApp 媒体读取（#3113）与 iMessage 摘要（#4468）显示用户希望更多消息渠道稳定可用。

## 8. 待处理积压

- **PR #3113**：2026-07-21 创建，至今待合并的 WhatsApp 媒体修复，积压超过四个月，影响实际可用性。链接：nanocoai/nanoclaw PR #3113
- **PR #4055**：2026-10-07 创建，渠道重连修复长期未合并。链接：nanocoai/nanoclaw PR #4055
- **PR #4078**：2026-10-11 创建，今日关闭，建议维护者确认关闭原因与后续替代方案。链接：nanocoai/nanoclaw PR #4078
- **Issue #1669**：自 2026-04-06 创建、今日仍活跃，涉及账号安全，建议官方给出正式结论或文档说明。链接：nanocoai/nanoclaw Issue #1669

建议维护者优先审查 #4613（对应新 Issue #4612）、#3113 与 #4055，以改善合并吞吐与部署稳定性。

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

# LobsterAI 项目日报（2026-12-02）

## 1. 今日速览

今日项目无新版本发布，也**没有任何 Issue 更新**（新开、活跃、关闭均为 0），社区讨论侧完全静默。PR 侧则出现集中收口：8 条 PR 全部处于 CLOSED 状态，其中 7 条在 12-01 创建、1 条在 12-02 创建，今日完成关闭/合并。推进主线集中在三处：移动端远程控制（付费媒体确认与云同步解耦）、DSH 长会话上下文压缩的恢复链路、以及一次发布分支合并（`Release/2026.12.2`）。整体看，**代码交付活跃度中高、社区互动活跃度极低**，属于典型的"内部冲刺收尾"状态；Issue 通道 0 更新需关注是否存在反馈入口不畅或用户沉默的问题。

## 2. 版本发布

今日无新 Releases。值得注意的是 PR #3267 为 `Release/2026.12.2` 发布分支合并（涉及 renderer、build、docs、main、cowork、im 多模块），该 PR 已 CLOSED，但 Releases 列表为空，**版本产物是否已实际对外发布需维护者确认**。该 PR 正文中 Summary/Changes Made 等模板段落为空，建议补充变更说明与潜在破坏性变更、迁移注意事项。

- 链接: netease-youdao/LobsterAI PR #3267

## 3. 项目进展

今日关闭的 PR 推进了以下方向：

**移动端远程控制（Remote Control）**
- #3268 `feat(remote): support paid media confirmations over mobile remote control`：将可恢复的付费图片/视频生成确认发布到移动端远程控制，使用 revision 作用域的问题 ID（`${requestId}:rev:${revision}`），并支持移动端单次批准与按轮批量批准。这是把"付费/高风险操作"纳入移动审批链路的关键一步。
- #3266 `feat(sync): decouple account cloud sync and add legacy batch sync`：将 L1 账号云同步与 L2 移动远程访问解耦（`remoteControlEnabled => cloudSyncEnabled`），对新老用户设定差异化默认值，并为历史任务补充批量归属关联。属于架构层面解耦，影响面较大。
- #3265、#3262 `Feat/liuzhq remote app`：远程 App 相关改动，两条均无摘要，内容不可评估。

**DSH 会话与上下文压缩稳定性**
- #3264 `fix(dsh): recover compaction and resume the original session`：处理长会话压缩的两类摘要失败（网关拒绝关闭思考、摘要触发输出上限），采用降档重试与更短摘要指令重试，并在上下文溢出回滚时记录原始失败请求与后继历史的关联。
- #3263 `fix(dsh): resume old sessions after context compaction`：修复压缩摘要被误识别为另一条输入、导致桌面端卡在"待确认"、后续发送与切模受阻的问题。
- #3261 `fix(dsh): 修复视图会话回流与插件技能搜索空态`：修正 `session/list` 具名参数以补回外部 DSH 历史、按轮次结束事件同步桌面运行状态、技能搜索同时统计常规与插件技能命中并处理空态。

**评估**：今日进展实质性强，尤其 #3268 与 #3266 触及付费审批与同步架构两条主链路，DSH 三连修复则明显针对长会话这一高频痛点。但 #3265、#3262、#3267 三条 PR 缺少有效描述，降低了变更可审计性。

## 4. 社区热点

今日 **无 Issue 讨论**，所有 PR 的评论数为 `undefined`、点赞数为 0，**不存在可识别的社区热点**。从内容重要性看，最值得关注的是：

- #3268（付费媒体确认上移动端）：涉及付费行为的审批安全边界。
- #3266（云同步与远程访问解耦）：涉及默认行为变更与老用户迁移。
- #3263/#3264（长会话压缩恢复）：直接对应会话卡死类体验问题。

链接：netease-youdao/LobsterAI PR #3268 / #3266 / #3263 / #3264

**背后诉求解读**：三条主线共同指向"移动端可用性"与"长会话可靠性"——用户希望在不打开桌面的情况下完成审批与操作，同时会话不能因上下文压缩而中断。这是个人 AI 助手从单机工具走向持续在线助手的典型需求信号。

## 5. Bug 与稳定性

今日无新增 Issue 报告的 Bug。已有关闭的修复 PR 按影响程度排列：

| 严重度 | 问题 | 状态 | 链接 |
|---|---|---|---|
| 高 | 长会话切到较小上下文模型后，压缩摘要被误判为另一条输入，桌面端卡在"待确认"，发送与切模持续受阻 | 已修复并关闭（#3263） | PR #3263 |
| 高 | 压缩摘要失败导致任务停在"上下文压缩未完成"；上下文溢出回滚历史可能被误导入 | 已修复并关闭（#3264） | PR #3264 |
| 中 | 视图会话回流异常、外部 DSH 历史在启动/重连时无法补回 | 已修复并关闭（#3261） | PR #3261 |
| 低 | 插件技能搜索空态展示不正确 | 已修复并关闭（#3261） | PR #3261 |

上述修复均未附 Issue 编号，回归验证信息仅见于 #3263 摘要中的环境描述（Windows Electron 43.5.0 + Pl…，原文截断），建议后续补充复现步骤与验证范围。

## 6. 功能请求与路线图信号

今日无用户提出的新功能请求（0 条 Issue）。从已合入 PR 可推断下一版本方向：

- **移动端审批能力扩展**：付费媒体确认已支持移动端单次批准与按轮批量批准（#3268），后续可能扩展至更多需确认的操作类型。
- **同步与远程访问解耦后的默认策略**：新老用户差异化默认值（#3266）说明团队在为"仅云同步、不开远程控制"的用户保留路径，下一版本可能围绕该分层继续细化权限与迁移逻辑。
- **技能体系扩展**：技能搜索已纳入插件技能（#3261），预示插件生态将作为技能发现的一等公民。

以上均为从 PR 内容推断，非正式路线图声明。

## 7. 用户反馈摘要

今日**无 Issue 评论可供提炼**，因此不存在可直接引用的用户痛点、使用场景或满意度表达。间接可读的信号来自修复类 PR 的问题描述：

- **不满意点**：长会话在切换模型后卡死、无法继续发送（#3263），以及压缩流程失败后无明确恢复路径（#3264），属于会直接中断工作流的体验问题。
- **使用场景**：移动端远程操控桌面端 Agent，并在移动端完成付费生成的审批（#3268）；多账号与历史任务的归属迁移（#3266）。

由于缺少一手用户声音，本日无法对满意度做可靠判断。

## 8. 待处理积压

今日**无待合并 PR、无未关闭 Issue**，从数据表面看积压为零。但以下几点需维护者留意（均为数据层面的提示，非确认的积压项）：

- **PR #3265 与 #3262**（`Feat/liuzhq remote app`）无任何描述与关联 Issue，已关闭但变更内容不可追溯，建议补充说明或关联记录。
- **PR #3267**（`Release/2026.12.2`）正文模板未填写，且对应 Releases 为空，发布链路是否完整需核对。
- **Issue 通道连续 0 更新**：若该状态持续，建议确认用户反馈入口（应用内反馈、模板引导）是否正常工作，避免真实问题沉淀在 Issue 之外。

链接：netease-youdao/LobsterAI PR #3265 / #3262 / #3267

---

**项目健康度小结**：交付侧健康（8 条 PR 全部收口，主线清晰、修复针对性强），治理侧偏弱（PR 描述缺失率高、Issue 与评论数据全空、版本产物与发布 PR 不匹配）。建议优先补齐变更说明与发布确认，并观察后续几日 Issue 活跃度是否恢复，以判断今日静默是冲刺所致还是反馈通道问题。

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

# CoPaw 项目日报 · 2026-12-02

> 数据来源：本期用户提供的 CoPaw (github.com/agentscope-ai/CoPaw) GitHub 数据。注：数据中多数 Issue/PR 链接标注为 `agentscope-ai/QwenPaw`，下文均按原始链接引用。

---

## 1. 今日速览

过去 24 小时项目维持中高活跃度：12 条 Issue 更新（新开/活跃 9、关闭 3）、35 条 PR 更新（待合并 28、合并/关闭 7），但无新版本发布。社区讨论集中在决策模型（decision model）配置不一致、子智能体上下文泄漏、插件热重载失效等运行期问题。PR 侧呈现明显的"积压型"特征——绝大多数仍处于待合并状态，且由单一贡献者集中提交了一批小型修复，合并吞吐偏低值得关注。整体看，缺陷密度与修复产出同时上升，项目处于"问题暴露快于收敛"的阶段。

## 2. 版本发布

无新版本发布（过去 24 小时 0 个 release，最新 Releases 为空）。

## 3. 项目进展

今日合并/关闭合计 7 条 PR，其中可见 1 条已关闭：

- **#9020 [CLOSED] ci(nightly): 每晚验证桌面版发布构建** — 作者 yutai78786。动机是桌面打包与编译破损目前只会在发版时才被发现，因为三平台桌面构建仅运行在 `release.yml` 的 prepare 阶段。该 PR 将构建验证前移至夜间 CI，属于项目工程健康度的实质性改善。
  链接：agentscope-ai/QwenPaw PR #9020

其余 28 条 PR 仍待合并，项目功能面的推进今日主要体现在"修复候选待入库"而非"已落地"。总体前进步幅偏保守，瓶颈在合并环节而非提交环节。

## 4. 社区热点

- **#338 [OPEN][enhancement, good first issue] 建议添加 webhook 功能** — 评论 10、👍 1，为今日讨论最活跃 Issue。用户希望从自有软件发消息给 CoPaw，CoPaw 回答后回调其接口，或返回一个 key 供其轮询查询。诉求本质是**把 CoPaw 从对话工具变成可被外部系统编排的服务组件**，属于集成能力缺口。该 Issue 创建于 2026-03-02、至今仍开放且带 `good first issue` 标签，长期悬挂值得关注。
  链接：agentscope-ai/QwenPaw Issue #338
- **#8954 [OPEN][Bug] 子智能体上下文泄漏** — 评论 8，今日评论次高。在 Code Mode 会话中通过 `agent_tools_spawn` 派生子智能体时，子会话继承了父会话的 `_execution_toolkit` ContextVar，导致 `run_code` 报 `ToolNotFoundError`。
  链接：agentscope-ai/QwenPaw Issue #8954
- **#8959 [OPEN][question] 企业版 Platform-Worker 实现及上游整合建议** — 评论 4、👍 1，作者 wenjunlong。其团队基于 CoPaw 构建的企业版已在生产项目部署，希望维护方评审哪些改动可贡献上游、哪些应保持独立扩展、CoPaw 是否需补充通用扩展接口、后续 PR 如何拆分。这是**生态层面的高价值对话**，涉及上游治理与扩展点设计。
  链接：agentscope-ai/QwenPaw Issue #8959

## 5. Bug 与稳定性

按严重程度排列：

1. **#8954 子智能体会话继承父级 `_execution_toolkit`（高）** — Code Mode 下派生子智能体后所有 `run_code` 失败，属核心执行链路缺陷，影响子智能体编排这一关键场景。**暂无对应 fix PR。**
   链接：agentscope-ai/QwenPaw Issue #8954
2. **#9002 决策模型允许列表不一致，JEV 静默降级（高）** — UI 可保存任意 provider 作为 decision model，但 `resolve_decision_model()` 硬编码白名单仅 `{typesafe, qwenpaw-local}`，导致审批静默退化为 fail-closed。**已有 fix PR #9021**（新增 Aliyun Token Plan provider 支持并做 provider 校验）。值得注意的是：Issue 中对 Token Plan provider 的描述与 PR 标题中的 Aliyun Token Plan 是否为同一对象，材料未明确，建议维护者确认白名单语义后再合并。
   链接：agentscope-ai/QwenPaw Issue #9002 / PR #9021
3. **#9005 插件热重载后工具在当轮次内不可用（中高）** — force-install 或 unload→install 后，该插件提供的所有工具调用在本轮剩余时间内失败并报 `Plugin 'qwenpaw-a2a-inbox' generation 29 is no longer active`。影响插件生态的开发体验。**暂无 fix PR。**
   链接：agentscope-ai/QwenPaw Issue #9005
4. **#9004 纯工具调用回复被当作纯文本投递到频道（中高）** — 当回复仅含工具调用块、无文本内容时，工具调用不被识别，原始标记被当作普通助手文本发送到聊天频道。属**输出解析正确性问题**，会向外部频道泄漏内部协议标记。**暂无 fix PR。**
   链接：agentscope-ai/QwenPaw Issue #9004
5. **#9015 Browser 等待误将显式 `timeout=0` 替换为 30 秒默认值（中）** — 统一 Browser SDK 未保留显式 `timeout=0`，Playwright 等待处理器使用 `params.get("timeout")` 取值。影响浏览器自动化行为的确定性。**暂无 fix PR。**
   链接：agentscope-ai/QwenPaw Issue #9015
6. **#9014 长文本/表格右侧文字被遮挡（低，已关闭）** — V2.3.0.post1，标准与加宽宽度下均复现。已关闭。
   链接：agentscope-ai/QwenPaw Issue #9014
7. **#9017 / #9018 会话区元素重合（低，均已关闭）** — 同一作者重复提交，附截图，均当日关闭。
   链接：agentscope-ai/QwenPaw Issue #9017 / Issue #9018

**小结：** 今日 5 个开放 Bug 中仅 1 个有 fix PR，核心链路（子智能体、插件生命周期、工具调用解析）均无修复在途，建议优先排期。

## 6. 功能请求与路线图信号

- **Webhook / 外部集成（#338）** — 有明确集成场景与外部队列语义设计，但该 Issue 自 2026-03 长期开放，今日无对应 PR，短期内落地可能性低。
  链接：agentscope-ai/QwenPaw Issue #338
- **接入国产决策模型 zleap（#9019）** — 与 #9002 的允许列表问题同源。**PR #9021 正在把 decision provider 从硬编码白名单改为可校验配置**，这一改动方向为后续接入更多决策模型（含 zleap）铺平了道路，因此 #9019 有望随白名单机制泛化而受益。
  链接：agentscope-ai/QwenPaw Issue #9019 / PR #9021
- **自托管 System One 配置可见性（PR #8996）** — 内置 TypeSafe provider 已能连接自托管 System One 端点，但命名导致不易发现；Console 还允许普通自定义 provider 添加无法被选中的决策模型。该 PR 与 #9002/#9021 共同指向同一主题：**决策模型的配置—校验—可发现性三者尚未对齐**，建议作为一个整体议题统一收口。
  链接：agentscope-ai/QwenPaw PR #8996
- **插件发布链路修复（#8982）** — 修复 QwenPaw Desktop（Tauri 2）下插件管理器"发布插件"按钮无响应（`window.open` 需改用 `openExternalLink`）。属插件生态可用性修复。
  链接：agentscope-ai/QwenPaw PR #8982

## 7. 用户反馈摘要

- **希望被系统集成而非仅作为聊天界面**（#338）：用户明确提出"发消息 → 拿 key → 轮询结果"或"回调我的接口"两种模式，说明 CoPaw 正被当作业务系统中的 AI 处理环节使用。
- **自建企业版并寻求上游协作**（#8959）：已有团队基于 CoPaw 构建完整企业版并部署于实际项目，但因内部流程暂无法开放代码，转而请求维护方就扩展接口与 PR 拆分给出方向。这既是对项目架构的认可，也暴露**缺少通用扩展接口**的短板。
- **插件开发体验受损**（#9005）：热重载后工具失效带明确报错文本，说明问题可稳定复现，对插件作者形成实际阻塞。
- **桌面端与 UI 细节问题集中**（#9014、#9017、#9018）：均为渲染/布局问题，且当日即被关闭，响应速度良好。
- **部署生态关注度上升**（#9013）：Zenavo 平台已将 CoPaw 纳入自托管模板目录，并请求在文档中列为部署选项——反映第三方部署渠道正在自发形成。
  链接：agentscope-ai/QwenPaw Issue #9013

## 8. 待处理积压

- **#338 Webhook 功能（2026-03-02 创建，今日仍在更新，评论 10）** — 距今约 9 个月仍为 OPEN，且挂着 `good first issue`，属于"标签与存续时长不匹配"的典型积压，建议要么给出明确路线图答复，要么下调优先级以免消耗社区热情。
  链接：agentscope-ai/QwenPaw Issue #338
- **PR 侧结构性积压** — 28 条待合并 PR 中，passionworkeer 一人提交了 #8909、#8905、#8974、#8933、#8932、#8917、#8915、#8911、#8907 等至少 9 条小型修复，跨度自 2026-11-25 至 11-30，多日未见合并动作。这些 PR 普遍为 `size/XS`~`size/S` 的边界条件加固（JSON Pointer RFC 6901 数组索引校验、`allOf` schema 处理、空文本块跳过、JSON 提取容错等），单条价值不高但**集合起来是显著的健壮性增量**，且长期挂起会增加后续 rebase 成本。建议维护者批量评审、合并或明确拒绝。
  链接：agentscope-ai/QwenPaw PR #8905、#8911、#8915、#8917
- **#8959 企业版上游整合评审** — 涉及上游治理决策，需维护团队正式回应，不宜长期停留在 question 状态。

---

**健康度研判：** 提交端活跃、响应端（Issue 关闭与 UI 类反馈）及时，但**合并吞吐与核心 Bug 修复供给不足**是当前主要风险点。建议下一工作日优先处理 #8954、#9004、#9005 三条核心链路 Bug 的排期，并对 passionworkeer 的批量小修复与 #9021 决策模型改动做集中评审。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-02

## 1. 今日速览

项目今日保持高活跃度：24 小时内 41 条 Issue 更新（新开/活跃 24、关闭 17）、50 条 PR 更新（待合并 34、合并/关闭 16），无新版本发布。关闭的 Issue 覆盖了多个 S1/S2 级 Bug（如 SOP 校验静默失败、OpenAI 凭证刷新死锁、自主技能创建失效），说明修复链路正在消化积累的缺陷。与此同时，PR 待合并积压仍达 34 条，且其中多条来自单一贡献者的大型 XL 改动，评审是当前的瓶颈。路线图层面，v1.0.0 路线图 tracker 与"维护快车道需验证审批"RFC 同日活跃，表明发布节奏与评审流程正被同步定义。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **通道回合装配行为已测试锁定**：[PR #12903](https://github.com/zeroclaw-labs/zeroclaw/pull/12903)（已关闭）补齐了 #12838 未覆盖的 channel 路径，为 #11012（已接受 RFC #9487）将所有入口迁到统一 runtime 回合路径做准备。这是架构收敛的前置测试保护。
- **已修复的缺陷（按影响排序）**：
  - [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)（P1）畸形 `SOP.toml` 被静默丢弃、`sop validate` 误报成功——已关闭；
  - [#9492](https://github.com/zeroclaw-labs/zeroclaw/issues/9492)（P1，安全）`auth refresh` 在外部客户端轮换共享 OpenAI-Codex 刷新令牌时死锁——已关闭；
  - [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655)（S2）自主技能创建从未触发（提取器期待 OpenAI function 包装、历史存的是扁平 tool call）——已关闭；
  - [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104)（S2）OpenAI Responses 丢失工具结果中的图片附件——已关闭；
  - [#12666](https://github.com/zeroclaw-labs/zeroclaw/issues/12666) `delegate` 接受未知参数并静默丢弃——已关闭；
  - 仪表盘侧： [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660)（"本月"支出实为全时支出）、[#12568](https://github.com/zeroclaw-labs/zeroclaw/issues/12568)（成本概览柱状图按最大值缩放导致月度柱恒满）——均关闭。

**整体评估**：今日进展集中在"防御性正确性"——让错误显式暴露、封堵安全/一致性缺口，而非新增能力。架构层的主线推进（统一回合路径、文件模型、通道溯源）仍处于测试与 RFC 落地阶段，尚未合入主干。

## 4. 社区热点

| 条目 | 评论 | 关注点 |
|---|---|---|
| [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) 会话持久化契约的归属与分层顺序（Tracker） | 16 | 四条独立工作流同时修改同一契约，却没有指定负责人。诉求是**确立契约所有权与分层边界**，避免并行重构互相踩踏；标注 risk:high。 |
| [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) 完善 SearXNG 配置与 Web 搜索失败恢复 | 7 | 隐私导向搜索提供商 + DuckDuckGo CAPTCHA 检测。已 accepted 但处于 parking-lot，用户对 Web 搜索可靠性不满已久。 |
| [#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) 通道任务需要一等公民的"有意不回复"结果 | 6 | 条件型通道任务（"有新邮件就通知，否则…"）无法表达"什么都不做"。这是 agent-loop 层面的语义缺口，S2。 |
| [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) 通往 v1.0.0 的路线图 | 5（👍1） | 给出发布顺序、目标日期与各版本用途，替代 FND-001 §6 的旧版本计划。 |
| [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) / [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) SOP 校验静默失败族 | 5 / 2 | 同一根因模式：非法输入被静默吞掉且 validate 报成功。#9901 为 S1（工作流阻塞）。 |

**背后诉求**：热度最高的两条都指向同一个主题——**静默失败**。无论是会话契约无人负责，还是 SOP/工具参数被悄悄丢弃，用户的核心不满是"系统不告诉我出错了"。这与今日已关闭的多个同类 Bug 形成呼应，说明该主题正在被系统性清理。

## 5. Bug 与稳定性

按严重程度排列（S1 最高）：

| 级别 | Issue | 状态 | Fix PR |
|---|---|---|---|
| S1（工作流阻塞） | [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) SOP.md 中未识别的步骤符号被当作正文静默丢弃，`sop validate` 仍报有效 | OPEN，P1，已接受 | 未提供 |
| S2（通道/运行时） | [#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) 通道任务缺少"有意不回复"结果 | OPEN，P2，已接受 | 未提供 |
| P1（安全） | [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) 畸形 SOP.toml 被静默丢弃 | **已关闭** | 已随关闭处理 |
| P1（安全/凭证） | [#9492](https://github.com/zeroclaw-labs/zeroclaw/issues/9492) OpenAI-Codex 刷新令牌轮换导致 `auth refresh` 死锁 | **已关闭** | 已随关闭处理 |
| 安全（越权） | [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) 记忆召回注入 agent 上下文时绕过 per-agent 作用域，造成跨 agent 内容泄漏 | **OPEN**（10-20 起至今） | 未提供 |
| S2 | [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) OpenAI Responses 丢失工具结果图片附件 | **已关闭** | 已随关闭处理 |
| S2 | [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655) 自主技能创建从不触发 | **已关闭** | 已随关闭处理 |
| S3 | [#12665](https://github.com/zeroclaw-labs/zeroclaw/issues/12665) 从损坏信封恢复的工具结果仍缺 name，Groq 重放失败 | **已关闭** | 依赖 #12188 |
| S3（仪表盘） | [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660)、[#12568](https://github.com/zeroclaw-labs/zeroclaw/issues/12568) 支出/成本展示错误 | **已关闭** | 已随关闭处理 |

**需重点关注**：[#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) 是唯一仍在开放的安全类缺陷，已存在约 6 周且无关联 fix PR，建议优先排期。PR 侧相关的稳定性改动包括 [#12885](https://github.com/zeroclaw-labs/zeroclaw/pull/12885)（未启用通道时不再无条件注册 `git_forge`/`send_via`）、[#11911](https://github.com/zeroclaw-labs/zeroclaw/pull/11911)（跨通道超时保留已完成工具结果）、[#11874](https://github.com/zeroclaw-labs/zeroclaw/pull/11874)（长回合进度上报）——三者均待合并。

## 6. 功能请求与路线图信号

- **v1.0.0 路线图（[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)）**：已明确发布顺序与各版本目标，是判断功能归属的最高优先级信号。
- **维护快车道需验证审批（[#12818](https://github.com/zeroclaw-labs/zeroclaw/pull/12818) 对应 RFC）**：涉及 FND-003 §8 与 §6.2，需 Core Team 显式投票。若通过，可能直接缓解当前 34 条 PR 待合并的评审瓶颈。
- **统一文件模型 #9488 落地**：#9488 已被接受并关闭 RFC 阶段，进入实现 tracker [#11013](https://github.com/zeroclaw-labs/zeroclaw/issues/11013)；首个 Phase 2 Web 切片 [#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181)（仪表盘文档上传，默认关闭，经 `FileId` 引用）已提出。**判断：该方向已进入实施队列，较可能进入近期版本。**
- **通道溯源（[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)）**：作为 #6971 的首个实现切片，处于 in-progress/accepted，属架构前置项。
- **Gateway WebSocket 的自由形式 `ask_user`（[#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)）**：已接受但 parking-lot，有 1 个 👍，短期落地概率较低。
- **SearXNG + CAPTCHA 检测（[#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)）**：help wanted，长期挂起。
- **凭证管理 PR 族**（[#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)、[#12481](https://github.com/zeroclaw-labs/zeroclaw/pull/12481)、[#12482](https://github.com/zeroclaw-labs/zeroclaw/pull/12482)、[#12517](https://github.com/zeroclaw-labs/zeroclaw/pull/12517)）：OpenBao / 四大云密钥库 / 作用域 HTTP 凭证的写入面板，彼此有依赖链，需按序评审。

## 7. 用户反馈摘要

- **"静默失败"是最集中的痛点**：SOP 加载/校验（#9786、#9901）、`delegate` 未知参数（#12666）、自主技能创建不生效（#12655）都表现为"配置了但没反应，且没有任何诊断"。用户的诉求不是更多功能，而是**可观测的失败**。
- **条件型自动化场景受限**：来自 Discussion #8394 的反馈显示，用户想做"有则通知、无则沉默"的条件通道任务，但当前运行时无法表达"有意不回复"（#8410）。
- **隐私与搜索可靠性**：用户希望以 SearXNG 替代默认搜索以避免隐私顾虑，并希望 DuckDuckGo 触发 CAPTCHA 时能被识别而非直接失败（#5316）。
- **凭证运维的真实痛点**：共享 OAuth 刷新令牌被外部客户端轮换后，ZeroClaw 持有的快照失效并死锁（#9492 已修复）——反映多工具共存环境下的令牌单次使用/轮换问题是实际生产困扰。
- **仪表盘数字不可信**：agent 卡片的"本月"支出实为全时支出、成本概览柱状图缩放假象（#12660、#12568，均已关闭），属轻度但直接影响成本决策可信度的问题。
- **多 agent 隔离的疑虑**：per-agent 记忆隔离在 `zeroclaw-memory` 中存在，但 recall 注入路径绕过它（#11912），用户对"内容会串到别的 agent 上下文"有明确安全担忧。

## 8. 待处理积压

- **[#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)**（2026-10-20 创建，OPEN）：跨 agent 记忆内容泄漏，安全类，6 周无 fix PR，**建议最高优先关注**。
- **[#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)**（2026-04-05 创建，OPEN，parking-lot）：SearXNG 支持与搜索失败恢复，已挂起约 8 个月，标注 help wanted，适合作为社区可认领任务。
- **[#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)**（2026-06-16 创建，OPEN，parking-lot）：gateway WS 的 `ask_user`，挂起约 5.5 个月。
- **[#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)**（2026-06-28 创建，OPEN）：S2 级语义缺口，已接受但无 fix。
- **PR 待合并积压 34 条**：其中多条为同一贡献者提交的 XL 级改动且互相依赖（#12408 → #12481 → #12482；#12438 等 SSH 系列），[#12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) 标注 `status:blocked` + `do-not-merge`，[#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) 与 [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) 标注 `needs-author-action`。建议按依赖链排序并明确评审人，避免长期停滞。
- **[#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600)**（Tracker，16 条评论）：会话持久化契约仍无指定所有者，是四条工作流并行改动的高风险交汇点，需尽快指认 owner 以免后续返工。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*