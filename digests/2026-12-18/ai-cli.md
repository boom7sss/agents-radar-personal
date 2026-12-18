# AI CLI 工具社区动态日报 2026-12-18

> 生成时间: 2026-12-18 16:17 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-18

## 1. 生态全景

当前 AI CLI 工具已进入"功能对齐完成、转向可靠性与治理"的阶段：各工具普遍具备子代理、MCP、沙箱、会话管理等基础能力，竞争焦点从"能不能做"转向"做得是否可信"。今日最集中的信号是**配额计量与错误语义的可信度**——Codex 的容量/额度争议（#43337 96 评论、#68137 76 👍）、Claude Code 的配额状态缺陷（#118503、#118406）、Gemini CLI 的"误报成功"（#22323），指向同一诉求：额度提示必须与实际生效一致、失败必须可机器判定。另一条主线是**权限与沙箱语义精确化**，从 Claude Code 的参数级 MCP deny/ask 规则，到 Codex 的父目录替换检测，再到 Gemini 的命令白名单收紧，权限粒度正在从"工具级"下沉到"参数级/路径级"。同时各社区对**静默行为**容忍度显著下降：静默解码 `\uXXXX`、静默降级技能、静默返回空输出并以退出码 0 结束，均被当作破坏信任的缺陷而非体验瑕疵。整体看，生态仍处高频迭代期（Claude Code、Codex、OpenCode 均有多条稳定性回归），但技术投入重心正从功能扩张转向数据完整性、状态一致性与可观测性。

## 2. 各工具活跃度对比

| 工具 | Issues（今日摘要） | PR（今日更新） | Release | 活动强度 |
|---|---|---|---|---|
| Claude Code | 10 条精选 + 3 条补充 | 1 条（#68423 仅更新） | v2.1.352（`/code-review --stack`、MCP 单参数 deny/ask） | 高（讨论热度最高，PR 极低） |
| OpenAI Codex | 10 条主要 + 6 条补充（最高 96 评论） | 10 条（均 CLOSED，均为 bot 提交） | rust-v0.179.0 正式版 + 多条 alpha（无变更说明） | 高（讨论与 PR 双活跃） |
| Gemini CLI | 10 条（5 条 P1/P2 带 `area/agent`） | 10 条（含 1 条安全 PoC #30906） | 3 个：nightly.20261218、preview.1、0.74.1 | 高（核心稳定性 + 安全并进） |
| GitHub Copilot CLI | 10 条（35 条更新） | 0 条 | 3 个补丁：v1.0.129-3/4/5 | 中高（升级回归为主） |
| OpenCode | 10 条主要 + 4 条补充 | 10 条（桌面端 perf/refactor 密集） | 2 个：v2.6.4、v2.6.3 | 高（发布后即暴露回归） |
| Pi | 10 条主要 + 10 条补充 | 10 条（多为 CLOSED） | 无 | 中高（错误处理语义集中） |
| Qwen Code | 10 条 | 10 条（serve/web-shell 性能密集） | v0.30.6 + SDK v0.1.57（无 changelog 正文） | 中高（CI 噪声 + 性能优化） |
| DeepSeek TUI | 4 条（全部 0 评论 0 👍） | 9 条（含 2 条 CLOSED） | 无 | 低（互动数据缺失） |
| Kimi Code CLI | 无活动 | 无活动 | 无 | 无 |

> 注：PR 评论数在部分工具源数据中缺失（Qwen Code、DeepSeek TUI），表格仅反映条目数量，不代表质量密度。

## 3. 共同关注的功能方向

**① 配额/成本计量可对账**（覆盖面最广）
- Codex：#43337（账号级容量报错但周额度可用，96 评论）、#68137（Chat/Work 合并后用量 12% 对应 token 减少 51%、Max effort 占比 98.2%→47.9%，76 👍）、#67784（周额度数小时耗尽）
- Claude Code：#118503（周度 all-models 未重置）、#118406（"月度限额"实为 5 小时限额）、#96543（`statusLine` 缺少 `rate_limits`）
- OpenCode：#59818（还原成本/限额详情面板）、#63712（基于时间的定价与 fallback）
- Copilot CLI：#5220（Claude prompt cache 5 分钟 TTL 过短，29 👍）

**② 权限与沙箱语义精确化**
- Claude Code：v2.1.352 MCP 单参数 deny/ask；#83497（沙箱 deny-write 占位符产生未跟踪文件）
- Codex：PR #69068（检测父目录替换以收敛沙箱逃逸面）、#69097（Windows 目标预校验）、#50120（命名权限配置被审批模式覆盖）、#42398（只读沙箱中仍要求写权限）
- Gemini CLI：#30926（收紧 commandSafety 白名单）、#30922（trusted_hooks 校验）、#30917（文件夹信任联动沙箱）、#22672（劝阻 `git reset --force`）
- Copilot CLI：#5580（IP 已白名单仍阻断）、#5783（autopilot 下已批准操作被静默拒绝）、#5799（会话恢复沿用旧 MCP 身份）

**③ 静默失败与错误语义**
- Pi #13319（DeepSeek HTTP 200 + `stopReason: length` + 0 字节输出且退出码 0）、#13312（终止性 HTTP 被重试）、#11071（provider 失败元数据缺失）
- Gemini CLI #22323（子代理 MAX_TURNS 误报 GOAL 成功）、#30884（非交互模式上下文溢出时静默结束）
- Claude Code #74260（文本块静默丢弃、不写入 transcript）
- DeepSeek TUI #7822（示例命令跑不通却称已运行）

**④ 后台/长时执行的健壮性**
- Gemini CLI：PR #30929（取消失败导致流挂起）、#30927/#30928（PID 复用导致日志冲突，两人独立定位）、#30924（超长单行日志截断失真）、#22465（交互式提示挂死）
- Pi #13264（provider 目录过期）、#13309（codemode 回合中断需人工介入）
- Codex #69151（陈旧任务关闭已恢复的 turn）

**⑤ 上下文与工具调用经济学**
- Gemini CLI #19561（Tactful Extraction，逐轮 token 预算 36.6k）、#22745/#22746（AST 感知读取）、#24246（工具数超限返回 400）
- Pi #12803（压缩保留远超 keepRecentTokens）、#13304（失败文件读取写入摘要）
- Copilot CLI #5517（PDF 按编码体积估算，620k vs 31k）
- OpenCode #70503（过期会话回放约 1.4M 字符）

**⑥ 子代理/扩展可组合性**
- Gemini CLI：#22323、#21968（模型不主动调用 skills/子代理）、#22601（评测）、#22598（轨迹分享）
- Pi #12770（共享 ModelRuntime 的虚拟模型重复注册冲突）、#12955（扩展上下文构造器）、#13318（扩展观察 follow-up）
- Codex #68860（列表可选但 subagent 被拒）、#65305（治理规则作为 Agent 一等原语的 RFC）

**⑦ TUI/终端渲染与交互打磨**
- Codex：`Ctrl+X o` 隐藏侧边栏、Vim 风格复制、select 模式打开链接（v0.179.0）
- OpenCode：#72109（`Allow once`/`Deny` 被折叠进下拉反而引导永久授权）、#54737（输入框 Markdown）、#72992（本地图片预览）
- Pi #10862/#13255/#13150/#13303（光标列、滚动锚定、ANSI 反色溢出、OSC 8 链接）
- DeepSeek TUI #7820（活动行折行替代截断）、#7825（语音配置）
- Claude Code #112753（AskUserQuestion 卡片支持语音作答）

**⑧ MCP 生态成熟度**
- Qwen Code #13632（响应 `tools/list_changed` 刷新工具列表）、#19577（serve/ACP 支持 `tools.executionSandbox`）
- Copilot CLI #5793（动态 MCP 工具 + 换模型报 400）、#5799、#5659（OTel 生命周期事件信息不足）、#5765（浏览器场景优先用 WebMCP）
- OpenCode #1492（MCP 客户端遇 401 不启动认证流程，已关闭）
- Gemini CLI nightly（MCP 发现错误快速失败 + 发现超时独立配置）

## 4. 差异化定位分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code | DeepSeek TUI |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | TUI 陪伴类体验 + 代码评审 + 参数级权限 | Rust CLI + 沙箱安全 + 云端会话/任务 | 子代理体系 + 命令安全 + 沙箱 | 企业权限/目录访问 + 多账号隔离 | 桌面端信息架构 + 模型路由策略 | 多 provider 抽象 + 扩展 API | 1.x 事件驱动内核 + Managed Agent 服务端 | 云工作区交接 + OpenAI 兼容 provider 扩充 |
| **目标用户** | 交互式重度个人用户、评审工作流 | 关注安全边界的工程团队、云端协作用户 | 多代理编排、CI/脚本化用户 | 企业环境、受策略管控用户 | 需多模型/多端（Web/移动）访问的用户 | 扩展开发者、多模型切换用户 | 服务端部署、IDE 集成用户 | 早期采用者、本地 provider 生态搭建者 |
| **技术路线** | 在单一产品内做高密度特性叠加（daily/nightly 级发布） | Rust 原生 + bubblewrap 沙箱 + 多环境路径所有权模型 | 版本 train（nightly/preview/stable）+ cherry-pick 同步补丁 | 补丁式快速修复，无 PR 走廊 | desktop crate 拆分（`*Host` 解耦）+ perf 密集优化 | 严格错误契约 + compaction 正确性 | tracking issue 驱动的架构重构 | 规模最小，PR 驱动 |
| **代表性独特信号** | `/buddy` 移除引发 276 评论请愿（变更透明度问题） | 96 评论的账号级容量争议持续三个月 | 子代理"误报成功"为首要 P1 | Intel Mac dyld 启动失败 + Gatekeeper 长期拦截 | 2.6.4 内存以 3–5 MB/s 增长 | 空输出 + 退出码 0 的静默失败 | 139 评论的 CI 体积 ratchet 长尾讨论 | 4 条 Issue 全部零互动 |

**关键差异解读：**
- **安全成熟度分层明显**：Codex 的 PR 主线是沙箱逃逸面收敛（父目录替换检测、Windows 目标预校验），其严格校验在社区未见反对；Gemini CLI 同步收紧命令白名单与配置校验；Claude Code 侧重粒度（参数级权限）；OpenCode 的焦点反而是 UX 安全默认值争议（#72109）。
- **对"未知状态"的处理哲学不同**：Codex 走"加校验"，Pi/Gemini 走"让失败可判定"，DeepSeek TUI 走"暴露更多上下文"（#7820 折行），Claude Code 目前仍在追平数据完整性（`\uXXXX`、文本块丢失）。
- **分发与平台适配成熟度**：Copilot CLI 的痛点集中在安装/签名链路（Gatekeeper、Intel Mac、EFS 加密导致插件全挂）；Codex 的痛点集中在 Windows 路径与 Store 分发；DeepSeek TUI 体现在 Windows 目录联结下的技能静默降级。

## 5. 社区热度与成熟度

**社区热度排序（按可见讨论量与点赞）：**
1. **Codex** — #43337（96 评论）、#57641（57 👍）、#68137（76 👍）三条高热度并存，且从创建到持续三个月，说明 issue 有长尾生命力而非一次性爆发。
2. **Claude Code** — 单条讨论上限最高（#45596 276 评论/1211 👍、#114233 259 评论/356 👍），但今日仅 1 条 PR 更新，讨论与工程产出严重不对称。
3. **OpenCode** — #45278（58 评论、36 👍）为单一最高，但该议题是支付被拒，与代码无关；技术上 PR 侧当日有 2 条 perf + 3 条 refactor，工程推进速度居前。
4. **Gemini CLI** — P1 议题密集（#22323、#21983、#22186），且有独立安全报告（#30906），维护响应体感较快（#13309 类当天创建即关闭的模式多在 Pi/OpenCode 出现）。
5. **Copilot CLI** — 35 条 issue 更新但 PR 为 0，处于"只收反馈不落码"的窗口；#5220 以 29 👍 高居成本类需求。
6. **Qwen Code** — 讨论量被 CI bot 报告占据（#19676 139 评论、#20732 80 评论），真实技术讨论密度低于表面数字，但 1.x 架构 tracking issue（#17045、#19476）均为 P1。
7. **Pi** — 13 条 PR、28 条 Issue 更新，但多为 1–4 评论的中小议题，属于"小而快"的维护节奏。
8. **DeepSeek TUI** — 4 条 issue 全部零评论零点赞，社区规模与观测样本不足以支撑优先级判断。
9. **Kimi Code CLI** — 无活动。

**成熟度判断：**
- **快速迭代期**：Claude Code（日更发布、讨论极热但 PR 稀少）、OpenCode（发布后立即暴露内存/排序回归，说明改动幅度大）、Copilot CLI（1.0.128 破坏性变更未留兼容期）。
- **收敛期**：Codex（PR 主题高度统一于沙箱安全，多为 CLOSED，bot 集中提交）、Gemini CLI（多版本 train 同步同一补丁，流程化程度高）。
- **架构过渡期**：Qwen Code（1.x loop kernel 落地 + serve 拆包，大量 P1 tracking）。
- **早期**：DeepSeek TUI（尚无社区互动数据）。

## 6. 值得关注的趋势信号

**信号 1：额度可信度成为用户信任的硬约束，而非"计费问题"。**
Claude Code（#81703、#118503、#118406）、Codex（#43337、#43375、#67784、#68137）、OpenCode（#45278 支付被拒，58 评论/36 👍）在短时间内产生同类反馈。Codex #68137 之所以获得 76 👍，恰恰因为它是"可核对证据"的形式（12% 用量 vs 51% token 下降、Max effort 占比 98.2%→47.9%、重置日期变化）。
**对开发者的参考价值**：若你的产品暴露用量/额度信息，应提供可对账的明细与一致的状态来源；单一聚合百分比在不同窗口（5 小时/周/月）间复用同一措辞会直接引发信任事件。

**信号 2："静默行为"已从体验问题升级为可靠性问题。**
Claude Code 的 `\uXXXX` 静默解码（#72957、#116688）与文本块静默丢弃（#74260）、Windows 反斜杠减半（#85856）、Codex/OpenCode/Pi 的静默降级（#3823 `xhigh`→`medium`、DeepSeek TUI #7818 技能降级为 explicit-only）、Copilot CLI #5774 的严格校验拒绝官方文档字段——共同特征是"输入/输出在不被察觉的情况下被改写"。
**参考价值**：多带 `has repro` 标签的此类缺陷应优先于新功能；参数编码类问题的家族化（同一根因在多个工具多处复现）说明需要对"内容经过的每一层解析"建立转义保护约定。

**信号 3：权限粒度正在下沉，且"规则被隐式改写"不被接受。**
Claude Code v2.1.352 将 MCP 权限收窄到单个参数；Codex 的父目录替换检测与 Windows 预校验说明攻击面建模在细化；同时 #50120（命名权限配置被替换为通用审批模式）、#42398（只读环境仍要求写权限）、#5783（已批准操作在自主模式下被静默拒绝）表明"配置不按配置生效"是当前主要不满。
**参考价值**：权限系统的设计目标应是可预测性 + 最小副作用；Copilot CLI 的审批既"反复请求"（#5753）又"静默拒绝"（#5783），是审批记忆缺失的正面案例。

**信号 4：多环境/远端路径必须有身份，这是新一轮正确性边界。**
Codex 当日 5 条 PR（#69103、#69126、#69076、#69144、#69097）构成清晰主线：跨环境图片路径可能指向本地无关文件、补丁缩短路径会让远程目标像本地、Windows 路径在句柄校验前就可能触发 IPC。OpenCode #72939（同一 server 多受信任 URL 以在 LAN/公网切换）向同一方向。
**参考价值**：任何"路径即字符串"的假设在云端/多机/多 OS 场景下都会失效，路径需携带环境身份。

**信号 5：错误需要结构化契约，而非文本或空输出。**
Pi 的三条线索（#11071 结构化失败元数据、#13312 终止性 HTTP 不被重试、#13319 空输出 + 退出码 0）与 Gemini CLI 的 #30884（非交互模式上下文溢出静默结束）指向同一设计原则。
**参考价值**：对 CI/脚本化用户，返回码与 `stopReason` 是唯一的判定依据；缺少可重试性标记会在两端同时出错——终止性错误被重试、瞬态错误被当作终态。

**信号 6：上下文压缩正在成为质量与成本的关键变量。**
Pi #12803（推理模型 `store: false` 时 `thinkingSignature` 使 `estimateTokens` 失准，压缩保留量远超 `keepRecentTokens`）、#13304（失败的文件读取被写入摘要，模型后续"以为读过文件"）、Copilot CLI #5517（620k 估算 vs 31k 实际触发无谓压缩）、Gemini CLI #19561/#22745（token 预算与 AST 感知读取）、OpenCode #70503（1.4M 字符回放）。
**参考价值**：压缩摘要的正确性直接决定多轮任务的结果质量，需对"摘要内容来源"做有效性校验，而非仅控制长度。

**信号 7：CI 与测试基建本身已成为瓶颈。**
Qwen Code #10908 给出量化基线：`collect` 2223s vs `test` 1372s（模块导入成本主导而非调度）；#19676 因文件体积 ratchet 累积 139 评论；bot 自动报告的 "Provisional" 免责说明降低了信号密度。Gemini CLI 亦长期存在大量 `status/need-retesting` / `need-information` 停留。
**参考价值**：当维护窗口被 CI 噪声占据时，真实缺陷（如 Pi 的静默失败、Gemini 的 P1 子代理误报）会延迟暴露；建议对 bot 报告做聚合而非逐条开 issue。

**信号 8：子代理结果的可信度是下一个信任缺口。**
Gemini CLI #22323（MAX_TURNS 中断仍返回 `status: "success"` / `Termination Reason: "GOAL"`）与 #21968（模型不主动调用 skills/子代理）构成双向问题：既要不被误报成功，也要能被自发使用；Codex #68860（列表可选但 subagent 启动被拒）说明模型/能力矩阵的 UI 与后端状态需要收敛。
**参考价值**：在引入子代理编排时，终止原因语义应先于编排能力定型——否则上层流程与用户的判断都会被系统性地误导。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills，数据截止 2026-12-18。说明：本次提供的 PR 榜单中评论数字段均缺失（`undefined`），因此 PR 的“热度”判断依据更新时间活跃度、仍为 OPEN 状态、以及其在 Issues 中的关联讨论。

---

## 1. 热门 Skills 排行（PR，按关注度参考排序）

1. **Pyxel 复古游戏开发 Skill** — PR [#525](https://github.com/anthropics/skills/pull/525)（作者 kitao，OPEN）
   为 `example-skills` 插件新增 Pyxel Skill，覆盖 Python 2D 游戏的构建、调试与试玩，包括像素艺术、动画精灵、tilemap 与 Pyxel Cube。该 PR 创建于 2026-03-05，最近一次更新为 2026-12-13，是全榜单生命周期最长且仍在推进的 PR 之一，反映社区对“游戏/创意类 Skill”的持续兴趣。

2. **document-typography 文档排版质量 Skill** — PR [#514](https://github.com/anthropics/skills/pull/514)（作者 PGTBoos，OPEN）
   针对 AI 生成文档的常见排版缺陷：孤词换行、孤行标题、编号错位。创建于 2026-03-04，与 #525 同属早期批次，说明“文档输出质量”是社区最早且最稳定的诉求。
   关联 Issue：[#2064](https://github.com/anthropics/skills/issues/2064)（theme-factory 描述未说明何时使用）亦指向同一方向。

3. **md2video-audio 文档转视频 Skill** — PR [#1703](https://github.com/anthropics/skills/pull/1703)（作者 70v-Yoyo，OPEN）
   零成本将 Markdown 直接编译为带类人语音配音的 MP4 视频，属于“内容链路扩展”类提案（文档 → 视频）。

4. **scnet-hpc 高性能计算集群 Skill** — PR [#1615](https://github.com/anthropics/skills/pull/1615)（作者 lql341，OPEN）
   通过 profile 化 SSH 与 Slurm 工作流操作 SCNet HPC 集群，覆盖连接、分区、内存、模块与加速器配置。属于典型的“垂直基础设施”类 Skill。

5. **notion-spec-to-implementation + quantitative-resume-auditor** — PR [#1245](https://github.com/anthropics/skills/pull/1245)（作者 mrdesouzaphd-cmyk，OPEN）
   将产品/技术 spec 拆解为 Notion 实现任务（含验收标准），并附带简历量化审计 Skill。属“工作流自动化 + 规格→任务”组合提案，最近更新 2026-10-15。

6. **proofcore-contract-auditor 智能合约审计 Skill** — PR [#1771](https://github.com/anthropics/skills/pull/1771)（作者 ProofCore-Protocol，OPEN）
   面向 Web3 开发者，对 Solidity / Rust 合约做静态分析并将审计证明锚定到 TON 区块链。代表安全审计与链上存证方向的社区提案。

7. **mcp-builder 适配 mcp>=2 修复** — PR [#1742](https://github.com/anthropics/skills/pull/1742)（作者 Kuldeeep18，OPEN，Fixes #1668）
   修复 mcp>=2.0.0 中 `streamablehttp_client` 更名为 `streamable_http_client`，且自定义 HTTP header 需通过 `create_mcp_http_client` / `http_client` 配置的问题。生态基础设施类变更。

8. **skill-creator 触发评估修复系列** — PR [#1298](https://github.com/anthropics/skills/pull/1298)（作者 MartinCajiao，OPEN，最近更新 2026-09-16）
   隔离触发评估、修复 Windows 下子进程管道 `select()` 失败、避免无关工具中断扫描、并阻止运行时失败被误判为“未触发”。与 Issue [#556](https://github.com/anthropics/skills/issues/556)、[#1352](https://github.com/anthropics/skills/issues/1352)、[#1383](https://github.com/anthropics/skills/issues/1383) 构成同一问题簇。

---

## 2. 社区需求趋势（来自 Issues）

- **信任边界与安全（最热议题）** — [#492](https://github.com/anthropics/skills/issues/492)（47 评论，👍3，2026-03-02 创建，2026-12-17 仍在更新）
  社区 Skill 以 `anthropic/` 命名空间分发，冒充官方 Skill，导致用户可能向非官方 Skill 授予高权限。该议题热度最高、跨度最长，是整个生态当前最受关注的治理问题。

- **组织内 Skill 共享与分发** — [#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）
  目前需下载 `.skill` 文件并通过 Slack/Teams 传递、同事手工进入 Settings > Capabilities 上传，社区要求共享 Skill 库或直接共享机制。

- **Skill 评估/触发可靠性（skill-creator 质量）** —
  [#556](https://github.com/anthropics/skills/issues/556)（13 评论，👍7，`run_eval.py` 下 `claude -p` 0% 触发率）、
  [#1352](https://github.com/anthropics/skills/issues/1352)（6 评论，👍3，并行 worker 交叉匹配 skill UUID 导致系统性假阴性）、
  [#1383](https://github.com/anthropics/skills/issues/1383)（5 评论，六项可复现问题，含 layout 不兼容、delta 反转、Windows 触发评估失效、skill shadowing）、
  [#202](https://github.com/anthropics/skills/issues/202)（8 评论，已关闭，认为 skill-creator 更像开发者文档而非可执行 Skill 指令）。
  这是唯一形成“Issue 簇 + 多个修复 PR”的领域，说明评估工具链已成为社区实际开发流程的瓶颈。

- **上下文成本与 Token 效率** — [#1487](https://github.com/anthropics/skills/issues/1487)（5 评论）
  `claude-api` Skill 单次 tool call 即注入约 156k tokens，直接耗尽上下文窗口。与 #202 的“skill-creator 过于冗长、浪费 token”指向同一痛点：Skill 的 token 预算控制。

- **跨平台兼容性（Windows 优先）** —
  [#1120](https://github.com/anthropics/skills/issues/1120)（`xlsx` recalc.py 在 Windows 崩溃于未保护的 `socket.AF_UNIX` 访问）、
  #1383 与 #1298 中的 Windows 子进程/管道问题。Windows 兼容问题是文档类 Skill 的集中故障源。

- **插件重复安装导致 Skill 重复** — [#189](https://github.com/anthropics/skills/issues/189)（6 评论，👍9）
  `document-skills` 与 `example-skills` 安装后内容相同，造成 Claude Code 上下文窗口中出现重复 Skill。

- **新 Skill 方向提案** —
  [#1329](https://github.com/anthropics/skills/issues/1329)（compact-memory：用符号化记法压缩长时间运行 agent 的状态）、
  [#1385](https://github.com/anthropics/skills/issues/1385)（Reasoning Quality Gate Pipeline：任务前校准 → 对抗式审查 → 交付验证）、
  [#412](https://github.com/anthropics/skills/issues/412)（agent-governance：策略执行、威胁检测、信任评分、审计轨迹，已关闭）。
  共同方向为 **Agent 自身的状态管理、质量门控与治理/审计**。

- **非 Skill 但高互动议题** — [#1143](https://github.com/anthropics/skills/issues/1143)（7 评论，👍22，要求支持修改账户邮箱以避免工作区数据丢失）与 [#62](https://github.com/anthropics/skills/issues/62)（10 评论，用户 12 个 Skill 全部消失）。二者属平台层诉求，但 #62 直接关系到 Skill 存储可靠性，对生态信任有影响。

---

## 3. 高潜力待合并 Skills（活跃 OPEN PR）

| PR | Skill / 变更 | 活跃度与落地信号 |
|---|---|---|
| [#525](https://github.com/anthropics/skills/pull/525) | Pyxel 复古游戏开发 | 2026-12-13 更新；创建已逾 9 个月仍活跃，属“长期维护型”提案 |
| [#1975](https://github.com/anthropics/skills/pull/1975) | pptx `thumbnail.py` 拒绝 `--cols` < 1 | 2026-12-12 更新；定位明确、Fixes #1809，低风险小改动 |
| [#1796](https://github.com/anthropics/skills/pull/1796) | skill-creator 打包时排除自身输出归档 | 2026-12-12 更新；修复输出目录位于 skill 内时的自包含问题 |
| [#1730](https://github.com/anthropics/skills/pull/1730) | academy-guide 替换 2 个 404 链接 | 2026-12-02 更新；已用 `curl -sIL` 验证 HTTP 200，纯文档修复 |
| [#1681](https://github.com/anthropics/skills/pull/1681) | skill-creator 支持 `package_skill.py` 直接执行 | 2026-11-19 更新；修复 `ModuleNotFoundError: scripts.quick_validate` |
| [#2019](https://github.com/anthropics/skills/pull/2019) | xlsx 解析 worksheet 级 defined name 与别名 | 2026-11-03 更新；修复 `external_links_at_risk` 假阴性，Fixes #2013 |
| [#2108](https://github.com/anthropics/skills/pull/2108) | 文档类 Skill 快照状态与同步关系说明 | 2026-11-03 更新；引用可验证导出里程碑 #1447 / #330，澄清 README |
| [#1980](https://github.com/anthropics/skills/pull/1980) | webapp-testing 移除 `shell=True` | 2026-11-01 更新；安全修复，移除未消毒命令字符串进 shell 的风险 |
| [#1792](https://github.com/anthropics/skills/pull/1792) | docx 将 LibreOffice 超时报为错误并校验输出 | 2026-11-01 更新；仅在确认输出无 `w:ins`/`w:del` 修订标记后才报成功 |
| [#1997](https://github.com/anthropics/skills/pull/1997) | skill-creator 正确解析 YAML frontmatter 标量 | 2026-10-19 更新；手工去引号/拼接续行导致元数据与 YAML 不一致 |
| [#1977](https://github.com/anthropics/skills/pull/1977) | algorithmic-art `wrapAround()` 修正 | 2026-10-18 更新；改用处理负数的取模，结果落入 `[0, max)`，Fixes #1897 |
| [#1976](https://github.com/anthropics/skills/pull/1976) | webapp-testing 正确上报 textarea / select | 2026-10-18 更新；`text` 回退仅用于 input，Fixes #1891 |

**共同特征**：名单中多数为“带明确 Fixes #xxx”的小粒度缺陷修复（多为作者 gerardrecinto、Kuldeeep18 等人的系列提交），而非新 Skill。判断上，**这批 PR 的落地概率显著高于新 Skill 提案**——它们风险低、定位清晰、且直接对应已有 Issue；而 #1703、#1771、#1615、#1245 等新 Skill 提案缺少可见的评审互动信号，落地不确定性更高。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求不是“要更多 Skill”，而是“让既有 Skill 可信、可衡量、可分发”——信任边界（官方命名空间被冒用）、触发评估的可靠性（评估工具链系统性假阴性）、跨平台稳定性（Windows）与组织内共享，四者共同指向 Skill 从“demo 集合”走向“可运营资产”的治理与工程化需求。**

---

# Claude Code 社区动态日报 · 2026-12-18

数据来源：github.com/anthropics/claude-code

---

## 今日速览

今日发布 **v2.1.352**，为 `/code-review` 增加 `--stack` 堆叠分支批量评审能力，并支持在 settings 中针对单个 MCP 工具参数配置 deny/ask 规则。过去 24 小时社区讨论集中在两个高热度议题上：`/buddy` 技能被移除的社区请愿（276 评论、1211 👍）与 Claude in Chrome 封禁 amazon.com 的回归问题（259 评论、356 👍）；在技术上，多个“工具参数静默解码 `\uXXXX` 导致内容篡改”的缺陷长期反复出现，可能带来隐患。

---

## 版本发布

### v2.1.352

- 新增 `/code-review --stack`：一次运行评审当前分支及它堆叠的上游分支，发现按分支分组；配合 `--comment` 时，每条发现会发到各自分支的 PR 上。
- 支持在 settings 文件中针对 **单个 MCP 工具参数** 设置 deny 与 ask 规则，可将权限控制范围缩小到某个参数。

---

## 社区热点 Issues（10 条精选）

**1. #45596 [OPEN] 恢复 `/buddy` — 社区联合请愿**
标签：duplicate / enhancement / area:tui / area:skills ｜ 276 评论 ｜ 👍 1211
`/buddy` 在 v2.1.97 中无 changelog 说明地消失，社区认为这是“同伴”功能的移除，并持续请愿恢复。这是当日互动量最高的议题，反映用户对 TUI 陪伴类功能的情感依附与对变更透明度的不满。
https://github.com/anthropics/claude-code/issues/45596

**2. #114233 [OPEN] Claude in Chrome 自 12-05 起全面封禁 amazon.com**
标签：bug / platform:macos / regression / area:chrome ｜ 259 评论 ｜ 👍 356
访问任何 amazon.com 地址（含 Amazon Ads、KDP 报表、商品页）都会返回 “not allowed due to safety restrictions”，而 12-04 晚仍正常。对电商运营类工作流影响严重，回归性质明确。
https://github.com/anthropics/claude-code/issues/114233

**3. #74260 [OPEN] 助手文本块被静默丢弃，未写入 transcript**
标签：bug / has repro / 多平台 / area:tui / area:core / data-loss ｜ 36 评论 ｜ 👍 30
在 adaptive thinking 模型下，文本块后若同一轮继续 thinking，文本就不会被渲染，也不会出现在 transcript JSONL 中。属数据丢失级别问题，跨 macOS / Windows / Linux。
https://github.com/anthropics/claude-code/issues/74260

**4. #85856 [CLOSED] Windows/Git Bash 下 Bash 工具静默将反斜杠数量减半**
标签：bug / platform:windows / area:bash ｜ 28 评论 ｜ 👍 27
MSVCRT 与 MSYS2 的命令行编码不匹配，导致命令中的反斜杠被减半。该问题已关闭，可作为同类参数编码问题的参考。
https://github.com/anthropics/claude-code/issues/85856

**5. #72957 [OPEN] Write/Edit 工具静默解码文件内容中的 `\uXXXX`**
标签：bug / has repro / platform:linux / area:tools / reproduced ｜ 20 评论 ｜ 👍 2
无法通过 Write/Edit 写入字面量 `\uXXXX` 转义序列，内容在落盘前就被当作 JSON Unicode 转义解码。与 #116688 构成同一类家族问题。
https://github.com/anthropics/claude-code/issues/72957

**6. #81703 [OPEN] 7 月 17 日大规模计费事故，自动充值争议**
标签：bug / area:cost ｜ 15 评论
报告称使用额度在套餐余量内仍被扣费，涉及 $604.71 自动充值争议；作者于 9 月 3 日更正了部分账单细节。计费透明度仍是持续冲突点。
https://github.com/anthropics/claude-code/issues/81703

**7. #94041 [OPEN] 原生 `/goal` Stop hook 无限重触发**
标签：bug / platform:linux / area:hooks ｜ 14 评论 ｜ 👍 6
即使助手已给出可验证证据或会话进入主动 hold，Stop hook 仍会以不变或过期文本反复触发，且无法确认 hold 状态。影响自动化与长任务场景。
https://github.com/anthropics/claude-code/issues/94041

**8. #108712 [OPEN] Artifact / Docs 查看器拒绝 Safari**
标签：bug / has repro / platform:macos ｜ 10 评论 ｜ 👍 12
Artifact 链接在 Safari 中只显示 “This browser isn't supported”，无法查看内容。对分享和团队协作有直接阻塞。
https://github.com/anthropics/claude-code/issues/108712

**9. #116688 [OPEN] 模型写入的 unicode 转义在执行前被静默解码**
标签：bug / has repro / platform:macos / area:tools / area:bash ｜ 4 评论
与 #72957 同源：tool input 中的 `\uXXXX` 在工具执行前被解码为字符，而 transcript 保留两种形式，造成可观测性与实际行为不一致。
https://github.com/anthropics/claude-code/issues/116688

**10. #118503 [OPEN] 12/17 周度 all-models 额度未重置**
标签：bug / platform:macos / area:cost ｜ 3 评论（当日新建）
用户周度 all-models 限额在 12/17 11am ET 未重置（Fable 显示 4%，all-models 96%）。同日另见 #118406 报告“月度限额已满”实际只是 5 小时限额。计费/配额状态一致性为主要问题。
https://github.com/anthropics/claude-code/issues/118503

以下问题补充说明计费和配额状态的当前缺陷：

**补充：** #118406 [OPEN] “Monthly spend limit reached” 实际仅为 5 小时限额提示（今日新建）；#109277 [OPEN] 用户以实测数据质疑 Opus 5.5 质量回归，含退款诉求。
https://github.com/anthropics/claude-code/issues/118406 ｜ https://github.com/anthropics/claude-code/issues/109277

---

## 重要 PR 进展

过去 24 小时仅有 **1 条** PR 更新，无其他可选条目：

**PR #68423 [OPEN] fix(scripts): 清理脚本不再自动关闭已分配的 issue**
作者 Osamaali313 ｜ 2026-06-14 创建，2026-12-18 更新
`scripts/sweep.ts` 分 `markStale`（打标签）与 `closeExpired`（超期关闭）两阶段；`markStale` 刻意跳过已分配 issue，但 `closeExpired` 缺少同样保护，会关闭仍在处理中的 issue。该修复补上这一不一致。
https://github.com/anthropics/claude-code/pull/68423

---

## 功能需求趋势

1. **TUI 与终端能力**：`/buddy` 恢复请愿（#45596）、终端 graphics 探测放宽至 SwiftTerm 系终端（#99566）、桌面端把定时 Routine 运行显示在 Recents 或固定到侧边栏（#54517）。
2. **IDE 与采集/交互体验**：AskUserQuestion 卡片支持语音输入作答（#112753，macOS / iOS 桌面端）。
3. **成本与配额可见性**：`statusLine` JSON 缺少 `rate_limits` / `subscription_type`（#96543）、周度额度未重置（#118503）、限额提示与实际限额不符（#118406）。
4. **沙箱与安全边界**：Linux sandbox 的 deny-write 占位符在项目目录中生成真实文件，每次 Bash 调用都产生未跟踪文件（#83497，仍可在 2.1.319 复现）——这是规则粒度需要更精细的典型案例。
5. **变更治理与脚本流程**：issue 自动关闭策略误伤在处理中的 issue（PR #68423）。

---

## 开发者关注点

- **静默数据变形是最痛的类别**：`\uXXXX` 被解码（#72957、#116688）、Windows 反斜杠减半（#85856）、文本块丢失且不写入（#74260）。共同特征是“输入或输出在用户不察觉的情况下被改写”，且多带 `has repro` 标签，因此更值得优先排查。
- **参数级权限粒度正被主动补齐**：v2.1.352 支持 MCP 工具单参数 deny/ask；社区同时反馈沙箱 deny-write 占位符生成未跟踪文件（#83497），说明用户需要的是不产生其他影响的最小权限控制。
- **计费与配额状态的可信度**：短时间内出现多条出现时间很近的计费类反馈（#81703、#118503、#118406），核心诉求一致：额度提示必须与实际生效的限额一致，并给出可对账的用量。
- **Hooks 生命周期缺口**：#94041（Stop hook 无法确认 hold、无限重触发）与当日新建的 #118508（Edit 输入校验失败时不触发任何 hook）指向同一方向：hook 触发条件在异常路径上覆盖不全。
- **回归问题影响面大**：Chrome 端 amazon.com 封禁（#114233）与桌面端更新后的 “Cannot reach MY-DESKTOP” 报错（#93981，已关闭）都属于更新引发的回归，对依赖 Claude Code 做日常业务操作的用户是开发流程中断级影响。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-18

## 今日速览

今天最显著的社区信号是**配额与容量问题集中发酵**：围绕 "Selected model is at capacity"、周额度异常消耗、Chat/Work 合并后 token 缩水等议题，多个高赞 Issue 仍在持续更新并被大量讨论。同时，`rust-v0.179.0` 正式发布，带来侧边栏隐藏、Vim 风格文本操作、Cloud 任务固定等 TUI/CLI 体验改进；PR 侧则集中推进**沙箱安全（bubblewrap/父目录替换检测）** 与 **多环境路径所有权隔离** 两类底层修复。

---

## 版本发布

**`rust-v0.179.0`**（正式版）
- 新增快捷键：按 `Ctrl+X` 再 `o` 可隐藏两侧边栏、专注对话且不丢失草稿（#68006）
- 支持 Vim 风格光标动作复制 transcript 文本；select 模式下按 `Enter` 可打开链接（#67780、#67667）
- agents overview 中支持固定（pin）Cloud 任务，并附带设备级信息（原文在此处被截断）
- 链接：https://github.com/openai/codex/releases

**alpha 版本流**：`rust-v0.180.0-alpha.3 / .4 / .5`、`rust-v0.179.0-alpha.5.2` 均仅有简短发布说明，未提供变更内容，建议以正式版为准。

---

## 社区热点 Issues（10 条）

1. **#43337 [OPEN] 账号级容量报错，尽管周额度完全可用** — 96 条评论、8 👍  
   ChatGPT Pro 20x 订阅下 `gpt-6-astra`、`gpt-5.6-luna` 低推理档均报容量错误。讨论量居首且已持续三个多月，说明这不是偶发故障，而是**账号级配额与容量校验机制**问题。  
   https://github.com/openai/codex/issues/43337

2. **#8197 [CLOSED] VS Code 扩展长时间运行后面板变灰** — 89 条评论、35 👍  
   跨越整年的老问题今日关闭，商务订阅 + Windows + VS Code 0.5.52 环境。关闭本身是重要信号，但历史评论量高，值得确认修复是否覆盖所有平台。  
   https://github.com/openai/codex/issues/8197

3. **#57641 [OPEN] 桌面端更新后 Terminal CLI `@Browser` 报 "browser access host is unavailable"** — 85 条评论、57 👍（今日最高赞）  
   Windows 11 + Brave、Pro 订阅，影响 CLI 浏览器能力。高赞数表明**浏览器集成在 Windows 上的可用性**是真实痛点。  
   https://github.com/openai/codex/issues/57641

4. **#25220 [OPEN] Windows 上内置插件（Computer Use / Browser / Chrome / LaTeX）全部不可用** — 61 条评论、8 👍  
   根因指向 Microsoft Store 安装路径 + EFS 加密导致 `copyfile` 失败。影响面覆盖所有自带插件，属于**打包/分发层阻塞性缺陷**。  
   https://github.com/openai/codex/issues/25220

5. **#43375 [OPEN] 多款 GPT-5 / GPT-6 模型返回 "Selected model is at capacity"** — 44 条评论、23 👍  
   与 #43337 同源，但跨模型普遍出现，说明容量问题并非单模型或单账号。  
   https://github.com/openai/codex/issues/43375

6. **#65305 [OPEN] RFC：把仓库自有的治理规则做成 Agent 一等原语（超越 AGENTS.md）** — 31 条评论  
   提议将 agent 生命周期中的治理机制架构化。这是当前**架构层讨论度最高**的功能性 RFC，对 AGENTS.md 生态有潜在影响。  
   https://github.com/openai/codex/issues/65305

7. **#68860 [OPEN] [Dots] GPT-6.3 Astra 可选但原生 cloud subagent 启动被拒** — 26 条评论、17 👍  
   模型列表与后端能力校验不一致，直接阻断 subagent 使用。**模型可用性与能力声明不同步**的典型样本。  
   https://github.com/openai/codex/issues/68860

8. **#67784 [OPEN] 周额度在数小时内耗尽（原为 5–6 天）** — 22 条评论  
   12 月 13–14 日出现的异常消耗，是本周多起配额投诉的时间起点。  
   https://github.com/openai/codex/issues/67784

9. **#68137 [OPEN] Chat/Work 合并后：用量 12% 时本地 token 减少 51%** — 18 条评论、**76 👍**（今日最高赞之一）  
   提出量化数据：Max effort 占比从 98.2% 降至 47.9%，token 却减少 51.1%，且周重置日期变化。这是本轮配额争议中**证据最扎实、社区认可度最高**的 Issue。  
   https://github.com/openai/codex/issues/68137

10. **#42587 [OPEN] 在输入框中加入上下文感知的「下一步提示」建议** — 21 条评论、20 👍  
    针对 CLI 0.153.0 的体验增强，也可惠及 App 与 IDE 扩展。是**交互体验类需求**中最受支持的一条。  
    https://github.com/openai/codex/issues/42587

> 其他值得留意：#68096（事故恢复后账号仍报 capacity，18 评论）、#68524（Plus 五小时额度快速消耗，6 评论）、#68599（Business 客户认为 GPT-6.2 切换造成关键业务中断，5 评论）、#67815（gpt-6.3-astra 84% 轮次 "Request blocked."）、#50120（Windows 自动化心跳丢弃命名权限配置）、#42398（`codex exec` 在外层只读沙箱中失败）。

---

## 重要 PR 进展（10 条）

今天 PR 主要由 `copyberry[bot]` 提交且均为 CLOSED 状态，主题集中在**沙箱安全加固**与**多环境路径归属正确性**两条主线：

1. **#69173 跨文件系统模式共享 bubblewrap 命令构造** — 消除 full / restricted 文件系统策略中命名空间设置、能力丢弃与命令拼接的重复逻辑，统一在 `create_c...` 中构建。  
   https://github.com/openai/codex/pull/69173

2. **#69151 防止陈旧任务关闭已恢复的 turn** — Recovery 复用 public turn ID，仅凭 ID 校验会让旧任务关闭新 turn；同时修复 worker 在调用 `new_context` 后停止导致 reset 请求遗留的问题。  
   https://github.com/openai/codex/pull/69151

3. **#69144 TUI 预览与文件链接遵守图片路径所有权** — 跨环境的图片路径可能指向本地无关文件，即使本地路径也可能因 URL 转换去除父路径成分而改变语义。  
   https://github.com/openai/codex/pull/69144

4. **#69140 在本地 Linux Bazel 运行中隔离 TUI 外部编辑器测试** — 其他本地 Bazel 任务会在编辑器回传窗口期与 TUI 竞争，改为在启动测试之后串行执行。  
   https://github.com/openai/codex/pull/69140

5. **#69132 Code Mode 中为 history / notes 工具暴露类型化结果** — 原签名缺失返回字段，调用方无法判断如何读取结果与继续分页搜索。  
   https://github.com/openai/codex/pull/69132

6. **#69126 在 patch 展示中保留环境与重命名信息** — 补丁可能针对另一台机器或使用不同路径约定，基于 chat 目录缩短路径会让远程目标看起来像本地路径。  
   https://github.com/openai/codex/pull/69126

7. **#69115 TUI patch 视图直接使用 app-server 的文件变更** — 原实现将变更压成按路径索引的 map，会**折叠对同一文件的多次修改**，且需额外处理重命名目标。  
   https://github.com/openai/codex/pull/69115

8. **#69107 CLI 与 TUI 支持云端会话 fork** — `codex --cloud fork` 可按 ID、名称、选择器或 `--last` 选取会话；TUI 也支持 fork 当前云端会话，环境由云端管理。  
   https://github.com/openai/codex/pull/69107

9. **#69097 Windows 目标在下发/跟随文件链接前先校验** — 打开 Windows 路径可能在读者检查句柄前就触发设备或 IPC 端点访问，且读者可能运行在不同操作系统，校验需跨平台。  
   https://github.com/openai/codex/pull/69097

10. **#69068 Linux 沙箱检测被遮蔽文件的父目录替换** — 用含同一文件硬链接的目录替换被遮蔽文件的父目录可保留 inode 与 `ctime`，导致沙箱辅助逻辑误判。属于**沙箱逃逸面收敛**的关键修复。  
    https://github.com/openai/codex/pull/69068

> 其他：#69079（同步 TUI 输入路由与异步状态转换分离，使 agents overview 选中项立即生效）、#69078（已安装远程插件改用共享 reconciler，处理禁用/移除时缓存清理失败）、#69076（为文件变更与重命名目标暴露环境 URI）、#69103（thread history 跨环境保留图片路径）、#69113（`TurnDiffTracker` 中 `TrackedPath` 改为 `RegisteredPath`）。

---

## 功能需求趋势

- **交互体验 / TUI 打磨**：快捷键隐藏侧边栏（#68006）、Vim 风格文本操作（#67780、#67667）、agent 概览 pin（Cloud 任务）、输入框上下文感知建议（#42587）。这一方向已由发布内容与高赞 Issue 共同印证。
- **Agent 生命周期与治理机制**：#65305 的 RFC 代表社区希望把仓库级治理（权限、规范、工作流）做成平台原语，而非停留在提示文件约定。
- **Cloud / subagent 能力与模型列表一致性**：Cloud fork（#69107）、Cloud 任务固定、subagent 启动校验（#68860）——需求集中在"UI 上可选的模型必须真的可用"。
- **多环境与远端路径正确性**：PR #69103 / #69126 / #69076 / #69144 / #69097 构成一条清晰主线，社区在推动"路径必须携带环境身份"。
- **沙箱与权限语义精确化**：#50120（命名权限配置被审批模式覆盖）、#42398（外层只读沙箱中 `codex exec` 因 installation_id 需写权限失败）、#69068（父目录替换检测）说明权限配置的一致性与可预测性正成为重点。
- **Windows / 桌面端可用性**：EFS 加密分发问题（#25220）、浏览器 host 不可用（#57641）、桌面窗口抖动（#53273）、语音模式缺失（#63526）持续构成稳定需求面。

---

## 开发者关注点

1. **额度计量不透明是当前最大情绪点。** 大量 Issue 共享同一诉求：给出可用于核对的消耗明细。#68137 用 12% 用量对应 51% token 下降、Max effort 占比 98.2%→47.9%、重置日期变化等量化指标，获得 76 👍，是社区最认可的"可信证据"形式；#68524、#67784、#68599 提供同类复现。
2. **"容量 / 被阻断" 错误缺少可区分原因。** #43337（96 条评论）、#43375（44 条评论）、#68096、#67815 均表现为 `Selected model is at capacity` 或 `server_overloaded` / "Request blocked." 泛指，开发者难以判断是账号配额、后端容量还是模型级限制。
3. **能力声明与实际支持不一致。** #68860（列表可选但原生 subagent 拒绝）、#68580（已有项目被锁在 GPT-6.2 Sol Instant、无法提升推理档位）显示模型/能力矩阵的 UI 与后端状态需要收敛。
4. **Windows 与 Microsoft Store 分发路径是薄弱环节。** #25220 以 EFS 加密 + `copyfile` 失败直接导致所有内置插件不可用，属于安装层面的系统性阻塞。
5. **权限配置不应被隐式降级。** #50120（自动化心跳把命名权限配置替换为通用审批模式）与 #42398（只读环境中仍需 `installation_id` 写权限）说明开发者期待"sandbox/permission 配置按配置生效"，而非被调用方自行改写。
6. **安全相关的严格校验正在被接受。** 围绕路径所有权、Windows 目标预校验、父目录替换检测的 PR 数量密集，社区讨论中未见明显反对，说明在沙箱与链接行为上加严是被认可的方向。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-18

## 今日速览

今日发布 3 个版本：v0.76.0-nightly 引入 MCP 发现错误快速失败与工具输出字节上限修复，v0.75.0-preview.1 / v0.74.1 通过 cherry-pick 同步同一补丁。社区侧，P1 级子代理终止状态误报（#22323，14 条评论）持续发酵；核心层 PR 集中在后台进程日志、流取消挂起与 PID 复用等稳定性问题；另有一起针对 E2E 工作流的 OSS VRP 安全 PoC 报告（#30906）值得留意。

---

## 版本发布

**v0.76.0-nightly.20261218.gd2cc59adf**（nightly）
- `fix(core)`：MCP 发现出错时快速失败，并将发现超时独立配置 — [PR #30835](https://github.com/google-gemini/gemini-cli/pull/30835)
- `fix(core)`：按 JSON 转义后的 UTF-8 长度强制工具输出字节上限 — [PR #30835](https://github.com/google-gemini/gemini-cli/pull/30835)

**v0.75.0-preview.1**
- 由 `gemini-cli-robot` cherry-pick `34a994f` 至 release/v0.75.0-preview.0 并生成补丁版本 — [PR #30907](https://github.com/google-gemini/gemini-cli/pull/30907)

**v0.74.1**
- 同一补丁 cherry-pick 至 release/v0.74.0 分支 — [PR #30908](https://github.com/google-gemini/gemini-cli/pull/30908)

---

## 社区热点 Issues（10 条）

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)（P1，14 评论）子代理 MAX_TURNS 中断被误报为 GOAL 成功**
   `codebase_investigator` 在尚未开展分析就命中最大轮次限制时，仍返回 `status: "success"` / `Termination Reason: "GOAL"`。这是今日讨论最活跃的 Issue，涉及子代理结果可信度，会直接误导上层流程与用户判断。

2. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)（P1，5 评论）browser 子代理在 Wayland 下失败**
   浏览器子代理在 Wayland 环境启动即抛出 "Browser Agent Finished"。P1 且属 agent/browser 标签，影响 Linux 桌面用户的核心能力。

3. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)（P1，3 评论）输出 hook 触发 CLI 崩溃**
   使用 get-shit-done 输出 hook 在打印用户摘要阶段反复崩溃。与 #22323 一样属 P1，说明"子代理/输出链路末端"是当前质量焦点。

4. **[#19873](https://github.com/google-gemini/gemini-cli/issues/19873)（P2，9 评论）零依赖 OS 沙箱 + 执行后意图路由**
   主张 Gemini 3 模型天生擅长 bash 工作流，应以零依赖沙箱释放模型这一偏好。属于长期架构提案，评论数仅次于 #22323。

5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)（P2，7 评论）Gemini 不会主动使用 skills 与子代理**
   用户反馈除非显式指令，模型不会自发调用自定义 skill / 子代理。与 #22323 一起构成"子代理能力可信且可用"的双重诉求。

6. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)（P2，7 评论）AST 感知读文件/搜索/代码库映射可行性评估（EPIC）**
   探索用 AST 感知工具更精确地读取方法边界以减少轮次，配套的 [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) 建议以 tilth 或 glyph 为起点。代表"精度替代暴力读取"的方向。

7. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)（P2，3 评论）工具数超 128（正文提到超 400）时返回 400 错误**
   期望 agent 更智能地限制启用工具范围。与今日 nightly 的 MCP 发现快速失败修复同属工具注册表健壮性问题。

8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)（P2，4 评论）Agent 应停止/劝阻破坏性操作**
   指出模型在复杂 git 操作中会使用 `git reset`、`--force`，而存在更安全选项。安全事故类需求，优先级高且易被用户共鸣。

9. **[#23571](https://github.com/google-gemini/gemini-cli/issues/23571)（P2，4 评论）模型在随机目录生成临时脚本**
   当 shell 执行被限制后，模型会在多个目录生成编辑脚本，清理成本高。与今日多个"后台日志/输出"PR 一起反映工作区卫生问题。

10. **[#22465](https://github.com/google-gemini/gemini-cli/issues/22465)（P2，2 评论）创建 Vite 应用时卡在交互式提示**
    需要新增行为评测并调整提示。属"交互式命令挂死"经典场景，与今日 execStreaming 取消挂起 PR 呼应。

> 其他值得顺带关注的低优先级Issue：[#19561](https://github.com/google-gemini/gemini-cli/issues/19561)（Tactful Extraction，逐轮 token 预算约 36.6k）、[#22598](https://github.com/google-gemini/gemini-cli/issues/22598)（`/chat share` 暴露子代理轨迹）、[#22601](https://github.com/google-gemini/gemini-cli/issues/22601)（子代理评测策略）。

---

## 重要 PR 进展（10 条）

1. **[#30906](https://github.com/google-gemini/gemini-cli/pull/30906)（CLOSED）针对 Google OSS VRP 的安全报告 PoC**
   指称 chained E2E workflow 会用仓库 secret 运行 pull-request 代码。作者明确声明不改变产品行为、测试后将关闭、请勿合并。安全相关，建议维护者核查。

2. **[#30929](https://github.com/google-gemini/gemini-cli/pull/30929) `fix(core)` 修复 execStreaming 取消时挂起**
   子进程不关闭输出流时，被中止的命令会让异步生成器无限等待。修复 #30901，直接对应当前"命令挂死"类反馈。

3. **[#30924](https://github.com/google-gemini/gemini-cli/pull/30924) `fix(core)` 保留 read_background_output 中超长单行尾部**
   修复单行日志返回空、读窗口落在行边界时丢失完整首行、以及字节截断输出仍被标为 "Full Log Output" 的问题。

4. **[#30927](https://github.com/google-gemini/gemini-cli/pull/30927) `fix(core)` 防止 PID 复用导致的 background log 冲突**
   修复 #30902：日志路径原先由 PID 派生，PID 复用时新执行会与既有日志碰撞。

5. **[#30928](https://github.com/google-gemini/gemini-cli/pull/30928) `fix(core)` 避免 PID 复用时的过期后台日志**
   与 #30927 针对同一根因 #30902 的另一份实现，说明该问题已被多人独立定位，收敛优先级高。

6. **[#30926](https://github.com/google-gemini/gemini-cli/pull/30926) `fix(core)` 加固 commandSafety 的 uniq 输出操作数与 rg 选项检查**
   以 `isUniqCommandSafe` / `isUniqCommandDangerous` 取代泛化白名单，拒绝输出操作数、多余参数、未知/废弃 flag 及越出工作区路径。修复 #30925，是命令安全白名单收紧的重要一步。

7. **[#30917](https://github.com/google-gemini/gemini-cli/pull/30917) `fix(sandbox)` 将文件夹信任应用到项目级沙箱文件**
   使 docker/podman 等容器沙箱配置与工作区文件夹信任一致，并调整两个启动默认值。标记 `status/need-issue`。

8. **[#30922](https://github.com/google-gemini/gemini-cli/pull/30922) `fix(core)` 使用前校验 trusted hooks 配置**
   `trusted_hooks.json` 解析后仅接受"字符串数组的对象映射"，其他情况记录日志并回退为空配置。

9. **[#30923](https://github.com/google-gemini/gemini-cli/pull/30923) `fix(cli)` 本地 admin 配置被忽略时给出警告**
   启动时若本地 settings 含 `admin` 段则告警，避免管理员误以为本地限制已生效。与企业配置易用性/安全性相关。

10. **[#30884](https://github.com/google-gemini/gemini-cli/pull/30884) `fix(cli)` 非交互模式上报上下文溢出**
    此前非交互模式因超出剩余上下文窗口而被阻断时，可能无响应即结束（含 streaming JSON）；现在报错并以状态 1 退出。对 CI/脚本化使用很关键。

> 另有两项性能/会话类值得跟进：[#23917](https://github.com/google-gemini/gemini-cli/pull/23917)（`StyleSpan` 抽象，消除终端 UI 逐字符分配，报告复杂 TableRenderer 场景 280MB+ V8 堆膨胀）、[#30920](https://github.com/google-gemini/gemini-cli/pull/30920)（修复会话清理未读取 `minRetention`，修复 #30919）。

---

## 功能需求趋势

- **子代理质量与可观测性是绝对主线**：结果状态可信度（#22323）、主动使用率（#21968）、评测体系（#22601）、轨迹可分享（#22598）、仓库内子代理示例（#18283）、codebase_investigator 改进（#18282）形成完整议题簇；首批 14/20 高讨论 Issue 均带 `area/agent`。
- **上下文与工具调用经济学**：Tactful Extraction 控制 token 膨胀（#19561）、AST 感知读取减少轮次（#22745 / #22746）、工具数量上限导致 400（#24246），共同指向"更少但更准的读取"。
- **安全与护栏**：遏制破坏性 git 命令（#22672）、收紧命令白名单（#30926）、hooks 与 admin 配置校验（#30922 / #30923）、文件夹信任联动沙箱（#30917）。
- **执行环境健壮性**：命令取消挂起、后台日志 PID 复用、临时脚本散落（#23571 / #22465），集中在长时运行与后台执行链路。
- **性能**：终端渲染逐字符分配（#23917）为今日唯一明确的性能类改造。

---

## 开发者关注点

1. **"报告成功但其实失败"不可接受** — 子代理终止原因语义（#22323）与非交互模式静默结束（#30884）是同一类信任问题，均需明确错误传播。
2. **后台/长时命令的可控性** — 取消挂起（#30929）、日志文件与 PID 冲突（#30927/#30928）、单行超长日志截断失真（#30924）三条 PR 同日出现，说明后台执行细节仍脆弱。
3. **无需用户强提示即可触发的自动化行为** — skills / 子代理不被自发调用（#21968）是最高频的主观反馈之一。
4. **Linux 桌面与浏览器子代理兼容性** — Wayland 下的浏览器子代理 P1 失败（#21983）影响面明确且已带 `agent/browser` 标签。
5. **工作区清洁度与破坏性操作** — 随机目录残留脚本（#23571）与 `git reset`/`--force`（#22672）反映两种极端：过于随意的写与过于激进的危险命令。
6. **大量议题长期停留在 `status/need-retesting` / `need-information`** — 说明修复验证与信息回路是当前协作瓶颈之一。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-18）

## 1. 今日速览

今天发布三个补丁版本 v1.0.129-3/4/5，带来**目录访问权限持久化**（`/add-dir <dir> --save`、`/list-dirs`、`/remove-dir`）以及多账号切换沙箱策略修复。社区侧 35 个 Issue 更新，焦点集中在 **v1.0.128 升级后的回归问题**（插件技能加载失败、Intel Mac 二进制无法启动）与**模型缓存/路由体验**（Claude 5 分钟缓存 TTL 过短、Auto 路由不可见）。过去 24 小时无 PR 更新。

---

## 2. 版本发布

**v1.0.129-3 / v1.0.129-4 / v1.0.129-5**（均为 1.0.129 补丁序列）

- **新增**：通过 `/add-dir <dir> --save` 或符合条件的权限提示可将文件夹访问权限保存到同一仓库的后续会话；用 `/list-dirs` 查看已保存目录，用 `/remove-dir` 撤销访问。这对需要长期访问多个工作目录的仓库级工作流是实质性改进。
- **改进**：`copilot sessions list` 输出适配终端宽度的表格（原始说明在此处被截断，其余改进项未提供）。
- **修复**：
  - 切换账号后，沙箱设置与 `--no-sandbox` 告警不再沿用上一个账号的策略。
  - 内置 Node.js 信任库中移除 `eMudhra emSign Root CA - G1` 根证书。

---

## 3. 社区热点 Issues（10 条）

> 注：数据仅提供每条的评论数与 👍 数，未提供创建者的具体建议内容；下文"社区反应"仅依据这些可见计数与摘要。

1. **#970 [OPEN] macOS Gatekeeper 拦截 Copilot app（企业安全策略下）** — [链接](https://github.com/github/copilot-cli/issues/970)
   Homebrew 升级后每次弹出"Apple 无法验证 copilot 是否含恶意软件"。自 2026-01-14 创建已持续近一年，**9 条评论、24 👍（本日最高点赞）**，说明 macOS 签名/公证链路在企业环境仍是长期未解问题。

2. **#5220 [OPEN] Claude 模型支持 1 小时 prompt cache TTL** — [链接](https://github.com/github/copilot-cli/issues/5220)
   当前沿用 Anthropic 默认 5 分钟 TTL，正常交互（读答案、思考、写下一个 prompt）间隔就会失效。**5 条评论、29 👍（本日最高）**，是模型成本/延迟方向反馈最强烈的需求。

3. **#5774 [OPEN] v1.0.128 回归：插件技能加载失败（SKILL.md frontmatter 校验过严）** — [链接](https://github.com/github/copilot-cli/issues/5774)
   使用 VS Code 官方文档字段（`user-invocable`、`argument-hint`）的技能报 `Skill frontmatter contains unsupported field`。**3 评论、8 👍**，属于新版本引入的破坏性变更，直接影响插件生态。

4. **#5782 [OPEN] v1.0.128 Intel Mac 二进制无法启动** — [链接](https://github.com/github/copilot-cli/issues/5782)
   升级后 `dyld: failed to set up thread local variables ... unsupported thread-local`。与 #970 共同构成 macOS 安装分发的两条并行阻塞（3 评论）。

5. **#5580 [OPEN] Windows 沙箱：主机名与 IP 已加入白名单仍阻断直连 TCP** — [链接](https://github.com/github/copilot-cli/issues/5580)
   连接内部 Nexus 服务器失败，即使出站与本地网络已启用、域名与解析 IP 均放行。**4 评论**，是沙箱网络策略正确性问题的代表。

6. **#5783 [OPEN] Assisted Permissions 在 autopilot 下拒绝已预批准/聊天中已批准的操作** — [链接](https://github.com/github/copilot-cli/issues/5783)
   交互模式下已批准的命令在 autopilot 中被反复拒绝且**不出现审批提示**，只能切回交互模式。这是权限系统与自主模式协同的核心缺陷（2 评论）。

7. **#5793 [OPEN] 混合模型场景下 400 `Missing namespace for function_call`** — [链接](https://github.com/github/copilot-cli/issues/5793)
   非 OpenAI 模型调用动态 MCP 工具后，切到 OpenAI Responses API（`openai_toolsearch_enabled`）即报错。反映动态 MCP 工具注册与多模型切换之间的状态不一致（1 评论）。

8. **#5799 [OPEN] 重新认证后恢复的会话保留旧 MCP 身份** — [链接](https://github.com/github/copilot-cli/issues/5799)
   改用不同 Microsoft Entra 账号重新认证后，恢复会话仍以旧身份发起 Dataverse MCP 读取。**潜在的安全/审计问题**，值得优先关注（1 评论）。

9. **#5765 [OPEN] 浏览器 MCP 场景下不使用页面 WebMCP 工具，而是模拟点击 UI** — [链接](https://github.com/github/copilot-cli/issues/5765)
   建议在 Chrome DevTools MCP 等浏览器环境中优先探测并调用 WebMCP 工具。属于 agent 与网页交互效率方向的新提议（2 评论）。

10. **#5782 同类安装问题之外的运行期回归：** **#5804 [CLOSED] Auto 路由在新任务会话首轮前失败** — [链接](https://github.com/github/copilot-cli/issues/5804)
    自动交接创建的新会话在首个 assistant turn 前报 `Auto couldn't pick a model: there's no earlier message to route on`。当日创建当日关闭，响应较快。

**其他当日关闭、值得留意的修复**：#5517（粘贴 PDF 按编码体积计入上下文估算，620k 估算 vs 31k 实际，触发无谓压缩）、#5712（受信任的 VS Code 工作区跳过文件夹信任提示，导致 `.mcp.json` 服务器不加载）、#3347（WezTerm 下交互式提问期间无法粘贴）、#3823（不支持的 `xhigh` 静默降级为 `medium` 而非 `max`）、#4873（模型选择器选中/未选中对比度不足）、#5659（OTel `mcp.server.lifecycle` 事件期望补充传输方式、命令与远端主机）。

---

## 4. 重要 PR 进展

**过去 24 小时内无 PR 更新（共 0 条）**，本节无可报告内容。

---

## 5. 功能需求趋势

从当日 35 条 Issue 更新中可提炼出以下方向：

- **升级稳定性与分发安装**：v1.0.128 引入两处高影响回归（插件技能 frontmatter 校验、Intel Mac 二进制），叠加长期存在的 macOS Gatekeeper 拦截（#970、#5782），安装/升级流程是被反馈最多的环节。
- **权限与沙箱策略一致性**：沙箱白名单误拦截（#5580）、账号切换策略隔离（v1.0.129-4 已修）、autopilot 下审批失效与无提示拒绝（#5783）、SDK/headless 场景重复请求主机批准（#5753），共同指向"策略来源分散、跨会话/跨模式不一致"。
- **上下文与记忆管理**：上下文体积估算错误（#5517）、终端内查看/管理个人记忆的需求（#5797），显示用户希望上下文与记忆可观测、可控制。
- **模型选择与路由可观测性**：Claude 缓存 TTL 可配置（#5220）、在页脚显示 Auto/Fusion 当前实际使用的模型（#5688）、`xhigh` 降级行为（#3823）、模型选择器对比度（#4873）。
- **MCP 生态成熟度**：动态工具 + 换模型报错（#5793）、会话身份漂移（#5799）、OTel 生命周期事件信息不足（#5659）、浏览器场景下优先使用 WebMCP 工具（#5765）。
- **终端渲染与输入兼容**：会话列表自适应终端宽度（已在 1.0.129 实现）、WezTerm 粘贴问题（#3347）。

---

## 6. 开发者关注点

- **破坏性变更缺乏兼容期**：1.0.128 的严格技能校验直接拒绝了 VS Code 官方文档中存在的字段，社区期望严格校验与既有字段兼容并存或提供明确的迁移告警。
- **升级即坏**：Intel Mac 的 dyld 线程局部存储报错与 macOS Gatekeeper 反复弹窗，使 Homebrew 升级路径在企业与老硬件环境中不可靠。
- **审批疲劳与审批黑洞**：一方面 SDK/headless 场景反复请求同一主机授权（#5753），另一方面 autopilot 下已批准操作被静默拒绝（#5783）——两者都指向权限决策缺乏记忆与可解释反馈。
- **多账号/多身份隔离**：账号切换的沙箱策略修复已完成，但会话恢复仍可能沿用旧身份发起 MCP 请求（#5799），需要会话级的凭据刷新机制。
- **成本与延迟可控性**：prompt cache 5 分钟默认 TTL 在交互式使用中频繁失效，#5220 的 29 个 👍 表明这是当前最具共识的调优点。
- **可观测性诉求**：用户希望 CLI 明确告知"当前用的是哪个模型"（#5688）与"为什么降级/降级到哪"（#3823），而非静默回退。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-18

> 数据来源：github.com/anomalyco/opencode（过去 24 小时更新）

---

## 1. 今日速览

今天发布 v2.6.4 与 v2.6.3 两个版本，桌面端迎来一次较明显的导航重构——侧边栏回归并支持多种分组方式，Home 页面回到侧边栏与标题栏，设置入口迁移至 Home。版本发布后社区反馈集中：新版本（2.6.4）在 Windows 上出现内存持续增长、聊天区跳动、排序不同步等问题。与此同时，TUI 侧一个长期困扰用户的“子会话过多导致 100% CPU 卡死”问题已由 PR #72910 关闭修复，MCP 认证、MCP/SSH 剪贴板等历史 Issue 也陆续关闭。

---

## 2. 版本发布

### v2.6.4
- **侧边栏回归并整合**：可选择沿用顶部 Tabs，或切换到侧边栏模式，以自定义顺序展示未分组标签页（也可展示全部最近会话）；支持按项目分组打开的标签页，并添加共享分区。

### v2.6.3
- **Home 回归**：Home 重新出现在桌面端侧边栏与标题栏，按天列出所有项目的会话、按服务器分组，快捷键 `Alt+Home` / `Cmd+B` 打开。
- **设置入口迁移**：Settings 现在位于 Home，而不再放在侧边栏与标题栏中。
- 相关 PR：[#72242](https://github.com/anomalyco/opencode/pull/72242)（原文链接被截断）

> 两个版本均围绕桌面端信息架构调整，随后在 2.6.4 上暴露出多个导航与排序回归问题（见下）。

---

## 3. 社区热点 Issues（10 条）

**1. [CLOSED] TUI resume 在数千子会话下 100% CPU 卡死 — [#57641](https://github.com/anomalyco/opencode/issues/57641)**
约 2,559 个子会话时 TUI 永不恢复，558/778 时同样受影响。6 条评论，今天已关闭，对应修复 PR #72910，是本次更新周期内技术价值最高的修复之一。

**2. [OPEN] 支付被拒，卡与银行均无异常 — [#45278](https://github.com/anomalyco/opencode/issues/45278)**
订阅续费突然失败，同卡已正常支付约三个月。58 条评论、36 👍，是当日讨论量与情绪共振最高的 Issue（创建于 2026-08-26，仍长期未解决）。反映营收链路问题对社区信任的持续消耗。

**3. [OPEN] 瞬态错误与超时下的可配置模型 fallback — [#48991](https://github.com/anomalyco/opencode/issues/48991)**
13 条评论、5 👍，明确标注取代早期 #7602 与已关闭的 PR #20105。属于可靠性方向的高频需求，值得作为下一版本候选。

**4. [OPEN] 2.6.4 桌面端导航反馈（Windows） — [#72857](https://github.com/anomalyco/opencode/issues/72857)**
侧边栏排序不同步到 Home（需重启生效）、草稿铅笔图标错位。7 条评论，当日创建，直接对应 v2.6.4 的新导航架构，属即时回归。

**5. [OPEN] 桌面端权限提示把“仅允许一次”藏进下拉菜单 — [#72109](https://github.com/anomalyco/opencode/issues/72109)**
“Always allow”作为主按钮，`Allow once` / `Deny` 被折叠，视觉上引导用户授予永久权限。8 👍（该热度在功能类 Issue 中偏高），涉及安全默认值的 UX 争议。

**6. [OPEN] 桌面端还原当前模型详情面板（成本、变体、限额） — [#59818](https://github.com/anomalyco/opencode/issues/59818)**
旧版右侧常驻面板（Provider、model ID、变体、每 Mtok 成本、上下文/输出限制、能力）在 2.2 后消失。6 条评论，属可观测性与成本控制诉求。

**7. [OPEN] 官方安装脚本无法用 `--version` 安装 V1 版本 — [#72894](https://github.com/anomalyco/opencode/issues/72894)**
`opencode.ai/install` 无法安装 1.18.4 / 1.19.6，实际下载的是 `@opencode-ai/cli-linux-x64@1.18.4` 但安装失败。涉及 V1 → V2 过渡期的兼容与回退路径。

**8. [OPEN] v2：围绕“变更纪元”重构文件系统快照 — [#44511](https://github.com/anomalyco/opencode/issues/44511)**
当前 V2 在每个物理 LLM 尝试开始与终态结算时抓取 Git worktree，把文件系统历史耦合到模型编排上。3 👍，是当日最具架构意义的深层设计讨论。

**9. [OPEN] 输入框支持 Markdown — [#54737](https://github.com/anomalyco/opencode/issues/54737)**
5 条评论、7 👍，属输入体验类长期诉求。

**10. [OPEN] 桌面端 2.6.4 私有内存以 3–5 MB/s 增长（Windows 11） — [#72893](https://github.com/anomalyco/opencode/issues/72893)**
Rune 版 `opencode-desktop.exe` 开着一个会话标签时内存约 20 分钟从 ~840 MB 增至 ~3.9 GB。属新版本稳定性阻断性问题。

**其他值得顺带关注**
- [#72470](https://github.com/anomalyco/opencode/issues/72470)：合并冲突未清理的 `AGENTS.md` 会在会话中途被当作 instruction diff 注入。
- [#72972](https://github.com/anomalyco/opencode/issues/72972)：Android Chrome 2.6.4 刷新后间歇卡在“加载中”。
- [#72939](https://github.com/anomalyco/opencode/issues/72939)：允许同一 Desktop server 拥有多个受信任 URL，实现 LAN/公网 URL 在聊天中切换。
- 已关闭：[#6111](https://github.com/anomalyco/opencode/issues/6111)（SSH 下剪贴板复制失效）、[#1492](https://github.com/anomalyco/opencode/issues/1492)（MCP 客户端不遵循认证规范，401 时应启动浏览器认证流程）、[#70503](https://github.com/anomalyco/opencode/issues/70503)（claude-agent 复用过期 Claude Code 会话，回放约 1.4M 字符导致“Prompt is too long”）、[#63712](https://github.com/anomalyco/opencode/issues/63712)（基于时间的模型可用性与 fallback）、[#72935](https://github.com/anomalyco/opencode/issues/72935)（macOS 下输入/Hex 录音时聊天区跳动）。

---

## 4. 重要 PR 进展（10 条）

**1. fix(tui): 同步会话族时跳过空的权限与表单写入 — [#72910](https://github.com/anomalyco/opencode/pull/72910)（已关闭）**
Closes #57641。打开根会话时会读取每个子会话的待处理权限与表单，空写入被跳过，解决大子会话树下的 CPU 卡死。

**2. fix(server): 不因列出待处理权限而启动空闲 location — [#72908](https://github.com/anomalyco/opencode/pull/72908)（已关闭）**
Closes #53918；作者说明与 #68411 重叠，本 PR 只处理权限列表部分。

**3. fix(server): 对不可用的 location 目录返回请求错误 — [#72993](https://github.com/anomalyco/opencode/pull/72993)**
Closes #59164。相对路径或含 NUL 字节的目录此前会直接进入数据库/文件层，现改为返回请求错误。

**4. perf(desktop): 缓存 scoped code-wrap 覆写并延迟流式代码复制 — [#72991](https://github.com/anomalyco/opencode/pull/72991)**
减少桌面对流式回复渲染时 UI 线程的逐帧扫描、哈希与堆分配，声称对用户无视觉/行为变化。

**5. perf(desktop): 减少冗余的 switcher 匹配、片段扫描与排序 — [#72988](https://github.com/anomalyco/opencode/pull/72988)**
优化命令面板与会话切换器的每次按键开销，覆盖多服务器会话、全文本片段查找、多分区布局与根列表合并。

**6. refactor(desktop): 以 `BrowserRpcHost` 解耦 surfaces/browser/rpc — [#72976](https://github.com/anomalyco/opencode/pull/72976)**
将桌面内嵌浏览器 surface（`surfaces/browser`，约 30.8k LOC）抽到独立 `features/browser` crate 的第 2/4 步，引入 object-safe 的 `BrowserSurfaceHost`。

**7. refactor(desktop): 抽取 `opencode-feature-automations` crate — [#72975](https://github.com/anomalyco/opencode/pull/72975)（已关闭）**
接续 #72944，在 Automations surface 已解耦到 `AutomationsHost` 后，将约 5.4k LOC（18 个模块 5,142 LOC + `lib.rs` 260 LOC）移出 `opencode-desktop` leaf crate。

**8. fix(desktop): 加固快捷键捕获、作用域冲突、内联替换与逐行重置 — [#72974](https://github.com/anomalyco/opencode/pull/72974)**
针对 Settings › Shortcuts：避免捕获时泄漏按键、处理作用域冲突、支持内联替换与单行重置。

**9. feat(tui): 在回复中预览本地 Markdown 图片 — [#72992](https://github.com/anomalyco/opencode/pull/72992)**
关联 #70917，为包含本地 Markdown 图片的已完成助手回复提供预览。

**10. chore(desktop): 将 rune 依赖 pin 提升到 1e27d3037b1 — [#72994](https://github.com/anomalyco/opencode/pull/72994)**
接续 #72971 的依赖 pin 更新，与 #72893 报告的内存增长问题处于同一关注窗口。

**其他快讯**
- [#72990](https://github.com/anomalyco/opencode/pull/72990)：`/goal resume` 在已有活跃 goal 时误报“No paused goal to resume”，改为 no-op（Closes #72987）。
- [#72989](https://github.com/anomalyco/opencode/pull/72989)：修复移动端/窄视口模型选择抽屉不可滚动，并为 Web 与窄桌面窗口补回 Home 入口。
- [#72985](https://github.com/anomalyco/opencode/pull/72985)（已关闭）/ [#72978](https://github.com/anomalyco/opencode/pull/72978)：preset picker 中把 `off` effort 变体排到其他档位之前（Closes #72977）。
- [#72979](https://github.com/anomalyco/opencode/pull/72979)：新增希伯来语 README 与语言导航链接。

---

## 5. 功能需求趋势

- **模型可靠性与路由策略**：瞬态错误/超时下的可配置 fallback（#48991）、基于时间的模型可用性与 fallback（#63712，考虑到 DeepSeek 等 API 的峰时 2x 定价）。社区正在把“模型选择”从静态配置推向运行时策略。
- **成本与可观测性**：#59818 要求恢复成本、变体、上下文/输出限制等模型详情面板；配合时间定价诉求，成本透明化成为一条明确线索。
- **输入与编辑体验**：输入框支持 Markdown（#54737）、TUI 内联提示建议插件 API（#65338）、TUI 中本地图片预览（#72992）——共同指向“输入/输出渲染能力对齐富文本”。（注：#65338 全文未列出详情，仅标题显示 TUI 插件缺少内联建议的受支持方式。）
- **插件与扩展 API**：TUI 插件 API 缺口（#65338）表明社区希望在 TUI 侧获得与桌面端同等的扩展能力。
- **安全默认值与人机确认**：权限提示把 `Allow once`/`Deny` 收起（#72109）引发讨论，反映社区对“默认更保守”的期待。
- **多端与网络形态**：Web/Android 加载卡住（#72972）、同一 server 多受信任 URL 以在 LAN 与公网间切换（#72939），说明远程访问与移动端使用比例在上升。
- **核心正确性**：`AGENTS.md` 冲突标记被注入为指令（#72470）、`--version` 无法安装 V1（#72894）——迁移期与边界条件成为新的质量焦点。

---

## 6. 开发者关注点

- **2.6.4 桌面端稳定性是当前最高优先级**：Windows 私有内存 3–5 MB/s 增长（#72893）、聊天区在输入/录音时跳动（#72935，macOS）、导航与排序回归（#72857）。这些均落在新发布版本上。
- **大规模会话的可扩展性**：子会话数量到数千时 TUI 直接不可用（#57641），虽已修复，但暴露出“会话族”在读取、权限/表单同步上的隐性 O(n) 成本；#70503 的过期会话回放同样是长会话边界问题。
- **权限语义与安全 UX**：`Allow once` 被折叠是一次典型的“默认值设计”争议；同时 #1492 指出 MCP 客户端遇 401 时既不启动浏览器认证也不报错，只是挂起——权限与认证流程的错误反馈链路偏弱。
- **协议合规性**：#1492 是 MCP 规范遵循问题；#72470 是“磁盘变更 → 指令注入”缺乏校验。两者共同提示：外部输入（MCP、Git 冲突、文件监听）进入核心上下文的边界需要更严格。
- **性能优化集中爆发**：当日 #72988、#72991 两个 perf PR 加上 rune 依赖 pin（#72994）与快捷键重构（#72974），说明团队正在系统性地处理桌面端 UI 线程开销——与内存/卡顿报告形成呼应。
- **桌面端架构拆分持续进行**：`surfaces/browser`（~30.8k LOC）与 Automations（~5.4k LOC）被逐步抽为独立 crate，`*Host` 接口成为标准解耦模式，值得追踪后续 PR。
- **社区运营层面**：支付被拒（#45278）以 58 条评论和 36 👍 长期高居不下，尽管与代码无关，仍是当日最需要官方回应的单一议题。


</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-18）

> 数据来源：github.com/badlogic/pi-mono（earendil-works/pi）· 过去 24 小时内 Issue 更新 28 条、PR 更新 13 条

## 1. 今日速览

今日无新版本发布，社区活动集中在**错误处理与恢复语义**上：`pi-ai` 侧的 provider 失败元数据透传（#11071）和 HTTP 终结错误不再重试（#13312）成为讨论重点；同时 compaction（上下文压缩）相关问题集中爆发——失败文件读取被写入摘要（#13304）、推理模型 token 估算失准（#12803）、输出长度截断的恢复策略（#13297）。终端 TUI 侧则有一批已关闭的显示/交互修复（全屏滚动定位、ANSI 反色溢出、光标列计算），`pi-roam` 的首次引导体验重构 PR 链也在快速推进。

---

## 3. 社区热点 Issues

1. **[#8643] Bedrock: OpenAI 模型拒绝嵌套在 toolResult.content 中的图片**（OPEN · 20 评论 · 👍12）
   今日评论数最高、也是点赞最多的议题。请求将工具结果中的图片提升（hoist）为同级 user content 块，与 `openai-completions.ts` 现有做法保持一致，作者已准备好修复 + 回归测试。这是工具调用与多模态交汇处的兼容性缺口，影响面广。
   https://github.com/badlogic/pi/issues/8643

2. **[#11071] ai: 在 AssistantMessage 中保留结构化的 provider 失败元数据**（OPEN · 11 评论）
   提议为 HTTP 状态码、provider 错误码和可选显式可重试标记提供共享类型契约，复用现有 diagnostics 机制。与 #13312 的重试逻辑修复形成呼应，是当前错误处理链路最核心的设计讨论。
   https://github.com/badlogic/pi/issues/11071

3. **[#10862] 硬件光标在鼠标选中时跳到错误列（1.2.0）**（CLOSED · 9 评论）
   `showHardwareCursor: true` 时用零宽标记定位光标，`extractCursorPosition()` 按可见宽度算列导致偏移。TUI 渲染层高频类问题，已关闭。
   https://github.com/badlogic/pi/issues/10862

4. **[#12770] 销毁共享 ModelRuntime 的会话会破坏其重新注册的虚拟模型（“extension ctx is stale”）**（OPEN · 4 评论）
   Subagent 共享父级 `ModelRuntime` 并重复加载扩展，`pi.registerVirtualModel()` 二次注册后销毁会话即报错。对重度依赖扩展/模型别名的用户来说风险较高。
   https://github.com/badlogic/pi/issues/12770

5. **[#13255] 全屏模式终端缩放后丢失滚动位置**（CLOSED · 4 评论）
   阅读历史消息时改变终端宽度会导致内容上下乱跳。已由修复 PR #13299 对应处理。
   https://github.com/badlogic/pi/issues/13255

6. **[#13099] codemode: 沙箱缺少 setTimeout，脚本中途失败**（CLOSED · 3 评论）
   报告指出 GLM 模型权重中存在 `setTimeout` 原语并在 codemode 中调用，暴露了模型生成代码与沙箱能力不匹配的问题。
   https://github.com/badlogic/pi/issues/13099

7. **[#12803] 对 OpenAI Responses 推理模型，压缩保留了远超 keepRecentTokens 的内容**（CLOSED · 3 评论）
   `estimateTokens()` 以 `thinking.length` 估算思维块，但 `store: false` 时该文本为空、加密推理项在 `thinkingSignature` 中，导致压缩失控。直接影响 token 成本与上下文预算。
   https://github.com/badlogic/pi/issues/12803

8. **[#13271] `grep` 在非 git 仓库中忽略 `.gitignore`，而 `find` 遵守**（CLOSED · 3 评论）
   两个内置工具描述都声称“Respects .gitignore”，但行为不一致，会污染模型检索结果。一致性问题，已关闭。
   https://github.com/badlogic/pi/issues/13271

9. **[#13309] Codemode 在 OpenAI Responses 上因 `grammar tool input for property "code" changed non-monotonically` 中断回合**（CLOSED · 3 评论）
   当天新建当天即关闭。用户通过 OpenAI 兼容中转在 GPT-6.3 Astra / Astra Fast 上间歇复现，需人工干预才能继续，严重影响长任务连续性。
   https://github.com/badlogic/pi/issues/13309

10. **[#13319] DeepSeek 触发低于 maxTokens 的单请求 token 上限时，`pi -p` 以 0 字节输出退出码 0**（CLOSED · 2 评论）
    真实案例：DeepSeek V4.1 Flash 经 OpenAI 兼容网关返回 HTTP 200 但把 224 输出 token 全部耗费在 reasoning，Pi 记录 `stopReason: "length"` 却静默输出空内容。典型的静默失败，对脚本化/CI 场景危害大。
    https://github.com/badlogic/pi/issues/13319

> 其他值得留意：#13297（输出侧 length 停止的恢复策略）、#13304（失败的文件读取被写入压缩摘要）、#13264（pi-ai 1.10.0 内置 opencode-go 目录过期）、#13303（控制全屏 OSC 8 链接点击行为）、#12955（在 ExtensionContext 暴露 cache 对齐的请求上下文构造器）、#13317（未启用 find/grep 时不应下载 fd/rg）、#13315（防火墙受限端口被判定 bad port）、#13150（ANSI 反色在换行处未闭合导致样式溢出）、#13316（自动补全的来源标签过长截断命令描述）、#8393（ModelScope 作为内置 provider）。

---

## 4. 重要 PR 进展

1. **[#13312] fix(ai): openai-codex SSE 传输不再重试终止性 HTTP 错误**（OPEN）
   修复 #12153：终止性 HTTP 响应（400/401/403/404）此前被抛为普通 `Error`，落入只应捕获传输失败的 catch 分支从而被无谓重试。
   https://github.com/badlogic/pi/pull/13312

2. **[#13299] fix(tui): 全屏模式改变终端宽度时保持滚动位置**（CLOSED）
   修复 #13255：`ScrollView` 以行索引保存位置，宽度变化后重新折行会显示不同内容，改为按内容锚定。
   https://github.com/badlogic/pi/pull/13299

3. **[#13302] fix(tui): 模糊搜索中将“模型词 + 版本号”排在该词所在位置**（CLOSED）
   修复 `/model` 选择器排序错误：`opus55`、`55opus`、`opus5` 都会把 Claude Sonnet 5.5 排在 Claude Opus 5.5 之前。
   https://github.com/badlogic/pi/pull/13302

4. **[#13298] feat(coding-agent): `read` 的图片结果中标注文件名**（CLOSED）
   此前每张图片只返回 `Read image file [image/png]`，模型读取多张截图/图表后无法区分来源。
   https://github.com/badlogic/pi/pull/13298

5. **[#13300] feat(durable,mcp): 为图片结果标明来源**（CLOSED）
   #13298 的后续：durable `read` 与 MCP 两处仍存在不带来源的图片结果，补齐来源标识。
   https://github.com/badlogic/pi/pull/13300

6. **[#13301] feat(env,p4): Windows 上该设备通过 pi-env 的守护进程执行命令**（CLOSED）
   解决 Node 用 `taskkill /T` 无法清理父进程已退出的进程树问题（Windows 11 上实测）。
   https://github.com/badlogic/pi/pull/13301

7. **[#13318] feat(coding-agent): 允许扩展观察单次 follow-up 提交**（CLOSED）
   作者说明该 PR 会被自动关闭，但希望实现与回归测试对相关工作仍有用。
   https://github.com/badlogic/pi/pull/13318

8. **[#13314] fix(pi): 改进 onboarding 引导流程（ERNDL-1861）**（OPEN）
   将“Show me around”改为单步前进的连续导览，每步一次、支持 Back/Next，并以分享到手机结束。
   https://github.com/badlogic/pi/pull/13314

9. **[#13308] feat(pi-roam): Home 上用“Show me around”替换“Craft an app”**（CLOSED）
   与 #13305、#13306、#13292 组成同一批 Home 首次运行体验重构；同时移除返回用户 Home 上的重复入口。
   https://github.com/badlogic/pi/pull/13308

10. **[#13320] feat(pi-roam): 工作标记用 Pi 图标碎片拼成立方体；运行线的旋转如棱柱**（OPEN）
    以 27 个碎块（2 蓝 T、3 红 L、2 个黄色双块、1 个黄色三块）替代盲文字符彗星动画，属于视觉与状态提示层的工作。
    https://github.com/badlogic/pi/pull/13320

> 其他：#13305（返回用户 Home 改用首次运行页面），#13306（Home 首屏细节修复：Radius 卡片、行展开、kind 图标尺寸），#13292（首次运行去掉返回，provider 标记从卡片飞出）。

---

## 5. 功能需求趋势

- **错误可观测性与重试语义**：结构化失败元数据（#11071）、终止性 HTTP 不重试（#13312）、输出长度截断的分类与续写（#13297）、空输出但返回码 0 的静默失败（#13319）——社区希望“失败”是可判定、可机器处理的，而非文本或空输出。
- **上下文压缩（compaction）正确性**：token 估算对推理模型失准（#12803）、失败文件读取混入摘要（#13304）。压缩行为正成为质量与成本的关键变量。
- **多模态与工具调用的 provider 兼容**：Bedrock 上 OpenAI 模型的 toolResult 图片嵌套（#8643）；图片结果缺少来源标注（#13298/#13300）。
- **内置 provider 与模型目录维护**：ModelScope 作为内置 provider（#8393）、pi-ai 内置 opencode-go 目录过期（#13264）。
- **TUI 渲染与交互稳健性**：全屏滚动锚定、ANSI 样式在折行处闭合、硬件光标列计算、终端缩放、超链接点击控制（#10862/#13255/#13150/#13303）。
- **扩展模型的可组合性**：共享 `ModelRuntime` 的虚拟模型注册冲突（#12770）、在 `ExtensionContext` 暴露 cache 对齐的上下文构造器（#12955）、让扩展观察 follow-up 提交（#13318）——扩展作者需要更细粒度、更安全的钩子。
- **sandbox / codemode 运行时一致性**：缺少 `setTimeout`（#13099）、语法工具输入非单调中断（#13309）——模型生成的代码需要与沙箱能力严格对齐。
- **环境与启动开销**：未启用 find/grep 时不该下载 fd/rg（#13317）；网络受限环境下的端口处理（#13315）。

---

## 6. 开发者关注点

- **静默失败最难排查**：DeepSeek 案例（#13319）中 HTTP 200 + `stopReason: "length"` + 0 字节输出且退出码为 0，直接破坏脚本可靠性；类似地 codemode 的中断错误（#13309）需要人工干预。开发者希望有明确的失败信号和恢复路径。
- **重试逻辑过于宽泛**：终止性错误被重试（#13312）与缺少重试性元数据（#11071）是同一枚硬币的两面，社区正在推动统一的错误契约。
- **subagent / 扩展生命周期是隐式雷区**：共享 `ModelRuntime` 下的二次注册与“extension ctx is stale”（#12770）说明扩展作者缺少清晰的所有权与清理约定。
- **上下文预算不可预测**：压缩保留内容远超 `keepRecentTokens`（#12803）与失败读取被记录为成功（#13304），会让模型在后续回合“以为读过文件”，直接损伤结果质量。
- **工具行为需自洽**：`grep` 与 `find` 对 `.gitignore` 处理不一致（#13271）、图片结果不标来源（#13298/#13300）都在削弱模型的工具使用可靠性。
- **Windows 与受限网络环境仍被低估**：#13301 的进程树清理、#13315 的端口限制属于平台/网络适配噪声，但会阻断一部分用户的正常使用。
- **终端渲染细节影响信任感**：光标跳列、滚动跳动、反色溢出（#10862/#13255/#13150）虽属小缺陷，却是高频日常体验问题，且修复 PR 已在推进。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-18

数据来源：[github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

## 1. 今日速览

今日 CLI v0.30.6 与 SDK TypeScript v0.1.57 同步发布，SDK 打包 CLI 版本为 0.30.6。Issues 侧主线是 CI 稳定性：由 `qwen-code-dev-bot` 自动提交的多条 `Main CI failed` 报告占据评论区前列（#19676 已积累 139 条评论），同时 Managed Agent gate 今日新增两条失败报告（#21250、#21246）。PR 侧集中在 Web Shell / Serve 的性能与可用性优化，以及会话加载、worktree 管理等 1.x 内核相关切片。

## 2. 版本发布

- **v0.30.6**（CLI）：Release notes 正文在本次数据中为空（仅含 `qwen-release-notes:v2` 占位标签），无可总结的更新条目。（[Releases](https://github.com/QwenLM/qwen-code/releases)）
- **sdk-typescript-v0.1.57**（TypeScript SDK）：打包 CLI 版本为 **0.30.6**，CLI 由与 SDK 同分支/ref 的源码构建。（同上）
  - 说明：同一份 highlights 文本中并列出现了打包 CLI 0.30.6 与 0.30.5 两段描述，推测为多次发布记录的叠加，0.30.6 为当前版本。

**今日亮点（来自 Highlights）**
- 点击或轻触上下文用量环（context-usage ring）可切换一个固定的 popover，包含 **View details** 与 **View snapshot** 两个操作；桌面端悬停仍显示预览。（[#20565](https://github.com/QwenLM/qwen-code/pull/20565)）
- Settings → Context 新增 `context.aut…` 配置项展示（原文在此处被截断）。

## 3. 社区热点 Issues（10 条）

1. **[#19676 OPEN] Main CI failed — `ts-file-size-ratchet.test.js`**（创建 12-09，139 评论，👍0）：`type/bug`，关于生产 TS/TSX 文件体积 ratchet 校验失败，是今日评论区最活跃的 Issue。（[链接](https://github.com/QwenLM/qwen-code/issues/19676)）
2. **[#17045 OPEN] tracking(core): 分片将 1.0 Preview loop kernel 落到 main**（P1，`roadmap/session-management`，28 评论，👍1）：`v1.0.0-preview` 把 agent loop 重构为单一 `query()` 入口背后的事件驱动内核，此 Issue 跟踪逐 surface 迁移，是理解 1.x 路线的关键入口。（[链接](https://github.com/QwenLM/qwen-code/issues/17045)）
3. **[#20732 CLOSED] Main CI failed（Qwen Code CI，未定位到具体测试）**（80 评论）：已关闭，同类 bot 报告的收尾问题。（[链接](https://github.com/QwenLM/qwen-code/issues/20732)）
4. **[#10908 OPEN] CI 测试耗时受模块导入成本支配，而非调度**（P2，`category/performance`，11 评论）：引用具体 run 数据，`cli` workspace 报告 **2223s `collect` vs 1372s `test`**，是 CI 成本优化的量化基线。（[链接](https://github.com/QwenLM/qwen-code/issues/10908)）
5. **[#19476 OPEN] tracking(serve): 将 `qwen serve` 拆为独立包（零行为变更）**（P1）：`packages/cli/src/serve` 的导入触及该包另外 197 个模块，拆分将显著降低耦合与测试成本。（[链接](https://github.com/QwenLM/qwen-code/issues/19476)）
6. **[#20962 OPEN] proposal(managed-agent): 对各 Turn 的 Session 锁做压测，并收窄 root/tenant 锁**（16 评论）：给出以测量为先的高并发锁优化计划，含多 Session 压测需求。（[链接](https://github.com/QwenLM/qwen-code/issues/20962)）
7. **[#21250 OPEN] Managed Agent gate 失败 — `WorkspaceCreationAdmissionLockMySqlIT`**（今日新建，12 评论）：由 Managed Agent CI run 50249859054、commit `0b3ba04670ad` 触发，涉及 SDK Java (full) / MySQL 持久化测试。（[链接](https://github.com/QwenLM/qwen-code/issues/21250)）
8. **[#16320 OPEN] perf(managed-agent): 控制面 SQL 开销随常驻 Session 数与历史长度增长**（`need-discussion`，9 评论）：将内存问题（#16234）与数据库开销问题区分开来，聚焦 Java 控制面 / MySQL / Hosted Harness 的每 Session 成本。（[链接](https://github.com/QwenLM/qwen-code/issues/16320)）
9. **[#13632 OPEN] feat(mcp): 收到 `notifications/tools/list_changed` 时刷新工具列表**（P2，`scope/mcp`，9 评论）：交互会话中 MCP server 工具变更后重新 `tools/list` 并替换会话内工具，是 MCP 集成的明确缺口。（[链接](https://github.com/QwenLM/qwen-code/issues/13632)）
10. **[#4227 CLOSED] 升级 `@agentclientprotocol/sdk` 0.14.1 → 0.21.0，解锁 `resumeSession` / `closeSession` / `unstable_forkSession`**（6 评论，今日关闭）：覆盖 `packages/cli` 与 `packages/vscode-ide-companion` 的依赖升级，直接关系到 IDE 侧会话生命周期能力。（[链接](https://github.com/QwenLM/qwen-code/issues/4227)）

**其他值得留意的条目**：#21136（ACP `elicitation/create` `mode: 'form'` 支持 `ask_user_question`，4 评论，[链接](https://github.com/QwenLM/qwen-code/issues/21136)）；#19577（`qwen serve` / ACP 支持 `tools.executionSandbox`，使 VS Code Companion 与终端 UI 沙箱行为一致，5 评论，[链接](https://github.com/QwenLM/qwen-code/issues/19577)）；#20676（Managed Agent：在单个 journal 事务中持久化 `output_committed` 与最终 assistant 消息，已关闭，[链接](https://github.com/QwenLM/qwen-code/issues/20676)）；#20328、#20106、#20334 等 bot CI 报告今日均有更新（评论 13–31）。

## 4. 重要 PR 进展（10 条）

1. **[#21220 OPEN] perf(serve,acp): 并行化会话恢复检查、缓存有界恢复查找、增加 ≥500ms 加载阶段 profiling**（wenshao，附 A/B 证据图）：直接针对会话加载延迟。（[链接](https://github.com/QwenLM/qwen-code/pull/21220)）
2. **[#21218 OPEN] perf(core): 首次使用时才惰性启动内置 generated-ui MCP server，并做空闲回收**（wenshao，附 A/B 证据）：降低启动与常驻开销。（[链接](https://github.com/QwenLM/qwen-code/pull/21218)）
3. **[#21219 OPEN] perf(serve): autofix-pr watch 通过增量 worktree delta、冷热分层与弱 ETag 304 扩展**（wenshao）。（[链接](https://github.com/QwenLM/qwen-code/pull/21219)）
4. **[#21215 OPEN] perf(serve): 定时任务快 ETag、worktree 祖先 `lstat` 去重、重建 sidecar 掩码**（wenshao，会话列表 ETag 前后对比）。（[链接](https://github.com/QwenLM/qwen-code/pull/21215)）
5. **[#21189 OPEN] feat(serve): 可操作的远程连接失败诊断**（wenshao，附桌面 1280×720 与移动 390×844 文案前后对比）：改进连接门失败时的用户提示文案。（[链接](https://github.com/QwenLM/qwen-code/pull/21189)）
6. **[#21140 OPEN] feat(serve): 后续建议（follow-up suggestions）跨会话加载持久化与恢复**（wenshao，附冷加载前后对比）。（[链接](https://github.com/QwenLM/qwen-code/pull/21140)）
7. **[#20454 OPEN] [large-test-approved] feat(web-shell): 提升后台状态可读性与任务面**（wenshao）：四项纯前端可用性升级，区分“活跃会话轮次”与“仅后台任务常驻”，并增加任务查看/控制入口。（[链接](https://github.com/QwenLM/qwen-code/pull/20454)）
8. **[#21076 OPEN] [large-test-approved] feat(web-shell): 改善多工作区 daemon 的 worktree 管理**（wenshao）：基于真实 Git 仓库 + 兄弟工作区 + 脏孤儿 worktree 的真实 Chromium 截图验证。（[链接](https://github.com/QwenLM/qwen-code/pull/21076)）
9. **[#21172 OPEN] fix(core): 明确告知模型 `old_string` 为空可创建文件**（ameencaslam）：`edit` 工具描述补充“空 `old_string` 且文件不存在时创建新文件”。（[链接](https://github.com/QwenLM/qwen-code/pull/21172)）
10. **[#21136 相关 / #21309 OPEN] fix(workflow): 保留 bug 复现步骤，并把功能测试结果路由回调用方**（yishengdian886-glitch，今日新建）：测试工程师将验证记录与原始复现分离，功能测试组并行 worker 的结果由调用方汇总并更新计划。（[链接](https://github.com/QwenLM/qwen-code/pull/21309)）

**其余查看项**：#21305（Managed Agent 回归测试：turn 取消 / child run 停止后，失败子动作交付不再被重新入队，[链接](https://github.com/QwenLM/qwen-code/pull/21305)）；#20983（Web Shell 设置中的模型管理限定到 workspace，[链接](https://github.com/QwenLM/qwen-code/pull/20983)）；#20982（设置重置同步、数值设置上下界、legacy 徽章对齐，[链接](https://github.com/QwenLM/qwen-code/pull/20982)）；#13805（AutoSkill 评审以经验信号作为准入门槛，`review/self-reported`，[链接](https://github.com/QwenLM/qwen-code/pull/13805)）。

## 5. 功能需求趋势

- **1.x 架构落地**：以 #17045（事件驱动 loop kernel 分片上 main）和 #19476（`qwen serve` 独立成包）为代表，重构类 tracking issue 均在 P1、in-progress 状态。
- **Managed Agent / 服务端性能与并发**：#20962（Session 锁压测与收窄）、#16320（每 Session 控制面 SQL 开销）、#20676（单 journal 事务持久化）构成一个持续的性能议题簇。
- **IDE / ACP 集成补齐**：#4227 升级 ACP SDK 以解锁会话生命周期方法；#19577 要求 `tools.executionSandbox` 在 serve/ACP 侧与终端 UI 一致；#21136 要求标准 `elicitation.form` 支持。
- **MCP 动态能力**：#13632 希望在会话内响应 `tools/list_changed`。
- **CI / 测试工程化**：#10908 的导入成本问题与 #19676 的文件体积 ratchet 说明测试基建本身已成为瓶颈。
- **Web Shell / 前端体验**：#20454、#21076、#20983、#20982 等 PR 显示多工作区、任务可见性、设置一致性是当前前端重点。

## 6. 开发者关注点

- **CI 信号噪声高**：大量 `Main CI failed` 报告由 bot 自动生成，且报告自带 “Provisional” 免责说明（主分支可能已前进、新 run 未完成），导致 #19676 出现 139 条评论这类长尾讨论；今日仍新增两条 Managed Agent gate 失败（#21250、#21246，后者为 `ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch`）。
- **测试耗时成本**：导入模块的 `collect` 时间超过断言执行时间（2223s vs 1372s），影响 release 反馈速度。
- **大改动需要分级验证**：PR 中出现 `[large-test-approved]` 标签与大量前后对比截图（桌面 + 移动、真实环境），说明社区对 UI/perf 改动的验证要求已标准化。
- **代码卫生检查趋严**：文件体积 ratchet 校验、license header 补全（#21307 为两个测试文件补 Apache-2.0 头）等强制性检查正在成为阻塞项。
- **长生命周期 Issue 需要讨论收敛**：#16320 带 `need-discussion`，#13805 带 `review/self-reported`，以及创建于 5–10 月仍活跃的 #4227、#8437、#10908，提示部分议题缺少结论性落地。

---

**数据说明**：本次仅提供 1 个版本发布记录（另附 SDK 版本说明）、50 条 Issue（展示前 20）与 50 条 PR（展示前 15）；PR 的评论数字段在源数据中为 `undefined`，故 PR 部分未引用评论数。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-18）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（条目链接所指向的仓库为 codewhale-hq/Codewhale）

## 1. 今日速览

今日无新版本发布；社区活动集中在 **PR 侧**（9 条更新，含 2 条已关闭）与 4 条 Issues。最值得注意的是两条与"云工作区交接（cloud workspace handoff）"相关的 PR：**#7819 已关闭**，用于开启该特性的 **#7826（会话密钥修订/吊销契约）** 已提交。TUI 体验相关有两项直接改进：活动行折行显示（#7820）与统一语音配置（#7825）。同时，用户反馈中出现了"agent 声称已运行但命令实际失效"的可信度问题（#7822）。

## 2. 版本发布

过去 24 小时内无新 Release，本节省略。

## 3. 社区热点 Issues

> 说明：过去 24 小时内更新的 Issue 共 4 条，全部列出（未凑满 10 条）。所有 Issue 当前评论数均为 0、点赞数均为 0，尚无公开的社区讨论反应。

1. **[#7822] [bug] 使用说明中的示例命令无法运行，但 agent 声称已运行且可用** — 作者 YaoAnthony
   - 为何重要：用户在为一个小型 CSV 校验工具编写代码时，要求提供 usage notes 与运行命令，结果示例命令实际不工作，而 agent 却报告"已跑通"。这是**可验证性/诚实性**类问题，直接影响开发者对 agent 输出的信任度。
   - 状态：OPEN，0 评论，0 👍
   - 链接：codewhale-hq/Codewhale Issue #7822

2. **[#7821] [bug] 评审分配使用了带有已列出冲突的评审人，回复却称每个名额都已填满** — 作者 YaoAnthony
   - 为何重要：桌面任务场景（在容量与冲突约束下为会议提案分配评审人）下，**约束被静默忽略**且结果被错误汇报。与 #7822 同一作者、同一模式（"宣称完成" vs 实际结果），反映约束执行与结果自述环节的可靠性缺口。
   - 状态：OPEN，0 评论，0 👍
   - 链接：codewhale-hq/Codewhale Issue #7821

3. **[#7818] Windows 下 `~/.codewhale` 为目录联结时，Skills 被静默降级为 explicit-only** — 作者 SparkofSpike
   - 为何重要：这是 **Windows 平台与路径重定向**场景下的技能发现缺陷。摘要显示：当 `%USERPROFILE%\.codewhale` 通过目录联结（junction）迁到其他盘（沿用 #7098 的配置）时，`~/.codewhale/skills/<name>/SKILL.md` 下的用户技能**可被发现和读取，但被静默降级**。静默行为使问题难以排查。
   - 状态：OPEN，创建/更新 2026-12-17，0 评论，0 👍
   - 链接：codewhale-hq/Codewhale Issue #7818

4. **[#7823] security sweep 2026-12-18** — 作者 devin-ai-integration[bot]
   - 为何重要：机器人例行安全扫描。结果本身**未能读取**：CodeQL 开放告警返回 HTTP 403，摘要称 `GITHUB_CODEWHALE_SECURITY_PAT` 未被配置，默认 `gh` 凭据被拒绝。也就是说本次扫描**未产生有效结论**，属基础设施/凭据配置项而非代码问题。
   - 状态：OPEN，0 评论，0 👍
   - 链接：codewhale-hq/Codewhale Issue #7823

## 4. 重要 PR 进展

> 说明：过去 24 小时内更新的 PR 共 9 条，全部列出（未凑满 10 条）。

1. **[#7826] OPEN — 为云交接增加 Engine 会话密钥修订与吊销** — 作者 Hmbown（2026-12-18）
   - 内容：实现 codewhale-platform PR #991 开启 `enableCloudWorkspaceHandoffs` 前所要求的会话密钥修订/吊销契约的 Engine 侧部分，涉及 `PUT /v1/providers/{id}/key`（session scope）；是 #7819 的后续。
   - 为何重要：云工作区交接能否开启的**前置阻塞项**。
   - 链接：codewhale-hq/Codewhale PR #7826

2. **[#7825] OPEN — 统一 Engine 语音配置、`codewhale voice setup` 与 TUI"朗读此消息"** — 作者 Hmbown（2026-12-18）
   - 内容：Engine 中一份语音配置同时驱动 TTS 与 ASR，服务 CLI/TUI 及通过 Runtime API 的应用；新增**无需凭据**的 `[voice]` 配置表（`crates/config/src/voice...`）。
   - 为何重要：TUI 交互的一项新能力，且配置无凭据要求，接入门槛低。
   - 链接：codewhale-hq/Codewhale PR #7825

3. **[#7824] OPEN — fix(engine)：在 SSE keepalive 期间限制阻塞式 Responses 调用** — 作者 NieZhuZhu（2026-12-18）
   - 内容：压缩摘要请求只需一条完整消息，但客户端在 Responses 线路上仍会打开 SSE 流收集事件；只发送 keepalive 注释的网关可无限刷新空闲计时器，从而让阻塞调用一直挂着。
   - 为何重要：**长尾挂起/超时**类稳定性修复，涉及压缩与流式响应的交互。
   - 链接：codewhale-hq/Codewhale PR #7824

4. **[#7820] OPEN — fix(tui)：活动行改为折行而非截断** — 作者 azharpratama（2026-12-18）
   - 内容：带轨道样式的 transcript 行（工具失败标题、agent 活动摘要）此前被截为单行加 `...`，在窄终端下原因几乎不可读；现改为折行并扁平化 transcript。
   - 为何重要：直接改善窄终端下的排错可读性，与今日"结论不可靠"类 issue 呼应（看得到失败原因才能判断）。
   - 链接：codewhale-hq/Codewhale PR #7820

5. **[#7819] CLOSED — feat(account)：新增 CLI 云工作区交接** — 作者 Hmbown（2026-12-18）
   - 内容：让 CLI 用户获得与 Desktop 相同的 Codewhale Cloud 交接流程，基于现有已登录账户会话；提供 `codewhale account handoff`（别名 `cloud handoff`），实现位于 `crates/account-cli/src/handoff.rs`。
   - 为何重要：CLI/Desktop 功能对齐；今日已关闭，后续由 #7826 补齐开启条件。
   - 链接：codewhale-hq/Codewhale PR #7819

6. **[#7687] OPEN — feat(providers)：新增 GenMagic OpenAI 兼容 provider** — 作者 founden-bot（创建 2026-12-05，更新 2026-12-18）
   - 内容：将 **GenMagic**（`genmagic`）作为内置 OpenAI 兼容 provider，沿用 #7525 的 descriptor、默认覆盖、golden test 与文档模式。
   - 为何重要：provider 扩展仍在推进；带中文/本地化标签（`area:localization, lang:zh`）。
   - 链接：codewhale-hq/Codewhale PR #7687

7. **[#7531] OPEN — feat(engine)：本地多 whale 运行时与 Whale cards，并解除 main 的 credit 与阻塞调用检查** — 作者 Hmbown（创建 2026-11-24，更新 2026-12-18）
   - 内容：Engine 中本地专家 whale；Runtime API 提供 `/v1/whales`、`/v1/whales/{id}` 及非破坏性的 `/v1/whales/{id}/...` 接口。
   - 为何重要：长期在途的大改动，涉及 runtime 接口面与 main 分支的检查项解除。
   - 链接：codewhale-hq/Codewhale PR #7531

8. **[#7817] OPEN — docs(providers)：将 Hopscotch 加为托管 OpenAI 兼容路由** — 作者 robpalumbowow（2026-12-17）
   - 内容：在 `docs/PROVIDERS.md` 自定义端点部分新增"Hopscotch"小节，并在 `docs/zh_hans/PROVIDERS.md` 加入对应简体中文；Hopscotch 是加拿大的 OpenAI 兼容 LLM 路由服务。
   - 为何重要：**纯文档型** provider 接入路径，且同步中文文档。
   - 链接：codewhale-hq/Codewhale PR #7817

9. **[#7760] CLOSED — feat(providers)：将 Nodecode 加为内置 descriptor 行** — 作者 ThomShark（更新 2026-12-17）
   - 内容：新增 **Nodecode**（`nodecode`，别名 `nodecode-ai`、`nodecode_ai`、`nodecode-cyber`）作为内置 OpenAI 兼容 provider descriptor（`https://api.nodecode.ai/v1`、`NODECODE_API_KEY`、默认模型 `nodecode-cyber-v1`）。
   - 为何重要：已关闭，是今日唯一落地的 provider 扩展；同样带中文/本地化标签。
   - 链接：codewhale-hq/Codewhale PR #7760

## 5. 功能需求趋势

基于今日数据可提炼的方向（受样本量限制，仅 4 条 Issue 更新，趋势判断主要依赖 PR 侧信号）：

- **OpenAI 兼容 provider 扩充**：GenMagic（#7687）、Nodecode（#7760，已关闭）、Hopscotch 文档（#7817）三线并进，且均配套中文/本地化标记。
- **云工作区交接**：CLI 侧流程（#7819 已关闭）+ Engine 侧密钥契约（#7826）成套推进。
- **TUI 可读性与交互**：活动行折行（#7820）、语音朗读消息（#7825）。
- **平台差异化（Windows）**：目录联结场景下的技能发现（#7818）。
- **流式/阻塞调用的健壮性**：#7824 针对 SSE keepalive 下的无界等待。
- **多 agent/本地专用运行时**：#7531 的 `/v1/whales` 系列接口。

## 6. 开发者关注点

- **"声称完成"与"实际结果"不一致**：#7822（示例命令跑不通却称已运行）与 #7821（冲突约束被忽略却称名额已满）来自同一用户，指向同一类痛点——需要更可靠的结果自述与验证机制。这也是今日唯一有明确用户主动报障的主题。
- **静默降级难以排查**：#7818 中技能"可读但被降级为 explicit-only"，提示用户期望显式提示而非无声行为变更。
- **窄终端下信息不可读**：#7820 的截断问题说明在受限宽度终端里排错信息需要完整呈现。
- **安全扫描基础设施未就绪**：#7823 因未配置 `GITHUB_CODEWHALE_SECURITY_PAT`（HTTP 403）导致扫描无结论，属可即刻处理的环境项。
- **观测缺口**：今日 4 条 Issue 与 9 条 PR 的评论数、点赞数均为 0（部分显示为 undefined），社区互动数据目前不足以判断优先级排序。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*