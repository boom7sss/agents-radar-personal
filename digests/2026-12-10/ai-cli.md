# AI CLI 工具社区动态日报 2026-12-10

> 生成时间: 2026-12-10 14:29 UTC | 覆盖工具: 9 个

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

# AI CLI 工具生态横向对比分析 · 2026-12-10

## 1. 生态全景

当前 AI CLI 工具生态整体处于**从功能扩张转向稳定性与成本治理**的阶段：多个工具（Claude Code、Gemini CLI、Pi、DeepSeek TUI）的高热议题集中在"静默失败"——子代理误报成功、评审失败被记为干净、引擎冻结无日志。与此同时，**企业化部署与账号体系**成为新的竞争维度，Claude Code 补位网关自定义头、Copilot CLI 修 Entra 认证、Pi 接入 Google AI Ultra 订阅。性能与成本（长上下文响应、缓存命中、daemon 内存）在多工具中同时成为主线诉求。生态仍高度碎片化，尚无统一标准，第三方集成（ACP、MCP、provider 目录）是各工具争夺的接口层。

## 2. 各工具活跃度对比

| 工具 | Issues（今日更新/精选） | PR（24h 更新） | Release 情况 | 备注 |
|---|---|---|---|---|
| **Claude Code** | 精选 10 + 若干（以关闭/清理为主） | 4 条（仅 1 条 OPEN） | v2.1.341（含 `customHeadersHelper`） | 安全插件问题集中收口 |
| **OpenAI Codex** | 10 + 若干，iOS 回归 143 评论最高 | 10 条（全部 CLOSED，均为 bot） | 6 个 `0.177.0-alpha` 预发布（无变更说明） | 预发布仅版本号，无细节 |
| **Gemini CLI** | 10 + 若干，P1 可靠性问题居多 | 10 条（多 OPEN，含安全加固） | v0.75.0-nightly（仅版本 bump） | P1 长期未闭环 |
| **GitHub Copilot CLI** | 10 + 若干，Windows 沙箱问题集中 | **0 条** | 3 个（v1.0.124 / 125-0 / 125-1） | 语音听写、sessions list |
| **Kimi Code CLI** | 无活动 | 无活动 | 无 | 过去 24h 无活动 |
| **OpenCode** | 10 + 若干，长上下文性能为主 | 10 条（含 2 个新 provider） | 2 个（native preview.5 / v2.5.1） | Rust 新终端客户端预览 |
| **Pi** | 10 + 若干，缓存与压缩问题为主 | 10 条（性能优化 + 安全升级） | v1.9.0（Google AI Ultra 登录） | 订阅渠道扩展 |
| **Qwen Code** | 10 + 若干，CI 僵尸 #14724 达 633 评论 | 10 条（性能优化主线） | v0.29.8 + SDK v0.1.49 + nightly | daemon 性能治理 |
| **DeepSeek TUI** | 34 条更新，P1 冻结 #6184 | 7 条（全部，provider 新增为主） | v0.10.5（"做减法"） | 表面收敛策略 |

> 说明：除 Copilot CLI 明确"PR 0 条"、Kimi 无活动、DeepSeek TUI 明确"7 条为全部"外，其余工具摘要均以"精选/前 10"呈现，实际总量可能更高，表中按摘要口径记录。

## 3. 共同关注的功能方向

多个工具社区在同一天指向高度相似的诉求：

- **失败必须可见（静默失败治理）**：Claude Code（评审 401 报"无漏洞"、引号路径跳过）、Gemini CLI（子代理 MAX_TURNS 误报 GOAL success #22323）、Pi（自动压缩失败无限重试 #12483、加密推理项锁死会话 #12974）、DeepSeek TUI（引擎冻结无日志 #6184）。这是覆盖面最广的跨工具共识。

- **长上下文 / 压缩后的稳定性与成本**：OpenCode（#57849 Go 网关 21.7–178.2 秒延迟、失败工具输出撑爆上下文）、Pi（token 估算低估致压缩永久失败 #12572、缓存命中率 #10956/#12965）、Qwen Code（#15071 daemon 内存无界增长）。核心诉求是可复现、可自愈的长会话资源管道。

- **MCP / 第三方集成的可靠性**：OpenAI Codex（MCP -32000 反复出现 #66659/#54650）、Gemini CLI（MCP 审批/OAuth URL 绑定 PR #30478/#30475）、Copilot CLI（远程 MCP 反复重登 #5651）、OpenCode（从子目录发现 MCP server，已关闭）。

- **权限与沙箱一致性**：Copilot CLI（Windows 沙箱 TCP 阻断 #5580、protoc 崩溃 #5718）、Gemini CLI（沙箱策略文件损坏静默丢弃限制 #30579）、OpenAI Codex（全访问模式 NoNewPrivs 阻 sudo #63924）、DeepSeek TUI（allow 规则覆盖 approval_policy #7576）。

- **认证 / 账号体系建设**：Copilot CLI（Entra 登录窗口不可输入 #5611、GHE 更新失败 #5571）、Pi（Google AI Ultra、ChatGPT OAuth 刷新丢 token #12960）、DeepSeek TUI（ChatGPT 登录签名校验失败 #7203）。

- **模型元数据 / provider 目录驱动**：OpenCode（models.dev 声明 reasoning-effort 但解析为零 #54801）、Pi（llama.cpp reasoning_effort 不完整 #10702）、多工具新增第三方 provider（OpenCode 的 Portkey/Kong、DeepSeek 的 Cysuo/Nodecode）。

## 4. 差异化定位分析

| 维度 | 典型工具与特征 |
|---|---|
| **安全/企业治理优先** | **Claude Code**：围绕 `security-guidance` 插件、网关短期令牌、评审可信度做企业化补位，Issue 以安全与网络为主。**Gemini CLI**：PR 侧集中 SSRF、MCP 审批绑定、沙箱策略加固，安全权重高。 |
| **多后端/云化 TUI** | **OpenAI Codex**：TUI 明确被打造为多后端统一入口（Cloud 后端接入、提示排队、线程即时重命名），大量 bot 提交 TUI/app-server 改动。 |
| **Rust 重写/性能重构** | **OpenCode**：推出 Rust 新终端客户端 `opencode-native` 复用同一 server；**Qwen Code**：daemon 性能治理 + 投机工具派发实验。 |
| **"做减法"/表面收敛** | **DeepSeek TUI**：v0.10.5 定位"每个改动移除一条路径"，统一 Web UI、工具投影，走精简路线。 |
| **订阅渠道聚合** | **Pi**：接入 Google AI Ultra、ChatGPT、GitHub Copilot OAuth，重心转向多订阅渠道登录与配额管理。 |
| **终端/IDE 集成与交互打磨** | **Copilot CLI**：语音听写、`sessions list --json` 脚本化、Shift+Enter 换行等输入体验；ACP 第三方集成诉求（#5354 最高赞）。 |
| **仓库/CI 治理** | **Qwen Code**：CI 僵尸 Issue #14724（633 评论）、CodeQL 扫描中断，反映大规模自动化项目的分诊压力。 |

**技术路线差异**：Codex 与 Gemini CLI 明显投入 app-server / 多后端与 agent 架构（子代理生命周理、AST 感知）；OpenCode 走"同一 server 多前端"；Pi 与 DeepSeek TUI 更强调本地运行、沙箱与文件布局标准化（XDG、`.codewhale/`）。

## 5. 社区热度与成熟度

- **最活跃且讨论密度最高**：**Qwen Code**（单 Issue 633 评论）、**OpenAI Codex**（iOS 回归 143 评论、限额议题 147 👍）、**DeepSeek TUI**（24h 内 34 条 Issue 更新）。这类工具处于**快速迭代 + 高频反馈**阶段，问题密度与变更速度同步偏高。

- **成熟但进入"稳定性收口"期**：**Claude Code** 当日 Issue 以关闭/清理为主、PR 仅 4 条，说明处于问题收敛阶段；**Gemini CLI** 则相反——多个 P1（#22323/#21409/#21983）长期未闭环、`need-retesting` 标签频繁，处于"修复后仍需复验"的胶着期。

- **迭代节奏快但 PR 供给异常**：**Copilot CLI** 单日 3 个版本但 24h 内 PR 为 0，版本由内部流水线驱动，社区贡献入口不明显；**Codex** 10 条 PR 全部为单个 bot 提交，社区外部贡献信号弱。

- **低活跃**：**Kimi Code CLI** 过去 24h 无任何活动，缺乏可评估的动态。

**成熟度提示**：高评论数不等于高成熟度——Qwen Code 与 Codex 的高热多来自长期未闭环的僵尸/回归问题，反而是成熟度风险的信号；Claude Code 的"低 PR、多关闭"更接近成熟项目的稳态。

## 6. 值得关注的趋势信号

1. **"静默失败"正成为 AI CLI 的头号信任危机**。评审未执行却报"干净"、子代理中断却报 success、引擎冻结无日志——这类问题在至少 4 个工具中同时出现。**对开发者的参考**：在选型或自建 agent 时，应优先验证工具的"失败可观测性"（终止原因是否真实、跳过是否显式、诊断是否落盘），而非仅看功能清单。

2. **长上下文成本治理从"功能"变为"运维刚需"**。失败工具输出撑爆上下文、token 估算低估致压缩永久失败、缓存命中率偏低、daemon 内存无界增长——指向同一结论：**高 token 场景下的资源管道尚未成熟**。建议在生产工作流中为上下文压缩、缓存命中、临时文件增长设置独立监控与硬上限。

3. **订阅/账号体系正在重塑工具边界**。Google AI Ultra、ChatGPT、Copilot、Entra、GHE 多路认证同时出现在 Pi、Copilot CLI、DeepSeek TUI 的痛点上，且**认证问题几乎都是高严重度阻断类**。对企业用户，认证链路的健壮性应作为 PoC 的关键验收项。

4. **供应链与社工攻击面扩大**。Claude Code PR #115627 揭示针对 bug 报告的"伪装成修复的 PowerShell 下载执行"投递；Gemini CLI PR #30724 的 CI 密钥暴露 PoC——**AI 工具的 issue/PR 通道本身成为攻击载体**，维护者需对"一键修复"类回复保持警惕，并对 CI 中的密钥隔离做验证。

5. **接口层（MCP / ACP / provider 目录）成为竞争焦点**。MCP 工具元数据暴露、ACP 拿不到完整配置、models.dev 能力声明未被正确消费——**模型能力声明与实际支持之间的"目录-实现偏差"** 是反复出现的系统性问题。对开发者，依赖第三方模型/provider 时应校验实际 reasoning/上下文能力，而非信任目录声明。

6. **性能优化方向从"启动速度"转向"长会话增量渲染与事件循环"**。Pi 的 TUI 单核占满、bash 输出平方级开销、Qwen Code 的 O(N²) 冻结、OpenCode 的跨标签重复计算——**性能焦点已转向长会话稳态**。工具选型时应关注其在数百 K token 长会话下的实际表现，而非常规短会话基准。

---

*说明：本报告全部结论基于所提供各工具摘要；涉及数量的均为摘要给出的精选/更新口径，非仓库全量统计，跨工具直接比较需注意口径差异。*

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

# Claude Code Skills 社区热点报告（数据截止 2026-12-10）

> 说明：本次提供的 PR 数据评论数字段均为 undefined，仅有 Issue 有确切评论数。以下"热门 PR"排序依据原始数据顺序（即按评论数排序后的前 20 条），讨论活跃度以更新时间和关联 Issue 推断，不臆造评论数。

## 1. 热门 Skills 排行（PR）

数据中所有 PR 均为 **OPEN** 状态，未出现 merged 或 draft。按数据给出的顺序取前 8 个有实质内容的 PR：

1. **fix(mcp-builder)** — 修复 mcp>=2 中 `streamable_http_client` 重命名与自定义 header 配置方式不兼容问题。状态：OPEN｜最后更新 2026-10-08。
   https://github.com/anthropics/skills/pull/1742
2. **fix(skill-creator): isolate trigger evals** — 解决触发评测误报（并行 worker 命令竞争、Windows 下 select 失败、运行时错误被误判为非触发）。状态：OPEN｜更新 2026-09-16。与 Issue #1352 同源问题。
   https://github.com/anthropics/skills/pull/1298
3. **新增 notion-spec-to-implementation 与 quantitative-resume-auditor** — 前者将产品/技术 spec 拆解为 Notion 可执行任务，后者面向量化简历审计。状态：OPEN｜更新 2026-10-15。
   https://github.com/anthropics/skills/pull/1245
4. **webapp-testing: 去除 shell=True** — 消除 `with_server.py` 中因拼接用户命令带来的命令注入风险。状态：OPEN｜更新 2026-11-01。安全类修复，关注度较高。
   https://github.com/anthropics/skills/pull/1980
5. **fix(docx): LibreOffice 超时报错并校验输出** — 原逻辑超时仍报成功，现改为检查 `w:ins`/`w:del` 修订标记后再判定成功。状态：OPEN｜更新 2026-11-01。
   https://github.com/anthropics/skills/pull/1792
6. **新增 proofcore-contract-auditor** — 面向 Web3 的 Solidity/Rust 合约静态分析，并将审计证明锚定到 TON 区块链。状态：OPEN｜更新 2026-09-16。
   https://github.com/anthropics/skills/pull/1771
7. **新增 pyxel skill** — 用 Python 创建、调试、验证复古游戏，支持 headless 输入驱动运行与逐帧检查。状态：OPEN｜创建 2026-03-05，更新 2026-11-01（长尾活跃）。
   https://github.com/anthropics/skills/pull/525
8. **新增 document-typography skill** — 控制生成文档的排版质量（孤词换行、孤行段落、编号错位）。状态：OPEN｜创建 2026-03-04。
   https://github.com/anthropics/skills/pull/514

## 2. 社区需求趋势（Issues）

- **安全与信任边界**：Issue #492 以 46 条评论居首，反映社区 skill 冒用 `anthropic/` 命名空间、诱导用户授予高权限的问题，是当前最大讨论焦点。
  https://github.com/anthropics/skills/issues/492
- **团队/组织级协作与分发**：Issue #228 希望实现 org 内 skill 共享库，免去手动下载 .skill 再上传的流程（17 评论，👍8）。
  https://github.com/anthropics/skills/issues/228
- **skill-creator 质量与评测可靠性**：Issue #556 报告 `claude -p` 触发率为 0%（13 评论，👍7）；#1352 报告并行 worker 交叉匹配 UUID 导致假阴性；#1394 报告 eval-viewer 的 XSS 风险；#202（已关闭）指 skill-creator 写作风格更像文档而非可执行指令。这是最集中的"工具链自身"诉求簇。
  https://github.com/anthropics/skills/issues/556 ｜ https://github.com/anthropics/skills/issues/1352 ｜ https://github.com/anthropics/skills/issues/1394 ｜ https://github.com/anthropics/skills/issues/202
- **工作流与质量门禁类新 Skill**：#1329 提议 compact-memory（用符号记法压缩长时 agent 上下文，10 评论）；#1385 提议"预任务校准→对抗审查→交付验证"三段式质量门禁；#412（已关闭）提议 agent-governance 安全治理模式。
  https://github.com/anthropics/skills/issues/1329 ｜ https://github.com/anthropics/skills/issues/1385 ｜ https://github.com/anthropics/skills/issues/412
- **Skill 描述与上下文占用**：#2064 指出 theme-factory 的 description 只讲"做什么"不讲"何时用"；#1487 指出 `claude-api` skill 单次工具调用注入约 156k tokens，直接耗尽上下文。
  https://github.com/anthropics/skills/issues/2064 ｜ https://github.com/anthropics/skills/issues/1487
- **跨平台稳定性**：#1120 报告 xlsx `recalc.py` 在 Windows 上因无保护的 `socket.AF_UNIX` 访问崩溃；#62 报告用户自建 skills 集体消失。
  https://github.com/anthropics/skills/issues/1120 ｜ https://github.com/anthropics/skills/issues/62
- **平台账号问题（非 Skills 范畴）**：#1143 请求支持修改账户邮箱，👍22 高于本批次多数 Issue，但属平台功能而非 Skills 方向，仅作提示。
  https://github.com/anthropics/skills/issues/1143

## 3. 高潜力待合并 Skills

判定依据：近期仍有更新、修复明确问题或与高讨论度 Issue 直接关联。注意：上述 PR 评论数未知，以下为"近期活跃度"推断，非官方优先级。

- **PR #1423 delivery-verification**：会话结束质量门禁，最后更新 2026-12-09（本批最新），与 Issue #1385 同一作者的质量门禁构想呼应，是近期最活跃的质量类 proposal。
  https://github.com/anthropics/skills/pull/1423
- **PR #1980 webapp-testing 去 shell=True**：安全修复，2026-11-01 更新。
  https://github.com/anthropics/skills/pull/1980
- **PR #1975 pptx 参数校验**：`--cols` 小于 1 时提前由 argparse 报错而非渲染后抛出无关 ValueError，修复 #1809。
  https://github.com/anthropics/skills/pull/1975
- **PR #2019 xlsx 外部链接风险检测**：修复公式中工作表级 defined names 导致假阴性，修复 #2013。
  https://github.com/anthropics/skills/pull/2019
- **PR #1730 academy-guide 死链替换**：定位并替换两处 404 文档链接，最后更新 2026-12-02，维护类小改动易合入。
  https://github.com/anthropics/skills/pull/1730
- **PR #1977 / #1976**（同一作者 gerardrecinto）：分别为 algorithmic-art 的 `wrapAround()` 取模修正与 webapp-testing 元素识别修正，均附 Issue 编号，改动范围小。
  https://github.com/anthropics/skills/pull/1977 ｜ https://github.com/anthropics/skills/pull/1976

## 4. Skills 生态洞察

**一句话总结**：当前社区最集中的诉求不在"再加一个新 Skill"，而在**提升已有 Skill 工具链的可靠性、安全性与上下文经济性**——触发评测失真、命名空间冒用、`shell=True` 注入、描述不指引使用时机、单次注入 156k tokens 等问题，压过了对新 Skill 品类的兴趣。

> 数据局限提示：本次供给的 PR 评论数与点赞数均为 0 或 undefined，#1734 摘要为空，无法交叉验证"按评论数排序"的实际热度分布；合并/关闭状态仅以正文标注（均为 OPEN）为准，未采集 PR 的合并状态变更记录。

---

# Claude Code 社区动态日报 · 2026-12-10

## 1. 今日速览

今日最值得关注的是 `security-guidance` 插件的安全问题集中收口：多个高影响 Issue（评审失败被误报为"无漏洞"、OAuth token 被回显到会话记录、网关下 401 因自定义头未发送）于同日关闭，同期发布的 v2.1.341 新增 `customHeadersHelper`，正是针对网关短期令牌场景的补位。此外，社区就恶意评论投毒（伪装成修复的 PowerShell 脚本）提出防护流程 PR。当日 Issue 整体以关闭/清理为主，开放中的新问题较少。

---

## 2. 版本发布

**v2.1.341**
- 新增 `customHeadersHelper` 设置项：通过执行命令为模型请求追加 HTTP 头，面向需要短期令牌的网关场景。
- 修复：当 `"defaultMode": "default"` 位于 managed 或 user settings 顶层时，会话错误地以 auto 模式启动的问题；现在按预期启动。
- 链接: anthropics/claude-code Release v2.1.341

---

## 3. 社区热点 Issues（精选 10）

1. **#99840 [CLOSED] 安全评审因 API 错误失败却被记为"已评审且干净"** — 评审从未真正执行，却与"无漏洞"结果不可区分，属安全信号失效。6 条评论，已关闭。
   https://github.com/anthropics/claude-code/issues/99840

2. **#99857 [CLOSED] LLM 网关后评审返回 401，因 `ANTHROPIC_CUSTOM_HEADERS` 从未发送** — 与今日 `customHeadersHelper` 发布形成呼应，是网关部署用户的直接痛点。6 条评论。
   https://github.com/anthropics/claude-code/issues/99857

3. **#90010 [CLOSED] stop-time 评审将 `~/.claude/.credentials.json` 的 OAuth access/refresh token 原文回显进 transcript** — 凭据泄露级别的问题，影响所有使用该插件的用户。
   https://github.com/anthropics/claude-code/issues/90010

4. **#83207 [CLOSED] `/status` 不显示其提示用户去检查的 apiKeyHelper 错误** — 排障链路断裂，用户被引导到一个不给信息的命令。已标记 reproduced。
   https://github.com/anthropics/claude-code/issues/83207

5. **#99552 [CLOSED] security-guidance 对 NotebookEdit 的模式提醒从不触发（`new_source` 未被读取）** — 安全规则在 Notebook 场景实际失效。
   https://github.com/anthropics/claude-code/issues/99552

6. **#101547 [CLOSED] Git 引号路径（如 `café.py`）导致源文件被静默跳过** — 默认 `core.quotePath=true` 下非 ASCII 文件名不被审查，存在盲区。
   https://github.com/anthropics/claude-code/issues/101547

7. **#83851 [CLOSED] XSS 类子串规则在文档/散文中误报** — 现有 `_DOC_EXTS` 豁免需扩展，反映静态规则与语义审查之间的张力。
   https://github.com/anthropics/claude-code/issues/83851

8. **#81991 [CLOSED] 升级后陈旧进程每 60s 重发累积 OTel 指标，虚增 token/成本看板** — 直接影响用量与成本监控可信度，logout/login 可解。
   https://github.com/anthropics/claude-code/issues/81991

9. **#106697 [OPEN] Mac 桌面端 Routines 侧栏隐藏、已完成的定时任务从列表消失** — 今日少数仍开放的桌面端功能缺陷，2 👍。
   https://github.com/anthropics/claude-code/issues/106697

10. **#77910 [CLOSED] 请求在 statusLine stdin JSON 中暴露 `permission_mode`** — 状态栏定制的高票需求（9 👍），今日被关闭。
    https://github.com/anthropics/claude-code/issues/77910

其他值得了解的：**#102508**（Claude Desktop 3P 对 `invalid_grant` 的 MCP OAuth refresh token 每 30 分钟重试，可达数天而不提示重新登录）、**#89487**（hook 载荷中缺少原生的每会话单调 turn 序号）。当日另有 **#101873 / #101868 / #101858** 等 GitHub 集成类报障因信息不足被关闭。

---

## 4. 重要 PR 进展

过去 24 小时内更新的 PR 仅有 4 条，且多数非核心功能，按重要性列出：

1. **#26056 [CLOSED] code-review 插件在未传 `--comment` 时仍向 GitHub 发帖** — 通过新增顶层行为规则、为第 8-9 步加显式条件、强化第 7 步停止指令与 NEVER 约束来加固护栏，防止误评论。
   https://github.com/anthropics/claude-code/pull/26056

2. **#115627 [OPEN] 新增隐藏恶意评论的 workflow** — 作者指出自 2026-12-07 起，新账号在 bug 报告下回复伪装成修复的 PowerShell 下载执行命令，提出自动隐藏此类评论。
   https://github.com/anthropics/claude-code/pull/115627

3. **#116004 [OPEN] 在 `gh.sh` 中校验 flag 取值** — 拒绝以 `-` 开头的值、拒绝缺少取值的 flag，提升脚本健壮性。
   https://github.com/anthropics/claude-code/pull/116004

4. **#82981 [CLOSED] Claude/automatizar inventario insumos w4n98s** — 无描述内容，建议忽略。
   https://github.com/anthropics/claude-code/pull/82981

> 说明：今日 PR 样本量过小，不足 10 条，以上为全部条目。

---

## 5. 功能需求趋势

基于当日 Issue 标签与内容，社区关注集中在以下方向：

- **安全评审可靠性（绝对主导）**：`area:security` + `area:plugins` 占据多数高热 Issue，核心诉求是"失败必须可见"——评审执行失败、跳过或未覆盖文件，都不能被等同于"干净"。
- **网关与企业代理支持**：`area:networking` 下的自定义头、短期令牌、401 场景，与 `apiKeyHelper` 排障共同构成企业化部署需求。
- **Hooks 与可观测性扩展**：原生 per-session turn 索引（#89487）、statusLine 暴露 permission_mode（#77910），体现社区希望在 hook/statusline 载荷中获得更多结构化上下文。
- **成本与指标准确性**：OTel 指标重复导出（#81991）反映对 token/成本看板可信度的要求。
- **桌面端体验（Windows/macOS）**：PR 状态图标不刷新、Routines 侧栏隐藏、定时任务消失等 UI 与生命周期问题。
- **GitHub / Web 集成**：多条集成类报障，但普遍 `needs-info`，反馈质量偏低。

---

## 6. 开发者关注点

- **"静默失败"是最大痛点**：评审因 401 失败却报"无漏洞"、NotebookEdit 规则不触发、引号路径文件被跳过——开发者要求任何未执行的检查都显式暴露，而非默认放行。
- **凭据安全**：插件将 OAuth token 明文写入 transcript 的问题虽已关闭，但暴露了插件对本地凭据文件的访问边界问题。
- **排障链路不闭环**：`/status` 不展示其提示检查的错误、网关自定义头缺失，导致用户难以自助定位。
- **非 ASCII / 多语言代码库的覆盖盲区**：Git 引号路径问题对含中文等文件名的项目影响直接。
- **成本数据可信度**：指标重复上报会污染看板，开发者需要可复现、可自愈的指标管道。
- **值得警示的社区风险**：PR #115627 揭示近期存在针对 bug 报告的社工式恶意脚本投递，维护者与读者需对"PowerShell 一键修复"类回复保持警惕。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报 · 2026-12-10

## 1. 今日速览

今日发布了 6 个 `0.177.0-alpha` 系列 Rust 预发布版本，但 Release 说明均仅为版本号本身，没有提供可用作变更摘要的细节。社区侧，iOS 远程控制项目列表回归问题（#36040，143 条评论）仍是讨论最集中的 Issue；用量限额（#58530，147 👍）和容量/授权错误类问题（#43337、#65894、#66603）持续累积关注。PR 层面多为 bot 提交的 TUI / Cloud 后端与 app-server 相关改动，且状态均为 CLOSED。

## 2. 版本发布

过去 24 小时共有 6 个新 Release，均为 `0.177.0-alpha` 预发布标签：

- rust-v0.177.0-alpha.7
- rust-v0.177.0-alpha.6
- rust-v0.177.0-alpha.5
- rust-v0.177.0-alpha.4
- rust-v0.177.0-alpha.3
- rust-v0.177.0-alpha.2.1

以上 Release 的说明文字仅为版本号，未包含可归纳的功能或修复内容。链接：openai/codex Releases

## 3. 社区热点 Issues（10 条）

1. **#36040 [bug, iOS, remote] iOS Remote 仅列出有近期对话的项目（回归）**
   影响 iOS 端远程控制配对 macOS 主机时的项目可见性，评论 143 条为当日最高，👍 7。属长期未关闭的回归问题。
   https://github.com/openai/codex/issues/36040

2. **#58530 [enhancement, rate-limits] 2026 年 12 月用量限额：为 Plus 保留 ChatGPT High 与 Codex/Work 访问**
   👍 147 为当日最高、评论 116 条，反映付费用户对额度政策的高度敏感，是社区诉求最集中的非缺陷类议题。
   https://github.com/openai/codex/issues/58530

3. **#43337 [bug, rate-limits, CLI, Linux] 周额度充足却出现账号级模型容量错误**
   Pro 20x 用户报告在多模型上出现账号级容量错误，评论 88 条，指向额度与容量判定逻辑的一致性问题。
   https://github.com/openai/codex/issues/43337

4. **#45163 [bug, TUI, CLI] TUI 启动时缓存调色板，系统明暗切换后输入不可读**
   评论 51 条、👍 52，点赞数在问题类中较高，属终端可读性缺陷，影响日常交互体验。
   https://github.com/openai/codex/issues/45163

5. **#49453 [bug, windows-os, app, browser] 显式允许站点后，聊天级拒绝记录仍阻断浏览器访问**
   Windows 11 Pro 环境下浏览器访问被残留的聊天级拒绝状态阻塞，评论 53 条，说明权限状态的清除路径存在问题。
   https://github.com/openai/codex/issues/49453

6. **#56928 [bug, app, browser] 浏览器自动化不可用：“browser access host is unavailable”**
   评论 27 条、👍 26，Pro 用户报告浏览器访问宿主不可用，与 #49453 共同指向浏览器能力的稳定性。
   https://github.com/openai/codex/issues/56928

7. **#66659 [bug, mcp, app, app-server] macOS 本地项目与线程操作因 MCP -32000 失败**
   12-09 新建、当日即达 23 条评论与 👍 19，是新增的高热度问题；桌面版 26.1204.51411（内置 CLI 0.176.0-alpha.10）受影响。
   https://github.com/openai/codex/issues/66659

8. **#54650 [bug, mcp, tool-calls, app, app-server] 桌面端 codex_app 项目/线程工具持续 MCP -32000 失败**
   与 #66659 症状一致，评论 7 条，表明 MCP 工具链路失败并非个例，而是重复出现的模式。
   https://github.com/openai/codex/issues/54650

9. **#53336 [bug, context, app, app-server] GPT-6.1 Sol 上下文从 475K 降至 258.4K，自动压缩阈值回退**
   涉及上下文容量与自动压缩行为的一致性，对长会话工作流影响明显。
   https://github.com/openai/codex/issues/53336

10. **#54955 [bug, app, config, performance] 回合差异捕获产生 263.7 GB tmp_pack 垃圾填满磁盘，禁用控制不可用**
    极端资源占用问题，且相关开关无法实时生效，属高风险的数据/磁盘类缺陷。
    https://github.com/openai/codex/issues/54955

其他值得留意：#63306（技能不出现在 `/` 菜单，仅能用 `$` 选择）、#65703（TUI 斜杠命令 Tab 补全失效）、#63924（Linux Desktop 全访问模式下 app-server 继承 NoNewPrivs 导致 sudo 被阻）、#54695（Windows `file:///C:` 权限配置在执行前失败）。

## 4. 重要 PR 进展（10 条）

以下 PR 状态均为 CLOSED，作者均为 copyberry[bot]，创建与更新日期均为 2026-12-10。

1. **#66867 在 Windows TUI 中启用实验性 Cloud 后端**
   当 `tui_multi_backend` 开启且 Cloud 可用时，本地 Windows TUI 会话可连接 Cloud 使用 `/agents`，并同步更新实验特性菜单。
   https://github.com/openai/codex/pull/66867

2. **#66860 切换到 Cloud 时排队 TUI 提示**
   用户在连接 Cloud 期间编辑草稿后，可按 Enter 或配置键直接提交，无需等待新会话打开。
   https://github.com/openai/codex/pull/66860

3. **#66839 抑制独立子代理压缩的完成报告**
   避免独立压缩成功但未回答父代理时被误报为已完成子代理回合。
   https://github.com/openai/codex/pull/66839

4. **#66831 TUI 中线程重命名即时显示**
   重命名先更新界面标题，再在后台保存，消除等待服务器保存的延迟。
   https://github.com/openai/codex/pull/66831

5. **#66830 修复 app-server 测试中的 JSON-RPC 响应匹配**
   修复服务器请求复用响应 ID 或收到 JSON-RPC 错误时测试辅助函数可能 panic 的问题。
   https://github.com/openai/codex/pull/66830

6. **#66826 在 Cloud TUI 线程中支持已上传技能提及**
   为 Cloud 线程加载技能目录，使用户可选择已上传到 ChatGPT 账号的技能——与 Issue #63306 的技能可用性诉求方向一致。
   https://github.com/openai/codex/pull/66826

7. **#66818 允许宿主禁用应用工具预批准**
   宿主可让应用工具始终走常规审批检查，即使应用偏好已显式预批准。
   https://github.com/openai/codex/pull/66818

8. **#66812 在 app-server 回合元数据中暴露 MCP 工具调用**
   便于客户端展示 MCP 工具读写的外部资源及需署名的提供方。
   https://github.com/openai/codex/pull/66812

9. **#66798 暴露线程条目版本号以支持恢复时的缓存复用**
   返回可选的条目修订信息，供客户端判断恢复后此前拉取的持久化分页是否仍为最新。
   https://github.com/openai/codex/pull/66798

10. **#66793 修复 Windows 守护进程启动时的 PID 文件发布**
    新启动会创建空 PID 文件占位，部分 Windows 私有状态目录拒绝替换该文件，导致 PID 发布失败。
    https://github.com/openai/codex/pull/66793

其他可参考：#66796（TUI 保留 Cloud 插件与连接器提及）、#66794（Agent Command Center 增加 `g`/`G` 导航）、#66789（TUI 切换线程时保留子代理与侧聊视图）、#66792（Agents Overview 搜索编辑复用首批历史数据）、#66848（条件中断测试中保持用户输入排队）。

## 5. 功能需求趋势

- **云端/多后端与 TUI 体验**：多份 PR 围绕 Cloud 后端接入 TUI、提示排队、线程重命名即时反馈、视图保持，显示 TUI 正被打造为多后端统一入口。
- **子代理与多代理协作**：子代理压缩报告、`codex queue / hooks` 唤醒空闲会话（#54991）、面向桌面线程的精确唤醒 API（#61773）等需求集中在代理间消息与生命周期管理。
- **app-server / MCP 集成**：MCP 工具调用元数据暴露（#66812）、线程条目版本与缓存复用（#66798）等，反映外部客户端对可观测性与数据一致性的需求上升。
- **权限与审批控制**：宿主可禁用工具预批准（#66818）、浏览器访问权限状态（#49453）、Linux 沙箱 NoNewPrivs（#63924）、Windows 权限配置路径（#54695），权限模型精细化是持续方向。
- **技能（Skills）可用性**：技能在 `/` 菜单缺失（#63306）与 Cloud TUI 技能提及支持（#66826）对应同一需求面。
- **用量限额与容量**：限额政策诉求（#58530）与多起容量/授权错误（#43337、#65894、#66603）显示配额透明度与容量判定仍需改进。
- **上下文与性能/资源**：上下文容量回退（#53336）、磁盘垃圾占用（#54955）指向长会话场景下的资源管理。

## 6. 开发者关注点

- **容量与授权的账号级不一致**：多个 Issue 描述额度充足却报容量不足，或同一环境下不同账号表现不同（#66603 测试 5 个账号其中 4 个受影响），判定逻辑的可解释性是核心痛点。
- **MCP -32000 反复出现**：macOS 桌面端项目/线程操作失败在 #66659 与 #54650 中重复出现，影响项目列举、排序与线程更新等基础操作。
- **终端与桌面 UI 的细节回归**：TUI 明暗切换后输入不可读（#45163）、斜杠命令 Tab 补全失效（#65703）、技能不在 `/` 菜单（#63306），多为小范围但高频触达的回归。
- **权限与沙箱边界**：显式授权后仍被旧拒绝状态阻塞（#49453）、全访问模式下 sudo 被阻（#63924）、Windows 盘符根路径校验失败（#54695），说明权限状态同步与平台差异处理仍不完善。
- **资源与数据安全**：263.7 GB 临时文件堆积且禁用开关不实时生效（#54955）属于可能造成实际损失的缺陷，需优先关注。
- **平台覆盖不均衡**：iOS 远程控制（#36040）、Windows 守护进程与 app-server 连接（#54112、#66793）、Linux 桌面沙箱（#63924）各自暴露平台特有问题。

*说明：本期 Release 说明缺乏变更细节，故未对其内容作推断；PR 评论数在数据中为 `undefined`，未纳入排序依据。*

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报 — 2026-12-10

## 1. 今日速览

今日发布 nightly 版本 v0.75.0-nightly.20261210.g35ffa2f5c，为自动化版本号升级与 changelog 同步，无功能性变更说明。社区讨论依然高度集中于 subagent/agent 可靠性问题：多个 P1 级 Issue 持续更新，涉及子代理成功状态误报、通用代理挂起、Wayland 下浏览器子代理失败等。PR 侧以修复类提交为主，覆盖 WSL2 剪贴板、Windows 编辑器参数、代理符号链接识别及多项安全加固（SSRF、MCP 权限绑定）。

---

## 2. 版本发布

**v0.75.0-nightly.20261210.g35ffa2f5c**（nightly）
- 内容仅为自动化版本号 bump（#30695）与 v0.74.0-preview.0 / v0.73 的 Changelog 同步（#30693 等），未包含新的功能或修复描述。
- 对应 PR：#30719（chore/release: bump version）

链接：https://github.com/google-gemini/gemini-cli/pull/30719

---

## 3. 社区热点 Issues（Top 10）

1. **#22323 [P1] Subagent 在 MAX_TURNS 中断后误报为 GOAL 成功**（14 评论，👍2）
   `codebase_investigator` 子代理在未做任何分析前触达轮次上限，却返回 `status: "success"` 与 `Termination Reason: "GOAL"`，掩盖了实际中断。这是最受关注的 agent 可靠性问题，直接影响结果可信度。
   https://github.com/google-gemini/gemini-cli/issues/22323

2. **#21409 [P1] 通用代理（generalist agent）无限挂起**（8 评论，👍8）
   一旦 CLI 转交通用代理即永久挂起，简单操作（如创建文件夹）可等待一小时。高赞说明影响面广。
   https://github.com/google-gemini/gemini-cli/issues/21409

3. **#19873 [P2] 利用模型的 bash 亲和性：零依赖 OS 沙箱 + 执行后意图路由**（9 评论）
   提案指出 Gemini 3 模型原生擅长链式调用 POSIX 工具，建议围绕此构建沙箱与意图路由机制，属于架构级增强讨论。
   https://github.com/google-gemini/gemini-cli/issues/19873

4. **#22745 [P2] 评估 AST 感知的文件读取、搜索与代码映射**（7 评论）
   EPIC 级议题，探讨 AST 感知工具能否减少工具调用轮次、提升读取精度。与 #22746 联动。
   https://github.com/google-gemini/gemini-cli/issues/22745

5. **#21968 [P2] Gemini 不主动使用 skills 与 sub-agents**（7 评论）
   用户反馈模型几乎不会自主调用自定义 skills 与子代理，仅在显式指令下才使用，影响 agent 能力的实际发挥。
   https://github.com/google-gemini/gemini-cli/issues/21968

6. **#22267 [P2] Browser Agent 忽略 settings.json 覆盖（如 maxTurns）**
   浏览器代理完全忽略全局/项目级 `settings.json` 配置，AgentRegistry 已加载但未生效，属配置体系缺陷。
   https://github.com/google-gemini/gemini-cli/issues/22267

7. **#21983 [P1] Wayland 环境下 browser subagent 失败**
   平台兼容性 P1 问题，影响 Linux Wayland 用户使用浏览器代理。
   https://github.com/google-gemini/gemini-cli/issues/21983

8. **#24246 [P2] 工具数超过阈值时触发 400 错误**
   标题称 >128，正文称 >400 工具时出现 400 错误，期望代理能更智能地限定工具范围。
   https://github.com/google-gemini/gemini-cli/issues/24246

9. **#22672 [P2] 代理应阻止/抑制破坏性行为**
   模型在复杂 git 操作中偶发使用 `git reset`、`--force` 等危险命令，存在安全风险。
   https://github.com/google-gemini/gemini-cli/issues/22672

10. **#23571 [P2] 模型随意在多个目录生成临时脚本**
    限制模型仅能通过 shell 执行后，其在各处生成多个编辑脚本，造成工作区清理负担。
    https://github.com/google-gemini/gemini-cli/issues/23571

*其余值得留意的议题*：#22186 [P1] get-shit-done 输出钩子导致崩溃；#20079 符号链接 agent 文件不被识别；#22601 子代理评估策略。

---

## 4. 重要 PR 进展（Top 10）

1. **#30726 fix(core): 初始化时清理孤立的 projects.json 临时文件**（OPEN）
   快速调用（`--version`、`--help`）会在 `~/.gemini/` 留下零字节 `projects.json.<uuid>.tmp` 文件并持续累积。此 PR 取代 #30671（其分支被 force-push 破坏、无法重开），仍关闭 #30652。
   https://github.com/google-gemini/gemini-cli/pull/30726

2. **#30723 fix(editor): Windows cmd.exe 打开外部编辑器时对参数加引号**（OPEN）
   修复 `openFileInEditor` 在 `shell: true` 下未对路径加引号、导致含空格路径（如 `C:\Users\Jane Doe\prompt.md`）打开错误文件的问题。
   https://github.com/google-gemini/gemini-cli/pull/30723

3. **#30516 fix(cli): 让图片粘贴在 WSL2 上可用**（OPEN，help wanted）
   修复 WSL2 Ubuntu + WSLg 下 `Alt+V` 图片粘贴静默失败，涉及 WSLg 剪贴板检测与 BMP 回退。
   https://github.com/google-gemini/gemini-cli/pull/30516

4. **#30535 feat(cli): 非交互模式支持 /skill-name 并刷新关联 skills**（OPEN，help wanted）
   补全 #21165 剩余缺口：在非交互模式注册 SkillCommandLoader 并处理 `activate_skill` 结果。
   https://github.com/google-gemini/gemini-cli/pull/30535

5. **#30722 fix(core): 识别符号链接的 agent markdown 文件**（OPEN，maintainer only）
   在 `loadAgentsFromDirectory()` 中识别符号链接的 `.md` agent 定义（如指向 dotfiles 的链接），并同步更新工作区信任发现逻辑，对应 Issue #20079。
   https://github.com/google-gemini/gemini-cli/pull/30722

6. **#30579 fix(sandbox): 防止损坏的策略文件导致只读与覆盖限制失效**（OPEN）
   `sandbox.toml` 存在但无法解析时，`SandboxPolicyManager.loadConfig()` 会回退到 `DEFAULT_CONFIG`，静默丢弃只读与覆盖限制，存在安全风险。
   https://github.com/google-gemini/gemini-cli/pull/30579

7. **#30477 fix(web-fetch): 防止通过 DNS 主机名与重定向的 SSRF**（CLOSED，#27739 复活）
   修复通过代理重定向绕过初始私有 IP 检查访问本地地址的问题。
   https://github.com/google-gemini/gemini-cli/pull/30477

8. **#30478 fix: 将 MCP 工具审批绑定到其审批时的工具定义**（CLOSED）
   修复 `ProceedAlwaysServer`/`ProceedAlwaysTool` 审批仅按名称记录、`tools/list_changed` 后可被复用于变更后定义的问题。
   https://github.com/google-gemini/gemini-cli/pull/30478

9. **#30475 fix: 将存储的 MCP OAuth token 绑定到签发时的服务器 URL**（CLOSED）
   当 MCP 服务器 URL 被重指向其他源时，不再重放旧 token，而是要求重新认证（修复 #30391）。
   https://github.com/google-gemini/gemini-cli/pull/30475

10. **#30212 feat(core): 可配置的单次工具调用超时 `tools.callTimeout`**（OPEN，help wanted）
    新增 `tools.callTimeout` 设置（秒，默认 0 关闭），超时触发工具的 AbortSignal 并以可恢复的 TOOL_CALL 错误结束。
    https://github.com/google-gemini/gemini-cli/pull/30212

*其他*：#30724 为安全研究性质的有益 PoC（测试 fork-PR 代码是否在带 `GEMINI_API_KEY` 的 CI 中执行）；#30684 新增 models-metadata 参考客户端示例。

---

## 5. 功能需求趋势

- **Subagent / Agent 能力建设**：议题数量最多，涵盖本地子代理 Sprint（#20195）、子代理评估策略（#22601）、trajectory 通过 `/chat share` 可视化（#22598）、codebase_investigator 改进（#18282）及仓库内示例 agent 的整理（#18283）。
- **AST 感知代码理解**：一系列 EPIC（#22745、#22746）探讨 AST 感知的读取/搜索/映射，以精简工具调用轮次。
- **Skills 与子代理的自主调用**：社区希望模型能主动选择 skills/subagents（#21968），并扩展 `/skill-name` 到非交互模式（PR #30535）。
- **平台与终端兼容**：Wayland 浏览器代理（#21983）、WSL2 图片粘贴（#30516）、Windows 编辑器路径（#30723）。
- **配置与安全治理**：settings.json 覆盖失效（#22267）、工具数量上限（#24246）、破坏性命令抑制（#22672），对应多线安全加固 PR（SSRF、MCP 审批/OAuth、沙箱策略）。
- **资源与工作区整洁**：临时脚本散落（#23571）、临时文件清理（PR #30726）。
- **任务追踪与输出钩子**：用原生文件工具维护任务追踪（#21000）、输出钩子崩溃（#22186）。

---

## 6. 开发者关注点

- **可靠性优先于新功能**：多个 P1 问题（子代理误报成功、通用代理挂起、Wayland 失败、钩子崩溃）长期未闭环，`status/need-retesting` 标签频繁出现，说明修复后仍需复验，稳定性是当前最大痛点。
- **可观测性不足**：子代理 trajectory 难以查看与分享（#22598），成功/失败状态可信度存疑（#22323），开发者需要更透明的执行轨迹与真实终止原因。
- **配置一致性**：Agent 未遵守 `settings.json`（#22267）、符号链接 agent 不被识别（#20079）等边界情况削弱用户对配置的信赖。
- **安全与权限边界**：PR 侧集中修复 SSRF、MCP 审批/OAuth 绑定、沙箱策略回退等，反映供应链与本地执行安全受到重视；#30724 的 CI 密钥暴露 PoC 亦指向同一关注点。
- **跨平台体验**：Windows（路径引号）、WSL2（剪贴板）、Wayland（浏览器）的适配缺口是高频反馈来源。
- **模型行为引导**：不主动使用 skills/subagents、生成散落临时脚本、偶发破坏性 git 命令，均指向对模型行为约束与意图路由的需求（#19873、#21968、#22672、#23571）。

---

*说明：以上内容均基于所提供的 GitHub 数据整理，版本说明未包含功能细节，故未做推断性补充。*

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报 — 2026-12-10

## 1. 今日速览

今日共发布 3 个版本（v1.0.124、v1.0.125-0、v1.0.125-1），核心亮点是新增 `copilot sessions list` 非交互式会话列表命令、语音听写支持，以及沙箱策略按操作系统分别配置文件系统规则。社区侧，Windows 沙箱相关问题集中爆发（protoc.exe 崩溃、TCP 连接被阻断、pwsh.exe 启动失败），认证与 MCP 会话稳定性仍是长期痛点。过去 24 小时内无 PR 更新。

## 2. 版本发布

**v1.0.125-1**
- **新增** `copilot sessions list`：无需打开交互式 CLI 即可列出本地或远程会话，支持 `--json` 输出，便于脚本化集成。
- **改进** 在 `/sandbox` 中添加用户级文件系统规则时，若使用原生绝对路径，仅选择 Copilot 运行所在的操作系统。

**v1.0.125-0**
- **改进** 离开 Copilot Fusion 时，反馈问题以内联形式出现在对话中，用户可继续输入而无需先关闭它。
- **改进** `/sandbox policy` 现在分别展示沙箱运行的操作系统、按 OS 配置的文件系统规则，以及与应用规则分离的锁定托管规则。

**v1.0.124（2026-12-09）**
- 当 Copilot 提问或请求补充信息时，可用语音听写回答自由文本提示。
- 新增 `voice.language` 配置项，指定语音听写的预期语言，不再依赖自动检测。
- 支持为 Windows、Linux 等分别设置沙箱文件系统规则。

## 3. 社区热点 Issues（10 条）

1. **[#5611](https://github.com/github/copilot-cli/issues/5611) macOS 上 Microsoft Entra 登录窗口无法输入（v1.0.117，13 评论，👍3）** — 企业用户通过 `/login` 选择组织账号后，登录窗口键盘与粘贴全部失效，直接阻断企业认证流程，高评论数说明影响面广。

2. **[#4805](https://github.com/github/copilot-cli/issues/4805) 会话无法恢复：崩溃主机的陈旧 `inuse.<pid>.lock` 从不回收（9 评论）** — 数据未损坏但会话永久不可打开，属于存活性问题，今日仍有更新，长期未解。

3. **[#5571](https://github.com/github/copilot-cli/issues/5571) 仅 GHE.com 登录时更新器失败：“GitHub credential owner did not provide a token”（8 评论，👍2）** — 在多个 1.0.115 版本上复现，影响 GitHub Enterprise Cloud 用户升级。

4. **[#4764](https://github.com/github/copilot-cli/issues/4764) 自动审批约 1 小时后失效（7 评论，👍1）** — 需重启会话才能恢复，直接影响长时间工作流的可用性。

5. **[#5354](https://github.com/github/copilot-cli/issues/5354) ACP 未暴露 Copilot Fusion 及其层级配置（5 评论，👍16）** — 全场最高赞，涉及 T3 Code 等 ACP 客户端无法展示 Fusion 路由信息，第三方集成诉求明显。

6. **[#5651](https://github.com/github/copilot-cli/issues/5651) 远程 MCP 服务器反复要求交互式重新登录（3 评论，标记 needs-human）** — 用户报告的频率高达每天 5 次以上，OAuth 凭据持久化与刷新失效，影响所有 Entra 保护服务器。

7. **[#5278](https://github.com/github/copilot-cli/issues/5278) Windows/Edge：原生 Computer Use 状态缺少可信 URL 与可访问性树（3 评论）** — 处于 fail-closed 状态并主动隐藏浏览器内容，是 Windows 上 Computer Use 能力的实质性缺口。

8. **[#5718](https://github.com/github/copilot-cli/issues/5718) Windows 沙箱中 protoc.exe 启动报 “Illegal System DLL Relocation”（3 评论）** — 连 `--version` 都失败，说明构建工具链在沙箱内普遍不可用，今日新建即被关注。

9. **[#5580](https://github.com/github/copilot-cli/issues/5580) Windows 沙箱在已允许主机名与 IP 的情况下仍阻断 TCP 连接（3 评论）** — 与上一项共同指向 Windows 沙箱网络与进程隔离策略过严。

10. **[#5721](https://github.com/github/copilot-cli/issues/5721) 用户级 marketplace 中 `autoUpdate: true` 的插件在会话开始时从不更新（1 评论，👍2）** — 与文档承诺不符，影响插件生态的可维护性。

补充值得注意：**[#2378](https://github.com/github/copilot-cli/issues/2378) 取消排队消息（👍8）** 与 **[#2411](https://github.com/github/copilot-cli/issues/2411) Shift+Enter 换行（已关闭，👍6）** 体现了输入交互的高赞诉求。

## 4. 重要 PR 进展

过去 24 小时内无 Pull Request 更新（共 0 条），本期无可报告内容。

## 5. 功能需求趋势

- **非交互式/脚本化能力**：`sessions list --json` 落地，呼应自动化与集成需求（#5354 也体现 ACP 客户端对完整模型信息的期望）。
- **语音与多模态输入**：v1.0.124 引入语音听写与 `voice.language`，输入方式扩展成为新方向。
- **沙箱与权限细粒度化**：按 OS 分别配置文件系统规则、`/sandbox policy` 结构化展示，反映跨平台策略管理是迭代重点。
- **插件生态治理**：插件自动更新（#5721）、扩展启动审批范围（#5635）、hook 输出保留颜色（#5649）等多条需求集中出现。
- **终端交互体验**：Shift+Enter 换行、排队消息可取消、复制保留缩进（#5663），输入与渲染细节持续被要求打磨。
- **模型与 BYOK 兼容**：Azure BYOK 下 `max_tokens` 参数不兼容 GPT-5.1（#5677），新模型接入的参数适配成为关注点。

## 6. 开发者关注点

- **认证可靠性是首要痛点**：Entra 登录窗口不可输入（#5611）、GHE.com 更新失败（#5571）、远程 MCP 反复重登（#5651）三项叠加，严重影响企业用户日常使用。
- **Windows 平台问题集中**：沙箱内 protoc.exe 崩溃、TCP 被阻断、pwsh.exe 启动报 os error 1223（#5724），说明 Windows 沙箱的进程/网络隔离策略需要系统性修正。
- **长时间运行的稳定性**：自动审批约 1 小时后失效（#4764），会话锁文件泄漏导致不可恢复（#4805、#3255），是长会话用户的反复抱怨点。
- **第三方生态集成不足**：ACP 客户端拿不到 Fusion 配置（#5354，本日最高赞），跨工具协同的需求强烈。
- **配置行为与文档不一致**：插件自动更新未按文档执行（#5721），属于可快速修复但损害信任的问题。

---
*说明：以上内容均基于所提供 GitHub 数据整理，未做外部补充；PR 部分因数据为零条而如实记录。*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 · 2026-12-10

## 今日速览

Rust 编写的全新终端客户端 `opencode-native` 发布 preview.5，与 TUI 共用同一 server；v2.5.1 正式发布，重点优化桌面端多标签页性能。Issue 侧延续近两个月的两大主线：OpenCode Go 网关在超大上下文下的响应头延迟（#57849，14 条评论）与模型思考深度解析异常（#54801）；今日新报 Windows 网络 `ECONNRESET`（#69607）和 2.5.1 会话自动中断（#69604）也值得优先排查。

---

## 版本发布

**cli-rs-v0.1.0-preview.5：opencode-native**
- 用 Rust 重写的新终端客户端，界面与交互对齐现有 `opencode` TUI，并复用同一 server（已随包分发）。
- 已在 Linux x64 上验证；macOS、Windows、Linux arm64 构建方式相同但未见验证说明。
- 仍为 preview 阶段。

**v2.5.1**
- 桌面端标题栏标签条不再为每个标签做跨标签重复计算，多标签窗口保持响应（#69411）。
- 输入框的模型与 agent 选择器行为对齐其他客户端。

---

## 社区热点 Issues

1. **[#57849] OpenCode Go 缓存高命中下仍出现 21.7–178.2 秒响应头停滞**（14 条评论，仍 OPEN）
   241k–607k 上下文、缓存命中率 97.97–99.97% 时，`provider request started` 到收到响应头极端缓慢，附请求级 trace。最热门 issue，指向 Go 网关长上下文路径的性能问题。

2. **[#54801] MiniMax M3.1 Flash Preview 无法选择思考深度**（10 条评论，2 👍，已复现）
   models.dev 目录声明五级 reasoning-effort，OpenCode 却解析出零个变体，TUI 无档可选。属目录解析与多档思考支持的系统性缺口。

3. **[#69607] Windows 免费层 ECONNRESET 导致工作中断**（7 条评论，今日新建，severity/high）
   更新后出现 socket 意外关闭，用户需手动恢复会话。当日新建且被标记高严重度、已模拟复现，影响面明确。

4. **[#57097] 将 subagent 恢复到会话侧边栏**（8 条评论，5 👍）
   要求 TUI 与桌面/Web 均提供可点击的子会话列表。V1 有实现、V1→V2 迁移中丢失，是呼声最高的回退诉求之一。

5. **[#67512] 会话中途修改 system 提示被降级为 user 消息，Plan→Build 切换失效**（5 条评论）
   自 v2.4.2（#63669）起，Plan 模式的只读规则被冻结在初始 system 提示中，切换 Build 后失效。影响核心模式切换语义。

6. **[#69272] v2.4.5 会话收件箱卡死：Compaction 排队不执行**（4 条评论）
   约 785k tokens（75%）后工具调用参数为空，手动 `/compact` 后队列中的提示不再发送。长会话可用性问题。

7. **[#69524] 桌面端上下文窗口取值错误**（4 条评论）
   `opencode --serve --lan` 下始终取模型最大上下文而非 Ollama 实际值，CLI 正常。影响本地模型用户。

8. **[#52326] 提供 docker v2 标签**（3 条评论，5 👍）
   当前 `latest` 仍指向 v1，测试 v2 需手工指定版本。👍 数与评论比高，反映部署侧真实需求。

9. **[#69647] Code Mode 在 webfetch 被拒时仍宣称可发起 HTTP**（3 条评论，今日新建，已模拟复现）
   `packages/core/src/codemode/tool.ts` 描述恒含 HTTP 能力，权限配置与实际能力不一致，易诱导模型越权尝试。

10. **[#69680] 桌面端注入键盘事件 code 为空**（2 条评论，今日新建，已模拟复现）
    `browser.press` 派发的 keydown 中 `key`/`keyCode` 正确但 `code` 为空，依赖 `code` 的页面逻辑失效。已有对应 PR #69681。

其他值得留意：#65017（PTY 交互式工具，已 CLOSED）、#69346（从子目录发现 MCP server 与 skills，已 CLOSED）、#69364（文档 URL 片段含字面百分号导致搜索失效）、#69604（中文报告：2.5.1 Build 模式每次会话自动中断，已 CLOSED）。

---

## 重要 PR 进展

1. **[#69681] fix(desktop): 为 agent 浏览器按键补发 KeyboardEvent.code**（OPEN，bot 提交）
   对应 #69680，补齐 `Input.dispatchKeyEvent` 的 `code` 字段。

2. **[#69097] feat(core): 新增 Kong AI Gateway provider**（CLOSED，contributor）
   为运行 AI Proxy 的 Kong 网关路由增加 `kong` provider。

3. **[#69096] feat(core): 新增 Portkey provider**（CLOSED，contributor）
   内置 Portkey，置于 `portkey` flag 之后（默认开启，具体范围见原文）。

4. **[#62688] feat(core): 按模型 `limit.images` 限制单请求图片数**（CLOSED）
   为多模态请求增加按模型的图片数量上限，修复 #59794。

5. **[#69674] fix(core): 限制近期上下文中失败工具输出长度**（CLOSED）
   压缩后成功工具输出被截到 1,250 字符，报错输出却保留全文，导致上下文膨胀；现统一施加限制（修复 #69301）。

6. **[#69534] fix(core): 截断过大的工具错误信息**（CLOSED）
   将配置的工具输出上限同样应用于失败的本地调用（修复 #69533），与上条互补。

7. **[#69673] fix(site): 修复文档 URL 畸形片段**（CLOSED）
   避免 `decodeURIComponent` 抛 `URIError` 使搜索按钮失效（修复 #69364）。

8. **[#69419] fix(tui): Page Up/Down 改为整页滚动**（CLOSED）
   原先仅滚动半屏、半页命令滚动四分之一屏，与按键描述不符（修复 #69372）。

9. **[#69678] refactor(cli-rs): 脚本插件切换到上游 psychoscript 0.6.0**（OPEN）
   脱离 `opencode-carrier-0.2` 分支，插件运行时对齐上游。

10. **[#69668] fix(cli-rs): 关闭空闲 JS host 并移出 UI 线程**（OPEN）
    TypeScript 插件启动 Bun 后 JS host 长期驻留；该修复回收空闲宿主并减轻 UI 线程负担。

另：#69670（`GET /api/command` 在插件就绪前返回命令列表，修复 #63145）、#69659（ACP 丢失子会话创建事件导致子权限请求被丢弃）、#69669（SIGHUP 被转为 SIGTERM 但日志记录有误）、#69666（链接打开位置改为下拉设置，Shift+点击走另一侧）均为今日更新。

---

## 功能需求趋势

- **V1→V2 能力回迁**：subagent 侧边栏（#57097）、heartbeat 工具（#50045）、Code Mode 下的 subagent 插件（#46814）等 V1 已有能力在 V2 缺失或退化，回迁诉求集中。
- **多模型/多 provider 接入**：Portkey、Kong 等网关型 provider 进入主干；同时 `models.dev` 目录声明的能力（reasoning-effort 分档）未被正确消费（#54801），目录驱动的模型元数据成为关键路径。
- **分发与部署**：docker v2 标签（#52326）等发布渠道跟进 v2，反映生产用户迁移受阻。
- **TUI/桌面交互细节**：`--no-mouse`/`--mouse` 覆盖（#60942，已关闭）、快捷键格式化统一（#67538）、桌面端会话小地图点导航（#66775）、更接近 "ultrathink" 的思考档快捷输入（#64198，已关闭）。
- **工具能力扩展**：PTY 交互式终端工具（支持 REPL、gdb/lldb，已关闭）、从子目录发现 MCP server 与 skills（已关闭）。

---

## 开发者关注点

- **长上下文与压缩后的稳定性是最大痛点**：Go 网关响应头停滞（#57849）、长会话工具参数为空与 compaction 排队卡死（#69272）、失败工具输出撑爆上下文（#69674、#69534）——均集中在高 token 场景。
- **客户端间行为不一致**：桌面端上下文窗口取值（#69524）、模型/agent 选择器（v2.5.1 已对齐）、Code Mode 描述与权限配置不符（#69647），说明 CLI、桌面、Web 三端逻辑尚未统一。
- **升级回归风险**：v2.5.1 的会话自动中断（#69604）、Windows 免费层 `ECONNRESET`（#69607）均标注为“更新后出现”，建议发布前加强网络与长会话回归。
- **Windows 平台问题密度偏高**：本次列表中 Windows 专属问题涉及网络、桌面注入、桌面 UI 多个区域。
- **新 Rust 客户端需扩大验证面**：`opencode-native` 目前仅验证 Linux x64，macOS/Windows/arm64 用户应预期 preview 阶段的兼容问题。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报（2026-12-10）

## 1. 今日速览

Pi 发布 v1.9.0，新增 Google AI Ultra 计划的 `/login google-ai-ultra` 登录方式，可访问该计划配额内的多个 Gemini 模型。社区层面，Google AI Ultra 渠道出现高频缓存未命中问题（#12965，p0），同时围绕 TUI 流式渲染性能、自动压缩失败循环与扩展注册 provider 的默认模型失效等问题，讨论持续活跃。今日多个高优先级 PR 聚焦 TUI 与 bash 输出渲染的增量优化，以及依赖安全升级。

## 2. 版本发布

**v1.9.0**
- 新增 **Google AI Ultra plan sign-in**：`/login google-ai-ultra` 可在该计划月度配额内使用 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite。
- 文档位置：`packages/coding-agent/docs/subscriptions.md#goog...`
- 关联：PR #12614「Google AI Ultra plan」已合并。

## 3. 社区热点 Issues（10 条）

1. **#10956 [OPEN] cacheWarming "idle" 静默失效**（22 评论，👍9）— 当扩展处理 `turn_end` 且上下文含自定义或压缩消息时，idle 缓存预热永不触发；报告称自 9 月以来 507 次 `cache_warming_decision` 全部为 `continuationProbability: 1`。这是评论数最高的长期未决项。
   https://github.com/earendil-works/pi/issues/10956

2. **#6665 [OPEN] TUI 流式渲染占满一个 CPU 核心**（16 评论，👍7）— 根因指向未缓存的 `Intl.Segmenter` 与逐块重建 Markdown；`pi -ne` 可复现，确认为核心问题而非扩展。今日已有对应 PR。
   https://github.com/earendil-works/pi/issues/6665

3. **#8810 [OPEN] 扩展注册的 provider 忽略默认 provider/model**（14 评论，👍9）— 通过 `pi.registerProvider()` 注册的 provider，新会话会间歇性不按 settings.json 的 `defaultProvider/defaultModel` 启动。多票支持，影响扩展生态可用性。
   https://github.com/earendil-works/pi/issues/8810

4. **#12483 [OPEN][prio:p0] 自动压缩失败后无限重试**（5 评论）— 每次压缩触及模型输出上限后继续工作并立刻再次压缩，形成死循环，需手动停止。p0 级别稳定性问题。
   https://github.com/earendil-works/pi/issues/12483

5. **#12965 [OPEN][prio:p0] google-ai-ultra 频繁 0% 缓存命中**（2 评论）— 单账号会话整体命中率约 46%，出现在 1.9.0 的 `google-interactions` 路径。与 v1.9.0 新登录方式直接相关，值得优先观察。
   https://github.com/earendil-works/pi/issues/12965

6. **#12572 [OPEN] 字符级 token 估算低估导致压缩永久失败**（4 评论）— 大 `maxTokens`（384,000）+ 中日韩文本场景下，压缩在约 984k 上下文触发后持续失败。
   https://github.com/earendil-works/pi/issues/12572

7. **#10702 [OPEN] llama.cpp provider 推理强度支持不完整**（7 评论）— `reasoning_effort` 分级被忽略，卸载模型时丢失 thinking；是 #9528 之后的遗留缺口。
   https://github.com/earendil-works/pi/issues/10702

8. **#12974 [CLOSED] 单个无法验证的加密推理项永久锁死会话**（1 评论）— openai-responses 下一条持久化的加密推理项服务端校验失败后，后续所有请求持续 400 `invalid_encrypted_content`。虽已关闭，但影响面严重，值得复盘。
   https://github.com/earendil-works/pi/issues/12974

9. **#10924 [OPEN] 自定义消息可导致已提交 prompt 失败**（4 评论）— 带 `triggerTurn: true` 的自定义消息在 prompt 仍在准备（异步 input handler、checkAuth）时启动自己的 run，与 #10739 的忙碌状态处理相关。
   https://github.com/earendil-works/pi/issues/10924

10. **#12648 [OPEN][durable] pi-env 静默看门狗早于 hello 触发**（3 评论）— 30 秒静默检查在守护进程 `hello` 之前启动，导致启动超过 30 秒即连接超时。
    https://github.com/earendil-works/pi/issues/12648

> 其他值得留意的同日动态：#8537（Kimi 重放历史 400）已关闭；#12973（代理下 Sign in with ChatGPT 报 `subscription_sharing_unsupported_capability`）、#12960（GitHub Copilot OAuth 刷新在 `/models` 失败时丢弃新 token）、#12968（旧版 Node 导致 Mac 安装失败）均已关闭。

## 4. 重要 PR 进展（10 条）

1. **#12959 [CLOSED] TUI 增量词法分析流式 Markdown** — 针对 #6665 的重新词法分析成因，避免每帧重解析整条消息。链接：https://github.com/earendil-works/pi/pull/12959

2. **#12967 [CLOSED] bash 输出改为滚动窗口重建** — 原实现每块 stdout 都拼接全部输出并 `truncateTail`，成本随输出量平方增长。链接：https://github.com/earendil-works/pi/pull/12967

3. **#12969 [CLOSED] 系统提示中声明所用模型** — 新增 `<model>` 段，标明模型名、id 与 provider。链接：https://github.com/earendil-works/pi/pull/12969

4. **#12961 [CLOSED] 升级 ws 至 8.23.1 修复 GHSA-37g9-w4hg-h9qr** — 修复无界自动 pong 响应导致的内存耗尽 DoS（CVE-2026-140009）。链接：https://github.com/earendil-works/pi/pull/12961

5. **#12971 [OPEN] 各平台采用各自的文件目录（ERNDL-1538）** — 取代 #12895，统一 Pi、pi-env 与 Mac 应用的路径布局；规范见 `packages/env/docs/paths.md`。链接：https://github.com/earendil-works/pi/pull/12971

6. **#12895 [OPEN] Pi 文件迁入 XDG 基础目录（ERNDL-1538）** — 按类别从 `~/.pi/p4/<name>` 迁出，决策 D1–D11 记录于 Linear。链接：https://github.com/earendil-works/pi/pull/12895

7. **#12325 [OPEN][inprogress] 修复 Copilot 新启用模型不显示** — `filterModels` 依赖仅在 token 刷新时更新的 `availableModelIds`，导致模型刷新后仍隐藏；修复 #11006。链接：https://github.com/earendil-works/pi/pull/12325

8. **#12750 [CLOSED] 丢弃丢失起始标记的终端颜色回复** — 修复 #10256，并覆盖 #10717、#10742、#10970、#12254；不缓存、不延迟输入，作为 #11642 的替代方案。链接：https://github.com/earendil-works/pi/pull/12750

9. **#12763 [CLOSED] 导出会话头统计全部用量** — 原先只累加 assistant 消息的 `usage`，现与 `/session`、页脚一致，纳入缓存预热、工具结果、压缩与分支用量（Closes #12762）。链接：https://github.com/earendil-works/pi/pull/12763

10. **#12808 [OPEN] 新增 models-metadata 扩展示例** — 注册 `models_metadata` 工具与 `/models-metadata <file>` 命令，并提供 `validate_facts` 校验。链接：https://github.com/earendil-works/pi/pull/12808

> 另有 TUI 微优化两则：#12845（将标点正则提出 `findWordBackward` 热路径）、#12883（宽度快路径纳入制表符与方块元素，修复 #12869）。

## 5. 功能需求趋势

- **订阅/账号体系扩展**：v1.9.0 的 Google AI Ultra 计划、Sign in with ChatGPT、GitHub Copilot OAuth，显示社区重心正转向多家订阅渠道的登录、代理兼容与配额管理（#12965、#12973、#12960、#12325）。
- **durable / pi-env 基础设施**：持久化删除会话（#11026）、无保留地迭代上下文（#12616）、常量式压缩指令（#12957）、启动超时（#12648），以及文件布局标准化（#12971/#12895）。
- **多模型与推理控制**：llama.cpp 分级 `reasoning_effort`（#10702）、系统提示声明模型（#12969）、Copilot 模型可见性（#12325）。
- **扩展 API 能力**：OSC 7501 子记录上报后台任务（#12972）、models-metadata 示例（#12808）、扩展注册 provider 的默认值语义（#8810）。
- **TUI/终端体验**：流式渲染性能、颜色回复污染输入、宽度计算等终端健壮性改进集中出现。

## 6. 开发者关注点

- **性能与资源占用**：TUI 在长会话流式输出时占满单核（#6665）、bash 输出平方级开销，均已有对应增量修复 PR，但 #6665 的 PR 自述为「部分解决」。
- **失败恢复与重试语义**：自动压缩失败无限重试（#12483）、压缩因 token 估算低估而永久失败（#12572）、单个加密推理项锁死会话（#12974），反映错误路径缺乏可恢复性。
- **状态一致性**：默认 provider/model 被扩展注册覆盖（#8810）、自定义消息与 prompt 准备阶段的竞态（#10924）、导出统计与 `/session` 口径不一致（#12763），属于易被忽视但影响信任度的问题。
- **缓存效率**：缓存预热不触发（#10956）与 Google 渠道缓存命中率偏低（#12965）直接关系成本，是付费用户的核心关切。
- **安装与认证体验**：旧版 Node 导致安装失败（#12968）、代理下 ChatGPT 登录失败（#12973）、OAuth 刷新丢 token（#12960）虽已关闭，但暴露入门路径与长会话认证的脆弱点。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报（2026-12-10）

## 1. 今日速览

今日仓库以稳定与性能为主：发布 v0.29.8 及同步 SDK TypeScript v0.1.49；但 CI 失败类 Issue 高度活跃（#14724 评论已达 633 条）。性能优化成为主线，`qwen serve` 守护进程的内存、事件循环阻塞与轮询开销问题被集中讨论并配套多个修复 PR。

## 2. 版本发布

- **v0.29.8**：正式发布。发布说明内容较少，未提供可引用的具体变更条目。
- **sdk-typescript-v0.1.49**：SDK 发布，捆绑 CLI 版本为 0.29.8（同分支源码构建）。
- **v0.29.7-nightly.20261209.76d8fe5d**：夜间构建，主要包含 `fix(serve,core)`——强化冷目录 sidecar 重试、ETag 未命中时复用 org stamp、补全 cache-key/LRU 测试（@wenshao）。
  👉 https://github.com/QwenLM/qwen-code/releases

## 3. 社区热点 Issues（10 条）

1. **#14724** Managed Agent gate CI 持续失败（无识别测试）。评论高达 633 条，是当前最“热”的长期 CI 僵尸问题，说明该门禁判定不稳定或缺乏自愈。
   👉 https://github.com/QwenLM/qwen-code/issues/14724
2. **#17045** 追踪 core：将 1.0 Preview 事件驱动 loop kernel 分片合入 main（P1，in-progress）。这是架构级路线图议题，决定后续核心演进方向。
   👉 https://github.com/QwenLM/qwen-code/issues/17045
3. **#15071** VS Code 伴侣中 `qwen serve` daemon 堆内存无界增长，约 4 GB 上限时 OOM（P1）。影响 VS Code 长时使用用户，关注度高。
   👉 https://github.com/QwenLM/qwen-code/issues/15071
4. **#18489** v0.28.7 worktree retention 因 O(N²) `regularFiles.includes` 与 30s 定时器导致事件循环冻结 6–8 分钟（P1）。严重卡顿，已有对应修复 PR。
   👉 https://github.com/QwenLM/qwen-code/issues/18489
5. **#19597** 为 `qwen serve` 高频轮询端点增加缓存、条件响应与非阻塞执行。由核心贡献者提出，直接指向 daemon 性能。
   👉 https://github.com/QwenLM/qwen-code/issues/19597
6. **#15328** Headless 运行在输出被截断时以退出码 0 且无输出结束（P2）。属于非交互场景可靠性问题，易被忽视。
   👉 https://github.com/QwenLM/qwen-code/issues/15328
7. **#19734** 提议降低 Hosted Harness 流式输出时主线程 CPU（P2，latency）。反映托管 Agent 服务的吞吐瓶颈。
   👉 https://github.com/QwenLM/qwen-code/issues/19734
8. **#19733** 提议降低每个常驻 Hosted Turn 的 MySQL 与 Java CPU 开销（P2）。与上条同源拆分自 #19232，体现服务端成本优化诉求。
   👉 https://github.com/QwenLM/qwen-code/issues/19733
9. **#12055** 允许用户以“附带理由”拒绝工具权限提示并反馈给模型（ready-for-human）。改善交互可控性，属较受欢迎的体验类需求。
   👉 https://github.com/QwenLM/qwen-code/issues/12055
10. **#18408** 夜间 CodeQL 扫描未完成，Security 标签页不再更新。安全可见性问题，由 bot 报告，社区关注度中等但影响安全信号。
    👉 https://github.com/QwenLM/qwen-code/issues/18408

（另有多个 CI 失败类 Issue 如 #19684、#19676、#19662、#19680 已关闭或待分诊，多数带 “Provisional” 说明，可能随后续推送通过而失效。）

## 4. 重要 PR 进展（10 条）

1. **#19834** `fix(worktree)`：采用 schema v3 增量快照、共享 retention 调度器与快照生命周期清理，直击 #18489 的性能与磁盘增长问题。
   👉 https://github.com/QwenLM/qwen-code/pull/19834
2. **#19853（已合并/关闭）** `perf(core)`：在模型流结束前投机派发符合条件的只读工具调用，实验性开关默认关闭。
   👉 https://github.com/QwenLM/qwen-code/pull/19853
3. **#19871** `fix(core)`：处理 #19853 的评审跟进，收紧投机文件读缓存并补齐覆盖率观测。
   👉 https://github.com/QwenLM/qwen-code/pull/19871
4. **#19840** `perf(core)`：GlobTool 借助原生 ripgrep 文件遍历加速，支持离线程遍历与 ignore 规则剪枝。
   👉 https://github.com/QwenLM/qwen-code/pull/19840
5. **#19846** `perf(cli,mcp)`：在 worktree 会话间共享一个池化的内置 Generated UI MCP server，并固定其工作目录。
   👉 https://github.com/QwenLM/qwen-code/pull/19846
6. **#19779** `feat(serve)`：将语音听写与 Live 会话用量计入会话统计，出现在 Web Shell 的 Usage & Time 面板。
   👉 https://github.com/QwenLM/qwen-code/pull/19779
7. **#19852** `feat(web-shell)`：改进父子会话树层级、状态汇总与父级导航，适配桌面与移动端。
   👉 https://github.com/QwenLM/qwen-code/pull/19852
8. **#19849** `feat(web-shell,cli)`：提示历史按频率排序并支持置顶，跨同 daemon 设备同步。
   👉 https://github.com/QwenLM/qwen-code/pull/19849
9. **#19867** `fix(core,cli,sdk)`：daemon 状态中区分原生 scanner 不可用的多种原因（缺包/覆盖配置无效/运行时重试）。
   👉 https://github.com/QwenLM/qwen-code/pull/19867
10. **#19869** `feat(web-shell)`：Daemon 状态面板 12 张时序图共享同步十字准线，改进触摸交互与时间刻度。
    👉 https://github.com/QwenLM/qwen-code/pull/19869

（#19870 文档修正 MCP cwd stamping 的条件性；#19865 记录单测预算；#19661、#19815 已关闭。）

## 5. 功能需求趋势

- **服务端/守护进程性能优化**：绝对主线——内存、事件循环、轮询缓存、Hosted Turn CPU（#15071、#18489、#19597、#19733、#19734）。
- **托管 Agent 与 Harness 吞吐/延迟**：多议题拆分自同一性能追踪（#19232 衍生）。
- **Web Shell / 会话管理体验**：父子会话层级、提示历史、UI 细节清理（#14346 等）。
- **IDE 集成稳定性**：VS Code 伴侣的 daemon 问题反复出现。
- **交互可控性**：工具权限拒绝附理由回传模型（#12055）。
- **安全与 CI 可信度**：CodeQL 扫描失败、CI 门禁噪声（#18408、#14724）。

## 6. 开发者关注点

- **CI 噪声与僵尸 Issue**：大量 bot 生成的 “Main CI failed” 议题（含 Provisional 说明）刷屏，消耗分诊资源，需改进门禁稳定性与自动收敛。
- **daemon 资源治理**：内存无界增长、事件循环冻结、高频端点重复计算是反馈最集中的痛点，已有成体系修复但在推进中。
- **Headless 静默失败**：截断时退出码 0 且无输出，影响脚本化可靠性。
- **路由/服务成本**：Hosted 场景下 MySQL/Java/主线程 CPU 成为稳态速率瓶颈，开发者期待分担与优化。
- **外围工具可靠性**：原生 session scanner 不可用原因不可辨、CodeQL 安全扫描中断，均影响可观测性与信任。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报 · 2026-12-10

数据来源：github.com/Hmbown/DeepSeek-TUI

## 1. 今日速览

v0.10.5 正式发布，核心是“做减法”：统一 Agent Board、Plan Mode 产物持久化、worktree 生命周期管理与命名沙箱配置。过去 24 小时 34 条 Issue 更新中，v0.10.6 的 P1 问题集中在 Engine 静默冻结（#6184）、ChatGPT 认证校验失败（#7203）与 ACP 沙箱回归（#6992）。PR 侧以新增第三方 provider 和 TUI 恢复会话修复为主。

## 2. 版本发布

**v0.10.5（Codewhale v0.10.5）**
- 引入统一 Agent Board（`/dashboard`）
- Plan Mode 产物可保存并通过 `/view-plan` 查看
- 新增 `.codewhale/worktrees.toml` 与 `/worktree` 生命周期管理
- Fleet 项目上下文与任务看板
- 命名 OS 沙箱配置（`.codewhale/sandbox.toml`）

配套动态：#7486 已将 0.10.5 的定位明确为“每个改动都移除一条路径（重复实现、遗留模式、冗余设置）”，不新增表面；PR #7751 记录 v0.10.5 为正式发布版本，用于让 `check:latest-release` 在主分支通过。

## 3. 社区热点 Issues

1. **#6184 Engine 运行中静默冻结**（OPEN，P1，11 评论）— 用户消息已持久化但永不回复，无错误、无日志、无崩溃记录。Phase watchdog、超时与持久诊断已落地，但原始长跑事故仍未关闭，是当前最高优先级可靠性问题。
2. **#7203 ChatGPT 认证签名校验失败**（OPEN，P1，8 评论）— 浏览器登录成功后仍报 token 签名或身份声明校验失败，影响 Windows 平台的 openai-codex 认证路径。
3. **#6992 ACP 回归：sandbox_mode/ask 配置被忽略**（OPEN，P1，5 评论）— 0.10.1 起 Paseo ACP 会话被强制沙箱化并走审批门，posture 来源已修复，但客户端/平台侧仍开放。
4. **#7432 Skills 环境索引脱离父提示词**（OPEN，P1，3 评论）— 默认值下降约 10 倍、子目录不可见，直接影响技能发现性与上下文注入。
5. **#5633 统一路由级工具投影**（OPEN，3 评论）— 计划在 v0.11 前完成共享类型化工具投影迁移，属于架构级简化。
6. **#7668 `/fleet`、`/agents`、`/subagents` 协作视图**（OPEN，2 评论）— 让同一个 whale 既可单独执行任务，也可纳入 Fleet 协同任务，是 0.10.5 多智能体体验的关键补全。
7. **#7235 / #7237 统一 Web UI**（OPEN，各 2 评论）— 退役 `runtime_web/app.mjs`，让 `codewhale web` 与共享 React 前端成为同一产品面，消除双渲染器带来的设计漂移与重复修复。
8. **#7238 原生 DSH host 完整对等**（OPEN）— 首个原生 DSH host/UI 切片已落地，但依赖闭包与 `engines.dsh` 尚未完整，涉及平台层跟进。
9. **#6603 可选 Decision Gate 加速例行决策**（CLOSED）— 指出现有流程对每条消息都唤醒大模型判断意图与工具需求，成本为 1–3 秒且产生真实费用，已在 v0.10.5 关闭。
10. **#7576 / #7575 权限与沙箱语义不足**（CLOSED）— blocking hooks 跳过子代理、`approval_policy = "never"` 被 allow 规则覆盖、`write`/`edit` 规则不匹配；路径规则、工作区边界与读黑名单不覆盖 `bash` 与 MCP 工具，文档也未说明。

其他值得留意：#6315 子代理用量从未持久化导致 metrics 恒为“无数据”；#7347 每次模型请求重复执行密钥脱敏带来性能开销；#7564 上下文压缩缓存命中率偏低（约 20k 命中 vs 200k–800k 未命中）；#7746 为与项目无关的医疗账单广告，已标记 needs-triage。

## 4. 重要 PR 进展

1. **#7761 新增 Cysuo 为内置 provider**（OPEN）— 百度智能云运营的模型市场，广州端点通过 OpenAI 兼容 API 提供多家文本模型。
2. **#7760 新增 Nodecode 描述符行**（OPEN）— OpenAI 兼容 provider，端点 `https://api.nodecode.ai/v1`，默认模型 `nodecode-cyber-v1`，含别名 `nodecode-ai`/`nodecode_ai`/`nodecode-cyber`。
3. **#7745 恢复会话时还原全部工具卡片**（OPEN）— 修复 `/resume` 重放会话时仅重建 `update_plan` 与 `show_data` 两类卡片、丢弃其他 `tool_use` 块的问题。
4. **#7703 定时任务按属主设定权限执行**（CLOSED）— 归属 v0.10.6（#7755），合并后仍需在工具密集的 0.10.5 会话上做实时 resume 验收。
5. **#7741 简体中文文案与术语对齐**（OPEN）— 修正文档“输入区”与 locale 术语偏离 `docs/zh_hans/GLOSSARY.md` 及英文源的问题。
6. **#7751 记录 v0.10.5 为已发布版本**（OPEN）— release.yml 自动生成，合并后主分支 `check:latest-release` 转绿。
7. **#7758 依赖升级 protobufjs 7.6.5 → 7.6.6**（OPEN）— Dependabot 针对 `/integrations/feishu-bridge` 的 npm_and_yarn 组更新。

说明：过去 24 小时仅有 7 条 PR 更新，以上为全部条目，未凑数补充。

## 5. 功能需求趋势

- **可靠性与可观测性**：长跑冻结无诊断（#6184）、流式传输未知结果的有界重试（#7579）——社区要求“失败可见、可恢复”。
- **性能与成本**：例行决策减少大模型唤醒（#6603）、密钥脱敏重复执行（#7347）、压缩缓存命中率（#7564）。
- **权限与沙箱一致性**：hooks、allow 规则、路径规则需对子代理、`bash`、MCP 工具保持一致语义（#7575、#7576）。
- **多智能体协作面**：Fleet 任务板、`/fleet`/`/agents`/`/subagents` 统一入口（#7668）。
- **表面收敛**：统一 Web UI（#7235、#7237）、工具投影统一（#5633）、0.10.5 整体的“移除路径”策略（#7486）。
- **Provider 生态扩张**：Cysuo、Nodecode 等 OpenAI 兼容第三方接入（#7761、#7760）。

## 6. 开发者关注点

- **静默失败最伤信任**：#6184 的“无错误、无日志、无崩溃”是反馈中最尖锐的表述，诊断能力优先于新功能。
- **配置项名不副实**：多个设置的实际行为弱于文档描述（#7576、#7575），文档与实现需同步收敛。
- **度量缺口**：metrics 中“无数据”并非零使用（#6315），用量收据与子代理统计链路缺失影响成本核算。
- **认证链路脆弱**：ChatGPT 浏览器登录后校验失败（#7203）阻断 provider 使用。
- **技能发现性回退**：Skills 索引离开父提示词、子目录不可见（#7432），影响可扩展性体验。
- **仓库治理**：出现营销类垃圾 Issue（#7746），需要更快的分类与关闭机制。

</details>

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*