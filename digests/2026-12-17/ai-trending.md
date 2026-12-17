# AI 开源趋势日报 2026-12-17

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-17 16:39 UTC

---

# AI 开源趋势日报（2026-12-17）

## 1. 今日速览

今日 GitHub Trending 的 AI 侧几乎被 "Agent Skills" 生态独占：OpenAI `plugins`、`mattpocock/skills`、`claude-code-best-practice`、`google-gemini/gemini-skills`、`obra/superpowers` 五个仓库集体冲榜，合计今日新增超 4,600 stars，标志着厂商与个人开发者正把"技能/插件"作为 agent 能力分发的新接口。与此同时，安全领域的 `BitterSecurity/Decepticon`（自主红队攻击 agent）以 +1432 成为今日新增最高的 AI 项目，agent 自主性带来的攻防议题首次以热榜形式进入主流视野。主题搜索侧，高频出现的关键词是 **token 压缩**（`caveman`、`headroom`）与 **跨会话记忆**（`claude-mem`、`mem0`），说明社区正从"让 agent 更强"转向"让 agent 更省、更持久"。传统框架层（Transformers、PyTorch、LangChain、Dify）保持高星但增长平缓，增量明显集中在上层的 agent 工程实践与垂直应用。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [openai/plugins](https://github.com/openai/plugins) | ⭐0 (+1238 today) | OpenAI 官方插件仓库，今日 Trending AI 侧新增最高之一；官方亲自定义插件形态，是观察 agent 能力分发标准化的第一手信号。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | ⭐0 (+242 today) | Gemini API / SDK 及模型-agent 交互的官方 Skills 集合。与 OpenAI 同日登榜，说明"Skills"正成为大厂竞争的新载体。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | ⭐0 (+1341 today) | 作者直接从自己的 `.agents` 目录开源的工程向 Skills 集，代表"个人最佳实践即产品"的轻量分发模式，今日新增破千。 |
| [obra/superpowers](https://github.com/obra/superpowers) | ⭐0 (+576 today) | 一套 agentic skills 框架 + 软件开发方法论，把 skills 从零散脚本升级为可复用的工作流体系。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐127,229 | 面向 coding agent 的 Skill + 本地代理，压缩回答与工具输出以省 token，且原始内容可恢复。token 成本优化已从论文走向工程件。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,223 | 在内容进入 LLM 前压缩工具输出、日志、文件与 RAG chunk；声称 JSON 场景可省 60–95% token，提供库/代理/MCP server 三种形态。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,491 | 本地模型运行时的默认选择，覆盖 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等，是自托管 agent 的基础底座。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐221,312 | 面向 agent 的知识基础设施，把 web 与自有资料库接入 agent，是"agent 需要联网"这一需求的头部供给方。 |

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

| 项目 | Stars | 说明 |
|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | ⭐0 (+1432 today) | 自主红队攻击 agent，今日全网新增最高。自主 agent 在安全攻防中的落地第一次以热榜形式被广泛讨论。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐324,231 | agent harness 性能优化系统，覆盖 skills、instincts、memory、security，兼容 Claude Code / Codex / Opencode / Cursor 等多家 CLI。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐273,827 | Nous Research 的"与你共同成长"的 agent，模型厂商向 agent 层延伸的代表。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐150,908 | 自我定位为 "agent engineering platform"，是 agent 工程化叙事的基准盘。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐188,571 | 从实验性自主 agent 转型为"AI 专家团队"平台（研究/内容/销售/运营），支持托管与自托管。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123,218 | 跨会话持久上下文：录制 agent 会话、AI 压缩后在未来会话注入，兼容 Claude Code、Codex、Gemini、Copilot、OpenCode 等。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐121,652 | 一个 CLI 让 agent 读取/搜索 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，零 API 费用，解决 agent 的"眼睛"问题。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,106 | 面向 AI agent 的抓取与提取引擎，Apache-2.0 可自托管，并提供托管 API（每月 1000 credits 免费）。 |

### 📦 AI 应用（具体应用产品、垂直场景解决方案）

| 项目 | Stars | 说明 |
|---|---|---|
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | ⭐0 (+1270 today) | 从 "vibe coding" 到 "agentic engineering" 的 Claude Code 实践指南，反映开发者正为 agent 工作流建立方法论。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐89,144 | 开源 AI 求职 agent：共享招聘地图、按 CV 给职位打分、定制 ATS 简历与求职信、面试准备与投递追踪，本地运行在各类 AI CLI 中。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐77,485 | LLM 驱动的多市场股票分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐126,566 | 面向 agentic finance research 的多智能体交易研究框架。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐85,301 | 将文档或主题转为原生 PowerPoint（原生形状、转场、动画、数据图表、旁白），支持自有 .pptx 模板。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐149,547 | 用大模型 + 自动化工作流按主题/关键词一键生成高清短视频，是国内 AI 应用层的长尾爆款。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,345 | 面向 Ollama / OpenAI API 的用户友好界面，是本地 agent 与模型的通用入口。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐69,341 | 本地优先的 agent 体验一体化产品，主打"停止租用你的智能"。 |

### 🧠 大模型/训练（模型权重、训练框架、微调工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐169,954 | 文本/视觉/音频/多模态模型的模型定义框架，覆盖推理与训练，仍是模型层的基础设施基准。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐200,203 | 全量机器学习框架。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) | ⭐106,085 | 张量与动态神经网络，强 GPU 加速，是当前训练与微调的主流底座。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,318 | "两小时从 0 训出 64M 大模型"，是最受欢迎的端到端从零训练教学项目。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,491 | 模型分发与本地推理的事实标准（亦可归入基础工具），决定了大模型触达开发者的最短路。 |

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

| 项目 | Stars | 说明 |
|---|---|---|
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,640 | 自我定位为 "agent-native database"，从 RAG 引擎演进为上下文基础设施。 |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,231 | Agentic 工作流 + RAG 流水线的协作式工作区，支持云、VPC 与自托管，从原型到生产的完整路径。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,631 | 面向 AI agent 的 memory layer，即插即用的持久上下文，明确定位生产环境。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐162,035 | 把代码库及其文档、SQL schema、配置、PDF 转成可查询知识图谱；本地确定性 AST 解析、每条边可解释、不使用向量库——对"向量 RAG"路线的一次明确反问。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐148,350 | 100+ AI agents、Agent Skills 与 RAG 应用合集，是快速选型的索引型资源。 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | ⭐180,215 | 前身 Awesome ChatGPT Prompts 的社区 prompt 共享平台，支持组织自托管、完全隐私。 |

---

## 3. 趋势信号分析

今日最明确的爆发点是 **Agent Skills 的分发层**。OpenAI `plugins`、Gemini 官方 `skills`、个人向 `mattpocock/skills`、方法论向 `obra/superpowers` 与 `claude-code-best-practice` 同日登榜，且四个项目日均新增均在 500–1400 区间，说明社区已把 "skill/plugin" 视为 agent 能力的标准封装单元——这是继 MCP 之后，工具接口层又一次由厂商主导的规范化竞争。第二个方向是 **token 经济学**：`caveman`（12.7万星）与 `headroom`（8.2万星）在同一主题池中同时出现，压缩对象从"模型输出"扩展到"工具输出、JSON、RAG chunk"，并普遍以 Skill + 本地代理 + MCP server 形态交付，意味着 agent 成本优化正在成为一个独立品类。第三，**记忆与上下文**正在被独立工程化：`claude-mem` 与 `mem0` 分别代表"复用已有 CLI 会话"和"通用 memory 基础设施"两条路线。此外，`Graphify-Labs/graphify` 明确以"无向量库、确定性 AST、边可解释"对抗向量 RAG，是检索范式分歧首次以高星项目形式清晰呈现。安全侧 `Decepticon` 登顶则提示：自主 agent 的攻击面与红队化，将在 2026 年成为绕不开的议题。相较之下，Transformers、PyTorch、TensorFlow 等框架层今日无新增数据，热度明显停留在上层工程实践。

---

## 4. 社区关注热点

- **[openai/plugins](https://github.com/openai/plugins) + [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)**：两家头部模型厂商同日以官方仓库定义插件/Skills 规范，值得开发者提前对齐，避免押错接口层标准。
- **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)**：+1432 today 为今日 AI 侧最高，自主红队 agent 直接触及攻击面管理，安全与平台团队应尽早评估其边界与适用性。
- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) 与 [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)**：token 压缩从模型侧下沉到代理侧，且都提供 MCP server/代理接入形态，是当前接入成本最低的成本优化手段。
- **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) 与 [mem0ai/mem0](https://github.com/mem0ai/mem0)**：跨会话记忆已从"功能"变成"基础设施"，选型时的兼容 CLI 范围（Claude Code/Codex/Gemini/Copilot/OpenCode）是首要判断维度。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**：以确定性 AST 解析 + 可解释边、明确不用向量库的方式做代码库知识化，对大代码库检索场景是与向量 RAG 并行的一条值得实测的技术路线。

*说明：以上 star 数据为所提供抓取结果，未作任何补充或推算。*

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*