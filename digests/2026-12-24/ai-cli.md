# AI CLI 工具社区动态日报 2026-12-24

> 生成时间: 2026-12-24 17:18 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比

# AI CLI 工具生态横向对比分析报告 · 2026-12-24

> 数据范围：8 个主流 AI CLI 工具仓库在 2026-12-24 的社区动态（Kimi Code CLI 当日无活动）。

---

## 1. 生态全景

今日生态呈现明显的"**稳定性收尾期**"特征：9 个样本中仅 2 个有稳定版发布（Claude Code v2.1.358、Qwen Code v0.31.1），Codex 则连续 4 个 alpha 预发布仍在滚动迭代。社区讨论的重心已整体从"新增能力"转向"已落地能力的正确性"——缓存与额度不透明、权限审批噪音、MCP/插件生命周期治理、跨平台（尤其 Windows）兼容性构成跨工具的共同痛点。与此同时，多代理/子代理（subagent）、上下文压缩与请求边界管理、远程与多端协同成为并行演进的三条主线。一个值得注意的分化现象是：多个仓库出现"机器人 CI 失败帖评论数最多"或"bot 批量小修"的情况，说明**自动化产生的噪声正在挤压真实技术信号的可见度**。整体而言，生态正在从"能力竞赛"过渡到"工程化与治理竞赛"。

---

## 2. 各工具活跃度对比

| 工具 | Release（24h） | Issues 更新 | 热点 Issue 评论量级 | PR 更新 | 活跃度判定 | 主要活跃面 |
|---|---|---|---|---|---|---|
| **Claude Code** | v2.1.358（补丁） | ≈50 条 | 207（#69044 长期反馈帖） | **1 条** | 高讨论 / 极低代码产出 | Issue 讨论 |
| **OpenAI Codex** | 4× `rust-v0.181.0-alpha` | 大量 | 63（#68860） | 20+（bot 批量） | 高 / 偏自动化 | 额度与缓存 |
| **Gemini CLI** | 无 | ≈50 条 | 14（#22323） | 10+ | 中 | subagent 可靠性 |
| **GitHub Copilot CLI** | 无 | 10+ | 8（#5283） | **0** | 低 / 偏静默 | 权限与 Windows |
| **Kimi Code CLI** | 无 | 无 | — | 无 | **无活动** | — |
| **OpenCode** | `cli-rs-v0.1.0-preview.9` | 大量 | 14（#39986） | 10+（多条当日关闭） | **最高** | core 修复 + Rust 客户端 |
| **Pi** | 无 | ≈50 条 | 12（#9566） | 7（**全部 CLOSED**） | 高 / 提交密集 | 兼容性与会话健壮性 |
| **Qwen Code** | v0.31.1 + Desktop + SDK | 大量 | **266**（CI 失败帖 #20732） | 10+ | 高，但被 CI 噪声主导 | 托管 Agent 运行时 |
| **DeepSeek TUI** | 无 | 12 条 | 4（#7917） | 6 新提交 + 4 关闭 | 中 / 响应快 | 性能超时与桥接 |

**关键读数**：
- **PR/Issue 比例极端失衡**：Claude Code（50+ Issue 更新 vs 1 PR）与 GitHub Copilot CLI（10+ Issue vs 0 PR）显示社区能量几乎全在反馈端，代码贡献极低。
- **当日关闭率最高的三个仓库**：Pi（7/7 PR 全 CLOSED）、OpenCode（#75954/#75941/#75833 当日闭合）、DeepSeek TUI（#7942/#7947 当日闭合），说明小型缺陷修复节奏良好，但架构类 Issue 普遍滞留。
- **评论量不可直接横比**：Qwen Code 的 266/217 条评论与 Claude Code 的 207 条均来自机器人或长期聚合帖，真正的高质量单题讨论峰值在 Codex（#68860，63 条）。

---

## 3. 共同关注的功能方向

### ① 额度、缓存与成本可解释性
- **Codex**：周额度数小时耗尽（#67784）、恢复会话后缓存命中 4.4%（#68640）、空闲 2 小时后 19/19 零缓存（#70463）、要求拆分 ChatGPT/Codex 额度（#68770）。
- **Claude Code**：5 小时限额重置后立即打满（#116946）。
- **Copilot CLI**：Claude 提示缓存 TTL 可配置化（#5220，👍30，当日最高赞）。
- **OpenCode**：模型定价与每模型成本展示（#65558）、请求 `OPENCODE_PASSWORD_FILE`（#52156）。
- **Gemini CLI**：削减每回合 ~36.6k tokens 上下文基线（#19561）、grep 结果上限（#29822）。

→ 共同诉求：**用量轨迹可解释、缓存行为可预测、成本可本地估算**。Qwen Code PR #22149 已给出"本地计算用量/成本/缓存节省"的落地样例。

### ② 权限审批噪音 vs 安全边界
- **Claude Code**：Artifact 评论每次读取需审批（#116187）、Bypass 模式下跨会话权限模式丢失（#106441）、auto mode 与 PreToolUse hook 冲突拖垮整批调用（#109300）。
- **Copilot CLI**：MCP skill 加载后对无关工具反复弹审批（#5846）、Windows 沙箱白名单被忽略（#5580）、agent 强杀 PowerPoint 致未保存工作丢失（#5849）。
- **OpenCode**：auto-accept 不适用于 web search provider 提示（#75935）。
- **Gemini CLI**：沙箱拒绝路径被截断导致授权范围扩大（#31008）、信任目录规则优先级错误（#30989）。
- **Qwen Code**：自动压缩后审查型 skill 越权（#16418，P1）。
- **DeepSeek TUI**：Windows ACL 校验误报阻断会话切换（#7958）。

→ 统一判断：**审批摩擦感 > 安全性收益**已成共识抱怨；同时"白名单漏判"与"自动模式过度放行"两种相反方向的缺陷并存。

### ③ MCP / 插件 / 技能的生命周期治理
- **Codex**：MCP 目录预热取消测试（#70568）、MCP 插件清单绑定执行器（#70539）。
- **Claude Code**：Windows stdio MCP 进程泄漏（#79740）、插件名跨 marketplace 冲突（#118060）、hook 脚本路径未加引号（PR #95698）。
- **Copilot CLI**：非交互模式 MCP OAuth 回归（#5848）、插件语义化版本 pin（#5826）。
- **OpenCode**：外部 TSX 插件打包加载失败（#39986）、Desktop 插件 VM 被 SliceExceeded 杀掉（#75953）。
- **Pi**：MCP `oauth.clientId` 未展开环境变量（PR #13635）、慢速 MCP 连接被 5 秒握手超时误杀（DeepSeek TUI #7909 → PR #7942）。

→ 生态进入"**多来源同名同类治理期**"：命名冲突、版本锁定、凭据解析、进程生命周期均有跨工具覆盖。

### ④ Subagent / 多代理成熟度
- **Gemini CLI**：MAX_TURNS 中断误报 GOAL success（#22323，P1）、模型不主动调用 skills/subagent（#21968）、轨迹需可 `/chat share`（#22598）、缺评测策略（#22601）。
- **Codex**：模型列表展示 `gpt-6.3-astra` 却被后端拒绝（#68860，63 评论）、桌面子代理任务委派（#68062）。
- **OpenCode**：Desktop/Web 可直接向 subagent 会话发起提示（PR #75928）、嵌套 subagent 自动分组（#61573）。
- **Qwen Code**：Stream-JSON 下前台子代理审批请求丢失致永久挂起（#22325，P1）。
- **Pi**：codemode 非法调用污染会话（#12150）、嵌套 Error 序列化丢 message/name（#10650）。
- **Claude Code**：跨会话消息滞留导致 sender 权限模式不明（#106441）。

→ 共同缺口是**终止状态语义、主动触发率、可观测性三者**，而非模型能力本身。

### ⑤ 上下文压缩与请求边界
- **Codex**：自动压缩回传 85MB base64 音频致 4.2GB JSONL 膨胀（#67470）、短 WAV 触发高频压缩（#70536）。
- **OpenCode**：压缩后活跃 skill 指令丢失（PR #75804）、压缩阈值与溢出保护拆分（PR #75819）、v2 文件系统快照 mutation-epoch 重设计（#44511）。
- **Pi**：溢出检测应计入 cacheWrite（#13642）、`maxRequestBytes` + 413 图片恢复（#13634）、`length` 停止误判（#12327）。
- **Gemini CLI**：非交互模式上下文溢出静默退出（PR #30884）、背景日志读取丢数据（PR #30924）。
- **DeepSeek TUI**：compaction 摘要以 `role: User` 发送、与用户原话不可区分（#7956，PR #7959）、实时上下文百分比诱发模型提前收尾（#7954）。
- **Qwen Code**：阈值触发交接续写 vs 原地摘要（#15545）。
- **Claude Code**：Monitor 工具 `timeout_ms` schema 上限 3600000 但实测 ~30 分钟（#94393）。

### ⑥ 跨平台兼容性（Windows 为绝对高地）
- **Windows**：Claude Code（Git Bash `rm` 检测已修、Playwright Chrome 触发系统登录失败 #114083、MCP 泄漏）、Codex（`CreateProcessSecurityEnvironment 0x8007000F` #59941、侧栏串台 #67099、线标题失败 #70173、Junction 归档**数据丢失** #34702）、Copilot CLI（ConstrainedLanguage 误报**已关闭**、Intune 部署 #5847、非 ASCII 路径语音模型 #5841）、Gemini CLI（符号链接测试跳过 #30892）、Pi（控制台窗口 #13517、WezTerm 崩溃 #13638）、Qwen Code（鼠标滚轮与文本选择失效 #21459，PR #22355 修复）、DeepSeek TUI（DACL 误报 #7958）。
- **macOS/Safari**：Safari 直接阻断 Artifact 查看（Claude Code #108712）、Claude Projects 幽灵会话（#97201）。
- **Linux/Wayland**：browser subagent 在 Wayland 下失败（Gemini CLI #21983，P1）、Monitor 工具行为不符（Claude Code #94393）。
- **WSL2**：剪贴板图片粘贴（Gemini CLI PR #31007）。

---

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线与生态特征 |
|---|---|---|---|
| **Claude Code** | 桌面端 + 远程控制 + hooks/插件/Artifact 全栈产品化 | 专业开发者、多端重度用户 | 闭源产品迭代快、补丁频繁；社区以 Issue 反馈为主，PR 极稀少；桌面端与 CLI 功能对齐是核心张力 |
| **OpenAI Codex** | Rust 原生客户端 + 沙箱 + 云执行 + MCP | 企业/团队、Windows 桌面办公 | 高频 alpha 滚动 + bot 批量 PR；Windows 成熟度是主要短板；额度治理与 ChatGPT 工作区边界未隔离 |
| **Gemini CLI** | Subagent 生态 + bash-first + 零依赖沙箱 | 开源开发者、Linux 桌面 | 开放协作度高（PR 质量与数量均衡）；路线争议集中在"利用模型原生 POSIX 偏好 + 沙箱"；转向稳定性收尾 |
| **GitHub Copilot CLI** | 企业身份（GitHub App）+ 权限/沙箱 + MCP | 企业受管环境（AppLocker/WDAC/Intune） | 当日零 PR、仅 Issue；企业部署链路为第一优先级；版本回归需谨慎对待（1.0.128→1.0.129 MCP OAuth） |
| **OpenCode** | Rust 终端客户端 + 插件生态 + 多 server TUI/Desktop | 插件作者、性能敏感者、Nix/自托管用户 | **最活跃且最多元**：preview 客户端、NixOS 模块、ecosystem 插件表、ACP 子会话；但 v2 架构类 Issue 滞留 |
| **Pi** | Provider 抽象 + codemode + Pi Roam 远程 | 自建 provider、多机协作用户 | 提交密集且当日 7/7 PR 关闭；关注自定义 `models.json`、凭据命令、跨终端渲染；性能报告有可量化基线 |
| **Qwen Code** | 托管 Agent 服务（`qwen serve`）+ Web Shell + SDK | 平台化/多租户部署方 | 服务化路线最激进（Broker、租约、Inbox 策略、舰队控制台）；CI 机器人噪声严重淹没信号 |
| **DeepSeek TUI** | Rust TUI + 五平台 IM 桥接（飞书/企业微信/微信/钉钉/Telegram） | 消息平台接入、长会话用户 | 单批修复多条超时/静默失效；桥接集成密度最高；外部贡献者活跃 |
| **Kimi Code CLI** | — | — | 当日无活动，无法评估 |

**技术路线三条分野**：
1. **原生运行时派**（OpenCode Rust 客户端、Codex Rust、DeepSeek TUI Rust）——追求性能与脱离 Node/Bun 运行时。
2. **服务化/平台派**（Qwen Code `serve`、Codex 云执行器、Pi Roam 远程）——从本地 CLI 转向可托管、多租户、可远程驱动的服务。
3. **多端产品派**（Claude Code、OpenCode Desktop、Pi Roam macOS）——CLI + Desktop + 移动端 + 远程控制的一致性成为新战线。

---

## 5. 社区热度与成熟度

**第一梯队（高活跃 + 快速迭代）**
- **OpenCode**：当日唯一同时具备新 Release、10+ PR（含当日闭合）、大量 Issue 的仓库，且覆盖 Rust 客户端、NixOS 模块、桌面端、插件目录多个子生态。**迭代最快**，但 v2 架构问题（#44511、#54026）滞留数周，风险与活力并存。
- **Pi**：50 Issue + 7 PR 全关闭 + 可量化性能报告（12000 随机用例差分），协作摩擦点明确（维护者需 `lgtm` 接收投稿）。
- **Qwen Code**：Release + Desktop + SDK 三线齐发，PR 集中在托管服务可靠性（Broker 重试、租约、内存上限）。但 CI 机器人帖（266 + 217 评论）主导讨论量，**信号噪声比最差**。

**第二梯队（高讨论 / 低代码产出）**
- **Claude Code**：Issue 讨论极其密集（207 评论长期帖为第一热点），但 24h 仅 1 条 PR。社区精力明显偏离代码贡献，积压的可复现缺陷（Monitor、Safari、`.session-aliases`、MCP 泄漏）值得产品侧优先排期。
- **Gemini CLI**：无 Release、10+ PR、讨论聚焦 subagent 语义，处于"能力已落地、稳定性收尾"的中期成熟阶段。
- **OpenAI Codex**：版本迭代最激进（4 个 alpha），但 PR 多为 bot 一次性小修、缺少面向额度/缓存/子代理一致性的公开路线图；Windows 存在数据丢失级未解 Issue（#34702，自 7 月）。

**第三梯队（低活跃或在降温）**
- **GitHub Copilot CLI**：24h 零 Release、零 PR，仅 Issue 流动；但存量质量信号清晰（高赞缓存 TTL 需求、版本回归、企业部署三大阻力）。
- **DeepSeek TUI**：Issue 基数最小（12 条），但当日 4 条 PR 闭合、外部贡献者（akzarma、1RB、ksuvar、Ciastekbatak）首次贡献，属**小而快**的修复节奏。数据源链接存在仓库名不一致问题（`codewhale-hq/Codewhale` vs `Hmbown/DeepSeek-TUI`），需核实。
- **Kimi Code CLI**：当日无任何活动，数据点不足以评级。

---

## 6. 值得关注的趋势信号

**信号一："假成功 / 静默失败"正在成为新一类高严重度缺陷**
Gemini CLI 的 MAX_TURNS 被误报为 GOAL success（#22323）、Claude Code 的 Monitor 实际寿命与 schema 不符（#94393）、DeepSeek TUI 的搜索超时吞掉全部命中（#7905）与自动化 active 却永不触发（#7916）、Qwen Code 的后台通知跨会话错投（#21886）、OpenCode 的 `/api/command` 首次返回空列表（#63145）、Pi 的 provider 已注册却报"未配置"（#13612）。
→ **对开发者的价值**：在自动化流水线里使用任何 CLI 时，不能仅凭退出码/状态字段判断成功，必须交叉验证关键产物。这也提示工具方：错误语义本身是产品契约。

**信号二：权限体系正从"开关"演化成"策略层"**
OpenCode 借鉴 GitHub Copilot 的 assisted permissions（#64656）、Qwen Code 的 Inbox 策略变更预览与按范围回滚（PR #22321/#22322）、Claude Code 的 auto mode 分类器、DeepSeek TUI 提议由决策模型充当 Auto-Review guardian（#7962）。
→ 提示：**审批策略将可配置、可审计、可回滚**；当前最现实的痛点是"误报"与"漏判"并存，选型时应评估该工具是否提供 per-tool 粒度与跨会话权限状态传递。

**信号三：上下文管理从"能不能压缩"转向"压缩后语义对不对"**
DeepSeek TUI 的 compaction 摘要与用户输入不可区分（#7956）、OpenCode 压缩后活跃 skill 指令丢失（PR #75804）、Codex 音频把 JSONL 撑到 4.2GB（#67470）、Pi 要求溢出检测计入 cacheWrite（#13642）、Qwen Code 提出阈值交接续写替代原地摘要（#15545）。
→ 提示：长任务可靠性取决于**压缩策略是否正确表达"谁说的、还剩下什么约束、预算用在哪"**，而非压缩率。

**信号四：缓存命中率是恢复会话场景的系统性弱点**
Codex 的三组精确数据形成完整证据链：恢复会话 4.4% 命中（#68640）、空闲 ≥2 小时后 19/19 零缓存（#70463）、周额度数小时耗尽（#67784）；Copilot CLI 则以 👍30 要求可配置 TTL（#5220）。
→ 提示：**"恢复长会话"是最高频场景，恰恰是缓存最差、成本最不可预期的地方**。团队评估成本模型时应把这一场景单独压测。

**信号五：多端 + 远程控制正在成为主流工作流，而非边缘场景**
Claude Code 的跨设备会话分区同步（#113820）、Remote Control 侧边栏归类（#117948）、iOS 双向语音（#117616）；Pi Roam 打开自托管 https 实例（#13445，👍5）；Codex 的移动端云执行器连续启动失败（#69463）；Qwen Code 的双面多租户状态与舰队运维控制台（#21519）。
→ 提示：会话的承载方式（哪个设备持有上下文）、通知路径与审批入口需要按多端重新设计；这也是当前权限类缺陷（跨会话消息滞留、幽灵会话、审批导向错误线程）的直接来源。

**信号六：自动化产出的噪声正在成为治理问题**
Qwen Code 机器人 CI 帖累计 266 + 217 + 86 条评论；Codex 当日 20+ PR 由 `copyberry[bot]` 提交且绝大多数为一次性小修；两者的共同效果是**淹没真实失败信号**。
→ 提示：关注者需要人工建立过滤规则（只看 P1 标签、只看有 repro 的 Issue、只看非 bot PR），否则难以在噪声中识别方向性变化。

**信号七：Windows 是当前质量密度的绝对高地，且包含数据丢失级问题**
跨 7 个工具共约 20 条 Windows 相关议题，涵盖进程创建失败、沙箱白名单失效、ACL 误报、Intune 部署受阻、鼠标/剪贴板不可用、Junction 归档误删外部目录文件（Codex #34702，自 7 月未解）。
→ 提示：Windows 用户应将"受管 worktree 归档"、权限模式切换、MCP 重连等路径视为风险面并备份；负责选型的技术决策者可为 Windows 场景单独设验收门槛。

**信号八：插件/MCP 生态进入分发规范期**
跨 marketplace 插件重名（Claude Code #118060）、hook 脚本路径未加引号（PR #95698）、插件语义化版本 pin（Copilot #5826）、MCP `oauth.clientId` 未解析（Pi PR #13635）、MCP 进程泄漏（Claude Code #79740）、Desktop 插件 VM 被杀（OpenCode #75953）。
→ 提示：插件作者正在把 TUI/Desktop 当可编程平台用，但**宿主缺少稳定的扩展点与可自证的运行环境**；生态规模上来后，命名空间、版本锁定、资源隔离将成为入场门槛。

---

## 附：一页结论

| 结论 | 依据 |
|---|---|
| 整体进入工程化收尾期，能力扩张放缓 | 9 个样本中仅 2 个稳定版发布 |
| 最活跃的是 OpenCode，最快收口的是 Pi 与 DeepSeek TUI | 当日 PR 闭合率 |
| 讨论量最大但代码产出最低的是 Claude Code（1 PR）与 Copilot CLI（0 PR） | PR/Issue 比 |
| CI 机器人噪声最严重的是 Qwen Code | #20732（266）、#20783（217） |
| 最高严重度未解问题是 Codex Windows Junction 数据丢失（#34702） | 自 7 月保持开启 |
| 最高社区投票需求：Copilot 缓存 TTL 可配置（👍30）、Claude Code 桌面端自定义主题（👍114）、内置 secrets management（👍43） | 点赞数 |
| 选型风险最高场景：恢复长会话的缓存/额度行为、Windows 受管归档、非交互模式下的 subagent 审批通道 | 跨工具交叉证据 |

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills（PR 50 条、Issues 50 条），数据截止 2026-12-24。
> 说明：本批 PR 数据的评论字段均为 `undefined`、👍 均为 0，无法按评论数实际排序；以下排行依据 Issue 讨论热度、PR 更新活跃度与修复关联度综合判断。

## 1. 热门 Skills 排行（关注度最高）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **skill-creator** — PR [#1298](https://github.com/anthropics/skills/pull/1298)、[#1681](https://github.com/anthropics/skills/pull/1681) | 技能创建与触发评估工具链 | 触发评估存在误判：并行 worker 命令探测互相竞争、Windows 子进程管道 `select()` 失效、无关工具中断扫描；`package_skill.py` 直接执行报 `ModuleNotFoundError` | 均 OPEN |
| 2 | **mcp-builder** — PR [#1742](https://github.com/anthropics/skills/pull/1742)、[#2211](https://github.com/anthropics/skills/pull/2211) | MCP 服务器构建与评估 | 适配 `mcp>=2.0.0`：`streamablehttp_client` 更名 `streamable_http_client`、自定义 header 改由 `create_mcp_http_client` 配置；评估运行不完整时应报错而非打分 | 均 OPEN |
| 3 | **pdf** — PR [#2212](https://github.com/anthropics/skills/pull/2212) | 可填写 PDF 表单字段提取 | `/Kids` 子节点中的 widget 被 `get_field_info()` 跳过，仅 `/Btn` 字段被部分挽救，导致字段丢失 | OPEN |
| 4 | **xlsx** — PR [#2019](https://github.com/anthropics/skills/pull/2019) | 工作簿重算与外部链接风险检测 | 仅检查工作簿级 `defined_names`，漏掉工作表级命名与别名，造成误报漏报 | OPEN |
| 5 | **web-artifacts-builder** — PR [#2214](https://github.com/anthropics/skills/pull/2214) | Web 产物脚手架初始化 | `react-resizable-panels` 未锁版本，已解析到 4.22.x 与 vendored 组件不兼容，需锁定 major 3 | OPEN |
| 6 | **docx** — PR [#1792](https://github.com/anthropics/skills/pull/1792)、[#1734](https://github.com/anthropics/skills/pull/1734) | Word 文档变更接受与批注检测 | `soffice` 超时仍报成功；仅在校验输出 DOCX 无 `w:ins`/`w:del` 修订标记后才应声称成功 | 均 OPEN |
| 7 | **algorithmic-art / pptx / webapp-testing** — PR [#1977](https://github.com/anthropics/skills/pull/1977)、[#1975](https://github.com/anthropics/skills/pull/1975)、[#1980](https://github.com/anthropics/skills/pull/1980) | 生成式艺术、幻灯片缩略图、Web 应用测试 | `wrapAround()` 对负值错误取 max；`--cols 0/负数` 直到渲染后才抛无关 ValueError；`with_server.py` 使用 `shell=True` 存在命令注入风险 | 均 OPEN |
| 8 | **新 Skill 提案**（非修复类） — PR [#525](https://github.com/anthropics/skills/pull/525)、[#1245](https://github.com/anthropics/skills/pull/1245)、[#1771](https://github.com/anthropics/skills/pull/1771)、[#1703](https://github.com/anthropics/skills/pull/1703)、[#514](https://github.com/anthropics/skills/pull/514) | Pyxel 复古游戏开发、Notion 规格转实现 + 量化简历审计、Solidity/Rust 智能合约审计公证、Markdown 转配音视频、文档排版质控（孤字、寡段、编号错位） | 均以新增 Skill 为主，更新跨度长（#525 自 2026-03 持续至 2026-12），长期未合入 | 均 OPEN |

## 2. 社区需求趋势（来自 Issues）

- **Skill 分发与信任安全**：[#492](https://github.com/anthropics/skills/issues/492)（48 评论）——社区 Skills 冒用 `anthropic/` 命名空间，形成信任边界滥用风险，是当前讨论最集中的议题。
- **组织级共享与协作**：[#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）——希望 Claude.ai 内直接共享 Skill，而非下载 `.skill` 文件后经 Slack/Teams 传递并手动上传。
- **评估工具可靠性（最密集的技术痛点）**：[#556](https://github.com/anthropics/skills/issues/556)（13 评论，👍7）`run_eval.py` 触发率恒为 0%；[#1352](https://github.com/anthropics/skills/issues/1352)（6 评论）`--num-workers > 1` 下 UUID 交叉匹配导致静默假阴性；[#1383](https://github.com/anthropics/skills/issues/1383)（5 评论）benchmark 布局不兼容、delta 反转、Windows 触发评估失效、skill shadowing。相关修复 PR 已涌现（#1298、#2211）。
- **上下文窗口效率**：[#1487](https://github.com/anthropics/skills/issues/1487) 指出 `claude-api` 单次工具调用即注入约 156k tokens；[#2064](https://github.com/anthropics/skills/issues/2064) 指出 `theme-factory` frontmatter 只描述功能而不说明何时使用；[#202](https://github.com/anthropics/skills/issues/202)（已关闭）批评 `skill-creator` 写成了教程而非可执行操作指令。
- **多平台兼容（Windows 集中）**：[#1120](https://github.com/anthropics/skills/issues/1120) `xlsx` 的 `soffice.py` 无保护访问 `socket.AF_UNIX` 导致崩溃；叠加 #1298/#1383 的 Windows 评估问题，跨平台稳定性成为共性诉求。
- **新 Skill 方向提案**：
  - 记忆与上下文管理：[#1329](https://github.com/anthropics/skills/issues/1329) `compact-memory`（符号化记法压缩长会话智能体状态）；
  - Agent 治理与安全：[#412](https://github.com/anthropics/skills/issues/412) `agent-governance`（策略执行、威胁检测、信任评分、审计追踪，已关闭）；
  - 输出质量门禁：[#1385](https://github.com/anthropics/skills/issues/1385) 三段式质量流水线（任务前校准 → 对抗性评审 → 交付验证）。
- **插件内容去重**：[#189](https://github.com/anthropics/skills/issues/189)（👍9）`document-skills` 与 `example-skills` 安装内容完全相同，导致上下文重复。
- 参考信息：文档类 Skills 的参考定位与同步关系已在 PR [#2108](https://github.com/anthropics/skills/pull/2108) 中澄清（引用导出里程碑 #1447 与 #330）。

## 3. 高潜力待合并 Skills（活跃但未合入）

- **skill-creator 触发评估修复** — [PR #1298](https://github.com/anthropics/skills/pull/1298)（更新至 2026-09-16）：直接对应讨论热度最高的 #556/#1352/#1383 三大评估缺陷，是证据链最完整的候选。
- **mcp-builder v2 客户端适配** — [PR #1742](https://github.com/anthropics/skills/pull/1742)（更新至 2026-10-08）：修复 mcp>=2 破坏性更名，影响所有新 MCP 项目，时效性强。
- **mcp-builder 评估完整性报告** — [PR #2211](https://github.com/anthropics/skills/pull/2211)（更新至 2026-12-22）：作者 AdityaxDeore 同期提交 #2211/#2212/#2214/#2215 四个修复，形成批量提交节奏，落地概率较高。
- **document 系列稳健性修复群** — [PR #2212](https://github.com/anthropics/skills/pull/2212) pdf `/Kids` 字段、[PR #1792](https://github.com/anthropics/skills/pull/1792) docx 超时误报成功、[PR #2019](https://github.com/anthropics/skills/pull/2019) xlsx 外层链接、[PR #1975](https://github.com/anthropics/skills/pull/1975) pptx 参数校验：均为小范围、关联具体 issue 的确定性修复。
- **通用工具修复** — [PR #1980](https://github.com/anthropics/skills/pull/1980) 去除 `shell=True`（安全）、[PR #2214](https://github.com/anthropics/skills/pull/2214) 依赖版本锁定（供应链稳定）、[PR #2215](https://github.com/anthropics/skills/pull/2215) ndarray 帧转 RGB、[PR #1977](https://github.com/anthropics/skills/pull/1977) `wrapAround()` 取模修复（更新至 2026-12-24，最新活跃）。
- **长期开放的新 Skill 提案** — [PR #525](https://github.com/anthropics/skills/pull/525)（Pyxel，更新至 2026-12-13）、[PR #514](https://github.com/anthropics/skills/pull/514)（document-typography）、[PR #1245](https://github.com/anthropics/skills/pull/1245)（Notion 规格转实现）、[PR #1703](https://github.com/anthropics/skills/pull/1703)（md2video-audio）：持续维护但合入周期较长，属"生态扩充型"候选。

## 4. Skills 生态洞察

**一句话总结**：社区当前的诉求重心已从"多造 Skill"转向"让 Skill 可靠可用"——最集中的抱怨是评估工具与跨平台执行缺陷（触发率恒为 0、Windows 崩溃、静默误判）、上下文被单个 Skill 一次吃光，以及 `anthropic/` 命名空间被冒用带来的信任边界风险，其次才是组织内共享与记忆管理、治理等新能力。

**延伸判断**：本批 PR 中绝大多数为 `fix(...)` 类修复而非新 Skill（约 12 条修复 vs. 5 条新增），且 #2211/#2212/#2214/#2215 由同一作者批量提交、普遍带 "Fixes #xxxx" 关联，说明社区协作已进入"以 issue 驱动、小步修复"的稳定阶段；反观新 Skill 提案（#514、#525、#1245）跨度长达数月仍停留在 OPEN，提示新增能力通过审核的路径明显慢于修复类贡献。建议维护者优先处理评估工具链与 Windows 兼容这两条主线，因为它们同时阻塞了 Skill 作者的自我验证能力与贡献者的积极性。

---

# Claude Code 社区动态日报 · 2026-12-24

## 今日速览

今日仅发布一个维护性补丁版本 **v2.1.358**，聚焦于 Windows 平台 Git Bash 下自动模式（auto mode）对 `rm` 命令的识别与安全判断。过去 24 小时内社区讨论高度集中在**长期未关闭的存量 Issue** 上：一条累计 207 条评论的每日用户错误反馈帖 #69044 成为最热话题，同时桌面端体验（自定义主题、跨设备同步、Remote Control 侧边栏）、权限与 hooks（auto mode 分类器、Artifact 评论审批）以及 Monitor 工具的实现与文档不一致问题持续发酵。PR 方面仅有 1 条更新，属于插件 hook 脚本路径引用修复。

---

## 版本发布

### v2.1.358

- **改进**：Windows 平台 auto mode 的检测逻辑升级——当 Git Bash 中的 `rm` 命令目标未显式写出（例如 `cd out && rm -rf *`）时，改为进行检测判断，而不再直接追问或拒绝。
- 这是一条**安全相关的小幅修补**，面向 Windows 上使用 Git Bash 的用户，降低了因通配符删除命令表述不明确而触发的误拦截/误放行。
- 链接：https://github.com/anthropics/claude-code/releases/tag/v2.1.358

---

## 社区热点 Issues（10 条）

1. **#69044 — 每日用户的长期错误记录与反馈（207 条评论）**
   作者将数月来每天使用 Claude Code 遇到的重复错误、失败与模式系统性地整理成文档，用德语书写。评论数在今日全部更新中遥遥领先，是社区最具代表性的长期使用痛点汇总帖。
   重要性：一份去中心化的“真实世界故障百科”，值得产品与 QA 侧重点跟进。
   https://github.com/anthropics/claude-code/issues/69044

2. **#79305 — 桌面端支持自定义主题与强调色（43 条评论，114 👍）**
   请求与 CLI 已有的自定义主题体系对齐；当前桌面端只有 light/dark/high-contrast，作者指出多个显示器上 Claude Desktop 窗口与其他应用的近黑色暗色主题难以一眼区分。
   重要性：点赞数最高、跨平台 UI 体验诉求明确，且涉及桌面端与 CLI 的功能对齐。
   https://github.com/anthropics/claude-code/issues/79305

3. **#29910 — 内置密钥管理（secrets management），可选第三方集成（23 条评论，43 👍）**
   面向 TUI 与安全领域的功能请求：希望 Claude Code 提供内建的 secrets 管理能力，并支持可选接入第三方服务。
   重要性：随着 MCP、hook、插件体系扩张，凭证管理是安全侧最长线的诉求。
   https://github.com/anthropics/claude-code/issues/29910

4. **#94393 — Monitor 工具不遵守 persistent 标志，`timeout_ms` schema 上限 3600000 但实际寿命约 30 分钟（16 条评论，32 👍，Linux，has repro）**
   即使在活跃（非空闲）会话中也会在约 30 分钟后失效，且 `persistent` 标志未生效。
   重要性：性能/schema 与实际行为的不一致，且有可复现步骤，属容易被误用的静默故障。
   https://github.com/anthropics/claude-code/issues/94393

5. **#108712 — Artifact 与 Docs 查看器在 Safari 中直接报 “This browser isn't supported”（15 条评论，13 👍，macOS，has repro）**
   Claude Code 的 Artifact 工具生成的 `claude.ai/artifact/...` 链接（含 Claude Docs）在 Safari 中打开时整页显示浏览器不受支持，无法阅读内容。
   重要性：macOS 默认浏览器用户被完全阻断，属典型的平台兼容性硬伤。
   https://github.com/anthropics/claude-code/issues/108712

6. **#109300 — auto mode 在 PreToolUse hook 返回 `updatedInput` 后拒绝工具调用，并使整批调用失效（12 条评论，6 👍，macOS，has repro）**
   hook 重写调用输入后，分类器会拒绝该调用，模型需重新发送；并且重写单个调用会连带让同一批中的其他调用全部失效。
   重要性：hooks 与 auto mode 两个新特性之间的交互缺陷，直接影响自动化流水线可靠性。
   https://github.com/anthropics/claude-code/issues/109300

7. **#116946 — 5 小时用量限额在重置后立即被打满，实际用量很低（8 条评论）**
   报告称限额在 2026-12-13 15:50 PST 重置后，16:56 前三个会话已提示“已触达 5 小时限额”，本地日志显示 3:50—3:56 期间约 8.6M 缓存相关记录（原文为 cache…）。
   重要性：涉及计费/配额正确性，影响付费用户信任，需要日志证据核对。
   https://github.com/anthropics/claude-code/issues/116946

8. **#97201 — macOS 桌面端：本地文件夹上的 Claude Projects 线程生成隐藏“幽灵会话”，审批与通知会把用户导向那里（7 条评论，macos，area:desktop）**
   重要性：隐藏会话 + 错误的审批/通知跳转，属于用户难以察觉、但会误导操作路径的权限类缺陷。
   https://github.com/anthropics/claude-code/issues/97201

9. **#76015 — `/add-dir` 写入持久化双向 project→project 链接（`.session-aliases`），把另一个项目的全部会话并入 `/resume`（6 条评论）**
   文档声称 picker 默认只显示本项目的会话，但实际 `add-dir` 会造成跨项目会话合并；在原生安装版与 VS Code 集成终端中均可复现。
   重要性：会话隔离性被打破，与文档承诺不符，影响多项目工作流。
   https://github.com/anthropics/claude-code/issues/76015

10. **#79740 — Windows：编辑 `.mcp.json` 后 `/mcp` 重连时 stdio MCP 服务器被遗弃，未 kill、未关闭 stdin，泄漏直至会话退出（5 条评论，reproduced）**
    重要性：MCP 是当前生态扩展核心路径，进程/句柄泄漏会在长会话中累积，Windows 用户尤受影响。
    https://github.com/anthropics/claude-code/issues/79740

### 其他值得顺带留意的更新

- **#111667** 云端（web）会话拒绝把模型版本写入仓库文档，而本地会话可以、且同一会话的 commit trailer 也记录了版本——行为不一致：https://github.com/anthropics/claude-code/issues/111667
- **#116187** Artifact 评论读取每次都要审批；并请求在 Remote Control 中允许在 Claude 消息上加评论：https://github.com/anthropics/claude-code/issues/116187
- **#106441** 桌面端会话在会话中途切到 Bypass permissions 后，跨会话消息被滞留（提示 “sender did not state its permission mode”）：https://github.com/anthropics/claude-code/issues/106441
- **#114083** Windows 上 agent 启动的 Playwright Chrome 触发 Windows 系统登录失败（每次使用全新 profile 启动都会导致 1 次登录失败）：https://github.com/anthropics/claude-code/issues/114083
- **#117616** iOS 端 Remote Control 请求“语音对话模式”（当前只能单向口述）：https://github.com/anthropics/claude-code/issues/117616
- **#113820 / #117948** 桌面端跨设备同步会话分组、以及让 Claude 把 Remote Control 会话归入侧边栏分区（`move_sessions`）：https://github.com/anthropics/claude-code/issues/113820 · https://github.com/anthropics/claude-code/issues/117948
- **#111473** Artifact 评论自动回复在没有会话上下文的情况下执行，回复发出后才告知会话：https://github.com/anthropics/claude-code/issues/111473
- **#118060** 插件名跨 marketplace 冲突（同一名字对应不同产品，如 `zoom-plugin`），以及 skill-creator 副本陈旧漂移：https://github.com/anthropics/claude-code/issues/118060
- **#113927** 请求对同一文件扩展名运行所有能处理它的插件语言服务器，而不仅是第一个：https://github.com/anthropics/claude-code/issues/113927

---

## 重要 PR 进展

过去 24 小时内**仅 1 条 PR 有更新**，因此不做“10 条”的凑数罗列，仅列该条：

1. **#95698 — `fix(plugins): run ralph-wiggum and output-style .sh hooks through bash with a quoted path`（OPEN，更新于 2026-12-23，作者 claude[bot]）**
   - 修复内容：三个内置插件把 hook 注册为**未加引号的裸脚本路径**，现改为通过 `bash` 并附带引号路径执行（涵盖 `ralph-wiggum`、`output-style`），主要影响 Pre/对应事件下的 `.sh` hook 执行。
   - 关联：引用 #95673，同时修复 #78490 中与 ralph-wiggum / output-style 相关的部分。
   - 重要性：路径含空格或特殊字符时 hook 会静默失效或执行错误，这是插件生态中影响面较广的打包缺陷。
   - https://github.com/anthropics/claude-code/pull/95698

> 说明：PR 活跃度处于低位，社区精力明显偏向 issue 讨论而非代码提交。

---

## 功能需求趋势

从今日 50 条更新 Issue 中可提炼出以下集中方向：

1. **桌面端体验与 CLI 功能对齐（最强信号）**
   自定义主题/强调色 (#79305，114 👍)、跨设备会话分区同步 (#113820)、Remote Control 会话的侧边栏归类与 `move_sessions` 能力 (#117948)。桌面端正从“能用的客户端”转向要求完整的产品化体验。
2. **权限模型与审批噪音控制**
   Artifact 评论读取反复审批 (#116187)、Bypass permissions 下的跨会话权限模式传递 (#106441)、Artifact 自动回复缺少会话上下文 (#111473)。核心是“审批该拦的拦住、不该拦的别打扰”。
3. **Hooks 与自动模式的可组合性**
   PreToolUse hook 的 `updatedInput` 会导致 auto mode 拒绝调用并拖垮整批 (#109300)。随着 hooks 成为自动化核心机制，工具间语义冲突成为新一类稳定性问题。
4. **MCP / 插件 / LSP 的生命周期与冲突治理**
   MCP 进程泄漏 (#79740)、插件名跨 marketplace 碰撞与技能副本漂移 (#118060)、LSP 多服务器选择策略 (#113927)。生态规模上来后，“多来源同名同类的治理”成为刚需。
5. **跨平台兼容性（Windows / macOS / Safari）**
   Windows：Git Bash 的 rm 检测（已在 v2.1.358 修复）、Playwright Chrome 触发系统登录失败 (#114083)、MCP 泄漏 (#79740)。macOS：Safari 不支持 Artifact 查看 (#108712)、各类桌面端权限问题。Linux：Monitor 工具行为与 schema 不符 (#94393)。
6. **远程与移动端协同**
   iOS Remote Control 的双向语音对话 (#117616)、Remote Control 会话的可视化管理 (#117948)、云端与本地会话行为一致性 (#111667)。
7. **密钥与安全管理**
   内置 secrets management 并支持第三方集成 (#29910，43 👍) —— 长期高价值、尚未落地。

---

## 开发者关注点（痛点总结）

- **已复现（has repro）的稳定性缺陷占比偏高**：Monitor 工具实际寿命与 schema 不符、auto mode 与 hooks 冲突、Safari 阻断、`.session-aliases` 破坏会话隔离、MCP 进程泄漏等均带有可复现步骤，说明这批问题是明确可修但积压中的。
- **“文档/行为不一致”是反复出现的抱怨来源**：`/add-dir` 与 `/resume` 的行为描述与实际不符 (#76015)；Monitor 的 `timeout_ms` 上限与实际寿命不符 (#94393)；云会话与本地会话对写入模型版本的行为不一致 (#111667)。
- **权限审批的摩擦感强于安全性本身**：开发者反感的是机械重复的审批（Artifact 评论读取、跨会话权限模式缺失导致的消息滞留），而不是权限控制本身；Bypass 模式的状态传播尤其脆弱。
- **Windows 自动模式的安全边界仍在打磨**：今日唯一版本更新就是围绕 `rm -rf *` 这类目标未写明的删除命令；结合 Playwright/Chrome 与 MCP 泄漏，Windows 是当前质量问题最集中的平台。
- **跨设备与远程控制正在成为主流工作流**：同一账号多台电脑（#113820、#117948）、iOS 远程驱动家中 PC 会话（#117616），会话承载方式与通知/审批路径需要按多端重新设计。
- **插件/MCP 生态进入“治理期”**：命名冲突、陈旧技能副本、多语言服务器并存、hook 脚本路径打包错误（PR #95698），共性与供应链/分发规范相关。
- **高赞但长期未动的高级需求**：自定义主题 (#79305, 114 👍) 与内置 secrets management (#29910, 43 👍) 是社区投票最集中的两项，均为增强型体验/安全请求，值得纳入路线图评估。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-24

## 1. 今日速览

今天 Codex 仓库再次放量：过去 24 小时连续发布 4 个 `rust-v0.181.0-alpha` 预发布版本（alpha.14–alpha.17），属于同一轮迭代的滚动产出。社区侧最集中的声音仍是**额度与缓存（rate-limit、prompt caching）**：多个新老 Issue 指向"周额度数小时耗尽""恢复会话后缓存命中为 0"。此外，Windows 桌面端的稳定性问题（沙箱创建进程失败、线程标题失败、本地链接 `/C:/` 失效）持续占据高评论数区间。

## 2. 版本发布

- **rust-v0.181.0-alpha.17 / .16 / .15 / .14** — 24 小时内连续 4 个 alpha 版本，release 说明均为版本号本身，未提供变更日志。[Releases](https://github.com/openai/codex/releases)
- 说明：alpha 通道当天高频产出，建议非尝鲜用户继续使用稳定的 `0.179.x` / `0.180.x` 系列，等待 `0.181.0` 正式版说明。

## 3. 社区热点 Issues（按关注度挑选 10 条）

1. **[#68860](https://github.com/openai/codex/issues/68860) · 63 评论 / 38 👍（今日最高热度）** — Dots 中列出了 `gpt-6.3-astra` 作为原生子代理可选模型，但实际启动子代理时报错"该模型不被支持"。属于"UI 可选但后端拒绝"的产品不一致，社区反应最强烈，是当前最该被官方闭环的问题。
2. **[#67784](https://github.com/openai/codex/issues/67784) · 44 评论 / 7 👍** — 付费订阅者的**周额度在几小时内被耗尽**（2026-12-13/14），与此前可支撑 5–6 天形成鲜明对比。持续活跃的额度争议主战场。
3. **[#59941](https://github.com/openai/codex/issues/59941) · 39 评论** — Windows 桌面端更新后本地命令全部失败（`CreateProcessSecurityEnvironment 0x8007000F`），连 `Get-Location` 都无法执行，属于阻断性缺陷，已持续一个多月。
4. **[#67099](https://github.com/openai/codex/issues/67099) · 34 评论 / 27 👍** — Windows 端侧栏在选中 Codex 后仍混入 ChatGPT 项目与聊天，反映 Codex 与 ChatGPT 工作区边界未隔离，点赞数很高。
5. **[#70477](https://github.com/openai/codex/issues/70477) · 22 评论 / 16 👍（今日新建）** — 在未使用 sound 插件时，模型仍会生成 MIDI / 乐谱 / 音乐编排，属于模型行为与工具门控失配，当天即获高互动。
6. **[#68770](https://github.com/openai/codex/issues/68770) · 22 评论 / 7 👍** — 要求**拆分 ChatGPT 与 Codex 额度**，认为共享用量导致 Plus 被"严重降级"。与 #67784 同属额度治理诉求。
7. **[#70173](https://github.com/openai/codex/issues/70173) · 17 评论 / 8 👍** — Windows 桌面端自动线程标题失败（`Cannot read private member #J`），重启无效，新会话永远以首条用户消息作为标题。
8. **[#68640](https://github.com/openai/codex/issues/68640) · 16 评论 / 3 👍** — VS Code 扩展在**恢复已有会话**时仅 4.4% 输入命中缓存（95.6% 未缓存）并伴随大幅额度扣减，直指持久化缓存失效。
9. **[#67470](https://github.com/openai/codex/issues/67470) · 13 评论 / 5 👍** — 自动压缩在长回合内反复回传约 85 MB 内联 base64 `input_audio`，造成多 GB 流量与 **4.2 GB rollout JSONL 膨胀**，是今天最有技术价值的性能缺陷报告。
10. **[#70463](https://github.com/openai/codex/issues/70463) · 4 评论（今日新建）** — Windows Desktop 侧统计 292 对连续回合：**空闲 ≥2 小时后首次请求 19/19 缓存输入为 0**，为 #68640 提供了量化佐证。

**补充关注**：#34702（Windows Junction 归档导致真实目录文件被删的**关键数据丢失**，长期未解决）、#70186（macOS 新建会话即报 "Local workspace couldn't be created"，已 CLOSED）。

## 4. 重要 PR 进展（挑选 10 条）

本轮 PR 主要来自 `copyberry[bot]` 的批量修复（多数已 CLOSED），集中在并发安全、遥测正确性与资源开销：

1. **[#70568](https://github.com/openai/codex/pull/70568)** — 稳定 MCP 目录预热取消测试：慢速 runner 上查询可能在被取消前超时，改为在 turn 被接纳前保持查询暂停。
2. **[#70565](https://github.com/openai/codex/pull/70565)** — 会话无活跃 exporter 时不再注入 `ExtensionMetrics`，改由 `SessionTelemetry::metrics_enabled()` 判断，避免扩展收到无效遥测句柄。
3. **[#70558](https://github.com/openai/codex/pull/70558)** — 技能指标与**原始 turn** 绑定：Code mode 可能在上一个 turn 的 step 工具仍保留时把技能使用归到错误的 turn。
4. **[#70557](https://github.com/openai/codex/pull/70557)** — V2 memory prompt 改用 `PromptFragment::from_fragment` 构建，让 memory 片段同时提供内容和类型。
5. **[#70556](https://github.com/openai/codex/pull/70556)** — Search MCP 设置直接读取 step config，移除每步克隆 domain allowlist 的多余副本。
6. **[#70554](https://github.com/openai/codex/pull/70554)** — Linux 沙箱中将 `etherparse` 降级到 `0.15.1` 并启用 `std`，属依赖稳定性修复。
7. **[#70552](https://github.com/openai/codex/pull/70552)** — 会话启动持久化 guard 交接时不再持锁跨越线程创建/恢复，修复取消路径上的清理死锁风险。
8. **[#70544](https://github.com/openai/codex/pull/70544)** — 修复 ad hoc memory note 目录创建的竞态（两个写者同时发现目录缺失导致 `AlreadyExists`）。
9. **[#70545](https://github.com/openai/codex/pull/70545)** — 用信号量串行化云目录刷新与快照，保证跨 await 点的互斥语义。
10. **[#70539](https://github.com/openai/codex/pull/70539)** — 将 MCP 插件读取与缓存条目绑定到已选文件系统，避免环境 ID 重新注册后读到不同执行器的插件清单。

**长期开放者**：[#31254](https://github.com/openai/codex/pull/31254)（安装器遇 GitHub 限流时提示替代安装方式）、[#30880](https://github.com/openai/codex/pull/30880)（识别 Vite+ 管理的 Codex 安装，`code-reviewed`），均为 7 月创建、今日仍在更新。

## 5. 功能需求趋势

- **额度与计费治理（最热）**：共享额度导致的降级（#68770）、周额度异常消耗（#67784）与缓存失效（#68640 / #70463）几乎构成同一个根因链条——**回放/恢复场景的缓存命中率**。社区期待的是单独的 ChatGPT/Codex 额度与可解释的用量轨迹。
- **子代理与新模型接线**：`gpt-6.3-astra` 被列表展示却无法启动原生子代理（#68860），说明模型注册表与运行时能力校验缺乏一致性检查。
- **Windows 桌面端成熟度**：沙箱进程创建失败（#59941）、侧栏会话串台（#67099）、标题生成异常（#70173）、本地路径 `/C:/` 无法打开（#54049）——Windows 是当前缺陷密度的绝对高地。
- **上下文与性能治理**：自动压缩循环回传大体积音频（#67470）、短 WAV 结果触发高频压缩（#70536），指向**压缩策略缺少按内容类型与预算的节流**。
- **桌面任务委派**：#68062 请求让 Codex 把有界的桌面 UI 任务交给 Skydive 执行并在同一线程收回结果，反映"computer-use / UI 自动化"方向的需求萌芽。
- **TUI 工作流兼容性**：#67707 要求为不支持 Persistent 的模型保留传统 Goal 模式，指向新模式切换造成的回归。
- **云端执行环境可靠性**：#62721（ChatGPT Work 云端执行器在全新网页会话中配置失败）、#69463（Android 端云执行器连续启动失败，阻塞个人 skill 更新），说明云执行链路在移动端与 Web 端仍不稳定。

## 6. 开发者关注点

- **缓存与额度不透明是首要痛点**：多位用户用精确统计（19/19 零缓存、292 对回合、95.6% 未缓存、4.2 GB JSONL）举证，表明这是可复现的工程缺陷而非感知问题。恢复长会话这一**最高频场景**恰恰是缓存最差的地方。
- **跨平台质量差距明显**：Windows 桌面端同时挂着实装级 vs 阻断级缺陷（进程创建失败、数据丢失 #34702），而 macOS 的 #70186 已关闭，社区会自然形成"Windows 被降级对待"的印象。
- **后台批量修复多于显式路线图**：当天 20+ 条 PR 由 bot 提交且绝大多数为一次性小修，缺乏面向额度、缓存、子代理一致性的公开修复计划，建议官方就该三项给出状态说明。
- **UI 与运行时能力需单一真源**：#68860（模型可选但被拒）与 #70477（未启插件却产出音乐）是同一类问题——模型/工具能力声明与实际调度未从同一处读取。
- **数据安全仍有长尾**：#34702（Junction 归档误删外部目录文件）自 7 月保持开启，属最高严重级问题，建议开发者在使用 Windows 受管 worktree 归档功能时先做备份。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-24

## 1. 今日速览

今日无新版本发布，社区讨论高度集中在 **subagent（子代理）生态的可靠性与可观测性**——包括 MAX_TURNS 中断被误报为成功、子代理未被主动调用、轨迹无法分享等问题。同时，PR 端出现大量与 **上下文/输出管理、沙箱与命令安全、跨平台（WSL2/Linux）兼容性** 相关的修复，整体呈现出"从能力扩展转向稳定性收尾"的趋势。

---

## 2. 版本发布

过去 24 小时内无新 Release。

---

## 3. 社区热点 Issues（按评论数与重要性）

**① #22323 [P1] Subagent 达到 MAX_TURNS 后被误报为 GOAL success**
`codebase_investigator` 子代理在尚未进行分析时即触达回合上限，却返回 `status: "success"` 与 `Termination Reason: "GOAL"`，掩盖了中断事实。
— 这是当前评论数最高（14 条）的议题，直指 subagent 终止状态语义错误，会影响上层自动化判断与评测有效性。
https://github.com/google-gemini/gemini-cli/issues/22323

**② #19873 [P2] 通过零依赖 OS 沙箱 + 执行后意图路由释放模型的 bash 亲和性**
主张利用 Gemini 3 原生偏好链式调用 POSIX 工具（grep/cat/sed/awk）的能力，配套沙箱保障安全。
— 架构级路线讨论（9 条评论），涉及安全与能力的核心权衡。
https://github.com/google-gemini/gemini-cli/issues/19873

**③ #22232 [P3] browser_agent 韧性增强：自动会话接管与锁恢复**
`BrowserManager.ts` 在浏览器 profile 被锁（如 persistent 会话模式）时采用"快速失败"策略，建议改为自动恢复。
— 客户问题类需求，影响持久化浏览器会话的日常可用性。
https://github.com/google-gemini/gemini-cli/issues/22232

**④ #22745 [P2] 评估 AST 感知的文件读取、搜索与代码库映射**
EPIC 级调研：AST 感知工具可更精确地读取方法边界，减少所需的回合数。
— 与 #22746 配套，指向"减少回合消耗、提升上下文效率"的中长期方向。
https://github.com/google-gemini/gemini-cli/issues/22745

**⑤ #21968 [P2] Gemini 不够主动地使用 skills 与 sub-agents**
用户反馈：只有显式指令时才会调用自定义 skills/sub-agent，即使任务明显相关也不会自发使用。
— 直接关系到 subagent 的实际采用率，是当前 subagent 投入能否兑现价值的关键。
https://github.com/google-gemini/gemini-cli/issues/21968

**⑥ #21983 [P1] Wayland 环境下 browser subagent 失败**
browser 子代理在 Wayland 桌面下运行失败。
— 高优先级、平台相关缺陷，Linux 桌面用户直接受阻。
https://github.com/google-gemini/gemini-cli/issues/21983

**⑦ #23571 [P2] 模型频繁在随机位置创建临时脚本**
限制模型仅通过 shell 执行后，模型倾向于在各目录生成大量编辑脚本，清理成本高。
— 反映 bash-first 路线带来的工作区污染副作用。
https://github.com/google-gemini/gemini-cli/issues/23571

**⑧ #22672 [P2] Agent 应停止/劝阻破坏性行为**
复杂 git 操作中模型会选用 `git reset`、`--force`，即使存在更安全的替代方案。
— 安全护栏需求，与 #19873 的沙箱讨论互为补充。
https://github.com/google-gemini/gemini-cli/issues/22672

**⑨ #24246 [P2] 工具数超过 128 时触发 400 错误**
摘要标题为 `> 128 tools`，正文中另提到"超过 400 个工具"时出现 400 错误；作者期望 agent 能更智能地收窄启用的工具范围。
— 工具注册规模膨胀后的现实瓶颈，需工具裁剪机制。
https://github.com/google-gemini/gemini-cli/issues/24246

**⑩ #22186 [P1] get-shit-done 输出钩子导致崩溃**
在输出即将完成（打印用户摘要）时反复崩溃。另有 #22465（P2）记录创建 vite 应用时卡在交互式提示。
— 两者共同暴露"模型撞上交互式提示/钩子即崩溃"的共性缺陷。
https://github.com/google-gemini/gemini-cli/issues/22186 ・ https://github.com/google-gemini/gemini-cli/issues/22465

> 其他值得留意的方向性 Issue：#22598（子代理轨迹应可通过 `/chat share` 可见）、#22601（建立子代理评测策略）、#19561（Tactful Extraction：削减每回合约 36.6k tokens 的上下文基线）、#18283（在仓库内建设示例 subagent 供开发者参考）。

---

## 4. 重要 PR 进展

**① #31041 [P1, xs] 移除不受支持的 Gemini action 输入**
当日新建的高优先级修复，但描述正文未填写，需补充信息后方可评审。
https://github.com/google-gemini/gemini-cli/pull/31041

**② #30884 [P2] 非交互模式下报告上下文溢出**
当请求超出剩余上下文窗口时，CLI 现在报告错误并以状态码 1 退出；此前文本与 JSON 输出可能无响应结束。
https://github.com/google-gemini/gemini-cli/pull/30884

**③ #30924 [P2] 修复 `read_background_output` 丢失超长单行尾部**
修复了单行超大日志返回空、读取窗口恰好落在行边界时丢失完整首行，以及字节截断却标注为 "Full Log Output" 的问题。
https://github.com/google-gemini/gemini-cli/pull/30924

**④ #31007 [P2, XL] 提升 WSL2 剪贴板图片粘贴可靠性**
当 `XDG_SESSION_TYPE` 未设置或剪贴板仅提供 BMP 时修复粘贴；增加基于 `WAYLAND_DISPLAY`/`DISPLAY` 的会话探测回退。
https://github.com/google-gemini/gemini-cli/pull/31007

**⑤ #31008 沙箱被拒路径含空格/非 ASCII 字符时读取完整路径**
此前路径被截断导致请求授权到更宽的目录。
https://github.com/google-gemini/gemini-cli/pull/31008

**⑥ #30926 加固 `commandSafety` 中对 `uniq` 输出操作数与 rg 选项的检查**
以 `isUniqCommandSafe`/`isUniqCommandDangerous` 取代通用 allowlist，拒绝输出操作数、未知/过时标志及逃逸工作区的路径（关联 #30925）。
https://github.com/google-gemini/gemini-cli/pull/30926

**⑦ #30861 保留 `applyIndentation` 中的相对缩进**
在 `edit.ts` 的 `replace` 退化为非精确匹配（flexible/regex/fuzzy）时，保留 `new_string` 中相对于首行的反缩进。
https://github.com/google-gemini/gemini-cli/pull/30861

**⑧ #31022 修复 `/clear` 后 `SessionStart` 的 `additionalContext` 丢失**
使其与启动、恢复路径的行为保持一致。
https://github.com/google-gemini/gemini-cli/pull/31022

**⑨ #30989 修正文件夹信任规则的优先级**
`LoadedTrustedFolders.isPathTrusted()` 中，位于更长兄弟目录名下的 `TRUST_PARENT` 规则可能压过更明确的规则（当前标记 `status/need-issue`）。
https://github.com/google-gemini/gemini-cli/pull/30989

**⑩ #30892 在 Windows 禁止符号链接时跳过相关测试**
在临时项目目录内先探测文件符号链接创建能力，遇 `EPERM` 则跳过并说明，其他错误仍失败。
https://github.com/google-gemini/gemini-cli/pull/30892

> 另：#29822（为 `SearchText` 增加 `total_max_matches` 上限并澄清溢出提示）、#31025 / #31031（文档类：自定义命令来源前缀冲突解析、Google 登录 `UNSUPPORTED_CLIENT` 说明）、#30702 与 #30699 已关闭。

---

## 5. 功能需求趋势

结合今日 50 条更新 Issue，社区关注方向可归纳为：

1. **Subagent 成熟度**（今日绝对主线）：终止状态语义正确性、主动触发率、行为评测体系、轨迹可观测性与分享、本地子代理 Sprint 计划。
2. **上下文与回合效率**：AST 感知读/搜/映射、Tactful Extraction 精简读取以降低每回合 token 基线、grep 结果上限控制。
3. **模型原生 bash 能力的沙箱化利用**：零依赖 OS 沙箱 + 执行后意图路由，配合破坏性命令劝阻。
4. **Agent 自我认知与引导能力**：准确掌握 CLI 自身标志/快捷键/执行方式（#21432）；用原生文件工具维护任务追踪器（#21000）。
5. **平台兼容性**：Wayland 浏览器子代理、WSL2 剪贴板、Windows 符号链接测试。
6. **工具规模管理**：工具数量过多触发 400 错误，需要更智能的工具裁剪。

---

## 6. 开发者关注点（痛点与高频需求）

- **"假成功"掩盖失败**：subagent 中断与真实未完成任务被上报为成功，会导致自动化流水线与评测失真（#22323）。
- **模型不主动用新能力**：skills/sub-agents 需显式点名才启用（#21968），投入的扩展能力难以被自发利用。
- **交互式提示阻塞与崩溃**：创建 vite 应用卡在交互提示（#22465）、输出钩子临近结束即崩溃（#22186）。
- **上下文溢出静默失败**：非交互模式下无输出即结束（#30884）；宽查询撑爆上下文（#29822）；背景日志读取丢数据（#30924）。
- **权限与安全边界**：沙箱拒绝路径被截断导致授权范围扩大到更宽目录（#31008）；信任目录规则优先级错误（#30989）；`uniq`/rg 等命令安全校验过宽（#30926）。
- **工作区整洁与破坏性操作**：随机目录生成临时脚本（#23571）；滥用 `git reset`/`--force`（#22672）。
- **多平台细节打磨**：Wayland（#21983）、WSL2/Linux 剪贴板（#31007）、Windows 测试稳定性（#30892）为当前提交流量的集中来源。

**综合判断**：当前仓库重心在于把已落地的 agent 能力做"可信、可观测、不破坏环境"，而非新增模型或集成面；关注者应优先跟踪 #22323、#21968、#21983、#30884 与 #30926 这几条对日常使用与安全影响最直接的线索。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-24）

## 今日速览

过去 24 小时无新版本发布、无 PR 更新，社区讨论集中在 Windows 平台与权限/沙箱问题上。模型与认证相关的两个方向值得重点关注：Claude 提示缓存 TTL 可配置化提案（👍30）与 GitHub App 安装令牌无法调用默认可用性策略下的模型。此外，Windows PowerShell ConstrainedLanguage 模式的误报问题已关闭。

---

## 版本发布

无新版本发布。

---

## 社区热点 Issues

1. **#5220 [OPEN] [area:models] 为 Claude 模型提供 1 小时提示缓存 TTL 选项** — 👍30 · 评论 6
   摘要：Copilot CLI 使用 Anthropic 默认的 5 分钟缓存 TTL，正常交互节奏下缓存会频繁过期。
   重要性：这是今日点赞数最高的议题，直接影响 Claude 用户的成本和延迟；建议长期跟踪。
   https://github.com/github/copilot-cli/issues/5220

2. **#5283 [OPEN] [triage:needs-human] 个人 Copilot Free 账户被 remote-control 策略阻止远程环境托管** — 👍15 · 评论 8
   摘要：个人账户下本地入站连接设置显示已启用，但启用远程访问仍失败。
   重要性：已有 8 条评论且标记需人工介入，说明远程环境托管在个人账户场景存在权限校验不一致。
   https://github.com/github/copilot-cli/issues/5283

3. **#334 [CLOSED] [已完成] 增加 Shell 补全** — 👍12 · 评论 10
   摘要：请求支持 `copilot completion zsh` 等 shell Tab 补全生成。
   重要性：跨 10 条评论并最终关闭，是社区加分最多的已完成需求，说明 CLI 开发者体验类请求可获得响应。
   https://github.com/github/copilot-cli/issues/334

4. **#4683 [CLOSED] [area:platform-windows, area:tools] PowerShell ConstrainedLanguage 模式下每条 Shell 命令都报 `$host.SetShouldExit()` 无权执行** — 👍4 · 评论 6
   摘要：在 AppLocker/WDAC 强制的受限语言模式企业环境中，agent 执行的每条命令都会产生额外报错。
   重要性：已关闭，对托管企业环境（受控 Windows 终端）的可用性有直接改善意义。
   https://github.com/github/copilot-cli/issues/4683

5. **#5848 [OPEN] [area:non-interactive, area:mcp] 1.0.129 版本 `copilot -p` 下远程 HTTP MCP 服务器 OAuth 失败（报 “Browser-based OAuth required”）** — 评论 0
   摘要：非交互模式下未使用已保存的 OAuth 登录信息，首请求返回 401 后立即报错；1.0.128 版本可正常连接。
   重要性：明确标出的版本回归（1.0.128 → 1.0.129），影响 CI/自动化场景下的 MCP 集成，建议尽快核实。
   https://github.com/github/copilot-cli/issues/5848

6. **#5844 [OPEN] [area:authentication, area:enterprise, area:models] GitHub App 安装令牌无法看到/调用仅由企业默认可用性策略启用的模型（400 model_not_supported）** — 评论 1
   摘要：带 `organization_copilot_requests: read` 的安装令牌无法识别默认可用性策略下的模型。
   重要性：涉及认证与企业策略的交叉边界，会影响以 GitHub App 身份构建自动化集成的团队。
   https://github.com/github/copilot-cli/issues/5844

7. **#5846 [OPEN] [area:permissions, area:mcp] 加载 MCP 提供的 skill 后，对不相关工具调用反复弹出审批提示** — 评论 0
   摘要：加载 MCP skill 后，CLI 多次对无关工具调用弹出 “Allow this MCP skill execute operation?” 的确认提示。
   重要性：审批提示过度触发会显著拖慢交互式工作流，且与权限类别直接相关。
   https://github.com/github/copilot-cli/issues/5846

8. **#5580 [OPEN] [area:permissions, area:platform-windows] Windows 沙箱在主机名与 IP 均已加入白名单的情况下仍阻止直连 TCP** — 评论 5
   摘要：CLI 1.0.109 在 Windows 上无法连接内网 Nexus 服务器，即使出站/本地网络已开启且域名与解析 IP 均被允许。
   重要性：白名单机制失效属于沙箱核心路径问题，在企业内网场景影响面较大。
   https://github.com/github/copilot-cli/issues/5580

9. **#5849 [OPEN] [triage] Agent 强制终止全部 PowerPoint 进程，导致用户未保存的工作丢失** — 评论 0
   摘要：用 python-pptx 生成 .pptx 并通过 PowerPoint COM 自动化导出图片时遇 PermissionError，随后 agent 强制结束进程。
   重要性：涉及数据丢失风险与工具调用边界，是今日风险等级最高的新提交议题，标记为 triage。
   https://github.com/github/copilot-cli/issues/5849

10. **#5847 [OPEN] [area:enterprise, area:platform-windows, area:installation] Microsoft Store 包安装上下文导致无法通过 Intune 部署** — 评论 0
    摘要：使用 Microsoft Store（new）方式通过 Intune 部署 CLIH 受阻，Microsoft Intune 支持团队已复现。
    重要性：企业批量分发是 Windows 端落地的关键前置条件，外部厂商已复现说明问题非配置误差。
    https://github.com/github/copilot-cli/issues/5847

---

## 重要 PR 进展

过去 24 小时内无 Pull Request 更新。

---

## 功能需求趋势

- **模型与缓存策略可控性**：#5220 提出可配置的提示缓存 TTL，社区关注度最高（👍30），指向模型侧成本/延迟调优需求。
- **插件与技能生态治理**：#5826 要求市场插件的语义化版本选择与 pin 固定；#5846 反映 skill 加载后的审批体验问题。
- **MCP 集成成熟度**：非交互模式 OAuth（#5848）与 MCP 技能权限（#5846）暴露 MCP 在自动化和权限粒度上的短板。
- **交互体验补齐**：#5484 请求复制历史（非最新）助手回复；#5484 与 #334（shell 补全，已关闭）共同体现“终端可用性/效率”类需求。
- **Windows 企业环境适配**：ConstrainedLanguage 误报（已关闭）、沙箱白名单失效、Intune 部署受限、非 ASCII 用户目录路径下语音模型配置加载失败，Windows 相关议题占今日多数。
- **语音与多语言能力**：#5841 反映语音模式在非 ASCII Windows 配置路径下无法加载模型配置，中文等非 ASCII 用户名环境受阻。

---

## 开发者关注点

- **版本回归**：#5848 明确指出 1.0.129 相对 1.0.128 在非交互 MCP OAuth 上退化，升级前建议验证自动化流水线。
- **权限与审批噪声**：#5846、#5580 显示权限审批/白名单机制既存在误报，也存在漏判（白名单被忽略）。
- **企业落地障碍**：Intune 部署（#5847）、受控 PowerShell 语言模式（#4683）、内网白名单（#5580）构成 Windows 企业环境的三大阻力。
- **自动化身份集成**：GitHub App 令牌与企业默认可用性策略不兼容（#5844），影响以机器身份调用模型的方案。
- **工具执行安全边界**：#5849 中 agent 强制结束 PowerPoint 进程造成数据丢失，开发者需要更明确的破坏性操作确认与回退机制。
- **终端体验补齐**：shell 补全（#334，已关闭）、历史回复复制（#5484）、插件版本锁定（#5826）是持续存在的效率类诉求。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-24

## 今日速览

今日最值得注意的是一条新 Release：Rust 编写的终端客户端 `opencode-native` 发布 0.1.0-preview.9，与现有 TUI 共用同一 server。Issue 侧，新报的 OpenCode Zen API key 被 401 拒绝（#75920）与桌面端插件 VM 被杀（#75953）是当天新增的活跃问题，另有大量 2.0/v2 相关的高严重度存量缺陷在持续发酵（worktree 回滚丢改动、filesystem 快照设计）。PR 侧以 core 修复和 codemode / 上下文管理增强为主，多个修复当天提出当天关闭（#75954、#75941、#75833）。

---

## 版本发布

**cli-rs-v0.1.0-preview.9 — opencode-native 0.1.0-preview.9**

- `opencode-native` 是一个用 Rust 编写的 OpenCode 终端客户端，外观与行为对齐现有 `opencode` TUI，并使用同一套 server（server 已包含在下载包中）。
- 定位为 **preview**：已在 Linux x64 上运行，CI 在 Linux 与 Windows 跑完整测试套件；**macOS / Windows 支持状态在摘要中被截断**，相关平台用户需谨慎。
- 意义：CLI 生态开始出现 Rust 实现的分支客户端，对性能敏感或希望脱离 Bun/Node 运行时的用户是新的选项。

---

## 社区热点 Issues（10 条）

**1. #39986 [OPEN][reproduced] TUI：打包版 CLI 无法可靠支持外部 TSX 插件的响应式加载**（14 评论，👍1，作者 kitlangton）
打包后的 Bun CLI 不能可靠地对 OpenTUI 外部 TUI 插件 TSX 应用运行时 Solid transform，插件可能在解析 `react/jsx-dev-runtime` 时失败，或加载到项目本地的 `solid-js` / `@opentui/solid` 副本。插件作者长期关注的核心兼容性问题，评论数居首。
[链接](https://github.com/anomalyco/opencode/issues/39986)

**2. #71197 [CLOSED] DeepSeek V4.1 Flash 拒绝含历史图片的会话（400）**（12 评论，👍3）
OpenAI 兼容渲染器返回 `multimodal input is not supported by this chat renderer`，含此前 `read` 工具留下的图片历史即触发。已关闭，但是多模态历史 + 模型能力不匹配的典型连环坑，👍数反映用户痛点。
[链接](https://github.com/anomalyco/opencode/issues/71197)

**3. #54026 [OPEN][reproduced, severity:high] 回滚消息会恢复整个 worktree，丢弃其他会话的未提交改动**（7 评论，👍2）
Revert 未按被回滚文件范围限定，而是把共享工作树整体恢复到该消息快照，静默丢失其他会话的未提交修改。高严重度数据丢失风险，多会话并行使用者需重点关注。
[链接](https://github.com/anomalyco/opencode/issues/54026)

**4. #44511 [OPEN][2.0] v2：围绕 mutation epochs 重新设计文件系统快照**（7 评论，👍3）
V2 目前在每次物理 LLM 尝试开始和终端结算时捕获 Git worktree，导致文件历史与模型编排耦合而非与文件变更耦合。这是上一条 worktree 问题的设计级根因，架构讨论价值高。
[链接](https://github.com/anomalyco/opencode/issues/44511)

**5. #67284 [OPEN] `home_memory` 维护会话可能把私人主目录数据发送给免费留存数据的模型**（6 评论，👍4）
实验性 `home_memory` 每日运行 "Memory maintenance" 会话，将主目录对话转录发送给会话模型（示例为 `opencode/seaglass-alpha-free`）。隐私边界问题，👍数在本批中最高，社区关切明显。
[链接](https://github.com/anomalyco/opencode/issues/67284)

**6. #75920 [OPEN][triaging] OpenCode Zen：有效 API key 突然返回 401 "Missing API key."**（5 评论，作者 Voelzke）
用了数月、累计 1680+ 次成功请求的 key 无客户端变更即失效。当天新报且仍在 triage，属服务侧/鉴权链问题，使用 Zen 的团队应留意。
[链接](https://github.com/anomalyco/opencode/issues/75920)

**7. #98354？→ #58354 [OPEN][reproduced] server：shell 工具输出含 NUL 字节会让会话卡死在 "Invalid request parameters"**（10 评论）
Venice AI provider 遇到含 NUL 字节的请求字符串返回 400。工具输出不经清洗直接进入请求体，属于通用健壮性缺陷（对应修复见今日 PR #75954）。
[链接](https://github.com/anomalyco/opencode/issues/58354)

**8. #63145 [OPEN][reproduced] `/api/command` 对服务器未见过的 location 首次返回空列表**（6 评论）
首次查询返回空，约三秒后才包含 `~/.config/opencode/commands/` 中的命令；只在会话开始时读一次 catalog 的客户端会漏掉命令。对外集成方（API 消费者）影响直接。
[链接](https://github.com/anomalyco/opencode/issues/63145)

**9. #75935 [OPEN] 自动接受权限不适用于 web search provider 提示**（4 评论，当天新报）
即使开启 auto-accept，使用 web search 时仍弹出 "Allow OpenCode to search the web…?" 选择 provider 的提示。权限体系一致性缺陷。
[链接](https://github.com/anomalyco/opencode/issues/75935)

**10. #75953 [OPEN][triaging] Desktop 2.6.7：切换会话时第三方插件 VM 被 SliceExceeded 杀掉**（3 评论，当天新报）
已附 WPR trace，涉及 rune#11944 的跨仓库排查。桌面端插件沙箱稳定性，插件生态作者需关注。
[链接](https://github.com/anomalyco/opencode/issues/75953)

> 亦可留意：**#72470**（AGENTS.md 带未解决合并冲突标记被当作指令 diff 注入，v2.5.1）、**#52156**（请求新增 `OPENCODE_PASSWORD_FILE`，👍4）。
> [72470](https://github.com/anomalyco/opencode/issues/72470) · [52156](https://github.com/anomalyco/opencode/issues/52156)

---

## 重要 PR 进展（10 条）

**1. #75956 [OPEN] fix(core)：按 key 跨配置条目解析 experimental flags**
`FlagResolve.resolve` 此前只取优先级最高的单个配置文档，导致跨配置条目的 flag 合并结果不符合预期。核心配置行为修复。
[链接](https://github.com/anomalyco/opencode/pull/75956)

**2. #75954 [CLOSED] fix(core)：清理会话搜索查询中的 NUL 字节**
在 `SessionSearch.searchSessions` 中把 `\0` 替换为空格；与 Issue #58354 同一类 NUL 字节污染问题，当天提交当天关闭。
[链接](https://github.com/anomalyco/opencode/pull/75954)

**3. #75941 [CLOSED] fix(core)：Code Mode 顶层 shell 调用正确遵循 background 标志**
`full_codemode` 启用时模型调用 `shell` 的 background 标记被忽略，关联 #75939。
[链接](https://github.com/anomalyco/opencode/pull/75941)

**4. #75952 [OPEN] feat(codemode)：执行工具调用前对脚本做静态 preflight**
在 `@opencode/codemode` 增加 `Runtime.preflight` 静态检查阶段，降低运行期失败面。Code Mode 安全/健壮性方向。
[链接](https://github.com/anomalyco/opencode/pull/75952)

**5. #75804 [OPEN] feat(core)：summary 压缩后保留当前活跃的 skills**
长会话中基于摘要的压缩会丢失已激活 skill 的指令，摘要里只剩名字、模型无法继续遵循。关联 #48355，长任务可靠性关键。
[链接](https://github.com/anomalyco/opencode/pull/75804)

**6. #75819 [OPEN] feat(core)：上下文阈值改为与上下文大小/模型无关，且可单独定制**（针对 #43703）
现有 `buffer` 同时管请求溢出保护和压缩触发，调大以提前压缩会同时压低最大请求体积；本 PR 拆分两类阈值。
[链接](https://github.com/anomalyco/opencode/pull/75819)

**7. #75833 [CLOSED] test(core)：增加迁移保护测试，防止破坏 session search 触发器**
作为 #69033 的更简替代方案，为数据库迁移加回归守护。
[链接](https://github.com/anomalyco/opencode/pull/75833)

**8. #75948 [OPEN] fix(core)：展开配置中的插件路径 `~/`**
此前仅 `file://`、`./` 形式才被当作本地路径，导致 `~/` 插件路径失效，关闭 #75944。
[链接](https://github.com/anomalyco/opencode/pull/75948)

**9. #68796 [OPEN] feat(nix)：为声明式 opencode server 实例新增 NixOS 模块**
以 systemd service 运行一个或多个 `opencode serve`，通过已有的 `nixosModules.default` 暴露。Nix 生态/自托管用户重要入口，关联 #75946。
[链接](https://github.com/anomalyco/opencode/pull/68796)

**10. #75928 [OPEN] feat(desktop)：可直接向 subagent 会话发起提示**
Desktop（Rune）与 Web 中的 subagent 会话此前不可直接交互，本 PR 解除该限制，关闭 #65144。
[链接](https://github.com/anomalyco/opencode/pull/75928)

> 其他可关注：**#75955**（"Open in" 菜单新增 System Editor，关 #75945/#59470）、**#75949**（ecosystem 插件表新增 opencode-status-sidebar）、**#68935**（恢复 ACP 子会话加载后的更新）、**#75942 / #75943**（Turborepo 输入与 root package.json workspace 依赖清理）。
> [75955](https://github.com/anomalyco/opencode/pull/75955) · [75949](https://github.com/anomalyco/opencode/pull/75949) · [68935](https://github.com/anomalyco/opencode/pull/68935) · [75942](https://github.com/anomalyco/opencode/pull/75942) · [75943](https://github.com/anomalyco/opencode/pull/75943)

---

## 功能需求趋势

- **会话/标签页管理（TUI 与 Desktop）**：#51344（标明每个标签页属于哪个 server，已关闭）、#61573（自动分组、嵌套 subagent 会话、自动排序，👍4）、#64842（关闭其他/左侧/右侧标签页，已关闭）。多 server、多会话并行是当前最强的 UI 需求簇。
- **插件与可扩展性**：#39986（外部 TSX 插件打包加载）、#71923（为 modal editing 插件暴露 composer 编辑与键盘 API，来自 opencode-desktop-vim 维护者）、#75949（生态插件目录收录）、#75953（插件 VM 沙箱稳定性）。插件作者正在把 TUI/Desktop 当可编程平台使用。
- **桌面端体验对齐 TUI**：#65902（copy-on-select，已关闭）、#75955 与 #75928（External Editor / subagent 直连）。需求集中在"消除 Desktop 相对 TUI 的能力缺口"。
- **权限体系细化**：#75935（search provider 提示绕过 auto-accept）、#64656（借鉴 GitHub Copilot 的 "assisted permissions"，已关闭）、#52156（`OPENCODE_PASSWORD_FILE`）。权限正从开关走向可托管、可配置的策略层。
- **上下文与成本可见性**：#65558（模型定价与每模型会话成本展示，已关闭）、#75819/#75804（压缩阈值分离、活跃 skill 保留）。用户希望对 token/费用与长会话降级行为获得确定控制。
- **可读性/输出管理**：#64276（折叠 prompt 与 AI 输出以省空间，已关闭）。

---

## 开发者关注点

- **数据安全与隐私**：`home_memory` 把主目录转录送往免费留存模型（#67284，👍4）与 revert 全量回滚 worktree 丢改动（#54026，severity:high）是最尖锐的两条；前者是默认行为边界，后者是多会话并行的真实数据丢失路径。文件系统快照的 mutation-epoch 重设计（#44511）仍在进行，短期建议在多会话场景自行备份未提交改动。
- **插件作者的运行环境可见性**：#39986 与 #75953 分别暴露打包 CLI 的模块解析问题与 Desktop 插件 VM 被杀问题，插件作者难以自证是插件还是宿主的问题；#71923 则显示插件侧缺乏稳定的编辑/键盘扩展点。
- **请求体健壮性欠清洗**：NUL 字节在 shell 工具输出与会话搜索两条链路上都已致故障（#58354、#75954），建议 provider 适配层统一做字符清洗，而不是逐个 provider 打补丁。
- **API/服务端一致性**：#63145 的首次空列表（~3 秒延迟）说明 catalog 加载是异步的且未暴露就绪信号，外部集成方容易拿到不完整数据。
- **鉴权与账号状态可观测性**：#75920 中长时间有效的 key 突然 401、且无任何服务侧通知，缺少可诊断的信息（key 状态、失效原因）。
- **即时修复节奏**：多条 PR 当天提交当天关闭（#75954、#75941、#75833），说明小型 core 缺陷响应快；但跨 provider / 跨平台（Windows、macOS）问题与 v2 架构类 Issue 往往滞留数周，选型时需据此评估风险。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-24

数据来源：github.com/badlogic/pi-mono（earendil-works/pi）

## 1. 今日速览

今日无新版本发布，社区活动集中在 Issue 与 PR 的推进上：过去 24 小时有 50 条 Issue 更新、7 条 PR 更新。最值得关注的是 P0 级 Anthropic 工具移除导致后续请求全部失败的 Issue #11376 已关闭，以及被标记为 inprogress 的 Pi Roam 模型变体登录问题 #13608。同时新增了大量针对上下文溢出检测、请求字节上限、终端兼容性与性能的修复。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#9566 [OPEN] 上下文窗口默认 128k，忽略模型真实大小** — 评论 12、👍 4，今日讨论最活跃。`models.json` 中 provider 已有模型被重复声明时，context 大小、`cost`、`input`、`maxTokens` 均回退为错误默认值。这是自定义 provider 配置路径上的基础性错误，影响面广。[链接](https://github.com/earendil-works/pi/issues/9566)
2. **#13608 [inprogress] Pi Roam 增加模型变体后 OpenAI provider 静默要求重新登录** — 今日新建即被标为 inprogress。添加 Fast/Ultrafast 变体后下一次回答报 `providers: <id> needs a sign-in again`，无任何预警。属于新功能与既有认证逻辑的冲突。[链接](https://github.com/earendil-works/pi/issues/13608)
3. **#12150 [OPEN] 非法 codemode 调用污染整个会话** — 评论 8。模型输出缺少 `code` 参数的畸形 `codemode` 调用，本地校验正确拒绝（`{"":""}`），但会话随之被污染。涉及工具调用失败后的会话状态恢复。[链接](https://github.com/earendil-works/pi/issues/12150)
4. **#10650 [OPEN] codemode 序列化丢失嵌套 Error 的 message/name** — 评论 8。`Promise.allSettled` 的拒绝在 VM 内是 Error，但输出序列化丢弃了非枚举的 name/message，导致 `text(...)` 与 console 输出信息缺失，调试体验明显受损。[链接](https://github.com/earendil-works/pi/issues/10650)
5. **#11376 [CLOSED][prio:p0] Anthropic：会话中途移除初始工具导致后续请求全部失败** — 扩展热重载后停止注册部分工具，此后每次请求都报 `tool_reference_unresolved`。P0 级别已关闭，是今日最高优先级问题的收口。[链接](https://github.com/earendil-works/pi/issues/11376)
6. **#13543 [OPEN] Gemini 模型下 request 工具报 args/origin/toolCall 超 400 字符** — Gemini 的 OpenAI 兼容端点会给首个 tool-call ID 追加加密思考签名，长度 850–7600+ 字符，超出 Pi Roam 的 `toolCall` 400 字符上限，导致 `ask_elevation`/`ask`/`request` 失败。新模型兼容性的典型问题。[链接](https://github.com/earendil-works/pi/issues/13543)
7. **#13642 [CLOSED] pi-ai：上下文溢出检测应计入 cacheWrite** — 提议在 `isContextOverflow()` 中统计 `usage.cacheWrite`，以覆盖静默溢出和零输出 `length` 停止。投稿者愿意提交带回归测试的补丁。[链接](https://github.com/earendil-works/pi/issues/13642)
8. **#13634 [CLOSED] 处理请求字节上限（maxRequestBytes 与 413 图片恢复）** — 要求遵守 `model.inputLimits.maxRequestBytes`，并在图片密集会话遇到 HTTP 413 时按“最旧优先”省略投影图片、以只追加的 `context_edit` 占位符恢复。【链接】[链接](https://github.com/earendil-works/pi/issues/13634)
9. **#13445 [OPEN] Pi Roam macOS：按 https 地址打开自托管 Pi** — 👍 5，今日正向反馈最高的需求。希望在 `apps/roam-mac` 增加 File › Open Pi at Address…，支持 https 地址或 “Sign in another device” 链接，并在窗口中打开。[链接](https://github.com/earendil-works/pi/issues/13445)
10. **#12737 [OPEN][durable] 降低流式工具调用 flush 成本** — 指出中间 flush 未随增量扩展：在 7fd39454 上向大嵌套参数追加 64 字节需约 40ms。性能类长线议题，当前仅 2 条评论但含明确优化方案。[链接](https://github.com/earendil-works/pi/issues/12737)

其他今日关闭的杂项：Pi Roam 转录滚动跳动（Safari/WebKit，#13531）、Windows 守护进程弹出控制台窗口（#13517）、SSH 主机上 `AGENTS.md`/`mcp.json` 加载失败（#13321）、Mermaid 新增连线不重绘（#13640）、Windows/WezTerm 全屏 Ctrl-G 外部编辑器崩溃（#13638）、Steps 面板不再自动跟随输出（#13643）。

## 4. 重要 PR 进展

今日 7 条 PR 全部为 CLOSED 状态，多为小范围修复与投稿。

1. **#13635 修复 MCP `oauth.clientId` 未展开环境变量与命令引用** — 修复 #10613。`McpServerConnection.oauthSettings()` 原先把 `oauth.clientId` 当字面量传入，而 `clientSecret` 走 `resolveConfigValueOrThrow`；现两者均改为延迟解析。对使用密钥管理器的 MCP 用户很关键。[链接](https://github.com/earendil-works/pi/pull/13635)
2. **#13631 模糊匹配归一化从“每次编辑”改为“每次调用”** — 批量编辑性能显著提升：32 MiB 443→146 ms、8 MiB 99.5→35.7 ms、1 MiB 13.9→6.5 ms；单次编辑不变，12000 组随机用例差分校验结果一致。[链接](https://github.com/earendil-works/pi/pull/13631)
3. **#13612 缺失凭据时报告“missing credentials”而非“provider is not configured”** — 修复 #12779。provider 已注册但 API key/登录未解析时，原报错误导用户以为 provider 未配置。[链接](https://github.com/earendil-works/pi/pull/13612)
4. **#13620 从包入口导出项目信任辅助函数** — 重新导出 `resolveProjectTrusted` 及其 `ResolveProjectTrustedOptions`，避免在 CLI 之外运行 pi 的宿主重复实现信任判定。[链接](https://github.com/earendil-works/pi/pull/13620)
5. **#13614 修复 bash 截断提示中超长末行的实际字节数** — 修复 #10015。`getLastLineBytes()` 在换行时归零，导致 60KB 且以 `\n` 结尾的行显示错误长度。[链接](https://github.com/earendil-works/pi/pull/13614)
6. **#13603 将硬编码超时改为可配置** — `auth.json` 中使用 `!op read ...` 等慢速凭据命令时，并发 Pi 进程解析凭据可能超过 10 秒，而相关启动/请求超时原先写死。[链接](https://github.com/earendil-works/pi/pull/13603)
7. **#13633 警告缩进与 `outputPad` 对齐** — `showWarning()` 硬编码水平 padding 为 1，而 `showError()` 使用 `this.outputPad`，在 `"outputPad": 0` 时警告比错误多缩进一列。[链接](https://github.com/earendil-works/pi/pull/13633)

## 5. 功能需求趋势

- **新模型/新提供商兼容**：Gemini 思考签名导致 tool-call ID 超长（#13543）、OpenRouter 账号丢失分类器模型（#13503）、Anthropic 工具引用失效（#11376）、MCP OAuth clientId 解析（#13635）、自定义 `models.json` 元数据被默认值覆盖（#9566）。
- **上下文与请求边界管理**：溢出检测计入 cacheWrite（#13642）、`maxRequestBytes` 与 413 图片恢复（#13634）、自动压缩在 `stopReason === 'length'` 上的误判（#12327）。
- **会话健壮性**：非法工具调用后的会话隔离（#12150）、错误对象序列化保真（#10650）、扩展热重载后的工具注册一致性（#11376）。
- **终端与平台兼容**：Windows 无控制台窗口（#13517）、WezTerm 全屏编辑器崩溃（#13638）、Winc 集成终端 OSC 8 超链接（#13636）、Nerd Font 提示符图标（#13514）、macOS WebKit 滚动（#13531）。
- **UI/渲染正确性**：Mermaid 连线不更新（#13640）、Steps 面板自动滚动（#13643）、警告与错误对齐（#13633）。
- **性能**：流式工具调用 flush 成本（#12737）、批量编辑模糊归一化（#13631）。
- **远程与多机协作**：Pi Roam 打开自托管 https 实例（#13445）、SSH 主机环境加载（#13321）。

## 6. 开发者关注点

- **错误信息可信度是高频痛点**：多处反馈指向“错误提示与真实原因不符”——provider 未配置 vs 凭据缺失（#13612）、默认 128k 掩盖真实上下文窗口（#9566）、截断提示字节数错误（#13614）、Error 的 name/message 在序列化中丢失（#10650）。社区期望失败时给出可定位、可复现的信息。
- **配置与凭据解析的边界处理**：`oauth.clientId` 字面量（#13635）、慢速凭据命令触发硬编码超时（#13603）、模型变体改写后需重新登录（#13608），反映配置层缺少统一解析与可配置超时机制。
- **状态一致性与会话隔离**：非法工具调用污染会话（#12150）、扩展重载导致工具引用失效（#11376）、SSH 会话的 harness 上下文错误（#13321），说明长会话与热重载场景需要更严格的失败恢复设计。
- **投稿意愿活跃但推进缓慢**：多个 Issue 明确表示“愿提交小补丁并附回归测试”（#13642、#13514、#13636），#13634 也给出了具体实现思路；建议维护者以 `lgtm` 形式明确接收范围以降低协作摩擦。
- **性能问题有可量化基线**：#12737 用 64 字节追加约 40ms 给出明确复现环境（7fd39454），#13631 用 12000 组随机用例差分验证，说明社区正在形成可复现的性能报告习惯。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-24）

## 1. 今日速览

今日发布 v0.31.1 稳定版，同步推出 Desktop v0.31.1 与 TypeScript SDK v0.1.61（内含 CLI 0.31.1），核心变更为 `qwen serve` 在本地托管模式下通过共享托管通道运行时支持 `--channel`。社区热度集中在 CI 稳定性（多条机器人自动开出的 Main CI 失败 Issue 评论数达数十至二百余条）与 Managed Agent 运行时的并发、内存和恢复可靠性；PR 侧则密集推进 Web Shell 交互能力（PR 面板讨论、引用跳转、用量估算）与 Inbox 策略预览/回滚。

## 2. 版本发布

- **v0.31.1（稳定版）**：无已知破坏性变更。完整变更列表中列出的特性为 `feat(serve): support --channel in local managed mode via shared managed channel runtime`。链接：https://github.com/QwenLM/qwen-code/pull/21668
- **v0.31.0-nightly.20261224.20d1005c**：夜间构建，包含上述 `--channel` 特性（作者 @wenshao，PR #21668），其余变更列表在数据中被截断。
- **desktop-v0.31.1**：Desktop 版本，唯一列入的变更为 `fix(managed-agent): harden warm worker pool refill atomicity, failure observability, and standby pins`（作者 @wenshao），链接：https://github.com/QwenLM/qwen-code/pull/2
- **sdk-typescript-v0.1.61**：TypeScript SDK 发布，内置 CLI 版本为 0.31.1（来源：npm 最新稳定版 CLI）；发布说明中还列出内置 CLI 0.31.0 的段落（来源：与 SDK 同分支/ref 构建），以及一段被截断的说明。

## 3. 社区热点 Issues（按评论活跃度与重要性挑选）

1. **#20732 [OPEN] Main CI failed: Qwen Code CI — no test identified** — 266 条评论，0 赞。CI 失败由机器人自动开出并标注为“临时性”，提示新推送运行若通过则可关闭。已持续 9 天且讨论量最高，说明主干 CI 稳定性是当前社区注意力最大来源。链接：https://github.com/QwenLM/qwen-code/issues/20732
2. **#20783 [CLOSED] Main CI failed: E2E Tests — no test identified** — 217 条评论。同类机器人 CI 报告，已关闭，可作为失败被后续运行覆盖的样例。链接：https://github.com/QwenLM/qwen-code/issues/20783
3. **#20307 [CLOSED] Main CI failed: E2E Tests — cli/qwen-serve-session-scan-worker.test.ts 并发 burst 复用 worker 相关断言失败** — 86 条评论。与 serve 会话扫描 worker 的并发行为相关，属于 Managed/按需 worker 路径的测试稳定性信号。链接：https://github.com/QwenLM/qwen-code/issues/20307
4. **#20962 [OPEN] proposal(managed-agent): 对按 Turn 的 Session 锁做压力测试，并收窄剩余的 root/tenant 锁** — 73 条评论。提出以测量为先的计划，涵盖多 Session 压测、行锁等待与连接池监控，反映托管服务高并发扩展的架构讨论热度。链接：https://github.com/QwenLM/qwen-code/issues/20962
5. **#16418 [OPEN][P1] 重复自动压缩把仅审查型 skill 变成未授权的源码实现** — 6 条评论。长期运行会话中 `/ce-doc-review` 类技能在多次 auto-compaction 后突破权限边界，属核心会话管理与安全语义问题，值得优先级关注。链接：https://github.com/QwenLM/qwen-code/issues/16418
6. **#21886 [OPEN][P2] 后台任务通知可能被投递到另一个会话的 transcript** — 8 条评论。后台任务通知与会话/项目目录归属错配，涉及会话隔离正确性。链接：https://github.com/QwenLM/qwen-code/issues/21886
7. **#22325 [OPEN][P1] Stream-JSON 输入下，前台子代理的审批请求无法到达宿主，运行永久挂起** — 3 条评论但为 P1、当日新建。非交互自动化场景的阻塞性缺陷。链接：https://github.com/QwenLM/qwen-code/issues/22325
8. **#22284 [CLOSED][P2] Managed Agent: pull-held Turn 在 handOffToHolder 遇 HarnessHttpFailure 无限循环** — 4 条评论，当日创建并关闭。事件推送失败后每次租约过期（如每 60 秒）重试、长时间不收敛，已在同日修复/关闭。链接：https://github.com/QwenLM/qwen-code/issues/22284
9. **#12151 [CLOSED][P1] 含巨大未跟踪目录的仓库中 glob 引发堆 OOM — GitIgnoreParser 为每个目录缓存 matcher** — 4 条评论。用户报告多会话稳定复现 `JavaScript heap out of memory`，属文件操作内存使用类经典痛点，已关闭。链接：https://github.com/QwenLM/qwen-code/issues/12151
10. **#21459 [OPEN][P2] 原生 Windows 上鼠标滚轮与文本选择失效（ENABLE_MOUSE_INPUT 未设置）** — 3 条评论。Windows TUI 平台可用性问题；PR #22355 已提出相关修复。链接：https://github.com/QwenLM/qwen-code/issues/21459

（另可留意：#21506 CI 在分片后并发负载下发布工作区测试变慢，#21209 ACP 共用协议包，均 4–5 条评论。）

## 4. 重要 PR 进展（挑选 10 个）

1. **#22020 [OPEN] perf(serve): 托管 worker 去掉 Express、按调用懒加载工具、限制 worker V8/运行时内存** — 作者 @wenshao。第二轮启动瘦身与内存治理，四项协同改造，替换运行时 worker 内部回环 HTTP 服务的 Express。链接：https://github.com/QwenLM/qwen-code/pull/22020
2. **#22355 [OPEN] fix(cli): 在未启用 VT 原始输入的 Windows Node 版本上禁用 SGR 鼠标跟踪** — 检测不启用 `ENABLE_VIRTUAL_TERMINAL_INPUT` 的原生 Windows Node 运行时并自动关闭应用内鼠标跟踪，对应 Issue #21459。链接：https://github.com/QwenLM/qwen-code/pull/22355
3. **#22330 [OPEN] fix(web-shell): Turn 折叠时保留回合中途渲染的图表可见** — 让包含已注册 Markdown 图表块的中途助手消息豁免完成回合折叠、后台轮次折叠与噪声过滤。链接：https://github.com/QwenLM/qwen-code/pull/22330
4. **#22187 [OPEN] feat(web-shell,serve): PR 右侧面板支持线程内回复、解决/重开与 emoji 反应** — Stage 4 内联讨论交互，支持 GitHub 标准八种反应。链接：https://github.com/QwenLM/qwen-code/pull/22187
5. **#22188 [OPEN] feat(web-shell): 回复选段引用 chip 与来源跳转** — 在已完成助手回复中选中文本后通过 **Quote** 附加紧凑 chip，发送时自动展开。链接：https://github.com/QwenLM/qwen-code/pull/22188
6. **#21519 [OPEN][large-test-approved] feat(managed-agent,web-shell): 双面多租户服务状态与舰队运维控制台** — 将租户级可观测性放在 Web Shell，平台舰队运维 API 与命令行保持内部专用。链接：https://github.com/QwenLM/qwen-code/pull/21519
7. **#21898 [OPEN] feat(serve): 计划任务 webhook 触发、投递日志与起始模板** — 含 Web Shell 前后对比渲染证据。链接：https://github.com/QwenLM/qwen-code/pull/21898
8. **#22347 [OPEN][review/self-reported] fix(serve): 接受不带 client ID 的事件推送** — 此前会返回 `404 hosted_session_not_found`，现只要 Session 驻留即可接受控制面推送 Turn 事件。链接：https://github.com/QwenLM/qwen-code/pull/22347
9. **#22354 [OPEN][review/self-reported] fix(serve): 重复因 Runtime 恢复被拒的 Broker 请求** — 在现有 30 秒预算内重试，避免与同 Runtime 恢复中的请求冲突导致 Hook 失败。链接：https://github.com/QwenLM/qwen-code/pull/22354
10. **#22321 / #22322 [OPEN] feat(serve): 从反馈中提出 Inbox 策略变更并支持按范围回滚；以及策略与学习变更的预览与确认** — #22322 基于 #22321，可询问 Inbox 为何采取某动作、以自然语言预览（预览不写入设置）、再由独立确认一次性应用；审阅者可查看草稿对历史决策的影响。链接：https://github.com/QwenLM/qwen-code/pull/22321 、 https://github.com/QwenLM/qwen-code/pull/22322

（另：#21946 改进 PR 冲突检测、预检、预压缩与提示对齐；#22149 本地用量估算与自定义场景 UI，估算/成本/缓存节省均在本地计算，仅自定义问题需要模型；#17388 用多行清洗器处理并行代理名称。链接：https://github.com/QwenLM/qwen-code/pull/21946 、 https://github.com/QwenLM/qwen-code/pull/22149 、 https://github.com/QwenLM/qwen-code/pull/17388）

## 5. 功能需求趋势

- **托管 Agent 服务与运行时可靠性**：按 Turn 的会话锁压测与锁收窄（#20962）、托管 GitLab `skippedTodos` 修剪与 >10k 确认扫描预算（#21810）、managed-agent 最小可运行原生示例与 Docker 化 Session 验证（#18430）、pull 模式 Turn 不收敛（#22284）。这是本仓库当前最密集的演进方向。
- **会话管理与上下文治理**：阈值触发的交接续写（在可配置填充水平写出交接报告后在新上下文继续，与现有 `context.autoCompactThreshold` 默认 0.85 的原地摘要对比，见 #15545）、会话导入到指定工作区并可选携带产物与 ID 再生（#21470）、后台任务通知跨会话错投（#21886）。
- **协议与集成层**：ACP 共享协议包，统一 daemon、ACP bridge、子进程与客户端之间的方法名、通知名与参数约定（#21209）；SDK 发布门禁（密闭测试套件 + 端点预检）（#15514）。
- **CI/CD 与发布工程**：大量机器人 CI 失败 Issue、发布工作区测试分片后在并发负载下的性能回归（#21506）。
- **性能与资源治理**：glob 堆 OOM（#12151）、托管 worker 内存上限与懒加载（#22020）、GitLab 扫描预算（#21810）。
- **平台与 TUI 可用性**：原生 Windows 鼠标事件（#21459）、Windows 终端鼠标跟踪规避（#22355）。
- **Web Shell 协作体验**：PR 评审线程回复/解决/表情、引用与跳转、图表持久化、用量估算。

## 6. 开发者关注点

- **CI 稳定性噪声**：多条机器人自动开出的 “Main CI failed — no test identified” 报告累计数百条评论，且报告自带“临时性、新运行通过即可关闭”声明。这会淹没真实失败信号，社区维护成本高。
- **会话隔离与权限边界**：跨会话通知错投（#21886）、自动压缩后技能越权（#16418）、stream-json 下前台子代理审批请求丢失导致挂起（#22325）——三者都指向长时运行/非交互场景下的正确性与可预测性。
- **内存与规模**：大仓库未跟踪目录导致 OOM（#12151）与托管 worker V8/运行时内存约束（#22020）显示资源上限是高频痛点。
- **Windows 平台体验**：鼠标滚轮与文本选择完全失效（#21459）在原生 Windows 上可复现，已有对应修复 PR。
- **发布流程抗外部端点波动**：希望 SDK 发布不因实时模型端点可用性而失败（#15514）。
- **托管运行时失败不收敛**：Broker/事件推送失败后的重试与恢复语义是近两日修复最集中的区域（#22284 及 PR #22347、#22354）。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-24

## 1. 今日速览

今日无新版本发布，社区活跃度集中在**稳定性与性能修复**：12 条更新 Issue 中有 10 条处于 OPEN 状态，2 条（#7909、#7908）已在今日关闭，且对应修复 PR（#7942、#7947）已合并。新提交的 Issue 集中在 **compaction 语义正确性**（#7956）、**ACP 提供商可见性**（#7961）、**Windows ACL 校验误报**（#7958）和**决策模型托管 Auto-Review**（#7962）四个方向。同时有 6 个新 PR（#7950–#7959）在今日提交，覆盖 grep 超时保留结果、诊断等待共享、TUI 代码块换行优化等热点问题。

> 说明：本次数据中链接为 `codewhale-hq/Codewhale`，与数据源标注的 `github.com/Hmbown/DeepSeek-TUI` 不一致；下文链接按数据中原样引用。

---

## 2. 版本发布

无。

---

## 3. 社区热点 Issues（10 条）

### ① #7917 [OPEN][p1] MCP 服务器重名添加会静默覆盖并丢失配置
**作者**：Hmbown | **评论**：4 | **更新**：12-24
`codewhale mcp add` 与 `/mcp add` 使用已存在名称时会静默替换服务器，手写配置的 env、headers、工具过滤和超时全部丢失，且已禁用的服务器会被重新启用。
→ **为何重要**：静默数据丢失 + 状态翻转，属于高危的配置管理缺陷；本条评论数最多（4 条），是今日社区讨论焦点。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7917)

### ② #7906 [OPEN][p2] 多文件 patch 后每文件等待语言服务器长达 5 秒
**作者**：Hmbown | **评论**：3 | **更新**：12-24
编辑后逐一询问语言服务器，若服务器仍在索引或无响应，每个文件都耗尽完整约 5 秒等待；最坏情况下 10 个文件约 51 秒。
→ **为何重要**：直接阻塞 agent 下一步执行；已有 PR #7960 提出共享单次诊断等待窗口。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7906)

### ③ #7905 [OPEN][p1] 大仓库搜索缓慢，超时后结果全部丢失
**作者**：Hmbown | **评论**：1 | **更新**：12-24
内容搜索对每个文件重复路径查找（包括被 `include` 模式排除的文件），30 秒上限触发即整体失败并丢弃所有已命中结果；文件名搜索存在同样问题。
→ **为何重要**：搜索是高频工具调用，超时丢结果属“沉默失败”；对应 PR #7963 已在今日提交。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7905)

### ④ #7954 [OPEN] 实时上下文百分比配合不可调度的 prune_context，导致模型提前收尾
**作者**：SparkofSpike | **评论**：2 | **更新**：12-24
上下文百分比实时展示，但 `prune_context` 无法调度，模型因此倾向于提前结束工作。原摘要含更正说明：证据 B 不适用于 0.10.6，相关调度观察来自 0.10.5 二进制（`runtime_build_sha: fbfb04730783`）。
→ **为何重要**：涉及上下文管理的 UX 与调度通路脱节，且报告者已自行更正版本证据，讨论质量高。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7954)

### ⑤ #7956 [OPEN] compaction 摘要以 user 消息发送，模型文本与用户原话不可区分
**作者**：SparkofSpike | **评论**：0 | **更新**：12-24
compaction checkpoint 以 `role: User` 存储，正文却是模型生成的摘要；在传输层与用户真实输入共享相同 `{role, content}` 结构，无 authorship 标记。
→ **为何重要**：影响指令来源可信度与后续行为正确性；同日提交的 PR #7959 已给出修复方案。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7956)

### ⑥ #7961 [OPEN] ACP 标准 configOptions 仅暴露当前提供商模型，自定义提供商对 Paseo 不可见
**作者**：7jrxt42BxFZo4iAnN4CX | **评论**：0 | **更新**：12-24
通过 ACP 的 `configOptions` 只能看到 active provider 的模型，已配置的自定义提供商（如 llama-swap）对 Paseo 不可见。作者已排查 #3546、#5863、#7280 等已关闭旧 issue，确认无重复。
→ **为何重要**：影响本地模型用户与外部客户端集成，属 IDE/客户端互操作方向。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7961)

### ⑦ #7958 [OPEN][needs-triage] 每个新会话误报 xAI OAuth 文件 ACL 校验失败
**作者**：9halfcirno | **评论**：0 | **更新**：12-24
报错 `delegated store admission failed (Codewhale-owned xAI OAuth file is not current-user-only)`；显式 ACE 的 DACL 检查拒绝继承 ACL，导致会话切换被破坏。
→ **为何重要**：OAuth 凭据路径的高频误报，直接阻断会话切换。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7958)

### ⑧ #7962 [OPEN] 让决策模型充当 Auto-Review guardian
**作者**：Eduardo-RFarias | **评论**：0 | **更新**：12-24
Auto-Review 目前把被拦截的工具调用交给文本模型，要求返回单条 JSON 裁决（`risk_level`、`decision`、`reason`）。需求方希望改由决策模型承担 guardian 角色。
→ **为何重要**：安全审批链路的模型选型建议，属功能需求类高价值提案。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7962)

### ⑨ #7916 [OPEN][p2] 迁移到新 runtime store 的自动化显示为 active 却永不触发
**作者**：Hmbown | **评论**：1 | **更新**：12-24
运行未完成时 runtime store 被移动/替换并重新 adopt 后，调度永不触发；无任何错误说明，也无法删除，手动运行仍正常。
→ **为何重要**：静默失效且无法自愈，属可靠性问题。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7916)

### ⑩ #7802 [OPEN][tracking] EPIC：重建简体中文文档
**作者**：SparkofSpike | **评论**：1 | **更新**：12-23
`docs/zh_hans/` 自 #5482 起与英文源并行维护，已出现三类偏差：**版本漂移**、**术语不统一**、**可读性问题**。
→ **为何重要**：长期跟踪 EPIC，关系中文用户文档体验；PR #7945 正在修 Windows 下文档链接校验的路径解析问题。
[链接](https://github.com/codewhale-hq/Codewhale/issues/7802)

### 今日关闭的两条（补充）
- **#7909 [CLOSED][p1]** MCP 服务器启动超过 5 秒即被每轮重启、永不连接 → 已由 PR #7942 修复。
- **#7908 [CLOSED][p2]** 长会话调整宽度/恢复时重绘全部代码高亮导致卡顿 → 已由 PR #7947 修复。
[#7909](https://github.com/codewhale-hq/Codewhale/issues/7909) · [#7908](https://github.com/codewhale-hq/Codewhale/issues/7908)

---

## 4. 重要 PR 进展（10 条）

### ① #7963 [OPEN] fix(engine)：返回 grep_files 超时前已找到的匹配
作者 akzarma。当 `grep_files` 触及 30 秒上限时整次调用失败、已命中结果全部丢失。现为搜索 worker 设置独立截止时间（比总上限提前 5 秒），并逐目录项/逐条检查。
→ 直接对应 #7905。 [PR #7963](https://github.com/codewhale-hq/Codewhale/pull/7963)

### ② #7960 [OPEN] fix：一次工具调用的所有已编辑文件共享一个诊断等待窗口
作者 1RB。修复 post-edit hook 逐个文件消耗各自 `poll_after_edit_ms` 的问题，避免 10 文件 patch 长时间阻塞后续步骤。
→ 直接对应 #7906。 [PR #7960](https://github.com/codewhale-hq/Codewhale/pull/7960)

### ③ #7959 [OPEN] fix(compaction)：checkpoint 摘要在传输层标明作者身份
作者 SparkofSpike。为 `role: User` 的模型生成摘要增加 authorship 标记，使其与用户真实输入可区分。
→ 直接对应 #7956。 [PR #7959](https://github.com/codewhale-hq/Codewhale/pull/7959)

### ④ #7957 [OPEN] perf(tui-kit)：可打印 ASCII 代码按切片而非按 grapheme 换行
作者 Ciastekbatak。宽度变化时重排代码块，原先逐 grapheme 度量与推送；可打印 ASCII 一字节一列且不参与字素聚合，改为按切片处理。
→ 与 #7908 关闭后的 TUI 渲染优化同线，是 #7947 的后续收窄优化。 [PR #7957](https://github.com/codewhale-hq/Codewhale/pull/7957)

### ⑤ #7950 [OPEN] perf(app-server)：移除远程控制中继的 250ms 逐事件节流
作者 NieZhuZhu。改为立即排空已接受的上传，仅对可重试错误保留退避，不再把每个上传卡在 250ms tick 后。
→ 修复 #7899。 [PR #7950](https://github.com/codewhale-hq/Codewhale/pull/7950)

### ⑥ #7942 [CLOSED] fix(engine)：保留慢速显式 MCP 连接
作者 Walternater。原先 5 秒握手等待同时被当作连接截止时间，超时即中止尝试。修复后显式选择的慢启动 MCP 服务器不再每轮重启。
→ 修复 #7909，今日关闭。 [PR #7942](https://github.com/codewhale-hq/Codewhale/pull/7942)

### ⑦ #7947 [CLOSED] perf(tui)：缓存语法高亮、按条目活跃版本、增量展开 transcript
作者 NieZhuZhu。在 `crates/tui-kit`（`highlight_cache`、`markdown_render`）中，以语言、块内容、基础样式、调色板模式和色深为键，用有界 thread-local LRU 缓存已高亮的 fenced 代码块。
→ 修复 #7908，今日关闭。 [PR #7947](https://github.com/codewhale-hq/Codewhale/pull/7947)

### ⑧ #7948 [CLOSED] fix(engine)：匹配 `**` 之前的通配符 glob
作者 ksuvar。monorepo 中 `packages/*/src/**/*.ts` 这类 glob，`**` 前的 `*`/`?` 原按字面比较，搜索静默返回空结果。
→ 与 #7905/#7963 构成“搜索静默失效”修复簇。 [PR #7948](https://github.com/codewhale-hq/Codewhale/pull/7948)

### ⑨ #7946 [CLOSED] fix(wecom-bridge)：加固 turn admission 恢复、游标跟踪与审批校验
作者 NieZhuZhu。覆盖 `integrations/wecom-bridge` 及 `bridge-core` 中被截断的错误状态处理，涉及 turn admission、重启恢复、线程切换与审批校验（含持久化 pre-POST turn 记录）。
→ 桥接可靠性主线。 [PR #7946](https://github.com/codewhale-hq/Codewhale/pull/7946)

### ⑩ #7943 [CLOSED] fix(feishu-bridge)：并发恢复聊天、重绑定时下线任务
作者 NieZhuZhu。`reattachActiveTurns` 改为跨聊天并发执行启动/结算恢复，消除单个聊天 SSE 缓慢造成的队头阻塞；并跟踪各聊天活跃任务。
→ 同类桥接并发优化。 [PR #7943](https://github.com/codewhale-hq/Codewhale/pull/7943)

### 其他同批 PR（简记）
- **#7955** telegram-bridge：保留终端 turn 文本、安全处理 busy 409、守卫 `/compact`。[链接](https://github.com/codewhale-hq/Codewhale/pull/7955)
- **#7952** weixin-bridge：干净拒绝被阻塞的 admission、守卫 interrupt/compact 状态。[链接](https://github.com/codewhale-hq/Codewhale/pull/7952)
- **#7951** dingtalk-bridge：空闲 `/answer` 守卫（避免 `GET /v1/threads/undefined`）、保留终端 turn 状态。[链接](https://github.com/codewhale-hq/Codewhale/pull/7951)
- **#7953** tui：修复 Home 界版本与文本段背后的海面渲染，保持 4.5:1 对比度，修复 #7931。[链接](https://github.com/codewhale-hq/Codewhale/pull/7953)
- **#7945** docs：文档链接目标按 git 路径而非宿主路径解析，修复 Windows 反斜杠导致 `docs/zh_hans/MCP.md` 校验失败。[链接](https://github.com/codewhale-hq/Codewhale/pull/7945)

---

## 5. 功能需求趋势

1. **性能与超时策略**（占今日动态最大比重）：搜索 30 秒截断（#7905、#7963）、语言服务器诊断等待放大（#7906、#7960）、TUI 重绘与高亮缓存（#7908、#7947、#7957）、远程控制中继节流（#7950）。共性是“**长尾延迟叠加导致 agent 步骤被阻塞**”。
2. **外部客户端/IDE 互操作**：ACP `configOptions` 只暴露 active provider，自定义提供商（llama-swap）对 Paseo 不可见（#7961）。本地模型用户对跨界可见性诉求明确。
3. **多通道桥接集成**：telegram / wecom / weixin / dingtalk / feishu 五个桥接在同一批次修状态机、并发恢复与审批校验（#7951–#7955、#7943、#7946），说明消息平台接入已是主要使用面。
4. **安全审批链路的模型选型**：#7962 提议由决策模型替代文本模型承担 Auto-Review guardian，形成结构化 JSON 裁决。
5. **上下文与 compaction 语义**：#7954（实时上下文百分比与 prune 调度脱节）、#7956（摘要被当作 user 发言），反映上下文管理从“能否压缩”转向“压缩后语义是否正确”。
6. **MCP 配置健壮性**：#7917（重名覆盖丢配置）、#7909（慢启动每轮重启）指向 MCP 服务器生命周期管理的成熟化需求。
7. **本地化与文档一致性**：#7802 EPIC 重建简体中文文档（版本漂移、术语分裂、可读性），配合 #7945 修复跨平台链接校验。

---

## 6. 开发者关注点

- **静默失败最受诟病**：MCP 重名静默替换（#7917）、搜索超时吞掉全部命中（#7905）、自动化 active 却永不触发且无错误无删除入口（#7916）、`**` 前通配符导致搜索空结果（#7948）——问题不在报错，而在**没有任何提示**。
- **配置与状态丢失**：手写 env/headers/tool filters/timeouts 被覆盖、被禁用的服务器被重新启用，属于不可逆的用户数据损失。
- **超时预算被逐项累加**：5 秒 × 文件数（#7906）、5 秒 MCP 握手被复用为连接截止时间（#7909），“固定小超时 + 逐项串行”是本轮性能问题的共同根因；修复方向一致为**共享截止时间窗口 / 独立 deadline**。
- **凭据与环境校验误报**：#7958 的 Windows DACL 检查拒绝继承 ACL，导致每个新会话都报错并破坏会话切换，说明平台差异校验需要白名单式收窄。
- **模型与用户的边界**：compaction 摘要在线上与用户输入不可区分（#7956、#7959），上下文百分比却会诱发模型提前收尾（#7954）——提醒模型侧对自身生成内容的可辨识性需要显式标记。
- **客户端可见性缺口**：通过 ACP 接入的外部客户端看不到自定义提供商模型（#7961），这是本轮唯一一条外部贡献者提出的集成类需求，值得产品侧优先评估。
- **贡献者生态**：Hmbown 与 SparkofSpike 主导 issue 提交，NieZhuZhu 集中在多个 `*-bridge` 集成修复，akzarma、1RB、ksuvar、Ciastekbatak 为新提交 PR 的外部贡献者。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*