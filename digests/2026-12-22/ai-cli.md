# AI CLI 工具社区动态日报 2026-12-22

> 生成时间: 2026-12-22 17:35 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比报告 · 2026-12-22

## 1. 生态全景

AI CLI 工具已进入**“模型迭代 × 成本治理 × 自动化可靠性”三线并进**的阶段：Claude Code、Copilot CLI、OpenCode 同日接入或发布 Opus 5.6 / Sonnet 5.6 等新模型，能力升级速度超过配置与额度治理的跟进速度。社区注意力正从“能不能用”转向“跑得对、花得少、看得见”——额度异常耗尽、静默挂起、安全边界缺失三类问题在几乎每个仓库复现。同时，各工具都在加固执行层（沙箱、审批、权限语义），但实现路径分歧明显，尚未形成共识。桌面端（OpenCode、Pi Roam）与远程/移动控制（Claude Code、Copilot、Codex）成为新增量主线。

## 2. 各工具活跃度对比

| 工具 | Release（24h） | Issues 动态 | PR 动态 | 今日焦点 | 活跃评级 |
|---|---|---|---|---|---|
| **Claude Code** | 2 个（v2.1.354 / 355） | 10 条热点，最高 273 评论 / 377 👍（#114233 Chrome 封禁 amazon.com） | 仅 3 条且均 CLOSED，无合并 | 新默认模型上线 + 额度/成本治理 | 中高（版本活跃，PR 侧静默） |
| **OpenAI Codex** | 10 个 `rust-v0.180.0-alpha.*` | 50+ 更新，最高 259 评论 / 261 👍（#58530 用量限制） | 50+ 更新，多为 bot 批量合并 | Guardian v2 安全隔离、MCP 检索、沙箱 | 最高（迭代密度第一） |
| **Gemini CLI** | 0 | 10 条热点，最高 14 评论（#22323 子代理误报成功） | 10+ 条修复（含 P1 security #30996） | 子代理语义正确性、沙箱与状态机修复 | 中高（修复驱动） |
| **GitHub Copilot CLI** | 2 个预发布（v1.0.130-2 / -3） | 23 条更新，最高 👍 19（#2901 MCP 懒加载） | 仅 1 条（文档类，OPEN） | 接入 Opus/Sonnet 5.6、Assisted Permissions、MCP 生态 | 中（版本活跃，PR 稀少） |
| **Kimi Code CLI** | 无 | 无 | 无 | — | 静默 |
| **OpenCode** | 3 个（v2.6.7 + cli-rs preview.7/8） | 10 条热点，最高 31 评论（#37216 TUI i18n） | 15+ 条，含大批 desktop 内存优化 | Persistent 模式扩展、Rust 原生客户端预览 | 最高（功能 + 性能双线爆发） |
| **Pi (pi-mono)** | 1 个（v1.11.0） | 50 条更新，最高 21 评论 / 13 👍（#8643 工具结果图片） | 10 条，含 Code Mode 运行时迁移 OPEN | Roam 桌面端打磨、IME、模型目录开放 | 高（桌面端集中攻坚） |
| **Qwen Code** | 4 个（v0.31.0、SDK、bun-aot 预览） | 10 条热点，最高 183 评论（#20732 main CI failed） | 10+ 条堆叠 PR | 多租户公平调度、MySQL 后端、CI 可靠性 | 高（企业服务化方向） |
| **DeepSeek TUI** | 0 | 32 条更新，最高 13 评论（#6184 引擎静默冻结） | 28 条更新，含 6 条工程债清理 | MCP 稳定性、prompt-cache 成本、代码拆分 | 高（工程债集中偿还） |

> 说明：数据口径为各仓库摘要所述 24 小时窗口；Kimi Code CLI 摘要明确标注无活动，故计为静默。

## 3. 共同关注的功能方向

**① 额度与成本的可编程治理（跨 7 个工具的共识）**
- Claude Code：hook 感知令牌耗尽与恢复时间（#55945）、非交互会话 `--wait-on-usage-limit`（#41502）；子代理 48 分钟耗尽周额度（#119320）。
- Codex：Plus 权益保留（#58530）、周额度数小时耗尽（#67784）、异常重置（#69500）。
- Copilot CLI：compaction 单次消耗 1,000 credits / $10（#5775）。
- DeepSeek TUI：prompt-cache 失效导致重复计费（#7912、#7913）。
- Pi：`cost: {}` 产生 NaN 费用（#10507）。
- 诉求已从“别扣我额度”升级为“计量可解释、异常可回滚、状态可编排”。

**② 安全默认值（执行前生效，而非事后报错）**
- Claude Code：指令文件不可强制（#53223）、auto mode 下 `pkill -f "cat"` 误杀全部 GUI 应用（#100684）、权限提示数字键误批准（#55854）。
- Codex：Guardian v2 要求宿主 opt-in 本地 skill 信任（#70122）、hook 输出降级为不可信（#70142）。
- Gemini CLI：沙箱拒绝判断 `exitCode !== null` 类型 bug（#30996）、`approvalMode` 静默放宽到 yolo（#30819）。
- Copilot CLI：`--deny-tool="read(...)"` 通配失效（#2722）。
- OpenCode：`content_filter` 中止后残留输出污染会话（#75314）。

**③ 子代理 / 多 agent 的可观测性与可控性**
- Gemini CLI：#22323（触达 MAX_TURNS 仍报 success）、#21968（不主动用 skills/subagents）、#22601（评测基线）、#22598（轨迹可查看）。
- Codex：#68860（新模型可选但云子代理不支持）、#70100（turn 术语统一）。
- Claude Code：#119320（子代理扇出无上限）。
- OpenCode：`/goal` 轮次上限硬编码 50（#62724）、`/swarm` 多 agent 编排（#75251）。
- Qwen Code：Trajectory 面板投影 managed 子代理层级（#21867）。

**④ 会话恢复与长时任务可靠性**
- Copilot CLI：#5836（超大会话相对 v114 回归）、#5817（恢复时缓存重写）。
- Codex：#37403（macOS Remote Control 挂起四个月）。
- DeepSeek TUI：#6184（引擎无日志静默冻结）、#7914（shell 退出后等 120s 超时才报错）。
- Gemini CLI：#30980（checkpoint 恢复被 `git clean` 删除）、#30920（`minRetention` 未生效）。

**⑤ MCP 生态成熟化**
- Copilot CLI：#2901（懒加载，👍 19）、#5540（MCP Tasks 声明与行为不一致）、#5834（`allowManagedMcpServersOnly` 与文档不符）。
- DeepSeek TUI：#7909（启动 >5s 的 server 反复重启）、#7910（慢 server 阻塞其他 server）、#7917（同名覆盖丢配置）。
- Pi：#13444（反向——外部 MCP 客户端安全访问 Roam，带作用域与可撤销授权）。
- Codex：#70114（超出字节预算的 MCP 工具改为可搜索）。

**⑥ 跨平台与本地化**
- IME/非拉丁输入：Pi（#13470 中文输入法回车误发送、#13467 越南语无法输入）。
- Wayland/WSL2：Gemini CLI（#21983、#31007）。
- macOS 隐私/网络：OpenCode（#58080 本地网络限制 `EHOSTUNREACH`）。
- Windows 专属：Codex（MSIX 沙箱、副盘安装、ACL、SQLite 文件占用，缺陷密度最高）。
- i18n：OpenCode（#37216 TUI 31 评论）、DeepSeek TUI（#7927 中文文案未经 review 进 main）。

## 4. 差异化定位分析

| 维度 | Claude Code | Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code | DeepSeek TUI |
|---|---|---|---|---|---|---|---|---|
| **功能侧重** | 模型前沿（5.6 双默认）+ 1M 上下文 + Chrome/Desktop 扩展 | Guardian 安全隔离 + 沙箱 + Computer Use/Skydive | 子代理体系 + AST 感知代码理解 | 企业 MCP 策略 + 托管插件 + Assisted Permissions | 自治工作流 `/goal` + desktop Rune + Rust 原生客户端 | Roam 桌面工作区 + 模型目录开放 | Managed Agent 服务化（多租户、MySQL） | TUI 内核可靠性 + prompt-cache 友好 |
| **目标用户** | 广度最大，个人到广告/KDP 卖家等业务工作流 | 企业受管环境（Windows/桌面 CLI 双生产链路） | IDE 与代码库探索者 | 企业策略管控 + 跨工具迁移用户（#508 提及并用 Claude CLI） | 重度长任务用户 + 插件生态 | 桌面工作区（Mac）与自建网关用户 | 自托管/云原生 managed runtime 运维方 | 重度 TUI 用户、多 provider 路由用户 |
| **技术路线** | 版本驱动模型默认切换，PR 侧极低活跃 | Rust 主干 + 一天 10 个 alpha + bot 批量合并 | 修复与状态机语义收敛 | 预发布小步快跑 + 跨模型接入 | TS 主实现 + Rust `cli-rs` 并行追赶 ACP parity + Rune 化 desktop | Code Mode 运行时从 QuickJS 迁至 djs | Java/TS 双栈，堆叠 PR 密集 | Rust，单日 6 条代码拆分 Issue |
| **今日最突出信号** | 回归响应慢（17 天未解） | 发布说明缺失、配额不信任 | 子代理“成功”不可信 | 权限“全有或全无” | desktop 内存泄漏 + 性能 PR 爆发 | IME 修复极快，桌面端打磨期 | CI 噪音吞噬注意力 | 工程债偿还与成本类 p1 无人认领 |

## 5. 社区热度与成熟度

**第一梯队（高活跃 + 高迭代）**
- **OpenCode**：功能与性能双线同日爆发（v2.6.7 + 两个 preview + 15 条 PR，其中 8 条 desktop 内存优化）。处于“新形态快速扩张”阶段，成熟度最低但演进最快。
- **Codex**：迭代密度最高（10 alpha + 50 PR），但呈现两个成熟度信号——bot 批量合并与 alpha 无 changelog，说明工程流水线成熟、发布沟通不足。Windows 端缺陷密度是其最大成熟度短板。
- **Pi**：Roam 桌面端反馈 24 小时内“密集反馈 + 迅速关闭”的闭环（#13470 → PR #13518），响应质量高；但打包完整性（缺 npm、LaunchAgent 权限归属）显示尚在“能用→日常可用”过渡期。

**第二梯队（活跃但呈特定节奏）**
- **Claude Code**：版本线重磅（两个 5.6 默认模型）但 PR 侧仅 3 条均 CLOSED、无合并——呈现“官方直推 + 社区 PR 边缘化”结构。成熟度体现在版本交付能力，短板在回归响应的时限（#114233 跨 17 天 273 评论）。
- **Gemini CLI**：无 Release，全部精力在修复（P1 security、沙箱路径、checkpoint、history 污染），呈现“质量收敛期”，子代理已可用但语义正确性待补。
- **DeepSeek TUI**：无 Release，32 Issue + 28 PR 中大量 `agent-ready` 与 6 条代码拆分 Issue，是典型的**工程债集中偿还期**——活跃度极高但产出偏结构性而非功能。
- **Qwen Code**：发布与现实脱节——4 个 Release 与多租户调度设计讨论并行，但 CI 可靠性问题（#20732 183 评论、#21246 82 评论）持续消耗社区注意力，是“基础设施拖累成熟度”的样本。

**第三梯队（版本活跃、社区侧稀薄）**
- **Copilot CLI**：2 个预发布 + 23 Issue，但 PR 仅 1 条文档更新、👍 最高仅 19。社区规模小但企业诉求密度高（策略、身份隔离、托管插件）。

**静默**
- **Kimi Code CLI**：24 小时无活动。

## 6. 值得关注的趋势信号

**① 成本治理正在成为独立的产品能力面**
七款工具同时出现额度/计费议题，且提出者已开始要求**可编程语义**（额度耗尽事件、恢复时间戳、会话级预算、token 用量事件带真实模型 ID）。对决策者的意义：额度模型若设计为不可编排，会在自动化与多 agent 场景下迅速变成硬约束。建议将“额度/预算”视为与“工具/权限”同等的一等配置项。

**② 新模型默认切换的“配置滞后风险”**
Claude Code 上线 5.6 默认模型同日，社区仍在报告 Web 端 effort 选择器被移除、协调器锁定 Opus 5.5 低 effort（#106126）；Codex 模型选择器已暴露 GPT-6.3 Astra 但后端不支持（#68860）。信号：**模型可用性与前后端支持、UI 可控性存在系统性滞后**，升级窗口期需要为此留出验证步骤。

**③ 权限控制正在从“行为拦截”转向“信任边界声明”**
Codex Guardian v2 要求宿主 opt-in 本地 skill（#70122）、hook 输出降级为不可信（#70142）；Gemini CLI 收紧 ACP `approvalMode`（#30819）；Copilot CLI 企业策略拦截托管插件 MCP（#5834）。对插件与 hook 作者的直接参考价值：**应假定本地资源默认不可信、需显式声明并适配更窄的信任假设**，而非依赖“本地即安全”。

**④ “静默失败”是最难排查的缺陷类别**
Pi（NaN 费用、首轮缺 skills、compaction 丢会话 ID、Vertex ADC 立即登出）、DeepSeek TUI（引擎冻结无日志、shell 退出后静默等超时）、Copilot CLI（自动更新静默导致 agents 不加载）、Codex（Always allow 失效）。共同特征：不报错，结果悄悄变错。对开发者的建议：将“失败必须可见”作为验收项，而非仅验证成功路径；同时优先关注超时与看门狗类 PR（#7870、#21917、#7914）。

**⑤ 平台差异是最高频的噪声来源，而 evals 覆盖率不足**
macOS 本地网络策略、Wayland 浏览器、WSL2 剪贴板、Windows MSIX/ACL/SQLite 锁、IME `keyCode` 229、非 ASCII 路径、CRLF 行尾。Gemini CLI 社区明确以“补行为 eval”作为解法（#22465、#22601），Pi 社区则要求为 IME 建立回归用例。信号：**跨平台行为回归尚未被 eval 体系覆盖**，是当前可用性损耗的主要来源。

**⑥ 子代理的瓶颈已从“能否启动”转向“是否可信”**
触达轮次上限仍报 success（#22323）、无预算上限扇出耗尽周额度（#119320）、模型不主动调用技能（#21968）但又在随机目录生成临时脚本（#23571）、直接执行 `git reset --force`（#22672）。社区诉求指向两个明确要求：**终止原因须作为独立语义暴露**，以及**行为边界须确定性、可预期**。对使用多 agent 编排的团队，这是当前最需要在集成层自行补上护栏的位置。

**⑦ 对话式/自然语言操作尚不可信，但需求明确**
“撤销上一轮”失败（#7915）、`/purge` 缺预览导致确认结果不一致（#7808）。用户希望安全、可预检的自然语言操作入口——这是一个尚未被任何工具完整解决的空白区。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills，截止 2026-12-22。所有 PR 与 Issue 均为 **OPEN** 状态，评论数/点赞数未在数据中提供时标注为“未获取”。

---

## 1. 热门 Skills 排行（PR）

> 注：本次提供的 PR 数据中「评论数」字段均为 `undefined`、👍均为 0，无法按评论数真实排序。以下按**社区讨论的实质议题热度（关联 Issue 关注度 + 更新活跃度）** 归纳最具代表性的 8 个。

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder** 修复导入与自定义 headers<br>[#1742](https://github.com/anthropics/skills/pull/1742) | 修复 mcp>=2.0.0 中 `streamablehttp_client` 改名为 `streamable_http_client`，自定义 headers 需通过 `create_mcp_http_client` 配置 | 对应 Issue #1668；MCP 客户端版本升级兼容性是高频痛点 | OPEN |
| 2 | **skill-creator** 触发器评测隔离<br>[#1298](https://github.com/anthropics/skills/pull/1298) | 修复 per-worker 命令探测竞争、Windows 下 `select()` 对子进程管道失效、无关工具导致扫描中断 | 与 Issue #556/#1352/#1383 形成集群；触发率评测准确性是社区最集中的技术争议 | OPEN（2026-06 创建，长期未合并） |
| 3 | **pyxel** 复古游戏开发<br>[#525](https://github.com/anthropics/skills/pull/525) | 在 example-skills 中加入 Pyxel 技能，支持 Python 构建/调试/试玩 2D 游戏，覆盖像素画、动画精灵、tilemap | 创建于 2026-03，更新至 2026-12，长尾活跃度最高的一批功能型 PR | OPEN |
| 4 | **webapp-testing** 去除 `shell=True`<br>[#1980](https://github.com/anthropics/skills/pull/1980) | `with_server.py` 用 `subprocess.Popen(..., shell=True)` 支持 `cd &&` 链，存在命令注入风险 | 安全问题：未净化的用户/代理命令字符串进入系统 shell | OPEN |
| 5 | **pptx** `--cols` 参数校验<br>[#1975](https://github.com/anthropics/skills/pull/1975) | `--cols 0`/负值此前在 LibreOffice 渲染后才抛无关 ValueError，现改为 argparse 前置报错 | Fixes #1809；文档类 skill 的健壮性修复 | OPEN |
| 6 | **docx** 超时错误上报与输出校验<br>[#1792](https://github.com/anthropics/skills/pull/1792) | `accept_changes.py` 在 `soffice` 超时后返回 Error；仅在校验修订标记（`w:ins`/`w:del`）清除后才声明成功 | 静默失败与虚假成功是文档类 skill 的共同缺陷 | OPEN |
| 7 | **xlsx** 工作表级定义名称解析<br>[#2019](https://github.com/anthropics/skills/pull/2019) | `external_links_at_risk` 此前只检查工作簿级 `defined_names`，导致公式误判负样本 | Fixes #2013；Excel 类 skill 正确性 | OPEN |
| 8 | **web-artifacts-builder** 锁定依赖大版本<br>[#2214](https://github.com/anthropics/skills/pull/2214) | 将 `react-resizable-panels` 锁定到 major 3（当前解析为 4.22.x 与 vendored 版本不兼容） | Fixes #1893；skill 内依赖漂移导致的环境破坏 | OPEN |

**其他值得注意的新增 Skill 提案**（均为 OPEN，无社区评论数据）：
- **notion-spec-to-implementation** + **quantitative-resume-auditor** — [#1245](https://github.com/anthropics/skills/pull/1245)（2026-06 创建，2026-10 更新）
- **proofcore-contract-auditor** — 智能合约静态分析 + TON 区块链审计证明存证 — [#1771](https://github.com/anthropics/skills/pull/1771)
- **md2video-audio** — Markdown 直出带配音 MP4 — [#1703](https://github.com/anthropics/skills/pull/1703)
- **document-typography** — 文档排版质量控制（孤词换行、孤立段落、编号错位）— [#514](https://github.com/anthropics/skills/pull/514)

---

## 2. 社区需求趋势（Issues）

### 趋势一：安全与信任边界（最高热度）
- 🔥 **Issue #492（47 评论，3 👍）** — 社区制作的 skills 被分发在 `anthropic/` 命名空间下，**冒充官方 skill**，构成信任边界滥用；用户可能给社区 skill 授予提权权限。[链接](https://github.com/anthropics/skills/issues/492)（2026-03-02 提出，2026-12-17 仍在更新）
- 相关的注入风险也出现在 PR 侧的 **shell=True** 修复（#1980）。

### 趋势二：skill-creator 评测链路的可靠性（高频、跨多条 issue）
这是社区最成体系的反馈集群：
- **#556（13 评论，7 👍）** — `run_eval.py`：`claude -p` 从不触发 skills/commands，**所有查询触发率 0%**。[链接](https://github.com/anthropics/skills/issues/556)
- **#1352（6 评论，3 👍）** — `--num-workers > 1`（默认 10）时并行 worker **交叉匹配 skill UUID**，静默产生近零触发率。[链接](https://github.com/anthropics/skills/issues/1352)
- **#1383（5 评论）** — 六个可复现问题：SKILL.md 目录布局与 `aggregate_benchmark.py` 静默不兼容、benchmark delta 反转、Windows 下触发器评测损坏、触发器评测中的 skill 遮蔽。[链接](https://github.com/anthropics/skills/issues/1383)
- **#202（已关闭）** — skill-creator 更像开发者文档而非可执行 skill，冗长说明侵蚀 token 预算。[链接](https://github.com/anthropics/skills/issues/202)

### 趋势三：组织内共享与分发（明确的功能需求）
- **#228（17 评论，8 👍）** — 希望 **Claude.ai 支持组织级 skill 共享库**，而非现在必须下载 `.skill` 文件经 Slack/Teams 传递、同事手动进 Settings > Capabilities 上传。[链接](https://github.com/anthropics/skills/issues/228)
- **#189（6 评论，9 👍）** — `document-skills` 与 `example-skills` 两个插件**内容完全相同**，同时安装导致 context window 中出现重复 skill。[链接](https://github.com/anthropics/skills/issues/189)

### 趋势四：上下文窗口成本
- **#1487（5 评论）** — `claude-api` skill **单次工具调用即注入约 156k tokens**，直接耗尽上下文窗口。[链接](https://github.com/anthropics/skills/issues/1487)
- **#2064（5 评论）** — `theme-factory` 的 description 只说明“做什么”，**未说明“何时使用”**，影响触发准确性。[链接](https://github.com/anthropics/skills/issues/2064)

### 趋势五：跨平台稳定性（Windows 为主）
- **#1120（5 评论，1 👍）** — `xlsx/scripts/office/soffice.py` 中 `_needs_shim()` 无保护地访问 `socket.AF_UNIX`，在 Windows 上崩溃。[链接](https://github.com/anthropics/skills/issues/1120)
- 与 PR #1298（Windows `select()`）形成呼应。

### 趋势六：新 Skill 方向提案
- **#1329（10 评论）** — **compact-memory**：用符号化记法压缩长时运行 agent 的状态，减少上下文占用。[链接](https://github.com/anthropics/skills/issues/1329)
- **#1385（8 评论，1 👍）** — **Reasoning Quality Gate Pipeline**：任务前校准 → 对抗审查 → 交付验证的三道质量门。[链接](https://github.com/anthropics/skills/issues/1385)
- **#412（已关闭，6 评论）** — **agent-governance**：策略执行、威胁检测、信任评分、审计追踪。[链接](https://github.com/anthropics/skills/issues/412)

### 趋势七：平台账号能力缺口
- **#1143（7 评论，22 👍 — 全样本最高点赞）** — 无法修改账户邮箱地址，担心工作区数据丢失；指出 OpenAI/Codex 已支持该功能。[链接](https://github.com/anthropics/skills/issues/1143)

---

## 3. 高潜力待合并 Skills

> 由于本批数据中 PR 评论数缺失，无法按真实评论活跃度筛选；以下依据**更新活跃度 + 关联已存在且高热度 Issue + 修复范围明确**判断，均为 OPEN。

**优先级较高（有对应高热度 Issue，落地可解社区主要痛点）：**

1. **[#1298](https://github.com/anthropics/skills/pull/1298) — skill-creator 触发器评测隔离 + Windows/运行时失败处理**
   直接对应 #556、#1352、#1383 三条高评论 Issue，是社区呼声最集中的修复。作者 MartinCajiao，2026-06-10 创建，2026-09-16 更新。

2. **[#1742](https://github.com/anthropics/skills/pull/1742) — mcp-builder 兼容 mcp>=2**
   Fixes #1668。mcp-builder 是官方主推 skill 之一，版本不兼容会直接影响新建 MCP server 的成功率。作者 Kuldeeep18。

3. **[#2212](https://github.com/anthropics/skills/pull/2212) / [#2214](https://github.com/anthropics/skills/pull/2214) / [#2215](https://github.com/anthropics/skills/pull/2215) — AdityaxDeore 于 2026-11-14 同日提交的三连修复**
   分别对应 #1883（pdf 表单字段 /Kids 子节点被丢弃）、#1893（react-resizable-panels 版本漂移）、#1886（slack-gif-creator ndarray 帧未转 RGB）。三条均在 2026-12-19 更新，属近期活跃批次，单点改动小、可合并性高。

4. **[#1980](https://github.com/anthropics/skills/pull/1980) — webapp-testing 移除 `shell=True`**
   安全修复，改动集中，与 Issue #492 揭示的信任边界问题同向。

5. **[#1681](https://github.com/anthropics/skills/pull/1681) — skill-creator `package_skill.py` 独立执行修复**
   修复 `ModuleNotFoundError: No module named 'scripts.quick_validate'`，同时更新用法路径，属可验证的确定性缺陷。作者 Kuldeeep18。

**中等优先级（新增 Skill，覆盖明确但小众领域）：**

6. **[#525](https://github.com/anthropics/skills/pull/525) — Pyxel 复古游戏开发**（更新至 2026-12-13，长尾活跃）
7. **[#514](https://github.com/anthropics/skills/pull/514) — document-typography**（文档排版质量控制，与文档类 skill 主线契合）
8. **[#2108](https://github.com/anthropics/skills/pull/2108) — README 澄清文档类 skill 的快照状态与同步关系**（引用导出里程碑 #1447 于 2026-07-17、#330 于 2026-02-04）

**观察项：** #1245（Notion spec → 实现 + 简历审计）、#1703（md2video-audio）、#1771（智能合约审计）均为范围较大的新 Skill，领域（Notion/Web3/视频生成）偏垂直，社区反馈数据不足，短期落地不确定性较高。

---

## 4. Skills 生态洞察

**一句话总结：** 社区在当前阶段最集中的诉求是**“让 Skills 可被可靠地验证、编排与安全管理”**——而非再增加新领域技能；`skill-creator` 的触发率评测链路缺陷（#556/#1352/#1383/#1298）、`anthropic/` 命名空间被冒充的安全边界（#492）、以及组织内共享与重复插件导致的上下文成本（#228/#189/#1487），共同构成了优先级最高的三条战线；相比之下，新增垂直领域 Skill 提案（Notion、Web3、视频、游戏）虽数量不少，但社区互动明显更冷。

---

# Claude Code 社区动态日报 · 2026-12-22

## 1. 今日速览

今日最重磅的消息来自版本线：v2.1.354 一次性引入 Claude Opus 5.6 与 Claude Sonnet 5.6，并双双设为多数套餐与供应商下的默认模型，均为 1M 上下文（Opus 5.6 定价 $4/$20 per Mtok，Sonnet 5.6 为 $2/$10 per Mtok），叠加 v2.1.355 的 bug 修复与可靠性改进。社区侧，Claude in Chrome 自 2026-12-05 起对 amazon.com 全域返回“安全限制不允许”的回归问题累计 273 条评论、377 个赞，是当前热度最高的 open issue。同时，Opus 5.6 上线与仍在持续的“新建型子代理耗尽每周额度”（#119320）和“项目设置中 effort 选项被移除、协调器锁定 Opus 5.5 低 effort”（#106126）形成对照，模型与成本治理成为今日讨论焦点。

## 2. 版本发布

**v2.1.354** — 模型层重大更新
- 新增 Claude Opus 5.6（`claude-opus-5-6`），现为多数套餐与供应商下的默认 Opus 模型：1M 上下文，$4/$20 per Mtok。
- 新增 Claude Sonnet 5.6（`claude-sonnet-5-6`），现为多数套餐与供应商下的默认 Sonnet 模型：1M 上下文，$2/$10 per Mtok。
- 摘要中另以“Changed Opus …”开头描述了既有 Opus 行为的调整，但发布说明原文在此处被截断，无法确认具体改动内容。

**v2.1.355** — Bug fixes and reliability improvements（发布说明未列出具体条目）。

## 3. 社区热点 Issues（10 条）

1. **[#114233] Claude in Chrome 全站封禁 amazon.com（OPEN，273 评论 / 377 👍）**
   `platform:macos, regression, area:chrome`。自 2026-12-05 太平洋时间上午起，所有 amazon.com 地址（Amazon Ads、KDP reports、商品页）均返回“This site is not allowed due to safety restrictions”，而 12-04 晚仍正常。**重要性**：这是今日互动量最高的 issue，跨 17 天仍未解决，且带有 regression 标签，属浏览器扩展侧的高影响可用性故障；377 个赞表明并非个例，广告/KDP 卖家的日常作业面被整体阻断。
   https://github.com/anthropics/claude-code/issues/114233

2. **[#53223] CLAUDE.md/AGENTS.md 指令合规在架构上不被强制执行（OPEN，35 评论 / 5 👍）**
   `platform:linux, area:core, area:security`。报告者称已记录安全后果，并附 10+ 独立报告。**重要性**：直指上下文配置文件只是“建议”而非可执行策略，是团队落地 Claude Code 时的合规底线问题，属长期未闭的安全类缺陷。
   https://github.com/anthropics/claude-code/issues/53223

3. **[#119320] Fable 5.2 子代理编排失控，48 分钟消耗 98–99% 每周额度（OPEN，7 评论）**
   `platform:macos, area:cost, area:agents`，2026-12-21 创建。报告 47 个子代理、2,571 次模型调用。**重要性**：与本周连续三个模型版本发布同一周出现，是成本护栏缺失的最新实证；无上限的子代理扇出可以直接击穿周期额度。
   https://github.com/anthropics/claude-code/issues/119320

4. **[#100684] Auto mode 执行 `pkill -f "cat"` 误杀 macOS 全部 GUI 应用（OPEN，11 评论 / 3 👍）**
   `has repro, platform:macos, area:bash, area:permissions, area:desktop`。因 `pkill -f` 子串匹配命中 `/Applications`，SIGTERM 波及所有 GUI 应用。**重要性**：带可复现步骤的权限/破坏性命令案例，直接指向 auto mode 下模式匹配类命令缺乏保护。
   https://github.com/anthropics/claude-code/issues/100684

5. **[#106126] 项目设置中 effort 选项被移除，协调器被锁定在 Opus 5.5 低 effort（OPEN，13 评论 / 12 👍）**
   `area:model, area:claude-code-web, platform:web, regression`。文字指明是从 9 月 17 日 beta 上线时的能力退化而来。**重要性**：与今日 5.6 默认模型上线形成冲突——用户既升级不了运营侧的 effort 配置，也无法在 UI 中改回。
   https://github.com/anthropics/claude-code/issues/106126

6. **[#55945] 令牌耗尽时触发 Hook，并暴露配额恢复时间（OPEN，18 评论）**
   `area:hooks`。希望 hook 事件携带“何时可用”的时间戳。**重要性**：与 #41502、#119320 同为额度生命周期问题，社区已明确要求把配额状态纳入可编程接口。
   https://github.com/anthropics/claude-code/issues/55945

7. **[#41502] 为非交互 / 远程控制会话增加 `--wait-on-usage-limit`（OPEN，22 评论 / 5 👍）**
   `area:cli`。经 `/remote-control` 跑会话时，命中配额会在本地终端弹出交互提示，无限阻塞且无法远程关闭。**重要性**：远程/移动端编排场景的真实阻塞点，属 CLI 运维刚需。
   https://github.com/anthropics/claude-code/issues/41502

8. **[#42700] 响应 TTS 朗读 + 远程控制会话的语音模式（OPEN，64 评论 / 106 👍）**
   `area:tui, area:a11y`。今日评论数第二高、赞数超百的 enhancement。**重要性**：无障碍与语音交互是目前社区呼声最集中的体验方向，且针对 Remote Control 这一较新入口。
   https://github.com/anthropics/claude-code/issues/42700

9. **[#55854] 权限提示不再用数字表示“No”，并将误触数字回退为“Yes”（OPEN，16 评论 / 7 👍）**
   `area:tui, user-experience, area:permissions`。**重要性**：权限确认是安全边界，数字键映射设计存在误批准风险，是低改动量、高收益的 UX/安全需求。
   https://github.com/anthropics/claude-code/issues/55854

10. **[#118303] Claude Desktop：`/clear` 后后台会话在侧栏出现重复行（OPEN，6 评论）**
    `has repro, platform:macos, area:desktop`，报告环境为 Claude Desktop 19.39161.0、Claude Code 2.1.352。`claude --bg --remote-control` 的终端会话行未被折叠进 Remote Control 行。**重要性**：Remote Control / 后台会话这一新形态的界面一致性问题，与 #42700、#41502 共同显示该功能线正被集中打磨。
    https://github.com/anthropics/claude-code/issues/118303

**其他值得留意**：#117522（compaction 后技能重挂按 20,000 / 60,000 **字符**而非文档所述 token 截断）、#90426（Claude 使用的文件名与 macOS XFence 安全工具冲突）、#101780（claude gateway 希望按会话选择计费组/预算）、#79146（auto-close-duplicates 与机器人评论承诺不一致，仅认作者本人的 👎）、#109110（Claude in Chrome 输入密码的 opt-in 开关）。

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 仅 **3 条**，且三题均已 CLOSED、点赞数均为 0，无可宣称的合并或功能上线。可确认的事实如下：

1. **[#42886] feat(hookify): 新增 test 与 doctor 命令（CLOSED）**
   Hookify 目前仅支持创建、列出、切换规则，缺少验证规则文件或在真实会话触发前用样例 hook 输入回放的一等工具。该 PR 补充 `/hook...`（标题摘要后半被截断）、test 与 doctor 两命令。https://github.com/anthropics/claude-code/pull/42886
2. **[#41780] docs: 修正 README 措辞与安装指引（CLOSED）**
   修正 `examples/settings/README.md` 语法笔误；将 `plugins/README.md` 的指向从已弃用的全局 npm 安装路径改为推荐的 Claude Code 安装文档。https://github.com/anthropics/claude-code/pull/41780
3. **[#53949] 更新 SECURITY.md 中的 HackerOne 链接（CLOSED）**
   更新 HackerOne 提交表单与项目页链接（该 PR 最后更新为 2026-12-21）。https://github.com/anthropics/claude-code/pull/53949

> 说明：本次数据中 PR 数量不足以支撑“10 个重要 PR”，以上已列出全部 3 条，其余不做补写。

## 5. 功能需求趋势

- **配额与成本可编程化**：`area:cost` 相关需求最成体系——需要 hook 感知令牌耗尽与恢复时间（#55945）、非交互会话的 `--wait-on-usage-limit`（#41502）、以及会话粒度的计费组/预算选择（#101780）；#119320 的额度被 47 个子代理耗尽则是这一趋势的直接触发案例。
- **可观测的护栏与权限安全**：`area:permissions` / `area:security` 多项并行——auto mode 下的危险 Bash 模式匹配（#100684）、权限提示的数字键设计（#55854）、以及 CLAUDE.md/AGENTS.md 不合规即无阻断（#53223），说明社区要求的是“默认安全”而非“事后报错”。
- **Remote Control / 移动端与 Voice 体验**：Remote Control 会话的语音模式与 TTS（#42700，106 赞）、Android 端长会话前后跳转 prompt（#104550）、Desktop 侧栏对后台会话的折叠（#118303），指向“脱离本地终端”的用法正在快速增长。
- **模型与配置的可见可调**：项目设置里 effort 选择器被移除、协调器锁定 Opus 5.5 低 effort（#106126）与今天两个 5.6 默认模型上线叠加，用户要求模型/effort 选择回到 UI 可控。
- **平台与打包兼容性**：macOS 侧 XFence 与生成文件名冲突（#90426）、Claude in Chrome 站点策略回归（#114233），属后台分类中反复出现的 OS/浏览器层问题。
- **本地化与国际习惯**：周起始日为周一的选项（#55915，引 ISO 8601）等小型但高频的 UI 偏好需求持续出现。

## 6. 开发者关注点

- **成本失控优先于功能缺失**：新建型子代理无预算上限、48 分钟内 2,571 次调用即耗尽周额度（#119320），是目前唯一直接吃掉真实配额的缺陷；与之配套的“知道何时恢复”（#55945）与“等待而非阻塞”（#41502）被反复提出，说明额度处理缺少可编排语义。
- **非交互/远程场景的阻塞式提示**：本地终端上的交互弹窗会让 `/remote-control` 会话无限挂起且无法远程关闭，阻塞的是自动化与移动端使用路径。
- **安全默认值缺口**：指令文件不可强制（#53223）、auto mode 破坏性命令误匹配（#100684）、权限提示数字键可能误批准（#55854）三条并列，指向同一诉求——边界应当在执行前生效。
- **模型/effort 的 UI 失控**：12 个赞的 #106126 表明在持续发布新模型的同时，Web 端项目级 effort 控制退化已影响工作实际配置。
- **平台回归的响应周期**：#114233 从 12-05 一路到 12-22，273 条评论仍未解决，是开发者对“回归类问题修复时限”最直接的不满指标；另有 compaction 后技能按字符截断与文档不一致（#117522）、duplicate 自动关闭逻辑与机器人承诺不符（#79146）等“文档/实现不一致”类抱怨，是低成本可修的信任项。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-22

## 今日速览

今日 codex 仓库持续高频迭代：过去 24 小时连发 10 个 `rust-v0.180.0-alpha` 系列预发布版本，同时有 50+ PR 更新、50 条 Issue 活跃。社区焦点集中在**用量限制（rate-limits）争议**与**Skydive / Computer Use 跨平台故障**两大板块，前者以 259 条评论、261 个赞居首。PR 侧以 Guardian v2 安全隔离、MCP 工具检索、TUI 与沙箱稳健性修复为主。

---

## 版本发布

过去 24 小时发布 10 个 Rust 预发布版本，均为 alpha 迭代，Release 说明仅含版本号，未附带变更日志：

- `rust-v0.180.0-alpha.27` 至 `rust-v0.180.0-alpha.18`（共 10 个）

> 提示：版本号密集递增说明主干处于快速迭代期，但缺少 changelog，功能差异需从 PR 反推（见下文）。

---

## 社区热点 Issues

1. **[#58530] 2026 年 12 月用量限制：请保留 Plus 对 ChatGPT High 与 Codex/Work 的访问权限**
   评论 259 / 👍 261 — 今日热度最高。作者以"Executive summary"形式向 OpenAI 团队致谢并请求维持 Plus 层级的最高能力模型访问。这是订阅权益议题，反映 12 月配额政策调整后的强烈用户情绪，👍 数远超其他议题。
   https://github.com/openai/codex/issues/58530

2. **[#37403] macOS 桌面端无法恢复 Remote Control / CLI 线程：`already has an active writer`（回归）**
   评论 71 / 👍 55 — 自 8 月 7 日更新后长期未修复，影响"手机远程接管 CLI 线程"这一核心工作流，跨月活跃说明属于阻塞级回归。
   https://github.com/openai/codex/issues/37403

3. **[#69290] Windows 上 Skydive 报 "Unexpected Skydive process"（Store 包位于副盘时）**
   评论 64 / 👍 26 — 12 月 19 日新建即获高热度，安装路径相关的启动失败，覆盖面广。
   https://github.com/openai/codex/issues/69290

4. **[#68860] Dots：GPT-6.3 Astra 可选中但原生云子代理启动被拒**
   评论 58 / 👍 33 — 模型列表与后端支持不一致（"model is not supported"），属于新模型支持链路的前后端失配，影响自动化子代理场景。
   https://github.com/openai/codex/issues/68860

5. **[#69384] Windows MSIX 沙箱回归：`CreateProcessWithLogonW failed: 3`**
   评论 47 / 👍 6 — 由 `app-contained command-runner path` 切换引发，被指是 0.178 → 0.179 的沙箱回归，属安全执行路径问题，优先级高。
   https://github.com/openai/codex/issues/69384

6. **[#67784] 周用量额度数小时内耗尽（应为 5–6 天）**
   评论 38 / 👍 7 — 与 #58530 形成"配额政策 + 配额计量"双重议题，直指计费可信度。
   https://github.com/openai/codex/issues/67784

7. **[#52503] [Dots][Web][GitHub] 选择"Always allow"后仍反复审批，长时上传结果丢失**
   评论 29 / 👍 6 — 审批持久化失效 + 非 pending 卡片卡死，直接影响无人值守工作流可靠性。
   https://github.com/openai/codex/issues/52503

8. **[#68518] Skydive：macOS 上所有任务报 "Couldn't connect to Skydive"（TimeoutError Code 23）**
   评论 28 — 12 月 16 日版本起连接受阻，与 Windows 侧 Skydive 问题共同构成跨平台阻塞。
   https://github.com/openai/codex/issues/68518

9. **[#49484] Windows 桌面端保存的 Computer Use 应用审批被后端与 CLI 判为"无法识别的配置"**
   评论 27 — 新旧配置格式不兼容，且影响独立安装的官方 CLI，属配置治理问题。
   https://github.com/openai/codex/issues/49484

10. **[#69243] [已关闭] Windows Skydive 报 "Couldn't load saved tasks"（profile ACL 含 FILE_DELETE_CHILD）**
    评论 24 / 👍 5 — 今日少数关闭项，缩小单个权限后恢复，提供了有价值的排障线索，可作同类问题参考。
    https://github.com/openai/codex/issues/69243

**其他值得关注**：`#69338`（Windows Skydive 未获得 UIAccess）、`#69450`（Skydive 直连 TCP 443 忽略系统代理）、`#69500`（Pro 用户权益被意外重置、消耗速率达 8 倍）、`#58552`（VS Code 扩展 webview 渲染器崩溃）、`#45460`（Linux/Wayland 语音球透明窗口拦截点击）。

---

## 重要 PR 进展

> 今日 PR 绝大多数由 `copyberry[bot]` 提交并已 CLOSED，呈现"一天内批量合并"的节奏，主题集中于 Guardian 安全隔离与核心会话状态机。

1. **[#70142] Guardian 转录中将 hook 上下文标记为不可信工具输出** — 区分 hook 输出与人工审批，防止 hook 打印伪造文本绕过信任判定。
   https://github.com/openai/codex/pull/70142

2. **[#70122] Guardian v2 要求宿主显式 opt-in 本地 skill 信任** — 不再默认本地 skill 目录属于用户，信任边界外移。
   https://github.com/openai/codex/pull/70122

3. **[#70114] 超出目录字节预算的可移植插件 MCP 工具改为可搜索** — 修复工具填满共享字节预算后，后续更匹配的工具无法被原生检索发现的问题。
   https://github.com/openai/codex/pull/70114

4. **[#70124] 发送续写请求前检查迟到的 steering 输入** — 修复 instant interrupt 下工具准备阶段插入 steer 时误开模型请求的竞态。
   https://github.com/openai/codex/pull/70124

5. **[#70139] 生成 TUI 线程标题时遵守托管审批策略** — 标题线程固定 `approval_policy = "never"`，会在禁用该策略的托管工作区触发配置告警。
   https://github.com/openai/codex/pull/70139

6. **[#70140] TUI 中 working tips 获得独立行** — 解决提示与 composer 提示共用空间导致答案跳动，重算底部面板宽度。
   https://github.com/openai/codex/pull/70140

7. **[#70100] Codex core 活跃状态术语统一为 turn** — `RunningTask`/`FinishingTask` → `RunningTurn`/`FinishingTurn`，明确 turn 拥有待处理输入与执行许可。
   https://github.com/openai/codex/pull/70100

8. **[#70086] shell、compaction 与 review 命令统一走 `Session::start_command`** — 为独立命令提供 turn 取消/完成处理，同时不污染父对话记录。
   https://github.com/openai/codex/pull/70086

9. **[#70085] 跳过沙箱无法创建的缺失 `deny_read` 路径掩码** — 修复 Bubblewrap 因缺少父目录挂载权限而无法启动。
   https://github.com/openai/codex/pull/70085

10. **[#70082] 独立 rollout 镜像写入后等待 SQLite 清理** — 修复 Windows 上另一进程立即重开镜像库时 sidecar 文件仍被占用。
    https://github.com/openai/codex/pull/70082

**长期在途**：`#9584`（自 2026-01-21 起 OPEN）处理主事件循环中的 SIGINT，解决 WSL2 等环境 Ctrl+C 以信号而非键事件到达时 TUI 无摘要直接退出（状态 130）的问题。
https://github.com/openai/codex/pull/9584

---

## 功能需求趋势

- **订阅与用量透明度**：`rate-limits` 标签议题（#58530、#67784、#69500）占据情绪高点，诉求从"保留配额"延伸到"计量可解释、异常可回滚"。
- **Computer Use / Skydive 的跨平台可靠性**：Windows（#69290、#69338、#69450、#61157）与 macOS（#68518、#68164）两端启动、连接、输入路由问题集中，渗透率提升后的稳定性成为主要瓶颈。
- **新模型与子代理链路一致性**：#68860 显示模型选择器已暴露 `gpt-6.3-astra`，但云子代理后端尚未支持，社区期待"可选即可用"。
- **审批与自动化可靠性**：#52503 的"Always allow 失效"代表一类通用需求——长时任务需可断点续跑、无需人工重复确认。
- **IDE 集成稳定性**：#58552 的 VS Code webview 渲染器崩溃（Blink accessibility CHECK）说明扩展侧仍有底层稳定性短板。
- **终端体验细节**：TUI 布局、线程标题策略、SIGINT 优雅退出（#70140、#70139、#9584）反映终端用户群体对交互品质的长尾需求。

---

## 开发者关注点（痛点总结）

1. **破坏性回归的修复速度**：macOS Remote Control 已挂起四个月（#37403），Windows 沙箱与启动器改动引入新的回归（#69384），开发者要求版本升级可预期、有 changelog。
2. **计费与配额的可信度**：额度异常耗尽、意外重置、消耗加速 8 倍（#67784、#69500）叠加配额政策讨论（#58530），是当前最强的不信任信号。
3. **配置兼容性**：桌面端与独立 CLI 对同一配置表判定不一致（#49484），跨组件契约需要单一定义源。
4. **Windows 平台特定缺陷密度高**：副盘安装、MSIX 路径、代理设置、ACL 权限、SQLite 文件占用（#69290、#69384、#69450、#69243、#70082）——Windows 端是本轮修复的主要战场。
5. **沙箱与信任模型收紧**：Guardian v2 要求宿主 opt-in（#70122）、hook 输出降级为不可信（#70142）、`deny_read` 掩码容错（#70085），显示安全边界正在系统化重构，插件与 hook 作者需要适配新的信任假设。
6. **发布说明缺失**：10 个 alpha 版本无变更记录，开发者难以判断升级风险，建议补齐自动生成 changelog。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-22）

来源：github.com/google-gemini/gemini-cli

---

## 1. 今日速览

今日无新版本发布，社区讨论高度集中在 **agent / subagent 行为的可靠性** 上：子代理在 `MAX_TURNS` 中断后被误报为成功（P1）、Wayland 下浏览器子代理失败（P1），以及模型对技能和子代理“不够主动”（P2）成为讨论最热的话题。

PR 侧则以 **修复类为主**：工具声明超过 128 个触发的 API 400 错误被提交修复，另有多条围绕沙箱路径解析、checkpoint 恢复、会话保留策略（retention）的修复集中更新。

---

## 2. 版本发布

过去 24 小时内无新 Release。

---

## 3. 社区热点 Issues（10 条）

**1. #22323 [P1] 子代理达到 MAX_TURNS 被报告为 GOAL 成功，掩盖了中断** ⭐ 今日评论最多（14 条）
`codebase_investigator` 子代理在尚未开始分析前就触达最大轮次限制，却仍返回 `status: "success"` 与 `Termination Reason: "GOAL"`。这是典型的**状态语义错误**，会让上游 agent 误判任务完成，也是今日社区关注度最高的 Bug。
🔗 https://github.com/google-gemini/gemini-cli/issues/22323

**2. #19873 [P2] 通过零依赖 OS 沙箱 + 执行后意图路由，利用模型的 bash 原生能力**
提出让 Gemini 3 直接以 POSIX 工具链（`grep`/`cat`/`sed`/`awk`）探索代码库，通过沙箱与执行后意图判断替代重度工具抽象。9 条评论，属于架构级 enhancement 讨论。
🔗 https://github.com/google-gemini/gemini-cli/issues/19873

**3. #22232 [P3 客户问题] 增强 browser_agent 弹性：自动接管会话与恢复文件锁**
`BrowserManager.ts` 在遇到被锁定的浏览器 profile（如 `sessionMode: 'persistent'`）时采用 fail-fast 策略，用户希望改为自动恢复。8 条评论，反映多会话并用的实际痛点。
🔗 https://github.com/google-gemini/gemini-cli/issues/22232

**4. #22745 [P2] EPIC：评估 AST 感知文件读取、搜索与代码库映射的影响**
系统化调研 AST 感知工具的价值，目标是更精确地读取方法边界、减少轮次开销。7 条评论，是代码理解能力方向的上位议题。
🔗 https://github.com/google-gemini/gemini-cli/issues/22745

**5. #21968 [P2] Gemini 对 skills 与 sub-agents 的使用率过低**
报告称除非显式指令，模型几乎不会自主调用自定义技能和子代理。这条属于“代理能力能否被发现”的核心体验问题，与 #22323、#22601 形成同一条讨论链。
🔗 https://github.com/google-gemini/gemini-cli/issues/21968

**6. #21983 [P1] Wayland 下 browser 子代理失败**
Linux 桌面环境下浏览器子代理无法正常工作，属于平台兼容性 P1 缺陷，需回归验证。
🔗 https://github.com/google-gemini/gemini-cli/issues/21983

**7. #23571 [P2] 模型频繁在随机目录下创建临时脚本**
模型生成多个编辑脚本散落在不同目录，造成提交前清理工作区的高额成本——与 #19873 提及的“依赖 shell 执行”策略直接相关。
🔗 https://github.com/google-gemini/gemini-cli/issues/23571

**8. #22672 [P2] Agent 应阻止/劝阻破坏性操作**
模型在复杂 git 操作、分支管理中会使用 `git reset` 或 `--force`，即便存在更安全的替代方案；涉及数据库等资源维护时同样存在风险。安全类高频诉求。
🔗 https://github.com/google-gemini/gemini-cli/issues/22672

**9. #24246 [P2] 工具数超过 128 时 Gemini CLI 报 400 错误**
期望 agent 智能裁剪工具范围。该 issue 已对应上游修复 PR #30934，是今日 issue→PR 闭环最清晰的一条。
🔗 https://github.com/google-gemini/gemini-cli/issues/24246

**10. #22186 [P1] “get-shit-done” 输出钩子在收尾时导致崩溃**
在打印用户摘要阶段稳定复现崩溃，属 P1 稳定性问题，尚待补充信息。
🔗 https://github.com/google-gemini/gemini-cli/issues/22186

> 其他值得关注的较新动态（评论数 2–4，但方向明确）：#22598 希望子代理轨迹可通过 `/chat share` 查看；#22601 起草子代理评测基线；#22465 在创建 vite app 时卡在交互式提示，建议补一条行为 eval；#22746 探索用 AST 感知 CLI 工具做代码库映射；#18282 与 #18283 分别推进 codebase investigator 改进与仓库内示例子代理的沉淀。

---

## 4. 重要 PR 进展（10 条）

**1. #30934 [P2, agent] 修复：将函数声明数量上限固定为 128，避免 Gemini API 400 错误**
直接对应 Issue #24246。Google 开发者 API 与 Vertex AI 对单请求函数声明数量有上限，超限即返回 `INVALID_ARGUMENT`。
🔗 https://github.com/google-gemini/gemini-cli/pull/30934

**2. #30995 [P1] CI：加固链式 E2E 工作流的上下文校验、权限与 fork 门控**
收紧 `chained_e2e.yml` / `trigger_e2e.yml`，仅在 `Trigger E2E` 成功完成后运行，并实现确定性的上下文与产物解析。对贡献者与维护者都相关的流程变更。
🔗 https://github.com/google-gemini/gemini-cli/pull/30995

**3. #30996 [P1, security] 修复：shell 启发式沙箱拒绝判断中的 `exitCode !== null` 检查**
`ExecutionResult.exitCode` 类型为 `number | null`，原代码误判 `!== undefined`，导致沙箱拒绝逻辑走错分支。安全相关，优先级 P1。
🔗 https://github.com/google-gemini/gemini-cli/pull/30996

**4. #31007 [P2, help wanted] 修复：提升 WSL2 剪贴板图片粘贴可靠性**
当 `XDG_SESSION_TYPE` 未设置或剪贴板提供 BMP 而非 PNG 时，补充基于 `WAYLAND_DISPLAY` / `DISPLAY` 的会话探测回退。标记 help wanted。
🔗 https://github.com/google-gemini/gemini-cli/pull/31007

**5. #31008 与 6. #30990 修复：沙箱被拒路径中包含空格或非 ASCII 字符时解析截断**
`parsePosixSandboxDenials()` 原正则仅接受无空格的 ASCII 字符，导致申请权限时指向更宽的目录。两条并行提交同一问题，建议关注最终合并方案。
🔗 https://github.com/google-gemini/gemini-cli/pull/31008
🔗 https://github.com/google-gemini/gemini-cli/pull/30990

**7. #30980 修复：恢复 checkpoint 索引与 worktree，避免 `clean` 删除被还原的文件**
`restoreProjectFromSnapshot` 先执行 worktree-only 的 `git restore`，再 `git clean -fd`，会删除本应还原的文件（Fixes #31004）。
🔗 https://github.com/google-gemini/gemini-cli/pull/30980

**8. #30982 修复：`hardenHistory` 不再修改调用方的持久化历史**
`coalesce()` 浅拷贝 turns 但共享 `parts` 数组，后续硬化阶段会推入哨兵 `functionResponse` 与合成 `functionCall`（Fixes #31006），属隐蔽的状态污染问题。
🔗 https://github.com/google-gemini/gemini-cli/pull/30982

**9. #30920 修复：会话清理遵守 `minRetention` 下限**
`identifySessionsToDelete` 从未读取 `minRetention`，`maxCount` 分支会删除本应保留的新近会话，与文档承诺相悖。PR 已多次更新（Fixes #30919）。
🔗 https://github.com/google-gemini/gemini-cli/pull/30920

**10. #30819 修复：ACP 中 `approvalMode` 跨 session/load 持久化与恢复**
避免被降级到 `plan` 模式的会话在适配器重载后静默回到 `yolo`，属权限语义问题，已收到 PR 催办提示。
🔗 https://github.com/google-gemini/gemini-cli/pull/30819

> 其他较快更新：#31002（`/clear` 后 SessionStart 钩子的 `additionalContext` 未进入下一次模型请求，今日已 CLOSED）；#31000（build 中以相对路径嵌入 wasm，避免把构建目录写入 bundle 注释——0.74.1 已发布产物受影响）；#30839（`write_file` 结果记录行尾，修复 CRLF 文件 `/rewind` 失败）；#30833（保留 login shell 包装，恢复 `~/.bash_profile` 等 profile 与 PATH 生效）。

---

## 5. 功能需求趋势

1. **子代理体系的可观测性与可控性**：这是当前最密集的方向——轨迹开放（#22598）、评测策略（#22601）、提高自主调用率（#21968）、状态与终止原因的语义正确性（#22323）。子代理“跑得起来”之后，社区开始追问“跑得对、看得见、量得出”。
2. **结构化代码理解（AST 感知）**：以 #22745 为 EPIC，落地路径包括 #22746（评估 tilth / glyph 等 AST 感知 CLI 工具）与 #19561（Tactful Extraction，降低单轮 token 基线约 36.6k 的上下文膨胀）。
3. **沙箱与安全护栏**：零依赖 OS 沙箱 + 执行后意图路由（#19873）、劝阻破坏性 git 命令（#22672），叠加 security 类 PR（#30996）与沙箱路径解析修复。
4. **跨平台/环境兼容性**：Wayland 浏览器子代理（#21983）、WSL2 剪贴板（#31007）、非 ASCII 路径（#30990/#31008）、login shell 环境（#30833）。
5. **工作区卫生与上下文效率**：临时脚本散落（#23571）、工具数量上限治理（#24246 → #30934）、checkpoint 与历史不可变性问题（#30980/#30982）。
6. **Agent 自我认知与引导能力**：#21432 要求 agent 准确掌握 CLI 参数、热键与自执行方式，作为“自解释型助手”使用。
7. **本地化子代理与示例沉淀**：#20195（Local Subagent Sprint 1）、#18283（在仓库内提供 validator / test-build / doc writer 等示例子代理）、#18282（改进 codebase investigator，考虑更通用命名）。

---

## 6. 开发者关注点

- **“成功”状态不可信**：最核心的信任缺口。子代理触达 MAX_TURNS 仍报 success（#22323），会直接误导上层编排与自动化流水线，社区期待把“中断”作为独立终止原因暴露出来。
- **模型自主性不足与过度行动并存**：一方面不会主动使用 skills/subagents（#21968），另一方面会在随机目录生成临时脚本（#23571）、直接执行 `git reset` / `--force`（#22672）。开发者要的是确定性、可预期的行为边界。
- **失败模式偏向“直接崩”而非“自动恢复”**：browser profile 锁死的 fail-fast（#22232）、vite 交互式提示卡住（#22465）、钩子输出导致进程崩溃（#22186）——都指向需要更优雅的降级与恢复策略。
- **环境边界的细节问题耗费排查成本**：空格/非 ASCII 路径、CRLF 行尾、login shell PATH、WSL2 剪贴板、Wayland。这些不影响主流程，但直接影响真实用户的可用性，且往往缺少行为 eval 覆盖。
- **可复盘的会话与变更历史**：`/rewind` 对 CRLF 文件失效（#30839）、checkpoint 恢复后文件被误删（#30980）、`hardenHistory` 污染调用方历史（#30982）、`/clear` 后钩子上下文丢失（#31002）——反映开发者对“可可靠回滚、可审计”的强烈诉求。
- **权限语义必须跨会话稳定**：ACP 的 `approvalMode` 在 session/load 后被静默放宽到 `yolo`（#30819），是安全上最值得优先确认的一类问题。
- **倾向用行为 eval 兜底回归**：#22465 明确建议“新建行为 eval 并调整提示”，与 #22601 的子代理评测策略相呼应，说明社区认同以 eval 驱动 prompt/工具设计的改进方式。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-22）

## 今日速览

今日 Copilot CLI 连发两个预发布版本，核心是接入 Claude Opus 5.6 / Sonnet 5.6 模型，并强化了 Assisted Permissions 的自动审批能力——更少打断、并对脚本内容做额外审查。社区侧 24 小时内更新 23 条 Issue，MCP 生态（懒加载、托管插件权限、Tasks 协议、Skills 权限模型）和"会话恢复"相关问题成为最集中的讨论区；同时新增多条 triage 状态的高影响 Bug（后台 agent 文件锁超时、超大会话回归、`/add-dir` 技能未加载）。

## 版本发布

**v1.0.130-2 / v1.0.130-3**（Release 链接：github.com/github/copilot-cli/releases）

- **新增模型支持**：Claude Opus 5.6 与 Claude Sonnet 5.6 已可作为 CLI 模型使用。
- **Assisted Permissions 改进**：常规操作审批更快、手动确认提示频率降低；当 shell 环境可能加载无法预知的启动代码时，也会对脚本内容进行审查（原文截断，"can't sho…"）。
- **v1.0.130-3**：仅标注 "Fixes and changes"，未提供具体条目。
- 说明：两个版本均以预发布形式（`-2` / `-3`）发布，属于小步快跑节奏。

## 社区热点 Issues（按重要性与讨论度挑选 10 条）

1. **[#508] 支持 Git Bash（OPEN，评论 5，👍 9）** — 自 2025-11-08 提出，今日仍在更新，是社区长期高赞请求：希望 Windows 上可切换 CoPilot 使用 Git Bash 而非 PowerShell。作者同时提到自己在工作中用 Claude CLI、在副项目用 CoPilot 订阅，属于典型跨工具用户的迁移诉求。
   github/copilot-cli Issue #508

2. **[#2901] MCP 服务器按首次工具调用懒加载（OPEN，评论 4，👍 19）** — 全场 👍 最高的 Issue。现状是 `mcp-config.json` 中所有服务器在 CLI 启动时全部连接，随着 ADO、GitHub、Work IQ、自定义 agent 等不断增配，启动开销显著上升。对重度 MCP 用户是体验瓶颈。
   github/copilot-cli Issue #2901

3. **[#5799] 重新认证后恢复的聊天仍沿用旧 MCP 身份（OPEN，评论 4）** — 切换 Microsoft Entra 账号重新认证后，恢复的会话仍发起 Dataverse MCP 读取（Dynamics 365 F&O），且被识别为前一账号身份。属会话 + MCP + 企业身份交叉的安全/隔离问题，优先级应较高。
   github/copilot-cli Issue #5799

4. **[#2722] `--deny-tool="read(...)"` 通配失效，且非交互模式缺少持久权限配置（OPEN，待更多信息，评论 2）** — 任何指向 `read()` 的 `--deny-tool` 模式会屏蔽全部文件读取，而非仅匹配路径，导致无法"禁读 `.env` 但允许其他读取"。对 CI/自动化流水线的权限精细化管理影响直接。
   github/copilot-cli Issue #2722

5. **[#5540] 对 `taskSupport: "required"` 的工具未发送 MCP Tasks 增强信息（OPEN，评论 2）** — CLI 初始化时宣告支持 MCP Tasks，但调用必需任务支撑的工具时未发送 task augmentation，服务端直接拒绝调用、任务不启动。声明能力与实际行为不一致。
   github/copilot-cli Issue #5540

6. **[#5834] `allowManagedMcpServersOnly` 拦截了强制启用托管插件中的 MCP 服务器（OPEN，今日新建，评论 1）** — 文档称该策略允许"托管/强制启用插件提供的 MCP 服务器"，但在 Linux 上通过 `/etc/github-copilot/managed-settings.json` 强制启用的插件，其服务器在会话中仍被拦截。企业策略与文档不一致。
   github/copilot-cli Issue #5834

7. **[#5817] 新进程用 `--session-id` 恢复会话时，似乎把整段对话重写成提示缓存（OPEN，评论 1）** — 恢复会话后的首次模型请求疑似复用了旧缓存，属 context-memory 与费用/行为相关的问题。
   github/copilot-cli Issue #5817

8. **[#5775] 可配置的压缩模型（"避免 $10 摘要"）（OPEN，评论 1）** — 作者报告单次 compaction 消耗 1,000 AI credits（$10），认为例行摘要无需前沿模型定价。属成本控制类诉求，呼声易扩散。
   github/copilot-cli Issue #5775

9. **[#5838] Windows 上多会话共享 `COPILOT_HOME` 时后台 agent 因 config.json 5 秒锁超时终止（OPEN，triage，今日新建）** — 并发多个 `copilot.exe` 与后台 subagent 时，在工具执行阶段出现 `rt_storage::global_state::load_fresh` 文件锁超时。影响并发/团队共享环境的使用稳定性。
   github/copilot-cli Issue #5838

10. **[#5836] 超大会话相对版本 114 出现回归（OPEN，triage，今日新建）** — 用户长期使用同一会话数月；在 114 版本可正常恢复并工作，升级后恢复会话导致终端窗口无响应。对长周期项目的可用性打击大。
    github/copilot-cli Issue #5836

> 其他值得留意的更新（未列入前 10）：**#5837** `/add-dir <dir> --save` 保存的目录中 Skills 在新会话不加载（与 v1.0.129 新增的 `/add-dir` 持久化直接相关）；**#5833** Windows 上 `/remote on` 报 permission error，影响桌面/笔记本间共享会话；**#5830** 来自 MCP 的 Skills 走另一套权限与信任模型，使用繁琐；**#3328** 启动时自动更新会静默导致自定义 agents 加载失败；**#5791** 请求在 ACP 路由回合中发出带解析后模型 ID 的 `token_usage` 事件。已关闭：**#1685**（Windows Ctrl+V 粘贴）、**#4667**（语音安装 401 下载失败）、**#5831**（Bluebird 认证）。

## 重要 PR 进展

过去 24 小时仅 **1 条** PR 有更新，无法凑足 10 条，按实际如实列出：

1. **[#4770] 记录 WebSocket responses 的可关闭开关（OPEN，作者 1fanwang，2026-09-08 创建，2026-12-21 更新，👍 0）** — 动机：宣告了 WebSocket responses 端点的模型会默认使用该传输；当网络屏蔽 WebSocket 或会话开始出现 `400 input item ID does not be…` 失败时缺乏文档指引。此 PR 属文档补充，帮助受限网络用户排查连接问题。
   github/copilot-cli PR #4770

## 功能需求趋势

从今日全部 Issue 中可提炼出以下方向：

- **MCP 体系成熟化**（最热）：懒加载以降低启动成本（#2901，👍 19）、MCP Tasks 协议一致性（#5540）、来自 MCP 的 Skills 权限模型（#5830）、企业策略与托管插件 MCP 放行（#5834）。
- **权限与自动化（非交互模式）**：精细化的 `--deny-tool` 匹配与可持久化的权限 profile 诉求突出（#2722）；同时版本层面正在推进 Assisted Permissions 减少打断。
- **跨平台一致性**：Windows 上 Git Bash 支持（#508）、`/remote on` 权限错误（#5833）、共享 `COPILOT_HOME` 并发锁问题（#5838）、此前已闭环的 Ctrl+V 粘贴（#1685）。
- **会话生命周期与上下文记忆**：超大会话恢复回归（#5836）、恢复时提示缓存重写（#5817）、重新认证后 MCP 身份残留（#5799）。
- **成本可控性**：可配置 compaction 模型（#5775）、ACP 下带真实模型 ID 的 token 用量事件（#5791）。
- **模型生态扩展**：Claude Opus 5.6 / Sonnet 5.6 已进入 CLI（v1.0.130-2）。
- **长时任务可观测性**：autopilot 续跑上限的用户提示（#5835）。

## 开发者关注点

- **启动性能与配置膨胀**：MCP 服务器数量增长后"全量预连"成为明确痛点，#2901 的高赞数说明这是普遍体感。
- **权限控制的"全有或全无"**：`read()` 拒绝模式误伤全部读取，导致敏感文件隔离与自动化场景难兼顾；期望可保存、可复用的权限配置。
- **身份与会话隔离**：重认证后旧身份仍随恢复会话生效，属需要尽快澄清的边界问题。
- **静默失败**：自动更新导致自定义 agents 不加载且无提示（#3328）、`/add-dir --save` 新增目录中的 Skills 未在新会话生效（#5837）——用户需要"发生了什么"的显式反馈。
- **长会话稳定性**：数月级会话在 114 之后版本恢复即卡死（#5836），与 #5817 共同指向恢复路径需要专门加固。
- **费用透明度**：压缩动作的 credits 消耗与模型选择权是直接的经济诉求，另需在 ACP 等集成路径中给出真实模型标识以便计费/审计。
- **文档/能力一致性**：MCP Tasks 声明支持但未实现增强发送（#5540）、`allowManagedMcpServersOnly` 与文档描述不符（#5834）、WebSocket 传输缺关闭说明（#4770），均属"说不做或做不说"的落差。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-22

## 1. 今日速览

今日 `v2.6.7` 发布，核心亮点是 **Persistent 模式扩展到更多 Responses API 模型**，并支持将会话导出为 Markdown；同时 Rust 编写的全新终端客户端 `opencode-native` 连续推出 preview.7 与 preview.8 两个预览版本。社区侧，性能优化 PR 集中爆发（Hona 一日内提交多批 desktop 内存/分配优化），而 `/goal` 自治流程的可配置化（轮次上限、空闲看门狗、验收标准）成为最高频的诉求集群。

## 2. 版本发布

**v2.6.7** — https://github.com/anomalyco/opencode/releases
- **更多模型支持 Persistent 模式**：支持该能力的 Responses API 模型现均可启用 `Persistent` 变体，让 agent 持续推进任务直至得到经验证的结果（PR [#74258](https://github.com/anomalyco/opencode/pull/74258)）。
- **会话导出为 Markdown**：新增将 session 导出为 Markdown 的能力（发布说明中该项摘要被截断）。

**cli-rs-v0.1.0-preview.7 / preview.8（opencode-native）** — https://github.com/anomalyco/opencode/releases
- `opencode-native` 是 OpenCode 的全新终端客户端，用 **Rust** 重写，外观与交互对齐现有 `opencode` TUI，并复用同一套服务端（服务端已随安装包一并提供）。
- 官方明确标注**这是预览版**：目前仅在 Linux x64 上实际运行验证，macOS、Windows 与 Linux arm64 构建方式相同但尚未充分验证。

## 3. 社区热点 Issues

1. **[#37216] TUI 缺少 i18n 支持**（31 评论，7 月创建、今日仍在更新）— https://github.com/anomalyco/opencode/issues/37216
   `app`/`desktop`/`console` 已有 17+ 语言支持，唯独 `packages/tui` 全部字符串硬编码英文。长期高热度，反映国际化是 TUI 用户的持续性痛点。

2. **[#53914] ACP 提前结束注册命令的流式输出**（17 评论，👍5，已复现）— https://github.com/anomalyco/opencode/issues/53914
   Zed 等 ACP 客户端调用长时命令时，执行器会提交多个 OpenCode 执行周期，ACP 提前返回 `session/prompt` 完成而丢弃后续周期，影响 IDE 集成的核心链路。

3. **[#75239] SubQ Savant 1.4（Max/Free）推理质量崩塌**（15 评论）— https://github.com/anomalyco/opencode/issues/75239
   用户反馈在 Max 档下该免费模型推理极弱、擅自执行未请求的操作。相关文档变更已由机器人提交 PR（见 PR #75344），说明团队正在调整该模型的上架状态。

4. **[#69361] desktop 远程访问隧道显示在线但 Edge 中断所有 TLS 连接**（11 评论）— https://github.com/anomalyco/opencode/issues/69361
   隧道状态显示 online，但配对链接在任何设备都不可用，属于远程访问功能的阻断性缺陷。

5. **[#58080] macOS 本地网络隐私限制阻塞后台服务访问 LAN**（11 评论，👍6）— https://github.com/anomalyco/opencode/issues/58080
   macOS 15+ 下连 `192.168.x.x` 直接 `EHOSTUNREACH`，提议以签名 `.app` bundle 形式分发解决。点赞为该批最高之一。

6. **[#73984] desktop 插件文件树在 Linux 上永远加载不出来**（10 评论，已模拟复现）— https://github.com/anomalyco/opencode/issues/73984
   v2.6.6 中 `/api/fs/list` 全部 404，插件 `ui.fileTree` 卡在占位符，直接瘫痪插件生态的文件浏览能力。

7. **[#72893] desktop (Rune) 在 Windows 上私有内存以 3–5 MB/s 增长**（10 评论）— https://github.com/anomalyco/opencode/issues/72893
   2.6.4 打开会话约 20 分钟从 ~840 MB 涨到 ~3.9 GB，属严重内存泄漏；今日多批 desktop 内存优化 PR 可能与此相关。

8. **[#62724] `/goal` 轮次上限硬编码为 50，希望可配置**（9 评论，👍4）— https://github.com/anomalyco/opencode/issues/62724
   `/goal` 达到 50 次 continuation 后自动停止，长任务用户无法放宽限制。

9. **[#73903] Android 端本地任务执行（让 agent 在设备上跑命令）**（3 评论）— https://github.com/anomalyco/opencode/issues/73903
   桌面端已能执行命令、改文件、编译测试，移动端仍只能对话。属移动端发展方向的提案。

10. **[#75070] Code Mode 下 Slack 草稿含 "today" 即抛 matchAll 错误**（4 评论，待分类）— https://github.com/anomalyco/opencode/issues/75070
   可通过删除该词复现/规避，属于 MCP Code Mode 中典型的字符串处理边界 bug，易定位且影响日常消息发送。

> 另可留意已关闭但值得追踪的两条：**[#75099]** SSH 远程主机后台服务启动失败（12/22 更新当日的回归问题，已关闭）https://github.com/anomalyco/opencode/issues/75099 ；**[#75314]** `content_filter` 中止后残留输出污染会话上下文、阻塞后续所有消息（已关闭）https://github.com/anomalyco/opencode/issues/75314 。

## 4. 重要 PR 进展

**性能/内存优化批次（作者 Hona，多为 CLOSED，今日集中合入或关闭）**
1. **[#75340] perf(desktop)：借用 plugin UI 节点文本、TRACKS 改内联数组、表格行键栈上格式化** — https://github.com/anomalyco/opencode/pull/75340
   消除渲染 plugin `ui.*` 宿主节点时逐次 `String` 堆分配与克隆，progress-ring 轨道 `HashMap` 换成固定的 16 槽内联数组。
2. **[#75339] perf(desktop)：去重网页读取、避免 web-warm 分配、并行化 i18n 打包** — https://github.com/anomalyco/opencode/pull/75339
   清理冗余磁盘读、重复 UTF-8 编码与单线程 locale 压缩，同时保证产物逐字节一致。
3. **[#75341] perf(desktop)：sidebar / location / home 列表借用行与表头字符串** — https://github.com/anomalyco/opencode/pull/75341
   会话行、位置栏与新会话草稿栏改用 `&str` 与 `Cow<'_, str>` 传入 Rune 元素构建器。
4. **[#75343] perf(desktop)：MCP 行先过滤再排序并借用视图字符串与 key** — https://github.com/anomalyco/opencode/pull/75343
   MCP 服务器对话框不再预先克隆整份服务器列表。
5. **[#75332] perf(desktop)：会话活动与列表行借用字符串、共享 URL** — https://github.com/anomalyco/opencode/pull/75332
   减少时间线活动、notice、工具列表与 fork 面包屑行的临时分配。
6. **[#75331] perf(desktop)：markdown 代码块与代码视图借用 band slices 与 key** — https://github.com/anomalyco/opencode/pull/75331
   虚拟化 Markdown 围栏代码/diff band 直接传 `&str`，覆盖 15 个文件。
7. **[#75342] perf(desktop)：浏览器标签与图标持久化直接构建 JSON** — https://github.com/anomalyco/opencode/pull/75342
   删除四个私有中间 `Serialize` 结构体及其临时 `BTreeMap`。
8. **[#75345] perf(desktop)：Office 视图使用内联 Shape::segment、栈 key 与借用文本** — https://github.com/anomalyco/opencode/pull/75345
   在保留渲染几何、表头文本与无障碍 key 的前提下减少 `String`/`Vec` 临时构造。

**Rust CLI（cli-rs）修复与对齐**
9. **[#75337] fix(cli-rs)：队列中的 TUI 配置保存只应用最新一条** — https://github.com/anomalyco/opencode/pull/75337
   移植上游 #68405 到 `packages/cli-rs`，避免旧配置覆盖新配置。
10. **[#75336] fix(cli-rs)：移植 ACP verbatim 斜杠参数与权限钩子 reason** — https://github.com/anomalyco/opencode/pull/75336
    承接 #69012、#70910 的 ACP 行为对齐修复。
11. **[#75335] fix(cli-rs)：仅行号范围变化时保留 Mini 文件查找** — https://github.com/anomalyco/opencode/pull/75335
    移植上游 #70395 剩余部分。

**功能与文档**
12. **[#73470] feat(desktop)：新增项目操作、置顶与图标**（OPEN）— https://github.com/anomalyco/opencode/pull/73470
13. **[#72815] feat(desktop)：基于配置引用的多根目录 Review**（OPEN）— https://github.com/anomalyco/opencode/pull/72815
    Review 面板可展示项目的本地 config 引用，扩展多仓/多根工作流。
14. **[#75344] docs：将付费 SubQ Savant 1.4/1.5 加入 Go，移除 1.4 Free**（bot 提交）— https://github.com/anomalyco/opencode/pull/75344
    同步 Go 与 Free 文档的模型清单，与 issue #75239 的反馈呼应。
15. **[#75329] feat(site)：中文页脚链接至飞书** — https://github.com/anomalyco/opencode/pull/75329
    站点从 `opencode.ai` 迁至 `services/site` 后的中文入口补齐。

## 5. 功能需求趋势

- **自治工作流（`/goal`）可配置化**：这是当前最密集的需求簇——轮次上限硬编码 50（#62724）、30 分钟空闲看门狗 `WAIT_LIMIT` 不可配（#70361）、预算/子目标/验收标准与子命令菜单（#75311）、以及为 `/goal` 完成提供确定性验收检查（#67032）。用户正在把 `/goal` 当作生产级长任务引擎使用，要求可观测与可调节。
- **多 agent 编排**：新增原生 `/swarm` 命令以跨 provider 编排多 agent（#75251），反映社区希望 orchestration 成为内建能力而非仅靠插件。
- **模型与 provider 层**：新增内建 `llmman` provider（模型搜索、内存适配、pull）（#75307）；免费池模型质量波动引发争议（#75239）并已触发文档/上架调整（PR #75344）。模型可用性与档位透明度成为关注点。
- **国际化**：TUI 成为 i18n 的最后一块空白（#37216，31 评论），同时站点侧也在补中文入口（PR #75329）。
- **IDE/ACP 集成稳定性**：ACP 流式周期被提前截断（#53914）是集成体验的核心阻塞项。
- **平台能力补齐**：Android 本地任务执行（#73903）、macOS 本地网络权限（#58080）、桌面 Remote Access（#69361）——移动端与跨机协作是明确的下一阶段方向。
- **端侧性能与无障碍**：Windows 内存泄漏（#72893）、TUI 上下文占用缺少明细（#74355）、Automations 列表在 NVDA 下读出多个嵌套停靠点（#75267）。无障碍（a11y）开始有系统性反馈。

## 6. 开发者关注点

- **desktop（Rune）稳定性是第一优先级**：内存泄漏（#72893）、插件文件树在 Linux 全 404（#73984）、Archive 按钮消失（#74496）、远程隧道显示 online 但全断（#69361）——四条均为阻断性，且今日大批性能 PR 显示团队正在集中处理 desktop 的分配与内存问题。
- **平台差异带来的隐性阻塞**：macOS 15+ 本地网络隐私策略（#58080）、Windows 内存、Linux 文件 API，跨平台一致性仍是主要噪声来源。
- **会话上下文可控性不足**：`content_filter` 中止后残留输出永久污染会话（#75314）、TUI 上下文计毫无成分拆解（#74355）——开发者需要"看得见、清得掉"的上下文管理。
- **长任务缺少可观测性与安全阀**：`/goal` 的硬编码限制（#62724、#70361）与缺少确定性完成判定（#67032）让长跑任务难以放心投入。
- **ACP/编辑器集成仍需对齐**：多个 cli-rs PR 在逐条移植上游 ACP 修复（#75336、#75337、#75335），Rust 客户端与主实现的 parity 仍在追赶中，使用 preview 版的用户应对此有预期。
- **MCP/Code Mode 的健壮性细节**：如字符串中包含特定词即触发 `matchAll` 异常（#75070），这类低级边界问题会显著影响日常消息类工具链的可用性。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-22

## 今日速览

今天 Pi 社区最密集的动静来自 **Pi Roam 桌面端**：一批 IME 输入法、焦点样式、附件删除、凭证登录等问题在 24 小时内集中反馈并被迅速关闭，其中 PR #13518 修掉了在 Safari / Mac 应用中按回车确认拼音或日文时误发送消息的问题。**v1.11.0** 正式发布，新增在 `models.json` 中声明 decision / image 类模型的能力。此外，**Code Mode** 正在从 QuickJS 迁移到 djs（PR #12694），OpenRouter 会话亲和性头的修复（PR #13507）也已合并。

---

## 版本发布

### v1.11.0

- **decision 模型与 image 模型可配置化**：在任意 provider 上通过 `"type": "classifier"` 或 `"type": "image"` 声明模型；内置模型可用 `classifierModelOverrides`、`imageModelOverrides` 覆盖。文档见 “Declare decision and image models”。
- 意义：把分类器与图像模型从硬编码逻辑中解耦，用户可自行替换内置的决策/视觉模型，对自建网关和私有部署场景较有价值。
- 链接：https://github.com/earendil-works/pi

---

## 社区热点 Issues

> 过去 24 小时内更新的 50 条 Issue 中评论最多的 20 条，以下挑选 10 条。

1. **#8643 Bedrock 上 OpenAI 模型拒绝嵌套在 `toolResult.content` 中的图片**（21 评论，13 👍）
   要求在 Bedrock 的 OpenAI 模型上，把工具结果里的图片提升为同级 user content block，与 `openai-completions.ts` 的现有做法一致。作者称修复与回归测试已在其 fork 就绪。**社区热度最高**，跨模型/跨云厂商的工具结果图片兼容性是长期痛点。
   https://github.com/earendil-works/pi/issues/8643

2. **#11950 同一消息内的工具调用并发执行，read 可能在 bash 完成前运行**（9 评论，inprogress）
   模型在同一 assistant 消息里同时发 bash 和 read 时两者并发启动，read 读到尚未写出的构建日志或输出图片而报错。属于工具调度语义问题，仍标记 inprogress，值得关注的运行时缺陷。
   https://github.com/earendil-works/pi/issues/11950

3. **#10022 OpenRouter 的 compaction / summary 请求在 `cacheRetention` 为 none 时丢失 `x-session-id`**（4 评论）
   导致 OpenRouter 把这些请求记为 `session_id: null`，在 Logs / Analytics / Sessions 中无法归入会话，也拿不到粘性路由。该问题今日已由 PR #13507 修复。
   https://github.com/earendil-works/pi/issues/10022

4. **#10507 Radius 网关配置接受缺失的 pricing 字段，产生 NaN 费用**（4 评论）
   允许 `cost: {}` 通过校验，进入 `calculateCost()` 后总费用变成 `NaN`，畸形定价直接流入用量计费而非被过滤。**计费正确性问题**，对使用自定义网关的团队影响直接。
   https://github.com/earendil-works/pi/issues/10507

5. **#13470 Pi Roam：中文输入法下按 Enter 直接发送消息，而非提交英文上屏**（已关闭，2 评论）
   输入 `apple` 后按回车会立刻发消息，混合中英文输入体验被破坏。今日已由 PR #13518 修复。
   https://github.com/earendil-works/pi/issues/13470

6. **#13467 Pi Roam macOS 无法在聊天输入框输入越南语**（2 评论）
   系统越南语输入法（Simple Telex）在 composer 中无法产生越南语文本。与 #13470 同属**非拉丁语言 IME 兼容性**集群问题，反映 Roam 输入法处理路径仍是薄弱环节。
   https://github.com/earendil-works/pi/issues/13467

7. **#13506 Pi Roam：Google Vertex AI ADC 登录后立即失效**（已关闭，2 评论，1 👍）
   配置好 project 与 location 后，任意消息都返回 “Provider needs to sign in again”。企业环境使用 Vertex AI 的主路径受阻，虽已关闭，但建议关注是否有回归测试覆盖。
   https://github.com/earendil-works/pi/issues/13506

8. **#13504 Pi Roam macOS 打包运行时缺少 npm，`npm:` 插件安装失败**（已关闭，2 评论）
   1.10.0（build `202612211633`）内置 Node 但未带 npm，添加 `npm:` 插件源在联系 registry 前即报错。**桌面端扩展生态的阻塞点**。
   https://github.com/earendil-works/pi/issues/13504

9. **#13494 Pi Roam 新会话首个请求有时缺少 skills 段**（2 评论，inprogress）
   首次提问被告知无已加载 skills，第二条消息才列出全部 11 个；session store 显示首个 system prompt 缺 `skills` 段。系统提示构建时序问题，影响首轮回答质量。
   https://github.com/earendil-works/pi/issues/13494

10. **#13486 提案：原生 `/env` 命令，支持会话级与加密环境变量**（已关闭，2 评论）
    提议在 coding-agent 中新增 `/env`、`/env list` 等命令，把环境变量注入当前会话或以加密本地 vault 持久化。**代表了对 agent 运行时可配置性的诉求**。
    https://github.com/earendil-works/pi/issues/13486

*其他值得顺带一看*：#13204（qwen-token-plan-individual 增加 glm-5.4 与 deepseek-v4.1-flash-1214）、#13257（用 `PI_CODING_AGENT_AUTH_FILE` 单独指定 `auth.json` 路径）、#13469（Roam 默认遵循 `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY`，已关闭）、#13489（为 pi-ai 增加 `conversationCacheRetention`，让最后一条消息使用更短缓存 TTL）、#13448（install.sh 在装有 musl-tools 的 glibc Linux 上误判为 musl）。

---

## 重要 PR 进展

1. **#13518 `fix(pi-roam): don't send when Enter confirms input method text`**（已关闭）
   Safari 与 Mac App 中按 Enter 确认拼音/日文上屏时不再发送消息；同时忽略 `keyCode` 229 的按键，处理 WebKit 上报的 IME 事件。对应 #13470。
   https://github.com/earendil-works/pi/pull/13518

2. **#13508 `fix(pi-roam): no focus outline around the transcript, Inbox and Models list`**（已关闭）
   点击 transcript 后按任意键会在整块区域画蓝色轮廓。这些区域可获焦但不是控件，因此取消轮廓；链接、按钮、行仍保留。对应 #13436。
   https://github.com/earendil-works/pi/pull/13508

3. **#13507 `fix(ai): keep session-affinity headers when cacheRetention is "none"`**（已关闭）
   `x-session-id` / `x-session-affinity` 用于路由与可观测性、并非缓存写入，之前 `openai-completions` 与 `anthropic-messages` 在 `cacheRetention=none` 时会把它们丢掉。关闭 #10022，修复 OpenRouter 会话归因。
   https://github.com/earendil-works/pi/pull/13507

4. **#12694 `feat(codemode) Move codemode to djs`**（OPEN，mitsuhiko）
   QuickJS 无法保存正在等待工具的脚本，CPU 限制也拦不住长内置调用（如大排序），且每个 host 都要携带 `quickjs.wasm`。djs 支持运行中脚本快照并按 CPU 工作量计数。**架构级改动**，值得重点跟踪。
   https://github.com/earendil-works/pi/pull/12694

5. **#12814 `fix(codemode): preserve sibling properties beside combinators/$ref and fall back to $ref description`**（OPEN，inprogress）
   修复 Code Mode 为 MCP 工具生成 TypeScript 声明时的两个 Draft 2020-12 渲染 bug；声明准确度直接影响模型首次调用工具的成功率。
   https://github.com/earendil-works/pi/pull/12814

6. **#13444 `feat(pi-roam): connect MCP clients with scoped, revocable workspace access`**（OPEN）
   Roam 此前只能调用外部 MCP 服务器，此 PR 补上反方向：内置名为 `pi-roam` 的 Streamable HTTP 服务器，默认关闭，允许外部客户端在无浏览器登录的情况下读写 Roam 文档。
   https://github.com/earendil-works/pi/pull/13444

7. **#13457 `Manage pi-env by the host app: the Mac app runs This device's agent as itself`**（OPEN）
   目前 `pi-env agent` 由 pi-env 自行安装为 LaunchAgent，launchd 直接启动导致 macOS 隐私系统把 agent 当成独立程序（权限提示显示 “pi-env”）。改由宿主 App 托管可改善权限归属与授权体验。
   https://github.com/earendil-works/pi/pull/13457

8. **#13499 `feat(omp): add Matilda login and automatic model discovery`**（已关闭）
   为 Pi CLI 的 `/login` 加入 Matilda：支持 API key、浏览器 PKCE、无头设备码三种认证，支持通过 Matilda 配置的身份提供商走企业 SSO，并自动拉取模型 ID 与显示名。
   https://github.com/earendil-works/pi/pull/13499

9. **#13462 `feat(evals): web-search scenarios over Radius in the code mode lab`**（已关闭）
   Radius 的 `tools_webSearch_run` 只返回约 280 字符摘要，并指示模型用 `curl` 抓取整页；code mode lab 此前没有 web search 场景，无法度量该行为。补齐评测场景。
   https://github.com/earendil-works/pi/pull/13462

10. **#13430 `feat(pi-roam): a narrow composer shows the context as its bar alone`**（OPEN）
    窄 composer（≤40rem，如手机或窄面板）下，上下文用量仅显示计量条，隐藏 token 数（如 “9.3K”）与窗口大小。窄屏可用性的小改动但反馈明确。
    https://github.com/earendil-works/pi/pull/13430

---

## 功能需求趋势

- **模型目录与 Provider 扩展（最活跃）**：v1.11.0 开放 classifier / image 模型声明与覆盖；社区侧同时在推动 Token Plan allowlist 增补（#13204）、Radius 定价校验（#10507）、Matilda 登录与自动模型发现（#13499）、Anthropic 缓存 TTL 细粒度控制（#13489）。方向是把 Provider 差异从核心代码中逐渐外置。
- **Pi Roam 桌面端成熟化**：今天的反馈绝大多数集中在 Roam——IME / 非拉丁输入、焦点与快捷键、附件 chip 交互、凭证登录、打包运行时（npm 缺失）、窄屏布局、Markdown 字体偏好（#13487）。桌面端正在从“能用”进入“日常可用”的打磨期。
- **Roam 反向 MCP 集成**（#13444）：从“agent 调用 MCP”扩展到“外部 MCP 客户端安全访问 Roam 文档”，带作用域与可撤销访问，是工作区级集成的信号。
- **Code Mode 基础设施**：QuickJS → djs 的运行时迁移（#12694）与 MCP 工具 TS 声明渲染修复（#12814），指向脚本可快照、可中断、可移植与声明保真度两个诉求。
- **会话与诊断可观测性**：x-session-id 亲和性头（#10022 / #13507）、sessions 日志归因，说明用户开始依赖 gateway 侧的会话追踪做排查与计费核对。
- **环境变量与密钥管理**（#13486、#13257）：原生 `/env`、加密 vault、独立 `auth.json` 路径——CI 与多账号场景下的运行时配置隔离需求。
- **代码模式评测补全**（#13462）：为 web search 这类“摘要 + curl 取全文”的工具行为建立可度量场景，反映评测驱动的改进方式。

---

## 开发者关注点

**高频痛点集中在三类：**

1. **输入与本地化**：IME 相关的回车语义（#13470）与越南语无法输入（#13467）说明 WebKit / 桌面壳层的输入事件处理仍是易错点；`keyCode` 229 这类平台差异需要专门处理。修复速度快是好事，但建议建立 IME 回归用例。
2. **桌面端打包完整性**：npm 未随运行时打包导致 `npm:` 插件不可用（#13504）；LaunchAgent 自启让隐私权限归属混乱（#13457）；install.sh 在 glibc 环境误判 musl（#13448）。这些都在削弱 Roam 在 Mac 和少数 Linux 发行版上的开箱体验。
3. **静默失败与错误数据**：`cost: {}` 产生 NaN 费用（#10507）、新会话首轮缺 skills（#13494）、Vertex ADC 立即登出（#13506）、compaction 请求丢会话 ID（#10022）——共同特征是**问题不报错、只是结果悄悄变错**，是最难排查的一类。

**还有两个结构性请求**：同一消息内工具调用的执行顺序语义需要明确（#11950 的 bash / read 竞态）；以及 agent 运行时配置（环境变量、凭证路径）应可被外部控制（#13486、#13257）。

---

*数据来源：github.com/badlogic/pi-mono（earendil-works/pi），统计窗口 2026-12-22 前 24 小时。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-22

## 1. 今日速览

今天社区的重心明显落在 **Managed Agent 服务的多租户与并发治理**上：社区提出跨租户公平调度（#21906）、批处理突发下的 Hosted Turn 调度，以及针对 per-Turn Session 锁的压测提案（#20962），配套的 Java 侧公平轮转 PR 已提交。同时 CI 稳定性仍是最大噪音——主分支与 Managed Agent 门禁在过去一周内累计产生数百条失败评论（#20732 达 183 条）。发布侧以 v0.31.0 为核心，TypeScript SDK 同步捆绑至 0.31.0，并推出基于 Bun 的 AOT 预览归档。

## 2. 版本发布

- **v0.31.0**（正式版）
  - Highlights：`qwen serve --managed` 现支持通过 `--managed-db-url` 及相关参数/环境变量使用可选的 **MySQL 8+** 数据库，嵌入式 **H2** 仍为默认后端（[PR #21277](https://github.com/QwenLM/qwen-code/pull/21277)）。
  - 其余条目在数据中被截断，无法确认。
- **sdk-typescript-v0.1.60**：捆绑 CLI 版本为 **0.31.0**（CLI 与 SDK 同分支/ref 源码构建）。该 issue 文本中另出现捆绑 0.30.9 的片段，来源不一致，无法判定归属。
- **bun-aot-preview-v0.30.8**：可选加入（opt-in）的 **Linux x64 (glibc) Bun AOT 预览归档**，CLI 0.30.8、Bun 1.5.0；使用独立 `bun-aot-preview-v*` 标签的 prerelease，不影响 npm 与经典 Node.js standalone 分发。

> 链接：[Releases 页面](https://github.com/QwenLM/qwen-code/releases)

## 3. 社区热点 Issues（10 条）

1. **[#21906](https://github.com/QwenLM/qwen-code/issues/21906) 【P1 / 性能 / managed】跨租户公平调度 Hosted Turns**（新开，6 条评论）
   解决批量任务突发时小租户请求被饿死的问题：容量释放时每个有可执行工作的租户都应获得调度机会，同时繁忙租户不会被简单阻断。话题热度高，且当天即有对应 PR #21991/#22010，是当前最活跃的设计讨论点。

2. **[#20962](https://github.com/QwenLM/qwen-code/issues/20962) 【managed / 并发】per-Turn Session 锁压测与锁收窄提案**（41 条评论）
   测量优先的方案：通过多 Session 压测定位行锁等待与连接池瓶颈，再收窄剩余 root/tenant 锁。评论量在非 CI 类 issue 中最高，说明高并发下的锁竞争已是社区公认的性能难点。

3. **[#19476](https://github.com/QwenLM/qwen-code/issues/19476) 【P1 / in-progress】将 `qwen serve` 拆出独立包**
   现状 `qwen serve` 位于 `packages/cli/src/serve`，其导入触达该包另外 197 个模块；目标是零行为变更的包拆分。属于架构层长期债务，跟踪中且处于进行态。

4. **[#10689](https://github.com/QwenLM/qwen-code/issues/10689) 【P1 / 核心】"malformed tool call" 反复失败（kimi-k3 via OpenAI 兼容代理）**
   在长会话（transcript ~1.6 MB）下 5 次重试耗尽，`qwen serve`（daemon + Web UI）场景受影响。反映第三方/非 Qwen 兼容端点的工具调用鲁棒性问题，长期未解。

5. **[#16927](https://github.com/QwenLM/qwen-code/issues/16927) 【P1 / CI-CD】built-tree 异步产物下载超时导致 58 个任务全红**
   构建产物传递两次尝试均过期，受影响任务约 31 分钟后失败但**未执行任何测试**，hz 车队全量受影响。属于 PR 反馈延迟的直接成本。

6. **[#15052](https://github.com/QwenLM/qwen-code/issues/15052) 【P2 / CI-CD】保留 main 上独立的 E2E 验证**
   ref 作用域并发即使在 `cancel-in-progress: false` 时也会替换更早的 pending 运行，导致中间 main 提交缺少独立验证结果。

7. **[#20732](https://github.com/QwenLM/qwen-code/issues/20732) 【OPEN】Main CI failed: Qwen Code CI — no test identified**（183 条评论）
   机器人自动报障，评论量极大，说明主分支失败报告与"临时性/已被覆盖"判定之间的拉锯仍在持续消耗社区注意力。

8. **[#21246](https://github.com/QwenLM/qwen-code/issues/21246) 【OPEN / bug】Managed Agent 门禁单测失败**（82 条评论）
   `ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch` 等，失败链路指向 SDK Java (full) / windows-latest / Java 21 车道。是 Managed Agent 质量门禁长期红灯的代表样本。

9. **[#12287](https://github.com/QwenLM/qwen-code/issues/12287) 【P2 / core / background-automation】workflow retry-from-history 的加固后续**
   从原特性 PR 中拆出的加固工作（原 #12190 已膨胀至约 1900 增行），体现评审粒度正在细化。

10. **[#15618](https://github.com/QwenLM/qwen-code/issues/15618) 【CLOSED / 扩展 / daemon】Microsoft Teams 扩展与托管集成**
    社区希望补齐 Teams 提供方（个人对话、群聊/频道线程中的显式 bot mention，且协议适配器可复用于其他环境）。已关闭，但作为渠道插件生态的代表性需求仍值得记录。

补充关注：[#15750](https://github.com/QwenLM/qwen-code/issues/15750)（Stage F 残余 fault-gate 用例）、[#13951](https://github.com/QwenLM/qwen-code/issues/13951)（CI 检出错 `pack has 1 unresolved delta`）、[#19255](https://github.com/QwenLM/qwen-code/issues/19255)（`tools.executionSandbox` 下支持 `web_search`/`web_fetch`，已关闭）、[#15686](https://github.com/QwenLM/qwen-code/issues/15686)（Active Goal 期间普通用户输入被挂起，已关闭）。

## 4. 重要 PR 进展（10 条）

1. **[#22010](https://github.com/QwenLM/qwen-code/pull/22010) `feat(managed-agent)`: 队列中的用户消息跨租户轮流启动**
   现状扫描每秒每 Java 副本最多取 32 个就绪 Session；改动后一半页面按租户轮转——先取每个租户最久未尝试的 Session。对应 issue #21906。

2. **[#21991](https://github.com/QwenLM/qwen-code/pull/21991) `feat(managed-agent)`: 冷 Session 认领跨租户轮流**（已关闭）
   Harness 有空闲槽位时不再一律认领最老请求，而是按租户轮转，每个租户最老的等待 Session 优先进入候选列表。与 #22010 构成同一主题的两次提交。

3. **[#22003](https://github.com/QwenLM/qwen-code/pull/22003) `feat(core)`: 流式 JSONL 会话导入引擎（managed runtime）**
   实现云原生 JSONL 会话导入路线图的 Phase 2A：core 包内纯函数式、流式两遍解析/归一化/投影原生 Qwen 会话。为云端迁移能力打基础。

4. **[#22001](https://github.com/QwenLM/qwen-code/pull/22001) `perf(core,serve)`: 不再在保存前深拷贝已准备的模型请求**（已关闭）
   此前每次模型调用前会深拷贝整个对话并再序列化一次以支持崩溃恢复；去掉该拷贝直接降低每轮开销。

5. **[#21917](https://github.com/QwenLM/qwen-code/pull/21917) `feat(serve)`: opt-in 的守护进程重启自动续跑 + 崩溃循环断路器**
   解决"普通重启"与"崩溃循环会话"难以区分的问题，附 Desktop 重启恢复面板的前后对比。对 daemon 长跑用户价值直接。

6. **[#22002](https://github.com/QwenLM/qwen-code/pull/22002) `refactor(serve)`: 用单一函数统一分发 worker 角色**
   daemon 与 Managed Agent server 重启 CLI 时按命令行参数决定 worker 角色，现由一处集中判定，降低角色语义分散风险。

7. **[#22008](https://github.com/QwenLM/qwen-code/pull/22008) `fix(release)`: 定时发布等待 pending 的 Managed Agent CI**
   定时预览与 nightly 发布对目标发布提交上的排队/运行中检查最多 20 次、每次间隔 30 秒轮询；仍需绿灯且 Java 侧通过。直接缓解发布被 CI 阻塞的偶发问题。

8. **[#21766](https://github.com/QwenLM/qwen-code/pull/21766) `feat(managed-agent)`: SSH_LOCAL 存储上的 per-session worktree**
   为远程 SSH_LOCAL 场景提供隔离的 per-session 工作树，附实时前后验证截图。

9. **[#21980](https://github.com/QwenLM/qwen-code/pull/21980) `feat(web-shell)`: Event Inbox 的本地告警暂缓、条件唤醒与侧栏角标同步**
   Event Inbox 体验栈第 2 层（堆叠于 #21979），不修改后端协议、不重复状态。整套堆叠链 #21939 → #21940 → #21941 → #21959/#21960 → #21961 → #21974 表明 Event Inbox 是当前 Web 侧主线。

10. **[#21974](https://github.com/QwenLM/qwen-code/pull/21974) `feat(inbox)`: 私有受限回合的只读工作区工具上限**
    堆叠于 #21961，为受限原生线程运行时的第 1 层；配合 [#21959](https://github.com/QwenLM/qwen-code/pull/21959)（per-prompt ACP 零工具上限 + 持久化原生 turn 身份）和 [#21961](https://github.com/QwenLM/qwen-code/pull/21961)（受限原生线程运行时接入生产 daemon），形成一条完整的权限收敛链路。

其他值得一瞥：[#21867](https://github.com/QwenLM/qwen-code/pull/21867)（Web Shell Trajectory 面板投影 Managed 子代理层级）、[#21660](https://github.com/QwenLM/qwen-code/pull/21660)（PR 右面板 Changes 标签按需显示单文件 diff）、[#22009](https://github.com/QwenLM/qwen-code/pull/22009)（修复 Desktop 项目 commit 错误并恢复回归测试）。

## 5. 功能需求趋势

- **Managed Agent 的多租户与并发治理（最热）**：公平调度（#21906、#21991、#22010）、锁竞争压测与收窄（#20962）、队列扫描分页策略。讨论已进入具体实现而非需求层面。
- **Managed Agent 运行时与存储扩展**：MySQL 8+ 可选后端已落地；SSH_LOCAL 上的 session worktree、JSONL 会话流式导入（#22003）、持久化 turn 身份（#21959）形成"云化 + 可迁移"线索。
- **权限与工具沙箱收敛**：sandbox 运行时对 `web_search`/`web_fetch` 的支持需求（#19255），以及 inbox/ACP 侧逐步收紧工具上限（#21959、#21974）。
- **守护进程可靠性**：崩溃后自动续跑与崩溃循环识别（#21917）、重启恢复面板 UX。
- **渠道与集成生态**：Microsoft Teams 提供方提案（#15618），以及 managed-agent 侧的 SSO/接入类需求（如 issue #21166 涉及的团队策略与公开回放分离语义）。
- **UI / 交互体验**：Web Shell 的 Event Inbox 暂缓与唤醒、Trajectory 中子代理层级可视化、PR 面板单文件 diff；早期已关闭的 Active Goal 输入挂起问题（#15686）也属同一方向。
- **测试体系扩展**：Stage F 残余 fault-gate 用例（#15750）、macOS/Darwin 例行验证移至 Asia/Shanghai 夜间（#15783）。

## 6. 开发者关注点（痛点与高频需求）

- **CI 可靠性是第一痛点**：多条 P1/P2 集中在"任务变红但未跑任何测试"（#16927）、产物传递超时、ref 作用域并发吞掉独立验证（#15052）、main-push 失败漏报 issue（#15470）、checkout 期 pack delta 错误（#13951）。机器人自动报障本身也带来噪音：#20732（183 条）、#20783（101 条，已关闭）、#21246（82 条）评论区几乎被"临时性/已被覆盖"判定占据，且 Windows + Java 21 车道的 Managed Agent 门禁是反复红灯的重灾区。
- **发布流程被门禁阻塞**：定时发布需要等待 Managed Agent 检查（#22008 即为直接修补），说明质量门禁与发布节奏的耦合仍紧。
- **长会话与兼容端点的稳定性**：大 transcript 下的 tool call 解析失败并在 5 次重试后耗尽（#10689）仍未解决。
- **模块边界与架构债**：`qwen serve` 拆分（#19476）、worker 角色分发收敛（#22002）、retry-from-history 加固拆分（#12287）显示团队正在主动偿还结构性问题。
- **性能优化落到实处**：绕开请求深拷贝（#22001）与队列扫描的租户轮转（#22010）都是低成本、可测量的改动，符合社区对"测量优先"的呼吁。
- **堆叠 PR 与评审负担**：Event Inbox 系列与 Managed Agent 系列大量使用 stacked PR，评论数显示为 undefined、CI 需在特定条件下才运行，评审可见性可能成为新的摩擦点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-22）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issue/PR 链接指向 codewhale-hq/Codewhale）

## 1. 今日速览

今天没有任何新版本发布，但社区活动极其密集：过去 24 小时有 32 条 Issue 更新、28 条 PR 更新，其中大量是同日新开的、标注为 `agent-ready` 的条目。最突出的两条主线是 **MCP 稳定性与性能问题集中爆发**（#7909、#7910、#7911、#7917）以及**为即将到来的变更而进行的大规模代码拆分/清理**（#7920–#7925），指向 v0.10.6 之后工程债的集中偿还。此外，多个 `priority:p1` 的 prompt-cache 成本问题（#7912、#7913）值得立即关注。

## 2. 版本发布

无新版本（过去 24 小时无 Release）。社区多条 Issue 仍以 **v0.10.6** 为基线讨论，说明当前关注点集中在 0.10.6 之后遗留问题的收口，而非新功能上线。

## 3. 社区热点 Issues（按重要性挑选 10 条）

1. **[#6184] 引擎运行中途静默冻结（已关闭，评论 13）— 今日评论数最高**
   用户消息被持久化但永不被回答，无报错、无日志、无崩溃记录。摘要显示 11 月的验收中提到 stall guards/超时/持久诊断与队列消息恢复已经落地，但原始长时间运行事故仍标记为 open。这是长期运行的可靠性核心问题，讨论热度最高。
   https://github.com/codewhale-hq/Codewhale/issues/6184

2. **[#7909] 启动超过 5 秒的 MCP server 可能每轮被重启、永远连不上（p1, reliability）**
   每次回复被延迟 5 秒，server 的工具始终不出现；影响按需启动的 server 或首次启动失败的 server。对依赖 MCP 的重度用户是直接的功能不可用。
   https://github.com/codewhale-hq/Codewhale/issues/7909

3. **[#7913] 通过 OpenRouter 的 Claude 模型无 prompt-cache 标记，长会话成本可能大增（p1, providers）**
   OpenRouter 请求不带缓存标记，Claude 每步可能按完整历史输入计费；原生 Claude、Fleet worker 与 fork 的 agent 也存在较小的缓存损失。直接关系到用户的账单。
   https://github.com/codewhale-hq/Codewhale/issues/7913

4. **[#7912] 首次长命令或输出被缩短会导致 provider 重读整个会话（p1, core）**
   因工具声明排在对话之前，首次引入新工具时 provider 的 prompt cache 失效，造成单步又慢又贵。与 #7913 同属成本类回归，建议一并处理。
   https://github.com/codewhale-hq/Codewhale/issues/7912

5. **[#7917] 添加同名 MCP server 会静默覆盖并丢失配置（p1, area:mcp）**
   `codewhale mcp add` 与 `/mcp add` 在名称已存在时直接替换 server，手写的环境变量、header、工具过滤与超时全部丢失，且已禁用的 server 会被重新启用。属于用户数据丢失风险。
   https://github.com/codewhale-hq/Codewhale/issues/7917

6. **[#7914] 命令关闭 shell 后，终端工具等两分钟然后误报“仍在运行”（p1, area:tools）**
   `exit 1` 或 `set -e` 触发失败都会结束持久 shell，工具却等到完整超时（默认 120 秒，最高 600 秒）才报错。与 #6184 冻结问题同属“沉默挂起”类别。
   https://github.com/codewhale-hq/Codewhale/issues/7914

7. **[#7910] 一个慢 MCP server 会阻塞对其他 server 的调用（p2, reliability）**
   重连或刷新工具列表时，sub-agent、`/mcp` 视图以及健康 server 的调用都会被阻塞，最长 30 秒；此外只读工具的处理也有相关问题。MCP 调用隔离性不足。
   https://github.com/codewhale-hq/Codewhale/issues/7910

8. **[#7911] 大量 MCP 工具在每步产生重复后台工作（p2, performance）**
   工具描述在每次模型步骤被复制和清洗两遍；插件 server 空闲时每秒多次重读插件状态文件；开启实验性扩展宿主时开销进一步上升。属于规模化使用时的隐性性能衰减。
   https://github.com/codewhale-hq/Codewhale/issues/7911

9. **[#7808] 请求让 `/purge` 在执行前预览将被删除的消息（增强需求，已关闭，评论 5）**
   用户举出两组各 5 次运行中，对同一短对话的确认结果不一致的情况，说明当前删除行为不够可预测。这是今日唯一一条高讨论度的增强需求（UX 类）。
   https://github.com/codewhale-hq/Codewhale/issues/7808

10. **[#7915] 让 agent “撤销上一轮”会失败（p1, needs-human）**
    因为目标指向了正在运行的这一轮，用户批准 revert 后得到“无可恢复内容”的报错，agent 只能猜一个 offset 为 2。文件未受损，`/undo`、`/restore` 仍可用，但“自然语言撤销”这一入口不可信。
    https://github.com/codewhale-hq/Codewhale/issues/7915

> 补充：**#7918**（超过 16,000 字符的 `/` 或 `!` 命令会被转成粘贴附件、可能作为普通消息发给模型；会话搜索对 `Überblick` 这类非英文字母大小写处理有误）与 **#7927**（请求复核 0.10.6 新增且未经 review 的简体中文文案）也在今日被记录下来，分别指向输入正确性与本地化流程。

## 4. 重要 PR 进展（10 条）

1. **[#7764] feat(session): 会话级 session role（已关闭）**
   对话可以以命名身份（如“code reviewer”“implementer”）启动，注入到 cache-stable 的 constitution 前缀 `Blocks[0]`，在整个对话生命周期内固定不变，且不参与后续变动。是为 prompt cache 稳定性服务的设计。
   https://github.com/codewhale-hq/Codewhale/pull/7764

2. **[#7842] fix(session): 精确写入 thread 的 role 到其文档，包括 none 值（已关闭）**
   承接 #7764 的本地未推送提交，修掉 role 持久化的边界情况。
   https://github.com/codewhale-hq/Codewhale/pull/7842

3. **[#7870] fix(engine): 为 compaction 各阶段加 deadline 与 phase watchdog（已关闭）**
   自动、紧急与手动 compaction 原本没有阶段级 deadline，也从未把 `TurnHeartbeat` 切换到 `TurnPhase::Compacting`；遇到卡住的 provider 并发许可或摘要时会导致整体停滞。对应 #6184 的 stall-guard 工作。
   https://github.com/codewhale-hq/Codewhale/pull/7870

4. **[#7896] fix(engine): 工具参数被省略视为“未声明”而非“不支持”（已关闭）**
   通用 OpenAI-compatible 端点若在 `/v1/models` 中省略 `tools` 字段（或 feature 列表），此前被解读为明确拒绝工具调用，导致 offering 行被标为不支持。修好第三方兼容端点的工具可用性。
   https://github.com/codewhale-hq/Codewhale/pull/7896

5. **[#7882] fix(lsp): 未变更文档复用已验证诊断，不再重发 didChange（已关闭）**
   此前对未修改文件二次调用 `read_lints`/diagnostics 会递增文档版本、发送重复的 `textDocument/didChange`，并因等待新 publish 而超时。
   https://github.com/codewhale-hq/Codewhale/pull/7882

6. **[#7928] docs: 修正 Fleet role 设置与过期的贡献者路径（OPEN）**
   覆盖 #7926 的文档部分（第 1、3 步），每个步骤一个 commit，无 Rust 改动。文档中 `[fleet.roles]` 声称可设工具、超时与重试默认值，但唯一的读取者 `resolve_role` 并不实现这些行为。
   https://github.com/codewhale-hq/Codewhale/pull/7928

7. **[#365] feat: 为 TUI 与 web 模式添加 config UI 支持（已关闭）**
   新增 `config_ui.rs` 模块，为 `TuiOptions` 与 `App` 增加 `config_path`/`config_profile`，并实现配置文档的构建与应用。这是 5 月创建、今天终于收口的长期 PR。
   https://github.com/codewhale-hq/Codewhale/pull/365

8. **[#7743] feat(providers): 内置 Inference.net 描述符（OPEN）**
   新增 `inference-net`（`https://api.inference.net/v1`）为内置 OpenAI-compatible provider 描述符，并附简体中文文档。provider 生态扩展类 PR。
   https://github.com/codewhale-hq/Codewhale/pull/7743

9. **[#7817] / [#7771] docs(providers): 分别加入 Hopscotch 与 airub 两个托管 OpenAI 兼容路由（OPEN）**
   两者均在 `docs/PROVIDERS.md` 的自定义端点章节增加小节，并同步 `docs/zh_hans/PROVIDERS.md`。说明社区在主动补充第三方路由文档，且中英文双语文档已成为贡献约定。
   https://github.com/codewhale-hq/Codewhale/pull/7817 ｜ https://github.com/codewhale-hq/Codewhale/pull/7771

10. **[#7878] / [#7877] / [#7876] test(tui): 将多组测试从 lib 测试目标迁到集成 harness（均已关闭）**
    连续三个 PR 由同一贡献者拆分 `codewhale-tui` 的 lib 测试目标（config stay、exec_exit_semantics 与 telemetry_counters、plugin DSH/provider/skill），目的是缩短每 `cargo test -p codewhale-tui --lib` 的编译与执行时间。
    https://github.com/codewhale-hq/Codewhale/pull/7878 ｜ https://github.com/codewhale-hq/Codewhale/pull/7877 ｜ https://github.com/codewhale-hq/Codewhale/pull/7876

> 依赖更新：#7829 `rquickjs` 0.14.0 → 0.15.0、#7831 `tracing` 0.1.44 → 0.1.45（均由 dependabot 提交，已关闭）。

## 5. 功能需求趋势

- **MCP 生态的稳定性与隔离**：今日最集中的方向。#7909（启动超时导致反复重启）、#7910（慢 server 阻塞他人）、#7911（每步重复后台开销）、#7917（同名覆盖丢配置）四条构成完整的“MCP 成熟度”诉求：超时应可调、server 间应隔离、空闲时不应有可观测的开销、配置操作应安全可预测。
- **成本可控性 / prompt cache 友好性**：#7912、#7913 两条 p1 都在讲缓存失效带来的重复计费；PR #7764 的 session role 刻意固定在 cache-stable 前缀中也印证了同一设计目标。这是当前质量与成本交叉的关键方向。
- **新 provider 与第三方兼容端点**：PR #7743（Inference.net 内置描述符）、#7817（Hopscotch）、#7771（airub），以及 #7896 修好省略 `tools` 字段的兼容端点。社区在推动更多 OpenAI-compatible 路由，并要求兼容端点不被误判。
- **可靠性：消除“沉默挂起”**：#6184、#7914、#7870 共同指向一个模式——工具或引擎卡住时既不报错也无日志，只能等超时。watchdog、阶段 deadline 与更明确的状态回报是持续需求。
- **自然语言操作的可靠性**：#7915（“undo that” 失败）与 #7808（`/purge` 缺预览）反映用户希望“说一句话就能安全完成操作”，且操作结果可预期、可预检。
- **输入与搜索的健壮性**：#7918 暴露超长 `/`、`!` 命令的降级路径错误，以及非英文字母大小写的搜索处理问题，涉及多语言用户日常使用。
- **本地化与双语文档治理**：#7927 请求复核未经 review 就进 main 的简体中文文案；多个 provider 文档 PR 主动同步 `zh_hans`。中文内容质量已成为显式协作流程的一部分。

## 6. 开发者关注点

- **工程债集中偿还，单日 6 条清理类 Issue**：#7920（provider 代码变更会重编译整个 engine，19 个模块约 48,000 行已不再依赖 tools 与 turn loop）、#7921（`runtime_api.rs` 19,153 行，Fleet 路由占近期改动约 42%）、#7922（最常改动的 `manager.rs` 距 23,730 行上限仅剩 2 行，几乎所有新增都会被文件大小检查拦住）、#7923（`crates/tui/src/lib.rs` 24,216 行，三个 `exec` 函数占近期改动近四分之一）、#7924（27,805 行的 engine 最大模块中混着 sub-agent 记录的锁/读/裁剪/写入逻辑，出错会丢 agent 工作）。共同痛点是**行数上限与并行开发冲突**，需要按职责拆文件。
- **编译与构建速度**：#7925 指出 Rust 编译器可能对极大的 turn future 重复做类型分析，并记录一次同类改动曾把构建从 29m31s 降到 2m24s（但非隔离测试，需重新计时验证）；配合 #7876/#7877/#7878 的测试拆分，说明构建时间是长期高频抱怨。
- **大量 `needs-human` 的性能/成本问题停在队列里**：#7912、#7913、#7915 均需人工判断，无人认领；对使用者而言是明确可见的成本与行为差异，建议优先分派。
- **错误信息质量**：#7919 汇总了三处复制粘贴的辅助函数不一致——MiMo 按量付费用户只设了 token-plan key 时得到 provider 拒绝而非“key missing”；Windows 上打开被其他进程占用的 Chat session 显示原始系统错误；以及 Fleet 状态过长。
- **文档与实际行为脱节**：#7926 与 #7928 暴露 `[fleet.roles]` 文档描述了并不生效的设置，贡献者文档还指向已删除的脚本与错误的 crate。对新人上手是直接障碍。
- **协作流程细节**：#7927 说明有改动绕过了 zh-cn 审校者直接进入 `main`；贡献者已习惯提交带 `lang:zh` 标注的双语文档 PR，流程可以进一步固化。

*（本日报仅基于所列 GitHub 数据整理，未补充外部事实。）*

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*