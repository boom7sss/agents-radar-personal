# AI CLI 工具社区动态日报 2026-12-13

> 生成时间: 2026-12-13 13:28 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析 · 2026-12-13

## 1. 生态全景

当前 AI CLI 工具已从"能不能用"进入"用得稳、控得住成本"的阶段：今日十款工具中仅 Codex、Gemini CLI、Copilot CLI 有版本发布，且多为补丁或夜间版，社区讨论重心全面转向**可靠性、配额透明度与代理编排**。跨工具看，**代理静默失败/卡死**（Claude Code、Gemini CLI、Pi、DeepSeek TUI、OpenCode 均有）与**成本/用量可控性**（Claude Code、Codex、Copilot CLI、Pi）是两大共性痛点。同时 MCP 兼容性、Windows 平台回归、多会话/多代理编排构成密集的工程议题。

## 2. 各工具活跃度对比

> 数据说明：仅统计各摘要明确给出的过去 24 小时条目；PR 数与 Issue 数按各日报"热点"列表口径，非全量。

| 工具 | 新 Release | 热点 Issues（含最高热度） | PR 动态 | 活跃度/状态 |
|---|---|---|---|---|
| Claude Code | 无 | 精选 10 条（#69044 达 217 评论） | 0 条更新 | 讨论极高，PR 静默 |
| OpenAI Codex | rust-v0.177.4 + 0.178.0-alpha.4/5（无说明） | 10 条（#58530 123 评论/👍153） | 10 条关闭 | 高；发布频繁但信息不透明 |
| Gemini CLI | v0.75.0-nightly | 10 条（#22323 P1，14 评论） | 10 条（MCP 修复为主） | 高；P1 Bug 持续 |
| Copilot CLI | v1.0.126-3（GPT-6.3 Astra） | 4 条（#2627 👍27） | 0 条 | 中低；数据量小 |
| Kimi Code CLI | 无 | 无 | 无 | 休眠 |
| OpenCode | 无 | 10 条（#51241，10 评论） | 10 条（桌面修复为主） | 高；桌面端迭代快 |
| Pi | 无 | 10 条（#4945 88 评论/👍35） | 10 条（TUI 性能集中关闭） | 很高；性能专项冲刺 |
| Qwen Code | 无 | 10 条（#14393 20 评论） | 10 条（架构+CI） | 中高；CI 噪声多 |
| DeepSeek TUI | 无 | 9 条（#6184 13 评论） | 10 条（集中闭合） | 中高；P1 可靠性 |
| 注 | 仅 3/10 有发布 | 全部集中在 Issue | 多数为已关闭修复 | — |

## 3. 共同关注的功能方向

- **成本与用量透明度**：Claude Code（#116642 Max 限额提前耗尽、#116719 成本感知处理）、Codex（#66741 token 消耗异常、99% 剩余仍报容量不足）、Copilot CLI（#2627 系统提示词固定占约 20,500 token≈10% 上下文）、Pi（#12965 缓存命中率列为 p0）。**成本已从后台指标升为一等公民。**
- **多会话/多代理编排**：Claude Code（#114406、#109832 本地 vs 云端线程扇出不对等）、OpenCode（Code Mode 跨重启保留、#70305 队列投递审计）、Qwen Code（#19386 ACP 协议统一、#20068 会话冷恢复）。**"同时跑多个"的可见性与协调是下一战场。**
- **静默失败可诊断性**：Gemini CLI（#22323 子代理误报 success、#21409 永久挂起）、Pi（#4945 卡在 `Working...`）、DeepSeek TUI（#6184 无日志冻结）、OpenCode（#70609 插件静默不加载）。**"不报错但没干活"是跨工具最大信任杀手。**
- **MCP 生态兼容**：Gemini CLI（OAuth scope、协议版本协商、分页发现三连修）、Copilot CLI（#4647 升级破坏 chroma-mcp）、Codex（`/mcp login` 补全）。**MCP 成为集成标准面，版本兼容性敏感。**
- **Windows 平台稳定性**：Codex（#59941 自动更新后本地命令全失效）、OpenCode（#70506 diff 与 git 不一致）、DeepSeek TUI（#7203、#7794 OOM）、Gemini CLI（#30798 路径大小写）。**跨平台回归是普遍薄弱环节。**
- **权限模型可预期性**：Claude Code（#107921 白名单仍弹窗）、Codex（#45403 Full access 被策略阻断）、Copilot CLI（#5753 无头模式重复授权、#5754 自定义模型推理强度不兼容）。

## 4. 差异化定位分析

| 工具 | 功能侧重 | 目标用户 | 技术路线特征 |
|---|---|---|---|
| **Claude Code** | Projects 协调器/线程、成本治理 | 重度自动化/企业团队 | 云端+本地混合线程，服务端策略注入 |
| **Codex** | 沙箱策略、云端线程、TUI | Pro/Business 订阅用户 | 强沙箱+审批模型，云端线程共享 |
| **Gemini CLI** | Agent/Subagent 体系、MCP 对接 | 开发者/IDE 集成 | 子代理+OS 沙箱提案，AST 感知探索 |
| **Copilot CLI** | 模型选择、SDK/无头集成 | GitHub 生态/SDK 构建者 | 多模型（GPT-6.3 Astra）+ 程序化调用 |
| **OpenCode** | 桌面/TUI、插件生态、Code Mode | 本地推理+IDE 级体验用户 | 桌面 sidecar+插件+多智能体队列 |
| **Pi** | TUI 渲染性能、Provider 接入 | 本地 LLM（vLLM）用户 | 极重"每帧成本"优化，支持多 provider |
| **Qwen Code** | Managed Agent/ACP、Web Shell+daemon | 服务化/托管部署 | 宿主 Harness 架构、契约一致性 |
| **DeepSeek TUI** | 中文/CJK 支持、供应商扩张 | 中文用户/嵌入宿主 | OpenAI 兼容多供应商、可嵌入引擎 |

**技术路线分化**：Claude Code/Codex 走"云端协调 + 强策略沙箱"；Gemini/Qwen 走"代理体系 + 协议标准化（ACP/MCP）"；Pi/OpenCode/DeepSeek 走"本地优先 + 性能/中文化"。

## 5. 社区热度与成熟度

- **热度最高**：Claude Code（#69044 单帖 217 评论，长期错误"总账本"）、Codex（#58530 123 评论/👍153，配额诉求）、Pi（#4945 88 评论）。三者代表"用户基数大 + 长期痛点沉淀"。
- **快速迭代期**：OpenCode（桌面修复密集、Code Mode 提案成串）、Pi（TUI 性能专项一日闭合 10+ PR，以 `pi -ne` 作为"核心 vs 扩展"排查规范）、Qwen Code（架构+CI 双线推进）、DeepSeek TUI（集中收口工具描述不一致）。
- **相对成熟/平稳**：Copilot CLI（数据量小、无 PR）、Kimi Code CLI（今日无活动）。
- **质量信号差异**：Gemini CLI 表现为"P1 Bug 持续更新但修复滞后"；Codex 表现为"发布频繁但 changelog 不透明"，两类都提示工程治理压力。

## 6. 值得关注的趋势信号

1. **"静默失败"成为跨工具头号信任问题**——无日志冻结、误报成功、卡在 `Working...` 反复出现。对开发者的参考：选型时应把**失败可观测性/可恢复路径**与功能并列评估，而非只看能力。
2. **成本透明度正在重塑产品评价维度**——固定系统提示词开销、配额语义、缓存命中率被当作 p0/核心指标。重度自动化用户应优先选择提供**用量对照与缓存可见性**的工具。
3. **多代理编排从"特性"走向"基础设施"**——ACP/MCP 协议对齐、线程扇出、队列投递审计密集出现，预示**协议标准化**将是下一轮生态整合主线。
4. **平台差异是稳定性的隐性成本**——Windows 路径/沙箱/自动更新回归在 4+ 工具重复出现。跨平台团队应在升级前做平台专项验证。
5. **中文化与本地推理是被低估的差异化赛道**——DeepSeek TUI 的 CJK 召回/中文关键词、Pi 的 vLLM 压缩/内存问题，显示这两类用户痛点尚未被主流工具充分覆盖。

> 总体判断：生态进入"精装修"阶段，**谁先把失败可诊断、成本可控、多代理协调这三件事做扎实，谁就更可能赢得重度用户的留存**。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-13）

> 说明：数据源中所有 PR 的评论数字段均为 `undefined`，无法按评论数真实排序；以下"热门"依据为更新活跃度、被引用/修复 Issue 情况及社区关注信号。所有条目状态均为 **OPEN**（数据中无 merged 记录）。

---

## 1. 热门 Skills 排行（PR）

| # | Skill / PR | 功能 | 讨论热点 | 状态 |
|---|---|---|---|---|
| 1 | **pyxel** — 复古游戏开发 ([PR #525](https://github.com/anthropics/skills/pull/525)) | 在 `example-skills` 插件中加入 Pyxel，用于 Python 开发 2D 复古游戏（像素画、动画精灵、tilemap、Pyxel Cube） | 创建于 2026-03-05，更新至 2026-12-13，为榜内跨度最长、仍活跃的 PR，反映长期维护型贡献 | OPEN |
| 2 | **notion-spec-to-implementation + quantitative-resume-auditor** ([PR #1245](https://github.com/anthropics/skills/pull/1245)) | 将产品/技术规格拆解为 Notion 任务与验收标准，供 Claude Code 执行 | 工作流自动化（规格→任务）方向的需求代表 | OPEN |
| 3 | **document-typography** ([PR #514](https://github.com/anthropics/skills/pull/514)) | AI 生成文档的排版质量控制：孤词换行、孤行段落、编号错位 | 文档质量类，宣称影响"每一份"AI 生成文档，属通用痛点 | OPEN |
| 4 | **proofcore-contract-auditor** ([PR #1771](https://github.com/anthropics/skills/pull/1771)) | 对 Solidity/Rust 智能合约做静态分析，并将审计证明锚定到 TON 区块链 | Web3 垂直领域 Skill，引入链上存证概念 | OPEN |
| 5 | **md2video-audio** ([PR #1703](https://github.com/anthropics/skills/pull/1703)) | 将 Markdown 编译为带拟真配音的 MP4 视频，宣称零成本 | 内容生产自动化（文档→视频） | OPEN |
| 6 | **scnet-hpc** ([PR #1615](https://github.com/anthropics/skills/pull/1615)) | 通过 profile SSH + Slurm 操作 SCNet HPC 集群 | HPC/科研基础设施方向 | OPEN |
| 7 | **mcp-builder 修复** ([PR #1742](https://github.com/anthropics/skills/pull/1742)) | 适配 `mcp>=2.0.0`：`streamable_http_client` 重命名、自定义 header 改由 `create_mcp_http_client`/`http_client` 配置 | 修复 Issue #1668，MCP 生态兼容性 | OPEN |
| 8 | **skill-creator 系列修复** ([PR #1298](https://github.com/anthropics/skills/pull/1298)、[#1681](https://github.com/anthropics/skills/pull/1681)、[#1997](https://github.com/anthropics/skills/pull/1997)、[#1796](https://github.com/anthropics/skills/pull/1796)) | 隔离触发评估、支持 Windows、直接执行 `package_skill.py`、正确解析 YAML frontmatter、排除输出归档自包含 | skill-creator 是最集中被修复的官方 Skill，多位不同作者提交 | OPEN |

---

## 2. 社区需求趋势（Issues 提炼）

- **信任边界与安全**：Issue [#492](https://github.com/anthropics/skills/issues/492)（46 评论，最高）指出社区 Skill 以 `anthropic/` 命名空间分发，冒充官方，导致用户可能授予过高权限——生态治理类最强诉求。
- **组织级共享与分发**：Issue [#228](https://github.com/anthropics/skills/issues/228)（17 评论，👍8）希望 Claude.ai 内直接共享 Skill，免去下载 `.skill` 文件再手动上传。
- **评估工具可靠性**：Issue [#556](https://github.com/anthropics/skills/issues/556)（13 评论，👍7）报告 `run_eval.py` 触发率 0%；[#1352](https://github.com/anthropics/skills/issues/1352) 指出 `--num-workers>1` 时 UUID 交叉匹配导致假阴性——Skill 触发评估体系可信度是核心痛点。
- **上下文效率**：Issue [#1329](https://github.com/anthropics/skills/issues/1329) 提议 `compact-memory`（符号化紧凑状态）；[#1487](https://github.com/anthropics/skills/issues/1487) 报告 `claude-api` Skill 单次注入约 156k tokens——精简 Skill 加载成为新方向。
- **质量门控**：Issue [#1385](https://github.com/anthropics/skills/issues/1385) 提议"推理质量门控流水线"（预任务校准→对抗审查→交付验证）。
- **Agent 治理**：Issue [#412](https://github.com/anthropics/skills/issues/412)（已 CLOSED）提议策略执行、威胁检测、信任评分、审计追踪。
- **文档与描述规范**：Issue [#2064](https://github.com/anthropics/skills/issues/2064) 指出 `theme-factory` 描述只说"做什么"不说"何时用"；[#202](https://github.com/anthropics/skills/issues/202)（CLOSED）批评 skill-creator 更像文档而非可执行指令。
- **跨平台与工程健壮性**：Windows 相关 — [#1120](https://github.com/anthropics/skills/issues/1120)（xlsx 中 `AF_UNIX` 崩溃）、[#1394](https://github.com/anthropics/skills/issues/1394)（eval-viewer XSS）。

---

## 3. 高潜力待合并 Skills（活跃 OPEN PR）

- **[PR #525](https://github.com/anthropics/skills/pull/525) pyxel** — 2026-12-13 仍有更新，是近期最活跃的 PR，但自 2026-03 起长期未合并。
- **[PR #1742](https://github.com/anthropics/skills/pull/1742) mcp-builder 修复** — 直接修复 Issue #1668，MCP 向后兼容为刚性需求。
- **[PR #2019](https://github.com/anthropics/skills/pull/2019) xlsx 修复** — 修复 #2013，处理工作表级 defined names 与别名，解决公式误判假阴性。
- **[PR #1796](https://github.com/anthropics/skills/pull/1796) skill-creator 归档自包含修复** — 2026-12-12 更新，修复打包器把自身输出归档打入自身的问题。
- **[PR #1975](https://github.com/anthropics/skills/pull/1975) pptx `--cols` 校验** — 修复 #1809，参数前置校验，2026-12-12 更新。
- **[PR #1730](https://github.com/anthropics/skills/pull/1730) 修复 academy-guide 死链** — 替换 2 个 404 URL（经 `curl -sIL` 验证 200），低风险易合并。
- **[PR #1997](https://github.com/anthropics/skills/pull/1997) skill-creator YAML 解析** — 修正 `parse_skill_md` 手动去引号/拼接续行导致的元数据偏差。
- **[PR #1977](https://github.com/anthropics/skills/pull/1977) / [#1976](https://github.com/anthropics/skills/pull/1976)** — algorithmic-art `wrapAround()` 取模修复、webapp-testing 元素识别修复（同作者 gerardrecinto，均为小范围 bugfix）。

**判断**：近期落地概率最高的是 skill-creator 与文档类（docx/pptx/xlsx）的小型 bugfix PR，以及死链修复；大型新 Skill PR 合并节奏明显更慢。

---

## 4. Skills 生态洞察

**一句话总结**：社区当前最集中的诉求不是"再加更多 Skill"，而是先把 Skill 的**可信分发（命名空间与组织共享）、触发器评估准确性、上下文开销控制**这套基础设施补牢——贡献者正大量把精力投入到修 skill-creator 与文档类官方 Skill 的可靠性上，新增长尾 Skill（游戏、HPC、Web3、视频）则长期滞留 OPEN。

> 数据完整性提示：源数据未提供 PR 评论数，且无 merged/closed 状态，本报告的"排行"基于活跃度与被修复 Issue 引用推断，非严格评论数排名。

---

# Claude Code 社区动态日报 · 2026-12-13

> 数据来源：github.com/anthropics/claude-code。今日无新 Release，无过去24小时内更新的 PR。以下内容均基于提供的 Issue 数据。

## 1. 今日速览

今日无新版本发布、无 PR 活动，社区动态全部集中在 Issue 讨论。最突出的是长期使用反馈帖 #69044 累积至 217 条评论，成为社区集中吐槽的"总账本"；其次是围绕 **Projects（coordinator + threads beta）** 的多条体验反馈，以及 **成本/用量** 话题（Max 套餐限额、成本感知处理）持续升温。

## 2. 版本发布

今日无新版本发布。

## 3. 社区热点 Issues（精选 10 条）

1. **#69044** — 长期日常使用中的反复错误汇总（德语原文），评论 217 条，是今日评论量最高的 Issue。重要性：这是一份跨数月系统性记录的错误文档，代表一线重度用户的长期痛点聚合，社区参与度极高。
   链接：anthropics/claude-code Issue #69044

2. **#116719** — [FEATURE] 成本感知的工具结果处理与错误恢复（Claude Code 与 Cowork）。重要性：直接触及 token 成本与失败重试的浪费问题，是成本优化方向的核心需求之一，评论 6 条。
   链接：anthropics/claude-code Issue #116719

3. **#106167** — [BUG] 服务端下发的 "games" 指令块干扰专业开发工作（macOS）。重要性：涉及服务端注入内容影响实际工作流，获 11 个 👍，是今日点赞数最高的 Issue，社区共鸣明显。
   链接：anthropics/claude-code Issue #106167

4. **#116642** — Max 用户在自动化 Claude Code 工作中用量限额明显提前耗尽。重要性：结合本地 token 日志与官方用量百分比（11/25–12/12）做对比，直指计费/限额透明度，对重度自动化用户影响大。
   链接：anthropics/claude-code Issue #116642

5. **#101649** — [BUG] macOS OAuth 登录约每周被撤销（多版本长驻进程共享同一 Keychain 凭据，2.1.296 仍复现）。重要性：带复现步骤的认证类回归，影响登录稳定性与多版本共存场景。
   链接：anthropics/claude-code Issue #101649

6. **#107921** — [BUG] 桌面端浏览器面板对已加入"Allowed sites"的站点仍逐个动作弹权限提示。重要性：权限白名单形同虚设，直接影响桌面端浏览自动化体验，获 5 个 👍。
   链接：anthropics/claude-code Issue #107921

7. **#110817** — [BUG] Windows 桌面版每次工具调用都提示"hook 未给出可用答案"，且不指明是哪个 hook。重要性：hook 机制错误信息不可诊断，影响权限检查与信任，属桌面端高频阻塞点。
   链接：anthropics/claude-code Issue #110817

8. **#109832** — [BUG] Projects（Web）中一条消息只能启动一个本地（Remote Control）线程，而云端线程可并行扇出。重要性：Projects beta 的核心能力不对等，影响多线程工作流。
   链接：anthropics/claude-code Issue #109832

9. **#114406** — [FEATURE] 让 Projects 协调器运行并监管多个本地 Code 会话（对标此前的 Dispatch）。重要性：体现用户对本地多会话编排的强需求，评论 3 条。
   链接：anthropics/claude-code Issue #114406

10. **#116828** — 设计与评审缺乏基本常识判断：agent 纠结细节却跳过基本合理性检查，浪费用量。重要性：反映长任务中 agent 判断质量与成本浪费的关联，属模型能力层面的新反馈。
    链接：anthropics/claude-code Issue #116828

其他值得留意：#105469（模型凭印象估计工作时长，误差 20–50 倍，已关闭）、#102707（全局 settings.json 中 plansDirectory 被 plan mode 忽略，已关闭，疑似 stale 关闭后复报）。

## 4. 重要 PR 进展

过去24小时内无更新或新增的 Pull Request，故无 PR 进展可汇报。

## 5. 功能需求趋势

从本次 Issues 中可提炼出以下社区关注方向：

- **成本与用量管理**：#116719（成本感知处理与错误恢复）、#116642（Max 限额提前耗尽）表明用户对 token 成本、失败浪费与限额透明度的关注上升。
- **多会话/多线程编排**：#114406、#109832、#116651、#103272、#112003、#111054 多条需求围绕"同时跑多个项目/会话时如何查看状态、区分等待/阻塞/中断、协调本地与云端线程"，是今日最密集的功能方向。
- **桌面端（Projects/Beta）体验**：#103272、#107921、#110817 反映桌面端项目侧栏状态可见性、浏览器权限、hook 提示等方面的问题。
- **认证与登录方式**：#114358（Sign in with Apple）、#113825（Chrome 集成切换账号后连不上）、#116330（短信验证码无法发送）聚焦登录与账号迁移。
- **IDE 集成**：#111054（VS Code 会话列表显示未读/等待/中断）为 IDE 侧的状态可见性需求。
- **模型/agent 判断质量**：#116828、#105469 关注模型对常识、时长与合理性判断的可靠性。

## 6. 开发者关注点

- **长尾稳定性与诊断性**：长期错误记录（#69044）与"hook 未命名"（#110817）显示，开发者希望错误信息可定位、可复现，而非笼统提示。
- **登录与凭据稳定性**：OAuth 每周被撤销（#101649）、Chrome 切换账号后无法连接（#113825）等认证问题直接影响日常可用性。
- **并发工作流的可见性**：多项目、多线程、多会话并行时，缺乏"哪个线程在等我/被阻塞/已结束"的直观呈现（#103272、#111054、#112003）。
- **成本透明度**：重度自动化用户需要清晰的用量/限额对照，避免"限额莫名提前耗尽"（#116642、#116719）。
- **权限白名单的可预期行为**：已允许的站点仍反复弹权限（#107921），违背用户对配置的预期。

---

*说明：本日报仅基于所提供的 Issue 列表（过去24小时内更新的 20 条中最受关注者）撰写，未包含 Release 与 PR 内容；未提供的条目均已省略。*

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 — 2026-12-13

## 1. 今日速览
今日 Codex 发布 `rust-v0.177.4` 补丁版本及两个 0.178.0 预览版本，但更新说明未披露具体内容。社区焦点集中在**账号级模型容量错误（“Selected model is at capacity”）**与**配额/使用限制**上，多条高评论 Issue 指向同一问题；同时 Windows 沙箱与桌面端权限执行仍是长期痛点。PR 侧大量 TUI 交互体验改进在今日集中关闭，另有涉及云端线程历史分享同意机制的隐私改动。

## 2. 版本发布
- **rust-v0.177.4**：发布说明仅标注版本号 `0.177.4`，完整变更对比链接指向 0.177.3 → 0.177.4，未提供文字说明。
- **rust-v0.178.0-alpha.5** / **rust-v0.178.0-alpha.4**：预览版本，发布说明仅写“Release 0.178.0-alpha.x”。
- [rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4) ｜ [完整变更](https://github.com/openai/codex/compare/rust-v0.177.3...rust-v0.177.4)

> 注：数据未提供上述版本的逐项更新内容，无法进一步总结。

## 3. 社区热点 Issues

1. **[#58530] December 2026 使用限制：为 Plus 保留 ChatGPT High 与 Codex/Work 访问**（123 评论，👍153）
   社区热度最高，围绕 Plus 订阅在 12 月的配额与访问权限诉求展开，开发者参与度极高。被标记为 enhancement/rate-limits。
   [链接](https://github.com/openai/codex/issues/58530)

2. **[#56655] VS Code 扩展 26.51021.22027 UI 无法启动**（92 评论，👍86，已关闭）
   Windows + Pro 用户报告扩展界面无法启动，高赞高评论，现已关闭，值得关注结论与修复版本。
   [链接](https://github.com/openai/codex/issues/56655)

3. **[#67455] 账号级“模型容量不足”：首轮采样成功后出现 300–380s 退避**（12 评论）
   Pro 用户实测多模型矩阵、一天 57 次命中，并提及指纹将 `gpt-6-luna` 报告为 `gpt-6.3-astra`，是容量问题中最具诊断价值的一条。
   [链接](https://github.com/openai/codex/issues/67455)

4. **[#67623] 全模型（Sol/Terra/Luna）持续“at capacity”，重连耗尽 5/5**（4 评论）
   当日新建 Issue，任务在 30–100+ 分钟后中断，说明容量问题跨模型、跨订阅层。
   [链接](https://github.com/openai/codex/issues/67623)

5. **[#66603] 账号级访问故障：模型容量 502 + 云授权 403**（25 评论）
   五个账号中四个受影响，可与 #67455/#67623 对照判断是否为账号维度问题。
   [链接](https://github.com/openai/codex/issues/66603)

6. **[#66741] Business Premium/Plus 账号 token 消耗与配额异常上升**（3 评论）
   12 月 8–10 日观察到消耗明显上升，涉及计费与配额，商业用户需留意。
   [链接](https://github.com/openai/codex/issues/66741)

7. **[#59941] Windows 桌面 26.1103.31037：CreateProcessSecurityEnvironment 0x8007000F 阻断所有本地命令**（33 评论）
   自动更新后连 `Get-Location` 都失败，属高严重度回归。
   [链接](https://github.com/openai/codex/issues/59941)

8. **[#45403] Windows 桌面 Full access 下测试文件清理被“blocked by policy”拒绝且无复核路径**（37 评论）
   权限提示与实际行为不一致，缺少审查路径，是沙箱策略设计问题。
   [链接](https://github.com/openai/codex/issues/45403)

9. **[#67470] 自动压缩反复往返约 85 MB 内联 base64 音频，产生数 GB 流量与 4.2 GB rollout JSONL 膨胀**（5 评论）
   当日新建，与 #43015（63.8 MB 图像历史）共同揭示上下文压缩与历史体积失控的系统性问题。
   [链接](https://github.com/openai/codex/issues/67470) ｜ 相关 [#43015](https://github.com/openai/codex/issues/43015)

10. **[#56697] Ctrl+Tab 不再切换会话，最近会话轮换未绑定且不可配置**（28 评论，👍15）
    桌面端交互回归，且无配置入口，影响高频操作。
    [链接](https://github.com/openai/codex/issues/56697)

## 4. 重要 PR 进展

1. **[#67680] 分享 Cloud 线程历史前需用户同意**（已关闭）
   针对 Cloud 自行收集线程历史的隐私问题，要求逐线程确认，同意不跨线程继承。
   [链接](https://github.com/openai/codex/pull/67680)

2. **[#67661] 工作区路由刷新期间保留 TUI 模型选项**（已关闭）
   修复启动时 `WorkspaceRoutingReady` 清空模型目录、导致首条提示前推理强度不可用的问题。
   [链接](https://github.com/openai/codex/pull/67661)

3. **[#67540] 初始线程设置期间重试被中断的模型刷新**（已关闭）
   防止模型刷新被提前丢弃导致目录为空、推理强度快捷键失效。
   [链接](https://github.com/openai/codex/pull/67540)

4. **[#67646] Cloud 任务连接中即可在 TUI 编辑器中输入**（已关闭）
   允许历史加载和实时订阅连接期间先编辑，并复用已加载历史。
   [链接](https://github.com/openai/codex/pull/67646)

5. **[#67635] 在 TUI agents 总览中预加载可见 Cloud 线程**（已关闭）
   修复慢速 Cloud 请求占满预加载槽位、导致新可见线程排队的问题，最多预加载 4 个。
   [链接](https://github.com/openai/codex/pull/67635)

6. **[#67641] 为 `/mcp login` 增加服务器名补全**（已关闭）
   输入命令后弹出选择器，后台加载选定环境的服务器名并支持过滤。
   [链接](https://github.com/openai/codex/pull/67641)

7. **[#67665] 支持 WSL 粘贴仅含 PNG 的剪贴板图像**（已关闭）
   修复重定向的 Windows 剪贴板无位图时 `Clipboard.GetImage()` 返回空、WSL 粘贴助手放弃的问题。
   [链接](https://github.com/openai/codex/pull/67665)

8. **[#67597] 修复 TUI Markdown 标题的双向文本渲染**（已关闭）
   生成的 `###` 标题标记触发 shell 注释守卫，导致整个标题跳过双向重排。
   [链接](https://github.com/openai/codex/pull/67597)

9. **[#67630] 修复 emoji 重绘时 TUI 侧栏标题与调整指引错位**（已关闭）
   Ratatui 为 `☁️`/`☕️` 预留两列而 VT100 后端只推进一列，导致后续文本偏移。
   [链接](https://github.com/openai/codex/pull/67630)

10. **[#67628] 收紧 TUI 变更的自动审批标准**（已关闭）
    更新 `codex-rs/tui/TEMPEST_REVIEW`，仅限带聚焦快照且输入行为不变的本地 TUI 渲染/文案修复可自动通过。
    [链接](https://github.com/openai/codex/pull/67628)

## 5. 功能需求趋势
- **配额与使用限制（rate-limits）**：多条高关注 Issue 聚焦 Plus/Business 的访问权限、token 消耗异常与配额耗尽可能，是当前最强烈的社区诉求方向。
- **模型容量与可用性**：账号级 502/403、跨模型“at capacity”、重连耗尽等反馈密集，指向服务容量与路由层问题。
- **Windows 沙箱与权限执行**：Full access 与策略阻断不一致、网络访问 WSAEACCES、pytest 临时目录被拦、本地命令被安全环境创建阻断，Windows 平台问题占据多席。
- **上下文与性能**：自动压缩对大体量图像/音频历史的反复往返、WebSocket 回退后的全量请求成本、rollout JSONL 膨胀。
- **IDE/桌面交互**：VS Code 扩展启动、Ctrl+Tab 会话切换、TUI 交互（Vim 动作、滚轮滚动、双向文本）均有集中反馈与修复。
- **MCP 与工具集成**：`/mcp login` 服务器名补全、CLI 无法获取 Chrome 扩展后端（#26820）。

## 6. 开发者关注点
- **“Selected model is at capacity”成为高频阻塞**：多个独立 Issue（#67455、#67623、#67494、#66603）描述相似的账号级容量错误与长退避，开发者需要明确的故障归因与恢复路径。
- **计费与配额透明度**：Business 账号消耗异常上升、Pro 用户在 99% 剩余配额下仍报容量不足，配额语义与错误信息的可信度受质疑。
- **权限模型的一致性**：Windows 上“Full access”与实际策略阻断、approval policy 与 `config.toml` 不一致、缺少审批提示与复核路径，是反复出现的信任问题。
- **大上下文场景的稳定性**：图像/音频历史导致请求体积与流量失控，开发者呼吁提供受支持的会话恢复手段。
- **平台回归风险**：自动更新后本地命令全面失效、扩展 UI 无法启动等回归，提示更新前的兼容性验证仍需加强。

---

*说明：以上内容均基于所提供 GitHub 数据；版本更新细节、PR 评论数等信息在原始数据中缺失或未给出，故未作推断。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报（2026-12-13）

## 1. 今日速览

今日发布 v0.75.0 夜间版，无重大功能变更。社区焦点仍在 **Agent/Subagent 可靠性**：多个 P1 级 Bug 持续更新，涵盖子代理误报成功、通用代理挂起、Wayland 下浏览器子代理失败。PR 侧集中在 MCP 协议兼容性修复（OAuth scope、协议版本协商、分页发现）与 Agent 路由逻辑修正。

---

## 2. 版本发布

**v0.75.0-nightly.20261213.g2ecf9dce4**
自动化夜间构建版本号 bump（对应 PR #30794），无独立功能说明，完整变更见 [变更对比](https://github.com/google-gemini/gemini-cli/compare/v0.75.0-nightly.20261212.g2ecf9dce4...v0.75.0-nightly.20261213.g2ecf9dce4)。

---

## 3. 社区热点 Issues（10 条）

1. **[#22323 P1] 子代理 MAX_TURNS 中断被误报为 GOAL 成功** — 14 评论
   `codebase_investigator` 在未做任何分析前已达最大轮次，却报告 `status: "success"` / `Termination Reason: "GOAL"`，掩盖真实中断。这是今日讨论最热的问题，直接关系子代理结果可信度。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **[#19873 P2] 利用模型的 bash 原生倾向：零依赖 OS 沙箱 + 执行后意图路由** — 9 评论
   提出为 Gemini 3 的原生 bash 使用习惯提供安全执行环境，属较大型增强提案。
   https://github.com/google-gemini/gemini-cli/issues/19873

3. **[#21409 P1] 通用代理（generalist agent）永久挂起** — 8 评论，👍8
   一旦转交通用代理即无限挂起，简单操作（如建文件夹）也会卡死长达一小时，是社区点赞最高的问题。
   https://github.com/google-gemini/gemini-cli/issues/21409

4. **[#21968 P2] Gemini 几乎不主动使用 skills 和子代理** — 7 评论
   用户反馈需显式指令才触发自定义技能/子代理，即使任务高度相关。反映代理自主调度能力不足。
   https://github.com/google-gemini/gemini-cli/issues/21968

5. **[#22745 P2] 评估 AST 感知的文件读取、搜索与代码库映射（EPIC）** — 7 评论
   探讨通过 AST 感知工具减少轮次、更精确读取方法边界，是代理效率方向的重要探索。
   https://github.com/google-gemini/gemini-cli/issues/22745

6. **[#22232 P3] 增强 browser_agent 韧性：自动会话接管与锁恢复** — 7 评论
   当前 `BrowserManager.ts` 遇到浏览器 profile 锁定时采取"快速失败"策略，需支持自动恢复。
   https://github.com/google-gemini/gemini-cli/issues/22232

7. **[#22267 P2] Browser Agent 忽略 settings.json 覆盖项（如 maxTurns）** — 5 评论
   浏览器代理完全无视全局/项目级配置覆盖，配置体系一致性缺陷。
   https://github.com/google-gemini/gemini-cli/issues/22267

8. **[#22672 P2] 代理应停止/劝阻破坏性操作** — 4 评论
   模型在复杂 git 操作中偶发使用 `git reset`、`--force` 等危险命令，应优先安全替代方案。
   https://github.com/google-gemini/gemini-cli/issues/22672

9. **[#23571 P2] 模型频繁在随机位置创建临时脚本** — 4 评论
   限制为 shell 执行后，模型在各目录生成大量编辑脚本，增加清理成本。
   https://github.com/google-gemini/gemini-cli/issues/23571

10. **[#24246 P2] 工具数超过 128 个时触发 400 错误** — 3 评论
    工具数量过多导致请求失败，期望代理更智能地限定工具范围。
    https://github.com/google-gemini/gemini-cli/issues/24246

---

## 4. 重要 PR 进展（10 条）

1. **[#30756] fix(core)：从 MCP OAuth 挑战中请求 scope** — 依次从 401 的 `WWW-Authenticate`、受保护资源的 `scopes_supported` 取值，最后回退到授权服务器。修复 #30745。
   https://github.com/google-gemini/gemini-cli/pull/30756

2. **[#30801] fix(core)：通过合规传输层转发协商后的 MCP 协议版本** — 修复 Streamable HTTP 服务器握手后 `tools/list` 被拒的问题。
   https://github.com/google-gemini/gemini-cli/pull/30801

3. **[#30797] fix(core)：MCP prompt 发现支持 `prompts/list` 分页** — 通过 `nextCursor` 分页，使第 2 页及之后的 prompt 能被发现并注册为斜杠命令。
   https://github.com/google-gemini/gemini-cli/pull/30797

4. **[#30504 CLOSED] fix(mcp)：McpComplianceTransport 转发 setProtocolVersion 与 sessionId** — 修复 #30500，此前 SDK 的协议版本设置未传递到被包装的传输层。
   https://github.com/google-gemini/gemini-cli/pull/30504

5. **[#30795 P2] fix(core)：计划路由时跳过不可用模型** — 修复 auto 请求先通过 Pro 可用性检查、批准后却切换到已标记不可用的 Flash 的问题。
   https://github.com/google-gemini/gemini-cli/pull/30795

6. **[#30796 P2] fix(core)：识别混合模型轮次中的工具调用** — 当一轮同时含文本/思考与函数调用时，避免丢弃匹配响应导致历史中出现未配对调用。
   https://github.com/google-gemini/gemini-cli/pull/30796

7. **[#30798 P1] fix(vscode-ide-companion)：Windows 上以不区分大小写匹配 fsPath** — IDE 扩展的跨平台路径修复。
   https://github.com/google-gemini/gemini-cli/pull/30798

8. **[#30799 P1] fix(core)：扫描中子目录消失时不再告警** — 修复正常操作（如 proper-lockfile 删除锁文件）触发 `ENOENT` 误报。
   https://github.com/google-gemini/gemini-cli/pull/30799

9. **[#30638] fix(core)：为 web_fetch 增加整体超时并在中止时停止回退** — 增设 120 秒总时限，覆盖重试、回退抓取、正文读取与摘要。
   https://github.com/google-gemini/gemini-cli/pull/30638

10. **[#30507 CLOSED] fix(core)：提示被停止的工具调用可能已生效** — headless 模式 SIGINT 中断 MCP 工具调用时，避免记录误导性的"已取消"结果。
    https://github.com/google-gemini/gemini-cli/pull/30507

---

## 5. 功能需求趋势

- **子代理/Agent 体系成熟化**：沙箱执行、结果可信度、轨迹可视化（#22598）、评估体系（#22601）、冲刺计划（#20195）与示例策展（#18283）构成完整演进线。
- **代码理解效率**：AST 感知读取/搜索/映射（#22745、#22746）被作为减少轮次的核心路径。
- **MCP 协议兼容性**：OAuth scope、协议版本协商、分页发现、传输层转发在 PR 侧集中出现，说明 MCP 生态对接是当前工程重点。
- **浏览器代理可靠性**：锁恢复、配置覆盖、Wayland 兼容等多点问题并存。
- **安全与破坏性操作约束**：减少危险 git 命令、受控执行环境需求上升。

---

## 6. 开发者关注点

- **代理"卡死"与误报是最大痛点**：通用代理永久挂起（👍8）、子代理误报成功、浏览器代理失败，均直接破坏使用信任。
- **代理自主性不足**：技能/子代理需显式触发，与"智能委托"预期存在落差。
- **配置一致性**：settings.json 覆盖项被忽略，影响可预测性。
- **工作区污染与危险操作**：临时脚本散落、破坏性命令使用，是清理与安全的高频抱怨。
- **规模与稳定性边界**：工具数超限 400 错误、混合轮次路由、超时处理等底层健壮性问题持续被修复。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报（2026-12-13）

## 1. 今日速览

今日发布 v1.0.126-3，新增 GPT-6.3 Astra 模型选项和可配置的推理摘要层级，并改进了程序化工具调用的展示。Issues 侧新增两条关于 Assisted Permissions 与 Computer Use 的权限类问题；长期开放的“系统提示词固定开销过大”需求（#2627，27 👍）持续获得关注。

> 说明：过去 24 小时数据仅包含 4 条 Issue、0 条 PR，无法凑满 10 条，以下仅列出实际存在的条目，不作补充或推断。

## 2. 版本发布

**v1.0.126-3**
- 新增：模型选择器加入 **GPT-6.3 Astra**，仅对具备访问权限的账号开放。
- 新增：通过 `reasoningSummary` 设置，可选择自动、简洁、详细或无推理摘要。
- 改进：程序化工具调用现在会显示带语法高亮的 JavaScript，并在可用时附带摘要。
- 链接：github.com/github/copilot-cli

## 3. 社区热点 Issues（4 条，全部列出）

1. **#2627 [OPEN] 可配置系统提示词，削减固定 token 开销**（👍 27，评论 8）
   - 关键信息：系统提示词在会话启动时占用约 20,500 token（20 万上下文中约 10%），工具定义另占约 8,xxx token（原文截断）。
   - 为何重要：直接关系到上下文预算与成本，是本次数据中点赞最高的诉求，说明存在较多的实际共鸣。
   - 链接：github/copilot-cli Issue #2627

2. **#4647 [OPEN] v1.0.81 破坏 chroma-mcp 兼容性**（评论 5）
   - 关键信息：从 1.0.80 升级到 1.0.81 后，与 chroma-core/chroma-mcp 的兼容性中断。
   - 为何重要：属于回归性破坏，影响依赖 MCP 外部服务的既有工作流，且问题自 8 月延续至今未闭环。
   - 链接：github/copilot-cli Issue #4647

3. **#5754 [OPEN] Assisted Permissions 向自定义模型发送不受支持的 `minimal` 推理强度**（今日新建）
   - 关键信息：使用自托管模型的交互式会话中，权限判断请求以 `minimal` reasoning effort 发出，接收方模型不支持，导致部分工具请求无法评估。
   - 为何重要：涉及自定义模型兼容性与权限判定正确性，可能造成工具调用被错误拦截。
   - 链接：github/copilot-cli Issue #5754

4. **#5753 [OPEN] Computer Use 对 SDK 宿主反复索要授权，应支持一次性批准**（今日新建）
   - 关键信息：SDK 应用启动 `copilot --headless` 时，Computer Use 助手将 `--headless`/`--server` 等启动方式视为需反复确认，用户被 macOS 弹窗持续打断。
   - 为何重要：影响基于 Copilot SDK 构建的无头/服务化应用的可用性，属权限体验痛点。
   - 链接：github/copilot-cli Issue #5753

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 共 **0 条**，本期无可汇总内容。

## 5. 功能需求趋势

基于本期 4 条 Issue 与发布说明，可提炼出以下方向：

- **上下文与成本控制**：#2627 指向系统提示词与工具定义的固定开销，社区希望可裁剪、可配置。
- **模型兼容性**：新版加入 GPT-6.3 Astra 与 `reasoningSummary` 选项；同时 #5754 显示自定义/自托管模型在推理参数与权限判定上存在适配缺口。
- **MCP 生态兼容**：#4647 表明 MCP 服务集成对版本升级敏感，向后兼容是关注点。
- **权限与非交互场景**：#5753、#5754 均涉及 `area:permissions`，分别覆盖无头运行的重复授权与权限判定的模型适配。

## 6. 开发者关注点

- **固定 token 税**：启动即消耗约 10% 上下文（#2627），用户希望按需精简指令，27 👍 显示这是本期最强共识。
- **升级回归风险**：v1.0.81 对 chroma-mcp 的破坏（#4647）说明小版本升级可能影响 MCP 依赖方，建议升级前验证。
- **自定义模型的可预期行为**：权限判定与推理强度参数需与目标模型能力对齐，避免静默失败（#5754）。
- **无头/SDK 场景的授权体验**：重复弹窗阻碍自动化与 SDK 集成，一次性批准是明确诉求（#5753）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-13

## 1. 今日速览
过去24小时无新版本发布，社区活动集中在稳定性缺陷上：免费模型在权限被拒时失败、v2 新会话误用内置默认模型、睡眠/唤醒后后台服务被误杀等问题持续发酵。PR 侧以桌面端修复为主，包括陈旧流积压丢弃与恢复时重新同步、已完成段落重放、宽屏 Review 的 diff 上下文修正，同时 Code Mode 与停止流程的改进提案集中出现。

## 2. 版本发布
无。

## 3. 社区热点 Issues

- **#51241 免费模型在 `shell`/`read` 权限被拒时失败**（已复现，10 条评论）
  https://github.com/anomalyco/opencode/issues/51241
  v2.0.16 + `opencode/big-pickle` 下，权限拒绝会导致免费模型不可用。评论数最多，涉及权限模型与免费档推理路径的耦合，影响面广。

- **#66110 v2 新会话偶发使用内置默认模型 `opencode/big-pickle`**（已复现，7 条评论）
  https://github.com/anomalyco/opencode/issues/66110
  配置的 `model` 被忽略，但 `small_model` 仍用于标题，说明模型选择逻辑存在分支不一致。对多模型配置用户影响直接。

- **#58111 主机休眠后，健康的后台服务被误杀**（6 条评论，👍2）
  https://github.com/anomalyco/opencode/issues/58111
  探测超时被计为无响应，触发 SIGTERM/SIGKILL 并清除 PTY 交接，影响进行中的任务。属于服务生命周期设计的典型缺陷。

- **#67270 后台压缩在单并发本地 LLM 端点上引发 429 重试风暴**（5 条评论）
  https://github.com/anomalyco/opencode/issues/67270
  自 v2.3.1 后台压缩成为默认，会与活跃会话并发请求同一端点。对本地推理用户是高频痛点。

- **#67284 `home_memory` 维护可能将私有主目录数据发送给保留数据的免费模型**（4 条评论，👍2）
  https://github.com/anomalyco/opencode/issues/67284
  隐私风险类问题，实验特性默认行为值得警惕，社区给了正向赞同。

- **#70506 差异视图与 `git diff` 不一致、行数错误、"before" 侧显示新代码**（5 条评论）
  https://github.com/anomalyco/opencode/issues/70506
  Windows 平台，核心审查体验受损；同日已有 PR #70632 部分回应。

- **#70390 macOS 字体渲染出现黑色线条/伪影**（5 条评论）
  https://github.com/anomalyco/opencode/issues/70390
  v2.5.1 TUI 显示问题，影响可读性，属新近回归。

- **#70609 后台服务对其他目录会话静默不加载插件**（已关闭，4 条评论）
  https://github.com/anomalyco/opencode/issues/70609
  从目录 A 启动的服务在目录 B 的会话中不加载项目插件，无日志无报错，排查成本高。

- **#70305 排队提示投递：4 项发现中 3 项仍未处理**（2 条评论）
  https://github.com/anomalyco/opencode/issues/70305
  #67769 仅通过 PR #67880 修复了第 1 项，发送方归属、收件箱投递追踪、deliveryPath 审计仍缺失，多智能体队列场景值得跟进。

- **#64613 TUI 无法通过显式启动参数或内联配置覆盖 model.json 的模型变体**（2 条评论，👍2）
  https://github.com/anomalyco/opencode/issues/64613
  影响 v2.3.0–2.3.2，`provider/model#variant` 配置失效，与 #66110 同属模型解析一致性问题。

## 4. 重要 PR 进展

- **#70650 fix(shell): 在命令前报告独立环境变量赋值**（Fixes #69656）
  https://github.com/anomalyco/opencode/pull/70650
  修正 shell 解析中对 `VAR=value cmd` 形式的处理。

- **#70649 fix(cli-rs): 将通配服务 URL 重写为 loopback**
  https://github.com/anomalyco/opencode/pull/70649
  关闭 #70592；配置 `hostname 0.0.0.0`/`::` 时避免暴露非回环地址。

- **#70640 fix(nix): 通过 bot-nix-hashes 自动更新桌面端 FOD 哈希**
  https://github.com/anomalyco/opencode/pull/70640
  新增工作流与校验脚本，减少 Nix 打包手工维护成本。

- **#70631 fix(desktop): 重开会话时不再重放已完成段落**（Closes #70629）
  https://github.com/anomalyco/opencode/pull/70631
  进入、刷新、全量重载时立即显示当前文本，改善会话恢复体验。

- **#70634 fix(desktop): 丢弃陈旧流积压并在唤醒/失焦后重新同步**（Fixes #70614）
  https://github.com/anomalyco/opencode/pull/70634
  休眠唤醒、解锁、窗口恢复后直接落到会话当前状态，而非回放积压事件。

- **#70632 fix(desktop): 宽屏 Review 发送显式 diff 上下文并使用 review 元数据计数**（Refs #70506）
  https://github.com/anomalyco/opencode/pull/70632
  与 #70506 直接对应，修复 Windows 与大 diff 下的加载与计数回归。

- **#70644 feat(core): 后台清理期间上报 "stopping" 状态**
  https://github.com/anomalyco/opencode/pull/70644
  避免慢取消钩子或作用域终结器让调用方误以为卡死（关联 #66398）。

- **#70642 feat(core): 跨重启保留待处理的 Code Mode 唤醒**
  https://github.com/anomalyco/opencode/pull/70642
  防止空闲会话在服务重启后丢失已完成的脚本结果（关联 #66478）。

- **#70643 feat(core): 展示符合条件的 Code Mode 智能体目标**
  https://github.com/anomalyco/opencode/pull/70643
  仅允许启动自定义 reviewer 的会话此前仍能看到通用目标，现收敛为合法选项（关联 #53356）。

- **#70624 feat(desktop): 加载本地 sidecar 的 `./gui-experimental` 插件**
  https://github.com/anomalyco/opencode/pull/70624
  原生桌面端发现并加载本地 Psychoscript 插件，延续 #70590/#70591/#70596 方向。

## 5. 功能需求趋势

- **桌面/TUI 交互精细化**：JetBrains 风格双击最大化面板（#48661）、字体字段输入时提示已安装字体（#54533）、模型与路由侧栏 + 成本分层配置（#70545），显示用户对 IDE 级体验的期待。
- **模型与变体选择可预测性**：#66110、#64613 及 `/btw` 可配置模型（#65060）共同指向"配置应当生效且可覆盖"的诉求。
- **压缩（compaction）可控性**：#49463 要求确定性保留用户消息并支持自定义压缩提示，#67270 则暴露默认后台压缩的副作用，压缩策略正成为核心议题。
- **插件生态扩展**：后台服务多目录插件加载（#70609）、生态插件目录新增 `opencode-preloop`（#70638，人工审批路由），插件作为集成面的重要性上升。
- **多智能体与异步投递**：Code Mode 相关 PR 与 #70305 的队列投递审计，反映多智能体编排正在成为一等场景。

## 6. 开发者关注点

- **权限与免费档的边界**：权限拒绝不应使免费模型整体失败（#51241），错误处理需与权限策略解耦。
- **生命周期与并发**：休眠唤醒、后台压缩、服务探测三处均出现"并发/超时处理不当"类问题（#58111、#67270），状态机需要更细粒度的就绪与在途语义。
- **静默失败难排查**：多目录插件不加载无任何日志（#70609）、多智能体投递缺少 sender 归属与投递追踪（#70305），可观测性需求明确。
- **隐私默认值**：`home_memory` 将本地会话内容送往保留数据的免费模型（#67284），实验特性的默认行为需更保守。
- **渲染与差异正确性**：字体伪影（#70390）、复杂文字组合符断裂（#70635，已关闭）、diff 与 git 不一致（#70506）集中出现，TUI/桌面渲染层测试覆盖值得加码。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 · 2026-12-13

## 今日速览

今日无新版本发布。社区焦点集中在 TUI 性能问题（CPU 占用、渲染风暴、编辑延迟）的集中修复上，多个相关 Issue 已关闭并有对应 PR 合入。同时 `openai-codex` 连接可靠性问题仍是讨论最热烈的话题（88 条评论），而 `google-ai-ultra` 的缓存命中率下降成为新的 p0 关注点。

## 版本发布

过去 24 小时无新 Release。

## 社区热点 Issues

1. **#4945 openai-codex 连接可靠性问题**（OPEN，88 评论，35 👍）
   `openai-codex` / `gpt-5.5` 偶发卡在 `Working...`，无流式输出、无工具调用、无错误提示，只能按 Escape 中断。讨论热度最高，且带 `inprogress` 标签，是当前最突出的稳定性痛点。
   https://github.com/earendil-works/pi/issues/4945

2. **#12965 google-ai-ultra 缓存命中率异常**（OPEN，p0，8 评论）
   单账号会话下频繁出现 0% 的 prompt cache 命中，整体命中率约 46%。已标记 p0，直接影响 token 成本与延迟。
   https://github.com/earendil-works/pi/issues/12965

3. **#7730 长会话下 macOS 高 CPU 占用**（CLOSED，32 评论，12 👍）
   CPU 在 50–110% 间波动、内存 600–800MB，疑似与上下文规模相关。已关闭，多份性能 PR 引用此 Issue。
   https://github.com/earendil-works/pi/issues/7730

4. **#9549 大对话每帧重渲染 / resize 重发全文**（CLOSED，24 评论）
   在 Windows 11 / Windows Terminal 双宽字符下，大 transcript 每帧重渲染并饱和单核。由本地 agent 测量、reporter 复现验证。
   https://github.com/earendil-works/pi/issues/9549

5. **#6665 流式输出时 TUI 占满一核**（CLOSED，17 评论，7 👍）
   热路径定位到 `Markdown.render → wrap → Intl.Segmenter`，未缓存分段器导致每 chunk 重建。`pi -ne` 可复现，确认是核心而非扩展问题。
   https://github.com/earendil-works/pi/issues/6665

6. **#5886 AgentSession 结算/续接与 assistant 尾部生命周期 bug**（OPEN，16 评论）
   由 mitsuhiko 汇总的元 Issue，聚合了“运行后生命周期”重复出现的一类缺陷，是理解 agent 会话状态机问题的入口。
   https://github.com/earendil-works/pi/issues/5886

7. **#8029 大文本下 prompt 编辑器卡顿**（CLOSED，11 评论）
   约 7000 行输入时单次方向键延迟随文本线性增长。已关闭，对应多个 TUI 编辑路径修复 PR。
   https://github.com/earendil-works/pi/issues/8029

8. **#9255 全屏 redraw 风暴导致长对话跳动/文字重影**（CLOSED，10 评论）
   改动行位于视口上方时几乎每帧走 `fullRender(true)`，导致画面剧烈跳动。属于全屏模式体验问题。
   https://github.com/earendil-works/pi/issues/9255

9. **#12076 压缩逻辑：Pi 静默结束工具循环而非压缩**（OPEN，6 评论）
   Pi 1.5.2 + vLLM，接近上下文上限时陷入压缩重试循环后静默终止。影响本地 LLM 用户的可用性。
   https://github.com/earendil-works/pi/issues/12076

10. **#12648 pi-env 静默看门狗在 hello 前触发**（OPEN，durable，5 评论）
    30 秒静默检测在会话创建时就启动，早于 daemon 的 `hello`，导致启动超过 30 秒即失败，尽管 `START_TIMEOUT` 未到。
    https://github.com/earendil-works/pi/issues/12648

（附：#9010 压缩期内存尖峰、#7772 内存占用下降跟踪、#1316 允许 settings.json 与 auth.json 注释、#12150 畸形 codemode 调用污染会话、#12466 ChatGPT 登录模型列表不准，也值得留意。）

## 重要 PR 进展

1. **#13060 停止对未变更组件逐帧做无用功**（CLOSED）
   每帧对所有 transcript 组件调用 `render()` 并拼接行，长会话下大部分开销来自未变化组件。引用 #7730、#9549。
   https://github.com/earendil-works/pi/pull/13060

2. **#13078 扩大 visibleWidth 缓存，帧间保留会话名**（CLOSED）
   `visibleWidth` 缓存 512 → 4,096 条；保留会话名避免每帧重算。refs #7196、#11567。
   https://github.com/earendil-works/pi/pull/13078

3. **#13064 嵌套纯容器只在最外层容器合并一次**（CLOSED）
   全屏下 transcript 为“容器套容器”结构，流式消息变化时逐层重建。refs #7730。
   https://github.com/earendil-works/pi/pull/13064

4. **#13061 停止 Box 每帧采样背景**（CLOSED）
   `Box.render()` 每帧调用 `bgFn("test")`，导致主题变化时重复绘制。refs #7730。
   https://github.com/earendil-works/pi/pull/13061

5. **#13054 光标移动与渲染共享同一份编辑器布局缓存**（CLOSED，inprogress）
   修复 #8029：每次按键都多次 wrap 全文，Up/Down 与 `moveCursor()`、`render()` 各自重建视觉行映射。
   https://github.com/earendil-works/pi/pull/13054

6. **#13059 Editor 与 Input 的 undo 栈上限设为 1,000 步**（CLOSED）
   `UndoStack` 对每步做 `structuredClone` 且从不淘汰，大 prompt 下持续累积完整拷贝。
   https://github.com/earendil-works/pi/pull/13059

7. **#8066 为 TUI 增加视觉行缓存**（CLOSED）
   修复 #8029，宽度或文本变化时才失效缓存，避免大量重复计算。
   https://github.com/earendil-works/pi/pull/8066

8. **#13058 修复上游 catalog 与设置变更导致的 CI 失败**（CLOSED）
   修复 `main` 上 build-check 与 Linux/macOS 测试失败，并处理两个 flaky 测试。models.dev 下架了 OpenAI `gpt-5`、`gpt-5-mini` 等条目。
   https://github.com/earendil-works/pi/pull/13058

9. **#13013 + #13072 登录导入跟随 env API key，移除 OAuth 导入**（CLOSED）
   Onboarding 的 “Models” 区重构为 **Sign in** 与 **Import existing logins** 两张卡；后续 PR 修复 review 问题，包括 dotfile 中 `source <(...)` 导致 server 挂起。
   https://github.com/earendil-works/pi/pull/13013 · https://github.com/earendil-works/pi/pull/13072

10. **#13042 扩展选择器适配终端高度**（CLOSED）
    不再固定渲染最多十项，而是按终端高度与对话框标题预算选项窗口，改善分屏场景。
    https://github.com/earendil-works/pi/pull/13042

（另：#13079 Windows 命名管道持有者自证、#13075 首次启动 Pi Roam 引导动画、#13073 按最后备份时间区分备份，均为 p4 新特性。）

## 功能需求趋势

- **TUI / 渲染性能（最集中）**：围绕 #7730、#9549、#6665、#8029、#9255 的整条链路——缓存、增量渲染、避免重复 clone——是本日最大主题。
- **内存占用控制**：#7772、#9010 指向 highlight.js 延迟加载、kitty 图片重复、jiti/magicast 内存，以及压缩过程在主进程内多次复制历史。
- **Provider 可靠性与缓存质量**：openai-codex 卡死（#4945）、google-ai-ultra 缓存命中（#12965）、ChatGPT 登录模型目录不准（#12466）、畸形响应重试（#12987）。
- **上下文压缩与长上下文处理**：#12076 压缩循环、#9010 压缩内存。
- **会话与认证管理**：#12307 分离 provider 路由 session ID 与存储 ID、#11692 OAuth refresh token 丢失、#12648 pi-env 启动超时。
- **配置可维护性**：#1316 允许 JSON 配置带注释。

## 开发者关注点

- **长会话是性能问题的高发场景**：CPU 占用、编辑延迟、重渲染都与上下文/文本规模强相关，性能 PR 普遍以“每帧成本”为优化单位。
- **静默失败难以诊断**：openai-codex 卡在 `Working...`、畸形 `codemode` 调用污染会话、压缩后静默结束工具循环——开发者需要更清晰的错误暴露与恢复路径。
- **本地 LLM 用户痛点明确**：vLLM、压缩、内存三者的交互问题突出。
- **成本敏感**：prompt cache 命中率被当作 p0 指标对待。
- **纯核心问题需可验证复现**：多次出现以 `pi -ne`（禁用扩展）定位核心问题的复现方式，说明区分“核心 vs 扩展”是社区共识的排查规范。
- **贡献流程规范**：报告需注明由本地 agent 起草并经验证（#9549 依 CONTRIBUTING.md 披露），反映社区对 AI 辅助报告的透明度要求。

---
数据来源：github.com/badlogic/pi-mono（Issue/PR 链接指向 earendil-works/pi）

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-13）

## 今日速览

过去 24 小时无新版本发布，社区动态由 **CI 失败追踪**与**Managed Agent / Hosted Harness 架构推进**两条主线构成。CI 自动报告中出现多条新的 provisional 失败（#20307、#20273、#20106），但同期多个类似报告已被关闭，需注意其多为临时性、随新提交可能自动消解的噪声。功能侧，doudouOUC 与 yiliang114、wenshao 分别围绕 Managed Agent 协议对齐、会话恢复与 Web Shell / daemon 工作流提交了多项提案与 PR。

## 版本发布

过去 24 小时无新 Release，本节省略。

## 社区热点 Issues

1. **#14393 [OPEN] Remaining tenant-guard gaps（P2，20 评论）** — #13918 合入后的后续清理：仍有未受限的发布通道、过时设计文档与代码/测试待收拾，属核心会话管理长尾问题。
   https://github.com/QwenLM/qwen-code/issues/14393

2. **#19386 [OPEN] tracking：对齐 Managed Agent /acp 与 Daemon /acp（10 评论，in-progress）** — Managed Agent Server 目前仅有最小 ACP v1 HTTP/SSE 试点，协议不统一会影响生态集成，是架构层面的关键跟踪项。
   https://github.com/QwenLM/qwen-code/issues/19386

3. **#15660 [OPEN] 子代理启动携带异常大量上下文（8 评论，需更多信息）** — 父会话 42k 上下文、子代理提示仅 1k，但推理引擎报告子会话以 105k 提示启动，指向上下文来源不明，可能是资源浪费或计费问题。
   https://github.com/QwenLM/qwen-code/issues/15660

4. **#12405 [OPEN] 一次性 headless 模式启动延迟与内存基线（P2，5 评论）** — #12340 已移除 PTY 与常驻监管进程（RSS 峰值约 660→434 MB），本 issue 继续追剩余开销，直接影响 CI/脚本场景性能。
   https://github.com/QwenLM/qwen-code/issues/12405

5. **#20068 [OPEN] Hosted Session 从检查点与日志尾部冷恢复设计（P2，5 评论）** — 承接 #20035，为托管会话设计经校验的恢复检查点，关乎服务端可靠性。
   https://github.com/QwenLM/qwen-code/issues/20068

6. **#20215 [OPEN] 削减 Java ↔ Hosted Harness 通道的固定 SQL 开销（P2，4 评论）** — 承接 #19733，针对 holder 通道每轮次通信的 SQL 成本，属于 Managed Agent 性能优化。
   https://github.com/QwenLM/qwen-code/issues/20215

7. **#19390 [OPEN] 明确固定扩展启用会话的审批模式能力（P3，4 评论）** — 涉及带 Skills/扩展/MCP 工具的 AgentDefinition 会话的审批契约一致性，与 PR #20341 直接呼应。
   https://github.com/QwenLM/qwen-code/issues/19390

8. **#19333 [OPEN] Web Shell：未触发计划任务产生零内容绑定会话行（P3，3 评论）** — 持久计划任务创建即生成专用会话，尚未执行便在列表中产生无信息行，属 UI 噪声。
   https://github.com/QwenLM/qwen-code/issues/19333

9. **#20307 [OPEN] CI 失败：qwen-serve-session-scan-worker 并发复用测试（26 评论）** — 当日新建的 provisional 报告，是当前评论数最高的新 CI 问题，值得关注其是否会随 tip 提交自动消解。
   https://github.com/QwenLM/qwen-code/issues/20307

10. **#17222 [CLOSED] pick_runner 将 fork 内部 PR 路由到上游 ECS 并永久排队（P2）** — 已关闭，但反映 CI 基础设施对 fork 贡献者的阻塞问题，影响外部协作体验。
    https://github.com/QwenLM/qwen-code/issues/17222

## 重要 PR 进展

1. **#20340 perf(cli,core)：精简一次性 headless 导入并跳过未变更的 git 分支探测** — 裁剪 eager imports，并在 turn 归属状态未变时停止逐轮 git 分支探测，延续 #12405 的性能方向。
   https://github.com/QwenLM/qwen-code/pull/20340

2. **#20327 feat(serve,channel,web-shell)：统一 PR 链接视图、跨源 CI 去重与 watch 生命周期** — 把 GitHub Channel 活动、daemon PR watch 与计划自动化整合为一致的 PR 工作流。
   https://github.com/QwenLM/qwen-code/pull/20327

3. **#20341 feat(managed-agent)：统一审批模式能力与拒绝详情** — 使会话创建、配置读回与策略变更后的审批模式声明保持一致，对应 issue #19390。
   https://github.com/QwenLM/qwen-code/pull/20341

4. **#20250 fix(core)：发布追加状态前校验折叠 turn 帧** — 解析前检查负载字节、单次解码 envelope、拒绝不一致的重放边界/fork/重复用户 ID，不涉及持久化格式变更。
   https://github.com/QwenLM/qwen-code/pull/20250

5. **#20257 feat(serve,cli,web-shell)：支持移除启动工作区、展示禁用原因并新增 daemon 工作区 CLI** — 允许运行时移除 `--workspace` 传入的非主工作区，Web Shell 显示不可移除原因而非隐藏入口。
   https://github.com/QwenLM/qwen-code/pull/20257

6. **#20336 feat(web-shell)：消费按 turn 归属的会话产物并暴露纯数据 host hooks** — 引入后端无关的会话产物契约与跨 turn 权威归属消费逻辑。
   https://github.com/QwenLM/qwen-code/pull/20336

7. **#20175 fix(web-shell,serve)：保证携带的磁盘读数身份与新鲜度诚实** — 采样失败时重新发布的旧读数将标注其对应文件系统与陈旧程度。
   https://github.com/QwenLM/qwen-code/pull/20175

8. **#20138 fix(core)：使 catalog 注解上限独立于读取缓冲** — 保持 64 KiB 序列化注解上限不随 I/O 调优漂移，普通提示在预算耗尽后仍保持原生。
   https://github.com/QwenLM/qwen-code/pull/20138

9. **#20170 fix(core)：400 媒体重试时保留有效图片并降采样超大 GIF** — 遇到 HTTP 400 时先检查拒绝原因再降级附件，而非一概丢弃。
   https://github.com/QwenLM/qwen-code/pull/20170

10. **#20335 feat(web-shell)：手机端标签换行时保持相关导航操作成组** — 390×600 中文下 Settings 与 Collapse 无需滚动，改善移动端可用性。
    https://github.com/QwenLM/qwen-code/pull/20335

## 功能需求趋势

- **Managed Agent / ACP 生态对齐**：协议统一（#19386）、审批模式契约（#19390）、Java↔Harness 通道开销（#20215）、会话冷恢复（#20068）构成当前最集中的架构演进方向。
- **性能与资源效率**：headless 启动延迟/内存（#12405）、token 与上下文管理（#15660）、每轮次 SQL 成本，显示社区对无谓开销持续敏感。
- **Web Shell / daemon 体验完善**：工作区管理（#20257）、PR 工作流统一（#20327）、计划任务空行与移动端导航，UI 与 CLI 的边界正在收敛。
- **CI/CD 可靠性**：大量自动 CI 失败报告及 fork 路由问题（#17222），反映自动化流水线稳定性本身就是高频关注点。

## 开发者关注点

- **上下文来源不可解释**：#15660 中 105k 的初始提示缺乏透明来源，开发者难以定位与优化，是反复出现的痛点。
- **CI 噪声与临时性失败**：多条 provisional 报告（#20307、#20106、#20273）可能随新提交自动消解，提示当前的失败追踪机制对维护者构成信息过滤负担。
- **性能回归的可度量基线**：从 RSS/进程数到 SQL 成本、字节上限，社区倾向于用具体指标驱动优化。
- **契约一致性**：审批模式、注解上限、会话产物归属等"声明与实际应一致"的问题反复被提出，说明关注点已从功能实现转向行为可预测性。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026-12-13）

> 数据来源：github.com/Hmbown/DeepSeek-TUI（Issue/PR 均标注为 codewhale-hq/Codewhale 编号）

## 1. 今日速览

今日无新版本发布，但社区活跃度高：引擎静默冻结（#6184）、ACP 配置回归（#6992）、后台 checkpoint 重试耗尽内存（#7794）等 P1 可靠性问题持续推进处理。PR 侧以集中收口的修复为主，多个工具描述与实际实现不一致的问题（#7781、#7779、#7777）已关闭，中文相关支持（Cysuo 供应商、中文关键词匹配、CJK 搜索召回）成为本次更新中较明显的关注方向。

## 2. 版本发布

过去 24 小时无新 Release。

## 3. 社区热点 Issues（10 条）

1. **#6184 [OPEN] 引擎运行中途静默冻结**（评论 13，为今日讨论最多）
   用户消息被持久化但从不响应，无报错、无日志、无崩溃记录。由 v0.10.6 的可靠性跟踪条目承载，摘要显示阶段看门狗/超时/持久诊断与排队消息恢复已落地，但最初的长时间运行故障仍未关闭。
   https://github.com/codewhale-hq/Codewhale/issues/6184

2. **#7794 [OPEN] 后台 checkpoint 重试无限循环并耗尽内存**（评论 2）
   Windows 0.10.0 环境下，26 小时内产生 36,799 条 checkpoint 仍待处理的警告，最终 102416 字节内存分配失败。属于可稳定复现的资源耗尽类缺陷，对长时间运行场景影响大。
   https://github.com/codewhale-hq/Codewhale/issues/7794

3. **#7788 [OPEN] To-do 列表整轮运行停留在过期状态**（评论 2）
   长任务开始时写入的待办列表直到运行结束都不更新，模型看不到当前列表，且界面不提示该偏差。这直接影响多步任务的执行正确性。
   https://github.com/codewhale-hq/Codewhale/issues/7788

4. **#6992 [OPEN] 0.10.1 ACP 回归：sandbox_mode/ask 配置被忽略**（评论 5）
   Paseo ACP 会话被强制进入沙箱并受审批门控。摘要称姿态来源（posture source）修复已合入，但实际客户端/平台问题仍开放。
   https://github.com/codewhale-hq/Codewhale/issues/6992

5. **#7203 [OPEN] ChatGPT 浏览器登录成功后 token 校验失败**（评论 8）
   `codewhale auth chatgpt` 完成浏览器登录后仍报“签名或身份声明校验失败”，0.10.2 Windows 复现。这是账号接入链路中的关键阻塞问题。
   https://github.com/codewhale-hq/Codewhale/issues/7203

6. **#7432 [OPEN] Skills 环境索引脱离父提示词，默认值下降 10 倍，子目录不可见**（评论 5）
   作者已排除重复项（#6541、#7073、#6526 均为已关闭相关 issue），涉及 TUI、MCP、安装、核心与状态多个模块的简化议题。
   https://github.com/codewhale-hq/Codewhale/issues/7432

7. **#7790 [OPEN] 持久化已执行工具的标识与请求，供重放读取**
   `tool_call_before` 钩子可改写工具调用，但改写结果未被持久化，导致会话重放时只能推断。对可审计性和重放保真度有实际价值。
   https://github.com/codewhale-hq/Codewhale/issues/7790

8. **#7791 [OPEN] 提升 CJK 查询的 web_search 召回**
   中文/日文/韩文搜索可用但召回明显弱于英文，提议增加文字折叠（script folding）、查询变体与 CJK 感知的后端路由。
   https://github.com/codewhale-hq/Codewhale/issues/7791

9. **#7792 [CLOSED] Skills/插件建议漏匹配 c++、.net、中文关键词**
   当关键词位于句中、或首尾为非 ASCII 字母/数字/下划线时无法匹配；同日已由 PR #7793 关闭。
   https://github.com/codewhale-hq/Codewhale/issues/7792

10. **#7788 关联的 TUI 状态类问题**（与第 3 条同源的可见性缺陷）——见上，此处不重复计数，实际第 10 条建议关注 #6184 的长期跟踪状态。

> 说明：数据中过去 24 小时更新的 Issue 共 9 条，上述已覆盖全部条目（其中 #7792 为已关闭）。

## 4. 重要 PR 进展（10 条）

1. **#7761 [OPEN] feat(providers)：将 Cysuo（词元所）作为内置供应商接入**
   Cysuo 为百度 AI 云运营的模型市场，广州端点通过 OpenAI 兼容 API 提供多家供应商的文本模型。
   https://github.com/codewhale-hq/Codewhale/pull/7761

2. **#7743 [OPEN] feat(providers)：新增 Inference.net 内置描述符**
   在 config 资产中新增 `inference-net` OpenAI 兼容供应商描述符。
   https://github.com/codewhale-hq/Codewhale/pull/7743

3. **#7768 [CLOSED] 在自动压缩中保留 skill 目录并遵守列表预算**
   自动压缩可能删掉携带 `skills_context` 的历史事件，导致摘要成功后 skill 信息丢失；该 PR 修复该问题。
   https://github.com/codewhale-hq/Codewhale/pull/7768

4. **#7762 + #7789 [CLOSED] TUI：选中的回答作为可跳转消息重新加入会话，并在恢复会话时重建**
   #7762 解决回答仅在卡片置顶时可应答、回答消失的问题；#7789 补齐 resume 后的持久化重建。
   https://github.com/codewhale-hq/Codewhale/pull/7762
   https://github.com/codewhale-hq/Codewhale/pull/7789

5. **#7784 [CLOSED] feat(engine)：为 host handle 增加按 turn 绑定的取消能力**
   面向嵌入型宿主（app-server 客户端、自动化调度器），解决引擎自启动后续 turn（如空闲 sub-agent 完成唤醒）场景的取消粒度问题。
   https://github.com/codewhale-hq/Codewhale/pull/7784

6. **#7783 [CLOSED] feat(engine)：向宿主暴露 route 输出预算**
   宿主在引擎路由上发起一次性请求时，需要知道主 turn 起始的路由上限，以及 `max_tokens` 与该上限的关系。
   https://github.com/codewhale-hq/Codewhale/pull/7783

7. **#7786 [CLOSED] fix(moonshot)：按厂商路由契约门控 chat `tool_choice`**
   此前 Chat 线对所有 Moonshot 路由都发送 `tool_choice`，`strict_tool_mode` 下发送 `required`，与默认路由 `kimi-k2.7-code` 的厂商契约冲突。
   https://github.com/codewhale-hq/Codewhale/pull/7786

8. **#7767 [CLOSED] feat(config)：新增按路由的 `literal_auto` 开关**
   路由配置 `literal_auto = true` 时，`auto`/`Auto`/`AUTO` 会原样发送给供应商，而不再被解读为引擎本地哨兵值。
   https://github.com/codewhale-hq/Codewhale/pull/7767

9. **#7793 [CLOSED] fix(plugins, skill-install)：匹配首尾为非单词字符的关键词**
   修复 `c++`、`.net`、`翻译文档` 等句中关键词的边界判断问题，与 Issue #7792 对应。
   https://github.com/codewhale-hq/Codewhale/pull/7793

10. **#7781 / #7779 / #7777 [CLOSED] 修正工具描述与实现不一致**
    分别修复：终端会话指导与实际 PTY 协议矛盾；`read_media`/列表工具的强制上限（256 KiB 交付预算等）未在工具文本中披露；`edit` 拒绝文案误称“必须精确匹配”，实际存在 NFKC、排版符号等有界归一化重试。
    https://github.com/codewhale-hq/Codewhale/pull/7781
    https://github.com/codewhale-hq/Codewhale/pull/7779
    https://github.com/codewhale-hq/Codewhale/pull/7777

## 5. 功能需求趋势

- **供应商生态扩张**：Cysuo、Inference.net 等 OpenAI 兼容供应商持续接入（#7761、#7743），并伴随按路由的模型/参数控制需求（#7767）。
- **中文与 CJK 支持**：中文关键词匹配（#7792/#7793）、CJK 搜索召回（#7791）、中文供应商接入，构成明确的中文化方向。
- **嵌入与宿主集成**：app-server 启动时刷新模型目录（#7766）、按 turn 取消（#7784）、route 输出预算暴露（#7783），显示引擎正被当作可嵌入组件使用。
- **可靠性与可观测性**：静默冻结（#6184）、checkpoint 重试内存耗尽（#7794）、状态漂移可见性（#7788）指向长任务运行的稳定性需求。
- **可审计/可重放**：持久化工具调用标识与请求（#7790）。

## 6. 开发者关注点

- **“静默失败”是最强痛点**：无日志、无错误、无崩溃记录（#6184），以及列表过期却无提示（#7788），反映开发者需要更明确的运行时可观测性。
- **资源耗尽类缺陷**：Windows 平台 checkpoint 重试无限循环最终 OOM（#7794），对日常长时间使用影响直接。
- **工具文本与实现不一致**：今日集中关闭三条（#7781、#7779、#7777），说明工具描述是误导模型的高频来源，且与会话卡死直接相关。
- **认证与配置链路脆弱**：ChatGPT 登录后校验失败（#7203）、ACP 忽略 `sandbox_mode/ask`（#6992），均是接入层回归。
- **平台差异**：多条问题集中在 Windows（#7203、#7794、#7782），Windows 体验是本周期反复出现的主题。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*