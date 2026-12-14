# AI 开源趋势日报 2026-12-14

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-14 14:06 UTC

---

# AI 开源趋势日报 · 2026-12-14

## 1. 今日速览

今日 AI 开源社区的热度主要被「编码 Agent 的上下文治理」占据：`context-mode`、`caveman`、`headroom` 三个项目从不同层面解决同一问题，即工具输出会污染 Agent 的上下文窗口，而三者各自今日新增 553 至 1524 stars，合计约 2750 stars。HeyGen 开源的 AI 视频编辑器 `hyperframes` 以 +2731 登顶，成为今日唯一的现象级项目，并把 HTML 代码到 MP4 的渲染管线，以及 Codex 和 Claude Code 工作流，放进了同一个视频生产工具。同时，`openai/skills`（Codex Skills 目录）和 `free-claude-code` 表明，多家 Agent harness 正在互相兼容，Skills 和 prompt 资产开始形成可复用的公共层。安全领域也出现了 Agent 化应用：`shannon` 把 AI 渗透测试做成一整套可执行 exploit 的流水线。主题搜索侧，RAG、记忆、知识图谱仍在快速扩围，Agent 可见性与记忆持久化成为两个投资热点。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | ⭐0（+1524 今日） | 本地插件把工具输出移出编码 Agent 的上下文窗口，使用沙箱和 SQLite FTS5 搜索，宣称上下文中的字节数减少 99%，兼容 Claude Code、Codex、Gemini CLI、Copilot CLI 等 10+ 个 harness，零遥测 |
| [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) | ⭐0（+553 今日） | 覆盖数百个模型和供应商，用一条命令判断哪些模型能在你的硬件上运行——本地部署选型工具 |
| [openai/skills](https://github.com/openai/skills) | ⭐0（+99 今日） | OpenAI 官方发布的 Codex Skills 目录，Agent 的「技能包」正被当作独立的资产管理 |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | ⭐0（+500 今日） | 在终端、IDE、手机和浏览器原生会话中免费使用 Claude Code、Codex、Antigravity、Pi、OpenCode 等 12+ 个 harness，宣称 1.3B+ 免费 tokens |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐126,687 | 为编码 Agent 提供 Skill 和本地代理：回答更短、工具输出更小，但每段原文都可还原 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,062 | 在工具输出、日志、文件和 RAG 片段进入 LLM 之前进行压缩，在回答相同的前提下，编码 Agent 可节省 20% token，JSON 可节省 60–95%；提供库、代理和 MCP server 三种形态 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,193 | 本地模型运行与分发工具，已覆盖 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐220,258 | 面向 Agent 的网络数据获取基础设施，提供抓取和知识库能力 |

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

| 项目 | Stars | 说明 |
|---|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐272,047（+676 今日） | 「随你一起成长的 Agent」，同时出现在今日 Trending 和 topic 搜索榜中，也是唯一双榜项目 |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | ⭐0（+672 今日） | AI 渗透测试 Agent：分析源码、识别攻击向量，并执行真实 exploit 来验证 Web 应用和 API 漏洞 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐322,728 | 针对 Agent harness 的性能优化系统，聚合 Skills、instincts、记忆、安全以及 research-first 开发范式，支持 Claude Code、Codex、OpenCode 和 Cursor |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,046 | 在同一协作工作区中构建 Agentic 工作流和 RAG 流水线，支持云、VPC 和自托管部署 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐150,786 | 定位为「agent engineering platform」 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐188,512 | 由多名 AI 专家组成团队，负责研究、内容、销售和运营，同时提供托管平台与自托管两种形态 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐120,233 | 用一个 CLI 让 Agent 阅读并搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，且不产生 API 费用 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐88,398 | 开源求职 Agent：扫描职位板，按 1–5 分对照简历给出评分，定制 ATS 友好简历与求职信，并做面试准备和投递追踪 |

### 📦 AI 应用（具体产品、垂直场景）

| 项目 | Stars | 说明 |
|---|---|---|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | ⭐0（+2731 今日） | HeyGen 开源 AI 视频编辑器：可以编辑自有素材，也可以用 Claude Code、Codex 或免费 Studio 应用创建或重制任意视频；用 HTML 编写，再渲染成 MP4——今日 Trending 榜首 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐84,586 | 把文档或主题生成原生 PowerPoint 文件，包含原生形状、转场、动画、数据图表、演讲备注音频旁白，并支持用户自己的 .pptx 模板 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐126,313 | 面向 Agentic 金融研究框架 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐77,330 | 由 LLM 驱动的多市场股票智能分析系统：聚合多源行情、实时新闻，提供决策看板并自动推送，支持零成本定时运行 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐149,138 | 根据主题或关键词，通过自动化 AI 工作流一键生成高清短视频 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐148,067 | 100+ AI Agent、Agent Skills 与 RAG 应用合集 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | ⭐180,013 | 前身是 Awesome ChatGPT Prompts 的社区 prompt 共享平台，支持免费自托管以保证隐私 |

### 🧠 大模型/训练（模型权重、训练框架、微调工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐169,810 | 定义文本、视觉、音频和多模态 SOTA 模型的框架，同时支持推理与训练 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐201,332 | 开源机器学习框架 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐105,982 | 在 Python 中提供张量计算和动态神经网络，并支持 GPU 加速 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐76,916 | 「两小时从 0 训出 64M 大模型」——低成本端到端训练教学项目和可复现管线 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐109,961 | 用 PyTorch 从零逐步实现一个类 ChatGPT 的 LLM |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | ⭐83,227 | AI 工程化实践教程（learn / build / ship） |
| [openai/openai-cookbook](https://github.com/openai/openai-cookbook) | ⭐0（+70 今日） | OpenAI API 的示例与指南（今日仍进入 Trending 榜单） |

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐160,815 | 把任意代码库以及文档、SQL schema、配置和 PDF 转成可查询知识图谱：本地确定性 AST 解析、每条边都可解释、不使用向量库，并提供面向 Claude Code、Cursor、Codex 和 Gemini CLI 的 /graphify skill |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐122,876 | 实现跨会话的 Agent 持久记忆：捕获会话全过程，用 AI 压缩后，在后续会话注入相关上下文；支持 Claude Code、Codex、Gemini、Hermes、Copilot、OpenCode 等 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,478 | 面向 AI Agent 和应用的即插即用记忆层，记忆上下文可持久保存，定位为面向生产环境 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,539 | 定位为「agent-native database」：从 RAG 引擎扩展成上下文基础设施 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐88,985 | 为 AI Agent 提供网页抓取、抽取和搜索；包含 Apache-2.0 开源爬虫与托管云 API |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,043 | 用户友好的 AI 界面（支持 Ollama、OpenAI API 等） |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐69,216 | 本地优先的「自有智能」Agent 与知识库一体化方案 |

---

## 3. 趋势信号分析

**上下文治理正在成为独立的基础设施层。** 今日最明确的信号是，`context-mode`（+1524）、`headroom`、`caveman` 这三个项目从「把工具输出移出窗口」「压缩后再传入」「缩短回答但保留原文可还原」三个角度，共同处理同一个问题：Agent 的上下文预算。这与 `claude-mem`、`mem0` 的持久记忆方向正好互补：**省 token 和记上下文已成为编码 Agent 生态中的两类基础设施**。在 `openai/skills`、`ECC`、`free-claude-code` 等项目的推动下，**Skills 和 prompt 正成为可以在多个 harness 之间流动的公共资产**；单一 harness 的锁定效应正在下降，这对开发者的实际意义是：工具选型不再只取决于某个 CLI 的能力，而更取决于该工具对 Skills、记忆和压缩层接口的兼容性。

**新方向：Agent 化安全。** `shannon`（+672）是第一梯队中少见的「AI 渗透测试 + 真实 exploit 执行」项目，说明 Agent 正从写代码和做内容，扩展到具备攻击面的验证性工作。

**视频与交付物生成正在成为热点。** `hyperframes`（+2731，用 HTML 渲染 MP4，并可直接纳入 Claude Code 和 Codex 工作流）与 `ppt-master`（生成原生 PPTX）代表同一趋势：Agent 的输出正从「文本回答」升级为「成品文件」，并且直接复用编码 Agent 的执行链路。垂直金融应用（`TradingAgents`、`daily_stock_analysis`）也在同步升温。

注：数据本身未包含大模型发布或行业事件信息，因此无法将上述热度与具体发布事件建立因果关联。

---

## 4. 社区关注热点

- **同时接受多个 harness 的编码 Agent 工具层**：`context-mode` 和 `free-claude-code` 都明确支持 10+ 个 Agent harness。应优先关注那些把自身的上下文管理逻辑做成与 harness 无关插件的项目，这样可避免工具绑定到某一个 CLI 上。
- **[mksglu/context-mode](https://github.com/mksglu/context-mode)（+1524）**：它今日新增 stars 数第二高，并且面向一个明确可量化的痛点：上下文中的字节数减少 99%。它还带有沙箱和 SQLite FTS5 检索，值得作为 Agent 工具链的基础组件进行实测。
- **[KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon)（+672）**：它把静态代码分析和真实 exploit 执行结合起来做渗透测试，可用于在上线前验证攻击面；这是 Agent 进入安全左移场景的早期样本。
- **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（+2731）**：视频生成领域少见的「开源编辑器 + 由代码驱动渲染」工作方式，验证了 HTML→MP4 这条 Agent 友好的管线，可直接嵌入编码 Agent 工作流。
- **知识图谱式检索与向量库形成并行路线**：`graphify` 明确采用「无向量库、确定性 AST 解析、边可解释」方案，与 `mem0`、`ragflow` 等向量检索和记忆路线并存，对于代码库和结构化数据问答，它可能带来更低的幻觉率和更强的可审计性，值得纳入对比测试。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*