# AI CLI 工具社区动态日报 2026-12-12

> 生成时间: 2026-12-12 14:48 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析报告 · 2026-12-12

## 1. 生态全景

当前 AI CLI 工具已从"能跑起来"进入"可靠性、成本与治理"的深水区：**同日多家工具（Codex、Pi、OpenCode 相关请求）围绕 GPT-6.3 Astra 上线出现模型目录与客户端版本错配**，而各社区讨论重心普遍从新功能转向**假成功、静默降级、缓存失效、配额透明度**等信任类问题。平台层面，**Windows 与沙箱/权限边界**是几乎所有工具共同的短板集中区。同时，**多智能体与组织级治理**（跨会话通道、托管策略、组织级指令）成为新增长标签，标志工具正从个人助手向团队基础设施演进。

## 2. 各工具活跃度对比

| 工具 | 今日 Issues | 今日 PR | Release 情况 | 备注 |
|---|---|---|---|---|
| Claude Code | 50 条更新（多为 CLOSED） | 0 | v2.1.346（macOS 沙箱、插件密钥清理提示） | 集中清理积压；#13354 赞 212 |
| OpenAI Codex | 多条（Top 20 中过半带 `windows-os`） | 精选 10 条 | rust-v0.177.3（Astra 默认化 + Bedrock/Vertex） | 发布当天即现版本错配 |
| Gemini CLI | 多条（可靠性为主） | 密集合并（安全/稳健性） | v0.75.0-nightly | Subagent 治理是主线 |
| GitHub Copilot CLI | 27 条 | **1 条**（#5684） | 4 个版本（v1.0.125→126-2） | 托管策略刷新回归 |
| Kimi Code CLI | 0 | 0 | 无 | 过去 24 小时无活动 |
| OpenCode | 10 项精选 | 10 项精选 | opencode-native preview.6 + PTY 0.6.1 | Rust 客户端并行推进 |
| Pi | 10 条精选 | 10 条精选 | v1.10.0（Astra + llama.cpp thinking levels） | 性能与缓存是主线 |
| Qwen Code | 10 条精选 | 11 条 | CLI/Desktop v0.29.10 + SDK v0.1.51 | CI 噪音与 Token 浪费突出 |
| DeepSeek TUI | 4 条（全部） | 25 条（展示 15） | 无 | Issue 少、PR 多，工程活跃 |

## 3. 共同关注的功能方向

- **GPT-6.3 Astra 模型接入与版本一致性**：Codex（#67287/#67327/#67375）、Pi（v1.10.0）、OpenCode（#70376 xhigh 档）同日涉及，核心痛点是"目录有、客户端/账号不可用"。
- **提示缓存与 Token 成本**：Pi（#12965 0% 命中、#12547 工具顺序致缓存失效，均 p0）、Copilot CLI（#2627 系统提示占约 20,500 tokens、#5751）、Qwen Code（#10887 空转消耗 5–14M Token）、Claude Code（#13354 额度连续性，赞 212）。
- **Agent/Subagent 可靠性**：Gemini CLI（#22323 假成功、#21409 永久挂起）、Qwen Code（#8097 后台协调）、Claude Code（#87954 跨会话通道）。
- **安全护栏与破坏性操作**：Gemini CLI（#22672 `git reset`/`--force`、PR #30773 `GIT_*` 注入）、OpenCode（#55678 权限弹窗卡死）、DeepSeek TUI（#7780 拒绝建议、#7778 退役工具引用）。
- **静默/隐式行为可预期性**：Pi（#13034 推理强度静默降级、#12414 截断返回 done）、Qwen Code（#20004 目录重命名克隆记忆、#1212 subagent 频繁触发）、DeepSeek TUI（#7769 会话静默停滞）。
- **企业/托管治理**：Claude Code（#116207 组织级指令、#113665 隐私开关）、Copilot CLI（#5750 托管策略失败锁定 `policy_failed`）。
- **沙箱与权限边界**：Codex（#17459 Schannel、#60812 可写根目录）、Claude Code（v2.1.346 沙箱仓库创建）。
- **MCP/扩展机制**：Copilot CLI（连接失败说明、OAuth 复用）、Codex（rmcp 升级、#26011 路径失效）、OpenCode（#66577 `auto` 探测回归、#70394 跳过 MCP 启动）。

## 4. 差异化定位分析

- **Claude Code**：企业级协作与治理导向（组织级指令、隐私开关、插件密钥卫生），TUI 可观测性小改进；Windows 平台健壮性是当前主要短板。
- **OpenAI Codex**：多后端云推理（Bedrock/Vertex）+ 新模型快速默认化，配套 Guardian 审查与 TUI 打磨；开发者痛点在升级链路一致性与容量/鉴权可观测性。
- **Gemini CLI**：agent/subagent 治理与成本路由（复杂度打分、本地 Gemma 分类器、Flash Lite/Pro 分流），并强调原生 bash 与 AST 感知代码理解。
- **Copilot CLI**：企业认证（Entra/keychain/MCP OAuth）与托管策略是缺陷密度最高区；ACP 客户端集成与容器化/CI 场景诉求突出。
- **OpenCode**：双客户端并行（Rust `opencode-native` 预览）+ 自定义 provider 生态（LiteLLM 模型发现），强调多 provider 适配与插件治理。
- **Pi**：provider 广度与 thinking level 配置（Bedrock/qwen/Kimi/Anthropic 适配），TUI 渲染性能与提示缓存效率是核心运维指标；扩展生态强。
- **Qwen Code**：SDK 三方齐发（TS/Python/Java）+ Web Shell/Desktop 多端，托管 Agent 与 Skill 工程化（录制回放测试）为特色；CI 噪音治理压力大。
- **DeepSeek TUI**：体量小、工程密集，聚焦工具调用链一致性与多供应商路由合约；Issue 少但 PR 更新量大。
- **Kimi Code CLI**：今日无活动，暂不可评估节奏。

## 5. 社区热度与成熟度

- **讨论热度最高**：Codex（#36040 145 评论）、Copilot CLI（#5611 15 评论）、Gemini CLI（#22323 14 评论）、OpenCode（#63920 13 评论）、Pi（#3200 17 评论）。Claude Code 以绝对评论量（#74649 88、#13354 83）居前，但多为清理中的关闭项。
- **快速迭代阶段**：Copilot CLI（单日 4 版本）、OpenCode（Rust 客户端 preview 滚动）、Qwen Code（多包同步发版）、Codex（0.177.3 上线即修补）。
- **工程密集、趋于收敛**：DeepSeek TUI（4 Issue / 25 PR，含多个关闭项）、Gemini CLI（PR 集中合并安全修复）。
- **维护方集中清理**：Claude Code 大量 duplicate/invalid/stale 关闭，显示积压治理。
- **成熟度信号**：Pi、Qwen Code、Gemini CLI 已进入"缓存命中率、CI 时长、假成功"等运维级议题，说明功能面基本铺开后转向质量；DeepSeek TUI 出现"发现但不可调用""错误信息自相矛盾"等基础问题，成熟度相对早期。

## 6. 值得关注的趋势信号

1. **"版本一致性"比"新功能"更影响体验**：Codex 发布日即因客户端捆绑 0.177.1、WSL 保留旧 app-server 导致 Astra 不可见/被拒。对开发者的参考：引入新模型前，应验证客户端、CLI、WSL/app-server、账号权限四条链路的一致性。
2. **静默失败被视为比报错更危险**：Gemini CLI 假成功、Pi 静默降级与截断返回 done、Qwen Code 越权执行。趋势是要求"如实上报 + 可区分终止原因"（如 Qwen Code PR #20165 `terminal_reason`、PR #20180 `failure_reason`）。
3. **缓存与固定开销进入成本核算核心**：从 Pi 的 p0 缓存失效、Copilot 的 20,500 tokens 固定开销到 Qwen 的数百万 Token 空转，上下文经济性成为可观测性刚需。
4. **本地/自建网关被云端默认值误伤**：OpenCode 后台压缩按云端假设默认开启（#67270）、MCP `auto` 探测（#66577），单槽本地 LLM 用户需显式规避。趋势是默认值需区分云/本地场景。
5. **企业治理从功能变为基础设施层**：组织级指令、托管策略刷新、隐私/数据留存开关、MCP OAuth 复用与 scope 最小化——"可预期、可关闭、可诊断"成为企业采用的硬门槛。
6. **Windows 与多终端兼容是长尾硬骨头**：多个工具的 Windows 沙箱、进程回收、WSL、终端键位/尺寸问题叠加，跨平台健壮性仍是规模化采用的隐性成本。
7. **扩展生态带来治理需求**：插件密钥残留警告、插件表合规审查、共享 ModelRuntime 重复注册——生态扩张同步催生隔离性与审核机制诉求。

---

*说明：本报告仅基于所提供的各工具社区动态摘要归纳，Issue/PR 计数以各处原文表述为准（部分为精选/部分列举），未对未披露数据作推断。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

**数据来源**：github.com/anthropics/skills | **截止日期**：2026-12-12
**数据说明**：本次 PR 数据中评论数均为 `undefined`，无法按评论量排序，故按更新活跃度与影响面筛选；Issues 部分按评论数排序。所有落库 PR 均为 OPEN，无 merged 记录。

---

## 1. 热门 Skills 排行（按关注度）

> 注：PR 侧无可用评论数，以下基于更新时间新鲜度、修复影响面和社区 Issue 关联度选取。

**① skill-creator 修复系列（多 PR 并行）**
- 功能：skill-creator 是官方用于生成/评估 Skill 的元工具，社区围绕它的可靠性提交了大量补丁。
- 讨论热点：触发评估假阴性（#1352、#1298）、YAML frontmatter 解析错误（#1997）、脚本无法独立执行（#1681）。
- 状态：全部 OPEN。其中 #1975（`pptx` 缩略图参数校验）更新至 2026-12-12，为最新活跃项。
- 链接：https://github.com/anthropics/skills/pull/1298 | https://github.com/anthropics/skills/pull/1997 | https://github.com/anthropics/skills/pull/1681

**② docx / xlsx / pptx 文档技能修复簇**
- 功能：Office 文档处理技能。
- 讨论热点：LibreOffice 超时被误报成功（#1792）、Windows 下 `socket.AF_UNIX` 崩溃（Issue #1120）、xlsx 外部链接误判（#2019）、孤儿批注检测（#1734）。
- 状态：OPEN。
- 链接：https://github.com/anthropics/skills/pull/1792 | https://github.com/anthropics/skills/pull/2019

**③ webapp-testing 安全与正确性修复**
- 功能：Web 应用自动化测试技能。
- 讨论热点：`with_server.py` 中使用 `shell=True` 带来命令注入风险（#1980）；`element_discovery.py` 对 textarea/select 的文本回退错误（#1976）。
- 状态：OPEN。
- 链接：https://github.com/anthropics/skills/pull/1980 | https://github.com/anthropics/skills/pull/1976

**④ mcp-builder 适配 mcp>=2**
- 功能：构建 MCP 服务器的技能。
- 讨论热点：`streamablehttp_client` 改名、自定义 header 配置方式变更（关联 Issue #1668）。
- 状态：OPEN，更新至 2026-10-08。
- 链接：https://github.com/anthropics/skills/pull/1742

**⑤ pyxel 复古游戏开发技能**
- 功能：基于 Pyxel 的 Python 复古游戏创建、调试与验证。
- 讨论热点：无头输入驱动运行、逐帧检查；为较早提交（2026-03-05），持续维护至 2026-11-01。
- 状态：OPEN。
- 链接：https://github.com/anthropics/skills/pull/525

**⑥ notion-spec-to-implementation + quantitative-resume-auditor**
- 功能：将产品/技术规格转为 Notion 可执行任务；简历量化审计。
- 讨论热点：一次提交两个 Skill，更新至 2026-10-15。
- 状态：OPEN。
- 链接：https://github.com/anthropics/skills/pull/1245

**⑦ proofcore-contract-auditor（Web3）**
- 功能：对 Solidity/Rust 智能合约做静态分析，并将审计证明锚定到 TON 区块链。
- 讨论热点：小众但方向明确的安全审计场景。
- 状态：OPEN。
- 链接：https://github.com/anthropics/skills/pull/1771

---

## 2. 社区需求趋势（来自 Issues）

- **安全与信任边界**（#492，46 条评论，最高热度）：社区 Skill 以 `anthropic/` 命名空间分发，造成仿冒官方、权限越界的信任风险。这是讨论最集中的议题。
  https://github.com/anthropics/skills/issues/492
- **组织内共享与分发**（#228，17 条评论，👍8）：希望在 Claude.ai 内直接组织级共享 Skill 库，而非手动下载 `.skill` 文件后上传。
  https://github.com/anthropics/skills/issues/228
- **评估/触发可靠性**（#556，13 条评论；#1352，6 条评论）：`run_eval.py` 在 `claude -p` 下触发率为 0%，并行 worker 会交叉匹配 UUID 导致系统性假阴性。反映社区对"Skill 是否真的被触发"的高度敏感。
  https://github.com/anthropics/skills/issues/556 | https://github.com/anthropics/skills/issues/1352
- **上下文与状态管理**（#1329，10 条评论）：提案 `compact-memory`，用符号化记法压缩长任务的 agent 状态，直指上下文消耗痛点。
  https://github.com/anthropics/skills/issues/1329
- **输出质量门禁/工作流**（#1385，8 条评论；关联 PR #1423）：三阶段质量门禁（预任务校准→对抗审查→交付验证），面向 AI 输出质量的会话全流程管控。
  https://github.com/anthropics/skills/issues/1385
- **上下文膨胀治理**（#1487）：`claude-api` 技能单次注入约 156k tokens，耗尽上下文窗口。
  https://github.com/anthropics/skills/issues/1487
- **Skill 描述规范**（#2064）：`theme-factory` 描述只说明"做什么"，未说明"何时使用"，影响触发判断。
  https://github.com/anthropics/skills/issues/2064

---

## 3. 高潜力待合并 Skills

| Skill / PR | 亮点 | 状态 | 链接 |
|---|---|---|---|
| webapp-testing 安全修复 #1980 | 移除 `shell=True`，消除命令注入 | OPEN，更新 2026-11-01 | https://github.com/anthropics/skills/pull/1980 |
| docx LibreOffice 超时校验 #1792 | 从"假成功"改为真实错误并校验输出 | OPEN，更新 2026-11-01 | https://github.com/anthropics/skills/pull/1792 |
| xlsx 外部链接解析 #2019 | 修复工作表级定义名导致的假阴性 | OPEN，更新 2026-11-03 | https://github.com/anthropics/skills/pull/2019 |
| delivery-verification #1423 | 会话末质量门禁规范，贴近 #1385 提案 | OPEN，更新 2026-12-09 | https://github.com/anthropics/skills/pull/1423 |
| academy-guide 死链修复 #1730 | 替换 2 个硬 404 链接，已验证 200 | OPEN，更新 2026-12-02 | https://github.com/anthropics/skills/pull/1730 |
| pptx 参数校验 #1975 | argparse 前置报错，避免渲染后失败 | OPEN，更新 2026-12-12 | https://github.com/anthropics/skills/pull/1975 |

> 判断依据：这些 PR 多为小范围、低风险的 bug 修复，且有对应 Issue 编号（Fixes #xxxx），落地门槛较低；#1423 则有配套提案支撑，价值更高但需设计评审。

---

## 4. Skills 生态洞察

**一句话总结**：社区当前最集中的诉求不是"再造新 Skill"，而是**先把官方现有工具链（skill-creator 评估、文档处理、MCP/测试脚本）的可靠性与安全边界修对**——触发准确、错误不被静默吞掉、命名空间不被仿冒、上下文不被撑爆，是生态扩张前的信任底座。

---

# Claude Code 社区动态日报 · 2026-12-12

> 数据来源：github.com/anthropics/claude-code（本次仅提供 Releases、Issues，PR 数据为 0 条）

## 1. 今日速览

今日社区动态以**问题清理与收敛**为主：过去 24 小时更新的 50 条 Issue 中，绝大多数为 `CLOSED`（含 `duplicate`、`invalid`、`stale`），显示维护方正在集中处理积压。唯一的新版本 v2.1.346 面向 macOS 沙箱体验，并改进了插件卸载时的密钥/配置清理提示。仍然开启的新需求集中在**组织级配置**、**跨会话协作通道**与**隐私开关**三个方向。

## 2. 版本发布

**v2.1.346**
- 新增 macOS 配置项 `sandbox.allowNewRepositories`：开启后，沙箱内命令可在项目内克隆或创建 git 仓库。
- `claude plugin uninstall` 与 `/plugin` 新增警告：当插件保存的选项或密钥可能未被删除时进行提示（原始更新说明在此处截断）。
- 链接：anthropics/claude-code Releases（v2.1.346）

## 3. 社区热点 Issues（10 条）

1. **[CLOSED] #74649 — Windows 11 Pro 上 Cowork 因缺少 HCS 服务 `vfpext` 无法工作**
   评论 88 条，是今日讨论量最高的问题。属于 `area:cowork` + `platform:windows`，反映 Windows 沙箱/虚拟化底层依赖缺失会直接阻断 Cowork 功能，影响面大。
   链接：anthropics/claude-code Issue #74649

2. **[CLOSED] #13354 — 会话额度用尽后仍可继续**
   评论 83 条，👍 212，是今日点赞最高的需求。触达"限额中断工作流"的高频痛点，虽已关闭，但社区呼声强烈，值得关注后续产品化形式。
   链接：anthropics/claude-code Issue #13354

3. **[CLOSED] #21051 — CLI 界面显示消息时间戳**
   评论 18 条，👍 56，带 `has repro`。属于 TUI 基础可观测性改进，成本低、受益面广。
   链接：anthropics/claude-code Issue #21051

4. **[OPEN] #87954 — 跨会话对话通道：让两个用户的 Claude Code 会话互相通信**
   评论 15 条，作者于 12 月更新了诉求整理。这是今日少数仍开放、且方向具有前瞻性的 `area:agents` 增强需求，涉及多智能体/多人协作范式。
   链接：anthropics/claude-code Issue #87954

5. **[OPEN] #116207 — 组织级指令（适用于组织内所有仓库）**
   评论 3 条，创建于 12-10，属新提案。聚焦企业统一规范（包管理器、需人工确认的操作、密钥处理），是团队规模化采用的关键缺口。
   链接：anthropics/claude-code Issue #116207

6. **[CLOSED] #62659 — Windows Bash 工具子进程成为不可杀死的孤儿进程**
   带 `has repro`。根因分析明确（无 per-command Job Object、`SILENT_BREAKAWAY_OK` 使既有机制失效），对 Windows 上长时构建/测试场景影响直接。
   链接：anthropics/claude-code Issue #62659

7. **[CLOSED] #95580 — Windows 电脑操作导致桌面窗口卡在置顶状态**
   与 #95264、#92337 同属 `WS_EX_TOPMOST` 遗留问题族。#92337 已给出与 `LocalSessions.setFocusedSession` 的相关性，形成较完整的排查线索链。
   链接：anthropics/claude-code Issue #95580

8. **[CLOSED] #91213 — CoworkVMService 无法配置 SCM 崩溃恢复（Access denied），崩溃后不自愈**
   与 #94320 重复。指向 Windows 服务权限与自愈机制缺陷，属可靠性问题而非界面问题。
   链接：anthropics/claude-code Issue #91213

9. **[CLOSED] #93165 — macOS 听写麦克风按钮在有文本后消失（v1.46388.1 修复回归）**
   典型回归案例：9 月已修复的行为在 1.49585.0 复现，说明桌面端回归测试对该交互路径覆盖不足。
   链接：anthropics/claude-code Issue #93165

10. **[OPEN] #113665 — Cyber Verification Program（CVP）及数据留存对 Pro/Max 用户的开关**
    评论 2 条，👍 2，涉及 `area:auth` + `area:security`。属隐私与合规敏感需求，虽讨论量小但对企业与个人用户信任度重要。
    链接：anthropics/claude-code Issue #113665

> 补充参考（同族/低讨论度）：#95264、#92337、#95987、#94320、#102340、#92577、#97295、#83222、#76693（`Workflow()` 工具对约 79 KB 脚本误报控制字符）、#111595（Max → Ultra 升级返回 400 `purchase_not_allowed`，已标记 `invalid`）。

## 4. 重要 PR 进展

过去 24 小时内更新的 Pull Request 为 **0 条**，本日无 PR 可供汇总。

## 5. 功能需求趋势

从本期 Issue 集合可提炼出以下方向：

- **会话与额度连续性**：#13354（限额后继续）以 212 赞居首，说明"不中断工作流"是最高优先级诉求。
- **多智能体与跨会话协作**：#87954 探索用户间会话互通，`area:agents` 成为新增长标签。
- **企业/组织级治理**：#116207 组织级指令、#113665 隐私与数据留存开关，共同指向"从个人工具到组织基础设施"的配置层需求。
- **Windows 平台稳定性**：今日更新中 Windows 相关占比最高（Cowork 服务、Bash 进程树、窗口置顶、Code 标签缺失），平台健壮性是当前主要短板。
- **可观测性与界面细节**：#21051 时间戳、#83222 VSCode 面板消息配色、#102340 侧栏 PR 状态图标，属小颗粒度体验诉求。
- **多账号支持**：#97295 希望桌面端聚合本机所有账号的 Code 会话。

## 6. 开发者关注点

- **进程与资源治理**：Windows 上 Bash 工具子进程无法回收（#62659）、服务崩溃后不自愈（#91213/#94320），直接影响 CI 式长任务与本地开发可靠性。
- **沙箱与权限边界**：v2.1.346 新增仓库创建能力、#76693 的审批对话框误报，说明"安全限制"与"误伤正常脚本"之间的平衡仍是摩擦点。
- **插件密钥清理透明度**：卸载插件时密钥可能残留的警告，回应了实际存在的凭据卫生顾虑。
- **回归质量**：#93165 显示已修复问题复现，开发者对桌面端发布回归测试的期待提升。
- **计费/额度与权限状态一致性**：#92577（Max 计划误报无额度）、#111595（升级被拒且未扣款），虽多被标记为重复或无效，但涉及付费路径，感知敏感度高。

---

*注：本期数据中部分 Issue 摘要被截断，上述解读仅基于所提供字段（标题、标签、评论数、点赞数、更新状态与摘要片段），未对未披露内容作推断。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-12

## 1. 今日速览

今日 Codex 发布 **rust-v0.177.3**，正式将 **GPT-6.3 Astra** 设为内置目录默认模型，并接入 Amazon Bedrock 与 Google Vertex AI。新版上线首日即暴露出明显的模型可见性与可用性问题：多个平台的模型选择器缺失 Astra、或在 ChatGPT 账号下被拒绝，同时伴随容量错误（HTTP 502）与云鉴权错误（HTTP 403）的集中反馈。Issue #36040（iOS Remote 项目列表回归）仍是社区讨论最激烈的长期问题，评论数达 145。

## 2. 版本发布

**rust-v0.177.3**

- **新特性**：GPT-6.3 Astra 成为内置模型目录的默认模型，并可在 Amazon Bedrock 与 Google Vertex AI 上使用（#67276）。
- **修复**：在 Bedrock 和 Vertex AI 上隐藏不支持的 Persistent reasoning 选项；在 Vertex AI 上隐藏 Fast mode（#67276）。
- 链接：openai/codex Release rust-v0.177.3

> 观察：发布说明中列出的是 0.177.3，但多条今日 Issue 反馈其使用的捆绑 CLI 仍为 `0.177.1`，说明客户端与 CLI 的版本滚动存在滞后，这与下文多个「Astra 不可见/被拒」问题高度吻合。

## 3. 社区热点 Issues（精选 10）

1. **#36040 iOS Remote 仅列出近期聊天项目（回归）**
   评论 145、👍8，是当前讨论最热的 Issue。iOS Remote Control 连接配对的 macOS 主机后，只显示有近期会话的项目。持续时间长（7 月创建），影响移动端远程协作主路径。
   链接：openai/codex Issue #36040

2. **#64618 [Windows] 反复出现容量错误，服务端要求 329–359s 重试，尽管 Plus 配额可用**
   Codex Desktop on Windows 11，评论 37。用户通过原生 HTTP/SSE 复现，指向服务端容量调度而非本地配额问题，对 Plus 付费用户影响显著。
   链接：openai/codex Issue #64618

3. **#67287 [Linux] GPT-6.3 Astra 可选但被 ChatGPT 账号拒绝**
   新版本发布后立即出现的问题：Business ChatGPT 账号下 Astra 可选中却被拒绝。直接影响今日默认模型切换的可用性。
   链接：openai/codex Issue #67287

4. **#67327 [Windows/WSL] 更新后仍保留旧 WSL app-server，导致 GPT-6.3 Astra 消失**
   👍7，反映 WSL 场景下 app-server 未随桌面端更新，模型选择器缺少 Astra。为版本升级一致性问题提供了明确复现路径。
   链接：openai/codex Issue #67327

5. **#67375 [Windows CLI] Pro 用户：GPT-6.2 Astra 从选择器消失，GPT-6.3 Astra 在 CLI 0.177.1 被拒**
   同日于 2026-12-12 复现，与 #67287、#67327 共同构成「模型目录与客户端版本不一致」的典型样本。
   链接：openai/codex Issue #67375

6. **#67455 账号级「model at capacity」与 300–380s backoff，采样首步成功后触发**
   Pro 账号、用量仅 1%，一天内 57 次命中；用户还报告 `gpt-6-luna` 指纹出现在 `gpt-6.3-astra` 之下。涉及容量路由与模型标识，技术价值高。
   链接：openai/codex Issue #67455

7. **#66603 账号级访问失败：持续 502 容量错误 + 403 云鉴权错误**
   用户测试 5 个账号，其中 4 个受影响，说明问题具账号相关性而非普遍故障，对排查鉴权/容量链路有参考价值。
   链接：openai/codex Issue #66603

8. **#26011 [Windows] 自动更新后 config.toml 中 MCP 路径失效，node_repl 报 os error 3**
   评论 22、👍10。长期未修复的更新路径残留问题，影响 MCP 服务器正常启动。
   链接：openai/codex Issue #26011

9. **#17459 [Windows 沙盒] Schannel HTTPS 请求失败 SEC_E_NO_CREDENTIALS**
   👍17，是本次列表中点赞最高的 Issue。Windows 沙盒内基于系统 TLS 栈的 HTTPS 请求失败，影响网络类工具在沙盒中的可用性。
   链接：openai/codex Issue #17459

10. **#60812 [Windows] 桌面版未将附加的二级项目文件夹纳入可写根目录**
    评论 17、👍5，属于沙盒权限边界问题，影响多项目工作流，也涉及安全语义。
    链接：openai/codex Issue #60812

其他值得留意：#39398（新付费周期不重置周用量窗口，结账页面未披露）、#49439（Auto-review 拒绝后 `/approve` 不可用，与文档不符）、#65465（Codex 忽略 AGENTS.md 的停止/质疑规则）。

## 4. 重要 PR 进展（精选 10）

1. **#67380 按订阅计划选择 TUI 默认模型并尊重升级退出选项**
   新线程在未配置模型时，为符合条件的消费者与企业账号使用 `gpt-6.3-astra` + Light effort，其他场景使用 `gpt-6.2-sol` + Medium effort。
   链接：openai/codex PR #67380

2. **#67370 在 TUI 中提供仅限线程内的 GPT-6.3 Astra 试用**
   当模型目录声明 Astra 时，新会话展示动画欢迎、恢复会话展示紧凑公告，每个界面每类入口仅一次。
   链接：openai/codex PR #67370

3. **#65812 默认从面向模型的目录中省略 skill 描述**
   将 `omit_skill_descriptions` 转为稳定并默认开启；目录条目仅保留 skill 名称与文件路径/执行器定位。可减小模型侧上下文体积。
   链接：openai/codex PR #65812

4. **#67353 将附加上下文置于 AGENTS.md 指令之前**
   规定新 AGENTS.md 指令记录在已接受提交的附加上下文之后、用户 prompt 之前。与 #65465 所反映的 AGENTS.md 执行问题相关。
   链接：openai/codex PR #67353

5. **#67352 调整 Guardian 在评分审查中请求理由的时机**
   要求审查者先估计 `p_deny`，仅在判断策略更可能要求拒绝时才附理由，并移除固定 90% 阈值。
   链接：openai/codex PR #67352

6. **#67347 从 Guardian 历史中排除父模型推理密文**
   避免占用历史窗口，属隐私与上下文效率双重优化。
   链接：openai/codex PR #67347

7. **#67359 升级 `rmcp` 至 3.12.1 并保持 MCP 客户端兼容**
   针对 3.12 默认省略 refresh 的 `scope`、以及服务端缺失能力时本地拒绝列表请求的问题，保留原有行为。
   链接：openai/codex PR #67359

8. **#65367 在 Windows TUI 启用 bracketed paste**
   解决 Windows 控制台输入记录无括号粘贴帧、仅切换虚拟终端输入会使 `Shift+Enter` 退化为 `Enter` 的问题。
   链接：openai/codex PR #65367

9. **#67349 TUI 操作使用当前聊天设置，并在本地重载偏好**
   其他客户端可能修改会话工作目录或记忆设置，而 TUI 仍缓存旧值。
   链接：openai/codex PR #67349

10. **#67348 校验 app-server 配置覆盖并保留已保存的 daemon 开关**
    修补 CLI 对 `codex app-server` 跳过覆盖校验的问题，兼容旧启动器回放已不再识别的开关。
    链接：openai/codex PR #67348

补充：#67361（连接 Cloud 时 TUI 草稿保持可编辑）、#67360（按需分页加载 Cloud 线程历史）、#67365（为 Command Center 订阅跟踪可见 Cloud 线程）显示 TUI 与 Cloud 交互仍是近期工程重点。

## 5. 功能需求趋势

- **新模型支持与目录一致性**：GPT-6.3 Astra 的默认化、试用与计划分流（#67380、#67370）是主线；相关 Issue 集中在「目录有、但客户端/账号不可用」的断层。
- **多平台云端推理后端**：Bedrock 与 Vertex AI 接入伴随能力差异（Persistent reasoning、Fast mode 的隐藏处理），企业部署关注度上升。
- **TUI 体验打磨**：Windows bracketed paste、草稿保护、Cloud 历史分页、设置本地重载，表明终端交互是当前投入重心。
- **MCP 与扩展机制**：`rmcp` 升级、MCP 路径失效（#26011）显示扩展生态的兼容与更新可靠性受关注。
- **策略/审查机制（Guardian）**：评分审查的理由请求与历史裁剪，反映对自动审查可解释性与成本的平衡需求。
- **沙盒边界与安全**：可写根目录、Windows Schannel、Google Drive 流式盘访问，指向沙盒权限模型的细粒度化需求。

## 6. 开发者关注点

- **版本错配是首要痛点**：发布 0.177.3 的当天，多条 Issue 显示客户端捆绑 `0.177.1`、WSL 保留旧 app-server，直接导致 Astra 不可见或被拒（#67287、#67327、#67375）。升级链路的一致性比单项功能更迫切。
- **容量与重试体验**：多起账号级 502/403、以及 300–380s 服务端导向退避（#64618、#66603、#67455），在配额充足时仍发生，开发者要求明确的可观测性与区分「真容量」与「账号问题」的手段。
- **Windows 平台占比极高**：本次 Top 20 Issue 中过半带 `windows-os` 标签，集中在沙盒（Schannel、MXC、可写根目录）、自动更新残留（MCP 路径）与 WSL 集成。
- **移动/远程控制体验退化**：#36040 以 145 条评论居首，且 #31183 指出无头 Linux 远程控制迁移到 QR/PIN 流程后缺乏受支持的重新配对路径，远程工作流是长期欠账。
- **计费与配额透明度**：#39398 指出新付费周期不重置周用量窗口且结账未披露，属信任类问题，容易放大付费用户不满。
- **AGENTS.md 行为一致性**：#65465 报告的「忽略停止/质疑规则」与「静默注入 +11KB 全局 AGENTS.md」提示提示词/指令注入机制需要更可预测、更可检查。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-12）

## 今日速览
今日发布 v0.75.0 nightly，修复流式响应异常与 agent markdown 符号链接识别。社区讨论高度集中在 **subagent / agent 可靠性**：状态误报、generalist agent 挂起、浏览器子代理锁定与配置忽略等问题占据热门 Issues 绝大多数。PR 侧则密集合并核心安全与稳健性修复（命令安全校验、Git 环境变量防护、FIFO 读取挂起）。

## 版本发布
**v0.75.0-nightly.20261212.g2ecf9dce4**
- `fix(core)`：阻止 InvalidStream 与因 hook 终止的回合继续落入 `checkNextSpeaker` 逻辑（PR #30731）
- `fix(core)`：识别符号链接形式的 agent markdown 文件（duvanka-prasad）

链接: https://github.com/google-gemini/gemini-cli

## 社区热点 Issues
1. **#22323（P1）Subagent 达到 MAX_TURNS 却报告 GOAL 成功** — 中断被伪装成成功，直接影响可信度，14 条评论为今日最高。需重测。
   https://github.com/google-gemini/gemini-cli/issues/22323
2. **#21409（P1）Generalist agent 永久挂起** — 简单如建文件夹都会卡住，8 个 👍 显示影响面广。
   https://github.com/google-gemini/gemini-cli/issues/21409
3. **#21968（P2）Gemini 不会主动使用 skills 与 sub-agents** — 涉及子代理采用率的核心行为问题。
   https://github.com/google-gemini/gemini-cli/issues/21968
4. **#21983（P1）browser 子代理在 Wayland 下失败** — Linux 桌面兼容性缺口。
   https://github.com/google-gemini/gemini-cli/issues/21983
5. **#22267（P2）Browser Agent 忽略 settings.json 配置覆盖（如 maxTurns）** — 与 #22232 联动，配置体系一致性存疑。
   https://github.com/google-gemini/gemini-cli/issues/22267
6. **#22232（P3）browser_agent 会话接管与锁恢复增强** — 针对持久化 profile 锁定的 fail-fast 策略过于僵硬。
   https://github.com/google-gemini/gemini-cli/issues/22232
7. **#19873（P2）基于零依赖 OS 沙箱与执行后意图路由利用模型的 bash 亲和性** — 发挥 Gemini 3 原生 bash 能力的方向性提议。
   https://github.com/google-gemini/gemini-cli/issues/19873
8. **#22745（P2）评估 AST 感知的文件读取、搜索与代码库映射** — 减少往返轮次、提升代码理解精度的 EPIC。
   https://github.com/google-gemini/gemini-cli/issues/22745
9. **#22672（P2）Agent 应阻止/劝阻破坏性操作** — 涉及 `git reset`、`--force` 等危险命令的安全护栏。
   https://github.com/google-gemini/gemini-cli/issues/22672
10. **#22186（P1）get-shit-done 输出 hook 导致崩溃** — 输出收尾阶段崩溃，影响扩展钩子稳定性。
    https://github.com/google-gemini/gemini-cli/issues/22186

## 重要 PR 进展
1. **#30773（已关闭）安全：阻断项目 .env 与 getSafeGitEnv 中影响执行的 GIT_* 变量** — 防 `GIT_SSH_COMMAND`、`GIT_EXEC_PATH` 等注入，修复 #29003。
   https://github.com/google-gemini/gemini-cli/pull/30773
2. **#30738（P1）校验 base64 选项与路径的命令安全性** — 防 URL 解码路径穿越，对齐 BSD/macOS 与 GNU 行为。
   https://github.com/google-gemini/gemini-cli/pull/30738
3. **#30754 read_file 不再阻塞于 FIFO** — 修复无写端 FIFO 挂起并拖垮 libuv 线程池的问题。
   https://github.com/google-gemini/gemini-cli/pull/30754
4. **#30783（P2）可配置数值路由规则与 Gemma 数值评分** — 新增 `numericalRouting` 与本地 Gemma 复杂度分类器，解决 #21805。
   https://github.com/google-gemini/gemini-cli/pull/30783
5. **#30777（P2）将复杂度分数路由到可配置模型** — 可让简单请求走 Flash Lite、复杂任务保留 Pro。
   https://github.com/google-gemini/gemini-cli/pull/30777
6. **#30748 命令解析对齐 bash 词边界** — 统一 tree-sitter-bash 对注释与续行的解析规则。
   https://github.com/google-gemini/gemini-cli/pull/30748
7. **#30768 压缩摘要/校验失败时优雅降级** — 避免辅助 LLM 调用瞬时错误中断整轮对话。
   https://github.com/google-gemini/gemini-cli/pull/30768
8. **#30772 抑制工作区扫描时消失子目录的 ENOENT 告警** — 修复 #28826 噪声日志。
   https://github.com/google-gemini/gemini-cli/pull/30772
9. **#30775（已关闭）MCP 工具/提示发现 RPC 超时限制为 30s** — 修复 #28355 无限等待。
   https://github.com/google-gemini/gemini-cli/pull/30775
10. **#30779 CI：分发 /patch release 前强制 actor 授权** — fail-closed 的发布流程加固。
    https://github.com/google-gemini/gemini-cli/pull/30779

## 功能需求趋势
- **Subagent / Agent 治理**：状态如实上报、通用代理稳定性、会话与锁恢复、不可预测的破坏性命令（#22323、#21409、#22232、#22672）。
- **模型路由与成本控制**：按复杂度/数值打分选择模型，本地 Gemma 分类（PR #30783、#30777）。
- **AST 感知代码理解**：以 AST 精确读取方法边界、减少轮次（#22745、#22746）。
- **原生 bash 工作流**：借助 OS 沙箱放大模型的 POSIX 工具链能力（#19873）。
- **可观测性与评估**：子代理轨迹经 `/chat share` 分享、子代理评测体系（#22598、#22601）。
- **跨平台/环境兼容**：Wayland 浏览器子代理、沙箱环境变量透传（#21983、PR #30780）。

## 开发者关注点
- **可靠性信任**：最强烈的痛点是 agent「假成功」与永久挂起，用户无法判断何时该中断或重试——这削弱了对子代理机制的信任。
- **配置不生效**：Browser Agent 忽略 `settings.json`、模型选择被 auto 回落覆盖（PR #30774 修复），反映配置层级不一致。
- **安全与破坏性操作**：`git reset`/`--force`、`GIT_*` 环境变量注入、路径穿越是集中加固方向。
- **行为可审计**：子代理轨迹难以查看与分享，评测缺乏标准化机制，制约调优。
- **模型主动性**：模型不主动调用 skills/sub-agents，是影响功能价值释放的高频反馈。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-12）

## 1. 今日速览

过去 24 小时发布了 4 个版本（v1.0.125 至 v1.0.126-2），聚焦沙箱错误提示、MCP 连接失败说明与自动批准安全性修复。社区层面，托管策略（managed policy）刷新引发的多起故障成为最集中的讨论，其中 #5750 与 #5744/#5752 相互关联；同时系统提示词占用约 20,500 tokens 的议题持续获得高赞关注。

## 2. 版本发布

- **v1.0.126-2**：当所需托管设置刷新在加载任何策略前失败时，保持 `--yolo` 下的自动工具批准为禁用状态；修复回放带有长参数名的工具搜索时对话压缩失败的问题；修复粘贴文件路径后立即按 Backspace 的输入问题。
- **v1.0.126-1**：使用 `/mcp add` 添加远程 MCP 服务器时，展示服务器提供的连接失败说明；减少电脑从睡眠唤醒或短暂断网后下一次提示的延迟；从大型市场安装或更新插件不再失败。
- **v1.0.126-0**：沙箱错误现在会说明如何从不存在的或空变量中恢复，`/sandbox` 展示编辑受限路径时将字面量 `$` 转义为 `$$` 的方法；沙箱 Shell 现在在所有平台隔离 `GH_CONFIG_DIR`（修复 Windows 下 `gh --version` 问题）。
- **v1.0.125（2026-12-11）**：允许 ACP 客户端在 Copilot 活跃轮次中发送后续消息而无需取消或重启；macOS 沙箱设置支持按前缀允许 Mach 服务查找、按名称或前缀进行全局 Mach 服务注册；在 `/config mcp` 中按 `i` 可查看 Connector 信息。

## 3. 社区热点 Issues

1. **[#2627](https://github.com/github/copilot-cli/issues/2627)**（OPEN, 👍27）：系统提示词在会话开始即占用约 20,500 tokens，200K 上下文中约 10% 被固定开销占据，社区呼吁支持可配置系统提示。高赞反映 token 成本是核心关切。
2. **[#2165](https://github.com/github/copilot-cli/issues/2165)**（OPEN, 👍24）：Ubuntu 下 keychain 支持损坏，且官方文档有误。Linux 平台认证体验长期未闭环，讨论持续数月。
3. **[#5750](https://github.com/github/copilot-cli/issues/5750)**（OPEN）：1.0.124 中周期性 managedSettings 刷新与借用的子代理会话竞争，将 "Superseded" 误判为 Failed 并永久锁定 `policy_failed: true`。直接影响长交互会话稳定性。
4. **[#5744](https://github.com/github/copilot-cli/issues/5744)**（CLOSED）：未配置托管策略时刷新失败，导致排队轮次暂停。与 #5752 为同类问题，今日已关闭。
5. **[#5752](https://github.com/github/copilot-cli/issues/5752)**（CLOSED）：无策略配置却反复出现"MCP/插件策略应用失败、排队轮次暂停"提示。同样是本轮策略刷新的回归问题，已关闭。
6. **[#4764](https://github.com/github/copilot-cli/issues/4764)**（OPEN）：辅助权限模式约 1 小时后失效，需开启新会话恢复。影响长时间使用的核心审批流程。
7. **[#5611](https://github.com/github/copilot-cli/issues/5611)**（OPEN, 👍3，15 条评论）：macOS 上 Microsoft Entra 登录窗口无法输入或粘贴。评论数最多，企业登录受阻。
8. **[#5743](https://github.com/github/copilot-cli/issues/5743)**（OPEN）：Entra broker MCP 登录不被后续会话复用，`copilot -p` 报 InteractionRequired。承接已修复的 #4695，属剩余企业认证场景。
9. **[#3021](https://github.com/github/copilot-cli/issues/3021)**（OPEN）：建议把会话状态存到项目 `.copilot/` 目录，以支持 Docker、CI 与 devcontainer 的临时 home。容器化使用是明确诉求。
10. **[#5734](https://github.com/github/copilot-cli/issues/5734)**（OPEN）：Windows 下启用 tgrep 后每分钟产生约 30 次进程创建/退出，CreateProcessW 争用导致 3-5 秒阻塞。平台性能问题的具体复现案例。

其他值得留意：#4695（MCP OAuth token 复用，已关闭）、#4935（Slack MCP 请求超集 scope，已关闭）、#5371（`--host-environment`/`--server` 模式忽略自定义 provider）、#5751（`/compact` 未命中提示缓存）。

## 4. 重要 PR 进展

过去 24 小时内仅 1 条 PR 更新：

- **[#5684](https://github.com/github/copilot-cli/pull/5684)**（OPEN）：`fix(install): preserve existing binary when installation fails`。当前中断或失败的归档解压会就地覆盖 `$PREFIX/bin/copilot`，将可用安装替换为不完整可执行文件；该 PR 改为在目标文件系统的临时目录暂存替换、先校验再落位。对安装可靠性有实际价值。

## 5. 功能需求趋势

- **上下文与 token 成本控制**：#2627 要求可配置系统提示，压缩固定开销；#5751 关注 `/compact` 的缓存命中，说明上下文经济性成为主要优化方向。
- **企业认证与托管策略**：#5611、#2165、#5743 及 #5750/#5744/#5752 集中在 Entra 登录、keychain、MCP OAuth 复用与托管策略刷新，企业部署场景是当前缺陷密度最高的方向。
- **MCP 生态体验**：连接失败说明（v1.0.126-1）、Slack scope 最小化（#4935）、OAuth token 复用（#4695）均指向 MCP 接入的易用性与权限合理性。
- **容器化与 CI 场景**：#3021 提出项目级会话状态，配合沙箱相关改进，反映在 Docker/devcontainer 中使用 CLI 的需求上升。
- **跨平台一致性**：Windows 沙箱 `GH_CONFIG_DIR` 隔离、进程创建性能（#5734），以及 Linux keychain 修复需求。
- **自定义/自带模型**：#5371、#5741 关注 BYOK provider 在 `--server` 模式与计费上的行为一致性。

## 6. 开发者关注点

- **托管策略刷新的回归影响面大**：同类问题在一天内产生多个 Issue 并有已关闭项，长会话与子代理场景下"排队轮次暂停"直接中断工作流，最新补丁已开始收紧 `--yolo` 自动批准行为。
- **认证是最大的摩擦点**：macOS 登录窗口不可输入、Ubuntu keychain 损坏且文档错误、Entra broker 登录不复用，三者均属阻塞性问题，其中 #5611 评论最多。
- **固定 token 开销引发成本敏感**：系统提示与工具定义占用量被明确量化，社区要求可削减、可配置。
- **审批机制长期可靠性**：#4764 显示自动批准约 1 小时后失效，需要重启会话，影响长任务信任度。
- **安装与平台稳定性**：#5684 指向升级中断可能损坏现有安装，Windows 进程风暴（#5734）与唤醒来延迟也被明确记录。

---

*说明：本期数据中 Issues 共 27 条、PR 仅 1 条，因此 PR 部分无法凑足 10 条，仅列出全部可用条目。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-12

> 数据来源：github.com/anomalyco/opencode

---

## 1. 今日速览

今日 OpenCode 发布 Rust 编写的全新终端客户端 `opencode-native` 预览版（0.1.0-preview.6），同时上线 PTY 包 0.6.1。社区层面，v2.4.0 引入的 MCP 协议 `auto` 探测机制成为新回归焦点；TUI 与桌面端在 Windows、macOS、Android 上的平台类缺陷集中更新，多个对应修复 PR 已提交。

---

## 2. 版本发布

- **cli-rs-v0.1.0-preview.6：opencode-native 0.1.0-preview.6**
  - 全新的 Rust 终端客户端，外观与交互对齐 `opencode` TUI，共用同一服务端（已随下载包附带）。
  - 当前为预览版，官方已在 Linux x64 上验证；macOS、Windows、Linux arm64 构建方式相同但未声明验证结果。
  - https://github.com/anomalyco/opencode/releases

- **process-daemon-v0.6.1**
  - `opencode-pty` 0.6.1（protocol 9），来自 `packages/process-daemon`，以 `@opencode/pty@0.6.1` 发布至 npm。
  - https://github.com/anomalyco/opencode/releases

---

## 3. 社区热点 Issues（10 项）

1. **#63920 会话列表排序异常**（13 评论，👍1）
   服务重启后，空闲会话被写入新的 `time_updated` 并无故跳到列表顶部，无任何用户可见活动。属 `status/repro-simulated`，影响会话存储可信度。
   https://github.com/anomalyco/opencode/issues/63920

2. **#64543 英文界面下中文标题显示错字**（11 评论）
   UI 语言为英文时，会话标题中的中文字符在标签页与面包屑中使用错误字形；复制出来文本正确，说明存储无误、问题在渲染层。macOS 桌面端，涉及 i18n 与字体回退。
   https://github.com/anomalyco/opencode/issues/64543

3. **#66577 MCP 慢启动本地服务握手失败**（6 评论，👍1）
   自 2.4.0（#65282）起，未设置 `protocol` 即视为 `auto`，对本地服务发起 5 秒预算的 `server/discover` 探测；超时即按旧协议发送 initialize 并失败。标记为回归，建议关注默认值策略。
   https://github.com/anomalyco/opencode/issues/66577

4. **#67031 无控制终端时 TUI 不重排布局**（5 评论）
   `setsid` 启动或 Android/Termux 软键盘弹起时，TUI 保留陈旧帧，无 SIGWINCH 则无法重测尺寸。已有对应 PR #70405。
   https://github.com/anomalyco/opencode/issues/67031

5. **#59404 Responses 图片 `detail` 字段缺失导致 400**（5 评论）
   Open Responses 适配器原样透传 image `detail`，缺少该字段时在严格实现 OpenAI schema 的上游返回 400。影响多模态在第三方严格网关上的可用性。
   https://github.com/anomalyco/opencode/issues/59404

6. **#61001 未识别登录后跳转 URL 致 Web 崩溃**（4 评论，severity:high）
   地址栏 URL 不在路由列表内时 SPA 挂载，`createSessionRetention` 因 `e is undefined` 崩溃，整个 Web 应用无法启动。指向 `packages/app/src/shell/state/layout.tsx`。
   https://github.com/anomalyco/opencode/issues/61001

7. **#67270 后台压缩在单并发本地端点引发 429 重试风暴**（4 评论）
   v2.3.1 起后台压缩默认开启，会对活动会话同一端点再发一个并发 `/v1/chat/completions`；单槽本地 LLM 服务直接过载。对本地推理用户影响显著。
   https://github.com/anomalyco/opencode/issues/67270

8. **#55678 权限弹窗卡死，Deny/Allow 永久 404**（4 评论）
   权限提示对应的工具执行被中断/超时后，桌面端弹窗仍钉在编辑器上方，按钮持续返回 404，输入框不可用。属交互阻断型缺陷。
   https://github.com/anomalyco/opencode/issues/55678

9. **#70071 Esc 键误触发会话回退并删除提示**（4 评论）
   发送后数秒内连按 Esc 未中断回合，反而记录 `session.revert` 并删掉刚发送的用户消息。macOS TUI，输入安全风险较高。
   https://github.com/anomalyco/opencode/issues/70071

10. **#70402 安装文档缺少 Windows 命令，curl 脚本在 PowerShell 5.1 不字节安全**（3 评论）
    文档仅给 `curl | bash` 并称不支持 Windows 包管理器，但实际 CLI 已支持 WinGet。已有 PR #70403 修复文档。
    https://github.com/anomalyco/opencode/issues/70402

> 其他值得留意：#69762（大 git 仓库快照失败表现为 ECONNRESET 且进程不退出）、#70376（请求在 Go 订阅中新增 GPT-6.3 Astra xhigh 与 Claude Fable 5.2 xhigh）、#70392（Mini 中 @file 行号陈旧）、#70390（macOS 字体黑线渲染）。

---

## 4. 重要 PR 进展（10 项）

1. **#70407 fix(cli): 终止前等待独立服务清理** — 关闭 #66868，解决 Windows 上 `opencode run --standalone` 强制终止服务端、插件 cleanup 未执行的问题。OPEN。
   https://github.com/anomalyco/opencode/pull/70407

2. **#70405 fix(tui): 无 SIGWINCH 时恢复终端尺寸** — 关闭 #67031，补上继承终端后未收到 resize 信号时的尺寸重测。OPEN。
   https://github.com/anomalyco/opencode/pull/70405

3. **#70379 fix(cli-rs): 配置重载失败时保留上一份可用配置** — 原生客户端回移 #70336（refs #64230），避免坏配置覆盖内存态。CLOSED。
   https://github.com/anomalyco/opencode/pull/70379

4. **#70270 fix(cli-rs): 登录后重新测量适配弹窗并显示模型加载** — 将 #70034（关闭 #70033）与 #70165 移植到 Rust 客户端。CLOSED。
   https://github.com/anomalyco/opencode/pull/70270

5. **#70394 fix(core): 无状态生成跳过 MCP 启动** — 关闭 #59605，避免每次生成请求重复拉起每个已配置 MCP 的副本。OPEN。
   https://github.com/anomalyco/opencode/pull/70394

6. **#70395 fix(tui): 接受 Mini 文件提及时使用当前行范围** — 关闭 #70392；同问题的社区版本 #70393 亦在评审中。OPEN。
   https://github.com/anomalyco/opencode/pull/70395

7. **#70389 fix(core): 保留 Wolfram MCP 端点 URL** — 关闭 #67182，不再对已知 HTTPS 端点附加 `codemode=false`，保留显式查询与认证参数。OPEN。
   https://github.com/anomalyco/opencode/pull/70389

8. **#57161 feat(core): 为已配置的 OpenAI 兼容提供方发现模型** — 关闭 #48938，面向 LiteLLM 等自建网关自动拉取模型列表。OPEN，跨月长期迭代。
   https://github.com/anomalyco/opencode/pull/57161

9. **#67133 feat(core): 按条件为合成输入唤醒空闲会话** — 关闭 #62324，新增实验性 `ctx.session.syntheticConditional`。OPEN。
   https://github.com/anomalyco/opencode/pull/67133

10. **#70391 feat: 增加后续提示建议** — 以灰色 ghost text 形式展示 follow-up 提示，关联 #69088、#56692。OPEN。
    https://github.com/anomalyco/opencode/pull/70391

> 另：#70387 拟将 `opencode-loop-recover`（检测模型重复输出、修剪污染上下文并自动续跑）加入生态插件表，待合规检查。

---

## 5. 功能需求趋势

- **Rust 原生终端客户端持续推进**：`opencode-native` 进入 preview.6，伴随多次功能回移（弹窗适配、配置回滚），表明团队在双客户端并行维护。
- **会话生命周期与钩子扩展**：#56744 提出 `experimental.step.before` 钩子，#67133 引入合成输入的条件唤醒，插件作者对会话级细粒度控制诉求上升。
- **模型与订阅供给**：#70376 要求 Go 订阅下提供 `gpt-6.3-astra`、`claude-fable-5.2` 的 xhigh 档位，反映用户对高端推理档位与本地化定价的期待。
- **自定义提供方生态**：#57161 推进 OpenAI 兼容网关的模型自动发现，与 #67270 的本地单并发场景相互呼应。
- **插件与生态治理**：出现权限分层类插件（Safety Mark 58，#69408）与循环防护插件提交，生态扩展同时带来审核/合规需求。

---

## 6. 开发者关注点

- **Windows 平台短板集中**：独立运行清理（#66868）、大仓库快照挂死（#69762）、安装文档与 curl 脚本兼容（#70402）、标签列表持久化（#68048）均指向 Windows 体验缺口。
- **跨平台终端尺寸与渲染**：无控制终端下的布局（#67031）、macOS 字体黑线（#70390），说明多终端环境兼容仍不稳定。
- **本地 LLM 用户被默认行为误伤**：后台压缩默认开启（#67270）、MCP `auto` 探测（#66577）均以云端假设为默认，单槽/慢启动本地端点需显式规避。
- **输入安全与可恢复性**：Esc 删除已发送提示（#70071）、权限弹窗卡死（#55678）属数据与流程阻断型问题，优先级应高于外观问题。
- **国际化渲染正确性**：中文标题错字（#64543）表明存储与展示分离后，字体回退链路缺乏覆盖测试。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-12

## 1. 今日速览

今天 Pi 发布 v1.10.0，新增 GPT-6.3 Astra 模型支持，并引入 llama.cpp 模板定义的 thinking levels。社区侧，性能问题成为主线：TUI 提示框卡顿、流式 Markdown 重复解析均有 PR 修复；同时提示缓存（prompt cache）命中率问题在 Google 与 Anthropic 两个 provider 上都被高频讨论。

## 2. 版本发布

**v1.10.0**
- **GPT-6.3 Astra**：在 `openai` 与 `openai-codex` provider 上可用。
- **llama.cpp thinking levels**：支持从 chat template 报告的 effort level 读取思考等级。

链接：https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md

## 3. 社区热点 Issues

1. **#3200 prompt 命令支持视频/音频内容**（17 评论，👍9）
   请求把 `prompt` RPC 从仅支持 `images` 扩展到视频和音频。多模态输入是当前呼声最高的能力缺口。
   https://github.com/earendil-works/pi/issues/3200

2. **#8029 大文本下提示编辑器移动极慢**（10 评论）
   约 7000 行缓冲时，单次方向键延迟随文本线性增长，属典型 TUI 性能瓶颈。已有对应修复 PR（#13054）。
   https://github.com/earendil-works/pi/issues/8029

3. **#12965 google-ai-ultra 频繁 0% 缓存命中**（6 评论，prio:p0）
   单账号会话下出现频繁的 0% prompt cache 命中，整体命中率约 46%，直接推高成本与延迟。
   https://github.com/earendil-works/pi/issues/12965

4. **#12547 /reload 或 resume 后工具顺序变化导致缓存失效**（5 评论，👍1，prio:p0）
   工具晚注册会重排系统提示中的工具列表，使 Anthropic 请求整体错过缓存并丢弃此前的 thinking blocks。PR #13040 已修复。
   https://github.com/earendil-works/pi/issues/12547

5. **#10259 公开的工具展示 API 或内置单行模式**（9 评论，👍4）
   希望扩展能统一控制所有工具行（内置、MCP、codemode、自定义）的展示形式，反映扩展生态对可定制性的诉求。
   https://github.com/earendil-works/pi/issues/10259

6. **#8537 Kimi 重放历史时 400 错误**（6 评论，已关闭）
   孤立 tool 消息、交错 user 消息、重复 tool_call_id 触发严格 provider 的 400，暴露会话重放兼容性问题。
   https://github.com/earendil-works/pi/issues/8537

7. **#12648 pi-env 静默看门狗早于 hello 触发**（5 评论）
   30 秒静默检查在 daemon 应答 `hello` 前就启动，导致启动超 30 秒即失败。PR #13052 已修复。
   https://github.com/earendil-works/pi/issues/12648

8. **#12414 pi-durable 对截断工具调用直接返回 done**（4 评论）
   `stopReason: length` 且仅有 `codemode({})` 时返回 done，但 transcript 无工具结果也无最终文本，属于静默失败。
   https://github.com/earendil-works/pi/issues/12414

9. **#12510 codemode 解析错误缺少源码上下文**（3 评论）
   仅报 `codemode.js:line:col`，模型无法定位错误只能盲试，影响 shell 密集型脚本的可靠性。
   https://github.com/earendil-works/pi/issues/12510

10. **#13034 Bedrock 上 GPT-6.2 Astra/Sol 从 max 静默降为 xhigh**（3 评论，已关闭）
    推理强度静默降级会让用户误以为使用了最高档，可通过 `thinkingLevelMap` 配置修正。
    https://github.com/earendil-works/pi/issues/13034

## 4. 重要 PR 进展

1. **#13054 共享缓存编辑器布局，修复 #8029**
   cursor 移动与渲染各行反复重建 visual line map，改为共享一次缓存布局。直接解决大文本卡顿。
   https://github.com/earendil-works/pi/pull/13054

2. **#13053 按近期开销为昂贵内容帧限流**
   流式消息每 16ms 渲染整段 transcript，长会话中会占满 CPU；改为按帧实际成本动态间隔。
   https://github.com/earendil-works/pi/pull/13053

3. **#12959 流式 Markdown 增量 lexing**
   此前每帧对整条消息重新 lex，成本随长度线性增长；改为增量处理。
   https://github.com/earendil-works/pi/pull/12959

4. **#13056 无 Mermaid 块时跳过 Mermaid lex**
   Mermaid transformer 每帧对全文跑 `marked.lexer()` 后才判断是否存在 Mermaid 块，属纯浪费。
   https://github.com/earendil-works/pi/pull/13056

5. **#13040 工具晚注册时保留 transcript 工具顺序，修复 #12547**
   避免 `/reload` 或 resume 后系统提示工具列表重排引发缓存失效。
   https://github.com/earendil-works/pi/pull/13040

6. **#13052 客户端静默检查推迟到 hello 之后**（修复 #12648）
   启动慢于 30 秒的 daemon 不再被误判超时。
   https://github.com/earendil-works/pi/pull/13052

7. **#13037 测试提速：合并为单次 vitest、Chord 测试改为等待文件事件**
   将约 13 分钟的 `npm test` 降至约 90–130 秒。对贡献者体验与 CI 成本意义显著。
   https://github.com/earendil-works/pi/pull/13037

8. **#13028 / #13033 / #12759 @ 补全与路径处理系列**
   接受补全后插入普通路径而非保留 `@`，同时让以 `@` 开头的真实目录名可被工具正确解析。
   https://github.com/earendil-works/pi/pull/13028 · https://github.com/earendil-works/pi/pull/13033 · https://github.com/earendil-works/pi/pull/12759

9. **#13055 修复 Connection close 测试在 Windows 失败**
   Environments workflow 自 2026-12-09 起在 windows-latest 与 windows-11-arm 持续失败，该 PR 修复单测。
   https://github.com/earendil-works/pi/pull/13055

10. **#12932 / #12936 p4：跨插件共享外部登录与凭据生命周期**
    让账号类插件复用与服务端交互和页面 UI 相同的登录流程，不必重复实现。
    https://github.com/earendil-works/pi/pull/12932 · https://github.com/earendil-works/pi/pull/12936

## 5. 功能需求趋势

- **多模态输入扩展**：在已有 `images` 基础上，社区明确要求 prompt 命令支持视频与音频（#3200）。
- **TUI 与流式渲染性能**：编辑器大文本卡顿、整段重渲染、重复 lexing 是今日最集中的修复方向（#8029、#12959、#13053、#13056）。
- **提示缓存效率与成本**：Google 缓存命中率异常（#12965）与工具顺序导致的缓存失效（#12547）均被标为 p0，说明缓存已成为核心运维指标。
- **扩展与工具展示控制**：公开工具行展示 API、单行模式、扩展选择器适配终端高度（#10259、#13042），反映扩展生态对 UI 可编程性的需求。
- **provider 严格性与兼容性**：Kimi 重放 400（#8537）、Bedrock 推理强度降级（#13034）、qwen thinking level 截断（#12996），显示多 provider 适配仍是主要成本来源。
- **错误可诊断性**：codemode 解析错误缺源码片段（#12510）、嵌套 Error 信息丢失（#10650），指向针对错误信息的模型友好化改造。

## 6. 开发者关注点

- **缓存与成本可观测性**：开发者希望明确知道为何缓存未命中，而非在 0% 命中率与静默降级中排查。
- **静默降级与静默成功**：推理强度从 max 降为 xhigh、截断的工具调用返回 done，这类“无声失败”被认为比报错更危险。
- **Windows 与终端兼容性**：Shift+Enter 换行在 Windows Terminal、GNOME Terminal 上反复出现问题（#7175、#10529），跨终端键位处理仍是长尾痛点。
- **会话重放健壮性**：面对严格 provider，历史消息的 tool 消息顺序与 id 唯一性需要更强的规范化。
- **平台稳定性**：Windows CI 连续失败（#13055）与测试时长问题（#13037）影响贡献者信心，相关修复正在推进。
- **扩展隔离性**：共享 `ModelRuntime` 的子代理重复注册虚拟模型导致上下文失效（#12770），扩展生命周期管理需更清晰。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-12）

## 今日速览

今日发布 CLI v0.29.10 及配套的 Desktop v0.29.10、TypeScript SDK v0.1.51；Web Shell 侧新增活动 PR 优先展示，并有多项关于会话排序、遥测与 ACP 清理的修复 PR 提交。社区讨论最活跃的仍是 CI 稳定性（managed-agent / E2E 门禁失败）与会话/Token 管理问题，P1 级问题包括重复工具错误导致的 Token 浪费与 auto-compaction 越权执行。

## 版本发布

- **v0.29.10（CLI）**：官方声明无已知破坏性变更。特性更新为 Web Shell 现在会先列出活跃 PR、再列出已合并/已关闭 PR，并在摘要徽章中置顶最新的活跃 PR。
- **desktop-v0.29.10**：包含托管 Agent 相关测试与修复（如“在检查 claim 的 Turn 计划前排队消息”）。
- **sdk-typescript-v0.1.51**：捆绑 CLI 版本 0.29.10（前一版本捆绑 0.29.9）。
- 链接：https://github.com/QwenLM/qwen-code/releases

## 社区热点 Issues

1. **#14724 Main CI failed: Managed Agent 门禁（695 条评论，OPEN）** — 长期存续的 CI 失败跟踪，评论量极高，反映托管 Agent 门禁缺乏可识别测试的问题持续未解。https://github.com/QwenLM/qwen-code/issues/14724
2. **#14796 Main CI failed: Qwen Code CI（46 条评论，OPEN）** — 按提交跟踪的 CI 失败，涉及 macOS / Node 22 测试作业。https://github.com/QwenLM/qwen-code/issues/14796
3. **#14957 Main CI failed: E2E Tests（18 条评论，今日已关闭）** — E2E 沙箱测试失败已关闭，CI 噪音治理取得进展。https://github.com/QwenLM/qwen-code/issues/14957
4. **#10887 [P1] 重复工具错误无早期终止，会话空转消耗 5–14M Token** — 直接影响成本与会话可用性，是最受关注的核心缺陷之一，处于等待反馈状态。https://github.com/QwenLM/qwen-code/issues/10887
5. **#16418 [P1] 反复 auto-compaction 使只读 review skill 越权实现源码** — 安全与权限边界问题，对信任模型影响大。https://github.com/QwenLM/qwen-code/issues/16418
6. **#16188 [P1] Bot 工作流突发耗尽 GITHUB_TOKEN 速率限制，阻塞无关 CI** — 解释了大量 CI 失败的外部诱因，属基础设施层痛点。https://github.com/QwenLM/qwen-code/issues/16188
7. **#8097 [P2] 后台 Agent 协调缺口：重复工作、过早完成、send_message 非交互** — 多 Agent 场景的核心协调问题。https://github.com/QwenLM/qwen-code/issues/8097
8. **#20115 [P2] 单张超大图片导致 400-media 重试丢弃全部图片** — 视觉模型场景的新缺陷，被误报为“模型不支持图片输入”。https://github.com/QwenLM/qwen-code/issues/20115
9. **#13617 [P2] Session 交接命令：在角色间转移绑定会话的所有者** — 会话管理与 Workspace 角色体系的延续需求。https://github.com/QwenLM/qwen-code/issues/13617
10. **#2447 Skill 测试框架：录制、回放与断言验证** — 数百个 skill 缺乏自动化测试，属长期工程质量需求（创建于 2026-03）。https://github.com/QwenLM/qwen-code/issues/2447

> 其他值得关注：#14918（Web Shell 托管 Agent 失败信息无上下文、无 request id）、#20004（版本升级切换项目目录命名并静默克隆项目记忆，今日已关闭）、#1212（内置 general-purpose subagent 频繁触发，用户请求可禁用）。

## 重要 PR 进展

1. **#20165 feat(cli): 在 headless 与 SDK 结果中暴露结束原因** — 新增可选 `terminal_reason`，TypeScript/Python/Java SDK 均可见，便于区分正常完成、工具 hook 停止、安全拒绝等。https://github.com/QwenLM/qwen-code/pull/20165
2. **#20180 feat(telemetry): 为模型尝试追踪暴露展示安全的失败原因** — 新增低基数 `failure_reason` 属性，覆盖 LLM 请求 span、API 错误与重试事件。https://github.com/QwenLM/qwen-code/pull/20180
3. **#20141 feat(web-shell): 侧边栏重排过渡与按创建时间排序会话** — 提供稳定的会话排序选项，避免跨会话工作时列表跳动。https://github.com/QwenLM/qwen-code/pull/20141
4. **#18904 feat(web-shell): 在设置中暴露自动压缩阈值** — 将 `context.autoCompactThreshold` 显示为百分比（未设置时 85%），带校验与恢复默认。https://github.com/QwenLM/qwen-code/pull/18904
5. **#20177 fix(core): 将异步 hook 输出排除在回顾与记忆提取之外** — 避免 hook 块污染会话回顾与自动记忆。https://github.com/QwenLM/qwen-code/pull/20177
6. **#20176 fix(cli): 在终端级 headless API 错误时触发 StopFailure** — headless 运行在模型终结性错误或认证异常时通知一次。https://github.com/QwenLM/qwen-code/pull/20176
7. **#20164 fix(core): 聊天重置时丢弃未投递的异步 hook 输出** — 防止上一会话的 hook 输出进入新会话。https://github.com/QwenLM/qwen-code/pull/20164
8. **#20152 fix(serve): 在返回 HTTP 500 前记录 worktree 会话失败原因** — 便于定位会话创建/交接/分支失败。https://github.com/QwenLM/qwen-code/pull/20152
9. **#20182 fix(acp-bridge): 共享失败的会话启动清理以恢复大小检查** — 统一配置被拒或审批模式应用失败的清理路径。https://github.com/QwenLM/qwen-code/pull/20182
10. **#20156 fix(cli): 报告进行中的独立更新而不重新启动** — 当其他进程持有更新锁时，`/update` 提示更新进行中而非请求 supervisor 重启。https://github.com/QwenLM/qwen-code/pull/20156
11. **#20175 fix(web-shell,serve): 使携带的磁盘读数如实反映身份与新鲜度** — 采样失败时重发的旧读数现在标注来源文件系统与时效。https://github.com/QwenLM/qwen-code/pull/20175

## 功能需求趋势

- **会话与 Token 管理**：自动化压缩阈值可配置、Session 交接与所有者转移、重复工具错误提前终止（#10887、#13617、#18904）。
- **多 Agent / 托管 Agent 能力**：后台子 Agent 协调、Action parking 灰度门禁完善（#8097、#20037、#19476）。
- **可观测性与遥测**：模型尝试失败原因、headless 终止原因、托管 Agent 失败上下文（#20180、#20165、#14918）。
- **Web Shell / 桌面体验**：会话排序稳定性、移动端与平台相关入口显隐、设置项暴露（#20141、#19862、#18904）。
- **Skill 体系工程化**：skill 录制/回放/断言测试框架（#2447）。
- **架构重构**：将 `qwen serve` 拆分为独立包且不改变行为（#19476）。

## 开发者关注点

- **CI 稳定性是最高频噪音**：bot 自动生成的 CI 失败 issue 占据评论榜前列，且 bot 工作流本身会耗尽 GITHUB_TOKEN 触发更多失败（#14724、#14796、#16188）。
- **成本与失控风险**：长会话在死循环中消耗数百万 Token、auto-compaction 导致越权写代码，是用户最担心的可靠性问题。
- **静默 / 隐式行为**：版本升级改变目录命名并克隆项目记忆（#20004）、内置 subagent 频繁触发且难以禁用（#1212）、错误信息缺乏上下文（#14918），共同指向“行为需可预期、可关闭、可诊断”。
- **多模态输入健壮性**：单张超大图片导致整批图片被丢弃（#20115），说明多媒体请求的降级策略需要更精细。
- **测试与工程质量**：skill 缺乏自动化测试、测试环境清理与计时不稳定（#2447、#20150、#20174），是维护者持续投入的方向。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-12）

> 数据来源：github.com/Hmbown/DeepSeek-TUI

## 今日速览

今日无新版本发布。过去 24 小时内共有 4 条 Issue 更新、25 条 PR 更新（其中 15 条展示）。最值得关注的是 `prune_context` 工具"可发现但不可调用"的加载器/运行器状态不一致缺陷（#7770），以及 TUI 会话 JSON 在出现 "save skipped" 后永久停止推进的风险（#7769）。此外，自动化安全扫描因凭证权限不足无法分级告警（#7787）。

## 版本发布

无（过去 24 小时内无新 Release）。

## 社区热点 Issues

> 注：过去 24 小时内仅有 4 条 Issue 更新，以下为全部条目。

### 1. #7770 `prune_context` 可被发现但永远无法调用
- 标签：`agent-ready`、`status:awaiting-release`、`bug(tools)`
- 作者：thejayjetson | 评论：2 | 👍：0
- 要点：该工具能被发现，但每次调用都被拒绝，且报错信息反而建议使用这个刚被拒绝的工具（"Failed to locate tool: Tool 'prune_context' is not available..."）。加载器与运行器对"已加载状态"的判定不一致。
- 重要性：属于工具调用链的核心缺陷，直接影响 agent 的上下文管理能力，且报错会误导模型重复尝试。
- 链接：codewhale-hq/Codewhale Issue #7770

### 2. #7769 会话 JSON 在 "save skipped" 后永久停止推进
- 标签：`agent-ready`、`status:awaiting-release`、`bug(tui)`
- 作者：thejayjetson | 评论：2 | 👍：0
- 要点：长会话中反复出现 `terminal session save skipped; checkpoint retained`，会话 JSON 永久不再推进（不会追补），而 checkpoint 持续增长。
- 重要性：涉及会话持久化的可靠性，checkpoint 成为唯一副本，存在数据一致性隐患。
- 链接：codewhale-hq/Codewhale Issue #7769

### 3. #7788 待办列表在整个运行期间陈旧，模型看不到最新列表
- 标签：`bug`、`bug(tui)`
- 作者：wjq2026 | 评论：0 | 👍：0
- 要点：长任务开始时写入的待办列表可能直到运行结束都不变，期间实际工作已偏离，且没有任何机制暴露这种漂移。
- 重要性：影响长任务的计划—执行一致性，模型可能在过时计划上继续工作而无人察觉。
- 链接：codewhale-hq/Codewhale Issue #7788

### 4. #7787 定时安全扫描无法分级 GitHub 安全告警
- 作者：devin-ai-integration[bot] | 评论：0 | 👍：0
- 要点：`GITHUB_CODEWHALE_SECURITY_PAT` 未配置，默认 GitHub 凭证缺少告警读取权限，导致夜间安全扫描无法完成分级。
- 重要性：安全监控流程本身失效，属基础设施告警能力缺口。
- 链接：codewhale-hq/Codewhale Issue #7787

## 重要 PR 进展

### 1. #7789 会话恢复时重建答案消息
- 作者：SparkofSpike | 状态：OPEN
- 内容：承接 #7762，使选定答案在回合结束后仍能在会话恢复时重建为可见消息；目前该消息仅追加到可见转录、未被持久化。
- 链接：codewhale-hq/Codewhale PR #7789

### 2. #7762 将选定答案作为可跳转消息重新加入转录
- 作者：SparkofSpike | 状态：OPEN
- 内容：修复 `request_user_input` 表单关闭后答案消失等问题，使答案以用户消息形式重回合话并可跳转。
- 链接：codewhale-hq/Codewhale PR #7762

### 3. #7786 按厂商路由合约约束 Moonshot 的 `tool_choice`
- 作者：asto18089 | 标签：`area:localization`、`lang:zh` | 状态：OPEN
- 内容：此前 Chat 线向所有 Moonshot 路由发送 `tool_choice`，未遵守各模型合约；在 `strict_tool_mode` 下发送 `required`，默认路由 `kimi-k2.7-code` 的厂商约束不匹配。
- 链接：codewhale-hq/Codewhale PR #7786

### 4. #7767 新增按路由的 `literal_auto` 开关
- 作者：gaord | 状态：OPEN
- 内容：`[providers.<name>]` 表可设置 `literal_auto = true`，此时模型选择器写成 `auto`/`Auto`/`AUTO` 将原样发给供应商，而非被解析为引擎本地 `auto` 哨兵值。
- 链接：codewhale-hq/Codewhale PR #7767

### 5. #7768 在自动压缩后保留技能目录并遵守列表预算
- 作者：laozidabo | 状态：OPEN
- 内容：自动压缩可能在回合准备记录后移除 `skills_context` 历史事件，导致摘要成功但首个后续回合丢失技能目录。
- 链接：codewhale-hq/Codewhale PR #7768

### 6. #7779 在工具文本中披露强制的投递与列表上限
- 作者：asto18089 | 状态：OPEN
- 内容：`read_media` 仅公布了 5 MiB 传输上限，未说明默认读取需重新编码至 256 KiB 投递预算；此类上限应在模型做选择的位置披露。
- 链接：codewhale-hq/Codewhale PR #7779

### 7. #7785 校验导出目标前不创建导出目录（已关闭）
- 作者：asto18089 | 状态：CLOSED
- 内容：`codewhale sessions export --output <store>/newdir/x.tar.xz` 正确返回 `InvalidInput`，但失败前已对输出父目录执行 `create_dir_all`，导致被拒绝的导出仍改动了会话存储。
- 链接：codewhale-hq/Codewhale PR #7785

### 8. #7780 按原因拆分 shell 工作目录拒绝建议（已关闭）
- 作者：asto18089 | 状态：CLOSED
- 内容：`validate_shell_working_dir` 对两种拒绝原因和两种路径来源使用同一条固定恢复提示，导致多数建议与实际场景不符。
- 链接：codewhale-hq/Codewhale PR #7780

### 9. #7778 停止在工具输出中引用已退役的 File 工具（已关闭）
- 作者：asto18089 | 状态：CLOSED
- 内容：三处面向模型的字符串仍在教模型调用已退役的 `File` 工具（如 `call File with action="read"`）。
- 链接：codewhale-hq/Codewhale PR #7778

### 10. #7766 启动时探测供应商模型目录
- 作者：gaord | 状态：OPEN
- 内容：`open_runtime_threads_for_host` 在发布持久化的端点级目录后，执行与交互式启动相同的供应商目录刷新。
- 链接：codewhale-hq/Codewhale PR #7766

> 其他值得留意：#7776 移除不存在的 `api.deepseeki.com` 兼容主机；#7775 修正 base-URL authority 在 `?`/`#` 处的 WHATWG 边界处理；#7765 在中英文工具指南中描述 Python 代码模式与工具发现；#7763 修复 npm 冒烟测试的版本前缀误匹配（`0.10.50` 误判含 `0.10.5`）；#7751 记录 v0.10.5 为已发布版本。

## 功能需求趋势

> 以下方向仅基于上述 4 条 Issue 与所列 PR 摘要归纳，不代表更广泛社区统计。

- **上下文与状态管理可靠性**：`prune_context` 调度失败（#7770）、技能目录在自动压缩后丢失（#7768）、待办列表陈旧（#7788），共同指向长任务中"模型所见状态"与实际状态失同步的问题。
- **多供应商与路由兼容**：Moonshot 工具调用合约（#7786）、按路由的 `literal_auto`（#7767）、供应商模型目录探测（#7766）、base-URL 解析边界（#7775），显示多 provider 适配是当前活跃方向。
- **会话持久化与恢复**：会话 JSON 停止推进（#7769）、恢复时重建答案消息（#7789/#7762），聚焦会话数据的完整性与可恢复性。
- **工具文本与模型可引导性**：多处 PR（#7778、#7780、#7779）修正面向模型的提示与上限披露，体现"让模型拿到正确信息"成为独立关注点。
- **安全与发布工程**：安全扫描凭证缺口（#7787）、npm 版本比对修复（#7763）、发布记录同步（#7751）。

## 开发者关注点

- **发现与执行不一致**：工具可被发现却不可调用，且错误信息自相矛盾（#7770）——这是开发者体验中最直接的挫败点。
- **长会话数据可靠性**：会话 JSON 永久停滞、仅靠 checkpoint 兜底（#7769），开发者需要明确的追补或告警机制。
- **长任务的计划漂移无感知**：待办列表陈旧且无任何提示（#7788），缺乏漂移检测。
- **错误提示需按场景区分**：统一恢复建议在多种拒绝原因下给出错误指导（#7780），且仍在引用退役工具（#7778）。
- **资源上限需显式披露**：投递预算与列表上限未在工具文本中说明（#7779），模型无法据此做出正确选择。
- **副作用需在失败前消除**：被拒绝的导出操作仍改动了存储（#7785），反映校验顺序问题。
- **自动化基础设施可用性**：安全扫描因凭证权限不足而失效（#7787），需要补齐 PAT 配置与告警读取权限。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*