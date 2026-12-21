# AI 开源趋势日报 2026-12-21

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-21 19:50 UTC

---

# AI 开源趋势日报 · 2026-12-21

> 数据说明：Trending 榜单仅提供“今日新增 stars”（这些仓库总量均显示为 ⭐0，仅代表榜单未给出总量）；主题搜索结果为 7 天内活跃项目的累计 stars。下文两个数据源在指标含义与数量级上不可直接横向比较。原始 Trending 的 15 个仓库**全部**与 AI/ML 相关（含 AI 直接使用、AI 硬件语音或 AI 训练基础设施），因此无项目被剔除。

---

## 1. 今日速览

今天 AI 开源热度最集中的关键词是 **“Agent Harness（智能体运行外壳/脚手架）与 Skills（技能包）”**：从 `affaan-m/ECC`、`1jehuang/jcode`、`MengTo/Skills` 到 `scenario-labs/skills`、`Graphify-Labs/graphify`，社区正把重心从“训练更大的模型”转向“让现有 Coding Agent 更稳定、更省钱、更会调用工具”。第二股力量是 **本地优先与隐私**：`debpalash/VoiceStudio`（+1738，本地语音克隆）、`fastrepl/anarlog`（+791，本地 AI 会议笔记）与 AnythingLLM、mem0 一起，说明“数据不出机”已成产品卖点。第三条值得注意的线是 **上下文与 Token 经济**：`headroomlabs-ai/headroom`（压缩供给 LLM 的内容）、`JuliusBrussee/caveman`（减少输出 token）、`thedotmack/claude-mem`（跨会话记忆）从不同方向处理同一成本问题。此外，**Agent 互联与安全**首次明显成组出现——`HiveForensics-AI/knolo-core`（知识镜像 + 溯源）、`NVIDIA/garak`（LLM 漏洞扫描）、`openhackai/OpenHack`（开源渗透测试 harness），共同反映智能体走向生产后的治理需求。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | ⭐0（+647 今日） | LLM 漏洞扫描器，今日凭借“AI 安全”话题重新受到关注，是红队测试、合规审计的常用起点。 |
| [1jehuang/jcode](https://github.com/1jehuang/jcode) | ⭐0（+454 今日） | Rust 编写的高性能 Coding Agent harness，面向重型多智能体开发工作流，体现“用 Rust 重写智能体外壳”的新趋势。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | ⭐128,041（topic:llm） | Coding Agent 的本地代理与技能包：更短回答、更小工具输出，原始内容仍可还原，针对 token 消耗问题设计。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | ⭐82,426（topic:rag） | 在内容进入 LLM 前压缩工具输出/日志/文件/RAG 分块，宣称对 JSON 可省 60–95% token；提供库、代理与 MCP server 三种形态。 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | ⭐124,056（topic:llm） | 面向 AI Agent 的“隐身浏览器”基础设施，自报在 Stealth Bench V2 上通过 90.5% 的机器人检测墙。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | ⭐222,681（topic:llm） | 为 Agent 提供网页抓取与知识获取的基础设施，并配套 Alexandria 内容库。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | ⭐89,266（topic:rag） | Apache-2.0 爬虫内核，同时支撑托管爬取/抽取/搜索 API（每月免费 1000 credits），可自托管。 |
| [ollama/ollama](https://github.com/ollama/ollama) | ⭐190,960（topic:llm） | 本地大模型运行时，描述中已列出 Kimi、GLM、DeepSeek、Qwen、Gemma、gpt-oss 等可跑模型，是本地化趋势的底座。 |

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

| 项目 | Stars | 说明 |
|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | ⭐326,207（+605 今日） | 今日**同时登顶 Trending** 与主题搜索榜的 Agent harness 优化系统（技能/本能/记忆/安全/研究驱动开发），横跨 Claude Code、Codex、Opencode、Cursor。 |
| [MengTo/Skills](https://github.com/MengTo/Skills) | ⭐0（+550 今日） | 面向设计师与开发者的 Agent 技能包集合（Codex/Claude/Cursor），代表“技能即分发内容”的新范式。 |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | ⭐0（+102 今日） | 通过 Scenario MCP 为任意 Agent 提供图像/视频/音频/3D 生成能力，并内置“调用前先定价”与角色品牌一致性约束，是“Agent 调用外部生成模型”的技能化示例。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | ⭐275,175（topic:ai-agent） | “与你共同成长的智能体”，Nous Research 的自有 Agent 框架。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐188,667（topic:llm） | 老牌自主 Agent 平台，现提供托管平台与自托管两种路径。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) | ⭐151,036（topic:llm） | 自我定位为“agent engineering platform”，是 Agent 编排事实标准。 |
| [langgenius/dify](https://github.com/langgenius/dify) | ⭐163,473（topic:llm） | Agentic workflow 与 RAG pipeline 的一体化协作工作台，云/私有化/自托管均可。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | ⭐122,704（topic:ai-agent） | 给 Agent“看见整个互联网”的能力：单个 CLI 即可读/搜 Twitter、Reddit、YouTube、GitHub、Bilibili、小红书，宣称零 API 费用。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | ⭐123,712（topic:rag） | 跨会话持久记忆：记录 Agent 行为、用 AI 压缩并在后续会话注入上下文，兼容 Claude Code、Codex、Gemini、Hermes、Copilot 等。 |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | ⭐0（+471 今日） | **今日新方向**：让 AI Agent 之间共享知识的开放框架——把知识打包为可校验的 Knowledge Image，按 digest 固定版本、经 MCP 本地挂载并能证明“用了什么”，无需向量库。 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | ⭐0（+1189 今日） | 号称 #1 开源渗透测试 harness，将 Agent 用于安全攻防，是今日涨幅第三的 Trending 项目。 |

### 📦 AI 应用（具体应用产品、垂直场景解决方案）

| 项目 | Stars | 说明 |
|---|---|---|
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | ⭐0（+1738 今日） | 完全本地的 ElevenLabs 替代方案：语音克隆、语音设计、视频配音、听写、转写、有声书，宣称覆盖 646 种语言，是今日涨幅第二的项目。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | ⭐0（+791 今日） | 本地优先的 AI 会议笔记（Granola 的替代品），无机器人、本地 SQLite、BYOK，Rust/GPUI 原生实现，体现“隐私会议助手”这条产品思路。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | ⭐0（+1919 今日） | **今日榜首**：用代码生成电影级产品发布短片与动态设计，由你的 Coding Agent 来“导演”，是“Agent 直接产出视觉成品”的代表。 |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | ⭐0（+302 今日） | 港大数据智能实验室的个人交易 Agent。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | ⭐0（+110 今日）／⭐78,060（topic:ai-agent） | LLM 驱动的多市场股票分析：多源行情、实时新闻、决策看板、自动推送，支持零成本定时运行，同一项目在两个榜单同时出现。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐126,968（topic:llm） | “Towards Agentic Finance Research”——面向金融研究的 Agent 框架。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐150,149（topic:llm） | 根据主题/关键词一键生成高清短视频的 AI 工作流，是大模型 + 自动化内容生成的典型方案。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | ⭐86,046（topic:ai-agent） | 将文档或主题转为**原生** PowerPoint（原生形状、转场、动画、数据图表、讲稿配音、支持自有 .pptx 模板），强调“真原生”而非图片拼贴。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) | ⭐89,872（topic:ai-agent） | AI 求职 Agent：共享“谁在招聘”的地图数据，按 CV 给岗位打 1–5 分，定制 ATS 友好简历与求职信、准备面试并追踪投递，本地运行于 Claude Code/Codex 等 CLI。 |

### 🧠 大模型/训练（模型权重、训练框架、微调工具）

| 项目 | Stars | 说明 |
|---|---|---|
| [google/GNM](https://github.com/google/GNM) | ⭐0（+1826 今日） | Google 开源的参数化人体模型与感知栈生态，首发 GNM Head——是今日涨幅第二的非应用类项目，方向为 3D 人体/感知，而非语言模型。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | ⭐0（+482 今日） | 面向 AI 训练与推理负载的高性能分布式文件系统，是稀缺的 C++ 基础设施类热榜项目。 |
| [huggingface/transformers](https://github.com/huggingface/transformers) | ⭐170,094（topic:llm） | 文本/视觉/音频/多模态模型的模型定义框架，覆盖推理与训练。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) | ⭐200,289（topic:ml）｜[pytorch/pytorch](https://github.com/pytorch/pytorch) ⭐106,222（topic:ml） | 两大主流 ML 框架依然长期在榜，构成教学与生产的基础。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | ⭐77,666（topic:llm-model） | “两小时从 0 训出你的 64M 大模型”，是大模型训练教学的代表性项目。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | ⭐110,337（topic:ml） | 用 PyTorch 从零实现类 ChatGPT LLM 的分步教程。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | ⭐83,838（topic:ml） | “学 AI 工程：学它、建它、把它交付给别人”，面向工程实践的学习路线。 |

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

| 项目 | Stars | 说明 |
|---|---|---|
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | ⭐95,763（topic:rag） | 自称“agent-native database”，从 RAG 引擎演进为上下文基础设施。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | ⭐70,799（topic:rag） | 面向 Agent 与应用的 drop-in 记忆层，主打生产可用的持久上下文。 |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | ⭐163,548（topic:llm） | 把代码库及文档、SQL schema、配置、PDF 转为可查询知识图谱；本地确定性 AST 解析、每条边可解释、**不使用向量库**，以 Claude Code/Cursor/Codex/Gemini CLI 的 skill 形式分发。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐69,473（topic:vector-db） | 口号“别再租用智能”，本地优先的一体化 Agent/知识库体验。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | ⭐161,666（topic:llm） | 用户友好的 AI 界面，兼容 Ollama、OpenAI API 等后端。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐148,789（topic:rag） | 100+ AI Agents、Agent Skills 与 RAG 应用的开源合集。 |

### 附带说明：AI 硬件/固件（非上述五类，但 AI 相关）

- [HuskerMinion/techo5](https://github.com/HuskerMinion/techo5) ⭐0（+158 今日）[Go] — 为 Echo Show 5（1/2 代）做的开源固件：用 Alpine Linux 替代 Android、去掉 Alexa，成为本地 Home Assistant 语音卫星，具备自有触摸屏、端侧唤醒词、SSH 与 A/B OTA 升级。属于“去云化语音助手”方向的边缘 AI 项目，因无法归入五类故单列。

---

## 3. 趋势信号分析

今天社区增长最明显的是 **Agent 的“外围层”而非模型层**：harness/skills/记忆/安全四类集中登榜（ECC +605、jcode +454、MengTo/Skills +550、knolo-core +471、garak +647），对应的是同一问题——Coding Agent 已经够强，但工具调用不稳、上下文消耗过多、多智能体之间缺少共享知识与可审计性。第二是**交付形态变化**：技能包（Skills）开始成为一种独立的分发单元（设计、3D/视频生成、代码图谱均以 skill 形态交付）。第三是**本地优先与成本控制**：VoiceStudio（+1738）、anarlog（+791）以“数据不出机”为唯一核心卖点，而 caveman、headroom 则直接以 token 消耗作为优化目标，这与 ollama 支持 Kimi/GLM/DeepSeek/Qwen 等模型开放下载的现状相呼应——**好模型已可获取，瓶颈转到了运行成本与隐私合规**。首次上行的新方向是 **Agent 间知识共享与验证**（knolo-core 的 Knowledge Image + digest + MCP 挂载，Graphify 的“不用向量库、每条边可解释”），指向可审计的确定性上下文。另外，Google GNM（+1826）与 deepseek-ai/3FS（+482）提示感知/3D 与训练存储基础设施仍是少数能上热榜的重资产方向。

---

## 4. 社区关注热点

- **Agent harness 优化层**（[affaan-m/ECC](https://github.com/affaan-m/ECC)）：同时出现在 Trending（+605）与主题搜索榜首（⭐326,207），是当前竞争最激烈、复用价值最高的方向；任何使用 Claude Code/Codex/Cursor 的团队都值得优先检查。
- **Token 与成本优化**（[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)、[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)）：一个压缩输入、一个压缩输出，且都强调原内容可还原/答案不变，见效快、接入成本低（库/代理/MCP 三种形态），是最容易立刻见效的工程优化。
- **Agent 记忆与知识共享基础设施**（[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)、[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)、[mem0ai/mem0](https://github.com/mem0ai/mem0)）：三者分别覆盖跨会话记忆、可校验知识镜像、生产级记忆层，共同指向“上下文即基础设施”，值得关注 MCP 挂载与溯源设计的实现。
- **本地优先的消费级 AI 应用**（[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) +1738、[fastrepl/anarlog](https://github.com/fastrepl/anarlog) +791）：在云端闭源服务（ElevenLabs、Granola）的对照项目中，“全本地 + BYOK + 开源”已经能在一天内收获接近两千 star 的增长，这个模式可复用到其他 SaaS 替代。
- **Agent 安全与红队测试**（[NVIDIA/garak](https://github.com/NVIDIA/garak) +647、[openhackai/OpenHack](https://github.com/openhackai/OpenHack) +1189）：攻击面从“模型”扩展到“harness 与工具的权限边界”，这是把 Agent 投入生产前最需要补上的一环。
- **Agent 驱动的成品交付**（[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) +1919、[scenario-labs/skills](https://github.com/scenario-labs/skills)、[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)）：从“写代码”走向“由 Agent 直接产出视频、3D、原生 PPT”，Skills 成为新的分发与定价载体——注意 scenario-labs 已在技能里内置“调用前先定价”，这是 Agent 经济中值得关注的商业化设计。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*