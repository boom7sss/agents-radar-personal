# OpenClaw 生态日报 2026-12-11

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-11 15:08 UTC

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

# OpenClaw 项目日报 · 2026-12-11

## 1. 今日速览

过去 24 小时项目维持高强度运转：500 条 Issue 更新（325 条新开/活跃、175 条关闭）与 500 条 PR 更新（291 条待合并、209 条已合并/关闭），并连续发布 3 个版本。**健康度警示**：更新量最大的议题集中在更新器与 `doctor` 相关的挂起/卡死回归（升级激活、验证阶段长时间无响应），且多条 P0 级问题来自 2026.9.x 时代、至今仍处 OPEN（如 #160959、#152804、#152992），说明更新与启动链路的稳定性债务累积较深。积极面是维护侧今日关闭了多条 P0/P1 更新阻塞问题（#152981、#193094、#214279、#205402），修复吞吐仍在。

## 2. 版本发布

- **v2026.12.8**（正式版）：150 commits · 115 PR · 37 位贡献者。发布说明与 changelog 内容一致、分两种格式呈现（完整说明见 docs.openclaw.ai/releases）。
- **v2026.12.9-beta.3**（预发布）：
  - 应用预览（Application previews）与 Gateway 解耦（#217182，@joshavant）
  - 仅管理员可创建设备安装码（#215520，@joshavant）
  - 长流式回复、已完成的 agent run、已完成的 Codex turn 不再保留过多内存
- **v2026.12.9-beta.1**（预发布）：
  - 已安装 agent 可直接在 OpenClaw 内登录 Antigravity，登录失败时会显示中断原因（#210956、#212366，@obviyus、@daniel-lxs）
  - 会话历史可检索过去的命令、失败与文件活动（#212668）

**注意事项**：所给材料未提供明确的破坏性变更与迁移步骤；beta.3 涉及管理员权限收紧（安装码创建），共享 Gateway 的多用户部署需评估权限影响。安装/更新链路方面，用户反馈显示 2026.11.x → 2026.11.10 及 2026.12.1 升级存在挂起风险（见第 5 节）。

## 3. 项目进展

今日关闭/合并的重要条目（据所给数据）：

- **PR #208616（CLOSED）**：修复更新被拒时诊断信息经脱敏后 PID 与恢复指引丢失的问题（fixes #208606），改善升级失败的可恢复性。
- **Issue #152981（CLOSED）**：Gateway 启动在 sidecars.model-runtime 挂起约 17 分钟的 P0 回归。
- **Issue #193094（CLOSED）**：托管更新在 validating 阶段耗时 3414 秒后被 SIGKILL 的 P0 更新阻塞问题。
- **Issue #214279（CLOSED）**：macOS 应用启动无菜单栏/窗口、启动被自身待处理的 Gateway 更新试用中止的 P0 问题。
- **Issue #205402（CLOSED）**：Docker 下 2026.11.8 → 2026.11.10 升级 entrypoint doctor 挂起在 "Database engines" 的 P1 问题。
- **Issue #216472（CLOSED）**：Doctor 因 FTS5 隐藏列误判 SqliteSchemaMismatchError 的 P0 问题。
- **Issue #202518（CLOSED）**：claude-cli run 在 sessions_spawn + sessions_yield 后不关闭、后续轮次复用已死会话的 P0 问题。
- **Issue #209164（CLOSED）**：Memory provenance 因单次不可信写入将整个 USER.md/MEMORY.md 移出上下文的 P2 功能缺陷。

**整体推进评估**：更新与启动可靠性是今日修复主线，多条 P0 更新阻塞项被关闭；同时 beta 线引入权限收紧与内存/登录体验改进，方向清晰。但部分关闭项的根因（如长时间验证、WAL 发布校验）仍在版本历史中反复出现，需观察后续版本是否真正收敛。

## 4. 社区热点

| 条目 | 状态 | 评论 | 诉求分析 |
|---|---|---|---|
| [#160959](openclaw/openclaw Issue #160959) Gateway 捕获大型外部插件时阻塞数分钟（2026.9.6 回归） | OPEN · P0 | 90 | 自 2026.9.29 起持续讨论，插件生成捕获逻辑导致 Gateway 事件循环被长时间阻塞，是当前最热议题，反映插件生态扩展与大包体积场景下的启动可靠性焦虑。 |
| [#178359](openclaw/openclaw Issue #178359) `doctor --fix --non-interactive` 无输出空转 15 分钟以上 | OPEN · P1 | 49 | 用户需要可预期的无人值守修复流程，当前无日志、不进入 DB 修复，直接阻断运维自动化。 |
| [#197083](openclaw/openclaw Issue #197083) 安装后 Doctor WAL 校验失败致 11.3 更新部分完成 | OPEN · P0 | 42 | 升级中途处于"新核心已激活但状态未完成"的中间态，且拒绝回滚（state-migrated-no-rollback），是用户对更新器信任度的核心痛点。 |
| [#187900](openclaw/openclaw Issue #187900) Linux 上 doctor 所有模式启动即挂起 | OPEN · P1 | 24 | 与 #178359 同属 doctor 挂起家族，平台覆盖面广。 |
| [#148707](openclaw/openclaw Issue #148707) 同会话第二次 run 顶掉进行中回合导致回复丢失 | OPEN · P1 | 24 | 会话并发控制缺陷，影响消息可靠性。 |
| [#209164](openclaw/openclaw Issue #209164) Memory provenance 静默移除 USER.md/MEMORY.md | CLOSED · P2 | 23 | 用户要求"隔离变更而非隔离文件"，安全机制与可用性的权衡讨论活跃，已关闭。 |
| [#218438](openclaw/openclaw PR #218438) 修复 WhatsApp 巴西手机号群激活识别 | OPEN · ready for maintainer | — | 属于机器人侧小修，体现频道本地化细节需求。 |

**共性判断**：社区最大声量集中在"更新器/doctor 在真实主机上的挂起"，而非新功能；这是项目健康度的核心风险面。

## 5. Bug 与稳定性

**P0（严重，影响可用性/更新）**

- **#160959** Gateway 捕获大插件时阻塞数分钟（2026.9.6 回归，90 评论，OPEN）— 无 fix PR。
- **#197083** 11.1→11.3 升级后 WAL 校验失败、更新部分完成且不可回滚（OPEN）— 无 fix PR。
- **#169844** Windows Control UI 更新卡在 Activating，计划任务被禁用、gateway 停止（OPEN）— 无 fix PR。
- **#152804** 2026.9.5 minimax-portal 模型目录丢失，报 "Unknown model"（OPEN，需人工处理）— 无 fix PR。
- **#152992** Windows 更新在 candidate snapshot 处 mkdir ENOENT（路径含非法 `?`）（OPEN）— 无 fix PR。

**P1（高，影响会话/数据）**

- **#178359 / #187900** doctor 挂起无输出（OPEN）— 无 fix PR。
- **#181662** npm update 期间 Gateway 停机约 19 分钟，且随版本增长（OPEN）— 无 fix PR。
- **#148707** 回合被顶掉导致回复丢失（OPEN）— 无 fix PR。
- **#185111** 大会话上下文读取先扫全量转写，19–25 秒/次（OPEN）— 无 fix PR。
- **#196512** Matrix E2EE crypto store 在启动中重载/停止后进入不安全终态（OPEN）— 无 fix PR。
- **#157605** 升级至 2026.9.6 后持续 CPU 240–276%（stale，OPEN）— 无 fix PR。

**P2**

- **#196802** Matrix 消息实际已送达但工具报失败，导致重复发送（OPEN）— 无 fix PR。
- **#198050** 已恢复的工具警告使静默 cron 运行被标记失败并重复报告（OPEN）— 无 fix PR。
- **#210520** 2026.12.1 更新失败报告（OPEN）— 无 fix PR。

**已有修复 PR 指向**：PR #218440 修复 agent workspace 为 home 目录时插件与启动器失效（closes #218417）；PR #218095 改善 replay 冲突提示；PR #218348 停止 Gateway 关闭后仍投递的排队系统事件。#160959、#197083 等核心问题在所给材料中未见对应 fix PR。

## 6. 功能请求与路线图信号

**有对应 PR、近期可能落地**

- **DM 私密会话不入记忆**：PR [#218361](openclaw/openclaw PR #218361) 新增 `/private`，针对健康、家庭、同事等敏感话题（关联 #218360、#200420）。P1、涉及安全边界，需充分评审。
- **按角色/个人配置与预览模型目录**：Issue [#217189](openclaw/openclaw Issue #217189)（CLOSED）提出共享 Gateway 管理员为角色或个人配置可选模型，与多租户治理方向一致，但暂无已合并 PR。
- **Antigravity 原生 ACP 聊天中展示工具调用**：PR [#218439](openclaw/openclaw PR #218439)（supersedes #214094）。
- **配置中列出的 ChatGPT 订阅模型保持可用**：PR [#218372](openclaw/openclaw PR #218372)（fixes #218342），属配置元数据场景修补。

**长期开放、尚未见实现 PR**

- **Masked Secrets**：[#10659](openclaw/openclaw Issue #10659)（P1，👍4）允许 agent 使用 API key 但不可见，防提示注入窃取凭证——安全价值高，建议列入路线图。
- **`exec` 继承 `skills.entries.*.env`**：[#31583](openclaw/openclaw Issue #31583)（P1，👍2，已有 linked PR），影响技能运行。
- **Skill Workshop 超大会话的上下文预算/跳过策略**：[#150238](openclaw/openclaw Issue #150238)（P2，👍1，已有 linked PR）。
- **消费 MCP Events 并逐事件触发 agent run**：[#166586](openclaw/openclaw Issue #166586)（已关闭，stale）。

## 7. 用户反馈摘要

- **更新器是最集中的不满来源**：用户报告升级在 validating / Activating / candidate snapshot 等阶段长时间挂起、停机时间随版本增长、部分完成后拒绝回滚（#197083、#181662、#193094、#169844、#152992、#210520）。期望是"可观测、可回滚、停机短"。
- **doctor 无人值守不可用**：`--fix --non-interactive` 与 `--lint` 在 Linux/macOS、PTY/非交互模式下均可能无输出挂起（#178359、#187900），直接阻断自动化运维。
- **可靠性优先于功能**：会话回复丢失（#148707）、Matrix 重复消息（#196802）、cron 误报失败（#198050）显示用户对消息幂等与会话状态的确定性子系统更敏感。
- **大会话与大数据量是实用场景**：231,865 事件级 Telegram 会话、约 1.3 GiB SQLite 状态、5 个 agent 数据库（#185111、#205202）表明重度个人 agent 用户已存在，性能与存储维护成为真实门槛。
- **小范围满意点**：beta.1 的 Antigravity 站内登录与会话历史检索、beta.3 的流式回复内存收敛，回应了此前体验诉求。

## 8. 待处理积压

**长期 OPEN 的 P0/P1（建议优先分诊）**

- [#160959](openclaw/openclaw Issue #160959)（P0，自 2026-09-29，90 评论）— 插件捕获阻塞 Gateway。
- [#152804](openclaw/openclaw Issue #152804)（P0，自 2026-09-19，标记 manual-only）— minimax-portal 模型目录回归。
- [#152992](openclaw/openclaw Issue #152992)（P0，stale，自 2026-09-19）— Windows 更新路径问题。
- [#169844](openclaw/openclaw Issue #169844)（P0，自 2026-10-12）— Windows 更新卡 Activating。
- [#178359](openclaw/openclaw Issue #178359) / [#187900](openclaw/openclaw Issue #187900)（P1，自 2026-10-20 / 10-29）— doctor 挂起。
- [#157605](openclaw/openclaw Issue #157605)（P1，stale，自 2026-09-24）— 高 CPU 卡在 sessions.list 物化。
- [#10659](openclaw/openclaw Issue #10659)（P1，自 2026-02-06，👍4）— Masked Secrets 长期挂起。

**长期 OPEN 的 PR**

- [#149109](openclaw/openclaw PR #149109)（P0，app: macos，自 2026-09-15，needs proof）— macOS onboarding 激活问题，已挂起近三个月。
- [#157391](openclaw/openclaw PR #157391)（自 2026-09-24，waiting on author）— 会话切换默认模型后仍沿用旧 fallback 模型。
- [#211622](openclaw/openclaw PR #211622)（自 2026-12-03，waiting on maintainer）— Discord 未提及机器人消息的进度展示。

**维护者提示**：更新/doctor 相关 P0 长期开放且反复引发新报告，建议指定单一 owner 做根因收敛（事件循环阻塞、验证阶段超时预算、WAL 发布校验），而非逐个症状修复。

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比报告（2026-12-11）

## 1. 生态全景

今日生态呈现明显的**分化态势**：以 OpenClaw 为代表的头部项目维持高强度运转（500 Issue + 500 PR 更新、3 个版本发布），但更新器/doctor 的稳定性债务持续累积；多个中小项目（NanoBot、Hermes Agent、CoPaw、ZeroClaw）处于"高提交、低合并"或"积压集中清理"状态，评审吞吐成为共同瓶颈。功能演进重心正从"新增能力"转向**可观测性（token 用量、子 agent 追踪）、会话状态一致性（锁、压缩、恢复语义）与本地/受限网络部署支持**。同时，NullClaw、IronClaw、TinyClaw、ZeptoClaw 等项目当日近乎零活动，说明生态长尾项目普遍面临维护动力不足。整体判断：**头部靠发布节奏维持势能，中腰部靠稳定性收敛积累信任，长尾缺乏持续投入。**

## 2. 各项目活跃度对比

| 项目 | Issues 更新（新开/关闭） | PR 更新（待合并/已合并或关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（325 / 175） | 500（291 / 209） | 3 个（v2026.12.8、beta.3、beta.1） | 高活跃、高产出；更新/doctor P0 债务深，修复吞吐仍在 |
| **NanoBot** | 53（4 / 49） | 229（8 / 221） | 无 | 积压治理型；关闭远超新增，健康度良好但无功能交付 |
| **Hermes Agent** | 50（50 / 0） | 50（41 / 9） | 3 个（v1.0.2、v1.0.1、canary） | 发布节奏强、缺陷反馈密集；41 条待合并为评审瓶颈 |
| **CoPaw** | 18（11 / 7） | 48（27 / 21） | 1 个 beta（v2.3.1-beta.3） | 高活跃；反馈—修复闭环快，但 XL 级 PR 长期挂起 |
| **ZeroClaw** | 38（31 / 7） | 50（48 / 2） | 无 | 贡献高、合并转化率低（2/50）；积压风险上升 |
| **LobsterAI** | 3（3 / 0） | 12（2 / 10） | 1 个（2026.12.9） | 发布收尾加固；1 个高严重度会话阻塞 Bug 无修复 |
| **NanoClaw** | 5（2 / 3） | 18（10 / 8） | 无 | 中高活跃；聚焦本地环境差异修复，响应及时 |
| **PicoClaw** | 1（1 / 0） | 4（0 / 4） | 无 | 低强度维护；仅 1 条路线图 Issue 活跃 |
| **Moltis** | 2（2 / 0） | 8（7 / 1） | 无 | 中等偏高；7 条待合并，审查端有压力 |
| **NullClaw** | 1（1 / 0） | 0 | 无 | 低位；新增 1 条静默投递 Bug，无响应 |
| **IronClaw** | 1（0 / 0，重激活） | 0 | 无 | 停滞；1 条 6.5 个月前的 CPU 100% Bug 仍 OPEN |
| **TinyClaw / ZeptoClaw** | 0 | 0 | 无 | 无活动 |

> 注：PicoClaw 与 NullClaw 侧评论数有限或缺失，热度判断依据有限。

## 3. OpenClaw 在生态中的定位

**规模优势明显**：OpenClaw 单日 500 Issue + 500 PR 更新，量级远超第二名 NanoBot（53 + 229）与 Hermes Agent（50 + 50），约相当于其余所有项目之和的数倍。这说明其拥有生态中最大的用户基数与插件贡献群体，是当前事实上的"核心参照"。

**技术路线差异**：
- OpenClaw 采用**Gateway 中心化架构**，并明确将"应用预览与 Gateway 解耦"（#217182）、"共享 Gateway 多租户治理"（#217189 角色/个人配置）作为演进方向，路线偏向可扩展的多用户托管平台。
- 相较之下，Hermes Agent 强调**桌面客户端 + Gateway/会话存储状态机**，CoPaw 强调 **Harness 执行后端切换**（内置/Codex/Claude Code），ZeroClaw 强调 **crate 拆分与 v1.0.0 路线图治理**。

**社区规模与密度对比**：OpenClaw 最热议题 #160959 达 90 条评论，远超其他项目最热条目（NanoBot #5266 仅 16 条、Hermes #147756 12 条、ZeroClaw #8891 15 条、PicoClaw #293 仅 9 条）。高评论密度既是社区活力的体现，也暴露**单个长期未解问题会持续吸走讨论资源**的风险。

**核心风险面**：OpenClaw 的社区声量**高度集中在"更新器/doctor 在真实主机上挂起"**而非新功能，多条 P0 自 2026.9.x 时代延续至今（#160959、#152804、#152992）。这意味着其规模优势伴随**更深的稳定性债务**，与中小项目"轻量快速收敛"形成鲜明对照。

## 4. 共同关注的技术方向

| 技术方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **更新/安装链路可靠性** | OpenClaw、NanoClaw、CoPaw、LobsterAI | 可观测、可回滚、停机短；NanoClaw 聚焦"本地 git/fs 配置差异"导致的更新失败，CoPaw 修复 NSIS 安装死循环，LobsterAI 重构更新对话与安装阶段 UI |
| **会话/存储状态一致性** | OpenClaw、Hermes Agent、NanoClaw、ZeroClaw、NanoBot | Hermes #155582/#147756 指向存储重构后状态机问题；NanoBot 修复锁泄漏与误归档；ZeroClaw #8794 中断丢失上下文；OpenClaw #148707 回合被顶掉 |
| **成本/Token 可观测性** | NanoBot、Hermes Agent、PicoClaw | NanoBot #5266（2 小时百万级 token 无感知）、#5298 MCP schema 预算化；Hermes #160323 tool-result 缓存标记丢失 |
| **安全默认值与凭证管理** | NanoBot、OpenClaw、CoPaw、Moltis | NanoBot #4796 `restrict_to_workspace=False` 高风险默认；OpenClaw #10659 Masked Secrets、#218361 `/private`；CoPaw #7119 主密钥文件权限；Moltis #1353 CodeQL 安全修复 |
| **子 agent / 多 agent 可观测与编排** | NanoBot、CoPaw、PicoClaw、LobsterAI | NanoBot #1955 子 agent 黑盒、#2599 配置官方化；CoPaw #9165 Harness 切换、IterationGate 预算（#9195）；PicoClaw #423 多智能体框架（WIP 关闭）；LobsterAI 统一子智能体委派 |
| **本地模型 / 受限网络部署** | NanoBot、Hermes Agent、NanoClaw、CoPaw | NanoBot Ollama 静默中断（#2293）、工具调用失效（#2829）；NanoClaw #4668 出站代理未传递；CoPaw macOS PATH 缺失（#6831） |
| **消息投递幂等/路由正确性** | OpenClaw、NullClaw、Hermes Agent、NanoClaw | NullClaw #1097 Cron 忽略 `delivery_thread_id` 静默落 General；Hermes #146426 WhatsApp 死连接仍接受发送；NanoClaw #4587 拒发记为已送达；OpenClaw #196802 Matrix 重复发送 |

## 5. 差异化定位分析

| 维度 | OpenClaw | Hermes Agent | NanoBot / CoPaw | ZeroClaw / PicoClaw | LobsterAI |
|---|---|---|---|---|---|
| **功能侧重** | 全平台 Gateway、插件生态、频道最广 | 桌面客户端 + 存储栈 + Provider 插件 | NanoBot：轻量多渠道；CoPaw：Harness 执行后端、记忆后端 | ZeroClaw：SQLite 记忆、Windows SCM、SOP；PicoClaw：路线图偏浏览器自主操作 | iOS/Android 伴生应用、8 平台 IM 斜杠命令、Cowork |
| **目标用户** | 多用户托管 / 重度个人 agent | 自托管/远程运维（VM + VNC）用户 | NanoBot：本地部署/开发；CoPaw：需要多执行后端的进阶用户 | ZeroClaw：企业/自托管、要求 v1.0 稳定；PicoClaw：嵌入式/边缘（Sipeed） | 消费级桌面 + 移动用户 |
| **架构关键差异** | 中心化 Gateway、多租户解耦 | 存储重构后状态机、Desktop 与 Gateway 分离 | NanoBot：会话/压缩/检查点；CoPaw：可插拔 Harness 与 Memory | ZeroClaw：crate 拆分、三平面记忆并行；PicoClaw：以 provider 协议重构为基础 | 发布链 + 远程同步 + SQLite 热路径优化 |
| **技术债焦点** | 更新器/doctor 挂起 | Desktop 切换卡顿、恢复循环 | NanoBot：锁泄漏、压缩误判；CoPaw：后台任务持久化 | ZeroClaw：合并转化率、记忆注入；PicoClaw：多 agent 框架未落地 | 会话卡死无法恢复 |

**关键观察**：各项目虽共享"稳定性"主题，但**技术债的具体形态高度差异化**——OpenClaw 困于更新链路、Hermes 困于存储状态机、NanoBot 困于锁与压缩、CoPaw 困于 Windows 桌面与后台持久化。这意味着跨项目的最佳实践难以直接移植，各自需独立收敛根因。

## 6. 社区热度与成熟度

**第一层：快速迭代期（高频发布 + 高活跃）**
- **OpenClaw**：3 版本/日、修复吞吐高，但稳定性债务深。
- **Hermes Agent**：v1.0.x 桌面渠道补齐，发布节奏强；41 条待合并显示评审带宽吃紧。
- **CoPaw**：beta 迭代中，反馈—修复闭环最快（半数新 Bug 当日出 PR）。

**第二层：质量巩固期（稳定收敛 + 积压治理）**
- **NanoBot**：221 条 PR 关闭、无新 release，典型"清理优先"。
- **NanoClaw**：专注消除本地环境差异，更新可靠性显著提升。
- **LobsterAI**：发布后收尾加固，同步性能与更新 UX 优化。
- **Moltis**：有明确 PR 支撑的功能队列，但合并吞吐低于提交速度。

**第三层：低速维护/待命期**
- **PicoClaw**：仅 1 条路线图 Issue 活跃，无新功能合入。
- **ZeroClaw**：贡献高但合并极低（2/50），积压风险突出。
- **NullClaw / IronClaw**：单条 Bug 待响应，IronClaw 存在 6.5 个月未闭环的 CPU 100% 问题。
- **TinyClaw / ZeptoClaw**：无活动。

**成熟度结论**：生态整体处于**"活跃度高但转化率与评审带宽普遍受限"**的阶段；真正进入"发布稳定、缺陷收敛"的生产级状态的仍限于头部少数项目。

## 7. 值得关注的趋势信号

1. **"更新/安装体验"成为个人 AI 助手的核心竞争力**：OpenClaw、NanoClaw、CoPaw、LobsterAI 四家同时将更新链路作为修复主线。对开发者的启示：更新器的可观测性（分阶段上报）、可回滚性与对宿主环境（git 配置、umask、代理、PATH）的解耦，应作为架构一等公民而非事后补丁。

2. **存储状态机是重构后的高发回归区**：Hermes 存储重构后 #155582/#147756 同源问题、NanoBot 压缩误归档、ZeroClaw 中断丢失上下文、OpenClaw 回合被顶掉，共同指向**会话生命周期的至少一次语义与崩溃恢复**尚未被系统性解决。建议引入显式状态机与去重/幂等契约。

3. **成本可观测性从"nice to have"变为"刚需"**：NanoBot #5266（百万级 token 无感知）、MCP schema 预算化（#5298）、Hermes tool-result 缓存标记丢失（#160323）表明，重度个人用户已对 token 来源、工具上下文成本敏感。**按调用粒度的用量追踪**可能成为下一版本的标配。

4. **本地/受限网络部署是未充分支持的薄弱环节**：NanoBot Ollama 工具调用失效、NanoClaw 出站代理未传递、CoPaw macOS PATH 缺失，反映主流实现默认假设"云 + 标准环境"。对自托管与隐私敏感用户的吸引力将取决于此路径的健壮性。

5. **子 agent 可观测性与编排控制成为差异化战场**：从 NanoBot 的黑盒抱怨到 CoPaw 的 Harness 切换（#9165）、LobsterAI 的统一子智能体委派，开发者需要**执行后端可插拔 + 子 agent 过程可见 + 迭代预算可控**的组合能力。

6. **安全默认值与企业约束推动架构演进**：NanoBot 的 `restrict_to_workspace=False`、OpenClaw 的 Masked Secrets 与 `/private`、ZeroClaw 的 Azure 身份认证（#7342）表明，**默认安全**与**企业策略兼容（禁 API Key、凭据作用域）**正在从前沿需求转为基线要求。

7. **治理型信号值得开发者重视**：ZeroClaw 的 v1.0.0 路线图与 crate 拆分获社区唯一点赞、PicoClaw 高优先级浏览器操作 Issue 持续 10 个月、Hermes 用户自发组织 storage-area 回归跟踪（#164106），说明**社区愿意为长期可维护性投票**，透明度与路线图沟通是留住贡献者的关键。

---

*说明：本报告严格基于所提供各项目日报材料，所有数字、Issue/PR 编号与日期均来自原文，未作外推。严重度分级与分层判断为基于描述的编辑评估。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报（2026-12-11）

## 1. 今日速览

今日项目呈现“高吞吐清理”态势：24 小时内 Issue 更新 53 条（新开/活跃仅 4 条，关闭 49 条），PR 更新达 229 条（合并/关闭 221 条、待合并 8 条），无新版本发布。关闭量远超新增量，说明维护者正在进行大规模积压治理，尤其是对 2026 年 2–10 月间长期悬置的 Issue/PR 集中收尾。活跃讨论集中在 token 消耗、子 agent 可观测性、本地模型兼容与安全默认值四个方向。整体健康度良好，但“无新 release + 高关闭量”的组合提示当前重心在稳定收敛而非功能交付。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭的 PR 主要围绕会话状态一致性、WebUI 细节与 API 资源管理：

- **会话回复丢失修复**（#7149）：附件投递后用户可能看到内部错误而非最终回复，修复了交付后 turn 提交的回复保持问题。链接: HKUDS/nanobot PR #7149
- **API 会话锁泄漏**（#6463、#6439）：OpenAI 兼容 API 为每个 `session_id` 保留永不释放的锁，调用方控制 session_id 时可无界增长内存，现已改为请求完成后释放。链接: HKUDS/nanobot PR #6463 、HKUDS/nanobot PR #6439
- **空闲压缩误归档活跃会话**（#6424、#6405、#6230）：多组修复解决 AutoCompact 在会话锁等待或 `process_direct` 长回合期间误判空闲、归档仍在运行会话的问题。链接: HKUDS/nanobot PR #6424 、HKUDS/nanobot PR #6405 、HKUDS/nanobot PR #6230
- **大工具结果导致回合中断**（#6404）：修复大型 `read_file` 结果轮次在压缩后仍超预算而中止回合的问题。链接: HKUDS/nanobot PR #6404
- **MCP 错误语义**（#6291）：MCP 资源读取与 prompt 调用失败不再被上报为成功工具执行。链接: HKUDS/nanobot PR #6291
- **检查点恢复**（#6082）：中断回合恢复时保留此前已完成的全部工具迭代，而非仅最后一次。链接: HKUDS/nanobot PR #6082
- **WebUI 修复**（#7147、#7142、#7146）与**附件发送重设计**（#7145）。链接: HKUDS/nanobot PR #7147 、HKUDS/nanobot PR #7145
- **MCP Apps 自托管（opt-in）**（#6363）：结构化结果不再进入模型上下文，自包含 HTML App 可在 WebUI 渲染。链接: HKUDS/nanobot PR #6363

整体看，项目向前推进主要体现在**稳定性与资源安全**层面（锁、压缩、检查点、错误语义），功能面增量以 WebUI 体验与 MCP Apps 为主。

## 4. 社区热点

- **#5266 token 消耗异常**（16 评论，已关闭）：用户反馈 2 小时内无显著活动却消耗百万级 token，要求可追踪每次调用的 token 来源。这是今日讨论最热议题，反映成本可观测性是核心诉求。链接: HKUDS/nanobot Issue #5266
- **#1955 子 agent 执行过程黑盒**（11 评论，已关闭）：主 agent 循环过程可见，子 agent 却不可观测。链接: HKUDS/nanobot Issue #1955
- **#1300 Matrix 频道无法启动**（10 评论，已关闭）。链接: HKUDS/nanobot Issue #1300
- **#2293 Ollama 本地 qwen2.5:14b 对话静默中断**（7 评论，已关闭）。链接: HKUDS/nanobot Issue #2293
- **#1459 模型“偷懒”不执行**（7 评论，2 👍，已关闭）：模型声称将读文件却未实际执行。链接: HKUDS/nanobot Issue #1459

背后诉求可归纳为：**成本透明、子代理可观测、本地模型/小众频道兼容**三类。

## 5. Bug 与稳定性

按严重程度排列（均已有对应处理或已关闭）：

- **高｜安全默认值** #4796：`restrict_to_workspace` 默认 `False`，文件读写/执行工具默认不受工作区限制，LLM 可访问全文件系统。链接: HKUDS/nanobot Issue #4796
- **高｜资源无界增长** #6463/#6439：API 会话锁按 session_id 累积不释放（已有 fix PR，见上）。链接: HKUDS/nanobot PR #6463
- **高｜回复丢失** #7149：附件投递后返回内部错误而非最终回复（已有 fix PR）。链接: HKUDS/nanobot PR #7149
- **中｜会话被误归档** #6424/#6405/#6230：长回合被当作空闲会话压缩（已有 fix PR）。链接: HKUDS/nanobot PR #6405
- **中｜回合异常中止** #6404：大 `read_file` 结果超预算中止回合（已有 fix PR）。链接: HKUDS/nanobot PR #6404
- **中｜MCP 失败被误报成功** #6291（已有 fix PR）。链接: HKUDS/nanobot PR #6291
- **中｜Ollama 工具调用失效** #2829：gemma4:e4b 等模型无法调用工具，疑似转发格式问题。链接: HKUDS/nanobot Issue #2829
- **中｜QQ 频道随机异常** #1396。链接: HKUDS/nanobot Issue #1396
- **中｜容器内 cron 不执行** #1165。链接: HKUDS/nanobot Issue #1165
- **低｜WebUI 标题生成失败** #6718：Kimi K3.1 Pro 下 96 token 预算耗尽导致标题停留 “Untitled”。链接: HKUDS/nanobot Issue #6718
- **低｜工作区文件复制不完成** #2061：agent 反复 list_dir/read_file 但不落盘。链接: HKUDS/nanobot Issue #2061

## 6. 功能请求与路线图信号

- **Token 用量日志** #5266：已有高热度讨论，属可观测性基础设施，易被纳入后续版本。链接: HKUDS/nanobot Issue #5266
- **MCP schema 预算化** #5298：针对大型工具集的上下文成本控制，与 #6363 MCP Apps 方向契合。链接: HKUDS/nanobot Issue #5298 、HKUDS/nanobot PR #6363
- **多轮对话保留 skill 内容** #3846（1 👍）。链接: HKUDS/nanobot Issue #3846
- **独立视觉 provider/model** #2339（3 👍，今日最高赞之一）。链接: HKUDS/nanobot Issue #2339
- **子 agent 配置官方化** #2599：缺少 config.json 添加子代理的官方示例。链接: HKUDS/nanobot Issue #2599
- **外部 agent 后端** #3436：希望 Nanobot 复用 opencode/codex 执行。链接: HKUDS/nanobot Issue #3436
- **桌面壳（菜单栏状态、通知、全局热键）** #7125：作者主动询问方向，属社区共建信号。链接: HKUDS/nanobot Issue #7125
- **异步记忆压缩/主动 GC** #2604。链接: HKUDS/nanobot Issue #2604

判断：#5266、#5298 与已合并的 MCP/会话类改动方向一致，最可能进入下一版本；#7125、#2339 属新能力，需维护者表态。

## 7. 用户反馈摘要

- **成本焦虑**：token 在无感知情况下快速消耗，用户需要按调用粒度的用量追踪（#5266）。
- **可观测性缺口**：子 agent 是黑盒，调试与信任成本高（#1955）。
- **本地模型体验不稳**：Ollama 场景下出现对话静默中断（#2293）、工具调用失效（#2829），说明本地部署路径仍是薄弱环节。
- **模型执行可靠性**：模型“说要做却不做”（#1459），用户对“声称完成”与“实际执行”的落差不满。
- **频道兼容性**：Matrix 启动失败（#1300）、QQ 随机异常（#1396）、其他 bot 消息不被处理（#1412），多渠道仍是高频摩擦点。
- **部署细节缺失**：容器内 cron 不执行（#1165）、子 agent 配置无官方文档（#2599），反映文档与示例不足。
- **正向信号**：多条高赞 Issue（#2339、#2641、#1459）表明用户愿意为体验改进投票，社区参与度健康。

## 8. 待处理积压

- **#7126 [OPEN] fix(session): 未读文件结果不进入重试摘要**（创建 12-10，仍未合并，P2）：与今日多条会话修复同源，建议优先收口。链接: HKUDS/nanobot PR #7126
- **#4796 安全默认值**：虽已关闭，但 `restrict_to_workspace=False` 属高风险默认，建议确认是否有明确的迁移/公告说明。链接: HKUDS/nanobot Issue #4796
- **长期悬置议题**：#1165（2026-02-25 创建，cron 不执行）、#1396（QQ 频道）、#1412（其他 bot 消息处理）、#2061（文件复制）均跨越约 9 个月才于今日关闭，提示历史响应周期偏长，建议建立积压分级机制。链接: HKUDS/nanobot Issue #1165 、HKUDS/nanobot Issue #1412
- **PR 冲突标记集中**：#6363、#6291、#6404、#6405、#6424、#6439、#6463 均带 `conflict` 标签，说明分支长期落后主干，后续同类修复建议尽早 rebase 以减少重复劳动。链接: HKUDS/nanobot PR #6363

---
*说明：以上内容均基于所提供的 GitHub 数据摘要，未对未列出的 Issue/PR 做推断；评论数与点赞数仅反映摘要中给出的部分条目。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报（2026-12-11）

## 1. 今日速览

过去 24 小时项目保持高活跃度：50 条 Issue 全部为新开或活跃状态（已关闭 0 条），50 条 PR 中 41 条待合并、9 条已合并或关闭，另有 3 个版本发布（v1.0.2、v1.0.1 及 canary 通道构建）。随着 v1.0.x 桌面构建补齐与 v1.0.1 汇总约 311 个自 v1.0.0 以来的 PR 进入稳定渠道，社区反馈重心明显转向 **Desktop 客户端性能、Gateway/会话存储状态机、以及插件与 Provider 兼容性**。今日可见的合并/关闭动作偏少（9 条），待合并队列积压明显，评审吞吐可能是当前主要瓶颈。整体健康度评估：**发布节奏强、缺陷反馈密集，稳定性与评审债务需重点关注**。

## 2. 版本发布

- **v1.0.2**（2026-12-10）：补丁版本，补齐 v1.0.1 遗漏的桌面构建——macOS 应用（.dmg / .zip）、Windows 安装包（x64、arm64 及通用包）、Linux AppImage（x64 与 arm64），以及 Microsoft Store 应用、Docker 与 C…（原文截断）。属分发渠道补全，摘要未提及破坏性变更或迁移步骤。
- **v1.0.1**（2026-12-10）：补丁版本，将 v1.0.0 以来合并的约 311 个 PR 汇总发布到 GitHub Release（CLI 与安装器）、Microsoft Store、Docker 与 Hermes Cloud。该窗口的完整精选说明将随 v1.1.0 发布。
- **canary.20261211T065518Z-v1.0.1**（2026-12-11）：金丝雀构建，含 Hermes Desktop 下载表（原文截断）。

> 说明：所给材料未包含破坏性变更或迁移注意事项，无法进一步确认。若用户已在旧版桌面端，v1.0.2 的价值在于拿到此前缺失的平台安装包。

## 3. 项目进展

今日标记为已合并/关闭（CLOSED）的 PR 中，可确认的有：

- **#164656**（type/security, tool/browser, tool/mcp）：新增插件目录条目 `qiksy-bridge`——为用户自有 Chrome 提供浏览器 MCP 桥接，分类 `web`、层级 `community`。该 PR 已关闭，但摘要未说明是合并还是拒绝。链接：https://github.com/NousResearch/hermes-agent/pull/164656
- **#30760**（type/bug, comp/agent, area/compression）：修复使用命名自定义 Provider（如 `custom:minimax_coding`）时上下文压缩 404 的问题，根因为 `_resolve_auto` 中裸 `custom` 与 `custom:name` 走入同一代码路径并改写了地址。该 PR 自 2026-05-23 起长期挂起后关闭。链接：https://github.com/NousResearch/hermes-agent/pull/30760

由于其余 7 条合并/关闭 PR 未在材料中列出，且 41 条待合并 PR 包含多项维护者主导的修复（见下文），今日**净推进有限**，项目前进主要体现在已发布的 v1.0.x 渠道建设上，而非新功能合入。

## 4. 社区热点

按评论数与反应数排序：

- **#147756**（P2, comp/desktop, 12 条评论）：Desktop Bot 中继将已结算回复滞留、无新 outbox 推送，重启后也不恢复认领。链接：https://github.com/NousResearch/hermes-agent/issues/147756 —— 诉求：消息投递的**至少一次语义与崩溃恢复**需闭环。
- **#155582**（P2, comp/gateway, area/sessions, 7 条评论）：Gateway 恢复循环对已退役（带 tombstone）的本地会话无限重试 `storage_unavailable`，约每 5 秒一次、已累积 3,560 行日志。链接：https://github.com/NousResearch/hermes-agent/issues/155582 —— 与 #147756 同源，指向存储重构后的**会话生命周期状态机**问题。
- **#141134**（P2, type/perf, 6 条评论）与 **#146852**（P2, type/perf, 4 条评论）：两个独立的 Desktop 切换会话卡顿报告（前者 ~2.5s、后者 0.4–1.7s，均为强制同步布局、主线程阻塞）。链接：https://github.com/NousResearch/hermes-agent/issues/141134 、https://github.com/NousResearch/hermes-agent/issues/146852
- **#146426**（P2, platform/whatsapp, 6 条评论）：WhatsApp 桥接在套接字静默死亡时仍接受发送，最长挂起 60s，30s 超时后仅打印空错误。链接：https://github.com/NousResearch/hermes-agent/issues/146426
- **#135920**（P3, feature, **👍 20**，评论仅 3）：显式“仅远程”桌面模式，防止意外启动本地后端。链接：https://github.com/NousResearch/hermes-agent/issues/135920 —— 点赞最高，说明**自托管/远程后端用户**群体诉求集中。

## 5. Bug 与稳定性

按影响面排列（除注明外均无 fix PR）：

**高（P2，影响核心路径）**
- **#155582** Gateway 对退役会话无限重试，日志爆炸——涉及存储栈回归，尚无 fix PR。链接：https://github.com/NousResearch/hermes-agent/issues/155582
- **#147756** Desktop Bot 已结算回复滞留且重启不恢复——人工回复链路可靠性问题，尚无 fix PR。链接：https://github.com/NousResearch/hermes-agent/issues/147756
- **#166580** 编辑器 MCP 握手硬编码 5s 预算，`npx <server>` 冷启动稍慢即每轮报 `acp_mcp_discovery_failed`——可复现面广（编辑器绑定会话全线不可用）。链接：https://github.com/NousResearch/hermes-agent/issues/166580
- **#94224** 超长上下文（~400k tokens）导致生成退化且 Stop 按钮失效，带 `needs-repro` 标签，长期未闭环。链接：https://github.com/NousResearch/hermes-agent/issues/94224
- **#160323** 名称含 `litellm` 的路线丢失 tool-result 缓存标记，导致工具循环不再走缓存（涉及计费）。链接：https://github.com/NousResearch/hermes-agent/issues/160323

**中（性能/平台兼容）**
- **#141134 / #146852** Desktop 切换会话强制同步布局卡顿——评估为同一类性能问题，互相可复现。链接见上。
- **#126861**（Windows）桌面打包构建因 PATH 超 cmd.exe 8191 字符上限失败。链接：https://github.com/NousResearch/hermes-agent/issues/126861
- **#146426** WhatsApp 死连接挂起 60s，队列阻塞。链接：https://github.com/NousResearch/hermes-agent/issues/146426
- **#135835** computer_use 在 GNOME/Mutter Wayland 下 shell 表面不可点击、滚动落到 shell 切换工作区——**已有 fix PR #168144**（amplogik，2026-12-11）。链接：https://github.com/NousResearch/hermes-agent/issues/135835 、https://github.com/NousResearch/hermes-agent/pull/168144

**低（P3 / 体验瑕疵）**
- **#139073** 中文语音链路不可用：STT 硬锁 `language=en`、TTS 默认 en-US 音色。链接：https://github.com/NousResearch/hermes-agent/issues/139073
- **#159425** `stt.provider: local` 在 faster-whisper 未安装时永久返回 “No STT provider available”，懒安装不可达。链接：https://github.com/NousResearch/hermes-agent/issues/159425
- **#136485** Desktop 设置 → 语音无法选择插件注册的 TTS/STT Provider（选项硬编码）。链接：https://github.com/NousResearch/hermes-agent/issues/136485
- **#130629** Desktop 编辑重发端到端损坏。链接：https://github.com/NousResearch/hermes-agent/issues/130629
- **#160847** shell 生命周期守卫误杀命令（>1 MiB 扫描上限、heredoc 路径误解析）。链接：https://github.com/NousResearch/hermes-agent/issues/160847

**CI/测试**
- **#168141**（teknium1，已 `ci-reviewed`）：Desktop 插件测试因两次写入时间戳相同使 main 变红，已修正为推进第二次写入时间戳。链接：https://github.com/NousResearch/hermes-agent/pull/168141

## 6. 功能请求与路线图信号

- **#165036**（P3）按任务选择共享持久浏览器 Profile，`local=true` 时应遵守 `browser.user_data_dir`——来自 VNC 远程运维场景。链接：https://github.com/NousResearch/hermes-agent/issues/165036
- **#135920** 仅远程 Desktop 模式（👍 20）——社区呼声最高，但暂无对应 PR，短期落地可能性有限。链接：https://github.com/NousResearch/hermes-agent/issues/135920
- **#52457** 允许选中并复制单条消息（含用户消息）。链接：https://github.com/NousResearch/hermes-agent/issues/52457

已由 PR 支撑、较可能进入后续版本的能力：

- **#168066**（teknium1，P2, ci-reviewed）：修复桌面端 “Hey Hermes” / “Hey <agent>” 唤醒词四处缺陷，使正确 agent 被唤醒——与 #136485 的语音 Provider 可选性问题同属语音链路，但后者尚无 PR。链接：https://github.com/NousResearch/hermes-agent/pull/168066
- **#166592**（P3）：`ctx.register_code_path(path)`，允许插件为 `execute_code` 注册可导入的 Python 路径。链接：https://github.com/NousResearch/hermes-agent/pull/166592
- **#167011**（P3）：新增 `vibe-cli` 社区 Provider 插件（Mistral Vibe 3.2.1 CLI）。链接：https://github.com/NousResearch/hermes-agent/pull/167011
- **#167072**（P3）：IOConnex 厂商插件（Web Search、Document Converter、Price Tracker、Agent Trust），按 commit 锁定。链接：https://github.com/NousResearch/hermes-agent/pull/167072
- **#166624**（P3）：`api_request_error` 钩子透传白名单响应头，便于插件记录限流/追踪信息。链接：https://github.com/NousResearch/hermes-agent/pull/166624
- **#168145**（P3）：`vision.outbound_image_limit` 允许用户下调重发截图上限。链接：https://github.com/NousResearch/hermes-agent/pull/168145

> 注：以上均处于 OPEN 状态，是否纳入下一版本无官方确认。

## 7. 用户反馈摘要

- **远程/无人值守部署是真实主场景**：用户明确表示“把 Hermes 跑在 VM 上、通过 VNC 才会去碰桌面”，并希望默认云端、按需本地 Profile（#165036、#135920）。这与其说是功能请求，不如说是**部署形态诉求**。
- **桌面端性能是最大不满来源**：两个独立用户分别以 CPU profile 和 trace 附件佐证切换会话卡顿（#141134、#146852），说明不是个别环境问题。
- **非英语用户体验缺口明显**：中文用户描述语音对话“牛头不对马嘴”，根因是 STT 语言硬编码与 TTS 音色默认值（#139073）。
- **插件生态在扩张但接线不完整**：插件运行时可用、设置界面却看不到（#136485），OS 级插件（#135835 Wayland）与厂商目录 PR 同时涌入，提示**插件契约与 UI 暴露需同步演进**。
- **恢复语义类缺陷重复出现**：消息中继（#147756）与 Gateway 恢复循环（#155582）共同指向存储重构（#149567）后的状态一致性问题，用户已在 #164106 中自发组织按“storage-area”范围冻结去重，属积极信号。

## 8. 待处理积压

- **#94224**（~400k tokens 退化 + Stop 失效，`needs-repro`，创建于 2026-08-24）——近四个月无结论，影响长会话可靠性。链接：https://github.com/NousResearch/hermes-agent/issues/94224
- **#52457**（消息选中复制，创建于 2026-06-25，仅 2 条评论）——低风险、低成本体验改进长期搁置。链接：https://github.com/NousResearch/hermes-agent/issues/52457
- **PR #126733**（OpenRouter 图像 API 模型补录，创建于 2026-09-28，仍 OPEN）——缺失目录导致 `aspect_ratio` / `quality` 被丢弃。链接：https://github.com/NousResearch/hermes-agent/pull/126733
- **PR #148214**（model 级关闭 reasoning 回放，创建于 2026-11-03，仍 OPEN）——对应“推理陷入重复循环被每轮重新注入”的实证案例，价值高但未见维护者响应。链接：https://github.com/NousResearch/hermes-agent/pull/148214
- **PR #161357**（PM 解释器/命名安装目录保留包，创建于 2026-11-29，仍 OPEN）。链接：https://github.com/NousResearch/hermes-agent/pull/161357
- **#164106**（storage-area 回归跟踪贴，P3）——跨平台（Windows/macOS）存储回归清单，建议维护者认领以避免重复。链接：https://github.com/NousResearch/hermes-agent/issues/164106

**维护者提示**：今日 41 条 PR 待合并，其中多条为维护者本人刚提交（#168066、#168071、#168141、#168144），评审带宽吃紧；建议优先处理**带 fix PR 的 P2 稳定性项**（#135835）与**存储栈一致性回归**（#155582 / #147756），并考虑对 #94224 补 repro 或降级归档。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-12-11

## 1. 今日速览

今日 PicoClaw 整体处于**低强度维护状态**：24 小时内无新版本发布，Issues 仅 1 条更新（新开/活跃 1 条，关闭 0 条），PR 更新 4 条且全部为关闭状态，无待合并 PR。活跃度集中在历史积压清理——两条批量合并 PR（#1560、#1559）关闭，另有 1 条 WIP 多智能体协作框架 PR（#423）与 1 条 CI 调度调整 PR（#2516）关闭。唯一活跃讨论来自长期路线图 Issue #293（自主浏览器操作，9 条评论、8 个 👍），它是今日社区互动的焦点。今日**无新 Bug 报告**，项目健康度稳定，但代码合入节奏放缓。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日共有 4 条 PR 关闭，均为**维护性/结构性推进**，无全新功能合入：

- **PR #1560** `fix: merge PR #1312 #1311 #1308`（作者 xuwei-xy）— 批量合并 3 个 open PR 的修复内容，属于积压清理性质的集成操作。
  https://github.com/sipeed/picoclaw/pull/1560
- **PR #1559** `fix: merge PR #1327 #1319 #1318 #1313`（作者 xuwei-xy）— 同上，批量合并 4 个 open PR 的修复内容。
  https://github.com/sipeed/picoclaw/pull/1559
- **PR #423** `WIP: feat: base multi-agent collaboration framework & shared context`（作者 Leeaandrob）— 基于已合并的 #213（provider 协议重构）与 #131（模型 fallback 链 + 多智能体…）构建的多智能体协作框架，含共享上下文池、agent handoff 与发现工具。该 PR 标记为 WIP 后关闭，**未合入主干**。
  https://github.com/sipeed/picoclaw/pull/423
- **PR #2516** `chore(ci): disable scheduled sync-rebase trigger`（作者 sushi30）— 移除 sync-rebase 工作流的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动触发。属 CI 维护性调整。
  https://github.com/sipeed/picoclaw/pull/2516

**评估**：今日推进幅度有限。两条批量合并 PR 体现对历史 open PR 的整理；#423 的关闭意味着多智能体协作框架方向短期内不会以原形态落地（WIP 状态下关闭，是否重开或拆分待观察）；#2516 降低了 CI 自动 rebase 的机械噪音。整体看，项目今日更偏"收口"而非"扩展"。

## 4. 社区热点

**Issue #293** `[OPEN] [priority: high, type: roadmap] Feature: Autonomous Browser Operations`（作者 Zepan）是今日唯一活跃讨论：

- 创建 2026-02-16，更新 2026-12-11，累计 **9 条评论、8 个 👍**
- 诉求：将 PicoClaw 的操作能力扩展至 Web——让 AI 直接与网站交互，包括页面导航、数据提取及后续操作
- 链接：https://github.com/sipeed/picoclaw/issues/293

**分析**：该 Issue 被标记为 `priority: high` + `type: roadmap`，且获得长达近 10 个月的持续跟踪与今日再次更新，说明**浏览器自主操作是社区最强烈的路线图诉求之一**。点赞数与评论数在今日全部动态中占压倒性比例（其余 PR 均 👍=0、无评论）。背后诉求可归纳为：用户不满足于 PicoClaw 现有的工具调用边界，希望其成为能"上网办事"的个人 AI 助手，涵盖信息采集与网页端操作执行两类场景。

## 5. Bug 与稳定性

今日**无新报告的 Bug、崩溃或回归问题**。Issues 侧仅 #293 一条路线图类功能请求，无稳定性相关条目。PR #1560、#1559 虽为 `fix:` 前缀，但摘要表明其为批量合并既有 PR 的集成操作，非针对今日新增缺陷。稳定性维度今日无风险信号。

## 6. 功能请求与路线图信号

今日明确的功能请求仅 1 条：

- **Issue #293 — Autonomous Browser Operations**（`priority: high`, `type: roadmap`）

结合已有 PR 判断：该需求**目前没有对应的实现 PR**（今日 4 条关闭 PR 均与浏览器自动化无关；#423 为多智能体协作框架，已关闭）。因此短期内纳入下一版本的可能性取决于维护者对路线图的排期，而非现成代码推进。建议关注该 Issue 后续是否被拆分出子任务或关联实现 PR。

另一个间接信号：**多智能体协作框架（PR #423）** 以 WIP 状态关闭。其描述的共享上下文池、agent handoff 等能力若被重提或拆分，可能成为中期路线图的一部分，但当前不宜视为已纳入排期。

## 7. 用户反馈摘要

基于现有材料，仅能从 Issue #293 提炼有限反馈：

- **真实痛点/使用场景**：用户希望 PicoClaw 能直接与网站交互——导航页面、提取数据并执行操作。这指向"AI 主动上网完成任务"的使用场景，而非仅做被动响应。
- **态度倾向**：8 个 👍 与 9 条评论显示明确的正向期待，属"想要且持续关注"类别。
- **不满意/未满足点**：当前能力边界未覆盖 Web 自主操作，用户通过路线图 Issue 表达该缺口。

> 说明：今日 Issues 评论内容未在提供的数据中给出具体文本，故不对评论细节做推断；以上仅基于 Issue 标题、标签、摘要与互动量。

## 8. 待处理积压

- **Issue #293**（2026-02-16 创建，至今仍 OPEN）— 高优先级路线图需求，已存在约 10 个月仍未落地实现 PR，属**长期未闭环的高价值条目**，建议维护者给出排期说明或里程碑归属。
  https://github.com/sipeed/picoclaw/issues/293
- **PR #423**（2026-02-18 创建，2026-12-10 关闭）— 多智能体协作框架以 WIP 关闭，涉及共享上下文池等核心能力。若该方向仍具价值，建议以 issue 形式记录设计意图或拆分重开，避免设计成果随 PR 关闭而流失。
  https://github.com/sipeed/picoclaw/pull/423
- 批量合并 PR #1560、#1559 引用了多个原始 PR（#1312/#1311/#1308、#1327/#1319/#1318/#1313），这些底层 PR 的最终合入状态与修复内容建议维护者复核，确保积压清理未遗漏。
  https://github.com/sipeed/picoclaw/pull/1560 ｜ https://github.com/sipeed/picoclaw/pull/1559

---

*本日报仅基于所提供的 PicoClaw GitHub 数据生成，未引入数据外信息；PR 评论数在源数据中标注为 undefined，故未作解读。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-11

## 1. 今日速览

项目今日处于**中高活跃、以稳定性收敛为主**的状态：过去 24 小时 5 条 Issue 更新（3 条关闭）、18 条 PR 更新（8 条已合并或关闭，10 条待合并），无新版本发布。本日主线是**消除开发者本地环境差异导致的更新与测试失败**——`tag.gpgsign`、`fetch.prune`、`umask 002` 三类本地 git/文件系统配置问题对应的修复 PR 全部关闭。同时，代理环境下 per-group 镜像构建失败（#4668）已由 @carstenf 同步提交修复 PR #4669，响应及时。积压方面存在多个跨月未合并的功能类 PR（如 #3726、#4600），维护者审阅带宽仍是主要瓶颈。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日关闭/合并的 8 条 PR 集中于修复 `/update-nanoclaw` 与测试套件对环境配置的隐式依赖，显著提升了跨主机可验证性：

- **#4567** [CLOSED] `fix(update): create the backup tag with tag.gpgSign disabled` — 修复启用 `tag.gpgsign` 时更新流程在 prepare 阶段失败。对应 Issue #4566。https://github.com/nanocoai/nanoclaw/pull/4567
- **#4618** [CLOSED] `test(release): run the release target guard without the developer's git config` — 使 release 目标检查测试不受 `fetch.prune=true` 等全局配置影响。对应 Issue #4616。https://github.com/nanocoai/nanoclaw/pull/4618
- **#4091** [CLOSED] `test(group-skills): pin the fixture file mode so the copy test is umask-independent` — 使 `src/group-skills.test.ts` 在任意 umask 下通过。对应 Issue #4074。https://github.com/nanocoai/nanoclaw/pull/4091
- **#4288** [CLOSED] `fix(setup): count a webhook Slack as set up in verify` — Verify 现在能将 webhook 模式的 Slack 识别为已配置，而不再仅认 Socket Mode。https://github.com/nanocoai/nanoclaw/pull/4288
- **#4146** [CLOSED] `test(stale): pin the web-flow branch to the author date` — 保护 `stale.yml` 的 `answered` 任务在 web-flow 提交场景下的行为。https://github.com/nanocoai/nanoclaw/pull/4146

**整体判断**：今日合并内容均为缺陷修复与测试健壮性提升，无面向用户的新能力落地；项目在"更新可靠性"这一核心路径上向前推进了一步，安装与更新相关的失败面明显收窄。

---

## 4. 社区热点

今日数据中未提供任何 PR/Issue 的评论数（显示为 `undefined`），**无法基于评论量判断真实讨论热度**。仅能依据 👍 标注识别轻度用户关注：

- **Issue #4074** [CLOSED] 👍 1 — group-skills 测试硬编码文件模式 644，在 umask 002 下失败并阻断 `/update-nanoclaw` 校验。是今日唯一有正面反馈的条目。https://github.com/nanocoai/nanoclaw/issues/4074

其余条目 👍 均为 0。**诉求分析**：用户反馈集中于"标准环境之外的个人机器配置"，说明项目在开发者/自托管场景下的环境假设偏窄，测试与更新脚本亟需与宿主环境解耦。

> 最长期待合并的 PR 为 **#3726**（2026-09-06 创建，已超三个月），其次为 **#3144**（2026-07-28 创建，已于 2026-12-10 关闭）。https://github.com/nanocoai/nanoclaw/pull/3726

---

## 5. Bug 与稳定性

按严重程度排列：

**高｜阻断更新流程**
- **Issue #4668** [OPEN] per-group 镜像构建忽略宿主出站代理，导致 `install_packages` / `--rebuild` 在 apt-get 阶段失败（v2026.11.0，Ubuntu 24.04，Docker 29.1.3 rootless）。**已有 fix PR：#4669**（`fix(container): per-group image build forwards the host proxy settings`）。https://github.com/nanocoai/nanoclaw/issues/4668 ｜ https://github.com/nanocoai/nanoclaw/pull/4669

**中｜更新流程失败（已修复）**
- **Issue #4566** [CLOSED] 启用 `tag.gpgsign` 时 `/update-nanoclaw` 在 prepare 阶段失败 → 已由 PR #4567 修复。https://github.com/nanocoai/nanoclaw/issues/4566
- **Issue #4074** [CLOSED] group-skills 测试硬编码 644，umask 002 下失败并阻断 validate → 已由 PR #4091 修复。https://github.com/nanocoai/nanoclaw/issues/4074

**低｜本地测试环境相关**
- **Issue #4616** [CLOSED] `release.test.ts` 在 `fetch.prune=true` 下本地失败（macOS）→ 已由 PR #4618 修复。https://github.com/nanocoai/nanoclaw/issues/4616
- **PR #4666** [OPEN] `.claude/scheduled_tasks.lock` 被误纳入版本库，导致在检出目录中使用 Claude Code 调度器时 `/update-nanoclaw` 拒绝运行。https://github.com/nanocoai/nanoclaw/pull/4666

**注**：以上均为环境配置类缺陷，未见到崩溃、数据损坏或安全类问题报告。

---

## 6. 功能请求与路线图信号

待合并 PR 中有多条新能力，与 Issue 诉求直接对应：

- **Issue #4665** [OPEN] `add-supermemory-tool`：为每个 agent group 提供语义化召回（由 supermemory 团队成员提出），并指出当前注入文件仅限 `docs/memory.md:54` 两处、agent 需依赖链接跳转。**暂无对应 PR**。https://github.com/nanocoai/nanoclaw/issues/4665
- **PR #4600** [OPEN] `/add-webrouter-tool`：通过本地 MCP server 实现无密钥网页搜索与公开页面读取，在当前 agent 镜像上叠加 Docker 层。https://github.com/nanocoai/nanoclaw/pull/4600
- **PR #3726** [OPEN] `/add-proton-mail`：以源码构建的 Proton Mail Bridge 作为通道（arm64 / x86）；作者说明经评审后该 PR 仅保留 skill 部分，adapter 与测试不在此 PR。https://github.com/nanocoai/nanoclaw/pull/3726
- **PR #4650** [OPEN] Linear 通道可选启用 Agents API（`LINEAR_MODE=agent-sessions`），支持 @ 提及与指派，而非对每条评论作答。https://github.com/nanocoai/nanoclaw/pull/4650
- **PR #4660** [OPEN] agent-runner：一次 safeguard 拒绝后，Claude 会话转入 fallback，需 `/clear` 才能恢复；该 PR 使其可自动恢复。https://github.com/nanocoai/nanoclaw/pull/4660

**纳入下一版本的判断**：以上均无发布时间承诺。从成熟度看，#4600、#4660 与 Issue #4668 的修复属较可能近期合入的范围；#4665 尚无实现 PR，短期落地可能性最低。

---

## 7. 用户反馈摘要

- **更新链路的脆弱性是最集中的痛点**：多条 Issue 指向同一路径——`/update-nanoclaw` 在非默认环境中失败（#4074 阻断 validate、#4566 阻断 prepare、#4666 使更新被拒绝运行）。
- **网络受限环境缺乏支持**：Issue #4668 描述主机仅能通过出站代理访问互联网，而 per-group 镜像构建未传递任何 build args，导致 `--rebuild` 不可用。
- **通道能力的"未完成态"**：PR #4288 暴露 webhook 模式 Slack 在 verify 中不被计为已配置；PR #4587 暴露 WhatsApp adapter 在 `sock.sendMessage` 抛错时仍将消息记入内存记录，问题在于被拒发送会以"已送达"形式抵达宿主。https://github.com/nanocoai/nanoclaw/pull/4587
- **记忆能力表达受限**：Issue #4665 指出注入的文档文件仅两处，agent 语义检索依赖链接跳转，用户期望"按含义检索"。
- **满意信号有限但存在**：#4074 获 1 个 👍，说明修复被直接受益者认可。

---

## 8. 待处理积压

建议维护者优先关注以下长期未合并条目：

| 条目 | 状态 | 创建时间 | 说明 |
|---|---|---|---|
| [#3726](https://github.com/nanocoai/nanoclaw/pull/3726) `/add-proton-mail` | OPEN | 2026-09-06 | 已超三个月；作者称评审后已裁剪为仅 skill，需明确是否推进 |
| [#4484](https://github.com/nanocoai/nanoclaw/pull/4484) `fix(update): 切换前检查快照空间` | OPEN | 2026-11-19 | 修复切换先停服务再检查空间的问题，涉及服务中断风险，建议优先评审 |
| [#4587](https://github.com/nanocoai/nanoclaw/pull/4587) `fix(whatsapp): 拒发不再记为已送达` | OPEN | 2026-11-28 | 涉及消息状态正确性，带 `follows-guidelines` 标签 |
| [#4600](https://github.com/nanocoai/nanoclaw/pull/4600) `/add-webrouter-tool` | OPEN | 2026-11-30 | 功能型 skill，需确认 Docker 层方案的维护成本 |
| [#4665](https://github.com/nanocoai/nanoclaw/issues/4665) supermemory 记忆工具 | OPEN | 2026-12-11 | 今日新开，尚无 PR，但属明确能力缺口 |

另：PR #4667 为镜像刷新机器人提交（`v2026.11.0-20261211T0711`），替换 agent 镜像 digest，属常规自动化维护，建议按例行流程合并。https://github.com/nanocoai/nanoclaw/pull/4667

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报 · 2026-12-11

## 1. 今日速览

- 过去 24 小时项目活跃度**低**：仅 1 条 Issue 更新，PR 更新 0 条，新版本 0 个。
- 唯一动态是一条新开的 Bug 报告（#1097），涉及 Cron 定时任务的消息投递目标错误。
- 无代码合并、无版本发布，项目当日无功能推进。
- 该 Bug 具有“静默失败”特征（状态报 `ok` 但投递到错误位置），对依赖 Cron + Telegram 主题路由的用户影响较大，建议优先响应。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日无合并或关闭的 PR，项目功能面未见推进。当日没有代码层面的进展记录可评估。

## 4. 社区热点

- [Issue #1097](nullclaw/nullclaw Issue #1097) — **Cron delivery ignores `delivery_thread_id`，消息落入 General 主题而非指定论坛主题**
  - 作者：hermesraffnet｜创建并更新于 2026-12-11｜评论 0｜👍 0
  - 这是今日唯一的讨论来源，但尚无评论与反应，暂未形成社区热议。

背后的诉求：用户依赖 Cron 任务按 `delivery_thread_id` 将结果精确投递到 Telegram 论坛群的指定子主题，用于多主题分流/团队协作场景。当前行为打破了这一路由契约。

## 5. Bug 与稳定性

按严重程度排列：

| 严重度 | 问题 | 状态 | 链接 |
|---|---|---|---|
| 中–高 | Cron 任务忽略 `cron.json` 中的 `delivery_thread_id`，消息被投递到论坛群的 General（根）主题；且运行状态仍报 `ok`、无投递错误——属于静默失败，用户难以察觉 | OPEN，无 fix PR | [Issue #1097](nullclaw/nullclaw Issue #1097) |

说明：由于该问题不阻断任务执行（仅投递位置错误），未构成服务中断，但会误导依赖主题路由的下游流程，且因无错误上报而增加排查成本。

## 6. 功能请求与路线图信号

今日无新增功能请求。唯一 Issue 属于缺陷修复范畴，而非新功能。由于无相关 PR，暂无法判断其是否会被纳入下一版本；从影响面看，修复投递目标解析并补充投递错误上报是可预期的方向。

## 7. 用户反馈摘要

基于今日唯一 Issue（暂无评论，仅提取报告者描述）：

- **使用场景**：用户在 Telegram 论坛群中配置 Cron agent 任务，希望通过 `delivery_thread_id` 将结果定向投递到指定主题。
- **痛点**：实际投递落点为 General 主题，与配置不符。
- **不满意之处**：投递失败未被上报，cron 运行状态显示 `ok`，掩盖了问题，需用户自行发现。
- 满意度信号：无可提取的正/负面评价数据（0 评论、0 反应）。

## 8. 待处理积压

今日数据未提供长期未响应的 Issue 或 PR 列表，无法据实列出积压项。当前需关注的即时待处理项为 [Issue #1097](nullclaw/nullclaw Issue #1097)：创建当日、零评论、零指派，建议维护者尽快确认并给出定位结论。

---

**项目健康度小结**：当日无发布、无 PR 流转，活跃度处于低位；新增 1 条中等严重度的静默投递 Bug，尚无修复动作。建议维持者对 #1097 优先分诊，以恢复 Cron 主题路由的可靠性并补充投递错误可见性。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报（2026-12-11）

## 1. 今日速览
项目今日活跃度较低：过去24小时无 PR 更新、无新版本发布，仅有 1 条 Issue 有更新，且该更新是将一个 5 月提交的 QA 问题重新激活。项目整体处于停滞或维护待命状态，无代码层面的推进动作。当前唯一值得关注的是 Issue #4030，一个指向高 CPU 占用与 Discord 通道失效的稳定性问题，已存在评论互动但尚无 fix PR。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日无合并或关闭的 PR，项目在代码合并与功能推进维度上无前进。待合并 PR 数量为 0，说明当前没有在途的开发工作等待评审。

## 4. 社区热点
今日唯一有更新的条目为 Issue #4030（评论数 1，👍 0）：
- [#4030 [QA] Discord channel stops replying while ironclaw stays active with tokio workers pinned at 100% CPU](https://github.com/nearai/ironclaw/issues/4030)

该 Issue 虽反应度低，但它是今日唯一社区互动点。背后的诉求集中在：Discord WASM 通道与工具执行（`build_software`）场景下的资源泄漏或死循环，导致 tokio worker 占满 CPU，进而使通道停止响应。评论数为 1 表明有初步讨论，但热度有限。

## 5. Bug 与稳定性
按严重程度排列：

- **高**：Issue #4030 —— Discord channel 停止回复，同时进程仍存活且 tokio workers CPU 占用达 100%。影响 Discord WASM 通道与 `build_software` 工具执行路径。复现步骤基于 systemd 运行环境，版本/提交 `030cfeb0`，QA 测试日期 2026-05-25。**当前无 fix PR**。此问题属于功能性不可用叠加资源耗尽，可能影响长时运行部署的稳定性，建议优先定位 tokio 任务阻塞点。

今日未报告崩溃或回归类问题。

## 6. 功能请求与路线图信号
今日无明确的新功能请求。Issue #4030 为缺陷/QA 类问题，不构成路线图信号。因无在途 PR，暂无证据可判断任何需求将被纳入下一版本。

## 7. 用户反馈摘要
从 Issue #4030 可提炼的真实使用场景与痛点：
- **使用场景**：用户以本地克隆方式运行 IronClaw，并通过 systemd 作为服务托管，涉及 Discord 通道与 `build_software` 工具执行。
- **痛点**：服务表面“存活”但实际通道失联，且 CPU 资源被 tokio worker 占满，属于典型的隐性问题，难以从外部直观判断。
- 今日无新增满意/不满意反馈样本，评论内容细节未在提供材料中展开。

## 8. 待处理积压
- [#4030](https://github.com/nearai/ironclaw/issues/4030) 创建于 2026-05-25，直至 2026-12-11 才有更新，跨度约六个半月，且仍为 OPEN、无 fix PR。这是一个长期滞留的稳定性问题，建议维护者确认是否已排查根因、是否需要补充复现信息或指派负责人。

---

**健康度小结**：今日数据表明项目处于低活跃窗口期（0 PR、0 release、1 Issue 更新），无新增开发动能；主要风险集中于一个长期未闭环的高负载 Bug（#4030），其缺乏 fix PR 是当前稳定性的主要待办项。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-12-11

> 数据来源：github.com/netease-youdao/LobsterAI 过去 24 小时活动

---

## 1. 今日速览

项目今日处于**高强度迭代状态**：过去 24 小时 PR 更新 12 条，其中 10 条已合并/关闭（多为 `release/2026.12.10` 发布链上的关联 PR），2 条待合并；同时发布 2026.12.9 版本，带来 iOS/Android 原生伴生应用、8 平台 IM 斜杠命令、Cowork 审批停靠栏与统一子智能体委派等重量级特性。Issues 侧新增 3 条，全部处于开启状态，含 2 个 Bug 与 1 个功能请求，均已收到 1 条评论，响应及时。整体看，**发布收尾与稳定性修复并行**，项目健康度良好，但今日无 Issue 关闭，存量问题消化压力小幅上升。

---

## 2. 版本发布

### LobsterAI 2026.12.9

- **核心新特性**：
  - 原生 **iOS 与 Android 伴生应用**（移动端首次官方支持）
  - 覆盖全部 **8 个消息平台的跨平台 IM 斜杠命令**
  - **内联 Cowork 审批停靠栏**（inline approval dock）
  - **统一子智能体委派**机制
  - 云同步与上下文压缩（compaction）的重大改进
- **破坏性变更**：所给发布说明片段**未披露**破坏性变更信息，无法确认是否存在。
- **迁移注意事项**：材料中**未提供**升级迁移指引，建议维护者补充发布说明全文与升级须知。

> 注：上述内容基于提供的发布摘要（What's Changed 片段被截断），完整 Highlights 与变更清单未覆盖。

---

## 3. 项目进展

今日合并/关闭的 PR 主要围绕**发布流程、更新体验与远程同步稳定性**三条主线推进：

**更新体验重构（发布 UX）**
- [#3384](https://github.com/netease-youdao/LobsterAI/pull/3384) `feat(app-update)`：将 `AppUpdateStageCard` 替换为单列 `AppUpdateDialog`，含头部元信息、高亮提示、可滚动更新日志与吸底状态栏，并新增重启后"新增功能"提示。
- [#3380](https://github.com/netease-youdao/LobsterAI/pull/3380) `feat(app-update)`：新增 `AppUpdateInstallStage`（verifying / installing / relaunching）与实时安装阶段上报，统一更新阶段 UI。

**远程同步与 Cowork 稳定性**
- [#3383](https://github.com/netease-youdao/LobsterAI/pull/3383) `feat(remote)`：自定义/预设 Agent 配置云同步与历史会话同步解耦，开启云同步即可跨设备保留工作区 Agent。
- [#3373](https://github.com/netease-youdao/LobsterAI/pull/3373) `fix(remote)`：消除 `RemoteSyncTargetStore` 的 O(S×M) 全表扫描与 `RemoteSyncAdmissionStore` 的 O(N²/32) 临时 B 树排序，强化初始化与同步范围。
- [#3377](https://github.com/netease-youdao/LobsterAI/pull/3377) `fix(remote,cowork)`：缓存预编译 SQLite 语句、基于 `schema_version` / `data_version` 校验的 schema 元数据，优化同步热路径并简化 fork 标题展示。
- [#3381](https://github.com/netease-youdao/LobsterAI/pull/3381) `fix(remote,cowork)`：新增远程轮次恢复诊断（结构化 `unknownReason`）与停靠栏会话恢复提示。
- [#3378](https://github.com/netease-youdao/LobsterAI/pull/3378) `fix(dsh)`：清理消息编辑/回滚失败时遗留的 DSH fork 会话，抑制游离的恢复日志。

**发布整合**
- [#3385](https://github.com/netease-youdao/LobsterAI/pull/3385)：将 `release/2026.12.10` 合入 `main`，含自 `main` 以来的 **18 个 PR / 63 次提交，无合并冲突**。
- [#3376](https://github.com/netease-youdao/LobsterAI/pull/3376)、[#3374](https://github.com/netease-youdao/LobsterAI/pull/3374)：无摘要内容，信息有限。

**评估**：今日进展集中在"可感知体验"（更新对话、安装进度、跨设备同步）与"同步性能/一致性"两大方向，属于版本发布后的收尾加固，向前推进幅度中等偏上；核心 AI 能力层面（子智能体、Cowork）以稳定性补丁为主。

---

## 4. 社区热点

今日材料中**所有 Issues/PR 的评论与点赞数据均偏低或缺失**（Issues 均为 1 条评论、0 👍；PR 评论数为空），未出现明显高热度讨论串。相对值得关注的是三个新开 Issue：

- [#3379](https://github.com/netease-youdao/LobsterAI/issues/3379) 任务卡死后无法继续使用的状态机死锁问题
- [#3375](https://github.com/netease-youdao/LobsterAI/issues/3375) 文件选择器默认目录错误
- [#3371](https://github.com/netease-youdao/LobsterAI/issues/3371) Agent 自定义头像诉求

**诉求分析**：用户关注点聚焦于**日常交互链路的细节打磨**（输入框附件、任务中断可恢复、多 Agent 可辨识度），而非新增大能力，说明产品已进入"易用性深水区"。

---

## 5. Bug 与稳定性

按严重程度排序：

| 严重度 | Issue | 问题 | Fix PR 状态 |
|---|---|---|---|
| **高** | [#3379](https://github.com/netease-youdao/LobsterAI/issues/3379) | 任务卡死后点击停止，**无法发送新消息，也无法删除该条历史**——会话级阻塞，影响可用性 | 未见对应 fix PR |
| **中** | [#3375](https://github.com/netease-youdao/LobsterAI/issues/3375) | "添加文件"Electron 对话框默认打开系统"下载"目录而非工作区 cwd；**根因已定位**（`defaultPath` 渲染层未传、主进程未读） | 未见对应 fix PR，但修复路径明确，成本低 |

**相关待合并修复（非上述 Issue 直接对应）**：
- [#3382](https://github.com/netease-youdao/LobsterAI/pull/3382) `fix(cowork)`：修复含 `İ`（U+0130）等 Unicode 文本时，任务内容搜索能命中消息但摘要遗漏匹配词的问题（ASCII 片段定位偏移）。**待合并**。
- [#3372](https://github.com/netease-youdao/LobsterAI/pull/3372) `fix(mcp)`：修复粘贴 Markdown 行内代码包裹的 MCP URL 时误将结尾反引号纳入 URL（生成 `...%60`）。**待合并**。

**稳定性小结**：#3379 为今日唯一高严重度问题且无在途修复，建议优先跟进；#3375 已有清晰根因，属"快修"候选。

---

## 6. 功能请求与路线图信号

- **Agent 自定义头像** — [#3371](https://github.com/netease-youdao/LobsterAI/issues/3371)：当前仅支持约 30 个内置 SVG 图标且无配色维度，用户希望支持**上传自定义图片**（首选）及**图标+配色**（低成本补充），以提升列表/会话/协作卡片中的可辨识度。涉及 `agents.icon` 字段、多智能体侧边栏与协作卡片。

**路线图判断**：材料中**尚无 PR 直接实现该功能**。但今日合并的 [#3383](https://github.com/netease-youdao/LobsterAI/pull/3383) 已打通"自定义 Agent 配置的云端同步"，头像作为 Agent 配置的一部分具备跨设备同步的基础设施，若纳入优先级，"图标+配色"方案成本较低，可能更早落地；上传图片需考虑存储与同步，节奏更靠后。

---

## 7. 用户反馈摘要

从今日 Issues 提炼的真实用户声音：

- **场景**：用户多在**具体项目目录内的会话工作区**中作业（#3375），以及**长时任务执行**场景（#3379）。
- **痛点**：
  1. 任务中断后会话"锁死"，既不能继续输入也不能清理历史（#3379）——中断恢复路径缺乏逃生口，与今日合并的"停靠栏会话恢复提示"([#3381](https://github.com/netease-youdao/LobsterAI/pull/3381)) 属同一类可靠性主题，但该 PR 未必覆盖此场景；
  2. 文件添加路径割裂，深目录需逐层点击（#3375）；
  3. 多 Agent 辨识度不足，头像维度单一（#3371）。
- **满意度信号**：提出者明确标注环境为 **LobsterAI 2026.12.9（Windows 桌面端）** 并"已在客户端实测确认"，说明用户对新版本有实际使用与验证意愿；所有 Issue 均在 1 天内获得 1 条评论，社区响应体验正面。
- **材料中未包含 Issues 评论正文**，故无法进一步提炼评论中的具体态度与建议。

---

## 8. 待处理积压

**今日待合并 PR（2 条）**：
- [#3382](https://github.com/netease-youdao/LobsterAI/pull/3382) `fix(cowork)` Unicode 搜索摘要修复 — 2026-12-11
- [#3372](https://github.com/netease-youdao/LobsterAI/pull/3372) `fix(mcp)` MCP URL 反引号修复 — 2026-12-10

两条均为小而明确的正确性修复，建议尽快 review 合并。

**待响应 Issue（3 条全开，今日 0 关闭）**：
- [#3379](https://github.com/netease-youdao/LobsterAI/issues/3379) 高严重度会话阻塞 Bug — 应最优先分配
- [#3375](https://github.com/netease-youdao/LobsterAI/issues/3375) 低风险快修，根因已定位
- [#3371](https://github.com/netease-youdao/LobsterAI/issues/3371) 功能请求，需产品侧排序

**说明**：所给数据仅覆盖过去 24 小时窗口，**无法识别长期未响应的历史积压项**；若需完整积压清单，需补充更长时间跨度的 Issue/PR 年龄数据。

---

*本日报严格基于提供的 GitHub 数据生成；发布说明与 PR 摘要存在截断，相关细节以原文为准。*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报（2026-12-11）

## 1. 今日速览

今日无新版本发布，项目处于活跃迭代期。过去 24 小时共有 2 条 Issue 新开、8 条 PR 有更新，其中 7 条待合并、1 条关闭（#1353 安全修复），合并吞吐偏低、待审查队列偏高。值得注意的是，两条新 Issue 均已有对应修复 PR：Issue #1362 对应 PR #1364，体现了较快的响应速度。整体活跃度评估为：**中等偏高，但审查端存在压力**——PR 积压数量大于每日关闭量。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日唯一关闭的 PR：

- **#1353 [CLOSED] fix(security)**（作者 penso，2026-12-07 创建，2026-12-10 关闭）
  https://github.com/moltis-org/moltis/pull/1353
  修复了多项 CodeQL 代码扫描告警，涉及路径处理、DOM 渲染、子进程参数构造、Webhook 载荷反序列化、加密 nonce 初始化及凭据传输等安全面。这是今日对项目健康度最具正向意义的推进，直接降低了安全风险面。

其余 7 条 PR 仍待合并，项目功能推进主要处于「待落地」而非「已交付」状态。

## 4. 社区热点

今日数据中**无评论、无点赞、无反应数记录**，各 Issue/PR 的点赞均为 0、评论数为 0 或未提供，因此不存在实质意义上的讨论热点。从更新活跃度看，以下两项最受关注：

- **PR #1330 feat(discord): ingest inbound document attachments**（2026-11-26 创建，2026-12-11 更新）
  https://github.com/moltis-org/moltis/pull/1330
  已持续更新两周半，是当前存续最久且仍在活跃的 PR。
- **PR #1344 feat(desktop): rebuild desktop app on Moonframe**（2026-12-07 创建，2026-12-11 更新）
  https://github.com/moltis-org/moltis/pull/1344
  涉及桌面端整体重建，属架构级改动。

**诉求分析**：两者共同指向「输入多样性」与「客户端形态」两条主线——用户希望 Agent 能真正拿到各类文件，而不仅限于语音和图片；同时希望桌面端与 Web UI 功能对齐。

## 5. Bug 与稳定性

按严重程度排列：

**【中等】#1362 [OPEN] [bug] Web UI 因广告拦截器封锁 `branding.js` 而卡在 "disconnected"**
https://github.com/moltis-org/moltis/issues/1362
（作者 cmdr-sapphire，2026-12-10）
根因明确：`branding.ts` 被 `app.tsx` 与 `login-app.tsx` 静态导入，产出名为 `branding.js` 的 chunk，易被广告拦截规则误伤，导致 Web UI 脚本启动失败、被判定为断开连接。影响所有安装广告拦截器的用户，属可复现的功能不可用问题。
**已有 fix PR**：#1364，见下。

**【低-待评估】PR #1360 所述的 Coqui TTS 误触发**
https://github.com/moltis-org/moltis/pull/1360
在普通文本聊天中产生非请求的 TTS 尝试，并弹出红色 `provider 'coqui' not configured` 警告。该 PR 通过修复关联 Issue #1114 处理此问题，说明该缺陷先前已存在于积压中，今日处于修复待合入状态。

今日无崩溃、无回归问题上报。

## 6. 功能请求与路线图信号

- **#1363 [OPEN] [enhancement] 从 Settings 浏览公共 MCP 服务器**
  https://github.com/moltis-org/moltis/issues/1363
  用户希望在设置页内直接发现并接入公共 MCP 服务器，减少手动配置成本。**目前无对应 PR**，属新增需求，短期内纳入下一版本的可能性取决于维护者排期。
- **PR #1361 feat(channels): 可配置触发词的 word 提及模式**（Fixes #1297）
  https://github.com/moltis-org/moltis/pull/1361
  面向群聊共享场景，支持 `mention_mode = "word"`、`mention_word`、`mention_match`（`start`/`contains`）。
- **PR #1359 feat(discord): stream_mode 仅发送最终回复**
  https://github.com/moltis-org/moltis/pull/1359
  解决工具调用轮次中中间文本（计划、重试、"let me check…"）被推送到 Discord 的噪音问题。
- **PR #1358 feat(tools): 可选 Context 网页搜索提供方**
  https://github.com/moltis-org/moltis/pull/1358
  Brave 仍为默认，不新增依赖。
- **PR #1344 桌面端基于 Moonframe 重建**，主打与 Web UI 全功能对齐及单一代码库双构建模式。

**判断**：已有 PR 的 #1361、#1358、#1359 具备较清晰的落地路径，最有可能进入下一版本；#1363 尚无实现，属路线图候选。

## 7. 用户反馈摘要

今日 Issue 与 PR 均无评论数据，以下痛点提炼自 Issue/PR 正文描述：

- **接入环境干扰**：用户发现广告拦截器会静默破坏 Web UI 启动（#1362），这是一个容易被开发者忽略的真实使用环境问题，也暗示当前脚本命名与启动失败提示缺乏韧性。
- **附件覆盖不全**：Discord 场景下，PDF、文本、Office 文件、压缩包、视频等附件此前被直接丢弃，Agent 只看到标题或空正文（#1330），反映多模态输入的完整性缺口。
- **对话输出噪音**：Discord 回复始终流式输出，工具调用之间的中间文本污染频道（#1359），说明用户对交互克制性有明确期待。
- **群聊激活方式僵化**：共享群频道中的 bot 需要更灵活的唤醒方式（#1361）。
- **配置与发现成本**：用户希望降低 MCP 服务器接入门槛（#1363）。

未记录到明确的满意度表述。

## 8. 待处理积压

建议维护者优先关注：

- **PR #1330（Discord 文档附件摄入）**：2026-11-26 创建，已逾两周仍为 OPEN 且持续更新，是当前最老的活跃 PR，长期滞留可能消耗贡献者积极性。
  https://github.com/moltis-org/moltis/pull/1330
- **PR #1344（桌面端 Moonframe 重建）**：架构级改动，涉及面广，需要设计层面的明确审阅意见，避免长期悬置。
  https://github.com/moltis-org/moltis/pull/1344
- **Issue #1363（公共 MCP 服务器浏览）**：无 PR、无评论、无点赞，主动跟进可判断是否值得列入路线图。
  https://github.com/moltis-org/moltis/issues/1363

**健康度提示**：当前 7 条 PR 待合并、1 条关闭，合并吞吐低于提交速度；且多条 PR（#1360、#1361、#1364）集中在少数贡献者手中，建议关注审查负载分配。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报 · 2026-12-11

> 数据来源：CoPaw (github.com/agentscope-ai/CoPaw) 提供的 GitHub 数据。注：数据中 Issues/PR 链接与 Release 变更条目指向 `agentscope-ai/QwenPaw` 仓库，本文按原文保留。

## 1. 今日速览

- 过去 24 小时 Issues 更新 18 条（新开/活跃 11、关闭 7），PR 更新 48 条（待合并 27、已合并/关闭 21），并发布 beta 版本 v2.3.1-beta.3，整体活跃度处于高位。
- 关闭的 7 条 Issue 以桌面端历史上报的 bug 与提问为主（含 NSIS 安装死循环、双开终止后端等），显示积压清理在推进。
- 待合并 PR 达 27 条，其中多条为当日新建的问题修复，反馈—修复闭环速度较快；但也有 size/XL 以上大型 PR 长期挂起。
- 同日新开多处 Bug（IterationGate 迭代预算、后台任务记录丢失、上下文溢出未分类等），集中暴露在运行时与渠道集成层。

## 2. 版本发布

**v2.3.1-beta.3（Beta）** — [Release 页面](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.3.1-beta.3)

- 变更条目（原文）：
  - `ci(nightly)`：每晚验证 release 桌面构建（[PR #9020](https://github.com/agentscope-ai/QwenPaw/pull/9020)）
  - `fix(release)`：从已验证的桌面产物中恢复 beta.2（[PR #9041](https://github.com/agentscope-ai/QwenPaw/pull/9041)）
  - `fix(recovery)`：条目在原材料中截断，无法确认具体内容
- 配套发布流程：自动创建安装验证 Issue [#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208)，要求各平台在发布后 4 小时内（截止 2026-12-11 12:30 UTC）完成安装验证。
- 破坏性变更与迁移注意事项：所给材料中未提及，无法确认。

## 3. 项目进展

今日已合并/关闭的代表性 PR：

- [PR #7119](https://github.com/agentscope-ai/QwenPaw/pull/7119) `fix(security)`：主密钥文件改为仅所有者可读权限写入，修复 `secret_store` 持久化密钥时的权限契约问题。安全类修复，优先级高。
- [PR #8630](https://github.com/agentscope-ai/QwenPaw/pull/8630) `fix(channels)`：渠道部分更新时保留 `enabled` 状态，避免"仅更新凭据"的保存操作把渠道静默关闭、停止接收消息。
- [PR #9201](https://github.com/agentscope-ai/QwenPaw/pull/9201) / [PR #9202](https://github.com/agentscope-ai/QwenPaw/pull/9202)：Windows 平台测试稳定性修复（迁移夹具连接未关闭导致 WinError 32、文件替换期间读取插件事件）。
- Issue 侧关闭：[#6534](https://github.com/agentscope-ai/QwenPaw/issues/6534)（Windows NSIS 安装器"仍在运行"检查误匹配自身导致安装死循环）、[#8000](https://github.com/agentscope-ai/QwenPaw/issues/8000)（Windows 双开无单实例保护）、[#7339](https://github.com/agentscope-ai/QwenPaw/issues/7339)（桌面端流式生成自动滚动开关）、[#7312](https://github.com/agentscope-ai/QwenPaw/issues/7312)（`execute_shell_command` 因继承 stdin 管道挂起）。

**整体判断**：今日推进集中在安全加固、渠道状态一致性与 Windows 桌面端/测试基础设施。这些多为"降低故障面"的修复，而非新能力扩展；功能面进展主要停留在待合并 PR（见第 6 节）。

## 4. 社区热点

- [Issue #9126](https://github.com/agentscope-ai/QwenPaw/issues/9126) `[CLOSED][invalid]` IterationGate 达到上限后绕过最终总结 — 6 条评论，今日讨论最多。作者随后以 [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) 重开同一问题（OPEN，1 条评论）。诉求核心：steer 消息续接与普通工具调用共用 `cur_iter`，续接持续消耗迭代预算，达到上限后只输出 Gate 文案而无最终总结。
- [Issue #9070](https://github.com/agentscope-ai/QwenPaw/issues/9070) `[enhancement]` 将 harness 生成的文件隔离到 `.qwenpaw/` 目录 — 长期活跃的功能请求，反映真实项目接入时的可用性困扰。
- [PR #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) `feat(harness)`：允许在单个会话内切换内置 agent / Codex / Claude Code 执行 Harness（size/XXXL，OPEN）。这是今日体量与影响面最大的功能型 PR。
- **背后诉求分析**：热点集中在"多 agent 编排与执行控制"——迭代预算如何计、执行后端如何切换；以及"与用户工作区共存的整洁性"（#9070）。

## 5. Bug 与稳定性

按严重程度排列（严重程度为基于描述的判断）：

| 级别 | Issue | 问题 | 状态 / 是否有 fix PR |
|---|---|---|---|
| 高 | [#9206](https://github.com/agentscope-ai/QwenPaw/issues/9206) | 后台任务记录仅存内存，重启即丢；完成事件从不回推提交任务的会话（2.3.1b3 仍存在，2.3.0 首现） | 已有 [PR #9207](https://github.com/agentscope-ai/QwenPaw/pull/9207)（OPEN） |
| 高 | [#9183](https://github.com/agentscope-ai/QwenPaw/issues/9183) | 纯视频回退未识别 provider 403 `video_not_available`，会话永久卡死 | 已有 [PR #9198](https://github.com/agentscope-ai/QwenPaw/pull/9198)（OPEN） |
| 高 | [#9209](https://github.com/agentscope-ai/QwenPaw/issues/9209) | STRATA 的 400"上下文窗口不足"未被归类为 context overflow，Scroll 恢复逻辑不触发 | 已有 [PR #9210](https://github.com/agentscope-ai/QwenPaw/pull/9210)（OPEN） |
| 中高 | [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195) | IterationGate 到上限后无最终总结（#9126 重开） | 未见 fix PR |
| 中 | [#9194](https://github.com/agentscope-ai/QwenPaw/issues/9194) | Gemini provider 在 MCP 工具 schema 含废弃参数元数据时抛 ValidationError（main @8095e1697 仍复现） | 未见 fix PR |
| 中 | [#9188](https://github.com/agentscope-ai/QwenPaw/issues/9188) | repeat-until 调度混用 UTC 截止时间与本地起始时间被拒 | 已有 [PR #9205](https://github.com/agentscope-ai/QwenPaw/pull/9205)（OPEN，首次贡献者） |
| 中 | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) | macOS 本地 Whisper 显示 "ffmpeg: 已禁用"：后端 PATH 不含 `/opt/homebrew/bin` | 已有 [PR #9212](https://github.com/agentscope-ai/QwenPaw/pull/9212)（OPEN） |
| 中 | [#9102](https://github.com/agentscope-ai/QwenPaw/issues/9102) | `runner_process` 插件 worker 无可用日志，stderr 转发破坏 UTF-8 | 未见 fix PR |
| 低-中 | [#9204](https://github.com/agentscope-ai/QwenPaw/issues/9204) | Docker 部署（2.2.2-post1，端口 8088）控制台频繁启动失败 | 未见 fix PR（提问类） |

观察：今日新报 Bug 中约半数在数小时内即出现对应 PR，响应链路通畅；#9194、#9102、#9195 尚无关联修复，为当前主要缺口。

## 6. 功能请求与路线图信号

- **Harness 内切换执行后端**（[PR #9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)）：Console 按会话保存 Harness 与模型选择，支持可选 Harness 插件自带连接与模型设置。体量 XXXL、OPEN，是下一版本候选中最接近可用形态的功能。
- **`.qwenpaw/` 目录隔离**（[#9070](https://github.com/agentscope-ai/QwenPaw/issues/9070)）：将 harness 生成文件集中隔离，属高频可用性诉求；材料中未见对应 PR，短期落地可能性有限。
- **PowerContext 记忆后端升级**（[PR #8376](https://github.com/agentscope-ai/QwenPaw/pull/8376)，首次贡献者、Under Review、XXXL）：对齐 PowerContext v1.6.2，复用 profile、主题记忆、原子记忆与经验来准备回合。已进入评审，具备纳入条件但周期偏长。
- **llama-server 进程收养与绑定**（[PR #8935](https://github.com/agentscope-ai/QwenPaw/pull/8935)，Under Review、XXL）：`setup_server()` 目前只复用自身拉起的进程，该 PR 扩展为收养已在运行的本地模型服务。
- 桌面端流式自动滚动的可配置化（[#7339](https://github.com/agentscope-ai/QwenPaw/issues/7339)）今日已关闭，属已消费需求。

## 7. 用户反馈摘要

- **版本分布广，老版本修复需回溯**：反馈来自 1.1.9、2.0.1、2.1.0-beta.2、2.2.1、2.2.2-post1、2.3.0.post1、2.3.1b2/b3 等多个版本，桌面端（Windows/macOS）为主要反馈平台。
- **Windows 桌面体验是最大痛点来源**：安装器死循环（#6534）、双开终止首个实例（#8000）、shell 命令因 stdin 管道挂起（#7312）、verbatim 路径 `\\?\` 损坏媒体与 QQ 附件投递（输入见 PR #9197）。修复方向已有对应 PR/关闭记录。
- **平台可执行文件环境不一致**：macOS 从 Finder 启动时后端 PATH 缺失 Homebrew 路径（#6831），说明 GUI 启动与终端启动的环境差异影响本地能力可用性。
- **部署形态带来运维摩擦**：Docker + 端口穿透场景下控制台启动失败（#9204）；后台任务无持久化与完成通知（#9206）直接影响长任务使用信心。
- **正向信号**：用户在 #9070 中明确表示"整体对 QwenPaw harness 很满意"，反馈集中在整洁性等可用性细节，而非核心功能缺失；多个 issue 由社区成员自行定位根因（含源码版本比对），社区参与质量较高。

## 8. 待处理积压

- [PR #8376](https://github.com/agentscope-ai/QwenPaw/pull/8376) — 创建于 2026-10-22，首次贡献者，XXXL，仍处 Under Review（近 50 天）。大型社区贡献长期挂起易挫伤贡献意愿。
- [PR #8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) — 创建于 2026-11-16，XL，修复后台启动期间过早接受会话导致 run 卡住（关联 #8746），OPEN 近一个月。
- [PR #8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) — 创建于 2026-11-26，XXL，Under Review，本地模型服务进程管理。
- [Issue #9102](https://github.com/agentscope-ai/QwenPaw/issues/9102)（2026-12-06）与 [Issue #9194](https://github.com/agentscope-ai/QwenPaw/issues/9194)（2026-12-10）— 均已在 main 复现且暂无 fix PR，建议优先排期。
- [Issue #6831](https://github.com/agentscope-ai/QwenPaw/issues/6831)（2026-08-08）— 存在约 4 个月，今日才出现修复 PR #9212，建议纳入当期合并窗口以免再次搁置。

---

**数据说明**：本文所有版本号、Issue/PR 编号、日期、评论数与作者信息均来自所提供材料；摘要中截断处（Release 的 `fix(recovery)` 条目、PR #9202 描述）已如实标注。严重程度分级与"整体判断"为基于描述的编辑评估，非项目官方结论。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-11

## 1. 今日速览

项目保持高强度开发：24 小时内 38 条 Issue 更新（新开/活跃 31、关闭 7）、50 条 PR 更新，但**仅 2 条 PR 合并/关闭**，48 条仍在待合并状态，PR 审阅吞吐明显落后于提交速度。讨论焦点集中在持久记忆（Persistent Memory）板块，相关 tracker #8891、新 Bug #13267 和多个记忆类 PR 同日活跃。今日无新版本发布，路线图 tracker #12712（v1.0.0）继续维护。整体判断：**贡献活跃度高，但合并转化率偏低，积压风险上升**。

---

## 2. 版本发布

今日无新版本发布。

---

## 3. 项目进展

今日 PR 侧合并/关闭仅 2 条，且未出现在展示的 15 条高活跃 PR 中，无法确认具体推进内容。从活跃 PR 列表可观察到的推进方向：

- **持久会话能力**：#10407（为持久 Chat 会话增加可选的四条有界 prompt 附件，SQLite 存储、重启保留、TTL 清理）为长期开放的大型 PR，今日仍有更新。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/10407
- **记忆系统可观测性**：#13271（记录每轮 consolidation 写入的 key，并在 done 帧返回 turn id）、#13270（`/ws/chat` 支持 `consolidate_memory=false`）今日新开，与 Issue #13267 的缺陷修复直接对应。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13271 、https://github.com/zeroclaw-labs/zeroclaw/pull/13270
- **新 Provider 接入**：#13272 新增 AI/ML API（OpenAI 兼容）Provider 与 web search 后端。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13272
- **Windows 支持**：#13238 新增一等公民 SCM 服务模式（svc-install/start/stop/status/uninstall），基于已合并的 #13097 TOKEN_OWNER 修复。链接：https://github.com/zeroclaw-labs/zeroclaw/pull/13238

整体评估：方向明确（记忆、会话持久化、多通道、平台化），但今日实际落地增量有限。

---

## 4. 社区热点

| 条目 | 评论 | 说明 |
|---|---|---|
| [#8891 Persistent memory 三平面 parity tracker](https://github.com/zeroclaw-labs/zeroclaw/issues/8891) | 15 | 跨多 PR 的持久记忆协调 tracker，标记 risk:high、p2；快照显示尚有 7 个开放项（4 Issue + 3 PR） |
| [#9779 `[sop] sops_dir` 默认值不生效](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) | 9 | SOP 子系统因 `is_some()` 门控而在使用文档默认值时完全不加载 |
| [#8794 中断 agent 会抹掉工具调用与思考上下文](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 8 | 标记 S1，工作流被阻塞 |
| [#12712 通往 v1.0.0 的路线图](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) | 7（👍1） | 定义发布顺序与目标日期，替代 FND-001 §6 版本计划 |
| [#12697 拆分 zeroclaw-runtime 为更小 crate](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) | 7（👍1） | 架构治理类 tracker |

**诉求分析**：讨论热度高度集中于**记忆子系统的可信度与可运维性**，以及**运行时上下文的保真度**（中断即丢失）。同时 v1.0.0 路线图和运行时拆 crate 两个治理型 tracker 获得唯一的两枚 👍，说明社区关注项目长期可维护性而非单一功能。

---

## 5. Bug 与稳定性

按严重程度排列：

**S1 / 工作流阻塞**
- [#8794 停止 agent 导致工具调用与思考从上下文中被清除](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)（web dashboard UI，runtime/daemon）。未见对应 fix PR。

**S2 / 行为退化**
- [#13267 默认无 embedder 时，consolidation 与 agent 自身存储的 core/daily 记忆从不注入会话](https://github.com/zeroclaw-labs/zeroclaw/issues/13267)。**已有对应 PR #13271、#13270**。
- [#13259 agent 通过 shell 工具执行的 `zeroclaw` 命令使用 `~/.zeroclaw` 而非 `--config-dir` 指定目录](https://github.com/zeroclaw-labs/zeroclaw/issues/13259)。无 fix PR。
- [#12710 Containerfile `check` 阶段在 StageX 镜像中测试步骤失败，且无 workflow 构建该 stage](https://github.com/zeroclaw-labs/zeroclaw/issues/12710)。无 fix PR。

**S3 / 次要**
- [#10828 `openai-codex --device-code` 使用过时设备授权端点并返回 404](https://github.com/zeroclaw-labs/zeroclaw/issues/10828)（v0.8.5 上复现）。无 fix PR。

**今日关闭**
- [#13133 Slack Socket Mode 无客户端存活检测，静默死连接可永久挂起读循环（曾观测 28 小时静默中断）](https://github.com/zeroclaw-labs/zeroclaw/issues/13133) — 已关闭。
- [#12968 会话选择器显示话题摘要](https://github.com/zeroclaw-labs/zeroclaw/issues/12968) — 已关闭。
- [#12899 通过 `/agent/<alias>/new` 链接新建 Web 会话](https://github.com/zeroclaw-labs/zeroclaw/issues/12899) — 已关闭。

---

## 6. 功能请求与路线图信号

- **写权限 WebUI 凭据管理与作用域密钥引用**（#12373）：评论中给出 2026-12-10 依赖图，其基础为 secret backend/catalog、作用域凭据授权与工具权限 UI 的服务端强制契约。关联 PR #12459（OIDC 会话浏览器语音）目前标记 `do-not-merge`、`status:blocked`。纳入可能性取决于底层 secret backend 落地。
- **Remote Files 工具**（#12690，RFC）：Rust 实现，操作者在 WebUI 注册命名远程根目录并显式授予 agent 文件操作权限，与 #12373 的凭据授权体系同源，具备成组推进的基础。
- **Telegram 公开 bot 模式**（#13253）：新增 `trusted_groups = ["*"]` 与 `trusted_dm_users = ["*"]` 的仅授权模式，不附带 peer 或审批权限。
- **Azure OpenAI 身份认证**（#7342）：面向禁止 API Key 认证的 Azure 订阅策略，已标记 accepted。
- **退役 Lucid 记忆后端**（#9644）：目标 v0.9.1，配置迁移至 SQLite 后端；已标记 in-progress。

**版本窗口判断**：#9644 明确指向 v0.9.1；#12712 正在重排 v1.0.0 前的发布顺序。Quickstart 凭据采集修复 PR #12865 属低风险补全，较可能短期进入主线。

---

## 7. 用户反馈摘要

- **记忆不可见即不存在**：#13267 作者指出，在默认 `embedding_provider = "none"`（纯关键词召回）下，会话永远看不到已 consolidate 的记忆——用户对"存了但用不上"的体验明确不满，这也解释了 #8891 tracker 15 条评论的持续关注。
- **配置文档与实现不一致伤害运维信任**：#9779 的痛点在于操作者"按文档配置"，结果 SOP 引擎静默不加载，属于配置类静默失败。
- **中断即丢失上下文是最强挫败点**：#8794 描述停止 agent 后思考与工具调用全部不被计入上下文，S1 定级反映其阻塞真实工作流。
- **企业环境约束真实存在**：#7342 指出 Azure 订阅策略禁止 API Key 认证，诉求为身份认证；#13259 反映多实例/自定义配置目录场景下 CLI 与 agent 配置目录不隔离。
- **公网暴露通道需要更细的权限粒度**：#13253 用户希望以"仅授权"方式开放公开 bot，而非放宽整体外部访问。
- **贡献者侧流程摩擦**：#12518 中贡献者被 GitHub 拒绝更新 assignee 权限，请求维护者代为设置，属协作流程层面的不满。

---

## 8. 待处理积压

**长期开放且风险等级高的 Issue**
- [#8891](https://github.com/zeroclaw-labs/zeroclaw/issues/8891)（创建于 2026-07-09，risk:high）— 持久记忆 tracker 已持续 5 个月，仍有多 PR 待落地。
- [#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779)（2026-08-06，p1、accepted、risk:high）— SOP 默认目录不生效，4 个月未修复。
- [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)（2026-07-07，p1、S1、risk:high）— 上下文丢失，超 5 个月无 fix PR。
- [#9644](https://github.com/zeroclaw-labs/zeroclaw/issues/9644)（2026-08-01）— Lucid 后端退役，标称 v0.9.1 目标但仍在 in-progress。
- [#7342](https://github.com/zeroclaw-labs/zeroclaw/issues/7342)（2026-06-07）— Azure OpenAI 身份认证，已接受超半年未实现。
- [#10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828)（2026-09-13，p1）— OpenAI 设备授权端点 404。

**长期未合并的大型 PR**
- [#10407](https://github.com/zeroclaw-labs/zeroclaw/pull/10407)（2026-08-27 创建，size:XL、risk:high）— 持久会话 prompt 附件，已开放约 3.5 个月。
- [#9420](https://github.com/zeroclaw-labs/zeroclaw/pull/9420)（2026-07-26，size:XL、risk:high）— Anthropic 存储式 OAuth profile，近 5 个月未合。
- [#11676](https://github.com/zeroclaw-labs/zeroclaw/pull/11676)（2026-10-12）— 替换会话 transcript 时丢失 `created_at`，影响 `GET /api/sessions/{id}` 一致性。
- [#11510](https://github.com/zeroclaw-labs/zeroclaw/pull/11510)、[#11730](https://github.com/zeroclaw-labs/zeroclaw/pull/11730)、[#11727](https://github.com/zeroclaw-labs/zeroclaw/pull/11727)（均为 2026-10-03/10-14 创建，标 `needs-author-action`）— maintainer 已反馈，等待作者响应。

**提醒**：今日 48 条 PR 待合并、"needs-author-action"与"status:blocked"标签在多个大型 PR 上叠加，建议优先清理三件套——S1 上下文丢失、SOP 默认值、以及在 3 个月以上 XL PR 中择一推进，以恢复合并转化率。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*