# AI 开源趋势日报 2026-12-02

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-02 09:19 UTC

---

# AI 开源趋势日报（2026-12-02）

## 一、今日速览

今日榜单最鲜明的特征是 **“Agent Skills/技能包”生态的集中爆发**：Claude Code、Codex、Cursor 等编码智能体周围的插件、技能、方法论项目占据了 Trending 前列（superpowers、Claude-BugHunter、stitch-skills、diagram-design 等）。其次，**Agent 的上下文与成本优化**成为新战场——上下文压缩（caveman、headroom）、跨会话记忆（claude-mem、mem0）和网页知识摄取（firecrawl、crawl4ai）同时活跃。与此同时，**本地/小型化 LLM 训练**（minimind）与 **AI 视频垂直应用**（autoclip、MoneyPrinterTurbo）持续吸引增量关注。整体看，生态重心正从“造模型”转向“把模型接进真实工作流并降本增效”。

---

## 二、各维度热门项目

### 🔧 AI 基础工具（框架/SDK/推理/开发工具）

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** — ⭐214,843（+814 today）
  面向 Agent 的网页知识摄取基础设施，把网页与专有库接入智能体；今日双榜（Trending 与 llm 主题）同时出现，热度稳健。
- **[ollama/ollama](https://github.com/ollama/ollama)** — ⭐188,807
  本地一键运行 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等模型，是本地部署的事实入口。
- **[huggingface/transformers](https://github.com/huggingface/transformers)** — ⭐169,505
  文本/视觉/音频/多模态模型的定义与推理训练框架，生态底座地位稳固。
- **[cursor/plugins](https://github.com/cursor/plugins)** — ⭐0（+228 today）
  Cursor 官方插件规范与官方插件集，标志编辑器层面向“可扩展 Agent 插件”演进，今日新登榜。
- **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** — ⭐0（+164 today）
  Intel 主导的 AI 推理优化与部署工具链，边缘/端侧部署方向持续有关注度。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** — ⭐124,317
  面向编码智能体的“少 token”技能 + 本地代理，压缩回答与工具输出且原始内容可还原，直击 Agent 成本痛点。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** — ⭐81,317
  在工具输出、日志、RAG 片段进入 LLM 前做压缩（JSON 场景可减 60–95% token），提供库/代理/MCP server 三种形态。

### 🤖 AI 智能体/工作流

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)** — ⭐314,819
  面向 Claude Code、Codex、Cursor 等的 Agent harness 性能优化系统（技能、记忆、安全、研究优先开发），体量居主题榜首。
- **[obra/superpowers](https://github.com/obra/superpowers)** — ⭐0（+1022 today）
  可落地的 Agent 技能框架与软件开发方法论，今日 Trending 高热度，代表“方法论化”趋势。
- **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)** — ⭐267,629
  主打“随用户成长”的智能体，Nous Research 出品，值得关注其长期个性化路线。
- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — ⭐0（+618 today）
  主张“让所有软件 Agent-Native”的 CLI-Hub 方向，港大数据智能实验室出品，是今日新面孔。
- **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)** — ⭐150,277
  定位为“Agent 工程平台”的老牌框架，仍是构建 Agent 工作流的主流选择。
- **[browser-use/browser-use](https://github.com/browser-use/browser-use)** — ⭐122,535
  开源浏览器 Agent 基础设施，Web 自动化落地的重要底层。
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** — ⭐0（+465 today）
  Google Labs 出品的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity/Gemini CLI/Claude Code/Cursor。
- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)** — ⭐0（+314 today）
  开源 CI/CD 可靠性 Agent，把智能体引入运维可靠性场景。

### 📦 AI 应用（垂直场景）

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — ⭐0（+1587 today）
  面向漏洞挖掘与红队工作的 Claude Code 技能包（85 技能、16 命令、681 披露报告模式），今日榜单新增第一，安全垂类 Agent 化的典型。
- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** — ⭐0（+757 today）
  跨 Reddit/X/YouTube/HN/Polymarket 做主题研究并输出有据摘要的 Agent 技能，解决“实时信息调研”需求。
- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** — ⭐0（+799 today）
  本地优先的开源 OpusClip 替代，一键把长视频剪成短视频并生成字幕/封面/文案，适配抖音、小红书、TikTok 等平台。
- **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** — ⭐147,196
  依据主题/关键词一键生成高清短视频的自动化工作流，AI 内容生产方向代表。
- **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)** — ⭐81,880
  把文档/主题转成原生 PowerPoint（原生形状、动画、图表、旁白），办公场景 Agent 应用。
- **[career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops)** — ⭐86,038
  开源 AI 求职 Agent：筛岗、按简历打分、定制投递材料并追踪进度，本地运行于 Codex/OpenCode 等。
- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)** — ⭐0（+897 today）
  为多个编码智能体提供 54 种图谱样式的自包含 HTML+SVG 设计技能，今日高增，展示“技能即产品”路径。

### 🧠 大模型/训练

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** — ⭐74,553（+699 today）
  两小时从零训练 64M 小模型的教程式项目，是理解 LLM 训练全流程的高性价比入口，今日双榜活跃。
- **[tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)** — ⭐201,951
  经典开源机器学习框架，仍是大规模使用的基础设施。
- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** — ⭐105,879
  动态神经网络与 GPU 加速主流框架，研究与生产的主力。
- **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** — ⭐109,431
  用 PyTorch 逐步实现类 ChatGPT 的 LLM，系统学习训练原理的标杆资料。
- **[keras-team/keras](https://github.com/keras-team/keras)** — ⭐64,459
  “给人类的深度学习”多后端高层 API。

### 🔍 RAG/知识库

- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — ⭐121,269
  为多类 Agent 提供跨会话持久上下文：捕获、压缩并回注，兼容 Claude Code、Codex、Gemini、Copilot 等。
- **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)** — ⭐95,045
  自称“Agent 原生数据库”的 RAG 引擎，已演进为上下文基础设施。
- **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)** — ⭐88,361
  Apache-2.0 的 AI 友好爬虫，并提供托管抓取/抽取/搜索 API，可自托管。
- **[mem0ai/mem0](https://github.com/mem0ai/mem0)** — ⭐69,917
  面向 Agent 的即插即用记忆层，主打生产可用的持久上下文。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — ⭐156,039
  把代码库、文档、SQL、配置、PDF 转为可查询知识图谱，强调本地确定性 AST 解析、不用向量库，是一个值得留意的技术路线。
- **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** — ⭐146,550
  100+ AI Agent、技能与 RAG 应用合集，适合快速选型参考。
- **[HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor)** — ⭐65,024
  主打终身个性化辅导的 RAG 教学应用。

---

## 三、趋势信号分析

今日最突出的信号是 **Agent Skills 生态的爆发**：superpowers、Claude-BugHunter、stitch-skills、diagram-design、last30days-skill 等都在围绕编码智能体分发“可复用技能”，几乎形成一个新的分发层；且这些技能覆盖安全红队、图谱设计、求职、调研等垂直场景，说明 Agent 能力正从通用走向专业化。第二个信号是 **上下文经济学的兴起**：caveman、headroom 主打 token 压缩，claude-mem、mem0 主打持久记忆，呼应智能体长任务中上下文成本与记忆管理的现实痛点。第三个信号是 **自上而下的平台化**：Google Labs 推出遵循开放标准的 stitch-skills、Cursor 发布官方插件规范，表明大厂正试图把技能/插件标准握在手中（呼应近期编码智能体与 MCP 标准竞争）。此外，minimind 与 LLMs-from-scratch 的持续活跃显示社区对“自训小模型/理解原理”的热度未减，与本地化、低成本 AI 的行业方向一致。

---

## 四、社区关注热点

- **superpowers / Claude-BugHunter（技能即分发）**：今日新增 stars 分别达 +1022、+1587，是智能体技能包热度的最强信号，值得研究其技能组织方式。
- **agent 上下文压缩（caveman、headroom）**：直击编码 Agent 的 token 成本，JSON 场景可减 60–95% token，对生产落地有直接价值。
- **跨会话记忆层（claude-mem、mem0）**：多 Agent 兼容的持久记忆正成为标配组件，是 Agent 产品化的关键基础设施。
- **stitch-skills 与 cursor/plugins（标准之争）**：Google Labs 与 Cursor 同日出现，关注 Agent Skills 开放标准与插件生态的话语权走向。
- **graphify（无向量库的知识图谱路线）**：强调本地确定性解析、每条边可解释，对可审计 RAG 需求是值得评估的新方向。

*注：Trending 榜单中的 nginx、Ghost-Downloader-3、AFFiNE、app-store-compliance 等与 AI 关联较弱或属周边，已按过滤要求略去。*

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*