# AI CLI 工具社区动态日报 2026-12-19

> 生成时间: 2026-12-19 15:29 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析 · 2026-12-19

## 1. 生态全景

今日 9 个受监控工具中，仅 Claude Code（v2.1.353）、OpenAI Codex（0.180.0-alpha.7/8）、GitHub Copilot CLI（v1.0.129）发布新版本，Kimi Code CLI 完全无活动。整体态势从"功能扩张"转向"**稳定性与成本的收敛期**"：多家仓库的高赞议题集中在静默失败、配额不可解释、压缩/缓存策略失控，而非新特性请求。同时三处明显共性动作——**Skills 目录发现的标准化**（Claude Code MCP Skills GA、Copilot CLI `.copilot/skills/`、Gemini CLI `.agents/skills` PR）、**Windows 平台缺陷批量暴露**、**ACP/非交互通道与主 CLI 的能力对齐**——显示生态正在从单工具竞争走向配置与集成层的规范化。PR 侧今日普遍偏内部性能/安全加固，用户可见变化有限，信号更多在 Issue 侧。

## 2. 各工具活跃度对比

| 工具 | Issue 更新（24h） | PR 更新（24h） | Release | 当日最热议题 |
|---|---|---|---|---|
| Claude Code | 50（展示 20） | 2 | v2.1.353（MCP Skills GA、`earlier_results`、`ctrl+x d`） | #50270 Termux 失效（74 评论/70👍）、#59248 静默删会话（74 评论/50👍） |
| OpenAI Codex | 50 | 十余条（多为 bot 提交，已关闭） | 0.180.0-alpha.7 / .8（无变更日志） | #58530 配额权限（248 评论/254👍） |
| Gemini CLI | Top 20 中绝大多数为 agent 相关 | 10+（当日新提交无评论） | 无 | #22323 MAX_TURNS 误报成功（P1，14 评论） |
| GitHub Copilot CLI | 40 | 1（#5816，无关内容） | v1.0.129（目录权限持久化、项目级配置） | #5283 Free 账号远程环境被阻断（7 评论/12👍）；#5220 1h cache TTL（29👍） |
| Kimi Code CLI | 0 | 0 | 无 | — |
| OpenCode | 含 10+ 高热度条目 | 11（过半为 desktop） | 无 | #55378 空响应静默终止（21 评论）、#73525 汉字渲染空白（high） |
| Pi | 28 | 41 | 无 | #10956 cacheWarming 失效（23 评论/9👍） |
| Qwen Code | 含 113 评论的 CI 议题 | 10+ | 无 | #20732 Main CI failed（113 评论，Provisional） |
| DeepSeek TUI | 含 10 条精选 | 10 | 无 | #5093 Responses 方言 conformance（6 评论，长期未启动） |

补充：Pi 为 PR 吞吐最高（41 条，含 pi-roam/p4 桌面端产品化）；Claude Code PR 侧最冷（仅 2 条且无重大合入）。

## 3. 共同关注的功能方向

**① 成本与上下文/缓存经济性（最密集，7 个工具全部涉及）**
- Claude Code：auto-compact 窗口从 ~1M 降到 ~400K（#113413）、空闲 compaction 83% 丢失（#108789）
- Codex：配额消耗不可解释、`Unknown` 占比高达 45–85%（#58530/#68056/#68839）、缓存上下文放大致积分超支（#69054）
- Copilot CLI：#5220 请求 1 小时 prompt cache TTL（29👍，本批最高）
- Pi：cacheWarming 永不触发（#10956）、compaction 摘要 17k→164k 膨胀（#12242）、自动压缩死循环（#12483）、google-interactions 命中率 0%（#12965，P0）
- OpenCode：#61346 `/compact` 永久卡死；DeepSeek TUI：#7810 `prune_context` 无 opt-out 且破坏缓存前缀
- **诉求一致**：压缩与缓存必须可观测、可回退、有显式开关。

**② 静默失败 / 错误被伪装成成功（6 个工具）**
Gemini CLI #22323（MAX_TURNS 报 GOAL 成功）、Pi #13319（`pi -p` 输出 0 字节但退出码 0）、Qwen Code PR #21475（hook 退出码 2 但 stderr 空时静默放行）、Copilot CLI（`xhigh` 静默降级、ACP 忽略 `fusionTier`）、Claude Code（实验开关静默覆盖 CLAUDE.md，已 stale 关闭）、OpenCode（空 stop 响应 → PR #73539 有界续写）。共同诉求：**降级与失败必须显式告警**。

**③ 权限与策略治理**
- Copilot CLI：`/add-dir --save` 已落地，autopilot 下已批准动作仍被拒（#5783）
- OpenCode #72109：把 "Allow once" 藏进下拉菜单诱导 "Always allow"（13👍，精选最高）
- DeepSeek TUI #7795：禁用工具/hook 不传递到 sub-agents、shell 特性开关与 ACP
- Gemini CLI #22672：抑制 `git reset`/`--force` 等破坏性操作
- **趋势**：权限需跨会话持久化、行为统一、且策略必须下沉到所有子路径。

**④ Windows 平台稳定性（4 个工具批量暴露）**
Codex（Skydive、MSIX、`CreateProcessWithLogonW` 回归 #69290/#69384）、Pi（mock 测试打开真实浏览器标签页 #13371）、DeepSeek TUI（checkpoint 重试耗尽内存 #7794、300+ `git.exe` 风暴 #7809）、Qwen Code（Git Bash 依赖 #13323）。Windows 缺陷密度已明显高于其他平台。

**⑤ Skills / 插件生态标准化与信任链**
Claude Code MCP Skills GA 同日出现 Defender 误报 skill zip（#118660）与 Telegram 插件绕过白名单（#90965）；Gemini CLI 推进 `.agents/skills` 发现与符号链接一致性（#30950/#30953）但模型不主动调用（#21968）；Copilot CLI 严格 skill 校验破坏 VS Code 文档字段兼容（#5774）。**生态扩展的安全与兼容成本正在显性化**。

**⑥ ACP / 非交互模式对齐（Copilot CLI、OpenCode、Claude Code）**
Copilot CLI #4233/#2590/#5604/#4335（用量上报、插件可见性、模型路由、工具标题缺失）；OpenCode PR #71688（ACP effort 恒报 `"default"`）；Claude Code `claude -p` JSON 输出增强。以 Zed 为核心的编辑器集成用户要求 ACP 与交互式 CLI 等价。

**⑦ Subagent / Agent 行为可靠性（Gemini CLI、Pi、Claude Code）**
Gemini CLI 为当日主线（评估策略 #22601、Wayland 失败 #21983、临时脚本污染工作区 #23571）；Pi `agent_before_settle` 缺 `ctx.signal`（#10928）、共享 ModelRuntime 冲突（#12770）。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线 |
|---|---|---|---|
| Claude Code | 完整产品化 CLI：MCP/Plugins/TUI/Desktop/VS Code 多端 | 企业团队 + SDK/CI 集成方 | 原生二进制（glibc 依赖，无 JS 回退）——正因此付出 Termux/#50270、SIGILL/#80443 的兼容代价 |
| OpenAI Codex | 用量配额体系 + 沙箱 + 插件对账 | 付费订阅用户、CI 自动化 | Rust 核心、0.18x alpha 高频通道、MSIX/WindowsApps 打包 |
| Gemini CLI | Subagent 架构与上下文效率 | 开源贡献者、agent 框架研究者 | TypeScript + 零依赖 OS 沙箱提案（#19873，effort/large）、AST 感知读取（#22745 EPIC） |
| GitHub Copilot CLI | 权限/目录持久化、项目级配置共享、ACP 生态 | GitHub 组织用户、编辑器集成用户 | 围绕平台策略与 ACP 协议做一致性补全 |
| OpenCode | Desktop 端 Rune 自绘 UI 重写 | 桌面端为主入口的开发者 | 从 Electron/SolidJS 迁至自绘 Rune UI，正承担可访问性与 CJK 渲染代价 |
| Pi | Extension/子代理 API 契约 + 桌面产品化（pi-roam/p4） | 扩展作者、单账号本地模型用户 | 多 provider 兼容层 + 自建桌面客户端，PR 吞吐最高 |
| Qwen Code | Managed Agent 服务端并发与可扩展性、Web Shell | 托管服务/多租户场景 | 数据库为瓶颈（Session 锁/SQL 开销），推进 Bun AOT 与 `qwen serve` 独立成包 |
| DeepSeek TUI | 上下文裁剪/记忆管理、ATIF 轨迹评测 | 中文场景与评测生态 | 多语言检索（Baidu HTML 免密钥 hop）、ATIF-v2.0 导出 |
| Kimi Code CLI | — | — | 过去 24h 无活动 |

## 5. 社区热度与成熟度

**社区热度（按当日可量化声量）**
- 第一梯队：**Codex**（单议题 248 评论/254👍）、**Qwen Code**（CI 议题 113 评论）、**Claude Code**（两条 74 评论议题并列）、**Pi**（cacheWarming 议题 23 评论/9👍，28 Issue + 41 PR 为全生态最高吞吐）
- 第二梯队：**Copilot CLI**（40 Issue 更新 + 高赞 #5220 29👍）、**Gemini CLI**（Top 20 高度聚焦 agent）
- 第三梯队：**OpenCode**（desktop 与渲染集中，议题分散）、**DeepSeek TUI**（最热议题仅 6 评论，且 #5093 自 8 月未启动）
- 缺席：**Kimi Code CLI**（零活动）

**迭代阶段判断**
- **快速迭代（破窗期）**：Codex（alpha 通道 + bot 批量 PR）、OpenCode（2.6 Rune pin 单日两次 bump）、Pi（41 PR/日含桌面端产品化）、Qwen Code（包结构重构 + Web Shell 界面扩张）
- **成熟但承压（回归期）**：Claude Code（PR 侧最冷但长期高热度 Issue 7 个月未解）、Copilot CLI（PR 无实质进展，交付靠 release）
- **结构性重构期**：Gemini CLI（安全加固批次 + `.agents` 规范）、DeepSeek TUI（0.10.x 稳定性债 + 上下文管理重做）

**成熟度警示信号**：多条高热度议题长期未闭合——Claude Code #50270（4 月至今）/ #59248、Codex #42398（9 月至今）、Qwen Code #16320（11-04 至今）、DeepSeek TUI #5093（8-02 至今，not started）。而当日多条长期 Issue 以 `stale`/`needs-info` 关闭（Claude Code #82371/#90965，Copilot CLI 多条），说明维护队列存在"高热度未解 + 低价值自动关闭"并存的结构问题。

## 6. 值得关注的趋势信号

**① "静默行为"已成行业最强不满来源，且正被转化为硬性契约**
跨 6 个工具的同构问题（静默删数据、静默降级、静默截断且退出码 0、静默忽略配置）指向同一结论：用户要求的是**可见通知 + 显式开关 + 恢复路径**三元组。对开发者的参考：在选型或集成时，应把"失败是否可观测"与"行为是否可关闭"列入评估项，而非只看功能列表；Qwen Code PR #21475、OpenCode PR #73539 这类"把静默改为显式"的补丁，价值往往高于新特性。

**② 成本可控性优先于能力激进**
四家社区同时把压缩/缓存策略问题列为首要议题，且 Claude Code 把 auto-compact 窗口从 ~1M 降到 ~400K 被明确判定为"能力回退而非优化"。开发者应关注默认阈值的每次变更，并在 SDK/CI 场景中显式固定压缩与缓存参数，避免被默认策略变更影响成本模型。

**③ 默认值即产品决策，社区用高赞投票**
`daemon_auto_start` 默认常驻（Codex #48195，👍199 而评论仅 21）、归档任务只能 Unarchive 不能 Delete（评论 40/👍27）、"Allow once" 被藏进菜单（OpenCode #72109，13👍）。高赞低评论的组合说明这是**共识性偏好而非待讨论争议**——采纳成本低、体感收益高，是社区贡献者的高性价比切入点。

**④ 原生/自绘架构的兼容代价正在集中兑现**
Claude Code 原生 glibc 二进制切断 Termux 与老 CPU、Copilot CLI Windows 凭据 chunk 塞满 Credential Manager 影响整机、OpenCode Rune 自绘 UI 破坏 Windows 屏幕阅读器与 CJK 渲染、Pi Windows 测试打开真实浏览器。**架构现代化≠体验现代化**：对跨平台与可访问性有硬要求的团队，应优先验证回退路径与字体/无障碍树支持，而非仅看性能指标。

**⑤ 平台合规与集成协议成为新的竞争维度**
ACP 通道的功能对齐（用量上报、插件可见性、模型路由、工具标题）与 MCP 的身份/会话隔离（Copilot CLI #5799 重认证后仍用旧 Entra 身份）、MCP 提示注入防护（Gemini CLI #30954/#30956/#30883）说明集成层正从"能连上"转入"连得对、连得安全"。企业多租户环境的风险落点已从模型本身转移到**凭据生命周期与工具内容的不可信边界**。

**⑥ 生态出现"重复劳动"与规范待收敛**
Gemini CLI 两个独立 PR 解同一 Whisper 校验问题（#30951 vs #30949），且多条 PR 缺关联 issue（`status/need-issue`）；Skills 发现路径则出现 `.gemini/skills` / `.agents/skills` / `.copilot/skills/` 三套并存。对扩展作者的参考：**skill/插件资产应做多路径兼容与字段最小化**（避免依赖 VS Code 专属字段导致 #5774 类断裂），并预留迁移成本。

**⑦ 长期数据可靠性风险被低估**
DeepSeek TUI #7769（session JSON 停摆，checkpoint 成唯一副本）+ #7794（checkpoint 重试耗尽内存）、OpenCode #54588（重复 `function_call_output` 会话永久不可恢复）、Claude Code #59248（会话保留期清理无恢复）。建议任何以 CLI 为主要产出的团队**独立于工具自身做会话/轨迹归档**，不依赖单一 checkpoint 或保留策略。

**待观察与不采纳项**：Pi #13373（README 添加外部优惠 API 链接，已 CLOSED，属非技术噪音，社区已自行过滤）；Qwen Code #19584（无密钥 MCP 搜索）、#13633（取消 Turn 的 hook 信号设计）仍需维护者表态，属于可能改变扩展契约的开放议题，建议跟踪而非提前依赖。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告

> 数据来源：github.com/anthropics/skills，数据截止 2026-12-19
> 注意：PR 数据中评论数字段缺失（`undefined`），
> 全部 👍 为 0，因此 PR 热度以“排序位次 + 更新活跃度”衡量；Issues 有完整评论/点赞数据。

---

## 1. 热门 Skills 排行（PR 前 8）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **mcp-builder** — [PR #1742](https://github.com/anthropics/skills/pull/1742) | 修复 `mcp>=2` 导入断裂 | `streamablehttp_client` 更名、改用 `create_mcp_http_client` 配置自定义 header（Fixes #1668） | OPEN |
| 2 | **skill-creator** — [PR #1298](https://github.com/anthropics/skills/pull/1298) | 触发评测隔离 + Windows/运行时容错 | 并行 worker 探测互相竞争、Windows 管道 `select()` 失败、运行时错误被误判为未触发 | OPEN |
| 3 | **Notion Spec→实现 + 简历审计** — [PR #1245](https://github.com/anthropics/skills/pull/1245) | 将产品/技术规格转为可执行的 Notion 任务与验收标准 | 双 Skill 打包提交，跨工具工作流 | OPEN |
| 4 | **pyxel** — [PR #525](https://github.com/anthropics/skills/pull/525) | Python 复古游戏开发（2D、像素画、精灵、图块地图、Pyxel Cube） | 面向 example-skills marketplace 的垂直领域插件 | OPEN |
| 5 | **webapp-testing** — [PR #1980](https://github.com/anthropics/skills/pull/1980) | 移除 `with_server.py` 中的 `shell=True` | 命令注入风险，agent 生成命令字符串直接进 shell | OPEN |
| 6 | **document-typography** — [PR #514](https://github.com/anthropics/skills/pull/514) | AI 生成文档的排版质检 | 孤词换行、寡行段落、编号错位 | OPEN |
| 7 | **md2video-audio** — [PR #1703](https://github.com/anthropics/skills/pull/1703) | Markdown 直出 MP4 + 类人配音 | 零成本内容生产线 | OPEN |
| 8 | **proofcore-contract-auditor** — [PR #1771](https://github.com/anthropics/skills/pull/1771) | Solidity/Rust 合约静态分析 + TON 链上公证 | Web3 审计凭证上链 | OPEN |

**补充观察**：前 15 条全部为 OPEN，无一 merged。多个 PR 为同一修复目标并行提交（如 #2211 明确写明“不关闭 issue，因为一半由其他 PR 覆盖”），说明存在分流竞争、维护者审核积压。

---

## 2. 社区需求趋势（Issues 提炼）

- **信任边界与安全**（[#492](https://github.com/anthropics/skills/issues/492)，47 评论 / 👍3，OPEN）
  社区 Skill 以 `anthropic/` 命名空间分发，冒充官方 Skill，用户可能为伪造 Skill 授予提权权限。这是全仓库讨论量最高的话题，已更新至 2026-12-17。

- **组织级分发与协作**（[#228](https://github.com/anthropics/skills/issues/228)，17 评论 / 👍8）
  期待 org-wide 共享技能库，替代“下载 .skill → Slack 传 → 手动在 Settings > Capabilities 上传”。

- **触发评测可靠性**（[#556](https://github.com/anthropics/skills/issues/556) 13 评论 / 👍7；[#1352](https://github.com/anthropics/skills/issues/1352) 6 评论；[#1383](https://github.com/anthropics/skills/issues/1383) 5 评论）
  `run_eval.py` 的 `claude -p` 触发率为 0%；`--num-workers > 1` 时跨 worker 串扰 skill UUID 导致系统性零触发；基准布局不匹配、Windows 触发评测失效。**这是数量最集中的问题簇**。

- **上下文成本控制**（[#1487](https://github.com/anthropics/skills/issues/1487)，5 评论）
  `claude-api` skill 单次调用即注入约 156k token，直接耗尽上下文窗口。

- **Skill 编写规范/描述质量**（[#202](https://github.com/anthropics/skills/issues/202) 8 评论，CLOSED；[#2064](https://github.com/anthropics/skills/issues/2064) 5 评论）
  skill-creator “像开发者文档而非可执行指令”；theme-factory 的描述只讲“是什么”，不讲“何时用”。

- **记忆与 Agent 状态**（[#1329](https://github.com/anthropics/skills/issues/1329)，10 评论）
  `compact-memory`：用符号化表示压缩长时运行 agent 的状态，同时讨论了外部贡献是否被接受。

- **质量门禁流水线**（[#1385](https://github.com/anthropics/skills/issues/1385)，8 评论）
  提议三关流水线：任务前校准 → 对抗性评审 → 交付验证。

- **Agent 治理**（[#412](https://github.com/anthropics/skills/issues/412)，6 评论，CLOSED）
  策略执行、威胁检测、信任评分、审计轨迹。

- **Skill 去重与打包**（[#189](https://github.com/anthropics/skills/issues/189)，6 评论 / 👍9）
  `document-skills` 与 `example-skills` 装出完全相同的 Skill，造成上下文重复。

- **跨平台健壮性**（[#1120](https://github.com/anthropics/skills/issues/1120)，5 评论）
  xlsx `recalc.py` 在 Windows 因未保护的 `socket.AF_UNIX` 崩溃。

- **平台功能请求**（[#1143](https://github.com/anthropics/skills/issues/1143)，7 评论 / 👍22）
  修改账号邮箱以防工作区数据丢失——点赞最高，但属于平台层面而非 Skill 层面。

**方向归纳**：文档/办公套件（docx、pptx、xlsx、pdf）是 PR 数量最多的修复战场；**skill-creator 与评测体系、MCP 构建**是社区提交最密集的两条技术主线；新 Skill 提案则集中在垂直领域（游戏、Web3、视频、设计排版）与 Agent 治理/记忆。

---

## 3. 高潜力待合并 Skills（评论活跃且近期仍在更新）

按最近更新日期与提交密度筛选：

1. **[PR #2211](https://github.com/anthropics/skills/pull/2211)**（更新 2026-12-19）mcp-builder：评测运行不完整时明确报错，而非打分或崩溃（Refs #2201）
2. **[PR #2212](https://github.com/anthropics/skills/pull/2212)**（更新 2026-12-19）pdf：修复 `/Kids` 子结构中可填写字段被丢弃（#1883）
3. **[PR #2215](https://github.com/anthropics/skills/pull/2215)**（更新 2026-12-19）slack-gif-creator：`add_frame()` 中 ndarray 未转 RGB（#1886）
4. **[PR #2214](https://github.com/anthropics/skills/pull/2214)**（更新 2026-12-19）web-artifacts-builder：`react-resizable-panels` 锁定 major 3（#1893）
   > 以上 4 条同一作者 AdityaxDeore 于 11-14 集中提交、12-19 集中更新，属于小型确定性缺陷修复，落地阻力最小
5. **[PR #525](https://github.com/anthropics/skills/pull/525)**（更新 2026-12-13）pyxel 游戏开发 Skill——生命周期最长（3 月创建，10 个月仍活跃），且指向 example-skills marketplace，属于“新增 Agent Capability”类，若通过则示范垂直 Skill 的准入方式
6. **[PR #1975](https://github.com/anthropics/skills/pull/1975)**（更新 2026-12-12）pptx：`--cols < 1` 前置校验（Fixes #1809）
7. **[PR #1730](https://github.com/anthropics/skills/pull/1730)**（更新 2026-12-02）academy-guide：替换 2 个 404 文档链接，附 `curl -sIL` 验证
8. **[PR #1681](https://github.com/anthropics/skills/pull/1681)**（更新 2026-11-19）skill-creator：`package_skill.py` 独立执行失败（`ModuleNotFoundError: scripts.quick_validate`）
9. **[PR #1792](https://github.com/anthropics/skills/pull/1792)**（更新 2026-11-01）/ **[PR #1980](https://github.com/anthropics/skills/pull/1980)**（更新 2026-11-01）——docx 超时误报成功、webapp-testing `shell=True`

**判断标准与提示**：上述高潜力条目均为**修复类**且附有 issue 编号；而新增 Skill（#1245、#1703、#1771）虽评论排序靠前，但缺少“关联 issue + 官方维护者回应”证据，落地节奏不确定。

---

## 4. Skills 生态洞察

**社区当前最集中的诉求不是“再多几个新 Skill”，而是把已有的能力做对、做可信**——触发评测失效、上下文膨胀、Windows 兼容、安全注入与命名空间冒充，全部指向同一命题：Skills 已从“创意展示”阶段进入“工程可靠性与信任治理”阶段，而审核侧（PR 全 OPEN）正成为生态的主要瓶颈。

---

**数据可信度说明**：PR 评论数与点赞数在本次抓取中不可用，报告未做任何数值推断；热度排序仅依据仓库返回顺序与时间戳。

---

# Claude Code 社区动态日报 · 2026-12-19

> 数据来源：github.com/anthropics/claude-code（Releases 过去 24 小时 / Issues 过去 24 小时内更新 50 条，展示前 20 / PR 过去 24 小时内更新 2 条）

---

## 1. 今日速览

今日唯一新版本 **v2.1.353** 正式将 **MCP 服务器提供的 Skills 转为普遍可用**，并为 `claude -p` 的 JSON 输出补充 `earlier_results`，同时在 TUI 中新增 `ctrl+x d` 用于拒绝被拦截的站点或命令。社区层面，**`/advisor` 命令即将于 1 月 5 日弃用**成为当天最集中的讨论点（文档缺失 + 反对弃用的功能请求同日提出）；此外，**静默保留清理删除会话记录**（#59248）与 **Termux/Android 因 glibc 原生二进制彻底不可用**（#50270）仍以 74 条评论并列热度第一，长期未修复。

---

## 2. 版本发布

### v2.1.353
- **MCP Skills 普遍可用**：由 MCP 服务器提供的 Skills 现在正式 GA。
- **`claude -p --output-format json` 新增 `earlier_results`**：当后台工作触发新一轮 turn 时，输出此前各轮的回答。
- **新增 `ctrl+x d` 快捷键**：用于拒绝被拦截的站点或命令，并直接进入下一个提示。
- 其余变更在所提供的 Release 摘要中被截断（原文止于 “Added ima”），此处不作补充。

— 发布页：https://github.com/anthropics/claude-code/releases

---

## 3. 社区热点 Issues（10 条）

| # | 标题 | 状态 / 热度 | 价值与反应 |
|---|---|---|---|
| **#50270** | v2.1.113+ 在 Termux/Android 上失效：原生二进制依赖 glibc，无 JS 回退 | OPEN · 74 评论 · 👍70 | 自 v2.1.113 起入口从 `cli.js` 改为 glibc Linux 原生二进制，Termux 平台直接不可用。**全站评论数最高、点赞最高**，且自 4 月挂到 12 月仍未解决，是最典型的“打包策略回归”。https://github.com/anthropics/claude-code/issues/50270 |
| **#59248** | 静默保留清理删除会话记录，无警告、无开关、无恢复 | OPEN · 74 评论 · 👍50 | 工作区超过保留期的对话记录被静默删除，用户失去 resume/view/recover 能力（数据丢失）。**并列评论第一 + 高点赞**，直接影响可恢复性信任。https://github.com/anthropics/claude-code/issues/59248 |
| **#108789** | 长暂停中 83% 的空闲 compaction 丢失：governor 驱逐与近上限拒绝 | OPEN · 14 评论 | 615 次 ≥200k 上下文的长暂停里仅 104 次触发了 `compact_on_return`，其余 511 次重写全部上下文。量化了成本/性能缺陷，对长会话用户影响显著。https://github.com/anthropics/claude-code/issues/108789 |
| **#113413** | 2.1.334 起 auto-compact 默认窗口从 ~1M 降到 ~400K（所有原生 1M 模型） | OPEN · 13 评论 · 👍8 | 压缩点从约 967K 提前到约 367K，且覆盖 `-p` 与 SDK 运行，仅有一条提示。**成本与能力回退**类回归，企业/SDK 用户关注度高。https://github.com/anthropics/claude-code/issues/113413 |
| **#80443** | 在 pre-SSE4.1 CPU 上因 SIGILL 崩溃；请求更低基线的构建 | OPEN · 8 评论 | 与 #50270 同属“原生二进制抬高了 CPU/平台基线”问题，Linux 老机器被排除，反映出打包策略的连带影响。https://github.com/anthropics/claude-code/issues/80443 |
| **#117467** | 恢复 Desktop Code 标签页的常驻上下文面板（2026-12-13 更新中移除） | OPEN · 8 评论 · 👍27 | 当日**点赞最高**的功能请求之一，指向最近一次桌面端更新删除的可观察性 UI。反应强烈，属于近期 UX 倒退。https://github.com/anthropics/claude-code/issues/117467 |
| **#93205** | “静默回合”：Monitor/channel 事件后允许模型空输出且不渲染 | OPEN · 7 评论 | 优化 TUI 噪音（背景任务通知后的空 `Human:` 行），属 TUI/工具链体验细化，关联 #91996、#43993。https://github.com/anthropics/claude-code/issues/93205 |
| **#118718** | Advisor 弃用公告：原因、关闭日期与继任方案？ | OPEN · 2 评论 · 👍4 · 今日新建 | 官方文档页与平台文档均未说明 `advisor` 状态，用户无法判断迁移路径。**当天新开**，与 #118732 形成组合诉求。https://github.com/anthropics/claude-code/issues/118718 |
| **#118732** | 请求重新考虑弃用 `/advisor` 命令 | OPEN · 2 评论 · 👍3 · 今日新建 | 用户称每日依赖它“用更强模型拿第二意见而不烧掉整段配额”，并提到 **1 月 5 日**为关闭时间。成本治理相关弃用引发的直接反弹。https://github.com/anthropics/claude-code/issues/118732 |
| **#111274** | VS Code 扩展 2.1.327 丢失路径含 U+3000（全角空格）目录的 project/local 设置 | OPEN · 3 评论 · 👍2 | Windows + VS Code 回归，路径编码处理不当导致设置丢失，对日文/东亚目录名用户是隐蔽破坏。https://github.com/anthropics/claude-code/issues/111274 |

**其他当日变动（简记）**
- **#118660** CLOSED：Windows 同步的 skill zip（`claude-skill-*.zip`）被 Microsoft Defender 判为 `Trojan:Script/Sabsik.EN.A!ml` 并循环重试——Skills 分发链路的误报问题。https://github.com/anthropics/claude-code/issues/118660
- **#90965** CLOSED（stale）：Telegram 频道插件的 `/start`、`/help`、`/status` 在 `gate()` 之前注册，绕过 `dmPolicy` 白名单响应任意用户——插件侧安全边界问题。https://github.com/anthropics/claude-code/issues/90965
- **#82371** CLOSED（stale）：服务端实验开关注入 “Do not call the AgentTool unless the user requested it”，静默覆盖 CLAUDE.md 里配置的 subagent 工作流——**配置优先级**类争议。https://github.com/anthropics/claude-code/issues/82371
- **#98793** CLOSED：请求 Claude apps gateway 支持 1 小时 prompt cache TTL（Bedrock 相关成本诉求）。https://github.com/anthropics/claude-code/issues/98793
- 另有 4 条 GitHub 集成类 Issue（#105499 / #105475 / #105444 / #105432）以 `needs-info` 关闭，内容为 claude.ai 连接诊断，信息价值低。https://github.com/anthropics/claude-code/issues/105499

---

## 4. 重要 PR 进展

过去 24 小时内仅更新 **2 条 PR**，无法凑齐 10 条；以下为全部内容：

1. **#116004 [OPEN] Check flag values in gh.sh**（作者 mhegazy，创建 2026-12-10，更新 2026-12-19，👍0）
   让 `scripts/gh.sh` 对其 flag 取值更严格：以 `-` 开头的值被拒绝；需要取值却缺失的 flag 被拒绝。属于仓库脚手架脚本的健壮性加固，对 CLI 行为无直接影响。
   https://github.com/anthropics/claude-code/pull/116004

2. **#24321 [CLOSED] fix(hookify): make file rules match Write tool content**（作者 ashwingopalsamy，创建 2026-02-09，更新 2026-12-19，👍0）
   修复 hookify 文件规则匹配：此前 `Write` 走的是 `tool_input.content`，导致针对 `new_text`（含旧式 `event: file` + `pattern`）的规则匹配不到 `Write` 载荷。对依赖 hookify 做写入校验的团队有实际价值。
   https://github.com/anthropics/claude-code/pull/24321

> 说明：条目数量远低于历史常态，PR 侧当日无重大功能合入。

---

## 5. 功能需求趋势

从当日全部 Issues 的标签与主题看，社区诉求集中在以下方向：

- **成本与上下文治理（`area:cost` / `area:core`）**：auto-compact 窗口被下调（#113413）、空闲 compaction 大量失效（#108789）、1 小时 prompt cache TTL（#98793）、反对弃用 `/advisor` 以控制配额（#118732）。这是当日**最密集**的方向。
- **跨平台与打包基线（`area:packaging` / `platform:android` / `platform:linux` / Windows）**：glibc 原生二进制切断 Termux（#50270）、pre-SSE4.1 触发 SIGILL（#80443）、Windows 路径含 U+3000 丢设置（#111274）。原生化带来的兼容性代价持续暴露。
- **IDE 与桌面端体验（`area:ide` / `area:desktop` / `platform:vscode`）**：恢复 Desktop Code 标签页常驻上下文面板（#117467）、VS Code 设置加载回归（#111274）、侧栏搜索图标缺失（#90963）。
- **TUI 与交互细节（`area:tui`）**：静默回合与空行渲染（#93205）、拦截提示的快捷处理（v2.1.353 的 `ctrl+x d`）。
- **Skills / 插件分发与安全**：MCP Skills GA 的同日，出现 Defender 误报 skill zip（#118660）与 Telegram 插件绕过白名单（#90965），说明扩展生态的安全与信任问题正在浮现。
- **文档与弃用治理（`area:docs`）**：`/advisor` 弃用缺少原因、日期与继任方案说明（#118718）。

---

## 6. 开发者关注点

- **“静默行为”是最强的不满来源**：保留清理删数据无提示（#59248）、实验开关覆盖 CLAUDE.md（#82371）、auto-compact 阈值下调仅一条提示（#113413）——诉求一致：**给出可见通知、显式开关与恢复路径**。
- **原生二进制的平台代价**：Termux/Android 彻底不可用（#50270，74 评论、70 赞，7 个月未解）与老 CPU SIGILL（#80443）指向同一根因：缺少 JS 回退或更低基线构建。
- **成本可控性优先于默认激进化**：压缩窗口从 ~1M 降到 ~400K 被视为能力回退而非优化；`/advisor` 的弃用直接触动配额成本预算。
- **可观察性 UI 回退引发快速反弹**：#117467 在 4 天内拿到 27 赞，说明上下文面板这类“看得见的状态”对桌面端用户是刚需。
- **扩展生态的信任链仍需补强**：skills 同步产物触发杀软误报循环（#118660）、通道插件鉴权顺序错误（#90965）。
- **维护队列信号**：当日多条长期 Issue 以 `stale` / `needs-info` 关闭（#82371、#90965、#90963、#105479 等），高热度但未解决的新产品结构问题（#50270、#59248）仍在 OPEN，建议关注其优先级变化。

---

*注：本日报仅基于所提供的 GitHub 数据生成；Release 摘要被截断部分、PR 评论数缺失（原数据为 undefined）均未做推测性补充。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-19

## 1. 今日速览

今日 Codex 仓库更新主要由两条 0.180.0 alpha 通道版本与一批 TUI/Rust 侧内部优化 PR 构成；社区侧则以**用量配额异常消耗**（#58530、#68056、#68839、#69054）和**Windows 沙箱/Skydive 回归**（#69290、#69243、#69384、#61769）两大议题为主线持续发酵，其中 12 月配额话题评论数已达 248、点赞 254，是当前热度最高的开放 Issue。

## 2. 版本发布

过去 24 小时更新了两个 alpha 预发布版本，仅提供版本号级说明，未见具体变更日志：

- **rust-v0.180.0-alpha.8** — Release 0.180.0-alpha.8（[链接](https://github.com/openai/codex)）
- **rust-v0.180.0-alpha.7** — Release 0.180.0-alpha.7（[链接](https://github.com/openai/codex)）

说明：两个 Release 的正文均只包含标题行，未列出修复条目或破坏性变更，建议关注后续稳定版 changelog。

## 3. 社区热点 Issues

1. **[#58530] 12 月用量限额：要求保留 Plus 订阅的 ChatGPT High 与 Codex/Work 访问权限**（OPEN，评论 248，👍254）
   社区声量最高的议题，作者感谢 OpenAI 持续开放能力，同时请求在 12 月配额调整中保留原有权限。高点赞说明这是影响付费用户日常可用性的策略性问题，而非单纯 bug。→ [链接](https://github.com/openai/codex/issues/58530)

2. **[#48195] CLI 应将 `daemon_auto_start` 改为显式开启（opt-in）**（OPEN，评论 21，👍199）
   反对"持久化、自更新的后台守护进程默认常驻"的设计，要求默认 `false`。评论少但点赞极高，是典型的**默认值争议**，涉及安全与可审计性。→ [链接](https://github.com/openai/codex/issues/48195)

3. **[#69290] Windows：Store 包安装到副盘时 Skydive 报 "Unexpected Skydive process"**（OPEN，评论 26，👍11，当日新建）
   12 月 19 日当天提出即获 26 条评论，说明是影响面广的安装路径相关回归，与 Windows MSIX 打包分发强相关。→ [链接](https://github.com/openai/codex/issues/69290)

4. **[#69243] Windows：配置文件 ACL 授予 FILE_DELETE_CHILD 时 Skydive 报 "Couldn't load saved tasks"**（CLOSED，评论 19，👍5）
   与 #69290 同源（Skydive / 沙箱权限），已被关闭，可作为 ACL 权限校验导致的沙箱任务加载失败参考案例。→ [链接](https://github.com/openai/codex/issues/69243)

5. **[#68056] Plus/Windows：空闲状态下配额被持续消耗，周额度耗尽且 84.9% 显示为 "Unknown"**（OPEN，评论 7）
   与 #68839、#69054 共同构成"配额可观测性"集群：用户无法解释用量去向，且 `Unknown` 占比极高。→ [链接](https://github.com/openai/codex/issues/68056)

6. **[#68839] ChatGPT Plus 共享配额异常快速耗尽（GPT-6.3 Astra Medium，45.6% unknown 用量归属）**（OPEN，评论 6）
   与上条互证：不同用户、不同模型均出现大量无法归属的用量，指向计量链路而非单账号问题。→ [链接](https://github.com/openai/codex/issues/68839)

7. **[#69054] Codex Desktop 在 GitHub Actions 监控场景下缓存上下文过度放大、积分消耗过高**（OPEN，评论 4）
   指出常规状态检查、文件/日志读取会反复处理超大缓存会话上下文，是**成本控制与上下文缓存策略**的专业反馈。→ [链接](https://github.com/openai/codex/issues/69054)

8. **[#69384] Windows MSIX 26.1215.4371.0 / codex-cli 0.179.0-alpha.5.1 提权沙箱回归：`CreateProcessWithLogonW failed: 3`**（OPEN，评论 4，当日新建）
   明确给出回归区间（26.1212.4238.0 可用 → 新版失败），并定位到切换到 `WindowsApps` 下 app-contained command-runner 路径，属**升级即坏**的高优先级沙箱问题。→ [链接](https://github.com/openai/codex/issues/69384)

9. **[#52197] Desktop/Dots：`send_message_to_thread` 对已存在且可见的 Dot 返回 "thread not found"**（OPEN，评论 18）
   此前成功、后续失败的不稳定行为，涉及 app-server 与 Dots/线程状态管理，影响自动化与工具调用可靠性。→ [链接](https://github.com/openai/codex/issues/52197)

10. **[#42398] 外层只读沙箱下 `codex exec` 因 `installation_id` 需写权限而失败**（OPEN，评论 11）
    与已关闭的同类问题 #51293（`CODEX_HOME` 只读）一致，说明**只读环境（CI/云容器）启动链路**仍存在写依赖，影响在受控沙箱内运行 Codex 的团队。→ [链接](https://github.com/openai/codex/issues/42398)

其他值得关注：**[#37231] macOS 显示器休眠锁屏后 Locked Computer Use 在密码框出现前退出**（评论 23）；**[#46182] 桌面端归档任务缺少 Delete 操作，只有 Unarchive**（评论 40，👍27）；**[#29451] 已在 Codex TUI 内联展示图片产物**（已关闭，👍89，说明图像/TUI 呈现是长期高需求）。

## 4. 重要 PR 进展

今日 PR 多为 `copyberry[bot]` 提交并已关闭的内部改进，集中在 **TUI 体验、缓存/发现链路性能、生命周期与测试稳定性**：

1. **[#69322] TUI 独立开关成员用量与用量限额警告**：`codex-hide-member-usage` 可隐藏用量分析、估算与用量链接，同时隐藏 `/status` 中的 ChatGPT 配额行，但保留 token 计数与上下文窗口信息。与社区对配额的关注直接相关。→ [链接](https://github.com/openai/codex/pull/69322)
2. **[#69318] TUI 滚动到 transcript 顶部时加载更早消息**：修复翻页后首条消息跳动、用户需再次滚动才能看到历史的问题。→ [链接](https://github.com/openai/codex/pull/69318)
3. **[#69270] TUI composer 上方预览已折叠的问题**：仅显示问题数量不足以让用户知道待回答内容，并修正应答快捷键与队列召回冲突。→ [链接](https://github.com/openai/codex/pull/69270)
4. **[#69298] 将废弃的空会话从 TUI agents 概览中剔除**：区分"其他窗口的空编辑器"与"已启动但暂无预览的任务"。→ [链接](https://github.com/openai/codex/pull/69298)
5. **[#69262] TUI 中悬停整条换行链接即高亮**：按链接出现次数编号，避免仅高亮鼠标所在行或误高亮指向同一 URL 的其他链接。→ [链接](https://github.com/openai/codex/pull/69262)
6. **[#69310] 按单模型 ETag 不匹配刷新模型目录**：仅匹配目录级 ETag 才续期缓存 TTL，修复单模型 ETag 命中被误当作整体新鲜。→ [链接](https://github.com/openai/codex/pull/69310)
7. **[#69320] 跳过冗余的动态工具目录写线程历史**：客户端以不同顺序重发同一工具集时不再新增历史记录，复用已持久化目录及其顺序。→ [链接](https://github.com/openai/codex/pull/69320)
8. **[#69297] 为 executor 与 MCP 发现阶段的远程元数据查询设定上限**：避免连接停滞或 `environment/info` 请求在 MCP 配置 RPC 超时生效前拖住整个发现流程。→ [链接](https://github.com/openai/codex/pull/69297)
9. **[#69303] 插件对账阶段允许有界并行下载**：通过 `CODEX_MAX_PARALLEL_PLUGIN_DOWNLOADS` 最多并行下载 8 个插件包，默认仍串行，并按批次限制 16 MiB 流量。→ [链接](https://github.com/openai/codex/pull/69303)
10. **[#69289] 单次遍历截断已执行工具调用参数**：修复每次截断都重新扫描当前输出全部工具调用并重算元数据大小的问题；另有 **[#69288]** 让 `codex plugin list --json` 跳过不必要的目录查询，避免目录失败影响已安装插件列举。→ [链接](https://github.com/openai/codex/pull/69289) / [#69288](https://github.com/openai/codex/pull/69288)

补充：**[#69268]** 为 `--remote` 注册的远端 executor 启用插件对账（本地 ChatGPT 鉴权 + 插件启用 + 托管配置加载完成后通告 `plugin/reconcile`）；**[#69301]** 封装 turn 环境的完整生命周期（区分选择、启动、连接状态，处理 executor 离线）；**[#69316]** 让 V2 collaboration 工具指引与 code mode 可用性一致；**[#69266]** 稳定 sandbox、approval 与 Git attribution 测试。

## 5. 功能需求趋势

从过去 24 小时更新的 50 条 Issue 提炼，社区焦点集中在以下方向：

- **用量/配额计量与可观测性（最热）**：#58530、#68056、#68839、#69054 一致指向配额消耗不可解释、`Unknown` 用量占比过高、以及缓存上下文放大导致的成本失控；对应 PR #69322 也在调整配额展示开关。
- **Windows 沙箱与桌面端稳定性**：Skydive 无法启动、任务无法加载、提权沙箱 `CreateProcessWithLogonW` 回归、MSIX / `WindowsApps` 路径变更引发的问题成批出现，是最密集的 bug 类别。
- **只读/受限环境可运行性**：`codex exec` 在只读 `CODEX_HOME` 或外层只读沙箱下失败，反映 CI、云容器等自动化场景的实际门槛。
- **CLI/TUI 默认行为与可控性**：`daemon_auto_start` 默认常驻的争议（👍199）代表用户对"默认开启后台/自更新行为"的抵触，偏好显式 opt-in。
- **桌面端会话与状态一致性**：归档云任务缺删除动作、Dots 线程"找不到"、桌面会话不向 Web/iOS 同步，指向多端会话生命周期与同步问题。
- **computer-use 可靠性**：macOS 锁屏后无法完成解锁（#37231）、Windows elevated sandbox 就绪但 runner alias 缺失（#61769），说明自动化接管系统的边界场景仍不稳定。
- **TUI 呈现能力**：图像产物内联预览（#29451，👍89）与多项 TUI 交互改进 PR 共同显示终端体验是持续的需求面。

## 6. 开发者关注点

- **成本与配额必须可解释**：多位用户在模型行为正常的情况下观察到额度被消耗，且大量用量无法归属，开发者需要明细化的用量归因，而非仅有"总消耗 + Unknown"的粗粒度显示。
- **升级即回归的风险**：多个 bug 明确标注了从可用版本到失败版本的区间（如 #69384、#69290、#61769），开发者对 0.17x → 0.18x alpha 通道的沙箱与打包路径稳定性存在信任成本。
- **受限环境的启动依赖仍是硬伤**：安装 ID、`CODEX_HOME` 等写操作在只读环境下阻塞启动，README 层的"沙箱内运行"体验尚未打通，相关 Issue 长期未关闭（#42398 自 9 月起）。
- **默认值即产品决策**：后台守护进程默认常驻、归档任务只能 Unarchive 不能 Delete，属于低修复成本但高体感的设计取舍，社区用高点赞表达明确偏好。
- **多端状态一致性诉求**：桌面端会话丢失、Dots 线程状态漂移、跨端同步缺失，直接影响以桌面端为主力入口的开发者的日常连续性。
- **PR 高速迭代但需信号**：今日大量改进集中在性能与内部正确性（缓存 TTL、远程元数据超时、参数截断、并行下载上限），对终端用户可见的变化有限，建议关注 alpha 转稳定版时的汇总说明。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 · 2026-12-19

## 今日速览

今日无新版本发布，社区焦点集中在 **agent/子代理可靠性**：subagent 在 MAX_TURNS 截断后被报告为 GOAL 成功（#22323，14 条评论，为今日最热）、browser subagent 在 Wayland 下失败（#21983）、agent 自行生成临时脚本污染工作区（#23571）。PR 侧出现明显的**安全加固批次**（untrusted_context 边界转义与 MCP resource_link 包裹、Whisper 模型下载 SHA-256 校验、stdio MCP 沙箱），且多为当日新提交、尚无评论。

## 社区热点 Issues（Top 10）

1. **#22323 [p1] MAX_TURNS 截断被误报为 GOAL 成功** — 作者 matei-anghel｜14 评论 / 👍2
   重要原因：`codebase_investigator` 子代理自身结果已说明"达到轮次上限、未做任何分析"，却仍返回 `status: "success"` + `Termination Reason: "GOAL"`，即故障被静默吞掉。这是 P1 且评论数最高，直接影响 agent 结果可信度，维护者侧仍有 `status/need-retesting`。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#19873 [p2] 零依赖 OS 沙箱 + 执行后意图路由，释放模型的 bash 亲和性** — 作者 abhipatel12｜9 评论 / 👍1
   重要原因：主张 Gemini 3 模型原生按 POSIX 工具链（grep/cat/sed/awk）工作，应用沙箱而非限制来发挥这一优势；属于 `effort/large` 的架构级提案，讨论热度仅次于 #22323。
   https://github.com/google-gemini/gemini-cli/issues/19873

3. **#22232 [p3] browser_agent 会话接管与锁恢复** — 作者 hsm207｜8 评论
   重要原因：`BrowserManager.ts` 对锁定的浏览器 profile（如 `sessionMode: 'persistent'`）采取 fail-fast 策略，导致 persistent 模式实际可用性差；客户报障类。
   https://github.com/google-gemini/gemini-cli/issues/22232

4. **#22745 [p2] AST 感知读文件/搜索/建图的收益评估 EPIC** — 作者 gundermanc｜7 评论 / 👍1
   重要原因：以精确读取方法边界来减少回合数，是"上下文效率"方向的纲领性 issue，并衍生出 #22746（推荐 tilth/glyph 作为起点）。
   https://github.com/google-gemini/gemini-cli/issues/22745

5. **#21968 [p2] Gemini 很少主动使用 skills 与 sub-agents** — 作者 rnett｜7 评论
   重要原因：作者自述为 anecdotal，但问题直指扩展机制的实际触发率——除非显式指令，否则模型几乎不会自动调用自定义 skills/subagent。该问题与今日 PR #30953（`.agents/skills` 发现）、#30950（符号链接 skills）形成的"skill 发现/加载"链条互相呼应。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#21983 [p1] browser subagent 在 Wayland 下失败** — 作者 sigmaSd｜5 评论 / 👍1
   重要原因：Linux 桌面环境的 P1 平台兼容问题，输出仅为 "Browser Agent Finished" 而无有效结果。
   https://github.com/google-gemini/gemini-cli/issues/21983

7. **#23571 [p2] 模型在随机位置创建临时脚本** — 作者 galdawave｜4 评论
   重要原因：在仅允许 shell 执行的限制下，模型会在多个目录生成大量 edit 脚本，清理成本高、影响干净提交。
   https://github.com/google-gemini/gemini-cli/issues/23571

8. **#22672 [p2] Agent 应抑制破坏性操作** — 作者 abhipatel12｜4 评论 / 👍1
   重要原因：复杂 git 操作中模型会使用 `git reset` / `--force`，尽管存在更安全的替代路径；DB 等资源维护场景同样有风险，属安全性诉求。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **#24246 [p2] 工具数超限触发 400 错误** — 作者 gundermanc｜3 评论
   重要原因：标题为 "> 128 tools"，正文描述为 "more than 400 tools" 时出现 400 错误（两处数字不一致，需维护者澄清）；核心诉求是 agent 应更聪明地限制生效工具范围。已挂 `status/need-information`。
   https://github.com/google-gemini/gemini-cli/issues/24246

10. **#22186 [p1] get-shit-done 输出钩子导致崩溃** — 作者 businesscasual98｜3 评论
    重要原因：在打印用户摘要接近完成时稳定崩溃，P1 且可持续复现，属输出钩子链路的稳定性隐患。
    https://github.com/google-gemini/gemini-cli/issues/22186

## 重要 PR 进展（Top 10）

> 说明：以下 PR 均无评论数据（评论数未记录），多为 12-19 当日提交的新 PR，尚处于待评审阶段。

1. **#30954 修复 wrapUntrusted 对 `</untrusted_context>` 的转义**（size/s，`status/need-issue`，作者 KR-007J）
   改为大小写不敏感并允许尾部空白，与现有大小写不敏感的 `UNTRUSTED_CONTEXT_REGEX` 对齐，防止不可信内容逃出隔离边界。
   https://github.com/google-gemini/gemini-cli/pull/30954

2. **#30956 将 MCP `resource_link` 块纳入 untrusted_context 包裹**（size/s，作者 KR-007J）
   `transformResourceLinkBlock` 中的 resource_link 此前未加不可信边界，此 PR 与 text 块保持一致，补上 MCP 侧的提示注入防护缺口。
   https://github.com/google-gemini/gemini-cli/pull/30956

3. **#30883 沙箱化 stdio MCP 服务器并强制执行扩展启用限制**（size/l，作者 liaopinghua）
   修复工具沙箱、`extensions.disabled`、`extension-enablement.json` 损坏条目、用户级禁用可被静默绕过的问题。今日规模最大、安全影响最广的 PR。
   https://github.com/google-gemini/gemini-cli/pull/30883

4. **#30951 / #30949 Whisper 模型下载改用固定 SHA-256 校验**（均 size/m）
   现状仅校验字节数且依赖 Content-Length，内容错误的文件也会被重命名入 `~/.gemini/whisper_models` 并被 `isModelInstalled()` 判定为已安装。两个独立 PR 解同一问题（#30891），评审时需择一或合并。
   https://github.com/google-gemini/gemini-cli/pull/30951 ｜ https://github.com/google-gemini/gemini-cli/pull/30949

5. **#30953 支持从 `.agents` 目录发现 skills**（size/m，作者 payal-tyagi07）
   在 `.gemini/skills` 之外新增 `.agents/skills` 发现路径，且 `.gemini` 目录缺失时仍可用，附回归测试。与 #21968 反映的 skill 可用性直接相关。
   https://github.com/google-gemini/gemini-cli/pull/30953

6. **#30950 folder trust 发现阶段列出符号链接 skills**（size/m，作者 mydd7）
   此前信任对话框不显示符号链接的 workspace skills，但 skill loader 会跟随链接加载，形成"已信任后才暴露"的不一致。
   https://github.com/google-gemini/gemini-cli/pull/30950

7. **#30952 修复 `mcp add -e` 截断环境变量值**（size/s，作者 mydd7）
   `-e TOKEN=abc==def` 被截断为 `TOKEN=abc`，`-e EMPTY=` 则什么都不存，但两种都输出 "Added" 并退出码 0，会静默破坏 base64 token 与连接串。
   https://github.com/google-gemini/gemini-cli/pull/30952

8. **#30846 stream-json 模式下正确上报 shell 非零退出码**（size/m，作者 duya-aaa，12-15 提交）
   退出码 42 的命令此前在 `--output-format stream-json` 中产生成功的 `tool_result`；两条 headless 执行路径现在会同时保留输出并上报失败。
   https://github.com/google-gemini/gemini-cli/pull/30846

9. **#30955 修复 LLMJudge 判定解析与"错误当作 NO"投票**（size/m，作者 KR-007J）
   修正 `LLMJudge.judgeYesNo` 中否定/冲突后缀被误判、以及异常被计为否票的两个解析缺陷，并补单测。评估结果的可靠性问题。
   https://github.com/google-gemini/gemini-cli/pull/30955

10. **#30947 Windows 下不依赖 shell 管道的 YAML lint + #30946 shell 历史导航光标位置 + #30923 本地 admin 设置被忽略时告警**（均 12-18/19）
    分别解决原生 Windows 上 `npm run preflight` 失败与 UTF-8 旧编码问题、shell 模式历史导航需按两次上箭头、以及本地 settings 中 `admin` 段被静默忽略而管理员误以为限制生效。
    https://github.com/google-gemini/gemini-cli/pull/30947 ｜ https://github.com/google-gemini/gemini-cli/pull/30946 ｜ https://github.com/google-gemini/gemini-cli/pull/30923

## 功能需求趋势

- **子代理（subagent）成熟度是一级主线**：今日 Issues Top 20 中绝大多数与 agent 相关，覆盖子代理评估策略（#22601）、本地 subagent Sprint 1（#20195）、轨迹经 `/chat share` 可见（#22598）、仓库内 agent 示例策展（#18283）、codebase_investigator 改进（#18282）。
- **上下文与 token 经济学**：AST 感知的读取/搜索/建图（#22745、#22746）、"Tactful Extraction" 减少大文件读取导致的上下文膨胀（#19561，基线约 36.6k tokens/turn，大文件读取曾增 +15k/turn）、用原生文件工具维护 task tracker（#21000）。
- **安全与不可信边界**：不可信内容包裹（#30954、#30956）、MCP 沙箱与扩展启用限制（#30883）、抑制破坏性命令（#22672）、模型下载校验（#30951/#30949）。
- **skills / subagent 的"被自动发现与自动触发"**：从目录发现（#30953）、符号链接发现一致性（#30950）到模型主动调用率低（#21968）。
- **平台兼容**：Wayland 下 browser subagent（#21983）、Windows preflight 与 YAML lint（#30947）。
- **工具规模与可观测性**：工具数过多导致 400（#24246）、CLI 自身机制"自知"以正确指导用户（#21432）、行为级 eval 用于修交互卡死（#22465）。

## 开发者关注点

- **失败被伪装成成功最令人不满**：#22323 的 GOAL/success 误报、#30952 的静默截断且退出 0、#30923 的 admin 配置静默忽略、#30951 的下载仅校验字节数，共同构成"静默错误"类痛点，且今日已有对应修复 PR。
- **agent 行为可预测性与工作区洁净度**：随机落盘临时脚本（#23571）、交互式提示处卡死（#22465 vite 场景）、需要两次上箭头的历史导航（#30946）。
- **扩展能力的实际生效链路断裂**：skills 建议被加载但目录不展示（#30950）、`.agents` 目录不被发现（#30953）、模型不主动调用（#21968）。
- **多个 PR 缺少关联 issue**（#30954、#30955、#30956、#30957、#30948、#30951 带 `status/need-issue`），另有同题重复实现（#30951 vs #30949），社区贡献聚焦度高但存在重复劳动，评审前需先对齐 issue。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-19）

## 今日速览

v1.0.129 发布，落地了社区呼声最高的 `/add-dir --save` 目录权限持久化能力，并支持从 `.copilot/skills/` 与 `.copilot/mcp-config` 加载项目级配置。Issue #2284（持久化允许目录）与 #4482（permissions-config 不生效）双双关闭，#4233（ACP usage_update）、#5655（MCP 工具名不一致）等 ACP/插件一致性缺陷也已修复。与此同时，1.0.128 引入的严格 skill 校验导致插件技能加载回归（#5774）成为新的关注点。PR 侧过去 24 小时无实质进展。

---

## 版本发布

### v1.0.129（2026-12-18）

- **目录访问可持久化**：通过 `/add-dir <dir> --save` 或在符合条件的权限提示中选择保存，可将文件夹访问权限延续到同一仓库的后续会话；`/list-dirs` 查看已保存目录，`/remove-dir` 撤销授权。
  - 直接回应 Issue #2284（22 👍，已 CLOSED）与 #4482（已 CLOSED）。
- **项目级配置加载**：支持从 `.copilot/skills/` 加载项目 skills，从 `.copilot/mcp-config` 加载 MCP servers，仓库内的团队配置得以共享。

---

## 社区热点 Issues

> 按“值得关注程度 + 社区热度”挑选，共 10 条。

1. **#5283 [OPEN] 个人 Copilot Free 账号的远程环境因 remote-control 策略被阻断** — 7 评论 / 12 👍
   个人账号（无组织归属）启用 Remote 时，本地入站设置显示已开启但环境状态报错。这是过去 24 小时评论最多的 issue，涉及 Free 档用户能否使用远程协作的核心可用性问题。
   https://github.com/github/copilot-cli/issues/5283

2. **#5220 [OPEN] 为 Claude 模型提供 1 小时 prompt cache TTL 选项** — 5 评论 / 29 👍
   交互式使用中 5 分钟默认缓存 TTL 经常过期，导致重复计费。本批 issue 中 👍 最高，直接关系成本，是模型侧最强烈的用户诉求。
   https://github.com/github/copilot-cli/issues/5220

3. **#5473 [OPEN] Windows 下 `copilot-keychain-chunk.*` 凭据累积耗尽 Credential Manager** — 5 评论 / 3 👍
   凭据条目不清洗，vault 满后**整机所有应用**都无法存储凭据。影响范围超出 Copilot CLI 本身，属于高优先级平台缺陷。
   https://github.com/github/copilot-cli/issues/5473

4. **#2284 [CLOSED] 请求 `/add-dir` 目录在会话间持久化** — 5 评论 / 22 👍（更新于 2026-12-19）
   积压近 9 个月的高赞需求，已在 v1.0.129 中实现，建议升级验证。
   https://github.com/github/copilot-cli/issues/2284

5. **#5774 [OPEN] 1.0.128 回归：插件 skills 因 SKILL.md frontmatter 使用 VS Code 文档字段而加载失败** — 4 评论 / 8 👍
   严格 skill 校验拒绝 `user-invocable`、`argument-hint` 等 VS Code 官方文档字段，导致 Agent Plugins 内置技能直接不可用。新版本引入的兼容性断裂，影响插件作者。
   https://github.com/github/copilot-cli/issues/5774

6. **#4233 [CLOSED] `--acp` 模式补齐 `usage_update`（上下文窗口 + AI credits）** — 4 评论 / 4 👍
   使 Zed 等 ACP 客户端能显示与交互式 statusline 一致的用量指示，ACP 生态一致性重要一步。
   https://github.com/github/copilot-cli/issues/4233

7. **#2590 [CLOSED] 通过 Marketplace 安装的插件在 ACP 下不可用** — 4 评论 / 3 👍
   交互式 CLI 中可见的 agents/skills 在 ACP 通道丢失，同样是 ACP 与主 CLI 的功能对齐问题。
   https://github.com/github/copilot-cli/issues/2590

8. **#5783 [OPEN] autopilot 模式下 Assisted Permissions 拒绝已预先批准/聊天中批准的动作** — 2 评论
   用户看不到授权提示却持续被拒绝，切换模式后才恢复。自动化场景下的权限判定逻辑存在矛盾，与目录持久化主题相关。
   https://github.com/github/copilot-cli/issues/5783

9. **#5799 [OPEN] 重新认证后恢复的会话仍保留旧 MCP 身份** — 2 评论
   切换 Microsoft Entra 账号后，恢复的会话仍以先前身份发起 Dataverse MCP 读取。多租户环境下的会话隔离与凭据刷新问题，有数据合规隐患。
   https://github.com/github/copilot-cli/issues/5799

10. **#5604 [OPEN] ACP 模式忽略 `fusionTier=high`，退回 Standard 路由** — 2 评论
    同一 prompt 在 `copilot -p` 下走 HydraFusion 求解+评判级联，但在 ACP 下路由不同。非交互模式与交互模式的模型路由不一致，影响自动化输出质量与成本预期。
    https://github.com/github/copilot-cli/issues/5604

**其他已关闭的值得关注项**：#3823（`xhigh` 静默降级为 medium，无提示）、#4335（ACP `toolCall.title` 只给摘要、隐藏实际 shell 命令，影响客户端审批安全）、#5655（`preToolUse` 与 `permissionRequest` 的 MCP toolName 格式不一致）、#5574（`-p` 模式下 agent 成功但无输出时报错）、#5630（向 BYOK 提供商发送稳定会话 ID）、#5028（`create_pull_request` 报错但 PR 实际已创建）。

---

## 重要 PR 进展

过去 24 小时内本仓库仅有 **1 条** PR 更新，且不构成可评估的重要进展：

- **#5816 [OPEN] Dariandawnblixtleo hue patch 1** — 作者 dariandawnblixtleo-hue，2026-12-19 创建，0 👍，无描述内容，从命名看与 CLI 核心功能无明确关联。
  https://github.com/github/copilot-cli/pull/5816

除此之外**没有其他 PR 可列出**，故无法凑满 10 条。今日功能交付主要由 v1.0.129 的 release 承担，而非 merge 的 PR 记录。

---

## 功能需求趋势

从这 40 条 issue 中可提炼出五个方向：

1. **权限与目录治理**（最密集）：会话级权限丢失（#2284）、配置文件 `allowed_directories` 与 `/add-dir` 行为不一致（#4482）、autopilot 下已批准动作仍被拒（#5783）。趋势明确指向“权限需要跨会话持久化且行为统一”，v1.0.129 是对这一趋势的首个正式回应。

2. **ACP / 非交互模式的功能对齐**：#4233、#2590、#5604、#4335 集中反映 ACP 通道在用量上报、插件可见性、模型路由、工具标题上的缺失。以 Zed 为主的编辑器集成用户正在要求 ACP 与交互式 CLI 达到同等能力。

3. **模型侧精细控制**：#5220（Claude 1 小时缓存 TTL）、#3823（xhigh 静默降级）、#5518（Gemini 4 Neon/Hydrogen 上报 medium）、#5604（fusionTier 路由）。开发者不再满足于“选个模型”，而是要求对缓存时长、推理强度、路由层级的显式可控与可观测。

4. **插件与 Skills 生态**：#5774（严格校验破坏 VS Code 文档字段兼容）、#2590（Marketplace 插件在 ACP 不可见）、#5655（hook 事件工具名不一致）。v1.0.128 引入 Agent Plugins 1.1 与严格校验后，兼容性维护成为新负担。

5. **MCP 覆盖面扩展**：#5765 提出浏览器场景应优先调用页面暴露的 WebMCP 工具而非点击 UI；#5799 暴露 MCP 身份与会话凭据的绑定问题。MCP 正从“能连上”走向“连得对、连得安全”。

---

## 开发者关注点

**高频痛点**

- **凭据与身份生命周期管理**：Windows Credential Manager 被 `copilot-keychain-chunk.*` 条目塞满（#5473），影响整机；重新认证后会话仍以旧 Entra 身份访问 MCP 资源（#5799）。这两条都指向凭据清理与刷新机制缺失。
- **静默行为降级**：`xhigh` 无提示降级到 `medium`（#3823）、ACP 忽略 `fusionTier`（#5604）、Gemini 请求上报为 medium（#5518）。开发者要求降级必须显式告警而非静默发生。
- **自动化（`-p` / ACP）可靠性**：agent 成功但无输出时整体报错（#5574），工具报错但动作实际已执行（#5028，`create_pull_request` 已建 PR）。CI/流水线集成者对“结果与报错不一致”容忍度低。
- **审批弹窗的信息完整性与准确性**：ACP 审批弹窗只显示自然语言摘要而非实际 shell 命令（#4335），这是安全相关的可用性缺陷；autopilot 下已授权动作仍被拒（#5783）。
- **权限配置的双轨制**：`/add-dir` 与 `permissions-config.json` 的 `allowed_directories` 效果不一致（#4482）让人难以预测权限状态，现已从目录持久化角度部分缓解。
- **账号档位限制的隐性门槛**：Copilot Free 个人账号无法启用远程环境（#5283，评论最多），暴露出远程协作对组织归属的依赖，个人开发者缺乏清晰路径。

**建议关注**：优先升级到 v1.0.129 验证目录持久化；使用 Agent Plugins 的团队需评估 1.0.128+ 严格 skill 校验对现有 SKILL.md 的影响（#5774 仍未关闭）；自动化脚本维护者应回归测试 `-p` 的空输出行为（#5574 已关闭，建议确认）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报（2026-12-19）

## 1. 今日速览

今日无新版本发布，社区焦点集中在 Desktop 端回归与本地化渲染问题：2.6 "Rune rewrite" 引入的无障碍倒退（#72299，已关闭）和中文/汉字渲染异常（#72600、#73525）成为讨论最密集的话题，Rune pin 在一天内连续两次 bump（#73534、#73550）显示维护者正在追修。核心侧，围绕"空响应静默终止"的长期 repro 议题 #55378（21 条评论）今日仍有新进展，并有对应 PR #73539 引入有界自动续写；同时 WSL 移动端消息不同步（#73531 / PR #73537）已闭环。

## 2. 社区热点 Issues（10 条）

1. **#55378** [OPEN][reproduced] Assistant 仅返回 reasoning、无文本无工具调用时静默结束会话
   - 为何重要：这是 #49673 在 V2 上的复现，属于"对话无故终止"类核心可用性缺陷，长期活跃（10 月创建，今日仍在更新），21 条评论、4 👍，是今日评论数最高的 Issue。相关 PR #73539 已给出方向。
   - https://github.com/anomalyco/opencode/issues/55378

2. **#72299** [CLOSED][regression] Desktop 2.6 Rune 重写破坏 Windows 屏幕阅读器（NVDA 无法朗读回复/浏览模式）
   - 为何重要：2.6.0 用自绘 Rune UI 替换 Electron/SolidJS DOM 应用（PR #70567）带来的可访问性倒退，标签为 `status/regression`、`status/repro-simulated`。今日已关闭，是本轮桌面架构迁移代价的典型样本，18 条评论。
   - https://github.com/anomalyco/opencode/issues/72299

3. **#72600** [OPEN] 中文/汉字渲染异常（Windows + macOS）
   - 为何重要：跨平台影响中文用户，17 条评论、讨论活跃，与 #73525 构成同一渲染问题的两条线索。
   - https://github.com/anomalyco/opencode/issues/72600

4. **#73525** [OPEN][severity:high] macOS Desktop 汉字渲染为空白（dev-1501/1502），会话侧栏与对话视图中的中文字符不可见
   - 为何重要：标记为 high severity，纯中文消息显示为空气泡；被 Rune pin bump #73534 引用（Refs #73525），已是 hotfix 追踪目标。
   - https://github.com/anomalyco/opencode/issues/73525

5. **#37844** [OPEN][perf/core] 缓存 Location 导致 MCP 子进程倍增
   - 为何重要：V2 托管服务为每个活跃/缓存 Location 保留完整 MCP 子进程集，实测单个健康服务下约有 10 组重复 MCP 进程，属资源泄漏类性能问题，13 条评论、3 👍。
   - https://github.com/anomalyco/opencode/issues/37844

6. **#72109** [OPEN][feature/desktop] 权限弹窗把 "Allow once" 藏进下拉菜单，引导用户选择 "Always allow"
   - 为何重要：安全默认值与人机交互设计问题，作者视角清晰；13 👍 为精选列表中最高，社区认同度高，10 条评论。
   - https://github.com/anomalyco/opencode/issues/72109

7. **#61346** [OPEN][reproduced] `/compact` 在 provider 失败或仅返回 SSE keepalive 时永久卡在 "Compacting"（>90 分钟无报错无重试提示）
   - 为何重要：上下文压缩是长会话刚需，缺少超时与错误反馈导致会话必须手动 interrupt 恢复。
   - https://github.com/anomalyco/opencode/issues/61346

8. **#54588** [OPEN][reproduced] 复用的 tool-call ID 产生重复 `function_call_output`，会话永久不可恢复
   - 为何重要：已定位根因的持久性数据损坏，一旦发生无法自愈（`Duplicate function_call_output for call_id 'read:1'`）。
   - https://github.com/anomalyco/opencode/issues/54588

9. **#71760** [OPEN] `{file:...}` apiKey 间歇性解析为空，请求不带 Authorization 发出
   - 为何重要：自定义 OpenAI 兼容 provider 的凭据注入偶发失效，直接报 "You didn't provide an API key"，对企业私有配置影响大。
   - https://github.com/anomalyco/opencode/issues/71760

10. **#73428** [CLOSED] `opencode-pty` 守护进程：已退出 shell 命令遗留 parked actor 线程（2.6.3）
    - 为何重要：继 #63976（僵尸子进程已修）之后的同源泄漏，每次 shell 调用都会留下线程直到守护进程终止，属 2.6.3 已知遗留。
    - https://github.com/anomalyco/opencode/issues/73428

补充关注：**#63712**（按时间段的模型可用性/价格与回退，已关闭，涉及 DeepSeek 高峰 2x 计费）、**#73434**（macOS Desktop Cmd+R 失效 + `experimental.browser/*` RPC 400）、**#62779**（被挂起的会话永不写 `time_idle`，侧栏长期显示 running）、**#68730**（question 工具弹窗打开时 TUI 会话内查找不可用）、**#73531**（移动端消息需重启 Desktop 才出现，已被 PR #73537 关闭）。

## 3. 重要 PR 进展（11 条）

1. **#73539** `feat(core): continue after empty stop responses` — 为 `finish: "stop"` 的空响应加入有界自动续写，正面对应 #55378/#49673 的静默终止问题。（rekram1-node）
   - https://github.com/anomalyco/opencode/pull/73539

2. **#73549** `fix(desktop): render @session: references as session title chips` — 助手回复中的 `@session:ses_...` 引用渲染为可点击的 `@Session Title` 芯片，Closes #73546。
   - https://github.com/anomalyco/opencode/pull/73549

3. **#73550** `chore(desktop): bump rune pin to 5748afe11c8` — 第二次 Rune pin 更新（11 个 dev 提交），紧随 #73534；纯 SHA 固定更新，指向渲染层快速追修节奏。
   - https://github.com/anomalyco/opencode/pull/73550

4. **#73537** [CLOSED] `fix(desktop): adopt shared WSL background service instead of spawning a second sidecar` — 修复 WSL 插件无条件再启一个未管理 sidecar 导致移动端消息不同步，Closes #73531。
   - https://github.com/anomalyco/opencode/pull/73537

5. **#73547** `perf(desktop): keep composer-body and toolbar warm across tab switches` — 在 composer 视觉输入未变时不再重建 shell 与 toolbar，覆盖 30 条（fp30）与 2,016 条（fp2016）消息的 3 标签页基准。
   - https://github.com/anomalyco/opencode/pull/73547

6. **#73535** [CLOSED] `perf(desktop): omit resting shared fade tracks from working session stamp` — 打开标签页不再在第 2 帧重建整棵时间线子树，缓解已稳定标签页首次切回时的冷缓存 miss。
   - https://github.com/anomalyco/opencode/pull/73535

7. **#73517** `feat(desktop): apply optional markdown-* theme tokens in Rune MarkdownStyle` — Rune 桌面端支持 markdown 主题 token，Closes #61221，Addresses #72255。
   - https://github.com/anomalyco/opencode/pull/73517

8. **#73424** `fix(tui): skip placeholder footer before model resolves` — Rust TUI 启动时在模型解析完成前不再绘制占位 footer，Closes #73335。
   - https://github.com/anomalyco/opencode/pull/73424

9. **#66728** `fix(core): preserve earlier terminal replies in coalesced subagent reports` — 后台 shell 先于 subagent 结束时，合并上报不再丢失早前终态回复，Closes #66712（11 月创建，今日更新）。
   - https://github.com/anomalyco/opencode/pull/66728

10. **#71688** `fix(acp): report the default agent's pinned variant as the session's effort` — ACP `session/new` 此前总把 `effort` 报为 `"default"`，改为反映默认 agent 模型 pin 的 variant，Fixes #71008。
    - https://github.com/anomalyco/opencode/pull/71688

11. **#68264** `fix(tui): move page and buffer home/end keys to focused input` — TUI 输入框内 PageUp/PageDown 之前只滚动 transcript、Home/End 无效，改为作用于聚焦输入，Closes #68243。
    - https://github.com/anomalyco/opencode/pull/68264

其他：**#73381** [CLOSED]（行内仅勾选时间时把 age 放入状态槽，使行变单行）、**#73545**（TUI clear 时保留 session location，Closes #73544）、**#72962**（nix hashes 机器人更新）。

## 4. 功能需求趋势

- **桌面端（Rune UI）质量与体验成为主线**：今日 15 条 PR 中过半为 `desktop` 范围（性能、主题 token、会话引用芯片、WSL sidecar），Rune pin 单日两次 bump，说明 2.6 架构迁移仍在收尾。
- **多语言与可访问性**：中文/Han 字符渲染（#72600、#73525）与屏幕阅读器支持（#72299）同时暴露，UI 自绘架构对字体回退与无障碍树的要求被反复讨论。
- **Agent 会话鲁棒性**：空响应续写（#55378 → PR #73539）、压缩卡死（#61346）、重复 tool-call output（#54588）、挂起会话状态不归位（#62779）——集中在"会话不能静默失败、必须可恢复"。
- **Provider 与成本控制**：按时间段模型可用性/价格与回退（#63712，已关闭）、apiKey 引用解析（#71760）、ACP effort 一致性（#71688），反映多 provider 运维精细化诉求。
- **权限与安全默认值 UX**：把一次授权置于主按钮、永久授权收进菜单（#72109，13 👍），最受社区支持。
- **性能与资源占用**：MCP 子进程倍增（#37844）、pty actor 线程泄漏（#73428）、标签页/时间线重建（#73547、#73535），"不重复起进程、不重复建渲染树"是共同主题。

## 5. 开发者关注点

- **静默失败是最强痛点**：空 stop 响应、Compacting 无反馈、RPC 400 无提示，用户普遍需要"可观测的超时/重试/错误提示"。
- **Mobile/Desktop 与 WSL 的会话一致性**：#73531 反映跨端消息不同步仅在重启后恢复，根因是重复 sidecar；同类双实例问题值得排查。
- **配置注入的偶发失效**：`{file:...}` 凭据替换不稳定（#71760），属于难复现但阻塞性强的缺陷。
- **V2 迁移的回归批处理**：`status/regression` 与 `status/repro-simulated` 标签频繁出现，维护者以快速 pin bump + 小粒度 PR 收敛；开发者应关注 2.6.x 补丁版本。
- **免费额度/Freemium 计费争议**：#58579（一次提示后即耗尽"今日免费消息"）虽已进入 pending close，反映免费模型配额说明仍需清晰化。
- **TUI 键盘交互细节**：#68730、#68264 显示实验性开关（`session-find`）与新键位映射之间仍存在冲突，需要与 prompt 状态机协同修复。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-19

数据来源：github.com/badlogic/pi

## 1. 今日速览

今天没有新版本发布，社区维持以 Issue 和 PR 为主的活跃状态。过去 24 小时内共 28 条 Issue 和 41 条 PR 有更新，焦点集中在**上下文管理（cache warming 失效、compaction 失控、自动压缩死循环）**、**google-interactions 和 openai-completions 两个 provider 的缺陷**，以及 **pi-roam 和 p4 桌面端的持续迭代**。此外，单个 Issue #13373 提出了在 README 中加入外部优惠 API 试用链接的需求，但它并非技术问题。

## 2. 版本发布

无（过去 24 小时无新 release）。

## 3. 社区热点 Issues（10 条）

1. **#10956 [OPEN] cacheWarming “idle” 静默失效**｜23 评论 👍9
   作者 mxp7064 报告：当 extension 处理 `turn_end`，并且上下文包含 custom/compaction message 时，`cacheWarming: "idle"` 从不触发；9 月以来共记录 507 次 `cache_warming_decision`，全部落在 `continuationProbability: 1`，没有一次落在 0.15，`/session` 显示为 `Inactive`。这是今天评论最多、点赞也最多的议题，值得基座缓存优化和 extension 作者共同关注。
   https://github.com/earendil-works/pi/issues/10956

2. **#12242 [OPEN] compaction 摘要随每次更新膨胀（17k → 164k 字符）**｜10 评论
   一次长会话经过九次 compaction 后，摘要从 17k 增至 164k；第九次耗时 588 秒、输出 75k tokens，另一台机器五次后达 88k。这直接关系到长会话的成本与上下文预算是否失控。
   https://github.com/earendil-works/pi/issues/12242

3. **#12965 [OPEN, prio:p0] google-interactions 频繁 0% 提示缓存命中**｜10 评论
   单账号会话整体命中率约 46%，大量请求为 0%，环境为 `@earendil-works/pi-coding-agent` 1.9.0 和 `google-ai-ultra/gemini-4-neon`。属于 P0 性能或成本问题，已在 PR #13368 中给出修法。
   https://github.com/earendil-works/pi/issues/12965

4. **#10928 [OPEN] `agent_before_settle` 钩子收不到取消信号**｜8 评论
   1.2.0 中 `ctx.signal` 在 `agent_end` 存在，但在 `agent_before_settle` 为 undefined，导致校验类 extension 的等待无法被取消。这是 extension API 的稳定性缺口。
   https://github.com/earendil-works/pi/issues/10928

5. **#12483 [OPEN, prio:p0] 失败的自动压缩会无限续跑重试**｜6 评论 👍1
   每次自动压缩都触及模型 128k 输出上限，然后继续正常劳动，并立刻再次触发压缩，形成循环，直到手动停止。这是典型的成本或稳定性风险。
   https://github.com/earendil-works/pi/issues/12483

6. **#11613 [CLOSED] bash 工具对已退出的命令误报超时**｜6 评论
   即使命令已带真实退出码结束，只要后代进程仍占有继承的 stdout/stderr 管道，工具就会报 “Command timed out after N seconds”。这是一个长期困扰自动化脚本使用的误报。
   https://github.com/earendil-works/pi/issues/11613

7. **#12770 [OPEN] 销毁共享 ModelRuntime 的子会话会破坏虚拟模型**｜5 评论
   子代理共享父级 `ModelRuntime` 并重复加载 extension，第二次 `pi.registerVirtualModel()` 会留下 “extension ctx is stale”。这是多代理或多扩展场景的结构性问题。
   https://github.com/earendil-works/pi/issues/12770

8. **#13371 [CLOSED] 模块 mock 测试在 Windows 上打开真实浏览器标签页**｜2 评论
   在 Windows 上，`npx vitest --run` 运行 `packages/coding-agent` 时，Firefox 会打开大量 `example.com/authorize` 标签页，并有 140–260 个测试因此失败。这会阻塞 Windows 贡献者开展本地开发。
   https://github.com/earendil-works/pi/issues/13371

9. **#13366 [CLOSED] openai-completions 流中 200 SSE 内 server_error 被丢弃且不重试**｜2 评论
   上游在 HTTP 200 的 SSE 中段返回 OpenAI `server_error`，自动重试未触发，回合立刻失败。这是长流式回合可靠性的关键。
   https://github.com/earendil-works/pi/issues/13366

10. **#13319 [CLOSED] DeepSeek 输出预算耗尽时 `pi -p` 静默返回 0 字节**｜2 评论
    DeepSeek V4.1 Flash 经 OpenAI 兼容网关，224 个输出 token 全耗在推理上，`stopReason: "length"`，但 `pi -p` 的 stdout/stderr 均无输出，退出码为 0。这种非交互（non-interactive）用法非常危险。
    https://github.com/earendil-works/pi/issues/13319

> 另可留意：#13362（TUI 自动补全项无 `label` 导致进程崩溃）、#13357（全屏拖选在 MouseRegion 处理后继续滚动）、#13367（本地 OpenAI 兼容模型按任务设置 reasoning budget 的文档示例）。

## 4. 重要 PR 进展（10 条）

1. **#13368 [CLOSED] fix(ai)：google-interactions 后续回合改用 `previous_interaction_id`**｜fixes #12965
   问题在于每个请求都发往 `POST /v1beta/interactions:createPerUserQuota`（推测未带前序交互 ID 导致缓存不命中）；作者称已用 coding agent 起草并线上验证。这是对 P0 缓存问题的直接修复。
   https://github.com/earendil-works/pi/pull/13368

2. **#13372 [CLOSED] fix(coding-agent)：移除 thinking level 描述中的 token 数**
    `/thinking`、`/settings` 与 p2 选择器把 `high` 描述为约 16k、`xhigh` 约 32k，对自适应 Claude（4.6+）、GPT-5.x、Gemini 等模型不成立。这属于文档或 UI 正确性修正。
   https://github.com/earendil-works/pi/pull/13372

3. **#13363 [CLOSED] fix(tui)：自动补全项无 label 时回退到 value**
   修复 #13362 的崩溃问题：`applyCompletion()` 有三处读取 `item.label.endsWith("/")`，与 `SelectList.getDisplayValue()` 的行为对齐。
   https://github.com/earendil-works/pi/pull/13363

4. **#13359 [CLOSED] fix(ai,coding-agent)：修复 main CI**
   修复两处 CI 失败：OpenRouter 在线模型列表移除了 `z-ai/glm-4.5v`，导致模型目录重新生成后类型失效；另一个问题是 MCP OAuth 端口测试不稳定。这体现上游模型目录变动会直接破坏构建。
   https://github.com/earendil-works/pi/pull/13359

5. **#13323 [OPEN] feat(env,pi-roam,p2)：终端 profile，让机器 shell 统一配置**
   现状是 agent 的 `bash` 工具与终端各自硬编码 shell，Node 侧 Durable 与 Rust 侧 pi-env 手工保持一致；Windows 上 agent 命令需要 Git Bash 才能运行。这个 PR 尝试统一为可按机器配置的 shell profile，方向值得关注。
   https://github.com/earendil-works/pi/pull/13323

6. **#13374 [OPEN] fix(p4)：摘要和 handoff note 标签页读取 transcript entries**
   打开 View summary 或 View note 时，之前始终调用 `AgentConversation.entries`，与展示转录不一致；这是 compaction 摘要打开体验的后续修复。
   https://github.com/earendil-works/pi/pull/13374

7. **#13346 [OPEN] feat：p4-mac 的 appcast.sh 并发生成 delta（2 个一批）**
   最近一次 nightly（run 50071235425）53 分钟里有 24 分钟花在 `publish` 阶段，Sparkle 的 `generate_appcast` 串行生成 7 个 delta，约每个 1.5 分钟。这个改动针对发布流水线的耗时瓶颈。
   https://github.com/earendil-works/pi/pull/13346

8. **#13345 [OPEN] fix：p4-mac 通过 magic bytes 而非 `file(1)` 查找 Mach-O**
   原脚本对 34,422 个运行时文件逐一执行 `file --mime-type`：本地耗时 51 秒，CI runner 上约占 `sign-app.sh` 95 秒。这是用检测方式替换来提高性能。
   https://github.com/earendil-works/pi/pull/13345

9. **#13361 [CLOSED] fix(pi-roam)：首次运行连接 provider 后的流程顺序**
   把 Connected（列出全局 model providers，含刚连接的模型数量与 “Add more providers”）放在 Session defaults 之前，调整新手引导逻辑。
   https://github.com/earendil-works/pi/pull/13361

10. **#13354 [CLOSED] fix(pi-roam)：在引导最后一步结束并打开 Coding，Escape 行为一致**
    在 tour 的任意最后一步结束，会在 Coding 中打开该 tour 创建的会话（“My first session”）并记录完成；早于最后一步则回 Home。此 PR 把 Escape 命令与链接行为统一。
    https://github.com/earendil-works/pi/pull/13354

> 同批还有 pi-roam 系列：#13353（Home 上 “Show me around” 磁贴无需 provider 即刻开启引导）、#13355（引导中手机界面即 surface，Copy 与 QR 居中）、#13356（Home 与引导动效审计修正）、#13358（OPEN，删掉仅固定“外观/文案”的测试，保留行为测试）、#13360（p4 api-surface 规则对 server 的 names-only `/v1/worker` 导入开例外）。

## 5. 功能需求趋势

- **上下文与缓存经济性已成主线**：cacheWarming 不触发（#10956）、compaction 摘要膨胀（#12242）、google-interactions 缓存命中率低（#12965）、自动压缩无限重试（#12483）四条都围绕「长会话的 token 成本」。缓存命中与压缩策略是当前最集中被挑战的方向。
- **Provider 兼容层的健壮性**：OpenAI 兼容生态问题频出，包括流内 `server_error` 不重试（#13366）、429 被统一误报为 ChatGPT 限额（#13127）、空 user turn 被丢弃（#13370）、DeepSeek 预算耗尽时静默输出（#13319）、模型目录变动导致构建断裂（#13359）。社区明显期待 provider 层更严谨的错误分类与回退策略。
- **Extension 与子代理 API 的稳定性**：`agent_before_settle` 缺 `ctx.signal`（#10928）、共享 `ModelRuntime` 时虚拟模型注册冲突（#12770）、以及 #13362（扩展的 `getAutocompleteItems` 省略 `label` 引发崩溃），指向 extension 契约需要更强的防御性。
- **本地模型与推理预算控制**：#13367 要求文档给出单个本地 OpenAI 兼容模型按任务切换 reasoning budget 的示例，并保留手动覆盖。这说明本地推理场景的自适应策略是真实需求。
- **RPC 和队列的精细控制**：#13364 希望在 `packages/coding-agent/src/modes/rpc` 增加 `queue_remove`、`queue_move`，返回与 `clear_queue` 相同的 snapshot 形状，以支持对单条排队消息做增删和排序。
- **TUI 和全屏交互打磨**：#13362 补齐 autocomplete 回退、#13357 拖选在 `MouseRegion` 释放后仍滚动，说明终端交互细节正在被逐个解决。
- **Windows 与本地开发体验**：测试打开真实浏览器（#13371）、agent 命令需 Git Bash（#13323），指向跨平台支持。
- **桌面端/客户端产品化**：pi-roam 首次运行、引导动效、QR 流程与 p4 打包发布流水线的大量 PR，说明「Pi 桌面产品化」正与 coding agent 核心并行推进。

## 6. 开发者关注点

- **静默失败最令人不安**：cacheWarming 永不触发却没有报错（#10956）、`pi -p` 在 token 耗尽时输出 0 字节且退出码为 0（#13319），开发者明确要求可观测、可诊断的失败信号。
- **成本失控风险**：自动压缩死循环（#12483）、摘要指数膨胀（#12242）、缓存 0% 命中（#12965）都同时影响钱包和时延，是当前优先级最高的体验问题。
- **错误分类与重试语义**：流中 5xx（#13366）、429 归属判定（#13127）说明 provider 错误被过度简化，需要区分上游或配额来源并给出正确的重试策略。
- **扩展作者需要更稳定的 API 契约**：缺少取消信号、重复注册冲突、可选字段（`label`）导致崩溃，这些都是第三方 extension 作者在实际开发中直接遇到的问题。
- **测试基础设施的可移植性**：Windows 上 mock 失效与标签页外开（#13371）、SQLite 3.54.1 版本差异导致的编译计数测试失败（#13369）、上游模型目录变动引发的类型失败（#13359），贡献者需要更稳定的 CI 与依赖版本约束。
- **单账号受限场景**：#12965 明确为「单账号（无账号切换）」，提示多账号调度或限流规避相关能力存在需求空间。
- **非技术噪音**：#13373 提议在 README 添加外部优惠 API 试用链接，已被标记为关闭（CLOSED）；作者本身声明该链接为 “Community resource — not a Pi-tested provider or included cred...”，建议社区不予采纳或单独审慎评估。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-19）

> 数据来源：github.com/QwenLM/qwen-code ｜ 统计窗口：过去 24 小时内更新的 Issues 与 PRs

## 1. 今日速览

今日无新版本发布，社区动态进一步集中于「CI 稳定性、Managed Agent 性能」这两个方向。在 CI 方面，多个 Main CI 与 Managed Agent gate 失败报告持续更新，其中 #20732 的评论数达 113 条，是目前最活跃的一条。在性能方面，#19734、#20676 等议题已关闭，PR #21369 也已提交，这些进展正在推动 Hosted Harness 按轮次产生的开销下降。与此同时，Web Shell 与 `qwen serve` 的界面与包结构重构是本日 PR 提交最密集的部分。

## 2. 版本发布

过去 24 小时内无新版本发布。

## 3. 社区热点 Issues

| # | 标题与要点 | 为何值得关注 | 社区反应 | 链接 |
|---|---|---|---|---|
| 1 | **#20732** Main CI failed（Qwen Code CI — no test identified） | 主分支 CI 失败且持续未收敛，该问题自 12-15 起挂起，属于典型「报告与实际情况不一致」的场景，机器人已在正文中标注为 Provisional | 113 条评论（今日最多），仍为 OPEN | [链接](https://github.com/QwenLM/qwen-code/issues/20732) |
| 2 | **#21246** Main CI failed — Managed Agent gate（`ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch` +1） | Managed Agent 的门禁测试存在并发与重试语义缺陷，是当前最需关注的正确性问题 | 29 条评论，已 CLOSED | [链接](https://github.com/QwenLM/qwen-code/issues/21246) |
| 3 | **#21250** Managed Agent gate — `WorkspaceCreationAdmissionLockMySqlIT.lockingResolutionSeesChangesAfterAnEarlierReadView` (+3) | MySQL 相关集成测试在锁可见性上失败，涉及多租户与工作区准入的并行正确性 | 23 条评论，OPEN | [链接](https://github.com/QwenLM/qwen-code/issues/21250) |
| 4 | **#20962** proposal(managed-agent): 对每 Turn Session 锁做压测并收窄剩余的 root/tenant 锁 | 这是性能议题中唯一明确提出「先测量、再优化」路线图的，覆盖高并发下锁等待和连接占用的问题 | 19 条评论，OPEN | [链接](https://github.com/QwenLM/qwen-code/issues/20962) |
| 5 | **#19734** proposal(serve): 降低 Hosted Harness 流式输出时的主线程 CPU | 定位到 4 Turns/s 场景下主线程饱和、Turn 的完成速度慢于到达速度，针对的是流式输出的主要瓶颈 | 15 条评论，已 CLOSED | [链接](https://github.com/QwenLM/qwen-code/issues/19734) |
| 6 | **#21268** Evaluate Bun AOT 以加快 CLI 和 ACP 冷启动并降低内存占用 | 这是少数直接面向终端用户体验的提案，目标是「更快可输入」、ACP worker 冷启动更短以及内存占用更低 | 13 条评论，OPEN，P3 | [链接](https://github.com/QwenLM/qwen-code/issues/21268) |
| 7 | **#19476** tracking(serve): 将 `qwen serve` 独立成包（不改变行为） | P1 重构跟踪议题：`packages/cli/src/serve` 的导入触及该包另外 197 个模块，是架构解耦的关键前置任务 | 11 条评论，status/in-progress | [链接](https://github.com/QwenLM/qwen-code/issues/19476) |
| 8 | **#16320** perf(managed-agent): 常驻 Session 的控制面 SQL 开销随 Session 数与历史长度增长 | 这是长期存在的性能缺陷（自 11-04 提出），问题从内存占用转向数据库开销 | 10 条评论，OPEN，P2 | [链接](https://github.com/QwenLM/qwen-code/issues/16320) |
| 9 | **#15597** Headless `-p` 模式下，managed auto-memory 永远无法保存 | 在非交互模式下，隐式的 `edit` 与 `write_file` deny 覆盖了记忆 agent 的 scoped allow，导致功能与默认行为完全冲突，是用户可感知的功能失效 | 9 条评论，OPEN，P1 | [链接](https://github.com/QwenLM/qwen-code/issues/15597) |
| 10 | **#19584** Proposal: WebRouter 作为可选的无密钥 MCP 方案（Web 搜索与页面读取） | 提出以 Apache-2.0 许可的开源 MCP server 形式引入搜索与抓取能力，不强制 API key；这引出了 web-search 扩展路径的讨论 | 5 条评论，OPEN，need-discussion | [链接](https://github.com/QwenLM/qwen-code/issues/19584) |

**其他值得一提的条目**
- **#21344 邻近项：#21451** 今日新建的 CI 失败（`StarterHostTest.usesDeploymentManagedSchemaWithoutInitializingIt`），6 条评论，已与下方 PR #21436 形成呼应。[链接](https://github.com/QwenLM/qwen-code/issues/21451)
- **#13024** IO Intelligence (io.net) 的 Provider 预设请求，👍 10（今日最高赞同），已 CLOSED。[链接](https://github.com/QwenLM/qwen-code/issues/13024)
- **#13633** 提案在用户取消 Turn（Esc / Ctrl+C）时触发 hook。[链接](https://github.com/QwenLM/qwen-code/issues/13633)
- **#18666** web-shell 的 shell 模式历史丢失 draft tag，且历史面板会遮挡编辑行的入口，已 CLOSED。[链接](https://github.com/QwenLM/qwen-code/issues/18666)

## 4. 重要 PR 进展

| # | PR | 内容 | 状态 | 链接 |
|---|---|---|---|---|
| 1 | **#21369** `perf(cli,core)` | 消除 Hosted Harness 每轮的工具重建、历史重扫描与冗余拷贝，同时保持严格的每轮隔离与恢复语义；这是 #19734 的具体实现 | CLOSED | [链接](https://github.com/QwenLM/qwen-code/pull/21369) |
| 2 | **#21436** `test(managed-agent)` | 将 embedding starter host 的期望更新为当前 managed schema 版本（v7）；直接回应 #21451 的 schema 断言失败 | CLOSED | [链接](https://github.com/QwenLM/qwen-code/pull/21436) |
| 3 | **#21477** `feat(web-shell,serve)` | 新增右侧 PR 面板、完整讨论时间线与「Add to chat」，让用户在对话内即可审阅和协作 PR | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21477) |
| 4 | **#21334** `feat(cli,web-shell)` | 增加 managed-local daemon 生命周期管理与 `--managed-only` 模式，并附有 CLI/桌面端的 Before-After 对比 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21334) |
| 5 | **#21403** `feat(serve,sdk,web-shell)` | 为独立 Web Shell 增加 daemon 支撑的 tracked prompt links（带发送归属）与轻量管理对话框，建立在 #20955 的 draft-only 版本之上 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21403) |
| 6 | **#21495** `fix(cli)` | 在 AOT 安装形态下，用随包自带的解释器运行 JS worker，并把 CLI 重启保持在编译后的应用上；这是 Bun AOT 议题的直接落点 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21495) |
| 7 | **#21476** `fix(core)` | 检测「狂启动后台 sleep 并立即读取其运行状态」的循环：冗余检查达 6 次即给出针对性告警，再多 2 次触发后续动作 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21476) |
| 8 | **#21475** `fix(hooks)` | 当同步的 `UserPromptSubmit` hook 以退出码 2 结束且 stderr 为空时，合成一个阻断性的 `deny` 决策，避免静默放行 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21475) |
| 9 | **#21493** `refactor(serve)` | 将 autofix 所需的 review 库模块（watch state、status reader）迁入 serve 包，属于 #19476 的 Block U | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21493) |
| 10 | **#21472** `fix(voice)` | 在 HTTP 与 WS 连接上固定已校验的 DNS IP，并收紧 echo-guard 测试的校验条件，属于语音链路的网络安全检查 | OPEN | [链接](https://github.com/QwenLM/qwen-code/pull/21472) |

**补充**：#21405（只读的 PR watch 观测诊断，CLOSED）、#21427（artifact 刷新后退役过期的工作区预览，OPEN）、#21467（避免对继承的 side-task prompt 重复提供重试选项，OPEN）、#21466（acp-bridge 在 idle-only archive 被拒时上报工作状态，OPEN）。其中 #21466 报告 `active`、`unknown` 或 `unsupported`。

## 5. 功能需求趋势

1. **Managed Agent 的性能与可扩展性成为主流议题**：#20962（Session 锁压测）、#16320（控制面 SQL 开销随 Session 数增长）、#19734 与 #20676（合并 journal 事务持久化）共同指向同一个瓶颈：高并发下数据库是主要开销来源。相对而言，内存占用已经退居次要位置。
2. **CI 与门禁稳定性已成为高优先级事项**：Issues 列表前 20 条中，有 6 条是 Main CI 或 gate 失败的机器人报告，涉及并发重试、MySQL 锁可见性、schema 版本等情况。大量评论集中在「报告是否已被最新的 push 覆盖」这一元问题上。
3. **启动性能与安装形态优化**：#21268（Bun AOT 降低冷启动与内存占用，并覆盖 CLI 与 ACP 冷启动）与 PR #21495（在 AOT 安装下使用自带解释器）形成配套，是少数面向最终用户体验的性能方向。
4. **包结构与架构解耦**：#19476 要把 `qwen serve` 从 CLI 包中拆出，该包存在 197 处跨模块导入；此外还有 #21493，二者持续推进。
5. **Web Shell 与 `qwen serve` 的界面能力快速扩张**：PR #21477 提供 PR 面板与时间线，#21334 提供 daemon 生命周期，#21403 提供 tracked prompt links。这些工作集中在本地或托管的 Web 交互界面上。
6. **扩展面与外部集成**：web 搜索与页面读取的 MCP 路径（#19584，无密钥方案）、新的 Provider 预设（#13024，IO Intelligence，获 10 个 👍），以及本地模型 provider 文档（#13934，Rapid-MLX）。
7. **Hooks 与事件模型补全**：#13633 要求用户取消 Turn 时产生明确的事件，PR #21475 补上 `UserPromptSubmit` 的阻断语义，由此可以看出对 hook 行为确定性的需求。
8. **可观测性**：PR #21405 暴露 PR watch 观测诊断，反映出 daemon 后台行为的黑盒问题正在被补上。

## 6. 开发者关注点

- **CI 报告很容易失真**：#20732、#20334、#20328、#20783 等多条报告都以「已标注为 Provisional，可能已被最新的 push 覆盖」开头，评论量很高，但结论待定。这提示出一条改进机会：减少重复报告，并与最新的运行结果自动关联，避免同类条目重复占用讨论资源。
- **非交互模式下的权限冲突是实际痛点**：#15597（P1）中，隐式的 deny 覆盖了 scoped allow，功能实际无法使用。这是默认值与细粒度 allow 之间优先级规则是否清晰的问题。
- **并发语义与锁粒度是需要优先突破的地方**：从 #21246 的并发重试测试、#21250 的 MySQL 锁视图断言，到 #20962 的「先测量再收窄 root 与 tenant 锁」，并发正确性与可扩展性需要一套统一的验证手段。
- **重构带来的回归测试适配负担**：#21436（schema v7 期望值）、#21490（允许响应中的 `userEffective`）等纯测试适配 PR 表明，managed schema 与响应结构变更会频繁触发测试的校验条件调整。
- **交互细节仍需打磨**：#18666 指出历史面板遮挡编辑入口并丢失 draft tag，#21427 关注过期预览的退役。Web Shell 在状态与恢复体验上仍有明显缺口。
- **悬而未决的讨论项**：#19584 引入无密钥 MCP 是否合适、以何种形态引入，#13633 的 hook 信号取值设计（`StopFailure` 新增 `error: "user_cancelled"`，或采用其他方案），都需要维护者表态。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-19

> 数据来源：github.com/Hmbown/DeepSeek-TUI（issue/PR 链接在原始数据中均指向 codewhale-hq/Codewhale）

## 1. 今日速览

今日无新版本发布，社区讨论集中在 **0.10.x 系列的稳定性与正确性缺陷**：Windows 平台出现 checkpoint 重试导致内存耗尽（#7794）与 300+ 并发 `git.exe` 占满 CPU（#7809）等严重问题，多属于 `status:awaiting-release` 状态。同时维护者集中处理了一批引擎侧超时/重试与搜索配置相关的 PR，`/purge` 预览能力（#7865）与 CJK 检索召回（#7791/#7833）是两条明确的功能推进线。

## 2. 版本发布

过去 24 小时无新 Release。Issue 中提及当前版本背景包括 0.10.0、0.10.1、0.10.5、0.10.6、0.10.7（如 #7861 提及 0.10.6 已提供 ATIF-v1.7 轨迹输出、0.10.7 计划新增 ATIF-v2.0）。

## 3. 社区热点 Issues（10 条）

1. **[#5093](codewhale-hq/Codewhale Issue #5093)**（评论 6，最热）— 将 Responses 方言策略抽取为语言无关的 conformance harness。状态标注显示“not started”，自 2026-08-02 提起至今仍是社区讨论最活跃的架构级议题，涉及 `responses-api`/`area:providers`，是长期技术债。
2. **[#7791](codewhale-hq/Codewhale Issue #7791)**（评论 4）— 提升 CJK 查询的 `web_search` 召回率：脚本折叠、查询变体、CJK 感知后端路由。中文/日文/韩文搜索“可用但明显弱于英文”，属可量化的体验短板。
3. **[#7770](codewhale-hq/Codewhale Issue #7770)**（评论 4，`agent-ready`）— `prune_context` 可被发现但永远无法调用：loader 与 runner 对“已加载”状态判断不一致，报错还建议使用被拒绝的那个工具。典型的工具可用性自相矛盾缺陷。
4. **[#7769](codewhale-hq/Codewhale Issue #7769)**（评论 2，`agent-ready`）— 长会话中 `save skipped` 反复出现，session JSON 永久停止推进，checkpoint 成为唯一副本。数据持久化风险。
5. **[#7794](codewhale-hq/Codewhale Issue #7794)**（评论 2，`agent-ready`）— Windows 平台 Background Work checkpoint 重试死循环：26 小时内 36,799 次 pending 警告后内存分配失败。严重稳定性/资源泄露问题。
6. **[#7795](codewhale-hq/Codewhale Issue #7795)**（评论 0）— 禁用工具与阻塞 hook 在主路径生效，但不传递到 sub-agents、shell 特性开关与 ACP。属于安全/策略一致性缺口。
7. **[#7812](codewhale-hq/Codewhale Issue #7812)** — 0.10.5 上单个请求被多次应答、每步都重新推导计划。直接削弱用户对 agent 输出可信度的信心。
8. **[#7788](codewhale-hq/Codewhale Issue #7788)**（评论 2）— 长任务中待办清单整轮“僵化”：模型看不到最新列表，且无任何漂移提示。
9. **[#7809](codewhale-hq/Codewhale Issue #7809)** — Windows 下单个会话并发派生 300+ `git.exe` 子进程，CPU 占用 1000%+。资源管理失控。
10. **[#7813](codewhale-hq/Codewhale Issue #7813)** — transcript 中工具失败与活动行被截断为单行而非换行，窄终端下错误原因不可读（已有对应修复 PR #7820）。

> 补充：#7808（`/purge` 前预览待删除消息）与 #7810（`prune_context` 无 opt-out、会破坏缓存前缀）也在本轮讨论中，且均已进入 PR 流程。

## 4. 重要 PR 进展（10 条）

1. **[#7865](codewhale-hq/Codewhale PR #7865)**（OPEN）— 让 `/purge` 在应用前预览将被删除/压缩/卸载的上下文，直接修复 #7808，是目前最明确的用户可见体验改进。
2. **[#7820](codewhale-hq/Codewhale PR #7820)**（CLOSED）— 活动行改为换行而非 `...` 截断，修复 #7813 的可读性问题。
3. **[#7863](codewhale-hq/Codewhale PR #7863)**（OPEN）— 对无超时的 HTTP 错误响应体读取加上界，避免在重试分类前被卡住（针对 429/500/5xx）。
4. **[#7858](codewhale-hq/Codewhale PR #7858)**（CLOSED）— 为阻塞式 Gemini 调用加活跃时间包络，防止仅发 keepalive 的网关无限挂住 `streamGenerateContent`。
5. **[#7824](codewhale-hq/Codewhale PR #7824)**（CLOSED）— 对 Responses 的阻塞调用做同类限制，解决压缩摘要等一次性请求被 SSE keepalive 拖长的问题。
6. **[#7844](codewhale-hq/Codewhale PR #7844)**（CLOSED）— 托管配置或 profile 明确关闭第三方 web 搜索时，强制保持关闭。
7. **[#7856](codewhale-hq/Codewhale PR #7856)**（CLOSED）— 在配置刷新过程中保留显式的搜索限制设置；配套的 #7853（区分“已保存的搜索偏好”与“实际生效的访问权限”）一起收敛搜索策略语义。
8. **[#7833](codewhale-hq/Codewhale PR #7833)**（CLOSED）— 在 DuckDuckGo 与 Bing 之间加入免密钥 Baidu HTML SERP 环节，用于中文查询；摘要提到在 35 条真实 CJK 查询上测得效果（与 #7791 同源）。
9. **[#7859](codewhale-hq/Codewhale PR #7859)**（CLOSED）— 技能描述预算修复：默认 `listing_budget_fraction` 下 128k 窗口触及 2,400 字符下限，导致约 65 个技能时目录退化为仅剩名称（#7432）。
10. **[#7839](codewhale-hq/Codewhale PR #7839)**（CLOSED）— 修复 Windows x64/ARM64 夜间构建失败：限定 `gix-path` 的注册表导入符号（`RegEnumKeyExW`、`RegQueryValueExW`）。

> 另有若干维护者本地分支快照 PR（#7857 模型目录更新与 audio README 迁移、#7854 会话切换时委托配置一致性、#7855 MCP reload 测试路径）处于 OPEN/CLOSED 状态，属常规同步。

## 5. 功能需求趋势

- **上下文/记忆管理成为核心战场**：`prune_context` 可发现不可调用（#7770）、无 opt-out 且破坏缓存前缀（#7810）、`/purge` 缺少预览（#7808），三者指向同一诉求——上下文裁剪需要可预测、可回退、可观测。
- **Windows 平台稳定性被集中暴露**：checkpoint 重试耗尽内存（#7794）、并发 `git.exe` 风暴（#7809）、junction 目录下技能被降级为 explicit-only（#7818）、构建脚本导入符号问题（#7839）。Windows 用户群已足够大，缺陷密度也最高。
- **多语言检索质量**：CJK 召回短板（#7791）已有对应实现路径（#7833），预计成为下一个可验证的质量指标。
- **搜索/访问策略的一致性与可解释性**：一批 PR（#7844/#7853/#7856）围绕“托管配置、profile、本地偏好、实际生效权限”四者关系做语义收敛，反映企业/托管场景需求上升。
- **Agent 行为正确性**：重复应答与重复重规划（#7812）、待办清单僵化（#7788）、审批规则语义反转（#7837）与容量/资格约束被忽略（#7834/#7835/#7836）——多数来自同一位用户在同一批真实任务上的稳定性测试。
- **工具轨迹与评测接入**：ATIF-v2.0 NDJSON 导出（#7861）延续对 leaderboard / `atif-scan` 生态的对接需求。
- **低门槛/无密钥后端**：Baidu HTML hop 的免密钥方案说明社区偏好零配置、可离线兜底的 provider 策略。

## 6. 开发者关注点（痛点与高频需求）

1. **持久化与恢复不可靠**：#7769（session JSON 停摆，checkpoint 成唯一副本）与 #7794（checkpoint 重试耗尽内存）组合起来，是最需要优先处理的可靠性问题。
2. **资源与超时失控**：`git.exe` 并发风暴（#7809）以及一类共性问题——无界/无超时的网络读取（#7863、#7858、#7824）——说明流式与非流式路径需要统一的超时与并发上限策略。
3. **安全策略不下沉到子路径**：#7795 指出的禁用工具/hook 未覆盖 sub-agents、shell 特性开关与 ACP，是策略类缺陷里最容易造成实际风险的一条。
4. **模型可见状态与真实状态脱节**：#7788（待办清单）与 #7770（工具加载状态）表明“模型看到的”与“运行时实际有的”需要强制同步，否则 agent 会在错误前提上继续推理。
5. **输出可读性细节**：#7813 的截断问题虽小但影响排错效率，属于投入极低收益明显的修复。
6. **审批/规则语义需要严格测试**：#7834–#7838 一组 issue 均由同一用户提交，暴露在“容量限制、资格约束、审批阻塞关系”这类硬规则上缺少边界测试。
7. **多语言与本地化体验**：除 CJK 检索召回外，用户技能在 junction 目录下被静默降级（#7818）也提示路径/部署方式多样性需要覆盖。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*