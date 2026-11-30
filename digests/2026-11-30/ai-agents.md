# OpenClaw 生态日报 2026-11-30

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-11-30 23:26 UTC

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

# OpenClaw 项目日报 — 2026-11-30

> 数据来源：openclaw/openclaw GitHub 过去 24 小时数据（Issues 更新 500、PR 更新 500、1 个新版本）。以下分析仅基于所提供材料。

---

## 1. 今日速览

项目保持**高活跃度**：24 小时内 Issues 更新 500 条（新开/活跃 380、关闭 120），PR 更新 500 条（合并/关闭 372、待合并 128），合并率为约 74%，但单日 128 条待合并 PR 也显示评审队列压力较大。今日发布 v2026.12.1-beta.3，聚焦 Gateway 恢复与对话隔离两项修复。热点集中在**更新路径设计**（#204775，103 条评论）、**Gateway 崩溃/内存/事件循环**系列稳定性问题，以及多条 P0/P1 级数据丢失与启动挂起缺陷。总体健康度：迭代节奏稳健，但 P0/P1 未闭环缺陷数量偏多，稳定性仍是主要风险面。

---

## 2. 版本发布

### v2026.12.1-beta.3

更新日志仅列出 **Fixes** 章节（Highlights / Changes 为空），属修复型预发布：

- **Gateway 恢复**：在崩溃循环安全模式暂停 channels 期间，保持 webhook 投递可用。
  关联 #208355，致谢 @brandon-julio-t 与 @obviyus。
  链接：https://github.com/openclaw/openclaw/pull/208356
- **对话隔离**：使 Claude forks 与其 compaction 保持彼此分离（原文截断）。
- 破坏性变更：材料中**未列出破坏性变更**。
- 迁移注意：材料未提供迁移说明。结合已知存量 Issue #200224（beta 升级拒绝已弃用的 `agents.defaults.heartbeat`，但在 stable 上删除该项又会重新启用心跳，https://github.com/openclaw/openclaw/issues/200224），建议 2026.11.x→2026.12.x 升级前先行核对心跳与 update 相关配置。

---

## 3. 项目进展

材料仅提供 PR 标题/摘要，未逐条标注合并状态；以下为今日合并/关闭（含 1 条 CLOSED）的重点项：

- **#209604 [CLOSED]** 会话 transcript 重建期间不再逐个尝试 fallback 模型（Closes #209601）——避免重建期对整条 fallback 链做无效重试。https://github.com/openclaw/openclaw/pull/209604
- **#209228** 简化备份与 SQLite 测试夹具（21 个测试用例保留，无生产行为变更）。https://github.com/openclaw/openclaw/pull/209228
- **#207842** 合并 doctor 的 MCP 工作目录测试覆盖。https://github.com/openclaw/openclaw/pull/207842
- **#209664** 将嵌套 snooze UI e2e 注册为 private-server 测试。https://github.com/openclaw/openclaw/pull/209664
- **#209100** 恢复目录导入在重放间保持相同 key（明确不再声称修复 #127378）。https://github.com/openclaw/openclaw/pull/209100

观察：今日高合并量的主体是测试/CI 与小型修复，大型功能推进有限。待合并队列中 **#209067**（重启后恢复已配置的 provider 模型显示，size XL，关联 #208930，security-sensitive-changed）和 **#209665**（要求可重新打开带映射 WAL 索引的 SQLite 的 Node 版本，P1，关联 #209320/#209365）是下一步值得关注的重磅项：https://github.com/openclaw/openclaw/pull/209067 、 https://github.com/openclaw/openclaw/pull/209665

---

## 4. 社区热点

| 条目 | 热度 | 诉求分析 |
|---|---|---|
| **#204775** [OPEN] Design: prepared-release updates（state、ownership、plan），103 评论 | https://github.com/openclaw/openclaw/issues/204775 | 更新路径设计的"总账本"：用户从 Control UI 点 Update 或执行 `openclaw update` 后的状态/归属/计划尚未定型。高讨论量反映升级体验是当前最大共识痛点。 |
| **#153257** [OPEN] 2026.9.5 将稳定环境变成 8 小时故障恢复（42 评论，崩溃） | https://github.com/openclaw/openclaw/issues/153257 | 升级带来的长时间停机恢复，长期 stale 未闭环。 |
| **#191944** [OPEN] macOS 上 `gateway stop` / `--force` 均失败（"Process ancestry could not be fully inspected"，39 评论） | https://github.com/openclaw/openclaw/issues/191944 | macOS 进程管理可靠性，被标 not-repro-on-main。 |
| **#178359** [OPEN] `doctor --fix --non-interactive` 15 分钟以上无输出（P1，36 评论） | https://github.com/openclaw/openclaw/issues/178359 | 自愈工具自身不可观测、不收敛。 |
| **#192547** [OPEN] 降低受限 ARM64 主机上的 Gateway 启动内存（30 评论） | https://github.com/openclaw/openclaw/issues/192547 | 1 GiB 限制下可 ready 却在首次真实模型响应前 OOM。 |

另有 **#205007**（14 评论）为疑似误报/安全情绪化报告，非有效技术诉求，建议维护者以模板/安全策略处理：https://github.com/openclaw/openclaw/issues/205007

---

## 5. Bug 与稳定性

**P0（数据丢失/崩溃循环，阻断级）**
- **#207162** 2026.11.10（Linux ext4）WAL sidecar inode 在活跃 Gateway 下被替换 → B-tree 损坏与 SIGKILL。现场事故，尚无最小复现，**无 fix PR**（clawsweeper:no-new-fix-pr）。https://github.com/openclaw/openclaw/issues/207162
- **#190563** 无法恢复暂停的 Codex 对话：provider review/native thread 不匹配（regression，需安全审查），**无 fix PR**。https://github.com/openclaw/openclaw/issues/190563
- **#152981** Gateway 启动在 sidecars.model-runtime 挂起约 17 分钟（Windows 11，regression，需实时复现），**无 fix PR**。https://github.com/openclaw/openclaw/issues/152981

**P1**
- **#178359** `doctor --fix` 空转 15+ 分钟，**无 fix PR**（needs-info）。https://github.com/openclaw/openclaw/issues/178359
- **#119720** 同步式 agent 持久化与 transcript 维护在大规模下阻塞 Gateway 事件循环（diamond lobster，fix-shape-clear，**无新 fix PR**）。https://github.com/openclaw/openclaw/issues/119720
- **#111897** 同一 session lane 并发运行产生重复回复，**无 fix PR**。https://github.com/openclaw/openclaw/issues/111897
- **#125764** Telegram 出站网络失败仅尝试一次即死信，消息静默丢失，**无 fix PR**。https://github.com/openclaw/openclaw/issues/125764
- **#190307** Gateway 重启后大量 agent 永久 degraded，修复提示指向全量 `doctor --fix`。https://github.com/openclaw/openclaw/issues/190307
- **#121558** Cron 隔离运行把 claude-cli 运行旁白混入公告消息（有 linked-pr-open）。https://github.com/openclaw/openclaw/issues/121558
- **#121953** DeepSeek 上 cron 前缀被降权导致停顿。https://github.com/openclaw/openclaw/issues/121953
- **#134993** 2026.8.1 升级后 Gateway 单核 100%（文件系统发现忙循环）。https://github.com/openclaw/openclaw/issues/134993

**P2 / 回归与性能**
- **#200756** [CLOSED] Windows beta.2→beta.4 更新在 package-swap 失败（已关闭）。https://github.com/openclaw/openclaw/issues/200756
- **#171831** Windows 2026.10.2 对比 2026.9.4 性能回归：启动 320s vs 55s，每轮事件循环阻塞 112s。https://github.com/openclaw/openclaw/issues/171831
- **#200224** beta 升级拒绝已弃用的 heartbeat 配置、stable 上删除又重开心跳。https://github.com/openclaw/openclaw/issues/200224
- **#123792** claude-cli 后端下 assistant 轮次重复渲染（Control UI 与 Android；Telegram 不受影响），queueable fix。https://github.com/openclaw/openclaw/issues/123792
- **#112638** `session.maintenance enforce` 模式因 thread/channel 条目豁免回收而无法限定存储上限。https://github.com/openclaw/openclaw/issues/112638
- **#101929** context-overflow 预估器高估约 2.3–2.6 倍（主分支已有部分修复 PR #168338 合并）。https://github.com/openclaw/openclaw/issues/101929
- **#128140** `memory_search` 工具恒 15s 超时而 CLI 正常。https://github.com/openclaw/openclaw/issues/128140
- **#126360** 显式多 agent 归属下 AgentSelectionRequiredError 刷屏日志。https://github.com/openclaw/openclaw/issues/126360

对应修复 PR 侧：**#209665**（P1，SQLite WAL 重开）与 **#209604**（已 CLOSED，transcript 重建期 fallback）正直接回应上述数据库与重建类稳定性问题。

---

## 6. 功能请求与路线图信号

- **更新路径重构（#204775）**：设计态升级机制是最强路线图信号；PR #209067（重启后恢复 provider 模型）与更新状态设计同属重启/升级体验谱系，具备进入下一版候选的可能。
- **Skill Workshop 上下文预算/跳过策略（#150238）**：为超大 session 的 Experience Review 提供受支持的预算护栏，待产品决策。https://github.com/openclaw/openclaw/issues/150238
- **前台 WebChat 运行的可执行 checkpoint 与有界让出（#138990）**：长任务在静默时长/工具调用预算后发布状态并干净让出。https://github.com/openclaw/openclaw/issues/138990
- **msteams 动态解析 SharePoint 站点（#136271）**：免去硬编码 `sharePointSiteId`。https://github.com/openclaw/openclaw/issues/136271
- **模板目录入口（PR #209658）**：在创建/选择 agent 流程中直接浏览官方模板。https://github.com/openclaw/openclaw/pull/209658
- **会话 lane 并发去重（#111897）** 等缺陷在修复时也隐含行为约定调整，需产品决策。

---

## 7. 用户反馈摘要

- **升级体验是最大不满意来源**：用户描述 2026.9.5 把稳定环境变成"8 小时故障恢复会话"（#153257）；Windows 用户在 package-swap 阶段更新失败并触发回滚（#200756）；heartbeat 配置在 beta/stable 间行为不一致，用户被迫在"副作用"与"配置冲突"间二选一（#200224）。
- **自愈能力反而制造不确定性**：`doctor --fix` 长时间无输出（#178359）、重启后 agent 永久 degraded 且只能被建议跑全量 doctor（#190307），用户对"修复提示"的信任度下降。
- **可观测性诉求**：`session changed while starting work` 在 16 个调用点输出完全相同字符串，用户无法从生产日志判断原因（#127195）。https://github.com/openclaw/openclaw/issues/127195
- **资源受限环境用户**：ARM64 小内存主机上 Gateway "能启动但答不出第一句话"（#192547）。
- **渠道可靠性**：Telegram 消息静默死信（#125764）、Cron 公告混入模型旁白（#121558）直接影响用户可见输出。
- **社区自组织**：多个高评论 Issue 携带 clawsweeper 评估标签与复现证据，用户群体在协助分流（diamond lobster / platinum hermit 评级出现在多条 P0/P1 上），显示社区维护参与度较高。

---

## 8. 待处理积压

长期未响应、且等级较高的条目（按创建日期）：

- **#119720**（2026-08-05，P1，事件循环阻塞）：https://github.com/openclaw/openclaw/issues/119720
- **#101929**（2026-07-08，P2，上下文预估高估）：https://github.com/openclaw/openclaw/issues/101929
- **#111897**（2026-07-20，P1，重复回复）：https://github.com/openclaw/openclaw/issues/111897
- **#112638**（2026-07-22，P2，存储上限失效）：https://github.com/openclaw/openclaw/issues/112638
- **#114414**（bot 生成的 Dated TODO sweep，P3，需产品决策）：https://github.com/openclaw/openclaw/issues/114414
- **#125764**（2026-08-18，P1，Telegram 死信）：https://github.com/openclaw/openclaw/issues/125764
- **#127195**（2026-08-21，P2，错误码缺失）：https://github.com/openclaw/openclaw/issues/127195
- **#128140**（2026-08-23，P2，memory_search 超时）：https://github.com/openclaw/openclaw/issues/128140
- **#134993**（2026-09-01，P1，单核忙循环）：https://github.com/openclaw/openclaw/issues/134993
- **#153257**（2026-09-19，P2、stale，8 小时恢复事故）：https://github.com/openclaw/openclaw/issues/153257
- **PR #185651**（2026-10-27，sandbox stat 在 dash 下缺失父目录误判；标记 needs proof / security-review-required，进展停滞）：https://github.com/openclaw/openclaw/pull/185651

**维护者行动建议**：优先让 P0 项（#207162、#190563、#152981）获得复现或安全审查分配；P1 积压项多标注 `needs-info`/`needs-product-decision`，建议集中做一次产品决策批次以减少悬置。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-11-30）

> 数据说明：以下所有数字与事实均取自所给 2026-11-30 各项目日报快照。无活动的项目（NullClaw、IronClaw、TinyChaw 系/TinyClaw、Moltis、ZeptoClaw）单独归类，不做推断。部分项目在日报中存在仓库名混写（NanoBot 日报使用 HKUDS/nanobot，CoPaw 日报链接指向 agentscope-ai/QwenPaw），本报告按原文数据引用，不做名称更正。

---

## 1. 生态全景

生态呈明显的**长尾分化**：少数项目（OpenClaw、ZeroClaw、CoPaw、Hermes Agent）维持每日数十条 Issue/PR 的高吞吐，多数同名 "Claw" 系项目（NullClaw、IronClaw、TinyClaw、ZeptoClaw）当日零活动。**核心矛盾已从"能不能做"转向"升级/重连/写入是否可靠"**——升级路径、通道长连接、SQLite 一致性三条主线在多个项目独立出现。**评审产能而非贡献量成为主要瓶颈**：ZeroClaw 待合并 PR 占 94%（47/50），OpenClaw 待合并 128 条，CoPaw 待合并 33 条。功能层面则共同指向**本地模型运行时、提示词缓存与上下文预算、消息可靠性**。

---

## 2. 各项目活跃度对比

| 项目 | Issues（新开/活跃·关闭） | PR（合并/关闭·待合并） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（380·120） | 500（372·128） | v2026.12.1-beta.3（修复型） | 高活跃；合并率约 74%，但 P0（数据丢失/崩溃循环）多项**无 fix PR**，稳定性为主要风险 |
| **NanoBot** | 5（3·2） | 17（12·5） | 无 | 高频迭代；以 WebUI 体验与 Session 性能打磨为主，无重大架构变更 |
| **Hermes Agent** | 50（—·40） | 50（30·20） | canary v0.23.5 | 良好；集中收尾 P1（Windows 探测、cron 锁、会话卡死），salvage 系列清偿技术债 |
| **NanoClaw** | 4（4·0） | 24（7·17） | 无 | 维护正常；多数为 dependabot，人工修复 #4568/#4572 未合入；含 1 项数据丢失类新 Bug |
| **CoPaw** | 37（23·14） | 50（17·33） | 无 | 高活跃、吞吐好；Console 性能清欠，但通道可靠性（飞书/QQ 重连）为风险面 |
| **ZeroClaw** | 50（33·17） | 50（3·47） | 无（v0.9.1 范围成形） | 高活跃、**低合并**；评审产能瓶颈，4 个月以上 P1 未闭环 |
| **LobsterAI** | 1（1·0） | 12（11·1） | **2026.11.30**（DSH 引擎） | 高活跃但结构性单一：11/12 PR 由发布流水线驱动，社区参与薄弱 |
| **PicoClaw** | 0 | 5（3·2） | 无 | **低**；仅存量 PR 清理，3 条为历史积压（创建于 3–8 月） |
| **NullClaw / IronClaw / TinyClaw / Moltis / ZeptoClaw** | 无活动 | 无活动 | 无 | 当日零活跃，无法评估 |

*数据来源：各项目日报统计窗口 2026-11-29 至 2026-11-30；Hermes Agent 未披露新开/活跃拆分。*

---

## 3. OpenClaw 在生态中的定位

**社区规模：数量级领先。** OpenClaw 单日 Issues 500、PR 500，是其余所有项目之和的数倍（次高的 Hermes Agent 与 ZeroClaw 各 50/50，CoPaw 37/50）。其高评论 Issue 达 103 条（#204775）、42 条（#153257）、39 条（#191944），社区自组织程度也最高——多条 P0/P1 携带 clawsweeper 评估标签与复现证据，并有 diamond lobster / platinum hermit 评级，说明存在活跃的分流与验证群体。

**优势：迭代节奏与覆盖面。** 合并率约 74%，同日发布 beta 版；日报覆盖 Gateway、通道（Telegram/msteams）、CLI、Control UI、多平台（macOS/Windows/ARM64），是生态中功能面最广的项目。

**技术路线差异：**
- **更新体系是核心议题**。OpenClaw 把"更新路径"作为一等公民讨论（#204775 设计态 state/ownership/plan），而同侪多将升级视为附带流程。其代价是升级体验成为最大不满意来源（8 小时恢复事故、package-swap 回滚、heartbeat 配置在 beta/stable 间行为不一致）。
- **SQLite 单库承载 + 自愈工具（doctor）。** OpenClaw 的 P0 #207162（WAL sidecar inode 被替换导致 B-tree 损坏）与 P1 #119720（同步持久化阻塞事件循环）暴露单库设计的规模化边界；Hermes Agent、ZeroClaw、NanoClaw 同样在 SQLite 写入/锁一致性上反复出现缺陷，说明这是**生态共性架构约束**而非单项目失误。
- **插件与 MCP 生态**：OpenClaw 以 doctor 覆盖 MCP 工作目录测试（#207842）、模板目录入口（PR #209658），路线偏"平台化"；Hermes Agent 则以插件 catalog（Memleaf/pstack/hermes-mini）走"集市化"路线。

**短板：P0 未闭环密度高。** 三条 P0（#207162、#190563、#152981）均无 fix PR，且 #190563 需安全审查、#152981 需实时复现。相对而言，Hermes Agent 与 CoPaw 今日均有 P1 修复的明确关闭记录。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **升级/更新路径可靠性** | OpenClaw、NanoClaw、LobsterAI、Hermes Agent、NanoBot | OpenClaw #204775 更新状态/归属/计划未定型，2026.9.5 致 8 小时恢复（#153257）；NanoClaw #4605 重试 cutover 回滚旧快照并丢新数据；NanoBot #6836 更新流程误改应用自带打包运行时致签名/校验失败；Hermes Agent #127284 完成标记无 TTL 致每次启动重入。**共同模式：更新流程缺乏可重入、幂等与自愈。** |
| **SQLite / 数据库一致性与并发** | OpenClaw、Hermes Agent、ZeroClaw、NanoClaw、NanoBot | OpenClaw #207162 WAL inode 替换致 B-tree 损坏；Hermes Agent #135487 `database is locked` 单次无重试致执行丢失；ZeroClaw #12786 跨 agent 删除一致性（SQLite/Postgres 对齐）；NanoClaw #6843 Windows 3.14 SQLite 写入阻塞下读超时；NanoBot #6843 同类。 |
| **通道长连接重连健壮性** | CoPaw、PicoClaw、OpenClaw、NanoClaw、Hermes Agent | CoPaw #8991 飞书服务端轮换长连接后 14 分钟无重连、#8962 QQ 重连 supervisor 永久退出；PicoClaw #3482 Telegram feedback 泄漏并忽略 flood-control；OpenClaw #125764 Telegram 出站失败一次即死信；NanoClaw #2715 WhatsApp 入站媒体不可达；Hermes Agent #142670 Discord 重连后 watcher 永久挂起。**共同模式：一次异常 → 通道永久失联。** |
| **静默失败与"假成功"** | ZeroClaw、OpenClaw、Hermes Agent、NanoClaw | ZeroClaw #12666 delegate 静默丢弃未知参数、#9770 cron update 丢六列、#12228 打印成功但不改派、#12477 cost.enforcement.mode 未读取；OpenClaw #127195 16 个调用点同一错误字符串；Hermes Agent #125375 打印 "✓ Service started" 但服务无法启动、#161563 显示错误压缩保留量；NanoClaw #4568 空回答静默 done。**最强的跨项目共识诉求：封闭 schema 严格校验 + 显式报错 + 可观测错误码。** |
| **上下文/内存预算与压缩** | OpenClaw、Hermes Agent、CoPaw、LobsterAI、NanoBot | OpenClaw #101929 上下文预估高估约 2.3–2.6 倍、#150238 Skill Workshop 上下文预算；Hermes Agent PR #161785/#161816 压缩摘要用旧密钥、未到达 Anthropic/Bedrock/Codex 请求；CoPaw #8134 聊天记录与上下文窗口耦合致数据丢失；LobsterAI #3244 统一有效上下文窗口；NanoBot #6847 压缩扫描移出前台。 |
| **提示词缓存/成本一致性** | NanoBot、ZeroClaw | NanoBot #6849 Bedrock provider 从不发送 cachePoint（Anthropic 直连与 OpenRouter 已支持）；ZeroClaw #12568 成本条形图恒满格、#12477 预算模式语义。 |
| **本地模型运行时** | CoPaw | PR #8649（llama.cpp GPU）→ #8647（托管 MLX）→ #8648（Console 控制）三件套串联，均 OPEN、强顺序依赖，是下一版本最明确的候选能力。 |
| **多 profile / 多实例性能** | Hermes Agent | #160281 空闲 gateway 占约 50–70% 单核、读约 110 MB/s（10 profile、state.db 2.36 GB）；#156339 12 profile 空闲占约 1.21 核——同一根因。 |
| **安全与可观测（出站约束/溯源）** | ZeroClaw、OpenClaw、Hermes Agent | ZeroClaw #10891 渠道溯源贯穿运行時准入、#12001 MITM 出站代理隐藏密钥；OpenClaw 多处 security-sensitive-changed；Hermes Agent #161746 鉴权门拒绝时以退出码 78 快速失败而非重启循环。 |

---

## 5. 差异化定位分析

| 项目 | 功能侧重 | 目标用户 | 架构/路线特征 |
|---|---|---|---|
| **OpenClaw** | 全栈个人助手平台：Gateway + 多通道 + Control UI + doctor 自愈 + 更新体系 | 自托管重度用户、跨平台（macOS/Windows/ARM64） | 单库 SQLite + 事件循环架构，规模化瓶颈已显；平台化、更新路径设计为主线 |
| **Hermes Agent** | 桌面端 + Web Dashboard + 插件集市 + 多 profile | 多环境重度自托管、插件开发者 | Desktop/Dashboard 能力对齐（#67144）为方向性议题；catalog 由插件作者自驱提交 |
| **CoPaw** | Console 前端性能 + 多 IM 通道 + ACP harness 插件 + 本地模型 | 中文 IM 场景（飞书/钉钉/企微/QQ/微信）、桌面端用户 | 三件套本地模型（llama.cpp/MLX）+ QwenPaw-Data 2.0.0 集成；企业版 Platform-Worker 上游化讨论（#8959） |
| **ZeroClaw** | 底层能力夯实：插件 WIT 接口、记忆后端、渠道溯源、安全模型 | 企业侧已标准化 MariaDB 的部署、安全敏感场景 | 记忆后端收敛（退役 Lucid）+ 新增 MariaDB/MySQL（#12807）；v0.9.1 路线图（#12712）为权威入口；Goal 执行生命周期提案（#11881 Draft） |
| **LobsterAI** | DSH 引擎 + 八平台 IM 一致性（流式 + 原生附件）+ 会话遥测 | 多 IM 平台账号运营、定时任务场景 | 发布流水线驱动（10 PR / 21 commits 批量并入 main）；插件生态兼容 + 外部会话同步 |
| **NanoClaw** | agent-runner 消息可靠性 + Chat SDK 通道 | 依赖 Chat SDK 生态的轻量部署 | 依赖现代化为主（dependabot 占多数）；核心修复聚焦空回答 nudge 与空闲容器丢消息 |
| **NanoBot** | WebUI 会话管理（Mission Control）+ Session 性能 + provider 一致性 | 多项目、并发智能体运行的 WebUI 用户 | 前端重构 + 按物理内存快照 LRU（12 条/GiB）；agent plan 工具跨轮持久化落地 |
| **PicoClaw** | 通道修复 + i18n | 巴西葡萄牙语等本地化用户 | 存量 PR 清理为主，低活跃 |

**关键架构分野：** OpenClaw/Hermes Agent/ZeroClaw 走"重型单体 + 插件接口"，CoPaw/LobsterAI 走"引擎迁移 + 多 IM 对齐"，NanoClaw/NanoBot 走"轻量 WebUI + SDK 依赖链"。

---

## 6. 社区热度与成熟度

**分层（基于今日数据）：**

- **第一层 — 高活跃高吞吐（OpenClaw、CoPaw、Hermes Agent、ZeroClaw、LobsterAI）**
  - **质量巩固阶段**：Hermes Agent（关闭集中 P1、salvage 清偿技术债）、CoPaw（关闭 4 月起积累的 Console 性能议题与通道历史 PR）、OpenClaw（合并率高但 P0 悬置，属"巩固中带风险"）。
  - **快速迭代阶段**：LobsterAI（DSH 引擎迁移 + 八平台 IM 一次性对齐，但评审集中度极高）、ZeroClaw（底层能力推进，但评审产能约束）。
- **第二层 — 中频维护（NanoBot、NanoClaw）**：NanoBot 以体验打磨与单项性能优化为主；NanoClaw 以依赖维护为主，人工修复待合入。
- **第三层 — 低活跃/清理期（PicoClaw）**：仅存量 PR 处理，无 Issues 输入。
- **第四层 — 静默（NullClaw、IronClaw、TinyClaw、Moltis、ZeptoClaw）**：当日零活动。

**成熟度信号对比：**
- **最强自组织**：OpenClaw（clawsweeper 评估、评级、社区复现证据）。
- **最强生态自驱**：Hermes Agent（插件作者自驱提交 catalog 并声明所有权）。
- **最弱社区参与**：LobsterAI（11/12 PR 由单一贡献者与发布负责人推动；唯一有评论的 Issue #3044 仅 2 条且无官方结论）。
- **最长积压**：ZeroClaw #9492、#9770（4 个月 P1 未解）；CoPaw #3915/#3923（约 7 个月后关闭）、#7828（2.5 个月仍为模板占位、难评审）；NanoClaw #2715（约半年）。

---

## 7. 值得关注的趋势信号（对 AI 智能体开发者的参考）

1. **"一次异常 → 永久不可用"是当前最主要的用户抱怨模式**（Hermes Agent 多条 P1、CoPaw 通道、ZeroClaw 静默失败均如此）。**工程建议：** 为所有状态机（限流标记、完成标记、完成标志、通道 supervisor、DB 锁）默认配置 TTL、重试与幂等；DB 写入超时不得单次放弃。

2. **升级流程必须作为一等公民设计。** OpenClaw 用 103 条评论的 #204775 讨论 state/ownership/plan，NanoClaw #4605 显示重试可回滚快照并丢数据。**工程建议：** 更新的可重入性、快照切换的原子性、beta/stable 配置语义一致性需在发布前验证，而非事后修。

3. **"工具说我做对了，其实没有"正在侵蚀信任。** ZeroClaw 四个独立静默失败缺陷、Hermes Agent 误导性成功提示、OpenClaw 错误码缺失（#127195）。**工程建议：** 封闭 schema 严格校验（拒绝未知参数）、统一错误码、禁止"接受即成功"的 CLI 语义。

4. **SQLite 单库 + 同步持久化在多 profile/大库场景已触及天花板。** OpenClaw 事件循环阻塞（#119720）、Hermes Agent 空闲 CPU 随 profile 线性增长（#160281/#156339，库 2.36 GB、12 profile）、NanoBot 按内存定容 LRU。**工程建议：** 提前规划写入异步化、冷热分离与按资源定容；ZeroClaw 新增 MariaDB/MySQL（#12807）与企业部署标准化（已标准化 MariaDB）可作为企业场景参考。

5. **上下文预算与压缩是成本与正确性的交汇点。** OpenClaw 预估器高估 2.3–2.6 倍、Hermes Agent 压缩摘要用旧密钥/未到达请求（P1）、CoPaw 聊天记录与窗口耦合致数据丢失。**工程建议：** 压缩链路需端到端测试（密钥轮换后、跨 provider），并在 UI 如实披露实际保留量（Hermes Agent #161563 的反面教训）。

6. **提示词缓存的一致性正成为 provider 选择因素。** NanoBot #6849 显示 Bedrock 缺失 `cachePoint` 而 Anthropic/OpenRouter 已支持，直接影响成本与时延——**多 provider 项目应将缓存断点纳入 provider 能力矩阵统一抽象**。

7. **本地模型运行时（llama.cpp/MLX）正从实验走向产品化。** CoPaw 三件套 PR 已具备落地形态，是生态中唯一明确的本地推理路线信号；同期 ZeroClaw 在记忆后端层面增加可选外部后端，说明**"推理与存储在本地与托管之间可插拔"**是共同演进方向。

8. **安全模型正从"权限开关"走向"架构级约束"。** ZeroClaw 提出 MITM 出站代理隐藏密钥（#12001）与渠道溯源（#10891）；OpenClaw 多条 security-sensitive；Hermes Agent 鉴权拒绝快速失败（退出码 78）避免重启放大。**工程建议：** 出站访问白名单 + 密钥对 agent 不可见 + 消息可信溯源，正成为下一代 agent 安全基线。

9. **生态治理规则在起作用，但评审产能是普遍瓶颈。** Hermes Agent 插件作者主动声明所有权、NanoClaw 维护者解释"两包必须一起升"（#4557）为正面样本；而 ZeroClaw 94% 待合并、OpenClaw 128 条待合并、CoPaw 33 条待合并表明**分诊机制（按版本标签、size、risk 分批）比单纯增加贡献者更重要**。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报（2026-11-30）

## 1. 今日速览

今日项目维护活跃度**高**：24 小时内 17 条 PR 更新，其中 12 条已合并/关闭、5 条待合并；Issues 更新 5 条（新开/活跃 3，关闭 2）；无新版本发布。合并内容集中在 WebUI 与 Session 性能优化，前端体验与运行时效率均有实质推进。新开 Issue 暴露出两个 provider 层面的功能缺口（Bedrock 提示词缓存、mimo 工具 schema 兼容性），以及内联图片处理缺乏可配置性。整体看，项目处于**高频迭代、以体验打磨和小步修复为主**的阶段。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭的重要 PR：

- **WebUI 会话管理重设计（Mission Control / Live Pulse bar / Active Drawer）** — #6761（CLOSED）。纯前端重构，突破原有 272px 聊天历史侧栏限制，以匹配多项目、并发智能体运行时；配套的 #6848（新开窗格跨标签页保持）为后续跟进。
  https://github.com/HKUDS/nanobot/pull/6761
- **保留粘贴附件的行内引用** — #6832（CLOSED，修复 #6827）。粘贴多个文件路径时不再丢失其在指令中的原始位置。
  https://github.com/HKUDS/nanobot/pull/6832
- **更新流程保护应用自带的打包运行时** — #6836（CLOSED）。避免修改桌面安装器自有的 Python 环境，规避 macOS 签名失效与 Windows 安装器校验问题。
  https://github.com/HKUDS/nanobot/pull/6836
- **会话性能** — #6842（CLOSED）：按物理内存为快照 LRU 定容（12 条/GiB），避免小网关缓存 128 份完整会话；#6847（OPEN）继续把空闲压缩扫描移出前台路径。
  https://github.com/HKUDS/nanobot/pull/6842 ｜ https://github.com/HKUDS/nanobot/pull/6847
- **WebUI 细节修复批次** — #6846、#6841、#6840、#6839 均已关闭：附件缩略图焦点框、跨会话长消息折叠、首条消息提交后隐藏工作区选择器、仅显示最新一次上下文压缩提示。
  https://github.com/HKUDS/nanobot/pull/6839 ｜ https://github.com/HKUDS/nanobot/pull/6840 ｜ https://github.com/HKUDS/nanobot/pull/6841 ｜ https://github.com/HKUDS/nanobot/pull/6846
- **安全：Full Access 下强制执行用户 denyPatterns（大小写不敏感匹配）** — #5653（CLOSED，历时约三个月）。修复 workspace 为 Full Access 时命令绕过拒绝规则的问题。
  https://github.com/HKUDS/nanobot/pull/5653
- **Agent plan 工具（任务分解与进度跟踪）** — #3791（CLOSED，带 conflict 标记，创建于 2026-05）。计划跨轮持久化并注入系统提示，可跨上下文压缩存活。
  https://github.com/HKUDS/nanobot/pull/3791

**整体判断**：今日推进以体验层（WebUI 会话管理、附件与消息展示）与运行时效率（会话缓存、压缩扫描）为主；一个安全修复与一个长期挂起的 agent 能力 PR 落地，属于中等幅度前进，无重大架构变更。

## 4. 社区热点

今日评论数据整体偏低（所有 PR 评论数为 undefined，最高 Issue 评论 2 条），热点有限：

- **#6833 [enhancement] 内联图片处理提供开关、格式选择与缓存** — 2 条评论，为今日评论最多的条目。指向 `nanobot/providers/images.py` 中 `_inline_images` / `_prepare_copies` 缺乏用户可配置性。
  https://github.com/HKUDS/nanobot/issues/6833
  **诉求分析**：多轮/agentic 场景下用户希望对图片处理拥有显式控制权，属于“可观测性与可调优”诉求，而非纯功能缺失。
- **#6838 [CLOSED] ShareOpen 市集集成（智能体订阅变现）** — 一条第三方商业合作性质的集成请求，当日即关闭。此类议题通常不进入核心路线图。
  https://github.com/HKUDS/nanobot/issues/6838
- **Re-bin 关于 Windows 3.14 主流程超时的测试排障 #6843** — 附有 CI 运行记录与线程转储，属于跨会话读写与 SQLite 并发锁的高质量工程讨论。
  https://github.com/HKUDS/nanobot/pull/6843

## 5. Bug 与稳定性

按严重程度排列：

1. **中高 — mimo-v2.6-flash 工具调用不可用（#6844，OPEN，bug）**：当工具 JSON Schema 含有数组形式的 `type`（包括 nanobot 自身发出的 `{"type": ["integer","null"]}`）时，返回不可用的 `arguments`。Provider 为 `xiaomi_mimo`。**尚无 fix PR**，可能影响该 provider 下所有含可空参数的工具。
   https://github.com/HKUDS/nanobot/issues/6844
2. **中 — clipboard/附件引用位置丢失（#6827，CLOSED，bug）**：粘贴文件路径转为附件后丢失其在消息中的位置。**已有 fix PR #6832 并已关闭**。
   https://github.com/HKUDS/nanobot/issues/6827
3. **低中 — WebUI 新窗格在多标签页下退化为单窗格（#6848，OPEN）**：Mission Control 在另一标签页打开时，“Add pane”仅在屏幕上保留一个窗格。**修复 PR 已开**（p2）。
   https://github.com/HKUDS/nanobot/pull/6848
4. **稳定性关注 — Windows 3.14 跨会话读取超时（#6843，OPEN）**：线程转储显示会话执行器空闲，疑与 SQLite 写入阻塞下的读取行为相关。**已有验证性测试 PR**。
   https://github.com/HKUDS/nanobot/pull/6843

## 6. 功能请求与路线图信号

- **内联图片处理可配置化（#6833）**：开关、格式选择、缓存三项诉求集中在 `providers/images.py`，无对应 PR，短期内属待评估需求。
- **Bedrock 提示词缓存缺失（#6849，新开）**：Anthropic 直连与 OpenRouter 已通过 `AnthropicProvider._apply_cache_control` 在系统提示末尾、工具边界、最后一个工具、上一条消息插入缓存断点，但 Bedrock provider 从不发送 `cachePoint`。这是**一致性缺口而非新能力**，实现路径清晰，具备进入下一版本的较高可能性。
- **mimo 数组形式 type 兼容（#6844）**：既是 bug 也是兼容性信号，可能需要在 schema 序列化层做规范化。
- **plan 工具（#3791）**：虽已关闭，但其“跨轮持久化、注入系统提示、跨压缩存活”的设计已进入代码库，可视作 agent 能力路线图的落地信号。
- **truststore 系统证书注入（#6488，OPEN，自 2026-10-27 挂起）**：为 httpx/ssl 注入系统证书库，仍待合并。
  https://github.com/HKUDS/nanobot/pull/6488

## 7. 用户反馈摘要

- **多轮图片对话的真实摩擦**（#6833）：用户明确描述在“multi-turn 或 agentic 对话 + 内联图片”场景下感到困扰（"I'm always frustrated"），核心不满是行为不可配置、不可预期。
- **提示词缓存成本敏感**（#6849）：用户对“已有能力未在 Bedrock 上生效”的关注，反映实际部署中 Bedrock 是生产选项，缓存缺失直接对应成本与时延。
- **指令保真度诉求**（#6827）：粘贴两幅图并写“保持 A.png 不变，只改 B.png”时，附件保留但名字被移除，说明用户期望**引用位置与语义完整保留**，而非仅保留文件。
- **第三方生态关注**（#6838）：有商业方主动评估 nanobot 作为可接入平台，说明项目在外部生态中具备一定吸引力，但此类集成请求在当日被关闭。
- 今日未出现针对既有功能的负面评价，反馈以“能力缺口”型为主。

## 8. 待处理积压

- **#6488 [OPEN] 注入 truststore 用于系统 SSL 证书验证**（安全，p2，创建于 2026-10-27）：挂起约一个月，涉及启动期 `truststore.inject_into_ssl()` 与依赖新增，建议维护者给出合并或关闭的明确结论。
  https://github.com/HKUDS/nanobot/pull/6488
- **#6843 [OPEN] SQLite 写入阻塞下读取行为的验证测试**：与 Windows 3.14 超时相关，属稳定性基础设施工，建议优先排期。
  https://github.com/HKUDS/nanobot/pull/6843
- **#6847 [OPEN] 将空闲压缩扫描移出前台路径**（性能，p2）：直接影响“无关对话被卡住”的体验，值得优先评审。
  https://github.com/HKUDS/nanobot/pull/6847
- **#3791** 与 **#5653** 今日虽已关闭，但分别带有 `conflict` 与长期挂起（~3 个月）背景，建议维护者确认关闭原因（合并/放弃）并同步至变更说明，避免下游用户误判。
  https://github.com/HKUDS/nanobot/pull/3791 ｜ https://github.com/HKUDS/nanobot/pull/5653

---
*数据来源：HKUDS/nanobot GitHub 公开数据，统计窗口 2026-11-29 至 2026-11-30。PR 评论数字段在原始数据中缺失，故未做推断。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-11-30

## 1. 今日速览

项目今日维持高强度维护节奏：过去 24 小时 50 条 Issue 更新中 40 条关闭、50 条 PR 更新中 30 条合并/关闭，另有 1 个 canary 版本发布（v0.23.5+canary.20261130T065826Z）。关闭的 Issue 高度集中在 P1 级平台稳定性问题上（Windows 桌面探测、cron 数据库锁、gateway 会话元数据、Kanban 调度守卫），且多条为已验证修复的回归清理。同时流入了 20 条待合并 PR，其中相当比例是维护者 teknium1 的 salvage（抢救式重提）系列，指向积压修复正在被系统性消化。总体健康度良好，但新开的若干 P2 性能类 Issue（多 profile 下 gateway 空转占用 CPU）值得关注。

---

## 2. 版本发布

**canary.20261130T065826Z-v0.23.5**（发布于 2026-11-30）

- 类型：canary 预发布通道版本，版本号 `v0.23.5+canary.20261130T065826Z`。
- 发布说明中包含 Hermes Desktop 下载表，提供 macOS Apple Silicon (M-series) 的 DMG 下载（其余 OS/架构条目在提供的材料中被截断，无法确认）。
- 提供的发布说明未包含更新日志正文、破坏性变更清单或迁移说明，故本节不对变更内容作推断。

---

## 3. 项目进展

今日关闭/合并的重点 PR 主要围绕"会话不再被卡死"和"gateway 生命周期可诊断"两条主线：

- **PR #161747** [CLOSED] `fix(persistence): a broken character in a turn result no longer wedges the session (salvage #160275)` — 解决单个非法字符（半个 emoji、截断的变音符字节）导致整轮无法保存、会话永久停止应答且 Discard 同样失败的问题。对应 Issue #144413。
  https://github.com/NousResearch/hermes-agent/pull/161747
- **PR #160275** [CLOSED] `fix(persistence): make SQLite admission and result writes surrogate-safe` — 在 SQLite 边界规范化合法代理对、转义孤立代理项，并保持重试身份在 rehoming 后不变。
  https://github.com/NousResearch/hermes-agent/pull/160275
- **PR #144447** [CLOSED] `fix(state): sanitize lone surrogates at the sqlite bind so settlement cannot wedge` — 同源问题的另一实现路径，消除 `paused: unknown_execution` 状态。
  https://github.com/NousResearch/hermes-agent/pull/144447
- **PR #161746** [CLOSED] `A gateway refused by the dashboard auth gate exits 78 with the reason on stderr instead of restart-looping on exit 1 (salvage #144282)` — 被 dashboard 鉴权门拒绝的 gateway 现在以退出码 78 并在 stderr 输出原因，避免 systemd/launchd 无限重启。
  https://github.com/NousResearch/hermes-agent/pull/161746
- **PR #132247** [CLOSED] `Gateway foreground commands run in their own systemd scope and are cleaned up after a gateway crash (#97739)` — 在 systemd 托管的 Linux gateway 上，前台 terminal 命令改为运行在独立的瞬态 `systemd-run --user --scope` 中，重负载构建不再拖垮 gateway 的 cgroup。
  https://github.com/NousResearch/hermes-agent/pull/132247

**推进幅度评估**：今日关闭的主体是已定位 P1 缺陷的收尾，而非新能力上线。salvage 系列（#161746、#161747 等）表明维护者正在批量回收社区提交因分支漂移而搁置的修复，属于技术债清偿而非功能扩张。

---

## 4. 社区热点

按评论数排序的讨论焦点：

- **Issue #119070** [CLOSED]（31 条评论，P1，comp/cron + comp/plugins）— Kanban 卡片被限流一次后重试成功，却永久停在 `blocker_auth`，reviewer 永不启动。
  https://github.com/NousResearch/hermes-agent/issues/119070
- **Issue #79087** [CLOSED]（19 条评论，P1，os/windows + comp/desktop）— Windows 桌面端运行时探测超时，把健康安装误判为首次运行并引导覆盖重装。值得注意：作者在事后编辑中主动撤回"每次启动产生两个竞争后端"的原始判断，并采纳了 `ParentProcessId` 测试建议。
  https://github.com/NousResearch/hermes-agent/issues/79087
- **Issue #127284** [CLOSED]（18 条评论，P1，comp/cli + area/install-update）— `source-completion-pending` 标记无 TTL、无自愈，进程被杀后每次启动都重新进入该状态。
  https://github.com/NousResearch/hermes-agent/issues/127284
- **Issue #135487** [CLOSED]（16 条评论，P1，comp/cron）— 重启安全的 cron worker 在 `adopt_claimed_execution()` 上因 `database is locked`（超过 5 秒 `busy_timeout`）单次调用无重试，导致该次执行丢失。
  https://github.com/NousResearch/hermes-agent/issues/135487

**诉求分析**：热点的共同模式不是功能缺失，而是**状态机缺乏自愈与幂等保障**——限流标记、完成标记、数据库锁、探测超时都在"一次性异常"后留下永久性错误状态。用户实际承受的是"一次偶发故障 → 后续完全不可用 → 需人工重装/重启"的放大链路。

---

## 5. Bug 与稳定性

### P1（严重，影响可用性）

| Issue | 问题 | Fix 状态 |
|---|---|---|
| [#144413](https://github.com/NousResearch/hermes-agent/issues/144413) | tool 结果含孤立代理项导致 turn settlement 与 `/discard` 抛 `UnicodeEncodeError`，会话卡住 | ✅ 已有 fix PR #144447 / #160275 / #161747（均已关闭） |
| [#143150](https://github.com/NousResearch/hermes-agent/issues/143150) | 多 profile 迁移到 multiplex 后，`state_meta` 中残留 `gateway.local_policy.v1` 旧路由，桌面端恢复会话报 `storage_unavailable` | 材料中未标明对应 PR |
| [#156899](https://github.com/NousResearch/hermes-agent/issues/156899) | profile 内 provider 插件并发首次查找未注册，长期进程内持续 `Unknown provider`，需重启 | 材料中未标明对应 PR |
| [#125375](https://github.com/NousResearch/hermes-agent/issues/125375) | `hermes gateway start` 写出无法启动的 launchd 服务，却打印 ✓ Service started | 材料中未标明对应 PR |
| [#131765](https://github.com/NousResearch/hermes-agent/issues/131765) | Desktop 池化远程后端退役健康 SSH 连接并循环约 26 分钟，远端实际持续返回 HTTP 200 | 材料中未标明对应 PR |
| [#152551](https://github.com/NousResearch/hermes-agent/issues/152551) | Windows 上 Kanban worker 在首次模型调用前挂起（git 子进程继承 stdin 控制管道） | 材料中未标明对应 PR |
| [#147070](https://github.com/NousResearch/hermes-agent/issues/147070) | `_recover_rate_limit` 在 Anthropic 限流时先睡最多 600 秒才轮换凭证池 | 材料中未标明对应 PR |
| [#156436](https://github.com/NousResearch/hermes-agent/issues/156436) | Windows 下 `key_env` 名称较多时 per-command wrapper 超过 MSYS bash `-c` 的 8192-wchar 截断上限，所有 terminal 命令失败 | 材料中未标明对应 PR |
| [#95670](https://github.com/NousResearch/hermes-agent/issues/95670) | Discord handoff 直建线程未传 `type`，默认落为 private_thread | 材料中未标明对应 PR |
| [#142670](https://github.com/NousResearch/hermes-agent/issues/142670) | Discord 重连失败后 watcher 在 `_cancel_bot_task` 永久挂起，后续消息全部 `RuntimeStoreError: not_found` | 材料中未标明对应 PR |

### P2（性能，仍开放）

- **[#160281](https://github.com/NousResearch/hermes-agent/issues/160281)** [OPEN] — 空闲 gateway 占用约 50–70% 单核、读取约 110 MB/s。场景：Windows 11、10 个 profile、`state.db` 2.36 GB / 9.6k 会话、两块 Kanban 板（512 + 405 未归档卡片、32k + 85k 事件）。归因于 change-watcher、`/board` 诊断与 `/api/status` lineage 重建。
- **[#156339](https://github.com/NousResearch/hermes-agent/issues/156339)** [OPEN] — 12 个 profile home 时 gateway 空闲占用约 1.21 核，profiling 显示四个睡眠中的 poller 各自做文件系统/SQLite 工作。（注：原文摘要中"scaled by the number..."被截断，未作补充推断。）

> 说明：#160281 与 #156339 描述的是同一类"空闲 CPU 随 profile 数增长"的现象，可在同一修复中处理。

---

## 6. 功能请求与路线图信号

- **[#67144](https://github.com/NousResearch/hermes-agent/issues/67144)** [OPEN，P3，needs-decision，👍2] — 让 Hermes Desktop 与 Web Dashboard 的运维界面（admin、plugins、kanban）对齐，使桌面端成为唯一日常入口，免去为运维切浏览器。已有相关铺垫性 PR **#162005** [OPEN]（在确认"迁移到 single Hermes"前，于浏览器中说明该操作会改变什么），说明该方向正在以增量方式推进而非整体落地。
  https://github.com/NousResearch/hermes-agent/issues/67144
  https://github.com/NousResearch/hermes-agent/pull/162005

- **插件目录活跃度**：今日有 3 个 catalog 相关 PR —— **#162099** [OPEN] Memleaf v1.1.1→v1.1.2（仅改 pin 的 SHA/版本/文档 URL，权限与披露不变）、**#162049** [OPEN] pstack 0.3.1→0.6.0、**#162098** [OPEN] hermes-mini 0.4.1（移动优先的个人 agent 聊天外壳，由 dashboard 提供并支持添加到主屏）。这反映生态侧正在扩张，且提交者多为插件作者本人。
  https://github.com/NousResearch/hermes-agent/pull/162099
  https://github.com/NousResearch/hermes-agent/pull/162049
  https://github.com/NousResearch/hermes-agent/pull/162098

- **[#161563](https://github.com/NousResearch/hermes-agent/pull/161563)** [OPEN] — `hermes config show` 如实说明压缩目标比例在各 tail 模式下的实际行为（默认 lean 模式不读取该数字，300K 触发下真实保留约 25K 而非显示的约 105K）。这是**可观测性/文档一致性**类改进，而非新功能。

---

## 7. 用户反馈摘要

**核心痛点**

1. **"一次异常 = 永久不可用"**。限流（#119070、#126190）、数据库锁（#135487）、完成标记（#127284）、孤立代理项（#144413）都缺少 TTL、重试或自愈路径，用户必须手动干预。这是今日占比最高的抱怨模式。
2. **Windows 平台体验显著落后**。桌面端探测超时误导重装（#79087）、Kanban worker 挂起（#152551）、bash wrapper 截断（#156436）、SSH 后端循环（#131765）四项独立问题叠在同一平台。
3. **误导性成功提示**。#125375 打印 "✓ Service started" 而后台服务实际无法启动；#161563 显示错误的压缩保留量——用户对"工具说我做对了，其实没有"的容忍度很低。
4. **多 profile 场景性能劣化**。#160281 与 #156339 指向同一根因，且用户规模已达 10–12 个 profile、库体积 2 GB 量级，属于重度自托管用户。

**满意/正向信号**

- 用户积极参与定位：#79087 作者主动撤回错误判断并采用他人提出的 `ParentProcessId` 测试方法；#144413 等 P1 缺陷在关闭前收获多个 👍，说明修复价值被认可。
- 插件作者自驱提交 catalog 更新，并主动声明所有权（#162049 中注明"我拥有 Cloeille/pstack"），生态治理规则在起作用。

---

## 8. 待处理积压

- **[#67144](https://github.com/NousResearch/hermes-agent/issues/67144)** — 创建于 2026-07-18，已逾 4 个月仍为 OPEN，标签含 `needs-decision`，有 2 个 👍 和 5 条评论。Desktop/Dashboard 能力对齐是一个需要产品决策的方向性议题，建议明确表态是纳入路线图还是关闭。
- **[#160281](https://github.com/NousResearch/hermes-agent/issues/160281)** 与 **[#156339](https://github.com/NousResearch/hermes-agent/issues/156339)** — 分别创建于 11-26 和 11-16，均为 OPEN 且描述同一类空闲 CPU 随 profile 数线性增长的问题。建议合并去重并指派 owner，否则重度多 profile 用户会持续分流报告。
- **PR [#161785](https://github.com/NousResearch/hermes-agent/pull/161785)** [OPEN，P1] — 凭证轮换后压缩仍使用旧登录密钥，若对话已切换到另一密钥（如凭证池轮换后）则摘要失败。P1 且已 `ci-reviewed`，建议优先推进合入。
  https://github.com/NousResearch/hermes-agent/pull/161785
- **PR [#161816](https://github.com/NousResearch/hermes-agent/pull/161816)** [OPEN，P1] — 压缩摘要未能到达 Anthropic / Bedrock / Codex 请求（因消息被从原始回复的保存副本重发）。同为 P1 + `ci-reviewed`，与 #161785 同属压缩链路，建议一并评审。
  https://github.com/NousResearch/hermes-agent/pull/161816
- **PR [#158583](https://github.com/NousResearch/hermes-agent/pull/158583)** [OPEN，P2] — 从 CLI/TUI 打开再退出 Telegram 等消息会话时，会中断该会话正在运行的后台 subagent。创建于 11-21，影响多端并行使用场景。
  https://github.com/NousResearch/hermes-agent/pull/158583

---

**数据说明**：本日报所有条目均取自提供的 Hermes Agent 仓库 24 小时快照；未在材料中出现的修复 PR 编号或发布时间，一律未作推断或补充。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-11-30）

## 1. 今日速览

今日无 Issues 更新、无新版本发布；PR 侧有 5 条动态（2 条待合并、3 条已关闭），更新量处于低位。已关闭的 3 条 PR 分别涉及多 PR 合并、WebSocket 认证修复与工具反馈动画边界限制，均为修复性质。两条 OPEN PR 集中在 i18n（巴西葡萄牙语）与 Telegram 反馈/限流修复上。值得注意的是，今日更新的 PR 中有多条创建于数月之前（#1546 创建于 2026-03-14、#2363 创建于 2026-04-05、#3353 创建于 2026-08-31），说明项目存在明显的历史 PR 积压清理行为。整体活跃度评估：**低**，以存量清理为主，无新增用户输入。

## 2. 版本发布

无新版本发布，本节省略。

## 3. 项目进展

今日关闭的 3 条 PR：

- **#1546 [CLOSED] fix: merge PR #1480 #1479 #1478 #1473 #1467**（作者 xuwei-xy）
  合并 5 个开放 PR 中的修复，长期挂起的批量修复得到收敛，属积压清理：[PR #1546](https://github.com/sipeed/picoclaw/pull/1546)
- **#2363 [CLOSED] Fix WebSocket authentication and standardize header casing**（作者 nglmercer，标签 type: bug / domain: channel）
  修复 WebSocket 认证问题并统一 header 大小写，直接关系 channel 域连接可靠性；PR 自述为"大部分 AI 生成、人工验证/修改"：[PR #2363](https://github.com/sipeed/picoclaw/pull/2363)
- **#3353 [CLOSED] [stale] fix(channels): bound tool feedback animations**（作者 linhongyu510）
  为工具反馈动画设置上限，避免生命周期清理缺失时无限编辑 channel 消息；动画在五分钟后停止，与 Telegram typing feedback 的既有寿命上限对齐。该 PR 带 stale 标签：[PR #3353](https://github.com/sipeed/picoclaw/pull/3353)

推进幅度判断：三项均为稳定性/缺陷修复，无新功能落地；结合 #3353 被标 stale 后关闭，今日合并质量需维护者复核。

## 4. 社区热点

- [#3478 [OPEN] fix(i18n): translate device code labels into Brazilian Portuguese](https://github.com/sipeed/picoclaw/pull/3478)（作者 jepharaujo，创建 2026-11-29、更新 2026-11-30）
  在巴西葡萄牙语 Web UI 的 OpenAI 登录流程中统一使用"código do dispositivo"，修复四处部分或完全为英文的动作与对话框标签。反映本地化覆盖存在缺口，非英语用户体验仍有可见英文残留。
- [#3482 [OPEN] fix(telegram): stop orphaned feedback and honor flood cooldowns](https://github.com/sipeed/picoclaw/pull/3482)（作者 alanbulan，创建/更新 2026-11-30）
  阻止已完成轮次的工具反馈动画继续编辑 Telegram 消息，并让独立发送方遵守 Telegram 的 flood-control 截止时间；摘要提及"已完成的定时轮次"出现相关影响。

数据说明：所给数据中 5 条 PR 的评论数均显示为 `undefined`、点赞均为 0，无法据此判定讨论热度；以上为今日仅有的新增/活跃条目。

## 5. Bug 与稳定性

按严重程度排列（依据摘要描述的影响面判断）：

1. **中高 — Telegram 反馈泄漏与限流不遵守**：[PR #3482](https://github.com/sipeed/picoclaw/pull/3482)
   已完成轮次的反馈动画仍持续编辑消息，且独立发送方忽略 Telegram flood-control 期限；可能触发平台限流。**已有 fix PR（OPEN）**。有趣的是 #3353 已尝试为同类动画问题加上边界，说明该问题存在复现或修复不完整的情况。
2. **中 — WebSocket 认证缺陷**：[PR #2363](https://github.com/sipeed/picoclaw/pull/2363)
   认证问题影响 channel 域连接；**已通过关闭的 PR 修复**（需确认是否已合入主线，数据仅标注 CLOSED）。
3. **低 — 工具反馈动画无界**：[PR #3353](https://github.com/sipeed/picoclaw/pull/3353)
   清理缺失时可无限编辑消息；**该 PR 已关闭（stale）**，修复是否以其他形式落地未知。

今日无新开 Issue 报告的 Bug 或崩溃。

## 6. 功能请求与路线图信号

今日无 Issue 形式的功能请求。从 PR 侧可识别的方向信号：

- **国际化（i18n）扩展**：#3478 表明巴西葡萄牙语用户群存在且有本地化诉求，若合入，可推测后续会有更多语言/标签补全类 PR 进入。
- **通道稳定性治理**：#2363（WebSocket 认证 + header 规范化）与 #3482（Telegram 限流）共同指向 channel 层的健壮性正被系统性处理。

无法从所给数据推断哪些将纳入下一版本。

## 7. 用户反馈摘要

所给数据中无 Issues 及评论内容（Issues 共 0 条，PR 评论数为 `undefined`），无法提炼真实用户评论。仅能从 PR 描述间接得到两点使用场景信号：巴西葡萄牙语用户在 OpenAI 登录流程中遇到英文标签；Telegram 用户侧存在定时轮次结束后的消息持续编辑与平台限流问题。

## 8. 待处理积压

- **[#3478](https://github.com/sipeed/picoclaw/pull/3478)** 与 **[#3482](https://github.com/sipeed/picoclaw/pull/3482)**：均为 11-29/11-30 新提交的 OPEN PR，尚处正常待审窗口，建议优先审 #3482（涉及平台限流风险）。
- **历史积压信号**：今日关闭的 #1546（创建于 2026-03-14）、#2363（2026-04-05）、#3353（2026-08-31，标 stale）说明部分 PR 曾长期滞留。建议维护者排查现存 OPEN PR 的等待时长分布，避免修复在积压期间失去适用性——#3353 属同类动画问题而 #3482 仍在报告类似症状，可作为佐证。
- 今日 Issues 通道无任何更新，若持续为零，需确认是过滤器/同步问题还是真实的低反馈量。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 — 2026-11-30

## 1. 今日速览

项目今日高度活跃，但活跃度主要来自依赖维护：过去 24 小时共 24 条 PR 更新（其中 17 条待合并、7 条已合并/关闭），绝大多数为 dependabot 发起的依赖升级；人工提交的变更集中在 agent-runner 的消息可靠性修复上（#4568、#4572 仍待合并）。Issues 侧新增/活跃 4 条且全部未关闭，其中 3 条为当日新开的 Bug，集中在 WhatsApp 通道与更新机制。今日无新版本发布。整体判断：维护节奏正常，但 PR 队列中积压的修复类 PR 值得优先分流。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日已关闭/合并的 PR 共 7 条，内容以依赖维护为主，实质性功能推进有限：

- **#4557 [CLOSED]（glifocat）**：将 `@clack/core` 升至 1.6.0、`@clack/prompts` 升至 1.9.0 合并为一个 PR——原因是 prompts 1.9.0 精确锁定 core 1.6.0，单独升级任一方均不可行。该 PR 同时关闭了 dependabot 的 #4548、#4549，是今日最有实质意义的合并。
  链接: nanocoai/nanoclaw PR #4557
- **#4594 [CLOSED]**：`@anthropic-ai/claude-agent-sdk` 0.3.325 → 0.3.330（agent-runner）。
  链接: nanocoai/nanoclaw PR #4594
- **#4596 [CLOSED]**：`@anthropic-ai/sdk` 1.7.0 → 1.8.0（agent-runner）。
  链接: nanocoai/nanoclaw PR #4596
- **#4597 [CLOSED]**：vitest 5.1.0 → 5.1.1。
  链接: nanocoai/nanoclaw PR #4597
- **#4274 [CLOSED]**：agent-runner-dev 组依赖升级（@types/bun、@types/node）。
  链接: nanocoai/nanoclaw PR #4274

注：同源的后续升级 PR（#4607 `@anthropic-ai/sdk` → 1.9.0、#4608 claude-agent-sdk → 0.3.331）当日新开且仍待合并，形成版本递进链条。人工修复类 PR #4568、#4572 均已于 11-24/11-25 提交、今日仍有更新但尚未合入，是项目可靠性层面尚未落地的实际进展。

## 4. 社区热点

今日数据中所有条目评论数均未显示有效值（Issues 中仅 #2715 有 3 条评论，PR 侧均为 undefined），未见高热度讨论。相对最值得关注的是：

- **Issue #2715（3 条评论，👍 0）**：WhatsApp 入站媒体（图片/文档/音频）无法被 agent 访问，文件落在未挂载的 `DATA_DIR/attachments`，而 agent 收到的 `/workspace/attachments/...` 路径在容器内不存在。该问题自 2026-06-08 创建，今日仍有更新，属于长期未解的跨容器路径一致性问题。
  链接: nanocoai/nanoclaw Issue #2715

诉求分析：评论集中于 WhatsApp 通道的附件投递链路，反映出用户实际场景中依赖 agent 处理用户发送的媒体文件，而 v2 的容器挂载设计破坏了这一链路。

## 5. Bug 与稳定性

按严重程度排列：

1. **【高】#4605 [OPEN] 重试的更新切换可能恢复旧快照并丢失较新数据**（作者 glifocat，当日新建）
   - 对同一次更新执行第二次 `cutover` 时，可能回滚至旧快照。影响 main（dcca092c0，该行自 310f739b4 起未变），同样存在于 #4484 头部（8e6ae21f8）。属数据丢失类问题，且非平台特定。
   - 是否已有 fix PR：所给数据中未见对应 fix PR。
   链接: nanocoai/nanoclaw Issue #4605
2. **【中】#2715 [OPEN] WhatsApp 入站媒体不可达**（长期存在，今日活跃）
   - agent 无法读取入站附件，路径在容器内不存在。
   - 是否已有 fix PR：数据中未见。
   链接: nanocoai/nanoclaw Issue #2715
3. **【中】#4604 [OPEN] Chat SDK 锁定在 4.41.1，缺失至 4.45.0 的上游修复**（当日新建）
   - `channels`（package.json）与 `main`（skill-pins）均固定 `chat` 及 `@ch…` 系列版本，且仍保留一个 Discord 补丁，而 4.42 已自带该修复。涉及版本 ac5d93e1 / main 6b57f87f。
   - 是否已有 fix PR：数据中未见。
   链接: nanocoai/nanoclaw Issue #4604
4. **【低】#4603 [OPEN] WhatsApp 中回复 agent 消息不计为提及**（当日新建）
   - 在 `engage_mode=mention` 的群组里，用户回复 agent 消息不被识别为 mention，影响群聊交互触发。
   - 是否已有 fix PR：数据中未见。
   链接: nanocoai/nanoclaw Issue #4603

另有两项已有修复 PR、尚未合入的稳定性改进：
- **PR #4568 [OPEN]**：chat 轮次结束时无回答且未发送任何内容，现改为给予一次 nudge，而不是静默 "done"（`processQuery` 中空结果会跳过投递检查与 wrapper）。
  链接: nanocoai/nanoclaw PR #4568
- **PR #4572 [OPEN]**：修复空闲容器被停止的瞬间到达的消息被静默丢失的问题（写消息时会 reconcile session）。
  链接: nanocoai/nanoclaw PR #4572

## 6. 功能请求与路线图信号

今日数据中无明确的新功能请求 Issue，信号主要来自修复类 PR 与依赖线索：

- **消息可靠性强化**：#4568（空回答 nudge）与 #4572（空闲停容器丢消息）均为 core-team 提交、带 `follows-guidelines` 与 `PR: Fix` 标签，涉及 `area/agent-runner`、`area/core`，属高优先级候选，具备纳入下一版本的较强信号。
- **WhatsApp 交互语义完善**：#4603（回复视为 mention）若被采纳，将与 #2715（附件投递）共同补齐 WhatsApp 通道体验。
- **依赖现代化**：Issue #4604 解除 Chat SDK 版本锁定、去掉冗余 Discord 补丁，可能带来通道层行为变化，需配合回归验证。

## 7. 用户反馈摘要

- **痛点：媒体处理链路断裂**（#2715）——用户依赖 agent 读取 WhatsApp 中的图片/文档/音频，但 v2 容器挂载配置导致文件不可达，属"功能存在但用不了"的典型不满。
- **痛点：更新机制的数据安全顾虑**（#4605）——用户对重复 `cutover` 可能导致快照回滚、丢失新数据表示担忧，说明更新流程的可重入性受到实际检验。
- **痛点：群聊触发逻辑不符合直觉**（#4603）——在 mention 模式群组中，回复 agent 消息这一自然行为未被识别，降低交互流畅度。
- **满意度/认可信号**：多条依赖升级 PR 由 dependabot 与 core-team 持续推动并被合并，显示维护活跃；#4557 中维护者主动解释"两个包必须一起升"的原因，体现了对依赖兼容性的审慎态度。

## 8. 待处理积压

- **Issue #2715**（创建于 2026-06-08，今日仍在更新，3 条评论）：WhatsApp 入站媒体不可达，已持续约半年，建议给出明确的修复排期或 workaround 说明。
  链接: nanocoai/nanoclaw Issue #2715
- **PR #4568**（创建于 2026-11-24，今日更新）：空回答 nudge 修复，core-team 出品，待合并已 6 天。
  链接: nanocoai/nanoclaw PR #4568
- **PR #4572**（创建于 2026-11-25，今日更新）：空闲容器停止时丢失消息的修复，同样待合并。
  链接: nanocoai/nanoclaw PR #4572
- **PR 队列整体**：17 条待合并 PR 中绝大多数为 dependabot 依赖升级（如 #4599 eslint 9.39.4 → 10.15.0 为主版本跃升，需重点关注），建议批量分流，避免修复类 PR 被依赖噪音淹没。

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

# LobsterAI 项目日报 · 2026-11-30

## 1. 今日速览

今天项目的活动几乎全部集中在发布收尾上：12 条 PR 更新中有 11 条关闭、1 条保持待合并，并且关闭的 11 条里绝大多数是 `release/2026.11.30` 的批量合并与 cherry-pick；唯一的开放 PR 是一条自 10 月底起标记为 `stale` 的计算机使用修复。随着版本 2026.11.30 发布，DSH 引擎相关工作集中合入主干。Issues 侧仅 1 条活跃，社区讨论热度偏低。整体活跃度高，但结构上呈现“维护者单方面集中推进、社区参与薄弱”的特征。

## 2. 版本发布

**LobsterAI 2026.11.30**（对应 PR #3253，`release/2026.11.30` → `main`，10 PRs / 21 commits，无合并冲突）

本次发布以 **DeepSeek Harness (DSH)** 引擎为基础，官方说明涵盖：
- 更深入的插件生态兼容性
- 原生二进制附件处理
- 具备容错能力的上下文溢出压缩（resilient context-overflow compaction）
- 实时会话遥测（live session telemetry）
- IM 渠道在流式回复和原生文件传输上的完整对齐

**破坏性变更 / 迁移注意事项**：数据源未披露明确的破坏性变更声明或迁移步骤。可识别的潜在迁移点包括：DSH 取代 OpenClaw 相关路径（分支名为 `feat/migrate-openclaw-to-dsh`）、插件生态兼容性调整，以及 IM 附件与上下文窗口行为的变更；建议升级前关注下方“项目进展”中相关 PR 的兼容性说明。发布说明正文在数据源中被截断，完整变更清单需以 GitHub Release 页面为准。

## 3. 项目进展

今日合入以发布集成和缺陷回补为主，核心推进如下：

- **发布集成**：#3253 将 release 分支 10 个 PR / 21 个提交并入 `main`，是今日所有进展的载体。
- **插件与外部会话同步**：新增插件生态兼容性与外部会话同步（#3242，引用自 #3253 摘要）。
- **IM 渠道流式回复对齐**：#3251 让飞书通过 CardKit 增量更新同一张卡片，钉钉/企微/POPO 使用各自的卡片或完成块，QQ 仅在显式开启流式的私聊启用，微信保持发送最终回复；同时保留飞书富文本与引用消息的说明、文件列表及中文文件名。
- **IM 原生文件传输**：#3250 为 QQ、企业微信、POPO、Telegram、Discord 打通原生附件收发，出站按会话工作区校验真实路径，单文件上限 15 MiB，失败会反馈给会话或定时任务。
- **飞书流式反馈、微信多账号与 IM 文件接收**：#3246（及 cherry-pick #3249）恢复微信全部已登录账号的独立轮询与上下文路由，钉钉与飞书可接收普通及引用文件并存入会话工作区。
- **上下文窗口与溢出压缩**：#3244 统一 `model-bridge`、pre-step compaction、溢出恢复、手动 `/compact` 与 UI 进度报告中的有效上下文窗口，使滑杆覆盖（如 1M）与自定义模型窗口变更实时生效。
- **Cowork 会话体验**：#3247 新增 `SessionContextPopover` / `SessionContextIcon`，展示 agent 信息、工作区路径（复制/打开）与会话性能指标，并提供悬浮性能胶囊开关；#3252 修复图片历史保留与弹窗点击热区。
- **主 Agent 设置说明**：#3248（cherry-pick #3245）澄清主 Agent 自动继承全部全局启用的技能与 MCP 连接器，并新增管理快捷入口。

整体看，项目今日在 DSH 迁移后的 **IM 渠道一致性**和**上下文管理健壮性**两个方向上迈出了实质性一步，但这些进展以批量合并方式落地，单个修复的独立评审信息在数据中不可见。

## 4. 社区热点

今日社区侧高度冷清，缺乏真正意义上的热点：

- **#3044 [OPEN] 龙虾客户端--实验功能---dsh工作台---会封号？**（2 条评论，👍 0）— https://github.com/netease-youdao/LobsterAI/issues/3044
  唯一有评论的条目，创建于 2026-11-11，今日被更新。标题直指“DSH 工作台实验功能是否会导致账号封禁”，反映用户对新引擎实验特性存在明确的**账号安全顾虑**。诉求集中在风险透明度与官方说明，而非功能本身。
- 其余 PR 评论数均未披露（`undefined`），无点赞，无社区反应数据可分析。

**判断**：今日讨论热度主要由维护者的发布流水线驱动，而非用户参与；对一款涉及多 IM 平台账号的客户端而言，这类安全类疑问的低响应度值得警惕。

## 5. Bug 与稳定性

按严重程度排列（均为已由 PR 修复/关闭项）：

| 严重度 | 问题 | 状态 |
|---|---|---|
| 中高 | 上下文窗口不一致导致溢出压缩与 `/compact` 行为偏差（#3244） | 已有 fix PR，已关闭 |
| 中 | IM 渠道流式回复与旧版行为不一致（#3251）、原生文件传输缺失（#3250）、飞书流式反馈与微信多账号丢失（#3246 / #3249） | 已有 fix PR，已关闭 |
| 中 | 弹窗关闭按钮点击热区被窗口拖拽区吞掉（#3252） | 已有 fix PR，已关闭 |
| 中 | 纯文本模型上传图片时的提示缺失、DSH 历史中图片无法按模型能力路由（#3252） | 已有 fix PR，已关闭 |
| 低 | Windows 计算机使用场景下同一可执行文件以路径与 `process:<path>` 形式传入时需重复授权（#2947，关联 #2895） | **仍 OPEN，自 2026-10-27 起标记 stale** |

**结论**：今日无新增崩溃或回归报告；已识别缺陷均有对应修复并随版本发布。唯一未闭合的是 #2947 的授权复用问题，属体验性缺陷而非崩溃。

## 6. 功能请求与路线图信号

数据源中**没有用户直接提出的功能请求型 Issue**。可识别的路线图信号主要来自本次发布与合入的 PR：

- **会话可观测性**（#3247 的会话上下文弹窗与实时遥测胶囊）与发布说明中的 “live session telemetry” 一致，信号明确，已在 2026.11.30 落地。
- **插件生态兼容与外部会话同步**（#3242）延续 DSH 迁移主线，后续版本大概率继续深化。
- **IM 渠道能力对齐**（流式 + 原生附件 + 引用文件）已覆盖飞书、钉钉、企微、POPO、QQ、微信、Telegram、Discord；下一步可能补齐各平台尚未统一的流式与附件能力（如微信仍仅发送最终回复）。
- **主 Agent 技能继承的 UX 澄清**（#3245/#3248）暗示“全局技能与 MCP 连接器继承”是既定设计，后续可能围绕其可见性与可控性迭代。

**判断**：以上均属维护者主导的既定方向，缺乏用户输入支撑，无法据此可靠预测用户需求驱动的功能入版。

## 7. 用户反馈摘要

可用反馈极为有限，仅 #3044 具备评论（2 条，内容未在数据源中给出），因此只能提炼以下可确认信息：

- **痛点/顾虑**：用户对 DSH 工作台这一“实验功能”是否触发账号封禁存在疑问，涉及客户端在第三方 IM 平台上的合规与风控风险，属于潜在的高影响使用场景（多账号、自动化回复）。
- **满意/不满意**：数据源未提供任何具体的满意或不满表述，不宜推断。
- **使用场景线索**：从今日 PR 覆盖面可间接看出，典型场景为在飞书/钉钉/企微/POPO/QQ/微信/Telegram/Discord 上进行流式对话、文件互传与定时任务产出投递。

## 8. 待处理积压

- **#2947 [OPEN] [stale] fix(computer-use): reuse approvals for Windows process paths** — https://github.com/netease-youdao/LobsterAI/pull/2947
  自 2026-10-27 创建，今日仍为唯一待合并 PR，已带 `stale` 标记，关联 #2895。若长期搁置，Windows 计算机使用场景的重复授权摩擦将持续存在。
- **#3044 [OPEN] dsh 工作台是否会封号** — https://github.com/netease-youdao/LobsterAI/issues/3044
  创建近三周、仅 2 条评论且无官方结论可见，涉及账号安全预期，建议维护者给出明确风险说明而非任其沉淀。
- **#2668 [CLOSED] [stale] bump @sinclair/typebox 0.34.49 → 0.34.52** — 依赖升级被以 stale 关闭，说明 dependabot 积压清理机制在运作，但也意味着该依赖升级未落地，后续需重新触发。

**维护者提示**：今日 11/12 的 PR 由单一贡献者（btc69m979y-dotcom）与发布负责人推动，评审集中度较高；建议对 IM 渠道相关批量 cherry-pick 保持独立验证记录，并优先消化 #2947 与 #3044 两项长期项。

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

# CoPaw 项目动态日报（2026-11-30）

> 说明：以下内容仅基于所提供的数据快照整理；数据中 Issue/PR 标题与摘要出现的项目/仓库名称（如 QwenPaw）按原文保留，未做推断或改写。评论数未提供的 PR 记为「评论数未披露」。

## 1. 今日速览

过去 24 小时 CoPaw 保持高强度迭代：37 条 Issue 更新（新开/活跃 23、关闭 14），50 条 PR 更新（待合并 33、合并/关闭 17），但**无新版本发布**。关闭侧集中在 Console 长会话性能与渲染问题（虚拟滚动、表格溢出、iOS WebKit 卡死），说明一批长期性能议题得到收口。新增/活跃侧仍以稳定性为主：QQ/飞书通道重连失效、流式渲染卡顿、模型列表加载失败等用户可见故障构成今日压力点。整体健康度评估：**活跃度高、合并吞吐良好，但通道可靠性与 Console 前端性能是当前主要风险面**。

## 2. 版本发布

今日无新版本发布，数据中 Releases 为空，本节省略。

## 3. 项目进展

今日合并/关闭的 PR 与 Issue 主要推进了以下方向：

- **Console 长会话性能与渲染（集中收口）**
  - #3915 虚拟滚动/分页渲染需求关闭：<https://github.com/agentscope-ai/QwenPaw/issues/3915>
  - #3923 Chat API 无分页 + 无虚拟滚动导致 1GB+ Chrome 内存占用关闭：<https://github.com/agentscope-ai/QwenPaw/issues/3923>
  - #8845 Markdown 表格溢出气泡且无法横向滚动关闭：<https://github.com/agentscope-ai/QwenPaw/issues/8845>
  - #8852 iOS WebKit 长会话冻结（UserMessageAnchors 布局抖动 + column-reverse 列表中的 content-visibility:auto）关闭：<https://github.com/agentscope-ai/QwenPaw/issues/8852>
- **运行时与任务状态正确性**
  - #7991 TaskTracker `_runs` 僵尸条目导致 running_task_count 虚高、与 /api/chats 不一致关闭：<https://github.com/agentscope-ai/QwenPaw/issues/7991>
  - #7410 异步生成器关闭时保留部分状态（GeneratorExit 路径）关闭：<https://github.com/agentscope-ai/QwenPaw/issues/7410>
- **文件编辑正确性**
  - #8414 `edit_file` 定向编辑时把所有 CRLF 归一化为 LF 关闭：<https://github.com/agentscope-ai/QwenPaw/issues/8414>
- **调度与流式输出**
  - #8980 定时任务勾选 stream 模式后仍非流式展示关闭：<https://github.com/agentscope-ai/QwenPaw/issues/8980>
- **通道与扩展**
  - #2994 工作区热重载时保留通道（避免 WhatsApp/Signal/Telegram 连接被销毁）关闭：<https://github.com/agentscope-ai/QwenPaw/pull/2994>
  - #8922 新增 Antigravity CLI (ACP) harness 插件关闭：<https://github.com/agentscope-ai/QwenPaw/pull/8922>
  - #8947 之外的通道类历史 PR 大批关闭（WhatsApp/Signal 系列：#2946、#2962、#3498、#3508，#4444 xAI OAuth + Grok provider）：<https://github.com/agentscope-ai/QwenPaw/pull/3498>、<https://github.com/agentscope-ai/QwenPaw/pull/3508>、<https://github.com/agentscope-ai/QwenPaw/pull/4444>

**推进幅度判断**：今日进展以「清欠账」为主——关闭了 4 月起积累的 Console 性能议题和多条通道历史 PR，项目在可维护性与前端体验上实质性前进；但核心新能力（本地模型引擎、官方 Console 嵌入）仍在待合并队列中，尚未落地。

## 4. 社区热点

按评论数排序的讨论焦点：

| 排名 | 条目 | 评论 | 链接 |
|---|---|---|---|
| 1 | #8134 聊天记录与大模型上下文窗口关联（数据丢失） | 11 | <https://github.com/agentscope-ai/QwenPaw/issues/8134> |
| 2 | #8845 Console Markdown 表格溢出 | 6 | <https://github.com/agentscope-ai/QwenPaw/issues/8845> |
| 3 | #7991 TaskTracker 僵尸条目致运行任务数虚高 | 5 | <https://github.com/agentscope-ai/QwenPaw/issues/7991> |
| 4 | #8852 iOS WebKit 长会话冻结 | 4 | <https://github.com/agentscope-ai/QwenPaw/issues/8852> |
| 5 | #8956 Creator App 测试自 #8785 起在 main 上变红（恢复预算导致额外 provider 调用） | 4 | <https://github.com/agentscope-ai/QwenPaw/issues/8956> |
| 6 | #3915 Console 虚拟滚动（👍1） | 4 | <https://github.com/agentscope-ai/QwenPaw/issues/3915> |

**背后诉求分析**：
- **#8134（11 条评论，热度最高）** 反映用户对「聊天记录说没就没」的强烈不安，问题直指历史记录与大模型上下文窗口的耦合设计，属于信任层面的核心痛点，虽已关闭但值得回访确认修复方案。
- **#8956** 指出 #8785（2026-11-26 合并）引入的共享恢复预算在重试被不同异常对象再次拒绝时会多消耗预算、重复执行终态强制步骤，导致 Creator App 测试在 main 上变红——这是合并后引入的 CI 回归，需优先排查。
- **#8959 企业版 Platform-Worker 技术评审（👍1，3 条评论）** 提出基于 QwenPaw 的企业版实现，希望讨论哪些改动可上游贡献、是否需要通用扩展接口：<https://github.com/agentscope-ai/QwenPaw/issues/8959>。这是潜在的上游生态信号。
- **#8947 WebRouter 作为 web_search provider（👍0）**：<https://github.com/agentscope-ai/QwenPaw/issues/8947>，外部开源库维护者主动对接，属低成本的生态扩展机会。

## 5. Bug 与稳定性

按严重程度排列（基于用户可见影响）：

**严重（通道/数据面中断）**
1. **#8991 飞书通道在服务端轮换长连接后彻底失联**：14 分钟无重连，所有回复报 `CHANNEL_NOT_CONNECTED`；主进程与 console 通道、agent 执行均正常。今日新开，**暂无 fix PR 记录**。<https://github.com/agentscope-ai/QwenPaw/issues/8991>
2. **#8962 QQ 通道重连 supervisor 在 websocket 清理错误后永久退出**，worker 处于 ready 但断连；摘要称已在 **PR #8963** 中实现仅限 QQ 插件的最小重连与清理修复。<https://github.com/agentscope-ai/QwenPaw/issues/8962>
3. **#8971 模型列表加载失败**（Desktop 2.3.0-post1，会话页与设置页均无法加载模型，历史配置模型也找不到）：<https://github.com/agentscope-ai/QwenPaw/issues/8971>
4. **#8134 聊天记录丢失**（关联上下文窗口，已关闭）：<https://github.com/agentscope-ai/QwenPaw/issues/8134>

**高（Console 前端卡顿）**
5. **#8977 流式输出期间 Console 冻结数十秒**：`@agentscope-ai/chat` 中别名闭包在每次消息更新时从头重算；版本 v2.3.0.post1 / @agentscope-ai/chat 1.2.0-beta.1792133067831。<https://github.com/agentscope-ai/QwenPaw/issues/8977>
6. **#8844 消息列表不可键盘聚焦**，方向键/PageUp/PageDown 均无法滚动会话，属无障碍缺陷：<https://github.com/agentscope-ai/QwenPaw/issues/8844>

**中（回归/一致性问题）**
7. **#8956 main 分支 Creator App 测试变红**（#8785 引入），属 CI 回归：<https://github.com/agentscope-ai/QwenPaw/issues/8956>
8. **#5767 Console 会话/消息层受限于 SDK「单会话 pull」模型**，阻塞多 Agent/多工作空间演进（架构类，已关闭）：<https://github.com/agentscope-ai/QwenPaw/issues/5767>

**已关闭（今日修复确认）**：#8845、#8852、#7991、#8414、#8980、#7410。

**稳定性观察**：通道类故障（#8991 飞书、#8962 QQ）呈「同一模式反复出现」——长连接轮换/清理异常后的重连健壮性不足，且 #8962 的修复仅限 QQ，飞书侧尚无对应补丁，建议按通道类型系统性加固。

## 6. 功能请求与路线图信号

- **本地模型运行时（最可能纳入下一版本）**：三条 PR 串联为同一特性，按合并顺序为 #8649（llama.cpp GPU 控制 + 运行时自动更新，合入 main 优先）→ #8647（托管 MLX 引擎 + 自动更新）→ #8648（Console 本地引擎/GPU/自动更新控制，依赖前两者）。
  - <https://github.com/agentscope-ai/QwenPaw/pull/8649>
  - <https://github.com/agentscope-ai/QwenPaw/pull/8647>
  - <https://github.com/agentscope-ai/QwenPaw/pull/8648>
  - 状态：均 OPEN、待合并，自 2026-11-09 起持续更新，体量较大（L/XL/XXL）。判断：**已具备落地形态，是下一版本最明确的候选能力**。
- **QwenPaw-Data 2.0.0 集成与官方 Console 嵌入**：#8924（size/XXXL，OPEN），迁移至协调发布包线并固定多个 `qwenpaw-data-*` 依赖。<https://github.com/agentscope-ai/QwenPaw/pull/8924>
- **web_search 新增 provider**：#8947 WebRouter（Apache 2.0，统一多搜索 API 接口），目标是成为第四个 `web_search` provider。<https://github.com/agentscope-ai/QwenPaw/issues/8947>
- **桌面端 Linux 支持**：#5668 请求新增 Linux AppImage（x86_64）构建，指出当前仅有 macOS `.zip` 与 Windows `.exe`，底层 Tauri 原生支持；已关闭，是否为「已实现」或「不采纳」数据未说明，建议核实。<https://github.com/agentscope-ai/QwenPaw/issues/5668>
- **Office 技能同步**：#8478 将内置 DOCX/PPTX/XLSX 技能同步至 Anthropic 2026 年 7 月更新并保留 QwenPaw 特有适配；已关闭。<https://github.com/agentscope-ai/QwenPaw/issues/8478>
- **企业版扩展接口**：#8959 请求评审 Platform-Worker 实现并讨论通用扩展接口，代码开放需走内部流程，短期难进路线图，但会影响插件/扩展 API 设计方向。<https://github.com/agentscope-ai/QwenPaw/issues/8959>

## 7. 用户反馈摘要

- **数据安全感不足**：最高热度 Issue #8134 以「聊天记录说没就没了！！」开头，情绪强烈；痛点在于会话历史的保留策略与模型上下文窗口绑定的方式不透明。
- **长会话可用性是普遍抱怨**：#3923 报告长聊天下 Chrome 内存 1GB+；#3915 描述全量 DOM 渲染导致「严重卡顿」；#8852 在 iOS Safari 上长会话冻结；#8977 流式输出时冻结数十秒。用户群体覆盖 Windows 11 + Chrome 与 iOS WebKit 两类环境。
- **升级后配置丢失的挫败感**：#8971 用户反馈升级至 Desktop 2.3.0-post1 后模型无法加载，且「以前设置的模型也找不到」。
- **期望与现实不符**：#8980 用户预期定时任务勾选 stream 模式后应像 Console 聊天一样实时看到工具调用、思考过程与输入输出，实际是任务完成后一次性展示。
- **对既有改进的正面反馈**：多个性能/可用性 Issue 获 👍（#3915、#5767、#5668 各 1），说明虚拟滚动、多 Agent 演进、Linux 桌面为社区明确期待。
- **外部生态主动靠拢**：#8947（WebRouter 维护者）与 #8959（企业版团队）均表达与上游合作的意愿，是正向信号。

## 8. 待处理积压

**长期未响应的 Issue**
- **#3915**（创建 2026-04-28，今日关闭，但历经约 7 个月）：<https://github.com/agentscope-ai/QwenPaw/issues/3915>
- **#3923**（创建 2026-04-28，今日关闭，约 7 个月）：<https://github.com/agentscope-ai/QwenPaw/issues/3923>
- **#5767**（创建 2026-07-03，今日关闭，约 5 个月）：<https://github.com/agentscope-ai/QwenPaw/issues/5767>
- **#5668**（创建 2026-06-30，今日关闭，约 5 个月）：<https://github.com/agentscope-ai/QwenPaw/issues/5668>
- **#7410**（创建 2026-08-30，今日关闭，约 3 个月）：<https://github.com/agentscope-ai/QwenPaw/issues/7410>

> 以上虽已关闭，但反映「从报告到关闭的平均周期偏长（3–7 个月）」，建议维护者复盘分诊与优先级机制。

**待合并的长期 PR**
- **#7828「Dev my fix」**（first-time-contributor，size/XXXL，创建 2026-09-17，OPEN 至今约 2.5 个月），摘要仍为模板占位内容，缺少变更说明，难以评审，**建议要求作者补充描述或关闭**：<https://github.com/agentscope-ai/QwenPaw/pull/7828>
- **#8649 / #8647 / #8648 本地模型三件套**（2026-11-09 起 OPEN，体量大、强顺序依赖），建议尽快给出评审排期与合并路径：<https://github.com/agentscope-ai/QwenPaw/pull/8649>
- **#8924 QwenPaw-Data 2.0.0 集成**（2026-11-25 起 OPEN，size/XXXL）：<https://github.com/agentscope-ai/QwenPaw/pull/8924>
- **#8959 企业版技术评审**（👍1，等待维护团队回应）：<https://github.com/agentscope-ai/QwenPaw/pull/8959>（原文为 Issue，链接：<https://github.com/agentscope-ai/QwenPaw/issues/8959>）

**需跟进的新增高风险项**
- **#8991 飞书通道失联**（今日新开，无 fix PR）与 **#8962 QQ 通道重连**（修复仅限 QQ），建议优先补齐飞书侧重连健壮性：<https://github.com/agentscope-ai/QwenPaw/issues/8991>、<https://github.com/agentscope-ai/QwenPaw/issues/8962>
- **#8956 main 测试变红**（#8785 引入的回归），影响主分支绿色状态，建议优先处理：<https://github.com/agentscope-ai/QwenPaw/issues/8956>

---

*数据说明：PR 评论数在数据源中未披露，故社区热点排序仅基于 Issue；「👍」与评论数按原始快照引用。*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报（2026-11-30）

## 1. 今日速览

ZeroClaw 今日处于**高活跃、低合并**状态：过去 24 小时 Issues 更新 50 条（新开/活跃 33、关闭 17），PR 更新 50 条（待合并 47、合并/关闭 3），无新版本发布。社区侧讨论集中在 `delegate` 工具参数静默丢弃、Lucid 记忆后端退役、渠道溯源安全链路与 v1.0.0 路线图四条主线。PR 队列积压明显（待合并占比约 94%），显示评审产能是当前主要瓶颈而非贡献量。已关闭的 Issue 以 P1/P2 级 bug 修复收尾为主，如 WebP 解码边界、OpenAI STT 凭据读取、cron 更新丢字段等，稳定性议题在持续推进。

## 2. 版本发布

无新版本发布。

（补充信号：Issue #9644 明确将 Lucid 记忆后端退役定位于 **v0.9.1**，对应 PR #12521 已带 `release:v0.9.1` 相关标记；PR #12511 亦带 `release:v0.9.1` 标签。下一版本的改动范围正在成形。）

## 3. 项目进展

今日合并/关闭的 PR 共 3 条：

- **PR #12440（已关闭）** `feat(plugins): add host-mediated agent wake dispatch (dispatch.wake)` — 引入 `dispatch.wake(target-agent, prompt)` WIT 接口，属插件体系（plugins-wit-v0-dispatch）的宿主中介唤醒能力，规模 XL。链接：zeroclaw-labs/zeroclaw PR #12440
- **PR #12786（已关闭）** `fix(memory): forward ScannedMemory::store_with_options_and_agent 并验证 SQLite/Postgres 删除一致性` — 保持 `Memory::forget(key)` 的跨 agent 管理语义，agent 级删除走 `forget_for_agent`，修复 PostgreSQL/SQLite 行为对齐。链接：zeroclaw-labs/zeroclaw PR #12786
- **PR #12843（已关闭）** `fix(zerorelay): wait for the enrollment POST in the stop test` — 测试稳定性修复，改为等待 mock 的 `/enroll` POST 启动，而非计数事件循环轮次（旧写法可能在 WebCrypto 生成密钥时提前结束）。链接：zeroclaw-labs/zeroclaw PR #12843

同步关闭的重要 Issue（17 条中的代表性项，见第 5 节）：#9883、#7899、#12228、#12072、#12662、#12211、#12774。

整体推进评估：今日推进以**记忆后端一致性与插件接口**为主，属底层能力夯实；3/50 的 PR 处理率意味着功能面向前迈进的幅度有限，评审吞吐是当前约束。

## 4. 社区热点

| 排名 | 条目 | 评论 | 核心诉求 |
|---|---|---|---|
| 1 | **#12666** `delegate` 接受未知参数并静默丢弃 | 7 | 工具 schema 声明为封闭集合，传入额外参数应报错而非静默忽略——可观测性与可调试性诉求。链接：zeroclaw-labs/zeroclaw Issue #12666 |
| 2 | **#9644** v0.9.1 退役 Lucid 记忆后端 | 5 | 移除 Lucid（包装 SQLite 且每次存取额外跑外部调用），配置迁移至 SQLite；`risk:high`，用户需关注迁移路径。链接：zeroclaw-labs/zeroclaw Issue #9644 |
| 3 | **#10891** 渠道溯源贯穿运行时准入与转向 | 4 | 作为 #6971/#8583 的首个实现切片，要求模型可见消息携带可信来源，属安全域架构级改造。链接：zeroclaw-labs/zeroclaw Issue #10891 |
| 4 | **#12712** Roadmap to v1.0.0 追踪帖 | 4（👍1） | 以发布顺序、目标日期和版本用途取代 FND-001 §6 的旧版本规划，是观察下一阶段优先级的权威入口。链接：zeroclaw-labs/zeroclaw Issue #12712 |
| 5 | **#9770** `cron update` 静默丢弃声明式任务字段 | 4 | 六列（`command`、`name`、`expression`/`schedule`、`session_target`、`allowed_tools`、`uses_memory`）变更被丢弃，属 P1 数据一致性问题。链接：zeroclaw-labs/zeroclaw Issue #9770 |

反馈最多者：**#12712 路线图**（👍1），也是唯一获得正反馈的条目，说明社区最关心的是"接下来发布什么、什么时候发布"。

## 5. Bug 与稳定性

**S1 - workflow blocked**
- **#12477（OPEN）** `[cost.enforcement] mode` 被解析但运行时无人读取，即使默认 `"warn"` 模式也会在超预算时中断回合。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12477
- **#12774（CLOSED）** OpenRouter 丢弃 tool-result 的图片附件（`convert_messages` 只读 `"content"` 字符串）。今日已关闭。链接：zeroclaw-labs/zeroclaw Issue #12774

**S2 - degraded behavior**
- **#7899（CLOSED）** OpenAI STT provider 忽略环境变量凭据，仅读 `[transcription.openai].api_key`，缺失即报错。已关闭。链接：zeroclaw-labs/zeroclaw Issue #7899
- **#12228（CLOSED）** `cron update --agent` 校验通过并打印成功，但从不真正改派 agent。已关闭。链接：zeroclaw-labs/zeroclaw Issue #12228
- **#12072（CLOSED）** OpenAI Codex 流式解码失败后回退为非流式重试，而默认 ChatGPT 端点必然拒绝该请求。已关闭。链接：zeroclaw-labs/zeroclaw Issue #12072
- **#12211（CLOSED）** 经 `delegate` 抵达的 agent 不加载 `TOOLS.md`（委派提示使用自有文件列表而非 `PERSONALITY_FILES`）。已关闭。链接：zeroclaw-labs/zeroclaw Issue #12211
- **#10869（OPEN）** ZeroCode 专用工具输入被重复整体 JSON 解析（`default_tool_disclosure`），性能退化。链接：zeroclaw-labs/zeroclaw Issue #10869

**P1 安全/数据一致性（OPEN）**
- **#9883（CLOSED）** 入站 WebP 转换在共享图像校验器之前无界解码——已关闭，安全面收口。链接：zeroclaw-labs/zeroclaw Issue #9883
- **#9770（OPEN）** 见第 4 节。链接：zeroclaw-labs/zeroclaw Issue #9770
- **#9492（OPEN）** `auth refresh` 在外部客户端轮换共享 OpenAI-Codex refresh token 后死锁（token 单次使用且轮换）。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #9492

**S3 - minor**
- **#12666（OPEN）** 见第 4 节。链接：zeroclaw-labs/zeroclaw Issue #12666
- **#11675（OPEN）** ACP 会话在替换裁剪后的 transcript 时重写所有 `acp_messages`/`acp_tool_calls` 行的 `created_at`；当前 master 无代码读取这些列，无可见症状，但存储值已错。链接：zeroclaw-labs/zeroclaw Issue #11675
- **#12568（OPEN）** 仪表盘 Cost Overview 条形图按最大值缩放，Monthly 条恒为满格。链接：zeroclaw-labs/zeroclaw Issue #12568

## 6. 功能请求与路线图信号

- **记忆后端演进**：Issue #9644（退役 Lucid）已有对应 PR #12521（`feat(memory)!`，带破坏性变更标记，XL，`risk:high`）；另有 **PR #12807** 新增可选 MariaDB/MySQL 记忆后端（含关键字召回、agent UUID 隔离）。方向清晰：**收敛后端数量、增加可选外部后端**，预计进入 v0.9.1 窗口。
- **渠道能力**：**PR #12316**（SimpleX 消息、语音便签、加密通话）仍为 Draft，Rust 迁移进行中；渠道层扩张属中期能力。
- **安全模型**：Issue #12001 提出 **MITM 出站代理**以约束 agent 可访问范围并向 agent 隐藏密钥，触发条件为"security: 新安全层或安全模型实质变更"，属 RFC 阶段。Issue #10891（渠道溯源）已有明确上游依赖链。
- **工具执行安全**：**PR #12744** 允许 skill 以 `argv` 数组直接传字面量给可执行文件（不经 shell），与 #12625 相关，安全收益明确。
- **Goal 执行生命周期**：**PR #11881**（Goal V1 proposal 4/12）仍为 Draft，独立评审通过但带 advisories，属长线提案。
- **被清理的需求**：Issue #12662（移除 `zeroclaw-hardware` 中二进制从不加载的 Raspberry Pi LED 工具）已关闭，说明项目在主动削减死代码而非扩张硬件面。
- **网关交互**：Issue #7776（gateway WS 通道支持自由形式 `ask_user`）标记 `status:parking-lot`，短期不推进。

## 7. 用户反馈摘要

- **静默失败是最高频痛点**：`delegate` 丢弃未知参数（#12666）、`cron update` 丢弃六列字段（#9770）、`cron update --agent` 打印成功但不生效（#12228）、`cost.enforcement.mode` 被忽略（#12477）——四个独立缺陷指向同一模式：**CLI/工具层"接受即成功"的假象**。用户期望封闭 schema 严格校验与显式报错。
- **多客户端共存场景**：Issue #9492 反映开发者同时在多个工具中使用同一 OpenAI 账号，token 轮换导致 ZeroClaw 登录态失效，这是真实的多环境工作流痛点。
- **委派语义不清**：Issue #12211 显示用户依赖 `delegate` 构造子 agent 的完整人格上下文（含 `TOOLS.md`），委派路径与主路径的提示构建不一致会直接造成行为差异。
- **成本可见性被重视**：Issue #12568 与 #12477 均围绕成本功能，说明用户已在真实预算管理场景中使用计费/预算能力，对展示准确性与模式语义敏感。
- **部署标准化需求**：PR #12807 的动机写明"面向已标准化于 MariaDB 的部署"，反映企业侧对非 SQLite 后端的实际需求。

## 8. 待处理积压

以下为创建时间较早、至今仍未关闭的重要条目，建议维护者优先关注：

| 条目 | 创建 | 状态 | 说明 |
|---|---|---|---|
| **Issue #7776** 网关 WS 支持自由形式 `ask_user` | 2026-06-16 | `status:parking-lot` | 已搁置近半年，6 月至今仅 2 条评论。链接：zeroclaw-labs/zeroclaw Issue #7776 |
| **Issue #9492** `auth refresh` 因外部轮换 token 死锁 | 2026-07-28 | P1、`risk:high` | 四个月未解，无 fix PR，直接影响登录可用性。链接：zeroclaw-labs/zeroclaw Issue #9492 |
| **Issue #9644** 退役 Lucid 记忆后端 | 2026-08-01 | `in-progress`、`risk:high` | 已挂四个月，PR #12521 已就绪待评审。链接：zeroclaw-labs/zeroclaw Issue #9644 |
| **Issue #9770** `cron update` 丢弃声明式字段 | 2026-08-05 | P1、`status:accepted` | 四个月未解，数据一致性风险。链接：zeroclaw-labs/zeroclaw Issue #9770 |
| **PR #11881** Goal 执行生命周期 [4/12] | 2026-10-19 | Draft、`needs-author-action` | 提案系列中的一环，长期 Draft 可能拖慢 goal-mode 整体进度。链接：zeroclaw-labs/zeroclaw PR #11881 |
| **PR #12511** cron 调度器轮询被慢任务阻塞 | 2026-11-17 | `needs-author-action`、`release:v0.9.1` | 属下一版本计划内修复，需作者回补。链接：zeroclaw-labs/zeroclaw PR #12511 |

**维护者提示**：待合并 PR 达 47 条，其中多条为 `size:XL` + `risk:high`（如 #12807、#12744、#11881、#12521、#12316），评审负载集中；建议按 v0.9.1 范围先清理带版本标签的条目，并对四个月以上的 P1 条目（#9492、#9770）给出明确排期信号。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*