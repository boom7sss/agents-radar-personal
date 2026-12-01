# OpenClaw 生态日报 2026-12-01

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-01 16:05 UTC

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

# OpenClaw 项目日报 — 2026-12-01

## 1. 今日速览

项目今日活跃度处于高位：过去 24 小时 Issues 更新 500 条（新开/活跃 356、已关闭 144），PR 更新 500 条（待合并 320、已合并/关闭 180），并发布 2 个版本。变更吞吐量大，但同时存在明显积压——待合并 PR 是已合并/关闭的近 1.8 倍，且多条 P0/P1 议题仍处于 OPEN 状态（如 #207162、#203065、#158277）。值得注意的是，今日大量讨论集中在 **memory provenance（记忆溯源）** 机制上，该机制被多名用户视为“逻辑合理但落地不可用”。整体判断：开发节奏强劲，但稳定性与发布阻塞类问题需要优先消化。

## 2. 版本发布

**v2026.12.1-beta.3**（beta）
- 修复：Gateway 恢复能力——在 crash-loop 安全模式暂停频道期间，保持 webhook 投递可用（#208356，关联 #208355）；会话隔离——保持 Claude fork 与其 compaction 相互独立。
- 破坏性变更：发布说明中未列出。需注意今日仍有多条稳定版回归问题（见第 5 节），升级前建议评估。

**v2026.11.13**（稳定）
- 规模：706 commits · 511 PRs · 54 contributors（发布说明与 changelog 内容一致，仅呈现格式不同）。
- 链接：https://docs.openclaw.ai/releases/20

## 3. 项目进展

今日合并/关闭的 PR 计 180 条，正文提供的高评论 PR 样本均为 OPEN 状态，故确切的合并明细有限，以下为可见的重要推进方向：

- **WhatsApp 频道恢复**：#210066 修复“旧客户端版本被拒后永久掉线”问题（Closes #210064，关联 #209690/#209693）。
- **Claude 会话隔离**：#209772 保持在 fork 前 compaction 时被停止的 Claude 回复，标记 merge-risk: compatibility，标注需按 #209281 → #209005 → 本 PR 顺序合并。
- **Wear OS 会话保持**：#210070 使 Gateway 中断期间手表端保持当前打开的会话（带截图验证，ready for maintainer look）。
- **共享认证冷却隔离**：#209822 使本地 Codex 授权拒绝不再冷却共享 OpenAI 档案（Closes #191473）。
- 综合评估：推进集中在多渠道会话稳定性与认证边界，属于“修补体验裂缝”，尚未见到大型新能力的合入。

## 4. 社区热点

评论最集中的议题反映出三类核心诉求：

1. **记忆溯源机制争议**（最高热度簇）  
   - #153426（已关闭，29 评论，3 👍，P0）：`MEMORY.md`/`USER.md` 被 provenance ratchet 静默且永久排除出 bootstrap 注入，甚至普通 Web 搜索轮次之后也会发生，且无诊断、无 CLI、无恢复路径。  
   - #209164（8 评论）：记忆溯源“不适合按现状使用”，一次被标记的写入就会让整个文件退出上下文。  
   - #205456（12 评论）：2026.11.10 后如何重新信任被标记的 MEMORY.md/USER.md。  
   → 诉求：用户认可“外部内容标记为不可信”的意图，但要求可诊断、可恢复、按条目而非按整文件生效。

2. **macOS 停止/升级类崩溃**  
   - #191944（39 评论）：macOS Intel 上 `gateway stop` / `--force` 均失败，报 `ServiceInspectionError`。  
   - #203065（P0）：应用自带 Gateway 停留在 2026.11.4，陈旧服务替换被跳过，导致凭据恢复循环。

3. **SQLite WAL 数据损坏**：#207162（P0，22 评论）：Linux ext4 上 WAL sidecar 的 inode 在运行中的 Gateway 下被替换，导致 B-tree 损坏与 SIGKILL。

所有链接：https://github.com/openclaw/openclaw/issues/153426 、/209164、/205456、/191944、/203065、/207162

## 5. Bug 与稳定性（按严重程度）

**P0 / 发布阻塞**
- #207162 — SQLite WAL inode 被替换 → 数据损坏（数据丢失 + crash-loop）。未见 fix PR。openclaw/openclaw#207162
- #203065 — macOS 应用自带 Gateway 卡在旧版本，凭据恢复循环（ux-release-blocker）。未见 fix PR。#203065
- #158277 — Apple Watch 上 Talk 报“Voice changed its remote network address”（ux-release-blocker）。未见 fix PR。#158277
- #153426 — 记忆根被永久排除注入（已关闭，但需确认修复覆盖）。#153426

**P1**
- #140010 — Windows 睡眠唤醒后 30–60s 无法连接 Gateway（crash-loop 标签）。无 fix PR。#140010
- #200224 — 2026.11.5 beta 拒绝已退役的 `agents.defaults.heartbeat`，但移除后又重新启用心跳。#200224
- #206032 — 非法后台结果占位标记导致已有会话无法回复（消息丢失）。无 fix PR。#206032
- #142116 — 重启恢复失败卡住 Telegram lane 入口（300s 认领→接管停滞）。无 fix PR。#142116
- #158154 — Telegram 子代理结果公告 30 分钟后过期未送达。#158154
- #138272 — Android Talk 在有任务需求的轮次因“无在线响应所有者”掉线。#138272

**已有 fix PR 或已关闭**
- #209690（已关闭）WhatsApp 405 client_too_old；对应修复 PR #210066。
- #210064 / #210069 相关回归已有对应 PR（#210066、#210074）。

**P2 需关注**
- #199713 Plugins Advanced 页面挂死移动端 Chrome；#198050 cron 恢复后误标失败并重复报告；#192496 空闲时 20 agents 场景 CPU 占用 100–170%。

## 6. 功能请求与路线图信号

- **CJK 记忆检索分词器**（#170997）：`trigram` 无法匹配 2 字中文查询，请求新增 bigram tokenizer。已有 linked PR open，纳入下一版本可能性较高。
- **Skill Workshop 上下文预算/跳过策略**（#150238，linked-pr-open）：为超大 session 增加受支持的上下文上限，避免复用前台会话上下文导致失控。
- **多策略别名映射到同一模型**（#140213）：已有维护者决策包，落地路径较清晰。
- **Chat composer 麦克风模式可选**（PR #210040）：允许选择听写方式并录制回听，XL 规模、waiting on author。
- **llama-cpp thinking 级别**（PR #210077，Closes #202662）：为使用 `enable_thinking` 模板的模型（Qwen3、Nemotron）提供思考级别。
- **记忆溯源重构**：结合 #209164 与 #153426，下一步版本很可能需要在 provenance 的粒度与可恢复性上做产品决策。

## 7. 用户反馈摘要

- **痛点 1：不可观测、不可恢复的状态**。记忆被排除、token 无法清除（#189206：`devices rotate` 返回 withheld-cross-device，revoke/remove/doctor --fix 均失败）、死信队列永久滞留（#112313）——用户反复强调“没有诊断、没有 CLI、没有恢复”，这类“静默失败”是最大不满来源。
- **痛点 2：跨平台一致性**。macOS（#191944、#203065、#193001 候选 Gateway 启动失败）、Windows（#140010 唤醒）、Android/Wear（#138272、#210070）各有专属故障面。
- **痛点 3：会话与消息丢失**。子代理完成投递在授权撤销后永久失败（#166964）、重启后 Telegram 重复派发无回复载荷（#142116）、通知唤醒“凭空编造发送者”并让主会话延续虚构线程（#194662）。
- **明确不满**：一处被标记的写入即让整份 curated memory 退出上下文（#209164）；群聊空回复时仍发“OpenClaw couldn't finish this request”而非保持静默（#192688）。
- **满意信号**：少数议题获 👍（#153426、#205456、#158154、#158277 各 1–3），说明用户认可问题已被准确定位；贡献者通过 PR 主动修复并附截图/复现（如 #210070）也属正向反馈。今日数据中未见用户对整体体验的正面叙述。

## 8. 待处理积压（提醒维护者）

以下高优先级议题已长时间未有 fix PR，且多数自 9–11 月持续更新：

| Issue | 状态 | 积压时长 | 备注 |
|---|---|---|---|
| #191944 | OPEN，P2，stale | 创建 2026-11-03 | 39 评论，macOS 停止失败，最热议题之一 |
| #140010 | OPEN，P1 | 创建 2026-09-06 | Windows 唤醒恢复，crash-loop |
| #158277 | OPEN，P0 | 创建 2026-09-25 | Apple Watch Talk，发布阻塞 |
| #142116 | OPEN，P1 | 创建 2026-09-08 | Telegram lane 入口卡死 |
| #138272 | OPEN，P1 | 创建 2026-09-04 | Android Talk 掉线 |
| #158154 | OPEN，P1 | 创建 2026-09-25 | Telegram 子代理公告过期 |
| #189206 | OPEN，P2 | 创建 2026-10-31 | 陈旧 CLI 设备令牌无法清除 |
| #194164 | OPEN，P2 | 创建 2026-11-06 | 记忆索引在 Gateway 启动后不自动开始 |
| #150238 | OPEN，P2，linked-pr-open | 创建 2026-09-16 | 已有 PR，等待产品决策 |
| PR #195421 | OPEN，waiting on maintainer | 创建 2026-11-08 | 折叠侧栏仍在轮询会话目录 |
| PR #195343 | OPEN，needs proof | 创建 2026-11-08 | 并行源码重建超时 |

**维护者行动建议**：一是集中决策 memory provenance 的产品形态（#153426 / #209164 / #205456 三线合并讨论）；二是对 P0 的 #207162、#203065、#158277 给出明确的修复或降级说明；三是清理 needs-product-decision 标签下已停滞的 linked-pr-open 议题，避免 PR 继续堆积（当前待合并 320 条）。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-01）

## 1. 生态全景

今日生态呈现明显的**活跃度两极分化**：OpenClaw、ZeroClaw、CoPaw、Hermes Agent、NanoBot、LobsterAI 等项目维持高频 Issue/PR 吞吐，而 PicoClaw、NanoClaw 处于低活跃或整理消化阶段，NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw 过去 24 小时完全无活动。共性主线高度一致：**多渠道（Telegram/WhatsApp/飞书/QQ）会话稳定性、消息与会话丢失、上下文压缩与记忆持久化**是几乎所有项目反复出现的问题域。与此同时，**积压普遍重于消化**——多数活跃项目待合并 PR 显著多于已合并/关闭（OpenClaw 320 vs 180、Hermes 44 vs 6、CoPaw 29 vs 10），评审带宽成为共同瓶颈。跨项目也出现了对 **OpenClaw 约定文件的“可选化”诉求**（NanoBot #6828 请求关闭 SOUL.md/USER.md/heartbeat.md），说明其设计已成为生态参照系。

## 2. 各项目活跃度对比

| 项目 | Issues（新开/活跃 / 关闭） | PR（待合并 / 合并关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 356 / 144（共 500） | 320 / 180（共 500） | 2（含稳定版 v2026.11.13） | 吞吐最强，但 3 项 P0 无 fix PR，memory provenance 争议未决，稳定性承压 |
| **NanoBot** | 8 / 5 | 249 / 249（249 条合并/关闭） | 无 | 闭环率高，当日以批量修复为主，安全类 OPEN Issue 待处理 |
| **Hermes Agent** | 44 / 6（共 50） | 44 / 6 | 2（canary v0.23.5） | “输入大于输出”，审核积压，修复 PR 供给充足 |
| **PicoClaw** | 0 | 1 / 2 | 无 | 低活跃，整理消化，无讨论热度信号 |
| **NanoClaw** | 5 / 0 | 15 / 15 | 无（仅镜像刷新） | 中等偏高，WhatsApp 与容器状态 bug 反复、修复滞后 |
| **LobsterAI** | 0 | 1 / 12 | 无 | 集中收割日，功能推进显著但无用户侧反馈、未成 Release |
| **CoPaw** | 7 / 1 | 29 / 10 | 无 | 高活跃，评审滞后，当日多条 S1/S2 新 Bug 无 fix |
| **ZeroClaw** | 35 / 3（共 38） | 35 / 15（共 50） | 无 | 高活跃但评审消化紧，契约归属（#9600）与 S1 MCP 问题卡点 |
| **NullClaw / IronClaw / TinyClaw / Moltis / ZeptoClaw** | 0 | 0 | 无 | 无活动 |

## 3. OpenClaw 在生态中的定位

- **规模与吞吐量级领先**：单日 Issues/PR 各 500 条、2 个版本发布、稳定版发布含 706 commits / 511 PRs / 54 contributors，其社区规模与贡献者基础显著高于同侪（其他项目单日 PR 动作为个位数至数十条量级）。
- **作为事实标准被参照**：生态中已出现以 OpenClaw 约定（SOUL.md、USER.md、heartbeat.md、tools.md）为对象的适配诉求（NanoBot #6828），说明其配置范式具备外溢影响力。
- **技术路线差异**：OpenClaw 强调全渠道覆盖（WhatsApp/Telegram/Apple Watch/Wear OS/Android Talk/macOS/Windows）与 **memory provenance（记忆溯源）** 这类内置治理机制，属于“平台级 + 安全治理内建”的重型路线；相较之下多数同类项目体量更轻、聚焦单一平台或通道。
- **代价是稳定性与发布阻塞**：其 P0 议题（SQLite WAL 损坏 #207162、macOS 陈旧 Gateway #203065、Apple Watch Talk #158277）均无 fix PR，provenance 机制被用户评为“逻辑合理但落地不可用”，规模优势伴随更高的稳定性风险。

## 4. 共同关注的技术方向

1. **记忆/上下文的持久化与可恢复性**
   - OpenClaw：memory provenance 按整文件排除、不可诊断不可恢复（#153426/#209164/#205456）；记忆索引不自动启动（#194164）。
   - ZeroClaw：Core 记忆冲突替换误隐藏无关记忆（#11655）；会话持久化契约归属不明（#9600）。
   - Hermes：持久记录跨会话压缩存活、Agent 主动重读而非重问（#143379，103 评论）。
   - NanoBot：history `cache_control` 标记丢失（#6817，已修）。

2. **多渠道会话与消息丢失**
   - OpenClaw：Telegram lane 卡死（#142116）、子代理公告过期（#158154）、Android Talk 掉线（#138272）。
   - NanoBot：Telegram 消息 ID 规范化、fork 会话 compaction 路由（#6879/#6866）。
   - NanoClaw：WhatsApp 入站媒体不可达（#2715）、mention 语义（#4603）。
   - ZeroClaw：多入口行为一致性（#11332/#11771）。
   - CoPaw：Feishu/QQ 通道重连鲁棒性（#8963/#9007）。

3. **工具调用正确性 / 多模态可配置性**
   - NanoBot：Gemini 并行 tool_calls 合并与 400（#6825）；内联图片处理可选性（#6833）。
   - CoPaw：Code Mode 工具调度泄漏（#8954）、纯 tool-call 被当文本发出（#9004）。

4. **成本/用量可观测性**
   - ZeroClaw：OpenRouter 成本恒为 $0.00（#11204）、“本月”支出实为全部支出（#12660）。
   - CoPaw：历史图片重复发送放大 token 成本（#8629）。
   - Hermes：Gemini 4 Argon 计价修正、Bedrock 未发 cachePoint（NanoBot #6849 同类）。

5. **安全边界与默认值收紧**
   - NanoBot：SSRF 网段遗漏（#6690）、IDNA 校验绕过（#6691）、文档强于实现（#6830）、默认权限改 workspace-restricted（#6878）。
   - Hermes：sudo 密码残留泄漏（#162386）、MCP 401 引导登录（#114591）。
   - ZeroClaw：shell 策略拒绝原因可解释（#11983）、MITM 出口代理 RFC（#12001）。

6. **插件热重载与生命周期一致性**
   - CoPaw：插件热重载后工具整轮失效（#9005）、插件发布版本号冲突（#9001/#9003）。
   - ZeroClaw：`plugin info` 校验与运行时不符（#11336）。
   - NanoBot：MCP 懒加载（#6834）。

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 技术架构关键差异 |
|---|---|---|---|
| **OpenClaw** | 全渠道个人助手、内置记忆治理、发布稳定性 | 广谱终端用户（桌面+可穿戴+移动） | 重型平台，Gateway 架构，memory provenance 内建 |
| **NanoBot** | provider 正确性、WebUI 打磨、安全默认值 | 开发者/自托管用户 | 批量修复节奏，WebUI 细致优化，nano 图标系统 |
| **Hermes Agent** | 桌面端 + 持久化 Doc-Chain 存储、后台委托 | 桌面/移动重度用户 | RFC 驱动（Doc-Chain），canary 通道，桌面下载分发 |
| **NanoClaw** | 容器化部署、Docker/rootless、WhatsApp 通道 | 轻量设备/自托管（Raspberry Pi 等） | 容器会话生命周期（container_status），镜像自动刷新 |
| **LobsterAI** | 企业 IM（飞书/微信）、DSH 运行时迁移、连接器市场 | 企业/中文用户 | MCP 连接器市场，云同步与远程访问解耦 |
| **CoPaw** | code-mode 工具调度、插件主题、中文本地化 | 企业/团队、中文用户 | 插件生态 + 语义色设计系统 + IM 通道 |
| **ZeroClaw** | 运行时架构治理、ADR/RFC 跟踪、渠道体验包 | 深度开发者/维护者 | ADR-016 例外登记、契约 tracker、多租户安全出口 |
| **PicoClaw** | 通道认证、i18n | 嵌入式/轻量 | 低体量，聚合 PR 治理 |

## 6. 社区热度与成熟度

- **快速迭代阶段（高活跃、高吞吐、稳定性承压）**：OpenClaw、ZeroClaw、CoPaw、Hermes Agent、NanoBot。特征是新功能与修复并行、待合并积压显著、P0/S1 问题与架构决策（provenance、契约归属）同时在场。
- **集中推进/收割阶段**：LobsterAI（单日 12 条合并、DSH 迁移 + 连接器市场），功能密度高但尚无发布承载、缺用户侧反馈。
- **质量巩固 / 整理阶段**：NanoClaw（依赖与镜像维护顺畅，通道 bug 活跃）、PicoClaw（清理 8 个月积压聚合 PR，低讨论）。
- **沉寂**：NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw 无活动。

整体成熟度信号：多数项目讨论以可复现细节（版本号、commit、请求量、token 数）为主，深度用户协作意愿强（CoPaw 用户附带根因定位、NanoClaw 用户在 Raspberry Pi 真实部署）；但普遍缺乏投票型广泛需求（点赞数多为 0–个位数），说明仍以开发者/维护者驱动。

## 7. 值得关注的趋势信号

1. **“静默失败”成为最大体验公敌**：OpenClaw 用户反复强调“没有诊断、没有 CLI、没有恢复”；ZeroClaw 的静默丢弃未知参数（#12666）、静默安全降级（CoPaw #9002）、静默返回空输出（Hermes #156507）——**可观测性与 fail-loud 设计**正从加分项变为底线要求。

2. **契约与归属治理成为规模化瓶颈**：ZeroClaw #9600（契约归属、需决策而非讨论）、OpenClaw memory provenance 产品形态未决、Hermes #101910 `needs-decision` 公共接口——当项目跨过规模阈值，**明确的 owner 与契约分层**比新增功能更关键。

3. **成本可观测性直接影响信任**：多项目仪表盘数字与真实消费不符（ZeroClaw #11204/#12660、CoPaw #8629），用户无法据此做预算判断，这是 agent 商用化的隐性阻碍。

4. **安全承诺需与实现对齐**：NanoBot #6830 直指“文档语气强于实际防护”，提示安全类项目需**诚实的文档表述 + 覆盖 multicast/reserved 网段、IDNA 等边缘路径**。

5. **插件化热更新仍是软肋**：CoPaw 热重载整轮失效、ZeroClaw CLI 校验与运行时不符——**插件生命周期一致性**缺乏回归覆盖，是插件化架构真正的核心卖点风险。

6. **跨平台一致性是长期欠账**：macOS/Windows/Android/Wear OS/桌面端各有专属故障面（OpenClaw 多平台 P0/P1），建议以**平台矩阵化回归**替代单平台验证（LobsterAI 高危修复仅见 Windows 验证）。

7. **本地化与企业集成为增量战场**：CoPaw 中文本地化五连 PR、LobsterAI 飞书/微信/连接器市场、PicoClaw i18n 补全——**中文用户适配 + 企业 IM 接入**正成为差异化竞争点。

8. **外部生态主动靠拢**：CoPaw 被 Olostep（web_search）、Zenavo（部署平台）主动收录提案，提示项目需尽早明确**第三方 provider 准入策略**以免生态观望。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报（2026-12-01）

## 1. 今日速览

过去24小时项目保持高活跃度：253条 PR 更新中 249 条已合并/关闭，13条 Issue 更新（8条新开/活跃、5条已关闭），显示出典型的"批量修复日"特征。关闭的 Issue 全部有对应修复 PR，且多数由同一维护者当日提交并在当日关闭，响应速度极快。修复集中在四大方向：provider 层的缓存与工具调用正确性、Telegram/fork 会话的任务路由、WebUI 交互细节、以及安全文档校准。值得注意的是，本日合并/关闭以 WebUI 打磨与 p2 级 bug 修复为主，无新版本发布，核心架构类增强（lazy MCP、Bedrock 缓存）仍停留在讨论阶段。

## 2. 版本发布

本日无新版本发布。

## 3. 项目进展

今日关闭的 PR 推进了以下方向：

- **Provider 正确性修复**：#6884 修复了无文本工具调用后 history `cache_control` 标记丢失的问题（关闭 #6817）；#6885 修复并行 tool_calls 被合并到同一槽位及 Gemini 工具轮中恢复的 400 错误（关闭 #6825）。
- **会话与通道健壮性**：#6882 将 Telegram 消息 ID 规范化为字符串，修复重启后子任务 header 无法读取（关闭 #6879）；#6883 修复 fork 会话的 idle compaction 通知被发往原 topic（关闭 #6866）。
- **安全默认值收紧**：#6878 将新建 Desktop/standalone 配置的默认权限从 Full Access 改为 workspace-restricted。
- **WebUI 体验批量优化**：#6875 聊天链接悬停/键盘聚焦预览、#6877 归档后自动跳转下一会话、#6872 统一图标为自研 nano 图标系统、#6876 统一 hover 提示、#6874/#6880/#6887/#6888 等布局与背景细节修复。

整体看，项目在稳定性与前端体验层面稳步前进，但当日无新增能力级功能落地。

## 4. 社区热点

- **Issue #6833 [enhancement] 内联图片处理增强**（3条评论，今日 Issue 中评论最多）：用户希望在 `providers/images.py` 的 `_inline_images` / `_prepare_copies` 中提供开关、格式选择与缓存能力，反映多轮/agentic 多模态对话的可配置性诉求。https://github.com/HKUDS/nanobot/issues/6833
- **Issue #6831 [CLOSED] Windows Microsoft Store Python 下 WebUI 浏览器交接打开缺失文件**（2条评论）：平台兼容类问题，已关闭。https://github.com/HKUDS/nanobot/issues/6831
- **Issue #6690 [OPEN] SSRF 黑名单遗漏 multicast/reserved/TEST-NET 网段**（2条评论，自 11-17 持续活跃）：安全加固诉求，指向 `security/network.py:14` 的 `_BLOCKED_NETWORKS`。https://github.com/HKUDS/nanobot/issues/6690

PR 侧数据结构未提供评论数（均为 undefined），以状态更替（OPEN/CLOSED）作为主要热度信号。

## 5. Bug 与稳定性

按影响面排序：

1. **#6825 [OPEN] Gemini OpenAI 兼容路径工具调用失败**：流式并行 tool_calls 被合并到槽位 0，以及压缩后前导 tool_calls 触发 400。已有 fix PR #6885（OPEN，待合并）。https://github.com/HKUDS/nanobot/issues/6825
2. **#6690 [OPEN] SSRF 防护网段遗漏**：多播、保留地址、TEST-NET 未拦截，属安全类。暂无 fix PR。https://github.com/HKUDS/nanobot/issues/6690
3. **#6691 [OPEN] resolve_url_target 未捕获 IDNA UnicodeError**：格式错误主机名（如 `a..b`）可绕过 URL 校验。暂无 fix PR。https://github.com/HKUDS/nanobot/issues/6691
4. **#6830 [OPEN] 检查弱于文档承诺**：shell 路径检查、deny 规则、插件 MCP 服务与 SSRF 拒绝存在文档未声明的缺口。已有文档校准 PR #6881（OPEN）。https://github.com/HKUDS/nanobot/issues/6830
5. **#6886 [OPEN] `channels status` 对 Feishu 实例及默认启用 WebSocket 报告错误的 Enabled 值**。暂无 fix PR。https://github.com/HKUDS/nanobot/issues/6886
6. **#6817 [CLOSED] Claude 兼容路径 history 缓存标记丢失** — 已由 #6884 修复。
7. **#6879 [CLOSED] Telegram 子任务重启后无法重载（整型 message id）** — 已由 #6882 修复。
8. **#6866 [CLOSED] fork_session 复制源 topic 的 compaction 路由** — 已由 #6883 修复。
9. **#6831 [CLOSED] Windows Store Python 下 WebUI 交接文件问题。**

稳定性评价：已关闭项均有对应修复，闭环率高；但三个安全类 OPEN Issue（#6690、#6691、#6830）需优先关注。

## 6. 功能请求与路线图信号

- **#6833 内联图片处理可选性**（3评论）：有明确代码定位与动机，具备立项基础，但暂无对应 PR。
- **#6834 [enhancement, p2] MCP 服务懒加载**：源自维护者对既有改进的后续建议（将 `MCPProvider.connect()` 在启动时的连接改为暴露配置名后按需连接），信号强，有望进入下一版本。
- **#6849 Bedrock provider 从未发送 cachePoint**：Anthropic 直连与 OpenRouter 已有缓存断点，Bedrock 缺失，属一致性补全，实现成本较低。
- **#6828 [CLOSED] 提供开关禁用 openclaw 特性**（SOUL.md、USER.md、heartbeat.md、tools.md 等）：已关闭，说明社区对非通用约定文件的可选化有诉求。
- **已落地的 WebUI 功能信号**：#6875 链预览、#6877 归档后跳转、#6872 图标系统已合并，可作为下一版本的功能亮点。

## 7. 用户反馈摘要

- **多模态可配置性不足**（#6833）：内联图片处理逻辑缺乏用户可控项，多轮 agentic 场景下体验受限。
- **平台兼容痛点**（#6831）：Windows + Microsoft Store Python 组合下 webui 启动即失败，影响新手接入。
- **配置权限默认值过宽**（#6878 相关背景）：新配置此前默认 Full Access，用户需主动降权，现已改为默认 workspace-restricted，属正向改进。
- **非通用约定文件冗余**（#6828）：部分用户希望关闭 SOUL.md/USER.md/heartbeat.md 等未广泛采用的约定。
- **安全承诺与实现不符**（#6830）：用户指出文档语气强于实际防护能力，提示需要更诚实的文档表述。
- **无 👍 反馈**：本日所列 Issue 点赞数均为 0，社区以文字讨论为主要表达方式。

## 8. 待处理积压

- **#6452 [OPEN, conflict, p2] 本地后端（Ollama/vLLM）重试与回退修复**：创建于 2026-10-25，已存在冲突标签，挂起超过一个月，涉及自托管用户的稳定性，建议尽快消解冲突或说明取舍。https://github.com/HKUDS/nanobot/pull/6452
- **#6690 / #6691 SSRF 相关安全 Issue**：均创建于 2026-11-17，已两周未获修复 PR，安全类问题建议提升优先级。
- **#6830 安全文档与实现差距**：#6881 文档 PR 仍为 OPEN，建议尽快合入以对齐预期。
- **#6825 Gemini 工具调用修复**：#6885 为 OPEN 状态，属影响工具调用可用性的 p2 修复，建议优先评审合并。

---

*注：PR 评论数字段在数据源中均为 `undefined`，故 PR 热度以状态（OPEN/CLOSED）与标签为依据；所有日期与链接均取自提供的原始数据。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报（2026-12-01）

> 数据来源：Hermes Agent（github.com/nousresearch/hermes-agent）公开 GitHub 数据。本报告仅基于所提供材料，未对缺失字段做推测；PR 评论数在原始数据中为 `undefined`，故社区热度以 Issue 评论数与点赞数衡量。

---

## 1. 今日速览

- 过去 24 小时 Issues 更新 50 条（新开/活跃 44、关闭 6），PR 更新 50 条（待合并 44、合并/关闭 6），发布 2 个 canary 版本，整体活跃度**高**。
- 活跃讨论集中在 Doc-Chain 存储网络 RFC（#143379，103 条评论）与桌面端会话记录乱序/重复问题（#137287，20 条评论）。
- 待合并 PR（44）远多于已合并/关闭（6），说明审核吞吐是当前主要瓶颈，合并队列仍在累积。
- 今日出现多项安全/计费相关修复 PR（sudo 密码泄漏、MCP 401 引导、Gemini 4 Argon 计价修正），表明这类问题已被主动识别。
- 已关闭 6 条 Issue 中包含 P1 级别 Windows 网关启动故障（#157356）与 StateDb 误判损坏事故（#149585）。

---

## 2. 版本发布

今日发布两个 **canary 预发布**版本，均为 v0.23.5 的持续构建：

| 版本 | 日期 |
|---|---|
| `canary.20261201T024413Z-v0.23.5` | 2026-12-01 |
| `canary.20261130T232922Z-v0.23.5` | 2026-11-30 |

- 发布说明包含 **Hermes Desktop** 下载表（macOS Apple Silicon 提供 DMG），其余平台条目在所给材料中被截断，无法确认。
- 所给材料**未披露**具体变更清单、破坏性变更或迁移注意事项。按 canary 通道惯例，建议生产用户等待稳定版，并在升级前备份 `state.db`（参见第 5 节 StateDb 隔离事故）。

---

## 3. 项目进展

今日**已合并/关闭的 PR 未在所列 15 条最高评论 PR 中出现**（所列均为 OPEN），已合并/关闭的 6 条具体内容在所给材料中不可见，故不作推断。

已关闭 Issue 中可确认为进展的有：
- **#157356**（P1，Windows）：网关因 `whoami.exe` 解析到捆绑 Git 的 coreutils 而报 `service_identity_unverified`，已关闭。
  https://github.com/NousResearch/hermes-agent/issues/157356
- **#149585**（P1）：FTS5 trigram 错误被误判为结构性 `StateDbCorruptError`，导致网关约 22 小时拒绝所有写入；已关闭。影响面大，值得在发布说明中回访。
  https://github.com/NousResearch/hermes-agent/issues/149585

**健康度判断**：今日关闭量（Issue 6 / PR 6）相对于新增量偏低，项目处于「输入大于输出」状态；修复 PR 供给充足（见下），主要等待审核合并。

---

## 4. 社区热点

| 排名 | 条目 | 评论 | 👍 |
|---|---|---|---|
| 1 | #143379 RFC：Doc-Chain 存储网络的读取、治理与压缩 | 103 | 0 |
| 2 | #137287 桌面端会话记录随机重复/错序/丢失 | 20 | 1 |
| 3 | #147556 iOS 官方 Beta 邀请返回 "Beta Not Found" | 10 | 3 |
| 4 | #143313 Python 3.14 上 `pip install -e .` 依赖不可解 | 8 | 0 |
| 5 | #149248 后台任务无法自行跟进，需用户反复催促 | 7 | 0 |
| 6 | #7273 运行时 `reasoning_effort` 工具（👍 9，最高点赞） | 7 | 9 |

链接：
- https://github.com/NousResearch/hermes-agent/issues/143379
- https://github.com/NousResearch/hermes-agent/issues/137287
- https://github.com/NousResearch/hermes-agent/issues/147556
- https://github.com/NousResearch/hermes-agent/issues/143313
- https://github.com/NousResearch/hermes-agent/issues/149248
- https://github.com/NousResearch/hermes-agent/issues/7273

**诉求分析**：
- **架构层讨论热度异常高**：#143379 的 103 条评论说明社区对「持久记录跨会话压缩存活、Agent 主动重读而非重问用户」有强烈设计参与意愿。
- **桌面端可靠性是用户信任的核心**：#137287 直接动摇用户对会话记录的信任，P2 但讨论量第二高，建议升级优先级评估。
- **后台委托闭环缺失**：#149248 反映"委托出去就不回来"的体验痛点，与下方 #159600 持久化修复方向一致。
- **最高点赞是运行时可调推理强度**（#7273，9 赞），属长期未落地的高共识功能请求。

---

## 5. Bug 与稳定性（按严重程度）

**P1 / 已关闭（需关注回归）**
- **#157356** Windows 网关启动失败（`service_identity_unverified`）— 已关闭。
- **#149585** StateDb 被误判结构性损坏，网关 22 小时拒绝写入 — 已关闭，影响生产可用性，建议回归验证。

**P1 / 开放，已有 fix PR**
- **#159600**（PR）持久化：将移交到无标记 subagent 行的会话正确归属 — P1，`ci-reviewed`，依赖 #159513。
  https://github.com/NousResearch/hermes-agent/pull/159600

**P2 / 开放，已有 fix PR**
- **#162386**（PR）sudo 缓存时间戳时，残留 stdin 中的 sudo 密码可能被 `cat`/`read` 打印进工具结果 — 安全类，已有 fix。
  https://github.com/NousResearch/hermes-agent/pull/162386
- **#161672**（PR）Python 3.14 依赖集无法解析（browser-harness 0.1.15 升级）— 对应 Issue #143313。
  https://github.com/NousResearch/hermes-agent/pull/161672
- **#114591**（PR）匿名连接的 MCP 服务器以 401 拒绝工具调用时应引导登录，而非含糊报错重试 — 安全边界相关。
  https://github.com/NousResearch/hermes-agent/pull/114591
- **#162493**（PR）后台工作时不应因空闲退出（SSH 隔离后端可能中途退出）。
  https://github.com/NousResearch/hermes-agent/pull/162493
- **#162238**（PR）owned child 在执行前先注册进程组，避免宿主死亡间隙留下孤儿进程。
  https://github.com/NousResearch/hermes-agent/pull/162238

**P2 / 开放，暂无 fix PR**
- **#137287** 桌面端会话记录随机重复/错序/丢失（20 评论，`needs-repro`）。
- **#147573** 移动 Beta 应用中 cron `bot-chat` 投递被渲染为用户消息。
- **#150056** 桌面后端压缩目标聊天后，`message_agent` 投递数小时被 `admission_conflict` 拒绝（**根因未明**，并有复现失败记录，需谨慎对待早前假设）。
- **#148461** Windows 网关自启动无法看到 pm 安装的 extras（ElevenLabs/高级 TTS 失效）。
- **#160209** 后端迁移跟踪 issue（EP-18 后续）。
- **#155461** borrowed-root 启动以 `-I` 重启到裸 tools python，丢失 site-packages。
- **#158872** 桌面 Capabilities 搜索无防抖，每次击键在主线程重算 10.5 万行技能目录。
- **#156507** Windows MSYS2 `bash -c` 在包装脚本超过约 8KB 后静默返回空输出且退出码为 0。
- **#131748** 备份 `_is_non_regular_path()` 在 `lstat()` 抛 OSError 时把 socket 误判为普通文件（virtiofs）。
- **#147556** iOS Beta 邀请 "Beta Not Found"（`cause/upstream`）。

**P3 / 开放**
- **#88192** Ghostty/Wayland 下 TUI 图片粘贴快捷键失效（自 2026-08 起）。

---

## 6. 功能请求与路线图信号

| 请求 | 状态 | 关联 PR / 判断 |
|---|---|---|
| **#7273** 运行时 `reasoning_effort` 工具（替代仅用户可用的 `/reasoning` 斜杠命令） | 开放，9 赞，7 评论 | 所给材料中未见对应实现 PR；共识度最高但尚无落地迹象 |
| **#149248** 后台任务交付缺失/活订阅者回传丢失 | 开放（标为 feature） | 与 **#159600**（P1 持久化修复）、**#159576**（cron 失败来源保留）方向相关，可能先以可靠性修复形式合入 |
| **#101910** 面向检索与策略门控的通用 `before_final` 续写钩子 | 开放，`needs-decision` | 涉及 agent/memory 公共接口，需设计决策 |
| **#155813** 语音模式下用语音回答 clarify 提问 | 开放 PR | 补齐 hands-free 闭环，P3 |
| **#144268** provider/请求层跟踪：`ProviderProfile` 钩子、按上下文的 aux runtime、类型化请求怪癖 | 开放跟踪 issue | 与 #162495 定价、#144701 网关串行队列等修复属同一层 |

**纳入下一版本可能性（基于所给材料的判断）**：**#159600**、**#162386**、**#162493**、**#161672** 已带 `ci-reviewed` 或明确 fix，最可能近期落地；#7273 虽社区共识高，但材料中无实现 PR，不宜视为下一版本确定项。

---

## 7. 用户反馈摘要

- **「委托出去就不回来」是最集中的体验痛点**：用户在 #149248 中表示，几乎每次让 Hermes 处理长任务并回传，都收不到回音，需要自己追进度，"这让委托工作变得极度疲惫"。
- **会话记录不可信会直接破坏使用**：#137287 中用户消息与助手回复被重复、散落、丢失，属于信任层面的故障。
- **移动端：通知被伪装成用户消息**：#147573 中 cron 任务以 `role='user'` 行呈现，测试用户看到的是"自己写的消息"。
- **配置类痛点**：扩展功能（TTS）在 Windows 上"装好、重启也没用"（#148461）；Python 3.14 上干净检出后安装直接失败（#143313）。
- **性能体感**：桌面 Capabilities 搜索逐键卡顿，源于对 10.5 万行目录的同步重算（#158872）。
- **满意度线索**：多数活跃 Issue 属 P2/P3 且多为环境特定问题，说明核心路径基本可用；高赞请求（#7273）表现为"想要更多能力"而非"不可用"。
- ⚠️ 注意：以上为 Issue 正文摘要所反映的用户陈述；所给材料未包含评论正文内容，故不推断评论中的具体满意度评价。

---

## 8. 待处理积压（提醒维护者关注）

1. **#7273**（创建于 2026-04-10，开放约 8 个月，9 赞）：运行时可调推理强度工具，社区共识最高但长期未见实现 PR。
   https://github.com/NousResearch/hermes-agent/issues/7273
2. **#88192**（创建于 2026-08-17，开放约 3.5 个月）：TUI 图片粘贴快捷键在 Ghostty/Wayland 下失效，有明确复现步骤但无 fix。
   https://github.com/NousResearch/hermes-agent/issues/88192
3. **#101910**（创建于 2026-09-03，`needs-decision`）：通用 `before_final` 钩子，等待设计决策——属公共接口类，越晚决策成本越高。
   https://github.com/NousResearch/hermes-agent/issues/101910
4. **#143379**（创建于 2026-10-23，103 评论）：Doc-Chain RFC，讨论量最大且仍为 OPEN，建议给出明确的采纳/不采纳结论。
   https://github.com/NousResearch/hermes-agent/issues/143379
5. **#131748**（创建于 2026-10-02）：备份路径 socket 误分类，virtiofs 环境特定，长期无 fix。
   https://github.com/NousResearch/hermes-agent/issues/131748
6. **#120368 / #120548**（PR，创建于 2026-09-23，联立更新）：去除技能提示词中的破折号，P3 文档类改动已挂约 2 个月，可快速决断以清理队列。
   https://github.com/NousResearch/hermes-agent/pull/120368 ｜ https://github.com/NousResearch/hermes-agent/pull/120548
7. **#114591**（PR，创建于 2026-09-18，`ci-reviewed`）：MCP 401 登录引导，已挂约 2.5 个月，涉安全边界，建议优先合并。
   https://github.com/NousResearch/hermes-agent/pull/114591

---

*说明：本日无合并 PR 的可见明细，故第 3 节未评估具体功能推进；如需完整合并清单，建议补充当日 closed PR 的全量数据。*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-01）

## 1. 今日速览

过去 24 小时项目活跃度**偏低**：无新版本发布，Issues 更新为 0，PR 动作为 3 条（1 条待合并、2 条已关闭）。今日唯一仍开放的 PR 是巴西葡萄牙语本地化修复（#3478），属于低风险改动，在等待合并。两条已关闭的 PR 中，#1546 是一次性合并多个单号修复的聚合 PR，#2363 修复了 WebSocket 认证与 header 大小写规范问题。总体看，项目处于整理消化阶段，重要的是积压 PR 的收尾，而非新功能推进。数据中未出现任何讨论热度指标（评论数、点赞数均缺失或为 0），社区互动信号薄弱。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日关闭 2 条 PR：

- **[#2363] Fix WebSocket authentication and standardize header casing**（作者 nglmercer，标记 `type: bug, domain: channel`，2026-11-30 更新）
  修复 WebSocket 认证问题并统一 header 大小写。该 PR 自述为“主要为 AI 生成、人工验证/修改”。链接：sipeed/picoclaw PR #2363。这是今日对通道（channel）模块稳定性最有价值的推进。

- **[#1546] fix: merge PR #1480 #1479 #1478 #1473 #1467**（作者 xuwei-xy，2026-11-30 更新）
  该 PR 用于聚合合并 5 个开放 PR（#1480、#1479、#1478、#1473、#1467）的修复。链接：sipeed/picoclaw PR #1546。注意该 PR 创建于 2026-03-14，历时约 8 个多月才关闭，说明存在长期积压；且摘要未说明各子 PR 的具体修复内容，可追溯性较弱。

整体推进幅度：可确认的实质性进展集中在 WebSocket 认证修复，其余为积压清理。

## 4. 社区热点

今日无可识别的热点：所有 PR 的评论数为 `undefined`、点赞数为 0，Issues 更新为 0。以下三条 PR 为今日全部动作，供关注：

- sipeed/picoclaw PR #3478（OPEN）
- sipeed/picoclaw PR #2363（CLOSED）
- sipeed/picoclaw PR #1546（CLOSED）

背后诉求分析（基于 PR 内容）：一是**多语言本地化质量**（#3478 反映巴西葡萄牙语 UI 仍残留英文标签）；二是**通道通信安全与规范**（#2363 涉及 WebSocket 认证）；三是**长期积压 PR 的合并治理**（#1546）。由于缺少评论数据，无法提炼更细的社区讨论。

## 5. Bug 与稳定性

按可判断的严重程度排列：

1. **中高 — WebSocket 认证问题**：PR #2363（`type: bug`）表明通道模块存在认证相关缺陷，现已由 fix PR 修复并关闭。链接：sipeed/picoclaw PR #2363。需注意该 PR 摘要中“Related Issue”链接被截断，无法核实对应 Issue 编号。
2. **低 — 巴西葡萄牙语 UI 标签未本地化**：PR #3478 指出 OpenAI 登录界面有 4 处（含操作与对话框标签）部分或完全为英文，现已有 fix PR，待合并。链接：sipeed/picoclaw PR #3478。

今日无 Issues 报告的崩溃或回归问题（Issues 更新为 0）。

## 6. 功能请求与路线图信号

今日数据中**没有用户提出的新功能请求**（Issues 为 0）。从已有 PR 只能推断以下改进方向，且证据有限：

- **国际化（i18n）补全**：PR #3478 若合并，将补齐巴西葡萄牙语界面文案，暗示项目正在系统性推进多语言支持，其他语言可能存在类似缺口。
- **通信层规范统一**：PR #2363 的 header 大小写标准化可能对下游集成方行为有影响，建议在后续版本说明中标注。

无法据此判断任何功能已确定纳入下一版本。

## 7. 用户反馈摘要

今日 Issues 区无评论数据，PR 评论数亦缺失，**无法从社区讨论中提炼真实用户痛点或满意度**。仅能从 PR 描述间接看到两类使用场景：

- 使用巴西葡萄牙语界面的用户在进行 OpenAI 账号登录时遇到语言混杂的体验问题（#3478）。
- 涉及 WebSocket 通道接入的集成场景存在认证与 header 兼容性问题（#2363）。

## 8. 待处理积压

- **PR #3478（OPEN）** — 创建于 2026-11-29，已过一天仍未合并；属低风险 i18n 修复，建议尽快处理。链接：sipeed/picoclaw PR #3478
- **PR #1546 的遗留问题** — 该聚合 PR 创建于 2026-03-14、关闭于 2026-11-30，积压约 8 个月，且摘要未列明各子 PR 内容，建议维护者补充变更说明以保留可追溯性。链接：sipeed/picoclaw PR #1546

> 数据说明：本次数据中 Issues 总量为 0，PR 评论数与点赞数缺失或为 0，因此社区热度与积压判断的置信度有限。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-01）

## 1. 今日速览
过去24小时内，项目共有 5 条 Issue 更新、30 条 PR 更新，其中 15 条待合并、15 条已合并或关闭，没有新版本发布。今日的活跃主体集中在：与容器状态一致性相关的修复（#4613）、agent 镜像自动刷新，以及多条 Dependabot 依赖升级。Issue 侧 5 条全部为新增或活跃且均为 bug，集中在 WhatsApp 通道、更新回滚（update cutover）与容器状态管理，反映出“消息通道”和“会话与容器生命周期”是当前稳定性薄弱区域。整体活跃度**中等偏高**，但缺乏新功能和正式版本发布，项目处于以修复和依赖维护为主的阶段。

## 2. 版本发布
今日无新版本发布。仓库仅有自动镜像刷新 PR（如 #4611：`v2026.11.0 -> v2026.11.0-20261201T0128`），属于对 `v2026.11.0` 安全加固镜像的例行替换，不构成版本变更。

## 3. 项目进展
- **依赖升级集中清理**：Dependabot 系列 PR 有合并或关闭动作，包括 `@clack/prompts` 1.2.0→1.9.0（#4549，已关闭）、`eslint` 9.39.4→10.15.0（#4599，待合并）及 dev 依赖组升级（#4609，待合并）。这类维护性更新能减少因依赖滞后引入的问题。
- **依赖一致性修复已关闭**：#4560（fix(channels): pin Resend adapter 0.3.0 and pino 9.6.0）已关闭，目标是让 `channels` 测试运行与 skills 实际安装时相同的依赖版本，减少“测试环境与实际部署不一致”的隐性风险。
- **镜像刷新 PR 批量关闭**：#4577/#4578/#4579/#4585/#4590/#4591/#4592 等镜像刷新 PR 已合并或关闭，说明镜像发布流程持续运转。

## 4. 社区热点
所有 Issue 与 PR 的 👍 计数均为 0，评论数据有限；唯一有讨论量的是：
- **Issue #2715**（[链接](https://github.com/nanocoai/nanoclaw/issues/2715)）：入站 WhatsApp 媒体（图片、文档、音频）对 agent 不可达，文件被保存到未挂载的 `DATA_DIR/attachments`，而 agent 收到的 `/workspace/attachments/...` 路径在容器内不存在。该 Issue 自 2026-06-08 创建、持续更新到 2026-11-30，有 3 条评论，是**长期未解决的高影响痛点**，诉求是打通“媒体落盘目录与容器挂载路径”之间的映射。

## 5. Bug 与稳定性
按严重程度排序：
1. **数据丢失风险（高）**：Issue #4605（[链接](https://github.com/nanocoai/nanoclaw/issues/4605)）：重复执行同一次更新的 cutover 可能恢复旧快照并丢失较新数据（涉及 `dcca092c0` / 主线，并出现在 PR #4484 的 head 上）。**尚未看到对应 fix PR**。
2. **WhatsApp 媒体不可达（高）**：Issue #2715（[链接](https://github.com/nanocoai/nanoclaw/issues/2715)）：入站媒体落入未挂载目录，agent 无法访问。长期未关闭，**无 fix PR**。
3. **会话状态残留（中）**：Issue #4612（[链接](https://github.com/nanocoai/nanoclaw/issues/4612)）：启动时的会话接管（`adoptRunningSessions`）会让容器已消失的会话仍保留 `container_status='running'`。**已有 fix PR #4613**（[链接](https://github.com/nanocoai/nanoclaw/pull/4613)），今日新开。
4. **WhatsApp mention 语义（中）**：Issue #4603（[链接](https://github.com/nanocoai/nanoclaw/issues/4603)）：在 `engage_mode=mention` 下，回复 agent 消息不被视为提及。**无 fix PR**。
5. **依赖滞后/补丁冗余（低）**：Issue #4604（[链接](https://github.com/nanocoai/nanoclaw/issues/4604)）：Chat SDK 固定在 4.41.1，错过 4.42–4.45.0 的上游修复，并保留 4.42 已自带的 Discord 补丁。**无 fix PR**。

## 6. 功能请求与路线图信号
今日没有显式功能请求，均为 bug。结合已有 PR 判断：
- **启动状态自愈**：PR #4613 若合入，将修正会话的 `container_status`，这是本周期最可能进入下一版本的行为修复。
- **网关端口可配置**：PR #4610（`GATEWAY_WEBHOOK_PORT`，[链接](https://github.com/nanocoai/nanoclaw/pull/4610)）解决 `startLocalWebhookServer` 监听端口 0、导致端口每次启动变化的问题，便于主机防火墙放行；属于运维可用性改进。
- **rootless Docker 支持**：PR #3174（[链接](https://github.com/nanocoai/nanoclaw/pull/3174)）自 2026-08-01 起长期开启，目标是让 agent 容器在 rootless Docker 下可用。若被采纳，将扩展部署环境。

## 7. 用户反馈摘要
- **部署环境多样性明显**：用户基于 Raspberry Pi OS（Debian 13）、arm64、Docker 29、systemd 运行（#4612），说明轻量设备是真实使用场景。
- **rootless Docker 用户的隐性故障**：PR #3174 描述了两处“当主机用户在 `docker` 组中时不可见”的失败，说明默认权限模型掩盖了部分部署问题。
- **WhatsApp 群聊场景不顺畅**：媒体无法访问（#2715）和回复不计为提及（#4603）会直接影响群聊中使用 agent 的体验。
- **对更新安全性的担忧**：#4605 描述的重复 cutover 恢复旧快照，会让用户对升级流程的可重入性产生不信任。

## 8. 待处理积压
- **Issue #2715**（[链接](https://github.com/nanocoai/nanoclaw/issues/2715)）：自 2026-06-08 起长期存在，虽有更新但未解决，影响入站媒体核心路径，建议优先排期。
- **PR #3174**（[链接](https://github.com/nanocoai/nanoclaw/pull/3174)）：2026-08-01 创建，本月再次更新仍待合并，是积压最久的实质性修复 PR，建议维护者给出评审结论。
- **Issue #4605**（[链接](https://github.com/nanocoai/nanoclaw/issues/4605)）：潜在数据丢失，目前无 fix PR，建议尽快评估并打标签。

> 健康度小结：维护活跃、依赖与镜像流程顺畅，但“容器状态一致性”和“WhatsApp 通道”两个方向上的 bug 反复出现且修复滞后；建议集中处理 #2715、#4605、#3174 三项以提升稳定性与部署覆盖面。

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

# LobsterAI 项目日报 · 2026-12-01

## 1. 今日速览

今日项目活跃度**高**，但结构单一：13 条 PR 更新全部集中在同日，12 条已合并或关闭、仅 1 条仍开放，Issues 通道零更新。所有变更集中在一个提交日（2026-12-01），无新版本发布。工程重心明显落在 **DSH 运行时迁移**（移动远程控制、会话恢复、上下文压缩修复）与 **集成层扩充**（连接器市场、飞书/微信 IM、权限交互）。整体看，这是一次集中收割式的合并日，功能推进显著，但缺乏来自用户侧的问题反馈数据，项目健康度只能从 PR 侧评估。

## 2. 版本发布

无新版本发布（过去 24 小时 0 个）。需注意：今日合并了 12 条 PR，其中包含 DSH 运行时迁移类的较大改动（#3256、#3266），但尚未形成 Release，建议关注后续版本打包时是否补齐变更说明与迁移指引。

## 3. 项目进展

今日关闭/合并的 12 条 PR 可归为四条主线：

**① DSH 运行时迁移（最大推进）**
- [#3256](https://github.com/netease-youdao/LobsterAI/pull/3256) feat(remote): 移动远程控制迁移到 DSH 运行时，涵盖会话恢复、账号隔离、分块历史快照同步、桌面/移动双端审批与提问同步、工作区委派。这是今日覆盖面最广的 PR。
- [#3266](https://github.com/netease-youdao/LobsterAI/pull/3266) feat(sync): 将 L1「账号云同步」与 L2「移动远程访问」解耦（`remoteControlEnabled => cloudSyncEnabled`），为新老用户设差异化默认值，并补遗留任务的批量归属关联。

**② 会话与上下文压缩稳定性（4 条修复同源）**
- [#3264](https://github.com/netease-youdao/LobsterAI/pull/3264)、[#3263](https://github.com/netease-youdao/LobsterAI/pull/3263) 修复长会话压缩失败导致任务卡在「上下文压缩未完成」、切小上下文模型后旧会话无法恢复的问题。
- [#3261](https://github.com/netease-youdao/LobsterAI/pull/3261) 修复视图会话回流、轮次结束事件同步、插件技能搜索空态。
- [#3260](https://github.com/netease-youdao/LobsterAI/pull/3260) 飞书私聊会话标题保留发送者完整 `open_id`，便于复制进白名单。

**③ 连接器与生态扩充**
- [#3255](https://github.com/netease-youdao/LobsterAI/pull/3255) feat(mcp): 连接器市场新增通达信、北大法宝、GitHub、Notion、百度网盘及协作工具入口，更新企查查、网易邮箱授权流程，桌面端经 Electron IPC 发起授权并同步已启用连接器到 DSH。这是本周生态扩展的明确信号。

**④ 交互与 IM 体验打磨**
- [#3259](https://github.com/netease-youdao/LobsterAI/pull/3259) 权限确认弹窗重排（风险图标置顶、「暂时隐藏」移左下、移除与「拒绝」重复的关闭按钮），并适配 390 px 窄窗。
- [#3258](https://github.com/netease-youdao/LobsterAI/pull/3258) 修复飞书移动端「文件 + 引用文本」双消息打断文件轮次、产生多余停止卡片的问题。
- [#3254](https://github.com/netease-youdao/LobsterAI/pull/3254) 纯文本模型的图片附件提示改为「先说明模型能力，再建议切换模型」，中英文同步。为 #3252 的跟进。

另有 [#3265](https://github.com/netease-youdao/LobsterAI/pull/3265)、[#3262](https://github.com/netease-youdao/LobsterAI/pull/3262) 两条 `Feat/liuzhq remote app` 无摘要 PR 已关闭，无法评估其内容。

**整体评估**：单日 12 条合并属于高强度推进，主要收益在稳定性（压缩恢复链条）与平台化（DSH 迁移、连接器市场）；但均为同日集中落地，尚无发布承载，风险需在下个版本验证。

## 4. 社区热点

今日**无评论数据可引用**（所有 PR 的 `评论` 字段为 `undefined`，👍 均为 0），Issues 为零更新，因此不存在可观测的讨论热点。

从业务关注度反向推断，最值得关注的是两条体量最大的 PR：
- [#3256](https://github.com/netease-youdao/LobsterAI/pull/3256) 移动远程控制迁移 DSH 运行时——涉及双端审批同步与账号隔离，属架构级改动。
- [#3255](https://github.com/netease-youdao/LobsterAI/pull/3255) 连接器市场扩充——直接影响可用集成范围，是用户可感知的功能增量。

需说明：以上为基于 PR 规模的判断，非社区讨论热度，数据中不含任何评论或反应指标。

## 5. Bug 与稳定性

按影响面排序（严重度均依据 PR 描述评估，无 Issue 侧佐证）：

| 严重度 | 问题 | 修复 PR | 状态 |
|---|---|---|---|
| 高 | 长会话压缩失败导致任务卡死「上下文压缩未完成」，摘要达输出上限时截断；上下文溢出触发 DSH 回滚时可能错误导入回滚历史 | [#3264](https://github.com/netease-youdao/LobsterAI/pull/3264) | 已关闭 |
| 高 | 长会话切小上下文模型后，压缩摘要被误判为新输入，原生轮次已结束却标为待确认，阻塞后续发送与切模 | [#3263](https://github.com/netease-youdao/LobsterAI/pull/3263) | 已关闭 |
| 中 | 视图会话回流异常，`session/list` 具名参数错误导致外部 DSH 历史无法补回 | [#3261](https://github.com/netease-youdao/LobsterAI/pull/3261) | 已关闭 |
| 中 | 飞书移动端文件与引用文本双消息打断文件轮次，产生多余停止回复卡片 | [#3258](https://github.com/netease-youdao/LobsterAI/pull/3258) | 已关闭 |
| 低 | 纯文本模型下图片附件提示未说明模型能力 | [#3254](https://github.com/netease-youdao/LobsterAI/pull/3254) | 已关闭 |

两条高危问题同属「上下文压缩/会话恢复」链路，且修复均标注在 Windows Electron 43.5.0 + Playwright/CDP 环境验证，**未见其他平台验证记录**，建议回归时补 macOS/Linux 覆盖。

## 6. 功能请求与路线图信号

今日无 Issues，故无直接用户需求输入。可从已合并 PR 推断下一版本方向：

- **模型供给扩展**：[#3257](https://github.com/netease-youdao/LobsterAI/pull/3257)（仍 OPEN）为内置 MiniMax provider 默认模型新增 `MiniMax-M3.1-Flash`（`supportsImage: true`），排在 MiniMax-M3 之后。这是今日唯一待合并 PR，改动小、风险低，**最可能进入下一版本**。
- **连接器生态**：[#3255](https://github.com/netease-youdao/LobsterAI/pull/3255) 的 GitHub / Notion / 网盘 / 协作工具入口，预示「MCP 连接器市场」是产品主线之一。
- **云同步与远程访问解耦**：[#3266](https://github.com/netease-youdao/LobsterAI/pull/3266) 区分新老用户默认值，说明在做存量用户兼容策略，后续可能配套引导或迁移说明。
- **权限体验**：[#3259](https://github.com/netease-youdao/LobsterAI/pull/3259) 的弹窗简化暗示权限确认被反馈为认知负担，后续或继续收敛该流程。

## 7. 用户反馈摘要

本次数据**不含任何 Issue 评论或用户原声**，无法提炼真实痛点与满意度。仅能从修复 PR 反推使用场景与隐性痛点：

- **长会话是高频真实场景**：压缩、切模型、恢复三类问题集中出现，说明用户在长时间连续对话与模型切换上投入较重。
- **移动端 + IM 是重要入口**：飞书移动端的文件引用、私聊标题、白名单配置等修复，反映企业 IM 场景下的实际使用。
- **纯文本模型仍在用**：需要为不支持识图的模型单独优化提示文案。
- **权限弹窗被感知为繁琐**：需要简化操作项。

以上为推断，非用户直接陈述，引用时请勿当作反馈原话。

## 8. 待处理积压

- [#3257](https://github.com/netease-youdao/LobsterAI/pull/3257) **OPEN** — MiniMax M3.1 Flash 默认模型新增，今日创建至今未合并。改动范围小（`src/shared/providers/constants.ts`），建议优先审阅合入。
- [#3265](https://github.com/netease-youdao/LobsterAI/pull/3265)、[#3262](https://github.com/netease-youdao/LobsterAI/pull/3262) 两条 `Feat/liuzhq remote app` 已关闭但**摘要为空**，无法追溯改动内容与关闭原因，建议补充说明或关联对应 PR，避免变更历史出现盲区。

**数据缺口提示**：本次数据 Issues 为 0、评论与点赞字段缺失或不适用，无法评估长期未响应的 Issue 积压与社区情绪。建议维护者核对 Issues 抓取是否正常；若确为零更新，也建议在日报口径中注明「无用户侧输入」，以免健康度被误读为完全正面。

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

# CoPaw 项目日报 · 2026-12-01

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 仓库，统计窗口为过去 24 小时。
> 说明：以下 Issue/PR 摘要中出现的 `QwenPaw` 为原始数据中的仓库标识，链接均按所给数据原样保留。

---

## 1. 今日速览

项目今日维持高强度开发节奏：24 小时内 PR 更新 39 条（待合并 29、已合并/关闭 10），Issues 更新 8 条（新开/活跃 7、已关闭 1），无新版本发布。合并/关闭的 PR 集中在 **code-mode 工具调度修复、Console 与 Platform 交互修复、插件发布版本号修正、Feishu/QQ 通道重连稳定性**，属于典型的"先修稳定性、再推功能"阶段。同时有 6 条新 Bug 在今日集中上报或更新，其中 code-mode 上下文污染与插件热重载失效两个问题直接削弱插件化架构的可用性，应视为当前最高优先级。整体活跃度高、但积压的 29 条待合并 PR 显示评审带宽已成为瓶颈。

---

## 2. 版本发布

无新版本发布，本节省略。

---

## 3. 项目进展

今日合并/关闭的 10 条 PR 中，以下为可识别的关键推进：

| PR | 状态 | 内容 |
|---|---|---|
| [#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006) | CLOSED | 修复 code-mode 调度路由：陈旧的 `_execution_toolkit` ContextVar 不再劫持无关工具调用，正是 #8954 的底层机制修复 |
| [#9000](https://github.com/agentscope-ai/QwenPaw/pull/9000) | CLOSED | Console：steer 消息中的本地附件路径改为走既有用户消息转换，恢复图片/音视频/文件预览 |
| [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999) | CLOSED | Platform：修复二维码登录态——过期/已取消二维码的 401 不再被误判为登出 |
| [#9001](https://github.com/agentscope-ai/QwenPaw/pull/9001) / [#9003](https://github.com/agentscope-ai/QwenPaw/pull/9003) | CLOSED | 统一发布因插件版本号不可变冲突而失败，先后为 5 个变更插件补版本号，恢复发布链路 |

**项目向前迈进了多少**：这些 PR 均属中低风险的补丁级修复（size/XS–M），未涉及架构变更。价值在于解除了发布流水线阻塞（#9001/#9003）并闭合了一个高严重度工具调度缺陷（#9006）。但需注意，#9006 关闭的同时 #8954 仍为 OPEN，修复是否完整覆盖父会话泄漏到子会话的场景尚需在 Issue 中确认。

---

## 4. 社区热点

| 对象 | 热度信号 |
|---|---|
| [#338](https://github.com/agentscope-ai/QwenPaw/issues/338) `[enhancement, good first issue]` Webhook 功能 | 10 条评论、1 👍，创建于 2026-03-02 并持续更新至今日——**生命周期最长的活跃 Issue** |
| [#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) Code Mode 子代理泄漏 `_execution_toolkit` | 4 条评论，已有对应修复 PR #9006（已关闭） |
| [#8741](https://github.com/agentscope-ai/QwenPaw/pull/8741) 新增 Olostep 为 web_search provider | 首次贡献者，第三方厂商主动提案 |
| [#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) 插件主题语义色角色 | `Under Review` + `size/XXXL`，大型变更在评审中 |
| [#9013](https://github.com/agentscope-ai/QwenPaw/issues/9013) Zenavo 请求列入部署选项 | 社区生态方主动对接 |

**诉求分析**：
- **#338 的 Webhook 诉求本质是"可编程集成"**：用户希望外部软件发消息给 CoPaw、CoPaw 回答后回调用户接口，或返回 key 供轮询查询。这反映当前接入面偏"通道适配器"而缺"通用回调协议"，是集成能力的结构性缺口；标注 `good first issue` 说明维护者认可其可行性但长期未排期。
- **#8741 与 #9013 代表外部生态的自发靠拢**：搜索基础设施方（Olostep）与自托管部署平台（Zenavo）都在主动把 CoPaw 纳入其生态位，说明项目已具备一定的外部吸引力。

---

## 5. Bug 与稳定性

按严重程度从高到低排列：

**S1 — 架构级功能失效**

1. **[#8954](https://github.com/agentscope-ai/QwenPaw/issues/8954) Code Mode 会话 spawn 子代理时泄漏父级 `_execution_toolkit`，导致 `run_code` 抛 `ToolNotFoundError`**
   子会话能正常构建（`tools=1`），但工具调用全部失败。**已有 fix PR：[#9006](https://github.com/agentscope-ai/QwenPaw/pull/9006)（已关闭）**，需确认是否完全解决父→子继承路径。
2. **[#9005](https://github.com/agentscope-ai/QwenPaw/issues/9005) 插件热重载后，该插件全部工具在当前轮次内不可用**
   报错 `Plugin 'qwenpaw-a2a-inbox' generation 29 is no longer active`。force-install 或 unload→install 均触发。**直接影响插件化热更新这一核心卖点，暂无 fix PR。**
3. **[#9004](https://github.com/agentscope-ai/QwenPaw/issues/9004) 纯工具调用（无文本）的回复被当作普通文本发到通道，工具未被执行**
   原始 tool-call 标记被泄漏给聊天通道。**涉及多通道行为一致性，暂无 fix PR。**

**S2 — 数据与成本影响**

4. **[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) 超大历史图片在每次模型调用中被重复发送；剥离重试后仍保留误导性的 "Image loaded: <name>" 文本**（v2.2.2.post1）
   两个关联缺陷叠加：一是 token 成本与延迟被持续放大，二是 UI 状态与实际内容不一致。**暂无 fix PR。**

**S3 — 配置与安全语义**

5. **[#9002](https://github.com/agentscope-ai/QwenPaw/issues/9002) decision-model 槽位 UI 接受任意 provider，但 `resolve_decision_model()` 硬白名单仅 `{typesafe, qwenpaw-local}`，导致 JEV 静默降级为 fail-closed 审批**
   UI 与后端校验不一致，且降级**无显式告警**，属"静默安全降级"类缺陷，排障成本高。**暂无 fix PR。**

**已关闭**

- **[#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)** Feishu 表格卡片把代码块内以 `|` 开头的行误判为表格/标题（`main` @ 879d07d，2.3.1b2）——已关闭。

**综合判断**：#9005、#9004、#9002 三条均为 2026-12-01 当日新开且无对应修复 PR，是未来 24–48 小时需要优先分诊的对象。

---

## 6. 功能请求与路线图信号

| 需求 | 来源 | 相关 PR / 信号 | 纳入下一版本的可能性评估 |
|---|---|---|---|
| Webhook / 外部可编程集成 | [#338](https://github.com/agentscope-ai/QwenPaw/issues/338)（`good first issue`，10 评论） | 暂无对应 PR | 需求共识高、门槛被标为低，但已挂近 9 个月无 PR，**短期落地概率低** |
| 插件主题语义色扩展 | [#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071) → [#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) | `Under Review`，`size/XXXL`；#8422 已落地六个基础角色 | **较有可能**，属已拆分的分阶段推进 |
| 新增 web_search provider（Olostep） | [#8741](https://github.com/agentscope-ai/QwenPaw/pull/8741) | 首次贡献者 PR，以"第四个 web_search provider"定位 | 取决于维护者对第三方 provider 的准入策略 |
| Record & Replay 可安装插件 | [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) | `size/XXXL`，要求 macOS 14+、plugin SDK 1.2.0 | 长期在审，**进度依赖评审带宽** |
| Hub 成员账户私有管理员备注 | [#9012](https://github.com/agentscope-ai/QwenPaw/pull/9012) | 当日新开 | 面向企业/团队管理场景的能力补齐 |
| 中文 Agent 执行契约本地化 | [#9009](https://github.com/agentscope-ai/QwenPaw/pull/9009) | 当日新开，覆盖全部六个章节 | **明确的本地化路线信号** |
| 小时级记忆调度预设 | [#9008](https://github.com/agentscope-ai/QwenPaw/pull/9008) | 当日新开，替代手写 `59 * * * *` | 易合入的体验优化 |
| 部署方式列入 Zenavo | [#9013](https://github.com/agentscope-ai/QwenPaw/issues/9013) | 纯文档请求 | 低成本，**大概率快速响应** |

**路线图读数**：当日新开的 #9008/#9009/#9010/#9011/#9012 五条 PR 均出自同一作者（0204zll），集中于 Console 体验与中文本地化，显示存在一条清晰的"桌面端打磨 + 中文用户适配"推进线。

---

## 7. 用户反馈摘要

**真实痛点**

- **集成能力不足**（#338）：用户明确描述期望的集成模型——"发消息给 CoPaw → 回答后调用我的接口，或我自己去轮询；发过去后返回一个 key 我用这个 key 去查有没有信息"。这是对**异步、可编排、带凭据的对外接口**的诉求，而非单纯推送通知。
- **插件热重载不可信**（#9005）：用户在正常使用 force-install / unload→install 流程时遭遇整轮工具失效，说明热更新路径缺乏回归覆盖。
- **静默降级难排障**（#9002）：用户能定位到 `resolve_decision_model()` 白名单与 UI 不一致，属于深度用户；其核心不满在于**降级无告警**。
- **成本与状态不一致**（#8629）：同一历史图片反复重发，且剥离后仍显示"Image loaded"，用户对"界面显示与实际发送内容不符"尤为敏感。

**使用场景**

- 自托管部署到自有 VPS（#9013，Zenavo 模板目录）；
- 通过 Feishu、QQ 等 IM 通道对外提供服务（#8945、#8963、#9004）；
- Code Mode 下多代理编排（#8954）；
- 接入外部搜索基础设施（#8741）。

**满意度信号**

- 外部平台主动收录并提案（#9013、#8741）表明产品形态获生态认可；
- #338 虽有 10 条评论但仅 1 个 👍，说明讨论以澄清需求为主而非情绪性支持；
- 今日多条 Bug 报告均附带版本号、commit、复现路径与根因定位，**用户质量高、协作意愿强**，这是项目健康度的正面指标。

---

## 8. 待处理积压

以下条目需提醒维护者关注：

1. **[#338](https://github.com/agentscope-ai/QwenPaw/issues/338) Webhook（`good first issue`）** — 创建于 2026-03-02，距今近 9 个月仍在更新（最后更新 2026-12-01，10 条评论），**始终无对应 PR**。标记为"适合新手"却长期无人认领，建议补充分诊说明或提供设计草案。
2. **[#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) Record & Replay 插件** — 创建于 2026-09-16，`size/XXXL`，两个多月仍在 OPEN，大型 PR 长期悬挂易产生合并冲突与贡献者流失。
3. **[#8787](https://github.com/agentscope-ai/QwenPaw/pull/8787) 插件主题语义色** — 创建于 2026-11-17，`Under Review` + `size/XXXL`。
4. **[#8741](https://github.com/agentscope-ai/QwenPaw/pull/8741) Olostep web_search provider** — 创建于 2026-11-14，首次贡献者，涉及第三方 provider 准入策略，宜尽早给出明确结论以免第三方生态观望。
5. **[#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) QQ 重连修复** — 创建于 2026-11-27，`Under Review`，修复 #8962；与今日 #9007（Feishu 重连）属同类问题，建议合并评审路径统一处理通道重连鲁棒性。
6. **[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) 历史图片重复发送** — 自 2026-11-08 起持续更新但无 fix PR，直接影响用户 token 成本。

**维护者视角提示**：今日 29 条待合并 PR 对 10 条已处理 PR，评审吞吐明显滞后于提交速度；且多条 `size/XXXL` 长期 PR 与新开的小型 PR 争夺同一评审带宽，建议按 size 分层处理，优先清空 S 级补丁以释放节奏。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报（2026-12-01）

## 1. 今日速览

ZeroClaw 今日活跃度**高**：过去 24 小时共 38 条 Issue 更新（35 条新开/活跃、3 条关闭）与 50 条 PR 更新（35 条待合并、15 条已合并/关闭），无新版本发布。讨论焦点集中在**会话持久化契约归属**（#9600，16 条评论）这一架构级协调问题，以及多个 S1/S2 级稳定性 Bug。PR 侧主要由少数高频贡献者推动，围绕渠道（Telegram/Discord/WhatsApp）、安全策略提示与运行时架构迁移展开，合并率约 30%，积压比例偏高，值得关注评审吞吐。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日数据仅显示 15 条 PR 已合并/关闭，未披露具体合并条目详情，因此不做逐项推断。从可见信号看，推进方向集中在：

- **安全可解释性**：#11983 让 shell 策略拒绝返回原因与补救提示（原为裸错误串），提升 Agent 自我纠错能力。链接: zeroclaw-labs/zeroclaw PR #11935 之外的 [PR #11983](https://github.com/zeroclaw-labs/zeroclaw/pull/11983)
- **运行时架构治理**：#12282、#12549、#12550 均为 ADR-016 放置例外的文档登记，配合 #11935（cron 运行历史 CLI 读取）等实现推进。链接: [PR #12282](https://github.com/zeroclaw-labs/zeroclaw/pull/12282) / [PR #12549](https://github.com/zeroclaw-labs/zeroclaw/pull/12549)
- **两点提示**：#12612（退役本地 LLM 响应缓存）标注 `breaking-change`、`size:XL`，仍在开放状态，若合入将影响配置与可观测性；#12459 带 `status:blocked`、`do-not-merge` 标签，短期不会推进。

## 4. 社区热点

| Issue/PR | 评论 | 主题 |
|---|---|---|
| [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) | 16 | 会话持久化契约归属与分层顺序（tracker） |
| [#12666](https://github.com/zeroclaw-labs/zeroclaw/issues/12666)（已关闭） | 7 | `delegate` 静默丢弃未知参数 |
| [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) | 7 | OpenRouter 成本恒为 $0.00 |
| [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | 7 | 渠道/Webhook/网关轮次不触发技能学习循环 |
| [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) | 6 | `plugin info` 校验结果与实际注册不一致 |

**诉求分析**：#9600 反映的是典型的“多工作流改同一契约、无明确 owner”的协作风险，属于影响后续多个 PR 的阻塞点，建议尽快指定契约负责人。其余热点集中在**成本可观测性**（#11204）、**学习闭环覆盖不全**（#11332）与**工具契约一致性**（#12666、#11336）——三者共同指向用户对“仪表盘数字可信、机制在各入口行为一致”的诉求。今日点赞数普遍为 0（仅 #7776 有 1 个 👍），说明讨论以维护者/深度用户技术辩论为主，而非广泛投票型需求。

## 5. Bug 与稳定性

按严重程度排列：

- **S1（工作流阻塞）**：[#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) MCP 连接在单次恢复失败后被永久毒化（HTTP/SSE 短暂不可达即触发）。标签含 `status:in-progress`，尚无可见 fix PR。
- **S2（行为降级）**：
  - [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) OpenRouter 用量成本从不入库，~90 次请求 / ~2.1M tokens 后成本仍为 $0，全部 token 被归为 "free"。（P1）
  - [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) 渠道/Webhook/网关（Web UI）轮次不运行技能审查与创建。
  - [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) 插件缺少 `config_schema` 时 CLI 报告 `[loads]`，运行时却拒绝注册。
  - [#11655](https://github.com/zeroclaw-labs/zeroclaw/issues/11655) 默认无向量分数时，Core 记忆冲突替换会误隐藏无关记忆。（`status:in-progress`）
  - [#10782](https://github.com/zeroclaw-labs/zeroclaw/issues/10782) 渠道回复意图预检丢弃 LLM 用量，分类器成本/配额不记录。
- **S3（轻微）**：
  - [#12666](https://github.com/zeroclaw-labs/zeroclaw/issues/12666)（今日已关闭）`delegate` 接受未知参数并静默丢弃。
  - [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) Agent 卡片的“本月”支出实为全部时间支出。
  - [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) ACP 会话存储在替换裁剪记录时重写 `created_at`（当前无可见症状）。
  - [#11771](https://github.com/zeroclaw-labs/zeroclaw/issues/11771) 引导文件上限在网关（20,000）与渠道/agent-loop（6,000）间不一致。

**共性判断**：今日 Bug 高度集中在**计费/用量遥测**与**多入口行为不一致**两类，均与 #9600 的契约统一议题相关；已有 `in-progress` 标记但无明确 fix PR 编号，建议维护者补齐 PR 关联。

## 6. 功能请求与路线图信号

- **统一文件模型**：[#11013](https://github.com/zeroclaw-labs/zeroclaw/issues/11013)（RFC #9488 落地 tracker）与 [#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181)（Web 端文档上传，Phase 2 首个 Web 切片）。已有具体 PR 形态，**较可能进入下一版本**。
- **运行时入口与渠道溯源**：[#11012](https://github.com/zeroclaw-labs/zeroclaw/issues/11012)（RFC #9487 tracker）、[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)（渠道来源贯穿准入与转向）。架构级、依赖链长，短期落地但周期较长。
- **实时语音渠道**：[#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) 后端无关的 `voicehost` WS 客户端，自 6 月起标记 `parking-lot`。同日有 [PR #12198](https://github.com/zeroclaw-labs/zeroclaw/pull/12198)（转写默认 provider 回退）与 [PR #12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459)（OIDC 会话浏览器语音，已 blocked），语音能力仍是活跃投入方向。
- **安全出口治理**：[#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001) RFC 提议 MITM 出口代理，控制 Agent 可访问范围并向 Agent 隐藏密钥。属安全模型重大变更，需 RFC 流程推进。
- **网关交互补全**：[#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) 网关 WS 渠道支持自由形式 `ask_user`（唯一有 👍 的条目，仍 `parking-lot`）。
- **Provider 重试语义**：[#11768](https://github.com/zeroclaw-labs/zeroclaw/issues/11768) 遵守 `Retry-After` 头（`in-progress`，为 #10779 拆分）。
- **Telegram 能力增强群**：[PR #12346](https://github.com/zeroclaw-labs/zeroclaw/pull/12346)（未授权消息通知 owner）、[PR #12371](https://github.com/zeroclaw-labs/zeroclaw/pull/12371)（处理 `edited_message` 并以 latest-wins 合并）、[PR #12404](https://github.com/zeroclaw-labs/zeroclaw/pull/12404)（被回复文档作为文件交给 Agent）、[PR #12197](https://github.com/zeroclaw-labs/zeroclaw/pull/12197)（媒体说明与语音路径进入回复上下文）。这批 PR 均待作者处理，是渠道体验最集中的改进包。

## 7. 用户反馈摘要

- **成本数据不可信是主要不满**：#11204 与 #12660、#10782 描述同一类体验——仪表盘显示的支出/用量与真实消费不符，用户无法据此做预算判断。
- **“配置了但不生效”的困惑**：#11332 用户明确表示两项技能学习开关均已开启，但仅 CLI/cron 轮次生效；#11336 用户按 CLI 提示安装插件，Agent 实际不可用。
- **多入口一致性诉求**：#11771（同一引导文件在不同轮次上限不同、doctor 只报一个）反映用户对“不同渠道行为应一致”的期待。
- **静默失败的挫败**：#12666 与 #10807 都属“无错误提示地降级”，用户更希望 fail-loud。
- **正面信号**：讨论多为可复现细节（版本、请求量、token 数、复现序列），说明用户群体深度使用、愿意投入排查成本；#12197 等 PR 直接回应语音/文档回复场景的真实使用需求。

## 8. 待处理积压

- [#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943) 实时语音渠道：创建于 2026-06-18，`parking-lot` 近半年。
- [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) `ask_user` 网关支持：创建于 2026-06-16，`parking-lot`，是今日唯一获得 👍 的需求。
- [#9600](https://github.com/zeroclaw-labs/zeroclaw/issues/9600) 契约归属 tracker：创建于 2026-07-31，今日仍是最热讨论，属**需要决策而非讨论**的事项。
- [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) S1 MCP 毒化：9 月创建，`in-progress` 但无关联 fix PR，建议优先定位。
- [PR #12459](https://github.com/zeroclaw-labs/zeroclaw/pull/12459) 浏览器语音 + OIDC：`status:blocked` + `do-not-merge`，需明确解阻条件或关闭。
- [PR #12612](https://github.com/zeroclaw-labs/zeroclaw/pull/12612) 退役本地 LLM 响应缓存：`breaking-change`、`size:XL`，需评审窗口与迁移说明，不宜长期悬置。

**健康度小结**：项目处于高活跃但**评审消化能力偏紧**的状态——活跃 Issue 与待合并 PR 数量接近（35/35），且大量 PR 带 `needs-author-action` / `needs-maintainer-action`。今日讨论质量高、跟踪器机制完善（ADR 例外登记、RFC 落地 tracker），但契约归属（#9600）与 S1 级 MCP 问题（#10807）是当前最值得优先投入的两个卡点。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*