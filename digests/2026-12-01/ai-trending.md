# AI 开源趋势日报 2026-12-01

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-01 16:05 UTC

---

# AI 开源趋势日报 · 2026-12-01

## 1. 今日速览

今日热榜的绝对主线是 **"Agent Skills"生态**：Claude Code skill 打包、跨编码代理（Claude Code / Codex / Cursor / Gemini CLI / Copilot）通用的技能库、以及配套的检索与压缩工具集中登榜。第二条主线是**代理降本增效**——token 压缩、持久记忆、工具输出裁剪类项目同时活跃。第三条是**垂直场景 AI 应用**快速产品化，从短视频剪辑到求职、股票分析、PPT 生成均有代表项目。基础框架层（TensorFlow、PyTorch、Transformers、Ollama 等）继续以存量规模占据主题搜索榜首，但今日增量热度明显偏向代理周边。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具

- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** [C++] ⭐— (+165 today)
  开源 AI 推理优化与部署工具包，是今日热榜中少见的"底层推理引擎"类项目，反映端侧/部署侧需求仍在持续。
- **[cursor/plugins](https://github.com/cursor/plugins)** [TypeScript] ⭐— (+231 today)
  Cursor 插件规范与官方插件，代表 AI 编码工具开始走向可扩展的插件生态。
- **[ollama/ollama](https://github.com/ollama/ollama)** [Go] ⭐188.7k
  本地模型运行入口，覆盖 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等，仍是本地推理的事实标准之一。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** [Python] ⭐169.5k
  文本/视觉/音频/多模态模型的模型定义框架，训练与推理通用。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** [Go] ⭐124.2k
  面向编码代理的 token 压缩 Skill + 本地代理，缩短回答与工具输出，且原文可恢复。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** [Python] ⭐81.2k
  在内容进入 LLM 前压缩工具输出、日志、文件与 RAG 分块，宣称编码代理省 20% token、JSON 省 60–95%。

### 🤖 AI 智能体/工作流

- **[obra/superpowers](https://github.com/obra/superpowers)** [Shell] ⭐— (+1020 today)
  今日新增第二高的项目：一套可落地的 agentic skills 框架与软件开发方法论。
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** [Python] ⭐— (+617 today)
  主张"让所有软件 Agent-Native"，通过 CLI-Hub 把命令行工具接入代理，是今日较新的方向信号。
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** [TypeScript] ⭐— (+468 today)
  Google Labs 出品、遵循 Agent Skills 开放标准的技能库，适配 Antigravity、Gemini CLI、Claude Code、Cursor。
- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** [JavaScript] ⭐314.3k
  代理 harness 性能优化系统，整合技能、本能、记忆、安全与研究优先开发，跨 Claude Code / Codex / Opencode / Cursor。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** [Python] ⭐267.5k
  "与你共同成长的代理"，是主题搜索中星数最高的代理框架类项目。
- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** [Python] ⭐150.2k
  定位为"agent engineering platform"的代理工程平台。
- **[browser-use/browser-use](https://github.com/browser-use/browser-use)** [Python] ⭐122.5k
  开源浏览器代理基础设施。
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** [Python] ⭐— (+316 today)
  面向 CI/CD 可靠性的开源代理，代表 agent 向运维场景延伸。

### 📦 AI 应用

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** [Python] ⭐— (+796 today)
  本地优先的开源 AI 视频剪辑工具 + MCP server，长视频自动切成短视频并生成字幕/封面/文案，对标 OpusClip。
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** [HTML] ⭐— (+893 today)
  面向 Claude Code、Codex、Copilot、Cursor 等的编辑器级图表设计技能，52 种图表类型，纯 HTML+SVG 输出。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** [Python] ⭐— (+754 today)
  跨 Reddit、X、YouTube、HN、Polymarket 与网页做主题调研并产出有依据摘要的代理技能。
- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** [Python] ⭐— (+1590 today)
  今日新增 star 最高：面向漏洞挖掘与外网红队的 Claude Code 技能包，含 85 个技能、16 个斜杠命令、681 条已披露报告模式。
- **[mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance)** [Shell] ⭐— (+569 today)
  应用商店合规 playbook 与预提交守卫，128 条拒绝模式、117 个监管截止日期，并提供给 AI 编码代理的技能。
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** [Python] ⭐147.1k
  按主题/关键词一键生成高清短视频的 AI 自动化工作流。
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** [JavaScript] ⭐85.9k
  开源 AI 求职代理：扫描职位、按 CV 打分、定制简历与求职信，可在 Codex/OpenCode 或作为 Claude Code 插件本地运行。
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** [Python] ⭐81.7k
  把文档或主题转成原生 PowerPoint 演示文稿，支持原生形状、转场、动画与图表。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** [Python] ⭐74.2k (+696 today)
  "两小时从 0 训出 64M 大模型"，同时出现在 Trending 与 llm-model 主题中，是低门槛训练教学的代表。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** [Jupyter Notebook] ⭐109.4k
  用 PyTorch 从零逐步实现类 ChatGPT 的 LLM。
- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** [C++] ⭐201.9k
  通用开源机器学习框架，主题搜索星数第一。
- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** [Python] ⭐105.8k
  GPU 加速的张量与动态神经网络框架，训练侧主力。
- **[keras-team/keras](https://github.com/keras-team/keras)** [Python] ⭐64.5k · **[scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn)** [Python] ⭐68.4k
  高阶深度学习 API 与经典机器学习库，构成教学/入门侧的稳定基座。

### 🔍 RAG/知识库

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** [TypeScript] ⭐214.3k (+814 today)
  同时登上 Trending 与 llm 主题：为代理接入网页与 Alexandria 知识库的"知识基础设施"。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** [Python] ⭐155.8k
  把代码库、文档、SQL schema、配置与 PDF 转成可查询知识图谱，采用本地确定性 AST 解析、不用向量库。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** [TypeScript] ⭐121.1k
  跨会话持久上下文：捕获代理会话、AI 压缩后回注，兼容 Claude Code、Codex、Gemini、Hermes、Copilot、OpenCode 等。
- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** [Go] ⭐95.0k
  自称"agent-native database"，从 RAG 引擎演进为上下文基础设施。
- **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** [Python] ⭐88.3k
  Apache-2.0 爬虫，支撑托管版抓取/抽取/搜索 API，可自托管。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** [Python] ⭐69.9k
  面向 AI 代理的即插即用记忆层，主打生产可用。
- **[langgenius/dify](https://github.com/langgenius/dify)** [Python] ⭐162.2k
  在一个协作工作区内构建 Agentic 工作流与 RAG 流水线，云/VPC/自托管均可。
- **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** [Python] ⭐64.8k
  终身个性化辅导方向的 RAG 应用。

> 说明：以上 stars 数据严格取自所给材料；Trending 榜中 `nginx/nginx`、`toeverything/AFFiNE`、`XiaoYouChR/Ghost-Downloader-3` 判定为非 AI 项目，已略去。

---

## 3. 趋势信号分析

今日最明显的爆发点是 **Agent Skills 的标准化与商品化**。多款项目以"技能包"形态出现，并显式声明兼容 Claude Code / Codex / Cursor / Gemini CLI / Copilot，说明技能正在从单一工具的私有扩展走向跨代理的可移植资产——`google-labs-code/stitch-skills` 明确强调 Agent Skills 开放标准，是最值得留意的信号。

第二个方向是**代理运行成本工程**首次集体登榜：`caveman`、`headroom`、`claude-mem` 分别从输出压缩、内容压缩、跨会话记忆三个角度攻击同一问题（上下文与 token 开销），这是从"能跑"转向"跑得起、跑得久"的成熟化标志。

第三个新面孔是 **"让软件 Agent-Native"**（`CLI-Anything`）与**代理基础设施向运维延伸**（`opensre`）。应用层则呈现强垂直化：视频剪辑（`autoclip`）、求职（`career-ops`）、PPT（`ppt-master`）、股票（`daily_stock_analysis`）几乎都采用"本地运行 + 代理技能/MCP"的交付形态。基础模型侧今日无新模型权重登榜，热点集中在上层编排与工具链。

---

## 4. 社区关注热点

- **Agent Skills 开放标准与跨代理兼容**：`google-labs-code/stitch-skills`、`obra/superpowers`、`affaan-m/ECC` 三者指向同一问题——技能如何一次编写、多代理复用，值得优先评估。
- **代理 token/上下文成本控制**：`JuliusBrussee/caveman` 与 `headroomlabs-ai/headroom` 提供可量化的压缩收益，是当前接入成本最低的提效手段。
- **跨会话持久记忆**：`thedotmack/claude-mem`、`mem0ai/mem0` 代表"上下文基础设施"这一独立品类正在成形。
- **MCP 作为应用交付界面**：`zhouxiaoka/autoclip`、`google-labs-code/stitch-skills` 均以 MCP server/技能形式暴露能力，垂直工具正通过 MCP 接入代理生态。
- **低门槛训练教学仍具热度**：`jingyaogong/minimind`（64M 模型两小时训练）与 `rasbt/LLMs-from-scratch` 说明"从零复现"类内容对开发者仍有强吸引力。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*