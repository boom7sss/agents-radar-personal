# OpenClaw 生态日报 2026-11-29

> Issues: 435 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-11-29 18:43 UTC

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

# OpenClaw 项目日报 · 2026-11-29

## 1. 今日速览

OpenClaw 今日维持极高活跃度：24 小时内 Issues 更新 435 条（新开/活跃 253，关闭 182），PR 更新 500 条（待合并 310，已合并/关闭 190），并发布 2 个版本（v2026.11.11、v2026.11.12）。合并/关闭比例约 38%，但待合并队列（310）显著高于已处理数，评审带宽仍是主要瓶颈。当日新开 PR 高度集中于 `roboclaw-bot` 提交的 Web UI/文档类小改动，而高影响问题仍滞留在 P0/P1 维修通道（如 SQLite WAL 损坏、Codex 会话恢复失败）。整体判断：**社区贡献活跃、维护侧吞吐吃紧**，稳定性议题是当前健康度最大风险点。

---

## 2. 版本发布

### v2026.11.12
- **Live chats keep their place**：若 agent 处理中用户再发一条消息，先前的请求仍可在 agent 回复第二条后得到答复（#206412，关联 #202669，致谢 @obviyus、@Davidnovarro）。
- **Codex keeps replying across turn**：修复跨轮次回复中断问题（发布说明原文在此处截断，细节未提供）。
- ⚠️ 提供的发布说明未包含破坏性变更或迁移步骤信息。

### v2026.11.11
- 发布规模：134 commits · 100 PRs · 40 contributors。
- 发布说明与 changelog 内容一致，以两种格式提供。
- 详细变更清单未在数据中展开，此处不作推断。

> 链接：仓库 releases 页面对应版本；Issue #206412、#202669（openclaw/openclaw）

---

## 3. 项目进展

**今日已合并/关闭 190 条 PR**，但所给 Top 20 PR 列表全部为 OPEN 状态，因此无法据实列举已合并的具体 PR。可确认的推进信号：

- **#208502**（obviyus，P1，session-state）：修复一次性运行（`agent --local` / `agent exec`）后，非空工作区中首个持久对话被阻塞 24 小时的问题——直指核心会话生命周期缺陷。
- **#208367**（P2）：Gateway 重启期间保留子任务完成输入，避免同一输入被判定为"不同"而拒收，对子代理可靠性有实质意义。
- **#208499**（obviyus，P2）：修复共享容器卷中 `$HOME` 组可写导致 `gateway run` 拒绝启动的问题。
- **#208497 / #208487 / #208105 / #208428 / #208494 / #208498**：一批 Control UI 与文档层面的 UX 修复（重复回复、命令搜索跳转、skill 文件删除不可撤销、草稿光标丢失、工具链接落空、附件定位失败）。

**评估**：项目在会话状态与 Gateway 可靠性方向持续前推，但当日可见进展以 P2/P3 细粒度修复为主，P0/P1 议题尚无对应 fix PR 出现在列表中。

---

## 4. 社区热点

评论数最高的讨论集中于**更新机制与稳定性**：

| 条目 | 状态 | 评论 | 核心诉求 |
|---|---|---|---|
| [#204775](openclaw/openclaw Issue #204775) 更新路径设计（状态/归属/计划） | OPEN, P2 | 91 | 用户从 Control UI 点"Update"或 `openclaw update` 的预期行为、状态与所有权归属需明确设计 |
| [#178359](openclaw/openclaw Issue #178359) `doctor --fix --non-interactive` 空转 15+ 分钟 | OPEN, P1 | 34 | 修复流程静默挂起，未到达 DB 修复步骤（2026.10.3, macOS） |
| [#203442](openclaw/openclaw Issue #203442) 更新激活时 Doctor 报"Plugin deepseek Doctor source must be prepared" | OPEN, P1 | 16 | 2026.11.4 → 2026.11.10-beta.1 升级后置 doctor 失败 |
| [#190307](openclaw/openclaw Issue #190307) Gateway 重启后大量 agent 永久"degraded" | OPEN, P1 | 15 | 35 个 agent 场景下 admission timeout，修复提示指向全量 `doctor --fix` |
| [#190563](openclaw/openclaw Issue #190563) 无法恢复暂停的 Codex 会话 | OPEN, **P0** | 15 | provider review 与 native thread 不匹配，阻断恢复 |

**分析**：热点高度集中在"**升级 / 重启 / 修复**"这条运维链路——#204775 的 91 条评论说明更新语义已成为社区级设计讨论；与之呼应的是多个 P1 更新失败案例。这提示发布流程（prepared-release 设计）是当前最需产品决策的领域，也与 #181662（npm 更新使 Gateway 停机约 19 分钟，且逐版本变长）形成同一主题簇。

---

## 5. Bug 与稳定性

### P0
- **[#207162](openclaw/openclaw Issue #207162)** — `state/openclaw.sqlite-wal` 的 inode 在运行中的 Gateway 下被替换，导致 B-tree 损坏并触发 SIGKILL（2026.11.10，Linux ext4；判定为生产事故报告，最小复现未隔离）。标签含 `impact:data-loss`、`impact:crash-loop`。**无 fix PR**。
- **[#190563](openclaw/openclaw Issue #190563)** — 暂停的 Codex 会话无法恢复，`impact:ux-release-blocker`，标记 needs-security-review。**无 fix PR**。
- **[#202518](openclaw/openclaw Issue #202518)** — `sessions_spawn` + `sessions_yield` 后 claude-cli 运行永不关闭，后续轮次复用已死的 live session（2026.11.6）。**无 fix PR**。

### P1
- **[#181662](openclaw/openclaw Issue #181662)** — npm 全局安装下 `openclaw update` 使 Gateway 停机约 19 分钟，且**停机时长随版本增长**。无 fix PR。
- **[#178359](openclaw/openclaw Issue #178359)** — doctor 修复准备阶段静默 idle 15+ 分钟（crash-loop）。跟踪中。
- **[#203442](openclaw/openclaw Issue #203442)** — 更新激活时插件 doctor 源未准备，需维护者评审。
- **[#190307](openclaw/openclaw Issue #190307)** — 重启后 agent 批量 degraded。标记 needs-live-repro。
- **[#185111](openclaw/openclaw Issue #185111)** — 大会话上下文读取先扫全文再套用上下文限制，231,865 事件会话单次快照读取 19–25 秒。

### 回归
- **[#190563](openclaw/openclaw Issue #190563)**（P0，regression 标签）、**[#202518](openclaw/openclaw Issue #202518)**（yield 路径回归，关联 #200475/#195864/#179486，但触发条件不同）。

### 已关闭（今日）
- [#136405](openclaw/openclaw Issue #136405) memory_search 远程 embedding 卡顿 15 秒（stale 关闭）
- [#166964](openclaw/openclaw Issue #166964) 子代理完成投递在权限撤销后永久失败（stale）
- [#178373](openclaw/openclaw Issue #178373) agent 循环无轮次/token 预算、工具循环检测默认关闭（stale）
- [#167622](openclaw/openclaw Issue #167622)、[#186973](openclaw/openclaw Issue #186973)（stale）

> ⚠️ 值得注意：今日关闭的多数为 `stale` 标记项，而非有 fix 的解决，存在"以关闭代替修复"的风险信号。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 已有 PR？ | 纳入下一版本可能性 |
|---|---|---|---|
| 更新状态/所有权/计划的设计化 | #204775 | 讨论中（91 评论） | 高——与 v2026.11.12 的"在线聊天保位"同属更新体验主线，且已被产品层跟踪 |
| Skill Workshop 超长会话的上下文预算/跳过策略 | #150238 | 无 fix PR，需产品决策 | 中——有 1 个 👍，问题真实但需产品定调 |
| 前台 WebChat 运行的强制检查点与有界让出 | #138990 | 无 fix PR | 中——与 #208502 会话状态修复方向一致 |
| CJK bigram 分词器（trigram 对 2 字中文查询 0 命中） | #170997 | linked-pr-open | 较高——已有 PR 关联，改动面窄 |
| memory 按条目分块路径可配置 | #179954 | linked-pr-open | 中高——有 PR 挂接 |
| Cron 结束条件（`--until` / `--max-runs` / 累计计数） | #130247 | 无 | 低——P3，积压已久 |
| Talk 通话中可关闭/替换语音任务回执 | #184803 | 无 | 低——P3 |
| iMessage 在 macOS 26 隐藏编辑操作 | #173599 | linked-pr-open | 中——已有 PR |

**信号**：内存/检索（#170997、#179954）与更新流程（#204775）两条线最接近落地；cron 与 Talk 相关需求长期缺人。

---

## 7. 用户反馈摘要

- **升级是最大痛点**：用户描述 `openclaw update` 后 Gateway 长时间停机（#181662 约 19 分钟且逐版本恶化）、升级后置 doctor 直接失败（#203442）、`doctor --fix` 静默挂起 15 分钟无输出（#178359）。运维可预测性不足。
- **规模场景暴露瓶颈**：35 个 agent、单库 1–284 MB 的配置在重启后集体降级（#190307）；228 MB / 35k 事件的主会话导致多秒级 SQLite 快照读取、compact 报 "admission is closed"（#181084）；231,865 事件会话单次读取 19–25 秒（#185111）。重度用户正逼近当前架构边界。
- **会话可恢复性关乎信任**：无法恢复暂停的 Codex 会话（#190563）与永不关闭的 claude-cli 会话（#202518）直接损害"长会话仍可靠"的预期。
- **控制 UI 细节摩擦高频**：重复回复气泡、命令搜索打开错误自动化、工具链接落空、草稿光标错位等——单点影响小但数量密集，正是今日 PR 批量的来源。
- **安全/可控性担忧**：exec 审批卡片能识别语法风险却无法提示目标路径是挂载点（#124306）；另有 #205007 一条内容混乱的疑似账户接管报告，含安全标签但信息不可用，建议维护者按垃圾/误报流程处理。

---

## 8. 待处理积压

**长期未响应且影响面大：**

- **[#124306](openclaw/openclaw Issue #124306)**（2026-08-15，P2，data-loss）— exec 审批不提示挂载点，`rm -rf` 爆炸半径判断缺失，已积压约 3.5 个月。
- **[#130247](openclaw/openclaw Issue #130247)**（2026-08-26，P3）— cron 无终止条件，最早可追溯至 2026.6.10。
- **[#138990](openclaw/openclaw Issue #138990)**（2026-09-05，P2）— 前台运行检查点策略，长期等待产品决策。
- **[#150238](openclaw/openclaw Issue #150238)**（2026-09-16，P2）— Skill Workshop 上下文预算，同为 15 条评论的长期讨论。
- **[#170562](openclaw/openclaw Issue #170562)**（2026-10-13）— 请求方 settle wake 卡死的 Doctor 恢复路径，用户被迫手改状态库。
- **[#163107](openclaw/openclaw Issue #163107)**（2026-10-01）— HEIC 无转换器时每次尝试泄漏约 250–400 MB RSS。
- **[#138528](openclaw/openclaw Issue #138528)**（2026-09-04，fix-shape-clear 标签）— 卡死恢复丢弃 `blocked_tool_call` 分类，cron 中止无原因可查；**已是"fix 形状清晰"却仍无 PR**，属低垂果实。

**PR 侧：**
- **[#171256](openclaw/openclaw PR #171256)**（2026-10-13，stale，merge-risk: 🚨 compatibility）— 在 agent hooks 暴露 cron 快照修订，已同步 main，但兼容性风险使其滞留约 6 周。

**维护者建议**：优先处理带 `fix-shape-clear` / `linked-pr-open` 标签的条目（#138528、#170997、#179954、#173599），可在低成本下减少积压；同时为 #207162（WAL 损坏）指定负责人，其为当前唯一同时具备数据丢失与崩溃循环标签的未解决 P0。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告
**数据日期：2026-11-29**

---

## 1. 生态全景

今日 12 个相关项目中，**8 个有活动、4 个静默**（TinyClaw、ZeptoClaw 无活动；NullClaw、IronClaw 仅 1 条 Issue），整体呈现"**输入活跃、输出受限**"的普遍格局：多个项目 Issues 与 PR 流入量高企，但合并/关闭比例偏低（OpenClaw PR 待合并 310 / 已处理 190；Hermes 48:2；ZeroClaw 45:5；CoPaw 0 合入 0 关闭）。**安全边界一致性**成为当日最强共题——PicoClaw、ZeroClaw、NullClaw、CoPaw、IronClaw 五个项目同日出现"工作区/工具守卫可被绕过"类报告，且几乎均无 fix PR。与此同时，**更新/升级链路的可靠性**（OpenClaw、Hermes、NanoClaw）与**MCP 上下文成本治理**（NanoBot、ZeroClaw、CoPaw）构成另两条主线。生态尚未收敛到统一架构，各项目在会话持久化、多后端内存、桌面外壳上走差异化路线。

---

## 2. 各项目活跃度对比

| 项目 | Issues（新开/活跃 · 关闭） | PR（待合并 · 合并/关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 253 · 182（共 435 更新） | 310 · 190 | 2（v2026.11.11/12） | 高活跃，维护吞吐吃紧；WAL 损坏 P0 无 fix PR，是最大风险点 |
| **Hermes Agent** | 45 · 5 | 48 · 2 | 2 canary（v0.23.5） | 高活跃，合并侧明显偏弱；Windows ACL P1 悬置 2 个月 |
| **ZeroClaw** | 11 · 1 | 45 · 5 | 0 | 高强度开发、合并偏慢；安全类待合并积压，评审为瓶颈 |
| **NanoBot** | 9 · 0 | 3 · 2 | 0 | 高活跃但零关闭，净流入明显；图像链路静默失败无 fix PR |
| **CoPaw** | 6 · 0 | 4 · 0 | 0 | 高活跃、零合入；v2.3.0 多点回归 + 治理绕过，需关注 |
| **PicoClaw** | 3 · 3 | 1 · 4 | 0 | 中等偏低；4 条关闭多为积压清理，社区质疑维护活跃度（#3417 Fork 声明） |
| **NanoClaw** | 0 · 0 | 7 · 0 | 0 | 代码侧活跃、社区静默；7 条 PR 全量积压，最早滞留 54 天 |
| **LobsterAI** | 0 · 0 | 0 · 2 | 0 | 偏低但结构健康；无新缺陷，Issues 通道静默 |
| **Moltis** | 1 · 0 | 0 · 0 | 0 | 平稳维护日；ElevenLabs 音色 ID 到期（2026-12-31）待排期 |
| **NullClaw** | 1 · 0 | 0 · 0 | 0 | 静态但风险不低；沙箱/门禁失效 + 无私密漏洞报告渠道 |
| **IronClaw** | 1 · 0 | 0 · 0 | 0 | 维护窗口期；shell 与 write_file 工作区约束不一致 |
| **TinyClaw / ZeptoClaw** | 无活动 | 无活动 | 0 | 静默 |

> 注：OpenClaw 数据统计口径为 Issues 总更新 435 条、PR 总更新 500 条，其余项目按日报记录照录；表内"合并/关闭"含 CLOSED 状态但未必等于已合并。

---

## 3. OpenClaw 在生态中的定位

**优势**
- **社区规模绝对领先**：单日 Issues 更新 435、PR 更新 500，量级约为 Hermes（各 50）与 ZeroClaw（PR 50）的 8–10 倍，其他项目多在个位数到十几条。贡献者基数最大（v2026.11.11 单版 40 contributors）。
- **发布节奏最密**：当日 2 个正式版本，其余项目多为 0 发布，Hermes 仅 canary。
- **讨论深度最高**：更新机制设计（#204775）单条 91 条评论，远超其他项目最热条目的 16 条，说明已进入"产品级设计决策"阶段而非纯 bug 报修。

**技术路线差异**
- OpenClaw 自建完整运行时栈：SQLite 状态库（WAL）、Codex/claude-cli 多会话后端、Gateway 路由、Control UI、Roboclaw 机器人提交通道，体系完整度最高，但也因此把**规模边界问题**暴露得最充分（35 agent 批量降级 #190307、231,865 事件会话读取 19–25 秒 #185111、单库 284 MB 快照读取多秒级）。
- 相较之下 Hermes 以 gateway + 多 provider + 插件（Reliquary）扩展，ZeroClaw 走多内存后端可插拔（Turso/MariaDB），OpenClaw 更偏向**单体重型一体化**。

**社区规模对比**：OpenClaw 是唯一出现"以关闭代替修复"风险信号的超大型项目（今日关闭多为 stale），而 PicoClaw、NullClaw 等小项目则是"无人响应"。两种失衡形态对照鲜明——**OpenClaw 的问题在吞吐，小项目的问题在存续**。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **工具守卫/沙箱覆盖一致性** | PicoClaw（#3479/#3480）、ZeroClaw（#9390/#12799）、NullClaw（#1096）、CoPaw（#8972/#8973）、IronClaw（#8175） | 工作区限制、子进程隔离、exec 拒绝规则需覆盖全部调用入口（MCP 工具、shell、spawn_subagent），且应按实际命令/路径而非"模型写下的文本"匹配；文档承诺须与实现对齐 |
| **MCP 上下文成本与加载策略** | NanoBot（#5298/#6834，PR #6824）、ZeroClaw（#12799）、CoPaw（#8975/#8976）、Hermes（#161115 MCP 健康检查） | 避免每次请求全量下发 MCP schema；转向按需发现、惰性连接、精确名称调用 |
| **更新/升级链路可靠性** | OpenClaw（#204775/#181662/#203442）、Hermes（#122935）、NanoClaw（#4049）、NanoBot（PR #6836） | 更新停机时长可控、升级后置 doctor 不失败、Windows ACL 不被破坏、更新不覆盖自带运行时 |
| **会话持久化与规模边界** | OpenClaw（#190563/#202518/#185111）、Hermes（#145215/#156978/#148413/#155582） | 长会话可恢复、1 MiB websocket 上限、路由写锁 20–35s、已退役会话无限重试、历史分页 |
| **"静默失败/误报成功"治理** | NanoClaw（#4054/#4589/#4588）、NanoBot（#6805）、Hermes（#158232/#161115/#145030）、CoPaw（#8978） | 失败应显式报错而非静默丢弃；版本检查、健康检查、按钮点击不得虚假成功 |
| **第三方 provider / OAuth 低门槛接入** | PicoClaw（#3369/#3470）、CoPaw（#8976 企查查）、LobsterAI（#2875 MCP OAuth）、NanoBot（#6838） | 一键 OAuth、会话语义透传（如 x-opencode-session）、provider 准入标准 |

---

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | NanoBot | ZeroClaw | PicoClaw / NullClaw / IronClaw | CoPaw | NanoClaw | LobsterAI / Moltis |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | 全栈个人 agent 平台（Gateway + Control UI + 多会话后端） | 桌面端 + 网关 + 插件生态 + 技能自改进 | 轻量 agent，图像/附件链路与 MCP 成本治理突出 | 安全加固 + 多内存后端可插拔 | 边缘/受限环境运行时 | 桌面端 + 控制台 + MCP 连接器 + 本地 MLX 模型 | agent-runner 与会话邮箱 | 协作聊天 / 技能资产维护 |
| **目标用户** | 重度、规模化多 agent 部署者 | 桌面 + 远程 SSH 多后端用户 | 个人助理、图像问答用户 | 安全敏感的生产部署者 | 资源受限设备、语音助手 IoT 场景（PicoClaw） | 中英文桌面用户、插件/MCP 生态 | 需可挂载宿主的多运行时部署者 | 协作场景 / 创意技能 |
| **技术架构关键差异** | 一体化重型栈，SQLite WAL 状态 | gateway 路由 + 可选 Rust 流缓冲切片 | 内置前缀 + 全量 MCP schema | OIDC 刷新授权、Turso/MariaDB 可选后端 | 默认开启的 workspace_only 守卫 | `@agentscope-ai/chat` 前端 + MLX 本地引擎 | 依赖宿主挂载 session 目录 | 对齐 DSH 原生 fileUploads / registry 通用 OAuth |

**要点**：OpenClaw 与 Hermes 是仅有的两个具备"完整产品外壳（桌面/Gateway/插件/版本管理）"的项目，构成生态双极；NanoBot、ZeroClaw 在单点深度（图像链路、安全契约）上突出；PicoClaw/NullClaw/IronClaw 体量小但正是安全边界问题最先暴露的地方；CoPaw 数据源存在仓库名映射不一致（链接指向 QwenPaw），需核对。

---

## 6. 社区热度与成熟度

**第一层 · 快速迭代 + 规模压力期**：OpenClaw、Hermes Agent。发布频繁、讨论深度高，但已进入"架构边界"暴露阶段（会话规模、Windows 权限、网关写锁），问题从功能转向可靠性与运维可预测性。

**第二层 · 高强度开发、合并瓶颈期**：ZeroClaw、CoPaw、NanoBot。代码产出充沛（ZeroClaw 45 条待合并 PR、CoPaw 两条安全连发），但合并/关闭近乎停滞，存在"贡献堆积、评审缺口"的结构性风险；CoPaw 的 v2.3.0 多点回归说明发布验证覆盖不足。

**第三层 · 质量巩固 / 维护调整期**：NanoClaw、LobsterAI、Moltis。活动量低但缺陷少、以稳定性小修与积压清理为主，处于"低频健康"状态；NanoClaw 的 54 天未合并 PR 是唯一警报。

**第四层 · 存续与流程风险期**：PicoClaw、NullClaw、IronClaw。PicoClaw 已出现社区自建 Fork 声明（#3417，悬挂近两月无官方表态），是**项目治理层面的最强负面信号**；NullClaw 与 IronClaw 的问题虽小，但一个缺私密漏洞报告渠道、一个 0 评论，反映维护响应链条薄弱。

**静默层**：TinyClaw、ZeptoClaw 无活动，无法评估。

---

## 7. 值得关注的趋势信号

1. **"安全开关必须是真开关"成为用户硬性预期。** 用户不再接受文档层面的安全声明：ZeroClaw 报告者逐行打开 HEAD 核对引用（#9390），NullClaw 因私密报告不可用被迫公开披露（#1096），CoPaw 用户一次性提交两条系统性绕过（#8972/#8973）。对开发者的启示：**工具策略必须统一收敛到调用入口，而非依赖模型输出文本匹配**，并默认覆盖 MCP、子代理、shell 等旁路。

2. **"静默失败"是比崩溃更伤信任的缺陷类别。** 跨项目反复出现：上传成功但回答失败无提示（NanoBot #6805）、工具调用虚报成功（NanoClaw #4054）、`--version` 误报最新（Hermes #158232）、按钮点击无反应无报错（CoPaw #8978）。**失败路径的显式反馈**应作为验收项，而非事后修补。

3. **MCP 正从"能力接入"转向"成本与策略治理"。** 四个项目在讨论 schema 按需发现、惰性连接、精确名称调用、守卫覆盖。MCP 生态成熟的下一个瓶颈不是能连多少服务器，而是**上下文预算与安全策略能否对 MCP 工具一视同仁**。

4. **更新/升级链路是运维可预测性的主战场。** OpenClaw 停机时长随版本增长（#181662）、Hermes Windows ACL 硬化（#122935）、NanoClaw corepack 阻断安装（#4049）——升级已是用户日常最高频、最易失败的运维动作，建议作为发布质量门禁的核心指标。

5. **规模边界问题成簇出现，预示架构重估。** 35 agent 批量降级、231,865 事件会话多秒读取、网关路由写锁 20–35s、1 MiB websocket 丢消息——重度用户正在把现有 SQLite + 单网关架构推到极限。**会话持久化与路由的增量更新、分页与快照优化**将是下一轮架构投入重点。

6. **维护可持续性本身成为生态信号。** PicoClaw 的 Fork 声明（#3417）与多个项目"零合并 / 54 天未审 / 以 stale 关闭代替修复"（OpenClaw、NanoClaw）共同提示：**开源 AI agent 项目的健康度瓶颈正从"能不能写"转向"能不能审"**。对决策者的含义是——评估一个 agent 项目时，评审带宽与安全闭环能力应被纳入与功能同等重要的考察项。

---

*说明：本报告仅基于所提供各项目日报生成，所有数字、条目与链接均源自原始材料；CoPaw 部分原始数据的仓库名映射（CoPaw ↔ QwenPaw）存在不一致，建议核对数据源；未提供的指标（star、fork、贡献者总数等）未作任何推断。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-11-29

## 1. 今日速览

今日项目保持高频迭代但以问题输入为主：24 小时内 9 条 Issue 全部为新开/活跃、0 关闭，5 条 PR 中 3 条待合并、2 条关闭，无新版本发布。活动集中在三条主线——图像/附件处理链路（#6805、#6833、#6827 及其修复 PR #6832）、MCP 工具上下文成本与加载策略（#5298、#6834，配套 PR #6824 已关闭），以及跨平台与安全边界问题（#6831、#6830）。整体活跃度高，但 Issue 净流入明显、关闭数为零，需关注积压消化节奏。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

- **PR #5842 [已关闭]** `fix(channels): show unavailable channel plugins in status`：让 `channels status` 列出全部渠道描述符，即使可选运行时依赖无法导入；新增 `Available` 列区分可用渠道、依赖缺失与运行时无效。提升渠道可观测性与排障效率。
  链接: HKUDS/nanobot PR #5842
- **PR #6824 [已关闭]** `feat(mcp): discover tools from a connected server directory`：针对 #5298 反映的“每次请求都发送全部工具定义过于昂贵”的问题，尝试以“已连接服务器目录”方式让模型按需发现工具，避免整库隐藏或全量下发两个极端。
  链接: HKUDS/nanobot PR #6824

待合并 PR 三条均聚焦稳定性与体验：**#6832** 修复粘贴附件丢失行内引用位置（对应 #6827）；**#6836** 防止更新覆盖应用自带的 Python 运行时（macOS 签名包场景）；**#6837** 精简 WebUI 关于页版本行与更新对话框。净进展属“小步修复”级别，暂无大型功能落地。

## 4. 社区热点

- **Issue #6805**（4 条评论，今日更新）：大尺寸入站图片静默失败——约 4032×3024、4 MB 的 iPhone 照片经 WebUI 上传后，provider 返回 502 并不带图重试，用户看不到任何错误。诉求是**可配置的最大图片尺寸 / 更强降采样**，属于“静默失败”类高挫败感问题。
  链接: HKUDS/nanobot Issue #6805
- **Issue #5298**（3 条评论，创建于 2026-08-08）：为大工具集预算“模型可见的 MCP schema”，指出 `ToolRegistry.get_definitions()` 在固定内置前缀后附加全部 MCP schema、由 `AgentRunner` 全量传入的上下文成本问题。讨论跨越近四个月仍在活跃，说明上下文经济性是长期结构性诉求。
  链接: HKUDS/nanobot Issue #5298

## 5. Bug 与稳定性

按严重程度排列：

1. **高 — Issue #6805** 大图入站静默失败（provider 502 → 无图重试），用户无法感知错误，属体验级“隐性数据丢失”。暂无对应 fix PR。
   链接: HKUDS/nanobot Issue #6805
2. **中 — Issue #6831** Windows + Microsoft Store 版 Python 下执行 `nanobot webui`，浏览器打开的是“文件不存在”页面；交接文件已写入但浏览器未能正确加载。暂无 fix PR。
   链接: HKUDS/nanobot Issue #6831
3. **中 — Issue #6830** 0.4.2 中多项检查弱于文档描述：shell 路径检查（文档标注为 best-effort、并非 OS 沙箱）、插件未沙箱、SSRF 拒绝逻辑。属**安全预期与实际能力不一致**，文档未点明缺口。暂无 fix PR。
   链接: HKUDS/nanobot Issue #6830
4. **低 — Issue #6827** WebUI/TUI 中粘贴文件路径转为附件后丢失原文引用位置（如 “Keep A.png unchanged; edit only B.png” 变成两个附件加残缺文本）。**已有 fix PR #6832 待合并**。
   链接: HKUDS/nanobot Issue #6827 | HKUDS/nanobot PR #6832

## 6. 功能请求与路线图信号

- **Issue #6834** `lazy load mcp server`：将 MCP 连接从启动期 `MCPProvider.connect()` 改为惰性建立，与 #5298、#6824 同属 MCP 成本治理主题。考虑到 #6824 今日关闭，该方向很可能继续以新 PR 形式演进。
  链接: HKUDS/nanobot Issue #6834
- **Issue #6833** 内联图像处理提供开关、格式选择与缓存：指向 `nanobot/providers/images.py` 中 `_inline_images` / `_prepare_copies` 缺乏用户可配置性，与 #6805 共同构成“图像链路需要可配置化”的信号。
  链接: HKUDS/nanobot Issue #6833
- **Issue #6829** cron 手动运行通过 agent tool 暴露：用户以个人助理方式运行约两打跨会话的周期任务（日报、提醒），需要手动触发。属明确的个人助手使用场景需求。
  链接: HKUDS/nanobot Issue #6829
- **Issue #6838** ShareOpen 市场集成（开发者上架 agent 并按订阅分成，80/20、含免费层）：属第三方商务合作型提案，非核心功能信号。
  链接: HKUDS/nanobot Issue #6838

## 7. 用户反馈摘要

- **真实痛点集中在“静默”与“不可配置”**：#6805 上传成功但回答失败且无提示；#6833 抱怨多轮/具身对话中内联图像逻辑“缺乏用户可配置性与控制”。
- **典型使用场景**：iPhone 照片直接拖入 WebUI 问图；以个人助理形态运行约 24 个跨会话周期任务（读表、计算、发格式化消息）；多图指令式编辑（保留 A、只改 B）。
- **对文档与实现落差的敏感**：#6830 逐条对照 `docs/configuration.md`，指出沙箱与 SSRF 相关表述比实现更强，反映进阶用户对安全承诺的审视。
- **平台兼容性摩擦**：Windows 商店版 Python 用户开箱即遇 WebUI 交接失败（#6831）；桌面端自带 Python 运行时被 `pip` 更新覆盖的风险已由社区提交 PR #6836 主动防御。
- 满意度方面，今日数据中无正面反馈或点赞（全部 👍 为 0），社区互动以问题提交为主。

## 8. 待处理积压

- **Issue #5298**（创建 2026-08-08，已存续约 3.7 个月，3 条评论，今日仍活跃）：MCP schema 上下文预算提案长期未收敛，虽有关联 PR #6824 今日关闭，仍需明确后续方案归属。
  链接: HKUDS/nanobot Issue #5298
- **Issue #6805**（创建 2026-11-25，4 条评论，为今日讨论最热且无 fix PR）：大图静默失败影响 WebUI 主路径，建议优先排期。
  链接: HKUDS/nanobot Issue #6805
- **PR #6836 / #6837**（均今日新开、待合并）：分别涉及更新流程对应用自有运行时的保护与 WebUI 细节，建议尽快给出评审结论，避免与后续版本更新逻辑产生冲突。
  链接: HKUDS/nanobot PR #6836 | HKUDS/nanobot PR #6837

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 — 2026-11-29

## 1. 今日速览

项目今日保持高活跃度：过去 24 小时共 50 条 Issue 更新（45 条新开/活跃、5 条关闭）与 50 条 PR 更新（48 条待合并、仅 2 条合并/关闭），并在同日发布 2 个 v0.23.5 canary 构建。审阅吞吐与提交吞吐大致持平，但合并侧明显偏弱——PR 队列以 48:2 的比例积压，说明评审带宽是当前主要瓶颈。讨论焦点集中在 Windows 安装/更新路径的 ACL 与子进程挂起问题，以及网关会话路由与持久化的性能与一致性。

## 2. 版本发布

今日发布 2 个 canary 版本，均为同一基线版本：

- **canary.20261129T064533Z-v0.23.5**（发布日期 2026-11-29）
- **canary.20261129T161541Z-v0.23.5**（发布日期 2026-11-29）

两份 release 说明均指向 `Hermes Agent v0.23.5+canary.<时间戳>`，并提供 Hermes Desktop 下载入口（如 macOS Apple Silicon 的 DMG）。所给材料中未包含具体的变更条目、破坏性变更说明或迁移注意事项，故无法在此列出；建议维护者补充 canary 变更日志。

## 3. 项目进展

今日合并/关闭的 PR 仅 2 条（1 条关闭）：

- **PR #161551 [CLOSED] fix(desktop): 在相同基线版本上提供 Linux AppImage canary 更新**（作者 BearHuddleston）
  https://github.com/NousResearch/hermes-agent/pull/161551
  修复 Linux canary 的 SemVer 门控：此前已安装 `+canary.T1`、feed 提供 `+canary.T2` 时构建被忽略、不提示更新；改为比较 canary 时间戳戳记后正常提供更新。属于桌面端更新体验修复。

整体来看，今日推进量很小，48 条 PR 仍处于待合并状态，项目前进幅度有限。值得关注的待合并高优先级修复包括：

- **PR #160280 [P1, area/sessions] fix(persistence/sqlite): 谱系转录读取不再经过临时 b-tree 排序**（作者 outpoints）
  https://github.com/NousResearch/hermes-agent/pull/160280
  针对压缩会话转录读取的 SQLite 临时 b-tree 排序开销，属会话性能优化。

- **PR #161550 [P3] fix(releases): 为发布后协调器内的 R2 时间设上限**（作者 BearHuddleston）
  https://github.com/NousResearch/hermes-agent/pull/161550
  将 R2 调用从 600s × 3 次卡死改为 300s 预算、60s socket 上限，作业改为警告并保持，避免发布作业延迟失败。

## 4. 社区热点

按评论数与反应排序：

1. **Issue #122935 [OPEN, P1, os/windows] Windows 上 `hermes update` 使 `%HERMES%\tools\*` 带有加固 DACL，非提权登录进程无法执行托管 python/node（WinError 5）** — 16 条评论，👍 1（作者 JaumePalomer，创建 2026-09-25）
   https://github.com/NousResearch/hermes-agent/issues/122935
   诉求：in-place 更新后工具链目录 ACL 被硬化，导致普通用户进程无法运行托管运行时，是 Windows 更新路径的系统性阻塞问题，讨论已持续两个月。

2. **Issue #136931 [OPEN, P3] 技能自我改进可能使良好工作流退化：需区分持久经验与临时修补/任务局部约束** — 13 条评论（作者 Xipong，创建 2026-10-12）
   https://github.com/NousResearch/hermes-agent/issues/136931
   诉求：在保留"自主改进技能"这一核心特性的前提下，提升学习规则的质量控制。

3. **Issue #145215 [CLOSED, P1, comp/gateway] 会话 resume 快照超过 1 MiB 后，owner 转发丢弃 prompt（websocket max_size 默认值）** — 12 条评论（作者 joeviezner）
   https://github.com/NousResearch/hermes-agent/issues/145215
   多后端（gateway owner + Desktop-SSH `serve --isolated`）场景下长对话转发失败，今日已关闭。

4. **Issue #156978 [OPEN, P2, comp/gateway] 完整网关路由重写在 GIL 争用下持有 state.db 写锁 20–35 秒；已结束会话的本地路由从不清理** — 9 条评论（作者 Poxel2）
   https://github.com/NousResearch/hermes-agent/issues/156978
   诉求：`replace_gateway_routing_entries` 每次结构变更都全量重写路由，需改为增量或降低锁持有时间。

5. **Issue #4136 [OPEN, P3, 9 👍] Rust 重写请求**（作者 jsshwqz）
   https://github.com/NousResearch/hermes-agent/issues/4136
   社区反应最高的一条；相关 PR #144970 已提供"首个有界网关 Rust 切片"（可选 Rust 流缓冲），明确不构成完整重写。
   https://github.com/NousResearch/hermes-agent/pull/144970

## 5. Bug 与稳定性

**P1 / 高严重度**

- **#122935** Windows 更新后 tools 目录 DACL 硬化，非提权进程无法执行托管运行时（WinError 5）— OPEN，未见到对应 fix PR；相关重复问题 **#138974**（`%LOCALAPPDATA%\hermes\tools\*` 继承 ACL 被破坏，桌面后端无法 spawn）今日已以 duplicate 关闭。
  https://github.com/NousResearch/hermes-agent/issues/122935 | https://github.com/NousResearch/hermes-agent/issues/138974
- **#152551** Windows 上 kanban 托管 worker 在首次模型调用前挂起（git 子进程继承 worker 的 stdin 控制管道）— OPEN，8 条评论。
  https://github.com/NousResearch/hermes-agent/issues/152551
- **#145215** 会话 resume 快照 >1 MiB 时 owner 转发丢 prompt — 已 CLOSED。

**P2 / 中等严重度**

- **#156978** 网关路由全量重写持有 state.db 写锁 20–35s，已结束会话路由不清理 — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/156978
- **#134415** 桌面端助手回合重复渲染（文本与工具行双份，第二份带时长徽章）— OPEN。
  https://github.com/NousResearch/hermes-agent/issues/134415
- **#155582** 网关恢复循环对已退役会话无限重试 `storage_unavailable`（约每 5 秒，已累计 3,560 行日志）— OPEN。
  https://github.com/NousResearch/hermes-agent/issues/155582
- **#148413** `session.list` 丢弃 preview 与 show_subagents，历史截断至 200 条且无分页 — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/148413
- **#143829** v0.22.5 桌面端长历史会话卡在 "Loading session"，回滚 v0.22.2 可恢复 — OPEN（版本回归）。
  https://github.com/NousResearch/hermes-agent/issues/143829
- **#94078** shell 启动诊断信息污染文件操作数据通道（`BASH_ENV` stderr 混入捕获输出）— OPEN。
  https://github.com/NousResearch/hermes-agent/issues/94078
- **#161115** `mcp list`、`mcp test`、`debug share` 在实时注册表缺少某服务器工具时仍报告健康 — OPEN（新报告）。
  https://github.com/NousResearch/hermes-agent/issues/161115
- **#141159** `skills.create_dir` 指向主 skills 目录外时，斜杠调用始终失败 — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/141159
- **#158232** GitHub 比较 API 无响应时 `hermes --version` 误报 "Up to date" — OPEN（同日作者由 Hermes 自身自主提交，颇具象征意义）。
  https://github.com/NousResearch/hermes-agent/issues/158232
- **#153299** Windows 上 `_run_git` 可能永久挂起：`subprocess.run(timeout=)` 只杀掉 git launcher，真 git 仍持有管道 — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/153299
- **#145030** 错误 sudo 密码未被检测（sudo 1.9 本地化输出），错误密码保持缓存且不重新提示 — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/145030

**P3 / 低严重度**

- **#147503** 桌面端附着到运行中的 session-authority 网关时，新会话首条消息报裸 `permission_denied` — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/147503
- **#154216** 连接远程后端的桌面会话在重连/恢复时回退为 `source='tui'` 且 `user_id=None` — OPEN。
  https://github.com/NousResearch/hermes-agent/issues/154216

**已有 fix PR 的对应关系（据所给材料可见）**：P2 持久化句柄关闭后复用问题有 **PR #161556**（fix(persistence)：close 后重开句柄而非抛错）；配置文件并发写丢键有 **PR #148077**（fix(config)：YAML 读-改-写加锁）；SSH 远程默认 shell 非 POSIX 有 **PR #161552**。

## 6. 功能请求与路线图信号

- **技能自我改进质量控制**（#136931，13 条评论，`needs-decision`）：区分持久经验与临时修补，是当前讨论最充分的功能议题，方向明确但尚无对应 PR。
  https://github.com/NousResearch/hermes-agent/issues/136931
- **Rust 化**（#4136，9 👍）：完整重写未被采纳，但 **PR #144970**（可选 Rust 流缓冲）已在推进首个有界切片，若合并将是最可能的阶段性落地。
  https://github.com/NousResearch/hermes-agent/pull/144970
- **桌面端全新工作区**：**PR #152168** 引入重设计后的 Hermes Desktop 与共享 Web 工作区作为默认外壳，并提供一键回退到经典外壳，规模较大，代表下一版本的主界面方向。
  https://github.com/NousResearch/hermes-agent/pull/152168
- **Discord 多 profile 路由**：**PR #159794** 支持 `$<profile>` 提及分发，让单个 bot 在多 profile 复用网关时把消息交给对应 profile 的会话。
  https://github.com/NousResearch/hermes-agent/pull/159794
- **插件生态扩展**：**PR #108203** 新增 append-only 的 `append_runtime_footer` 插件钩子；**PR #158131** 将 Reliquary 目录更新至 v0.3.6（最低 Hermes v0.23.4，含 Memory Context、精确证据工具、面向已登记 agent 的 RELs）。
  https://github.com/NousResearch/hermes-agent/pull/108203 | https://github.com/NousResearch/hermes-agent/pull/158131
- **成本可观测性**：**PR #161557** 新增 `deepseek-quota`（会话预估花费、费率窗口、余额，显示于桌面状态栏）；**PR #105226** 修正将 provider 上报的 `usage.cost` 作为实际花费消费。
  https://github.com/NousResearch/hermes-agent/pull/161557 | https://github.com/NousResearch/hermes-agent/pull/105226
- **本地模型调优**：**PR #158660** 新增可安装的推理性能调优技能，以实验方式而非猜测参数来调优本地 GPU 上的模型。
  https://github.com/NousResearch/hermes-agent/pull/158660
- **桌面文件操作**：**#119160** 为附件卡片与预览标签增加"用系统应用打开"。
  https://github.com/NousResearch/hermes-agent/issues/119160

## 7. 用户反馈摘要

- **Windows 是最大痛点来源**：更新/升级路径破坏 ACL（#122935、#138974）、git 子进程继承 stdin 导致 worker 挂起（#152551）、`_run_git` 超时杀不掉真进程（#153299），都指向 Windows 下子进程与权限模型的系统性问题，用户反复提供详细环境与复现步骤，情绪以耐心但持续施压为主。
- **会话与网关的规模边界问题突出**：长对话触发 1 MiB websocket 上限丢消息（#145215）、历史超 200 条无法分页（#148413）、长历史会话永久加载（#143829）、已退役会话被无限重试（#155582，日志已 3,560 行），反映重度和长时使用场景体验不稳。
- **对自主能力既认可又担忧**：#136931 中用户明确称"自主改进技能是最好的特性之一"，但要求提升学到规则的质量，说明用户在意而不反对自动化。
- **信任类细节伤害体验**：`--version` 误报"已是最新"（#158232）、MCP 健康检查与实际注册表不符（#161115）、sudo 错误密码不被察觉（#145030），均属"报告与实际不符"一类问题。
- **满意的方向**：Rust 重写提议获 9 个 👍，表明部分用户对性能与架构演进有积极期待；社区 PR 中也不乏针对具体痛点的高质量修复。

## 8. 待处理积压

- **#122935**（创建 2026-09-25，16 条评论，P1）：Windows tools 目录 DACL 问题已持续两个多月，属最高优先级积压，建议优先给出修复计划。
  https://github.com/NousResearch/hermes-agent/issues/122935
- **#4136**（创建 2026-03-31，9 👍）：Rust 重写请求长期 OPEN，虽有 PR #144970 作为切片，但仍需明确官方路线态度。
  https://github.com/NousResearch/hermes-agent/issues/4136
- **#94078**（创建 2026-08-24，6 条评论）：shell 启动诊断污染数据通道，长期未解决，属基础正确性问题。
  https://github.com/NousResearch/hermes-agent/issues/94078
- **#136931**（创建 2026-10-12，13 条评论，`needs-decision`）：等待决策的功能讨论，长期悬置会消耗社区投入意愿。
  https://github.com/NousResearch/hermes-agent/issues/136931
- **PR #108203**（创建 2026-09-11）与 **PR #105226**（创建 2026-09-07）：均为 P2/P3 待合并 PR，已存在约两个半月，建议检查评审阻塞原因。
  https://github.com/NousResearch/hermes-agent/pull/108203 | https://github.com/NousResearch/hermes-agent/pull/105226
- **PR #152168**（创建 2026-11-09）：桌面端重设计的大型功能 PR，涉及默认外壳切换，需明确评审与合入时间线。
  https://github.com/NousResearch/hermes-agent/pull/152168

**综合体感**：项目讨论活跃、问题上报质量高（复现信息完整），但合并节奏偏慢、Windows 平台缺陷和会话/网关规模问题成簇出现，是当前健康度的主要风险点。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-11-29

> 数据来源：github.com/sipeed/picoclaw 过去 24 小时 Issues（6 条）、PR（5 条）更新记录。新版本发布 0 个。

---

## 1. 今日速览

PicoClaw 今日共有 6 条 Issue 与 5 条 PR 更新，但**无任何 PR 新进入待合并状态**，且 4 条关闭 PR 均为历史积压清理（最早创建于 2026-02），当日唯一新增待合并 PR 仅为巴西葡萄牙语本地化修复。最值得关注的是 Issue #3417 中维护者社区的 Fork 声明：该 Issue 已被标记为活跃、持续维护的替代分支，反映出**主仓库维护活跃度受到社区质疑**。同一天新开 3 条 Issue（#3479、#3480、#3481），其中两条安全/隔离类 Bug 均指向工具守卫（guard）机制覆盖不完整，属于需要优先评估的稳定性问题。

**活跃度评估**：中等偏低。讨论集中在 Issues 侧，代码合并侧基本为存量清理，无实质功能推进。

---

## 2. 版本发布

今日无新版本。

---

## 3. 项目进展

今日 4 条 PR 被关闭（均为 CLOSED，未见合并说明），推进幅度有限：

| PR | 状态 | 内容 | 说明 |
|---|---|---|---|
| [#423](https://github.com/sipeed/picoclaw/pull/423) | CLOSED | 多智能体协作框架 WIP（共享上下文池、agent handoff、发现工具） | 创建于 2026-02-18，长期 WIP 后关闭；基于已合并的 #213、#131 |
| [#1555](https://github.com/sipeed/picoclaw/pull/1555) | CLOSED | 合并 #1390 #1389 #1383 #1381 中的修复 | 批量合并型 PR，创建于 2026-03-14 |
| [#1542](https://github.com/sipeed/picoclaw/pull/1542) | CLOSED | 合并 #1540 #1524 #1523 #1522 #1521（SpawnStatusTool、Skills helpers、Repo skill examples、凭证加密、passphrase/gateway） | 同上，积压清理 |
| [#2363](https://github.com/sipeed/picoclaw/pull/2363) | CLOSED | 修复 WebSocket 认证、统一 header 大小写 | 标注为“大部分由 AI 生成、人工验证/修改” |

**评估**：今日关闭动作更接近**积压清理**而非功能落地。多智能体协作框架（#423）的关闭意味着该方向短期内不会通过该 PR 进入主线；凭证加密、Skills helpers 等改动是否随批量 PR 关闭而合并，数据中未明确，建议维护者在后续变更日志中说明。

---

## 4. 社区热点

1. **[#3417](https://github.com/sipeed/picoclaw/issues/3417) [Notice] Active Fork & Continued Maintenance: afjcjsbx/picoclaw** — 6 条评论，今日更新最活跃
   - 作者声明主仓库“目前似乎无人维护”，社区仍有显著需求，因此建立并积极维护 fork。
   - **诉求分析**：这是社区对项目可持续性的直接信号。评论数最多说明用户已在讨论迁移路径，维护方需要正面回应（说明维护计划、或与 fork 建立协作关系），否则用户与贡献者将持续外流。

2. **[#3369](https://github.com/sipeed/picoclaw/issues/3369) [CLOSED] [stale] 为 OpenCode Go 增加会话 header 支持** — 4 个 👍、3 条评论，今日关闭
   - 需求明确：OpenCode Go 请求需携带 `x-opencode-session` header（仅 OpenCode Go，不适用于标准 OpenCode Zen），PicoClaw 已有 session ID 但未透传。
   - 获得全场最高 👍，却以 stale 关闭，属于**高需求低响应**的典型。

---

## 5. Bug 与稳定性

按严重程度排列（今日新开 3 条均无对应 fix PR）：

| 严重度 | Issue | 问题 |
|---|---|---|
| **高** | [#3479](https://github.com/sipeed/picoclaw/issues/3479) | `restrict_to_workspace: true`（默认开启）下，工作区/路径检查可被绕过：允许路径的同级兄弟路径、符号链接目录、shell 执行前的路径交换、`.git` 指针文件。文件工具与 exec 的守卫可被规避，属于**默认配置下的沙箱逃逸风险**。 |
| **高** | [#3480](https://github.com/sipeed/picoclaw/issues/3480) | 三条守卫“单路拦截、另一路放行”：工作区限制不覆盖 MCP 工具；子进程隔离不覆盖 `edit_file` / `append_file`；exec 拒绝规则可被引号绕过。与 #3479 同作者，构成一组**守卫覆盖不一致**的系统性问题。 |
| 中 | [#3481](https://github.com/sipeed/picoclaw/issues/3481) | 延迟加载的 MCP 工具无法按确切名称调用：语音助手场景下 TV 控制工具 schema 被延迟，实时请求中模型无法直接点名调用。 |

**判断**：#3479/#3480 应优先于任何新功能处理——它们涉及默认开启的工作区限制与子进程隔离，影响面大于单点功能缺陷。今日**未见到任何修复 PR**。

---

## 6. 功能请求与路线图信号

| 需求 | Issue | 纳入下一版本的可能性 |
|---|---|---|
| 巴西葡萄牙语设备码文案本地化 | [#3478](https://github.com/sipeed/picoclaw/pull/3478)（已有 OPEN PR，当日提交） | **高** — 改动小、范围清晰（4 处英文残留），落地阻力最低 |
| LLMTR 作为 OpenAI 兼容 provider 加入模型目录 | [#3470](https://github.com/sipeed/picoclaw/issues/3470) | 中 — 需求明确（`https://llmtr.com/v1`，单 key 覆盖其目录），但已标 stale，需维护者确认 provider 准入策略 |
| 延迟 MCP 工具支持确切名称调用 | [#3481](https://github.com/sipeed/picoclaw/issues/3481) | 中 — 场景真实（v0.3.1 语音助手），但与 #3480 的 MCP 守卫问题同域，宜一并设计 |
| OpenCode Go 会话 header | [#3369](https://github.com/sipeed/picoclaw/issues/3369) | **低（已关闭）** — 尽管 👍 最高，仍以 stale 关闭，除非维护者重新开启 |

---

## 7. 用户反馈摘要

- **维护信心受挫**（#3417）：用户认为主仓库“无人维护”，但社区“兴趣与需求依然显著”，已有人自建并维护 fork。这是本期最强的负面信号。
- **真实部署场景**（#3481）：有用户在**旧 Android 手机上以 PicoClaw v0.3.1 作为语音助手运行时**，通过延迟 MCP schema 控制电视等设备。说明项目已被用于资源受限的边缘设备与 IoT 控制，对工具调用的精确性要求高。
- **安全预期落差**（#3479、#3480）：用户明确指出“文档描述的防护范围大于实际覆盖范围”，并逐条列出可绕过路径。反馈方式专业、可复现，属于高价值安全报告，但评论数为 0，尚未得到回应。
- **生态兼容诉求**（#3369、#3470）：用户持续要求接入第三方 OpenAI 兼容网关与特定会话语义（OpenCode Go），反映 PicoClaw 被当作多 provider 聚合层使用。

---

## 8. 待处理积压

维护者需重点关注：

1. **[#3417](https://github.com/sipeed/picoclaw/issues/3417)**（2026-10-06 创建，至今 OPEN，6 评论）— Fork 声明悬挂近两个月未获官方表态，是当前**项目健康度最大风险点**，建议优先给出维护状态与协作方案。
2. **[#3479](https://github.com/sipeed/picoclaw/issues/3479) / [#3480](https://github.com/sipeed/picoclaw/issues/3480)**（今日新开，0 评论）— 默认配置下的守卫绕过，需尽快分诊并确认影响版本。
3. **[#3470](https://github.com/sipeed/picoclaw/issues/3470)**（2026-11-14 创建，已标 stale，2 评论）— provider 目录扩展请求，建议在 stale 关闭前明确 provider 收录标准。
4. **[#3369](https://github.com/sipeed/picoclaw/issues/3369)**（全场最高 👍=4，已 stale 关闭）— 若社区仍有需求，考虑重新评估而非静默关闭。
5. **PR [#3478](https://github.com/sipeed/picoclaw/pull/3478)**（今日唯一待合并）— 小改动、低风险，可作为恢复合并节奏的信号性合入。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-11-29

## 1. 今日速览

今日项目**代码侧活跃、社区侧静默**：Issues 零更新、零关闭、零新版本，但 PR 队列有 7 条处于待合并状态，其中 4 条在今日有更新。新增活动集中在工程稳定性修复（setup 容器步骤、CLI 参数解析、corepack 兼容）与自动化镜像刷新，说明维护重点仍在夯实安装与运行链路的可靠性。无合并、无发布意味着今日没有实质代码落地，项目净推进量接近于零，健康度依赖后续能否及时消化积压 PR。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日**无 PR 被合并或关闭**，无代码进入主干，项目功能面与修复面均未向前推进。7 条 PR 全部处于 OPEN 状态，其中 3 条为今日新建（#4591、#4590、#4588、#4589 中的今日项），表明贡献仍在持续产生但尚未被审核合并，主线存在一定审核延迟。

## 4. 社区热点

今日所有 PR 的评论数与点赞数均未记录（无评论、0 赞），**不存在实质讨论热点**。相对值得注意的是两条跨日持续更新的长期 PR：

- [#4054](https://github.com/nanocoai/nanoclaw/pull/4054) `fix(agent-runner)`：为无绑定聊天的会话提供 `send_card` 投递目标，并禁止 `send_card`/`ask_user_question` 在无聊天场景下虚报成功——创建于 2026-10-06，今日仍在更新，已积压近两个月。
- [#4049](https://github.com/nanocoai/nanoclaw/pull/4049) `fix(setup)`：解决旧版 corepack 位于 PATH 时 `Cannot find matching keyid` 导致安装失败的问题——同样创建于 2026-10-06。

二者反映的是同一诉求：**安装/运行时边界场景下的静默失败与误报成功**，是社区实际遇到的高频痛点。

## 5. Bug 与稳定性

按影响面排序（均已有对应 fix PR）：

| 严重度 | 问题 | 修复 PR |
|---|---|---|
| 高 | setup 安装失败：旧 Node 的 corepack 残留在 PATH 导致 pnpm install 报 `Cannot find matching keyid`，阻断新用户安装 | [#4049](https://github.com/nanocoai/nanoclaw/pull/4049)（OPEN，自 10-06） |
| 中 | `send_card` / `ask_user_question` 在无绑定聊天时错误报告成功，实际消息未送达 | [#4054](https://github.com/nanocoai/nanoclaw/pull/4054)（OPEN，自 10-06） |
| 中 | setup 容器步骤未 await 异步化的 `reconcileDerivedImages()`（#3334 引入的回归），成功拉取后仍打印假错误 | [#4589](https://github.com/nanocoai/nanoclaw/pull/4589)（OPEN，今日新建） |
| 低 | `ncl` CLI 将 `--name=value` 解析错误，可选标志被静默丢弃且无报错 | [#4588](https://github.com/nanocoai/nanoclaw/pull/4588)（OPEN，今日新建） |

共性结论：四个问题中有三个属于**"失败被静默或无意义报错掩盖"**类别，提示项目在错误处理与用户反馈路径上存在系统性薄弱环节。

## 6. 功能请求与路线图信号

- **远程会话邮箱**：[#4581](https://github.com/nanocoai/nanoclaw/pull/4581) `feat(skills): add /add-remote-mailbox`（skill 类，创建于 2026-11-27）。将 session mailbox 从"必须挂载宿主目录"改为走 HTTP，从而放开对无法挂载宿主文件夹的运行时限制。这是今日唯一的功能性 PR，若被合并将显著扩展 agent 可部署的运行时范围，具备进入下一版本的潜力。
- **硬化镜像自动刷新**：[#4591](https://github.com/nanocoai/nanoclaw/pull/4591) 与 [#4590](https://github.com/nanocoai/nanoclaw/pull/4590) 由 `nanoclaw-image-refresh[bot]` 自动提交，将 `v2026.11.0` 指向当日两次构建的 hardened image（tag 分别为 `20261129T1408` 与 `20261129T0307`）。属常规流水线动作，非用户需求信号；两条同日 PR 存在冗余，建议合并或将刷新节流至单日一次。

## 7. 用户反馈摘要

今日无 Issue 评论可供提炼。从 PR 描述中可间接读出两类真实痛点：

1. **安装即失败**——corepack 版本残留使 setup 在签名校验阶段中断，这是新用户路径上的第一道门槛（#4049）。
2. **部署形态受限**——当前每个 agent 必须运行在可挂载其 session 文件夹（两个 session DB、heartbeat、outbox）的宿主环境上，直接排除了无法挂载宿主目录的运行时，这是 #4581 试图解决的核心约束。

满意度信号：无。今日数据不足以判断用户满意/不满意分布。

## 8. 待处理积压（提醒维护者关注）

- [#4049](https://github.com/nanocoai/nanoclaw/pull/4049) — 阻断安装的修复，OPEN **54 天**，标记 `follows-guidelines`，建议优先审核。
- [#4054](https://github.com/nanocoai/nanoclaw/pull/4054) — 同创建于 2026-10-06，OPEN **54 天**，涉及 agent 工具的正确性语义，长期未决可能掩盖线上静默失败。
- [#4581](https://github.com/nanocoai/nanoclaw/pull/4581) — 唯一功能类 PR，已挂 2 天，建议尽快给出设计层面反馈，避免贡献者流失。
- [#4590](https://github.com/nanocoai/nanoclaw/pull/4590) / [#4591](https://github.com/nanocoai/nanoclaw/pull/4591) — 同日两次镜像刷新并存，建议即刻清理其一，减少队列噪音。

**健康度提示**：今日 7 条 PR 全量积压、零合并，且最早两条已滞留近两个月，审核吞吐是当前项目的关键瓶颈。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报（2026-11-29）

## 1. 今日速览
今日项目活跃度**偏低**：过去 24 小时仅有 1 条 Issue 更新（新开 1、关闭 0），无 PR 活动，无新版本发布。唯一动态是一条**安全类 bug 报告**（#1096），直指 v2026.5.29 中三项安全配置未能有效约束。由于该问题涉及漏洞披露流程，且仓库未启用私密漏洞报告，社区与维护者需尽快响应。项目整体处于静态，但该 Issue 的严重性意味着今日风险并不低。

## 2. 版本发布
无新版本发布。当前最新版本仍为 v2026.5.29（据 Issue #1096 描述）。

## 3. 项目进展
今日无合并/关闭的 PR，无功能推进或修复落地。项目代码层面**零前进**。

## 4. 社区热点
今日唯一讨论对象为 Issue #1096（[链接: nullclaw/nullclaw Issue #1096](https://github.com/nullclaw/nullclaw/issues/1096)），暂无评论与点赞。其诉求核心是：SECURITY.md 要求的私密漏洞报告渠道未在仓库启用，报告者被迫公开提交安全问题。这反映出**安全披露流程本身存在缺口**，优先于技术修复需要澄清。

## 5. Bug 与稳定性
- **[严重] Issue #1096 — 沙箱与权限门禁失效（OPEN，无 fix PR）**
  - 子代理（subagent）shell 绕过沙箱；
  - 中风险命令门禁仅校验命令首词，可被规避；
  - `workspace_only` 约束未覆盖 shell 与 MCP 工具。
  - 影响版本：v2026.5.29。属安全边界类缺陷，建议列为最高优先级。

## 6. 功能请求与路线图信号
今日无功能请求类 Issue。Issue #1096 隐含一项流程需求：**启用 GitHub 私密漏洞报告（Private vulnerability reporting）**，以匹配 SECURITY.md 承诺。结合无 PR 现状，暂无证据表明该修复会进入下一版本。

## 7. 用户反馈摘要
来自 #1096 的唯一真实反馈：报告者指出三项“已配置的限制”在实际运行时并不成立，并因私密报告不可用而公开提交。痛点在于**安全承诺与实现不一致**——文档声明的防护未真正生效，且披露通道缺失。

## 8. 待处理积压
- Issue #1096 为今日新开、0 评论、0 👍，**尚无维护者响应**，需尽快确认接收并启用私密报告渠道。

> 说明：今日数据仅含 1 条 Issue，无 PR、无 Release，以上均基于所提供材料，未涉及长期未响应项的历史积压。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 — 2026-11-29

## 1. 今日速览

IronClaw 今日整体活跃度**低**：过去24小时仅 1 条 Issue 新增，无 PR 更新、无新版本发布。唯一动态是一条 QA 类 Bug 报告（#8175），针对 1.4.1 发布二进制（commit `b011eb3`），指出 `builtin__shell` 与 `builtin__write_file` 在工作区写权限上的行为不一致，且文档未说明该限制仅适用于文件工具。项目今日无代码层面的推进，社区互动（评论、反应）均为零，属于典型的维护窗口期。

## 2. 版本发布

今日无新版本发布。（当前最新已知版本为 ironclaw-v1.4.1，见 Issue #8175 引用。）

## 3. 项目进展

今日无合并或关闭的 PR，项目代码库无可见向前推进。维护节奏处于停滞状态，建议关注是否存在积压的待评审 PR。

## 4. 社区热点

今日唯一活跃条目即 Issue #8175（评论 0、👍 0），严格意义上不构成“热点”，但为当日唯一讨论入口：

- **#8175 [OPEN] [qa-bug] Shell tool writes outside the workspace where write_file refuses** — 链接: nearai/ironclaw Issue #8175

诉求分析：报告者来自 QA 流程，核心关切是**安全边界的一致性与可预期性**——同一套“工作区”约束在文件工具上生效、在 shell 工具上失效，属于沙箱/权限模型的口径分裂。由于文档未明示“写限制仅针对文件工具”，用户会自然推断为全局约束，从而产生认知落差。此类反馈通常指向文档澄清 + 行为对齐两条修复路径。

## 5. Bug 与稳定性

| 严重程度 | 条目 | 状态 | Fix PR |
|---|---|---|---|
| 中（安全边界/一致性） | #8175 — `builtin__shell` 可写出工作区，而 `builtin__write_file` 会拒绝；文档未说明限制仅适用于文件工具 | OPEN，2026-11-29 创建，0 评论 | 无 |

说明：该问题不属于崩溃或回归，但涉及**写入边界绕过**的语义不一致，对依赖“工作区隔离”承诺的用户有实际影响。目前无 fix PR，需维护者确认这是**设计预期（shell 不受限，需补文档）**还是**实现缺陷（需对齐行为）**。报告中记录的测试日期为 2026-11-26，环境为本地克隆，版本为 1.4.1 发布二进制。

## 6. 功能请求与路线图信号

今日无显式功能请求。隐含信号来自 #8175：用户期望**统一的工作区写入策略**与**明确的工具权限文档**。由于无相关 PR 存在，无法判断是否进入下一版本；建议维护者优先以文档补充形式低成本响应，再评估是否在 shell 工具侧引入可选的路径约束。

## 7. 用户反馈摘要

- **使用场景**：本地克隆部署，使用 1.4.1 发布二进制，通过内置工具（`builtin__write_file` / `builtin__shell`）进行文件与命令操作。
- **痛点**：两个工具对“工作区”的约束口径不同，且无文档说明差异，导致用户对安全边界产生错误预期。
- **满意度信号**：该报告以 [qa-bug] 标签提交，流程规范、信息完整（环境、版本、commit、测试日期、功能区域），说明 QA 侧对项目结构较熟悉；但 0 评论、0 反应也反映出当前社区响应冷清。

## 8. 待处理积压

本次仅提供 1 条 Issue 数据（#8175，创建与更新均为今日，尚未构成长期积压），无 PR 数据可供判定。**数据缺口提示**：无法评估长期未响应的 Issue/PR 情况，建议后续日报补充按“无响应天数”排序的积压清单。#8175 虽为新开，但处于 0 评论状态，若 48 小时内无维护者回应，应转入积压跟踪。

---
*说明：本报告仅基于所提供的 1 条 Issue 数据生成，PR 与 release 部分因数据为空而省略或标注缺失，未对未提供的指标（如 star、fork、贡献者数）做任何推断。*

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-11-29

## 1. 今日速览

今日项目活跃度**偏低但结构健康**：Issues 零更新，PR 有 2 条关闭记录，无新版本发布。其中 1 条为当日提交并当日关闭的协作 UI 改进（#3243），另 1 条为积压近一个半月后关闭的 MCP 市场接入 PR（#2875）。无新增缺陷、无回归报告，说明日终稳定；但 Issues 通道完全静默、PR 合并量小，也意味着当天缺乏社区端的新输入与新需求信号。整体判断：**维护节奏正常，社区互动处于低谷期**。

---

## 2. 版本发布

无新版本发布，本节省略。

---

## 3. 项目进展

今日关闭 2 条 PR，均无待合并 PR。

**（1）#3243 — 协作聊天 UI 与附件协议对齐**（CLOSED，2026-11-29 创建并关闭）
作者 fisherdaddy。内容涉及 cowork 模块：将附件的接入、暂存与上传对齐 DSH 原生 `fileUploads`（`POST /api/session/uploadFileBinary`）与 `receiptId` 协议，移除冗余实现，并修复 macOS 沙盒下的粘贴问题，同时细化协作聊天界面。标签覆盖 renderer / build / docs / main / cowork / artifacts，属跨层改动。当日提交当日关闭，推进了协作场景的附件链路一致性。
链接: netease-youdao/LobsterAI PR #3243

**（2）#2875 — MCP 市场新增 Lynxce Omni AI 一键 OAuth 入口**（CLOSED，2026-10-15 创建，2026-11-29 更新关闭）
作者 alison-xx。为 MCP 市场加入「灵策全能 AI」一键条目，并让本地 registry 条目以通用方式声明 MCP OAuth，使后续 OAuth 条目无需额外代码。PR 摘要注明依赖 #2874。该 PR 带 `stale` 标签，自 10 月挂起至今日方才关闭——**需注意：状态为 CLOSED，数据中未显示是否已合并**，其功能是否落地应以 #2874 与仓库实际代码为准。
链接: netease-youdao/LobsterAI PR #2875

**推进幅度评估**：今日无新增合并功能方向，主要是对既有协作模块的细节打磨，以及清理一条长期挂起的 MCP 生态接入 PR。

---

## 4. 社区热点

今日无 Issues 讨论。两条关闭 PR 的评论数与点赞数在数据中均不可用（评论为 `undefined`，👍 均为 0），**不具备热度排序依据**，故不作热点排名。

可关注的潜在诉求：MCP 生态的「一键接入 + OAuth」体验（#2875）反映出对第三方 AI 服务低门槛集成的需求；协作聊天中的附件上传与 macOS 沙盒兼容（#3243）反映跨平台文件工作流的实际摩擦。
链接: netease-youdao/LobsterAI PR #2875 ｜ netease-youdao/LobsterAI PR #3243

---

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归问题。

需留意：#3243 摘要中提到修复 **macOS 沙盒下的粘贴问题**，属已处置的兼容性缺陷，严重程度中等（影响单平台特定交互），fix 已随该 PR 关闭。由于该 PR 状态为 CLOSED 且未见合并确认，**建议维护者核对修复是否已进入主干**。
链接: netease-youdao/LobsterAI PR #3243

---

## 6. 功能请求与路线图信号

今日无用户提出的功能请求（Issues 为 0）。基于已有 PR 判断：

- **MCP OAuth 通用化**（#2875）：将 OAuth 声明抽象为 registry 通用能力，若随 #2874 落地，后续第三方 MCP 条目接入成本显著下降，具备纳入后续版本的信号价值。
- **DSH 原生附件协议对齐**（#3243）：附件上传向 `receiptId` 协议收敛，可能成为后续 cowork 附件能力的基线。

以上均属推断，数据未提供版本排期信息。
链接: netease-youdao/LobsterAI PR #2875 ｜ netease-youdao/LobsterAI PR #3243

---

## 7. 用户反馈摘要

今日 Issues 为零，**无可提炼的用户评论、痛点或满意度数据**。仅能从 PR 描述间接观察到的使用场景：第三方 AI 服务的一键 OAuth 接入、macOS 沙盒环境下的文件粘贴与附件上传流程。不构成用户反馈结论。

---

## 8. 待处理积压

- **#2875（stale）**：创建于 2026-10-15，挂起约 6 周后于今日关闭。附带 `stale` 标签说明项目存在自动过期机制；建议维护者确认其依赖项 #2874 的状态，避免同类 OAuth 接入需求在无结论的情况下被清理。
  链接: netease-youdao/LobsterAI PR #2875
- 除上述外，数据中未提供其他长期未响应的 Issue 或 PR，无法进一步列出。

---

**健康度小结**：零新增缺陷、零待合并 PR，积压得到清理，稳定性良好；但 Issues 通道连续静默、当日仅有 2 条关闭记录且均无社区互动数据，社区侧活跃度偏低，建议关注用户反馈入口的通畅性与 stale 清理策略对有效贡献的影响。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-11-29）

## 1. 今日速览

Moltis 今日整体活跃度偏低：过去 24 小时仅有 1 条 Issue 新开并保持活跃，无 PR 更新、无新版本发布。唯一动态是一条关于技能资产内置 ElevenLabs 默认音色 ID 将于 2026-12-31 到期的维护性报告（Issue #1331）。项目代码贡献通路今日无推进，社区互动也处于静默状态（该 Issue 0 评论、0 反应）。总体判断为平稳维护日，需关注的是内置第三方凭据/资源时效性带来的潜在稳定性风险。

## 2. 版本发布

今日无新版本发布（Releases 为空），故省略版本说明。

## 3. 项目进展

今日无 PR 更新（待合并 0，已合并/关闭 0），项目功能与修复层面无向前推进。合并通路的停滞使 Issue #1331 这类维护性问题暂时缺少对应的修复提交。

## 4. 社区热点

今日无评论或反应数据显著的热点。唯一可见的 Issue 为：

- [#1331 [OPEN] 19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026](https://github.com/moltis-org/moltis/issues/1331) — 0 评论 / 👍 0

背后诉求：报告者指向 `crates/skills/src/assets/creative/ascii-video/references/inputs.md`（第 339–358 行）中 `VOICE_POOL` 内置的 19 个 ElevenLabs 默认音色 ID，其有效期将在 2026-12-31 结束。这属于对内置外部服务凭据时效的预警，关注点是 ascii-video 技能在到期后是否会出现音色调用失败。

## 5. Bug 与稳定性

今日无崩溃、回归或 Bug 类报告。按严重程度排列如下：

- **中（潜在稳定性风险，未确认失效）**：[Issue #1331](https://github.com/moltis-org/moltis/issues/1331) — ascii-video 技能资产内置的 19 个 ElevenLabs 默认音色 ID 将在 2026-12-31 到期。目前尚未构成实际故障，但到期后可能导致该技能的音色引用失效。
- **是否已有 fix PR**：无。今日 PR 更新为 0，尚无对应修复提交。

## 6. 功能请求与路线图信号

今日无显式功能请求。从 Issue #1331 可推导出的维护性改进信号：将技能资产中硬编码的第三方默认音色 ID 改为可配置、可校验或动态获取，以避免过期导致的静默失效。由于当前无相关 PR，暂无法判断是否纳入下一版本。

## 7. 用户反馈摘要

今日仅 1 条 Issue，且无评论，用户反馈信息极为有限。可提炼的要点：

- 使用场景：用户关注 ascii-video 技能资产中 `VOICE_POOL` 对 ElevenLabs 默认音色 ID 的依赖。
- 痛点倾向：内置第三方资源存在明确到期时间，用户希望维护者提前处理，避免到期后技能不可用。
- 满意/不满意：无评论数据，暂无法判断。

## 8. 待处理积压

今日数据中未提供长期未响应的历史 Issue/PR 列表，无法据此列出积压项。需提醒维护者关注的是：[Issue #1331](https://github.com/moltis-org/moltis/issues/1331) 目前 0 评论、0 反应、无关联 PR，而其涉及的到期时间为 2026-12-31，建议尽早排期处理以避免临期风险。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-11-29）

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) GitHub 活动。注：本次提供的 Issue/PR 链接文本均指向 `agentscope-ai/QwenPaw` 仓库，与任务标注的 CoPaw 仓库名不一致，下文按原始数据照录，建议维护者核对数据源映射。

## 1. 今日速览

今日项目处于**高活跃、零合入**状态：24 小时内 6 条 Issue 全部新开且全部仍未关闭，4 条 PR 全部待合并，无新版本发布。问题集中在两张"安全网"上——一是 v2.3.0 桌面端与控制台的稳定性回归（模型列表加载失败、聊天流式卡顿、外链按钮失效），二是治理与工具策略存在可绕过的检查缺口，后者由同一用户一次性提交两条，指向系统性风险而非孤立 bug。活跃度评级：**高**（单日 10 条动态），但健康度评级：**需关注**（关闭率 0%，合并率 0%，多条问题直指安全与回归）。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日**无已合并或已关闭的 PR**，也无已关闭 Issue，项目向前推进量为零。以下待合并 PR 值得跟踪：

- **#8974** [OPEN] [size/XS] `fix(providers)`: 在 OpenAI 兼容模型的发现逻辑中识别 `max_input_tokens`，修复 #8890，并与 `anthropic_provider.py` 的字段对齐。改动最小、范围明确，是今日最易合入的 PR。
- **#8976** [OPEN] [first-time-contributor] `feat(console)`: 为企查查新增原生 MCP OAuth 快速添加预设（Draft），与 Issue #8975 配对。
- **#8647** [OPEN] [size/XXL] `feat(local-models)`: 托管式 MLX 引擎与运行时自动更新，属于 #8649 → #8647 三步合并序列中的第 2 步（依赖 #8649 先合入 `main`），属大型功能线，已挂起约 20 天。
- **#7828** [OPEN] [first-time-contributor] [size/XXXL] `Dev my fix`: 描述仍为 PR 模板占位文本，未见具体改动说明，已从 2026-09-17 挂起至今。

## 4. 社区热点

今日全部 Issue 评论数在 1–2 条之间，无显著高热讨论；相对最集中的是同一安全主题的两条连发：

- **#8973** [bug]：治理规则、File Guard、Tool Guard 按"模型写下的文本"而非实际命令/路径/URL 匹配，同一动作的其他拼写可绕过，且已检查的路径在使用前可能被替换。https://github.com/agentscope-ai/QwenPaw/issues/8973
- **#8972** [bug]：`run_tool_batch`、MCP 工具、STRICT 模式下的 `spawn_subagent`、沙箱下的文件工具等多条调用路径跳过治理检查。https://github.com/agentscope-ai/QwenPaw/issues/8972

两条由同一报告者 `Android-Login-Analysis` 同日提交、互为补充：一条是"检查判定不正确"，一条是"检查根本不执行"。背后诉求是**让工具策略从"逐次直连调用"升级为对所有调用入口统一生效**，这属于架构层问题，建议合并成一个治理加固专项处理。目前**无对应 fix PR**。

## 5. Bug 与稳定性

按严重程度排序：

1. **【高｜安全】#8972** 多条工具调用路径完全跳过治理检查（`run_tool_batch`、MCP 工具、STRICT 下 `spawn_subagent`、沙箱文件工具、错误的自定义规则）。属策略绕过，无 fix PR。https://github.com/agentscope-ai/QwenPaw/issues/8972
2. **【高｜安全】#8973** 规则按字面文本匹配导致可绕过（拼写变体、TOCTOU 路径替换）。无 fix PR。https://github.com/agentscope-ai/QwenPaw/issues/8973
3. **【中高｜可用性】#8971** QwenPaw Desktop 2.3.0-post1 "Failed fetch Models"：会话页与设置页均无法加载模型，历史已配置模型也消失。影响核心使用路径，无 fix PR。https://github.com/agentscope-ai/QwenPaw/issues/8971
4. **【中｜性能】#8977** Console 聊天页流式输出时 UI 冻结数十秒；`@agentscope-ai/chat` 中的别名闭包在每次消息更新时被从头重算（v2.3.0.post1，chat 1.2.0-beta.1792133067831）。无 fix PR。https://github.com/agentscope-ai/QwenPaw/issues/8977
5. **【中｜回归】#8978** Desktop 下外链按钮点击无反应（如插件管理页"发布插件"），根因为 `window.open` 未迁移到 `openExternalLink`，#4239/#4270 修复不完整。无 fix PR。https://github.com/agentscope-ai/QwenPaw/issues/8978

**趋势判断**：4 个 bug 中有 3 个（#8971、#8977、#8978）在 v2.3.0 / 2.3.0-post1 上复现，其中 #8978 明确属于回归，说明 2.3.0 版本的发布验证覆盖不足，建议优先补一轮回归清单。

## 6. 功能请求与路线图信号

- **企查查 MCP 连接器（#8975 Issue + #8976 PR）**：希望复用现有原生 OAuth 流程，提供单一远程端点与按需统一工具发现，用户路径为"选卡片 → 系统浏览器授权 → 发现工具"。**已有配套 Draft PR**，是今日唯一"需求 + 实现"成对出现的新功能，纳入下一版本的可能性最明确，但当前为 Draft，需讨论后再推进。https://github.com/agentscope-ai/QwenPaw/issues/8975 | https://github.com/agentscope-ai/QwenPaw/pull/8976
- **托管式本地模型（#8647，配合 #8649）**：MLX 引擎 + 运行时自动更新，属较大投入的本地推理能力建设，是否进入下一版本取决于 #8649 的合入进度。
- **模型元数据兼容（#8974）**：属于 provider 层的兼容性补强，非新功能，但直接影响第三方 OpenAI 兼容模型接入体验。

## 7. 用户反馈摘要

- **真实痛点 1：模型不可用。** #8971 的用户反馈升级到 2.3.0-post1 后"以前设置的模型也找不到"，说明升级过程可能存在配置丢失或迁移问题，用户处于无法使用核心功能的状态。
- **真实痛点 2：桌面端"看起来能点但不响应"。** #8978 描述按钮"无新窗口、无报错、无提示"，属于静默失败，用户既得不到功能也得不到错误提示，体验损害明显大于一般 bug。
- **真实痛点 3：流式交互卡顿。** #8977 报告冻结达数十秒，并已定位到具体实现层面（别名闭包每次重算），反馈质量高，便于直接修复。
- **使用场景：** 桌面端 + 控制台为主，涉及插件管理、会话模型选择、系统浏览器外链跳转、MCP 生态接入（企查查）与本地模型（MLX）。
- **满意度侧面：** 今日所有 Issue ⭐ 点赞均为 0，反馈以问题报告为主，暂无正面评价样本可提炼。报告者对治理机制的深入拆解（#8972/#8973）显示存在具备安全审计能力的高价值用户。

## 8. 待处理积压

- **#7828** [OPEN] [size/XXXL] `Dev my fix`（2026-09-17 创建，已挂起约 2.5 个月）：描述为空模板，规模最大，长期占用评审注意力却无法推进。建议维护者要求补充说明或关闭重提。https://github.com/agentscope-ai/QwenPaw/pull/7828
- **#8647** [OPEN] [size/XXL] 托管 MLX 引擎（2026-11-09 创建，今日有更新但无评论）：依赖 #8649 先合入，链条较长，建议维护者明确该序列的排期以免长期悬置。https://github.com/agentscope-ai/QwenPaw/pull/8647
- **#8972 / #8973 治理缺口**：虽为今日新开，但涉及安全边界，建议即使不能立即修复也应给出回应与临时缓解建议，避免安全类反馈长期无回应。https://github.com/agentscope-ai/QwenPaw/issues/8972 | https://github.com/agentscope-ai/QwenPaw/issues/8973

---

**健康度小结**：输入侧活跃（10 条动态、含 2 名首次贡献者），输出侧停滞（0 合入、0 关闭），v2.3.0 存在多点回归与两项安全边界问题。建议优先级：① #8971 模型加载 与 #8972/#8973 治理绕过（并行处理）→ ② 合入 #8974 这类低风险小修以恢复合并节奏 → ③ 处理 #8978 回归与 #8977 性能。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-11-29

## 1. 今日速览

项目今日处于**高强度开发、但合并节奏偏慢**的状态：过去 24 小时 Issues 更新 12 条（11 条新开/活跃、1 条关闭），PR 更新达 50 条，其中 45 条仍待合并、仅 5 条合并或关闭，无新版本发布。安全与运行时正确性是绝对主线——应急停止（emergency stop）机制缺陷、MCP 工具路径校验绕过、cron 投递收件人越权、安全扫描报告的 10 个未修复漏洞共同构成今日风险面。PR 侧以 tidux 和 vadelma-agent 两位贡献者的安全加固与内存后端探索为主，多个大型 PR（size:XL）堆叠未落。整体健康度：**开发活跃度高，但安全类待合并 PR 积压明显，存在合并瓶颈**。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日无明确标记为已合并的重要 PR 摘要披露，合并/关闭共 5 条（PR）加 1 条 Issue。可确认的推进信号：

- **Issue #12719 已关闭**：`start_forwarder_rechecks_the_process_after_the_probe` 在 macOS 测试运行器上的 200ms 时序窗口导致的测试失败，已确认非 master 引入，关闭处理。链接：zeroclaw-labs/zeroclaw Issue #12719
- **PR 侧推进集中在安全加固待审队列**，尚未落地：如 #12792（gateway 管理面本地性、Gmail webhook fail-closed、限流容量、WebAuthn 隔离）、#12798（移除 zerocode 编辑器 shell 注入、私有剪贴板临时文件、Canvas CSP 加固）、#12787（引号闭合标签在 tool_call 包装器中的解析修复）。这些属于"已提交、待合并"，今日尚未转化为项目前进量。

整体判断：**代码产出充沛，但落地增量有限**，项目向前迈进的幅度主要取决于后续这批安全 PR 的合并。

## 4. 社区热点

按评论数排序的讨论焦点：

| 条目 | 评论 | 链接 |
|---|---|---|
| #9390 应急停止仅为 CLI 状态文件，运行时路径均不读取 | 6 | zeroclaw-labs/zeroclaw Issue #9390 |
| #9802 RFC：为在途与网络操作补全应急停止强制力 | 4 | zeroclaw-labs/zeroclaw Issue #9802 |
| #12570 守护进程启动挂起（海量泄漏的 `runtime-trace.tmp.*` 文件） | 3 | zeroclaw-labs/zeroclaw Issue #12570 |
| #12158 安全评审发现 10 个未修复漏洞 | 2 | zeroclaw-labs/zeroclaw Issue #12158 |
| #12067 `untrusted_guard_sensitivity` 使提示防护与泄漏检测方向相反 | 2 | zeroclaw-labs/zeroclaw Issue #12067 |

**诉求分析**：热点高度集中在**安全契约的完整性**。#9390 与 #9802 构成同一链条——应急停止目前是"有名无实"的 CLI 状态，运行时、在途工具调用、网络出口均未真正执行 `network-kill` / `domain-block`，社区要求把契约补全到共享网络出口边界。这反映用户对"安全开关必须是真开关"的强烈预期，而非文档层面的声明。#12158 的外部安全扫描（基于 fork 的冻结版本，15 项发现中 5 项已上游修复、10 项未修）表明**外部审计力量正在介入**，对维护者形成压力。所有条目 👍 均为 0，说明讨论以技术严肃性驱动、而非情绪化投票。

## 5. Bug 与稳定性

按严重程度排列：

**S1 — 工作流阻断**
- **#12570** 守护进程启动挂起：`trim_to_last_entries`（`crates/zeroclaw-log/src/writer.rs`）在任意错误下泄漏临时文件，叠加另一缺陷导致数百万 `runtime-trace.tmp.*` 堆积，启动卡死。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12570

**高危（risk:high / priority:p1）**
- **#9390** 应急停止未被任何运行时路径读取（`src/main.rs:6342` 等，`crates/zeroclaw-runtime/src/securit...`）。**相关修复线索见 PR #9440**（#9802 中提及"PR #9440 adds the first ho..."）。链接：zeroclaw-labs/zeroclaw Issue #9390
- **#12158** 10 个未修复漏洞（作者称附参考实现）。**未见对应 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12158

**S2 — 行为降级**
- **#12799** `forbidden_paths` 与 `workspace_only` 不作用于 MCP 工具参数（0.9.0 中内置文件工具与 shell 生效，MCP 路径参数不生效）。**未见 fix PR**，属沙箱绕过风险。链接：zeroclaw-labs/zeroclaw Issue #12799
- **#12810** cron `delivery.to` 接受任意收件人，`validate_delivery_config`（`crates/zeroclaw-runtime/src/cron/mod.rs`）仅校验 `channel`，任务可向 agent 对等组之外的地址发消息。**未见 fix PR**；相关方向有 PR #12271（外部对等方显式路由）。链接：zeroclaw-labs/zeroclaw Issue #12810
- **#12802** 安装级 PostgreSQL 后端下，`GET /api/status?agent=<alias>` 与 Web 仪表盘仍报 `sqlite`，与守护进程实际后端不符。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12802

**S3 — 轻微**
- **#12067** `untrusted_guard_sensitivity` 使 `PromptGuard` 与 `leak_detector` 朝相反方向移动。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12067

**UI 一致性（未标严重级）**
- **#12783** 0.8.7 中 `PairingDialog` 仍以 `maxLength={6}`、占位符 "6-digit code" 限制为 6 位，而 `PairingCodePolicy` 默认 32 位（#11648 的后续）。**未见 fix PR**。链接：zeroclaw-labs/zeroclaw Issue #12783

## 6. 功能请求与路线图信号

- **#12707 [Tracker] 守护进程持有 OIDC 刷新授权（ADR-017）**：协调设备绑定 Zerocode 会话的实现，设计基于 #12496 合并的 ADR-017 修订。**已有落地 PR #12805**（"slice 2b"，通过版本化状态机赎回刷新授权，含单飞、版本 CAS 使删除优先、轮换），纳入下一版本信号强。链接：zeroclaw-labs/zeroclaw Issue #12707 / PR #12805
- **#12709 原生本地 Turso 作为可选内存后端**：明确限定为本地 Rust 引擎、SQLite 仍为默认，非 libSQL / Turso Cloud。**已有 Draft PR #12784**，但作者明示"设计反馈用、非合并请求"，且现有引擎 pin 不满足仓库依赖策略，短期落地存疑。链接：zeroclaw-labs/zeroclaw Issue #12709 / PR #12784
- **#9802 RFC 补全应急停止强制力**：已有 #9440 作为第一步，后续需要中断可取消的在途工具工作并在网络出口执行 `network-kill` / `domain-block`，属高优先级路线图项。链接：zeroclaw-labs/zeroclaw Issue #9802
- **内存后端多元化趋势**：除 Turso 外，PR #12807 新增可选 MariaDB/MySQL 后端（含关键词召回、agent UUID 作用域），说明"内存后端可插拔"正成为明确方向。链接：zeroclaw-labs/zeroclaw PR #12807

## 7. 用户反馈摘要

- **"安全开关必须是真开关"**：#9390 报告者强调"每个引用行都在 HEAD 上打开核对、每处引用都逐字验证"，体现高质量审计型用户对安全声明与实际执行不一致的零容忍。
- **外部审计与回馈意愿**：#12158 作者对 fork 做专业安全扫描，并主动将 5 项已修复问题带源码归属回传上游，显示社区愿意共建而非仅报怨；但 10 项未修问题悬置，可能影响下游采用信心。
- **运维真实场景痛点**：#12570 的"数百万泄漏临时文件致守护进程无法启动"是生产级故障，报告者对缺陷根因（滚动裁剪错误路径泄漏临时文件）定位精确，指向日志子系统长期可靠性问题。
- **多后端部署诉求**：#12802 反映用户在生产中使用安装级 PostgreSQL，却因状态接口显示 `sqlite` 而无法信任监控面板，属"可观测性与实际不一致"类不满。
- **配对体验摩擦**：#12783 显示 UI 与策略层演进不同步，实际可用配对码长度与界面提示矛盾，影响日常使用。
- **未发现明确的满意类反馈**（数据中无正面评价内容，不做推断）。

## 8. 待处理积压

以下条目创建时间较早、至今仍 OPEN，建议维护者优先关注：

- **#9390**（创建 2026-07-26，已 4 个月，priority:p1、risk:high、status:no-stale）——应急停止形同虚设，安全核心缺口。链接：zeroclaw-labs/zeroclaw Issue #9390
- **#9802**（创建 2026-08-07，status:**blocked**、type:rfc）——应急停止强制力补全被阻塞，与 #9390 强耦合，阻塞原因值得公开说明。链接：zeroclaw-labs/zeroclaw Issue #9802
- **#12158**（创建 2026-10-31，10 个未修漏洞）——外部安全扫描结果长期未闭环，建议至少给出分诊结论。链接：zeroclaw-labs/zeroclaw Issue #12158
- **#12067**（创建 2026-10-27，security:policy）——防护与泄漏检测方向相反的配置语义问题，虽为 S3 但涉及安全策略一致性。链接：zeroclaw-labs/zeroclaw Issue #12067
- **PR 侧长期未合并**：#12641（创建 2026-11-21，Codex 订阅用量 CLI，size:XL）、#12073（创建 2026-10-27，Codex 流式重试修复）、#12116（创建 2026-10-30）、#12271（创建 2026-11-06，size:XL，堆叠于 #12116）。其中 #12073 为 provider 重试逻辑缺陷修复（流式解码失败后错误地以 `stream: false` 重试），建议优先评审。链接：zeroclaw-labs/zeroclaw PR #12073 / PR #12641 / PR #12116 / PR #12271

**健康度提示**：45 条待合并 PR 对 5 条合并的悬殊比例，叠加多条 p1/高危安全 Issue 长期悬置，提示**评审带宽是当前主要瓶颈**；建议将 #9390/#9802/#12158 三线安全闭环与对应 fix PR 排为最高优先级。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*