# AI 开源趋势日报 2026-11-28

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-28 18:15 UTC

---

# AI 开源趋势日报（2026-11-28）

## 1. 今日速览

今日 Trending 榜单呈现出强烈的「Agent 技能化」集中趋势：16 个仓库中至少 10 个直接围绕 Claude Code / Cursor / Codex 等编码智能体的 skill、插件或方法论文档展开，从安全红队（Claude-BugHunter）、软件开发方法论（superpowers）到图表设计（diagram-design）均以“skill bundle”形态分发。与此同时，RAG 与知识基础设施层继续在企业侧深耕，firecrawl 以单日 +717 stars 成为今日热榜中 AI 相关增量最高的项目。主题搜索侧则显示，智能体“记忆与上下文压缩”已形成独立赛道（claude-mem、mem0、headroom、caveman 均已进入高星区间）。模型训练侧今日亮点是 minimind 的“2 小时训练 64M 小模型”，说明低成本可复现训练仍是社区刚需。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ⭐212,141 / +717 today
  为智能体提供搜索、抓取与 550+ 数据源统一 API 的知识基础设施；今日热榜中 AI 相关新增 stars 最高，是 Agent 数据层的核心供给方。

- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** — ⭐0 / +111 today
  Intel 系开源 AI 推理优化与部署工具包；在推理侧工程化需求持续存在，但今日热度相对温和。

- **[cursor/plugins](https://github.com/cursor/plugins)** — ⭐0 / +214 today
  Cursor 官方插件规范与官方插件库；标志 Cursor 开始建立类似 skill 的官方插件生态标准。

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — ⭐0 / +561 today
  主张“让所有软件都成为 Agent 原生”，提供 CLI-Hub；代表将传统命令行工具批量改造为智能体可调用接口的方向。

- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** — ⭐0 / +293 today
  Google Labs 出品的 Agent Skills 库，兼容 Agent Skills 开放标准，可对接 Antigravity、Gemini CLI、Claude Code、Cursor。

- **[ollama/ollama](https://github.com/ollama/ollama)** — ⭐188,395
  本地模型运行的主流入口，覆盖 Kimi、GLM、DeepSeek、Qwen 等；是本地推理生态的稳定基座。

- **[huggingface/transformers](https://github.com/huggingface/transformers)** — ⭐169,315
  文本、视觉、音频与多模态模型的定义与训练/推理框架，仍是模型生态的事实标准。

### 🤖 AI 智能体/工作流

- **[obra/superpowers](https://github.com/obra/superpowers)** — ⭐0 / +809 today
  Agentic skills 框架与软件开发方法论；今日热榜 AI 相关新增第二高，把“方法论文档”产品化为可复用技能。

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — ⭐0 / +1372 today
  Claude Code 的安全红队技能包（85 个 skill、16 个 slash 命令、681 条披露报告模式）；今日 Trending 榜首，AI 安全自动化成为新的技能化落地场景。

- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — ⭐266,727
  NousResearch 的智能体项目，强调“随你成长”；高星体量显示其对 Agent 框架层的持续影响力。

- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** — ⭐150,103
  自我定位为“agent engineering platform”，是 Agent 编排与工具链的老牌基础设施。

- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** — ⭐0 / +270 today
  面向 CI/CD 可靠性的开源智能体；将 Agent 引入运维可靠性的垂直方向。

- **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)** — ⭐115,606
  为智能体提供读取与搜索 Twitter、Reddit、YouTube、B 站、小红书等平台的统一 CLI，零 API 费用；代表“智能体上网”需求。

- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** — ⭐85,350
  开源求职智能体：岗位扫描、1–5 分匹配打分、简历与求职信定制；可本地运行于 Codex、OpenCode 或作为 Claude Code 插件。

### 📦 AI 应用

- **[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** — ⭐0 / +907 today
  面向 App Store / Google Play 上架的合规 playbook，含 125 条被拒模式、117 个监管截止日期（含 EU AI Act），并附 AI 编码智能体 skill；合规知识与 Agent 技能结合的代表。

- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** — ⭐0 / +519 today
  跨 Reddit、X、YouTube、HN、Polymarket 与网页做主题调研并生成有据摘要的 Agent skill。

- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** — ⭐0 / +499 today
  面向 Claude Code、Codex、Copilot、Cursor 等的编辑级图表设计技能，52 种图表类型、纯 HTML+SVG、明确“反 Mermaid slop”。

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** — ⭐0 / +517 today
  本地优先的开源 OpusClip 替代品，长视频自动剪成短视频并生成字幕、封面与发布文案，同时提供 MCP server。

- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** — ⭐146,153
  以主题或关键词一键生成高清短视频的自动化 AI 工作流。

- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** — ⭐80,959
  将文档或主题转为原生 PowerPoint（含形状、转场、动画、图表与音频旁白）的 AI 工具。

- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** — ⭐75,150
  LLM 驱动的多市场股票分析系统，含决策看板、实时新闻与零成本定时运行。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** — ⭐72,513 / +391 today
  “两小时从 0 训出 64M 大模型”，同时进入今日热榜与 llm-model 主题；低成本可复现训练的教学价值突出。

- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** — ⭐109,179
  用 PyTorch 从零实现类 ChatGPT 大模型的分步教程，长期是学习型仓库标杆。

- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** — ⭐105,698
  张量与动态神经网络框架，GPU 加速训练的主力基础设施。

- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** — ⭐201,730
  面向所有人的开源机器学习框架，生态体量依旧领先。

- **[keras-team/keras](https://github.com/keras-team/keras)** — ⭐64,459
  高层深度学习 API，作为入门与快速原型的主力选择。

- **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** — ⭐80,983
  AI 工程化学习路径仓库，强调“学、建、交付”。

### 🔍 RAG/知识库

- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** — ⭐94,865
  自我定位为“agent-native database”，从 RAG 引擎演进为上下文基础设施。

- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — ⭐120,365
  跨会话持久上下文：捕获 Agent 会话、AI 压缩并回注相关上下文，兼容 Claude Code、Codex、Gemini、Copilot 等；Agent 记忆赛道的代表性项目。

- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** — ⭐69,586
  面向 AI Agent 与应用的即插即用记忆层，面向生产环境。

- **[langgenius/dify](https://github.com/langgenius/dify)** — ⭐162,050
  在同一协作空间内构建 Agentic 工作流与 RAG 流水线，支持云、VPC 与自托管。

- **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** — ⭐88,083
  Apache-2.0 抓取器，同时提供面向 AI Agent 的托管抓取/抽取/搜索 API（免费额度 1,000 credits/月）。

- **[open-webui/open-webui](https://github.com/open-webui/open-webui)** — ⭐159,724
  支持 Ollama 与 OpenAI API 的友好 AI 界面，是本地/自托管知识问答的常用前端。

- **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** — ⭐68,725
  本地优先的全能 Agent 体验，强调“拥有自己的智能”。

---

## 3. 趋势信号分析

今日最显著的信号是 **Agent “技能化” 与编排框架的爆发**：Trending 前 10 中有过半是围绕 Claude Code / Cursor / Codex 的 skill bundle 或方法论文档，且出现了官方与实验室层面的标准化动作（cursor/plugins、google-labs-code/stitch-skills 明确对齐 Agent Skills 开放标准）。第二个信号是 **AI 安全与合规的场景化落地**：Claude-BugHunter（红队技能包）与 app-store-compliance（含 EU AI Act 截止日期）双双单日新增超 900 stars，说明“AI + 监管/安全知识库”正成为可售卖、可复用的技能资产。第三个方向是 **上下文与记忆层的独立成赛道**：claude-mem、mem0、headroom、caveman 从“记住”和“省 token”两端切入，反映智能体长会话成本与一致性问题的工程化需求。此外，firecrawl 的高增量与 CLI-Anything 的“Agent 原生软件”主张共同指向同一个底层逻辑——**让既有软件与网络成为智能体可调用的一等接口**，而非重写应用。与近期大模型生态的关联上，ollama 覆盖 Kimi、GLM、MiniMax、DeepSeek、gpt-oss 等多家模型，说明多模型并行已成为本地运行的默认假设。

---

## 4. 社区关注热点

- **Claude-BugHunter（+1372 today）**：AI 安全红队技能包今日登顶，是“安全知识 → Agent 技能”转化的最强样本，安全团队值得优先评估。
- **firecrawl（+717 today）**：Agent 数据供给层的头部项目，单日增量最高，做 RAG 与智能体检索的团队应关注其 550+ 数据源统一 API 的接入成本。
- **superpowers（+809 today）**：把软件开发方法论固化为可复用技能，可能影响团队如何组织 Agent 协作流程，值得关注其方法论与技能边界。
- **claude-mem / mem0 / headroom**：Agent 记忆与上下文压缩三个高星项目共同指向“长会话一致性 + token 成本”问题，是当前 Agent 工程化的实际痛点。
- **cursor/plugins 与 stitch-skills**：两项官方/实验室级项目同时对齐 Agent Skills 开放标准，提示技能格式标准化正在形成，开发者应关注跨工具兼容性。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*