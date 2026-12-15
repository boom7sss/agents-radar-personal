# AI CLI 工具社区动态日报 2026-12-15

> 生成时间: 2026-12-15 10:58 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-15

> 数据范围：Claude Code、OpenAI Codex、Gemini CLI、GitHub Copilot CLI、Kimi Code CLI、OpenCode、Pi、Qwen Code、DeepSeek TUI，共 9 个项目。

---

## 1. 生态全景

当前 AI CLI 工具生态已进入**“可靠性竞争”阶段**：今天 9 个项目中 8 个有动态，但几乎没有新功能叙事——发布内容与社区讨论高度集中在配额计量、进程/凭证生命周期、跨组件配置一致性、静默失败排查等“运行期正确性”问题上，说明能力堆叠期正在让位于工程质量期。

第二层特征是**平台分裂明显**：Windows 与 macOS 客户端在几乎每个项目里都是缺陷密度最高的区域（Claude Code 热榜 10 条中 4 条带 `platform:windows`、Codex 20 条热点中 Windows 相关超 10 条），Linux 则表现为 Wayland/browser 与 TUI 兼容性缺口。

第三层特征是**产品边界正在互相侵入**：Claude Code 在验证 `/code-review`、Copilot CLI 落地 ACP 与 `reasoningSummary`、OpenCode 与 Pi 都在做 subagent 编排可观测性、Qwen Code 把 Web Shell 推向 PR 工作台——多智能体协作、MCP/Skills 标准对齐、会话级持久化成为共同战场。

同时，**社区反馈通道本身正在劣化**：Claude Code 与 Copilot CLI 今日 PR 更新均为 0，Qwen Code 的评论榜几乎被 bot 自动 CI 工单占据（最高 759 评论），意味着用户诉求到代码变更的链路变长、可诊断性下降。

---

## 2. 各工具活跃度对比

| 工具 | Issues 今日更新/精选 | PR 今日更新 | Release | 活跃度判定 |
|---|---|---|---|---|
| **Claude Code** | 10 条精选（含 3 条今日关闭）+ 8 条 `stale` 批量关闭 | **0** | v2.1.347（新增 `/eval-builder`、手动放行提示） | **中高**：以 Issue 驱动、维护者批量清理为主 |
| **OpenAI Codex** | 50 条更新，10 条精选 | 10 条（全部 CLOSED） | **6 个 rust alpha**（0.179.x / 0.178.x 双线，无 changelog） | **极高**：发布与合并双向高频 |
| **Gemini CLI** | 10 条高度聚焦 agent | 10 条（含 4 条已关闭、1 条已合入预览） | nightly.20261215 + v0.74.0-preview.1（安全 cherry-pick） | **高**：agent 子系统密集修 |
| **GitHub Copilot CLI** | 24 条更新，10 条精选 | **0** | **4 个版本**（v1.0.126、v1.0.127-0/-1/-2） | **高**：连续补丁迭代 |
| **OpenCode** | 50 条更新，20 条展示（10 条精选） | 15 条展示，10 条精选 | **无** | **极高**：讨论密度大 |
| **Qwen Code** | Bot CI 工单主导 + 10 条精选 | 活跃（10 条精选，含最大合并候选 #20691） | 4 个同日标签（CLI / nightly / desktop / SDK） | **最高**：跨端同步发布 + 大量 PR |
| **Pi** | 10 条精选 + 5 条今日关闭 | 10 条（p4 分片系列 + Windows 进程树） | **无** | **中高**：内部分支并行推进 |
| **DeepSeek TUI** | 仅 4 条（2 自动化巡检） | 仅 3 条 | **无** | **低**：运维可见性为主 |
| **Kimi Code CLI** | 0 | 0 | 无 | **无活动** |

**数据说明**：Claude Code、Copilot CLI 的 PR 数明确为 0；Qwen Code、OpenCode 的“更新数”为平台统计口径（含 bot 条目），不等同于人工投入。

---

## 3. 共同关注的功能方向

### ① 用量/配额计量与可预测性（跨 4 个项目）
- **Codex**：`#9508`（50 评论/👍36）要求周限额重置时间可预测；`#67899` 报告 1 分钟消耗 5 小时配额的 20%；`#68056` 空闲仍消耗配额；`#62938` 反对合并 ChatGPT/Codex 共享限额。
- **Claude Code**：`#116860`（Windows 用量环消失，指向服务端变更）、`#110480`（用量消耗加速）、`#111595`（升级付费链路 400 错误）。
- **OpenCode**：`#70125`（`opencode mini` 成本恒为 $0.00）、`#71071`（撞限无预警）、`#71191`/`#71130`（限流投诉）。
- **Copilot CLI**：v1.0.127-0 修正配额重置时间的时区规则、v1.0.127-2 修正上下文用量估算虚高。

### ② 静默失败与状态谎报（跨 5 个项目）
这是今日最强的跨项目信号——**“看起来正常但实际已损坏”**：
- **Gemini CLI**：`#22323` MAX_TURNS 被报为 `status: "success"`/`GOAL`；`#21409` generalist agent 挂起一小时；PR `#30835` MCP 发现遇不匹配 JSON-RPC ID 静默挂起 10 分钟。
- **Copilot CLI**：`#4773`、`#5069` 工具发现失败被包装成“干净的 0 结果”；`#5366` Entra token 过期后 `mcp.list` 仍显示已连接。
- **OpenCode**：`#52042`、`#71197` 历史图片被拒后会话永久 400 无恢复路径。
- **Pi**：`#10928` `agent_before_settle` 的 `ctx.signal` 为 undefined；`#10317` `sendUserMessage` 返回 void 无法确认消息是否被丢弃。
- **Qwen Code**：`#17832` MCP 仍未连接完成时被误报失败，工具永不送达模型。

### ③ 多智能体/子会话可观测性与隔离（跨 4 个项目）
- **OpenCode** `#59566` 要求 subagent 的 status/messages/context、fork+prompt、cancel 能力；**Gemini CLI** `#22598` 希望 `/chat share` 暴露 subagent 轨迹、`#21968` 报告模型不会自发调用 skills/sub-agents、`#22601` 讨论 subagent 评测；**Codex** `#26130` 报告并行 `spawn_agent` 泄漏兄弟 prompt，与当日 PR `#68111`/`#68109` 修复同源；**Pi** `#8810` 扩展注册的 provider 默认值被忽略。

### ④ MCP / Skills 标准对齐与安全边界（跨 5 个项目）
- **Codex** `#48000` 请求支持 SEP-2640 Skills Extension（`ext-skills`，👍23，本批最高）。
- **Gemini CLI** `#30845` 与 **Copilot CLI** `#5765` **同日提出同一诉求**：浏览器场景应优先调用页面提供的 WebMCP 工具，而非模拟点击。
- **安全类**：Claude Code `#73914` 插件市场刷新加载新可执行代码无二次确认/diff；Qwen Code `#20413` 扩展 MCP `trust: true` 跳过确认、`Agent(...)` deny 规则大小写敏感（已关闭）；Gemini CLI `#30841` 让安全检查尊重 YOLO 模式、`#30711` 凭证强制 HTTPS 并禁止从工作区 `.env` 加载 proxy/TLS。
- **Codex** 当日 PR `#68094`（环境作用域凭据脱敏）、`#68097`（Linux 网络代理生命周期绑定 policy session）。

### ⑤ 长会话的上下文与内存治理（跨 5 个项目）
- **Claude Code** `#111875`：“Since last update” 分类占单会话 466.7k tokens（约 46.7%），归因不清。
- **Qwen Code** `#2128`（OPEN 9 个月后今日关闭）：UI History 无界增长；`#13415` 本地 Qwen3.x 被假定为 1M 上下文导致永不自动压缩。
- **OpenCode** `#71266` 在缓存过期前预做空闲压缩；`#71264` DeepSeek 缓存对齐 + 实时成本遥测。
- **Gemini CLI** PR `#30597` 让旧工具响应折叠幂等 + 批量阈值门控，避免破坏隐式 prompt cache。
- **Copilot CLI** `#5762`：`CLAUDE.md` 导入 `AGENTS.md` 导致规则重复加载。

### ⑥ Windows 平台质量（跨 4 个项目，几乎全线）
Claude Code（`#92276`、`#116860`、`#102351`、`#116869`）、Codex（`#64618` 84 评论、`#49484`、`#68105`、`#63952`、`#46792`）、Copilot CLI（`#5478` Cortex XDR 杀 shell、`#5473` Credential Manager 耗尽、`#4728` 自动更新破坏桌面应用）、Pi（`#9656`、`#9129`、`#13110`、`#13170`、`#7804` PowerShell off PATH）。

### ⑦ 权限持久化与跨组件配置契约（跨 4 个项目）
**OpenCode** `#20066`（“Allow always” 跨会话持久化，👍30 今日最高）；**Qwen Code** `#20662` 按会话 opt-out 自动记忆读写；**Copilot CLI** `#5354`（ACP 未暴露 Fusion 与档位，👍16）、`#5712`（VS Code 信任工作区导致 `.mcp.json` 永不加载）、`#5655`（`server-tool` vs `server/tool` 双格式）；**Codex** `#49484` 桌面端保存的 app approval 被后端与 CLI 双双拒绝。

---

## 4. 差异化定位分析

| 维度 | Claude Code | OpenAI Codex | Gemini CLI | Copilot CLI | OpenCode | Pi | Qwen Code |
|---|---|---|---|---|---|---|---|
| **功能侧重** | 工作流自治工具链（`/code-review`、`/eval-builder` 评估闭环）、插件市场 | Rust 内核多代理运行时（guardianv2、elastic budgeting、MCP 工具目录复用） | Agent 体系与代码库理解（AST 感知调研、browser subagent） | 企业集成与协议兼容（ACP、managedSettings、Headless OAuth 复用） | 多 provider 网关 + 桌面/TUI 双端 | 扩展系统 + 内容载体（Markdown documents、HTML pages）+ pi-durable | 托管执行（Managed Agent）+ Web Shell 工作台 + SDK |
| **目标用户** | 中高级独立开发者、付费订阅者 | Pro/Plus 重度用户、多代理编排尝鲜者 | 深耕 agent 架构的工程团队 | 企业终端、VS Code / ACP 客户端生态 | 多模型混用者、自定义 OpenAI 兼容 provider 用户 | 插件/扩展作者、自建部署（Workers、Nix） | 企业托管执行、办公协同（PR 详情、草稿 PR） |
| **技术路线** | 以“可验证的收益”为卖点：用历史 PR 评估审查规则改动 | 高速 alpha 迭代（24h 内 6 个发布）强化 Rust 内核稳定性与隔离 | 修复“隐性损坏”（终止状态、MCP 超时、产物丢失）为主 | 协议层密集补丁（4 补丁/日）+ 模型可插拔 | 网关规范（`specs/v2/gateway`）+ 成本/缓存可见性 | p4 内部分支并行推进，配置目录迁移（`~/.config/pi/`） | 跨端版本同源发布 + 拆包解耦（`qwen serve` 依赖 197 模块） |
| **发布节奏** | 单版本/日，changelog 明确 | alpha 高频，**无 changelog** | nightly + preview，安全 cherry-pick | 3 补丁 + 1 版本/日 | 今日 0 | 今日 0 | 4 标签同日，SDK 捆绑 CLI 版本 |
| **最独特信号** | 首个把“审查规则有效性”做成自助实验的项目 | 配额系统黑箱化是最尖锐反馈；PR 集中在内核隔离加固 | 终止状态正确性（GOAL 掩盖中断）为主诉求 | 与 ACP/VS Code/`CLAUDE.md` 生态共存的兼容成本最高 | 会话级不可恢复（brick）问题最突出 | 扩展 API 可观测性最强诉求 + 打包分发不一致 | 社区注意力被 CI 噪音占据（759 评论跟踪单） |

---

## 5. 社区热度与成熟度

**按讨论密度排序**：Codex（50 条更新 / 84 评论单条）≈ Qwen Code（CI 工单 759 评论）≈ OpenCode（50 条更新）> Gemini CLI（20 条高频 Issue 高度聚焦单子系统）> Claude Code（10 精选，但 PR 为 0）> Copilot CLI（24 条更新，PR 为 0）> Pi（4 Issue + 3 PR 讨论规模）> DeepSeek TUI（4 Issue + 3 PR，多为 bot）> Kimi Code CLI（无活动）。

**快速迭代阶段**（版本/PR 双高）：
- **OpenAI Codex**：6 个 alpha/24h + 10 个 CLOSED PR，但**无 changelog 与发布说明**，叠加桌面端（`26.1120.x`）/内核（`0.171.0-alpha.13.2`）/CLI（`0.164.0`）三版本错位，可诊断性缺口明显。
- **Qwen Code**：CLI / desktop / SDK / nightly 同日同源发布，PR 侧有最大合并候选 `#20691`（external workspace、hosted execution、交付物）；但社区注意力被 `Main CI failed` 自动工单占据，属于“工程投入高、社区信号信噪比低”。
- **Copilot CLI**：稳（3 补丁/日）但 PR 为 0，变更只能从 Release 条目推断。
- **Gemini CLI**：PR 质量信号最好（安全 cherry-pick、数据完整性修复集中），但 PR 描述中明确抱怨 **14 天生命周期机器人**导致已过审 PR 被自动关闭（`#30552` → `#30841` 取代链）。

**成熟/收敛阶段**：
- **Claude Code**：开始做元评估（`/eval-builder`），同时对 8 条 `stale` Issue 批量归档，说明维护者在收缩存量；回归问题（Remote Control、用量环、自动模式 fail closed）带明确“好版本/坏版本”边界，属可定位的成熟项目特征。
- **Pi**：compaction 相关一批 Issue 当日集中关闭，p4 分片系列稳步推进，属内部分支驱动的稳态开发。
- **OpenCode**：今日无 Release，评审重心在桌面端小修（多条同作者 `usrnk1`），属细节打磨期。
- **DeepSeek TUI**：已建立夜间安全扫描 + 每日/每周健康摘要自动化（`#7806`/`#7807`/`#7738`），社区互动接近 0，处于低活跃维护态；自动化巡检暴露的两个问题是**安全告警 API 不可读 + 缺少 `GITHUB_CODEWHALE_SECURITY_PAT`，因此“Blocked”不能视作零告警**。

---

## 6. 值得关注的趋势信号

**① 配额与计量精度已成为信任基座，而非收费细节。**
Codex 上“84.9% usage 为 Unknown”“空闲盗跑配额”“1 分钟耗尽 20%”三条独立报告，叠加“反对合并 ChatGPT/Codex 共享 token 预算”（`#62938`），说明用户已无法区分“服务容量不足”与“我的配额用完”；在这种情形下，任何 329–359 秒重试延迟都会被解读为故障。**决策参考**：若产品要做配额计量可视化，重心应放在“重置时刻可预测 + 口径可解释”，而非展示更多数字。

**② “静默失败”是当前最大的用户损失来源，值得作为独立质量目标。**
跨 5 个项目出现的同类模式（MAX_TURNS 报成功、MCP 发现挂起 600s、工具发现“0 结果”假阴性、历史图片致会话永久 400、`--resume` 后产物消失）意味着**报错是第二类问题，不报错才是第一类**。**参考实践**：Copilot CLI 社区已明确提出“竞态场景必须显式报错”，Gemini CLI PR `#30835` 把发现超时与执行超时分离并快速失败，是可复用的设计模式。

**③ 多代理/多 executor/多工具集并存时的“状态隔离”是最容易出事的部位。**
Codex 当日三条 PR（凭据脱敏跨块、代理生命周期绑定 policy session、模型不在 catalog 时仍保留 tool search 防上下文耗尽）与 Issue `#26130`（兄弟 prompt 泄漏）、OpenCode `#59566`（子会话不可观测）、Gemini CLI `#24246`（超 128 工具即 400）、Pi `#7738`（并发 compaction 共用 AbortController 崩溃）指向同一结构风险。**决策参考**：工具数量与上下文上限的耦合（128 工具阈值、catalog 未命中即全量下发 schema）会随生态扩张快速恶化，应提前设计工具裁剪策略。

**④ 浏览器自动化正在从“模拟点击”转向“协议化工具调用”。**
Gemini CLI `#30845` 与 Copilot CLI `#5765` **同日**提出优先调用页面提供的 WebMCP 工具；配合 Codex `#48000` 请求 SEP-2640 Skills Extension，说明 MCP 生态的下一跳是“页面/站点主动声明能力”。**对开发者**：现有基于 DOM 与截图的 browser use 实现（Codex `#65672` 全页截图超时、Gemini CLI `#22383` Wayland 启动即失败）属于过渡形态。

**⑤ 安全边界的重心从“提示词注入”移向“供应链与凭证生命周期”。**
Claude Code `#73914`（git 市场插件刷新即加载新可执行代码、hooks 无二次确认/diff）、Qwen Code `#20413`（扩展 `trust: true` 跳过确认、`Agent(...)` deny 规则大小写敏感）、Copilot CLI `#5473`（Windows 凭证堆积耗尽 Credential Manager）+ `#5306`（Entra token 过期状态谎报）+ `#4906`（DCR 客户端名被第三方白名单 403）、Gemini CLI `#30711`（凭证强制 HTTPS + 排除 `.env` proxy 变量）、DeepSeek TUI `#7807`（安全扫描因缺 PAT 而不可判定）。**决策参考**：插件/扩展的默认信任模型、以及“安全扫描不可用”的失败开放/失败关闭语义，需要在产品层明确。

**⑥ 平台质量鸿沟与“好版本/坏版本”边界是升级决策的关键输入。**
今日明确标注回归的项目：Claude Code `#92276`（Desktop 1.44121.4+ vs 1.40609.0）、`#102351`（2.1.299/2.1.300）、Copilot CLI `#5559`（1.0.93-0 起 macOS TLS 1.3）、`#5750`（1.0.124 策略刷新竞态）。**可操作建议**：Windows 工作流近期建议将关键任务在 CLI/移动端做交叉验证（Codex `#64663` 显示同账号移动端正常）；配额敏感用户可暂留稳定模型以规避新模型（GPT-6.3 Astra、DeepSeek V4.1 Flash 1214）的误判与计量异常；Nix/世界分发用户需注意同版本内容差异（Pi `#13048` GPT-6.3 Astra 在 npm 有、Nix flake 缺）。

**⑦ 社区反馈通道本身正在成为瓶颈，需纳入选型考量。**
Claude Code 与 Copilot CLI 今日 PR 均为 0；Qwen Code 评论榜前列几乎全是 bot 自动 CI 工单；Claude Code 单日归档 8 条 `stale` Issue（含功能性缺陷 `#110504`、`#107949`）；Gemini CLI 已过审 PR 因 14 天自动关闭而需重开；OpenCode 限流类反馈多被标记 `pending close` 或直接关闭。**含义**：用户诉求能否闭环，正在取决于“issue 是否落在活跃维护的子系统”而非“痛点是否真实”——选型时应优先查看目标项目的**最近合并队列**而非 issue 榜热度。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截至 2026-12-15）

> 数据说明：本次提供的 PR 排序样本中，全部 20 条 PR 的评论数与 👍 数均为 `undefined`/`0`，因此无法按评论数实际排序。下表按「Issue/PR 编号覆盖范围、更新时间新近度、影响范围」三项代理指标排出热点 PR，并标注其状态。所有 PR 均为 OPEN，未提供合并记录。

## 1. 热门 Skills 排行（关注度最高的 PR）

| 排名 | PR | 功能 | 社区讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [#1298](https://github.com/anthropics/skills/pull/1298) `fix(skill-creator)`（2026-06-10，更新 2026-09-16） | 修复 trigger 评测隔离，并处理 Windows 与运行时失效 | 触发评测误报、漏报；子进程管道 `select()` 在 Windows 上的问题；与 Issue #556（0% 触发率）、#1352（多 worker 交叉匹配 UUID）指向同一根因 | OPEN |
| 2 | [#1742](https://github.com/anthropics/skills/pull/1742) `fix(mcp-builder)`（创建 2026-09-08，更新 2026-10-08） | 适配 `mcp>=2`：导入路径改为 `streamable_http_client`，通过 `create_mcp_http_client` 配置 headers | 上游 SDK 破坏性变更，导致官方 Skill 不可用（关联 #1668） | OPEN |
| 3 | [#2108](https://github.com/anthropics/skills/pull/2108) `docs:`（2026-11-02，更新 11-03） | 在 README 中澄清 document skills 的快照状态与同步关系 | 仓库与 Claude Code 内置版本的「参考/导出关系」不清（引用 #1447、#330） | OPEN |
| 4 | [#525](https://github.com/anthropics/skills/pull/525) `pyxel` skill（创建 2026-03-05，更新 2026-12-13） | 用 Python 开发像素风复古游戏：2D、Pyxel Cube、精灵、tilemap | 创建最早、保持更新最久的社区新增 Skill 之一，面向 `example-skills` 市场插件 | OPEN |
| 5 | [#1681](https://github.com/anthropics/skills/pull/1681) `fix(skill-creator)`（创建 2026-08-27，更新 11-19） | 支持直接执行 `package_skill.py`，并修正用法路径 | 打包脚本无法独立运行（`ModuleNotFoundError: scripts.quick_validate`）；与 #1796 同属打包链路缺陷 | OPEN |
| 6 | [#1997](https://github.com/anthropics/skills/pull/1997) `fix(skill-creator)`（创建 2026-10-10，更新 10-19） | 正确解析 YAML frontmatter 标量 | `parse_skill_md` 手工去引号/拼接续行，导致评测与描述优化收到与 SKILL.md 不一致的元数据 | OPEN |
| 7 | [#2019](https://github.com/anthropics/skills/pull/2019) `fix(xlsx)`（创建 2026-10-14，更新 11-03） | 解析工作表级 defined names 与别名 | `external_links_at_risk` 漏检工作簿级之外的外部引用（关联 #2013） | OPEN |
| 8 | [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing`（创建 2026-10-06，更新 11-01） | 移除 `with_server.py` 中的 `shell=True` | 将未净化的用户/Agent 命令传入系统 shell 存在安全隐患 | OPEN |

补充：同一批次的 [#1975](https://github.com/anthropics/skills/pull/1975)（pptx）、[#1792](https://github.com/anthropics/skills/pull/1792)（docx）、[#1730](https://github.com/anthropics/skills/pull/1730)（academy-guide 链接失效，更新至 12-02）也属于「官方 Skill 健壮性与文档准确性」修复流。

## 2. 社区需求趋势（来自 Issues）

- **信任边界与安全治理（最热）**：Issue [#492](https://github.com/anthropics/skills/issues/492)（46 条评论）指出，社区 Skill 以 `anthropic/` 命名空间分发，冒充官方 Skill，造成权限提升面。这是全仓库讨论量第一的议题。
- **企业内协作与分发**：Issue [#228](https://github.com/anthropics/skills/issues/228)（17 条评论、👍8）要求支持组织内 Skill 共享库，替代「下载 .skill → Slack 传文件 → 手动上传」的流程。
- **评测可信度**：Issue [#556](https://github.com/anthropics/skills/issues/556)（13 条评论，`claude -p` 触发率 0%）、[#1352](https://github.com/anthropics/skills/issues/1352)（6 条评论，`--num-workers > 1` 时出现系统性假阴性）。社区把「Skill 能否被可靠触发」视为首要质量门槛，与上表 #1298 直接对应。
- **上下文与 Token 预算**：Issue [#1487](https://github.com/anthropics/skills/issues/1487)（`claude-api` 单次调用注入约 156k token）、[#2064](https://github.com/anthropics/skills/issues/2064)（description 只说明「做什么」而不说明「何时用」）、[#202](https://github.com/anthropics/skills/issues/202)（skill-creator 更像文档而非可执行指令）。核心诉求是让 Skill 更省上下文、更易触发。
- **长会话记忆与质量闸门**：Issue [#1329](https://github.com/anthropics/skills/issues/1329) 提出 `compact-memory`（符号化压缩 Agent 状态）；[#1385](https://github.com/anthropics/skills/issues/1385) 提出三阶段「推理质量闸门」流水线（预校准 → 对抗评审 → 交付验证）；[#412](https://github.com/anthropics/skills/issues/412)（已关闭）提出 `agent-governance` 安全模式。方向均为「Agent 自检/记忆/治理」，属于工作流与代码审查类的新兴提案。
- **平台侧缺口（非 Skill 内容）**：Issue [#1143](https://github.com/anthropics/skills/issues/1143)（👍22，本样本最高点赞）要求修改账号邮箱以防工作区数据丢失；[#62](https://github.com/anthropics/skills/issues/62) 与 [#189](https://github.com/anthropics/skills/issues/189) 反映 Skill 可见性丢失与插件重复安装（`document-skills` / `example-skills` 内容重叠）。
- **跨平台兼容**：Issue [#1120](https://github.com/anthropics/skills/issues/1120)（xlsx 在 Windows 上因无保护的 `socket.AF_UNIX` 崩溃）表明 Windows 是当前补丁集中的薄弱环节，与 #1298、#1681 形成一致信号。

趋势小结：需求重心已从「新增 Skill」转向「**可靠性、安全性与跨平台可用性**」，新增 Skill 提案（Pyxel 游戏、Notion 规格转实现、Markdown 转视频、SCNet HPC、合约审计）虽多，但讨论热度显著低于基础设施类议题。

## 3. 高潜力待合并 Skills

以下 PR 均未合并、无冲突迹象描述，且对应已存在的 Issue/缺陷，落地可能性较高（按可快速合并程度排序）：

- [#1980](https://github.com/anthropics/skills/pull/1980) `webapp-testing` 移除 `shell=True`：安全修复，改动面小。
- [#1975](https://github.com/anthropics/skills/pull/1975) `pptx` 拒绝 `--cols < 1`（Fixes #1809，更新 12-12）：参数校验前置。
- [#1976](https://github.com/anthropics/skills/pull/1976) `webapp-testing` 修正 textarea/select 元素识别（Fixes #1891）；[#1977](https://github.com/anthropics/skills/pull/1977) `algorithmic-art` 修复 `wrapAround()` 取模（Fixes #1897）。这两个 PR 由同一作者批量提交，均为小范围修正。
- [#1792](https://github.com/anthropics/skills/pull/1792) `docx`：将 LibreOffice 超时改为报错，并校验输出确实不再含 `w:ins`/`w:del`（更新 11-01）。
- [#1796](https://github.com/anthropics/skills/pull/1796) `skill-creator`：打包时排除自身输出归档（更新 12-12）。
- [#2019](https://github.com/anthropics/skills/pull/2019) `xlsx`：修复外部引用漏检（Fixes #2013）。
- [#1730](https://github.com/anthropics/skills/pull/1730) `academy-guide`：替换 2 个硬 404 文档链接（更新 12-02）。
- 完整的 Skill 打包链路修复可关注 [#1681](https://github.com/anthropics/skills/pull/1681) 与 [#1997](https://github.com/anthropics/skills/pull/1997)；#1298 解决的是被最多 Issue 交叉验证的评测缺陷，但改动面最大。

新增型候选（非缺陷修复，需维护者评审决定是否纳入官方集合）：[#525](https://github.com/anthropics/skills/pull/525) pyxel、[#1245](https://github.com/anthropics/skills/pull/1245) notion-spec-to-implementation / quantitative-resume-auditor、[#514](https://github.com/anthropics/skills/pull/514) document-typography、[#1703](https://github.com/anthropics/skills/pull/1703) md2video-audio、[#1615](https://github.com/anthropics/skills/pull/1615) scnet-hpc、[#1771](https://github.com/anthropics/skills/pull/1771) proofcore-contract-auditor。

## 4. Skills 生态洞察

**一句话总结**：社区当前最集中的诉求不是「更多 Skill」，而是让既有 Skill 变得**可信任、可被可靠触发、不吃爆上下文且跨平台可用**；因此 #492（命名空间冒充）与 #556/#1352（触发率失效）成为生态的两大焦点，PR 队列也高度集中于对官方 document/skill-creator/webapp-testing Skills 的健壮性与安全补丁，而非新 Skill 的功能扩张。

---

# Claude Code 社区动态日报 · 2026-12-15

> 数据来源：github.com/anthropics/claude-code（过去 24 小时）

## 1. 今日速览

今日发布 v2.1.347，核心是新增 `/eval-builder`（付费方案 beta），用历史 PR 验证 `/code-review` 与 `REVIEW.md` 调整的实际效果，并针对自动模式拦截补充了手动放行提示。社区侧，**Windows 平台回归问题**集中（桌面端用量环消失、自动模式在 Edit/Write 上 fail closed），以及**插件市场更新信任模型**的安全议题延续热度。

## 2. 版本发布

**v2.1.347**
- 新增 `/eval-builder`（付费 Claude 方案下的 beta）：可在你过去的 pull request 上测试 `/code-review`，验证改动 `REVIEW.md` 是否带来收益。
- 新增"允许被自动模式拦截的操作"的提示：当 Claude 因缺少该许可而停止时会展示；在终端中执行命令可按下 `ctrl+x` 触发（原文在此处截断，完整按键序列未在数据中给出）。

## 3. 社区热点 Issues（10 条精选）

| # | Issue | 状态 | 关注度 | 为何值得看 |
|---|---|---|---|---|
| 1 | [#28174](https://github.com/anthropics/claude-code/issues/28174) Bash 权限提示中出现错误的 "ANSI-C quoting" 理由（macOS / Bedrock） | CLOSED | 23 评论 | 评论数最高；权限提示文案误导性属于信任基础问题，已关闭 |
| 2 | [#68262](https://github.com/anthropics/claude-code/issues/68262) Claude.ai Project 支持子文件夹 / 嵌套组织 | OPEN | 22 评论 · 👍48 | 全表点赞最高，跨 web/桌面/移动端；标记 invalid 但仍有大量用户跟进 |
| 3 | [#92276](https://github.com/anthropics/claude-code/issues/92276) Desktop 1.44121.4+ 不再为计划任务会话自动启用 Remote Control（1.40609.0 回归） | OPEN | 22 评论 · 👍20 | 带 has repro 的 Windows 回归，影响定时任务自动化链路 |
| 4 | [#111595](https://github.com/anthropics/claude-code/issues/111595) Max → Ultra 升级被拒：`upgrade_to_max` 返回 400 `purchase_not_allowed` | CLOSED | 18 评论 · 👍8 | 计费阻塞已关闭，仍值得关注付费链路稳定性 |
| 5 | [#87954](https://github.com/anthropics/claude-code/issues/87954) 跨会话对话通道：让两个用户的 Claude Code 会话互相通信 | OPEN | 16 评论 · 👍6 | 作者的 12 月更新把诉求收敛到一处；多智能体协作方向的高关注提案 |
| 6 | [#116860](https://github.com/anthropics/claude-code/issues/116860) Windows 桌面端模型选择器旁的用量环自 12/13 web 更新后消失 | OPEN | 10 评论 · 👍3 | 12/13 新提、两天内 10 条评论；报告称未更新客户端即消失，指向服务端变更 |
| 7 | [#102351](https://github.com/anthropics/claude-code/issues/102351) Windows 自动模式在工作目录内 Edit/Write 上 fail closed | OPEN | 7 评论 · 👍4 | 2.1.299/2.1.300 回归，分类器"无结论"即拒绝，直接卡住日常编辑流 |
| 8 | [#73914](https://github.com/anthropics/claude-code/issues/73914) 插件市场更新会在初始安装信任下加载新拉取的可执行代码，无二次确认或 diff | OPEN | 7 评论 | 安全议题：hooks 等可执行原语随市场刷新生效，供应链信任缺口 |
| 9 | [#103959](https://github.com/anthropics/claude-code/issues/103959) 停靠在终端右侧的插件面板无法加宽超过终端 45% | OPEN | 3 评论 · 👍4 | Linux TUI 回归，插件开发者布局受限 |
| 10 | [#111875](https://github.com/anthropics/claude-code/issues/111875) Desktop Context 卡片需解释 "Since last update" 分类 | OPEN | 3 评论 · 👍1 | 该分类在某会话占 466.7k tokens（约 46.7%），上下文膨胀归因不清 |

**其他值得留意的信号：**
- [#116869](https://github.com/anthropics/claude-code/issues/116869)（Windows 桌面端功能请求，12/13 创建，👍6，标题/正文在数据中为空）——低评论高点赞，说明该条目引发共鸣但描述缺失。
- 多条 `stale` Issue 于今日被关闭或仍挂着（[#109495](https://github.com/anthropics/claude-code/issues/109495) 会话级记忆、[#107949](https://github.com/anthropics/claude-code/issues/107949) `/advisor` 不可用、[#95867](https://github.com/anthropics/claude-code/issues/95867) 内置浏览器面板状态持久化、[#110480](https://github.com/anthropics/claude-code/issues/110480) 名额用量消耗加速、[#110509](https://github.com/anthropics/claude-code/issues/110509) SessionEnd 原因细分、[#110508](https://github.com/anthropics/claude-code/issues/110508) 提示输入框顶部锚定、[#110506](https://github.com/anthropics/claude-code/issues/110506) GitHub 集成、[#110504](https://github.com/anthropics/claude-code/issues/110504) Remote Control 空闲 60 分钟后线程不再重派发），反映**自动化清理动作正在进行**，老请求被批量归档。

## 4. 重要 PR 进展

过去 24 小时**无任何 Pull Request 更新**（数据源共 0 条）。本期社区动态完全由 Releases 与 Issue 讨论驱动。

## 5. 功能需求趋势

从本期所有 Issue 的标签与内容看，社区关注方向集中在：

1. **桌面端（area:desktop）体验一致性**：用量可视化（#116860）、Context 分类说明（#111875）、内置浏览器会话持久化（#95867）、会话结束原因细分（#110509）、Project 嵌套组织（#68262）。桌面端是本期问题密度最高的区域。
2. **权限与自动模式可靠性**：自动模式在 Windows 上对 Edit/Write fail closed（#102351）、权限提示理由文案错误（#28174）。这类问题频次高且直接阻断工作流，与 v2.1.347 新增的"手动放行被拦截操作"提示属同一主题。
3. **插件生态与安全模型**：市场插件更新无二次确认/diff（#73914）、插件面板宽度限制（#103959）、把桌面端文本选择菜单暴露为 `ui.render` 组件以支持 Mods（#101312）——插件既是能力扩展点也是信任边界。
4. **多智能体 / 跨会话协作**：跨用户会话通信通道（#87954）是本期最明确的架构级需求提案。
5. **成本与用量管理**：名额用量消耗速度异常（#110480，已关闭）、升级付费链路 400 错误（#111595，已关闭）、用量环消失（#116860，开放）——计费/额度相关反馈在本期反复出现。
6. **代码审查与评测工具链**：v2.1.347 的 `/eval-builder` 说明团队正在把 `/code-review` 的有效性验证做成可自助实验的入口，与长期存在的 `/advisor` 可用性反馈（#107949）形成呼应。

## 6. 开发者关注点

- **Windows 是本期最大痛点来源**：排行榜 10 条中 4 条带 `platform:windows`，涉及回归（#92276、#116860、#102351）与桌面端功能请求（#116869）。多个回归均标注了明确的"好版本/坏版本"边界，便于定位。
- **回归（regression）标签高频出现**：桌面端 Remote Control、用量环、自动模式分类器三处都是"曾经正常、某版本后失效"，开发者对升级边界敏感。
- **fail closed 的行为争议**：自动模式在分类器无结论时直接拒绝写入（#102351），与 v2.1.347 新增的"手动放行提示"是同一矛盾的正面回应，值得观察后续是否默认化。
- **安全信任边界要求提升**：对从 git 市场拉取的插件可执行代码（hooks 等），用户明确要求刷新后二次同意或展示 diff（#73914）。
- **上下文可见性需求**：#111875 中 "Since last update" 竟占近半上下文窗口，开发者需要能解释并控制上下文来源。
- **长周期请求的 stale 处理引发存量积压**：`/advisor` 不可用、会话级记忆加载、Remote Control 空闲线程不重派发等在今日集中关闭/标记 stale，其中部分属于功能性缺陷（尤其 #110504 的 CLI Remote Control 场景），开发者可能需要在关闭后重新提交。
- **无 PR 反馈通道**：本期 PR 为 0，社区改进只能通过 Issue 与 Release 说明表达，涉及明确代码变更诉求（如 #101312 的 `ui.render` 组件接口、#73914 的插件更新确认流程）需关注后续是否有对应实现。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-15）

---

## 1. 今日速览

今天 Codex 仓库的节奏呈现“版本快速迭代 + 社区额度问题高烧”的双轨态势：24 小时内合并了 6 个 rust 系列 alpha 发布（0.178.x 与 0.179.x 线并行推进），同时 50 条 Issue 被更新，其中**配额/限流类问题几乎占据全部讨论热度榜前列**——从 Plus 用户反复遭遇 “Selected model is at capacity” 到 GPT-6.3 Astra 上线后 5 小时配额 1 分钟耗尽 20%。PR 侧则集中在 Rust 内核的稳定性修补：MCP 工具目录复用、凭据脱敏、Linux 网络代理生命周期与 subagent 媒体路径解析，均为运行时可靠性与安全性加固。

---

## 2. 版本发布

过去 24 小时共发布 6 个 alpha 版本，均无详细变更说明（Release note 仅重复版本号），从版本号序列可推断为两条线并行推进：

| 版本 | 说明 |
|---|---|
| [rust-v0.179.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.3) | 0.179.0 线第 3 个 alpha |
| [rust-v0.179.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.2) | 0.179.0 线第 2 个 alpha |
| [rust-v0.178.0-alpha.7](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.7) | 0.178.0 线第 7 个 alpha |
| [rust-v0.178.0-alpha.6](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.6) | 0.178.0 线第 6 个 alpha |
| [rust-v0.178.0-alpha.5.2](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.2) | 5.x 补丁迭代 |
| [rust-v0.178.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5.1) | 5.x 补丁迭代 |

**观察**：0.178.0 线在 alpha.5 之后出现 `.5.1`/`.5.2` 的二次补丁号，说明 0.178 分支存在需要紧急修复的问题；同时 0.179.0 已在 alpha.2/alpha.3 上启动，主线节奏未受影响。由于缺少变更日志，用户实际唯一的验证途径是社区 Issue 反馈。

---

## 3. 社区热点 Issues（10 条）

### ① [#64618](https://github.com/openai/codex/issues/64618) Windows Desktop 反复容量错误 + 服务端指示 329–359 秒重试延迟（84 评论）
**关注度最高**。用户持 ChatGPT Plus 配额，却在 Windows 11 + Codex Desktop `26.1120.50957` 上通过原生 HTTP/SSE 可稳定复现 “capacity errors” 与长达 5–6 分钟的重试指令。84 条评论且仍在增长，说明这不是个案而是可复现的环境级问题。**重要性**：涉及配额可用性与服务端退避策略的交叉，直接阻断桌面端可用性。

### ② [#9508](https://github.com/openai/codex/issues/9508) 每周限额重置需要确定性（50 评论 / 👍36）
Pro 用户提出的老 Issue（2026-01 创建），至今仍在更新且点赞数最高。核心诉求是**限额重置时间点不可预测**。**重要性**：这是唯一一个长期被持续顶起的产品契约类需求，对重度用户的工作流排期影响显著。

### ③ [#49484](https://github.com/openai/codex/issues/49484) Windows Desktop 保存的 app approval 被后端与 CLI 双双拒绝（22 评论）
Computer Use 的持久化应用授权写入用户配置表后，被官方后端和独立 CLI 判定为“未识别配置”，删除配置表后后端恢复正常。**重要性**：桌面端与 CLI 共享配置却解析不一致，属于跨组件契约缺陷，会导致授权决策丢失。

### ④ [#62938](https://github.com/openai/codex/issues/62938) 反对 12 月合并 ChatGPT/Codex 共享限额（16 评论 / 👍6）
PayPal…不，是 Pro 订阅者发起的**客户影响独立 Issue**，直指 OpenAI 计划将 ChatGPT 与 Codex 用量合并为单一 token 预算。**重要性**：这是社区最担忧的一条产品方向——合并额度意味着代码任务与大模型聊天互相挤占配额。

### ⑤ [#50605](https://github.com/openai/codex/issues/50605) GPT-6 Sol / 6.1 Sol / 6 Astra 误报 `invalid_prompt`，GPT-5.6 Sol 正常（16 评论）
模型相关性缺陷：同一提示词在新模型上触发误判，旧模型可以正常工作。**重要性**：新模型上线的行为回归，直接影响模型选型可信度。

### ⑥ [#46792](https://github.com/openai/codex/issues/46792) Windows Desktop 在 ChatGPT Projects 内新建对话缺少 Live Voice Chat 按钮（12 评论 / 👍12）
点赞数排名前列的功能缺失 Issue。在 ChatGPT 桌面应用的 Projects 会话中，Live Voice Chat 入口不显示。**重要性**：桌面端壳与 ChatGPT 宿主功能未对齐，属平台集成缺口。

### ⑦ [#63952](https://github.com/openai/codex/issues/63952) Gmail connector 在限定范围搜索中返回缺失/零值 received 时间戳（12 评论）
`gmail.search_emails` / `batch_read_emails` 在 bounded search 下时间戳异常，导致“最新消息校验”流程不可靠。**重要性**：工具调用的数据正确性问题，会影响一切依赖邮件时间排序的自动化。

### ⑧ [#68105](https://github.com/openai/codex/issues/68105) GPT-6.3 Astra 上 Windows Desktop 持续 “Selected model is at capacity” / “Server busy”（7 评论，当日新建）
与 #64618 同源但绑定新模型，2026-12-15 当日创建并已有 7 条评论。**重要性**：与 #67899 形成联动，指向 GPT-6.3 Astra 上线初期的容量与配额双重问题。

### ⑨ [#67899](https://github.com/openai/codex/issues/67899) GPT-6.3 Astra High 推量回归：1 分钟消耗 5 小时配额的 20%（5 评论）
Plus 用户在 macOS 上报告配额消耗速度异常。**重要性**：与 #68056 “空闲时仍消耗配额”相互印证，配额计量精度已成为当前最紧迫的可信度问题。

### ⑩ [#48000](https://github.com/openai/codex/issues/48000) 支持 SEP-2640 Skills Extension（6 评论 / 👍23）
**点赞数最高**的功能请求。要求 CLI 支持 Model Context Protocol 的 Skills 扩展规范（`ext-skills`）。**重要性**：MCP 生态标准对齐，是与 `#54817`（Linux Computer Use）并列的长期架构需求。

> 其余值得留意：`#65672`（Windows Chrome 扩展全页截图超时）、`#45346`/`#51945`（1688.com 被 site-safety 策略拦截且无恢复入口）、`#53870`（CLI app-server 缺失内置 image_gen）、`#35698`（桌面端跨项目共享未发送草稿）、`#26130`（并行 spawn_agent 子代理错收兄弟 prompt）。

---

## 4. 重要 PR 进展（10 个，截至发稿均为 CLOSED）

> 注：以下 PR 均为 `copyberry[bot]` 提交并于当日更新/关闭，摘要来自 PR 描述，反映当日合并到内核的改动面。

### ① [#68167](https://github.com/openai/codex/pull/68167) 布尔覆盖时保留嵌套 `guardianv2` 设置
将 `guardianv2` 视为结构化 feature，布尔覆盖只更新 `enabled` 而不丢弃 `async_elastic_budgeting` 等选项。**价值**：修复特性开关导致配置静默丢失。

### ② [#68111](https://github.com/openai/codex/pull/68111) 通过发送方 executor 读取 subagent 媒体附件
`spawn_agent` / `send_input` 中的相对图片、音频路径指向发送方工作区，此前在 host 上解析会出错。**价值**：跨 executor 场景下多代理协作的正确性修复。

### ③ [#68109](https://github.com/openai/codex/pull/68109) 远程 Guardian checkpoint 先入队再下发评审决策
等待完整远程 flush 会拖慢父代理下一步动作；Guardian fork 读取评审者的实时历史，因此可在远程回写仍未完成时先使用决策。**价值**：降低多代理审批延迟。

### ④ [#68098](https://github.com/openai/codex/pull/68098) 跨轮次复用 MCP 工具目录且不保留 live binding
此前 runtime 只持有 MCP binding 的弱引用，最后一个调用方释放后下一轮需重建模型专属工具描述。**价值**：MCP 场景的每轮延迟与 token 开销优化。

### ⑤ [#68097](https://github.com/openai/codex/pull/68097) Linux 网络代理生命周期绑定到 policy session
此前代理仅对 review 请求咨询 controller，controller 断开后仍继续放行静态允许的流量。**价值**：安全边界修复，避免代理成为策略漂移后的持久通道。

### ⑥ [#68094](https://github.com/openai/codex/pull/68094) 为上下文文本增加环境作用域凭据脱敏
凭据可跨相邻文本块，同一值可能有多个指向不同目标的占位符，脱敏需考虑块边界。**价值**：凭据泄露面收敛。

### ⑦ [#68091](https://github.com/openai/codex/pull/68091) Mermaid 流程图节点接受十六进制颜色样式
单个节点颜色声明曾导致整个本可渲染的流程图失败（尽管终端主题会提供配色）。**价值**：TUI 渲染容错。

### ⑧ [#68087](https://github.com/openai/codex/pull/68087) 模型目录未命中时仍保留 tool search 能力
模型不在 catalog 时，Codex 会前置发送全部工具 schema；工具一多，即便压缩上下文后仍可能耗尽窗口。**价值**：长工具集场景的上下文保护。

### ⑨ [#68082](https://github.com/openai/codex/pull/68082) macOS TUI 侧边栏支持打开本地文件并在 Finder 中定位
终端无法显示图片或侧边栏无法解码文件时的逃生路径。**价值**：改善 TUI 可观察性体验。

### ⑩ [#68071](https://github.com/openai/codex/pull/68071) 减少子进程采集 Git 元数据
`collect_git_info` 原本在查 commit/branch/origin 前先做独立仓库检查；改为单次 `git rev-parse` 解析 commit 与 branch，并与 origin 并行。**价值**：启动/采集路径的延迟优化。

> 其他小改动：`#68079`（命令执行分析记录 launch 环境以归属 provisioned executor）、`#68072`（TUI 提示中将本地插件提及编码为链接，避免同名标签绑定错位）、`#68119`（Esc 离开 resume picker 时保留 `--approve-for-me`）、`#68162`（DA1 鼠标报告测试改用 bracketed paste 发送 `/quit` 消除竞态）、`#68147`（skill catalog 指标按 discovery 版本打标，使三条发现路径可比较）。

---

## 5. 功能需求趋势

从本轮 Issue 全量标签与内容（含 50 条更新中的标签分布）可提炼五个主线：

1. **配额与限流治理（rate-limits）成为绝对主导**
   `#9508`、`#62938`、`#67899`、`#68056`、`#64663`（听写转写限额）、`#64618`/`#68105`（容量错误 + 长退避）密集出现。需求形态已从“多给额度”转向两个更具体的方向：**限额重置时间可预测**、**用量计量准确可解释**（84.9% “Unknown” usage、空闲盗跑配额）。

2. **Windows 平台质量鸿沟**
   20 条热点 Issue 中 Windows 相关超过 10 条（`#64618`、`#49484`、`#63952`、`#46792`、`#65672`、`#68105`、`#51926`、`#51945`、`#64663`、`#68056`）。主题涵盖 MSIX manifest 仅声明 `en-US` 导致 zh-CN 界面无法启用、桌面端与 CLI 配置解析不一致、Chrome 扩展截图超时。**Windows 桌面端是当前缺陷密度最高的客户端。**

3. **Browser Use / 站点安全策略需要可恢复路径**
   `#45346`、`#51945` 均指向 1688.com 被 `site_safety` 拦截且**无权限提升或恢复提示**；`#65672` 为全页截图超时。社区要求的是策略命中后的可操作出口，而非静默阻断。

4. **Computer Use 跨平台与跨组件一致性**
   `#54817` 请求 Linux 原生 Computer Use（Wayland + X11）；`#49484` 暴露审批持久化在桌面端与 CLI 之间不一致。方向是**统一授权模型 + 补齐 Linux 支持**。

5. **MCP / Skills 标准与扩展能力**
   `#48000`（SEP-2640 Skills Extension，👍23，本批次最高）代表社区希望 Codex 主动对齐 MCP 扩展规范；`#53870`（CLI app-server 缺失内置 `image_gen`）反映工具应在所有入口一致暴露。

6. **多代理（subagent）正确性**
   `#26130` 报告并行 `spawn_agent` 子代理在 `fork_turns: none` 时仍收到兄弟 prompt envelope——隔离性缺陷，与今日 PR `#68111`、`#68109` 的修复方向一致。

---

## 6. 开发者关注点

**痛点一：配额系统的黑箱化已损害信任。** 多个相互独立的报告（`#9508` Pro 每周限额、`#67899` 20%/分钟、`#68056` 空闲消耗、`#62938` 反对合并 ChatGPT/Codex 预算）共同指向同一结构性问题：限额规则对用户不可见、不可预测。当用户无法区分“服务容量不足”与“我的配额用完了”，任何 329–359 秒的重试延迟都会被解读为故障。**合并共享 token 预算是当前社区最敏感的路线变更**，建议给出明确的重置时刻与计量口径。

**痛点二：桌面端壳与内核版本不同步。** 报告中反复出现桌面 App 版本（`26.1120.x`）与内嵌 Codex core（`0.171.0-alpha.13.2`）、独立 CLI（`0.164.0`）三者版本错位。今日又有 6 个 alpha 发布而 Release note 为空，用户无法判断某个 bug 是否已被修复——**这是“无变更日志的快速 alpha 迭代”与“桌面端滞后分发”叠加造成的可诊断性缺口**。

**痛点三：跨组件配置契约不一致。** `#49484`（桌面端保存、CLI 拒绝）、`#51926`（manifest 与 locale 配置冲突）、`#35698`（跨项目共享草稿）、`#68105`（Plus 配额与容量报错混淆）都属于“同一份用户意图在不同组件被不同解读”。这类问题单点修复成本低，但出现频率高。

**痛点四：截断与隔离的边界仍需加固。** 今日 PR 侧的三项工作（`#68094` 环境作用域凭据脱敏、`#68097` 代理生命周期绑定 policy session、`#68087` 保留 tool search 防上下文耗尽）与 Issue `#26130`（subagent prompt 泄漏给兄弟）是同一主题的两面：**多代理、多 executor、多工具集同时存在时，状态隔离与资源上限是最容易出事的部位**。相关 PR 的成熟度值得跟踪。

**给使用者的建议**：若当前处于 Windows + 桌面端工作流，建议暂时将关键任务切到 CLI 或 mobile 做交叉验证（`#64663` 显示同账号在移动端正常）；在 GPT-6.3 Astra 上线稳定前，配额敏感用户可继续使用 GPT-5.6 Sol 类已稳定模型以规避新模型的误判与计量异常。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-15

## 今日速览

今天 Gemini CLI 发布夜间版 v0.75.0-nightly 与预览版 v0.74.0-preview.1；其中预览版属于安全修复的 cherry-pick。社区讨论高度集中在 **agent 与 subagent 的运行稳定性**上：既包括 MAX_TURNS 被误报为成功、generalist agent 挂起，也存在超过 128 个工具时返回 400 错误等问题。同时，多个修复“状态共用/序列化丢数据”与“resume 删除会话产物”类隐性数据丢失问题的 PR 陆续出现。

## 版本发布

**v0.75.0-nightly.20261215.ga637190d5**（夜间版）
- `fix(core)`：`list_background_processes` 现在会显示退出码或信号中的一项（PR [#30802](https://github.com/google-gemini/gemini-cli/pull/30802)，@luisfelipe-alt）
- `fix(core)`：对命令安全性检查中的 base64 选项和路径进行校验（PR [#30802](https://github.com/google-gemini/gemini-cli/pull/30802)，@jvargassanchez-dot；摘要截断）

**v0.74.0-preview.1**（预览补丁版）
- 由机器人将 commit `35ffa2f` cherry-pick 到 `v0.74.0-preview.0` 分支（[PR #30836](https://github.com/google-gemini/gemini-cli/pull/30836)，@gemini-cli-robot），对应变更来自 [PR #30711](https://github.com/google-gemini/gemini-cli/pull/30711)：`GoogleCredentialProvider` 强制要求 HTTPS，并禁止从工作区 `.env` 加载 proxy/TLS 环境变量。

## 社区热点 Issues

按重要性与讨论热度挑选：

1. **[#22323](https://github.com/google-gemini/gemini-cli/issues/22323)** [P1/agent/bug] `codebase_investigator` 子 agent 在达到 MAX_TURNS 后仍报告 `status: "success"`、`Termination Reason: "GOAL"`，**中断被掩盖成目标达成**。14 条评论、最新更新，这是“已维护”、需重新测试的高优先级信号之一。
2. **[#21409](https://github.com/google-gemini/gemini-cli/issues/21409)** [P1/agent/bug] generalist agent 无限挂起，简单操作（如创建目录）也能卡住长达一小时。8 条评论、8 个 👍（本批最高），社区共鸣最强。
3. **[#21983](https://github.com/google-gemini/gemini-cli/issues/21983)** [P1/browser] 在 Wayland 下 browser subagent 启动即失败。Linux 桌面用户阻塞项。
4. **[#22186](https://github.com/google-gemini/gemini-cli/issues/22186)** [P1/agent/bug] `get-shit-done` 输出钩子在输出收尾阶段导致 CLI 崩溃。P1 且影响交互体验。
5. **[#21968](https://github.com/google-gemini/gemini-cli/issues/21968)** [P2] Gemini **不会主动使用 skills 与 sub-agents**，只有显式指令才触发。这直接关系到 subagent 架构的实际收益。
6. **[#22267](https://github.com/google-gemini/gemini-cli/issues/22267)** [P2] Browser Agent 完全忽略 `settings.json` 覆盖项（如 `maxTurns`），配置层与 agent 注册表脱节。
7. **[#24246](https://github.com/google-gemini/gemini-cli/issues/24246)** [P2] 可用工具超过 128 个时触发 400 错误，期望 agent 更聪明地裁剪工具范围。工具生态扩张下的可扩展性短板。
8. **[#22672](https://github.com/google-gemini/gemini-cli/issues/22672)** [P2] agent 应抑制破坏性行为：复杂 git 操作中会误用 `git reset` / `--force`。这是安全与可用性交叉议题。
9. **[#22745](https://github.com/google-gemini/gemini-cli/issues/22745)** [P2/EPIC] 评估 **AST 感知**的文件读取、搜索与代码库映射能否减少工具调用轮次；配套 [#22746](https://github.com/google-gemini/gemini-cli/issues/22746) 建议以 tilth 或 glyph 为起点。
10. **[#30845](https://github.com/google-gemini/gemini-cli/issues/30845)** [新提交] 建议在浏览器中优先调用页面提供的 **WebMCP 工具**，而非模拟点击，这是当天新提的浏览器自动化方向。

其他值得留意的趋势类 issue：[#19873](https://github.com/google-gemini/gemini-cli/issues/19873) 借助零依赖 OS 沙箱发挥模型 bash 亲和性，[#22601](https://github.com/google-gemini/gemini-cli/issues/22601) 讨论 subagent 评测策略，[#22598](https://github.com/google-gemini/gemini-cli/issues/22598) 希望用 `/chat share` 暴露 subagent 轨迹，[#23571](https://github.com/google-gemini/gemini-cli/issues/23571) 反映模型会在随机目录下创建临时脚本。

## 重要 PR 进展

1. **[#30841](https://github.com/google-gemini/gemini-cli/pull/30841)** [OPEN/security] 在污点与构建文件检查中尊重当前启用的 YOLO 模式；该 PR 取代了因 14 天生命周期被自动关闭的 [#30552](https://github.com/google-gemini/gemini-cli/pull/30552)（同样取代 #30268）。
2. **[#30844](https://github.com/google-gemini/gemini-cli/pull/30844)** [P2/enterprise] 修复 OpenTelemetry 在直方图各点间复用数组时，遥测 JSON 中后续时间戳与桶边界被写成 `"[Circular]"` 的问题。今日新开。
3. **[#30840](https://github.com/google-gemini/gemini-cli/pull/30840)** `gemini --resume` 会删除被恢复会话的 plans、task tracker、tool outputs 与 activity log，这是恢复后**产物静默丢失**的数据完整性修复。
4. **[#30839](https://github.com/google-gemini/gemini-cli/pull/30839)** `write_file` 记录实际写入的换行符，修复 `/rewind` 无法回退 CRLF 文件的问题（此前报 `Smart revert … failed`）。
5. **[#30597](https://github.com/google-gemini/gemini-cli/pull/30597)** 让旧工具响应折叠逻辑变为 **幂等 + 批量阈值门控**，避免长会话中隐式 prompt cache 被破坏。
6. **[#30835](https://github.com/google-gemini/gemini-cli/pull/30835)** [P1/agent] MCP 工具发现遇到不匹配的 JSON-RPC 响应 ID 时会**静默挂起 10 分钟**；该 PR 将发现超时与工具执行超时分离并快速失败。
7. **[#30554](https://github.com/google-gemini/gemini-cli/pull/30554)** [已关闭] 保留 MCP 2025-06-18 的 `structuredContent` 载荷，避免 `content` 省略时报错或丢数据。
8. **[#30551](https://github.com/google-gemini/gemini-cli/pull/30551)** [已关闭] 修复 `safeJsonStringify` 全局 `WeakSet` 不回退导致共享非循环引用被误判为循环引用（关联 #29406）。
9. **[#30550](https://github.com/google-gemini/gemini-cli/pull/30550)** [已关闭] 为嵌入文本资源保留 `uri` / `mimeType` 来源信息，补充来源可视化头。
10. **[#30711](https://github.com/google-gemini/gemini-cli/pull/30711)** [已合并至预览] 凭证提供者强制 HTTPS，并对端点 URL 做协议与主机白名单校验，同时排除工作区 `.env` 中的 proxy/TLS 变量。

## 功能需求趋势

- **Subagent / Agent 体系是绝对主线**：今日 20 条高频 Issue 中绝大多数带 `area/agent` 标签，围绕终止状态正确性、挂起恢复、子 agent 主动调用、配置生效、轨迹可观测（`/chat share`）、评测基线（#22601）以及“本地 Subagent Sprint 1”里程碑（[#20195](https://github.com/google-gemini/gemini-cli/issues/20195)）形成了完整需求簇。
- **代码库理解能力升级**：AST 感知的读取、搜索和映射（#22745、#22746）被视为减少多轮工具调用的手段，并与 `codebase_investigator` 改造（[#18282](https://github.com/google-gemini/gemini-cli/issues/18282)）结合。
- **浏览器与 MCP 生态深化**：WebMCP 工具优先调用（#30845）、browser agent 会话接管与锁恢复（[#22232](https://github.com/google-gemini/gemini-cli/issues/22232)）、MCP 发现超时与结构化内容保真。
- **安全与破坏性行为约束**：YOLO 模式与安全检查一致性、禁止危险 git 命令、沙箱化 bash 执行。
- **观测与企业能力**：遥测序列化正确性、长会话 prompt cache 稳定性、凭证与网络传输加固。

## 开发者关注点

- **静默失败最难排查**：MAX_TURNS 被报为成功、MCP 发现挂起 600 秒、generalist agent 永久卡住、`--resume` 后产物消失，这些都“看起来正常但实际已经损坏”，构成了本次数据中最集中的痛点。
- **高风险的操作没有默认保护**：模型在 git 场景中倾向使用 `git reset` / `--force`，并会在随机位置生成临时脚本，因此清理成本高（#22672、#23571）。
- **配置与机制之间的连接断裂**：`settings.json` 覆盖被忽略、skills/sub-agents 不被自发调用、工具数超阈值即报错，说明配置和调度机制需要统一的策略层。
- **可观测性不足**：subagent 轨迹已保存但无法便捷查看与分享；telemetry JSON 在共享引用场景下输出 `"[Circular]"`，影响评测与故障复盘。
- **预览发布流程摩擦**：多个已通过 CLA 与 Gemini review 的 PR 因 **14 天生命周期机器人**自动关闭而需重开（#30552 取代链），社区在 PR 描述中明确表达了流程成本。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：2026-12-15** ｜ 数据来源：github.com/github/copilot-cli

---

## 1. 今日速览

过去 24 小时内仓库密集发布 4 个版本（v1.0.126 及 v1.0.127 的三个补丁），核心围绕 **MCP 工具与 OAuth 会话稳定性**、**上下文用量估算修正**、以及**新增 GPT-6.3 Astra 模型与 `reasoningSummary` 推理摘要配置**。社区侧新增 24 条 Issue 更新，MCP 相关占比最高（约 10 条），涉及 OAuth 发现请求忽略配置头、TLS 1.3 回归、工具发现竞态等；同时 Windows 平台的凭证管理与安全软件误杀问题持续发酵。Pull Request 区今日无更新。

---

## 2. 版本发布

### v1.0.127-2
- **修复**：GPT 托管工具搜索加载 MCP 工具后，上下文用量估算被虚高的问题。
- **修复**：重启 `copilot --host-environment` 时，已连接客户端添加的项目在同一 workspace 下保持相同 ID 可用。
- **修复**：带 SourceLink 的 .NET 构建在沙箱化 shell 命令中可用（原文该条描述被截断）。

### v1.0.127-1
- **修复**：子代理运行期间，组织 MCP 策略刷新成功后，队列中的提示词不再卡死。

### v1.0.127-0
- **改进**：在本地时区偏移发生变化的地区，定时运行时间与配额重置时间显示采用更新后的时区规则。
- **修复**：手动权限模式下，ACP 会话在运行只读 shell 命令（标记为 `_meta["github.com/copilot"].readOnly: true`）前会先询问（原文条件被截断）。

### v1.0.126（2026-12-14）
- 为有权限的账号在模型选择器中新增 **GPT-6.3 Astra**。
- 新增 `reasoningSummary` 设置，可选择自动、简洁、详细或不输出推理摘要。
- 无头服务器模式下的 Copilot CLI 可跨进程复用 MCP OAuth 登录态（共享同一 CO… 后文被截断）。

---

## 3. 社区热点 Issues（精选 10 条）

| # | 状态 | 标题与要点 | 关注理由 |
|---|---|---|---|
| **#5354** | OPEN | [ACP 未暴露 Copilot Fusion 及其档位配置](https://github.com/github/copilot-cli/issues/5354) — 交互式 CLI 中可用的 Fusion，在 ACP 中被宣告为 Auto，且无 Fusion/档位配置 | 👍16，本批次最高点赞，直接影响 T3 Code 等 ACP 客户端的模型能力展示 |
| **#5478** | OPEN | [Cortex XDR 的 `parent_process_spoofing` 在 CLI 调用 git 时杀掉启动 shell](https://github.com/github/copilot-cli/issues/5478) — Windows 平台，9 条评论 | 评论数最多；企业终端安全软件与 CLI 交互导致 shell 崩溃，属阻塞性可用性问题 |
| **#4773** | OPEN | [重复 MCP 发现对已加载命名空间报 “Found 0 tools”](https://github.com/github/copilot-cli/issues/4773) | 误导性结果导致 agent 判定集成不可用并跳过所需步骤，属 agent 行为正确性缺陷 |
| **#5750** | CLOSED | [1.0.124 周期刷新 managedSettings 与子代理会话竞态，将 “Superseded” 误判为 Failed 并永久锁定 `policy_failed: true`](https://github.com/github/copilot-cli/issues/5750) | 企业策略下发与子代理并发导致会话永久失败；今日关闭，与 v1.0.127-1 的修复方向一致 |
| **#5559** | OPEN | [回归：自 1.0.93-0 起 macOS 上 TLS 1.3 失效](https://github.com/github/copilot-cli/issues/5559) — Jenkins MCP 端点连接失败 | 已持续数周的回归问题，影响企业内网 MCP 接入 |
| **#5473** | OPEN | [Windows 上陈旧的 `copilot-keychain-chunk` 凭证累积，可能耗尽 Credential Manager](https://github.com/github/copilot-cli/issues/5473) | 一旦用户凭证库写满，会影响整机所有应用，影响面超出 CLI 本身 |
| **#5366** | OPEN | [Microsoft Entra 保护的远程 MCP：access token 过期后调用失败，`mcp.list` 仍显示已连接](https://github.com/github/copilot-cli/issues/5366) | SDK + 持久化 OAuth 场景下的状态谎报，仅 `restartServer` 可恢复 |
| **#5655** | OPEN | [`preToolUse` 与 `permissionRequest` 对同一 MCP 调用报告不同 `toolName`（`server-tool` vs `server/tool`）](https://github.com/github/copilot-cli/issues/5655) | 一个 hook matcher 无法同时覆盖两个事件，破坏插件权限编排 |
| **#5712** | OPEN | [受信任的 VS Code 工作区跳过文件夹信任提示，导致 `.mcp.json` 服务器永不加载](https://github.com/github/copilot-cli/issues/5712) | 从 VS Code 集成终端启动的高频路径中，信任状态判定不一致 |
| **#5765** | OPEN | [CLI 不使用网页的 WebMCP 工具，改为点击 UI](https://github.com/github/copilot-cli/issues/5765) — 12-15 新建 | 最新 triage 议题，指向浏览器 MCP 场景应优先发现并调用 WebMCP 工具 |

其他值得留意的条目：#4906（DCR 的 `client_name: "copilot-cli"` 被 Figma 白名单 403 拒绝）、#5069（MCP 服务器尚未注册完成时 `tool_search_tool` 返回“无匹配”，与真实无结果不可区分）、#4728（自动更新覆写 `copilot.exe` 导致 Copilot 桌面应用无法恢复任何会话）。

---

## 4. 重要 PR 进展

**过去 24 小时内无 Pull Request 更新。** 今日变更全部通过 Releases 与 Issues 侧体现。

---

## 5. 功能需求趋势

1. **MCP 生态与接入治理（最大热点）**：OAuth 发现流程（#5674 忽略 `headers` 导致网关鉴权失败、#4906、#5676 自定义 redirect path）、令牌过期后的状态一致性（#5366）、服务器注册完成前的工具发现竞态（#5069）、hook 事件命名统一（#5655）、以及 OTel 生命周期事件补充 transport/command/remote host（#5659）。
2. **Agent 行为与工具调用正确性**：避免“0 工具”误导（#4773、#5069）、浏览器场景优先走 WebMCP 而非模拟点击（#5765）。
3. **非交互 / Headless 与企业场景**：ACP 能力宣告完整性（#5354）、隔离托管 worker 的控制面鉴权（#5763）、无头模式跨进程复用 OAuth 登录（已在 v1.0.126 落地）。
4. **会话与上下文管理**：上下文用量估算准确性（v1.0.127-2）、`@` 导入展开后的指令文件去重（#5762，`CLAUDE.md` 导入 `AGENTS.md` 导致规则重复加载）、归档会话的查看与恢复（#5482）、提示词历史上限限定为当前会话（#5576）。
5. **模型与推理可控性**：新增 GPT-6.3 Astra、`reasoningSummary` 四档可调，体现“模型可插拔 + 输出细节可配”的方向。

---

## 6. 开发者关注点（痛点与高频需求）

- **假阴性比报错更致命**：多个 Issue（#4773、#5069）共同指向同一模式——工具发现失败被包装成“干净的无结果”，agent 据此做出错误决策。开发者要求竞态场景必须显式报错。
- **事件与命名的可预期性**：#5655 的 toolName 双格式、#4773 的缓存语义，说明插件与可观测性生态对命名一致性高度敏感。
- **凭证生命周期管理**：Windows 凭证堆积（#5473）、Entra 令牌过期后连接状态不同步（#5366）、DCR 客户端名被第三方白名单拒绝（#4906），构成一条完整的鉴权痛点链。
- **Windows / macOS 平台稳定性**：安全软件误杀 shell（#5478）、Credential Manager 耗尽（#5473）、自动更新破坏桌面应用（#4728）、macOS TLS 1.3 回归（#5559）均属阻塞级。
- **多 agent 工具链共存**：从 `CLAUDE.md` / `AGENTS.md` 重复加载（#5762）到 ACP 能力暴露（#5354），开发者期望 Copilot CLI 在与 Claude Code、ACP 客户端、VS Code 共用仓库时行为一致且不重复消耗上下文。
- **策略与并发健壮性**：企业策略刷新与子代理并发（#5750 → v1.0.127-1）提示长会话中的后台刷新需具备幂等与竞态保护。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-15

> 数据来源：github.com/anomalyco/opencode ｜ 过去 24 小时 Releases：无 ｜ Issues/PRs 更新各 50 条（展示评论最多的 20 / 15 条）

---

## 一、今日速览

今日无新版本发布，社区讨论高度集中在**可靠性问题**：Windows 进程黑窗闪烁（29 评论、16 👍，跨版本多次复报）、后台托管服务端口冲突致重启失败、以及 provider 图片拒收导致会话"卡死"三大类。同时，DeepSeek V4.1 Flash 相关讨论密集出现——既有历史图片导致 400 的 bug，也有路由相关上下文限制差异，并伴随两个 DeepSeek 缓存/成本可见性 PR。新提交的 PR 以桌面端细节修复为主，一条来自 bot 的 Nix 哈希更新同步在列。

---

## 二、版本发布

过去 24 小时无新 Release。

---

## 三、社区热点 Issues（10 条）

1. **[#52266](https://github.com/anomalyco/opencode/issues/52266) › Windows 每次派生控制台进程都闪黑窗（v2.0.20，约 1 次/秒 git.exe）**
   根因定位清晰：spawn 未传 `CREATE_NO_WINDOW`。这是 #22414、#31629 的第 N 次复报，评论 29、👍16，属长期未修的高影响平台体验问题，值得优先排期。

2. **[#54267](https://github.com/anomalyco/opencode/issues/54267) › [reproduced] 重启失败："Managed service port already in use"**
   上一后台服务未退出时，重启报端口 49374 被占用，且客户端把服务误报为 `missing`。已标记 reproduced，评论 15、👍4——启动链路的幂等性缺陷。

3. **[#52042](https://github.com/anomalyco/opencode/issues/52042) › provider 拒收图片会让整个会话"报废"**
   自定义 OpenAI 兼容 provider 拒绝图像输入后，后续每个请求都会重放该图片并返回通用 400，无恢复路径。评论 15，属可用性级风险：单次误粘贴即永久阻塞会话。

4. **[#67681](https://github.com/anomalyco/opencode/issues/67681) › 桌面端 Inbox 布局侧栏永不打开**
   明确指向 `SessionReviewToggle` 等组件，评论 14、👍7。macOS v2 桌面端导航功能不可用。

5. **[#20066](https://github.com/anomalyco/opencode/issues/20066) › [已关闭] "Allow always" 权限跨会话持久化**
   13 评论、👍30（今日最高赞）。用户重启后被反复询问同一权限。已关闭，说明需求得到处理或分流，是本期最受认可的体验改进。

6. **[#71143](https://github.com/anomalyco/opencode/issues/71143) › [已关闭] 会话被 "Timed out waiting for response headers" 毁掉**
   今日新建即获得 11 评论：请求 5 分钟后超时并多次无效重试，Windows v2 providers 方向。

7. **[#59566](https://github.com/anomalyco/opencode/issues/59566) › 需求：子会话可观测与恢复工具（status/messages/context、fork+prompt、cancel）**
   多智能体编排缺乏对派生 subagent 的可见性和控制手段，11 评论，属架构级功能诉求（详见第五节）。

8. **[#71197](https://github.com/anomalyco/opencode/issues/71197) › [已关闭] opencode-go/deepseek-v4.1-flash (1214) 因历史图片拒收 400**
   历史含 5 次 `read` 调用产生的 9 张图片即失败，返回"multimodal input is not supported by this chat renderer"。👍3，与 #52042 同属"会话历史含图片即不可恢复"这一类问题。

9. **[#50761](https://github.com/anomalyco/opencode/issues/50761) › opencode-go 路由相关上下文上限导致长会话随机 400**
   同一模型被至少两个上游以**不同上下文长度**服务，长会话按命中的上游间歇性失败且错误不可解析。👍2，网关侧一致性问题。

10. **[#71171](https://github.com/anomalyco/opencode/issues/71171) › undici 300 秒 body 超时截断流，绕过 MAX_TIMEOUT_RETRIES**
    已标记 `status/repro-simulated`：流在初始推理块后暂停 5 分钟（如生成大工具调用）时被 `UND_ERR_BODY_TIMEOUT` 提前切断，与 15 分钟 chunkTimeout 设定矛盾。属核心推理链路缺陷。

**其他值得一眼**：[#51056](https://github.com/anomalyco/opencode/issues/51056) TUI 拖选文本冻结界面（鼠标捕获默认开启）；[#67489](https://github.com/anomalyco/opencode/issues/67489) macOS 粘贴图片触发 SIGBUS 崩溃（`ot_clipboard_macos_read`）；[#71213](https://github.com/anomalyco/opencode/issues/71213) Linux 隔离环境下 GTK SVG loader 断言致 SIGABRT；[#70125](https://github.com/anomalyco/opencode/issues/70125) `opencode mini` 成本恒为 $0.00；[#58389](https://github.com/anomalyco/opencode/issues/58389) [reproduced] CLI 命令重复启动托管服务，`--server` 仅对叶子命令生效。今日还出现多条**限流/额度**投诉（#71191、#71130），见第六节。

---

## 四、重要 PR 进展（10 条）

1. **[#70197](https://github.com/anomalyco/opencode/pull/70197) › feat(core): 可从任意网关发现模型**
   新增 `specs/v2/gateway` 规范，关联 #40524、#55354、#57161、#68132。若能合入，将直接缓解"模型/上游差异导致 400"这一类问题（对比 #50761）。

2. **[#71264](https://github.com/anomalyco/opencode/pull/71264) › feat(ai): DeepSeek 缓存对齐、SSE 快路径、子 agent 成本实时遥测**
   三项改进打包：缓存一致性、SSE 流式快路径、实时 cost/cache 可见性。与 #70125（mini 成本显示为 0）方向互补，值得跟进审查。

3. **[#71266](https://github.com/anomalyco/opencode/pull/71266) › feat(core): 在提示缓存过期前预做空闲压缩（idle compaction）**
   指出 idle compaction 在所有构建中均为 opt-in，即便是全开关开启场景；改动旨在提前于缓存过期触发压缩，降低长会话成本。

4. **[#71273](https://github.com/anomalyco/opencode/pull/71273) › fix(plugin): 修复符号链接路径下的本地插件重载**
   Closes #52240；Bun 下 `require.cache` 失效键与实际路径不一致。本地插件开发者的直接痛点修复。

5. **[#67209](https://github.com/anomalyco/opencode/pull/67209) › fix(app): 归一化大写文件 URI scheme**
   Closes #54720；`stripFileProtocol` 只剥离小写 `file://`，导致 `FILE:///` 路径标准化不一致。已关闭。

6. **[#68626](https://github.com/anomalyco/opencode/pull/68626) › fix(session-ui): 行变化时重新扫描文件内查找结果**
   Closes #68558；Web 文件查看器虚拟化行，导致 Find 只扫描已渲染行。已关闭。

7. **[#71276](https://github.com/anomalyco/opencode/pull/71276) › fix(desktop): 终端 leader key 改用 Unassigned 与 Unbind**
   让 Settings › Shortcuts 中的 `Terminal leader key` 控件行为一致。桌面端快捷键配置类修复，OPEN。

8. **[#71270](https://github.com/anomalyco/opencode/pull/71270) › fix(desktop): 修正 elevation 阴影绘制顺序、亮色 ring token、tab 预览 ring**
   取代 #70791，纯视觉回归修复，已关闭。

9. **[#71271](https://github.com/anomalyco/opencode/pull/71271) › fix(desktop): 折叠的窗口外日期分组与强制会话保持一致**
   关联 #71236，针对 `view_model.rs:470` 的 review 反馈，涉及会话列表分组逻辑。

10. **[#70812](https://github.com/anomalyco/opencode/pull/70812) › chore: 更新 nix 哈希**
    由 `github-actions[bot]` 为 9b713c95 提交计算并写入 `nix/hashes.json`，`check-bot-scope` 将分支限制在该文件内。常规构建基础设施同步。

**补充**：[#71274](https://github.com/anomalyco/opencode/pull/71274) 文档将桌面 dev 下载链接指向 opencode.ai/update（Closes #71272）；[#71240](https://github.com/anomalyco/opencode/pull/71240) 桌面移动抽屉的 New 导航起点与置顶会话排序（单仓合并 #70567 后重新开启）；[#71215](https://github.com/anomalyco/opencode/pull/71215) 常规依赖 pin 升级。

---

## 五、功能需求趋势

- **多智能体编排的可观测性**：不只 #59566，issue 摘要中"can spawn subagents but have no..."显示编排者缺少子会话状态、消息、上下文、取消与 fork 能力，这是 V2 方向最突出的能力缺口。
- **权限与会话状态持久化**：#20066（👍30）表明"Allow always 跨会话生效"是呼声最高的单点改进，背后是会话/配置持久化模型问题。
- **桌面端可配置性与信息透明度**：#62857（会话转录中显示消息发送时间戳）、#71213 类环境兼容问题、以及大量桌面 UI 修复 PR，说明桌面端仍处于"补齐基础交互"阶段。
- **长会话成本与缓存管理**：#71264（DeepSeek 缓存对齐 + 实时成本遥测）、#71266（缓存过期前预压缩）、#70125（mini 成本恒 0）、#71071（额度撞限时无预警可能导致工作丢失）共同指向：用户希望对 token/成本/限额**有提前可见性和可控性**。
- **模型与网关一致性**：DeepSeek V4.1 Flash 1214 相关的 #71003（👍7，请求 Go 网关提供 1214 构建）、#71197、#50761，加上 #71264 与 #70197，形成一个清晰的"新模型及时供给 + 网关行为一致 + 任意网关模型发现"的连续需求链。注意 #71003 用户指出 `opencode-go/deepseek-v4.1-flash` 仍在提供 2026-10-1x 的旧构建。

---

## 六、开发者关注点

**可靠性痛点（优先级最高）**
- **会话不可恢复**：图片被 provider 拒收后，整个会话因历史重放而永久 400（#52042、#71197）。用户期望至少能跳过/移除失败消息或自动降级，而不是"brick"。
- **超时语义不一致**：300s undici body timeout 早于 15m chunkTimeout 且绕过重试上限（#71171）；请求头超时 5 分钟 + 无效重试（#71143）。长推理/大工具调用场景体验受损。
- **服务生命周期**：托管服务端口冲突（#54267）与 CLI 重复拉起服务（#58389）说明"单实例 + 数据库独占"假设脆弱。

**平台健壮性**
- Windows：进程黑窗闪烁（#52266，长期未解决且已多次复报）；已有 👍16，若修复建议明确在 release note 中标注。
- macOS/Linux：粘贴图片 SIGBUS（#67489）、隔离环境 GTK 崩溃（#71213）、TUI 鼠标捕获冻结（#51056）。

**额度与限流反馈**
今日出现 #71191（GitHub Codespace 中未发任何消息即提示 limit reached）、#71130（限流吐槽，语气激烈）、#71071（额度撞限缺乏预警，担心工作丢失）。多数被标记 `pending close` 或直接关闭，说明官方在此环节缺乏统一的提示与自助诊断出口；被**静默关闭**的体验问题容易重复爆发，建议明确回执说明。

**工程流程信号**
- 榜单中 PR 评论数普遍为 `undefined`（未记录），且今日 Top 15 中多条为同一作者 `usrnk1` 的桌面端小修复、以及 bot 生成提交，说明评审重心在细节打磨而非大功能合入。
- 多个 issue 标注 `status/repro-simulated`、`reproduced`、`triaging`、`pending close`，建议关注 `pending close` 类（#71143、#71191）是否给出公开结论，避免用户侧长期悬空。

---

*说明：本日报仅基于上述 GitHub 数据中的标题、标签、作者、时间与摘要信息整理；未在任何条目中推断数据未提供的事实。*

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-15

> 数据来源：github.com/badlogic/pi-mono（Issue/PR 链接实际指向 earendil-works/pi）

## 1. 今日速览

今日无新版本发布，社区活跃度集中在**扩展系统与 TUI 终端行为**两类问题上：扩展注册的 provider 默认值被忽略（#8810）、最终结算钩子缺少取消信号（#10928）、全屏鼠标滚轮回滚到 prompt 历史（#9656）等长期未决 Issue 仍在持续讨论。PR 侧以内部分支 p4 的 Markdown 文档/HTML pages 系列和 Windows 进程树终止修复为主，另有 compaction 相关的一批 Issue 在当天被关闭，显示压缩链路正在集中收敛。

## 2. 版本发布

过去 24 小时无新 Release。

---

## 3. 社区热点 Issues

1. **#8643 Bedrock: OpenAI 模型拒绝嵌套在 toolResult.content 中的图片** — 18 评论、11 👍，今日评论数最高。要求把 tool 结果中的图片提升为同级 user content block，与 `openai-completions.ts` 现有做法对齐；提出者称修复与回归测试已在 fork 就绪。这类工具结果多模态兼容问题直接影响 Bedrock 用户的图像工具链。
   https://github.com/earendil-works/pi/issues/8643

2. **#9656 [bug] Windows + Zellij 全屏模式下滚轮滚动 prompt 历史而非 transcript** — 16 评论、7 👍。终端嵌套（Windows → Alacritty → Zellij → Pi）场景下全屏模式输入路由错误，是 TUI 多路复用器兼容性的典型痛点。
   https://github.com/earendil-works/pi/issues/9656

3. **#8810 [bug] 扩展注册的 provider 在新会话中偶发忽略 defaultProvider/defaultModel** — 16 评论、9 👍。通过 `pi.registerProvider(name, config)` 注册的 provider 会导致新会话落到其它 provider 的默认模型上，属配置一致性问题，对依赖自定义 provider 的用户影响较大。
   https://github.com/earendil-works/pi/issues/8810

4. **#10162 [bug] 输入图片过多会中止 agent 任务** — 13 评论。长时运行 agent（盯 PR、QA 测试）在图片累积后失败，影响长会话可靠性。
   https://github.com/earendil-works/pi/issues/10162

5. **#10928 coding-agent: final-settlement 钩子收不到取消信号** — 7 评论。Pi 1.2.0 中 `agent_end` 有 `ctx.signal`，但 `agent_before_settle` 中为 undefined，导致验证类扩展无法响应取消。扩展 API 一致性问题。
   https://github.com/earendil-works/pi/issues/10928

6. **#10846 [durable] 让 pi-env 接受注入的 daemon 进程，以便客户端跑在 Workers 中** — 7 评论。建议 `Connection` 支持 `startProcess({ token, signal })` 回调替代表 `command`，返回 Web Streams 形式的 stdio 与 `exitCode`/`kill()`。反映 pi-env 边缘部署需求。
   https://github.com/earendil-works/pi/issues/10846

7. **#9129 [bug] Windows 上 bash 超时 kill 后管道进程成为孤儿** — 7 评论。`killProcessTree` 仅执行 `taskkill /F /T /PID`，在 Git for Windows（MSYS2）bash 下无法清理整棵进程树。
   https://github.com/earendil-works/pi/issues/9129

8. **#10317 向扩展发出 `queue_update`，使注入输入的丢弃可被观测** — 6 评论。`ExtensionAPI.sendUserMessage` 返回 `void`，扩展无法确认 followUp/steer 消息是否被丢弃。
   https://github.com/earendil-works/pi/issues/10317

9. **#10781 Compaction 摘要忽略 transport 设置（openai-codex 始终优先 WebSocket）** — 4 评论。`"transport": "sse"` 对普通请求生效，但自动与 `/compact` 摘要仍走 WebSocket。
   https://github.com/earendil-works/pi/issues/10781

10. **#13048 Pi v1.10.0 Nix 包缺少 GPT‑6.3 Astra，npm 版本包含** — 已关闭、3 评论、2 👍。发布说明中的新模型在 Nix flake 构建中缺失，原因涉及 catalog 快照，属于打包分发一致性问题。
    https://github.com/earendil-works/pi/issues/13048

**今日已关闭但值得留意：** #7738 并发 compaction 共用 AbortController 导致崩溃；#12855 Bedrock Amazon Ergo-1.0 无法选择 max reasoning effort；#13176 延迟注册会重新激活已被显式取消的工具；#13180 macOS 上并发 `getFilePaths()` 在 NSPasteboard 中崩溃；#13181 Ctrl+V 多行粘贴未使用 paste 标记。

---

## 4. 重要 PR 进展

1. **#13198 test(p4): backup 与 vault 测试与存储结果对齐** — 修复 `plugins/backup` 与 `plugins/secrets` 中 4 个失败测试，仅改动测试文件，含 `vault-migration-restore.test.ts`（ERNDL-1703）。
   https://github.com/earendil-works/pi/pull/13198

2. **#13196 feat(p4): documents — agent 工具与 document 的 mention（ERNDL-1856）** — Markdown documents 2/5 分片，接续 #13191，提供 `thingTools` 等工具能力。已关闭。
   https://github.com/earendil-works/pi/pull/13196

3. **#13191 feat(p4): documents — document 类型、存储与发送（ERNDL-1855）** — Markdown documents 1/5，仿照 `pi.html-widgets` 设计，定义 `pi.documents.document` 契约。已关闭。
   https://github.com/earendil-works/pi/pull/13191

4. **#13155 feat(p4): html-pages — transcript 中的页面（ERNDL-1817）** — HTML pages 5/5 分片，1-4 已由 #13132/#13142/#13146/#13151 落地，新增 `page-card.tsx`。
   https://github.com/earendil-works/pi/pull/13155

5. **#13186 fix(p4): html-widgets 评审轮次修复（ERNDL-1642）** — 针对 main 上 `plugins/html-widgets` 的多个缺陷逐项修复，未决事项仅列出未实现。
   https://github.com/earendil-works/pi/pull/13186

6. **#13177 fix(coding-agent): 以有界 LRU 按 cwd 缓存扩展工厂** — 修复 `loader.ts` 中编译扩展缓存仅保留单一全局 cwd 槽位的问题。
   https://github.com/earendil-works/pi/pull/13177

7. **#13170 fix(env): Windows 上把 WinGet 子进程也纳入 job，并泛化打包应用列表命名** — #13110 的后续，解决 MSIX 应用子进程逃出 job 导致 kill 失效。
   https://github.com/earendil-works/pi/pull/13170

8. **#13110 fix(env): Windows 上每条 exec 命令使用独立 job object 结束** — 替换 `taskkill /F /T <pid>` 且不等待的现状，按父 PID 遍历会漏掉父进程已退出的子孙进程。
   https://github.com/earendil-works/pi/pull/13110

9. **#13169 feat(durable): 允许手动 compaction 在调用方 commit 中准入** — `Conversation.admit()` 支持原子提交，但手动 compaction 始终需要单独 commit，导致无法在检查冲突任务的同时启动压缩。仍为 OPEN。
   https://github.com/earendil-works/pi/pull/13169

10. **#13160 feat(p4): Pi 配置移至 `~/.config/pi/server/<name>`，插件也从 `~/.config/pi/plugins` 加载** — p4 尚未发布，故不做兼容层，现有 Pi 需手工迁移一次。
    https://github.com/earendil-works/pi/pull/13160

---

## 5. 功能需求趋势

- **扩展（extension）系统治理**：provider 默认值注册一致性（#8810）、钩子信号与队列可观测性（#10928、#10317）、扩展工厂缓存按 cwd 隔离（#13177）、文档中“异步工厂在启动时拉取模型”的说明澄清（#13192）——扩展已成为最密集的需求来源。
- **Windows 平台可靠性**：进程树终止（#9129、#13110、#13170）、终端多路复用器下的滚动行为（#9656）、Windows 应用参数拼写与跨更新保留 Pi（#13168）构成一条连续线索。
- **pi-durable / pi-env 的宿主嵌入与服务器化**：可注入 daemon 进程以运行于 Workers（#10846）、CompactionTask 增加 `beforeRequest` 钩子（#13187）、手动 compaction 的原子准入（#13169）、非阻塞 compaction 写入在 abort 后滞留（#13184）。
- **Compaction 链路质量**：并发崩溃（#7738）、transport 设置未生效（#10781）、摘要写入时序问题（#13184）。
- **多模态与模型配置**：tool result 图片提升（#8643）、输入图片数量上限（#10162）、Bedrock reasoning effort（#12855）、新模型在 Nix 打包中缺席（#13048）。
- **TUI/终端渲染细节**：inline 模式窗口变宽后不重排（#13189）、macOS 粘贴崩溃（#13180）、Ctrl+V 粘贴标记（#13181）、user 消息垂直 padding 配置（#6757，已标记 no-action）。
- **p4 内部分支的文档/页面能力**：Markdown documents 与 HTML pages 两个五片分片系列（#13191/#13196、#13155）显示正在并行推进内容载体功能。

## 6. 开发者关注点

- **扩展 API 的可观测性与一致性最受关注**：多个高赞/高评论 Issue 都指向扩展拿不到必要信息——取消信号缺失、发送回执为空、默认 provider 被覆盖。扩展作者希望 API 行为可预期、可诊断。
- **长时运行 agent 的稳健性是核心痛点**：图片累积导致中止（#10162）、超时 kill 不彻底（#9129）、compaction 并发崩溃与 abort 后状态滞留（#7738、#13184）。这些问题集中在“任务已经跑了很久却前功尽弃”的场景。
- **配置项未贯通到所有路径**：`transport` 对 compaction 无效（#10781）、`defaultProvider/defaultModel` 在新会话偶发失效（#8810）——配置语义与实际执行路径不一致是反复出现的模式。
- **跨平台差异仍需大量补齐**：Windows 的进程终止与应用打包行为、macOS 剪贴板崩溃、Nix 与世界其它分发渠道的模型目录不一致，说明平台矩阵覆盖仍不完整。
- **打包分发一致性**：Nix flake 与 npm 同版本内容差异（#13048）提示发布产物之间存在构建输入不同步的风险。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-15

> 数据来源：github.com/QwenLM/qwen-code（过去 24 小时内更新的 Releases / Issues / PRs）

---

## 1. 今日速览

今天版本发布集中在 **v0.30.1 / desktop-v0.30.1 / sdk-typescript-v0.1.53**，三者的共同主线是 **Managed Agent 审批模式（approval-mode）能力对齐**，不支持的审批模式现在会返回可用列表。PR 侧活跃度很高，Web Shell（PR 详情页、表格可读性、按需加载 Managed UI）、`serve`/ACP 会话能力与 Managed Agent 恢复链路的改动密集落地。Issues 方面，CI 失败类自动工单仍占据评论榜前列，同期关于 **CI 合并门禁优化**、**扩展 MCP `trust: true` 安全缺陷** 以及 **长会话内存无界增长（#2128 已关闭）** 的讨论值得关注。

---

## 2. 版本发布

| 版本 | 要点 |
|---|---|
| **v0.30.1**（CLI） | 官方 release，changelog 结构（`qwen-release-notes:v1`）已启用，本次未展开条目；主要变更为 Managed Agent 审批模式能力对齐（含 reject 详情）。 |
| **v0.29.10-nightly.20261215.96f6b408** | 夜间构建。明确包含 `feat(managed-agent): align approval-mode capabilities and rejection details`（PR #20341）与 `test(core): shar…` 等测试改动。 |
| **desktop-v0.30.1** | 与 CLI 同源（commit `e893912`），同步了 PR #20341 的 managed-agent 审批模式对齐改动。 |
| **sdk-typescript-v0.1.53** | TypeScript SDK 发布，**捆绑 CLI 版本 0.30.1**（说明中同时列出 0.30.0 / 历史 bundled 记录；CLI 由 SDK 同分支/同 ref 源码构建）。 |

- v0.30.1：https://github.com/QwenLM/qwen-code/releases/tag/v0.30.1
- nightly：https://github.com/QwenLM/qwen-code/releases/tag/v0.29.10-nightly.20261215.96f6b408
- desktop：https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.30.1
- SDK：https://github.com/QwenLM/qwen-code/releases/tag/sdk-typescript-v0.1.53

---

## 3. 社区热点 Issues（10 条）

1. **[#14724 OPEN] Main CI failed: Managed Agent gate — no test identified**｜作者 qwen-code-dev-bot，评论 **759**，自 2026-10-19 持续更新至今日。
   https://github.com/QwenLM/qwen-code/issues/14724
   全站评论数最高的 Issue，长期开放的 Managed Agent 门禁失败跟踪单，说明这类"无具体测试可定位"的 CI 失败至今未收敛，已演变为事实上的长尾看板。

2. **[#20307 OPEN needs-triage] Main CI failed: E2E — `qwen-serve-session-scan-worker.test.ts`（并在并发突发场景下复用同一 worker）**｜评论 **85**。
   https://github.com/QwenLM/qwen-code/issues/20307
   今日最热的**新增** CI 失败单，直接指向 `qwen serve` 会话扫描 worker 的并发复用语义；作者标注为临时性结论（main 已前进，若新 run 通过可关闭）。

3. **[#15173 OPEN autofix/in-progress] Main CI failed: E2E Tests — no test identified**｜评论 **60**。
   https://github.com/QwenLM/qwen-code/issues/15173
   失败节点为 `E2E Test (Linux) - sandbox:docker - shard 1/1`，docker 沙箱 E2E 长期不稳，autofix 仍在进行中。

4. **[#15185 CLOSED ready-for-agent] E2E：`skill-hooks-resume.test.ts` —— 首个会话中拦截的 gate 在 `--continue` 后仍应拦截**｜评论 **56**。
   https://github.com/QwenLM/qwen-code/issues/15185
   今日已关闭，涉及 **skill hooks 跨会话恢复**的正确性，是 hooks 语义稳定性的代表案例。

5. **[#20613 OPEN needs-triage] Main CI failed: `hosted-harness-session.boot-lease.test.ts` —— work-poll 中断后的恢复**｜评论 **26**。
   https://github.com/QwenLM/qwen-code/issues/20613
   指向 Hosted Harness 的 **boot lease / work-poll 故障恢复**路径，与今日 PR #20739（停止为已结算的 publication grant 续期）属同一子系统。

6. **[#16346 OPEN needs-triage] Managed Agent gate: `ClassSizeRatchetTest.productionClassesStayWithinTheirSizeRatchet`**｜评论 **25**。
   https://github.com/QwenLM/qwen-code/issues/16346
   类体积 Rachet 测试在 Java 21 fast 流水线失败，反映 **Managed Agent 代码体量治理**与技术债压力。

7. **[#18998 OPEN P2] Tracking: End-to-end CI 流水线速度、效率与合并门禁优化**｜作者 yiliang114，评论 **16**。
   https://github.com/QwenLM/qwen-code/issues/18998
   官方跟踪单，统筹 PR 校验流水线、测试套件结构、构建缓存、workflow 触发卫生与审批门禁优化——是理解上述大量 CI Issue 的管理视角入口。

8. **[#20413 CLOSED P1 security] 扩展 MCP `trust: true` 跳过确认、`Agent(...)` 拒绝规则大小写敏感、项目 agent 文件会丢弃用户 agent 的工具限制**｜评论 **4**。
   https://github.com/QwenLM/qwen-code/issues/20413
   今日最重要的**安全类**已关闭工单，三条均属权限模型缺陷，直接影响扩展信任边界与 agent 工具约束。

9. **[#2128 CLOSED P1 core/session-management] 长会话内存无界增长 —— UI History 无限累积**｜创建于 2026-03-05，评论 **8**。
   https://github.com/QwenLM/qwen-code/issues/2128
   数小时、数千 token 长会话下进程内存只增不减，根因在 UI History 累积；一个持续 9 个月的老问题今日关闭，对长跑用户意义明显。

10. **[#19476 OPEN in-progress P1] tracking(serve)：把 `qwen serve` 拆成独立包（零行为变化）**｜作者 qqqys，评论 **4**。
    https://github.com/QwenLM/qwen-code/issues/19476
    `packages/cli/src/serve` 目前反向依赖 CLI 包的 197 个模块，拆包是解开 serve/web-shell 架构耦合的关键前置。

> 其他值得一瞥的已关闭项：**#20215**（削减 Java ↔ Hosted Harness 通道的固定 SQL 开销）、**#16683**（desktop 0.27 在 Intel x64 Mac 启动崩溃，bundled runtime 报错退出）、**#13415**（本地 Qwen3.x 经 OpenAI 兼容端点被假定为 1M 上下文，导致永不触发自动压缩）。
> 仍开放的性能/可靠性：**#17832**（MCP 服务器仍在连接时被误报为失败，后到工具永不送达模型，ready-for-human）、**#20328**（daemon housekeeping 转发 `--openai-logging-dir` 覆盖）、**#19346**（bot workflow 与发布流水线的 CI/CD 凭据隔离）。

---

## 4. 重要 PR 进展（10 条）

1. **[#20625 OPEN] feat(web-shell): 应用内 PR 详情视图 + 创建草稿 PR + 仓库 PR 模板发现**｜wenshao
   https://github.com/QwenLM/qwen-code/pull/20625
   Workspace Pull Requests 菜单改进的 Slice 3：可查看变更文件、直接创建草稿 PR，并可发现仓库 PR 模板——Web Shell 正从"聊天界面"扩展为轻量工作台。

2. **[#20631 CLOSED] feat(serve,web-shell): 单工作区会话分页上限 100 → 500，侧栏加入游标分页**｜wenshao
   https://github.com/QwenLM/qwen-code/pull/20631
   Daemon 侧主/次工作区列表引入真实服务端游标分页，解决大工作区侧栏承载问题。

3. **[#20740 OPEN] fix(web-shell): 纯元数据分页时继续加载聊天历史**｜callmeYe
   https://github.com/QwenLM/qwen-code/pull/20740
   会话过短不可滚动时也能继续向前加载，依据最老记录或游标是否推进判断，修复"加载卡住"类体验问题。

4. **[#19964 OPEN in-review] feat(daemon): hooks 管理 API、热重载广播与 Web Shell 管理 UI**｜wenshao
   https://github.com/QwenLM/qwen-code/pull/19964
   把 Web Shell 的 hooks 面板从只读列表升级为管理界面，daemon 提供配套 HTTP API，支持全局 `disableAllHooks` 开关等操作。

5. **[#20739 OPEN] fix(serve): 停止为已结算的 Hosted Shell publication grant 续期**｜TuanNancy
   https://github.com/QwenLM/qwen-code/pull/20739
   Broker 执行一结束即标记绑定为 settled 并在续期循环中跳过；续期失败按绑定隔离，避免单个拒绝导致整批中止。

6. **[#20724 OPEN] perf(managed-agent): 把 Hosted 最终输出与 assistant 消息合并提交**｜doudouOUC
   https://github.com/QwenLM/qwen-code/pull/20724
   将一次普通 Hosted Turn 中相邻的两个 journal 事务（`output_committed` 标记与最终 assistant 消息）合并为单次提交，属持久层写入开销优化。

7. **[#20662 OPEN] feat(serve,acp): 支持按会话 Opt-out 自动记忆读写**｜yiliang114
   https://github.com/QwenLM/qwen-code/pull/20662
   在 HTTP serve API 与 ACP（stdio / HTTP）上提供**持久化的单会话级**自动长期记忆读取/写入开关，不改变工作区级默认值、不影响其他会话。

8. **[#20691 OPEN] feat(managed-agent): 集成外部工作区、托管执行与会话交付物**｜yiliang114
   https://github.com/QwenLM/qwen-code/pull/20691
   将 Managed Agent 开发分支并入 main：外部工作区授权与准备流程、hosted turn 对 host actions 与扩展的处理、以及用户获取交付物的路径——本日体量最大的合并候选。

9. **[#20695 OPEN] perf(web-shell): Managed 与次级页面改为按需加载**｜callmeYe
   https://github.com/QwenLM/qwen-code/pull/20695
   本地 Web Shell 的管理页、会话/工作区概览、实时监控、daemon 状态与分屏视图均在首次使用时才加载，standalone 与 npm 入口同时延后 Managed UI。

10. **[#20590 OPEN review/self-reported] fix(cli): ACP 上的 cron 与后台结果作为 Goal 的下一轮执行**｜qqqys
    https://github.com/QwenLM/qwen-code/pull/20590
    在 ACP 共享循环上，运行时到达的定时任务/后台结果按 CLI 既有语义作为当前 Goal 的 next turn 处理，补齐 ACP 与 CLI 的行为差异。

> 其余同日更新：**#20736**（Managed Agent 注册 recovery-image 存储路由与 facade pins）、**#20737**（daemon housekeeping 真实 I/O 轮询预算 2s → 10s，配合 #20328 的失败场景）、**#20697**（路径比较工具按字节搬迁至 settings 包）、**#20588**（composer 输出速读按当前模型与实时流速率统计）、**#20399**（Web Shell Markdown 表格可读性、单元格详情弹窗与带单位的数值格式化）。

---

## 5. 功能需求趋势

从今日 Issues / PRs 的标签与内容看，社区关注集中在五条主线：

- **Managed Agent 与托管执行**：审批模式一致性、recovery-image 路由、external workspace 授权、Hosted Turn 持久层优化、Java ↔ Hosted Harness 通道 SQL 开销。代表：#20341、#20691、#20724、#20736、#20215。
- **CI/CD 与测试基础设施**：评论榜前列几乎全是 `Main CI failed` 自动工单（#14724、#20307、#15173、#20613、#16346），同时存在官方治理跟踪单 #18998 与凭据隔离专项 #19346。这是当下**参与人数最多、成本最高**的方向。
- **Web Shell / 工作台化**：PR 详情与草稿 PR、hooks 管理 UI、侧栏游标分页、表格渲染与数值格式化、按需加载。代表：#20625、#19964、#20631、#20399、#20695。
- **会话与上下文管理**：长会话内存无界增长（#2128）、Hosted 文件历史留存与恢复（#13124）、本地 Qwen3.x 上下文窗口被误判导致不自动压缩（#13415）、按会话关闭自动记忆（#20662）。
- **MCP 与扩展安全 / 权限模型**：MCP 连接中被误报失败且工具丢失（#17832）、扩展 `trust: true` 跳过确认与 `Agent(...)` deny 规则大小写敏感（#20413）。

---

## 6. 开发者关注点

- **CI 噪音与合并门禁**：多个 bot 自动工单以"no test identified"形式长期开放（#14724 累计 759 条评论），且大量工单自报"结论为临时性、若新 run 通过可 dismiss"。维护者已在 #18998 跟踪门禁与流水线优化，但噪音治理本身仍是首要痛点。
- **不稳定的端到端测试**：docker 沙箱 E2E、serve/hosted-harness 相关测试、类体积 ratchet、daemon housekeeping 的 I/O 时序（#20737 直接把轮询预算从 2s 提到 10s）反复触发失败。
- **`qwen serve` 的架构耦合**：#19476 指出 `serve` 目前牵动 CLI 包内 197 个模块，拆包被标为 priority/P1，是后续 PR 的隐性阻塞点。
- **长跑稳定性与内存**：#2128 的 UI History 无界增长历经 9 个月关闭，配合 #13124 的 Hosted 文件历史留存恢复，说明"长时间会话"是明确的质量目标。
- **本地/自建模型接入体验**：#13415 暴露 OpenAI 兼容端点下上下文窗口假设缺失，自动压缩不生效，属本地部署用户的高频坑。
- **安全边界需更严格**：#20413（trust 跳过确认、规则大小写、agent 工具限制被覆盖）与 #19346（发布与 bot 流水线凭据隔离）说明权限与凭据模型正在被系统性收紧。
- **SDK 与 CLI 版本对齐**：sdk-typescript v0.1.53 明确捆绑 CLI 0.30.1，同期 desktop 与 CLI 同源发布，跨端版本一致性已成为发布流程的固定检查项。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-15）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issue/PR 链接实际指向 `codewhale-hq/Codewhale`，据 #7738 说明，`Hmbown/CodeWhale` 会重定向至该仓库）
> 统计窗口：过去 24 小时内更新的 Issue 4 条、PR 3 条；Release 0 个。实际可用条目少于 10 条，以下仅列出全部已提供材料。

---

## 1. 今日速览

过去 24 小时无新版本发布，社区动态以质量与平台兼容性为主：新增两条自动化巡检 Issue（ nightly 安全扫描与每日健康摘要），暴露了安全告警 API 不可读和 macOS CI worker 失败两项运维问题；同时 0.10.5 的 Windows 适配修复、TUI 技能历史展示修复，以及 CJK 搜索召回改进成为主要讨论点。

---

## 2. 版本发布

过去 24 小时内无新 Release。（PR #7804 提到正在 Windows Server 2022 上对 0.10.5 做资格验证，可作为下一版本的上下文参考。）

---

## 3. 社区热点 Issues

1. **[#7807] security sweep 2026-12-15（OPEN）** — 夜间安全扫描。结果被标记为 **Blocked**：GitHub 安全告警 API 无法读取，因此**不能视为零告警**；`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，使用了默认凭据。值得关注的是供应链和权限配置缺口。社区反应：0 评论，暂无讨论。
   链接：codewhale-hq/Codewhale Issue #7807

2. **[#7806] health digest 2026-12-14（OPEN）** — 每日健康摘要，首要建议是排查 `main` 上 macOS fleet-worker 的失败（该周唯一的观测异常，附 CI shard 日志链接）。属于 CI 可靠性问题，会直接影响 macOS 发布质量。社区反应：0 评论。
   链接：codewhale-hq/Codewhale Issue #7806

3. **[#7791] Improve web_search recall for CJK queries: script folding, query variants, and a CJK-aware backend route（OPEN）** — 提出中日韩查询召回率明显弱于英文，并强调根因**不是某个可调常数**；方案包括脚本折叠（script folding）、查询变体和 CJK 感知的后端路由。这是本期与终端用户体感最相关的功能改进，作者已有 2 条评论互动。社区反应：2 评论（含作者在补充“现状说明”以避免被误读为新需求）。
   链接：codewhale-hq/Codewhale Issue #7791

4. **[#7738] health digest 2026-12-07（CLOSED）** — 周度仓库健康摘要（窗口 2026-11-30 → 2026-12-07 UTC），只读运行，未做 PR/推送/分支变更；首条建议按影响力排序并标出 **Un…**（摘要截断）。已关闭但仍在更新，可用于对比连续几次健康指标。社区反应：1 评论。
   链接：codewhale-hq/Codewhale Issue #7738

---

## 4. 重要 PR 进展

1. **[#7804] Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker（OPEN）** — 作者 Hmbown，2026-12-14 创建并更新。内容是 0.10.5 在 Windows Server 2022 上做资格验证时发现的修复：只读插件快照在退役 bunded snapshot 时因活动快照为只读且权限受限而报 `EPERM`；以及 PowerShell 不在 PATH、Python 检查器相关问题。直接影响 Windows 用户升级体验。
   链接：codewhale-hq/Codewhale PR #7804

2. **[#7805] fix(tui): distinguish skills history from catalog previews（OPEN）** — 作者 Hmbown，2026-12-14。将活动的父级 `skills_context` 历史与“零静态 token 的 Available skills 预览”分开上报；`doctor` 会明确说明没有 live session 历史。同步更新了冻结的诊断 fixture 与英文/简体中文文案。属 TUI 诊断可读性问题修复。
   链接：codewhale-hq/Codewhale PR #7805

3. **[#7761] feat(providers): add Cysuo as a bundled provider（OPEN）** — 作者 BaoBaoGitHub，2026-12-10 创建、12-14 更新，标签 `area:localization, lang:zh`。Cysuo（词元所）为百度智能云运营的模型市场，其广州端点通过一套 OpenAI 兼容 API 提供多家供应商的文本模型。属内置 provider 扩展 + 中文本地化方向。
   链接：codewhale-hq/Codewhale PR #7761

---

## 5. 功能需求趋势

- **搜索与检索质量（多语言）**：#7791 指向 web_search 在 CJK 场景召回不足，需要脚本折叠、查询变体和后端路由层面的改造，而非参数微调。
- **新模型/供应渠道接入**：#7761 引入百度智能云 Cysuo（词元所）作为内置 provider，OpenAI 兼容端点形态延续。
- **Windows 平台兼容性**：#7804 覆盖文件权限（只读插件快照 `EPERM`）、shell 环境（PowerShell 不在 PATH）与 Python 检查器，说明跨平台仍需持续补齐。
- **可观测性 / 仓库自动化**：#7806、#7807、#7738 显示仓库已建立夜间安全扫描 + 每日/每周健康摘要的自动化流程，社区关注点从“功能”部分转向“运维可见性”。
- **本地化**：PR #7761 带 `lang:zh` 标签，#7805 同步英语与简体中文文案，中文用户与中文环境是明确投入方向。

---

## 6. 开发者关注点（痛点与高频需求）

- **CI 稳定性**：macOS fleet-worker 在 `main` 上的失败是当期唯一观测异常，优先级被列为最高（#7806）。
- **安全扫描不可用等于未知**：安全告警 API 读不到 + 缺少 `GITHUB_CODEWHALE_SECURITY_PAT`，导致扫描结果不可判定（#7807）——需要补齐凭据配置，而非忽略“0 告警”。
- **Windows 边界场景**：只读文件权限导致插件快照退役失败、PowerShell 不在 PATH，是 Windows Server 2022 上反复出现的典型环境问题（#7804）。
- **DIAGNOSTIC 输出误导**：`skills_context` 历史与“Available skills 预览”混淆，会让用户误以为存在实时会话历史；需明确区分（#7805）。
- **非英语检索体验**：中文/日文/韩文查询召回弱于英文，是用户可直接感知的缺口（#7791）。

---

### 备注

- 本期实际只有 4 条 Issue 和 3 条 PR 可用，无法满足“各选 10 条”的要求，已全部列出并标注状态。
- #7738、#7806 的摘要被截断（如“**Un…**”），此处未推测其完整内容。
- PR #7791、#7804、#7805 等条目在原始数据中缺少评论数（`undefined`）或未给出 👍 统计以外信息，故不做推断。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*