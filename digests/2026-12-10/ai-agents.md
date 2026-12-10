# OpenClaw 生态日报 2026-12-10

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-10 14:29 UTC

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

# OpenClaw 项目日报 · 2026-12-10

> 数据来源：OpenClaw GitHub 仓库（github.com/openclaw/openclaw）过去 24 小时数据。本文所有内容均基于给定数据，未补充外部信息。

---

## 1. 今日速览

项目今日处于**高强度维护状态**：24 小时内 Issues 更新 500 条（新开/活跃 395、关闭 105），PR 更新 500 条（待合并 336、已合并/关闭 164），并发布 2 个版本（v2026.12.9-beta.2、v2026.12.7）。活跃度很高，但结构性问题明显——待合并 PR 数是已合并/关闭的两倍，说明审查与合并是当前瓶颈。同时，多条 P0/P1 级崩溃与卡死类 Issue 仍处于 OPEN 状态（如 Gateway 事件循环阻塞、doctor 挂起、内存泄漏），稳定性是当前项目健康度的主要拖累项。

---

## 2. 版本发布

### v2026.12.9-beta.2（Beta）
- **Git 重装保留未推送提交**：从分支重装时保留未推送的 commit（#216574、#216559）。
- **包更新回滚保护**：若系统服务无法启动新的 Gateway，包更新将回滚到上一版本（#215144）。
- **Backup**：发布说明中该项内容被截断，无法确认具体变更。

### v2026.12.7（正式版）
- 含 209 个 commit、178 个 PR、50 位贡献者。
- 发布说明与 changelog 内容相同、以两种格式呈现，详见官方文档链接（数据中被截断）。

**破坏性变更 / 迁移注意事项**：给定材料中**未提及**明确的破坏性变更或迁移步骤，不做推断。值得注意的是 v2026.12.9-beta.2 的“启动失败自动回滚”属于提升升级安全性的变更。

---

## 3. 项目进展

给定数据未提供今日合并/关闭的 PR 明细（最新 PR 列表仅展示 OPEN 与少数 CLOSED 条目，且未含合并摘要）。可确认的关闭情况：

- **#217554 [CLOSED]** 将 Control UI 发布版 CSS 控制在 gzip 预算内（Closes #217553）。
- **#217586 [CLOSED]** 模板文本即时显示、避免重复加载目录（状态为 waiting on author）。
- **#96242 [CLOSED]** 多条独立路径导致 Telegram 重复消息（P1）。
- **#168955 [CLOSED]** 2026.10.1 Windows 启动回归（ready ~1030s vs ~410s）。
- **#210913 [CLOSED]** Google AI Ultra 计划 OAuth 登录 403 被阻断。

**整体判断**：已合并/关闭 164 条，说明修复流水线在运转；但由于缺少逐条合并明细，无法量化“向前迈进多少”，建议后续日报补充合并 PR 列表。

---

## 4. 社区热点

按评论数排序的讨论焦点：

| Issue | 标题要点 | 评论 | 链接 |
|---|---|---|---|
| #160959 | Gateway 捕获大型外部插件时事件循环阻塞数分钟（2026.9.6 回归） | 90 | openclaw/openclaw Issue #160959 |
| #178359 | `doctor --fix --non-interactive` 空转 15+ 分钟无输出 | 41 | openclaw/openclaw Issue #178359 |
| #192547 | 降低受限 ARM64 主机上的 Gateway 启动内存 | 32 | openclaw/openclaw Issue #192547 |
| #168955 | Windows 启动回归（已关闭） | 25 | openclaw/openclaw Issue #168955 |
| #143017 | 持久会话五种重写前缀方式（实测 21.3M 缓存写 token） | 24 | openclaw/openclaw Issue #143017 |
| #209164 | Memory provenance 静默移除 USER.md / MEMORY.md | 22 | openclaw/openclaw Issue #209164 |
| #187900 | Linux 上 doctor 无限挂起 | 22 | openclaw/openclaw Issue #187900 |

**诉求分析**：热点高度集中在三类问题——(1) **启动/Doctor 性能与挂起**（#160959、#178359、#187900、#168955），用户对“无输出等待”极度不满；(2) **资源占用**（#192547、#181432 内存问题）；(3) **提示缓存与上下文经济性**（#143017）。此外，**Memory provenance 相关讨论**（#209164、#205456）反映用户对“整份记忆文件被一刀切移出上下文”的安全性设计有强烈异议。

PR 侧值得关注的审阅热点（状态 ready for maintainer look）：
- #216914 将插件节点命令纳入安全审计发现（P2，安全敏感）。
- #217688 acpx 长原生轮次保活与停滞恢复（P2，crash-loop）。
- #217645 / #217646 Control UI 重连后从陈旧位置恢复历史的问题。

---

## 5. Bug 与稳定性

### P0（最高）
- **#160959** Gateway 捕获大型外部插件时事件循环阻塞数分钟（2026.9.6 回归）— OPEN，标签含 `no-new-fix-pr`，**未见 fix PR**。90 条评论，讨论最热。
- **#152981** Gateway 启动在 sidecars.model-runtime 处挂起约 17 分钟并超时（工作区插件）— OPEN，无 fix PR。
- **#162211** 启动阻塞事件循环 40–200s，健康监控误判为断连并升级为重启循环— OPEN，无 fix PR。
- **#141413** macOS 应用对使用 SecretRef 的本地 Gateway 省略 token — OPEN，无 fix PR。

### P1
- **#178359** doctor 修复准备阶段空转 15+ 分钟无输出（macOS）— OPEN，`needs-info`。
- **#187900** doctor 在所有模式下无限挂起（Linux）— OPEN。
- **#181432** 基线 RSS 约 1.9 GB 及 SQLite 事务超时（2026.10.5，较 2026.9.4 从 ~300MB 暴涨）— OPEN。
- **#182369** Gateway 堆外 RSS 每小时增长 ~0.1 GiB 直至重启，内部 rss_threshold 监控从不触发— OPEN。
- **#185111** 大会话上下文读取在应用限制前扫描完整 transcript（19–25s 延迟）— OPEN。
- **#144336** 延迟配置重载重启（SIGUSR1）关闭步骤失败— OPEN。
- **#148789** 模型回退链在会话级失败时耗尽所有候选并错误归因— OPEN。

### 已回归/已关闭
- **#168955** Windows 启动回归（已关闭）。
- **#96242** Telegram 重复消息（已关闭）。

**有 fix PR 关联的**：#150238（标注 `linked-pr-open`）、#127195（`linked-pr-open`）、#137110（`linked-pr-open`）。其余多数高危项标签为 `no-new-fix-pr`，**修复缺口显著**，是维护者最需优先分诊的部分。

---

## 6. 功能请求与路线图信号

| Issue | 需求 | 信号 | 链接 |
|---|---|---|---|
| #217189 | 按角色/个人查看与配置模型目录（共享 Gateway 管理员） | 2026-12-09 新提，讨论热 | Issue #217189 |
| #6615 | exec-approvals 增加 denylist（👍8，最受支持） | 有产品决策与安全审查需求 | Issue #6615 |
| #76493 | `mcp.servers[].env` 支持 SecretRef 对象（👍6） | 安全秘钥管理刚需 | Issue #76493 |
| #150238 | Skill Workshop 经验回顾的上下文预算/跳过策略 | 标注 `linked-pr-open`，**较可能近期落地** | Issue #150238 |
| #137110 | Telegram 消息工具支持 sendDice | `linked-pr-open` | Issue #137110 |
| #127195 | 统一错误文案缺少 reason code | `linked-pr-open` | Issue #127195 |
| #143387 | Android 通知体验优化 | 状态更新：仅提案，暂不推进 | Issue #143387 |

**纳入下一版本可能性判断**：带 `linked-pr-open` 的 #150238、#137110、#127195 落地概率相对更高；高赞但缺实现的 #6615、#76493 仍取决于产品与安全决策。

---

## 7. 用户反馈摘要

- **性能痛点最集中**：启动耗时、doctor 挂起、内存膨胀（从 ~300MB 到 1.9GB RSS）反复出现在多条独立报告中，跨 Windows/Linux/ARM64/macOS 多平台复现，说明是系统性问题而非个例。
- **“无声等待”不可接受**：多条 Issue 强调“无输出运行 15+ 分钟”“无限挂起”，用户需要的是可观测的进度反馈。
- **Memory provenance 设计引发不满**：#209164 与 #205456 指出单次 `untrusted` 写入会把整份 USER.md / MEMORY.md 移出上下文，用户要求“隔离变更而非隔离整个文件”，并询问如何重新信任。#205456 获 1 个 👍。
- **成本意识增强**：#143017 以 21.3M 缓存写 token 的实测数据质疑持久会话前缀重写，反映用户对 token 成本高度敏感。
- **多用户/团队场景浮现**：#217189 显示共享 Gateway 管理员对按角色控制模型可见性的需求。

---

## 8. 待处理积压

长期未响应或停滞、需维护者关注的重要项：

- **#6615** exec-approvals denylist（创建于 2026-02-01，👍8）— 近 10 个月仍 OPEN，社区支持度最高但仍未落地。
- **#76493** MCP SecretRef 支持（创建于 2026-05-03，👍6）— 安全相关长期 Open。
- **#127195** 统一错误文案缺 reason code（2026-08-21，标 `stale`）。
- **#143017** 提示缓存前缀重写（2026-09-09）— 高价值数据但标 `not-repro-on-main`。
- **#160494** cron 与持久会话轮换冲突（2026-09-28，标 `stale`）。
- **#163107** HEIC view_image 失败并每次泄漏 250–400MB（2026-10-01，标 `stale`）。
- **#178824** A2A 出站任务授权读取 PR（2026-10-20 提交，标 `needs proof` 与 `security-boundary`）— 长期未推进的 XL 级 PR。

**健康度小结**：项目活跃度与贡献者基数健康（v2026.12.7 有 50 位贡献者），但**稳定性高危项缺少 fix PR、审查积压高企、部分高价值 Issue 长期 `stale`** 是三大风险点，建议维护者优先为 P0/P1 崩溃类问题指派负责人，并对 `stale` 但数据充分的长尾 Issue 做批量分诊。

---

*说明：部分 Release 与 PR 摘要因原始数据截断而无法完整呈现，已如实标注，未作补充推断。*

---

## 横向生态对比

# 个人 AI 助手 / 自主智能体开源生态横向对比日报 · 2026-12-10

> 本报告仅基于各项目 2026-12-10 提供的社区动态数据生成；未在数据中出现的项目一律标注为“无活动”或“未提供”，不作外部推断。

---

## 1. 生态全景

今日生态呈现**“头部高吞吐、长尾分化”**的格局：OpenClaw、CoPaw、ZeroClaw 等核心项目维持单日 27–50 条 Issue/PR 的高强度更新，但待合并队列（OpenClaw 336、ZeroClaw 47、CoPaw 28）普遍远超合并吞吐，审查带宽成为共同瓶颈。**稳定性与信任边界是跨项目的主旋律**——OpenClaw 的启动/内存崩溃、NanoBot 的跨会话上下文泄漏、CoPaw 的备份完整性、ZeroClaw 的凭据作用域 RFC 均指向同一底层焦虑：agent 在多会话、多用户、多凭据场景下的隔离与可预测性。同时，长尾项目出现明显分化：IronClaw 因 91 天无提交被社区公开质询维护停滞，NullClaw 与 TinyClaw 全天零活动，而 NanoClaw 以单日 33 条 PR 合并展现健康吞吐。**外部生态接入**（第三方 provider、渠道）成为多个项目的新增议题，反映生态位竞争已从功能转向接入与分发。

---

## 2. 各项目活跃度对比

| 项目 | Issues 更新（开/关） | PR 更新（待合并/合并关闭） | Release | 健康度评估 |
|---|---|---|---|---|
| **OpenClaw** | 500（395 / 105） | 500（336 / 164） | 2（v2026.12.9-beta.2、v2026.12.7） | 高活跃但**结构失衡**：待合并数为已合并 2 倍；多条 P0/P1 崩溃类 Issue 无 fix PR |
| **CoPaw** | 27（20 / 7） | 38（28 / 10） | 无 | 高活跃；清欠为主，评审吞吐（10:28）为瓶颈；安全项 #8880 无 fix PR |
| **ZeroClaw** | 38（28 / 10） | 50（47 / 3） | 无 | 高活跃、**拥堵显著**；3 条合并对 47 条积压；多条 risk:high 大 PR 待审 |
| **Hermes Agent** | 50（42 / 8） | 50（30 / 20） | 2（canary ×2，v1.0.0 线） | 高活跃、合并吞吐健康；多条 P2 认证/会话缺陷长期在线 |
| **NanoClaw** | 2（未明确 / 未明确） | 44（11 / 33） | 无 | **PR 吞吐最健康**（33 合并）；但贡献集中度高，两项核心 Bug 无修复 |
| **NanoBot** | 2 | 12（5 / 7） | 无 | 中高活跃；前端集中打磨，运行时修复未闭环（#7084 高危回归） |
| **LobsterAI** | 2 新增（均 OPEN） | 10（2 / 8） | 无 | 中高活跃；两个高风险 dsh 运行时 Bug 同日新报，无直接 fix PR |
| **Moltis** | 0 | 3（3 / 0） | 无 | 低活跃；纯 PR 在途，零合并 |
| **PicoClaw** | 1（已关闭） | 4（1 / 3） | 无 | 低活跃；以积压清理为主，无 feature 合入 |
| **IronClaw** | 2（1 / 1） | 1（1 / 0） | 无 | **低活跃/停滞信号**：社区质询 91 天无提交 |
| **ZeptoClaw** | 1（服务商提案） | 0 | 无 | 低活跃；仅生态接入请求 |
| **NullClaw** | 无活动 | 无活动 | 无 | 全天零活动 |
| **TinyClaw** | 无活动 | 无活动 | 无 | 全天零活动 |

> 说明：NanoClaw 的 Issue 开/关拆分在源数据中未明确；PicoClaw 与 ZeptoClaw 的 PR 评论数据缺失，未作热度排序。所有数字严格取自各项目日报。

---

## 3. OpenClaw 在生态中的定位

**规模优势显著。** OpenClaw 单日 Issues+PR 更新达 1000 条，是第二名 ZeroClaw（88 条）的约 11 倍；v2026.12.7 单版本含 209 commit、178 PR、**50 位贡献者**。对比之下，Hermes 与 CoPaw 单日各 50 条与 65 条更新，NanoClaw 单日 33 条合并已是长尾中的最高吞吐。OpenClaw 的贡献者基数是生态内唯一具备“准平台级”体量的项目。

**技术路线差异。** OpenClaw 的重心在 **Gateway 运行时 + Control UI + 插件/记忆体系**：其热点围绕事件循环阻塞、doctor 校验、内存膨胀、提示缓存前缀重写（#143017 实测 21.3M 缓存写 token）等**底层运行时性能与上下文经济性**问题。这与 NanoBot/CoPaw 更偏 WebUI 交互与渠道路由、ZeroClaw 更偏凭据作用域与沙箱安全形成分工上的差异。

**定位判断。** OpenClaw 扮演的是“**核心参照实现**”角色——多个项目（ZeroClaw 的 `migrate openclaw` 命令、LobsterAI 的 `detectSkillsFromOpenClaw`）直接围绕 OpenClaw 做迁移与兼容，说明其数据/技能格式已成为事实上的对接基准。但其**稳定性债最重**：P0 级 #160959（Gateway 事件循环阻塞，90 评论）、#152981、#162211 均标 `no-new-fix-pr`。规模领先与稳定性落后并存，是其当前最重要的矛盾。

---

## 4. 共同关注的技术方向

| 方向 | 涉及项目 | 具体诉求 |
|---|---|---|
| **会话/数据隔离与信任边界** | NanoBot、CoPaw、Hermes、OpenClaw | NanoBot #7084（v0.5.0 跨房间上下文泄漏）、#7107（网关会话亲和缺失）；Hermes #122507（会话内容消失）；OpenClaw #209164/#205456（Memory provenance 一刀切移出上下文）；CoPaw #8979/#9184（会话注册与备份完整性） |
| **凭据/密钥的安全委派** | ZeroClaw、OpenClaw、ZeptoClaw | ZeroClaw #12422 RFC（20 评论，操作员授权而不暴露凭据）+ 多条 XL 级受限凭据 PR（#12408/#12490/#12596/#12695）；OpenClaw #76493（MCP SecretRef，👍6）、#6615（exec-approvals denylist，👍8） |
| **运行时可观测性与成本控制** | OpenClaw、CoPaw、NanoClaw、Hermes | OpenClaw #143017（token 成本）、#185111（上下文读取 19–25s）；CoPaw #9119（探索烧光免费额度）、#9126（迭代预算）、#9185（per-turn token 用量 PR）；NanoClaw turn traces 落库（#3939）；Hermes #167475（reasoning_replay 范围） |
| **启动/验证性能与“无声等待”** | OpenClaw、Hermes | OpenClaw #178359/#187900（doctor 挂起 15+ 分钟）、#168955（Windows 启动回归）；Hermes #140492（启动 6.8s 同步阻塞） |
| **外部平台/依赖变更的适配** | PicoClaw、ZeroClaw、NanoBot | PicoClaw #3472（resty/botgo 版本回归）、#3488（WhatsApp 405）；ZeroClaw #13133（Slack Socket Mode 静默断连）；NanoBot #7106（MCP OAuth 重启丢 refresh resource） |
| **第三方 provider 生态接入** | IronClaw、LobsterAI、Moltis、ZeptoClaw | IronClaw #8178、LobsterAI #3357、Moltis #1312 均涉及 **MiniMax-M4** 模型接入；ZeptoClaw #729（AIMLAPI 自荐 10,000+ 模型聚合） |

**交集最强的是“会话/数据隔离”与“凭据委派”**——前者是产品信任底线（NanoBot 用户原话“Significant context leaking”），后者是企业部署前提（ZeroClaw 提及 Azure 订阅禁 API Key）。两者在 OpenClaw 与 ZeroClaw 中以高评论 RFC/Issue 形式同步推进，是生态内需求最集中、也最未被闭环的方向。

---

## 5. 差异化定位分析

- **OpenClaw**：**平台型运行时**。功能最全（Gateway、Control UI、插件、记忆、MCP、多渠道），目标用户偏向重度自托管与团队共享管理员（#217189）。架构特征为 Gateway 中心化 + 插件扩展，代价是运行时复杂度与稳定性债。
- **CoPaw / Hermes Agent**：**企业集成 + 多入口桌面**。CoPaw 明确推进 Platform-Worker 远程工具执行与团队 Hub Runtime（#9143/#9130，企业版已实现回提上游）；Hermes 聚焦 Desktop + Telegram/Projects 多入口会话一致性，v1.0.0 canary 中 profile/config/secrets 重构为主线（#152308）。两者均呈现“从个人工具向团队/企业运行时演进”的路径。
- **ZeroClaw**：**安全优先的 Rust 实现**。凭据作用域、沙箱（#12043 glob allowed_roots）、OIDC/SSH 传输与 crate 拆分路线图（#12697）构成独特定位；但 #12126（Windows UNC 凭据泄露，S1）显示安全边界仍需夯实。目标用户是生产多用户环境（报告者明确称在多用户服务器运行 bot）。
- **NanoBot / NanoClaw / PicoClaw**：**轻量个人助理 + 渠道驱动**。NanoBot 集中打磨 WebUI 的 Reasoning Shell 与话题管理；NanoClaw 以 Skills（定时任务、语音回复、lean tasks）扩展能力；PicoClaw 围绕 QQ/WhatsApp 渠道部署。三者共同特征是偏好即时通讯渠道接入与低成本运行（NanoClaw 明确“小模型/本地模型运行定时任务”）。
- **Moltis**：**桌面端架构实验**。以 Moonframe（Rust + GPU + 可热重载 Luau mods）重建桌面端以对齐 Web UI（#1344），路线独树一帜。
- **IronClaw / ZeptoClaw / NullClaw / TinyClaw**：**长尾生态位**。IronClaw 处于维护停滞质询（#8177），ZeptoClaw 仅接收外部 provider 自荐，NullClaw/TinyClaw 零活动。

---

## 6. 社区热度与成熟度

**第一梯队 · 高强度迭代（活跃度高、积压上升）**：OpenClaw、ZeroClaw、CoPaw、Hermes。共同特征是单日更新 ≥50 条、待合并队列显著、新功能与稳定性修复并行推进。其中 **Hermes 合并率最健康（20/50）**，**ZeroClaw 拥堵最严重（3/50）**，**OpenClaw 绝对量最大但结构失衡最明显**。

**第二梯队 · 质量巩固阶段（活跃度中高、以修复/重构为主）**：NanoClaw（33 合并，修复/重构主导）、NanoBot（WebUI 打磨 + 运行时修复未闭环）、LobsterAI（Cron/会话结算修复 + 高风险 Bug 新报）。此层项目功能框架基本成型，重心转向可靠性与体验细节。

**第三梯队 · 低活跃/积压清理**：PicoClaw（积压收割，无 feature）、Moltis（零合并，纯 PR 在途）、ZeptoClaw（仅外部提案）。

**第四梯队 · 停滞/沉默**：IronClaw（社区公开质疑维护持续性）、NullClaw、TinyClaw（零活动）。

**成熟度判断**：按“合并率 / 稳定性债 / 贡献者广度”综合看，**Hermes 与 NanoClaw 的工程纪律较成熟**（高合并率、修复闭环、外部贡献者质量高，如 Hermes #167474 将 51 个 mock 收敛为 8 个真实测试、分行覆盖率 52.3%→88.5%）；**OpenClaw 规模成熟但可靠性未成熟**；**IronClaw 处于成熟度倒退风险区**——91 天无提交、72 天无发布是明确的生命周期警示信号。

---

## 7. 值得关注的趋势信号

1. **“隔离即信任”成为产品生死线。** NanoBot 从 0.4.2 升级到 v0.5.0 即出现跨房间上下文泄漏（#7084），使多会话隔离从“功能”升级为“信任契约”。**对开发者的启示**：版本升级必须包含隔离性回归验证，且在网关/协议层（#7107 的 `x-session-affinity`）正确表达会话边界，而非仅在应用层存储分离。

2. **“无声等待”是最高频的用户不满源。** OpenClaw 多条 Issue 强调“15+ 分钟无输出”“无限挂起”，Hermes、NanoBot 亦出现启动/连接静默阻塞。**启示**：可观测的进度反馈与超时兜底应作为运行时的一等公民，而非后期补丁；LobsterAI #3358 的 `Blocked by pending recovery` 无用户可操作入口即为反例。

3. **凭据作用域正从“配置项”演化为“架构层”。** ZeroClaw 以 RFC + 多条 XL 级 PR 系统推进“受限凭据使用”，OpenClaw 的 SecretRef/denylist 高赞但长期未落地。**启示**：agent 的凭据模型需支持“操作员授权但不暴露底层密钥”的委派语义，这是企业采纳的前置条件。

4. **成本与迭代预算是新的竞品维度。** OpenClaw #143017 以 21.3M 缓存写 token 实测质疑前缀重写，CoPaw #9119 因探索行为烧光免费额度触发 429、#9126 揭示迭代预算语义摩擦。**启示**：per-turn token 用量上报（CoPaw #9185）、推理回放范围控制（Hermes #167475）、lean-task 最小上下文（NanoClaw）等“成本可观测 + 可配置”能力正成为用户选型依据。

5. **第三方 provider 与渠道接入成为生态位竞争焦点。** MiniMax-M4 在 IronClaw / LobsterAI / Moltis 同日出现接入动作，AIMLAPI 主动自荐（ZeptoClaw #729），表明模型与渠道供应商正主动争夺 agent 生态的分发入口。**启示**：标准化 provider 接入规范与模型发现（MiniMax “Fetch models” 控件）将影响项目的外部生态引力。

6. **长尾维护停滞是可量化的风险。** IronClaw 社区以“最后提交 2026-09-10、最后发布 ironclaw-v1.4.1 于 2026-09-29”的公开数据质询维护状态（#8177），措辞克制但指向明确。**启示**：开源 agent 项目的健康度需以提交/发布节奏为公开指标，维护者应主动披露路线图与状态，否则社区信心会先于代码流失。

7. **依赖与外部平台的“被动修复”是稳定性主要外因。** PicoClaw 的 resty 版本回归（#3472）、ZeroClaw 的 lettre/SQLite 安全公告清偿（#13239/#12322）、NanoBot 的 MCP OAuth 凭据持久化（#7106）均说明：**在多渠道、多 provider 的 agent 架构中，依赖版本锁定与渠道健康检查机制的投入产出比高于单点功能开发**。

---

*数据边界说明：本报告所有数字与结论均严格对应各项目 2026-12-10 日报；部分项目的 PR 评论数、👍、Release 明细在源数据中缺失或截断，相关排序与推断已作保守处理并标注。*

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 · 2026-12-10

## 1. 今日速览

今日 NanoBot 无新版本发布，但代码合并活动活跃：过去 24 小时 PR 更新 12 条，其中 7 条已合并/关闭、5 条待合并，绝大多数为 WebUI 相关改动（Reasoning Shell 重构、面板交互、微交互动画），显示前端体验正处于集中打磨期。Issues 侧有 2 条新开/活跃问题，其中 #7084 的“跨会话上下文泄漏”是自 v0.5.0 以来的高危回归，且已累积 8 条评论，是今日最需关注的稳定性信号。整体活跃度评估：**中高**——提交节奏健康，但缺少后端关键修复的合并，稳定性问题尚未闭环。

## 2. 版本发布

无新版本发布。

## 3. 项目进展

今日合并/关闭的 PR 主要集中在 WebUI 与文档层：

- **#7102 [CLOSED] feat(webui): redesign Reasoning Shell as Git-History Trajectory** — 将 Reasoning Shell 从盒式活动列表重构为无边框的“Git 历史轨迹”视图，是今日最具结构性的 UI 变更。
  链接：HKUDS/nanobot PR #7102
- **#7108 [CLOSED] feat(webui): elevate micro-interactions with Motion primitives and spatial choreography** — 引入 Motion 原语与空间编排，提升配对码输入等交互的动效质感。
  链接：HKUDS/nanobot PR #7108
- **#7109 [CLOSED] feat(webui): distinguish standalone topics from project folders** — 在“按项目分组”视图中将独立话题与项目文件夹区分展示。
  链接：HKUDS/nanobot PR #7109
- **#7112 [CLOSED] feat(webui): allow pinning topics in Active topics across the 8h TTL** — 为“活跃话题”面板新增置顶机制，跨 8 小时 TTL 窗口保留多日任务。
  链接：HKUDS/nanobot PR #7112
- **#7114 [CLOSED] fix(webui): align Reasoning Shell width with thread composer column** — 修复 Reasoning Shell 宽度与主会话列不一致的问题。
  链接：HKUDS/nanobot PR #7114
- **#6752 / #6746 [CLOSED] docs(readme)** — README 增加 Star History 徽章，并改用 GitHub 动态最新 Release 链接、补充 v0.4.2 至发布归档。
  链接：HKUDS/nanobot PR #6752 ｜ HKUDS/nanobot PR #6746

**推进幅度评估**：前端交互一致性与信息架构明显改善，但核心运行时（上下文隔离、渠道路由、MCP 认证）的修复仍停留在待合并状态（#7091、#7106），项目在“体验层”前进较快，“可靠性层”尚未同步。

## 4. 社区热点

- **#7084 [OPEN] [question] Significant context leaking between rooms/channels/chats since v0.5.0**（8 条评论，今日讨论最热）
  链接：HKUDS/nanobot Issue #7084
  用户报告从 0.4.2 升级至 v0.5.0 后，一个频道的回复会携带其他会话/房间的上下文，房间之间“失去隔离”。8 条评论表明该问题影响面可能较广，诉求核心是**多会话隔离的可靠性**——这是个人助理类产品最敏感的信任边界。

- **#7107 [OPEN] [bug] Use per-conversation `x-session-affinity` for OpenAI-compatible gateways**（2 条评论）
  链接：HKUDS/nanobot Issue #7107
  在使用 Magpie 作为 OpenAI 兼容提供方时，NanoBot 的多个独立会话在网关侧被归并到同一 session；NanoBot 自身虽分开存储历史，但兼容协议层未传递会话亲和标识。诉求是**在网关层正确表达会话边界**，与 #7084 的隔离主题高度呼应。

## 5. Bug 与稳定性

按严重程度排列：

1. **【高危 · 回归】#7084 跨房间/频道/会话上下文泄漏（v0.5.0 引入）** — 影响多租户/多房间场景下的数据隔离，属于信任级缺陷。**目前无对应 fix PR**，且已开放 2 天、评论 8 条，建议优先响应。
   链接：HKUDS/nanobot Issue #7084
2. **【中危】#7107 OpenAI 兼容网关会话亲和缺失** — 会话在第三方网关被合并，可能导致计费、限流、日志归因错误。**无 fix PR**。
   链接：HKUDS/nanobot Issue #7107
3. **【中危 · 有 fix PR 待合并】#7116 Reasoning Shell 滚动事件穿透至主会话视图** — 由 #7102 重构引入的交互回归，鼠标滚轮/触摸拖拽在轨迹滚动区内会带动主视图。**fix PR #7116 已开，待合并**。
   链接：HKUDS/nanobot PR #7116
4. **【中危 · 有 fix PR 待合并】#7106 MCP OAuth 重启后丢失 refresh resource** — token 刷新早于 MCP 服务器重发现，导致 `resource` 字段缺失（关联 #7105）。**fix PR #7106 已开，待合并**。
   链接：HKUDS/nanobot PR #7106

## 6. 功能请求与路线图信号

- **会话隔离与网关亲和（#7084、#7107）**：两个问题共同指向“会话边界”这一核心契约。结合已开的 **#7091 refactor(channels): move turn address resolution out of agent delivery**（将 TurnRoute 与默认输入地址解析下沉至 `channels/notification_routes.py`），可见维护者已在渠道路由层做结构性铺垫，**该方向最可能进入下一版本**。
  链接：HKUDS/nanobot PR #7091
- **WebUI 任务可管理性（#7112 置顶话题、#7110 注意力文件夹高亮）**：用户希望多日任务与需关注会话在面板中更易追踪。#7112 已合并，#7110 仍待合并，延续性较强。
  链接：HKUDS/nanobot PR #7110
- **代码清理（#7115 refactor: remove verified dead code）**：行为保持型清理，涉及 Python gateway/core、WebUI 与 TUI，降低维护面。
  链接：HKUDS/nanobot PR #7115

## 7. 用户反馈摘要

- **升级体验受挫**：从 0.4.2 升级到 v0.5.0 后出现跨会话上下文混入（#7084），用户用“Significant context leaking”描述，情绪偏负面；反映**版本升级缺少隔离性回归验证**。
- **多房间/多频道是真实使用场景**：用户按房间区分话题、决策与工作内容，对隔离性有硬性期待。
- **第三方 OpenAI 兼容网关是常见部署方式**：Magpie 案例（#7107）说明用户在生产中通过兼容网关接入，要求 NanoBot 正确传递会话标识。
- **WebUI 是主要交互面**：今日 12 条 PR 中绝大部分为 WebUI 相关，用户对话题管理、置顶、动效、布局对齐的细节敏感度较高。
- **认证稳定性受关注**：MCP OAuth 重启后刷新失败（#7106，关联 #7105）表明长驻重启场景下的凭据持久化是痛点。

## 8. 待处理积压

- **#7084** 创建于 2026-12-08、更新于 2026-12-09，评论 8 条但**尚无 fix PR**，作为 v0.5.0 回归应尽快定性并给出临时规避方案。
  链接：HKUDS/nanobot Issue #7084
- **#7091**（2026-12-09 创建，待合并）与 **#7106**（修复 #7105，待合并）已挂起约 1–2 天，均涉及运行时核心路径，建议优先评审。
  链接：HKUDS/nanobot PR #7091 ｜ HKUDS/nanobot PR #7106
- **#7110**（2026-12-09 创建，待合并）注意力文件夹高亮，属于小型体验增强，可择机合入。
  链接：HKUDS/nanobot PR #7110
- **#7115 / #7116**（2026-12-10 新开，待合并）代码清理与滚动隔离修复，建议维护者确认范围后尽快处理，避免与 #7102 后续改动冲突。
  链接：HKUDS/nanobot PR #7115 ｜ HKUDS/nanobot PR #7116

> 说明：本日报所有信息均来自所提供的 GitHub 数据；未在数据中出现的版本号、指标或链接一律未作推断。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 · 2026-12-10

## 1. 今日速览

项目维持高强度开发节奏：过去 24 小时 Issues 更新 50 条（新开/活跃 42、关闭 8），PR 更新 50 条（待合并 30、合并/关闭 20），并发布 2 个 canary 版本。今日关闭的 PR 集中在 worker 会话持久化与压缩回退恢复两类稳定性修复上，说明维护者正在收紧多运行时（Codex app-server、Kanban worker）的会话状态一致性。同时，桌面端（Desktop）与认证链路（OIDC/OAuth）相关缺陷在活跃列表中占比明显，属于当前用户体验的主要摩擦点。整体活跃度高、合并吞吐健康，但待合并队列（30 条）偏大，且多条 P2 缺陷长期在线，需关注积压消化速度。

## 2. 版本发布

今日发布 2 个 canary 构建，均为 v1.0.0 线：

- **canary.20261210T065530Z-v1.0.0**（发布日期 2026-12-10）
- **canary.20261210T022429Z-v1.0.0**（发布日期 2026-12-10）

两个版本说明中均包含 Hermes Desktop 下载表（macOS Apple Silicon DMG 等），日志片段未展开具体变更条目（构建表由占位符 `HERMES_BUILDS_TABLE` 渲染）。所提供的材料中**未包含破坏性变更或迁移说明**，故无法确认是否存在需迁移项；建议以完整 Release 页面为准。由于是 canary 通道，生产环境用户应谨慎升级。

## 3. 项目进展

今日合并/关闭的 PR 主要推进稳定性修复：

- **#163136 [CLOSED] fix(workers): allow codex_thread_id in worker session sidecars** — 允许 Codex app-server 运行时下的 Kanban worker 持久化线程绑定，修复首轮 Codex 回合以 `managed_worker_failed` 结束的问题（对应 Issue #163120）。[链接](https://github.com/NousResearch/hermes-agent/pull/163136)
- **#158934 [CLOSED] fix(compaction): persist worker summary-model probe deadlines** — 恢复 worker 构建的 agent 在多次回退摘要后的摘要模型恢复能力，持久化 `_fallback_probe_at`。[链接](https://github.com/NousResearch/hermes-agent/pull/158934)
- **#147867 [CLOSED] fix(state): allow _fallback_probe_at in worker_sidecars SIDECAR_KEYS** — 修复 #147857，解决 worker 在两次回退压缩后崩溃（sidecar 键被拒）。[链接](https://github.com/NousResearch/hermes-agent/pull/147867)
- **#167461 [CLOSED] chore(ci): drop unused stories260K.gguf fetch and clean up Linux x64 staging** — 清理 Linux x64 CI 中失效的 Docker GGUF 拉取与过时 GPU 标签。[链接](https://github.com/NousResearch/hermes-agent/pull/167461)
- **#164051 / #164052 / #163494 [CLOSED] catalog: IdentyClaw 相关条目** — Passport 身份、webhooks+A2A、presence 的目录提交被关闭（#164052 为 #164051 的 fast-follow）。[#164051](https://github.com/NousResearch/hermes-agent/pull/164051) · [#164052](https://github.com/NousResearch/hermes-agent/pull/164052) · [#163494](https://github.com/NousResearch/hermes-agent/pull/163494)

从 #152308 的检查点可见，`#151791` 的四个前置步骤已全部合并到 `main`，profile/config/secrets 重构主线取得实质进展。[链接](https://github.com/NousResearch/hermes-agent/issues/152308)

## 4. 社区热点

评论最多的讨论集中在以下线程：

- **#108387**（9 评论）macOS 真实 profile 浏览复现 Chrome bundle-identity 碰撞，Dock 静默无响应 —— #33155 的补充报告。[链接](https://github.com/NousResearch/hermes-agent/issues/108387)
- **#143502**（6 评论，👍1）配置声明的 MCP server 在编辑器自带 MCP 的 ACP 会话中报"未连接"（0.00s，无连接尝试）。[链接](https://github.com/NousResearch/hermes-agent/issues/143502)
- **#157368**（5 评论）v0.23.2 桌面端：Telegram 发起的会话从 Projects 视图消失，Messaging 区未展示。[链接](https://github.com/NousResearch/hermes-agent/issues/157368)
- **#152308**（5 评论）Lane C 重构 PR 跟踪线程，检查点已刷新至 2026-12-10。[链接](https://github.com/NousResearch/hermes-agent/issues/152308)

**背后诉求**：热点集中于"多入口会话可见性"（Desktop / Telegram / Projects）与"配置声明的能力实际未生效"（MCP 连接）两类问题。用户期望跨入口的会话与工具状态具备一致、可观测的行为，而非静默失败。

## 5. Bug 与稳定性

按影响面排列（P2 为当前报出的最高级别）：

| 严重度 | 问题 | 状态 |
|---|---|---|
| P2 | **#167188** Agent 以"计划宣告"结束回合而非执行工具，静默中途停滞；工具结果存在后 ack guard 不触发；模型名为别名时工具强制块未应用。[链接](https://github.com/NousResearch/hermes-agent/issues/167188) | 今日新开，材料中无 fix PR |
| P2 | **#167466** Android 3.6.2 自托管 OIDC 登录服务端成功但客户端 401（`/api/auth/ws-ticket` 未带 Bearer）[链接](https://github.com/NousResearch/hermes-agent/issues/167466) | 今日已关闭 |
| P2 | **#152661** Windows Desktop 远程 OAuth 网关在睡眠/唤醒后陷入 401 no_cookie 循环，需重启 [链接](https://github.com/NousResearch/hermes-agent/issues/152661) | 开放，无 fix PR |
| P2 | **#143502** MCP server "未连接"（见社区热点）[链接](https://github.com/NousResearch/hermes-agent/issues/143502) | 开放 |
| P2 | **#122507** Desktop 会话内容中途闪烁消失（ws_orphan_reap / background_review_superseded 中断后）[链接](https://github.com/NousResearch/hermes-agent/issues/122507) | 开放 |
| P2 | **#161519** 后台空闲压缩后，下一轮再次同步压缩 [链接](https://github.com/NousResearch/hermes-agent/issues/161519) | 开放 |
| P2 | **#144404** `/v1/runs` SSE `tool.completed` preview 为空（v0.22.5 起）[链接](https://github.com/NousResearch/hermes-agent/issues/144404) | 开放 |
| P2 | **#108387** macOS Chrome bundle-identity 碰撞 [链接](https://github.com/NousResearch/hermes-agent/issues/108387) | 开放 |

**已有关闭闭环的部分**：压缩回退相关的 worker 崩溃（#163120、#158813、#147857）与 Telegram 重复发送（#64238）今日已关闭，对应 PR #163136、#158934、#147867 已合并。

**性能问题**：**#140492** Desktop "Resolving Hermes runtime" 启动阶段约 6.8s 同步阻塞主进程（v0.22.2）。[链接](https://github.com/NousResearch/hermes-agent/issues/140492)

## 6. 功能请求与路线图信号

- **#157271** 为模型发起的执行提供 fail-closed 的 OS 级沙箱接缝（当前 `terminal.backend` 默认 `local`）。[链接](https://github.com/NousResearch/hermes-agent/issues/157271) — 属安全增强，P3。
- **#111641** 配对流程增加审批回执与首次操作员引导（`hermes_cli/pairing.py` 目前仅打印提示）。[链接](https://github.com/NousResearch/hermes-agent/issues/111641) — P3 体验改进。
- **#146539** [OPEN] `hermes tts serve`：将已配置 TTS provider 以 OpenAI `/v1/audio/speech` 格式暴露为本地 HTTP 服务。[链接](https://github.com/NousResearch/hermes-agent/pull/146539) — 已有实现 PR，具备进入下一版本候选的条件。
- **#167475** [OPEN] `model.reasoning_replay: "all" | "current_turn"`，客户端侧限定推理回放范围（关联 #166205）。[链接](https://github.com/NousResearch/hermes-agent/pull/167475) — 今日新提，配置项已成型。
- **#167414** skills hub 目录安装与镜像包缺少体积上限（安全问题）。[链接](https://github.com/NousResearch/hermes-agent/issues/167414) — 更接近缺陷修复而非新功能。

**判断**：TTS 本地服务与推理回放 scope 两项已有可合并 PR，最可能进入下一版本；沙箱接缝与配对回执仍处讨论阶段。

## 7. 用户反馈摘要

- **多入口会话管理是最强烈的痛点**：用户报告 v0.23.1→v0.23.2 升级后约 200 个会话从 Projects 侧栏消失（#157368），另有用户反映项目文件夹无上限地把 agent 自身聊天挤出视野（#166681）。[#166681 链接](https://github.com/NousResearch/hermes-agent/issues/166681)
- **桌面端重度使用者的 UX 缺口集中爆发**：#166727 在一次重度使用中记录 6 项问题，包括群聊 Stop/Activity 不可见、UI 层面 6-agent 上限、嵌套项目平铺、blob: 图片粘贴，并明确指出"按影响排序"。[链接](https://github.com/NousResearch/hermes-agent/issues/166727)
- **认证链路是跨平台共性问题**：Android OIDC 401、Windows OAuth 睡眠唤醒后无法自恢复，用户普遍需要手动重启客户端。
- **正面信号**：社区贡献者持续提交带复现步骤、根因分析与信息图的 PR（如 #167461、#167474 将 51 个 mock 测试收敛为 8 个真实 I/O + Hypothesis 套件，lint 分支覆盖率 52.3%→88.5%），表明外部贡献者参与度与质量水位较高。[#167474 链接](https://github.com/NousResearch/hermes-agent/pull/167474)

## 8. 待处理积压

以下条目创建时间较早且仍在开放/待合并，建议维护者优先分诊：

- **#108387**（2026-09-11 创建，9 评论）macOS Chrome bundle-identity 碰撞，关联 #33155 的 `needs-decision` 线程——已近三个月未决。[链接](https://github.com/NousResearch/hermes-agent/issues/108387)
- **#111641**（2026-09-15 创建）配对审批回执，P3 但改动面小、收益明确。[链接](https://github.com/NousResearch/hermes-agent/issues/111641)
- **#122507**（2026-09-25 创建）Desktop 会话内容中途消失，P2 且被标记 `sweeper:risk-session-state`，影响会话可信度。[链接](https://github.com/NousResearch/hermes-agent/issues/122507)
- **#140492**（2026-10-17 创建）Desktop 启动 6.8s 同步阻塞。[链接](https://github.com/NousResearch/hermes-agent/issues/140492)
- **#144404**（2026-10-25 创建）SSE `tool.completed` preview 为空，直接影响 API 客户端集成。[链接](https://github.com/NousResearch/hermes-agent/issues/144404)
- **#146539**（2026-10-29 创建）`hermes tts serve` PR 已开放逾一个月未合并，功能实现完整但缺少推进。[链接](https://github.com/NousResearch/hermes-agent/pull/146539)
- **#152661**（2026-11-10 创建）Windows OAuth 401 循环，跨平台认证类问题易形成重复报告。[链接](https://github.com/NousResearch/hermes-agent/issues/152661)

**健康度提示**：今日关闭率（Issues 8/50、PR 20/50）尚可，但 30 条待合并 PR 与多条超 60 天的 P2/P3 开放项并存，建议在 v1.0.0 canary 稳定化阶段安排一次集中分诊，尤其关注标记 `sweeper:risk-session-state` 的会话类缺陷。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报 · 2026-12-10

## 1. 今日速览

今日项目活跃度**偏低**，以清理积压为主而非推进新功能：过去 24 小时仅 1 条 Issue 更新（已关闭）、4 条 PR 更新（1 条待合并、3 条已合并/关闭），无新版本发布。唯一新开 PR #3488 针对 `whatsapp_native` 平台端 405 "Client Outdated" 问题提交修复，是目前唯一实质待合并项。值得注意的是，已关闭项大多为创建于 2026 年 3–4 月的长期 stale 条目，说明维护者正在做积压收割，而非本周期新增贡献。整体健康度中性：社区仍有针对外部平台变更的被动修复提交，但议程由维护方主导，无版本节奏。

## 2. 版本发布

今日无新版本发布（数据中 Releases 为空），省略。

## 3. 项目进展

今日推进主要体现为积压清理，实质功能增量有限：

- **PR #3488 [OPEN]** `Fix whatsapp_native (405 Client Outdated)`（作者 CaturSetyono，2026-12-10 创建/更新）
  针对 `whatsapp_native` 连接模式报 405 "Client Outdated" 的 Bug 修复，为今日唯一活跃待合并项，是当前最值得关注的推进方向。
  链接: sipeed/picoclaw PR #3488

- **PR #2284 [CLOSED] [stale]** `feat(whatsapp): add proxy support for native and bridge modes`（作者 dtapps，2026-04-02 创建）
  为 WhatsApp 渠道的 Native（whatsmeow）与 Bridge（websocket）两种模式增加代理支持，使 agent 可在受限网络环境中工作。**该 PR 标签为 stale 且已关闭**，功能未能合入，需警惕同类需求可能被重新提出。
  链接: sipeed/picoclaw PR #2284

- **PR #1558 [CLOSED]** `fix: merge PR #1344 #1342 #1341 #1331`（作者 xuwei-xy，2026-03-14 创建）
  汇总合并多个早期修复 PR。已关闭，但数据未说明是合并入主干还是废弃，建议维护者在关闭说明中明确结论。
  链接: sipeed/picoclaw PR #1558

- **PR #2516 [CLOSED]** `chore(ci): disable scheduled sync-rebase trigger`（作者 sushi30，2026-04-14 创建）
  移除 sync-rebase workflow 的每日 `0 0 * * *` 定时触发，保留 `workflow_dispatch` 手动运行。属 CI 维护性变更。
  链接: sipeed/picoclaw PR #2516

**净增量评估**：本周期无已确认合入主干的 feature，项目前进幅度小；WhatsApp 渠道的稳定性与网络适配是持续的主线诉求。

## 4. 社区热点

- **Issue #3472 [CLOSED] [stale]** `QQ channel error 11241: resty v2.17.1 regression breaks botgo auth header (botgo v0.2.1 expects resty v2.6.0)`（作者 redbrotherchen，创建 2026-11-23，更新 2026-12-09，**5 条评论**，👍 0）
  今日唯一有实质讨论的条目，也是评论最多的条目。用户报告 QQ 渠道启动失败，错误码 11241（"Authorization header format error"），定位为 **resty 依赖版本回归**：botgo v0.2.1 期望 resty v2.6.0，而实际引入 v2.17.1，导致鉴权头格式不兼容。诉求核心是第三方依赖版本锁定/兼容性治理。
  链接: sipeed/picoclaw Issue #3472

- **PR #3488** 为今日唯一新开 PR，与 WhatsApp 渠道外部平台变更直接相关，关注度集中于 WhatsApp 接入的持续性。
  链接: sipeed/picoclaw PR #3488

> 说明：数据中 PR 评论数字段为空（`undefined`），无法据此判断 PR 讨论热度，故仅按创建/更新时效与标题相关性排序。

## 5. Bug 与稳定性

按严重程度排列：

1. **【中】WhatsApp Native 渠道 405 "Client Outdated"（PR #3488）**
   外部平台侧拒绝旧客户端，导致 `whatsapp_native` 模式不可用。**已有 fix PR #3488（OPEN，待合并）**。
   链接: sipeed/picoclaw PR #3488

2. **【中】QQ 渠道鉴权失败 error 11241 — 依赖版本回归（Issue #3472）**
   resty v2.17.1 与 botgo v0.2.1 不兼容，QQ 渠道无法启动。属**依赖回归类问题**，影响面明确但已关闭（数据未显示对应 fix PR，需确认修复方式为版本锁定还是依赖替换）。
   链接: sipeed/picoclaw Issue #3472

**趋势观察**：今日两类问题均源自**第三方平台/依赖的外部变更**，而非项目自身逻辑缺陷。这提示项目稳定性风险主要集中在外围渠道适配层，建议建立依赖版本锁定与渠道健康检查机制。

## 6. 功能请求与路线图信号

数据中今日**无新增功能请求类 Issue**。可从已有 PR 推断的路线图信号有限：

- **受限网络环境下的代理支持**（来自已关闭的 stale PR #2284）：WhatsApp Native/Bridge 双模式的代理能力需求真实存在，但该 PR 未被接纳。若后续有用户重提，可能重新进入议程。
  链接: sipeed/picoclaw PR #2284
- **CI 精简**（PR #2516）：移除定时 sync-rebase，转为手动触发，反映维护方在降低自动化噪音成本，非路线图功能项。
  链接: sipeed/picoclaw PR #2516

> 结论：基于现有材料，**无法判断**任何功能需求会被纳入下一版本；下一版本更可能以渠道修复（WhatsApp/QQ）为主。

## 7. 用户反馈摘要

- **痛点：依赖版本冲突导致渠道不可用。** Issue #3472 中用户主动定位到 resty v2.17.1 与 botgo v2.6.0 期望版本不符，说明用户具备较强排障能力，也反映依赖升级缺乏兼容性验证。
- **使用场景：多渠道接入（QQ、WhatsApp）。** 今日所有实质条目均围绕即时通讯渠道，表明用户主要将 PicoClaw 用于多渠道 bot 部署。
- **不满意点：外部平台变更响应滞后。** WhatsApp "Client Outdated" 与 QQ 鉴权失败均属外部侧变更，用户需自行上报并等待修复。
- **受限网络部署需求未满足。** PR #2284 显示有用户在受限网络环境中部署的需求，但该代理支持被标 stale 关闭。
- **满意度信号：** 数据中所有条目 👍 均为 0，缺乏正向反馈证据，暂无法评估用户满意度。

## 8. 待处理积压

- **PR #3488 [OPEN]**（2026-12-10 创建）：今日唯一待合并项，建议优先评审并尽快合入，以恢复 `whatsapp_native` 可用性。
  链接: sipeed/picoclaw PR #3488
- **PR #2284 [stale, CLOSED]**：代理支持功能自 2026-04-02 起搁置 8 个月后被关闭，若需求仍成立建议给出明确结论或迁移到 Issue 跟踪，避免重复劳动。
  链接: sipeed/picoclaw PR #2284
- **PR #1558 [CLOSED]**：批量合并 PR 的关闭原因未明确（合入或废弃），建议补充关闭说明。
  链接: sipeed/picoclaw PR #1558
- **Issue #3472 [stale, CLOSED]**：虽有 5 条评论，但仍被标 stale 后关闭，建议确认修复是否真正落地（版本锁定/依赖替换），否则存在复发风险。
  链接: sipeed/picoclaw Issue #3472

---

**数据说明**：本报告仅基于所提供的 PicoClaw GitHub 数据生成；PR 评论数与 👍 数据部分缺失（`undefined`），相关热度判断已作保守处理。所有条目均附原始链接，未补充数据外信息。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 · 2026-12-10

## 1. 今日速览

今日 NanoClaw 仓库活跃度处于中高水平：单日 46 条 Issue/PR 更新，其中 PR 更新 44 条（33 条合并/关闭，11 条待合并），Issues 仅 2 条且均为长期存在的 Bug 被重新触及。项目以 PR 驱动为主，今日关闭的大部分 PR 关联同一贡献者（barnuri）发起的技能与调度能力系列，涉及定时任务、语音回复、Slack/Telegram 渠道渲染等。无新版本发布，但已合并内容足以支撑下一批次功能落地。当前主要风险仍在 Linux 环境下任务删除残留与消息重试唯一约束冲突两项稳定性问题，均无对应 fix PR 出现。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日 33 条 PR 合并/关闭，主线围绕三类工作推进：

- **技能生态扩展（Skills）**：`/add-turn-traces`（#3939）将每轮 agent 执行轨迹存入中心数据库而非外部后端，提升可观测性；`/add-lean-tasks`（#3932）与对应的最小上下文 provider 重构（#3931）配合，使定时任务可在小模型或本地模型上以极简上下文运行；`/add-flows`（#3933）让定时任务的预任务脚本以可读的图结构替代膨胀的 Bash 文件。三者共同指向"降低定时任务运行成本 + 提升可审计性"这一方向。
- **渠道体验**：Slack 的 `send_card` 折叠区块渲染（#3940）减少长日志刷屏；Telegram 长轮次期间的"Working on it…"可选实时进度提示（#3936），改善长任务等待体验。
- **稳定性与调度精度**：定时任务改为到达点即刻启动而非等待 60 秒扫描周期（#4235），修复了原本最多 60 秒的调度延迟；日志系统修复 cause 链与 Error 字段打印（#4220），agent-runner 崩溃时可输出完整调用栈并仍以退出码 1 结束（#4221）；OpenCode 配置/凭据统一从同一环境解析（#3930）。

整体看，项目在"定时任务 → 可观测性 → 渠道交互"三条线上均向前推进了实质一步，且以修复与重构为主，未引入破坏性接口变更。

## 4. 社区热点

今日所有展示条目评论数均为空或未定义，无高互动讨论。从更新密度看，最受关注的是贡献者 barnuri 的一批关联 PR（#3930–#3940 系列、#4220/#4221/#4235），其诉求集中于让定时任务在小模型上更省、执行链路更可诊断。

链接：
- #3939 https://github.com/qwibitai/nanoclaw/pull/3939
- #3932 https://github.com/qwibitai/nanoclaw/pull/3932
- #4235 https://github.com/qwibitai/nanoclaw/pull/4235

## 5. Bug 与稳定性

按严重程度排列：

1. **高** — #3951 `ncl tasks delete` 在 Linux（rootful Docker）下半失败：Docker 创建的 root 属主挂载点使会话目录 `rmSync` 失败，遗留孤立 `active` 会话，主机每分钟报 `collectTasks: inbound.db unreadable … SqliteError: unable to open database file`。持续刷屏的错误日志会掩盖真实故障。**尚无 fix PR**。
   链接：https://github.com/qwibitai/nanoclaw/issues/3951
2. **中** — #3457 `insertMessage()` 在同 message id 重试投递时触发 UNIQUE 约束崩溃，表现为反复"Message delivery failed, will retry"，并可能造成重复消息症状。**尚无 fix PR**。
   链接：https://github.com/qwibitai/nanoclaw/issues/3457

今日已关闭的修复类 PR（#4220 日志诊断、#4221 崩溃栈、#4235 调度时序）改善了问题可排查性，但未直接解决上述两项。

## 6. 功能请求与路线图信号

今日无新开功能请求 Issue。从已合并 PR 可推断路线图信号：

- **离线语音回复**：`/add-voice-replies`（#3938）默认离线、按 agent 组启用；该 PR 摘要明确提到入站语音笔记相关开放工作（#2003），提示双向语音能力可能是后续方向。
- **低成本定时任务**：`/add-lean-tasks` + `minimalContext` 表明"小模型/本地模型运行任务"是明确投入点。
- **中心化可观测性**：turn traces 落库，配合日志与崩溃栈修复，指向不出域的可审计性。

这些均已合并，具备纳入下一版本的条件。

## 7. 用户反馈摘要

由于今日 Issue 评论仅各 1 条、PR 评论数据缺失，反馈提炼有限，主要来自 Issue 摘要：

- **痛点（Linux 自托管用户）**：rootful Docker 部署下任务删除不干净，残留目录引发每分钟一次的数据库不可读错误，用户对"删除操作只成功一半"的静默失败不满。
- **痛点（消息可靠性）**：重试机制与唯一约束冲突，导致重复投递提示与潜在重复消息，用户可感知的是持续性"投递失败、将重试"噪音。
- 满意面主要体现为贡献者侧的成体系提交（技能 + 渠道 + 调度），但缺少普通用户的正面/负面明确表态数据。

## 8. 待处理积压

- **#3457**（2026-08-23 创建，已近 4 个月无 fix PR）：消息重试唯一约束崩溃，属核心投递路径，建议优先排期。
  链接：https://github.com/qwibitai/nanoclaw/issues/3457
- **#3951**（2026-09-28 创建）：Linux Docker 删除残留，影响自托管部署可靠性，同样缺少修复。
  链接：https://github.com/qwibitai/nanoclaw/issues/3951
- **PR #4049**（2026-10-06 创建，待合并）：修复旧版 corepack 抢先于 PATH 导致 `pnpm install` 报 `Cannot find matching keyid` 的安装问题，属新用户上手阻塞项，已挂起约两个月，建议维护者复审。
  链接：https://github.com/qwibitai/nanoclaw/pull/4049
- **PR #4219**（2026-10-24 创建，待合并）：OpenCode 选择器优先展示 MiniMax-M3.1-Flash 等当前文本模型，属体验类小改动，合并成本低。
  链接：https://github.com/qwibitai/nanoclaw/pull/4219

---

**健康度小结**：PR 吞吐健康（单日 33 条合并），贡献集中度高（单一贡献者主导多数组件），合并质量以修复/重构为主，风险可控；隐忧在于核心稳定性 Bug 长期无修复、待合并 PR 平均滞留时间偏长（近 2 个月），且缺少用户讨论数据支撑需求优先级判断。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日报（2026-12-10）

## 1. 今日速览

今日项目活跃度偏低：过去 24 小时仅有 2 条 Issue 更新（1 开 1 关）和 1 条待合并 PR，无新版本发布。最值得关注的是 Issue #8177，用户基于公开数据指出 `main` 分支最后一次提交为 2026-09-10（已 91 天），最后一次发布为 `ironclaw-v1.4.1`（2026-09-29，已 72 天），质疑开源维护是否已停滞。唯一的开放 PR #8178 为小型功能修复（MiniMax 模型发现），尚无合并迹象。整体判断：**项目处于低活跃状态，社区对维护持续性的疑虑是今日核心信号**。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无合并或关闭的 PR。PR #8178（`fix(llm): enable MiniMax model discovery in settings`）仍处于 OPEN 状态，进展为零。

- PR #8178：为内置 MiniMax provider 启用「Fetch models」控件。当前设置页在注册表声明不支持模型发现时会隐藏该控件；由于 MiniMax 提供 OpenAI 兼容的模型列表，该 PR 旨在放开这一限制。属于较小的可用性改进。
  链接: nearai/ironclaw PR #8178

Issue #365（`Simplify installers`）今日被关闭，作者提议将 README 与安装脚本改为使用 `install.cat`（基于 Cloudflare Rules，稳定性较好）。该 Issue 无评论记录，关闭原因与是否采纳未在数据中体现。
  链接: nearai/ironclaw Issue #365

## 4. 社区热点

- Issue #8177（OPEN，作者 Westixy）：`Did NEAR.com Kill the opensource maintenance of ironclaw ?` 今日创建并更新，评论 0、👍 0。虽无互动数据，但它是今日唯一的新开 Issue，且以表格形式列出维护停滞的客观信号（最后提交 2026-09-10、最后发布 ironclaw-v1.4.1 于 2026-09-29），直接指向项目健康度。诉求核心是**维护者公开说明项目现状与后续计划**。
  链接: nearai/ironclaw Issue #8177

- PR #8178 与 Issue #365 今日均无评论与点赞，社区讨论热度整体处于低位。

## 5. Bug 与稳定性

今日无 Bug、崩溃或回归问题报告。PR #8178 属于功能可用性缺陷修复（设置页错误隐藏 MiniMax 的模型发现控件），严重程度低，已有对应 fix PR（即该 PR 本身），但尚未合并。

## 6. 功能请求与路线图信号

- **安装流程简化**（Issue #365）：提议改用 `install.cat` 作为安装入口。该 Issue 已关闭，但关闭理由未在数据中说明，是否纳入路线图无法判断。
- **MiniMax 模型发现**（PR #8178）：属于对现有 provider 能力的补全，若合并可提升多模型配置体验。
- **维护状态透明化**（Issue #8177）：严格来说不是功能请求，但对下一版本的发布节奏与公开说明构成直接压力。

在当前无合并 PR、无新版本的情况下，上述任一项被纳入下一版本的可能性均缺乏数据支持，需等待维护者回应。

## 7. 用户反馈摘要

- **维护可持续性疑虑**：Issue #8177 以「Not a judgement, just what is visible」的克制措辞，列出提交与发布的时间间隔，反映出社区对项目是否仍被积极维护的不确定感。
- **安装体验诉求**：Issue #365 关注安装脚本的可靠性与托管方式，倾向使用不易宕机的基础设施。
- **模型配置体验**：PR #8178 反映用户希望在设置页直接拉取 MiniMax 模型列表，而非手动配置。

今日 Issues 均无评论，以上均为 Issue/PR 正文中的诉求，缺少对话层面的满意度反馈。

## 8. 待处理积压

- **Issue #8177**（OPEN，2026-12-10 创建）：维护状态质询，需维护者尽快公开回应，否则可能影响社区信心。
  链接: nearai/ironclaw Issue #8177
- **PR #8178**（OPEN，2026-12-10 创建）：小型修复，建议优先评审合并以释放「项目仍在推进」的信号。
  链接: nearai/ironclaw PR #8178
- **Issue #365**（CLOSED）：创建于 2026-02-25、至 2026-12-10 才关闭，跨度约 9 个半月且无评论记录，反映积压处理周期偏长；建议在关闭时补充结论说明。
  链接: nearai/ironclaw Issue #365

> 说明：本日报仅依据所提供的 GitHub 数据生成；Issue #365 的关闭原因、PR #8178 的评论数（数据中为 undefined）及 #8177 正文中被截断的后续内容均无法确认，未作推断。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目日报 · 2026-12-10

## 1. 今日速览
项目今日活跃度较高，但稳定性信号偏负面：24 小时内 PR 更新 10 条（关闭/合并 8 条，待合并 2 条），Issues 新增 2 条且均为 OPEN 状态的高严重度 Bug。无新版本发布。合并内容集中在定时任务 Cron 约束修复、远程 turn 结算跟踪、技能路径校验与移动端订阅展示对齐。值得警惕的是，两个新 Issue 同属 dsh 运行时相关，涉及会话永久锁死与主进程内存暴涨，均由同一用户在同日报告。

## 2. 版本发布
今日无新版本发布，无破坏性变更或迁移注意事项。

## 3. 项目进展
今日关闭/合并 8 条 PR，推进方向如下：

- **定时任务可靠性**：PR [#3368](https://github.com/netease-youdao/LobsterAI/pull/3368)（CLOSED）取代 [#3360](https://github.com/netease-youdao/LobsterAI/pull/3360)，修复编辑定时任务时会静默放宽 Cron 约束或丢失显式时区的问题——即使只改标题也会触发。这是对计划任务准确性的实质性修复。
- **cowork 卡死恢复**：PR [#3367](https://github.com/netease-youdao/LobsterAI/pull/3367)（CLOSED）增加输出续写证明（attestation）与 legacy 恢复逻辑，在注入 output-continuation 通知前写入被动上下文记录，针对卡住的运行中 turn。
- **远程 turn 结算**：PR [#3361](https://github.com/netease-youdao/LobsterAI/pull/3361)（CLOSED）将 `pendingChildren` 拆分为 `activeChildren`、`queuedSettlements`、`queuedRelays`，按 turn 跟踪子代理，修复结算与转发混淆。
- **更新面板重构**：PR [#3362](https://github.com/netease-youdao/LobsterAI/pull/3362)（CLOSED）重设计 `AppUpdateBlockingPanel`，含中性分屏卡片、单色不确定进度条（支持 `prefers-reduced-motion`）与发布说明代码格式化。
- **移动端订阅展示**：PR [#3359](https://github.com/netease-youdao/LobsterAI/pull/3359)、[#3363](https://github.com/netease-youdao/LobsterAI/pull/3363)（CLOSED）将 Android/iOS 月订阅权益与签到文案对齐服务端 Server-Driven Presentation v1，后续活动调整无需移动端发版。

整体看，项目在计划任务、远程会话生命周期与跨端一致性上稳步推进，但核心运行时（dsh）稳定性仍有缺口。

## 4. 社区热点
今日讨论最活跃的是 Issue [#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)（2 条评论），报告桌面端会话发出首条消息后所有后续消息被拒，提示「任务执行或模型设置尚未确认」，重启无效；主进程日志显示 `[SessionCommand] Blocked by pending recovery`。评论互动集中在排查该阻塞状态。

Issue [#3364](https://github.com/netease-youdao/LobsterAI/issues/3364) 暂无评论，但症状组合更严重（内存暴涨 + 断连 + turn 被打断）。

两条 Issue 均出自同一作者 MiracleOfRevolutionary，反映的是真实用户在日常使用中遇到的阻断级故障，诉求明确：**需要超时兜底与内存/连接治理**，而非新功能。

## 5. Bug 与稳定性
按严重程度排列：

1. **严重 — 会话永久锁死**：Issue [#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)（OPEN）。会话卡在 `reconciling` 且无超时兜底，被 pending recovery 永久锁定，重启无效。**尚无明确对应 fix PR**，但与今日合并的 [#3367](https://github.com/netease-youdao/LobsterAI/pull/3367)（恢复卡住的 running turn）方向相关，需确认是否覆盖此场景。
2. **严重 — 内存暴涨与反复断连**：Issue [#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)（OPEN）。主进程 RSS 10 分钟内从 238.7MB 升至 6899.4MB，峰值 combined 8825.3MB；同期 dsh mux `closeCode=1006` 断连 11 次，打断进行中的 turn，重启后消失。**暂无 fix PR**。
3. **低 — 技能目录越界判断**：PR [#3365](https://github.com/netease-youdao/LobsterAI/pull/3365)（OPEN）修复 `detectSkillsFromOpenClaw` 使用 `startsWith` 导致同级目录被误判为位于 skills root 之下的问题，属安全/正确性加固，待合并。

综合看，今日稳定性健康度偏弱：两个 OPEN 高严重度 Bug 均未见直接修复 PR。

## 6. 功能请求与路线图信号
今日无独立的功能请求 Issue，但待合并 PR 揭示了路线图信号：

- **新模型接入**：PR [#3357](https://github.com/netease-youdao/LobsterAI/pull/3357)（OPEN）向内置 MiniMax BYOK 目录加入 MiniMax-M4，含图像、视频、思考能力，1M token 上下文、262,144 token 输出上限，并附带增量迁移。若合并，将成为下一版本可预期的能力扩展。
- **技能路径加固**：PR [#3365](https://github.com/netease-youdao/LobsterAI/pull/3365)（OPEN）属正确性修复，合并概率较高。
- 服务端驱动的订阅展示（#3359/#3363）已落地，表明"运营配置免发版"是明确的产品方向。

## 7. 用户反馈摘要
- **痛点一：任务阻塞无法自愈**。用户报告首条消息后可正常发出，之后全被拒绝，客户端重启无效，且仅在主进程日志中可见 `Blocked by pending recovery`——错误提示对用户不可操作，缺少恢复入口。
- **痛点二：资源与连接失控**。同一客户端实例同时出现内存暴涨、mux 反复 1006 断连、进行中 turn 被打断，且重启即消失，说明为瞬时/累积态问题，用户难以自行定位。
- **使用场景**：均为桌面端 + dsh 运行时，触及日常多轮会话的主路径。
- 今日 Issues 👍 与评论量均低，样本有限，尚不足以判断满意度趋势；但两条报告均附有日志与量化指标，可信度高。

## 8. 待处理积压
- PR [#3357](https://github.com/netease-youdao/LobsterAI/pull/3357)（MiniMax M4，open，创建于 2026-12-09）：已跨日未合并，建议维护者确认能力声明与迁移逻辑后尽快处理。
- PR [#3365](https://github.com/netease-youdao/LobsterAI/pull/3365)（技能路径校验，open）：修复明确、范围小，建议优先合并。
- Issue [#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)、[#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)：虽为今日新建，但严重度高且无 fix PR，建议纳入紧急排期，并确认 #3367 是否已覆盖 #3358 的恢复路径。

> 说明：本报告仅基于所提供数据生成；PR 评论数在源数据中多为 `undefined`，故未作评论活跃度排序依据。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目日报 · 2026-12-10

## 1. 今日速览

今日 Moltis 处于**低活跃、以 PR 推进为主**的状态：过去 24 小时无 Issues 更新、无新版本发布、无 PR 合并或关闭；唯一动态是 3 个 OPEN 状态的 PR 有更新。3 个 PR 分别涉及原生模型目录扩展（MiniMax M4/M3.1 Flash）、桌面端基于 Moonframe 重建、以及工具生命周期 Hook 增加 `tool_call_id` 字段，均属功能性增强。整体看项目今日没有进入主干的新代码，健康度平稳但合并吞吐为零，需关注积压。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无 PR 合并或关闭，主干无净推进。在途的 3 个 PR 代表了三条潜在推进方向：

- [#1312](moltis-org/moltis PR #1312) 原生 provider 目录新增 MiniMax-M4（及 M3.1-Flash），属模型生态扩展。
- [#1344](moltis-org/moltis PR #1344) 在 Moonframe（Rust + GPU 加速 UI + 可热重载 Luau mods）上重建桌面应用，目标是与 Web UI 完整功能对齐，并支持单一代码库下的两种构建模式。
- [#1357](moltis-org/moltis PR #1357) 为工具生命周期 Hook 载荷增加可选 `tool_call_id` 字段，声明为 wire-additive（向后兼容）。

## 4. 社区热点

数据中所有 PR 的评论数为 `undefined`、👍 均为 0，Issues 为 0 条，**今日无实质社区讨论热度**。相对而言，更新最贴近当日的是 [#1357](moltis-org/moltis PR #1357)（创建与更新均为 2026-12-10），反映对 Hook 可观测性/关联能力的诉求；[#1344](moltis-org/moltis PR #1344) 体量最大（桌面端重建），是潜在关注焦点，但数据未显示评论或反应。

## 5. Bug 与稳定性

今日无新报告的 Bug、崩溃或回归问题（Issues 更新为 0）。[#1357](moltis-org/moltis PR #1357) 声明修复 #1254，该修复本身即为一个 fix PR，但 #1254 的具体严重程度未在提供数据中说明，故不做推断。

## 6. 功能请求与路线图信号

基于在途 PR，可识别以下可能纳入后续版本的信号：

- **模型目录扩展**：MiniMax-M4 / M3.1-Flash 进入原生模型目录，并保留上游 main 中对 M2 目录的移除（[#1312](moltis-org/moltis PR #1312)）。
- **桌面端架构升级**：以 Moonframe 重建桌面端、追求 Web UI 功能对齐与双构建模式（[#1344](moltis-org/moltis PR #1344)）。
- **Hook 载荷增强**：为 Before/AfterToolCall 等 Hook 载荷附加 `tool_call_id`，便于工具调用链路关联（[#1357](moltis-org/moltis PR #1357)）。

由于今日无合并、无版本发布，上述均属在途信号，无法确认进入下一版本。

## 7. 用户反馈摘要

提供的材料中无 Issues 及 Issues 评论，**无法提炼真实用户痛点、使用场景或满意度**。可参考的仅有 PR 描述所体现的维护者/贡献者意图（模型覆盖、桌面端体验、Hook 可观测性），而非终端用户反馈。

## 8. 待处理积压

- [#1312](moltis-org/moltis PR #1312)：创建于 2026-10-20，至今仍为 OPEN，距今约 7 周未合并，是当前存续时间最长的在途 PR，建议维护者优先评审。
- [#1344](moltis-org/moltis PR #1344)：创建于 2026-12-07，涉及桌面端重建的大范围改动，评审成本较高，建议尽早明确评审计划。
- [#1357](moltis-org/moltis PR #1357)：当日新建，暂不构成积压，但关联 issue #1254，建议同步跟进。

---

*说明：本日报仅依据所提供的 GitHub 数据生成；Issues 为 0 条、PR 评论数据缺失（`undefined`）、无 Release 信息，相关分析已相应标注为不可得。*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目日报 · 2026-12-10

> 数据说明：本次素材中 Issue/PR 链接在原始数据里标注为 `QwenPaw` 仓库路径（如 `agentscope-ai/QwenPaw Issue #9126`），以下沿用该形式的链接。素材未提供 PR 评论数与 👍 数值。

## 1. 今日速览

过去 24 小时 CoPaw 保持高强度开发节奏：Issues 更新 27 条（新开/活跃 20、关闭 7），PR 更新 38 条（待合并 28、合并/关闭 10），无新版本发布。当日关闭的多为存量 Bug（会话备份、配置热重载、浏览器超时等），说明修复链路在持续消化积压。活跃讨论集中在两类议题：Agent 执行纪律与免费额度消耗（#9119）、以及企业版 Platform-Worker 架构向上游拆分（#9143、#9130）。同时待合并 PR 达 28 条，评审吞吐是当前主要瓶颈。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日合并/关闭的重要 PR：

- **#9193 [CLOSED] fix(ci): include console locale and scope tool output test**（zhaozhuang521，size/XS）：CI 范围修正。链接：agentscope-ai/QwenPaw PR #9193
- **#9110 [CLOSED] refactor(website): migrate from Vite SPA to Next.js static export**（yuluo1007，size/XXXL）：官网从 Vite + react-router SPA 迁移到 Next.js App Router 静态导出，部署地址不变（qwenpaw.agentscope.io），仅构建产物变化。这是当日体量最大的已关闭变更。链接：agentscope-ai/QwenPaw PR #9110

关联的已关闭 Issue 显示后端稳定性在持续收敛：备份时间戳异常（#9026）、配置热重载失败（#8969）、浏览器 wait 的 `timeout=0` 被默认值覆盖（#9015）、会话错误快照无限增长（#8674）。

**评估**：进展以"清欠 + 基础设施重构"为主，无用户可见的新功能落地；XXXL 级 PR 已关闭但 28 条待合并，项目向前推进的净增量有限。

## 4. 社区热点

按评论数排序：

1. **#9126 [CLOSED] [invalid] steer 续接与工具调用共用 `cur_iter`，达到迭代上限时强制收尾覆盖进行中的工作**（5 条评论）— 用户报告 `max_iters = 100` 下续接过程消耗迭代预算导致任务被截断。最终以 `[invalid]` 关闭，但评论数最高，说明"续接/多轮预算语义"是用户认知与实现之间的摩擦点。链接：agentscope-ai/QwenPaw Issue #9126
2. **#8979 [CLOSED] chats.json 无已注册会话，1 个 session 文件未被处理**（5 条评论）— 会话数据一致性痛点。链接：agentscope-ai/QwenPaw Issue #8979
3. **#8969 [CLOSED] 保存 channel 配置后默认 Scroll workspace 未热重载（#8532 引入）**（3 条评论）— 明确的回归问题。链接：agentscope-ai/QwenPaw Issue #8969
4. **#9119 [OPEN] Agent 先探索后执行、不遵守 AGENTS.md 纪律，烧光免费模型额度**（2 条评论）— 用户反馈简单命令触发约 25 步探索，打满免费额度触发 429；追加执行纪律后仍出现一次违规；引用 NVIDIA 约 40 次/分、OpenRouter 免费档 20 次/分的限制。链接：agentscope-ai/QwenPaw Issue #9119
5. **#9184 [OPEN] 暂存 worker 写 workspace 文件失败后备份仍可成功**（2 条评论）— 静默数据缺失风险。链接：agentscope-ai/QwenPaw Issue #9184

**背后诉求**：用户关注的核心不是单点 Bug，而是"预算/额度可控性"与"数据完整性可信度"——前者对应 #9119、#9126，后者对应 #8979、#9184、#9026、#8674。

## 5. Bug 与稳定性

按严重程度排列：

**高（数据完整性 / 安全）**
- **#9184 [OPEN] 备份在缺少可读源文件时仍成功归档**（0204zll，源码 rev `3585145b`）— worker 报成功导致归档继续，可能产生不完整备份。**暂无 fix PR**（报告时标注"Related PR(s): None"）。链接：agentscope-ai/QwenPaw Issue #9184
- **#8880 [OPEN] [Security] 默认 skill 扫描 `warn` 模式在 CRITICAL 结论下仍安装，扫描超时 fail-open**（2026-11-24 提交，今日仍在更新）— 定位到 `security/skill_scanner/__init__.py`，可通过 `QWENPAW_SKILL_SCAN_MODE` 覆盖。**未见 fix PR**。链接：agentscope-ai/QwenPaw Issue #8880

**中（请求丢失 / 调度不一致）**
- **#9137 [OPEN] 一次 channel 投递失败会丢弃同会话后续已出队请求**（2.3.1b3，commit `5d3cb182`）— 合并 drain 时的消息丢失。**暂无 fix PR**。链接：agentscope-ai/QwenPaw Issue #9137
- **#9135 [OPEN] 取消 cron 注册可导致调度器与 jobs.json 不同步**（2.3.1b3）— 文件写入完成与注册返回之间的竞态。**暂无 fix PR**。链接：agentscope-ai/QwenPaw Issue #9135
- **#9188 [OPEN] repeat-until 调度拒绝"UTC 截止时间 + 本地开始时间"组合**（rev `3585145b`）— `ScheduleSpec.model_validate` 可复现。**暂无 fix PR**。链接：agentscope-ai/QwenPaw Issue #9188
- **#9125 [OPEN] 已输出部分内容后 StreamIdleTimeoutError 终止回合并以 `MODEL_TIMEOUT` 结束，30 秒空闲 watchdog 不重试**（2.3.1b2，`commandcode:deepseek-v4.1-flash`）。链接：agentscope-ai/QwenPaw Issue #9125

**中低（工具行为 / 平台适配）**
- **#9148 [OPEN] 二次截断旧工具结果会使 `read_file` 指向行内未读部分之后** — 模型被误导跳过内容。链接：agentscope-ai/QwenPaw Issue #9148
- **#9178 [OPEN] 两个 app 单测在 Windows 上需要符号链接权限**（`WinError 1314`）— 影响 Windows 贡献者。链接：agentscope-ai/QwenPaw Issue #9178
- **#8967 [OPEN] Windows Desktop（Tauri/WebView2）中文日期格式硬编码、粘贴图片附件路径被截断为 `C:\`、宽版 Markdown 表格无滚动条** — 已有对应 fix PR **#9189**（fix(console): return standard Windows paths for uploaded attachments，Closes #8967，针对 Bug 2）。链接：agentscope-ai/QwenPaw Issue #8967 / agentscope-ai/QwenPaw PR #9189

**今日已修复关闭**：#9026（1980 年前时间戳导致备份失败）、#9015（`timeout=0` 被替换为 30 秒默认值）、#8969（配置热重载回归）、#8674（错误快照无限占用临时目录）、#8979（会话文件未注册）。

## 6. 功能请求与路线图信号

- **#9143 [OPEN] 为 QwenPaw Runtime 提供通用远程工具执行能力**（wenjunlong）— 由 #8959 拆分，据描述维护团队此前已建议优先推进"Agent Runtime 与工具执行环境分离"，并让普通 Runtime 与 Hub 管理的 Runtime 共用该能力；提出方称企业版已实现并运行。**纳入可能性较高**（属于维护者导向的架构议题），但目前只有 Issue，无对应 PR。链接：agentscope-ai/QwenPaw Issue #9143
- **#9130 [OPEN] 将现有共享空间能力迁移为 Hub 团队 Runtime**（wenjunlong）— 同样由 #8959 拆分，方案为"团队拥有的 Runtime"、成员以各自账号登录并保留实际操作人身份。链接：agentscope-ai/QwenPaw Issue #9130
- **#9191 [OPEN] [Feature] MCP 工具与权限控制 UX 优化**（BorisPolonsky）— 切换单个开关即关闭 Tools & Permissions 面板，批量配置需反复打开；面窄、成本低，**有较大概率被采纳**。链接：agentscope-ai/QwenPaw Issue #9191
- 已在评审中的相关增强 PR：**#9185 [OPEN] feat(acp): report per-turn token usage**（Luohh5）— 若合并将直接缓解"额度不可见"类抱怨；**#9192 [OPEN] feat(creator): release 2.1.0 with video replica and gateway media**（xuanrui-L，size/XXXL）— Creator 2.1.0 增量发布，是下一版本的重要候选。链接：agentscope-ai/QwenPaw PR #9185 / agentscope-ai/QwenPaw PR #9192

## 7. 用户反馈摘要

- **免费额度被探索行为吞噬**（#9119）：用户给出明确 CLI 指令，Agent 先执行约 25 步探索（which/--help/读源码/列目录）导致 429，任务失败并波及后续定时任务；即使写入 AGENTS.md 执行纪律仍被违反一次。场景为按请求数计费的免费渠道用户，痛点在于"指令遵从"缺省不可靠。
- **Agent 行为可预测性**（#9126）：用户希望续接消息与工具调用不共享同一迭代预算，避免"正常任务被强制收尾"。
- **配置/备份可信度**（#8969、#8979、#9184、#9026）：多个不同用户独立报告配置热重载、会话注册、备份完整性、时间戳边界问题，呈现系统性的"状态与实际不一致"主题。
- **Windows Desktop 体验**（#8967、#9178）：中文日期格式硬编码、图片路径显示异常、宽表格被裁切、测试依赖符号链接权限——桌面端与 Windows 贡献者路径仍需打磨。
- **企业集成诉求**（#9143、#9130）：企业用户已自行实现远程工具执行与团队 Runtime，并主动提出上游整合，说明存在真实生产场景与协作意愿。

素材中未见用户对已修复问题的满意度评价内容。

## 8. 待处理积压

长时间开放且今日仍有更新的重要项：

- **#8880 [OPEN] [Security] skill 扫描 fail-open**（2026-11-24 创建，已 16 天，2 条评论）— 安全问题长期无 fix PR，建议优先排期。链接：agentscope-ai/QwenPaw Issue #8880
- **#8967 [OPEN] Windows Desktop 三项 UI/路径问题**（2026-11-28 创建，13 天）— 仅 Bug 2 获 #9189 覆盖，其余两项仍未有对应 PR。链接：agentscope-ai/QwenPaw Issue #8967
- **#8905、#8907、#8911、#8915、#8917、#8909、#8932、#8933 [OPEN]**（均由 passionworkeer 于 2026-11-25/26 提交，size/XS–S，今日统一更新）— 8 条小体量修复 PR（JSON Pointer RFC 6901、`allOf` schema、空文本块、JSON 提取、分段/合并边界、`as_list` 空值）积压已 15 天，多为防御性修复，建议批量评审以释放贡献者动力。链接：agentscope-ai/QwenPaw PR #8905（同组其余见 #8907 / #8911 / #8915 / #8917 / #8909 / #8932 / #8933）
- **#8974 [OPEN] fix(providers): 识别 OpenAI 兼容模型发现中的 `max_input_tokens`**（2026-11-29 创建，11 天，Fixes #8890）— 影响上下文窗口识别准确性。链接：agentscope-ai/QwenPaw PR #8974
- **#8933 / #8932** 中提及的 #8931、#8930 关联 Issue 状态未在素材中给出，建议维护者核对闭环情况。

**评述**：今日关闭量与待合并量之比为 10:28，加上 8 条同作者 XS/S 级 PR 长期滞留，评审带宽而非提交量是当前最值得投入的环节。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目日报 · 2026-12-10

## 1. 今日速览

今日项目活跃度偏低，过去24小时仅有 1 条 Issue 更新，无 PR 活动、无版本发布。唯一动态为外部服务商 AIMLAPI 主动提交的集成请求（Issue #729），属于生态合作类提议而非用户 Bug 或核心功能诉求。合并/关闭通道全天静默，代码层面无实质推进。整体处于平稳低活跃状态，项目健康度无异常信号，但维护者响应此类商业合作类 Issue 的节奏值得后续观察。

## 2. 版本发布

今日无新版本发布。

## 3. 项目进展

今日无合并或关闭的 PR，项目功能与修复层面无向前推进。

## 4. 社区热点

- **Issue #729 [OPEN] Add AI/ML API as a provider and a web_search backend** — 链接：qhkm/zeptoclaw Issue #729
  - 作者：Lookoff-AIMLAPI | 创建/更新：2026-12-10 | 评论：0 | 👍：0
  - 内容为 AIMLAPI 团队自荐，称其聚合平台可在单一 API 中提供 10,000+ 模型与 MCP 工具，现有 400k+ 用户，希望成为 ZeptoClaw 的模型 provider 及 `web_search` 后端。
  - 分析：这是典型的第三方生态集成请求，由服务商主动发起以接入项目生态。其诉求是获得分发入口，而非解决既有用户问题。当前零评论、零反应，尚未形成讨论，建议维护者明确 provider 接入标准后再评估。

## 5. Bug 与稳定性

今日无 Bug、崩溃或回归问题报告。

## 6. 功能请求与路线图信号

- **新增 provider 与 `web_search` 后端（Issue #729）**：请求将 AIMLAPI 纳入模型 provider 体系并提供搜索能力。是否纳入下一版本尚无法从现有数据判断——该 Issue 无对应 PR、无维护者回应，纳入与否取决于项目对第三方聚合平台 provider 的既有接入策略。

## 7. 用户反馈摘要

今日唯一 Issue 来自服务商方而非终端用户，未包含真实使用痛点、场景或满意度反馈。其摘要提及"希望使用某能力的 ZeptoClaw 用户"作为需求动机，但内容截断，无法确认具体使用场景。

## 8. 待处理积压

本次数据仅覆盖过去24小时，未提供长期未响应的 Issue/PR 信息，无法评估积压情况。当前唯一待处理项为 Issue #729（当日新开，尚不构成积压），提醒维护者关注其对 provider 接入请求的响应时效。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 · 2026-12-10

## 1. 今日速览

项目今日处于高强度活跃状态，但吞吐失衡：过去 24 小时 38 条 Issue 更新与 50 条 PR 更新，而合并/关闭的 PR 仅 3 条，待合并积压 47 条。Issue 侧新开/活跃 28 条、关闭 10 条，说明分类与收敛仍在进行，但 PR 侧审查带宽明显不足。安全与凭据作用域议题成为主线，多条 RFC、Tracker 与大型 PR 围绕“操作员管理凭据的受限使用”同步推进。整体活跃度高、健康度中等偏紧——积压增长快于合并速度，风险标注为 high 的 PR 数量值得警惕。

## 2. 版本发布

过去 24 小时无新版本发布，故省略本节。

## 3. 项目进展

今日合并/关闭共 3 条 PR，数据未提供具体明细；Issue 侧关闭 10 条，其中以下条目与项目推进直接相关：

- **#11696 [CLOSED]** runtime 系统提示词每轮从磁盘重建，导致 personality 文件修改击穿所有活跃会话的提示词缓存（成本类 S2）。已关闭，属于运行时性能与成本的实质改善。https://github.com/zeroclaw-labs/zeroclaw/issues/11696
- **#12043 [CLOSED]** `glob_search` 的两个 `allowed_roots` 缺陷：静默丢弃工作区外已授权匹配、在只读允许根下拒绝绝对模式。已关闭，属安全/沙箱语义修正。https://github.com/zeroclaw-labs/zeroclaw/issues/12043
- **#13088 [CLOSED]** Telegram 支持“仅话题”级 trusted_groups 条目（`chat_id:thread_id`）。已关闭，是渠道权限粒度的细化。https://github.com/zeroclaw-labs/zeroclaw/issues/13088

整体看，今日进展以小步修复与关闭为主，大型 PR（#12438、#11847、#12408 等 size:XL）仍停留在审查/更新阶段，项目向前推进幅度有限。

## 4. 社区热点

- **#12422 [OPEN, type:rfc, topic:identity-access]** RFC：操作员管理出站凭据的受限使用，20 条评论，为今日讨论最热条目。核心诉求是让操作员授权 agent 对某服务执行任务，而不向 agent 暴露底层凭据。https://github.com/zeroclaw-labs/zeroclaw/issues/12422
- **#8794 [OPEN, priority:p1, risk:high]** Web 面板中工作中途停止 agent，会将其工具调用与思考内容从上下文中抹除（S1 工作流阻塞，7 条评论）。https://github.com/zeroclaw-labs/zeroclaw/issues/8794
- **#12697 [OPEN, type:tracker]** 将 `zeroclaw-runtime` 拆分为更小 crate 的路线图 Tracker，6 条评论、1 个 👍。反映维护者对运行时单体化的持续关切。https://github.com/zeroclaw-labs/zeroclaw/issues/12697
- **#10073 [OPEN, risk:high]** 退役 `StoragePolicy::Rolling`（未配置实例的默认策略），将行数上限并入 Rotating，并扩展 `/api/logs` 跨段文件查询，6 条评论。https://github.com/zeroclaw-labs/zeroclaw/issues/10073
- **#10976 [OPEN]** WhatsApp Web 渠道双向 @提及失效：入站为裸 JID 数字、出站为纯文本且无 `mentionedJid`，6 条评论。https://github.com/zeroclaw-labs/zeroclaw/issues/10976

分析：热点集中在“安全边界内的凭据委派”与“运行时架构收敛”两条主线；而评论数最高的 bug 类条目（#8794、#10976）均属长期未解决的体验/协议层缺陷，说明渠道与 UI 细节仍是用户日常摩擦点。

## 5. Bug 与稳定性

按严重程度排列如下：

- **S1 · #12126 [OPEN]** 出站附件标记在工作区检查前规范化模型给出的路径；在 Windows 上，UNC 目标会使守护进程向攻击者的 SMB/WebDAV 服务器进行认证，造成凭据泄露。6 个渠道受影响。未标注 fix PR。https://github.com/zeroclaw-labs/zeroclaw/issues/12126
- **S1 · #8794 [OPEN, priority:p1, status:accepted]** 停止 agent 导致工具调用与思考内容从上下文丢失，工作流阻塞。未标注 fix PR；相关 #11911“保留已完成的工具结果”为 OPEN 状态，可能有关联但数据未明示。https://github.com/zeroclaw-labs/zeroclaw/issues/8794
- **S2 · #13133 [OPEN]** Slack Socket Mode 无客户端存活检测，静默断连时读循环永久挂起，已观察到 28 小时静默中断；v0.9.0 与 main（47967f1）读循环字节级一致。无 fix PR。https://github.com/zeroclaw-labs/zeroclaw/issues/13133
- **S2 · #13172 [OPEN, topic:memory]** `zeroclaw migrate openclaw` 经无作用域内存句柄导入，记忆落在名为 `default` 的 agent 下，用户自身 agent 无法读取。无 fix PR。https://github.com/zeroclaw-labs/zeroclaw/issues/13172
- **S2 · #13152 [OPEN]** 使用 `[channels_config]` 拼写的 V2 配置在 `config migrate` 后丢失全部渠道（v0.7.3/v0.7.5 将该拼写读作 `channels`）。无 fix PR。https://github.com/zeroclaw-labs/zeroclaw/issues/13152
- **S3 · #10976 [OPEN]** WhatsApp Web 双向提及失效，行为降级。无 fix PR。https://github.com/zeroclaw-labs/zeroclaw/issues/10976

小结：今日新报的 #13133、#13172、#13152 均为无 fix PR 的回归/可靠性问题，且集中在迁移工具与渠道连接性上，建议优先排期。

## 6. 功能请求与路线图信号

- **Azure OpenAI 身份认证 · #7342** 部分 Azure 订阅策略禁止 API Key，需要基于身份的认证。provider 层改造，属可预期纳入的配置类特性。https://github.com/zeroclaw-labs/zeroclaw/issues/7342
- **Web 聊天链接直开新会话 · #12899** 新增 `/agent/<alias>/new`，配合 `?q=` 预填消息框，服务搜索引擎入口场景。改动面小（web），落地可能性较高。https://github.com/zeroclaw-labs/zeroclaw/issues/12899
- **RunPod/ComfyUI 图像生成 provider · #7875** 以 provider 级配置接入，避免向共享 `[image_gen]` 块添加专用字段；当前状态为 parking-lot、p3。https://github.com/zeroclaw-labs/zeroclaw/issues/7875
- **Goal Mode 路线图 · #10341（Tracker）** 协调已接受的 V1/V2 决策（#8303、#9702），V3 保持可见但未预批。https://github.com/zeroclaw-labs/zeroclaw/issues/10341
- **接收方自主会话消息 · #11119（Tracker）** RFC #11027 的实现承载点，规划首个原生 Code 切片。https://github.com/zeroclaw-labs/zeroclaw/issues/11119

与 PR 结合的判断：凭据作用域主线已有大量 XL 级 PR 在途（#12408 管理受限 HTTP 凭据、#12490 受限 Authorization Token、#12596 浏览器用户名/密码与 TOTP 独立作用域、#12695 受限 WebDAV 操作），与 #12422 RFC 形成呼应，最有可能成为下一版本的重点方向；但多数标注 risk:high 或需维护者审查，短期内合并概率有限。

## 7. 用户反馈摘要

- **凭据安全是最大诉求**：操作员希望在不泄露底层凭据的前提下授权 agent 执行任务（#12422，20 条评论），并指出 Azure 订阅策略可能直接禁止 API Key（#7342）。企业部署场景特征明显。
- **多用户/多租户风险被明确指出**：报告者在 #12126 中称，对多用户服务器中的 bot 而言 S0 也“站得住脚”，说明用户已在生产多用户环境中运行 ZeroClaw。
- **长期可靠性痛点**：#13133 的 28 小时静默中断发生在 NAT 后的 Linux 客户端，反映真实边缘网络部署下的连接健康问题。
- **迁移体验不满意**：#13172（迁移后记忆写到 `default` agent 下不可读）与 #13152（迁移丢失渠道）均为迁移路径上的数据/配置丢失，直接影响 OpenClaw 用户切换成本。
- **渠道细节打磨不足**：WhatsApp Web 提及双向失效（#10976），属日常交互层面的可感知缺陷。

## 8. 待处理积压

- **PR #11847 [OPEN, size:XL, needs-maintainer-review, risk:high]** 原生 Rust XMPP 渠道（含可选 legacy OMEMO），自 2026-10-19 起挂起，涉及多份依赖与渠道标签。其合并前需先决断 #12319 中提出的 8 项精确版本重复 crate 允许与本地 `xmpp-parsers` 维护问题。https://github.com/zeroclaw-labs/zeroclaw/pull/11847 · https://github.com/zeroclaw-labs/zeroclaw/issues/12319
- **PR #11868 [OPEN, size:XL, needs-maintainer-review, risk:high]** 在派发前阻止重复调用并保留收尾逻辑，自 2026-10-19 起待审；配套文档 PR #12265 同样 OPEN。https://github.com/zeroclaw-labs/zeroclaw/pull/11868
- **PR #11869 [OPEN, size:XL, needs-maintainer-review, risk:high]** 可选的任务级 SSH 传输复用，自 2026-10-19 起待审；配套文档 PR #12266 同样 OPEN。https://github.com/zeroclaw-labs/zeroclaw/pull/11869
- **PR #12459 [OPEN, do-not-merge, status:blocked]** Web 渠道为 OIDC 会话启用浏览器语音，自 2026-11-15 起处于阻塞与禁止合并状态，需明确解阻条件或关闭。https://github.com/zeroclaw-labs/zeroclaw/pull/12459
- **依赖健康度积压**：#12505 追踪 chrono / chrono-tz 无维护依赖（RUSTSEC-2026-0543、RUSTSEC-2026-0555，cargo-deny 无安全升级路径）；#12322 升级捆绑 SQLite 而不豁免公告。今日新增的 #13239 已就 lettre 0.11.26 修复 5 项 SMTP 公告（RUSTSEC-2026-0665 至 0669），说明依赖安全债正在被逐项清偿。https://github.com/zeroclaw-labs/zeroclaw/issues/12505 · https://github.com/zeroclaw-labs/zeroclaw/pull/12322 · https://github.com/zeroclaw-labs/zeroclaw/pull/13239
- **长期优先 bug**：#8794（p1，2026-07-07 起）与 #12126（S1 凭据泄露，2026-10-30 起）均无 fix PR，建议维护者优先指派。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*