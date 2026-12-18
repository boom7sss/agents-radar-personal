# AI 开源趋势日报 2026-12-18

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-18 16:17 UTC

---

# AI 开源趋势日报 · 2026-12-18

## 今日速览

今日 GitHub Trending 被「Agent Skills」相关内容占据主角：mattpocock/skills、google-gemini/gemini-skills、obra/superpowers、shanraisshan/claude-code-best-practice 四个项目同时入榜，合计今日新增约 3,847 stars，说明「技能化的 Agent 工程方法论」已从前沿实验变成社区公域。与此同时，主题搜索侧的高星项目（claude-mem、Agent-Reach、headroom、caveman）呈现出一条清晰主线——**为 Agent 补充记忆、感知与 Token 效率的中间层基础设施**。多模型本地运行时（ollama）与 Agent 平台（dify、langchain、open-webui）继续稳居存量头部，而图形知识图谱（graphify）以「无向量库」的确定性解析路线登场，为 RAG 提供了新解法。硬件侧，vllm-ascend 与 NVIDIA/physicsnemo 上榜，提示国产加速卡与科学计算 AI 正在进入开源社区视野。

---

## 一、过滤结果

**Trending 13 个中，剔除 2 个非 AI 项目**：`php/php-src`（PHP 解释器，语言运行时）、`aquasecurity/trivy`（容器/代码安全扫描通用工具）。

**其余 11 个进入 AI 分类**；主题搜索的 36 个项目均具明确 AI/ML 相关性（其中 `Developer-Y/cs-video-courses` 为 CS 课程合集，属 ML 主题下的边缘项，本轮归入学习资源类，不作为核心代表项目）。

---

## 二、各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

| 项目 | Stars | 说明 |
|---|---|---|
| [openai/plugins](https://github.com/openai/plugins) [JavaScript] | ⭐— (+1,117 today) | OpenAI 官方插件仓库，今日新增破千，官方在工具调用/扩展生态上的直接动作，是判断 OpenAI 开放接口走向的一手信号。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) [Shell] | ⭐— (+1,242 today) | 今日榜首，「Straight from my .agents directory」的技能集合，把工程师个人的 Agent 目录直接开源，是技能标准化趋势中最具实战味道的一个。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) [Python] | ⭐— (+711 today) | 面向 Gemini API、SDK 与模型/Agent 交互的官方 Skills，与 OpenAI、社区侧同步推进「Skills」这一事实标准。 |
| [obra/superpowers](https://github.com/obra/superpowers) [Shell] | ⭐— (+715 today) | 宣称可落地的 Agentic skills 框架 + 软件开发方法论，是今日技能类项目中唯一同时给出「方法论」的一支。 |
| [ollama/ollama](https://github.com/ollama/ollama) [Go] | ⭐190,621 | 本地模型运行时，已覆盖 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等多个模型家族，仍是本地推理的事实入口。 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) [Python] | ⭐82,267 | 在工具输出、日志、文件、RAG 分块进入 LLM 前做压缩：宣称编码 Agent 少 20% token、JSON 少 60–95% 且答案不变，提供库/代理/MCP Server 三种形态。 |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) [Go] | ⭐127,457 | 「少 token 也能办成事」的本地代理 + Skill，压缩回答与工具输出且原文可恢复，与 headroom 同属 token 经济学赛道。 |
| [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) [Python] | ⭐89,150 | 面向 AI Agent 的爬取/抽取/搜索 API，仓库为 Apache-2.0 爬虫本体可自托管，并提供每月 1,000 额度的托管 Key。 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) [TypeScript] | ⭐221,640 | 定位 Agent 的「知识基础设施」，把 Agent 连到 Web 及自有资料库 Alexandria，是 Agent 联网层的头部项目。 |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) [Python] | ⭐— (+30 today) | 社区维护的 vLLM 华为昇腾硬件插件，今日上榜说明国产加速卡的推理生态仍在补齐，值得做部署选型的团队跟踪。 |
| [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) [Java] | ⭐— (+137 today) | 面向数据与 AI 的开放多模态 Catalog，是湖仓 / 模型资产统一元数据的底座型项目。 |

### 🤖 AI 智能体/工作流

| 项目 | Stars | 说明 |
|---|---|---|
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) [Python] | ⭐274,166 | 「随你一起成长的 Agent」，Nous Research 官方 Agent 实现，位居 ai-agent 主题首列，代表开源模型方自建 Agent 层的路径。 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) [JavaScript] | ⭐324,628 | Agent harness 性能优化系统：技能、本能、记忆、安全与研究优先的工作流，横跨 Claude Code、Codex、Opencode、Cursor。 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) [HTML] | ⭐— (+1,179 today) | 今日新增第二高，「从 vibe coding 到 agentic engineering」的实践总结，反映社区正从提示词玄学转向工程化方法。 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) [JavaScript] | ⭐215,877 | 让 Agent 像「最懒的资深工程师」那样思考——「最好的代码是从没写过的代码」，最小化改动型的 Agent 行为约束思路。 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) [Python] | ⭐121,897 | 给 Agent「看见整个互联网」的能力：单条 CLI 读取并检索 X、Reddit、YouTube、GitHub、B站、小红书，宣称零 API 费用。 |
| [Significant-Gravitas/AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) [Python] | ⭐188,605 | 老牌项目转为「AI 专家团队」形态，支持托管平台或自建基础设施与自有模型接入。 |
| [langgenius/dify](https://github.com/langgenius/dify) [Python] | ⭐163,286 | Agentic 工作流 + RAG 流水线的一体化协作平台，云 / VPC / 自托管三形态，是从原型到生产的常见落点。 |
| [langchain-ai/langchain](https://github.com/langchain-ai/langchain) [Python] | ⭐150,948 | 自我定位更新为「agent engineering platform」，与 Skills 潮流的结合值得关注。 |

### 📦 AI 应用（垂直场景解决方案）

| 项目 | Stars | 说明 |
|---|---|---|
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) [TypeScript] | ⭐— (+768 today) | 用代码生成院线级发布影片与动效，由你的编码 Agent 执导——「Agent 产出的不是文本而是视觉资产」的新样本。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) [Rust] | ⭐— (+16 today) | 本地优先的私有会议 AI 记事本：无机器人入会、本地 SQLite、BYOK，是 Granola 的原生 Rust/GPUI 开源替代。 |
| [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) [JavaScript] | ⭐89,325 | 开源 AI 求职 Agent：数百万职位共享地图、按简历 1–5 分打分、定制 ATS 友好简历与求职信、面试准备与投递追踪，本地跑在各类 AI CLI 中。 |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) [TypeScript] | ⭐126,670 | 「面向 Agentic 量化金融研究」，多智能体金融研究框架的开源代表。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) [Python] | ⭐77,550 | LLM 驱动的多市场股票智能分析：多源行情、实时新闻、决策看板、自动推送，支持零成本定时运行。 |
| [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) [Python] | ⭐149,671 | 按主题或关键词一键生成高清短视频，AI 工作流内容生产的持续热点。 |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) [Python] | ⭐85,485 | 把文档或主题变成原生 PowerPoint：原生形状、切换动画、数据驱动图表、演讲者备注生成旁白，支持自带 .pptx 模板。 |

### 🧠 大模型/训练

| 项目 | Stars | 说明 |
|---|---|---|
| [huggingface/transformers](https://github.com/huggingface/transformers) [Python] | ⭐170,003 | 文本/视觉/音频/多模态模型的模型定义框架，推理与训练通吃，仍是生态锚点。 |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) [Python] | ⭐— (+37 today) | 面向 Physics-AI 模型的研究、实现、训练与部署框架，今日上榜代表科学计算 AI 正在从论文走向工程脚手架。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) [Python] | ⭐77,420 | 「两小时从 0 训出你的 64M 大模型」，小模型从零训练教学与复现的经典入门项目。 |
| [tensorflow/tensorflow](https://github.com/tensorflow/tensorflow) [C++] | ⭐200,245 | 通用机器学习框架，存量头部持续在位。 |
| [pytorch/pytorch](https://github.com/pytorch/pytorch) [Python] | ⭐106,147 | 张量与动态神经网络，GPU 加速支持完善。 |
| [commaai/openpilot](https://github.com/commaai/openpilot) [Python] | ⭐— (+715 today) | 机器人操作系统，已在 300+ 支持车型上作为驾驶辅助系统运行，是端侧具身 AI 少见的规模化部署样本。 |
| [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) [C++] | ⭐77,969 | 开源 OCR 引擎，传统视觉模型在文档流水线中仍不可替代。 |

### 🔍 RAG/知识库

| 项目 | Stars | 说明 |
|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) [Python] | ⭐162,373 | 把代码库连同文档、SQL schema、配置、PDF 转成可查询知识图谱；本地确定性 AST 解析、每条边可解释、**不用向量库**，作为 Claude Code/Cursor/Codex/Gemini CLI 的 /graphify 技能提供。 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) [TypeScript] | ⭐123,317 | 为 Agent 提供跨会话持久上下文：捕获会话全过程、用 AI 压缩、再把相关上下文注入后续会话，兼容 Claude Code、Codex、Gemini、Copilot、OpenCode 等。 |
| [infiniflow/ragflow](https://github.com/infiniflow/ragflow) [Go] | ⭐95,670 | 自称「agent-native database」，由 RAG 引擎演进为上下文基础设施。 |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) [Python] | ⭐70,684 | Agent 的记忆层，即插即用的生产级持久上下文基础设施。 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) [Svelte] | ⭐161,430 | 用户友好的 AI 界面，兼容 Ollama、OpenAI API 等，是自托管体验的事实标准前端。 |
| [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm) [JavaScript] | ⭐69,385 | 本地优先的完整 Agent 体验，主打「不租用、拥有自己的智能」。 |
| [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) [Python] | ⭐148,472 | 100+ AI Agents、Agent Skills 与 RAG 应用合集。 |
| [datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents) [Python] | ⭐90,183 | 中文《从零开始构建智能体》原理与实践教程，是中文社区 Agent 教学的主力项目。 |

---

## 三、趋势信号分析

**爆发点集中在「Agent Skills 的标准化」。** 今日 Trending 中 4 个项目、逾 3,800 新增 stars 指向同一件事：OpenAI、Google Gemini 与个人开发者（mattpocock、obra）在同一天用「skills」这一命名发布扩展包。这意味着技能正在成为超越插件与提示词的第三种分发单元，且不再是单家官方独占——头部项目的差异点已经转向「方法论」与「实战目录」，而非技能数量。第二名信号是 **token 经济学工具的集体上位**：caveman、headroom 均以压缩工具输出/JSON 为核心卖点并给出百分比承诺，加上此前关注的上下文管理项目，说明 Agent 的成本与上下文窗口已从工程细节上升为可独立创业的产品面。第三个信号是 **RAG 的分叉**：graphify 明确宣称「不用向量库、边走边可解释」，以确定性 AST 解析替代相似度检索，与 ragflow、mem0 的向量+记忆路线形成对照，图谱路线首次以超 16 万星的体量进入主流叙事。多模态输出应用（cinetic、ppt-master、MoneyPrinterTurbo）说明 Agent 的产物正从文本扩展到视觉资产。此外，vllm-ascend 与 physicsnemo 同日小规模上榜，提示硬件适配与科学 AI 是两个尚未拥挤但持续有新供给的方向。

---

## 四、社区关注热点

- **[openai/plugins](https://github.com/openai/plugins) + [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) 同日登榜** — 两家官方同时在「扩展单元」层面出手，开发者应尽快判断自家 Agent 工具的接入规范需要向哪一套对齐，避免重复封装。
- **[obra/superpowers](https://github.com/obra/superpowers) 与 [mattpocock/skills](https://github.com/mattpocock/skills)** — 前者提供框架与方法论、后者提供可直接复用的 .agents 目录，是今日性价比最高的一组「抄作业」对象，适合团队沉淀自有技能库。
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) + [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** — 两个都给出可量化的 token 削减承诺并支持本地代理/MCP 形态，部署前建议用自有工具调用链路做一次 A/B 验证「答案不变」的声明。
- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** — 「不用向量库的知识图谱 + 每条边可解释」对代码库问答、SQL/配置检索这类强结构化场景很有吸引力，值得作为 RAG 方案的对比基线。
- **[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)** — 关注点是昇腾上的 vLLM 支持进度，对有国产算力部署约束的团队属于供应链级别的信息，而非普通工具。

---
*本日报由 [agents-radar](https://github.com/boom7sss/agents-radar-personal) 自动生成。*