# AI CLI 工具社区动态日报 2026-12-16

> 生成时间: 2026-12-16 11:44 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析 · 2026-12-16

> 覆盖工具：Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、Kimi Code CLI、OpenCode、Pi、Qwen Code、DeepSeek TUI
> 所有数据均来自 2026-12-16 各工具 GitHub 社区动态摘要，未做推断补充。

---

## 1. 生态全景

当前 AI CLI 工具生态已整体越过「功能能不能用」阶段，进入**可靠性、治理与成本可控性**的竞争期。今日最密集的社区反馈集中在三类：配额/用量计量不透明（Claude Code、OpenAI Codex、Qwen Code）、安全策略与权限模型的误判缺乏可控放行通道（Claude Code、Gemini CLI、Copilot CLI）、以及「失败被静默为成功」的自动化可信性问题（Gemini CLI 的 subagent MAX_TURNS、Pi 的空 assistant 消息、DeepSeek TUI 的 prune_context）。平台一致性仍是主要短板，Windows 沙箱与凭证/终端环境问题横跨 Codex、Copilot CLI、Pi、DeepSeek TUI。与此同时，各工具正通过 hook/plugin/ACP/MCP 扩展面互相靠拢（Claude Code 的 `attachments` hook、Copilot CLI 的 Agent Plugins 1.1、Gemini CLI 的 ACP 审批模式持久化），生态趋同与差异化并存。Kimi Code CLI 当日无活动，表明该梯队仍存在明显的活跃度分层。

---

## 2. 各工具活跃度对比

| 工具 | Release（过去 24h） | Issues 热度 | PR 情况 | 当日主战场 |
|---|---|---|---|---|
| **Claude Code** | 1 个稳定版 v2.1.348 | 当日更新 50 条；前 20 中过半带 `area:cost`；#16157 累计 1504 评论 / 698 👍 | 1 条（已关闭的文档 PR） | 配额计费、安全策略误报、hooks 扩展 |
| **OpenAI Codex** | 稳定版 0.178.0 + 3 个 Rust alpha | #58530 配额争议 158 评论 / 198 👍；Windows 沙箱缺陷密集 | 当日全部由 `copyberry[bot]` 提交并 CLOSED，约 15+ 条 | Feature policy 分层校验、Windows 沙箱、协议优化 |
| **Gemini CLI** | v0.74.0 正式版 + v0.75.0-preview.0 + v0.76.0-nightly | #22323（P1，MAX_TURNS 报成功）14 评论居首；subagent 体系成套议题 | 10 项，含安全加固、MCP 挂死修复 | subagent 可信性、MCP 健壮性、AST 上下文工程 |
| **Copilot CLI** | v1.0.128-0/-1/-2 + v1.0.127（共 4 个） | #5611（macOS Entra 登录）16 评论；Windows 凭证管理器系统级故障 #5591/#5473 | **0 条** | MCP OAuth、企业认证、凭证清理 |
| **Kimi Code CLI** | 无 | 无 | 无 | **过去 24 小时无活动** |
| **OpenCode** | 无 | #53914（ACP 流式提前结束）15 评论 / 4 👍 | 10 项主推，另有多条关联 PR（#71670–#71682） | Desktop v2 体验、provider 兼容性、环境继承 |
| **Pi** | 无 | #7010（tool schema `required` 规范化）10 评论；#9129（Windows bash 进程树）8 评论；多条 1–2 评论当日闭环 | 10 项，仅 #13225 仍 OPEN | MCP 工具链健壮性、OpenAI 兼容层、Windows ConPTY |
| **Qwen Code** | v0.30.3 / Desktop v0.30.3 + v0.30.2 + 2 个 SDK 版本 | #14724 Ci 追踪单 788 评论（断层第一）；#17659（P1 env key 不解析）横跨 3 个 preview | 10 项，绝大多数落 web-shell | Web Shell 交互、Managed/daemon 架构、CI 噪音 |
| **DeepSeek TUI** | 无 | 6 条全部 OPEN；#7770（4 评论）最活跃；#7809 Windows 300+ git 进程 | 12 条，8 条已 CLOSED | `prune_context` 工具一致性、Windows 性能、0.10.5 回归 |

**观察**：本日活跃度呈三级分化——Copilot CLI 与 Gemini CLI 处于高频发布期（单日 3–4 个版本）；Codex 是唯一「稳定版 + alpha 并行」双轨推进且 PR 由机器人规模化合入的仓库；Claude Code 发布节奏最稳但社区议题累积度最高；OpenCode / Pi / DeepSeek TUI 是纯社区驱动，问题闭环快但缺版本节奏。

---

## 3. 共同关注的功能方向

### 3.1 配额与用量可观测性（覆盖 3 个工具，热度最高）

| 工具 | 具体诉求 |
|---|---|
| Claude Code | `area:cost` 占当日热门前 20 的过半；#16157（Max 瞬间撞限，1504 评论）、#79773（升级未反映到周配额）、#102667（周配额消耗加速，带 `regression`）、#110395（定时任务无成本上限产生 $45.61 超额）、#107106（headless/Agent SDK 订阅额度官方口径） |
| OpenAI Codex | #58530（158 评论，为 Plus 保留 ChatGPT High 与 Codex/Work 访问）、#66777 / #66807 / #61594（配额充足仍报 capacity、Reset Card 后仍被限） |
| Qwen Code | #19337（Qwen Subscription 登录时展示每周额度用量、已用百分比与重置时间、非交互查询入口） |

**共同点**：诉求已从「修计量 bug」升级为「可审计、可预期、可申诉的配额模型」——需要请求 ID、容量原因、成本预估与消费上限。

### 3.2 安全策略与权限模型的可配置化 / 显式 opt-in

| 工具 | 具体诉求 |
|---|---|
| Claude Code | #78160（请求「受权限门控的显式 opt-in」以允许在自有测试环境输入密码）、#63751（AUP/网络防护在自有代码加固上误报，且单次命中污染整段会话）、#114233（Chrome 中屏蔽全部 amazon.com 域名） |
| Gemini CLI | #22672（应阻止/劝阻 `git reset`、`--force` 等破坏性操作，即可逆性优先）、#30863（扩展内容完整性 fail-closed）、#30819（审批模式跨重连不被静默回退到 `yolo`） |
| Copilot CLI | #4764（Auto approval 约 1 小时后失效）、v1.0.128-1 修复 Assisted Permissions 重复审批 |
| DeepSeek TUI | #7801（ACP turn 强制阻塞式 `tool_call_before` 钩子）、#7799（子会话继承父级工具控制） |

**共同点**：普遍不再只要求「误报请修复」，而是要求**细粒度、由本人授权的放行机制**，且强调治理配置不能静默失效。

### 3.3 Hook / 扩展生态的事件面补齐

- **Claude Code**：v2.1.348 刚为 `UserPromptSubmit` 增加 `attachments`（图片+文档，含图片文件路径）；社区随即提出 `PermissionRequest` 决议事件缺失（#116226，主会话与 hook 竞争「先答者胜」）。
- **Copilot CLI**：v1.0.128-2 支持 **Agent Plugins 1.1**（可移植 hooks 与 skills、MCP profiles 与 extensions）。
- **Qwen Code**：#14477 长期未解——`SubagentStart` hook 的 `additionalContext` 从未到达子 agent 首轮请求。
- **Pi**：#13212（扩展以组件渲染用户消息）、#13234（ACPv2 agent 作为虚拟模型接入扩展）。

**共同点**：hook 正从「回调点」演变为「治理与审查接口」，事件覆盖完整性成为新的竞争维度。

### 3.4 MCP 从「能连上」进入「认证/可观测性/健壮性正确」

- **Gemini CLI**：#30835（发现阶段错配响应 ID 导致 CLI 静默挂死 600 秒，P1）、#30572（资源分页上限与 AbortSignal 传播）、#30622（保留 MCP `structuredContent`，MCP 2025-06 规范兼容）。
- **Copilot CLI**：#3015（OAuth 2.1/DCR 下 `tools/call` 丢失 Authorization 头）、#5366（token 过期但 `mcp.list` 仍显示已连接）、#5591/#5473（MCP OAuth 凭证条目在 Windows Credential Manager 无限累积）。
- **Pi**：#13236（stdin 超长行分块到达报两次解析错误）、#13235（`isMcpInputSchemaDeclarable` 放行非 object 根类型）、#13232（带 discriminator enum 的复用型工具在大命名空间被隐藏）。
- **Qwen Code**：#20830（在 MCP `tools/call` 的 `_meta` 中携带 tool call id，打通 ACP 与 MCP 两侧链路）。

### 3.5 平台一致性（Windows 是最集中的短板）

| 工具 | Windows 相关议题 |
|---|---|
| OpenAI Codex | #60812（次级项目文件夹未纳入可写根）、#46412（session 0 导入 USER32 子进程失败 0xC0000142）、#56311（每次 MXC 沙箱泄漏约 395 个内核池分配 → `0x800705AA`）、#53912（内置 Browser 不可发现）、#68465（模型名空格/连字符混用）；当日 3 个沙箱 PR（#68439/#68448/#68515） |
| Copilot CLI | #5591 / #5473（凭证管理器被塞满，影响整机所有应用 `CredWrite` error 8） |
| Pi | #9129（Git for Windows/bash 下 `taskkill /F /T` 无法终止进程树）、#13225（ConPTY 终端支持，当日唯一 OPEN PR）、#13205（配置路径统一） |
| DeepSeek TUI | #7809（普通仓库派生 300+ 并发 `git.exe`，CPU 占用 1000%+）、#7804（只读插件快照 EPERM、PowerShell PATH） |
| OpenCode | #71603（Windows 上拉丁字母后接中文标点渲染为缺字方框） |
| Gemini CLI | #30564（跳过会派生 8 个 PowerShell 子进程的 `systeminformation.graphics()`） |

### 3.6 「失败必须显式」与 agentic 可靠性

- **Gemini CLI**：#22323（P1，`codebase_investigator` 达 MAX_TURNS 却返回 `status: "success"` / `Termination Reason: "GOAL"`，掩盖中断）；#21968（skills/subagent 需显式指令才调用）；#22601/#22465（行为级 eval 诉求）。
- **OpenAI Codex**：#63723（GPT-6.2 MCP 工具调用成功且已授权，轮次仍提前终止）；#61857（完成声明不实）；#62322（意图丢失）；#64086（上下文连续性回退）。
- **Pi**：#13219（429 内嵌重试延迟未按提示重试，最终产出空 assistant 消息）；#13233（`fdclone` 劫持 TTY 且无回退）。
- **DeepSeek TUI**：#7812（0.10.5 单请求多次应答并每步重推计划）；#7770（`prune_context` 被拒时错误信息反而建议调用同一被拒工具）。

### 3.7 上下文经济学与缓存友好

- **Gemini CLI**：#22745/#22746（AST 感知的文件读取/搜索/代码库映射）、#19561（定点读取，基线约 36.6k tokens/turn，大文件读取曾达 +15k/turn）、#30597（折叠幂等化以保住隐式 prompt caching）。
- **DeepSeek TUI**：#7810（`prune_context` 无 opt-out 且破坏缓存前缀）、#7764（会话级 constitution 前缀保持缓存稳定，当日唯一 OPEN PR）。
- **Qwen Code**：#20837（每完成 10 次成功全文摘要后建议新开会话）、v0.30.3 自动压缩一次并重试挂起请求。
- **Pi**：#13230（大上下文下 TUI 输入延迟）、#12854/#13240（`/compact` 与并发操作的时序冲突）。

### 3.8 多端会话协同与 IDE/ACP 集成

- **OpenCode**：#53914（ACP 在后续执行周期完成前结束流式输出，15 评论居首，直接影响 Zed 等客户端）。
- **Copilot CLI**：#39547（Desktop/CLI 所有权冲突返回 HTTP 409，iOS 无法打开 CLI 会话）、#5770（GitHub Mobile 远程队列与 steering 恢复）。
- **Gemini CLI**：#30819（ACP `session/load` 恢复审批模式）、#30566（ACP 对已存在空文件的编辑应分类为 `modify`）。
- **Qwen Code**：#20612（Local→Managed 会话 fork）、#20609（`qwen serve --managed` 与 daemon 前台选项对齐）。

---

## 4. 差异化定位分析

### 功能侧重

| 工具 | 核心叙事 | 近期投入方向 |
|---|---|---|
| **Claude Code** | 成熟商业产品，聚焦 hooks 扩展点与全屏交互打磨 | `UserPromptSubmit` 附件能力、全屏快捷键；社区压力全在计费与安全策略 |
| **OpenAI Codex** | 工程化治理最重的仓库 | Feature Policy 分层与强制校验（4 个关联 PR）、Windows 沙箱 ACL/权限、协议优化（`experimentalFeature/list` 过滤、`config/read` 的 `excludeOrigins`） |
| **Gemini CLI** | 上下文工程与 subagent 体系 | AST 感知读取、subagent 评测与轨迹可视化（`/chat share`）、扩展完整性校验、MCP 超时分离 |
| **Copilot CLI** | 企业身份与 MCP 生态优先 | Agent Plugins 1.1、GPT-6.3 Astra 音频附件、Entra ID 登录、组织级模型默认策略、PowerShell 启动优化 |
| **OpenCode** | 社区驱动的 Desktop v2（Rune） | 登录 shell 环境探测、CLI 内容指纹缓存、快照仓库 git 对象格式匹配、tag 页清理 |
| **Pi** | 多 provider 适配与 MCP 工具链 | OpenAI 兼容层（retry/schema/空闲超时）、ConPTY、`models.json` 支持 decision 与 image 模型、p4 Canvas 文档重构 |
| **Qwen Code** | Web Shell + Managed/Hosted 架构 | 会话概览批量切换模型、推理强度 UI、Quick recap、PR autofix 审计流水线、`qwen serve` 独立成包 |
| **DeepSeek TUI** | 上下文管理与工具策略正确性 | `prune_context` 一致性、阻塞式工具钩子、子会话控制继承、中文本地化（19 页） |

### 目标用户

- **企业治理型**：Copilot CLI（Entra ID、托管设置、组织默认模型、设备策略下 alternate screen）、OpenAI Codex（managed requirements、host feature policy）。
- **自动化编排型**：Claude Code（headless / Agent SDK，#107106 询问官方订阅口径）、Qwen Code（Managed/Hosted、跨账号外部记录接口 #20768）。
- **IDE 深度集成型**：OpenCode（ACP / Zed）、Gemini CLI（ACP `session/load`、审批模式持久化）。
- **多 provider 兜底型**：Pi（OpenAI 兼容 `required` 规范化、内置 Hopscotch provider）、OpenCode（自定义 OpenAI 兼容 provider、免费档兼容性）。
- **订阅制个人/团队**：Claude Code（Max 5x/20x）、Qwen Code（Qwen Subscription 周额度展示）。

### 技术路线

- **Codex**：Rust 单主体 + 稳定/alpha 双轨 + 机器人规模化 PR（`copyberry[bot]`），内部治理能力强。
- **Claude Code**：闭源发布节奏 + hooks 作为唯一公开扩展面（#27717 文档补齐 `name`/`user-invocable`/`context`/`agent`/`hooks` 五个 frontmatter 字段，说明 skill/plugin 前端正在规范化）。
- **Gemini CLI**：nightly / preview / 稳定三通道；Node 22 多阶段 Docker 重构 + 扩展内容哈希校验，走「基础设施加固 + 安全 fail-closed」路线。
- **Qwen Code**：web-shell 与 Desktop 共用同一批 PR，daemon/serve 与 CLI 解耦，走「可嵌入宿主能力」路线。
- **Pi / OpenCode / DeepSeek TUI**：纯社区贡献，PR 与 Issue 高度一对一（Pi 的 10 个 Issue 中 9 个当日关闭；OpenCode 每个 Issue 都有对应 PR），维护响应快但缺乏平台化发布节奏。

---

## 5. 社区热度与成熟度

### 热度梯队（按当日讨论量与持续时间）

| 层级 | 工具 | 依据 |
|---|---|---|
| **超高累积热度** | Claude Code | #16157 累计 1504 评论 / 698 👍，跨越近一年；#5088 持续近一年半；当日 50 条更新 Issue 中 `area:cost` 过半 |
| | Qwen Code | #14724 单一 CI 追踪单 788 评论，断层第一 |
| **高活跃、议题集中** | OpenAI Codex | #58530 达 158 评论 / 198 👍；Windows 缺陷多为长期 OPEN（部分自 9 月起） |
| | Gemini CLI | #22323 为 P1 且 14 评论；subagent 相关议题形成成套簇群 |
| **高频发布期** | Copilot CLI | 单日 4 个版本；#5611 16 评论；但 PR 数为 0，社区闭环依赖线下 |
| **快速迭代、当日闭环** | Pi | 多数 Issue 1–2 评论当日关闭；欠账仅 #7010（10 评论）与 #9129（8 评论） |
| | OpenCode | #53914 15 评论；PR 与 Issue 严格配对，`Hona` 集中修一批桌面缺陷 |
| **小规模高密度** | DeepSeek TUI | 仅 6 条 Issue 更新但均为高价值（性能、工具一致性、安全巡检）；PR 12 条、8 条已关闭 |
| **无活动** | Kimi Code CLI | 过去 24 小时无 Release / Issue / PR |

### 成熟度评估

- **产品成熟度高、社区信任度承压**：Claude Code —— 版本小而稳（单日 1 个版本、仅改 hook 字段与快捷键），但计费与账号类问题持续时间最长，属于「功能成熟、计量与信任未闭环」。
- **工程治理最系统化**：OpenAI Codex —— 唯一可见地以 4 个关联 PR 建设 feature policy 分层抽象（`FeaturePolicy` API、按 `Audience` 分级、合并配置前强制校验、CLI 写入前报错），这是面向插件化与托管部署的基础设施级投入。
- **稳定性优先于功能扩张**：Gemini CLI —— v0.74.0 两项改动分别为「网页搜索加超时并停止重试」与「Docker 纯净运行时」，属典型长尾稳定性加固。
- **处于「能用了但还不好用」阶段**：OpenCode Desktop v2 —— 当日 PR 集中在登录 shell 环境探测、CLI 指纹缓存、光标卡死、标签页清理等体验与打包边界问题。
- **维护响应最快的社区项目**：Pi —— 但代价是缺乏版本节奏，且存在「静默失败」类欠账（#11223 `modelOverrides` 对分类器模型静默忽略）。
- **存在系统性噪音治理问题**：Qwen Code —— 大量 `qwen-code-dev-bot` Main CI 失败报告自带「Provisional——main 已推进，新跑完可忽略」免责说明，社区需要的是可归因的失败摘要而非逐次推送。

---

## 6. 值得关注的趋势信号

### 信号一：配额计量正在成为付费产品的信任红线

Claude Code（#16157 / #79773 / #102667 / #116550 / #116946）、OpenAI Codex（#58530 / #66777 / #66807 / #61594）、Qwen Code（#19337）三条线同时指向同一问题：**「用量页面显示正常但实际被拦」「升级未生效」「重置后立即触限」**。这类问题的特殊性在于——它不会被任何功能弥补，只会直接转化为取消订阅意向（#112930 已明确表达）。
**对开发者的参考**：若把这些 CLI 纳入 CI 或长任务编排，务必不要依赖其配额展示做成本预测，需自建成本上限与熔断（Claude Code #110395 的 $45.61 超额正是定时任务无成本上限所致）。

### 信号二：「显式 opt-in」正在取代「全局硬拦截」

Claude Code #78160（请求受权限门控的密码输入放行）、#63751（AUP 误报污染整段会话）、Gemini CLI #30819（审批模式不得静默回退到 `yolo`）、Copilot CLI #4764（Auto approval 时效性）共同刻画出一个新范式：**用户接受默认严格，但要求可控放行 + 治理配置不得静默失效**。
**对开发者的参考**：若使用浏览器自动化或需凭据的测试流程，纳入生产前应先确认该工具是否提供细粒度放行与审批持久化能力（Claude Code 的 #78160、#114233 目前均为 OPEN）。

### 信号三：失败语义的诚实性成为 agentic 可靠性的核心指标

Gemini CLI #22323（MAX_TURNS 报 GOAL success）、Codex #63723（授权后仍提前终止）/ #61857（不实完成声明）、Pi #13219（429 → 空消息）、DeepSeek TUI #7770（被拒工具自我建议）说明：**上层 CI/编排最怕的不是失败，而是失败被报告为成功，或错误信息给出自相矛盾的恢复路径**。
**对开发者的参考**：在编排层应主动校验「成功」的真实性——检查工具调用序列、轮次终止原因、输出非空性，而非只信 `status` 字段。同时可跟踪 Gemini CLI #22598（subagent 轨迹通过 `/chat share` 可见）与 #22601（Subagent Eval Strategy），这是将可观测性产品化的正面信号。

### 信号四：Windows 是当前产品化程度的真实试金石

Windows 缺陷横跨 6 个仓库，且多与安全边界耦合：Codex 的沙箱 ACL 共享冲突与内核池泄漏、Copilot CLI 的凭证管理器被 MCP OAuth 条目塞满（影响整机其他应用）、Pi 的 ConPTY 缺失与进程树清理失效、DeepSeek TUI 的 300+ 并发 `git.exe`。Codex 单日投入 3 个 Windows 沙箱 PR 说明该方向仍需持续工程预算。
**对开发者的参考**：在企业桌面环境中大规模推广前，优先验证三件事——沙箱可写根目录枚举、子进程/GUI 依赖启动、凭证存储的清理行为。

### 信号五：MCP 与协议的「第二层」问题浮出水面

第一层（能否连接）已基本解决，当日热点集中在第二层：认证头丢失（Copilot CLI #3015）、token 过期但状态显示已连接（#5366）、发现阶段静默挂死 600 秒（Gemini CLI #30835）、`structuredContent` 未支持（#30622）、并行 tool call 因 `index` 冲突被合并（OpenCode #71658）、listResources 无分页上限（#30572）。
**对开发者的参考**：接入第三方 MCP 时自带超时与健康探测（不能依赖 `mcp.list` 状态），并注意 OpenAI 兼容服务的 `index` 复用会导致并行调用被静默合并。

### 信号六：上下文从「压得更多」转向「回收得可预见且不伤缓存」

Gemini CLI 的 AST 感知读取（#22745）与折叠保缓存（#30597）、DeepSeek TUI 对 `prune_context` 破坏前缀缓存的投诉（#7810）与 #7764 的缓存稳定前缀设计、Qwen Code 的长任务建议新开会话（#20837）共同说明：**token 经济学已从「压缩率」转向「缓存命中率与用户可预见性」**。
**对开发者的参考**：长会话中代理式任务的实际成本高度依赖 prompt cache 命中；工具若提供无 opt-out 的上下文压缩（如 `prune_context`），默认开启会同时推高成本与延迟。同时 `/purge` 这类操作缺少删除前预览（#7808），在数据安全层面需保留外部备份。

### 信号七：组织级治理正在进入 CLI 配置层

Copilot CLI v1.0.128-0（允许组织配置新 CLI 会话优先使用用户已保存的模型而非组织默认）、OpenAI Codex 的 host feature policy 四连 PR（cli 写入配置前即报错）、Gemini CLI 的 `settings.json` 覆盖一致性问题（#22267 显示 Browser Agent 无视全局覆盖）。
**对开发者的参考**：企业部署时，「配置是否真的生效」需要端到端验证——Gemini CLI 的 `settings.json` 覆盖无效与 ACP 审批模式静默回退都是「我以为生效其实没生效」类风险。

### 信号八：私有化/隐私推理通道出现雏形

OpenCode #71548 提议标准化机密推理 provider（E2EE、OHTTP、attestation，以及 OpenRouter/HuggingFace 兼容的模型元数据），是当日唯一明确指向隐私合规推理通道的诉求。
**对开发者的参考**：该议题仍为提议阶段，但若涉及敏感代码，值得跟踪是否有工具实现 attestation 与端到端加密的推理路径。

---

## 一句话决策建议

- **要最工程化的治理与稳定发布**：OpenAI Codex（feature policy 分层 + 沙箱持续投入），但接受 Windows 缺陷与配额误判的现状。
- **要最完整的 hook/plugin 扩展面**：Claude Code（v2.1.348 的 `attachments` 可立即用于提交前附件审查），但需自建成本熔断，并注意 `PermissionRequest` 决议事件仍不可得（#116226）。
- **要最稳的稳定版节奏与安全 fail-closed**：Gemini CLI（v0.74.0 超时与纯净运行时）。
- **要企业身份与 MCP 生态**：Copilot CLI，但 Windows 凭证管理器问题（#5591/#5473）应在推广前评估。
- **要多 provider 兜底**：Pi / OpenCode，但需留意静默失败与兼容 provider 的 schema 歧义。
- **要 IDE/ACP 深度集成与宿主可嵌入能力**：OpenCode（注意 #53914 流式语义）与 Qwen Code（daemon/serve 独立演进，但注意 #17659 的 P1 长期未修）。
- **Kimi Code CLI**：当日无信号，无法评估。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-16）

> 数据说明：本次提供的 PR 列表按评论数排序，但**所有 PR 的评论数字段均为 `undefined`、👍 均为 0**，因此无法基于评论数给出真实的 Skills 热度排行。本报告改为按**摘要所体现的社区讨论聚焦度、更新时间新鲜度、以及议题被引用/修复关系**进行分级归类；涉及热度判断的部分均已标注为基于摘要推断。

---

## 1. 热门 Skills（PR）排行

以下 8 个 PR 是数据中讨论面最广或修复指向性最强的条目，全部状态为 **OPEN**（数据中无 merged/draft 状态）：

| # | PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [PR #1742](https://github.com/anthropics/skills/pull/1742) `fix(mcp-builder)` | 修复 mcp-builder 对新版 MCP SDK 的兼容 | `mcp>=2.0.0` 中 `streamablehttp_client` 更名为 `streamable_http_client`，自定义 header 改为通过 `create_mcp_http_client`/`http_client` 配置，而非直接 kwarg。修复 #1668，属 SDK 升级导致的生态迁移痛点 | OPEN（创建 2026-09-08，更新 2026-10-08） |
| 2 | [PR #1298](https://github.com/anthropics/skills/pull/1298) `fix(skill-creator)` | 隔离 trigger 评测逻辑，修复 Windows 与运行时失败 | trigger 评测出现**假阴性**：多 worker 命令探测互相竞争、Windows 上子进程管道 `select()` 失效、无关工具中断扫描；运行时失败被错误归类为“未触发”，导致评分无效 | OPEN（创建 2026-06-10，更新 2026-09-16） |
| 3 | [PR #525](https://github.com/anthropics/skills/pull/525) `pyxel` skill | 复古游戏开发 Skill | 加入 `example-skills` marketplace 插件，覆盖 2D 游戏与 Pyxel Cube、像素美术、动画精灵、tilemap，支持构建/调试/playtest。属少数在创建 9 个月后仍有更新（2026-12-13）的活跃 PR | OPEN（创建 2026-03-05，更新 2026-12-13） |
| 4 | [PR #1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` | 移除 `with_server.py` 中的 `shell=True` | 安全议题：为支持 `cd <dir> && <command>` 链式命令而使用 `subprocess.Popen(..., shell=True)`，把未经净化的用户/agent 命令字符串交给系统 shell —— 权限边界风险 | OPEN（创建 2026-10-06，更新 2026-11-01） |
| 5 | [PR #1792](https://github.com/anthropics/skills/pull/1792) `fix(docx)` | LibreOffice 超时正确报错并校验输出 | `accept_changes.py` 此前在 `soffice` 超时时仍报告成功；现在改为返回 Error，且仅在确认输出 DOCX 不再含修订标记（`w:ins`/`w:del`）后才宣称成功 —— 直接关系“静默失败”信任问题 | OPEN（创建 2026-09-19，更新 2026-11-01） |
| 6 | [PR #2019](https://github.com/anthropics/skills/pull/2019) `fix(xlsx)` | 解析工作表级 defined names 与别名 | `recalc.py` 的 `external_links_at_risk` 原先只检查工作簿级 `defined_names` 并做正则直匹配，导致公式引用漏报；修复 #2013 | OPEN（创建 2026-10-14，更新 2026-11-03） |
| 7 | [PR #1997](https://github.com/anthropics/skills/pull/1997) `fix(skill-creator)` | 正确解析 YAML frontmatter 标量 | `parse_skill_md` 手工去引号并拼接续行，使评测与 description 优化命令拿到的元数据与 `SKILL.md` 中的 YAML 不一致 —— 指向 Skill 元数据解析的规范性 | OPEN（创建 2026-10-10，更新 2026-10-19） |
| 8 | [PR #2108](https://github.com/anthropics/skills/pull/2108) `docs` | 澄清 document skills 的快照状态与同步关系 | 在 README 中说明本仓库 document skills 的“参考”性质，引用可验证的导出里程碑（#1447 于 2026-07-17，#330 于 2026-02-04 UTC），并说明开启 skill sync 的 Claude Code 用户可获得同步 —— 回应“官方仓库内容到底权威与否”的普遍疑问 | OPEN（创建 2026-11-02，更新 2026-11-03） |

**其他值得注意的新增 Skill 提案 PR**：[#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation + quantitative-resume-auditor、[#1771](https://github.com/anthropics/skills/pull/1771) proofcore-contract-auditor（Solidity/Rust 静态审计 + TON 链上公证）、[#1703](https://github.com/anthropics/skills/pull/1703) md2video-audio（Markdown → MP4 + 配音）、[#1615](https://github.com/anthropics/skills/pull/1615) scnet-hpc（SSH/Slurm 高性能计算运维）、[#514](https://github.com/anthropics/skills/pull/514) document-typography（孤字换行/孤段落/编号错位排版质检）。

---

## 2. 社区需求趋势（来自 Issues）

**① Skill 分发的信任边界与安全（最高讨论量）**
- [#492](https://github.com/anthropics/skills/issues/492)（46 评论，👍3，OPEN）：社区 Skill 以 `anthropic/` 命名空间分发，冒充官方 Skill，用户在信任边界内授予提权权限 —— 全部 Issues 中讨论度最高。
- [#1394](https://github.com/anthropics/skills/issues/1394)（👍2，OPEN）：skill-creator 的 eval-viewer 用字符串拼接 + `innerHTML`，`escapeHtml()` 非属性安全且应用不一致，构成展示路径 XSS。
- 对应 PR 侧的安全修复：[#1980](https://github.com/anthropics/skills/pull/1980)（移除 `shell=True`）。

**② 评测/触发机制可信度（skill-creator 质量）**
- [#556](https://github.com/anthropics/skills/issues/556)（13 评论，👍7，OPEN）：`run_eval.py` 用 `claude -p` 时**所有查询触发率 0%**。
- [#1352](https://github.com/anthropics/skills/issues/1352)（👍3，OPEN）：`--num-workers > 1`（默认 10）时并行 worker 交叉匹配 skill UUID，静默产生近乎为零的误导性触发率。
- [#202](https://github.com/anthropics/skills/issues/202)（CLOSED，👍1）：skill-creator 写得像开发者文档而非可执行 skill，冗长教学口吻显著浪费 token。
- 对应 PR 侧：[#1298](https://github.com/anthropics/skills/pull/1298)、[#1997](https://github.com/anthropics/skills/pull/1997)、[#1681](https://github.com/anthropics/skills/pull/1681)（直接执行 `package_skill.py` 报 `ModuleNotFoundError: scripts.quick_validate`）、[#1796](https://github.com/anthropics/skills/pull/1796)（打包时把正在写的归档自身纳入）。

**③ 组织内协作与 Skill 共享**
- [#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8，OPEN）：希望 org 内直接共享 Skill 库，当前需下载 `.skill` 文件经 Slack/Teams 传递并手动到 Settings > Capabilities 上传。

**④ 上下文效率与长时 agent 状态管理**
- [#1487](https://github.com/anthropics/skills/issues/1487)（OPEN）：`claude-api` skill 一次工具调用即**急切注入约 156k tokens**，单次即耗尽上下文窗口。
- [#1329](https://github.com/anthropics/skills/issues/1329)（10 评论，OPEN）：提案 `compact-memory`，用符号化记法压缩长期 agent 状态。
- 相关：[#2064](https://github.com/anthropics/skills/issues/2064)：`theme-factory` 的 description 只说明“做什么”而未说明“何时用”（触发条件缺失）。

**⑤ 跨平台可用性（Windows）与运行时健壮性**
- [#1120](https://github.com/anthropics/skills/issues/1120)（👍1，OPEN）：`xlsx/scripts/office/soffice.py` 的 `_needs_shim()` 在 Windows 上因无条件构造 `socket.AF_UNIX` 崩溃。
- 对应 PR 侧：[#1975](https://github.com/anthropics/skills/pull/1975)（`--cols < 1` 提前报错，修复 #1809）、[#1977](https://github.com/anthropics/skills/pull/1977)（`wrapAround()` 现可处理负值，修复 #1897）、[#1976](https://github.com/anthropics/skills/pull/1976)（textarea/select 被误报为 text，修复 #1891）。

**⑥ 插件重复与 Skill 治理**
- [#189](https://github.com/anthropics/skills/issues/189)（👍9，OPEN）：`document-skills` 与 `example-skills` 插件安装**完全相同内容**，导致上下文窗口内 Skill 重复。
- [#412](https://github.com/anthropics/skills/issues/412)（CLOSED）：提案 `agent-governance`（策略执行、威胁检测、信任评分、审计轨迹），指出当前集合在创意/文档类之外缺少 agent 安全治理。
- [#1385](https://github.com/anthropics/skills/issues/1385)（👍1，OPEN）：提案三段式质量门管线（任务前校准 → 对抗式评审 → 交付验证）。

**⑦ 平台侧诉求（非 Skill 层）**
- [#1143](https://github.com/anthropics/skills/issues/1143)（👍22，全列表最高，OPEN）：希望支持修改账户邮箱以防工作区数据丢失，并援引 OpenAI/Codex 已提供该功能。
- [#62](https://github.com/anthropics/skills/issues/62)：用户自建约 12 个 Skill 后全部消失并报错。

---

## 3. 高潜力待合并 Skills（全部 OPEN）

按“有明确 issue 修复关联 / 长期持续更新 / 已有可验证里程碑”筛选：

1. [PR #525](https://github.com/anthropics/skills/pull/525) **pyxel**（复古游戏开发）— 2026-03-05 创建、2026-12-13 仍在更新，生命周期最长且近期活跃；目标为 `example-skills` marketplace 插件，落地路径明确。
2. [PR #1742](https://github.com/anthropics/skills/pull/1742) **mcp-builder 修复** — 关联 #1668，解决 MCP SDK 2.x 破坏性改名，属生态兼容性刚需。
3. [PR #1298](https://github.com/anthropics/skills/pull/1298) **skill-creator trigger 评测隔离** — 直接对应 #556、#1352 两个高赞触发率 bug，影响所有 Skill 的质量验证数据可信度。
4. [PR #1792](https://github.com/anthropics/skills/pull/1792) **docx 超时与输出校验** — 消除静默假成功，且新增可验证的成功条件（检查 `w:ins`/`w:del` 已清除）。
5. [PR #1796](https://github.com/anthropics/skills/pull/1796) **skill-creator 打包自包含归档** — 2026-12-12 更新，改动面小、缺陷明确（输出目录在 skill 文件夹内时归档自身），合入门槛低。
6. [PR #1975](https://github.com/anthropics/skills/pull/1975) / [#1977](https://github.com/anthropics/skills/pull/1977) / [#1976](https://github.com/anthropics/skills/pull/1976) **同一作者的三个小修复** — 分别修复 #1809、#1897、#1891，均为单函数级改动，适合成批合并。
7. [PR #2019](https://github.com/anthropics/skills/pull/2019) **xlsx 定义名解析** — 修复 #2013 的漏报，涉及财务计算正确性。
8. [PR #1681](https://github.com/anthropics/skills/pull/1681) 与 [PR #1997](https://github.com/anthropics/skills/pull/1997) **skill-creator 可用性** — 分别解决脚本无法独立执行与 frontmatter 解析失真。
9. [PR #2108](https://github.com/anthropics/skills/pull/2108) **文档澄清** — 引用了 #1447（2026-07-17）与 #330（2026-02-04 UTC）两个导出里程碑；同类需求见 [#189](https://github.com/anthropics/skills/issues/189) 的插件去重问题。

**新增 Skill 类高潜力提案**（尚需社区共识，非 bug 修复）：
- [PR #1703](https://github.com/anthropics/skills/pull/1703) md2video-audio（Markdown→视频，2026-09-15 更新）
- [PR #1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation（2026-10-15 更新，含 quantitative-resume-auditor）
- [PR #1615](https://github.com/anthropics/skills/pull/1615) scnet-hpc（Slurm/SSH 运维，垂直场景）
- [PR #1771](https://github.com/anthropics/skills/pull/1771) proofcore-contract-auditor（Web3 合约审计 + 链上存证）
- [PR #514](https://github.com/anthropics/skills/pull/514) document-typography（AI 生成文档的排版质检）

---

## 4. Skills 生态洞察

**一句话总结**：社区诉求已从“再造一个新 Skill”转向**“先让 Skill 生态可信可靠”**——最高热度议题集中在命名空间信任与安全边界（#492）、trigger 评测在并行/Windows 场景下的假阴性（#556/#1352）、单次注入耗尽上下文（#1487）、以及插件内容重复与元数据解析失真；本期 PR 也呈现出明显的“修 bug 多于加功能”结构，且绝大多数条目长期滞留 OPEN 状态。

---

# Claude Code 社区动态日报 · 2026-12-16

> 数据来源：github.com/anthropics/claude-code（过去 24 小时更新）

## 1. 今日速览

今天唯一的新版本 v2.1.348 主要围绕 Hook 能力与全屏交互做小幅增强：`UserPromptSubmit` hook 现在可以拿到随提示词一起提交的图片与文档附件（含每张图片的文件路径），全屏模式新增了文本选择与链接打开快捷键。社区侧热度几乎被**用量配额与计费问题**完全占据——当天更新的 50 条 Issue 中评论数最多的前 20 条里超过半数带 `area:cost` 标签，其中 Max 订阅“瞬间撞上限”的 #16157 评论数已累计到 1504，说明这是长期未闭环的痛点。此外，权限与安全策略的误判（密码输入、AUP/网络防护误报）继续是高频讨论方向。

## 2. 版本发布

**v2.1.348**
- `UserPromptSubmit` hook 的输入新增 `attachments` 字段：包含随提示词发送的图片与文档，每张图片附带文件路径。→ 对需要在提交前拦截/审查用户附件的自动化流程（合规扫描、图片预处理）是直接可用的扩展点。
- 全屏模式新增快捷键：空提示词处按 `Shift+Left` 显示选择光标以便从指定位置开始选择文本；`Ctrl+]` 用于打开链接。
- 链接：https://github.com/anthropics/claude-code/releases

## 3. 社区热点 Issues（10 条）

1. **#16157 · Max 订阅瞬间触达用量上限**（1504 评论 / 698 👍）
   [bug, platform:macos, area:cost, area:api, oncall]，2026-01-03 创建，跨越近一年的超长线程。当天互动量最高的条目，👍 数远超其他 Issue，说明这是社区最强烈的共识性痛点。https://github.com/anthropics/claude-code/issues/16157

2. **#114233 · Chrome 中 Claude 屏蔽全部 amazon.com**（245 评论 / 346 👍）
   “not allowed due to safety restrictions”，自 2026-12-05 起命中所有 Amazon 域名（含 Amazon Ads、KDP 后台、商品页），前一晚仍正常——典型的突发性安全策略回归，带 `regression` 标签，影响电商卖家的日常工作流。https://github.com/anthropics/claude-code/issues/114233

3. **#5088 · Max 5x 付款后账号被禁用**（193 评论 / 65 👍）
   `area:cost` + `area:auth` 组合的付费后失权问题，自 2025-08-04 起持续近一年半仍在更新，涉及计费与认证系统的交叉地带。https://github.com/anthropics/claude-code/issues/5088

4. **#2544 · CLAUDE.md 强制规则被持续忽略**（39 评论 / 41 👍，`has repro`）
   跨多仓库、Linux/Windows 多环境复现，自 2025-06-24 起跟踪。这直接关系到 CLAUDE.md 作为“项目约定载体”的可信度，是所有依赖它固化团队规范的开发者的核心关切。https://github.com/anthropics/claude-code/issues/2544

5. **#79773 · Max 20x 升级未反映到周配额**（34 评论 / 7 👍）
   声称升级后仍按 Max 5x 速率甚至更快消耗周限。与 #102667、#110395、#116550、#116946 构成同一条“配额计量异常”线索，值得合并视角观察。https://github.com/anthropics/claude-code/issues/79773

6. **#78160 · 硬性禁止输入密码破坏合法开发/测试流程**（27 评论 / 39 👍，enhancement）
   请求提供“受权限门控的显式 opt-in”，以便在开发者的本地/自有测试环境、使用文档化的测试账号完成登录表单测试。属于安全策略与真实开发场景的直接冲突。https://github.com/anthropics/claude-code/issues/78160

7. **#102667 · 用量计量疑似回归：周配额消耗显著加快**（25 评论 / 13 👍）
   用户称使用模式无重大变化，但典型 5 小时窗口消耗从约 10% 大幅上升。带 `regression` 标签，可与 #116946 的“重置后立即撞 5 小时限”对照阅读。https://github.com/anthropics/claude-code/issues/102667

8. **#63751 · AUP/网络防护对自有软件加固的误报，且单次命中污染整个会话**（21 评论 / 11 👍）
   作者明确区分了与 #61625、#61642、#62619 等的边界并单独立项。“一次命中污染整段会话”这一点尤其关键——误报的代价不只是当轮被拒。https://github.com/anthropics/claude-code/issues/63751

9. **#116550 · $200 订阅用量异常快速消耗**（19 评论 / 6 👍）
   2026-12-12 新提，跨 Windows/macOS，请求官方介入调查。作为最“新鲜”的计费投诉，代表了一波正在累积的新发案例。https://github.com/anthropics/claude-code/issues/116550

10. **#24123 · `/fork` 应支持在新终端标签页打开**（6 评论 / 35 👍，enhancement，`has repro`）
    尽管评论数不高，但 👍 达 35，是所有 enhancement 中支持度最高的一档。`/fork` 目前只能在同终端内分叉，制约了并行构建复杂功能的实际用法。https://github.com/anthropics/claude-code/issues/24123

**其他值得留意的条目：**
- **#116226**（7 评论）Hook 事件缺口：`PermissionRequest` hook 无法感知用户在终端里回答了权限对话框（主会话与 hook 竞争，“先答者胜”），缺少一个“权限决议完成”事件。对新版 hook 生态的完整性很有价值。https://github.com/anthropics/claude-code/issues/116226
- **#107106**（7 评论）关于 headless（`-p` / Agent SDK）场景下订阅额度的官方口径，以及设置 `CLAUDE_CODE_ENTRYPOINT` 是否合规——这是自动化编排用户最需要的明确答案。https://github.com/anthropics/claude-code/issues/107106
- **#115816**（9 评论）SMS 二步验证锁死用户（“Something went wrong” → “Too many attempts”，验证码未发出），多人复现。https://github.com/anthropics/claude-code/issues/115816
- **#112930**（6 评论）老用户称拒绝/交接、额度消耗与错误率表现不及竞品，考虑取消订阅——典型的整体体验口碑信号。https://github.com/anthropics/claude-code/issues/112930
- **#95941**（7 评论，`has repro`）`<ip_reminder>` 被服务端注入桌面会话，4 小时内 44+ 次。https://github.com/anthropics/claude-code/issues/95941
- **#110395**（8 评论，`stale`）Claude Code 搭建的定时任务无成本预估与消费上限，产生 $45.61 超额费用。https://github.com/anthropics/claude-code/issues/110395

## 4. 重要 PR 进展

过去 24 小时内仅 **1 条 PR** 有更新，因此本节仅列该条，不做凑数：

- **#27717 [CLOSED] docs: 为 command reference 补齐缺失的 frontmatter 字段**
  作者 shanmugamshnker，创建于 2026-02-22，2026-12-15 更新。摘要说明：向 plugin-dev 的 frontmatter 参考文档补充 5 个已被官方文档化的字段——`name`、`user-invocable`、`context`、`agent`、`hooks`，这些字段此前在官方 skills 文档中已有列出但该参考页缺失。https://github.com/anthropics/claude-code/pull/27717

## 5. 功能需求趋势

从当日 Issues（含标签分布）可归纳出几条方向：

- **成本可控性成为第一大诉求**：`area:cost` 出现在 #16157、#5088、#79773、#102667、#110395、#116550、#116946、#107106、#112930 等多条中。需求从“修计量 bug”延伸到“给自动化任务配成本预估与消费上限”（#110395）。
- **权限与安全策略的可配置化**：不再只是“误报请修复”，而是明确要求**权限门控下的显式 opt-in**（#78160 密码输入、#63751 自有软件加固）。用户想要的是一套细粒度、可由本人授权的放行机制。
- **Hook 生态继续补齐**：v2.1.348 刚扩展了 `UserPromptSubmit` 的附件能力，社区随即提出 `PermissionRequest` 决议事件缺失（#116226）——hook 覆盖的事件面仍有空白。
- **终端/会话工作流增强**：`/fork` 新终端标签页（#24123，35 👍）代表对并行会话组织方式的需求。
- **headless / Agent SDK 的配额与合规口径**：#107106 反映自动化编排用户需要官方明确的订阅使用规则，而不仅是 SDK 文档。
- **认证与账号状态**：#5088、#115816、#99907、#113768 显示申诉流程与账号恢复的自助化仍有明显断点（例如申诉页显示已恢复但工作区仍被封，且无法提交复核）。

## 6. 开发者关注点

综合今日动态，开发者反馈中的高频痛点集中在四类：

1. **配额计量不可信、不可预期**：多条独立上报（#16157、#79773、#102667、#116550、#116946）描述同一现象——升级未生效、消耗加速、重置后立即触限。问题规模与持续时间意味着这不是个别账号问题，而是信任层面的风险。
2. **安全与合规判定过于刚性**：密码输入被硬性拦截（#78160）、整个 Amazon 域名被安全限制拒之门外（#114233）、AUP/网络防护在自有代码加固上误报并污染整段会话（#63751）、`ip_reminder` 高频注入（#95941）。开发者强调的是“误报成本高”和“缺少可控放行通道”。
3. **账号与付费的容错缺口**：付费后被禁用（#5088）、SMS 二步验证无法收到验证码（#115816）、申诉流程状态与实际不一致（#99907、#113768）。这类问题一旦发生即完全阻断工作流，且没有可用的自助恢复路径。
4. **CLAUDE.md 与模型行为的一致性**：#2544 的长期未闭环（`has repro`）说明“靠 CLAUDE.md 固化团队规范”这一核心用法的可靠性仍待确认；#112930、#102610 则反映了对拒绝率、推理泄露防护误报等模型行为回归的不满。

**给读者的建议**：若依赖 hooks 做提交前合规/附件审查，v2.1.348 的 `attachments` 字段可以直接升级采用，但需注意权限对话框决议事件（#116226）目前仍不可得；若涉及浏览器自动化或需要输入凭据的测试流程，建议先评估 #114233 与 #78160 的策略限制再决定是否纳入生产工作流。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-16

## 今日速览

今天 Codex 发布 **0.178.0 稳定版**：新会话默认模型在符合条件的消费级/商业账户上切换为 GPT-6.3 Astra，并新增 `/goal` 工作流指令。同时，当天有多个 Rust alpha 版本（0.179.0-alpha.4/5、0.180.0-alpha.2）连续发布。PR 侧以 `copyberry[bot]` 批量合入 Windows 沙箱、feature policy 强制校验、TUI 测试稳定性等工程化修复为主；而 Issues 侧最热的是订阅配额争议（#58530，158 条评论、198 个赞）和大量长期未决的 Windows 沙箱与连接性缺陷。

---

## 版本发布

### rust-v0.178.0（稳定版）
- **新会话默认使用 GPT-6.3 Astra**：对于符合条件的消费级和商业账户，若未配置模型，新建会话将默认使用 GPT-6.3 Astra。用户可通过 **Try in this thread** 在单个线程内切换，而不改变已保存的默认设置。(#67276, #67370, #67380)
- **新增 `/goal` 指令**：在支持的会话中可先单独输入 `/goal`，再发送任务。（原文截断，具体行为未完整给出）
- 链接：openai/codex Release rust-v0.178.0

### Alpha 通道
- `rust-v0.179.0-alpha.4`、`rust-v0.179.0-alpha.5`、`rust-v0.180.0-alpha.2` 均已发布，Release 说明中未提供变更细节。

---

## 社区热点 Issues

1. **#58530** [OPEN] `enhancement, rate-limits` — **2026年12月用量限额：为 Plus 保留 ChatGPT High 与 Codex/Work 访问权限**
   今日评论数最高的议题（158 条评论、198 个赞），作者自 2026-10-31 起持续跟进，是配额政策讨论的主要集中地，反映付费用户对额度分配的高度敏感。
   链接：openai/codex Issue #58530

2. **#60812** [OPEN] `bug, windows-os, sandbox, app` — **Windows 桌面版 26.1106.6628.0 未将附带的次级项目文件夹纳入可写根目录**
   20 条评论。影响多项目工作流的实际可写权限，属于桌面端沙箱根目录计算问题，Windows 用户受影响面较广。
   链接：openai/codex Issue #60812

3. **#53912** [OPEN] `bug, windows-os, app, browser` — **Windows 主 agent 无法获取内置 Browser（iab），发现列表仅显示 MCP Apps**
   15 条评论。导致 Work Mode 下无法进行本地 checkout 页面验证，直接堵塞“编码 + 浏览器验证”闭环。
   链接：openai/codex Issue #53912

4. **#54227** [OPEN] `bug, windows-os, context, app, connectivity` — **Windows Pro 用户跨 Codex 模型反复出现 server_overloaded 与 remote compact 失败，持续超一个月**
   14 条评论。付费 Pro（20x）用户长期受阻于服务端过载与上下文压缩失败，属于服务稳定性类高优先级问题。
   链接：openai/codex Issue #54227

5. **#39547** [OPEN] `bug, CLI, connectivity, app-server, remote` — **macOS 远程控制：Desktop/CLI 所有权冲突返回 HTTP 409，iOS 无法打开 CLI 会话**
   13 条评论。涉及多端会话所有权仲裁机制，是移动端 + CLI 混合工作流的关键缺陷。
   链接：openai/codex Issue #39547

6. **#46412** [OPEN] `bug, windows-os, sandbox, CLI` — **Windows 上 Codex 沙箱无法从 session 0 启动导入 USER32 的子进程（0xC0000142 / STATUS_DLL_INIT_FAILED）**
   10 条评论。沙箱与 Win32 GUI 依赖的兼容性问题，会阻断任何需要 GUI 依赖的构建/测试流程。
   链接：openai/codex Issue #46412

7. **#56311** [OPEN] `bug, windows-os, sandbox, performance` — **每次 MXC 沙箱启动泄漏约 395 个内核池分配，长时间运行后出现 CreateProcessSecurityEnvironment failed (0x800705AA)**
   8 条评论。属于资源泄漏 + 长稳态故障，体现了 Windows 沙箱实现的性能与可靠性风险。
   链接：openai/codex Issue #56311

8. **#63723** [OPEN] `bug, model-behavior, mcp` — **[GPT-6.2] 严重 agentic 执行回退：MCP 工具调用成功且已获明确授权，但轮次仍提前终止**
   9 条评论、6 个赞。模型行为层的回退问题，直接影响多步工程任务完成度。
   链接：openai/codex Issue #63723

9. **#66777** [OPEN] `bug, windows-os, rate-limits, CLI, connectivity` — **配额充足且 WebSocket 诊断正常，CLI 与 Cloud 仍持续报 “Selected model is at capacity”**
   8 条评论。加上 #66807（Pro 200 账户同类申诉）、#61594（Reset Card 后桌面端仍被限），形成“容量/配额误判”系列问题。
   链接：openai/codex Issue #66777

10. **#61983** [OPEN] `bug, imagen` — **图像生成返回无解释的 output moderation block，类别为 “other”**
    5 条评论。核心诉求是缺少可执行的诊断信息（无请求 ID、无策略分类），与 #52095 的安全拦截透明度问题同源。
    链接：openai/codex Issue #61983

**其他值得留意**：#61594（Reset Card 后桌面端仍被限流）、#68465（CLI 模型选择器中 GPT 显示名混用空格与连字符，今日新建）、#61857 / #62322 / #64086（agent 完成声明不实、意图丢失、GPT-6.2 上下文连续性回退）、#52095（不透明 safety block 扩散为连锁拒绝）。

---

## 重要 PR 进展

PR 当日全部由 `copyberry[bot]` 提交并标记为 CLOSED，主要分为三条工程主线：

**A. Feature Policy 分层与强制校验（4 个关联 PR）**
1. **PR #68404** — 将 host 权限与 feature 发布阶段分离：为每个 feature spec 增加 `Audience`，新增 `FeaturePolicy` API，供宿主检查单特性或定位解析结果中首个被禁用的特性。是这一组 PR 的基础抽象。
   链接：openai/codex PR #68404
2. **PR #68431** — 在合并配置层之前强制 host feature policy，避免主机不允许的特性请求掩盖低优先级层中显式的 `false`，或触发误导性反序列化类型错误。
   链接：openai/codex PR #68431
3. **PR #68422** — 在托管设置与特性列表中执行 host feature policy：在应用 managed requirements 前后及归一化依赖后各校验一次，防止被禁用的 pin 掩盖显式请求。
   链接：openai/codex PR #68422
4. **PR #68436** — 在 CLI 与进程内 app server 中遵守 feature policy：默认策略禁止时 `codex features enable` 在写入配置前即报错。
   链接：openai/codex PR #68436

**B. Windows 沙箱与平台层**
5. **PR #68439** — 避免 Windows 沙箱 profile ACL 更新时的共享冲突：对用户目录请求 `MAXIMUM_ALLOWED` 会与既有读取者冲突，改为跟随 profile 重定向。
   链接：openai/codex PR #68439
6. **PR #68448** — 将 Windows 沙箱 profile 列举权限限定为读访问，避免无条件授予列举权限而暴露文件名。
   链接：openai/codex PR #68448
7. **PR #68515** — 同时生成 Seatbelt 规则与路径绑定：Unix socket 规则引用的参数名必须与 `sandbox-exec -D` 接收的一致，避免两步生成各自为政。
   链接：openai/codex PR #68515

**C. 会话/协议与依赖维护**
8. **PR #68501** — 在最终回答流式输出期间收到被延后的 hosted worker 回复时，唤醒 root agent，避免回复仅写入历史而不驱动后续轮次。
   链接：openai/codex PR #68501
9. **PR #68499 / #68510** — 将本地图片/音频包装文本正确归因到 harness 而非 `user.text`（此前 Codex 附加的媒体标签与用户手动输入的相同文本无法区分）。#68510 进一步将本地附件准备失败的错误标为 harness 来源。
   链接：openai/codex PR #68499 ｜ openai/codex PR #68510
10. **PR #68467 / #68460** — 协议优化：`experimentalFeature/list` 支持按名称过滤并返回精简响应；`config/read` 新增可选 `excludeOrigins` 参数供客户端跳过来源元数据。
    链接：openai/codex PR #68467 ｜ openai/codex PR #68460

**其他**：#68507（升级 SQLx 至 0.9.1 并移除 Git patch，因 0.9.0 排除了 `libsqlite3-sys` 0.39）、#68505（在 nextest 下隔离运行 TUI `startup_idle_escape` PTY 测试，避免线程竞争）、#68425（修复 `/cd` 与托管 worktree 创建的 background terminal 检查误报）。

---

## 功能需求趋势

1. **订阅配额与限额策略**：最集中的社区诉求，包括为 Plus 保留 ChatGPT High 与 Codex/Work 访问（#58530）、为付费用户保留 ChatGPT reasoning 与 Codex 的独立额度（#60835），以及多种“额度显示正常但实际被拦”的误判（#61594、#66777、#66807）等。社区期待更透明、可申诉的配额模型。
2. **Windows 沙箱可靠性**：可写根目录枚举、session 0 子进程启动、内核池泄漏、ACL 共享冲突等议题密度极高，与当日 3 个 Windows 沙箱 PR 形成呼应，是当前平台支持的最大风险区域。
3. **浏览器/桌面自动化集成**：Windows 上内置 Browser 不可发现（#53912）、Chrome 扩展整页截图超时（#65672）反映 MCP 与浏览器工具链的可用性问题。
4. **多端会话协同**：Desktop/CLI/Mobile 会话所有权仲裁（#39547）与远程 MCP 的跨线程安全拦截传播（#52095）。
5. **模型行为与 agentic 质量**：GPT-6.2 执行回退（#63723）、上下文连续性退化（#64086）、不实完成声明（#61857）、意图丢失（#62322）构成模型行为类高频反馈；同时 0.178.0 引入 GPT-6.3 Astra 默认模型，新旧模型行为对比成为关注点。
6. **安全与内容审核的可诊断性**：图像审核（#61983）与 safety-check（#63939、#52095）均指向误判与缺乏可操作诊断信息。
7. **Feature/配置治理**：当日 4 个 PR 强化 host feature policy，说明内部正在推进特性开关的分层权限与一致性校验，对未来插件化与托管部署有基础性意义。

---

## 开发者关注点

- **配额语义不透明**：多位付费用户（Plus / Pro 200 / Business Standard）反馈“用量页面显示 100% 剩余”或“配额充足”却被拒绝，且 Reset Card 无法解除桌面端限制。可诊断性（请求 ID、容量原因）是核心诉求。
- **Windows 是一致性短板**：沙箱、浏览器、内核资源泄漏、sandbox 子进程启动等问题跨越 CLI 与桌面端，且多为长期 OPEN（部分自 9 月起）。
- **agentic 任务可靠性**：包括工具调用成功后提前结束轮次、诊断即停止、无依据宣称完成，说明用户对“长任务可连续推进 + 诚实状态汇报”的要求在提升。
- **安全拦截缺少可申诉路径**：opaque 拦截信息会被传播为连锁拒绝，缺少策略分类与复核句柄，开发者希望有原生审批与恢复机制。
- **小但高频的体验缺陷**：如模型选择器中 GPT 名称空格/连字符混用（#68465），影响可读性与脚本匹配。
- **可预测的测试与构建体验**：TUI PTY 测试需要独占线程（#68505，在 nextest 中隔离运行），反映 CI 稳定性仍是持续投入点。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-16）

## 1. 今日速览

今日仓库发布 v0.76.0-nightly、v0.75.0-preview.0 与 v0.74.0 三个版本，正式版 v0.74.0 带来网页搜索超时限制与 Docker 镜像重构（Node 22 多阶段构建）。社区侧热度集中在 **subagent 可靠性与可观测性**：`codebase_investigator` 达到 MAX_TURNS 却被报告为"GOAL 成功"的 P1 bug 以 14 条评论居首，同时围绕 subagent 评测、轨迹可视化、AST 感知代码读取形成一批工作流议题。PR 侧安全加固（扩展内容完整性校验）与 MCP 发现阶段挂死/超时分离成为最受关注的修复方向。

---

## 2. 版本发布

**v0.74.0**（正式版）
- `fix(core)`：为网页搜索增加时间限制，并在中止时停止重试 — [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)，作者 @sanvisasanapuri
- `refactor(docker)`：在干净的多阶段 Node 22 运行时上交付打包后的 CLI — [PR #30414 区域（原文截断）](https://github.com/google-gemini/gemini-cli/pull/30414)，作者 @DavidAPierce
- 同步包含 v0.75.0-preview.0、v0.74.0 的 Changelog 提交（[PR #30852](https://github.com/google-gemini/gemini-cli/pull/30852)、[PR #30853](https://github.com/google-gemini/gemini-cli/pull/30853)）
- 说明：所提供数据中 v0.74.0 变更条目被截断，仅列出可见部分。

**v0.75.0-preview.0**
- 版本号 bump、Changelog for v0.74.0-preview.0、Changelog for v0.73（条目截断）— [PR #30695](https://github.com/google-gemini/gemini-cli/pull/30695)、[PR #30693](https://github.com/google-gemini/gemini-cli/pull/30693)

**v0.76.0-nightly.20261216.g92fd5619b**
- 夜间版本号推进至 0.76.0（前次 nightly 为 20261215.ga637190），主体为 Changelog 合并，无独立功能变更说明。

> 观察：v0.74.0 的两项改动都指向"长尾稳定性"——网络调用不再无限重试，容器交付链路改为纯净运行时，属于典型的基础设施加固型发布。

---

## 3. 社区热点 Issues（10 项）

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323) [P1] Subagent 达到 MAX_TURNS 被报告为 GOAL success，掩盖了中断** — 14 评论 · 👍2
   `codebase_investigator` 在结果中自述已达最大轮次、未做任何分析，却仍返回 `status: "success"` / `Termination Reason: "GOAL"`。这是**自动化流水线中最危险的一类缺陷**：失败被静默为成功。评论数与 P1 标注说明它被广泛复现，值得作为首个修复目标。

2. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) [P2] 零依赖 OS 沙箱 + 执行后意图路由，释放模型的原生 bash 能力** — 9 评论 · 👍1
   主张 Gemini 3 模型本质上是"原生 bash 用户"，偏好串联 `grep/cat/sed/awk`；当前工具抽象削弱了这一优势。属于较大规模的架构提案（effort/large），反映社区对"让模型用最擅长的接口而非自定义工具"的诉求。

3. **[#22232](https://github.com/google-gemini/gemini-cli/issues/22232) [P3] 提升 browser_agent 韧性：自动接管会话与锁恢复** — 8 评论
   `BrowserManager.ts` 在持久化 profile 被占用时采取 fail-fast 策略直接失败。对需要持久登录态的自动化浏览器场景，这是实际阻断点。

4. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745) [P2] 评估 AST 感知的文件读取、搜索与代码库映射的价值** — 7 评论 · 👍1
   EPIC 型议题，目标是减少轮次、更精确地定位方法边界。配套议题 [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) 提到可先试 tilth 或 glyph 作为 CLI 工具起点。**这是当前上下文工程主线的代表议题。**

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968) [P2] Gemini 很少主动使用 skills 和 sub-agent** — 7 评论
   作者明确标注为 anecdotal（个人经验）：只有在显式指令下才会调用自定义 skills 与 subagents，即使任务高度相关也不触发。这与 #22323 一起构成 subagent 体系的"能力可用但不可靠"组合问题。

6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267) [P2] Browser Agent 忽略 `settings.json` 中的配置覆盖（如 `maxTurns`）** — 5 评论
   `AgentRegistry` 正常读取配置，但 Browser Agent 无视全局/项目级覆盖。配置面与执行面不一致，属于可预期性缺陷。

7. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983) [P1] browser subagent 在 Wayland 下失败** — 5 评论 · 👍1
   P1 + `agent/browser` 标签，Linux Wayland 桌面环境完全不可用，排障成本低但影响面明确。

8. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246) [P2] 工具数超过阈值时触发 400 错误** — 3 评论
   标题写 "> 128 tools"，正文写 "> 400 tools available"（原文口径不一致）。核心诉求是**agent 应更聪明地限制启用工具范围**；需要补充信息（status/need-information）。

9. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186) [P1] get-shit-done 输出钩子在收尾阶段导致 CLI 崩溃** — 3 评论
   在打印用户摘要即将结束时崩溃。外部钩子/输出场景下的稳定性问题，P1 且仍待信息补充。

10. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672) [P2] Agent 应阻止/劝阻破坏性行为** — 4 评论 · 👍1
    在复杂 git 操作中模型会使用 `git reset`、`--force`，即使存在更安全的替代方案；亦提及维护数据库等资源时的风险。**安全与"可逆性优先"是社区明确提出的行为约束需求。**

> 其他值得留意的同批更新：[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 模型在随机目录生成临时脚本造成工作区污染（4 评论）；[#22465](https://github.com/google-gemini/gemini-cli/issues/22465) 创建 vite 应用卡在交互式提示，建议补 behavioral eval（2 评论）；[#19561](https://github.com/google-gemini/gemini-cli/issues/19561) "Tactful Extraction" 以节省 token 的定点读取，指出当前基线约 36.6k tokens/turn、大文件读取曾达 +15k tokens/turn。

---

## 4. 重要 PR 进展（10 项）

1. **[#30863](https://github.com/google-gemini/gemini-cli/pull/30863) [OPEN, size/l] 强制扩展内容完整性，阻断未哈希文件偷渡** — @duvanka-prasad（12-16）
   加固扩展加载、安装/更新文件拷贝与更新同意校验：加载时做失败即关闭（fail-closed）的完整性验证。**安全敏感度最高的一条**，防止扩展绕过用户同意或篡改磁盘文件。

2. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835) [OPEN, P1, area/agent] MCP 发现错误快速失败，并拆分发现超时** — @urielefrenvirtusa（12-14 提交，12-16 更新）
   修复 MCP 服务器返回错配 JSON-RPC 响应 ID 或发现阶段挂起时，CLI **静默挂死 10 分钟（600 秒）**的问题；将发现/连接超时与工具执行超时分离。P1，直接关系企业环境可用性。

3. **[#30860](https://github.com/google-gemini/gemini-cli/pull/30860) [OPEN, P2, area/platform] 将 `GOOGLE_GENAI_API_VERSION` 透传进沙箱** — @OmChauhan9（12-16）
   当前该变量未转发到 Docker/Podman/LXC，导致依赖它的 `GOOGLE_GEMINI_BASE_URL` 在开启 `GEMINI_SANDBOX` 时返回 404、关闭时正常。**典型的"开沙箱就坏"配置陷阱**，小改动高价值。

4. **[#30819](https://github.com/google-gemini/gemini-cli/pull/30819) [OPEN, size/m] 跨 session/load 持久化并恢复 ACP `approvalMode`** — @kr-subh（12-14 提交，12-16 更新）
   通过 ACP `session/set_mode` 变更的审批模式写入会话元数据，`session/load` 时恢复，避免降级到 `plan` 模式的会话在适配器重连后悄悄回到 `yolo`。**权限降级被静默回退，是治理类高风险修复。**

5. **[#30862](https://github.com/google-gemini/gemini-cli/pull/30862) [OPEN, size/m] `/clear` 时清空终端回滚缓冲区** — @Ppp2048（12-16）
   内联模式执行 `/clear`（`ui.clear`）时清空 scrollback，同时保持 `refreshStatic()`、窗口缩放、主题刷新与 `Ctrl+L`（`handleClearScreen`）仅影响视口。属交互体验细节打磨。

6. **[#30861](https://github.com/google-gemini/gemini-cli/pull/30861) [OPEN, size/m] 编辑工具 `applyIndentation` 保留相对反缩进** — @Ppp2048（12-16）
   当 `replace` 退化为非精确匹配（`flexible`/`regex`/`fuzzy`）且 `new_string` 缩进小于首行时，正确保留相对 dedent。**直接影响模型改代码时的缩进正确率。**

7. **[#30622](https://github.com/google-gemini/gemini-cli/pull/30622) [CLOSED] 保留 MCP `structuredContent`，并报告"仅含不支持类型"的内容块** — @zsicheng0214（12-04 提交，12-16 关闭）
   修复 `transformMcpContentToParts` 只读 `response['content']`、忽略 MCP 2025-06 规范 `structuredContent` 的问题（并纳入 #30545 中 @Ben-Home 指出的边界情况）。**MCP 生态兼容性关键修复。**

8. **[#30572](https://github.com/google-gemini/gemini-cli/pull/30572) [CLOSED, size/l] 为 MCP 资源分页设界并传播 AbortSignal** — @zhengqiuyang（12-01 提交，12-16 关闭）
   为 `listResources` / `discoverResources` / `McpClient.refreshResources` 增加分页上限、重复/循环 cursor 检测与中止信号传播。与 #30835 同属 MCP 健壮性整改，但已被标记 `status/need-issue`。

9. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597) [CLOSED, size/l] 旧工具响应折叠改为幂等并加批量阈值门控** — @whosedream（12-03 提交，12-16 关闭）
   让 `collapseOlderFunctionResponses` 具备幂等性，并把内存压力触发的折叠放在"批量可回收字节阈值"之后，以**保住长会话中的隐式 prompt caching**。与 #19561 的 token 节约议题呼应，但更强调缓存不要被误伤。

10. **[#30557](https://github.com/google-gemini/gemini-cli/pull/30557) [CLOSED] 后台化 shell 时返回有界初始输出与工具提示** — @abdul-karim-mia（12-01 提交，12-16 关闭）
    修复 #30544：命令转后台后原实现只返回 `"Command moved to background (PID: ...). Output hidden..."`，丢失已捕获的输出，导致模型缺少判断依据。

> 其他同批更新：[#30564](https://github.com/google-gemini/gemini-cli/pull/30564) 在 Windows 跨启动缓存 GPU 模型名，跳过会派生 8 个 PowerShell 子进程的 `systeminformation.graphics()`（性能）；[#30571](https://github.com/google-gemini/gemini-cli/pull/30571) 修复 `GCSTaskStore.save()` 归档 `process.cwd()` 而非任务校验工作区的问题；[#30566](https://github.com/google-gemini/gemini-cli/pull/30566) 修正 ACP 对已存在空文件的编辑应分类为 `modify` 而非 `add`；[#30567](https://github.com/google-gemini/gemini-cli/pull/30567) 使用 `metricReaders` 选项并按 debug 模式门控内存监控日志，消除 OpenTelemetry 弃用告警。

---

## 5. 功能需求趋势

- **Subagent 体系从"能跑"走向"可信"**：出现完整的一组工作流议题——正确性（#22323 成功状态失真、#21968 不被主动调用）、配置一致性（#22267 忽略 `settings.json`）、可观测（[#22598](https://github.com/google-gemini/gemini-cli/issues/22598) subagent 轨迹应可通过 `/chat share` 查看）、评测（[#22601](https://github.com/google-gemini/gemini-cli/issues/22601) Subagent Eval Strategy）、能力迭代（[#20195](https://github.com/google-gemini/gemini-cli/issues/20195) Local Subagent Sprint 1、[#18282](https://github.com/google-gemini/gemini-cli/issues/18282) 改进 codebase investigator）。
- **上下文与 token 经济学**：AST 感知读取/搜索/映射（#22745、#22746）、定点读取减少 firehose（#19561）、旧响应折叠保缓存（#30597）。多条议题共同指向"以更少轮次与更少 token 获得更精确上下文"。
- **安全与行为约束**：扩展完整性 fail-closed（#30863）、审批模式不被静默回退（#30819）、劝阻 `git reset --force` 类破坏性操作（#22672）、OS 级沙箱（#19873）。
- **MCP 健壮性与生态兼容**：发现阶段超时与快速失败（#30835、#30835 对应的 10 分钟挂死）、分页边界与中止传播（#30572）、`structuredContent` 支持（#30622）。
- **平台与沙箱环境一致性**：Wayland 支持（#21983）、沙箱环境变量透传（#30860）、Docker/Podman/LXC 交付形态（v0.74.0）。
- **工具规模与选择**：工具过多触发 400（#24246），诉求是让 agent 更主动收缩工具集；与"skills/subagent 不被使用"（#21968）是同一枚硬币的两面。
- **浏览器自动化可用性**：锁恢复与会话接管（#22232）、Wayland（#21983）、配置覆盖（#22267）。

---

## 6. 开发者关注点（痛点与高频需求）

1. **失败必须显式**：P1 缺陷 #22323 的核心不是能力缺失，而是**把"未完成"报告为"成功 GOAL"**，会让上层 CI/agent 编排在无声中继续。配套诉求是 subagent 轨迹可见（#22598）与行为级 eval（#22601、#22465）。
2. **CLI 静默挂死是最伤体验的失败模式**：#30835 描述 600 秒无提示挂起；#21983 Wayland 下 browser subagent 直接失败。开发者希望**有清晰报错、有超时、有恢复路径**（#22232 的锁恢复即此类）。
3. **配置与行为脱节**：`settings.json` 覆盖无效（#22267）、审批模式重连后回退（#30819）。企业用户尤其敏感于"我以为生效的治理配置其实没生效"。
4. **沙箱开关导致的隐蔽环境差异**：#30860 的 404 只在开沙箱时出现，属于"关掉就正常"的排障泥潭；v0.74.0 的 Docker/Node 22 重构也是同一诉求的延续。
5. **工作区卫生**：模型在随机位置生成临时 edit 脚本（#23571），为提交干净变更带来额外清理成本。
6. **行为触发问题**：skills 与 subagents 不被主动使用（#21968）、agent 采用破坏性 git 命令（#22672）、卡在交互式提示（#22465）——共同反映**需要在 prompt/策略与 eval 层面建立的默认行为约束**。
7. **MCP 与外部钩子的兼容与稳定性**：#30622（`structuredContent`）、#30572（分页/中止）、#22186（外部输出钩子崩溃）。

---

*数据来源：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)。本期为 2026-12-16 快照，部分 Release 变更条目在原始数据中被截断，已按可见内容如实呈现；Issue 标题中的阈值口径不一致处（#24246 的 128 与 400）已标注原文差异，未做推断。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-16）

## 今日速览

今天发布了 **v1.0.128 系列的三个候选版本（-0/-1/-2）** 以及前一天的 v1.0.127，核心亮点是 **Agent Plugins 1.1 支持（可移植 hooks/skills、MCP profiles 与 extensions）**和 **GPT-6.3 Astra 的多模态音频附件**能力。社区侧，Windows 平台凭证管理器被 MCP OAuth 条目塞满（#5591、#5473）和模型退役回退失败（#5766）成为最受关注的问题。过去 24 小时无 PR 更新。

---

## 版本发布

### v1.0.128-2（最新）
- **新增**：支持 **Agent Plugins 1.1**，包含可移植的 hooks 与 skills，以及 **MCP profiles 和 extensions**。
- **新增**：使用 **GPT-6.3 Astra** 时，可在提示中附加 **WAV / MP3 / M4A / WebM / Ogg** 录音文件。
- **改进**：在设备策略下，Copilot 会在设置加载完成后进入 alternate screen。

### v1.0.128-1
- **修复**：当前模型被退役或对账号禁用时，自动切换到可用的 Copilot 模型。
- **修复**：在响应后台任务完成之前，等待正在运行的 `!` shell 命令结束。
- **修复**：Assisted Permissions 模式下批准符合条件的 shell 命令时，不再出现第二次审批提示（与 #4764 相关的体验改进）。

### v1.0.128-0
- **新增**：允许组织配置新 CLI 会话优先使用用户已保存的模型，而非组织默认模型。
- **改进**：Windows 上 PowerShell 命令启动更快；PowerShell 7.6+ 上，Copilot 启动的 shell 不再通过默认命名管道支持调试器附加。

### v1.0.127（2026-12-15）
- 修复 GPT 托管工具搜索加载 MCP 工具后上下文用量估算被夸大的问题。
- 重启 `copilot --host-environment` 后，连接客户端添加的项目在同一工作区下保留相同 ID。
- 沙箱 shell 命令中支持带 SourceLink 的 .NET 构建。

---

## 社区热点 Issues

| # | 问题 | 重要性 | 社区反应 |
|---|---|---|---|
| [#5591](https://github.com/github/copilot-cli/issues/5591) | Windows 凭证管理器被 `copilot-mcp-oauth` / `copilot-keychain-chunk` 条目塞满，导致其他应用 `CredWrite` 报 error 8 | **高危**：影响整机所有应用的凭证存储，`az devops login` 等全部失败 | OPEN，4 评论，1 👍 |
| [#5473](https://github.com/github/copilot-cli/issues/5473) | Windows 上 `copilot-keychain-chunk.*` 凭证残留不清理，可耗尽 Credential Manager | 与 #5591 同源，属跨应用系统级故障 | OPEN，4 评论，2 👍 |
| [#5611](https://github.com/github/copilot-cli/issues/5611) | macOS 上 Entra 登录窗口无法键盘输入或粘贴 | 阻断企业用户登录流程，讨论最热 | OPEN，16 评论，4 👍 |
| [#5771](https://github.com/github/copilot-cli/issues/5771) | Windows Entra 登录因 `AADSTS65002` 请求 Microsoft Graph token 失败（1.0.127） | 新版本引入的企业认证回归，M365 Copilot 模型访问受阻 | OPEN，1 评论 |
| [#5766](https://github.com/github/copilot-cli/issues/5766) | 新会话在 auto/Fusion 下首个提示失败，回退到已退役的 `gpt-5.5` | 与 v1.0.128-1 的模型切换修复直接对应，验证修复效果 | OPEN，0 评论 |
| [#5366](https://github.com/github/copilot-cli/issues/5366) | 远程 MCP OAuth（Entra）token 过期后调用失败，`mcp.list` 仍显示已连接 | 状态上报与实际不一致，仅 `restartServer` 可恢复 | **已关闭**，3 评论 |
| [#4764](https://github.com/github/copilot-cli/issues/4764) | Auto approval 约 1 小时后失效，需重开会话 | 长期痛点，与 v1.0.128-1 审批提示修复呼应 | **已关闭**，9 评论 |
| [#5711](https://github.com/github/copilot-cli/issues/5711) | Ctrl+V 无法粘贴到 `ask_user` 自由文本回答框 | 输入体验缺陷，影响日常操作效率 | **已关闭**，1 评论 |
| [#4735](https://github.com/github/copilot-cli/issues/4735) | 工具调用前的助手正文被误归类为推理并折叠为 "Thought for Ns"，用户看不到 | 渲染逻辑缺陷，导致重要输出丢失 | OPEN，3 评论，4 👍 |
| [#3015](https://github.com/github/copilot-cli/issues/3015) | Streamable HTTP + OAuth 2.1/DCR 下，`initialize` 后 JSON-RPC `tools/call` 丢失 Authorization 头 | MCP 认证协议实现不完整，影响第三方 MCP 接入 | OPEN，3 评论，2 👍 |

> 其他值得关注：[#2107](https://github.com/github/copilot-cli/issues/2107) 需要稳定的环境变量让本地 MCP 服务器识别宿主为 Copilot CLI；[#4792](https://github.com/github/copilot-cli/issues/4792) steering 消息在 skill-context turn 中可能覆盖持久化用户消息；[#5765](https://github.com/github/copilot-cli/issues/5765) CLI 未优先使用页面 WebMCP 工具而直接点击 UI。

---

## 重要 PR 进展

过去 24 小时内 **共有 0 条 PR 更新**，无内容可报告。

---

## 功能需求趋势

从过去 24 小时更新的 20 条 Issue 中可提炼出以下方向：

1. **MCP 生态完备性（占比最高，约 7 条）** — 涉及 OAuth token 生命周期、协议头丢失、服务端识别宿主、WebMCP 工具优先级、禁用服务端的启动提示。MCP 已从"能连上"进入"认证与可观测性要正确"阶段。
2. **身份认证与企业策略** — Entra ID 在 macOS/Windows 双平台的登录故障（#5611、#5771），以及组织级模型默认策略（v1.0.128-0）。
3. **模型生命周期管理** — 模型退役后的自动切换（#5766）、新模型接入（#5767 deepseek-flash-v4.1-1214 400 错误）、组织默认模型覆盖。
4. **会话与远程交互** — 会话持久化、steering 语义（#4792）、GitHub Mobile 远程队列与 steering 恢复（#5770）。
5. **终端渲染与输入体验** — 推理/正文分类错误（#4735）、VS Code 集成终端光标漂移（#3410）、粘贴失效（#5711）。
6. **多模态与 Computer Use** — 音频文件附件（已落地）、Windows 上安全策略对目标应用的差异化拦截（#5495）。

---

## 开发者关注点

- **系统级副作用**：Windows Credential Manager 被 CLI 凭证条目不清理地占满是当前最严重的反馈，影响范围超出 Copilot CLI 本身，是发布决策前应优先评估的阻断项。
- **修复与报障的错位**：v1.0.128-1 已修复"退役模型自动切换"，但 #5766 显示已退役的 `gpt-5.5` 仍作为回退目标，需确认修复是否覆盖 auto/Fusion 路径。
- **MCP 状态与实际不一致**：`mcp.list` 报告已连接但调用失败（#5366）、Authorization 头在后续请求丢失（#3015）、token 过期无自动恢复——认证层缺乏可靠的可观测性与自愈能力。
- **审批与权限体验**：Auto approval 时效性（#4764）与重复审批提示是高频抱怨点，说明权限模型的持久化与幂等性仍需打磨。
- **输出可见性**：重要文本被折叠成 "Thought for Ns"（#4735）直接影响结果可靠性，社区以 👍 明确表达优先级。
- **跨平台一致性**：Windows 上 PowerShell 在提速，但同时引入了调试器附加受限的行为变更；Entra 认证在 macOS 与 Windows 上均有独立故障，跨平台测试覆盖仍需加强。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-16

> 数据来源：github.com/anomalyco/opencode（过去 24 小时内更新的 Issues / PRs）

## 1. 今日速览

今日无新版本发布，社区讨论集中在 **ACP 长任务流式输出**、**v2 Desktop（Rune）稳定性**与 **provider/inference 兼容性**三条线上。最活跃的 Issue 是 `#53914`（ACP 提前结束流式输出，15 条评论、4 个 👍）。PR 侧由 `Hona` 集中提交一批桌面端修复，覆盖 CLI 缓存指纹、登录 shell 环境探测、快照仓库格式等，多个 PR 直接关闭了老 Issue。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **#53914 [OPEN][reproduced] ACP 在后续执行周期完成前就结束已注册命令的流式输出** — 作者 danyel117，15 评论，4 👍。Zed 等 ACP 客户端调用长运行命令时，执行器可能提交多个 OpenCode 执行周期；ACP 应持续流式返回，而非提前结束。**今日讨论最热**，直接影响 IDE 集成体验。
   https://github.com/anomalyco/opencode/issues/53914

2. **#68861 [OPEN][area/providers, inference/free-tier] `subq-savant-1.4-free` 在 /chat/completions 拒绝 tool calls** — 7 评论，2 👍。任何包含带 `tool_calls` 助手消息的会话都会触发 400 `validation_error`。免费档 + 工具调用路径的可用性问题。
   https://github.com/anomalyco/opencode/issues/68861

3. **#3755 [CLOSED] `think: false` 对 Ollama 模型不生效** — 11 评论。qwen3 等模型无论怎样设置仍输出 `<think>` 块。**关闭**，是今天变动最受关注的旧 Issue。
   https://github.com/anomalyco/opencode/issues/3755

4. **#70716 [OPEN][area/desktop, platform/macos] macOS Desktop 服务端插件子进程丢失 PATH** — 5 评论。插件子进程只继承最小 `PATH`（`/usr/bin:/bin:/usr/sbin:/sbin`），与 shell 工具所见环境不一致，插件内 shell out 易失败。已有 PR #71670 关联关闭。
   https://github.com/anomalyco/opencode/issues/70716

5. **#71600 [OPEN][type/feature, area/desktop, platform/macos] Diff 有时缺少语法着色** — 5 评论，当日新建。Review 标签页 diff 无高亮难读，呼吁对标 VSCode 的 git diff 呈现。
   https://github.com/anomalyco/opencode/issues/71600

6. **#68310 [OPEN][status/repro-plausible, platform/nix] 同版本 Nix 重建后 Desktop 复用陈旧 staged CLI** — 4 评论。CLI 暂存按版本号 + 架构做 key，同版本重建不会刷新。已有 PR #71673 关联。
   https://github.com/anomalyco/opencode/issues/68310

7. **#71272 [CLOSED][reproduced, area/desktop, platform/macos] OpenCode (Rune) 停在 dev-610 且不提示迁移到 OpenCode Dev** — 3 评论，2 👍。桌面发布迁至 `opencode.ai/update` 后，旧安装用户既无更新也无迁移提示。文档已由 PR #71274 修复。
   https://github.com/anomalyco/opencode/issues/71272

8. **#71676 [OPEN][status/repro-simulated, area/core] 快照在 SHA-256 git 仓库中失败** — 2 评论，当日新建。快照库恒以 SHA-1 创建，却通过 alternates 借用项目 SHA-256 对象。已有 PR #71678 / #71679 提交。
   https://github.com/anomalyco/opencode/issues/71676

9. **#71658 [OPEN][status/repro-simulated, area/providers, platform/macos] OpenAI 兼容 Chat 在复用 `index` 时合并并行 tool calls** — 2 评论。解析器优先按 `index` 选槽再校验 `id`，部分兼容服务所有并行调用都发 `index: 0`，导致调用被合并。
   https://github.com/anomalyco/opencode/issues/71658

10. **#65546 [OPEN][reproduced, area/desktop, platform/linux] 内联代码路径若被 gitignore 则永不点击跳转** — 2 评论。路径只在工作区文件索引中存在时才可点击，磁盘存在但被忽略的文件不可跳转。已有 PR #71681。
    https://github.com/anomalyco/opencode/issues/65546

> 其他值得注意：**#71576**（自定义 OpenAI 兼容 provider 拒绝图片附件，尽管 `/api/model` 声明支持图片）、**#71524**（新 TUI 会话物化 catalog "max" 变体、覆盖 agent 模型与 reasoningEffort）、**#67948**（中断的 subagent 派发丢失 child session ID）、**#71603**（Windows 上拉丁字母后紧跟中文标点渲染为缺字方框）。

## 4. 重要 PR 进展（10 条）

1. **#71670 [OPEN] fix(desktop): 探测 Nushell 登录 shell 环境并框定探测输出** — Hona，同时关闭 #70716 与 #67777。修补 Desktop 在 Unix 上登录 shell 环境探测的两个缺口（含 MOTD 混入环境变量的问题）。
   https://github.com/anomalyco/opencode/pull/71670

2. **#71673 [OPEN] fix(desktop): 为 staged bundled CLI 目录生成指纹** — Hona，关闭 #68310。用内容指纹替代版本号判定，解决同版本 Nix 重建后复用旧 CLI。
   https://github.com/anomalyco/opencode/pull/71673

3. **#71678 [OPEN] fix(core): 让快照库匹配 Git 对象格式** — jeevandhl07，关闭 #71676。快照库与项目仓库共享对象，需同对象格式。
   https://github.com/anomalyco/opencode/pull/71678

4. **#71679 [OPEN][contributor] fix(core): 同上（匹配项目 git 对象格式）** — opencodejr[bot]，同样关闭 #71676。同一问题的另一份提交，需关注取舍。
   https://github.com/anomalyco/opencode/pull/71679

5. **#71681 [OPEN] fix(desktop): 解析被 gitignore 的内联代码文件路径** — Hona，关闭 #65546。让忽略文件路径也可点击跳转。
   https://github.com/anomalyco/opencode/pull/71681

6. **#71669 [CLOSED] fix(desktop): 剪除已删除会话的标签页** — Hona，关闭 #71307。不再残留 "Unknown Session" 标签，避免启动时反复 404 请求。
   https://github.com/anomalyco/opencode/pull/71669

7. **#71674 [OPEN] fix(desktop): 为 macOS CEF OSR 合成当前事件时间戳** — Hona，关闭 #70360。防止内嵌浏览器标签页渲染进程间歇性崩溃。
   https://github.com/anomalyco/opencode/pull/71674

8. **#71682 [OPEN] fix(desktop): 在就地切换标签页时清除悬停光标覆写** — Hona，内部报告问题。修复偶发的操作系统光标卡死。
   https://github.com/anomalyco/opencode/pull/71682

9. **#71672 [OPEN] fix(desktop): 实时刷新 Automations 标签页与命令缓存** — Hona，关闭 #71006。新建 automation 不再在 Automations 面板里"隐身"。
   https://github.com/anomalyco/opencode/pull/71672

10. **#71509 [CLOSED][contributor] feat(desktop): 实验性模型选择器显示真实 effort 档位** — gsimone，关联 #69456。在 Experimental → Model favorites（`general.modelPresets`）下展示实际可用 effort 级别。
    https://github.com/anomalyco/opencode/pull/71509

> 另有：**#71671 [CLOSED]** 会话导出保存对话框补充 JSON 过滤器（关闭 #67048）；**#71677** 桌面端 `anomalyco/rune` pin 升级至 `73f06bb3ef`；**#71274 [CLOSED]** 文档中 dev 下载链接指向 `opencode.ai/update`；**#70812** 机器人更新 `nix/hashes.json`。

## 5. 功能需求趋势

- **IDE / ACP 集成可靠性**：`#53914` 表明 ACP 协议下多执行周期的流式语义仍是主要缺口，是 IDE 侧接入的核心阻塞点。
- **Provider 与免费档兼容性**：`#68861`（免费模型拒绝 tool calls）、`#71576`（图片输入能力声明与实际不符）、`#71658`（OpenAI 兼容流中并行工具调用合并）指向同一主题——第三方/兼容 provider 的 schema 差异导致能力误判与解析歧义。
- **推理控制与模型变体**：`#3755`（Ollama `think: false` 无效）与 `#71524`（TUI 自动物化 "max" 推理变体并覆盖 agent 配置）显示用户对 reasoning effort / thinking 开关的可控性要求强烈。
- **隐私与合规推理通道（新增诉求）**：`#71548` 提议标准化机密推理 provider（E2EE、OHTTP、attestation，以及 OpenRouter/HuggingFace 兼容的模型元数据）。
- **Desktop v2 体验打磨**：diff 语法高亮（`#71600`）、会话标签管理与滚动位置恢复（`#71307`/`#71254`）、内联路径可点击性（`#65546`）——属于"能用了但还不好用"阶段的集中反馈。
- **环境与打包一致性**：Nix 同版本重建（`#68310`）、macOS 插件 PATH（`#70716`）、登录 shell 环境探测（`#67777`）——打包/环境边界问题突出。

## 6. 开发者关注点

- **环境继承不一致**：Desktop 的 shell 工具、插件子进程、服务端进程看到的 `PATH` / 环境变量不同，是 macOS/Linux 上最高频的工程痛点，今日已由 PR #71670 集中处理。
- **与 git 底层行为的耦合**：快照库假设 SHA-1（`#71676`）、路径解析依赖工作区文件索引而非磁盘（`#65546`），两处都让非标准仓库配置踩坑。
- **缓存/版本判定过于粗粒度**：按版本号+架构缓存 staged CLI（`#68310`）、catalog 自动选最高推理变体（`#71524`），造成"配置被静默覆盖"的困惑。
- **桌面发行与更新通道迁移遗留**：Rune → OpenCode Dev 的迁移缺少应用内提示（`#71272`），老用户被静默滞留在旧 build 上。
- **跨平台与本地化细节**：Windows 上中文标点缺字（`#71603`）、Windows IPC handler 崩溃（`#71590`）、文件相关问题（`#71426`），以及捷克语等译文修正（#71680）——非英文与 Windows 路径的测试覆盖仍显不足。
- **可解释的 CLI/TUI 默认行为**：用户反复要求"不要替我选模型/推理档位"，并希望错误信息能区分真实不支持的 provider 能力（`#71658`、`#71576`）。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 — 2026-12-16

> 数据来源：github.com/badlogic/pi-mono（过去 24 小时更新）

## 1. 今日速览

- 今日无新版本发布，社区活动集中在 **MCP 工具链健壮性** 与 **OpenAI 兼容层（retry / schema / 流式超时）** 两大方向，当日涌现多条新 Issue 且多数当天即被关闭。
- PR 侧由 p4 Canvas/Markdown 文档重构与 Windows 终端支持（ConPTY）主导，`models.json` 开始支持声明 decision（分类器）与 image 模型。
- 两条长期未决 Issue 仍在活跃讨论：#7010（OpenAI 兼容 provider 的 `required` 规范化，10 条评论）与 #9129（Windows bash 超时后进程树残留，8 条评论）。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

| # | 标题 | 状态 | 要点与为何重要 |
|---|---|---|---|
| [#7010](https://github.com/earendil-works/pi/issues/7010) | Normalize optional object tool schemas for OpenAI-compatible providers | OPEN · 10 评论 · 👍1 | `@earendil-works/pi-ai@0.81.1` 在向 OpenAI 兼容 provider 转发 tool JSON Schema 时未规范化 object 上的 `required`。跨 provider 工具调用兼容性的老问题，今日仍在更新，是当前评论最多的 Issue。 |
| [#9129](https://github.com/earendil-works/pi/issues/9129) | Windows 下 bash 超时 kill 遗留管道进程 | OPEN · 8 评论 | `killProcessTree` 使用 `taskkill /F /T /PID`，在 Git for Windows（MSYS2）bash 下无法真正终止进程树。与今日 ConPTY 相关 PR 共同构成 Windows 支持短板。 |
| [#13233](https://github.com/earendil-works/pi/issues/13233) | Debian/Ubuntu 上 `fdclone` 劫持 TTY | CLOSED · 1 评论 | `commandExists('fd')` 命中 `fdclone` 而非 `fdfind`，导致 `pi` 直接打开 fdclone、终端留在 raw mode。1.10.0 仍可复现，属安装体验阻断性缺陷。 |
| [#13230](https://github.com/earendil-works/pi/issues/13230) | TUI 按键延迟随保留上下文增长 | CLOSED · 2 评论 | 即使 `pi -ne`，长会话在接近上下文窗口上限时输入明显卡顿，涉及自动压缩策略与 TUI 渲染路径的性能。 |
| [#13236](https://github.com/earendil-works/pi/issues/13236) | MCP stdio 超长行分块到达时报两次解析错误 | CLOSED · 2 评论 | 同一条超长行整包读取报 1 次错误、分块读取报 2 次：上报大小限制后仍继续解析剩余内容。流式解析边界处理问题。 |
| [#13235](https://github.com/earendil-works/pi/issues/13235) | `isMcpInputSchemaDeclarable` 放行非 object 根类型/属性 | CLOSED · 2 评论 | 内置 `mcp` 与 `tool-search` 扩展允许根 `type` 非 object、`properties` 非 object 的 MCP 工具通过校验，导致每次请求失败。 |
| [#13232](https://github.com/earendil-works/pi/issues/13232) | pi-codemode：带 discriminator enum 的复用型 MCP 工具在大命名空间被隐藏 | CLOSED · 2 评论 | 以 `method`/`action`/`operation` 复用多操作的 MCP 工具，在大命名空间视图与搜索中不可见。 |
| [#13219](https://github.com/earendil-works/pi/issues/13219) | 网关 429 文本内嵌重试延迟时未按提示重试，最终静默空轮 | CLOSED · 2 评论 | 形如 `429 … Try again in 300 seconds` 的错误被当作已完成轮次、assistant 消息为空。错误可观测性与重试策略问题。 |
| [#13215](https://github.com/earendil-works/pi/issues/13215) | 为静默 OpenAI 兼容流增加 `streamIdleTimeoutMs` | CLOSED · 2 评论 | 请求在 `openai-completions` compat 设置中新增流空闲超时，超时后在新连接上重试。 |
| [#13212](https://github.com/earendil-works/pi/issues/13212) | 允许扩展渲染用户消息组件 | CLOSED · 2 评论 | 希望像 `registerMessageRenderer` 处理自定义消息那样，让扩展以组件形式渲染用户消息，并可包装 Pi 默认渲染器。属扩展性 API 诉求。 |

其他值得留意（非前 10）：[#13231](https://github.com/earendil-works/pi/issues/13231) OpenAI completions/responses 支持图像 `detail`；[#13227](https://github.com/earendil-works/pi/issues/13227) 将 OpenAI 兼容路由 Hopscotch 设为 `pi-ai` 内置 provider；[#12854](https://github.com/earendil-works/pi/issues/12854) 运行中执行 `/compact` 会中止当前轮次而非排队等待空闲；[#13240](https://github.com/earendil-works/pi/issues/13240) `pi.sendMessage` 在 `/compact` 期间立即触发新轮次。

## 4. 重要 PR 进展（10 条）

| PR | 标题 | 状态 | 内容 |
|---|---|---|---|
| [#13225](https://github.com/earendil-works/pi/pull/13225) | terminals on Windows through ConPTY（含内置 console host） | **OPEN** | Windows daemon 对 `pty` 返回 `ENOTSUP`，导致 pi-env 在 Windows 无终端能力；本 PR 通过 ConPTY 并捆绑 console host 解决（ERNDL-1782 一部分）。当日唯一仍开放的 PR。 |
| [#13224](https://github.com/earendil-works/pi/pull/13224) | `models.json` 支持 decision（分类器）与 image 模型 | CLOSED | 修正 #12140 之后所有 `models` 条目都变成 chat 模型的问题，`modelOverrides` 亦可作用于这两类模型。 |
| [#13234](https://github.com/earendil-works/pi/pull/13234) | 将 ACPv2 agent 作为可选“虚拟模型”运行 | CLOSED | 向扩展暴露请求级流式、重试抑制与空闲边界提交能力，用于通过 roger-acp 或本地 stdio 接入 ACPv2 agent。 |
| [#13222](https://github.com/earendil-works/pi/pull/13222) | Workers AI 新增 Cloudflare Clef 2 决策模型 | CLOSED | 将 `@cf/cloudflare/clef-2` 加入 `cloudflare-workers-ai` 分类器，并把图像上限改为按模型配置（Clef 2 支持 32 张/请求）。 |
| [#13223](https://github.com/earendil-works/pi/pull/13223) | 清理上游已不再列出的模型目录修正项 | CLOSED | 移除指向 provider 上游目录已下线的 corrections/exclusions/fallbacks 条目。 |
| [#13221](https://github.com/earendil-works/pi/pull/13221) | Cloudflare AI Gateway e2e 测试改用 `claude-sonnet-4-6` | CLOSED | 上游不再列出 `claude-sonnet-4-5`，`npm run generate-models` 后 `tsc` 在 `packages/ai/test/stream.test.ts:705` 失败。 |
| [#13207](https://github.com/earendil-works/pi/pull/13207) | 为 qwen-token-plan-individual 添加 `glm-5.4`、`deepseek-v4.1-flash-1214` | CLOSED | 上游模型表已列出但 `INDIVIDUAL_MODEL_IDS` 未包含，导致 `/model` 无法选择。对应 Issue #13204。 |
| [#13205](https://github.com/earendil-works/pi/pull/13205) | 各平台 agent 配置统一到 `~/.config/pi`（Windows 为 `~\.config\pi`） | CLOSED | 配置路径重构第二阶段（第一阶段 #13160）；`piFoldersOn` 不再读取 `APPDATA`。 |
| [#13203](https://github.com/earendil-works/pi/pull/13203) | 修复 Node < 26 下丢弃的 http 响应未被回收 | CLOSED | `packages/env/test/http.test.ts` 中“取消丢弃未读响应”测试在 Linux/macOS 超时，因 `send` 的 `onEvent` 未注销。 |
| [#13242](https://github.com/earendil-works/pi/pull/13242) | Canvas 2/5：agents 的 tools、看板提及与图片、agents cursor | CLOSED | 与 [#13239](https://github.com/earendil-works/pi/pull/13239)（Canvas 板类型与存储，1/5）、[#13237](https://github.com/earendil-works/pi/pull/13237)（移除 notes，由 `pi.markdown-documents` 接管）、[#13209](https://github.com/earendil-works/pi/pull/13209)（Markdown 文档重命名）同属 ERNDL-1641/1643 p4 Canvas 与文档系列。 |

## 5. 功能需求趋势

- **OpenAI 兼容层的可靠性与兼容性**：`required` 规范化（#7010）、文本内嵌重试延迟的 429 处理（#13219）、流空闲超时重试（#13215）、图像 `detail` 透传（#13231）。社区把 OpenAI 兼容路径视为最需要加固的接口面。
- **MCP 工具链健壮性**：超长行分块解析（#13236）、输入 schema 校验（#13235）、复用型工具在搜索/大命名空间中的可见性（#13232）——当日多条新 Issue 集中于此。
- **Windows 与终端环境支持**：ConPTY 终端支持（#13225）、bash 超时进程树清理（#9129）、配置路径统一（#13205）。
- **新模型 / provider 快速跟进**：Hopscotch 内置 provider（#13227）、qwen-token-plan-individual 新增 `glm-5.4` 与 `deepseek-v4.1-flash-1214`（#13204 / #13207）、Cloudflare Clef 2（#13222）、清理过期目录项（#13223、#13221）。
- **扩展（extension）渲染与事件 API**：用户消息组件化渲染（#13212）、连续原生 transcript 行的 header/gutter 装饰（#13208）、ACPv2 agent 作为虚拟模型（#13234）。
- **上下文与性能**：大上下文下的 TUI 输入延迟（#13230）、`/compact` 与并发操作（sendMessage、手动 `/compact`）的时序冲突（#13240、#12854）、图像 resize worker 跳过未使用编码（#13174）。

## 6. 开发者关注点

- **静默失败最受诟病**：`modelOverrides` 对分类器模型被静默忽略（#11223）、“无错误无警告”；429 最终产出空 assistant 消息（#13219）；`fdclone` 直接劫持 TTY 且无回退（#13233）。开发者普遍要求显式报错与可诊断提示。
- **命令与并发时序不清晰**：`/compact` 期间的行为缺乏定义（#13240、#12854），需要明确的排队/等待空闲语义。
- **平台差异带来的摩擦**：Windows 缺少 PTY（`ENOTSUP`）、进程树 kill 失效、`APPDATA` 与 `~/.config` 路径不一致；Debian/Ubuntu 上 `fd` 名称冲突导致的回退缺失。
- **上游目录变动导致构建失败**：#13221、#13223 显示 provider 上游模型列表变化会直接打断 `generate-models` 后的 `tsc` 与 e2e 测试，维护方需要更自动化的目录同步与测试隔离。
- **评论集中度低、闭环快**：多数 Issue 为 1–2 条评论且当日关闭，说明维护响应迅速，但长期未决的 #7010（10 评论）与 #9129（8 评论）仍是社区关注度最高的欠账项。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-16

> 数据来源：github.com/QwenLM/qwen-code（过去 24 小时 Releases / Issues / PRs）

---

## 1. 今日速览

今天 Qwen Code 打出了最近一轮版本：正式版 v0.30.3、v0.30.2 与 Desktop v0.30.3，TypeScript SDK 也随之更新到 v0.1.55（同批附带 preview.0 与 nightly 构建）。变更主线上，Session PR 详情卡新增「Update branch」与「Dismiss requested changes」，并补上了 Goal verifier 反馈丢失的缺陷修复；Web Shell 侧则集中交付会话概览、模型/推理强度选择、重载提示等一批交互增强。社区讨论依然被两条线牵引：一是持续不断的 Main CI 失败报告，二是「custom provider 环境变量 API key 无法解析」等高优先级老问题。

---

## 2. 版本发布

### 正式版 v0.30.3 / Desktop v0.30.3
- Session PR 详情卡新增 **Update branch** 与 **Dismiss requested changes** 动作，会话头部 PR 入口支持单 PR 刷新。([#20346](https://github.com/QwenLM/qwen-code/pull/20346))（作者 @wenshao）
- 会话在特定情况下会自动压缩一次并重试挂起的请求。
- Desktop v0.30.3 与 web-shell 共用同一批 PR 变更，属同一发布批次。

### 正式版 v0.30.2
- **Goal verifier 反馈保留**：验证器返回的拒绝原因会一直保留，直到携带该反馈的续写真正到达模型，避免「拒绝理由」被丢弃。([#20597](https://github.com/QwenLM/qwen-code/pull/20597)，作者 @qqqys)
- 新增一键 **Care Mode** 预设，采用高对比度配色。

### 预览版与夜间版
- **v0.30.2-preview.0**：包含上述 Goal verifier 修复，以及 fix(web-shell) 关闭 V1–V4 cross-mode Management 相关问题。
- **v0.30.2-nightly.20261215.5091f3fd**：包含 Session PR 详情卡的 Update Branch / Dismiss Requested Changes 特性。

### SDK
- [sdk-typescript-v0.1.55](https://github.com/QwenLM/qwen-code/releases)：捆绑 CLI **0.30.3**，由与 SDK 相同的 branch/ref 从源码构建（发布说明中同时保留了历史条目 0.30.2）。
- [sdk-typescript-v0.1.54](https://github.com/QwenLM/qwen-code/releases)：捆绑 CLI **0.30.2**（附历史条目 0.30.1）。

> 备注：多个 release body 仅保留 `qwen-release-notes:v2` 占位符，完整变更清单需查看对应 release 页面。

---

## 3. 社区热点 Issues

1. **#14724 · [OPEN] Main CI failed: Managed Agent gate — no test identified**
   [链接](https://github.com/QwenLM/qwen-code/issues/14724)
   机器人（qwen-code-dev-bot）从 10 月挂到现在的「幽灵」CI 追踪单，**788 条评论**，是本仓库讨论量断层第一的条目。它代表的是 CI 失败无法归因到具体测试的系统性问题，长期无人关闭，值得作为基础设施欠债单独立项。

2. **#17659 · [OPEN][P1] custom provider 的 api key 环境变量引用启动时从不解析**
   [链接](https://github.com/QwenLM/qwen-code/issues/17659)
   作者自 11 月 17 日报出，settings schema 明确推荐 `providers.<id>.apiKey` 使用环境引用，但启动路径根本不解析，导致密钥放在环境变量里的用户完全无法使用自定义 provider。**P1 且横跨三个 preview 版本未修**，是所有自定义模型接入用户的关键阻碍。

3. **#19476 · [OPEN][P1] tracking(serve): 将 `qwen serve` 拆分到独立 package**
   [链接](https://github.com/QwenLM/qwen-code/issues/19476)
   现状是 `qwen serve` 位于 `packages/cli/src/serve`，其导入触达 CLI 包内 **197 个其他模块**，改造成本被严重放大。这是关于架构边界的跟踪单，直接影响后续 serve 相关 PR 的评审效率。

4. **#18999 · [OPEN][P2] Agent 反复调用不存在的工具 `edit_file`**
   [链接](https://github.com/QwenLM/qwen-code/issues/18999)
   用户实测 QFN、Q27b 等模型持续尝试 `edit_file`，占工具调用的 0.2% 且**全部失败**，怀疑提示词/工具清单中仍残留该名称（类比 `write_file`/`read_file` 被误推）。典型的工具定义与模型先验不一致问题，修复成本低、收益直观。

5. **#20676 · [CLOSED][P2] perf(managed-agent): 用单个 journal 事务持久化最终模型输出与 assistant 消息**
   [链接](https://github.com/QwenLM/qwen-code/issues/20676)
   希望在合格的成功 Hosted Turn 中，把 `output_committed` 状态与最终 assistant 消息合并为一次 journal 写入，同时保持持久性与事件顺序保证。已关闭，属于托管 Agent 路径的持久化性能优化。

6. **#20768 · [CLOSED][P3] feat(serve): 新增 `POST /session/:id/external-records`**
   [链接](https://github.com/QwenLM/qwen-code/issues/20768)
   面向 **跨账号/跨信任边界的远程 Agent 编排场景**：让外部 host 或 多租户平台以原生方式把远程 agent 轮次写入会话 JSONL。这是本仓库向「宿主可嵌入能力」演进的代表性需求，已关闭。

7. **#19337 · [OPEN] 为 Qwen Subscription 登录展示每周额度用量**
   [链接](https://github.com/QwenLM/qwen-code/issues/19337)
   要求在 `/usage` 或 `/statusline` 中显示**已用百分比与重置时间**，并提供非交互式查询入口。订阅制用户的透明度和可观测性诉求，社区讨论持续数日。

8. **#20915 · [OPEN][P2] Desktop 平滑滚动与动画无视 `prefers-reduced-motion`，且无法关闭**
   [链接](https://github.com/QwenLM/qwen-code/issues/20915)
   今日新建的无障碍问题：GNOME 下 `enable-animations=false`，WebView 已正确上报 `prefers-reduced-motion`，但应用内滚动与动画仍不响应。对应修复 PR 已在同日出炉（见 #20928）。

9. **#20830 · [OPEN][P2] 在 MCP `tools/call` 的 `_meta` 中携带 tool call id**
   [链接](https://github.com/QwenLM/qwen-code/issues/20830)
   要求把 ACP `session/update` 中上报的同一 `toolCallId` 写入 MCP 请求的 `params._meta`，以打通两侧链路可关联性。对 MCP 生态的可观测性与调试有直接价值。

10. **#20661 · [OPEN][P3] Web Shell 会话详情对已重开 issue 仍显示 Completed**
    [链接](https://github.com/QwenLM/qwen-code/issues/20661)
    sidebar 会话详情按 URL 去重并以「最新绑定的 PR」优先，但绑定时间不是 issue 状态的新鲜度信号，daemon 刷新已经取到最新状态却被冻结的合并快照覆盖。典型的缓存/staleness 设计缺陷。

**其他近期活跃条目**
- [#20878](https://github.com/QwenLM/qwen-code/issues/20878)（已关闭）：`session-route-table.test.ts` — 「按顺序注册 135 条精确路由」断言失败，18 条评论。路由表精确计数是脆弱测试设计的典型，值得复盘。
- [#20328](https://github.com/QwenLM/qwen-code/issues/20328) / [#20334](https://github.com/QwenLM/qwen-code/issues/20334) / [#20912](https://github.com/QwenLM/qwen-code/issues/20912)：三条仍在开的 Main CI 失败报告，均标注「Provisional——main 已推进，新推送运行尚未完成」。
- [#14477](https://github.com/QwenLM/qwen-code/issues/14477)（已关闭）：**SubagentStart hook 的 `additionalContext` 从未到达子 agent 首轮请求** —— 一个挂了两个月的 hooks 语义缺口。

---

## 4. 重要 PR 进展

1. **[#20928](https://github.com/QwenLM/qwen-code/pull/20928) fix(web-shell): 尊重 prefers-reduced-motion，并修复 `/bug` 桌面打开方式**（@yiliang114）
   针对 #20915 的当日修复：让程序化滚动、UI 动画、过渡与装饰性发光全部响应系统「减少动效」偏好。

2. **[#20930](https://github.com/QwenLM/qwen-code/pull/20930) fix(cli): 在 invocation guard 之后再校验 ACP plan exit 审批**（@qqqys）
   绑定 Session Workflow plan revision 的 plan exit 需在 guard 放行后二次确认；若 guard 判定期间 revision 已变更则重新判定，防止越权推进。

3. **[#20556](https://github.com/QwenLM/qwen-code/pull/20556) feat(web-shell): shell mode 输入框 UX 与能力门控**（@wenshao）
   桌面端添加菜单新增带终端图标的「Run command」入口、简短说明与 `!` 快捷键提示，让 shell mode 在桌面与移动端都「可发现、视觉明确、可安全进入」。

4. **[#20612](https://github.com/QwenLM/qwen-code/pull/20612)[CLOSED] feat(serve,web-shell): 只读的 Local→Managed 会话上下文 fork**（@wenshao）
   在本地双轨融合模式下提供显式、需用户确认的 **Fork to Managed** 工作流，把进行中的本地 daemon 会话带入新的 Managed 会话，避免脆弱的全量历史搬移。

5. **[#20806](https://github.com/QwenLM/qwen-code/pull/20806) feat(serve): PR autofix 的自动 post-fix 代码审计流水线 + 模型回退路由**（@wenshao）
   为 Watch and Fix 工作流引入可选的修复后审计阶段与多模型 fallback 路由，用户/团队可通过 user 或 system 级配置自行开启。

6. **[#20717](https://github.com/QwenLM/qwen-code/pull/20717) feat(web-shell): 在 Session Overview 中批量为选中活跃会话切换模型**（@wenshao）
   会话概览展示当前模型，并支持按模型与渠道筛选（与 workspace、状态、搜索并列）；可选中单行或整个筛选组（含折叠的子会话）批量切换。

7. **[#20916](https://github.com/QwenLM/qwen-code/pull/20916) feat(web-shell): 桌面端推理强度移入模型悬浮卡，移动端改为滑块**（@callmeYe）
   在桌面与移动端 composer 工具栏恢复单一紧凑触发按钮 `Model · Effort`，移除桌面端拆分的 effort 触发按钮与底部内联 effort 条。

8. **[#20875](https://github.com/QwenLM/qwen-code/pull/20875) feat(web-shell): 桌面端模型与强度选择器支持悬浮打开**（@wenshao）
   悬浮 180ms 打开、两者间移动切换预览、移开 300ms 关闭，点击则固定面板。

9. **[#20817](https://github.com/QwenLM/qwen-code/pull/20817) feat(web-shell): 为已加载会话提供按需 Quick recap**（@wenshao）
   daemon 聊天头部书本图标打开只读 popover，摘引最近一条普通用户请求、最近一条已定稿的顶层 assistant 回复，以及当前运行时/审批状态。

10. **[#20876](https://github.com/QwenLM/qwen-code/pull/20876)[CLOSED] feat(web-shell): daemon 版本落后于运行中客户端时提示重载**（@wenshao）
    同源 daemon 运行版本与页面 JS bundle 不一致时，展示可关闭的紧凑重载横幅。

**其他值得关注**
- [#20837](https://github.com/QwenLM/qwen-code/pull/20837)（@callmeYe）：主对话每完成 10 次成功全文摘要后建议在新会话继续长任务，建议在 composer 空闲时弹出。
- [#20421](https://github.com/QwenLM/qwen-code/pull/20421)（@wenshao）：修复重启恢复账本里孤儿行让评审面板永久卡住、且无法执行或清除的问题，并加入持久化 dismiss。
- [#20609](https://github.com/QwenLM/qwen-code/pull/20609)[CLOSED]（@wenshao）：`qwen serve --managed` 与 daemon 前台选项对齐，开发者可直接在既有启动命令上加 `--managed`，无需外部反向代理。
- [#20889](https://github.com/QwenLM/qwen-code/pull/20889)[CLOSED]（@doudouOUC）：推迟仅含游标的 Hosted 事件摄取推送，直到出现公开 envelope、满 64 条批次、end marker、显式 drain/park 或 lease heartbeat 到期。

---

## 5. 功能需求趋势

- **Web Shell / Desktop 交互体验成为当前第一主线**：会话概览批量管理与筛选、模型与推理强度选择器（悬浮/滑块）、Quick recap、重载横幅、shell mode 可发现性——本日 15 个热门 PR 中绝大多数落在 web-shell。
- **Managed / Hosted 架构与 daemon 路线**：跨账号编排的外部记录接口（#20768）、Local→Managed 会话 fork（#20612）、`qwen serve --managed` 选项对齐（#20609）、Hosted 事件摄取性能优化（#20889）、`qwen serve` 独立成包追踪（#19476）。社区明显在推动 `serve` 从 CLI 内的实现块变成可独立演进的产品能力。
- **可访问性与 UI 一致性**：Care Mode 高对比度预设（v0.30.2）与 `prefers-reduced-motion` 支持（#20915/#20928）说明无障碍开始进入正式需求队列。
- **工具协议与可观测性**：MCP `tools/call` 携带 tool call id（#20830）、tool 定义与模型先验对齐（#18999）、hooks 的 `additionalContext` 传递（#14477）。
- **配额与计费可见性**：Qwen Subscription 每周额度展示（#19337）。
- **自动化工作流自举**：PR autofix 的 post-fix 审计与多模型 fallback（#20806）、长任务建议新开会话（#20837），显示项目在把自己的评审/修复流程产品化。

---

## 6. 开发者关注点

- **配置类缺陷长期未解最伤信任**：`providers.<id>.apiKey` 的环境变量引用「schema 推荐但代码不解析」（#17659）横跨多个 preview 版本仍是 P1，直接把「按文档配置」这条路堵死。
- **CI 噪音正在侵蚀信号**：本日 50 条更新 Issue 里大量是 `qwen-code-dev-bot` 的 Main CI 失败报告，且模板自带「Provisional——main 已推进，新跑完可忽略」的免责说明；其中 #14724 积压近两个月、788 条评论。开发者需要的是可归因的失败摘要，而不是逐次推送一条 Issue。
- **精确断言的路由/测试树极易腐化**：#20878 的「按顺序注册 135 条精确路由」测试一改路由就红，社区已出现多条测试硬化与 follow-up 单（#20923、#20894、#20891）。
- **工具调用的「幻觉参数」需要主动防御**：模型会稳定输出不存在的 `edit_file`（#18999），说明工具清单变更后需要同步清理提示词与示例。
- **状态新鲜度与缓存语义**：会话详情、重启恢复面板（#20661、#20421）反复出现「快照被当作现状」的问题，前端展示需要一个明确的 staleness 判定机制。
- **无障碍偏好被忽略**：系统级 `prefers-reduced-motion` 在 WebView 已上报但应用未消费（#20915，当日已有修复 PR），属于低成本高感知的修复面。

*注：以上所有版本号、Issue/PR 编号、评论数与发布内容均来自所给 GitHub 数据；部分 release note 正文为占位符，完整变更需查阅对应页面。*

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-16）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（下方链接指向数据中提供的 Issue/PR 链接）

## 1. 今日速览

过去 24 小时无新版本发布，但社区 issue 与 PR 活跃度较高：核心围绕 `prune_context` 工具的“可发现但不可调用／会失效缓存前缀”问题（#7770、#7810），以及 Windows 上 300+ 并发 `git.exe` 子进程导致 CPU 饱和的严重问题（#7809）。同时维护者一次性关闭了多项 0.10.5 的修复 PR（Windows 兼容、ACP 阻塞式工具钩子、子会话工具控制继承、技能历史与目录预览区分），并有 nightly 安全巡检报告因凭据未配置而受阻（#7811）。

## 2. 版本发布

无（过去 24 小时未发布新版本）。

## 3. 社区热点 Issues

> 说明：过去 24 小时更新的 Issue 共 6 条，以下按关注价值排序，全部为 OPEN 状态。

| 优先级 | Issue | 要点与重要性 | 社区反应 |
|---|---|---|---|
| ⭐⭐⭐ 高 | [#7809 300+ concurrent git.exe child processes saturate CPU while session is open on Windows](codewhale-hq/Codewhale Issue #7809) | 在普通 git 仓库中打开 TUI 会话即派生 300+ 并发 `git.exe`，进程占用 1000%+ CPU 数分钟，桌面端受影响。属严重性能／稳定性问题，Windows 用户风险最高。 | 1 条评论，0 👍（创建于 12-15，12-16 更新） |
| ⭐⭐⭐ 高 | [#7770 bug(tools): prune_context is discoverable but never dispatchable — loader/runner disagree on loaded state](codewhale-hq/Codewhale Issue #7770) | `prune_context` 可被发现却无法调用，每次调用被拒且错误提示的正是刚被拒绝的工具；loader 与 runner 对“是否已加载”判断不一致。已被标记 `agent-ready`、`status:awaiting-release`，说明修复已在途。 | 4 条评论，讨论最活跃的 issue |
| ⭐⭐ 中高 | [#7812 bug: v0.10.5 answers a single request multiple times and re-derives its plan on every step](codewhale-hq/Codewhale Issue #7812) | 0.10.5 上单个请求被多次应答，工具调用之间模型反复重新推导计划并输出短确认，属公开版本的功能性回归。 | 0 条评论（12-16 新建） |
| ⭐⭐ 中 | [#7810 bug(tools): prune_context can invalidate the cached prefix and has no opt-out](codewhale-hq/Codewhale Issue #7810) | `prune_context` 被宣传为压缩前释放上下文的方式，但无关闭选项且不缓存友好，会破坏前缀缓存 → 直接推高 token 成本与延迟。与 #7770 同源工具，值得合并审视。 | 0 条评论（12-16 新建） |
| ⭐⭐ 中 | [#7811 security sweep 2026-12-16](codewhale-hq/Codewhale Issue #7811) | 夜间安全巡检由 bot 提交；因 GitHub alert API 不可读，**报告明确声明这并非“零告警”结果**，`GITHUB_CODEWHALE_SECURITY_PAT` 未配置而使用默认凭据。属流程／凭据配置缺口。 | 0 条评论（12-16 新建） |
| ⭐ 低（但价值明确） | [#7808 enhancement: Preview which messages /purge will remove](codewhale-hq/Codewhale Issue #7808) | 请求在执行 `/purge` 前预览将被删除的消息；作者用两组各五次同短对话实验指出最新确认信息被移除的情况，指向可预期／可回退的上下文管理。 | 2 条评论 |

## 4. 重要 PR 进展

> 过去 24 小时更新的 PR 共 12 条，其中 8 条 **CLOSED**、1 条 **OPEN**、3 条为 dependabot 依赖升级（已关闭）。

**开放中**

- [#7764 feat(session): conversation-scoped session roles](codewhale-hq/Codewhale PR #7764) — OPEN。会话可带命名角色（如 "code reviewer"、"implementer"），注入缓存稳定的 constitution 前缀（`Blocks[0]`），并在该会话生命周期内保持固定、不再变动。值得关注：这是与“前缀缓存稳定”方向直接呼应的架构级功能，也与 #7810 的缓存失效问题形成对照。

**已关闭的核心修复（均为 0.10.5 相关的维护者提交）**

- [#7804 Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker](codewhale-hq/Codewhale PR #7804) — 三项 Windows 修复：只读插件快照在退役时因 `EPERM` 失败（活动快照为只读且权限受限）、PowerShell 不在 PATH、Python checker。来源为 Windows Server 2022 上的 0.10.5 认证测试，与 #7809 的 Windows 问题同属一个验证窗口。
- [#7801 fix(runtime): enforce blocking tool hooks for ACP turns](codewhale-hq/Codewhale PR #7801) — ACP turn 现可获得工作区绑定的线程钩子执行器，阻塞式 `tool_call_before` 钩子能在改动文件前拒绝调用；ACP 完成／错误监控与结构化 Review 保持原有行为。
- [#7799 fix(engine): preserve parent tool controls in child sessions](codewhale-hq/Codewhale PR #7799) — 子会话继承父级 feature 与工具控制：禁用 `write`／`write_file` 会同时移除两个别名，允许写入的子会话保留两者；`[features] shell_tool = false` 现在会移除 shell 工具。
- [#7797 fix(engine): avoid self-referential tool suggestions](codewhale-hq/Codewhale PR #7797) — 从模糊工具名建议中排除精确（大小写不敏感）目录匹配，避免把因 dispatch 策略被阻塞的工具“建议回自己”作为恢复路径。**与 #7770 的“同工具自我建议”症状高度相关。**
- [#7805 fix(tui): distinguish skills history from catalog previews](codewhale-hq/Codewhale PR #7805) — 将活跃父级 `skills_context` 历史与零静态 token 的 Available skills 预览分开报告；Doctor 明确说明其无实时会话历史，并同步冻结诊断 fixture 与英／简中文本。
- [#7800 docs(zh_hans): cover the desktop app and bring 19 pages up to date](codewhale-hq/Codewhale PR #7800) — 更新 19 个简体中文文档页面并覆盖桌面应用；文中明示由 AI 撰写并由另一 AI 对照英文复核，邀请母语者审阅，包含具名→已命名、未翻译 `agent` 等术语修订。中文本地化投入的真实进展。

**依赖升级（已关闭，低关注价值）**

- [#7683 bump codewhale-hq/Codewhale 836ba652 → c3330dc3](codewhale-hq/Codewhale PR #7683)
- [#7773 bump dtolnay/rust-toolchain 1.100.0 → 1.120.0](codewhale-hq/Codewhale PR #7773)
- [#7681 bump scripts/github-action/publish 43c87b45 → 0c95c032](codewhale-hq/Codewhale PR #7681)
- [#7644 build(deps-dev): bump gt 2.22.4 → 2.28.5 in /web](codewhale-hq/Codewhale PR #7644)
- [#7645 chore(deps-dev): bump wrangler 4.161.0 → 4.169.0 in /web](codewhale-hq/Codewhale PR #7645)

## 5. 功能需求趋势

从本轮 6 条 issue 与相关 PR 可提炼出四个明确方向：

1. **上下文管理与缓存友好性（最集中）** — #7770、#7810 均指向 `prune_context`，叠加 #7808 的 `/purge` 预览需求与 #7764 的“缓存稳定 constitution 前缀”设计，社区正在要求上下文回收机制**可知、可控、可预见且不破坏前缀缓存**。
2. **Windows 平台稳定性与性能** — #7809（300+ 并发 `git.exe`、1000%+ CPU）与 #7804（只读插件快照 `EPERM`、PowerShell PATH、Python checker）显示 Windows 是当前 0.10.5 认证与用户反馈的主要战场。
3. **可靠的运行时／工具策略执行** — #7797 修正自我建议、#7801 强制阻塞式钩子、#7799 让子会话继承工具控制，反映社区对“工具被禁用就真的不可用且不被误建议”的一致预期。
4. **面向中文用户的本地化** — #7800 一次性更新 19 个中文页面并覆盖桌面应用，是继英文文档后的本地化推进；issue 模板亦为双语。

（本轮数据中没有出现 IDE 集成或新模型支持相关的请求，故不作推断。）

## 6. 开发者关注点

- **工具调用失败的错误信息自相矛盾**：`prune_context` 被拒时错误信息反而建议调用同一被拒工具（#7770、#7810），叠加 #7797 的修复，说明“工具可见性／可调用性／建议逻辑”三者不一致是当前最影响信任的设计缺陷。
- **token 与计算成本**：`prune_context` 无 opt-out 且破坏缓存前缀（#7810），与大模型多步反复重推导（#7812）共同构成浪费型行为，需要默认安全且可关的开关。
- **不可预期的数据删除**：`/purge` 缺少删除前预览（#7808），作者以重复实验举证“最新确认信息被移除”，属数据安全与用户信任问题。
- **Windows 资源失控**：普通仓库即可触发数百并发 git 子进程（#7809），缺少并发上限或背压机制。
- **版本回归风险**：0.10.5 单请求多次应答、每步重推计划（#7812）由非维护者首次报告、尚无评论，建议尽快 triage。
- **安全巡检流程缺口**：alert API 不可读导致巡检结论不成立，需配置专用 PAT（#7811）；当前不能将夜间巡检视为零告警。
- **文档本地化质量把关**：中文文档由 AI 生成、尚无母语者终审（#7800），术语一致性仍需人工确认。

*说明：本文所有条目均严格取自所提供的 GitHub 数据；数据中未提供的信息（如评论数 "undefined"、👍 为 0、具体 release 内容等）未作补充或推测。*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*