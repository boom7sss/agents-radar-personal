# AI 开源趋势日报 2026-11-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-30 23:26 UTC

---

# AI 开源趋势日报（2026-11-30）

## 1. 今日速览

今日热榜的核心信号是“Agent Skills 生态”的集体爆发：Claude Code 技能包、Stitch MCP 技能库、agentic 方法论框架、AI 编码代理合规工具等多个“技能”类项目同日上榜，说明社区关注点正从“模型能力”转向“代理的可编程化工作流”。与之并行的是 Agent 上下文与知识基础设施的持续升温（crawl4ai、crawl4ai 类爬取、记忆层、知识图谱、token 压缩）。入门与轻量化方向同样活跃——2 小时训练 64M 小模型、从零学 AI 工程化教程获得大量关注，反映“可自持、低成本”仍是强需求。值得注意的是，多项 Trending 项目依赖同类 AI 编码代理（Claude Code、Cursor、Codex、Gemini CLI）进行分发，AI CLI 正在成为新的软件分发渠道。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

- **[obra/superpowers](https://github.com/obra/superpowers)** ⭐0（+910 today）[Shell]
  Agentic 技能框架与软件开发方法论，今日热榜社区关注度最高的“技能编排”项目之一。
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** ⭐0（+724 today）[Python]
  主打“让所有软件 Agent-Native”，为软件提供面向代理的 CLI 接入层。
- **[ollama/ollama](https://github.com/ollama/ollama)** ⭐188,648 [Go]
  本地模型运行的事实标准入口，支持 Kimi、GLM、DeepSeek、Qwen、Gemma 等主流开源模型。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** ⭐169,440 [Python]
  文本/视觉/音频/多模态模型的模型定义框架，推理与训练一体。
- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** ⭐0（+144 today）[C++]
  AI 推理优化与部署工具包，今日上榜的少数“部署侧”基础设施项目。
- **[cursor/plugins](https://github.com/cursor/plugins)** ⭐0（+249 today）[TypeScript]
  Cursor 插件规范与官方插件，标志 AI 编辑器开始建立插件生态标准。

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** ⭐0（+1514 today）[Python]
  今日新增 stars 最高的项目：85 个技能、16 个斜杠命令、681 个披露报告模式，面向漏洞挖掘与外部红队工作。
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** ⭐0（+571 today）[TypeScript]
  基于 Agent Skills 开放标准的技能库，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** ⭐0（+768 today）[Python]
  跨 Reddit、X、YouTube、HN、Polymarket 的研究型 Agent 技能，输出有依据的综述。
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** ⭐0（+319 today）[Python]
  面向 CI/CD 可靠性的开源运维 Agent。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ⭐267,277 [Python]
  强调“随使用成长”的 Agent 框架。
- **[langgenius/dify](https://github.com/langgenius/dify)** ⭐162,175 [Python]
  Agentic 工作流 + RAG 流水线的一体化协作平台，可从原型直通生产。
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** ⭐313,659 [JavaScript]
  Agent harness 性能优化系统：技能、本能、记忆、安全与研究优先开发，覆盖多个主流编码代理。

### 📦 AI 应用（具体应用产品、垂直场景解决方案）

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** ⭐0（+737 today）[Python]
  OpusClip 的开源替代，本地优先的 AI 长视频自动剪辑 + MCP server，适配抖音/小红书/TikTok/Reels。
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** ⭐0（+685 today）[HTML]
  面向多个编码代理的编辑级图表设计技能，52 种图表类型，自包含 HTML+SVG。
- **[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** ⭐0（+539 today）[Shell]
  应用商店合规手册 + 预提交检查，含 128 个拒审模式与 117 个监管截止日期（含 EU AI Act、COPPA）。
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** ⭐146,895 [Python]
  按主题/关键词一键生成高清短视频的自动化 AI 工作流。
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** ⭐85,775 [JavaScript]
  AI 求职 Agent：扫描职位、按 CV 打分、定制简历与面试准备，本地运行。
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** ⭐75,505 [Python]
  LLM 驱动的多市场股票分析系统，含决策看板与自动推送。
- **[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)** ⭐0（+535 today）[TypeScript]
  隐私优先的开源知识库，融合规划、整理与创作。

> 说明：Trending 榜中 [nginx/nginx](https://github.com/nginx/nginx) 与 [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) 为通用基础设施/下载工具，与 AI 无直接关联，已略去。

### 🧠 大模型/训练（模型权重、训练框架、微调工具）

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** ⭐73,656（+683 today）[Python]
  “两小时从 0 训出 64M 大模型”，同时出现在 Trending 与 llm-model 主题中，是轻量训练入门的代表。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** ⭐109,354 [Jupyter Notebook]
  用 PyTorch 一步步实现类 ChatGPT LLM 的教学项目。
- **[rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** ⭐81,267 [Python]
  AI 工程化学习路径：学、建、发布。
- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** ⭐201,880 [C++] / **[pytorch/pytorch](https://github.com/pytorch/pytorch)** ⭐105,803 [Python]
  两大主流训练框架，仍是生态基石。
- **[scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn)** ⭐68,402 [Python]
  经典机器学习库，持续作为 ML 入门与基线首选。

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** ⭐213,736（+796 today）[TypeScript]
  通过单一 API 搜索、抓取并接入 550+ 数据源，为 Agent 提供“知识基础设施”，今日同时出现在 Trending 与 llm 主题。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** ⭐120,903 [TypeScript]
  跨会话持久上下文：捕获、压缩并回注相关上下文，兼容 Claude Code、Codex、Gemini、Copilot 等。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** ⭐155,430 [Python]
  把代码库、文档、SQL schema、配置与 PDF 转为可查询知识图谱，本地确定性 AST 解析，无需向量库。
- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** ⭐94,959 [Go]
  从 RAG 引擎演进为 agent-native 上下文基础设施。
- **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** ⭐88,191 [Python]
  Apache-2.0 爬虫，同时提供面向 Agent 的托管抓取/抽取/搜索 API。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** ⭐69,754 [Python]
  面向 AI Agent 的即插即用记忆层，强调生产可用。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** ⭐81,207 [Python]
  在内容到达 LLM 前压缩工具输出、日志与 RAG 分块，JSON 场景可减少 60-95% token。

---

## 3. 趋势信号分析

今日最显著的信号是 **Agent Skills 正在成为独立的产品品类与分发渠道**。Claude-BugHunter（+1514）、superpowers（+910）、last30days-skill（+768）、diagram-design（+685）、stitch-skills（+571）、app-store-compliance（+539）均以“技能/斜杠命令”为核心形态，且普遍显式声明兼容 Claude Code、Cursor、Codex、Gemini CLI 等多个编码代理——技能跨代理通用正取代单一平台的绑定。第二类爆发方向是 **上下文工程**：claude-mem、headroom、graphify、firecrawl 分别从记忆、压缩、结构化图谱、抓取四个角度解决“Agent 如何获得可用知识”，其中 graphify 明确“不用向量库”，暗示知识图谱路线开始与向量检索路线分化。值得注意的新方向是 **agent-native 软件接口**（CLI-Anything 主张让所有软件变为代理可调用）与 **合规作为技能**（App Store 合规含 EU AI Act 截止日期追踪），后者与近期监管落地节奏直接相关。轻量化小模型训练（minimind）与从零学习路径的持续高热度，则说明社区对“可自持、低依赖”的需求未减。

---

## 4. 社区关注热点

- **Claude-BugHunter**：今日新增 stars 最高（+1514），把红队/漏洞挖掘流程产品化为技能包，是“安全 Agent 化”的强信号，值得安全方向开发者拆解其技能组织方式。
- **Agent Skills 跨代理标准**：stitch-skills 明确遵循 Agent Skills 开放标准并兼容多家编码代理，配合 cursor/plugins 的插件规范，值得跟踪“技能/插件”是否会形成事实标准。
- **上下文压缩与记忆层（headroom、claude-mem）**：直接针对 token 成本与跨会话连续性两大生产痛点，适合评估接入现有 Agent 栈。
- **graphify 的“无向量库”知识图谱路线**：以确定性 AST 解析 + 可解释边替代向量检索，对代码库问答场景是一个值得验证的替代方案。
- **CLI-Anything**：若“所有软件 Agent-Native”的接入层成立，将影响 Agent 工具调用的设计范式，建议关注其 CLI-Hub 的实际覆盖面。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*