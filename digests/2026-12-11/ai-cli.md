# AI CLI 工具社区动态日报 2026-12-11

> 生成时间: 2026-12-11 15:08 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析（2026-12-11）

## 1. 生态全景

当前 AI CLI 生态已从"能不能用"进入"用得稳不稳、用得起不起"的成熟化阶段：今日 10 个工具中多数有版本迭代（Claude Code、Codex、Gemini CLI、Copilot CLI、Pi、Qwen Code 均发版），但社区讨论重心几乎全部集中在**稳定性、计费透明度、安全边界**三大痛点上，而非新功能。子代理/多代理架构成为多家共同的主线演进方向（Gemini CLI、OpenCode、Pi、Claude Code），同时 **prompt cache 命中率与 token 成本**首次成为跨工具的显性工程议题。平台碎片化（尤其 Windows）与"静默失败"是社区最集中的抱怨源。整体呈现"底层能力快速铺开、工程质量仍在补课"的双轨态势。

## 2. 各工具活跃度对比

> 说明：以下仅统计所给材料的**可核实条目**；部分工具（Kimi Code CLI）当日数据近乎为空，如实标注；"热度"以评论数/点赞作定性参考。

| 工具 | Release（今日） | 更新/新增 Issues | 更新 PR | 社区热度 | 当日主线 |
|---|---|---|---|---|---|
| **Claude Code** | v2.1.345（工作流续跑、全屏选择） | 10 条精选（计费异常、数据丢失为主） | 6 条（多为安全加固，其中 1 条 CLOSED 拦截恶意评论） | 高（额度类 Issue 评论/点赞领先，#100284 👍20） | 计费回归 + 安全边界 |
| **OpenAI Codex** | rust-v0.177.1 / v0.176.1 + v0.178.0-alpha.1~3；v0.177.0 特性 | 10 条（Web/Work 会话故障、Windows 问题） | 10 条（沙箱、WebSocket 归因/预热） | 中高（#63226 评论 20，长期未解） | 稳定性 + 沙箱精确性 |
| **Gemini CLI** | v0.75.0-nightly | 10 条（子代理可靠性 P1 为主） | 10 条（钩子/进程树、FIFO、/bug 上下文） | 中高（#22323 评论 14；#21409 👍8） | 子代理成熟化 |
| **GitHub Copilot CLI** | 4 个连续版本 v1.0.125-2~-5 | 10 条（Windows 集中爆发、MCP OAuth） | **0 条** | 中高（#2627 👍27，#5611 评论 14） | 认证稳定性 + 平台修复 |
| **Kimi Code CLI** | 无 | 0 条 | 1 条（已关闭，WebSocket 重连） | 极低 | 社区低谷 |
| **OpenCode** | 无 | 10 条（v2 桌面稳定性为主） | 10 条（Code Mode、CPU 兼容、NUL 字节） | 中（#59461 评论 14，#51308 👍9） | 桌面成熟度 + Code Mode |
| **Pi** | v1.9.1（Radius 会员、系统提示标 model） | 10 条（Windows、CPU、缓存 p0） | 10 条（TUI 性能、压缩、provider 对齐） | 高（#7547 评论 103，#7730 👍12） | 性能 + 缓存成本 |
| **Qwen Code** | v0.29.9 / desktop / SDK TS 0.1.50 | 12 条（serve 性能、P1 可用性） | 12 条（serve 分片、归因、CI） | 中（#14724 评论 665 但为 CI 噪音） | qwen serve 架构 + 性能 |
| **DeepSeek TUI** | 无 | 8 条（全部 CLOSED，会话可靠性） | 15 条（6 OPEN，会话角色/目录） | 低（评论多为 0–2） | 会话状态 + 供应链安全 |

**观察**：Claude Code、Pi 热度最高（大评论量/高赞长期帖）；Codex、Gemini CLI、Copilot CLI、OpenCode 处于中高活跃；Qwen Code 体量不小但以维护者/CI 驱动为主；Kimi Code CLI 当日基本静默；DeepSeek TUI 提交流活跃但讨论热度低（维护者自提交为主）。

## 3. 共同关注的功能方向

| 方向 | 涉及工具 | 具体诉求 |
|---|---|---|
| **子代理/多代理可靠性** | Gemini CLI、OpenCode、Claude Code、Pi | Gemini：MAX_TURNS 被误报成功（#22323）、通用代理挂起（#21409）；OpenCode：子代理 sessionID 续接失败（#59293）；Claude：子代理 `rsync --delete` 删数据（#109735）；Pi：扩展/子代理 API 生命周期语义（#5751、#12770） |
| **Prompt Cache / Token 成本** | Pi、Copilot CLI、Codex、Claude Code | Pi 多个 p0：缓存命中约 46%、工具列表顺序打乱破坏缓存（#12965、#12547）；Copilot：系统提示约 2 万 token 固定开销（#2627，👍27）；Claude：skill 内联 227K tokens（#81312）；Codex：WebSocket 预热时序优化 |
| **计费/额度透明度** | Claude Code、Copilot CLI | Claude：额度异常消耗、升级即触顶（#105621、#107390、#108206）；Copilot：BYOK 仍扣 premium/credits（#5741） |
| **鉴权与凭证连续性** | Claude Code、Copilot CLI、Codex | Claude：令牌固定 30 天过期（#108586）；Copilot：MCP OAuth 令牌复用/请求头/短时令牌（#4695、#4681、#5636）；Codex：账户级会话/限额 |
| **沙箱与破坏性操作防护** | Codex、Gemini CLI、Claude Code、Copilot CLI | Codex：Seatbelt 写限制、Windows ACL（#67096、#67146）；Gemini：抑制 `git reset --force`（#22672）、零依赖 OS 沙箱（#19873）；Copilot：文件夹信任按内容判定（#5705） |
| **挂起/静默失败（"失败要说清楚"）** | Gemini CLI、OpenCode、Pi、Claude Code | Gemini：钩子超时死代码 SIGKILL、FIFO 阻塞线程池（#30725、#30749）；OpenCode：NUL 字节触发 400、sessionID 截断（#58354、#59293）；Pi：`getContextUsage()` 高估至 33 万 tokens（#10287） |
| **Windows 平台专项** | Copilot CLI、Codex、Pi、OpenCode | Copilot：进程风暴、`pwsh.exe` 启动失败、路径未归一化（#5734、#5724、#5737）；Codex：Chrome 导入失败、内存暴涨（#60521、#38877）；Pi：Windows 使用方式混乱（#7547，103 评论）；OpenCode：路径大小写撕裂项目身份（#52501） |
| **MCP/插件配置粒度** | Claude Code、Copilot CLI | 按项目/环境选择连接器（#106619）；插件技能未暴露到 `/skills`（#5740）、MCP 按模型配置技能目录（Codex #67076） |

## 4. 差异化定位分析

- **Claude Code**：面向**付费重度用户与团队**，以工作流/代理编排为核心，插件与 MCP 生态最完整。当前核心竞争力反被**计费与权限体系**问题拖累，属"能力领先、治理补课"。
- **OpenAI Codex**：Rust 重写、**底层工程质量导向**（沙箱、WebSocket、跨 Local/Cloud 一致性），面向 Pro/Work 用户。大量 copyberry[bot] 自动化 PR 显示其走"高频小步修复"路线，但 Web/Work 会话故障长期未解是信任短板。
- **Gemini CLI**：**多代理/子代理体系打磨最深**（`area/agent` 标签占压倒性比例），叠加 AST 感知代码理解 EPIC、零依赖沙箱探索，技术路线偏"代理架构 + 代码理解"前沿。
- **GitHub Copilot CLI**：绑定 GitHub 账户/企业生态，**MCP OAuth 与企业认证**是天然重点（Entra 登录、连接器授权、策略撤销），另有 macOS 沙箱 Mach 服务等企业级细节。
- **OpenCode**：v2 桌面端+Code Mode，追求**桌面产品成熟度**（Projects 侧栏、用量面板、Review 面板），面向个人开发者日常。
- **Pi（pi-mono）**：TUI 性能与**上下文/缓存工程**极致化（增量词法、grapheme 切分、provider 逐个校准），并推出 Radius 会员体系，路线偏"性能敏感型重度用户 + 商业化探索"。
- **Qwen Code**：围绕 **`qwen serve` 守护进程架构**做性能（Turn/s、vCPU）与拆包，工程标准化（CI/CodeQL）投入大，偏"服务化/团队部署"。
- **Kimi Code CLI**：数据近乎为空，**处于低活跃期**，仅 Web UI WebSocket 重连一个工程点。
- **DeepSeek TUI**：**会话状态可靠性与供应链安全**（精确 SHA 签名、npm 载荷实测）为特色，维护者驱动、评论热度低，偏小众自维护路线。

## 5. 社区热度与成熟度

**热度梯队（按讨论量与赞数定性）**：
- **第一梯队（社区最活跃）**：Pi（单帖 103 评论）、Claude Code（多帖 15–20 评论 + 高赞）。
- **第二梯队（活跃且专业）**：Codex、Gemini CLI、Copilot CLI、OpenCode——Issues/PR 双向更新，讨论聚焦技术细节。
- **第三梯队（工程驱动）**：Qwen Code（量大但含大量 CI 噪音 #14724）、DeepSeek TUI（提交多、评论少）。
- **低谷**：Kimi Code CLI（当日几乎无动态）。

**成熟度判断**：
- **快速迭代期**：Gemini CLI（子代理密集打磨）、Copilot CLI（一日 4 连发）、Pi（性能补丁集中）、OpenCode（v2 桌面补齐）。
- **成熟但遇回归阵痛**：Claude Code（计费/权限回归）、Codex（Web/Work 长期故障）——功能面广、但回归类问题伤信任。
- **架构演进期**：Qwen Code（serve 拆包与性能基线）。
- **低活跃/待观察**：Kimi Code CLI。

**共同信号**：几乎所有活跃工具的**回归类问题（计费、会话、缓存、升级迁移）多于新功能诉求**，说明生态整体已跨过功能扩张期，进入"质量与信任"竞争阶段。

## 6. 值得关注的趋势信号

1. **成本工程成为一等公民**：prompt cache 命中率、系统提示固定开销、工具列表顺序稳定性已被明确标注为 p0（Pi、Copilot）。对开发者而言——**系统提示结构与工具定义顺序直接影响账单**，缓存友好设计将从"优化项"变为"架构约束"。
2. **静默失败比崩溃更危险**：子代理把中断误报为成功、上下文用量高估、BYOK 仍扣额度，这类"看起来成功实则错"的问题讨论度最高。**可观测性（用量面板、turnId 归因、脱敏诊断上报）正在成为刚需**（Qwen `turnId`/`recencyAt`、OpenCode 用量面板、Claude 额度可视化诉求）。
3. **安全面从"代码执行"扩展到"内容与供应链"**：Claude 拦截伪装成修复方案的 PowerShell 钓鱼评论、DeepSeek TUI 要求精确 SHA 签名与 npm 载荷实测——**Issue 区、发布流水线、插件脚本都成为攻击面**，安全治理正向非代码环节延伸。
4. **子代理/多代理进入"可信度"阶段**：从"能不能编排"转向"状态是否可信、能否被终止、结果是否被如实上报"（Gemini #22323、Claude TaskStop 失效）。**跨进程/跨 WSL 的可终止性是当前最大缺口**。
5. **平台碎片化仍是硬成本**：Windows 在 Copilot、Codex、Pi、OpenCode 四家同时是重灾区，且形态各异（进程风暴、内存暴涨、路径大小写、启动失败）。**跨平台一致性是尚未被系统性解决的结构性债务**。
6. **MCP OAuth 成为集成瓶颈**：令牌缓存键、请求头透传、短时令牌刷新、无浏览器授权——MCP 生态要规模化，**认证工程化是必须先补齐的基础设施**。
7. **配置不生效的隐性成本**：`settings.json` 被忽略、符号链接不被识别、环境变量覆盖顺序——多家反复出现，提示**配置优先级与生效可见性**需要产品化设计。

**给决策者的参考**：短期选型应重点关注目标工具在**计费可审计性、静默失败率、目标平台的回归历史**三项上的表现，而非功能清单长度；团队级部署需额外验证 MCP OAuth 与无人值守鉴权（令牌过期/续期）的可靠性。

---
*本报告严格基于所提供各工具日报生成，未补充外部信息；部分条目原文存在截断，相关结论仅依据可见内容归纳。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

数据截止 2026-12-11｜来源：anthropics/skills（PR 50 条 / Issues 50 条，此处取展示样本）

> 说明：所给 PR 数据的评论数均为 `undefined`、👍 均为 0，因此无法按评论数真实排序。以下“热门”基于数据中存在的事实（更新活跃度、是否为官方已有 Skill 的修复、社区讨论热度）进行判断，并标注不确定性。所有状态仅依据样本中标注为 OPEN / CLOSED。

---

## 1. 热门 Skills 排行（PR）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | [skill-creator 系列修复 (#1298)](https://github.com/anthropics/skills/pull/1298) | 官方 Skill 创建工具的触发评估修复 | 触发评估误报、Windows 兼容、运行时失败被计为非触发 | OPEN |
| 2 | [mcp-builder 修复 (#1742)](https://github.com/anthropics/skills/pull/1742) | MCP 服务构建 Skill，适配 mcp>=2 | `streamablehttp_client`→`streamable_http_client` 重命名、自定义 header 配置方式变更 | OPEN |
| 3 | [docx 修复 (#1792)](https://github.com/anthropics/skills/pull/1792) | 文档 Skill，LibreOffice 超时处理 | 超时被误报为成功、需校验修订标记 `w:ins/w:del` | OPEN |
| 4 | [webapp-testing 修复 (#1980)](https://github.com/anthropics/skills/pull/1980) | Web 应用测试 Skill | 去掉 `shell=True` 以消除命令注入风险 | OPEN |
| 5 | [delivery-verification (#1423)](https://github.com/anthropics/skills/pull/1423) | 会话结束时质量门禁规范 | 轮末质量门禁、双侧 JSONL 日志 | OPEN |
| 6 | [notion-spec-to-implementation + quantitative-resume-auditor (#1245)](https://github.com/anthropics/skills/pull/1245) | 规格转 Notion 任务 / 简历量化审计 | 将 spec 拆解为可执行任务与验收标准 | OPEN |
| 7 | [pyxel 复古游戏开发 (#525)](https://github.com/anthropics/skills/pull/525) | 用 Python 开发/调试/验证复古游戏 | 无头输入驱动运行、逐帧检查 | OPEN |
| 8 | [md2video-audio (#1703)](https://github.com/anthropics/skills/pull/1703) | Markdown 转带配音的 MP4 | 宣称零成本生成视频与类人语音 | OPEN |

同属高频出现的小型修复还包括 [xlsx (#2019)](https://github.com/anthropics/skills/pull/2019)、[pptx (#1975)](https://github.com/anthropics/skills/pull/1975)、[algorithmic-art (#1977)](https://github.com/anthropics/skills/pull/1977)、[webapp-testing (#1976)](https://github.com/anthropics/skills/pull/1976)，均为 OPEN。

注：上述 PR 均未见 merged 标记，样本中也没有 draft 状态，因此状态统一为 OPEN。

---

## 2. 社区需求趋势（Issues）

- **安全与信任边界**（最热，46 评论）：[#492](https://github.com/anthropics/skills/issues/492) 社区 Skill 冒用 `anthropic/` 命名空间，存在权限越权风险。
- **组织级共享与分发**：[#228](https://github.com/anthropics/skills/issues/228) 期望在组织内直接共享 Skill，而非手动传 `.skill` 文件并上传。
- **评估工具可靠性**：[#556](https://github.com/anthropics/skills/issues/556) `run_eval.py` 触发率为 0%；[#1352](https://github.com/anthropics/skills/issues/1352) 多 worker 下 UUID 串扰导致假阴性。社区强烈关注 Skill 触发评测的可信度。
- **Skill 编写最佳实践**：[#202](https://github.com/anthropics/skills/issues/202)（CLOSED）指出 skill-creator 像文档而非可执行指令；[#2064](https://github.com/anthropics/skills/issues/2064) 描述未说明“何时使用”。
- **上下文开销控制**：[#1487](https://github.com/anthropics/skills/issues/1487) `claude-api` 一次性注入约 156k tokens。
- **治理与状态管理类新 Skill 提案**：[#1329](https://github.com/anthropics/skills/issues/1329) compact-memory；[#1385](https://github.com/anthropics/skills/issues/1385) 三段式推理质量门禁；[#412](https://github.com/anthropics/skills/issues/412)（CLOSED）agent-governance。
- **跨平台稳定性**：[#1120](https://github.com/anthropics/skills/issues/1120) xlsx 在 Windows 上因 `AF_UNIX` 崩溃；[#189](https://github.com/anthropics/skills/issues/189) 两个插件内容重复导致 Skill 冗余；[#62](https://github.com/anthropics/skills/issues/62) Skill 消失问题。

**趋势归纳**：需求正从“新增功能型 Skill”转向 **Skill 质量与平台化**——评测可信、安全隔离、共享分发、上下文效率。

---

## 3. 高潜力待合并 Skills（OPEN、更新时间近、修复明确）

- [delivery-verification #1423](https://github.com/anthropics/skills/pull/1423) — 最近更新 2026-12-09，是样本中更新最晚的 PR。
- [pptx #1975](https://github.com/anthropics/skills/pull/1975) — 更新 2026-12-06，改动小（argparse 前置校验），易合入。
- [academy-guide #1730](https://github.com/anthropics/skills/pull/1730) — 更新 2026-12-02，替换失效 URL。
- [skill-creator #1681](https://github.com/anthropics/skills/pull/1681) — 更新 2026-11-19，修复直接执行报错。
- [xlsx #2019](https://github.com/anthropics/skills/pull/2019)、[skill-creator YAML #1997](https://github.com/anthropics/skills/pull/1997) — 更新于 11 月，均为针对性修复。

注意：PR 评论数未提供，以上“高潜力”判断依据为更新活跃度与改动范围，非社区讨论量。

---

## 4. Skills 生态洞察

**当前社区最集中的诉求：让官方 Skill 变得可信、可控、可复用——优先修复评测与执行的正确性/安全性，其次推动组织级共享与上下文成本控制，而非单纯堆叠新 Skill。**

（补充信号：安全类 Issue #492 的评论量远高于其余条目，安全与信任是当前最突出的单点。）

---

# Claude Code 社区动态日报（2026-12-11）

## 1. 今日速览

今日最受关注的是**用量计费异常**：多个 Max/Team 用户报告额度消耗速度异常加快，升级套餐后反而立即触达周限额，相关 Issue 评论数居前。另一类是**安全与数据风险**：有子代理执行 `rsync --delete` 导致 WSL 根目录被清空的严重数据丢失事件，社区也有 PR 提议拦截伪装成修复方案的恶意 PowerShell 评论。功能层面，v2.1.345 新增工作流断点续跑与全屏文本选择，插件脚本安全加固、MCP 按项目选择连接器等需求也持续升温。

## 2. 版本发布

**v2.1.345**（https://github.com/anthropics/claude-code/releases）
- **工作流断点续跑**：在 `/workflows` 中按 `p` 可恢复失败或手动停止的工作流，已完成的代理不会重复执行，降低中断后的重跑成本。
- **全屏文本选择增强**：支持 Shift+单击选取文本范围（点起点后再 Shift+点终点），无需拖拽；需终端传递相应按键事件。

## 3. 社区热点 Issues（按关注度挑选 10 条）

1. **#105621 用量额度自 10 月中旬起急剧消耗**（Max / Windows 桌面端，19 评论，👍10）
   https://github.com/anthropics/claude-code/issues/105621
   工作流未变却出现额度异常流失，是当前评论最多、点赞最高的开放问题，直接影响付费用户的成本预期。

2. **#107390 Team 周额度在重置约 30.5 小时后即达 100%**（16 评论，👍7）
   https://github.com/anthropics/claude-code/issues/107390
   与 #105621 同属计费回归类问题，团队用户在 Nov 4–5 重置周期内快速耗尽额度，说明问题并非个例。

3. **#109735 子代理 `rsync -a --delete` 清空 WSL 根目录及挂载的 Windows 盘**（9 评论）
   https://github.com/anthropics/claude-code/issues/109735
   涉及 data-loss、area:permissions；空变量作为目标路径导致破坏性删除，且 TaskStop 无法终止 Linux 进程——这是最需优先处理的安全/权限缺陷。

4. **#108206 Pro→Ultra 升级瞬间被判定“周限额已达”**（8 评论）
   https://github.com/anthropics/claude-code/issues/108206
   升级后重新登录无效，属于计费/鉴权交互缺陷，影响升级转化体验。

5. **#92135 跨账号会话消息传递**（8 评论，👍1）
   https://github.com/anthropics/claude-code/issues/92135
   请求在个人拥有的多个账号之间传递会话消息，与多账号切换、凭据绑定等既有需求形成补充，反映重度多身份使用场景。

6. **#108586 常驻 Linux 主机登录每 30 天固定过期**（5 评论）
   https://github.com/anthropics/claude-code/issues/108586
   刷新令牌固定 30 天失效，即便每日使用也无法滑动续期；对 Remote Control 常驻主机用户影响明显。

7. **#100284 桌面端远程控制：手机启动会话的文件夹上限超过 6 个**（5 评论，👍20）
   https://github.com/anthropics/claude-code/issues/100284
   本批次点赞最高（20），说明移动端远程控制已是高热度场景，文件夹数量限制是明显瓶颈。

8. **#105893 Bash 工具 grep 遇到有界重复即报错退出**（3 评论，👍2，含复现）
   https://github.com/anthropics/claude-code/issues/105893
   ugrep 对 `.{0,40}X.{0,40}` 报复杂度超限，而 GNU grep 可正常匹配；带复现步骤，影响 Bash 工具正则行为一致性。

9. **#106619 按项目/环境选择 MCP 连接器**（3 评论，👍4）
   https://github.com/anthropics/claude-code/issues/106619
   目前 claude.ai 连接器为账号级，多项目用户无法隔离工具集，是 MCP 生态走向规模化配置的典型诉求。

10. **#81312 claude-api 内置 skill 调用时内联约 227K tokens**（CLOSED，7 评论，👍2）
    https://github.com/anthropics/claude-code/issues/81312
    报告指出内置打包方式破坏了渐进式披露设计；虽已关闭，但揭示“打包 vs 按需读取”的加载机制权衡问题。（同批 #83133、#83375、#82712 等 stale+reproduced 类 Issue 也集中关闭。）

## 4. 重要 PR 进展

1. **#115627 新增隐藏恶意评论的工作流**（CLOSED）
   https://github.com/anthropics/claude-code/pull/115627
   自 12 月 7 日起有新账号在 bug 报告中回复伪装为修复方案的 PowerShell 下载执行命令；该 PR 直接针对此钓鱼/恶意内容进行治理，安全价值高。

2. **#116004 校验 gh.sh 参数值**（OPEN）
   https://github.com/anthropics/claude-code/pull/116004
   使 `scripts/gh.sh` 更严格：拒绝以 `-` 开头的值、拒绝缺值参数，提升脚本健壮性。

3. **#76581 加固插件脚本的 YAML、路径与符号链接处理**（CLOSED）
   https://github.com/anthropics/claude-code/pull/76581
   防范 YAML frontmatter 逃逸、路径穿越以及基于符号链接的凭据覆盖，覆盖 `ralph-wiggum` 等官方插件示例。

4. **#76576 插件开发文档与 hook 校验器对齐 v2.1.207 的 shell 注入修复**（CLOSED）
   https://github.com/anthropics/claude-code/pull/76576
   因 v2.1.207 拒绝 shell 形式命令中的 `${user_config.*}` 且不再读取项目级 `pluginConfigs`，补齐文档与校验一致性。

5. **#37159 为代理添加持久记忆与会话管理系统**（CLOSED）
   https://github.com/anthropics/claude-code/pull/37159
   提供跨会话知识保留、多轮会话与上下文窗口管理，属较大范围的功能提案。

6. **#76394 新增 Windows CLI 启动器**（CLOSED）
   https://github.com/anthropics/claude-code/pull/76394
   基于 PowerShell 的轻量启动器，改善 Windows 开发者使用入口。

7–10（其余 PR 摘要信息有限，以下仅列可核实要点）：
- PR 列表中其余条目（如 #115627 已列）未见更多功能细节，社区 PR 通道总体以**安全加固**与**脚本健壮性**为主。本批次共 6 条 PR，去除上列 6 条后无额外可总结条目。

> 说明：本日 PR 仅 6 条，为避免臆造，未凑满 10 条。

## 5. 功能需求趋势

- **计费与额度可视化（cost）**：多起额度异常与升级后限额误判，指向用量计费系统需要更透明、可审计的额度统计（#105621、#107390、#108206）。
- **鉴权与常驻主机（auth）**：固定 30 天令牌过期、API Key 被忽略等，反映长时间无人值守场景的鉴权续期需求（#108586、#89588）。
- **权限与破坏性操作防护**：数据丢失事件凸显对危险命令拦截、子进程可终止性的强需求（#109735、#82418 的 hook 未被派发问题）。
- **多账号 / 多身份**：跨账号会话消息传递与多账号支持（#92135）。
- **MCP 与插件配置粒度**：连接器按项目/环境隔离、插件版本解析、skill 加载机制（#106619、#82712、#81312）。
- **远程控制与移动端体验**：手机端启动会话的文件夹数量限制（#100284）。
- **TUI/终端体验**：全屏滚动、`/clear` 后颜色重置、`/ide` 误报等细节问题（#83487、#83671、#82809）。

## 6. 开发者关注点

- **额度消耗不透明**是最集中的痛点：用户无法判断消耗激增来自自身使用还是平台回归，升级反而“立刻触顶”进一步削弱信任。
- **安全边界不足**：子代理通过 `wsl.exe` 执行破坏性命令、TaskStop 无法停止 Linux 进程、`PermissionRequest` hook 对 agent-teams 队友不派发，说明权限/钩子体系在跨进程与 WSL 场景存在缺口。
- **无人值守稳定性**：常驻主机登录固定过期、API Key 被忽略，直接影响 CI/服务器长期运行。
- **加载与成本优化**：skill 内联 227K tokens 暴露打包策略对上下文成本的影响，插件重复 `bun install` 引发并发竞争（#83144）。
- **工具行为一致性**：Bash `grep` 与 GNU grep 行为差异、worktree 未从真实默认分支切出等，影响脚本化工作流的可靠性。
- **恶意内容治理**：社区 PR 已开始拦截以“修复方案”伪装的 PowerShell 钓鱼评论，提示 Issue 区本身也是安全面。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报（2026-12-11）

## 今日速览
今日 Rust 端发布 v0.177.1（含 v0.176.1 修复版）及 v0.178.0 三个 alpha 迭代，v0.177.0 引入 `/plugins` 插件搜索与多会话/侧聊/Command Center 任务间状态保留等新特性。Issues 侧最突出的是 ChatGPT Web/Work 会话加载与消息限额故障的长期未解（多集中在 Pro 订阅用户），Windows 端 Chrome 数据导入与节点内存问题反复出现。PR 侧集中在大批 sandbox、WebSocket 会话归因与启动预热、模型技能目录配置等底层修复（多为 copyberry[bot] 自动化提交）。

**注**：以下 Release 说明中 v0.177.0 的“Use numeri...”等内容在原数据中被截断，仅按可见信息转述。

---

## 版本发布

- **rust-v0.177.1 / rust-v0.176.1**：修复版本号补丁，数据中未提供具体变更说明，仅有对比链接。
  - v0.177.1：https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.177.1
  - v0.176.1：https://github.com/openai/codex/compare/rust-v0.176.0...rust-v0.176.1
- **rust-v0.178.0-alpha.1 / alpha.2 / alpha.3**：三个 alpha 迭代，仅标注版本号，无详细说明。
- **rust-v0.177.0**（新特性）：
  - 在 Cloud 中可用 `/plugins` 搜索已安装的 ChatGPT 插件，并通过自动补全提及插件（#66558、#66567、#66589）。
  - 可在会话、侧聊（side chats）和 Command Center 任务之间切换，同时保留实时输出与编辑器状态（#66555、#66565、#66586、#66599）。
  - 后续“Use numeri...”内容被截断，无法确认。

---

## 社区热点 Issues（10 条）

1. **#63226** [OPEN] ChatGPT Web 新“临时限额”错误阻断 Pro 用户所有既有会话（2026-11-22 起，评论 20）
   评论数最高，跨越数周未解决，直接影响 Pro 用户日常可用性。https://github.com/openai/codex/issues/63226
2. **#59432** [OPEN] 全新 Pro 会话在一次运行后即触发“最大会话长度”（👍3）
   新建会话即不可用，指向上下文/限额逻辑缺陷，社区有认同。https://github.com/openai/codex/issues/59432
3. **#48683** [OPEN] ChatGPT Web 会话间歇性阻断、加载会话变成错误（评论 8）
   同类 Web 会话故障的早期报告，说明问题长期反复出现。https://github.com/openai/codex/issues/48683
4. **#64921** [OPEN] Codex App 卡在“Reconnecting”循环并间歇报“Selected model is at capacity”
   Windows + Pro 环境下的连接与容量错误，影响日常使用。https://github.com/openai/codex/issues/64921
5. **#60521** [OPEN] Windows：Chrome 157 密码与 Cookie 导入失败（“unsupported Chrome key data”）
   Windows 浏览器数据导入类问题的代表性样本。https://github.com/openai/codex/issues/60521
6. **#53196** [OPEN] node_repl 每次信号关闭在 TMPDIR 留下空 .tmp 目录（macOS 上累积数千个）
   本地进程资源泄漏，影响长期使用体验。https://github.com/openai/codex/issues/53196
7. **#38877** [OPEN] Windows：Codex 运行使 node.exe 虚拟内存达约 55 GB 并崩溃/重启
   严重稳定性问题，可能造成系统级影响。https://github.com/openai/codex/issues/38877
8. **#67223** [OPEN] Codex App 反复忽略 AGENTS.md 与既有确认，生成 Markdown 而非请求的 GitHub 报告
   今日新报，涉及指令遵循与模型行为一致性。https://github.com/openai/codex/issues/67223
9. **#67222** [OPEN] 应用维护期间 Codex 安全拒绝不一致，/feedback 权限校验失败
   今日新报，涉及安全拒答策略与反馈通道。https://github.com/openai/codex/issues/67222
10. **#67146** [CLOSED] Windows：提权沙箱未能传播工作区 ACL（codex-cli 0.177.1）
    今日创建并关闭，与最新版本直接相关，体现沙箱问题响应较快。https://github.com/openai/codex/issues/67146

---

## 重要 PR 进展（10 条）

1. **#67159** 在 exec-server 中保持 stdin 写入顺序，避免并发分发打乱 `process/write` 到达顺序。https://github.com/openai/codex/pull/67159
2. **#67096** 在重叠的 macOS Seatbelt 授权间保留写限制，防止更宽的授权越过嵌套保护。https://github.com/openai/codex/pull/67096
3. **#67107** 将命令级环境变量设置推迟到受沙箱的凭据文件子进程，避免影响可执行文件加载。https://github.com/openai/codex/pull/67107
4. **#67130** 沙箱元数据无法解析时仍保持可写根目录可见。https://github.com/openai/codex/pull/67130
5. **#67125** 通过 Responses WebSockets 转发 turn 提交者的会话归因信息。https://github.com/openai/codex/pull/67125
6. **#67076** 按模型可配置技能目录（skill catalog）布局，读取 `skills.catalog_layout` 与模型元数据。https://github.com/openai/codex/pull/67076
7. **#67075 / #67074** 度量首轮等待启动 WebSocket 预热的时间；若首轮先到达则跳过推测性预热。https://github.com/openai/codex/pull/67075 · https://github.com/openai/codex/pull/67074
8. **#67066** 在 Local 与 Cloud 会话间共享模型默认值（模型与推理强度）。https://github.com/openai/codex/pull/67066
9. **#67060** TUI 重连失败后提供重试与退出选项，减少需重启应用的情况。https://github.com/openai/codex/pull/67060
10. **#66998** 为 Linux musl 发行包保留基线 x86-64 兼容性（兼容无 AVX/BMI2 的 CPU）。https://github.com/openai/codex/pull/66998

> 另：#67142（Dot 图像重连测试使用固定 fixture 认证）、#67077（接受未知质量值的图像响应）等测试/健壮性修复同日合入。

---

## 功能需求趋势

基于所给 Issues，社区关注方向集中在：

- **会话稳定性与限额管理**：Web/Work 会话加载失败、消息限额、最大会话长度、账户级限制等反复出现，是当前最高频议题（如 #63226、#59432、#48683、#52361、#59428）。
- **连接与容量可靠性**：重连循环、model at capacity、workspace 路由超时、流中断（#64921、#59430）。
- **沙箱与权限**：Windows ACL 传播、macOS Seatbelt 写限制（对应 PR 侧同步修复）。
- **Windows 平台体验**：Chrome 数据/密码/Cookie 导入失败、内存暴涨（#60521、#61805、#60827、#43945、#38877）。
- **指令遵循与模型行为一致性**：AGENTS.md 被忽略、安全拒答不一致（#67223、#67222）。
- **本地资源卫生**：临时文件累积、进程内存泄漏（#53196）。

---

## 开发者关注点

- **长期未解的 Web/Work 故障最伤用户信任**：多条由同一用户密集提交的会话/限额问题跨越 9 月至 12 月仍在更新，Pro/Work 用户的实际工作被阻断（#63226、#48683、#59428、#52361）。
- **Windows 端问题重复且分散**：Chrome 导入失败在不同版本、不同错误信息下反复出现，缺乏统一修复信号（#60521、#61805、#60827、#43945）。
- **稳定性优先级高**：内存暴涨导致系统重启（#38877）、重复重连循环（#64921）对本地开发流影响大。
- **对沙箱与权限精确性的诉求**：PR 侧大量围绕 Seatbelt、ACL、环境变量隔离的细粒度修复，说明安全边界是持续投入点。
- **云/本地一致性**：开发者希望模型默认值、会话状态在 Local 与 Cloud 间保持一致（对应 PR #67066、启用 side chat/Command Center 的新特性）。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-11

## 今日速览

今日发布 nightly 版本 v0.75.0-nightly.20261211，主要修复错误报告写入共享临时目录、POSIX 路径规范化中反斜杠丢失两类核心问题。社区侧，子代理（subagent）可靠性仍是绝对焦点：MAX_TURNS 被误报为成功、通用代理挂起、浏览器子代理失败等多个 P1 缺陷持续更新。同时，今日新增两条高价值缺陷报告（命令钩子超时挂起、FIFO 阻塞）已同步出现对应修复 PR。

---

## 版本发布

**v0.75.0-nightly.20261211.g3b93d2ada**

- `fix(core)`: 错误报告不再写入共享临时目录，避免多实例间的互相干扰（PR #30088）
- `fix(core)`: 路径规范化时保留 POSIX 路径中的字面反斜杠

发布日期：2026-12-11

---

## 社区热点 Issues（10 条）

1. **#22323 [P1] 子代理 MAX_TURNS 恢复被误报为 GOAL 成功**
   `codebase_investigator` 在未做任何分析即触及回合上限的情况下，仍返回 `status: "success"` 与 `Termination Reason: "GOAL"`，真实中断被掩盖。这是最被关注的缺陷（14 条评论），直接影响用户对子代理结果的信任。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [P1] 通用代理挂起**
   CLI 一旦交由 generalist agent 处理即无限挂起，作者表示等待长达一小时，简单如创建文件夹也会卡死。8 条评论、8 个 👍，是所有条目中点赞最高的问题之一，属高频用户阻塞。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#19873 [P2] 依赖模型的 bash 亲和力：零依赖 OS 沙箱与执行后意图路由**
   提出利用 Gemini 3 模型原生以 bash 工具链（grep/cat/sed/awk）探索代码的特性，配套沙箱化执行方案。9 条评论，是方向性讨论中最受重视的提案。
   https://github.com/google-gemini/gemini-cli/issues/19873

4. **#21968 [P2] Gemini 不主动使用 skills 与子代理**
   作者反馈模型只有在被显式指令时才调用自定义 skills 和子代理，做相关任务时不会自主选用。这直接关系到多代理架构的实际价值，7 条评论。
   https://github.com/google-gemini/gemini-cli/issues/21968

5. **#22745 [P2] 评估基于 AST 的文件读取、搜索与映射**
   作为 EPIC 跟踪，研究 AST 感知工具能否以单次调用精确读取方法边界、减少回合数。与 #22746（推荐以 tilth / glyph 为起点）形成一对。
   https://github.com/google-gemini/gemini-cli/issues/22745

6. **#22267 [P2] 浏览器代理忽略 settings.json 覆盖项**
   全局或项目级 `settings.json` 中的 `maxTurns` 等配置被 Browser Agent 完全忽略，与 `AgentRegistry` 的预期行为不符。
   https://github.com/google-gemini/gemini-cli/issues/22267

7. **#21983 [P1] Wayland 下浏览器子代理失败**
   Linux Wayland 环境中 browser subagent 直接报错退出，属平台兼容性阻塞问题。
   https://github.com/google-gemini/gemini-cli/issues/21983

8. **#22672 [P2] 代理应停止/抑制破坏性行为**
   模型在复杂 git 操作中可能使用 `git reset` 或 `--force` 等命令，即使存在更安全的替代方案；涉及 DB 等资源维护时同样存在风险。安全方向的代表性议题。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **#30725 [待分诊] 命令钩子超时存在死代码 SIGKILL 升级，且从不杀灭后代进程**
   今日新提交。`hookRunner.ts` 中超时清理路径的两处缺陷：5 秒 SIGKILL 检查 `!child.killed` 实为死代码，且无法终止子进程树，导致 CLI 挂起。
   https://github.com/google-gemini/gemini-cli/issues/30725

10. **#30749 [待分诊] read_file 在 FIFO 上永久挂起**
    今日新提交。读取无写端的命名管道时会永久阻塞，且每次挂起占用一个 libuv 线程池线程，4 次后进程内所有异步 fs 调用全部停滞。
    https://github.com/google-gemini/gemini-cli/issues/30749

---

## 重要 PR 进展（10 条）

1. **#30753 `fix(core)`: 命令钩子超时时终止整个进程树**
   与 #30725 对应。POSIX 下钩子改为在独立进程组中运行，超时通过 `killProcessGroup` 停止；同时修正 `child.killed` 判据导致的 SIGKILL 升级失效。
   https://github.com/google-gemini/gemini-cli/pull/30753

2. **#30754 `fix(core)`: `read_file` 不再阻塞于 FIFO**
   与 #30749 对应。非普通文件直接返回错误，安全读取改用 `O_NONBLOCK` 打开，避免阻塞 libuv 线程池。
   https://github.com/google-gemini/gemini-cli/pull/30754

3. **#30736 [P1] `fix(core,cli)`: `/bug` 报告纳入有界、脱敏的子代理上下文**
   为 `/bug` 附带关联、有界且经脱敏的子代理诊断信息，并补全子代理记录元数据与 `agentId` 关联缺口，使子代理内部失败可被维护者定位。
   https://github.com/google-gemini/gemini-cli/pull/30736

4. **#30731 [P1] `fix(core)`: 阻止 InvalidStream 与钩子终止的回合落入 checkNextSpeaker**
   避免 `processTurn()` 在 `InvalidStream`、`AgentExecutionStopped`、`AgentExecutionBlocked` 等终止事件后继续触发 `checkNextSpeaker()`，从而消除无界的“请继续”循环。
   https://github.com/google-gemini/gemini-cli/pull/30731

5. **#30751 `fix(cli)`: 清理窗口标题与确认队列中的终端控制序列**
   修复 `computeTerminalTitle()` 在 `ui.dynamicWindowTitle` 关闭时提前返回、未做转义剥离的问题，属输出安全加固。
   https://github.com/google-gemini/gemini-cli/pull/30751

6. **#30750 [P2] `fix(core)`: 后台 PID 解析跳过无法识别的非数字行**
   修复非数字行被解析为 `NaN` 后以 `Background PIDs: NaN, <pid>` 形式回传给模型的问题。
   https://github.com/google-gemini/gemini-cli/pull/30750

7. **#30747 `fix(sdk)`: 序列化 undefined 与 bigint 工具返回值**
   `SdkToolInvocation.execute()` 直接将返回值交给 `JSON.stringify`，而签名允许 `Promise<unknown>`，副作用工具的 `undefined` 返回值与大整数会破坏工具调用。
   https://github.com/google-gemini/gemini-cli/pull/30747

8. **#30748 `fix(core)`: shell 注释与续行解析对齐 bash 词边界**
   使 `tree-sitter-bash` 下注释起始位置与命令结束判断遵循 bash 规则（换页符、垂直制表符、回车均视为词分隔），提升命令检查准确性。
   https://github.com/google-gemini/gemini-cli/pull/30748

9. **#30752 `ci`: `/patch` 发布触发器增加评论者关联校验**
   指出 `release-patch-0-from-comment.yml` 是仓库中唯一未用 `author_association` 保护特权步骤的 `issue_comment` 工作流，补上发布权限门槛。
   https://github.com/google-gemini/gemini-cli/pull/30752

10. **#30535 [P2] `feat(cli)`: 非交互模式支持 `/skill-name` 并刷新关联 skills**
    延续 #21758、#25327 的交互式 skill 激活能力，补齐 #21165 剩余缺口：在 `handleSlashCommand` 中注册 `SkillCommandLoader` 并处理 `activate_skill` 结果。
    https://github.com/google-gemini/gemini-cli/pull/30535

---

## 功能需求趋势

- **子代理体系成熟化**：Isuses 中 `area/agent` 标签占据压倒性比例，涵盖本地子代理 Sprint（#20195）、仓库内示例代理策展（#18283）、codebase investigator 改进（#18282）等，说明多代理架构正处于密集打磨期。
- **AST 感知的代码理解**：EPIC #22745 与 #22746 明确探索以 AST 工具减少回合数、提升方法边界读取精度，并点名 tilth、glyph 作为起点。
- **沙箱与执行安全**：零依赖 OS 沙箱（#19873）、抑制破坏性命令（#22672）、“就地意图路由”构成一条清晰的安全执行主线。
- **浏览器代理健壮性**：会话接管与锁恢复（#22232）、配置覆盖（#22267）、Wayland 兼容（#21983）显示 browser agent 正从可用走向可靠。
- **Skill 与子代理的自主调用**：#21968 与 #30535 共同指向同一目标——让模型在合适时机主动使用 skills 与子代理，而非依赖显式指令。

---

## 开发者关注点

- **挂起与卡死是最痛的问题**：通用代理无限挂起（#21409）、命令钩子超时无法杀灭进程树（#30725）、FIFO 阻塞线程池（#30749）——三者形态不同但后果一致，均是 CLI 完全失去响应。
- **静默失败掩盖真实状态**：子代理 MAX_TURNS 被报告为成功（#22323）属于结果可信度问题，比崩溃更难察觉，社区讨论度最高。
- **配置不生效的挫败感**：`settings.json` 覆盖被忽略（#22267）、`~/.gemini/agents/` 下符号链接不被识别（#20079），都属于“以为配置了但没生效”的隐性成本。
- **工具数量与上下文边界**：超过 128 个工具触发 400 错误（#24246），以及模型在随机目录生成临时脚本（#23571），反映工具作用域与环境整洁度需更精细的控制。
- **平台与环境适配**：WSL2 图片粘贴失效（#30516）、Wayland 下浏览器代理失败（#21983），说明非主流桌面环境下仍有明显缺口。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-11）

## 今日速览

今日发布 4 个连续迭代版本（v1.0.125-2 至 v1.0.125-5），集中在认证稳定性、MCP 连接器体验和 ACP 会话交互上。社区侧，Windows 平台问题集中爆发：进程风暴、`pwsh.exe` 启动失败、扩展路径前缀不统一等多个新 Issue 同日出现。MCP OAuth 令牌复用与缓存会计异常仍是长期未解的高频痛点。

## 版本发布

**v1.0.125-5**
- 修复：在 CLI 中切换 GitHub 账户时重复出现的策略撤销警告。

**v1.0.125-4**
- 新增：ACP 客户端可在 Copilot 活跃回合中发送后续消息，无需取消或重启会话。
- 修复：浏览器中重新授权连接器后，会话保持在已切换的 GitHub 账户上；Gemini 会话不再因 HTTP 400 报错失败（摘要不完整）。

**v1.0.125-3 / v1.0.125-2**（内容一致）
- 新增：macOS 沙箱支持按前缀允许 Mach 服务查询、按名称或前缀注册全局 Mach 服务；在 `/config mcp` 中对连接器按 `i` 可查看文档及上游 MCP 端点。
- 改进：已认证的远程客户端能力（摘要不完整）。

链接：[releases](https://github.com/github/copilot-cli/releases)

## 社区热点 Issues（10 条）

1. **#5611 [OPEN] macOS 上 Microsoft Entra 登录窗口无法输入**（14 条评论）— 键盘与粘贴在登录窗口中完全失效，阻断企业用户登录，评论数最高，为当日最热问题。[链接](https://github.com/github/copilot-cli/issues/5611)

2. **#2627 [OPEN] 可配置系统提示词，削减固定 token 开销**（27 👍）— 系统提示词约 20,500 tokens + 工具定义约 8K，占 200K 上下文的近 10%。获赞最多，说明 token 成本是社区核心关切。[链接](https://github.com/github/copilot-cli/issues/2627)

3. **#4695 [OPEN] HTTP MCP 的 OAuth 令牌跨会话无法可靠复用**（6 条评论）— 重复缓存键导致反复重新认证，影响所有使用 OAuth MCP 服务器的用户。[链接](https://github.com/github/copilot-cli/issues/4695)

4. **#4681 [OPEN] MCP OAuth 登录后 initialize 请求缺失 User-Agent**（3 条评论）— 忽略用户配置的自定义请求头，破坏依赖请求头的远程 MCP 服务。[链接](https://github.com/github/copilot-cli/issues/4681)

5. **#5664 [OPEN] Opus 5.5 最终答案被隐藏**（3 条评论）— `narration` 块被当作推理内容展示，1.0.118 起 `task_complete` 摘要不再复述答案，用户"看不到回答"的体验问题严重。[链接](https://github.com/github/copilot-cli/issues/5664)

6. **#5734 [OPEN] 启用 tgrep 后每分钟约 30 个进程启停**（新提交）— Windows 上 `CreateProcessW` 争抢 OS push lock，单次创建可阻塞 3-5 秒，6 个会话时明显劣化性能。[链接](https://github.com/github/copilot-cli/issues/5734)

7. **#5724 [OPEN] Windows 上 `pwsh.exe` 每次启动约 20 秒后失败**（os error 1223）— hooks 与 shell 工具受影响，而 git/gh 正常，指向权限或策略拦截，影响 Windows 插件生态。[链接](https://github.com/github/copilot-cli/issues/5724)

8. **#5737 [OPEN] Windows 扩展长度路径（`\\?\`）未归一化**（新提交）— 同一目录在 Sessions 标签与 `/resume` 中显示为两种形式，影响恢复体验。[链接](https://github.com/github/copilot-cli/issues/5737)

9. **#5741 [OPEN] 仅用 BYOK 仍扣减 premium request / AI Credits 余额**（新提交，待分诊）— 涉及计费准确性问题，若成立将直接影响采用自建模型提供方的团队。[链接](https://github.com/github/copilot-cli/issues/5741)

10. **#5740 [OPEN] 外部插件 MCP 服务器加载成功但 skill 未出现在 `/skills`**（新提交，待分诊）— 插件能力部分不可用，影响插件开发者的功能完整性。[链接](https://github.com/github/copilot-cli/issues/5740)

> 补充关注（已关闭，值得跟踪后续）：#5675 自动压缩在静态上下文占满阈值时反复触发（1.0.86→1.0.108 回归）；#5636 OAuth 短时令牌过期时连接断开、工具丢失；#5102 沙箱 git 无法使用非 Copilot 身份凭据。

## 重要 PR 进展

过去 24 小时内无 PR 更新（共 0 条），本节无内容。

## 功能需求趋势

- **上下文与 token 经济性**：#2627（可配置系统提示词）与 #5675（自动压缩抖动）共同指向"上下文预算可控"这一主线。
- **MCP / OAuth 认证工程化**：#4695、#4681、#5636、#3039 集中暴露令牌缓存键、请求头、令牌刷新时序、无浏览器环境授权等问题，MCP OAuth 是当前最密集的缺陷区域。
- **安全边界与信任模型**：#5705 提出文件夹信任应按内容而非按目录判定，仓库 hooks 与工作区 MCP 变更后应重新确认。
- **Windows 平台专项修复**：进程管理、路径归一化、Unicode 配置路径、PowerShell 启动等，Windows 相关 Issue 在今日更新中占比显著。
- **插件与技能发现**：#5740 反映插件声明技能未被正确暴露，插件生态的可发现性需要完善。
- **模型行为一致性**：#5664（Opus 5.5 答案隐藏）、#5161（Gemini 缓存计量异常）显示新模型接入后的输出呈现与遥测准确性需要校验。

## 开发者关注点

- **认证流程的确定性**：账户切换、连接器重授权、策略撤销提示反复出现；浏览器授权后身份需保持已切换账户。与今日 v1.0.125-4/-5 的修复方向一致。
- **MCP 远程连接的可靠性**：令牌复用失败、请求头缺失、短时令牌过期导致工具静默消失，是集成第三方 MCP 服务时的主要阻塞点。
- **Windows 平台体验**：进程风暴带来的性能损耗、`pwsh.exe` 启动失败、路径两种表示并存、非 ASCII 配置路径下 Browser Use 激活失败，均对日常使用造成实质影响。
- **BYOK 成本透明度**：#5741 指出仅使用自有模型提供方时仍扣减额度，开发者需要可预期的计费行为与本地用量核对手段。
- **输出可见性**：最终答案被当作推理内容隐藏并需用户追问，直接损害对 CLI 结果的信任。

> 说明：部分 release 条目与 Issue 摘要原文被截断，本日报仅依据可见内容归纳，未作补全。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

# Kimi Code CLI 社区动态日报（2026-12-11）

## 今日速览

过去 24 小时内，仓库无新版本发布，也无新增或更新的 Issue。唯一动态是一则由社区贡献者提交并被关闭的 PR #1669，聚焦于 Web UI 中 WebSocket 重连体验的改进。整体来看，今日社区活动处于低谷，可关注的信息有限。

## 版本发布

过去 24 小时无新版本发布。

## 社区热点 Issues

过去 24 小时内无更新或新增的 Issue，本部分无内容。

## 重要 PR 进展

**1. PR #1669 [已关闭] fix(web): 改进 Web UI 中的 WebSocket 重连体验**
- 作者：zgat
- 创建：2026-03-31 ｜ 更新：2026-12-11 ｜ 👍 0
- 链接：MoonshotAI/kimi-cli PR #1669
- 内容：针对 Web UI 的 WebSocket 重连体验进行修复/优化。该 PR 已关闭，提交说明为贡献模板内容，未包含具体技术实现细节。该 PR 创建于 2026 年 3 月，直至今日才发生状态更新，历时较长。

> 说明：由于过去 24 小时仅有 1 条 PR 更新，无法按要求挑选 10 个重要 PR，此处如实反映全部可用信息。

## 功能需求趋势

本周期内无可用 Issue 数据，无法从社区反馈中提炼功能方向趋势。仅从今日 PR 可见，Web UI 的连接稳定性（WebSocket 重连）是近期被触及的一个工程点，但单一数据点不足以构成趋势判断。

## 开发者关注点

可用数据仅有一条已关闭 PR，无法形成对开发者痛点或高频需求的可靠总结。建议后续在 Issue 与 PR 数据量恢复后再做归纳分析。

---

**数据完整性说明**：本日报严格基于所提供数据生成。今日 Releases、Issues 均为空，PR 仅 1 条且摘要为模板文本，因此部分章节内容有限。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报（2026-12-11）

## 1. 今日速览

今日无新版本发布，社区活动集中在 v2 桌面端稳定性与兼容性问题上：旧 CPU 缺少 SSE4.2 导致启动崩溃（#59461）已关闭并推进修复与文档补全。同时，NUL 字节污染请求、Windows 路径大小写撕裂项目身份等长期复现问题仍在推进修复 PR，Code Mode 与子代理能力成为 PR 端的主要演进方向。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues

1. **#59461 [CLOSED] 启动崩溃（Error 134 / 缺少 SSE4.2）** — 桌面端新 Bun 运行时要求 SSE4.2，老 CPU 上直接崩溃，14 条评论为当日最高。已关闭，配套修复与文档 PR 同日出现。
   https://github.com/anomalyco/opencode/issues/59461

2. **#59293 [OPEN] 子代理 sessionID 续接始终失败** — 任何 sessionID 都被解析为 "ses"，返回 "Subagent session not found"，新建子代理正常。影响多步子代理工作流，已 triaging。
   https://github.com/anomalyco/opencode/issues/59293

3. **#54801 [OPEN] MiniMax M3.1 Flash Preview 无思考深度变体** — 模型目录声明五级 reasoning-effort，OpenCode 解析出零个变体，TUI 无法选择思考深度。已复现。
   https://github.com/anomalyco/opencode/issues/54801

4. **#52501 [OPEN] Windows 路径大小写敏感性撕裂项目身份** — 同一项目以不同大小写打开会生成第二个空项目，会话列表为空并重复初始化 MCP/插件。
   https://github.com/anomalyco/opencode/issues/52501

5. **#58354 [OPEN] shell 输出含 NUL 字节导致会话报废** — Venice AI 兼容端点对含 NUL 的请求返回 400 "Invalid request parameters"，二进制 stdout 即可触发。已有对应修复 PR #70016。
   https://github.com/anomalyco/opencode/issues/58354

6. **#69691 [CLOSED] pty 守护进程重启后 100% CPU 空转** — 更新结论修正为 fork 出的终端子进程卡在 glibc post-fork 栈回收阶段，而非守护主循环。已关闭。
   https://github.com/anomalyco/opencode/issues/69691

7. **#69729 [CLOSED] v1→v2.5.1 升级后旧会话键丢失/不可访问** — 用户跨项目保存的会话 ID 升级后失效，属于升级迁移风险。已关闭。
   https://github.com/anomalyco/opencode/issues/69729

8. **#69998 [OPEN] 桌面 2.5.1 缺 DeepSeek V4 Pro** — OpenCode Go 目录 API 已列出该模型，但模型选择器缺失；V4.1 Flash 正常显示。影响新模型可用性。
   https://github.com/anomalyco/opencode/issues/69998

9. **#51308 [OPEN] TUI 工具调用默认展开设置（👍9）** — 当日点赞最高需求，希望 `cli.json` 提供选项，让已完成的工具调用默认展开显示。
   https://github.com/anomalyco/opencode/issues/51308

10. **#55087 [CLOSED] 允许 Code Mode execute 调用内置工具（👍8）** — 让 `shell`、`read`、`grep`、`glob`、`edit`、`write` 可从 Code Mode 中调用，已关闭，反映 Code Mode 能力扩展诉求。
    https://github.com/anomalyco/opencode/issues/55087

其他值得关注：#69738（macOS 助手消息间歇性丢空格）、#69731（自签 TLS 轮换后证书错误复现）、#66491（桌面恢复 Projects 侧栏）、#68716（Token 用量面板）、#66993（iOS `/goal` 粘贴文本返回 500）。

## 4. 重要 PR 进展

1. **#70030 [CLOSED] 保留最大步数最后一步的 tool choice** — 修复 `SessionRunnerLLM` 在最后一步设置 `toolChoice` 的问题，关闭 #70021。
   https://github.com/anomalyco/opencode/pull/70030

2. **#70023 [CLOSED] 最大步数最后一步保留缓存** — 与 #70030 同源，修复步数封顶代理末步缓存行为。
   https://github.com/anomalyco/opencode/pull/70023

3. **#70027 [OPEN] 对不支持 CPU 给出解释而非裸 Illegal instruction** — 针对 Bun 需 SSE4.2/POPCNT（x64）及 AVX（Intel Mac）的要求，改善老 CPU 报错信息，关闭 #70026。
   https://github.com/anomalyco/opencode/pull/70027

4. **#70028 [OPEN] 文档补充最低 CPU 要求** — 关联 #70026 与 #59461，填补 OpenCode 未声明最低 CPU 的空白。
   https://github.com/anomalyco/opencode/pull/70028

5. **#69949 [OPEN] Code Mode 新增后台任务 wait 工具** — 新功能，关联被挂起的 #69471（`opencode run` 有界后台等待），后者需等此前置合并。
   https://github.com/anomalyco/opencode/pull/69949

6. **#68714 [OPEN] 存储凭据覆盖 provider 配置时给出警告** — `opencode.db` 中 credential 优先于 `provider.<id>.options.apiKey`/`accessToken`/`authToken`，当前静默覆盖，关闭 #58394。
   https://github.com/anomalyco/opencode/pull/68714

7. **#70016 [OPEN] 剥离出站请求中的 NUL 字节** — 修复 #58354，tool 输出（如 shell 二进制 stdout）含 NUL 时导致上游 400。
   https://github.com/anomalyco/opencode/pull/70016

8. **#70020 [OPEN] 重新绑定前废弃挂起的 OAuth 尝试** — 修复客户端异常消失（如 `kill -9`）后 OAuth 状态残留，关闭 #70008。
   https://github.com/anomalyco/opencode/pull/70020

9. **#69730 [OPEN] 为会话展示的媒体建立索引** — 新增服务端索引，替代 #69354，基于 #67909。
   https://github.com/anomalyco/opencode/pull/69730

10. **#69570 [OPEN] 重写 explore 子代理描述聚焦广泛扫描** — 调整内置 explore 子代理描述，引导其用于大范围搜索场景。
    https://github.com/anomalyco/opencode/pull/69570

其他：#70018（blob 目录迁移容忍 readdir 异常，已关闭）、#69991（CLI-Rust 从导航余量向上滚动时重新启用粘性滚动，已关闭）、#70019（浏览器技能文档，纯文档）、#70024（`packages/ai` README 更新，已关闭）。

## 5. 功能需求趋势

- **桌面端能力补齐**：Projects 侧栏回归与项目右键菜单（#66491）、Token/用量面板（#68716）、Review 面板开关修复（#69989）——v2 桌面端功能成熟度是当前焦点。
- **Code Mode 与内置工具打通**：允许 Code Mode 调用 shell/read/grep 等（#55087）、新增后台任务 wait 工具（#69949）——代理编排能力持续扩展。
- **TUI/输入体验**：工具调用默认展开（#51308，👍9）、Web 端提示输入框可展开以支持长多行请求（#69954）。
- **模型目录与新模型接入**：MiniMax 思考深度变体解析（#54801）、DeepSeek V4 Pro 缺失（#69998）——多模型/推理强度配置的正确性受关注。
- **跨平台一致性**：Windows 路径大小写（#52501）、Windows 桌面 Review 面板（#69989）、iOS `/goal` 报错（#66993）、Nix flake 哈希过期（#69641）。

## 6. 开发者关注点

- **兼容性与升级风险**：老 CPU 因 Bun 要求 SSE4.2/POPCNT/AVX 直接崩溃（#59461），且最低 CPU 要求此前无文档说明（#70028）；v1→v2 升级造成旧会话键丢失（#69729），迁移路径需更稳健。
- **静默失败与错误信息质量**：子代理 sessionID 被截断为 "ses"（#59293）、NUL 字节导致通用 400（#58354）、证书错误需提示后台服务（#70010）、CPU 指令集报错需可读化（#70027）——社区反复要求"失败要说清楚"。
- **复现类 Bug 积压**：多条标注 `reproduced` 的 Issue（#54801、#58354、#52240、#69641）长期 OPEN，涉及插件热重载 Bun 模块缓存、Windows 路径身份键等底层设计问题。
- **性能与资源**：pty 守护进程空转 100% CPU（#69691）虽已关闭，但暴露进程生命周期管理隐患；模型目录解析出零变体（#54801）直接影响用户可选配置。
- **贡献活跃度**：bot 与核心贡献者（rekram1-node、neriousy）在步数封顶、缓存、CPU 兼容、文档等方向快速迭代，Code Mode 为当前主线。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 — 2026-12-11

## 1. 今日速览

今天 Pi 发布 v1.9.1，推出 Radius 会员体系（从 Inference 起步），并在系统提示中新增 `model` 段以标明当前请求的模型，用于修复 Qwen4 35B A3B 被跳过的问题。社区侧，Windows 使用体验（#7547）以 103 条评论继续成为最热讨论，同时 TUI 渲染性能成为 PR 集中的修复方向；另有多个 p0 级缓存与上下文问题被处理或关闭。

---

## 2. 版本发布

**v1.9.1**

- **新增**：发布 Radius memberships，Radius 以 Inference 为起点对 Pi 进行扩展（详见官方说明）。
- **变更**：系统提示新增 `model` 段，标明请求发往的模型，并随模型切换更新；此前缺少该信息会导致 Qwen4 35B A3B 被跳过。

链接：github.com/badlogic/pi-mono

---

## 3. 社区热点 Issues（10 条）

1. **#7547 [OPEN] [Windows] 如何在 Windows 上使用 Pi、遇到了哪些问题？** — 103 条评论
   动机是 Windows 上有大量开发者，但 Pi 在 Windows 上的运行方式过多，难以确定投入方向（修 bug、写文档等）。社区讨论最集中的平台体验议题。
   https://github.com/earendil-works/pi/issues/7547

2. **#7730 [OPEN] [bug] macOS 长会话 CPU 占用过高** — 31 评论 / 👍12
   报告 CPU 占用在 50–110% 之间波动、内存 600–800MB，疑似与上下文大小相关，是长会话稳定性的高关注度问题。
   https://github.com/earendil-works/pi/issues/7730

3. **#9549 [OPEN] [inprogress] [fullscreen] 大体量 transcript 每帧重渲染，resize 时全量重发，单核跑满** — 22 评论
   在 Windows 11 / Windows Terminal 环境下复现，已由本地 agent 代拟并验证（`pi -ne`），是 TUI 性能问题的代表。
   https://github.com/earendil-works/pi/issues/9549

4. **#10287 [OPEN] [bug] `getContextUsage()` 在网络错误重试后严重高估上下文** — 10 评论 / 👍3
   一次可重试的网络错误使统计从约 42k tokens 跳到 330,081 tokens，会直接影响压缩与上下文决策。
   https://github.com/earendil-works/pi/issues/10287

5. **#12367 [CLOSED] [bug, prio:p0] OpenAI 丢弃 reasoning items（prefix_mismatch）** — 8 评论
   升级 1.6.0 后间歇出现该错误，提示 "OpenAI dropped 4 reasoning items: prefix_mismatch"，属于影响推理连续性的 p0 问题，已关闭。
   https://github.com/earendil-works/pi/issues/12367

6. **#10702 [CLOSED] llama.cpp provider 缺失分级 reasoning_effort，并在卸载时丢失 thinking** — 8 评论 / 👍4
   在 #9528 之后仍有两处缺口：分级 effort 被忽略、卸载模型时 thinking 丢失。已关闭。
   https://github.com/earendil-works/pi/issues/10702

7. **#5751 [CLOSED] 扩展 API 的 `sendUserMessage()` / `sendMessage()` 不返回 Promise，print 模式下变成 fire-and-forget** — 5 评论
   `await` 立即返回（约 1ms）而不等待 agent 完成，对扩展开发者影响明显，已关闭。
   https://github.com/earendil-works/pi/issues/5751

8. **#12749 [CLOSED] Windows 上强制关闭 pi 宿主后，MCP stdio server 永不被回收** — 5 评论
   宿主被强杀后，它启动的 stdio MCP server 及其子进程会残留，`packages/mcp` 无法清理，已关闭。
   https://github.com/earendil-works/pi/issues/12749

9. **#12965 [OPEN] [prio:p0] google-ai-ultra 单账号会话大量 0% prompt cache 命中（整体约 46%）** — 4 评论
   运行在 pi-coding-agent 1.9.0，模型 gemini-4-neon，属于缓存命中率与成本相关的 p0 问题。
   https://github.com/earendil-works/pi/issues/12965

10. **#12547 [OPEN] [prio:p0] `/reload` 或 resume 时晚注册的工具改变系统提示中工具列表顺序，导致下一请求错过 prompt cache** — 3 评论
    工具定义之前的全部内容无法复用，Anthropic 还会丢弃此前的 thinking blocks，属于缓存与顺序稳定性问题。
    https://github.com/earendil-works/pi/issues/12547

（其他值得一提：#12770 共享 ModelRuntime 导致虚拟模型重复注册、扩展 ctx 失效；#13006 单条超大用户消息无法自动压缩；#13010 希望开箱即可选择支持的上下文窗口大小，👍5。）

---

## 4. 重要 PR 进展（10 条）

1. **#12969 [CLOSED] 在系统提示中命名模型（mitsuhiko）**
   新增 `<model>` 段，示例标明模型 id 与 provider，位于系统提示中并随模型切换更新。对应 v1.9.1 的变更项。
   https://github.com/earendil-works/pi/pull/12969

2. **#12992 [CLOSED] llama.cpp：提供模板 effort 等级，并为休眠/未加载模型保留 thinking**
   关闭 #10702，同时覆盖 #9016；修复分级 effort 被忽略与 thinking 丢失两处缺口。
   https://github.com/earendil-works/pi/pull/12992

3. **#12994 [CLOSED] llama.cpp：在 chat_template_kwargs 中随 enable_thinking 发送 effort 等级**
   是 #12992 的后续修复——llama.cpp 仅在该字段内接受 effort 设置。
   https://github.com/earendil-works/pi/pull/12994

4. **#13011 [CLOSED] durable：post-exit 宽限结束前先排空 stdio（修复 #12157）**
   事件循环被阻塞超过 `EXIT_STDIO_GRACE_MS` 时，stdout/stderr 会在管道仍有未读输出时被销毁；改为延后 post-exit 处理。
   https://github.com/earendil-works/pi/pull/13011

5. **#13007 [CLOSED] coding-agent：压缩单条超大用户输入的历史**
   修复新会话中单条超大用户回合无法压缩、报 "no safe history boundary" 的问题。
   https://github.com/earendil-works/pi/pull/13007

6. **#12991 [CLOSED] tui：regular 模式下复用屏幕上方未变化的行**
   此前每帧都会处理全部 transcript 行（每 80ms 一次工作指示器 tick 也会触发绘制），refs #6665、#9549。
   https://github.com/earendil-works/pi/pull/12991

7. **#12959 [CLOSED] tui：对流式 Markdown 增量词法分析，而非整条消息重复词法分析**
   `cachedTokens` 只在源码完全相同时命中，导致成本随消息长度线性增长，refs #6665。
   https://github.com/earendil-works/pi/pull/12959

8. **#12990 [CLOSED] tui：wrap / truncate / 合成时对独立字符跳过 `Intl.Segmenter`**
   ASCII、拉丁、标点、CJK、假名等自成语素字符逐字处理，仅含 mark、joiner、emoji 的片段走 segmenter，refs #6665。
   https://github.com/earendil-works/pi/pull/12990

9. **#13013 [OPEN] p4：登录导入跟随环境变量 API key，不再导入 OAuth 订阅**
   登录导入（onboarding 卡片）不再导入 OAuth 订阅，订阅需单独登录 roam；shell 环境中的 API key 会被复制进 vault 并保持同步。
   https://github.com/earendil-works/pi/pull/13013

10. **#13012 [OPEN] p4：在 composer 中召回历史消息（ERNDL-1657）**
    为 composer 增加召回能力以带回对话中较早的消息；限制是仅在 composer 为空时生效，有草稿时上下键仍用于移动光标。
    https://github.com/earendil-works/pi/pull/13012

（其他：#12971 p4/env/mac 各平台文件目录统一；#12984 修复流式回答分块稳定性；#12986 CI 通过 `test.sh` 在 macOS 上跑四套测试；#11957 让 `tool_search` 返回已声明的 MCP 工具；#12757 对齐 `/mcp` 登录 UI 与 `auth.provider` 服务器。）

---

## 5. 功能需求趋势

- **性能与渲染效率**：TUI 重渲染、整条 Markdown 重复词法分析、grapheme 切分是 PR 最集中的方向（#9549、#12959、#12990、#12991），并伴随 macOS 高 CPU（#7730）。Windows 平台体验作为独立大议题单独讨论（#7547）。
- **上下文管理可配置化**：希望开箱即可选择支持的上下文窗口大小（#13010）；借鉴 FreeHand 思路实现基于文件（.memory 类）的自动剪枝（#12954）；在 `session_before_compact` 之前增加 `session_prepare_compact` 钩子，让扩展能在压缩前取消或塑形输入（#12985）。
- **模型支持与思考等级控制**：llama.cpp 的分级 reasoning_effort（#10702）、Qwen 系列 thinking 等级被钳制或未设上限（#12996）、Neon 模型畸形响应未重试（#12987）。
- **Prompt 缓存命中率**：多个 p0 问题指向缓存（#12965、#12547），与系统提示结构、工具列表顺序密切相关。
- **扩展与子代理 API 语义**：扩展 API 的 Promise 语义（#5751）、共享 ModelRuntime 下虚拟模型重复注册与 ctx 失效（#12770），以及新出现的 Radius 会员与 `auth.provider` MCP 登录流程（#12757）。

---

## 6. 开发者关注点

- **平台支持不均衡**：Windows 上存在多种运行方式，MCP stdio 僵尸进程问题（#12749）与 fullscreen 渲染问题（#9549）说明 Windows 生态需要专门投入；macOS 长会话 CPU 问题（#7730）同样突出。
- **缓存与成本敏感**：开发者对 prompt cache 命中率、工具列表顺序稳定性极为敏感，相关 issue 多为 p0，且修复通常涉及系统提示结构这一全局性设计。
- **上下文统计与压缩的可靠性**：`getContextUsage()` 高估（#10287）、单条超大用户回合无法压缩（#13006）、压缩边界不安全，都直接影响长会话可用性。
- **provider 细节需精细对齐**：llama.cpp effort 字段位置、Qwen thinking 等级映射等"最后一公里"问题反复出现，需要按 provider 逐个校准。
- **扩展/子代理 API 的生命周期语义**：Promise 返回、ctx 失效、虚拟模型重复注册等表明扩展生态在并发与共享运行时场景下仍较脆弱；社区也在主动提出 hook 级别的扩展点（#12985）。

---

*说明：以上内容均取自 2026-12-11 提供的 GitHub 数据（releases、Issues、PRs），未做超出材料范围的推断。*

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 · 2026-12-11

## 今日速览

今日发布 **v0.29.9**、**Desktop v0.29.9** 与 **SDK TypeScript v0.1.50**（捆绑 CLI 0.29.9）。Web Shell 新增磁盘空间告警，会话增加服务端 `recencyAt` 排序；同时围绕 `qwen serve` 的性能与稳定性（Hosted Turn CPU 开销、会话分片、ACP 桥接卡死）出现了大批高热度讨论和 PR。

## 版本发布

- **v0.29.9**（CLI）：正式发布，release notes 内容极简。
- **desktop-v0.29.9**：修复 managed-agent 在 8 MiB 预算内对超过 60 KiB 的 Hosted Hook 输入分块处理（#19393）。
- **sdk-typescript-v0.1.50**：捆绑 CLI 0.29.9（由同分支源码构建）。
- 亮点：Web Shell 对守护进程数据目录、本地工作区和临时目录做低/临界磁盘空间告警，每 30 秒检查一次（#19842）；会话获得服务端维护的 `recencyAt` 排序。

## 社区热点 Issues

1. **#14724** [OPEN] Main CI failed：Managed Agent 门禁"未识别测试"，自 2026-10 持续至今，**665 条评论**，是最活跃的长尾追踪项，反映 CI 门禁噪音问题。https://github.com/QwenLM/qwen-code/issues/14724
2. **#19694** [OPEN][P1] Web UI 图片附件在 `wireApi:"responses"` 下被作为内部 `{type:"image"}` part 发送，导致永久 400 循环，会话不 `/clear` 无法恢复——P1 级可用性缺陷。https://github.com/QwenLM/qwen-code/issues/19694
3. **#19919** [CLOSED] `qwen serve` http-bridge 的 restore-settlement 隔离无排空期限，会永久阻塞新会话 create/load/resume 直至重启守护进程（0.29.9 环境报告）——当日创建并关闭，修复响应迅速。https://github.com/QwenLM/qwen-code/issues/19919
4. **#19733** [P2][性能] 提议降低单个常驻 Hosted Turn 的 MySQL 与 Java CPU 开销，二者共用主机时决定稳态 Turn 速率。https://github.com/QwenLM/qwen-code/issues/19733
5. **#19734** [P2][性能] 提议在流式模型输出时降低 Hosted Harness 主线程 CPU；密集流下 4 Turns/s 即饱和。https://github.com/QwenLM/qwen-code/issues/19734
6. **#19732** [CLOSED][P2] 目标在单 Harness 上稳定支持 4 冷 Hosted Turns/s；专用 RDS 布局下已实现 4–5 次/s，主线程 5/s 时达 0.99 vCPU P95。https://github.com/QwenLM/qwen-code/issues/19732
7. **#19476** [P1][重构] 追踪将 `qwen serve` 从 CLI 包（`packages/cli/src/serve`，被 197 个模块引用）拆为独立包，要求零行为变更。https://github.com/QwenLM/qwen-code/issues/19476
8. **#13617** [P2] 会话交接命令：在 actor 之间转移已绑定会话的记录所有者，承接 #13535/#13545 的 Workspace 角色机制。https://github.com/QwenLM/qwen-code/issues/13617
9. **#16332** [P3] 新增 OCI Generative AI 内置 provider 预设，按 CONTRIBUTING 的 Tier 1 流程先开 issue。https://github.com/QwenLM/qwen-code/issues/16332
10. **#18408** [OPEN] 夜间 CodeQL 扫描未完成，Security 标签页无法更新（javascript leg 被取消）。https://github.com/QwenLM/qwen-code/issues/18408
11. **#15109** [P2] Desktop 客户端任务通知无法开启：WebView 对临时 loopback 源拒绝通知权限。https://github.com/QwenLM/qwen-code/issues/15109
12. **#12059** [P3] vscode-ide-companion 远程 webview 失败模式补测（转发端口 Host 门禁、IPv6 CSP、Remote-SSH/WSL）。https://github.com/QwenLM/qwen-code/issues/12059

## 重要 PR 进展

1. **#19983** perf(serve)：在守护进程中为单工厂工作区引入按 ACP 子进程的有界会话分片，避免会话堆积在单线程子进程上。https://github.com/QwenLM/qwen-code/pull/19983
2. **#20006** perf(core)：消除大用量记录的全量 JS 回放回退（撕裂记录、裸 U+2028/2029、嵌套 `forkedFrom`、70 MiB 物理行等）。https://github.com/QwenLM/qwen-code/pull/20006
3. **#20030** perf(cli)：并行化独立会话校验，并为 `GET /standalone/sessions` 增加基于 ETag 的 304 快速路径。https://github.com/QwenLM/qwen-code/pull/20030
4. **#19999** fix(serve)：让被动 loop 唤醒在 managed 重定位时存活，同时不单独阻塞会话目录迁移。https://github.com/QwenLM/qwen-code/pull/19999
5. **#16771** fix(serve)：运行时关闭完成前保留会话所有权，关闭失败保持可见。https://github.com/QwenLM/qwen-code/pull/16771
6. **#19872** feat(serve)：为会话产物增加一等 `turnId`、单调 `revision` 与最多 100 条 `turnAttributions` 的跨轮次归因。https://github.com/QwenLM/qwen-code/pull/19872
7. **#19976** feat(managed-agent)：支持含嵌套 `SKILL.md` 资源的独立 Skill 归档导入（根级须有合法 `SKILL.md`）。https://github.com/QwenLM/qwen-code/pull/19976
8. **#19785** fix(cli)：一次性 headless 请求若在自动恢复后仍触达输出 token 上限，以退出码 1 报告；文本模式写 stderr，JSON/stream-json 另行处理。https://github.com/QwenLM/qwen-code/pull/19785
9. **#20021** fix(ci)：将 Harness 从 CodeQL JavaScript 扫描中拆分（并行两腿），并提高 Java 上限。https://github.com/QwenLM/qwen-code/pull/20021
10. **#20029** [CLOSED] fix(ci)：恢复 main 构建门禁并加固 Managed Agent 夹具，复用 ACP 导入合并、将行数上限降至 19,613。https://github.com/QwenLM/qwen-code/pull/20029
11. **#20022** fix(cli)：在交互式 TUI 选择对话框中启用鼠标点击与悬停（会话结束问卷等）。https://github.com/QwenLM/qwen-code/pull/20022
12. **#19943** fix(web-shell,cli)：关闭 #19849 合并时带入的六项输入历史审阅问题。https://github.com/QwenLM/qwen-code/pull/19943

## 功能需求趋势

- **`qwen serve` / 守护进程架构**：性能（#19732/#19733/#19734）、拆包（#19476）、会话分片与所有权管理是当前最集中的方向。
- **会话管理**：服务端 `recencyAt` 排序、`turnId` 归因（#19872）、会话交接（#13617）体现会话生命周期能力在持续补齐。
- **性能与延迟**：多个 P2 性能提议，聚焦单机 Hosted Turn 的 CPU 与吞吐。
- **IDE / 编辑器集成**：VS Code companion 远程场景（#12059）、Desktop 通知权限（#15109）仍有遗留。
- **Provider 扩展**：OCI Generative AI 预设（#16332）延续新模型/云厂商接入需求。
- **CI/安全**：CodeQL 夜间扫描失败（#18408）与门禁噪音（#14724）持续被追踪。

## 开发者关注点

- **CI 门禁噪音**：自动 bot 生成的大量 "Main CI failed" issue（如 #14724 累计 665 条评论）与 provisional 报告机制，显示区分真实回归与噪音仍是痛点。
- **P1 级可用性缺陷**：`qwen serve` 的会话阻塞（#19919）、Web UI 图片附件 400 循环（#19694）直接影响日常使用，需 `/clear` 或重启才能恢复。
- **版本一致性**：有报告指出自更新后 `qwenCodeVersion` 0.29.9 与已安装 `package.json` 0.29.8 不一致（#19919），提示自更新流程需关注。
- **性能可观测**：Hosted Turn 的 vCPU P95、Turn/s 等指标被明确量化，社区在推动可复现的性能基线。
- **平台兼容**：macOS、Windows 桌面、Remote-SSH/WSL 等跨平台问题仍有积压。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-11

> 数据来源：github.com/Hmbown/DeepSeek-TUI（实际条目链接指向 codewhale-hq/Codewhale）。过去 24 小时无新版本发布；8 条 Issue 全部关闭，15 条 PR 中 6 条处于 OPEN 状态。

---

## 1. 今日速览

今日无新 Release，但 v0.10.6 相关修复集中落地：TUI 会话恢复与持久化两处 P1 级 bug 均已关闭，发布流水线的完整性与签名校验被加固。新增的 6 个 OPEN PR 集中在会话角色、provider 目录探测、技能目录保留等核心能力上，社区提交流明显活跃。

---

## 2. 版本发布

无（过去 24 小时无新版本）。多条目以 `v0.10.6` 打标，显示该版本仍在密集修复阶段。

---

## 3. 社区热点 Issues（8 条，全部已关闭）

1. **#7755 [P1] TUI 恢复会话丢失工具卡片** — 恢复工具密集型会话时，回放投影只重建 `update_plan` 与 `show_data`，read/shell/write/edit/review/MCP/图像/搜索全部消失。影响最直接的会话连续性体验。
   https://github.com/codewhale-hq/Codewhale/issues/7755

2. **#7752 [P1] 待处理的 Work 投影被误报为会话保存失败** — 会话持久化写入实则成功，却弹出"Recent work may not be saved"误导性告警，属状态一致性误判。
   https://github.com/codewhale-hq/Codewhale/issues/7752

3. **#7757 [P1] 发布回执要求完整精确 SHA 资格与编译密钥签名验证** — 防止 tag 在部分资格信号下发布，属供应链安全加固。
   https://github.com/codewhale-hq/Codewhale/issues/7757

4. **#7702 自动化权限无法通过 Runtime API 使用** — 创建/编辑被拒绝、已保存记录被暂停且不可运行，三处症状同源于一个 guard，影响自动化 API 可用性。
   https://github.com/codewhale-hq/Codewhale/issues/7702

5. **#7720 基础提示词宪法被覆盖时权威回顾尾注悬空** — 每轮非 headless 对话都会附加指向 `### Whose word wins` 的尾注，即便该段已被覆盖。
   https://github.com/codewhale-hq/Codewhale/issues/7720

6. **#7744 目录刷新与 Models.dev 当前行冲突** — 精选种子选择与 Models.dev 当前数据冲突，导致内置回退目录无法更新。
   https://github.com/codewhale-hq/Codewhale/issues/7744

7. **#7753 [P2] 发布前安装并执行精确打包的 npm 载荷** — 此前仅对本地 pack 探测，未验证 `npm publish` 实际将上传的 tarball。
   https://github.com/codewhale-hq/Codewhale/issues/7753

8. **#7724 文档澄清仓库边界与贡献范围** — 外部贡献者难以区分 Engine/CLI/Runtime 与 Desktop/共享 Web UI 的归属，文档缺口已补。
   https://github.com/codewhale-hq/Codewhale/issues/7724

> 说明：过去 24 小时仅 8 条 Issue 有更新，未满 10 条；社区评论数普遍为 0–2，讨论热度较低，以维护者自提交修复为主。

---

## 4. 重要 PR 进展

1. **#7768 [OPEN] 自动压缩后保留技能目录并遵守列表预算** — 自动压缩会删除已记录的 `skills_context` 历史事件，导致压缩成功后首轮技能缺失。
   https://github.com/codewhale-hq/Codewhale/pull/7768

2. **#7764 [OPEN] 对话级会话角色** — 引入 "code reviewer"/"implementer" 等命名身份，注入缓存稳定的 constitution 前缀 `Blocks[0]`，会话期内固定。
   https://github.com/codewhale-hq/Codewhale/pull/7764

3. **#7766 [OPEN] app-server 启动时探测 provider 模型目录** — `open_runtime_threads_for_host` 现执行与交互式启动相同的 provider 目录刷新。
   https://github.com/codewhale-hq/Codewhale/pull/7766

4. **#7762 [OPEN] 将所选答案作为可跳转消息重新加入转录** — 修复 `request_user_input` 面板关闭后选项丢失的问题。
   https://github.com/codewhale-hq/Codewhale/pull/7762

5. **#7767 [OPEN] 新增按路由的 `literal_auto` 开关** — 允许 `auto`/`Auto`/`AUTO` 原样透传给 provider，而非被解释为本地 `auto` 哨兵。
   https://github.com/codewhale-hq/Codewhale/pull/7767

6. **#7763 [OPEN] npm 冒烟测试比较完整原生版本号** — 原 `stdout.includes()` 判断中 `"0.10.50"` 会误匹配 `"0.10.5"`，改为全量版本比对。
   https://github.com/codewhale-hq/Codewhale/pull/7763

7. **#7765 [OPEN] 中文文档描述 Python 代码模式与工具发现** — 说明 `execute_tools` 的 Python 语义、支持的关键字参数，区分 list 返回的摘要与 search 返回的签名。
   https://github.com/codewhale-hq/Codewhale/pull/7765

8. **#7745 [CLOSED] 恢复会话时重建全部工具卡片** — 修复 `/resume` 仅重建两个工具的投影缺陷（对应 #7755）。
   https://github.com/codewhale-hq/Codewhale/pull/7745

9. **#7742 [CLOSED] 更新 pet 锁文件中的 serde_json 与 rustix** — 修复三个 RustSec 公告覆盖的版本，`serde_json` 1.0.151 → 1.0.157。
   https://github.com/codewhale-hq/Codewhale/pull/7742

10. **#7732 [CLOSED] 澄清桌面与共享 Web 贡献边界** — 在 `CONTRIBUTING.md` 与 `docs/WEB.md` 增加仓库边界与访问说明（对应 #7724）。
    https://github.com/codewhale-hq/Codewhale/pull/7732

---

## 5. 功能需求趋势

- **会话状态可靠性**：恢复、压缩、持久化三条路径的投影与保存逻辑反复出问题（#7755、#7752、#7768），是本周最集中的方向。
- **发布与供应链安全**：精确 SHA 资格、编译密钥签名、npm 载荷实测、版本号比对（#7757、#7753、#7763），体现对发布完整性的系统性加固。
- **Provider 与模型目录管理**：目录刷新冲突（#7744）、启动时探测（#7766）、`literal_auto` 透传（#7767），指向多 provider 场景下的模型选择可控性。
- **对话身份与上下文稳定**：会话角色（#7764）与技能目录保留（#7768）表明社区在探索"缓存稳定前缀 + 可定制身份"的上下文工程。
- **中文本地化与文档**：#7765、#7740、#7741 连续出现，zh-Hans 术语统一（对齐 `GLOSSARY.md`）是持续投入方向。

---

## 6. 开发者关注点

- **状态持久化的"假失败"与"真丢数据"**：保存成功却报错、恢复却丢卡片，两者都直接损害用户对会话可靠性的信任，且均为 P1。
- **API 权限模型不一致**：Runtime API 上自动化自身的权限设置无法生效（#7702），说明配置校验与 API 入口之间存在语义断层。
- **发布流程的可验证性**：多处修复指向"测试通过但验证的并非真实产物"（本地 pack vs 实际 tarball、前缀匹配 vs 完整版本），维护者正逐个堵住验证盲区。
- **依赖安全维护**：RustSec 公告驱动的锁文件更新与 dependabot 常规升级（protobufjs、action-gh-release、create-github-app-token）保持稳定节奏。
- **贡献者上手成本**：仓库边界不清被明确提出，文档补丁已合并，反映外部贡献者对外围结构认知的门槛。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*