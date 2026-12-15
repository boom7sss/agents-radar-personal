# AI 开源趋势日报 2026-12-15

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-15 10:58 UTC

---

# AI 开源趋势日报 · 2026-12-15

> 数据口径：GitHub Trending 今日实时榜（11 项）+ GitHub Search API AI 主题 7 日活跃仓库（36 项，已去重）。Trending 榜中 horizon（Minecraft 重写）、Hentai-Park（成人内容客户端）、rusty-teams（Teams 客户端）与 AI 无关，已略去。

---

## 1. 今日速览

今日最显著的信号是“Agent 上下文治理”成为独立赛道：`context-mode`、`headroom`、`claude-mem`、`graphify` 分别从工具输出沙箱、token 压缩、跨会话记忆、代码知识图谱四个角度切入同一痛点。其次，Agent Skills 工程化仍在快速升温，`obra/superpowers`、`mattpocock/skills`、`affaan-m/ECC` 已把“技能+记忆+方法论”打包成可安装的 harness 层。垂直 Agent 开始落地到具体职业场景——红队渗透（Decepticon）、求职（career-ops）、金融（TradingAgents、daily_stock_analysis）。大厂动作集中在插件与视频生成：`openai/plugins` 首次登榜，HeyGen 开源 AI 视频编辑器 `hyperframes` 以 +1514 星位列次席。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架 / SDK / 推理引擎 / 开发工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | ⭐0（**+1527 今日**） | 本地插件，用沙箱 + SQLite FTS5 检索把工具输出挡在编码 Agent 的上下文窗口之外，宣称上下文字节数减少 99%，兼容 Claude Code、Codex、Gemini CLI 等 10+ Agent，零遥测。今日榜最强 AI 增量。 |
| [openai/plugins](https://github.com/openai/plugins) | ⭐0（+62 今日） | OpenAI 官方插件仓库，今日首次进入 Trending，是观察其 Agent 扩展生态官方接口形态的入口。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,220 | Go 写的本地模型运行时，已覆盖 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等模型族，仍是本地推理的事实入口。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,100 | 在工具输出/日志/RAG 分块进入 LLM 前做压缩：编码 Agent 省 20% token，JSON 省 60–95%。提供 Library、Proxy、MCP Server 三种接入形态。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,023 | Apache-2.0 爬虫本体，同时支撑官方托管 Cloud（每月 1000 credits 免费），是 Agent 网页取数的常用底座。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | ⭐123,552 | 面向 AI Agent 的隐身浏览器基础设施，自称在 Stealth Bench V2 上以 90.5% 通过率位列 7 个方案第一。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐200,136 | 通用 ML 框架，作为长尾基线数据参考。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐106,002 | Python 动态神经网络框架，与 TF 同为基线。 |

### 🤖 AI 智能体 / 工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐272,556（**+671 今日**） | “The agent that grows with you”，同时出现在 Trending 与 topic 榜，是今日少见的模型厂商自研 Agent 开源项。 |
| [obra/superpowers](https://github.com/obra/superpowers) | ⭐0（**+589 今日**） | Shell 实现的 Agentic Skills 框架 + 软件开发方法论，主打“能跑通”的技能集合，与今日 Skills 类项目形成呼应。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | ⭐0（**+904 今日**） | 作者直接从自己的 `.agents` 目录开源的技能集，反映个人 Agent 配置正在成为可分发资产。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐323,114 | Agent harness 性能优化系统：Skills、instincts、memory、security 与 research-first 开发流，覆盖 Claude Code、Codex、Cursor 等。 |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,096 | Agentic 工作流 + RAG 流水线一体化平台，支持云/VPC/自托管，是企业从原型到生产的主力选项。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐150,820 | 自我定位为“agent engineering platform”，仍是 Agent 工程化默认起点。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐188,516 | 提供托管平台或自托管双模式，转向“AI 专家团队”式工作负载（研究、内容、销售、运营）。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐120,463 | 一个 CLI 让 Agent 读取/搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，零 API 费用。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐161,156 | 把任意代码库连同文档、SQL schema、配置、PDF 转成可查询知识图谱；本地确定性 AST 解析、边可解释、不用向量库。 |

### 📦 AI 应用（垂直场景产品）

| 项目 | Stars | 说明 |
|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | ⭐0（**+1689 今日**） | 今日 Trending 冠军，自主红队渗透测试 Agent；安全领域的 Autonomous Hacking Agent 首次登顶，属高关注度方向。 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | ⭐0（**+1514 今日**） | HeyGen 开源的 AI 视频编辑器：写 HTML、渲染 MP4，可用 Claude Code / Codex 驱动或使用免费 Studio 应用，支持编辑自有素材与重制视频。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐88,652 | 开源 AI 求职 Agent：扫描职位板、按简历 1–5 分打分、定制 ATS 友好简历与求职信、面试准备与投递追踪；本地运行于 Codex/OpenCode 或作为 Claude Code 插件，最终提交由人点按。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐84,778 | 把文档或主题转成原生 PowerPoint：真实形状、转场动画、数据图表、演讲者备注生成语音旁白，支持自有 .pptx 模板。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐77,362 | LLM 驱动的多市场股票分析系统：多源行情、实时新闻、决策看板、自动推送，支持零成本定时运行。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐126,395 | “Towards Agentic Finance Research”，面向金融研究的多智能体框架。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐149,244 | 输入主题或关键词，用 LLM + 自动化工作流一键生成高清短视频。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,110 | 友好的 AI 交互界面，兼容 Ollama、OpenAI API 等后端。 |

### 🧠 大模型 / 训练

| 项目 | Stars | 说明 |
|---|---|---|
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | ⭐0（+321 今日） | 面向“金融市场语言”的基座模型，是今日 Trending 中唯一的基础模型类项目。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐169,844 | 文本/视觉/音频/多模态的模型定义框架，同时覆盖推理与训练。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,032 | “两小时从 0 训出你的 64M 大模型”，完整的从零训练教学链路。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,009 | 用 PyTorch 逐步实现类 ChatGPT 的 LLM。 |
| [microsoft/AI-For-Beginners](https://github.com/microsoft/AI-For-Beginners) | ⭐71,858 | 12 周 24 课的 AI 入门课程（对比 [ML-For-Beginners](https://github.com/microsoft/ML-For-Beginners) ⭐92,829 的经典 ML 课程）。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | ⭐83,273 | AI 工程化学习路径，“Learn it. Build it. Ship it.” |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) | ⭐89,983 | 中文教程《从零开始构建智能体》，Agent 原理与实践。 |

### 🔍 RAG / 知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐122,970 | 跨会话持久上下文：捕获 Agent 会话行为、用 AI 压缩、再把相关上下文注入未来会话；已支持 Claude Code、Codex、Gemini、Hermes、Copilot 等。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,514 | “The Memory Layer for AI Agents”，可插拔的生产级记忆基础设施。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,552 | 自称已从 RAG 引擎演化为“agent-native database”，定位上下文基础设施。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐220,551 | 面向 Agent 的知识基础设施：连接网页，并接入其 Alexandria 资料库。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐148,141 | 100+ AI Agents、Agent Skills 与 RAG 应用集合，免费开源。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐69,257 | 本地优先的全能 Agent 体验，“Own your intelligence”路线。 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | ⭐180,072 | 原 Awesome ChatGPT Prompts，社区 Prompt 分享与自托管方案。 |

---

## 3. 趋势信号分析

今天最集中的爆发点在**“上下文经济学”**：`context-mode`（+1527）与 `headroom`、`graphify`、`claude-mem` 虽分属沙箱隔离、token 压缩、结构化图谱、跨会话记忆四种技术路径，但解决的是同一约束——Agent 上下文窗口成本与污染。这已从零散脚本成长为可被多次押注的独立品类。第二股力量是 **Agent Skills 的资产化**，`superpowers`（+589）、`mattpocock/skills`（+904）与 `ECC` 显示“技能包 + 方法论 + 记忆/安全”正被打包为跨 Claude Code、Codex、Cursor 的 harness 中间层，个人 `.agents` 目录开始公开分发。第三，**垂直职业 Agent 成型**：红队（Decepticon +1689 居首）、求职（career-ops）、投研（TradingAgents、daily_stock_analysis），共同特征是“人工保留最终动作、机器负责前期检索与打分”。技术栈上，Rust/Go 在推理与客户端侧增多（ollama、ragflow、rusty-teams 类），而 Skills 类项目多为 Shell 轻量形态。视频生成仍是最强消费级引子：HeyGen 以 +1514 星开源编辑器并借力 Claude Code 作为创作入口。

---

## 4. 社区关注热点

- **上下文治理工具链**：`context-mode` + `headroom` + `graphify` + `claude-mem` 同日出镜，建议按“隔离/压缩/结构化/记忆”四层选型评估，重点看与自身 Agent 客户端的兼容列表与是否零遥测。
- **Agent Skills 与 harness 中间层**：`obra/superpowers`、`mattpocock/skills`、`affaan-m/ECC` 正在定义跨 Agent 可移植的技能格式，值得提前跟进以规避厂商锁定。
- **HeyGen hyperframes 的“HTML → MP4”范式**：把视频渲染交给代码生成，切入点是 Claude Code / Codex 作为创作入口，对内容管线团队有直接参考价值。
- **安全类自主 Agent 的可信度问题**：`Decepticon` 登顶但描述仅为一句“Autonomous Hacking Agent for Red Team”，缺少权限边界与制动机制说明，落地前需自评风险。
- **金融/投研 Agent 的“零成本定时运行”模式**：`daily_stock_analysis`、`TradingAgents`、`Kronos` 形成模型—框架—应用三层，适合作为垂直 Agent 工程实践样本，注意其输出不构成投资建议。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*