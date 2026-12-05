# OpenClaw 生态日报 2026-12-05

> Issues: 493 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-05 14:11 UTC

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

# OpenClaw 项目日报 · 2026-12-05

## 1. 今日速览

项目今日处于高活跃状态：24 小时内 Issues 更新 493 条（新开/活跃 250、关闭 243），PR 更新 500 条（待合并 223、已合并/关闭 277），合并/关闭量与新增量基本持平，说明维护吞吐能够跟上社区流量。同时发布 1 个稳定版与 1 个 beta 版，重点集中在插件安装安全、消息访问规则与会话共享。不过 P0/P1 级稳定性问题仍集中在**更新/升级路径**与**会话状态丢失**两条主线，评论区长期热点也集中于此，更新可靠性已成为当前最大的健康度风险。社区规模活跃、响应积极，但"更新即故障"的体感若不改善，可能侵蚀稳定用户信任。

---

## 2. 版本发布

### v2026.12.3（稳定版）
- **插件安装安全**：来自被中断安装的插件，在能力审批通过前不得加载（#211376，致谢 @obviyus）。
- **消息访问规则**：WhatsApp 与 Matrix 在允许列表无可用条目时拒绝消息；并涉及关联发送方处理（原文摘要在此截断）。
- 链接：release v2026.12.3

### v2026.12.6-beta.1（Beta）
- **按角色共享会话**：可邀请他人在单个会话内按其角色权限阅读、建议或发送内容，并在 Control UI 或 iPhone 上管理访问权（#204899、#204920、#210195、#210552、#210571）。
- **重新设计的 iPhone 端**（原文摘要截断，细节未披露）。
- 链接：release v2026.12.6-beta.1

> 说明：两份 release note 在所提供的材料中均被截断，未列出明确标注的"破坏性变更"或"迁移步骤"章节。**请勿将本日报视为完整迁移指南**，升级前应以仓库内完整 release note 为准。需注意 v2026.12.6-beta.1 的版本号高于同期稳定版 v2026.12.3，属于预发布通道。

---

## 3. 项目进展

- **更新路径设计推进**：#204775 "Design: prepared-release updates (state, ownership and plan)" 持续活跃（111 条评论），系统梳理 `main` 上更新路径的现状与剩余工作，是今日讨论度最高的 Issue，直接关系下述升级类 Bug 的整体治理。
- **PR 合并情况**：材料中标注 CLOSED 的 PR 包括 #201868（将绝对工作区路径排除在缓存 system-prompt 前缀之外，解决多 agent 同指令场景下 prompt 分叉）、#212506（重开聊天时保留失败恢复说明）、#210011（Discord 频道编辑消息工具 schema 暴露 availableTags）、#213207（浏览器检查中测量 legacy 评论气泡）。这些均属小到中等规模的体验/正确性修复，单点价值明确，但不足以构成版本级能力升级。
- **在途重点 PR**（尚未合并）：
  - #213210 允许沙箱内 agent 读取请求者本人的其他会话（标注 `merge-risk: 🚨 security-boundary`）；
  - #213065 修复 Telegram 命令回复在重启后从下一个未发送分页续发（标注 `merge-risk: 🚨 message-delivery`）；
  - #212003 允许无密钥本地模型使用默认 API；
  - #212451 在共享聊天中按发送者本地时区设置提醒；
  - #213216 为 Gemini 4 Live Talk 提供最终用户转写，以支持 force-agent-consult。
- **整体判断**：今日项目主要向前迈进在**更新机制设计、多语言/多时区正确性、安全边界细化**三个方向，合并侧以增量修复为主。

---

## 4. 社区热点

按评论数排序的核心讨论：

1. **#204775 更新路径设计**（111 评论，P2）— openclaw/openclaw Issue #204775
   社区最关注"更新到底如何工作、由谁拥有状态、失败如何回滚"。诉求：可预期的更新语义与可回滚性。
2. **#192547 降低 ARM64 受限主机上的 Gateway 启动内存**（31 评论，P2，impact:crash-loop）— Issue #192547
   复现环境明确（Node 24.22.1、单核、无 swap、1 GiB cgroup、768 MiB 上限），说明小内存 ARM 设备是真实部署场景。
3. **#203442 更新激活阶段 Doctor 失败**（26 评论，P1："Plugin deepseek Doctor source must be prepared before loading"，2026.11.4 → 2026.11.10-beta.1）— Issue #203442
4. **#205007 安全类报告**（21 评论，P2，待安全评审）— Issue #205007
   内容夹杂账号劫持描述与 Go 标准库源码片段，可读性低、归因不清，需维护者按安全流程甄别，不宜在日报中当作既成事实。
5. **#205456 记忆溯源导致 MEMORY.md / USER.md 不可信后如何重新信任**（20 评论，P2，diamond lobster）— Issue #205456
   升级后核心记忆文件被排除在自动加载之外，缺少恢复路径。

**诉求分析**：热点高度集中在"升级可信度"与"资源受限环境稳定性"，而非新功能。用户期待的是**升级不破坏既有状态、失败可诊断可回退**。

---

## 5. Bug 与稳定性

### P0 / 发布阻断级
- **#200224**（P0，`impact:ux-release-blocker`）2026.11.5 beta 拒绝已废弃的 `agents.defaults.heartbeat`，但在 stable 上删除该配置又会重新启用心跳——升级两侧都有副作用。**暂无 fix PR**（`clawsweeper:no-new-fix-pr`）。— Issue #200224

### P1 级（会话状态 / 消息丢失 / 崩溃循环）
- **#203442** 更新激活阶段 Doctor 失败（2026.11.4 → 2026.11.10-beta.1）。**暂无 fix PR**，需维护者评审与补充信息。— Issue #203442
- **#181432** 2026.10.5 基线 RSS 约 1.9 GB、SQLite 事务超时，Telegram 消息交互后内存进一步上升。**暂无 fix PR**。— Issue #181432
- **#185111** 大会话上下文读取在应用模型上下文限制前扫描完整 transcript，23 万级事件会话单次读取耗时 19–25 秒。**暂无 fix PR**（有 source-repro）。— Issue #185111
- **#206032** 非法后台结果放置标记导致既有会话无法回复，需重启恢复。**暂无 fix PR**，待补充信息。— Issue #206032
- **#196512** Matrix E2EE：账号启动期间 reload 或 stop 会使加密存储进入"不安全终态"，此后每次启动均失败。**暂无 fix PR**（含 source-repro）。— Issue #196512
- **#142116** 重启恢复失败卡住 Telegram 通道入口：300 秒 claim→adoption 停滞，随后 update 未带回复负载重新派发。**暂无 fix PR**。— Issue #142116
- **#101793** Signal 通道（Anthropic/Sonnet，非流式）中，同一轮里工具调用之前的助手文本被静默丢弃。**暂无 fix PR**。— Issue #101793
- **#185085** 稳定版 2026.10.7 上 exec 完成唤醒仍因 `SESSION_DELIVERY_GENERATION_UNAVAILABLE` 丢失，且错误从不重试；修复 #177063 未进入 stable。— Issue #185085
- **#168456** cron `agentTurn` 主模型超时时，模型回退在 session-transcript turn-key 断言处失败，回退形同失效。**暂无 fix PR**。— Issue #168456
- **#156705** 配置 `gateway.roles` 后，从聊天频道创建的 cron `agentTurn` 任务运行时报 "user profile not found"。**暂无 fix PR**，含安全评审标记。— Issue #156705

### 中等严重度（P2）
- **#181662** npm 更新期间 Gateway 停机约 19 分钟，且每次发布停机时间延长。— Issue #181662
- **#141172** 首次 session commit 前失败的 run 永久泄漏 `agent.run.started`，trajectory flush 外键失败。— Issue #141172
- **#155119** 子 agent 完成时最终答案因保留截断丢失，settle 事件重复，`deliveryStatus` 卡在 pending。— Issue #155119
- **#196505** 记忆索引以 "worker task capacity reached" 中止而不重试；同一构建在语料缩至约 205 MiB 时 1.6 分钟即可完成。— Issue #196505
- **#205202** 2026.11.9 → 2026.11.10 更新被阻断，candidate Doctor 的 legacy-main 迁移抛出无法读取 legacy session store；**标注 `clawsweeper:queueable-fix`**，已有可排队修复形态。— Issue #205202
- **#92473** 模型回退通知泄漏到外部用户可见频道（stale）。— Issue #92473
- **#192688** 群聊中空最终回复会向群里发出 "OpenClaw couldn't finish this request" 而非保持沉默。— Issue #192688

### 今日关闭的相关问题
- **#204816**（CLOSED）2026.11.4 → 2026.11.8 更新经候选校验通过后激活回滚、doctor-failed / Invalid config。— Issue #204816
- **#192442**（CLOSED，`not-repro-on-main`）2026.10.10 云 worker 每轮失败 "Runtime config is not prepared"。— Issue #192442
- **#146311**（CLOSED）多 agent 共享群聊中每个 bot 账号各发一次转写回声。

**结论**：升级/激活路径类 Bug 数量最多，且多个 P0/P1 项缺少 fix PR；会话状态与消息丢失类问题普遍"有复现、缺修复"。这是当前项目健康度的主要压力点。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 信号判断 |
|---|---|---|
| 多个策略别名解析到同一模型 | #140213（P2，需产品决策） | 已有 maintainer 决定包记录，中等概率进入后续版本 |
| Active Memory 将升级判定委托给插件提供者 | #151178（P2，linked PR open） | 已有联动 PR，落地概率较高 |
| IMAP 持久化处理交接与逐消息可观测结果 | #179685（P2，需产品决策） | 属可靠性增强，倾向后续排期 |
| 委派 ACP run 的 token/成本记账（父轮 $0.04 vs 子 $14.14） | #130257（P2，fix-shape-clear） | 修复形态清晰，较易推进 |
| 中文追问触发 Active Memory 召回 | #213213（PR，`needs proof`） | 已有 PR，但缺证明，需补充验证 |
| 按发送者本地时区设置提醒 | #212451（PR） | 已提交 PR，涉及跨通道兼容性评审 |

已随 beta 落地的方向：**会话按角色共享**（#204899 等系列）与**iPhone 端重设计**，表明产品重心正从"单人单机会话"转向"多人协作会话 + 移动端体验"。

---

## 7. 用户反馈摘要

- **升级体验是最大痛点**：多个用户报告候选校验通过、激活阶段却回滚或 Doctor 失败（#203442、#204816、#205202、#181662），且停机时间随版本递增。用户可感知的问题是"不确定升级是否会弄坏现有安装"。
- **小内存/ARM64 部署真实存在**：用户以 1 GiB cgroup、无 swap、单核环境运行 Gateway（#192547、#181432），启动能就绪但首个真实模型响应前即 OOM，属于体感强烈的体验破坏。
- **核心记忆文件的可信状态缺少恢复手段**：升级后 MEMORY.md / USER.md 被判为不可信并排除自动加载，用户不知道如何重新信任（#205456，👍1）。
- **升级后"静默不再回复"难以自诊断**：会话因放置标记被拒而停止回复，只能靠重启恢复（#206032）。
- **成本可归因性被质疑**：委派运行的子任务花费无法归到父轮账上，用户给出具体差额（#130257），说明有真实的多 agent 生产使用。
- **群聊礼仪细节影响观感**：空回复时向群里播报失败文案而非沉默（#192688），属于低成本高感知的体验问题。
- 正向信号：v2026.12.3 的插件安装审批与消息访问规则收紧，回应了社区对插件与外部消息安全边界的关注。

---

## 8. 待处理积压

以下条目创建时间久、评论多、且**至今无 fix PR**，建议维护者优先分流：

1. **#92473**（2026-06-12，14 评论，1👍，stale，需产品决策）模型回退通知泄漏到用户频道 — Issue #92473
2. **#101793**（2026-07-07，11 评论，1👍，P1，diamond lobster）Signal 通道工具调用前文本丢失 — Issue #101793
3. **#101188**（2026-07-06，9 评论，1👍）Google Vertex 更名为 Google Enterprise AI，UI/文案未更新（今日已关闭，但属长期积压后清理）— Issue #101188
4. **#130257**（2026-08-26，13 评论，fix-shape-clear）ACP 委派运行缺少 token/成本记账 — Issue #130257
5. **#141172**（2026-09-07，17 评论）崩溃 run 永久泄漏 `agent.run.started` — Issue #141172
6. **#155119**（2026-09-21，16 评论）子 agent 最终答案丢失 + 重复 settle 事件 — Issue #155119
7. **#142116**（2026-09-08，11 评论，P1）重启恢复卡住 Telegram 入口 — Issue #142116
8. **#151178**（2026-09-17，13 评论，linked PR open）Active Memory 升级判定委托插件 — Issue #151178
9. **#140213**（2026-09-06，12 评论）多策略别名解析到同一模型 — Issue #140213
10. **#200224**（2026-11-16，19 评论，**P0 发布阻断**）心跳配置升级两难 — Issue #200224（虽较新，但等级最高，应最先处置）

**健康度提示**：今日关闭/合并 277 条 PR 与 243 条 Issue，吞吐健康；但上述积压多为"有复现、有分析、缺修复"的会话状态类问题，且 #200224 为 P0 却无 fix PR。建议将更新路径（#204775 设计）与心跳/Doctor 校验类问题的修复打包为下一次稳定版的核心交付，以直接缓解今日暴露的最大风险面。

> 注：本日报仅基于所提供的 GitHub 数据生成，release 说明与部分 Issue 摘要存在截断，未对任何未给出的事实做补充。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-05）

## 1. 生态全景

今日生态整体处于**高活跃但交付分化**的状态：八个项目有动态，六个零活动。OpenClaw、ZeroClaw、Hermes Agent 处于高强度协作节奏，NanoBot、CoPaw 保持稳定迭代，NanoClaw、PicoClaw 活动偏低或进入积压清理。一个显著共性信号是：**社区关注点正从"能做什么"转向"能安全、可预测、可恢复地做什么"**——升级可靠性、沙箱边界、多租户隔离、密钥与凭证生命周期成为跨项目反复出现的主题，而不是新功能。同时，今日各项目几乎均无重量级用户可见功能合入，多为修复、架构切片与债务清理。

---

## 2. 各项目活跃度对比

| 项目 | Issues（新开/活跃 / 关闭） | PR（待合并 / 已合并或关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 250 / 243（共 493） | 223 / 277（共 500） | v2026.12.3 稳定版 + v2026.12.6-beta.1 | 吞吐健康但风险集中：P0 #200224 无 fix PR；升级/会话状态类 P0/P1 缺修复 |
| **NanoBot** | 活跃 4 / 0 | 4 / 9 | 无 | 高活跃、风险低；安全类开放议题累积（#2569、#6992） |
| **Hermes Agent** | 40 / 10（共 50） | 35 / 15（共 50） | 无 | 高活跃、中等吞吐；待合并 PR 与活跃 Issue 约 0.9:1，积压未收敛，P1 #135518 无 fix PR |
| **ZeroClaw** | 50 / 0 | 13 / 37（共 50） | 无 | 高活跃、架构整合期；50 条 Issue 零关闭，安全类 S2 积压无 fix PR |
| **CoPaw** | 3 / 1（共 4） | 10 / 1（共 11） | 无 | 活跃中等、闭环较快（#9076 当日获 fix PR）；长期 PR 积压（#8029、#8061） |
| **PicoClaw** | 活跃 2 / 1 | 2（均 stale）/ 5 | 无 | 中等偏低；以债务收口为主，修复 PR 滞留 stale |
| **NanoClaw** | 活跃 1 / 1 | 3 / 0 | 无 | 低活跃；全天零合并，3 个 PR 待评审 |
| **NullClaw / IronClaw / LobsterAI / TinyClaw / Moltis / ZeptoClaw** | — | — | — | 过去 24 小时无活动 |

> 注：OpenClaw 以"新开/活跃 + 关闭"口径统计，量级显著高于其他项目；ZeroClaw 的 37 条"已合并/关闭"中包含主动关闭的拆分重构 PR（如 #12935），不等于等量功能落地。

---

## 3. OpenClaw 在生态中的定位

**社区规模与吞吐优势显著**：OpenClaw 单日 Issues 493、PR 500，是第二名 ZeroClaw（各 50）与 Hermes（各 50）的近 10 倍量级，合并/关闭量与新增量基本持平，说明已具备工业化维护吞吐能力。这是生态中唯一"日更稳定版 + beta 双通道"的项目，发布节奏领先。

**技术路线差异**：
- OpenClaw 走**多通道广度 + 产品化体验**路线：WhatsApp、Matrix、Telegram、Signal、Discord 全通道覆盖，并在 beta 中推进"按角色共享会话"与 iPhone 端重设计，产品重心从"单人单机会话"转向"多人协作 + 移动端"。
- 相较之下，Hermes 聚焦**多 profile 多租户网关 + 本地模型 provider**，ZeroClaw 聚焦**Rust 侧安全沙箱与持久化会话分层重构**，NanoBot/CoPaw 聚焦**WebUI 工作台与浏览器工具**。OpenClaw 的功能面最宽，但架构讨论（#204775 更新路径设计，111 评论为全生态最热 Issue）暴露其**更新机制尚在补课**。

**定位判断**：OpenClaw 是生态中**用户体量与功能面最广的参照核心**，但其最大健康度风险恰在"更新即故障"的体感——这是规模化用户信任的软肋，也是其他项目可作为差异化切入的缝隙。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **升级/更新可靠性** | OpenClaw、CoPaw、PicoClaw | OpenClaw #204775（更新语义、状态归属、回滚）、#200224（P0 心跳配置升级两难）、#203442/#205202（激活阶段 Doctor 失败）、#181662（npm 更新停机 19 分钟）；PicoClaw 渠道 bug 历时 4 个月才收口；CoPaw 长期 PR 滞留 |
| **沙箱与最小权限** | NanoBot、ZeroClaw、OpenClaw、CoPaw | NanoBot #2569（OS 级沙箱，regex 拦截不足）、#6992（密钥"可用不可读"边界）；ZeroClaw #6996（文件系统沙箱策略）、#5775（按 skill 粒度权限）；OpenClaw #213210（沙箱内跨会话读取，标 security-boundary）；CoPaw browser 工具环境探测 |
| **多租户 / 多 profile 隔离** | Hermes、ZeroClaw、OpenClaw | Hermes #142889（`--route-profile` 绑定投递丢失）、#143816（UnscopedSecretError）、#5982（ZeroClaw 按发送者 RBAC）；OpenClaw beta 的按角色共享会话 |
| **本地模型 provider 兼容** | Hermes、NanoBot、CoPaw、ZeroClaw | Hermes #164122（llama.cpp `reasoning_effort` 不兼容）、#158941（APU 显存预算 1.87x 高估）；NanoBot #6983（新增 MiniMax-M4）；CoPaw #9073/#9077（无状态码流式错误、usage=null）；ZeroClaw #5937（provider 架构统一）、#5601（订阅 OAuth） |
| **会话状态持久化与恢复** | ZeroClaw、OpenClaw、Hermes | ZeroClaw durable session 分层栈（#12915–#13084）；OpenClaw 会话状态/消息丢失类 P1 群（#206032、#196512、#142116）；Hermes #76146（后台进程消费标记跨进程持久化） |
| **成本可归因性** | OpenClaw、CoPaw | OpenClaw #130257（委派 ACP run 父轮 $0.04 vs 子 $14.14）；CoPaw #8061（prompt cache 参数） |
| **交互体验与 UI** | NanoClaw、CoPaw、OpenClaw、Hermes | NanoClaw #4635（Telegram 分页/开关/可唤醒智能体的单条消息）；CoPaw #8521（新旧 UI 切换诉求）；OpenClaw iPhone 重设计；Hermes Desktop 新界面回归追踪（#163051） |
| **定时任务与脚本执行** | NanoBot、Hermes、ZeroClaw | NanoBot #6996（Automations 直跑脚本绕过 LLM）；Hermes #32235（cron 技能作用域）、#164533（时区忽略）、#153079（归档二次脱敏）；ZeroClaw #6105（cron 上下文缺失）、#5607（确定性前置门控） |

**核心结论**：跨项目最高频的两条主线是**"安全可控"（沙箱/密钥/多租户）与"可靠可恢复"（升级/会话/定时任务）**，新功能需求退居其次。

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | ZeroClaw | NanoBot | CoPaw | PicoClaw / NanoClaw |
|---|---|---|---|---|---|---|
| **功能侧重** | 全通道消息 + 多人协作会话 + 移动端 | 多租户网关 + 本地模型 provider + 插件目录 | Rust 安全架构 + 持久化会话 + RBAC | WebUI 工作台 + 技能/模型目录 | 浏览器工具 + 通道插件（QQ/飞书） | Web 聊天 / Telegram 交互 |
| **目标用户** | 广泛个人用户与团队 | 自托管多 profile 部署者、企业 fleet | 安全敏感、多租户部署者 | 桌面工作台用户 | 桌面办公 + 第三方 provider 接入者 | 轻量渠道用户 |
| **技术架构信号** | 插件安装审批、消息访问规则、沙箱边界细化 | profile 路由、wire protocol、插件斜杠命令组 | i18n crate 抽取、`forbid(unsafe_code)`、能力目录统一 | Python gateway/SQLite/HTTP 热路径优化 | Playwright 浏览器集成、prompt cache | WebSocket 认证、前端渲染解耦 |
| **成熟度阶段** | 规模化运营，补课更新机制 | 快速迭代，积压待收敛 | 架构整合期，底层铺路 | 质量打磨期 | 稳定性收敛期 | 债务清理期 |

---

## 6. 社区热度与成熟度分层

**第一层｜高强度迭代（大规模流量 + 高风险并存）**
- **OpenClaw**：工业化吞吐，双通道发布，但 P0/P1 升级与会话类问题缺 fix PR，是"高活跃高负债"典型。
- **ZeroClaw**：50 Issue 零关闭，durable session 大型分层重构推进中，安全 RFC 活跃但落地时间表缺失，属"架构整合期"。
- **Hermes**：PR 与 Issue 比约 0.9:1，积压未收敛，新 Desktop 界面合入 3 天内即产生回归追踪器（#163051），短期风险点明确。

**第二层｜稳定迭代（中等活跃、风险可控）**
- **NanoBot**：WebUI 性能与交互打磨为主，安全议题（#2569、#6992）累积但无崩溃类报告。
- **CoPaw**：Issue 量小但闭环快（#9076 当日获 PR #9078），维护者今日重新审视存量 PR，属"质量巩固 + 选择性扩展"。

**第三层｜低活跃 / 债务清理**
- **PicoClaw**：以聚合式 PR 收口 2026-03/04 历史积压，修复 PR 被标 stale，实质推进有限。
- **NanoClaw**：全天零合并，3 个 PR 待评审，1 条能力提案 0 回应。

**第四层｜静默**
- NullClaw、IronClaw、LobsterAI、TinyClaw、Moltis、ZeptoClaw 过去 24 小时无活动。

**总体成熟度判断**：无项目处于"功能爆发期"，多数在**质量巩固与架构整合**阶段，反映生态正从早期扩张转向可持续性建设。

---

## 7. 值得关注的趋势信号

1. **"升级可靠性"成为用户信任的核心变量**。OpenClaw 最热 Issue 是更新路径设计（111 评论），多个用户报告"候选校验通过、激活却回滚"，且停机时间随版本递增。对开发者的启示：**更新语义（状态归属、回滚、失败诊断）应作为一等架构设计，而非运维细节**。

2. **安全模型从"应用层拦截"走向"OS 级隔离 + 能力粒度"**。NanoBot 明确指出 regex + 字符串路径检查不足以支撑"LLM 拥有完整 shell"的模型（#2569）；ZeroClaw 主张按 skill 粒度授权（#5775）；OpenClaw 细化沙箱安全边界。**最小权限与"可用不可读"的密钥边界正成为默认预期**。

3. **多租户/多 profile 是自托管规模化的第一道墙**。Hermes 生产用户以约 10 个 profile、每 profile 独立容器的部署形态撞上路由绑定、秘钥作用域、凭证 30 天到期无预警等问题。**面向多租户的鉴权生命周期管理（预警、无头恢复）是真实缺口**。

4. **本地/第三方 provider 的容错与按模型配置粒度需求上升**。Hermes（llama.cpp 参数不兼容）、CoPaw（usage=null、无状态码流式错误）、NanoBot（新模型目录）、ZeroClaw（provider 架构统一 + 订阅 OAuth）共同指向：**自定义/兼容网关用户群体扩大，非标准返回值容错与按模型配置成为刚需**。

5. **成本可归因性进入真实生产诉求**。OpenClaw 用户给出委派运行父轮 $0.04 vs 子任务 $14.14 的具体差额，CoPaw 推进 prompt cache 参数——**多 agent 生产使用已需要 token/成本级可观测性**。

6. **交互形态向"持久化、可主动唤醒智能体"演进**。NanoClaw #4635 希望单条消息承载分页/开关/按钮并唤醒 agent，CoPaw 出现新旧 UI 切换诉求，OpenClaw 推进移动端与多人协作会话。**一次性问答式交互正被更丰富的持久 UI 层替代**。

7. **工程卫生信号**：ZeroClaw 多条 RFC 明确"AI 辅助起草、提交者评审背书"，PicoClaw 承认 PR "大部分由 AI 生成、人工验证"。**AI 辅助贡献已成常态，配套的评审与利益披露流程（如 Hermes #164572 的利益披露审查）正在形成**。

---

*说明：本报告严格基于所提供的各项目 2026-12-05 日报材料生成；部分 release note 与 Issue 摘要存在截断，相关判断以可见内容为限，未对未给出的事实作补充。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-05

## 1. 今日速览

项目保持高节奏迭代：过去 24 小时 13 条 PR 更新，其中 9 条已合并/关闭、4 条待合并，无新版本发布。今日合入集中在 WebUI 体验与性能（渲染优化、搜索/表单反馈统一、按 home 管理实例）、技能符号链接修复及新增 MiniMax-M4 模型目录条目。Issues 侧 4 条新开/活跃且均未关闭，讨论集中在图像内联处理可配置性、OS 级沙箱、无 LLM 定时脚本、密钥使用边界四个方向。整体活跃度评估：**高**，但安全与可用性类开放议题正在累积，值得关注闭环速度。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭/合并的 9 条 PR 推进如下：

- **WebUI 性能与交互**：#6989 对前端渲染/流式输出、冷启动及 Python gateway/SQLite/HTTP 热路径做性能优化；#6997 作为其后续，进一步减少聊天、设置、导航的渲染开销（待合并）。#6984 统一搜索、表单与动效反馈（修复搜索丢失标签、空结果无返回路径、触控目标过小等问题）；#6991 聊天气泡面板改为悬停展开并缩短标签。#6988 新增浏览器通知中的回复预览开关。
- **多实例管理**：#6974 支持按 `--home` 并行运行并独立停止 WebUI/gateway 实例，无需端口参数。
- **稳定性修复**：#6990 修复受限项目下 `~/.agents/skills` 为符号链接时每次扫描告警并被跳过的问题。
- **模型目录**：#6983 在内置目录新增 `MiniMax-M4`（文本+图像输入，1,000,000 token 上下文），排于 `MiniMax-M3.1-Flash` 之前。
- **文档**：#6993 精简 README，围绕工作台展示与快速开始重构首屏信息。

整体看，本日进展以 WebUI 质量与性能打磨为主，核心执行链路未有大改。

## 4. 社区热点

- **Issue #6833**（enhancement, p1，4 条评论，今日最活跃）：[HKUDS/nanobot Issue #6833](HKUDS/nanobot Issue #6833) — `nanobot/providers/images.py` 中 `_inline_images` / `_prepare_copies` 缺少用户可配置项，多轮与 agentic 对话下的内联图像处理令人困扰，诉求为开关、格式选择与缓存。p1 标记叠加 4 条评论，显示为潜在高优先级体验缺口。
- **Issue #2569**（3 条评论，👍1，唯一获赞议题）：[HKUDS/nanobot Issue #2569](HKUDS/nanobot Issue #2569) — 主张以 sandlock 为 `ExecTool` 增加 OS 级沙箱，指出当前正则拦截（9 条 deny 规则）+ 字符串级路径检查（`restrict_to_workspace`）不足。自 2026-03-27 创建至今仍开放，反映安全模型讨论周期偏长。
- **Issue #6996**（1 条评论，当日新开）：[HKUDS/nanobot Issue #6996](HKUDS/nanobot Issue #6996) — Docker 场景下每分钟运行的固定 Python 脚本被 LLM 调度，期望 Automations 可直接运行脚本、失败仅需简短通知。
- **Issue #6992**（1 条评论）：[HKUDS/nanobot Issue #6992](HKUDS/nanobot Issue #6992) — 当前凭据要么落在 agent 可读文件、要么进入可由 agent 读取的进程环境，缺少“可用不可读”的 secret 边界。

背后共性诉求：**可控性（配置粒度）与最小权限（沙箱、密钥边界）** 是当前社区最集中的两类关注点。

## 5. Bug 与稳定性

今日 Issues 中无崩溃或回归类报告。已修复项：

- **#6990**（已关闭）：受限项目下符号链接用户技能被跳过并反复告警——中低影响，已有 fix PR 并已合入。
- **#6984**（已关闭）：搜索控件丢失标签、空结果无返回路径、触控目标过小，以及设置中允许工作区技能被永久……（摘要截断）——体验类修复，已合入。

安全层面的**风险性缺口**（非 Bug，但影响稳定性与信任）：

- **#2569**：`.ExecTool` 的 regex + 字符串路径防护存在被绕过的理论风险，OS 级沙箱方案尚无对应合并 PR。
- **#6992**：缺少密钥读写边界，凭据可能暴露给 agent。

## 6. 功能请求与路线图信号

- **#6833 内联图像处理可配置**（p1）：目前无对应 PR，但优先级最高，可能优先进入下一版本。
- **#6996 Automations 直接运行脚本、绕过 LLM**：与 #6974 所代表的 gateway/实例管理方向相邻，实现成本较低，具备纳入条件。
- **#6992 Secret 边界**：属于安全架构类改动，暂无 PR 支撑，短期内落地可能性较低。
- **#2569 OS 级沙箱**：#2475（可配置 exec allow/deny patterns，Closed 但带 conflict 标签）与 #6032（可配置本地受信扩展面，Open 且带 conflict）显示执行/扩展安全配置方向已有尝试，可作为沙箱议题的前置信号，但均受冲突阻塞。

## 7. 用户反馈摘要

- **多轮/agentic 场景下的图像处理**：用户在实际多轮对话中反复受内联图像行为困扰，希望有开关、格式与缓存控制（#6833）。
- **Docker + 高频定时任务**：用户将 Nanobot 跑在 Docker 中，每分钟执行同一监控脚本，多数运行无内容可报；希望脚本无 LLM 直跑、失败时仅收到简短通知，以减少开销与噪音（#6996）。
- **安全信任不足**：用户明确指出当前 ExecTool 的防护依赖 regex 与字符串路径检查，不足以支撑“LLM 拥有完整 shell 与文件系统访问”的模型（#2569）；同时指出凭据要么可被文件读取、要么可被进程环境读取，缺少隔离手段（#6992）。

## 8. 待处理积压

- **#2569**（创建于 2026-03-27，已开放逾 8 个月，仅 3 条评论、1 赞）：OS 级沙箱提案长期未闭环，涉及核心安全模型，建议维护者给出明确立场或路线图。
- **PR #1368**（创建于 2026-03-01，Open，带 conflict 标签）：基于官方 `a2a-sdk` 的 A2A v0.3 server channel，积压近 9 个月且存在冲突，建议确认是否继续推进或关闭。
- **PR #2475**（创建于 2026-03-25，Closed，带 conflict 标签）：可配置 exec allow/deny patterns，曾是 #2569 方向的可行落点，当前状态需澄清。
- **PR #6032**（创建于 2026-10-04，Open，带 conflict 标签）：本地受信 WebUI 扩展面，涉及安全与测试，需解决冲突后评估。
- **PR #6998**（今日新开，待合并）：修复多 gateway 环境下复制触发命令入错工作区、并展示最新消息，属网关可用性问题，建议尽快合入。

---

*注：本期数据中 PR 评论数与点赞数多数未提供，相关排名仅依据摘要与标签判断；Issue #6984 摘要原文截断，描述以其可见部分为限。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报（2026-12-05）

## 1. 今日速览

项目今日维持高强度协作节奏：过去 24 小时 Issues 更新 50 条（新开/活跃 40、关闭 10），PR 更新 50 条（待合并 35、已合并/关闭 15），无新版本发布。值得注意的合并动作是插件目录落地两个已审核条目（#164476），以及 Discord 插件斜杠子命令组支持关闭（#62845）。但待合并 PR 与活跃 Issue 的比例约 0.9:1，积压仍未收敛；新开 Issue 中仍有 P1 级登录凭证到期导致网关周期性宕机（#135518）与本地模型推理参数不兼容（#164122）等阻塞性问题待处理。整体活跃度评估：**高活跃、中等吞吐、稳定性风险集中于网关/鉴权与本地模型配置两条主线**。

## 2. 版本发布

今日无新版本发布，省略本节。

## 3. 项目进展

今日已关闭/合并的重要 PR：

- **#164476 [CLOSED] chore(plugin-catalog): 落地 agentearth 与 masko-studio 插件条目**（维护者副本）— 将两个已审核但无法由作者分支合并的目录条目由维护者代为落地，保留原作者提交并关闭原 PR。链接：https://github.com/NousResearch/hermes-agent/pull/164476
- **#62845 [CLOSED] feat(discord): 支持插件斜杠子命令组** — 为插件斜杠命令注册增加可选的结构化 `subcommands` schema，渲染为 Discord 原生命令组，同时保留原有原始文本处理器契约与扁平回退。链接：https://github.com/NousResearch/hermes-agent/pull/62845

其余已合并/关闭项未在本次提供的明细中展开。整体看，今日推进以**插件生态接入**与**平台适配（Discord）** 为主，核心 agent 运行时与网关稳健性方向未出现重大合并，项目向前推进幅度属**中等偏小**。

## 4. 社区热点

讨论最活跃的 Issues：

- **#122609 [OPEN] Skills 索引陈旧/降级**（27 条评论，由 `hermes-seaeye[bot]` 自动探针提交）— 索引已 28.1 小时未重建，超出 26 小时上限，影响 `/docs/skills` 技能中心。自 2026-09-25 持续至今，说明该自动探针长期反复触发。链接：https://github.com/NousResearch/hermes-agent/issues/122609
- **#142889 [OPEN] 共享 webhook 适配器在多路复用网关上丢弃 `--route-profile` 绑定的投递**（8 条评论，1 👍）— 绑定到次级 profile 的动态 webhook 订阅能通过入口，但持久化准入阶段以 `route_digest not_found` 失败。链接：https://github.com/NousResearch/hermes-agent/issues/142889
- **#164122 [OPEN] 自定义/llama.cpp provider 发送不支持的 `reasoning_effort`**（7 条评论，12-04 新开）— 本地 llama.cpp 模型的 chat template 限制该参数时，所有请求中断；用户明确请求按 P1 分级，指出桌面端菜单与配置均无按模型设置推理等级的能力。链接：https://github.com/NousResearch/hermes-agent/issues/164122
- **#32235 [OPEN] cron 任务绑定 skills 时仍注入全局技能索引**（7 条评论）— 自 2026-05-25 起长期未解决。链接：https://github.com/NousResearch/hermes-agent/issues/32235

**诉求分析**：热点集中在三类结构性摩擦——(a) 多 profile / 多租户网关下的路由与鉴权边界（#142889、#143816、#135518）；(b) 本地模型 provider 的参数兼容与按模型配置粒度（#164122、#158941）；(c) 技能索引与 cron 技能作用域的一致性问题（#122609、#32235）。这些都是自助部署用户在规模化使用时最先撞到的墙。

## 5. Bug 与稳定性

按严重程度排列（均标注是否已有 fix PR；本次数据中未见与会话级 Issue 直接对应的 fix PR）：

**P1 / 高影响**
- **#135518 [OPEN] 自托管无头网关每 30 天在 Nous Portal 上无预警宕机，且无无头恢复机制**（帐号/会话/auth，4 条评论）— 报告者追踪到 9 次中断 / 6 个实例。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/135518
- **#164122 [OPEN] 本地 llama.cpp 模型因 `reasoning_effort` 被拒导致所有请求失败**（用户请求 P1，当前标 P2）。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/164122

**P2**
- **#158941 [OPEN] Linux AMD APU 上 local_runtime 按全部系统内存为 iGPU 预算（1.87x 高估），加载时报 ErrorDeviceLost** — 设备探针已返回正确的堆总量却被丢弃。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/158941
- **#161117 [OPEN] 通过 tool_call 写 `todo_list` 总是失败**（coerce_tool_args 将载荷包成列表，校验器以 `required: 'id'` 拒绝）。相关 fix PR #161965 针对的是 deferred call 参数键名读取（args/parameters/input），**未确认覆盖此问题**。链接：https://github.com/NousResearch/hermes-agent/issues/161117
- **#153079 [OPEN] cron 运行归档在网关存储边界被二次脱敏，`_archive_answer` 返回 None**。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/153079
- **#149714 [OPEN] provider 返回非空但无用的回合（分类器签名/整段翻译输出）绕过空响应恢复阶梯**，且无插件钩子可路由。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/149714
- **#144869 [OPEN] gateway/Desktop 会话中 memory provider 拿不到 cwd，TUI 会话可以**。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/144869
- **#143816 [OPEN] 多路复用网关上 Desktop 重连沙箱 Bot Screen 时触发 `UnscopedSecretError`**（环境为 v0.22.5）。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/143816
- **#164533 [OPEN] cron 一次性任务对无偏移时间戳忽略任务固定时区**（profile 时区在解析时被写死），12-05 新开。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/164533
- **#145820 [OPEN] kanban：被限流（rc=75）的 worker 退出在 claim 到期时被计为失败**。**无 fix PR**。链接：https://github.com/NousResearch/hermes-agent/issues/145820

**P2–P3 / 桌面端回归**
- **#164503 [OPEN] Desktop 点击视频 profile 轨道图标导致渲染进程崩溃（exitCode=5）并回落到默认 profile**，12-05 新开，macOS。链接：https://github.com/NousResearch/hermes-agent/issues/164503
- **#163051 [OPEN] 追踪器：新版 Desktop 界面（#152168，12-02 合入）自带的 bug、UX 问题与回归**。链接：https://github.com/NousResearch/hermes-agent/issues/163051
- 已有对应 fix PR 的桌面端问题：**#164575 [OPEN] fix(desktop): 从 assistant-ui `Key "…" not found` 变体的查找竞态中恢复**（`<pane> failed to render`）。链接：https://github.com/NousResearch/hermes-agent/pull/164575

**稳定性小结**：今日 Bug 报告几乎全部**缺少对应 fix PR**，且多条已在 P2 停留数周至数月（#32235 自 5 月、#142889 自 10 月、#153079 自 11 月）。新 Desktop 界面（#152168）合入三天内已产生独立回归追踪器，建议视为短期风险点。另有一条已关闭项可供参考：#140383 Dashboard Chat 栏忽略会话来源拒绝列表，cron 运行淹没选择器（2 👍）。

## 6. 功能请求与路线图信号

已提出且已有对应 PR、较可能进入下一版本：

- **状态库工具输出保留策略** — PR **#158021 [OPEN]** 新增 `sessions.tool_payload_retention_days`：保留全部会话，但替换旧工具输出（终端转储、网页、文件读取），直指 `state.db` 膨胀这一实际运维痛点。作者为维护者 teknium1。链接：https://github.com/NousResearch/hermes-agent/pull/158021
- **桌面端俄语本地化补全** — PR **#154467 [OPEN]** 补全约 1,370 个缺失键（salvage #123391）；配套 PR **#154645 [OPEN]** 将硬编码桌面文案接入翻译目录。链接：https://github.com/NousResearch/hermes-agent/pull/154467 、https://github.com/NousResearch/hermes-agent/pull/154645
- **插件目录持续扩容** — PR **#164572**（ArmorHermes，提交者声明为 ArmorIQ 维护者账号，需利益披露审查）、**#162075**（Hermes Advanced Plugins 四件套，MIT，含 advanced-kanban/clarify/skill-review/cron）、以及已合并的 #164476。链接：https://github.com/NousResearch/hermes-agent/pull/164572
- **`hermes egress health` 子命令** — PR **#71135 [OPEN]**，作为 iron-proxy 出口特性的后续独立项。链接：https://github.com/NousResearch/hermes-agent/pull/71135
- **桌面端可拖动音频波形气泡** — PR **#164571 [OPEN]**，关闭 #97885。链接：https://github.com/NousResearch/hermes-agent/pull/164571

仅有请求、无 PR 支撑：

- **#67290 按角色区分的消息气泡配色（桌面端 AI 气泡可独立着色）**，自 07-19 起。链接：https://github.com/NousResearch/hermes-agent/issues/67290

## 7. 用户反馈摘要

**使用场景**：以自建、多 profile 的多路复用网关为主（#142889、#143816 明确提到约 10 个 profile、每 profile 独立 Docker 持久容器），以及企业级 fleet 部署（#135518，每公司一个容器、一个 Portal 组织成员）。

**主要痛点**
- **鉴权生命周期不可控**：网关凭证 30 天到期、无预警、无无头恢复，用户不得不靠人工巡检维持生产（#135518）。
- **本地模型配置粒度不足**：用户希望按模型而非全局设定推理等级，且期望桌面菜单可配（#164122）；APU/iGPU 显存预算逻辑丢弃了正确的探针结果（#158941）。
- **多 profile 隔离边界不严**：webhook 路由绑定、`docker_forward_env` 秘钥作用域在次级 profile 场景下失效（#142889、#143816）。
- **跨会话上下文不一致**：memory provider 在 gateway/Desktop 会话拿不到 cwd，与 TUI 行为不一致（#144869）。
- **工具调用参数契约脆弱**：`todo_list` 写操作全路径失败（#161117）；部分本地模型把参数放在 `args`/`input`/`parameters` 下（PR #161965 正在修）。

**满意信号**：文档层面的承诺被用户认真对照使用——#164533 直接引用 cron 用户指南中「无偏移时间戳按任务时区解读」的表述指出实现未兑现；#164122 用户主动说明自己无标签权限、请求按 P1 分诊，显示社区参与意愿积极但分诊通道仍需人工协助。

## 8. 待处理积压

建议维护者优先关注：

- **#32235**（2026-05-25 起，cron 任务技能作用域，7 条评论，已 6 个多月）— 链接：https://github.com/NousResearch/hermes-agent/issues/32235
- **#71135**（2026-07-25 起，`hermes egress health` PR，来源于维护者请求的后续项）— 链接：https://github.com/NousResearch/hermes-agent/pull/71135
- **#76146**（2026-08-01 起，后台进程完成消费标记跨进程持久化，涉及会话状态与消息投递风险）— 链接：https://github.com/NousResearch/hermes-agent/pull/76146
- **#86508**（2026-08-14 起，TUI 快捷别名路由修复）— 链接：https://github.com/NousResearch/hermes-agent/pull/86508
- **#122609**（自动探针长期反复触发，27 条评论，根因未闭合）— 链接：https://github.com/NousResearch/hermes-agent/issues/122609
- **#135518**（P1，10-09 起）与 **#142889**（10-22 起）— 均为生产影响类，且无 fix PR 关联。

> 说明：以上内容严格基于本次提供的 Issues/PR 摘要字段生成；未提供评论正文的条目，其用户观点仅依据摘要与标签推断，未作外推。PR 评论数在源数据中为 `undefined`，故未参与排序判断。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026-12-05）

## 1. 今日速览

今日项目以**积压清理**为主：24 小时内 5 个 PR 被关闭、1 个 Issue 被关闭，但**没有新版本发布，也没有重量级功能合入主干**。Issues 侧新开/活跃 2 条、PR 侧待合并 2 条（均为 Web 端修复，且标记 stale）。活跃度评估：**中等偏低**——更新量正常，但多为长期挂起条目的收口与 stale 标记，实质性向前推进有限。值得关注的是，多个关闭 PR 来自 2026-03 至 2026-04 的“批量合并”式提交，说明存在历史遗留分支清理动作。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日关闭/合并的 PR 主要分两类：

- **历史积压清理**：#1555（合并 #1390/#1389/#1383/#1381）、#1560（合并 #1312/#1311/#1308）、#1559（合并 #1327/#1319/#1318/#1313），均由 xuwei-xy 提交，创建于 2026-03-14，今日以 CLOSED 状态收口。这类“聚合式 PR”不带来新功能，但减少了 PR 列表噪音。
  https://github.com/sipeed/picoclaw/pull/1555
  https://github.com/sipeed/picoclaw/pull/1560
  https://github.com/sipeed/picoclaw/pull/1559
- **WebSocket 认证修复**：#2363（[type: bug, domain: channel] 修复 WebSocket 认证并统一 Header 大小写），创建于 2026-04-05，今日关闭。该 PR 标注为“大部分由 AI 生成、人工验证/修改”。
  https://github.com/sipeed/picoclaw/pull/2363
- **CI 减负**：#2516 移除 sync-rebase workflow 的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动运行。
  https://github.com/sipeed/picoclaw/pull/2516

整体判断：**项目健康度体现在债务收口而非功能扩张**，主干功能推进幅度本周偏小。

## 4. 社区热点

- **#3338 Slack 图片上传失败**（6 条评论，今日关闭）：Slack 媒体上传固定报错 `file.upload.v2: file size cannot be 0`，根因是 `SendMedia` 构建 `slack.UploadFileParameters` 时未设置 `FileSize`，被 slack-go SDK 在发起网络请求前直接拒绝。讨论最集中、且已闭环。
  https://github.com/sipeed/picoclaw/issues/3338
- **#3475 Web 聊天输入卡顿**（2 条评论，仍 OPEN）：用户反馈在网页端长会话中输入明显延迟/卡顿。
  https://github.com/sipeed/picoclaw/issues/3475
- **#3484 新增 AI/ML API 作为命名 provider**（1 条评论，OPEN）：由 aimlapi.com 团队提出，自述提供 10,000+ 模型与 MCP 工具、400k+ 用户，希望作为 OpenAI 兼容 provider 接入。
  https://github.com/sipeed/picoclaw/issues/3484

背后诉求：**渠道（Slack/Web）可靠性与第三方 provider 生态接入**是当前社区最关心的两条主线。

## 5. Bug 与稳定性

按严重程度排列：

1. **中高｜Web 端输入卡顿（性能/可用性）** — #3475，PicoClaw 0.3.1，Go + DeepSeek + Ubuntu 22.04 服务端、Windows Chrome 客户端、web 渠道。**已有 fix PR**：#3476（将草稿更新与消息渲染隔离，避免每次输入触发历史消息重渲染与重复 Markdown 解析/语法高亮）。
   https://github.com/sipeed/picoclaw/issues/3475
   https://github.com/sipeed/picoclaw/pull/3476
2. **中｜Slack 图片媒体无法发送** — #3338，所有 Slack 媒体上传必然失败（FileSize 未赋值）。今日已 CLOSED，视为已处理。
   https://github.com/sipeed/picoclaw/issues/3338
3. **中｜DuckDuckGo 搜索结果 snippet 错位** — #3483（OPEN PR）：当前把链接与摘要分别收集到两个列表，若首条结果无 snippet，第二条的摘要会显示在第一条下方。属数据正确性问题。**已有 fix PR**。
   https://github.com/sipeed/picoclaw/pull/3483

## 6. 功能请求与路线图信号

- **#3484 将 AI/ML API 作为命名 OpenAI 兼容 provider**：若项目已有 OpenAI 兼容 provider 抽象，接入成本较低，且提案方为服务提供方本身（可预期其配合维护）。可能被纳入下一版本的候选方向。
  https://github.com/sipeed/picoclaw/issues/3484
- **Web 聊天渲染性能**：#3476 一旦合并，等于为 web 渠道引入“草稿状态与消息渲染解耦”的架构信号，后续性能类 issue 可复用该模式。
  https://github.com/sipeed/picoclaw/pull/3476

## 7. 用户反馈摘要

- **渠道可靠性是核心痛点**：Slack 上传失败是确定性 bug（SDK 侧提前拒绝），用户体验为“必失败”，但定位清晰、修复路径明确。
- **长会话网页体验不足**：开启 reasoning 与工具输出可见后，输入卡顿明显，说明前端渲染策略在长上下文场景下未做隔离优化。
- **部署形态多样**：用户以 Ubuntu 22.04 服务端 + Windows Chrome 浏览器跨端使用，提示需重视服务端/客户端组合下的兼容与性能表现（数据中未提供其他 OS/浏览器验证信息）。
- **生态方主动上门**：第三方聚合平台希望成为一等 provider，反映 PicoClaw 在 provider 扩展性上具备吸引力。

## 8. 待处理积压

- **#3475 / PR #3476**：均创建于 2026-11-27，已标记 `[stale]`，其中 PR 至今仍未合并。考虑到它是 #3475 的直接修复且改动范围明确，建议优先评审。
  https://github.com/sipeed/picoclaw/issues/3475
  https://github.com/sipeed/picoclaw/pull/3476
- **PR #3483**：DuckDuckGo snippet 错位修复，创建 2026-12-02，仍 OPEN，属小范围数据正确性修复，建议快速处理。
  https://github.com/sipeed/picoclaw/pull/3483
- **#3338**：虽已关闭，但创建于 2026-08-17、历时近 4 个月才收口，说明渠道类 bug 的平均响应周期偏长，建议复盘 stale 机制是否导致问题被延迟处理。
  https://github.com/sipeed/picoclaw/issues/3338

> 备注：以上内容均基于所提供的 GitHub 数据；评论正文、点赞数与部分 PR 评论数未在数据中给出，故未作推断。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026-12-05）

## 1. 今日速览

NanoClaw 今日活动量整体偏低，处于常规维护节奏。过去24小时内共更新 2 条 Issue 和 3 条 PR，无新版本发布，也**没有 PR 被合并或关闭**，意味着今日项目主干代码零推进。唯一新开的 Issue（#4635）提出了 Telegram 交互菜单的能力扩展建议，与项目"让智能体可被唤醒、可与人交互"的方向一致，但尚未获得评论或点赞。3 条待合并 PR 中，2 条为缺陷修复（pre-commit 钩子与 OpenCode 服务输出缓冲），1 条为机器人自动生成的镜像刷新。整体判断：**活跃度低、无重大风险，但有 3 个 PR 待评审、积压需关注。**

## 2. 版本发布

今日无新版本发布（新版本数量为 0，最新 Releases 为空）。

## 3. 项目进展

今日**无合并/关闭的 PR**（已合并/关闭：0），项目全天未向前推进任何已合入的代码变更。

待合并 PR 均为今日新开，尚待评审：

- **[#4639] agent-images: v2026.11.0 -> v2026.11.0-20261205T0436**（OPEN，bot 自动提交）
  将 `v2026.11.0` 的硬化（hardened）镜像更新为 `v2026.11.0-20261205T0436`，替换旧的 ECR 镜像摘要。属例行的镜像刷新自动化流程。
  链接: nanocoai/nanoclaw PR #4639
- **[#4638] fix(hooks): format only staged TypeScript files**（OPEN）
  修复 `.husky/pre-commit` 在无暂存 TypeScript 文件时仍对整个 `src/` 执行 `pnpm run format:fix` 的问题。
  链接: nanocoai/nanoclaw PR #4638
- **[#4637] fix(add-opencode): bound the startup output kept by spawnOpencodeServer**（OPEN）
  修复 OpenCode provider 在容器整个生命周期内无界缓存服务器 stdout/stderr 的问题。
  链接: nanocoai/nanoclaw PR #4637

## 4. 社区热点

今日互动量普遍为零：全部 Issue 与 PR 均无评论、无点赞。按"最接近讨论"的标准列出：

- **Issue #4635 [OPEN] [capability] Telegram menus: one message with pages, toggles and buttons that can wake the agent**
  作者: shachar-i | 创建并更新于 2026-12-04 | 评论 0 | 👍 0
  提出的核心诉求：目前智能体在 Telegram 上只能发送一次性提问（`ask_user_question`，需保持容器打开直至点击）或带链接按钮的卡片（`send_card`），无法发送一份包含分页、开关和按钮、且能唤醒智能体的单条消息。背后反映的是对**持久化、可交互 UI 层**的需求——让用户能在一条消息内完成多选项操作并主动触发智能体，而非依赖短生命周期的容器会话。
  链接: nanocoai/nanoclaw Issue #4635

> 说明：因数据中无可量化的讨论热度（评论数、反应数均为 0），以上不做热度排序，仅事实呈现。

## 5. Bug 与稳定性

今日无 Issues 报告的崩溃或回归问题。2 条缺陷修复 PR 均涉及资源与流程问题，按影响排列：

- **中：OpenCode 服务输出无界缓冲（PR #4637）**
  `spawnOpencodeServer()` 会累积服务器运行期间写入的每一个 stdout/stderr 字节，存在长时间运行下的内存增长风险。**已有 fix PR #4637（待合并）。**
  链接: nanocoai/nanoclaw PR #4637
- **低：pre-commit 钩子过度格式化（PR #4638）**
  即使没有暂存的 TypeScript 文件，`.husky/pre-commit` 仍会对整个 `src/` 执行格式化，影响本地提交效率与体验。**已有 fix PR #4638（待合并）。**
  链接: nanocoai/nanoclaw PR #4638

另：#4636 为误提交的 Issue，已由作者说明并请求删除，**已关闭**，无稳定性影响。
链接: nanocoai/nanoclaw Issue #4636

## 6. 功能请求与路线图信号

- **Telegram 富交互菜单（Issue #4635）**：希望单条消息支持分页、开关、按钮，并能唤醒智能体。结合现有能力（`ask_user_question`、`send_card`）看，这是对交互模型的扩展。今日**尚无对应 PR**，是否纳入下一版本无法从现有数据判断，属于早期提案阶段。
  链接: nanocoai/nanoclaw Issue #4635

## 7. 用户反馈摘要

今日 Issues 无任何评论，以下为 Issue 正文中体现的直接诉求与使用场景：

- 用户在日常使用 Telegram 渠道时，感受到现有交互方式的局限：`ask_user_question` 会让容器保持打开直至点击，`send_card` 只能提供链接按钮。二者之间缺少"可承载多个控件、并主动唤醒智能体"的中间形态（Issue #4635）。
- 在协作与卫生层面，有用户误将 Issue 开在错误仓库（#4636），并主动致歉请求删除，体现社区对仓库整洁的自觉维护。

满意度方面数据不足以评估；不满点主要集中在上述交互能力缺口与本地开发工具链（pre-commit 格式化）的易用性。

## 8. 待处理积压

- **Issue #4635（OPEN，2026-12-04 起）**：能力类提案，目前 0 评论 0 👍，尚无维护者回应。可评估是否为可行路线图项。
  链接: nanocoai/nanoclaw Issue #4635
- **PR #4638 / #4637（OPEN，2026-12-05 起）**：2 个缺陷修复待评审，建议优先安排合并以消除内存与工具链问题。
  链接: nanocoai/nanoclaw PR #4638 | nanocoai/nanoclaw PR #4637
- **PR #4639（OPEN）**：自动镜像刷新，建议按流程快速合并或关闭，避免堆积。
  链接: nanocoai/nanoclaw PR #4639
- **Issue #4636（CLOSED）**：误提交内容，作者已请求删除，建议维护者清理。
  链接: nanocoai/nanoclaw Issue #4636

> 注：本日报所有判断均基于所提供的 24 小时数据；"长期未响应"条目因缺少更早的历史数据，仅指今日新开后尚未获回应的事项。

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

过去24小时无活动。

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

# CoPaw 项目日报 · 2026-12-05

## 1. 今日速览

过去24小时项目维持高活跃度：4 条 Issue 更新（3 活跃 / 1 关闭）、11 条 PR 更新（10 待合并 / 1 关闭），无新版本发布。Issue 与 PR 焦点集中在浏览器工具（Browser）在 Linux 与 CDP 场景下的可用性，以及 Windows 环境下测试与环境兼容性问题。值得关注的是，今日新增 3 条 OPEN Issue（#9075、#9076、#9077）均集中在 2.3.0.post1 版本，其中 #9076 已在同日获得修复 PR #9078 响应，体现较快的维护闭环。同时，长期积压的多个功能型 PR（如 #8029、#8061、#8409）今日刷新，说明维护者重新审视了存量工作。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

**今日合并/关闭：**
- **PR #8409 [CLOSED] feat(channels): add QQ C2C streaming message support**（作者 no-teasy）— 为 QQ 频道插件新增流式消息回复支持，对齐飞书插件的实现。该 PR 已关闭，未在数据中体现合并状态，但其关闭释放了通道插件方向的一项重磅 XL 级工作量。链接：agentscope-ai/QwenPaw PR #8409

**整体判断：** 今日无明确合并落地的新增能力，推进主要集中在缺陷修复与文档补充（见第 5、6 节对应 PR），项目向前迈进的幅度以稳定性收敛为主，而非功能扩展。

## 4. 社区热点

今日数据中所有 Issue/PR 的 👍 均为 0，评论数最高的是已关闭的 Issue #8521（5 条评论），为今日讨论最集中的条目。

- **Issue #8521 [CLOSED] [Bug]：对话中经常出现无答复内容；Ctrl+C 复制需多次才成功**（作者 perm2580，5 条评论）
  聚合了三类反馈：回复内容缺失（随机高频出现）、Ctrl+C 复制需多次按键（Chrome/Edge 均复现）、新版 UI 不如旧版高效流畅，用户明确要求提供切换回旧版 UI 的按钮。诉求本质是**核心可用性 + 交互体验回归**，已关闭说明问题得到处理。链接：agentscope-ai/QwenPaw Issue #8521

## 5. Bug 与稳定性

按严重程度排列：

1. **【高】Issue #9077 [OPEN] [Bug]：Model turn 在 usage 字段为 null 时因 input_tokens/output_tokens ValidationError 失败**（作者 kellanfan，QwenPaw 2.3.0.post1 / agentscope 2.0.10）
   当模型经 `agent2api` provider（如 `agent2api:deepseek-web`）提供时，每一个模型轮次都失败。属于**模型调用链路的阻断性错误**，影响特定 provider 用户。**暂无 fix PR**。链接：agentscope-ai/QwenPaw Issue #9077

2. **【高】Issue #9076 [OPEN] [Bug]：Linux 默认浏览器探测把非浏览器程序误判为 Chromium，导致 browser 工具完全不可用**（作者 uternet，Debian 13 / KDE Plasma / Python 3.13）
   浏览器无法启动，`BrowserType.launch` 报错。**已有 fix PR #9078**（logicwu0，当日提交）：在启动检测中忽略 Linux 非浏览器的 URL handler（如 KDE 的 `kfmclient`）。链接：agentscope-ai/QwenPaw Issue #9076 ｜ PR #9078

3. **【中】Issue #8521 [CLOSED] [Bug]：对话无答复内容 + Ctrl+C 复制多次才成功 + 新版 UI 卡顿**（v2.2.2.post1）
   已关闭，但摘要未明确根因归属（用户自述无法判断是模型问题还是 QwenPaw 问题）。链接：agentscope-ai/QwenPaw Issue #8521

**修复类 PR 补充：**
- **PR #9073 [OPEN] fix(providers): 重试无状态码的流式过载错误** — 兼容网关在 HTTP 200 后以无状态码 SSE 返回 “servers overloaded”，此修复增强流式调用的容错，与 #9077 同属 provider 稳定性方向。链接：agentscope-ai/QwenPaw PR #9073

## 6. 功能请求与路线图信号

- **UI 形态回切需求（来自 #8521）**：用户请求增加切换新旧 UI 的按钮，偏好旧版显示模式。目前**无对应 PR**，属纯用户侧声音，短期落地不确定。
- **浏览器扩展加载（PR #8029 [OPEN]，作者 RerankerGuo）**：`identity: "avatar"` + 真实 `user_data_dir` 时，Playwright 注入的 `--disable-extensions` 导致扩展永不加载，该 PR 允许配置移除默认启动参数。与 #9075（文档说明 avatar/guest）方向一致，**可能纳入下一版本**。链接：agentscope-ai/QwenPaw PR #8029
- **自定义网关声明 OpenAI prompt cache 参数（PR #8061 [OPEN, Under Review]，作者 RerankerGuo）**：解禁 `prompt_cache_key` / `prompt_cache_retention`，降低推理成本。处于评审中，**具备纳入下一版本的信号**。链接：agentscope-ai/QwenPaw PR #8061
- **Cron 任务级 thinking_level 覆盖（PR #8626 [OPEN]，作者 RerankerGuo）**：让流水线类定时任务跳过完整推理延迟与 token 开销。链接：agentscope-ai/QwenPaw PR #8626
- **通道响应路由容量回收（PR #8834 [OPEN, first-time-contributor]）**：达到 `RESPONSE_SCOPE_LIMIT` 后回收陈旧路由，避免通道永久占满。链接：agentscope-ai/QwenPaw PR #8834

## 7. 用户反馈摘要

- **真实痛点一：模型调用不可靠。** 用户无法分辨“空回复”是模型侧还是客户端侧问题（#8521），而 #9077 则直接给出 provider 层 ValidationError 的复现路径，说明 usage 字段兼容性需加强。
- **真实痛点二：桌面端细节体验。** 复制快捷键失效、UI 反应迟缓是高频日常操作中的摩擦点，用户明确表达对旧版 UI 的偏好与切换诉求（#8521）。
- **使用场景：Linux 桌面办公用户。** #9076 显示 KDE Plasma 用户依赖 browser 工具，环境探测的健壮性直接影响其核心工作流。
- **使用场景：自定义/兼容网关用户。** #9077 与 #9073 共同反映通过 agent2api 等第三方兼容网关接入的用户群体正在扩大，对非标准返回值的容错需求上升。
- **文档诉求：** #9075 用户希望配置指南补充 `connect_cdp` 所需的 `cdp_url` 及 avatar/guest 选择说明，属可低成本改善的满意度点。

## 8. 待处理积压

- **PR #8029 [OPEN]**（创建于 2026-09-29，已逾 2 个月）：浏览器扩展加载修复，今日有更新但未合并。链接：agentscope-ai/QwenPaw PR #8029
- **PR #8061 [OPEN, Under Review]**（创建于 2026-09-30）：prompt cache 参数支持，评审中状态长期未变动。链接：agentscope-ai/QwenPaw PR #8061
- **PR #8409 [CLOSED, size/XL]**（创建于 2026-10-24）：QQ 流式消息支持已关闭，若为未合并关闭，QQ 通道用户需关注替代方案进展。链接：agentscope-ai/QwenPaw PR #8409
- **PR #8626 [OPEN]**（创建于 2026-11-08）：Cron thinking_level 覆盖，已等待近一个月。链接：agentscope-ai/QwenPaw PR #8626

**维护者提示：** 以 RerankerGuo 提交的三个 M 级功能 PR（#8029 / #8061 / #8626）积压时间最长且方向分散于 browser / providers / crons，建议集中排期评审，避免贡献者流失。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报（2026-12-05）

## 1. 今日速览

过去 24 小时 ZeroClaw 维持高强度开发节奏：Issues 更新 50 条且全部为新开或活跃、无关闭；PR 更新 50 条，其中 37 条已合并或关闭、13 条待合并，无新版本发布。今日活动明显集中在两条主线：一是 `NiuBlibing` 推动的“持久化会话/结构化消息”大型分层重构（PR #12919 至 #13084 系列），二是围绕沙箱、RBAC、能力目录、provider 认证等高风险安全/架构 RFC 的持续收敛。整体看，项目处于“架构整合期”而非“版本交付期”，社区讨论深度高但合并后的用户可见功能有限。活跃度评估：**高**；合并处理效率：**高**；版本节奏：**静默**。

## 2. 版本发布

今日无新版本发布（Releases 为空），故省略。

## 3. 项目进展

37 条 PR 今日合并或关闭，核心推进方向为“durable session（持久化会话）”分层落地：

- **PR #12935 [CLOSED]** 大型集成 PR “wire durable history through runtime” 被关闭而非合并，作者明确说明其“被保留用于拆分，不请求对该累积 diff 进行评审”，实现被拆为从 #12915 起始的有序草稿栈——**结论：会话重构采取分层切片策略，集成验证尚未完成。** 链接：https://github.com/zeroclaw-labs/zeroclaw/pull/12935
- **PR #13064 [CLOSED]** “expose host session binding”：为工厂构建的 agent 暴露 `Agent::set_session_execution` 绑定。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13064
- 同系列待合并分层 PR 仍在推进：#12919（API 与 kernel 归属边界）、#12926（持久事件与读投影）、#12934（SQLite 与 JSONL 会话后端）、#12967（持久执行与恢复协调）、#12999、#13046、#13060（工具/模型/上下文生命周期捕获）、#13083（执行作用域与审批回复捕获）、#13084（原生应用历史的入口准入）。

其他值得注意的新开 PR：

- **PR #13079** 从 `zeroclaw-runtime` 抽取独立可发布的 `zeroclaw-i18n` crate（#12697 的 PR 1a）。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13079
- **PR #13075** CI：对无 shell 的 distroless `latest` 镜像做 webhook 轮次冒烟测试，关联 #12195 将“缺失 shell”视为缺失能力。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13075

**推进幅度判断**：项目在会话持久化这一基础架构上完成了多层设计与切片，但今日无合并进 master 的用户可见功能证据，整体属于“底层铺路”阶段，向前迈进的是一致性与可维护性，而非功能面。

## 4. 社区热点

今日讨论集中在以下 Issue（评论数领先）：

1. **#6996 RFC：细粒度沙箱策略—文件系统限制（29 评论，status:accepted, risk:high）** — 指出应用层路径准入与 OS 沙箱后端（Bubblewrap、Landlock、Seatbelt）长期漂移。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6996
2. **#8396 RFC：将 wire protocol 提升为 provider 构建与接入的一等公民（19 评论，needs-author-action）** — 由 AI 辅助起草、提交者评审背书。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/8396
3. **#9328 verifiable-intent 未验证凭证链即评估约束（14 评论，安全类）** — `evaluate_constraints` 对来自调用方的 `fulfillment` 对象检查 L2 约束。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/9328
4. **#5937 统一 providers 架构与 reqwest 客户端管理（12 评论）** — 代码重复与参数不一致导致碎片化。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/5937
5. **#5982 多租户 agent 的按发送者 RBAC（12 评论）** — 已在 2026-09-28 收窄范围，放弃独立 `[rbac.*]` 子系统方案，改为在既有机制上构建发送者角色。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/5982

**诉求分析**：热点几乎全部由安全边界（沙箱/凭证链/RBAC）与 provider 架构一致性驱动，说明社区核心关切已从“能做什么”转向“能安全地、可预测地做什么”。唯一带 👍 的 Issue 为 #5601（1 赞），声量分散，无单一爆发议题。

## 5. Bug 与稳定性

按严重程度排列（数据中未见崩溃类报告，均为行为性缺陷）：

- **S2 — #9328 [Bug] verifiable-intent 未验证凭证链即评估约束**（risk:high, status:accepted, status:in-progress）。安全相关逻辑缺陷，**未见到对应 fix PR**。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/9328
- **S2 — #6105 [Bug] Agent 缺少其运行所依据的 cron job 上下文**（risk:high, status:in-progress）。cron 触发后 agent 无法引用自己发出的消息。**未见 fix PR**。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6105
- **S2 — #9486 [Bug] 高熵检测器脱敏 Solana 钱包地址，且 `high_entropy_tokens=false` 在 channel 路径上无效**（security:leak-detector，Telegram 场景）。影响功能性且配置开关失效。**未见 fix PR**。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/9486
- **S2 — #9363 [Bug] 本地化 ZeroCode 与 Web 界面中配置元数据仍为英文**（risk:medium）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/9363
- **S3 — #11360 [Bug] 包锁文件可被其他本地账户读取，可致安装/卸载失败**（仅可用性影响，无写入或删除）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/11360

注：PR #11463（`fix(zerocode)` 显示临时本地文件写入 diff）标记 needs-author-action、needs-maintainer-review，尚未形成稳定修复。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/11463

## 6. 功能请求与路线图信号

**高概率进入近期版本的信号**（已有 accepted/in-progress 状态且与在推 PR 栈呼应）：

- **#6489 统一能力目录与插件迁移路线图**（type:tracker）：从分离的 Integrations 与 WASM 插件视图走向统一能力目录。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6489
- **#7130 工作区级 `forbid(unsafe_code)`，仅保留 `aardvark-sys` 受审例外**（status:accepted）：与近期模块抽取（如 #13079）方向一致。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/7130
- **#9345 每次更新重算 PR 风险与规模标签**（status:in-progress, ci）：工程效率类，成本低。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/9345
- **#7461 CI 在 Windows 与 macOS 上运行测试套件**（status:in-progress）：当前仅 ubuntu-latest。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/7461

**中期候选**：

- **#5601 为 Ollama Cloud、Z.AI、Kimi Code、MiniMax 提供订阅原生 OAuth 登录**（type:tracker，1 👍）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/5601
- **#5775 按 skill 粒度的安全权限（scoped `allow_scripts` / `allowed_commands`）**：解决全局开关导致权限过度扩散。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/5775
- **#6917 Composio 工具派发遵循 action-scope 过滤**：允许授予 toolkit 同时限制具体 action。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6917
- **#8226 为内置 git 操作增加按 agent 的类型化 git 身份**（risk:medium）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/8226
- **#7431 预轮次工具引导提示，支持自然语言路由**（依赖 `send_via`，RFC #6969 Layer 3 / PR #7361）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/7431

**受阻信号**：**#6293 RFC 气隙执行模式 + unix socket 伴随守护进程**（status:blocked, enclave 支持）。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6293

## 7. 用户反馈摘要

从 Issue 摘要与评论可提炼的真实痛点：

- **安全开关粒度不足**：#5775 中用户举例——为某个 Python 组合分析 skill 开启 `allow_scripts` 后，所有已安装 skill 与 agent 本身获得同等权限，违背最小权限原则。
- **脱敏过度伤害正常使用**：#9486 描述 Solana MCP 场景下，agent 无法说出钱包地址，所有外发 Telegram 消息中的地址被替换为 `[REDACTED_HIGH_ENTROPY_TOKEN]`，且 `high_entropy_tokens=false` 无法关闭。
- **调度上下文缺失**：#6105 反映 cron 任务触发的 agent 对“自己发过什么消息”无参照，导致对话不连贯。
- **配置体系割裂**：#5937 指出 `reqwest` 使用与模型构造参数不一致、重复代码显著，带来碎片化；#6996 指出两层文件系统策略长期漂移。
- **本地化不完整**：#9363 中非英文 locale 下 ZeroCode 外壳、面板标题已翻译，但配置层元数据仍为英文。
- **多租户诉求明确**：#5982 显示用户需要在多渠道部署中按发送者区分角色，且已接受放弃独立 RBAC 子系统的折中方案。
- **正面信号**：多条 RFC 经 AI 辅助起草并明确“由提交者评审背书”（如 #8396），体现流程规范化的自觉；#5982 在评论区主动收窄历史方案，显示维护者与提交者的协作收敛能力。

## 8. 待处理积压

以下条目创建于 2026 年 4–7 月，今日虽有更新但仍处于未关闭状态，建议维护者优先关注：

- **#6996 沙箱策略 RFC**（创建 2026-05-28，29 评论，已 accepted 但仍在 in-progress）：讨论最久的安全议题，缺少落地时间表。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6996
- **#8396 wire protocol 一等公民 RFC**（创建 2026-06-27，标记 needs-author-action）：等待提交者行动。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/8396
- **#6293 气隙执行模式 RFC**（创建 2026-05-03，status:blocked）：已阻塞约 7 个月。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/6293
- **#5937 / #5982 / #6489 / #5601 / #5607 / #5775 / #6105**：均为 4 月创建、status:accepted 或 in-progress 的 p2 高风险项，长期无关闭。特别是 **#5607 cron 确定性前置门控**（创建 2026-04-10）与 **#6105 cron 上下文缺陷**，两者同属 cron 域，若一并处理可减少重复工作。链接：https://github.com/zeroclaw-labs/zeroclaw/issues/5607
- **#11463 fix(zerocode) 文件写入 diff**（创建 2026-10-02，needs-author-action / needs-maintainer-review）：修复型 PR 滞留在待评审状态。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/11463

**健康度提示**：今日 50 条 Issue 零关闭、37 条 PR 关闭中相当部分为拆分重构（如 #12935 主动关闭），说明项目在“清理技术债”的同时，Issue 侧的关闭率偏低，安全类 p2 积压（#9328、#6105、#9486 均无 fix PR）是需要警惕的信号。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*