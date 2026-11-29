# AI 开源趋势日报 2026-11-29

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-29 18:43 UTC

---

# AI 开源趋势日报（2026-11-29）

## 1. 今日速览

今日热榜最显著的信号是**"Agent Skills（智能体技能包）"生态的集体爆发**：Claude Code、Stitch、Cursor 等多个技能库同时上榜，反映出社区正从"造 Agent 框架"转向"为已有 Agent 补充垂直能力"。与此同时，**Token 节省与记忆持久化**成为新的核心痛点——caveman、headroom、claude-mem 等项目直接瞄准降低 Agent 调用成本和上下文丢失问题。Trending 榜中 AI 项目占比虽高，但多为围绕编码 Agent 的周边工具，纯模型/训练方向热度相对集中在老牌教程类项目（minimind、LLMs-from-scratch）。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** ⭐212,801（+657 today）
  为 Agent 提供网页搜索、抓取与 550+ 数据源访问的知识基础设施，是 Agent 获取外部信息的常用底座。
- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** ⭐暂无（+100 today）
  英特尔开源的 AI 推理优化与部署工具包，面向端侧/异构硬件推理落地。
- **[cursor/plugins](https://github.com/cursor/plugins)** ⭐暂无（+177 today）
  Cursor 官方插件规范与插件库，标志着编码 Agent 生态开始标准化扩展接口。
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** ⭐暂无（+329 today）
  面向 Stitch MCP server 的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity、Gemini CLI、Claude Code、Cursor 等。
- **[ollama/ollama](https://github.com/ollama/ollama)** ⭐188,514
  本地运行主流开源模型的通用入口，支持 Inkling、Kimi、GLM、DeepSeek、Qwen、Gemma 等。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** ⭐123,679
  面向编码 Agent 的技能 + 本地代理，压缩回答与工具输出以节省 token，并保证原文可恢复。

### 🤖 AI 智能体/工作流

- **[obra/superpowers](https://github.com/obra/superpowers)** ⭐暂无（+825 today）
  Agent 技能框架与软件开发方法论，今日 Trending 高居前列，代表"技能化开发流程"路线。
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** ⭐暂无（+617 today）
  主张"让所有软件 Agent-Native"，将 CLI 作为 Agent 与软件交互的统一接口，并配套 CLI-Hub。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** ⭐266,969
  NousResearch 的"与你共同成长"的 Agent 项目，社区体量庞大。
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** ⭐312,880
  Agent harness 性能优化系统，覆盖技能、记忆、安全与研究优先开发，兼容 Claude Code、Codex、Cursor 等。
- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** ⭐150,146
  Agent 工程平台，仍是构建 Agent 应用的主流框架之一。
- **[browser-use/browser-use](https://github.com/browser-use/browser-use)** ⭐122,342
  AI 浏览器 Agent 的开源 Python 库，并提供托管浏览器与 Agent API。
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** ⭐暂无（+308 today）
  开源 CI/CD 可靠性 Agent，把 Agent 能力引入运维/交付场景。
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** ⭐暂无（+1219 today）
  面向漏洞挖掘与红队工作的 Claude Code 技能包（85 个技能、16 个 slash 命令），今日 Trending 新增 stars 最高。

### 📦 AI 应用

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** ⭐暂无（+559 today）
  本地优先的开源 AI 视频剪辑工具（OpusClip 替代），长视频自动剪辑成短视频并生成字幕、封面与文案，附 MCP server。
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** ⭐146,525
  基于大模型与自动化工作流，按主题/关键词一键生成高清短视频。
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** ⭐85,499
  开源 AI 求职 Agent，按 CV 对职位打 1–5 分、定制简历与求职信，可在 Codex/OpenCode 等本地运行。
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** ⭐81,180
  将文档或主题转为原生 PowerPoint（原生形状、动画、图表、旁白），支持自定义模板。
- **[ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)** ⭐75,332
  LLM 驱动的多市场股票分析系统，含行情、新闻、看板与自动推送，支持零成本定时运行。
- **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** ⭐124,116
  面向智能体金融研究的 TradingAgents 项目。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** ⭐暂无（+556 today）
  跨 Reddit、X、YouTube、HN、Polymarket 等平台研究任意主题并生成有据可依摘要的 Agent 技能。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** ⭐72,902（+355 today）
  两小时从零训练 64M 小模型，同日进入 Trending 与 llm-model 主题，是入门训练的最佳实践之一。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** ⭐169,377
  文本、视觉、音频、多模态模型的定义框架，覆盖推理与训练。
- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** ⭐201,834
  老牌开源机器学习框架。
- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** ⭐105,744
  Python 张量与动态神经网络框架，GPU 加速能力强。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** ⭐109,280
  用 PyTorch 一步步实现类 ChatGPT 的 LLM，长期作为系统学习训练原理的标杆教程。

### 🔍 RAG/知识库

- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** ⭐94,901
  自称"Agent 原生数据库"的 RAG 引擎，已从检索增强扩展为上下文基础设施。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** ⭐120,611
  跨会话持久化 Agent 上下文，压缩会话内容并回注相关上下文，兼容 Claude Code、Codex、Gemini 等。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** ⭐69,630
  面向 AI Agent 的即插即用记忆层，面向生产环境。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** ⭐154,917
  将代码库、文档、SQL schema、配置、PDF 转成可查询知识图谱，本地确定性 AST 解析、不用向量库。
- **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** ⭐88,128
  面向 AI Agent 的托管抓取/抽取/搜索 API，仓库本体为 Apache-2.0 爬虫，可自托管。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** ⭐81,135
  在进入 LLM 前压缩工具输出、日志、文件与 RAG 分块，宣称编码 Agent 省 20% token、JSON 省 60–95%。
- **[Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)** ⭐68,757
  本地优先的一体化 Agent 体验，强调"自有智能"。

---

## 3. 趋势信号分析

今日最强烈的信号是**Agent Skills 层正在成为独立赛道**：Claude-BugHunter（+1219）、superpowers（+825）、last30days-skill（+556）、diagram-design（+532）、stitch-skills（+329）等多款"技能包/方法论"同日登榜，说明社区竞争焦点已从"造 Agent"转向"给现有编码 Agent 装上垂直能力"，并开始出现 Agent Skills 开放标准与跨工具兼容（Antigravity、Gemini CLI、Claude Code、Cursor）。第二条主线是**上下文经济学**——caveman、headroom、claude-mem、mem0 分别从输出压缩、RAG 压缩、跨会话记忆切入，直指 token 成本与上下文丢失两大痛点。第三，**垂直场景 Agent 化**明显加速：安全红队、CI/CD 可靠性、求职、股票分析、视频剪辑（autoclip）、PPT 生成均以 Agent/技能形态落地。训练侧热度仍集中在 minimind 与 LLMs-from-scratch 这类低成本教学项目，未见新模型权重类项目登榜。

---

## 4. 社区关注热点

- **Agent Skills 标准化**：stitch-skills 明确遵循 Agent Skills 开放标准，cursor/plugins 推出官方插件规范——值得关注"技能"是否会形成类似 MCP 的跨工具互操作层。
- **Token 压缩与记忆持久化**：caveman、headroom、claude-mem 三线并进，是当前 Agent 成本与体验优化最直接的抓手，适合优先评估接入。
- **Claude-BugHunter**：单日 +1219 stars 为今日 Trending 之首，将 681 条披露报告模式与攻击矩阵打成技能包，安全方向 Agent 化的标志性项目。
- **CLI-Anything**：提出"让所有软件 Agent-Native"并以 CLI 为统一接口，若成立可能重塑 Agent 与本地软件的交互方式。
- **Graphify**：以确定性 AST 解析替代向量库构建代码知识图谱，为代码库 RAG 提供了"非向量"的另一条技术路线。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*