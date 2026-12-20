# AI CLI 工具社区动态日报 2026-12-20

> 生成时间: 2026-12-20 15:42 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告
**日期：2026-12-20** ｜ 数据来源：各工具 GitHub 仓库过去 24 小时社区动态

---

## 1. 生态全景

今日生态呈现"**发布稀疏、回归密集**"的格局：9 个工具中仅 OpenCode（v2.6.5/v2.6.6）与 Qwen Code（v0.30.8 + 桌面版 + SDK）有正式发布，Kimi Code CLI 完全静默，其余以 Issues/PR 消化为主。**配额与计费透明度**成为跨工具的共性问题（Claude Code 三份独立用量报告、Codex 排名第一的 254 评论议题、Copilot CLI 空响应仍计费），说明商业化成长期已集中暴露在计量侧。同时 **Windows/Linux 平台稳定性回归**在 Codex、Copilot CLI、OpenCode 三家同时出现，显示桌面壳层的跨平台验证仍是普遍欠账。PR 侧的主题高度一致：**上下文工程**（延迟注入、untracked 边界包装、AST 感知读取）与**沙箱/权限语义**（命令替换开关、Bypass 审批对齐、untrusted 上下文封装）成为各家的共同投入方向。维护流程层面，Claude Code 的 `stale`/`invalid` 批量清理、Qwen Code 的 CI 归因困难、Pi 的重复 issue 跳转链接诉求，反映社区规模扩张后**噪声治理**已成新议题。

---

## 2. 各工具活跃度对比

| 工具 | Issues（24h 更新） | PR（24h 更新） | Release | 今日最高热度信号 |
|---|---|---|---|---|
| **Claude Code** | 50 | 0 | 无 | #69044（197 评论）；#89673 已关闭（144👍） |
| **OpenAI Codex** | 约 10+ 条热点（含 3 例 Skydive 集中回归） | 10+（多为 copyberry[bot]） | 无 | #58530（254 评论 / 👍255） |
| **Gemini CLI** | 50（绝大多数 `area/agent`） | 10+（Top 10 已列举） | 无 | #21805（19 评论）；#22323 P1 待重测 |
| **GitHub Copilot CLI** | 13 | 0 | 无 | #5774（8👍，1.0.128 回归） |
| **Kimi Code CLI** | 无活动 | 无活动 | 无 | — |
| **OpenCode** | 20 条高评论 | 10+ | **v2.6.5 / v2.6.6** | #55446（62 评论 / 👍57） |
| **Pi** | 22 | 31 | 无 | #12242（11 评论，compaction 膨胀） |
| **Qwen Code** | 50 | 50 | **v0.30.8 / desktop / SDK 0.1.58** | #20732 CI 失败（122 评论） |
| **DeepSeek TUI** | 1 | 8 | 无 | #7808（4 评论，已被 PR 响应） |

> 注：Claude Code、Gemini CLI、Qwen Code 为"过去 24 小时更新 50 条"的窗口上限统计；DeepSeek TUI 与 Kimi Code CLI 社区规模显著小于其余工具。

---

## 3. 共同关注的功能方向

**① 配额与计费的可解释性（4 家，最广共识）**
- Claude Code：#116550、#116200、#118329 三份独立报告指向 12 月 10 日起的计量回归，涉及并行 agent/subagent 场景，Ultra 套餐周用量被指高于 Max。
- OpenAI Codex：#58530（254 评论）为配额议题核心帖；#68496（Chat/Work 合并后 3× 用量回退）、#69123（静默模型降级仍按原档扣额）、#69281（闲置状态配额从 53% 掉到 0%）形成叠加风险。
- GitHub Copilot CLI：#5821 响应被内容过滤拦截、返回空内容但消耗约 700 tokens。
- Qwen Code：#21644 修复 v0.30.8 引入的 HTTP 429 重试退避放大。

**共同诉求：变更需可感知、可诊断、可解释。**

**② 安全策略与权限边界的双向拉扯（4 家）**
- Claude Code：#95539（naver.com 全域误拦）、#114337（Amazon 站点拦截）、#78160（禁止输入密码破坏 E2E 测试）——一边要求放宽，一边要求加固。
- Gemini CLI：#19873（零依赖 OS 沙箱替代工具限制）、#22672（劝阻 `git reset --force`）、PR #30967（`allowCommandSubstitution` 默认 false）、PR #30956（MCP `resource_link` 补 untrusted 封装）。
- Copilot CLI：#2173 已关闭（`--allow-tool 'shell'` 可读工作目录外任意文件 vs #5818 已授权操作仍被反复打断）——粒度失衡两侧同时存在。
- OpenCode：#53465（`/api/model`、`/api/config` 返回解析后的明文凭证）。

**③ 凭据完整性（3 家）**
- Claude Code：#113150（"don't ask again" 将凭据**明文**写入 `permissions.allow`，作者称 119 条含密规则中 115 条为明文）、#91158（macOS refresh token 明文落盘 + Keychain 无界累积）。
- OpenCode：#53465 明文环境变量泄露。
- Gemini CLI：PR #30952（`mcp add -e TOKEN=abc=def==` 被截断为 `TOKEN=abc`，仍打印 `added` 并返回 0）。

**④ 静默失败与错误语义失真（4 家）**
- Gemini CLI：#22323（subagent 达 MAX_TURNS 仍报 `status: "success"` / `Termination Reason: "GOAL"`）。
- Pi：#13131（`edit` 报"Successfully replaced 1 block(s)"但插错位置）、#13416（`isError: true` 被 `structuredContent` 静默吞掉）、#13400（`failed` 事件丢失 `response.error`）。
- Copilot CLI：#5822（后台子代理 `availableToolCount: 0` 仍作答）、#4838（技能已列出却报 "No model-invocable skills available"）。
- Claude Code：#103832（Bypass 模式下仍需二次确认 `start_session`，明确回归）。

**⑤ 多 Agent / 并行编排的可观测性（4 家）**
- Claude Code：#84323（65 个 subagent、11 个工作流，约 11.6M subagent tokens，要求令牌预算预警与优雅降级）、#90084（会话唯一 ID 与跨会话引用）。
- Gemini CLI：#21968（模型不主动调用 skills/sub-agents）、#22601（subagent 评测策略）、#22598（轨迹经 `/chat share` 暴露）。
- OpenCode：#73977（回退提交时已完成背景子代理报告被丢弃）。
- Copilot CLI：#5823（快速异步 shell 完成通知被更慢并发 shell 阻塞）。

**⑥ 上下文与轮次效率（3 家，PR 侧最集中）**
- Gemini CLI：#22745（AST 感知读文件/搜索/代码库映射）、#19561（token-frugal 精确读取，基线约 36.6k tokens/turn，大文件读取曾观测 +15k/turn）。
- Codex：PR #69530/#69573（`additional_context_getter` 按 key 拉取延迟上下文、`injected_additional_context_keys` 控制预注入）。
- Pi：#12242（compaction 摘要九次压缩后从 17k 涨到 164k 字符，单次 588 秒、75k 输出 token）、#13403（按 Harness 的 token 估算器，面向中日韩文本）。
- Qwen Code：#14203（请求尾部记忆目录导致 llama.cpp/Ollama 每步全量重算 prompt）。

**⑦ 提示缓存前缀稳定性（Pi 独有但已成系列）**
#13190、#13413、#13409 三条独立 issue 共同指向：MCP 接入时机、连接元数据、provider 专项参数（Moonshot `prompt_cache_options` TTL 恒为默认 5 分钟）都会在不改变工具 schema 时打断缓存。

**⑧ Windows 平台稳定性（3 家集中）**
- Codex：Skydive 启动失败一日三例（#69290、#69338、#69304）+ #61769 沙箱状态机 + #64173 MCP 管道 Win32 error 5。
- Copilot CLI：#5656（`host.publishSession` 与 AHP 目录 `working_directory` 冲突）、#5818、#5823 均为 Windows/PowerShell。
- OpenCode：#73973（Windows 11 快速移动鼠标与滚动花屏）。

**⑨ 工具规模与 MCP 扩散约束（3 家）**
Gemini CLI #24246（工具数超限触发 400）、Claude Code #100177（Gmail `forward` 应生成草稿而非直接发送）、Qwen Code #21630（TUI 支持 MCP 事件订阅 SEP-3415，实验性默认关闭）。

---

## 4. 差异化定位分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code | DeepSeek TUI |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | 桌面端+IDE 深度集成，权限体系最复杂 | 桌面端 + cloud 任务 + 语音/Dots | Agent 可靠性 + 模型路由策略 | 插件/技能生态 + headless CI | GUI 插件 + v2 原生渲染器 | 长会话压缩 + MCP/缓存协同 | Managed Agent 服务化 | 大型 TUI + 上下文管理 |
| **目标用户** | 付费重度个人开发者 | 付费订阅（Plus/Pro/5x）多端用户 | 希望自定义模型策略的进阶用户 | 企业/CI 自动化 + VS Code 生态 | 自建服务器 / Desktop 用户 | 嵌入式应用与插件作者 | 托管服务运维方 + CJK 用户 | 终端重度用户 |
| **技术路线** | 安全策略优先，配置不可见是主要摩擦 | 商业化配额策略先行，计量透明度滞后 | 沙箱化工具边界 + 数值阈值路由 | 插件规范向 VS Code 对齐 | Rust/wasm + Rune 原生渲染器 | XDG 路径 + `p4.`→`pi.` 命名空间重构 | 可插拔 worker + MySQL/SSH 计算节点 | crate 拆分（50 万行量级拆分中） |
| **今日独有信号** | 维护方批量 `stale`/`invalid` 清理积压 | 模型目录与实际执行能力不一致（Astra 可选但被拒） | 模型被训练成"原生 bash 用户"的沙箱论辩 | 1.0.128 严格校验打破既有技能兼容 | 更新链路与输入框污染等发布级回归 | compaction 成本从性能问题升级为可用性问题 | 发布门禁在运行时资产上失效 | 破坏性 `/purge` 缺预览（唯一议题） |

**关键分化点：**

- **Claude Code vs Codex**：两者同走付费配额路线，但 Claude Code 的社区矛盾集中在**安全策略的一刀切**（域名误拦、密码禁止），Codex 集中在**订阅权益迁移**（Chat/Work 合并、模型静默降级）。前者的对手是策略刚性，后者是商业策略透明度。
- **Gemini CLI** 是唯一在社区明确提出**工具边界哲学**的工具（#19873 主张"给沙箱而非限工具"，理由是 Gemini 3 模型的原生 bash 亲和性），与 Claude Code/Copilot CLI 的"禁止-审批"路线形成对照。
- **Pi** 的技术路线最"嵌入式"：按 Harness 传入 token 估算器、Code Mode 对任意可连接模型开放（#13401 要求不再硬编码 Claude Opus/Sonnet/Haiku），面向的是作为组件被集成的场景，而非端用户产品。
- **Qwen Code** 是唯一把重心放在**服务端产品化**的工具（MySQL 持久化、远程 SSH 计算节点、fleet 视图、容量与空闲回收模型），且是社区唯一出现**治理性质疑**的（#14004 要求将 agentic harness 与云端订阅解耦）。
- **OpenCode / DeepSeek TUI** 共享同一类痛点：**破坏性操作与后台任务的不可观察性**（OpenCode #73931 后台 shell 输出无法打开、#53465 凭证明文；DeepSeek TUI #7808 `/purge` 无预览）与**大工程构建成本**（OpenCode wasm 首屏包体积裁剪、DeepSeek TUI crate 拆分）。

---

## 5. 社区热度与成熟度

**热度梯队（按讨论强度与维护节奏）**

| 梯队 | 工具 | 判定依据 |
|---|---|---|
| **高热度 / 高频迭代** | Claude Code、OpenAI Codex、Gemini CLI、Qwen Code | Issues 窗口均触及 50 条上限（Qwen Code 另含 50 条 PR）；Claude Code 单帖 197 评论，Codex 单帖 254 评论，Qwen Code CI 帖 122 评论 |
| **中高热度 / 密集发布** | OpenCode | 一日两版（v2.6.5/v2.6.6），20 条高评论 issue 且大量带 `version/v2` 标签；维护者（thdxr、Hona）高频提交 wasm 包体积与 Rune 版本 |
| **中热度 / 稳定运行** | Pi | 22 Issues / 31 PR，PR 密度高于 Issue；有里程碑级重构（命名空间、XDG）与大量 UI 小修，属"结构升级期" |
| **窄众高精度** | Copilot CLI | 仅 13 Issues、0 PR，但 signal 质量高（1.0.128 回归、4 条同窗口异步执行问题）；社区规模小、维护节奏偏缓（#4838 自 9 月挂起） |
| **小规模维护者驱动** | DeepSeek TUI | 1 Issue / 8 PR，维护者对反馈响应快（#7808 当日即有 PR #7865），但样本不足以判断趋势 |
| **静默** | Kimi Code CLI | 24 小时零活动 |

**成熟度观察：**

- **流程成熟度与社区规模不同步。** Claude Code 维护方正批量关闭带 `stale`/`invalid` 的积压 issue，且 #113150 指出 #5544 被 inactivity bot 关闭并锁定——**高热度工具反而出现有效 bug 报告被自动流程吞掉**的现象。Qwen Code 的三大 CI issue（#20732、#20334、#20783）暴露的是**归因能力**缺失，而非失败率本身。#15052 更指出 ref-scoped 并发在 `cancel-in-progress: false` 时会替换 pending run，导致中间 main 提交失去独立验证。
- **PR 质量信号正面：** Codex 的 copyberry[bot] 合入集中在"静默错误"类修复（预览错文件、错图、序号复用元数据错配、replay buffer 内存统计漏洞），OpenCode 的 `Elevate` trait 导入缺失导致 wasm 构建与 release dry-run 失败后两个 PR 快速修复（#73988/#73989），均显示**回归发现与修复的闭环在加速**。
- **可靠性是当前分水岭：** Gemini CLI 多条 P1（#22323、#21983、#22186）带 `status/need-retesting` 或 `need-information`，进入"待验证但未收尾"状态；Pi 的 #11950（bash/read 并发）标记 inprogress 但 #12242（compaction 膨胀）仍 OPEN。**大量 P1/P2 的闭环速度已成为各工具共同的真实瓶颈**，而非发现速度。

---

## 6. 值得关注的趋势信号

**① "计费可解释性"正在从功能问题升级为信任问题**
三家（Claude Code、Codex、Copilot CLI）的用户报告呈现相同结构：量化异常（53%→0%、Ultra 高于 Max、空响应 ~700 tokens）+ 时间锚点（"自 12 月 10 日起"）+ 交叉引用重复报告。用户已从"报 bug"转向"构证据链"。**对开发者的参考**：在评估是否将团队负载迁至某工具时，计量口径文档的完整度应作为一等指标，而非事后查询项。

**② 安全策略的"默认硬化"与"必须自动化"之间存在结构性冲突**
Claude Code #78160（禁止向登录表单键入密码 → E2E 测试不可行）与 Copilot CLI #2173/#5818（权限过宽与过度打断并存）指向同一结论：**二元权限模型已不够用**。可选的折中方案正在社区浮现——Gemini CLI PR #30967 的 `security.allowCommandSubstitution`（对已放行命令一次性开启替换）、Claude Code #78160 提出的"权限门控 opt-in"。**对开发者的参考**：选型时优先看是否提供**按命令/按参数值**的细粒度授权（Gemini CLI PR #30969 正在修 `buildParamArgsPattern` 的匹配错误，正是这个方向的基础设施）。

**③ 静默失败是当前最高性价比的改进点**
无论 `status: "success"` 掩盖 MAX_TURNS（Gemini CLI）、`isError` 被 `structuredContent` 吞掉（Pi）、`availableToolCount: 0` 仍作答（Copilot CLI），还是 `mcp add -e` 截断值却返回 0（Gemini CLI），共性都是**"出错但看起来正常"**。这类缺陷不会触发告警，却会污染下游结论。**对开发者的参考**：在 CI 中引入"工具调用返回值与成功标志一致性"检查，比引入更多模型能力的收益更直接。

**④ 上下文工程正从"塞入更多"转向"按需拉取 + 前缀稳定"**
两项方向同时出现：**按需**（Codex 的 `additional_context_getter` + `injected_additional_context_keys`、Gemini CLI 的 AST 感知读取）、**稳定**（Pi 的 MCP/缓存前綴协同三连、Qwen Code 的记忆目录尾部注入导致全量重算 #14203）。这说明社区已认识到：**上下文成本不只是 token 数，还有缓存命中率与重算幅度**。**对开发者的参考**：自建 agent 时，把"上下文变化是否破坏前缀缓存"作为设计约束，比单轮 token 预算更能决定长会话的边际成本。

**⑤ 多 Agent 编排缺乏"预算护栏"与"会话可寻址"**
Claude Code #84323（65 subagent、11.6M subagent tokens、单日 3 次触发限额）与 #90084（会话唯一 ID 与跨会话引用）代表了大负载现场的真实诉求；Gemini CLI #21968 则从另一侧显示能力未被自动调用。**共同缺口是"编排层缺少观测面"**：既能看见花了多少、也能看见用了没。**对开发者的参考**：当前无一家提供成熟的多 agent 预算/降级 API，生产环境使用并行编排时应自行在外层加限额与审计。

**⑥ 平台一致性仍是最贵的隐性成本**
Windows（Codex Skydive 一日三例、Copilot 三连、OpenCode 花屏）与 Linux 特殊环境（Gemini CLI Wayland 下 browser subagent 直接失败、OpenCode 更新按钮白屏、Pi WSL 剪贴板探测 1.1–2.2 秒）提示：**桌面壳层的跨平台验证投入低于内核侧**。**对开发者的参考**：若团队成员平台异构，应关注各工具 Windows/Linux 专属 issue 的闭环速度，而不仅仅是版本号。

**⑦ 发布门禁在"非代码资产"上普遍薄弱**
Qwen Code v0.30.8 同时携带**运行时资产缺失**（`qwen-managed-agent-server-0.30.8.jar` 镜像返回 403/404）与 429 退避放大两个问题；Copilot CLI 1.0.128 的严格校验打破既有技能兼容；OpenCode 2.6.6 落地 GUI 插件隔离后当日即出现插件文件树 404（#73984）。**共同模式是：功能代码通过门禁，但配套资产、下游格式兼容、跨服务器加载路径未覆盖**。**对开发者的参考**：升级前检查该版本的"已知问题"段与发布后 24 小时内的 issue 涌入量，比只看 changelog 更能规避回归。

**⑧ 外部工具生态的默认行为正在收紧**
Claude Code #100177 要求 Gmail `forward` 生成草稿而非直接发送（"把发送权交回人类"）、Gemini CLI PR #30956 补 untrusted 上下文封装、Codex PR #31823（远程 Guardian allow/deny 路径测试）——**MCP/连接器生态正从"能调用"进入"调用前需授权、外部内容需隔离"阶段**。同时 Gemini CLI #24246（工具数超限触发 400）显示工具注册规模已触及上游模型协议约束，**工具裁剪策略**将是下一轮必答题。

---

### 决策者速览

- **迁就成本与计费透明度**：今日 4 家工具存在计量类争议，Claude Code 三份独立报告与 Codex 254 评论帖均未闭环，短期不宜基于单月账单做容量规划。
- **追求自动化与无人值守**：优先做沙箱与命令级授权（Gemini CLI 方向），避免依赖二元权限开关；权限逻辑请留在自己外层。
- **CI/脚本场景**：Copilot CLI 的 skill 加载 (#4838) 与 Gemini CLI 的 `mcp add -e` 截断 (#30952) 会静默损坏配置，需在脚本层做配置往返校验。
- **Windows 团队**：Codex、Copilot CLI、OpenCode 三家今日均有集中 Windows 问题，建议延后升级一格版本。
- **自建/嵌入式集成**：Pi 是当前唯一提供按 Harness token 估算器与 XDG 路径标准化的方案，其 `p4.`→`pi.` 命名空间与配置路径迁移（PR #12925 / #12895）需提前排期。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills（数据截止 2026-12-20）
> 注：所提供数据中全部 PR 的评论数字段缺失（显示 undefined），全部 PR 均为 OPEN 状态，无 merged 记录；因此"排行"基于所提供 PR 列表的排序与摘要内容，热度以 Issues 评论数为辅助参考。

---

## 1. 热门 Skills 排行（基于所提供 PR 列表）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [PR #1742](https://github.com/anthropics/skills/pull/1742) `fix(mcp-builder)` | 适配 `mcp>=2.0.0`：`streamablehttp_client` → `streamable_http_client`，支持自定义 HTTP headers | mcp 2.x 破坏性升级导致的导入与 header 配置失效（Fixes #1668）；跨版本兼容 | OPEN |
| 2 | [PR #1298](https://github.com/anthropics/skills/pull/1298) `fix(skill-creator)` | 隔离 trigger eval、支持 Windows、正确处理运行时失败 | 并行 worker 命令探测竞争、子进程管道 `select()` 在 Windows 失效、误报触发器失败 | OPEN |
| 3 | [PR #1245](https://github.com/anthropics/skills/pull/1245) `notion-spec-to-implementation` + `quantitative-resume-auditor` | 将 Notion 产品或技术规格拆解为可执行任务；量化简历审计 | 规格→实现的自动化工作流；一次 PR 打包两个 Skill | OPEN |
| 4 | [PR #525](https://github.com/anthropics/skills/pull/525) `pyxel` | Python 复古 2D 游戏开发：像素画、动画精灵、tilemap、Pyxel Cube | 面向 example-skills 插件的游戏开发向 Skill；长期开放讨论（2026-03 创建，更新至 2026-12） | OPEN |
| 5 | [PR #1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | 去除 `with_server.py` 中的 `shell=True` | 安全隐患：未清洗的 agent/用户命令字符串直接进入系统 shell | OPEN |
| 6 | [PR #2019](https://github.com/anthropics/skills/pull/2019) `fix(xlsx)` | `external_links_at_risk` 解析工作表级 defined names 与别名 | 仅检查 workbook 级 defined_names 导致误报/漏报（Fixes #2013） | OPEN |
| 7 | [PR #2212](https://github.com/anthropics/skills/pull/2212) `fix(pdf)` | 保留 widget 位于 `/Kids` 下的可填写表单字段 | `get_field_info()` 跳过 `/Kids` 字段，仅救回 `/Btn` | OPEN |
| 8 | [PR #2214](https://github.com/anthropics/skills/pull/2214) `fix(web-artifacts-builder)` | 将 `react-resizable-panels` 固定在 major 3 | 未固定版本导致解析到 4.22.x 与内置 resizable 不兼容（Fixes #1893） | OPEN |

> 另值得注意：[PR #1681](https://github.com/anthropics/skills/pull/1681)（`package_skill.py` 独立执行报 `ModuleNotFoundError`）、[PR #1997](https://github.com/anthropics/skills/pull/1997)（skill-creator YAML frontmatter 标量解析不准确）、[PR #2211](https://github.com/anthropics/skills/pull/2211)（mcp-builder 不完整评测运行处理）——均为无新 Skill、纯修复类 PR，构成维护流的主体。

---

## 2. 社区需求趋势（基于 Issues）

- **信任边界与安全分发** — [Issue #492](https://github.com/anthropics/skills/issues/492)（47 评论，最高）：社区 Skill 以 `anthropic/` 命名空间分发、冒充官方 Skill，构成权限提升风险。这是当前讨论度最高的议题。
- **Skill 的组织内共享与分发机制** — [Issue #228](https://github.com/anthropics/skills/issues/228)（17 评论）：期望无需手动下载 `.skill` 文件再上传，提供组织级共享 Skill 库。
- **评测/触发可靠性（skill-creator 工具链）** — [Issue #556](https://github.com/anthropics/skills/issues/556)（13 评论，`run_eval.py` 触发率 0%）、[Issue #1352](https://github.com/anthropics/skills/issues/1352)（并行 worker 交叉匹配 UUID 导致近零触发率）、[Issue #1383](https://github.com/anthropics/skills/issues/1383)（benchmark 静默失败、Windows 触发器失效）、[Issue #202](https://github.com/anthropics/skills/issues/202)（skill-creator 文档语气过重、token 浪费）。
- **上下文与 token 预算管理** — [Issue #1487](https://github.com/anthropics/skills/issues/1487)：`claude-api` Skill 一次工具调用即注入约 156k tokens；[Issue #1329](https://github.com/anthropics/skills/issues/1329)：提案 `compact-memory`，用符号化记法压缩长时 agent 状态。
- **质量把关/推理治理工作流** — [Issue #1385](https://github.com/anthropics/skills/issues/1385)：三阶段 Reasoning Quality Gate（预任务校准 → 对抗复核 → 交付验证）；[Issue #412](https://github.com/anthropics/skills/issues/412)（已关闭）：agent-governance 安全模式。
- **跨平台（Windows）健壮性** — [Issue #1120](https://github.com/anthropics/skills/issues/1120)：`xlsx` 的 `soffice.py` 在 Windows 访问 `socket.AF_UNIX` 崩溃；与 PR #1298/#1383 的 Windows 问题呼应。
- **Skill 描述可发现性** — [Issue #2064](https://github.com/anthropics/skills/issues/2064)：`theme-factory` 的 description 只说明"做什么"未说明"何时用"，反映触发器编写规范诉求。
- **插件内容重复** — [Issue #189](https://github.com/anthropics/skills/issues/189)：`document-skills` 与 `example-skills` 内容相同，造成上下文重复。
- **账户/平台能力缺口** — [Issue #1143](https://github.com/anthropics/skills/issues/1143)（👍22，所提供列表中最高）：无法修改账户邮箱；[Issue #62](https://github.com/anthropics/skills/issues/62)：已创建 Skill 消失。

---

## 3. 高潜力待合并 Skills / PR

按"创建时间早 + 更新距今近 + 指向明确 issue"筛选，可能近期落地：

1. [PR #525](https://github.com/anthropics/skills/pull/525) `pyxel` — 新增 Skill，更新至 2026-12-13，仍在活跃迭代。
2. [PR #1975](https://github.com/anthropics/skills/pull/1975) `fix(pptx)` — 拒绝 `--cols < 1`，argparse 前置报错；Fixes #1809，小范围低风险。
3. [PR #2215](https://github.com/anthropics/skills/pull/2215) `fix(slack-gif-creator)` — `add_frame` 将 ndarray 帧转 RGB；Fixes #1886，更新至 2026-12-19，浅层修复。
4. [PR #2212](https://github.com/anthropics/skills/pull/2212) / [#2214](https://github.com/anthropics/skills/pull/2214) / [#2211](https://github.com/anthropics/skills/pull/2211) — 同一作者（AdityaxDeore）批量提交的 pdf、web-artifacts-builder、mcp-builder 修复，均指向已有 issue。
5. [PR #1730](https://github.com/anthropics/skills/pull/1730) `fix(academy-guide)` — 替换 2 个 404 文档链接（已 curl 验证 200），更新至 2026-12-02。
6. [PR #1792](https://github.com/anthropics/skills/pull/1792) `fix(docx)` — LibreOffice 超时改为报错并校验输出无 `w:ins`/`w:del` 修订标记。
7. [PR #1681](https://github.com/anthropics/skills/pull/1681) `fix(skill-creator)` — 支持 `package_skill.py` 直接执行，更新至 2026-11-19。
8. [PR #1997](https://github.com/anthropics/skills/pull/1997) `fix(skill-creator)` — 正确解析 YAML frontmatter 标量，影响评测与 description 优化链路。

> 说明：以上均基于所提供的 PR 元数据与摘要，不含合并状态推断；仓库中无 merged 记录可供参考。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求不是"更多 Skill"，而是让已有 Skill 可靠可用：修复 skill-creator 评测工具链的误报与跨平台失效、守住命名空间/安全/上下文预算三类信任边界，并建立 Skill 的共享分发与触发一致性机制。**

---

# Claude Code 社区动态日报 · 2026-12-20

> 数据来源：github.com/anthropics/claude-code（过去 24 小时更新）

## 1. 今日速览

今日无新版本发布，也无 PR 更新，社区动态全部集中在 Issues 侧：过去 24 小时更新 50 条，其中**用量限制/计费异常**议题（#116550、#116200、#118329）持续升温并形成跨周集群；同时，**安全策略误封**（naver.com、Amazon 站点）与**权限/凭据处理**问题（#78160、#113150）保持高讨论度。今日多条长期 Issue 被关闭，且多带 `stale` / `invalid` 标签，显示维护方正批量清理积压。

## 2. 版本发布

过去 24 小时无新 Release，本节省略。

## 3. 社区热点 Issues

| # | 标题 | 状态 | 评论 / 👍 | 关注理由 |
|---|---|---|---|---|
| [#69044](https://github.com/anthropics/claude-code/issues/69044) | 用户反馈：数月日常使用中反复出现的错误汇总 | OPEN · bug/model | 197 / 0 | 今日评论量最高。作者（德语母语）系统记录了 6 月以来的重复性故障模式，已成为社区长期追踪的"总台账"，反映大量未定位的稳定性问题。 |
| [#89673](https://github.com/anthropics/claude-code/issues/89673) | 桌面端：Enter 换行、Ctrl+Enter 提交 | CLOSED · 144👍 | 43 / 144 | 今日点赞最高且已关闭。桌面端 composer 键盘行为长期违背开发者肌肉记忆（Enter 强制发送），关闭信号值得关注其最终方案。 |
| [#116550](https://github.com/anthropics/claude-code/issues/116550) | \$200 订阅用量额度异常快速消耗 | OPEN · bug/cost | 31 / 10 | 跨 Windows/macOS 的计费类 bug，12 月 12 日提交即获 31 条评论，用户明确要求调查，属付费用户直接影响面。 |
| [#116200](https://github.com/anthropics/claude-code/issues/116200) | 自 12 月 10 日起，并行 agent + subagent 下额度消耗明显加快 | OPEN · bug/cost | 23 / 4 | 与 #116550 同一时间窗口，指向 subagent/并行编排的计量口径变化，是判断"是否回归"的关键样本。 |
| [#78160](https://github.com/anthropics/claude-code/issues/78160) | 硬性禁止输入密码，破坏本地开发/测试工作流 | OPEN · enhancement/security/permissions | 28 / 39 | 请求"权限门控的自有环境密码输入"。点赞与评论双高，属安全策略与真实测试自动化之间的正面冲突。 |
| [#95539](https://github.com/anthropics/claude-code/issues/95539) | naver.com 全域被默认安全策略拦截（误报） | OPEN · has repro/security/desktop | 22 / 26 | 带复现步骤的国家级域名误拦截：韩国主门户被挡，而 daum.net / tistory.com 正常，安全性过滤名单粒度问题。 |
| [#103832](https://github.com/anthropics/claude-code/issues/103832) | 桌面端 Bypass 模式下仍需二次确认 `start_session` | OPEN · regression/permissions | 21 / 27 | 明确的回归：Bypass 权限模式下自主动作仍需两次批准，直接损害自动化会话编排能力。 |
| [#114337](https://github.com/anthropics/claude-code/issues/114337) | Claude in Chrome 拦截 Amazon 站点是否为预期行为 | OPEN · duplicate/chrome | 13 / 31 | 与 #95539 同类的"安全策略误封 + 缺少文档"组合，作者列出 #114312/#114273/#114318 等多份重复报告，点赞较高说明影响面广。 |
| [#113150](https://github.com/anthropics/claude-code/issues/113150) | "Yes, and don't ask again"把凭据**明文**写入 `permissions.allow` | OPEN · security/permissions | 4 / 0 | 评论不多但性质严重：作者以车队数据称 119 条含密规则中 115 条为明文，且指出 #5544 相同症状被 inactivity bot 关闭并锁定。 |
| [#118329](https://github.com/anthropics/claude-code/issues/118329) | Ultra 套餐周用量异常高于 Max，疑似计量回归 | OPEN · regression/cost | 7 / 2 | 12 月 18 日新建的第三份用量类报告，与 #116550/#116200 共同构成"12 月计量回归"判断链。 |

补充值得一瞥的已关闭项：[#91209](https://github.com/anthropics/claude-code/issues/91209)（`cyber` 安全误报导致整段会话被钉死在 Opus 4.8，为 #87837 提供了完整复现链路）、[#91158](https://github.com/anthropics/claude-code/issues/91158)（macOS 上 refresh token 明文落盘 + Keychain 条目无界累积）。

## 4. 重要 PR 进展

过去 24 小时仓库无 PR 更新（共 0 条），本节无可汇报内容。

## 5. 功能需求趋势

从本次 50 条 Issues 的标签与主题看，社区关注方向集中在六条线：

1. **成本与用量计量透明化**（`area:cost`）：#116550、#116200、#118329 三份独立报告均指向 12 月的额度消耗异常，涉及并行 agents/subagents 场景，是当前最集中的问题域。
2. **安全过滤与权限控制的双向拉扯**（`area:security`、`area:permissions`）：一边是 #95539 / #114337 的站点误拦截，一边是 #78160 的"禁止输入密码导致测试无法自动化"；共同诉求是**可配置、可豁免、有文档**。
3. **凭据与权限存储安全**：#113150（明文写入 permissions.allow）、#91158（明文 refresh token、Keychain 累积）——社区审计化倾向明显，报告开始附"车队数据"和复现路径。
4. **多 Agent / 并行会话编排**：#84323（65 个 subagent、11 个工作流舰队、约 11.6M subagent tokens，建议加入令牌上限预警与优雅降级）、#90084（会话唯一 ID 与跨会话引用）——诉求从"能跑"转向"可观测、可协调"。
5. **桌面端交互与键盘语义**：#89673（144👍 已关闭）显示 composer 键位是用户投票最集中的单一交互诉求；#103832 反映桌面端 MCP 会话启动的审批流程与 Bypass 语义不一致。
6. **连接器（MCP）行为细化**：#100177 要求 Gmail `forward` 支持生成草稿而非直接发送，即把"发送权交回人类"，属安全的默认行为取向。

## 6. 开发者关注点

- **用量额度是首要痛点**：三份 issue 在两周内互相印证，且用户明确区分"工作量未变"（#116200）、"时间自 12 月 10 日起"（#116200）、"Ultra 高于 Max"（#118329），指向需要官方给出计量口径说明与回归结论。
- **安全策略过于"一刀切"且不可见**：国家级门户（naver.com）与电商/自出版站点（amazon.com、kdp.amazon.com）被拦却无白名单或说明文档，用户只能靠交叉引用重复报告施压。
- **安全策略与自动化测试需求冲突**：禁止向登录表单键入密码在真实 QA/端到端测试中几乎不可行，社区提出"权限门控 opt-in"作为折中方案。
- **凭据明文落盘仍是未解法**：#113150 与 #91158 分别指向 `permissions.allow` 和 `~/.claude/.credentials.json` / Keychain，风险与合规影响高于其讨论热度。
- **维护流程的噪音**：多条陈旧 issue 以 `stale` / `invalid` 关闭，甚至被 inactivity bot 关闭并锁定（如 #113150 提及的 #5544），削弱了有效 bug 报告的可追踪性，成为开发者对流程本身的主要抱怨。
- **多 agent 大规模负载缺乏护栏**：#84323 现场报告中单日 3 次会话限额触发，呼吁令牌预算预警与降级机制；#90084 呼吁会话可寻址，二者共同指向"并行编排缺观测面"。
- **桌面端审批语义需与权限模式对齐**：#103832 的 Bypass 双确认与 #89673 的键位问题说明桌面端在细节打磨上仍有欠账。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-20

## 今日速览

今日没有新版本发布，但社区讨论的重点有明显的倾向：**配额与用量限制问题持续升温**，按评论数和点赞数看，排名前 10 的 Issue 中有多起涉及 GPT-6.3 Astra 用量、闲置扣额与套餐降级；同时 **Windows 桌面端 Skydive 启动失败**出现多个独立报告；**subagent 与 Dots 相关模型可用性**也出现功能回归。PR 方面以自动化（copyberry[bot]）合入为主，集中修复 TUI、app-server 的渲染与上下文注入问题，大多是稳定性与交互细节优化。

---

## 社区热点 Issues

1. **[#58530](https://github.com/openai/codex/issues/58530) — 2026年12月用量限制：为 Plus 保留 ChatGPT High 与 Codex/Work 访问权限**（254 评论 / 👍255，今日热度最高）
   该 Issue 已持续两个月，持续跟进，讨论如何在收紧配额的同时保障 Plus 用户体验。它是当前社区配额议题的核心讨论帖，可以从中了解官方对用量策略的态度。

2. **[#68860](https://github.com/openai/codex/issues/68860) — [Dots] GPT-6.3 Astra 已列出但原生 cloud subagent 启动被拒**（50 评论 / 👍27）
   模型选择器中可选，但实际运行时报 “not supported when using Codex...”，这是典型的能力声明与实际执行不一致问题，直接影响 subagent 工作流。

3. **[#69290](https://github.com/openai/codex/issues/69290) — [Windows] Store 包位于第二块磁盘时 Skydive 报 “Unexpected Skydive process”**（44 评论 / 👍18）
   同一类 Skydive 启动失败今日出现多例（另见 #69338、#69304），说明这是 Windows 分支的集中回归，可能与该功能的安装路径或进程识别逻辑有关。

4. **[#46182](https://github.com/openai/codex/issues/46182) — 桌面端已归档的 Codex cloud 任务没有 Delete 操作**（42 评论 / 👍27）
   只能取消归档、无法永久删除，这是长期未解决的数据管理功能缺口，点赞数反映需求认可度高。

5. **[#61769](https://github.com/openai/codex/issues/61769) — [Windows] 提权沙箱出现 “ready” 但 runner alias 缺失、托管账户停在 Staged**（41 评论）
   该 Issue 涉及沙箱与 app-server 的状态机问题，会直接削弱 Windows 上 Agent 执行命令的可靠性。

6. **[#13270](https://github.com/openai/codex/issues/13270) — `invalid_request_error`: `input[15].arguments` 字符串过长**（22 评论）
   该问题从 3 月持续至今仍未关闭，参数超长触发请求失败，对长工具调用的 Agent 场景会造成较高阻碍。

7. **[#68580](https://github.com/openai/codex/issues/68580) — [Windows + Web] 已有项目被锁在 GPT-6.2 Sol Instant，更高 effort 不可选**（18 评论 / 👍15）
   模型或推理强度被固定在低档，影响日常重度项目，且跨 Windows 桌面端与网页端复现。

8. **[#68496](https://github.com/openai/codex/issues/68496) — Chat/Work 合并后 GPT-6.3 Astra 宣称的 3× 用量疑似回退**（7 评论 / 👍15）
   Pro 用户报告未使用 Chat 的情况下 Codex 可用额度大幅下降，订阅权益迁移问题是当前最敏感的争议点之一。

9. **[#69123](https://github.com/openai/codex/issues/69123) — 5x 套餐静默将 gpt-6.3/6.2-astra 降级到 gpt-5.6-luna 但仍按 5x 扣配额**（6 评论 / 👍8）
   标题情绪强烈，但核心诉求明确：模型降级需要可感知、可解释，并且不应按原档计费。

10. **[#69281](https://github.com/openai/codex/issues/69281) — [Plus][Windows] 闲置状态配额从 53% 掉到 0%，45.7% 显示为 Unknown**（6 评论）
    该 Issue 与 OpenAI Support Case #20861335 关联，自 11 月起反复出现；属于扣费统计异常，正在与上面的 Astra 配额问题叠加，形成集中风险。

> 其他值得留意的变化：[#31258](https://github.com/openai/codex/issues/31258)（macOS 拖出生成图片导致崩溃）与 [#37311](https://github.com/openai/codex/issues/37311)（macOS 应用闲置时泄漏僵尸子进程）今日均已 **CLOSED**；[#63859](https://github.com/openai/codex/issues/63859)（Google Play Plus 升级 Pro 报 Unsupported subscription processor）仍未解决。

---

## 重要 PR 进展

今日合入的 PR 主要来自 copyberry[bot]，集中修复 **TUI 渲染统计** 与 **上下文注入**：

1. **[#69499](https://github.com/openai/codex/pull/69499) — 上报 patch 变更时保留执行环境**：当 patch 在其他机器或子目录上执行时，避免预览到错误文件。
2. **[#69505](https://github.com/openai/codex/pull/69505) — 标记被查看/生成图片所属的环境**：区分本地与远程执行器的同路径图片，防止 TUI 预览错图。
3. **[#69503](https://github.com/openai/codex/pull/69503) — 线程回退时保留可见轮次元数据**：修复因序号复用导致的元数据错配。
4. **[#69562](https://github.com/openai/codex/pull/69562) — 在 TUI 缓存 agent 消息前丢弃 UI patch**：修复 replay buffer 只计文本字节、可能绕过内存上限的问题。
5. **[#69546](https://github.com/openai/codex/pull/69546) — agent 消息完成时再运行步骤渲染器**：避免先前暴露原始标记（含恢复模态时）。
6. **[#69540](https://github.com/openai/codex/pull/69540) — TUI 悬停时预览链接目标**：解决“Guide”类标签隐藏 URL/文件位置/线程目标的问题。
7. **[#69577](https://github.com/openai/codex/pull/69577) — 在 rollouts 中搜索已渲染的 assistant Markdown**：为 `ItemCompleted` 事件保存的 Markdown 建立索引，使用户能找回助手消息里的 URL；历史条目跳过并标 `content_format`。
8. **[#69530](https://github.com/openai/codex/pull/69530) — 允许模型在一轮内按 key 拉取延迟上下文**（`additional_context_getter`）：可将 `agent.deferred_world_state_keys` 列出，按需取用。
9. **[#69573](https://github.com/openai/codex/pull/69573) — 由模型选择要提前注入的附加上下文字段**：通过 `injected_additional_context_keys` 控制，其余字段按需获取；这是上下文字段加载策略的一次调整。
10. **[#69534](https://github.com/openai/codex/pull/69577)/[#69525](https://github.com/openai/codex/pull/69525)/[#69508](https://github.com/openai/codex/pull/69508) — app-server 消息协议扩展**：新增 `intelligent_ui`、`delta_encoded` 等可选字段（默认 `None` 且 Serde 跳过，保持兼容）；标注渲染格式标签，使 app server 即使漏掉消息起始事件也能识别；新增 `intelligent_ui_instructions` 模型目录字段，并容忍畸形指令。

长期挂起的还有 **[#31823](https://github.com/openai/codex/pull/31823)**（core：覆盖远程 Guardian allow/deny 路径的测试，基于 #31458）与 **[#69475](https://github.com/openai/codex/pull/69475)**（完整 MCP server 状态请求复用已有 thread 连接，避免重复启动 stdio 进程）。

---

## 功能需求趋势

- **配额与订阅权益一致性**（最热）：包括用量限制政策、Chat/Work 合并后的额度迁移、模型降级透明度、闲置扣额统计 —— #58530、#68496、#69123、#69281。
- **Windows 桌面端稳定性**：Skydive 启动链路（#69290、#69338、#69304）、沙箱状态机（#61769）、Windows MXC 本地 MCP stdio 打开管道时报 Win32 error 5（#64173）。
- **新模型与 subagent 支持**：GPT-6.3 Astra 在原生 subagent 中被拒（#68860）；ChatGPT Projects 模型或推理强度被固定（#68580）。
- **桌面端会话与数据管理**：归档任务删除（#46182）、语音模式后助手回复缺失（#43267）、线程回退时元数据与历史（PR 中大量出现）。
- **工具调用稳健性**：超长 arguments 参数限制（#13270）、Linux 上运行时线程回收会终止正在运行的沙箱命令（#46702）。
- **语音与 Dots 交互**：交接后 Dot 语音仍继续响应（#66050）。
- **上下文与渲染管线**（PR 侧）：延迟上下文按需拉取、UI 渲染格式标记、链接预览、跨环境图片归属——可见官方正在为更复杂的 Agent 上下文管理打基础。

---

## 开发者关注点

- **额度与计费的可观测性不足**是当前最普遍的抱怨：开发者需要“为什么被降级、为什么被扣”的可解释信息，而不是静默变更；这一方向也是 5x 订阅问题与 #68496 的共同诉求。
- **Windows 是当前最集中的问题平台**：Skydive 在一天内出现三种不同失败模式；另有沙箱、MCP 管道、额度计费的 Windows 专属问题，建议 Windows 用户优先升级版本，并留意官方回归修复。
- **模型目录与实际执行能力之间的信息不一致**会浪费排错时间：GPT-6.3 Astra 一类问题在模型选择器中出现，但运行时被拒。
- **长期未解决的技术问题会拖慢生产使用**：#13270（参数超长报错）已从 3 月持续至今，#46702（Linux 上运行期线程回收会终止正在运行的沙箱命令）自 9 月持续至今。
- **PR 层面正在修复“静默错误”**：预览错文件、错图、误用序号复用元数据、缓冲区统计漏洞，都是容易误导用户的隐性缺陷，近期修复密度值得关注。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-20

> 数据来源：github.com/google-gemini/gemini-cli

---

## 1. 今日速览

今天没有新版本发布，社区活动几乎全部集中在修复类 PR 上，其中 mydd7 单人提交并处理了多起 CLI/SDK 边界修复。Issues 侧 50 条热更新中绝大多数为 `area/agent` 相关的 subagent 与路由议题长期未闭环，P1 缺陷（MAX_TURNS 误报成功、Wayland 下浏览器子代理失败、输出 hook 崩溃）仍在反复重测。整体信号是：Agent 可靠性与沙箱/权限边界，已成为当前社区最集中投入的方向。

---

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues（Top 10）

**1. #22323 [P1] Subagent 达到 MAX_TURNS 后仍报告 GOAL 成功，掩盖了中断**
https://github.com/google-gemini/gemini-cli/issues/22323
`codebase_investigator` 在未做任何分析就触发最大轮次上限时，仍返回 `status: "success"` 与 `Termination Reason: "GOAL"`。这是最受关注的缺陷（14 评论、2 👍），也已标记 `status/need-retesting`。该问题直接导致 Agent 失败对上层不可观测，属于可靠性基础设施级问题。

**2. #21805 [P2] 更可配置的数值路由（routing）**
https://github.com/google-gemini/gemini-cli/issues/21805
本日评论数最多的 Issue（19 条）。诉求是按数值阈值把请求分发到不同模型（如 `<10 -> local gemma`、`<30 -> ...`），并带 `help wanted`。反映社区希望把模型选择策略交给用户配置，而不是固定在内部逻辑中。

**3. #19873 [P2] 用零依赖 OS 沙箱 + 执行后意图路由，释放模型的 bash 亲和性**
https://github.com/google-gemini/gemini-cli/issues/19873
论点很明确：Gemini 3 模型被训练成“原生 bash 用户”，会串联 `grep/cat/sed/awk`；要充分利用这一点，需要提供沙箱而不是限制工具。这是 agent 工具边界设计的代表性主张，评论 9 条、`effort/large`。

**4. #22232 [P3] browser_agent 韧性增强：自动会话接管与锁恢复**
https://github.com/google-gemini/gemini-cli/issues/22232
`BrowserManager.ts` 在持久化 profile 被锁时采用“fail-fast”策略，直接失败。社区要求自动接管会话并恢复锁（8 评论）。与实际用户体验直接相关——持久会话是常见用法。

**5. #22745 [P2] 评估 AST 感知的读文件、搜索与代码库映射价值**
https://github.com/google-gemini/gemini-cli/issues/22745
EPIC 级议题：AST 感知工具可一次调用精准读出方法边界，减少 turn 数。代表了“用更少轮次换更高准确度”的优化路线，是当前 agent 效率方向的主要探索（7 评论）。

**6. #21968 [P2] Gemini 不会主动使用 skills 和 sub-agent**
https://github.com/google-gemini/gemini-cli/issues/21968
用户反馈：除非显式指令，模型几乎不会自行调用自定义 skills/sub-agents，即使任务高度相关。这是 skill、subagent 生态能否被真正用起来的关键问题，也标记 `need-retesting`。

**7. #21983 [P1] wayland 环境下 browser 子代理失败**
https://github.com/google-gemini/gemini-cli/issues/21983
Linux Wayland 桌面上 browser subagent 直接失败。属于平台兼容性 P1，长期未闭环（5 评论、`need-retesting`），提示浏览器子代理的跨平台验证不足。

**8. #23571 [P2] 模型频繁在随机位置创建临时脚本**
https://github.com/google-gemini/gemini-cli/issues/23571
在限制 shell 执行后，模型倾向于在各个目录生成多个编辑脚本，导致清理工作区、做干净 commit 的开销很大。这是“能力受限后行为外溢”的典型案例，影响日常工程体验。

**9. #22672 [P2] Agent 应阻止或劝阻破坏性行为**
https://github.com/google-gemini/gemini-cli/issues/22672
模型在复杂 git 操作中会使用 `git reset`、`--force` 等命令，即使存在更安全的替代方案；维护 DB 等资源时也有类似问题。直接关系生产环境安全，值得优先排期。

**10. #24246 [P2] 工具数超过 128 时触发 400 错误**
https://github.com/google-gemini/gemini-cli/issues/24246
标题写 `> 128 tools`，正文写“超过 400 个工具”时报 400。期望是 agent 能更聪明地限定可用工具范围。当前标记 `need-information`，但触及工具规模上限这一 MCP 生态扩张后的必答题。

> 补充值得留意：#22186 [P1] `get-shit-done` 输出 hook 在收尾打印总结时导致进程崩溃；#22465 [P2] 创建 vite 应用时卡在交互式 prompt（提议补行为 eval）；#19561 [P3] “Tactful Extraction” 以降低上下文读取带来的 token 膨胀（基线约 36.6k tokens/turn，大文件读取曾观测到 +15k/turn）。

---

## 4. 重要 PR 进展（Top 10）

**1. #30971 [CLOSED] fix(sdk)：按会话工作目录解析 agent 文件系统路径**
https://github.com/google-gemini/gemini-cli/pull/30971
`SdkAgentFilesystem` 把调用方路径原样传给 `validatePathAccess` 和 `fs.readFile/fs.writeFile`：策略校验按会话工作区解析相对路径，实际 IO 却按另一基准解析，存在策略与实际访问不一致的风险。已关闭，`status/need-issue`。

**2. #30969 [CLOSED] fix(core)：生成参数匹配模式需对齐 `stableStringify` 输出**
https://github.com/google-gemini/gemini-cli/pull/30969
`buildParamArgsPattern` 用于把工具审批收窄到单个参数值（如“总是允许读某文件”），但错误地用 `\\0` 包裹转义 JSON，与实际序列化结果不匹配。影响授权策略的精确性。

**3. #30952 [OPEN] fix(cli)：保留 `mcp add -e` 条目的完整值**
https://github.com/google-gemini/gemini-cli/pull/30952
`-e TOKEN=abc=def==` 会被截断为 `TOKEN=abc`，`-e EMPTY=` 则什么都不存，且两种情况都打印 `added` 并返回 0。base64 token、连接串类密钥会静默损坏，属于隐蔽但高频的配置缺陷。

**4. #30967 [OPEN][P3][size/xl][help wanted] feat(core)：让 shell 命令替换可配置**
https://github.com/google-gemini/gemini-cli/pull/30967
新增 `security.allowCommandSubstitution`（默认 false），允许用户对已由策略放行的命令一次性开启 `$()`/反引号，而不必逐次批准。安全与易用性之间的折中方案，是今日唯一较大的新特性类 PR。

**5. #30956 [OPEN] fix(core)：将 MCP `resource_link` 块包入 untrusted_context**
https://github.com/google-gemini/gemini-cli/pull/30956
`transformResourceLinkBlock` 此前未对 `resource_link` 内容施加 untrusted 边界，而 `text` 已有。补齐 MCP 外部内容注入防护的一致性。

**6. #30970 [OPEN] fix(cli)：终端 setup 的 keybindings 支持 JSONC**
https://github.com/google-gemini/gemini-cli/pull/30970
`/terminal-setup` 此前只剥离整行 `//` 注释，遇到行内注释和尾逗号就报 `invalid JSON`，导致合法的 VS Code `keybindings.json` 被拒。降低了上手时的配置摩擦。

**7. #30972 [CLOSED] fix(cli)：`--delete-session` 只在整数时按序号解析**
https://github.com/google-gemini/gemini-cli/pull/30972
非 session id 时回退 `parseInt()`，导致 `3f9a1c2e-...` 被截断成 `3` 并删除 session 3——一个 typo 或已删除的 UUID 就可能误删会话。数据安全类修复。

**8. #30751 [OPEN] fix(cli)：窗口标题与确认队列中过滤终端控制序列**
https://github.com/google-gemini/gemini-cli/pull/30751
`computeTerminalTitle()` 在 `ui.dynamicWindowTitle` 为 false 时提前返回，导致控制序列漏过清理。终端注入类问题，`status/pr-nudge-sent`。

**9. #30862 / #30861 [OPEN] fix(cli)/fix(core)：`/clear` 清空终端 scrollback；编辑缩进保留相对 dedent**
https://github.com/google-gemini/gemini-cli/pull/30862
https://github.com/google-gemini/gemini-cli/pull/30861
前者让 `/clear` 真正清除 scrollback（同时保持 `refreshStatic`、resize、主题刷新与 `Ctrl+L` 的 viewport-only 行为）；后者在 `applyIndentation` 走 flexible/regex/fuzzy 非精确匹配时保留相对 dedent。都属于日常高频交互体验修复。

**10. #30645 [CLOSED] fix(cli)：settings.json 中 null 或非对象的 schema 段保留默认值**
https://github.com/google-gemini/gemini-cli/pull/30645
`advanced: null`、`hooksConfig: null`、`security.auth: null` 等会导致启动时 `TypeError` 崩溃。启动路径的健壮性修复。
另附：#30638 [CLOSED] 为 `web_fetch` 增加 120 秒总超时并在中止时立即停止 fallback；#30964 [OPEN] 用单遍扫描替换两遍 `%VAR%` + `dotenv-expand`，避免含 `$` 的主机环境值（密码、数据库 URL）被误展开；#30955 [OPEN] 修复 `LLMJudge` 判定解析中的否定/冲突后缀误分类与错误被判为 NO 的问题。

---

## 5. 功能需求趋势

从今日 Issues 看，需求集中在以下方向：

1. **Agent 可靠性与可观测性**：subagent 成功/失败语义（#22323）、subagent 轨迹经 `/chat share` 暴露（#22598）、subagent 评测策略（#22601）。社区希望 subagent 行为可见、可评、可验证。
2. **Skeleton 化的工具与权限边界**：零依赖 OS 沙箱（#19873）、命令替换开关（PR #30967）、破坏性命令劝阻（#22672）、MCP 内容 untrusted 封装（PR #30956）。
3. **模型路由与模型选择可控化**：数值路由阈值配置（#21805），希望把“哪类工作交给哪个模型”变成用户策略。
4. **上下文与轮次效率**：AST 感知读文件/搜索/映射（#22745、#22746）、token-frugal 精确读取（#19561），共同指向降低每轮上下文开销与工具调用轮次。
5. **浏览器子代理的工程成熟度**：会话接管与锁恢复（#22232）、Wayland 兼容（#21983）。
6. **Subagent 生态建设**：仓库内示例化 subagents（#18283）、`codebase_investigator` 改进与可能改名（#18282）、本地 subagent sprint 计划（#20195）、用原生文件工具维护任务追踪（#21000）。
7. **工具规模与 MCP 扩散的下游约束**：#24246 的工具数量触发 400 错误，提示工具注册规模需要策略化裁剪。

---

## 6. 开发者关注点

- **静默失败与错误语义失真最伤信任**：MAX_TURNS 报成功（#22323）、`mcp add -e` 截断值却返回 0 并打印 `added`（PR #30952）、`--delete-session` 截断 UUID 误删会话（PR #30972）、工具数超限报 400（#24246）——共同特征是“出错但看起来正常”。
- **模型不主动用能力**：skills 与 sub-agents 需显式指令才被调用（#21968）；配合用户反馈的“模型在受限时会退化成到处写临时脚本”（#23571），说明能力开放与行为约束需要一起调。
- **路径解析与权限判定不一致是系统性问题**：SDK 文件系统策略与 IO 使用不同基准（PR #30971）、授权模式生成与实际序列化不匹配（PR #30969）、外部内容缺少 untrusted 包装（PR #30956）。
- **启动与配置健壮性**：settings.json 异常值直接崩溃（PR #30645）、JSONC keybindings 被拒（PR #30970）、含 `$` 的环境变量值被误展开（PR #30964）。
- **全等待议题上需要更多维护者响应**：本日热更新 Issue 几乎全是 `workstream-rollup` + `open`，多条带 `status/need-retesting` 或 `need-information`，说明大量 P1/P2 问题已进入“待验证但未收尾”状态，闭环速度是当前主要瓶颈。
- **上手路径的痛点反复出现**：交互式 prompt 卡死（vite 应用 #22465）、浏览器子代理在特定桌面环境直接失败（#21983），建议补行为 eval 覆盖这些场景。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报 · 2026-12-20

## 1. 今日速览

今日无新版本发布，无 PR 更新；社区动态集中在 13 条更新的 Issue 上。最受关注的是 **1.0.128 引入 Agent Plugins 1.1 严格校验后插件技能加载失败**（#5774，8 个赞、5 条评论），这是典型的上线回归问题。其余新增问题集中在 **后台异步 shell 与后台子代理**：完成通知被延迟、子代理无工具、BYOK 模型 thinking 参数报 400，显示异步执行链路是当前稳定性薄弱点。

## 2. 版本发布

无（过去 24 小时内无新 Release）。

## 3. 社区热点 Issues（10 条）

1. **#5774 [OPEN] 1.0.128 回归：插件技能因 VS Code 文档化 frontmatter 字段加载失败**（5 评论 / 👍8）— [链接](https://github.com/github/copilot-cli/issues/5774)
   1.0.128 新增 Agent Plugins 1.1 与严格技能校验后，使用 `user-invocable`、`argument-hint` 等 VS Code 官方文档字段的 `SKILL.md` 报“unsupported field”。这是今日互动最高的 Issue：CLI 校验规则与 VS Code 侧文档不一致，会直接导致插件生态中的技能无法加载，建议优先关注。

2. **#4838 [OPEN] headless `-p` 模式下 `skill` 工具间歇性报“No model-invocable skills available”**（4 评论）— [链接](https://github.com/github/copilot-cli/issues/4838)
   同一请求的 `<available_skills>` 系统提示块已列出完整技能名与描述，但工具仍解析失败。自 9 月挂起至今仍标记 `more-info-needed`；该问题对 CI/脚本化场景影响大，复现条件间歇性也导致推进缓慢。

3. **#5822 [OPEN] 后台子代理有时无工具可用（`availableToolCount: 0`），仅凭 prompt 作答**（今日新建）— [链接](https://github.com/github/copilot-cli/issues/5822)
   `task` + `mode: "background"` 的首个模型调用未携带自定义代理声明的任何工具，`usage_record` 显示 `/responses` 端点与 0 工具数。静默降级会产出看似正常但缺乏实际执行能力的回答，隐蔽性强。

4. **#5823 [OPEN] 快速异步后台 shell 的完成通知被更慢的并发 shell 阻塞**（今日新建）— [链接](https://github.com/github/copilot-cli/issues/5823)
   两个并发 `mode: "async"` PowerShell 命令时，短任务结束后会话不会唤醒，需等长任务。影响自动化流程的响应时序。

5. **#5820 [OPEN] BYOK thinking-only 模型：后台 shell 结束后启动的回合 thinking 被禁用，返回 400**（0 评论）— [链接](https://github.com/github/copilot-cli/issues/5820)
   使用无法关闭 thinking 的 BYOK 模型（Kimi K3.1 Pro）时，后台 shell 触发的新回合以 thinking disabled 发送，被提供方拒绝。BYOK 用户的自定义模型兼容性问题集中出现。

6. **#5818 [OPEN] 反复权限中断与不支持子代理模型阻碍自主工程执行**（0 评论）— [链接](https://github.com/github/copilot-cli/issues/5818)
   Windows / PowerShell，v1.0.128，Autopilot + Assisted Permissions 下反复打断已授权的本地操作。反映“自主执行/自动批准”体验仍不成熟，是推进全自主工作流的核心阻碍。

7. **#5817 [OPEN] 新进程 `--session-id` 恢复会话时似乎把整个会话重写进 prompt cache**（0 评论）— [链接](https://github.com/github/copilot-cli/issues/5817)
   首次模型请求被认为重放了完整对话。若成立，会显著放大会话恢复的成本与延迟，需后续数据验证。

8. **#5656 [OPEN] Windows 上 `host.publishSession` 元数据与目录一致性冲突**（2 评论 / 👍1）— [链接](https://github.com/github/copilot-cli/issues/5656)
   `workspace.yaml` 的 `cwd` 与 AHP 目录 `working_directory` 不一致时，`/remote on` 对其恢复的会话反复失败。属远程访问功能的平台兼容问题，已存在 17 天。

9. **#5821 [OPEN] 响应被内容过滤拦截，返回空内容但消耗约 700 tokens**（triage:needs-human）— [链接](https://github.com/github/copilot-cli/issues/5821)
   请求已计费但无可用输出，需要人类三分类。反映错误信息与配额消耗问题的处理方式。

10. **#2173 [CLOSED] `--allow-tool 'shell'` 可读取工作目录外的任意文件**（1 评论）— [链接](https://github.com/github/copilot-cli/issues/2173)
    与 `/list-dirs` 限定范围不符，是工具权限边界的长期安全议题，现标记为已关闭。

> 其余同日更新的已关闭 Issue：#4987（粘贴路径被转为文件附件且不可关闭）、#2845（自定义代理下 UI 显示模型与实际加载模型不一致）、#1123（Create 工具未自动创建中间目录）。

## 4. 重要 PR 进展

无（过去 24 小时内无 PR 更新）。

## 5. 功能需求趋势

- **插件与技能生态的规范一致性**：#5774、#4838 表明 Agent Plugins / SKILL.md 的字段校验与加载解析成为社区摩擦焦点，需要与 VS Code 侧文档对齐。
- **后台异步执行可靠性**：#5820、#5822、#5823 三条同一时间窗口的新 Issue，覆盖通知唤醒、工具注入、模型参数传递三个环节，说明 async shell / background sub-agent 是当前质量短板。
- **BYOK 与思考型模型支持**：#5820 反映自定义提供方对 thinking 强制开关的兼容需求。
- **会话恢复与成本控制**：#5817 指向恢复会话时的 prompt cache 复用与 token 成本。
- **权限与自主性**：#5818 指向 Autopilot/权限模型需要更细粒度、更少打断的策略。
- **工具沙箱边界**：#2173 体现文件系统访问范围的可控性诉求。
- **平台兼容性（Windows）**：#5656、#5818、#5823 均为 Windows/PowerShell 环境，Windows 侧重需加强。

## 6. 开发者关注点

- **升级回归风险**：1.0.128 的严格校验破坏了兼容 VS Code 文档字段的既有技能，需回滚或放宽校验并提供迁移说明。
- **静默失败难以定位**：技能“明明列出却说不可用”、子代理“工具数为 0”、过滤拦截“空返回但仍计费”，都应给出明确可诊断的错误与日志。
- **异步执行时序不可预测**：并发后台命令的通知顺序与唤醒时机影响自动化编排，需可观测的完成信号。
- **权限打断与安全边界两手都要**：一方面 `--allow-tool 'shell'` 权限过宽（#2173），另一方面已授权操作又反复被打断（#5818），反映权限粒度设计需要重新平衡。
- **模型显示与实际加载不一致**（#2845）、**BYOK 参数不被尊重**（#5820），削弱了对模型选择的信任。
- **长期未闭环问题**：#4838 自 9 月挂起、缺复现信息，社区希望维护者明确所需信息与排查路径。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-20

---

## 1. 今日速览

今天 OpenCode 连续发布 **v2.6.5 / v2.6.6** 两个版本，核心方向是 **GUI 插件跨服务器隔离** 与 **提示词快捷键可配置**；社区侧几乎被 **Desktop（v2 / Rune 原生渲染器）问题** 占据——插件文件树 404、更新按钮空白页、`<access-index>` 注入输入框等一批 v2.6.x 回归问题当天涌入并部分已被关闭；同时多位维护者（thdxr、Hona）集中提交 wasm 包体积优化与 Rune 版本升级，说明 Web/Desktop 性能仍是主线。

---

## 2. 版本发布

### v2.6.6
- **Web 与远程服务器的 GUI 插件**：实验性 GUI 插件现在可在 OpenCode Web 及 Desktop 的远程服务器场景下工作，按服务器隔离加载，同时宿主服务器的插件保持已加载状态。
  - [#73679](https://github.com/anomalyco/opencode/pull/73679)、[#73713](https://github.com/anomalyco/opencode/pull/73713)

### v2.6.5
- **可配置的 Prompt 快捷键**：在 **Settings › Shortcuts › Prompt** 中可重新绑定全部 5 个发送与换行动作，包括用 `Mod+Enter` 发送、`Enter` 换行。
  - [#73023](https://github.com/anomalyco/opencode/pull/73023)
- **项目侧边栏操作**：新增 Project Sidebar 相关交互（摘要被截断，原文为 “Project Sidebar Actions: Hove…”）。

---

## 3. 社区热点 Issues（10 条）

| # | 议题 | 状态 | 关注度 | 为什么重要 |
|---|---|---|---|---|
| 1 | [桌面/Web：按项目分组侧边栏会话（对标 Codex Projects）](https://github.com/anomalyco/opencode/issues/55446) | OPEN | 62 评论 / 👍57 | 今日社区热度最高。侧边栏目前是扁平会话列表，用户要求按项目路径折叠分组；对标 Codex 的 Projects 视图。 |
| 2 | [删除项目能力（Desktop）](https://github.com/anomalyco/opencode/issues/28030) | CLOSED | 25 评论 / 👍29 | Desktop 至今「无法删除项目」，历时 7 个月的呼声今日关闭，是项目管理的长期缺口。 |
| 3 | [Desktop：恢复按服务器自动分组 + 垂直标签](https://github.com/anomalyco/opencode/issues/72233) | OPEN | 10 评论 / 👍5 | v2 桌面版取消了按 server 自动分组，属于 v2 迁移中的体验回退，与 #55446 一起指向「侧边栏信息架构」重做需求。 |
| 4 | [v2：`opencode models --refresh` 标志被移除但文档仍在宣传](https://github.com/anomalyco/opencode/issues/53682) | OPEN（已复现） | 9 评论 / 👍8 | v2 CLI 与文档不一致，已确认复现，影响依赖该标志的自动化脚本。 |
| 5 | [安全：`/api/model`、`/api/config`、`/api/provider/{id}` 返回解析后的明文凭证](https://github.com/anomalyco/opencode/issues/53465) | OPEN | 7 评论 / 👍3 | `{env:ACME_API_KEY}` 占位符被替换为真实密钥后返回，属于潜在的凭证泄露面，建议优先评估。 |
| 6 | [Desktop 2.6.6（Linux）：插件文件树永不加载，`/api/fs/list` 全部 404](https://github.com/anomalyco/opencode/issues/73984) | OPEN | 6 评论 | 与 v2.6.6 的 GUI 插件新特性直接冲突：插件 `ui.fileTree` 卡在加载占位，无法展开任何目录。 |
| 7 | [Desktop：后台 shell 完成后无法查看输出](https://github.com/anomalyco/opencode/issues/73931) | CLOSED | 6 评论 | 时间线只显示 `>_` 图标，点击无反应，影响后台任务的可观察性。 |
| 8 | [Desktop（Linux）：更新按钮打开空白页，无法通过 UI 升级](https://github.com/anomalyco/opencode/issues/73923) | CLOSED | 6 评论 | 直接阻断 Linux 用户升级路径，属于发布链路级别问题。 |
| 9 | [Desktop（2.6.x）：输入时向消息框注入 `<access-index>` 标签/脚本](https://github.com/anomalyco/opencode/issues/73772) | OPEN | 5 评论 | 更新后新出现，会污染用户输入内容，既是体验 bug 也值得排查来源。 |
| 10 | [Desktop（2.6.6 / Windows 11）：快速移动鼠标与滚动时界面渲染花屏](https://github.com/anomalyco/opencode/issues/73973) | OPEN（triaging） | 4 评论 | Rune 原生渲染器的绘制缺陷，需强制重绘才恢复；涉及文本 shaping/重排线，同日有 Rune 性能升级 PR。 |

**其他值得扫一眼的**：
- [Issue #73854](https://github.com/anomalyco/opencode/issues/73854)（CLOSED）阿拉伯语回复中，以拉丁文字开头的 Markdown 块被渲染为 LTR——Rune 渲染器按块内首个强字符判断基线方向。
- [Issue #73957](https://github.com/anomalyco/opencode/issues/73957)（CLOSED）Web 端每次页面加载会重复下载其他服务器的 GUI 插件文件两次。

---

## 4. 重要 PR 进展（10 条）

1. **[#73988](https://github.com/anomalyco/opencode/pull/73988)** `fix(desktop): import Elevate in split mentions view`（OPEN，thdxr）— 补回 #73967 遗漏的 trait 导入，修复 dev 分支上 wasm web 构建失败。
2. **[#73989](https://github.com/anomalyco/opencode/pull/73989)** `fix(web): import Elevate in mentions split overlay`（CLOSED，Hona）— 修复 release dry-run `50640824389` 中 `build-web` 的 `E0599: no method named elevate` 编译错误（`mentions/split.rs:753`）。
3. **[#73983](https://github.com/anomalyco/opencode/pull/73983)** `chore(desktop): bump rune pin to cf16c6a110`（CLOSED，Hona）— 更新 `anomalyco/rune` 依赖，关联 rune#10694、rune#10707。
4. **[#73975](https://github.com/anomalyco/opencode/pull/73975)** `chore(desktop): bump rune to c9bfa501dd (Wave 17 perf bundle)`（CLOSED，Hona）— 引入 15 个提交，落地完整的重排/文本 shaping/GSUB 性能包（rune#10688、#10690、#10692）。
5. **[#73969](https://github.com/anomalyco/opencode/pull/73969)** `perf(web): code-split composer line comments and quote annotations`（CLOSED，Hona）— 把引用工具栏、浮动引用评论编辑器、行内代码/diff 行评论引擎从首屏 `app_bg.wasm` 中拆出。
6. **[#73967](https://github.com/anomalyco/opencode/pull/73967)** `perf(web): code-split composer mentions out of initial wasm bundle`（CLOSED，Hona）— 将 `@` 提及弹层、排名索引、实时搜索运行时、`/cd` 目录补全、流式目录解码器等移出初始包。
7. **[#73979](https://github.com/anomalyco/opencode/pull/73979)** `fix(desktop): honor Wrap code blocks setting in question dock`（CLOSED，Hona）— 关闭 [#73976](https://github.com/anomalyco/opencode/issues/73976)，让问题对话框内的围栏代码块遵循「折行」设置与逐块开关。
8. **[#73977](https://github.com/anomalyco/opencode/pull/73977)** `fix(core): preserve surviving subagent reports on revert commit`（OPEN）— 修复 #73533：父会话在回退提交时，已完成的背景子代理报告被丢弃。
9. **[#66312](https://github.com/anomalyco/opencode/pull/66312)** `fix(core): keep CRLF bytes when restoring snapshots under core.autocrlf`（OPEN，长期挂起）— 关闭 #66311：快照恢复时 undo 会把 CRLF 变成 LF。
10. **[#73978](https://github.com/anomalyco/opencode/pull/73978)** `fix(desktop): add missing Russian strings for settings, sidebar and built-in plugins`（OPEN，contributor bot）— 关闭 #73965，俄语界面回退英文的本地化补全。

**文档/其他**：[#73982](https://github.com/anomalyco/opencode/pull/73982) 为 Console 文档新增 MiniMax H3 Video / H3 Image 模型条目；[#73966](https://github.com/anomalyco/opencode/pull/73966) 为 1,225 个模型对比页补 `og:image`；[#73981](https://github.com/anomalyco/opencode/pull/73981) 向生态插件目录新增条目。

---

## 5. 功能需求趋势

- **项目/服务器的侧边栏信息架构（最热方向）**：按项目分组会话（#55446，62 评论）、恢复按 server 自动分组 + 垂直标签（#72233）、项目删除与级联删会话（#28030、#73130）。多个独立请求同期活跃，指向 Desktop 会话管理需要一次统一重构。
- **GUI 插件能力的可用性补全**：v2.6.6 才落地跨服务器隔离，社区随即反馈插件文件树 404（#73984）、`session.row` 菜单项只在 Home 列表出现而侧边栏/头部/标签菜单缺失（#73936）、插件文件重复下载（#73957）。插件体系的注册入口一致性是下一阶段重点。
- **Desktop 长期功能请求**：非活跃会话下的文件树/预览面板（[#60379](https://github.com/anomalyco/opencode/issues/60379)）、语音通话的 delegator 模型与推理强度可配置（[#64295](https://github.com/anomalyco/opencode/issues/64295)）。
- **性能与渲染质量**：大量 PR 集中在 wasm 首屏包体积裁剪与 Rune 文本 shaping/重排；同时 #73973（Windows 花屏）、#73675（字体模糊）、#73854（RTL 方向）显示原生渲染器仍在稳定性打磨期。
- **模型与账号后台**：OpenCode Go 模型开关在翻页时被重置回第 1 页（[#73775](https://github.com/anomalyco/opencode/issues/73775)）；模型对比页缺少社交预览图。

---

## 6. 开发者关注点

1. **v2 是回归集中区**：今日 20 条高评论 Issue 中绝大多数带 `version/v2` 与 `area/desktop` 标签，Windows/Linux 平台问题最密集。升级到 2.6.x 的 Desktop 用户应留意更新链路（#73923 空白页）与输入框污染（#73772）。
2. **安全优先项**：`/api/model`、`/api/config`、`/api/provider/{id}` 返回已解析的环境变量明文凭证（#53465），对暴露 Web API 的自建服务器尤其敏感。
3. **CLI / 文档漂移**：`opencode models --refresh` 在官方文档中仍被推荐但 v2 已移除（#53682），影响脚本化工作流，建议以兼容标志或文档更正处理。
4. **后台任务可观察性不足**：后台 shell 完成后输出无法打开（#73931）、子代理报告在回退时丢失（#73977），是自动化长任务场景的连续痛点。
5. **跨平台一致性**：Linux 更新、Linux 插件文件系统 API、Windows 渲染与字体问题同时出现，说明桌面壳层在不同平台仍需分头验证。
6. **构建稳定性事件**：`Elevate` trait 导入缺失导致 wasm web 构建与 release dry-run 失败，并被两个 PR 快速修复（#73988 / #73989），提示 code-split 重构期间需要更严格的编译门禁。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-20）

> 数据来源：github.com/badlogic/pi-mono（Issues 过去 24 小时更新 22 条，PR 更新 31 条；本日无新 Release）

## 1. 今日速览

今日社区以**网络与 compaction 稳定性问题的收尾**为主：长期悬而未决的「compaction 摘要持续膨胀」和「同一消息内 bash/read 并发导致读文件过早」两条高评论 issue 仍在推进中（前者的 bug 仍为 OPEN，后者标记 inprogress）。同时，PR 侧出现两条里程碑级的重构——p4 正式更名为 pi（PR #12925）以及配置文件迁移至 XDG 目录（PR #12895）——另有大量 pi-roam 的 Cmd+K 命令补齐与 UI 修复批量合并。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **[#12242] [OPEN][bug] Compaction 摘要每次更新都会膨胀（九次压缩后从 17k 涨到 164k 字符）**
   本日评论最多（11 条）。长会话中 compaction 摘要从 17k 膨胀至 164k 字符，第九次压缩耗时 588 秒、输出 75k token；另一台机器五次压缩后达到 88k。属于直接影响长会话可用性与成本的核心缺陷。
   https://github.com/earendil-works/pi/issues/12242

2. **[#11950] [OPEN][bug, inprogress] 同一消息内的工具调用与 bash 并发执行，导致 read 抢在命令完成前运行**
   8 条评论，已被标记为处理中。模型在同一条 assistant 消息里发送 bash 和 read 时，两者同时启动，read 会读到尚未写完的构建日志或输出图片而报错。这是工具调度顺序性的基础问题。
   https://github.com/earendil-works/pi/issues/11950

3. **[#13190] [CLOSED][bug] MCP 服务器在首次请求后连接时，第一条 follow-up 出现完整 prompt cache miss**
   2 条评论、1 个 👍。问题在 MCP 异步启动并接入后触发，对依赖提示缓存的长会话成本影响明显。
   https://github.com/earendil-works/pi/issues/13190

4. **[#13413] [CLOSED] MCP 连接元数据可在无工具 schema 变更的情况下使 prompt-cache 前缀失效**
   与上条同源，涉及 `@earendil-works/pi-coding-agent` 1.10.0 + 间接/codemode 暴露方式的 MCP 服务器与支持 mid-conversation 的 provider 路由。反映 MCP 与缓存策略耦合是当前薄弱环节。
   https://github.com/earendil-works/pi/issues/13413

5. **[#13408] [CLOSED][bug] ENOSPC 写入撕断会话记录后，resume 丢失全部内置工具**
   磁盘写满导致的半截会话行会让恢复后内置工具全数消失，属于数据完整性/容错问题，对长期使用本地存储的用户风险较高。
   https://github.com/earendil-works/pi/issues/13408

6. **[#13406] [CLOSED][bug] pi-durable：调用结束时，待处理进度快照中的工具参数消失**
   进度快照对已带 `{"path":"src/a.ts"}` 参数的 write 调用显示 `{}`，或保留过期的 `src/` 前缀，直接影响读取快照的 UI 展示。
   https://github.com/earendil-works/pi/issues/13406

7. **[#13131] [CLOSED] 当空白 oldText 不存在时，edit 会在文件开头插入文本**
   `edit` 要求替换三个空格但文件中没有空格，仍报告 “Successfully replaced 1 block(s)” 并把 `"a\n"` 改成 `"Xa\n"`；根因在 `normalizeForFuzzyMa...` 的模糊匹配回退。属于会静默破坏文件的编辑正确性问题。
   https://github.com/earendil-works/pi/issues/13131

8. **[#13416] [CLOSED][bug] codemode：MCP 工具返回 isError: true 且带 structuredContent 时静默 resolve，脚本输出隐藏嵌套错误**
   定位到 `dist/extensions/codemode/execute.js:446-454`，`toScriptValue()` 先返回 `result.structuredContent` 再检查 `outcome.isError`，导致错误被吞。
   https://github.com/earendil-works/pi/issues/13416

9. **[#13409] [CLOSED] Moonshot openai-completions：长缓存保留发送 `prompt_cache_retention:"24h"` 而非 Moonshot 的 prompt_cache_options ttl**
   `openai-completions` 路径从不发送 Moonshot 的 `prompt_cache_options`，导致缓存 TTL 恒为默认 5 分钟，`cacheRetention: "long"` 配置实际失效。第三方 provider 适配的细节缺陷。
   https://github.com/earendil-works/pi/issues/13409

10. **[#13400] [CLOSED] Responses 终端事件 status:"failed" 时保留 `response.error`**
    `pi-ai` 将 `response.status: "failed"` 映射为 `stopReason: "error"` 时应保留 `response.error` 的 code 与 message；`response.failed` 处理器已能做到。属于错误可观测性改进。
    https://github.com/earendil-works/pi/issues/13400

> 其他值得关注：#13415（超大 Mermaid 图应自适应排版而非回退显示源码）、#13404（Code Mode 暴露剩余 store 容量，九个受影响会话）、#13403（允许嵌入应用提供按 Harness 的 token 估算器，利于中日韩文本压缩）、#13411（WSL 下 Ctrl+V 文本剪贴板需等待 1.1–2.2 秒 PowerShell 图片探测）、#13410（ChatGPT OAuth 登录后模型列表包含 Codex 目录不可用的模型，首请求即 400）。

## 4. 重要 PR 进展（10 条）

1.**[#12925] feat(p4,chord,durable): p4 更名为 pi，pi core 取得 pi 命名权**
   p4 自身命名从 `p4.` 迁至 `pi.`：内置插件（`plugin("pi.notes")`）、kinds、interfaces、views、routes、stores、registries 及工具名（`pi__notes__notes__add` 等）。本日最具影响面的变更，涉及跨模块命名空间整体调整。
   https://github.com/earendil-works/pi/pull/12925

2.**[#12895] feat(p4): Pi 的文件迁入 XDG 基础目录**
   文件从 `~/.pi/p4/<name>` 按类型移入 XDG 目录，附 ERNDL-1538 的 D1–D11 决策。影响所有本地状态路径，属于破坏性但长期合理的整理。
   https://github.com/earendil-works/pi/pull/12895

3.**[#13405] fix(durable): 调用在部分提交完成前结束时保留工具参数**
   进度提交排队等待其它写入时，`toolcall_end` 可能移除解析器，导致 `take()` 捕获的变更被跳过；在 MemoryStorage 的本地 Harness 运行中复现为 `{}`。对应 Issue #13406。
   https://github.com/earendil-works/pi/pull/13405

4.**[#13314] fix(pi) 改进 onboarding 应用（ERNDL-1861）**
   “Show me around” 导览改为一次一步的线性流程，含 Back/Next，并以分享到手机收尾。
   https://github.com/earendil-works/pi/pull/13314

5.**[#13378] fix(pi-roam) 回答请求卡片在被重读时保持位置稳定**
   在转录中回答 agent 请求（如 Question）会让卡片跳动；根因是每次 Inbox 版本变化（含自己的回答）都会重新引起位移。
   https://github.com/earendil-works/pi/pull/13378

6.**[#13391] fix(pi-roam) 覆盖式滚动条不再遮挡行尾控件（ERNDL-1919）**
   修复 macOS 覆盖式滚动条压在 Settings 行开关与数值上的问题，通过滚动器末端的 gutter 与 `.inset` 等量外拉实现。
   https://github.com/earendil-works/pi/pull/13391

7.**[#13352] fix(pi-roam) 首次运行中尚未到位的部件不可按下**
   在 intro 或入场动画尚未结束时点击，会误触仍在等待或上升的瓦片。属于交互可靠性修复。
   https://github.com/earendil-works/pi/pull/13352

8.**[#13412] fix(pi-roam) 跳过 intro 后，虚线与瓦片及槽位对齐**
   点击跳过 Home intro 后，ask 的虚线在瓦片下方 8 px 起始、在槽位内 8 px 结束，原因是入场动画在 `translateY(8px)` 中途提交。
   https://github.com/earendil-works/pi/pull/13412

9.**[#13398] feat(pi-roam) Cmd+K：“Change model…” 优先，Thinking level… 可由其检索到**
   给 “Change model…” 设置 priority 1（与 New session、Switch session… 同级）；同批还有 #13393–#13399 的 Cmd+K 命令补齐：Open inbox、Show/Hide things、Set default thinking level…、New Thing…、Delete session…、New project…。
   https://github.com/earendil-works/pi/pull/13398

10.**[#13397] feat(pi-roam) Cmd+K 打开 Inbox（coding app）**
    将 Inbox 在主区域打开，等价于点击侧栏 Inbox 按钮或共享手机栏菜单行；仅在读者为人类且 Inbox 尚未显示时提供。附 `plugins/codi...` 测试。
    https://github.com/earendil-works/pi/pull/13397

## 5. 功能需求趋势

- **提示缓存与 MCP 生命周期的协同**：#13190、#13413、#13409 三条独立 issue 都指向同一类问题——MCP 接入时机、连接元数据与 provider 专项参数（如 Moonshot `prompt_cache_options`）会在不改变工具 schema 的情况下打断缓存。缓存前缀稳定性正在成为跨 provider 的核心工程议题。
- **Code Mode 的通用化与可观测性**：#13401 要求 Code Mode 不再硬编码 Claude Opus 5.5 / Sonnet 5.5 / Haiku 5.5，而是对任何 pi 可连接模型开放；#13404 要求脚本可查询剩余 store 容量（包括待提交写入），源于九个受影响会话中的 store 耗尽。
- **长会话压缩（compaction）的可控性**：#12242 的摘要膨胀与 #13403 的按 Harness token 估算器（面向中文、日文等大字符量文本）共同表明压缩阈值与摘要体积是长上下文场景的主要瓶颈。
- **多语言场景的 token 估算精度**：嵌入应用希望传入同步的按 Harness 消息 token 估算器，同时保留现有估算器为默认，直接服务于翻译类应用。
- **工具调用顺序语义**：#11950 的 bash/read 并发问题说明模型发出的同消息多工具调用需要可行的依赖/顺序模型，而非一律并行。
- **终端渲染与输入体验**：#13415（Mermaid 自适应宽度）、#13402（无截断时缺少完整性信号，长单行看起来像被截断）、#13411（WSL 剪贴板探测延迟）聚集在终端交互层。
- **模型目录与认证范围一致性**：#13410（ChatGPT OAuth 列出 Codex 目录不可用模型）、#13380（`warnings.modelScope` 关闭无匹配模型警告）反映模型选择体验的精细化诉求。

## 6. 开发者关注点

1.**静默错误与“假成功”最令人担忧**：#13131（edit 报告成功但插错位置）、#13416（isError 被 structuredContent 静默吞掉）、#13400（failed 事件丢失 error 详情）都指向错误路径的可观测性不足。
2.**持久化与恢复可靠性**：#13408 的 ENOSPC 导致内置工具全失、#13406/#13405 的进度快照丢参数，说明写入中断与快照一致性是 pi-durable 的重点风险面。
3.**长任务的时间与 token 成本**：单次压缩 588 秒、75k 输出 token（#12242）让压缩策略从性能问题升级为可用性问题。
4.**等待与阻塞体验**：WSL 下 1.1–2.2 秒的剪贴板延迟（#13411）、`read`/`bash` 缺少截断反向信号（#13402）属于高频但易被忽视的日常摩擦。
5.**仓库维护流程本身也被提出改进**：#13414 建议在关闭 duplicate 或 `no-action` 的 issue 时留下指向已有 issue/PR 的一行链接（可经 `duplicate` 关闭的 workflow 或标签实现），以降低新人贡献者困惑；#9802 则要求把已存在于 `homebrew/core` 的 `brew install pi-coding-agent` 写进 README 安装章节。
6.**命名与路径的重构窗口**：PR #12925（`p4.` → `pi.`）与 #12895（XDG 目录迁移）同时落地，嵌入方与插件作者需要关注命名空间和配置路径的兼容性影响。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-20）

## 1. 今日速览

今日发布 v0.30.8 及配套桌面版、SDK（TypeScript v0.1.58，捆绑 CLI 0.30.8），但该版本**存在已知问题：Managed 运行时发布资产缺失**，`qwen serve --managed` 无法下载运行时 jar。与此同时，PR 侧出现大量围绕 **managed-agent / serve 性能优化与功能扩展**的集中提交（懒加载、工具集缓存、MySQL 支持、远程 SSH 计算节点），并有针对 v0.30.8 引入的 429 重试退避放大的修复 PR。CI 稳定性仍是社区最高频讨论主题（主 CI 失败 Issue 评论数达 122）。

---

## 2. 版本发布

| 版本 | 说明 |
|---|---|
| [v0.30.8](https://github.com/QwenLM/qwen-code/releases) | **已知问题**：缺少 Managed 运行时发布资产，`qwen serve --managed` 无法下载 `qwen-managed-agent-server-0.30.8.jar`（镜像返回 HTTP 403/404），原因是运行时发布工作流提前失败 |
| [v0.30.6-nightly.20261219.ae885622](https://github.com/QwenLM/qwen-code/releases) | 夜间构建，包含 `fix(managed-agent): settle historical external bindings safely` 等修复 |
| [desktop-v0.30.8](https://github.com/QwenLM/qwen-code/releases) | 桌面版同步发布，含 managed-agent 外部绑定安全结算修复 |
| [sdk-typescript-v0.1.58](https://github.com/QwenLM/qwen-code/releases) | TypeScript SDK 发布，捆绑 CLI 0.30.8（由同分支源码构建） |

> 提示：若依赖 `qwen serve --managed`，建议暂缓升级至 0.30.8。

---

## 3. 社区热点 Issues

1. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732)** — Main CI 失败（`Qwen Code CI — no test identified`，OPEN，122 条评论）。作者 qwen-code-dev-bot，已连续多日更新；这是当前社区讨论最热的条目，反映主分支 CI 噪声问题持续。
2. **[#20334](https://github.com/QwenLM/qwen-code/issues/20334)** — Main CI 失败（`server-default-bridge-wiring.test.ts`，已 CLOSED，29 条评论）。测试具体到“注入的 monitor factory”与 verdict 接线，已关闭，说明已定位或已覆盖。
3. **[#20783](https://github.com/QwenLM/qwen-code/issues/20783)** — E2E Tests 失败（`no test identified`，已 CLOSED，28 条评论）。与 #20732 同属 CI 报告“未识别失败测试”的同类问题。
4. **[#15052](https://github.com/QwenLM/qwen-code/issues/15052)** — CI 保留独立 main E2E 校验（P2，OPEN，21 条评论）。核心痛点：ref-scoped 并发会在 `cancel-in-progress: false` 时**替换较早的 pending run**，导致中间 main 提交缺乏独立验证结果。
5. **[#21268](https://github.com/QwenLM/qwen-code/issues/21268)** — 评估 Bun AOT 编译是否可加速 CLI/ACP 冷启动并降低内存占用（P3 性能方向，OPEN，18 条评论）。关注启动时延与 ACP worker 冷启动这两项量化指标。
6. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476)** — 跟踪：将 `qwen serve` 迁出到独立包且不改变行为（P1，in-progress，12 条评论）。现状是 `serve` 位于 `packages/cli/src/serve`，导入触及该包 197 个模块，属架构解耦关键项。
7. **[#5966](https://github.com/QwenLM/qwen-code/issues/5966)** — 0.19.3 起 UI 不定期错误、中文输入法完全失效（P2 UI bug，OPEN，7 条评论，需补充信息）。用户称只能输入拼音且无任何报错、难以定位，长期未解决的高影响中文用户体验问题。
8. **[#21400](https://github.com/QwenLM/qwen-code/issues/21400)** — core 请求：流中途传输断开的可配置重试预算（P2，OPEN，7 条评论）。延续 #7898，针对“已建立流的迭代过程中”断开场景的重放/续传。
9. **[#21461](https://github.com/QwenLM/qwen-code/issues/21461)** — 支持 `qwen sessions list --archived` 列出归档会话（P3，OPEN，5 条评论）。小而具体的 CLI 会话管理需求，默认行为保持只列活跃会话。
10. **[#15082](https://github.com/QwenLM/qwen-code/issues/15082)** — Managed Agent 容量与空闲回收模型（P2，need-discussion，6 条评论）。指出当前 Managed Agent 准入 Session/Turn 时**没有关于每会话 Runtime 数量的明确上限**，需文档化容量模型与准入控制。

补充值得关注：[#16184](https://github.com/QwenLM/qwen-code/issues/16184)（>10K always-on-context 警告的自动记忆目录清理 playbook，已 CLOSED）；[#18769](https://github.com/QwenLM/qwen-code/issues/18769)（TUI 重复 tool-call 行与多余空行，约 v0.29.0 起）；[#14203](https://github.com/QwenLM/qwen-code/issues/14203)（请求尾部记忆目录导致 llama.cpp/Ollama 混合模型每步全量重算 prompt，👍2）。

---

## 4. 重要 PR 进展

1. **[#21644](https://github.com/QwenLM/qwen-code/pull/21644)** `fix(core)` — 修复 #20989（v0.30.8）引入的 **HTTP 429 重试退避放大**与 `retryContext.singleAttempt` 副作用泄漏，同时保留对 `7×11` 放大与 503 的保护。与 v0.30.8 直接相关，优先级高。
2. **[#21607](https://github.com/QwenLM/qwen-code/pull/21607)** `feat(managed-agent)` — 在 managed-local 中支持**动态远程 SSH 计算节点、镜像池与多 harness worker**，附桌面/移动端 fleet 视图前后对比证据。
3. **[#21277](https://github.com/QwenLM/qwen-code/pull/21277)** `feat(managed-local)` — 为 `qwen serve --managed` 增加可选 **MySQL 8+ 数据库**支持，保留嵌入式 H2 文件库为零配置默认，并维持本地 loopback 与签名鉴权。
4. **[#21535](https://github.com/QwenLM/qwen-code/pull/21535)** `perf(serve)` — 懒加载可选 managed worker 子系统，将完整 Config 与 worker 闭包解耦，减少 bundle 体积。
5. **[#21533](https://github.com/QwenLM/qwen-code/pull/21533)** `perf(serve)` — 缓存 managed worker 工具集、改用 `/proc/self/stat` 取 pgid、延长 keep-alive。
6. **[#21536](https://github.com/QwenLM/qwen-code/pull/21536)** `perf(managed-agent)` — 去重启动 attestation、缓存 SSH 能力探测、缩短 ready 轮询间隔。
7. **[#21532](https://github.com/QwenLM/qwen-code/pull/21532)** `perf(serve)` — 优化 managed worker 同级检查与 tool executor 内存。
8. **[#21630](https://github.com/QwenLM/qwen-code/pull/21630)** `feat(core)` — 交互式 TUI 中支持 **MCP 事件订阅**（SEP-3415），实验性、默认关闭（`experimental.mcpEvents`），模型可列出服务器事件类型。
9. **[#21088](https://github.com/QwenLM/qwen-code/pull/21088)** `feat(web-shell)` — 紧凑的排序 follow-ups（候选追问）与 subtask 草稿；附 headless Chromium 渲染的前后视觉对比。
10. **[#20720](https://github.com/QwenLM/qwen-code/pull/20720)** `feat(web-shell)` — 模型选择器用本地别名区分模型通道并做被动健康观测；尝试三次后展示成功率与平均首 token 实测耗时。

其他已关闭/进展项：[#21477](https://github.com/QwenLM/qwen-code/pull/21477)（Web Shell/ serve 右侧面板 PR 视图、完整讨论时间线、Add to chat，CLOSED）；[#21584](https://github.com/QwenLM/qwen-code/pull/21584)（修复 #21417 搜索评审 follow-up，CLOSED）；[#21643](https://github.com/QwenLM/qwen-code/pull/21643)（上下文压缩投射进 Managed Trajectory 面板）；[#21534](https://github.com/QwenLM/qwen-code/pull/21534)（解耦 broker 协调定时器、虚拟化本地 runtime reader）；[#13079](https://github.com/QwenLM/qwen-code/pull/13079)（tool 重试循环计数器按 tool 与 cause class 而非消息文本建键）。

---

## 5. 功能需求趋势

- **Managed Agent / `qwen serve` 产品化**：本轮最集中的方向——容量与空闲回收模型（#15082）、MySQL 持久化、远程 SSH 计算节点与多 harness worker、上下文压缩可视化。显示托管服务正从“能跑”走向“可运维、可扩展”。
- **性能与资源占用**：CLI/ACP 冷启动与内存（Bun AOT 评估 #21268）、managed worker 懒加载与工具集缓存（#21535/#21533/#21532）、llama.cpp/Ollama 下的 prompt 重算（#14203）。
- **上下文/记忆管理**：>10K always-on-context 警告与记忆目录清理 playbook（#16184）、请求尾部记忆目录引发全量重算（#14203）。
- **网络健壮性**：API 调用级自动重试（#7898）之后的流中途断开重试预算（#21400），以及 429 退避放大修复（#21644）。
- **桌面分发与 Linux 生态**：发布到 Flathub 以便 Linux 应用商店（含 Linux Mint 软件管理器）收录并提供可用更新通道（#13924）。
- **会话管理 UX**：归档会话列举（#21461）、子会话 TTL 自动清理（#14289）。
- **扩展性**：MCP 事件订阅进 TUI（#21630）预示外部工具生态集成继续加深。

---

## 6. 开发者关注点

- **CI 噪声与可归因性**：评论量最高的 5 个 Issue 中有 3 个是 CI 失败报告，且摘要反复出现“Provisional…若新 push run 通过则可直接忽略”。开发者抱怨的核心不是失败本身，而是**无法快速归因谁导致了失败**（#20732、#20334、#20783），以及“pending run 被替换后中间提交失去独立验证”（#15052）。此外 web-shell host-directory-picker smoke 曾在无关 PR 上确定性失败，导致每个 PR 都要多付一轮归因成本（#15861，已 CLOSED）。
- **版本回归与已知缺陷传播**：v0.30.8 同时携带 Managed 运行时资产缺失（无法下载 jar）与 429 重试退避放大两个问题，说明发布门禁在运行时资产与重试路径上仍需加固。
- **中文场景可用性**：中文输入法在 TUI 中彻底失效且无报错无日志（#5966），自 0.19.3 起长期挂起，是 CJK 用户最具体的阻塞点。
- **TUI 渲染质量**：tool-call 行重复与多余空行（#18769）自 v0.29.0 出现，影响长会话可读性。
- **内存/延迟可量化**：多条需求都要求给出明确指标（冷启动时间、首 token 耗时、内存占用、Runtime 上限），而非仅功能新增——社区正在从“有无功能”转向“代价是多少”。
- **对自研框架与商业订阅绑定的质疑**：[#14004](https://github.com/QwenLM/qwen-code/issues/14004) 提出应将 agentic harness 与云端 LLM 订阅解耦以消除利益冲突（P3，need-discussion），属社区治理层面的讨论。

---

*数据来源：github.com/QwenLM/qwen-code 过去 24 小时更新（共 50 条 Issue、50 条 PR，以上为评论量最高的条目）。*

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报
**日期：2026-12-20** ｜ 数据源：github.com/Hmbown/DeepSeek-TUI

---

## 1. 今日速览

今日无新版本发布，动态集中在 `codewhale-tui` 大型 crate 的分解重构（3 个 PR 推进），以及引擎侧健壮性修复——包括 `/purge` 操作预览（PR #7865，直接修复 Issue #7808）、压缩阶段加超时与 watchdog（PR #7870）、HTTP 错误响应体读取限时（PR #7863）。过去 24 小时内仅 1 条 Issue 有更新（共 1 条），PR 8 条活跃，社区规模仍较小、以核心维护者驱动为主。

---

## 2. 版本发布

过去 24 小时内无新版本发布。

---

## 3. 社区热点 Issues

> 过去 24 小时内更新的 Issue 仅 1 条，因此本节仅覆盖该条，不填充不存在的条目。

1. **#7808 [OPEN] [enhancement] Preview which messages /purge will remove**
   - 作者：l1lk ｜ 创建：2026-12-15 ｜ 更新：2026-12-20 ｜ 评论 4 ｜ 👍 0
   - **为什么重要**：当前 `/purge` 把对话交给模型后直接执行模型返回的清理操作，用户在执行前无法确认到底会删除、压缩或卸载哪些消息；作者用两组各五次的相同短对话运行验证了这一点（摘要提到“latest acknowledgement was remove…”），说明该行为具有可复现性。这是对破坏性操作缺少可观测性的典型诉求。
   - **社区反应**：4 条评论，且已有对应 PR #7865 提出解决方案，属于维护者响应较快的问题。
   - 链接：codewhale-hq/Codewhale Issue #7808

---

## 4. 重要 PR 进展

> 过去 24 小时内更新的 PR 共 8 条，以下全部列出（不足 10 条，不补充）。

**A. 主打：把 `codewhale-tui` 大 crate 拆小（EPIC #5316）——3 个 PR，均由 SparkofSpike 提交**

1. **#7871 [OPEN] refactor(tui): extract session persistence actor into codewhale-tui-persistence**
   - 创建/更新：2026-12-20
   - 将自包含的会话持久化 actor 切片移出，行为不变。摘要指出 `codewhale-tui` 约为 50 万行量级的 crate，构建慢、内存占用高，这是分解工作的延续。
   - 链接：codewhale-hq/Codewhale PR #7871

2. **#7869 [OPEN] refactor(tui): extract clipboard handling into codewhale-tui-clipboard**
   - 创建/更新：2026-12-19
   - 抽出剪贴板处理为独立 crate，行为不变。
   - 链接：codewhale-hq/Codewhale PR #7869

3. **#7866 [OPEN] refactor(tui): extract integrations and support modules into dedicated crates**
   - 创建/更新：2026-12-19
   - 该分解系列的首个 PR，将 integrations 与 support 模块抽出为专用 crate（如 `codewhale-tui-integrations…`），行为不变。
   - 链接：codewhale-hq/Codewhale PR #7866

**B. 主打：引擎稳定性与超时控制——3 个 PR，NieZhuZhu 参与 2 条**

4. **#7865 [OPEN] feat(engine): preview context purge operations before applying them**
   - 作者：Walternater ｜ 创建：2026-12-19 ｜ 更新：2026-12-20 ｜ 修复 #7808
   - 为 `/purge` 增加执行前预览：当前流程直接应用模型请求的清理操作，用户看不到将被移除、压缩或卸载的内容；该 PR 补上人工确认环节。
   - 链接：codewhale-hq/Codewhale PR #7865

5. **#7870 [OPEN] fix(engine): bound compaction passes with a deadline and phase watchdog**
   - 作者：NieZhuZhu ｜ 创建/更新：2026-12-20
   - 自动、紧急与手动压缩此前均无 pass 级截止时间，且从不将 `TurnHeartbeat` 切换到 `TurnPhase::Compacting`；当 provider 并发许可、摘要或回退工具卡住时缺乏保护。该 PR 增加截止时间与阶段 watchdog。
   - 链接：codewhale-hq/Codewhale PR #7870

6. **#7863 [CLOSED] fix(engine): bound untimed HTTP error-body reads before retry classification**
   - 作者：NieZhuZhu ｜ 创建：2026-12-19 ｜ 更新：2026-12-20
   - 流式请求走 `send_stream_open_with_retry`，为避免截断实时 SSE 流，未设置 `reqwest` 的整请求超时（`attempt_total = None`）；但收到 429/500 等非成功响应头后读取错误体的过程没有时限，可能卡在重试分类之前。该 PR 已关闭。
   - 链接：codewhale-hq/Codewhale PR #7863

7. **#7867 [CLOSED] fix(engine): keep isolated envelope timeouts out of foreground retry state**
   - 作者：Hmbown ｜ 创建/更新：2026-12-19
   - 修复隔离请求（`create_message_without_response_cache`，供后台分类器使用）在 Responses/Gemini 路由命中 #7824、#7858 引入的非流式 envelope 超时后，误调用 `retry_status::failed` 污染前台重试状态的问题。
   - 链接：codewhale-hq/Codewhale PR #7867

**C. Skill 解析正确性**

8. **#7868 [OPEN] fix(skills): read quoted frontmatter values as YAML scalars**
   - 作者：kwy404 ｜ 创建/更新：2026-12-19
   - `crates/skill-install/src/frontmatter.rs` 中的 `parse_frontmatter` 是 SKILL.md 与 agent frontmatter 的唯一读取入口；此前对带引号的值只剥离外层引号，导致合法 YAML 被误读。该 PR 改为按 YAML scalar 解析。
   - 链接：codewhale-hq/Codewhale PR #7868

---

## 5. 功能需求趋势

基于本期全部 Issues（仅 1 条，且该条已被 PR 响应）与相关 PR 推断：

- **可观测性与可撤销性优先**：Issue #7808 唯一议题是让破坏性上下文操作（`/purge`）在执行前可见。PR #7865 迅速跟进，说明该项目当前的重心是把隐性自动行为变为可预览、可确认的显式动作。
- **交互式上下文管理**：与上下文压缩/清理相关的 PR 数量过半（#7865、#7870 及已关闭的 #7863、#7867），涉及压缩超时、重试状态隔离、清理预览，构成当前最活跃的工作方向。
- **可维护性/构建性能**：EPIC #5316 驱动的大 crate 拆分（#7866、#7869、#7871）形成持续性技术债回收趋势。

> 说明：本期 Issues 样本仅 1 条，未出现 IDE 集成、新模型支持、性能基准等其他方向的议题，故不推断相关趋势。

---

## 6. 开发者关注点

- **破坏性操作缺少预览**：`/purge` 直接应用模型返回的清理指令，用户无确认机会；作者用多次重复运行证明问题可复现（Issue #7808）。
- **大型 crate 的构建与内存成本**：`codewhale-tui` 规模约 48.6 万至 50 万行，构建缓慢且吃内存，是持续分解的动因（EPIC #5316，PR #7866、#7869、#7871）。
- **超时语义难平衡**：为了不截断 SSE 实时流而取消整请求超时（`attempt_total = None`），但由此让错误响应体读取失去时限（PR #7863）；类似地，压缩过程缺少 pass 级 deadline 与阶段心跳（PR #7870）。
- **后台/隔离请求影响前台状态**：后台分类器的 envelope 超时曾误改写前台重试状态（PR #7867），反映隔离路径的状态隔离仍需加强。
- **SKILL.md/agent frontmatter 解析容错不足**：带引号的 YAML 值处理不正确（PR #7868），影响技能与 agent 元数据读取。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*