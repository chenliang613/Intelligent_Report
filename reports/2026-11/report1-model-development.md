# 2026年11月 模型发展报告

- **期数**：2026-11
- **覆盖窗口**：2026-11-01 ~ 2026-11-30
- **生成日期**：2026-12-05

## 1. 本期摘要

1. **Anthropic**：11月9日发布旗舰模型 Claude Fable 5.2 与 Claude Mythos 5.2，API 输入/输出价格降至 $8/$40（较 5.1 代下调约 20%），输出速度提升最多 30%（来源：[Anthropic、Claude Fable 5.2 / Claude Mythos 5.2 を発表](https://forest.watch.impress.co.jp/docs/news/2154982.html)，2026-11-10）——本轮迭代重点放在“降价提速”而非能力翻倍，反映出前沿模型从“跑分竞赛”转向“单位成本账本”的竞争取向。
2. **OpenAI**：11月17日发布 GPT-6.2 Astra 与 GPT-6.2 Sol，Astra 定价 $8/$40 与 Fable 5.2 完全对齐、较 GPT-6 Astra 降 20%，OpenAI 官方口径称单任务成本约为 Claude Fable 5.2 的 5%（来源：[GPT-6.2 Astra 与 Sol 突袭发布](https://www.36kr.com/p/4074370835977092)，2026-11-17）——OpenAI 首次以“价格对标 Anthropic、成本碾压”策略正面迎战，前沿模型价格战进一步升温。
3. **Google**：11月先后发布面向智能体工作流的 Gemini 4 Hydrogen（11月12日）与中端模型 Gemini 4 Neon（11月18日，1M 上下文、$3/$15），Gemini 4 家族本月密集上新（来源：[Gemini 4 Neon 发布](https://china.googleblog.com/2026/11/?m=1)，2026-11-19）——七周内连发四款 Gemini 4 变体，Google 加速以“多模型矩阵”细分智能体、深度分析与日常任务的定位。
4. **智谱 GLM**：11月23日发布 GLM-5.4，首次采用 Loop Transformer（循环 Transformer）架构，约 750B 参数、1M 上下文，先向 GLM Coding Plan 订阅用户开放，API 与开源权重延后（来源：[智谱发布GLM-5.4 首次引入Loop Transformer架构](https://www.cnstock.com/commonDetail/832288?commTag=true)，2026-11-23）——以循环共享权重层“以小博大”，宣称达到 2T–3T 参数级推理能力，但“订阅制先行、无按量 API、无公开跑分”引发第三方评测者对透明度与可访问性的质疑。
5. **Kimi（月之暗面）**：11月5日（北京时间凌晨）公开 Kimi K3.1 Pro 完整模型权重（Hugging Face MXFP4，总参约 2.8T/激活约 104B），成为当前可下载的最强开放权重模型之一（来源：[月之暗面Kimi K3.1 Pro开放权重](https://www.zgcsb.com/news/keJi/2026-11/06/ma_699868.html)，2026-11-06）——继 GLM 之后，国产旗舰以开放权重正面争夺“最强开源模型”生态位，海外社区（含英伟达官方）高度关注。
6. **DeepSeek**：本月无新模型发布，主要动态为 11月13日开放“全家桶应用 API”（联网搜索、文件输入、阅读链接、模型安全等，由 V4.1-Flash 承载），以及 11月3日产业链信源披露下一代 V5 计划基于华为昇腾 950 预训练（来源：[DeepSeek V5：计划基于华为昇腾算力进行训练](https://www.21jingji.com/article/20261103/herald/df246f239d7506af28155ef462e1233e.html)，2026-11-03）——DeepSeek 本月重点转向“能力开放”与“国产算力底座”，V5（昇腾训练）与其它厂商的旗舰竞赛形成差异化路线。

## 2. 月度总览

| 厂商 | 动态类型 | 动态简述 | 日期 |
| --- | --- | --- | --- |
| Anthropic | 模型发布 | 发布 Claude Fable 5.2 与 Claude Mythos 5.2（Mythos 受限访问） | 11-09 |
| Anthropic | 定价调整 | Fable 5.2/Mythos 5.2 API 价格降至 $8/$40，较上代降 20%，新增 $16/$80 快速档 | 11-09 |
| OpenAI | 模型发布 | 发布 GPT-6.2 Astra 与 GPT-6.2 Sol | 11-17 |
| OpenAI | 定价调整 | GPT-6.2 Astra 定价 $8/$40，较 GPT-6 Astra 降 20%；Sol 维持 $2/$10 | 11-17 |
| Google | 模型发布 | 发布 Gemini 4 Hydrogen（面向智能体工作流） | 11-12 |
| Google | 模型发布 | 发布 Gemini 4 Neon（中端，1M 上下文） | 11-18 |
| Google | 开放模型 | Gemma 4 官方微调中心上线（17 篇指南） | 11-25 |
| 智谱 GLM | 模型发布 | 发布 GLM-5.4（Loop Transformer 架构，仅订阅制先行） | 11-23 |
| Kimi | 开源/开放权重 | 公开 Kimi K3.1 Pro 完整权重（Hugging Face） | 11-05 |
| Kimi | 解决方案 | 发布游戏开发与创意工作解决方案 | 11-02 |
| DeepSeek | 基础设施 | 下一代 V5 计划基于华为昇腾 950 预训练（产业链信源） | 11-03 |
| DeepSeek | 能力开放 | 开放“全家桶应用 API”（联网搜索、文件输入、阅读链接等） | 11-13 |

## 3. 分厂商详情

### 3.1 Anthropic

#### 3.1.1 模型发布与版本更新

- **2026-11-09**：Anthropic 发布新一代旗舰模型 **Claude Fable 5.2** 与 **Claude Mythos 5.2**。两款模型基于同一底层模型，区别在于安全防护与访问权限：Fable 5.2 内置网络安全与生物学防滥用机制，面向所有用户开放；Mythos 5.2 去除部分防护，仅面向经审批的网络安全与生命科学机构开放（受限访问）。这是继 9月1日发布 5.1 系列之后的首次旗舰更新（来源：[Anthropic 支持中心“当前支持模型”](https://support.claude.com/ko/articles/15425695-%ec%a7%80%ec%9b%90-%eb%aa%a8%eb%8d%b8)，2026-11-09；[从“造操作系统”到“形式化费马大定理”](https://laoyaoba.com/html/share/news/1138193?fromShare=pc&news_id=1138193&source=h5)，2026-11-09）。
- 据 Anthropic 官方提交文件，公司在 2026 年 6 月发布 Fable 5/Mythos 5、9 月发布 5.1、11 月发布 5.2，Mythos 层级位于 Opus 之上。同时并列在售的还有 Claude Haiku 5.5（10月7日发布，不在本期窗口）等（来源：[Anthropic, PBC — SEC 提交文件](http://archive.fast-edgar.com/20261119/AAZHIQ2COZ22NZ6F22ZO2ZZ2H9BNZ22IZ286/)，2026-11-19）。

#### 3.1.2 能力与特性

- **定位**：Anthropic 将 Fable 5.2 描述为“面向技术工作（编码、金融、科学）的最强模型”（来源：[Anthropic's 2 Frontier Models Follow Slowdown Call](https://shattered.io/anthropic-two-frontier-models-since-amodei-slowdown-call-ipo-2026/)，2026-11-10）。
- **速度提升**：输出速度较 Fable 5.1 提升最多 30%；可选“fast mode”可将 token 生成速度提升最多 2.5 倍（来源：[Claude Fable 5.2 and Mythos 5.2: 30% Faster](https://shattered.io/anthropic-fable-5-2-mythos-5-2-30-percent-faster-8-40-pricing-2026/)，2026-11-09）。
- **上下文**：1M token 上下文，最大输出 128K token（来源：[Claude Fable 5.2: Anthropic's Long-Horizon Model Gets Cheaper and Pulls Away](https://llm-stats.com/blog/research/claude-fable-5-2-launch)，2026-11-09）。
- **示范性案例**：官方博客披露的能力展示包括——用约 1000 个 Agent 协同“造操作系统”、以及在约 30 小时内形式化证明费马大定理（Fermat's Last Theorem）（来源：[Claude Fable 5.2 发布解读：1000 个 Agent 造操作系统、30 小时形式化证明费马大定理](https://developer.aliyun.com/article/1783134)，2026-11-13）。

#### 3.1.3 价格与开放策略

- **降价**：Fable 5.2 与 Mythos 5.2 的 API 定价为每百万输入 token 8 美元、每百万输出 token 40 美元，较 5.1 代的 $10/$50 下调约 20%；批量（batch）异步价格为输入 $4、输出 $20（来源：[Anthropic launches Claude Fable and Mythos 5.2 with 20% price cut](https://dataconomy.com/2026/11/10/anthropic-launches-claude-fable-and-mythos-52-with-20/)，2026-11-10）。
- **新增快速档**：可选 fast mode，定价 $16/$80，输出速度最高达 2.5 倍（来源：[Claude Fable 5.2 and Mythos 5.2: 30% Faster](https://shattered.io/anthropic-fable-5-2-mythos-5-2-30-percent-faster-8-40-pricing-2026/)，2026-11-09）。
- **开放策略**：Fable 5.2 全面开放（Claude 应用、Claude Platform、Amazon Bedrock、Google Cloud Agent Platform、Microsoft Foundry）；Mythos 5.2 为受限访问，仅面向经审批的网络安全与生命科学合作方（来源：[Anthropic 支持中心“当前支持模型”](https://support.claude.com/ko/articles/15425695-%ec%a7%80%ec%9b%90-%eb%aa%a8%eb%8d%b8)，2026-11-09）。

#### 3.1.4 基准与评测

- **SWE-bench Pro**（Anthropic 自报）：Fable 5.2 为 93.0，高于 Opus 5.5 的 89.9，Fable 5.1 为 81.2（来源：[最强Fable 5.2震撼发布](https://www.163.com/dy/article/LBBS9ELO0511ABV6.html?referFrom=)，2026-11-10）。
- **FrontierCode 2.0**（Agent 编码）：Fable 5.2 为 49.1%，高于 Opus 5.5 的 45.5%、GPT-6 Astra 的 42.8%、Gemini 4 Carbon 的 41.1%（来源：[Anthropic Unveils Fable 5.2 and Mythos 5.2](https://www.journaldunet.com/en/1557825-anthropic-unveils-fable-5-2-and-mythos-5-2-with-major-upgrades-ahead-of-ipo/)，2026-11-10）。
- **FrontierSWE v2**：69.9%，较上一代提升 13.6 个百分点（来源：[Claude Fable 5.2 发布解读](https://developer.aliyun.com/article/1783134)，2026-11-13）。
- **第三方交叉验证（AI 领域评测侧）**：Artificial Analysis 将 Fable 5.2 评为 Intelligence Index 第 1（约 65 分），高于 GPT-6.2 Astra 的 62 分（来源：[OpenAI's GPT 6.2 Astra Challenges Anthropic on Price, But Not Every Benchmark](https://tech.yahoo.com/ai/chatgpt/articles/openais-gpt-6-2-astra-214602224.html)，2026-11-17）。BenchLM 榜单在 90% 区间规则下将 Fable 5.2 与 Gemini 4 Neon 并列第一（来源：[LLM Leaderboard & AI Model Benchmarks — Nov 2026](https://benchlm.ai/)，2026-11-23）。
- **BenchCAD 2.1**（硬件设计，Max effort + tools）：83.5，高于 Opus 5.5 的 65.3 与 Fable 5.1 的 44.4（来源：[Claude Fable 5.2 vs 5.1: Pricing, Benchmarks, What Changed](https://www.lindy.ai/blog/claude-fable-5-2)，2026-11-12）。

#### 3.1.5 其他相关动态

- **IPO 相关报道**：多家英文媒体（CNBC、CNET、Bloomberg、Quartz、The Economic Times 等）当日报道了 Fable 5.2/Mythos 5.2 发布，并将其与公司 IPO 传闻并列提及（来源：[Anthropic's 2 Frontier Models Follow Slowdown Call](https://shattered.io/anthropic-two-frontier-models-since-amodei-slowdown-call-ipo-2026/)，2026-11-10）。此类 IPO 动态为市场报道口径，官方尚未确认具体时间表。
- **高管表态语境**：外媒在报道中提及 Anthropic（CEO Dario Amodei）此前关于“模型进展可能放缓”的表态，Fable 5.2/Mythos 5.2 是该表态之后的首批旗舰模型（来源：[Anthropic's 2 Frontier Models Follow Slowdown Call](https://shattered.io/anthropic-two-frontier-models-since-amodei-slowdown-call-ipo-2026/)，2026-11-10）。

### 3.2 OpenAI

#### 3.2.1 模型发布与版本更新

- **2026-11-17**（部分中文媒体报为 11月18日凌晨消息）：OpenAI 发布 **GPT-6.2 Astra** 与 **GPT-6.2 Sol** 两款新模型。Astra 定位为面向复杂、长周期专业工作的旗舰模型；Sol 为更便宜的日常/规模化智能体任务模型。两款模型即日可在 ChatGPT Work、Codex 及 API 使用（来源：[OpenAI releases GPT-6.2 Astra and Sol](https://www.dutchstartup.ai/en/news/openai-releases-gpt-6-2-astra-and-sol-with-astra-cheaper-than-its-predecessor)，2026-11-19；[GPT-6.2 Astra 与 Sol 突袭发布](https://www.36kr.com/p/4074370835977092)，2026-11-17）。
- 本期窗口内未发现 OpenAI 的图像、音频、实时类专用模型的新发布（检索未发现可核实动态；GPT-Realtime-Whisper 等为既有在售型号，见第三方目录 [OpenAI — ChangeRadar](https://changeradar.ai/tools/openai-news)，2026-11-27）。

#### 3.2.2 能力与特性

- **上下文**：GPT-6.2 Astra 与 Sol 均为约 1,050,000 token 上下文（来源：[GPT-6.2 Astra and GPT-6.2 Sol on BenchGecko](https://benchgecko.ai/blog/gpt-6-2-on-benchgecko)，2026-11-18）。
- **单任务成本**：据 36kr 援引 OpenAI 说法，在复杂专业任务上 GPT-6.2 Astra 的得分超过 Claude Fable 5.2，而单任务成本仅为后者的约 5%（成本差距超 20 倍）（来源：[GPT-6.2 Astra 与 Sol 突袭发布](https://www.36kr.com/p/4074370835977092)，2026-11-17）。该“5% 单任务成本”为 OpenAI 官方传播口径，与第三方评测的“价格持平、任务成本更低”表述存在量级差异，详见 3.2.4。
- **科学工作流优化**：据 Artificial Analysis，Astra 在覆盖“智能体科学研究工作流”的任务上展现出显著的 token 效率提升，例如 Terminal-Bench-Science 单任务成本从 $5.47 降至 $2.21，同时得分从 57.0% 升至 68.0%（来源：[OpenAI has the #2 model in the Intelligence Index](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/)，2026-11-17）。

#### 3.2.3 价格与开放策略

- **GPT-6.2 Astra**：$8 输入 / $40 输出（每百万 token），缓存输入 $0.40；较 GPT-6 Astra（$10/$50，缓存 $1.00）下调 20%（来源：[OpenAI has the #2 model in the Intelligence Index](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/)，2026-11-17）。
- **GPT-6.2 Sol**：$2 输入 / $10 输出，缓存输入 $0.10（维持原 Sol 档位）（来源：[OpenAI Introduces GPT-6.2 Astra and Sol Models](https://www.gadgets360.com/ai/news/openai-gpt-6-2-astra-sol-ai-models-launch-price-features-12344030?technology)，2026-11-18）。
- **对齐策略**：Astra 定价（$8/$40）与 Claude Fable 5.2 完全一致，被解读为 OpenAI 直接用价格对标 Anthropic 旗舰（来源：[GPT-6.2 Astra and Sol: Fable 5.2's Price, a Third of GPT-6 Astra's Cost per Task](https://llm-stats.com/blog/research/gpt-6-2-astra-sol-launch)，2026-11-17）。

#### 3.2.4 基准与评测

- **Artificial Analysis Intelligence Index**：GPT-6.2 Astra 得 62 分，位列第 2，仅次于 Claude Fable 5.2 的 65 分，且占据“单位任务成本 Pareto 前沿”的大部分（来源：[OpenAI has the #2 model in the Intelligence Index](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/)，2026-11-17）。
- **BenchLM 综合榜**：GPT-6.2 Astra 得 90.8 分（OpenAI 系最高），排在 Claude Fable 5.2 / Gemini 4 Neon（并列第一）之后（来源：[Best OpenAI Models (November 2026)](https://benchlm.ai/best/openai-models)，2026-11-23）。
- **交叉对比**：中文媒体转述称 GPT-6.2 Astra 在复杂专业任务上得分超过 Claude Fable 5.2（OpenAI 官方口径，来源：[GPT-6.2 Astra 与 Sol 突袭发布](https://www.36kr.com/p/4074370835977092)，2026-11-17）。该口径与 Artificial Analysis（Fable 5.2 第 1、Astra 第 2）存在方向性差异，属不同榜单维度的结果，均记录以备考。

#### 3.2.5 其他相关动态

- **高管讲话（千年难题 GPT）**：11月3日，Sam Altman 公开表示，内部已用数万 Agent 协同解决“千年难题”（并提及 Navier-Stokes 方程）的下一代 GPT 模型“即将发布”（来源：[Sam Altman kündigt an: Das GPT-Modell zur Lösung der Millennium-Probleme](https://eu.36kr.com/de/p/4053181904114823)，2026-11-03）。此为高管表态，非本轮 GPT-6.2 的正式发布公告。

### 3.3 Google（Gemini）

#### 3.3.1 模型发布与版本更新

- **2026-11-12**：Google 发布 **Gemini 4 Hydrogen**，定位为面向智能体工作流快速执行的高效模型（此前外界预期沿用 Flash 命名，最终采用 Hydrogen 名称），即日起面向开发者、企业及消费产品全球推送（来源：[Gemini 4 Hydrogen 正式发布](https://china.googleblog.com/search?updated-max=2026-11-18T09:56:00%2B08:00&max-results=15&m=0)，2026-11-13；[Google launches Gemini 4 Hydrogen AI model](https://timesofindia.indiatimes.com/technology/tech-news/google-launches-gemini-4-hydrogen-ai-model-for-faster-coding-search-and-everyday-tasks/articleshowprint/135797173.cms)，2026-11-13）。
- **2026-11-18**：Google DeepMind 发布 **Gemini 4 Neon**，属于 Gemini 4 家族的中等规模模型，定位于 Carbon 与 Hydrogen 之间，主打深度分析、编程与研究任务的严谨性，1M token 上下文（来源：[Gemini 4 Neon 发布](https://china.googleblog.com/2026/11/?m=1)，2026-11-19；[Gemini 4 Neon: Benchmarks & Security](https://neuraltrust.ai/blog/gemini-4-neon)，2026-11-19）。
- **发布节奏**：Neon 是 Google DeepMind 七周内发布的第四款 Gemini 4 变体（来源：[Google continues to accelerate its release cadence with Gemini 4 Neon](https://artificialanalysis.ai/es/articles/gemini-4-neon-intelligence-gain)，2026-11-18）。

#### 3.3.2 能力与特性

- **Gemini 4 Hydrogen**：专为多步自主任务执行（智能体工作流）打造，强调日常编码、研究与多步任务的快速执行（来源：[Gemini 4 Hydrogen Launches for Agentic Workflows](https://emergent.sh/news/gemini-4-hydrogen-launches-agentic-workflows)，2026-11-12）。
- **Gemini 4 Neon**：1M token 上下文，被官方描述为“比以往测试过的任何 Gemini 模型都更加严谨、细致”。上线平台包括 Google AI Studio 的 Gemini API、Gemini 企业版，以及面向 Google AI Pro/Ultra 订阅用户的 Antigravity 与 Gemini App（来源：[Gemini 4 Neon 发布](https://china.googleblog.com/2026/11/?m=1)，2026-11-19）。
- **世界模型 Genie 4（补充）**：Genie 4（可交互世界模型）于 10月27日以研究预览形式发布，11月18日向 Project Genie 的 AI Ultra 订阅用户开放、11月19日进入 Gemini API 早期访问（来源：[New Google AI Models: Oct-Nov 2026 Guide](https://dev.to/yardphantom/new-google-ai-models-oct-nov-2026-guide-2ie2)，2026-11-21）。本体发布在 10 月窗口之外，本期为其公开上线的节点，记录备考。

#### 3.3.3 价格与开放策略

- **Gemini 4 Neon 定价**：每百万输入 token 3 美元、输出 15 美元（来源：[Gemini 4 Neon: Benchmarks & Security](https://neuraltrust.ai/blog/gemini-4-neon)，2026-11-19）。
- **Gemini 4 Hydrogen 定价**：据第三方报道，Hydrogen 的企业用例采用“按完成的工作流计费”而非纯按 token 计费的定价结构（来源：[Gemini 4 Hydrogen Launches for Agentic Workflows](https://emergent.sh/news/gemini-4-hydrogen-launches-agentic-workflows)，2026-11-12）。该“按工作流计费”表述为媒体转述，官方具体价目表需以 Google 开发者文档为准。
- **Gemma 4 微调支持**：11月25日，Google Gemma 官方发布全新“微调中心（fine-tuning hub）”，在 gemma.ai 上线 17 篇指南，覆盖从继续预训练、监督微调（SFT）到强化学习（GRPO）及多 GPU 训练的完整管线（来源：[Google Gemma 官方微调中心上线](https://hub.baai.ac.cn/view/60039)，2026-11-26；[Fine-tune Gemma 4 models](https://gemma.ai/tuning/)，2026-11-20）。Gemma 4 为 Apache 2.0 开放权重模型（来源：[Google DeepMind AI Models](https://www.startrise.io/models/google)，2026-11-27）。

#### 3.3.4 基准与评测

- **Artificial Analysis Intelligence Index**：Gemini 4 Neon（xhigh）得 61 分，比 Gemini 4 Carbon（high）高 1 分，位列第 3，仅次于 GPT-6.2 Astra（max）与 Claude Fable 5.2（max）（来源：[Google continues to accelerate its release cadence with Gemini 4 Neon](https://artificialanalysis.ai/es/articles/gemini-4-neon-intelligence-gain)，2026-11-18）。
- **BenchLM 综合榜**：在 90% 区间规则下，Gemini 4 Neon 与 Claude Fable 5.2 并列第一（来源：[LLM Leaderboard & AI Model Benchmarks — Nov 2026](https://benchlm.ai/)，2026-11-23）。
- **规格对照**：第三方目录显示 Gemini 4.0 的 API 定价为 $3.00/$15.00（1M 上下文），最新发布记录为 Gemini 4 Neon（11月18日）（来源：[Google Models & API Pricing (Nov 2026)](https://llmlearner.com/providers/google)，2026-11）。

#### 3.3.5 其他相关动态

- **发布节奏与市场定位**：机器之心等媒体指出 Neon 被定位为“对标并意图超越 GPT-6.2 Sol”的中间档模型，同时 Genie 4 公开可用的消息同期释出（来源：[Google Unveils New Gemini 4 Version Targeted to Surpass GPT-6.2 Sol](https://eu.36kr.com/en/p/4075845199402119)，2026-11-19）。
- 本期窗口内，Veo、Lyria 等媒体模型未见新的可核实公开动态（检索未发现可核实动态；Lyria 3 Pro 的“3 分钟曲目”相关报道发布时间较早，不作为本期事实，来源：[Artificial Intelligence News](https://gadgetsnow.indiatimes.com/topic/Artificial-Intelligence/news/6)，2026-11-22）。

### 3.4 智谱 GLM

#### 3.4.1 模型发布与版本更新

- **2026-11-23**（晚）：智谱正式发布新一代旗舰模型 **GLM-5.4**，为 GLM-5.3 的迭代升级，是其首款采用 **Loop Transformer（循环 Transformer）** 架构的旗舰模型——通过共享权重层循环计算，在不增加参数量的情况下提升模型的推理深度（来源：[智谱发布GLM-5.4 首次引入Loop Transformer架构](https://www.cnstock.com/commonDetail/832288?commTag=true)，2026-11-23）。
- **参数与上下文**：基座规模约 750B（约 7000~7500 亿参数），上下文 1M token；官方宣称通过循环复用现有层，达到“2T–3T 参数级”的智能水平（来源：[智谱发布7000亿参数GLM-5.4大模型](https://ai.zol.com.cn/1276/12763391.html)，2026-11-23；[Z.ai promette un'IA da 750 miliardi](https://www.hwupgrade.it/news/scienza-tecnologia/zai-promette-un-ia-da-750-miliardi_162502.html)，2026-11-24）。

#### 3.4.2 能力与特性

- **原生视觉 + 代码生成扩展**：基于新增的视觉能力，GLM-5.4 将代码生成能力延伸至视频动效生成（Code to Video）、完整游戏制作（Code to Game）、3D 空间重建（Code to 3D）及图像生成（Code to Image）等场景，并支持与第三方建模软件联动（来源：[智谱，重大发布！](https://m.sohu.com/coo/zmtq/1105410083_115433?scm=10008.7964_13-7964_13-1111_1111.0-0.0-1-0-0-0.0&spm=smwp.content-zmtq.fd-d.1.1795447248216qDb0TOo&_trans_=000020_zgzx)，2026-11-24）。
- **接入平台**：已接入 ZCode、Trae、WorkBuddy、Qoder 等编程平台（来源：[智谱GLM-5.4上线](https://www.cnstock.com/commonDetail/832502)，2026-11-23）。
- **已知局限**：智谱官方也指出了模型的已知局限（未逐项展开）（来源：[智谱发布新一代大模型GLM-5.4](https://i.iheima.com/article-404589.html)，2026-11-24）。

#### 3.4.3 价格与开放策略

- **订阅制先行，无按量 API**：GLM-5.4 目前仅面向 GLM Coding Plan 订阅用户开放（V2/V3/团队版额度提升至 1.5 倍），订阅套餐价格维持 $18 / $80 / $168 三档；按量付费 API 需在完成安全评估后开放，公开 API 价格尚未公布（来源：[智谱发布GLM-5.4 首次引入Loop Transformer架构](https://www.cnstock.com/commonDetail/832288?commTag=true)，2026-11-23；[GLM-5.4 vs Kimi K3.1 Pro](https://www.orcarouter.ai/zh-CN/blog/glm-5-4-vs-kimi-k3-1-pro)，2026-11-23）。
- **开源权重延后**：官方宣布模型权重“计划后续开源”（来源：[智谱GLM-5.4上线](https://www.cnstock.com/commonDetail/832502)，2026-11-23）。第三方测算指出本周内无公开检查点、无按 token 计价、无白皮书（来源：[GLM-5.4 对比 Mistral Large 4.0](https://www.orcarouter.ai/zh-CN/blog/glm-5-4-vs-mistral-large-4-0)，2026-11-26）。
- **国内平台状态**：国内智谱开放平台（bigmodel.cn）暂未上线 GLM-5.4（来源：[智谱 GLM-5.4：面向工程 Agent 的原生多模态编码模型](https://cndba.cn/article/17168)，2026-11-23）。

#### 3.4.4 基准与评测

- **官方未公布系统性基准**：截至窗口内，智谱官方尚未发布完整跑分表（来源：[智谱发布7000亿参数GLM-5.4大模型](https://ai.zol.com.cn/1276/12763391.html)，2026-11-23）。
- **第三方私有评测（AICodeKing）**：GLM-5.4 得分 33.2，与 GPT-6.2 Astra 的 33.6 基本持平，与 Opus 5.5 的 34.7 差距在 5% 以内（来源：[智谱发布新一代大模型GLM-5.4](https://i.iheima.com/article-404589.html)，2026-11-24；[智谱GLM-5.4大模型发布：仍是开源最强](https://www.chinaz.com/2026/1123/1790043.shtml)，2026-11-23）。
- **第三方实测（Bug Hunt Bench）**：独立评测者 Paweł Huryn 实测 GLM-5.4（max）在 Bug Hunt Bench 仅得 28 分，不到 Gemini 4 Neon 的一半，并报告订阅跑分期间遭遇 73 次「529 overloaded」错误（来源：[Paweł Huryn 实测 GLM-5.4](https://hub-assets-cache.baai.ac.cn/view/60001)，2026-11-25）。此为第三方长程编码任务实测，与综合榜成绩属不同维度，均记录备考。
- **综合榜单检索提示**：第三方榜单存在收录延迟，GLM-5.4（11月23日发布）在多家榜单中尚未进榜，表中仍为 GLM-5.3（来源：[国内哪个模型最接近 Opus 5.5？](https://news.qiniu.com/articles/domestic-models-vs-opus)，2026-11-27）。

#### 3.4.5 其他相关动态

- **发布策略讨论**：西语/海外科技媒体将 GLM-5.4 评价为“Z.ai 首款先付费（订阅制）发布的旗舰”，认为其改变了此前国产模型“靠免费开源换声量”的一贯路径（来源：[China se hizo un hueco regalando sus modelos de IA](https://www.xataka.com/robotica-e-ia/china-se-hizo-hueco-regalando-sus-modelos-ia-para-competir-openai-anthropic-z-ai-lanza-glm-5-4-primero-pago)，2026-11-24）。
- 本期窗口内未发现智谱相关的融资/收购动态（检索未发现可核实动态）。

### 3.5 Kimi（月之暗面）

#### 3.5.1 模型发布与版本更新

- 本期窗口内 Kimi **未发布全新一代模型**，核心动态为 **K3.1 Pro 权重的正式开放**（见 3.5.3）。Kimi K3.1 Pro 本体于 10月23日作为 API 模型发布（不在本期窗口），11月5日（北京时间凌晨，Hugging Face 仓库 11月4日建立）公开完整权重（来源：[Kimi K3.1 Pro Goes Open, GPT-6 Cyber Stays Gated](https://benchlm.ai/blog/posts/llm-news-november-7-2026)，2026-11-07；[Kimi K3.1 Pro 权重发布](https://www.orcarouter.ai/zh-CN/blog/kimi-k3-1-pro-weights-released-self-hosting-cost)，2026-11-04）。

#### 3.5.2 能力与特性

- **架构规格**：K3.1 Pro 采用混合专家（MoE）架构，总参数约 2.8 万亿，每 token 激活约 1040 亿参数，1M 上下文，原生多模态（支持图像输入）（来源：[Kimi K3.1 Pro大模型有哪些技术特点](https://www.zpedu.com/it/ai/49858.html)，2026-11-18；[Kimi K3.1 Pro: Benchmarks, Pricing and Open Weights](https://www.lindy.ai/blog/kimi-k3-1-pro)，2026-11-10）。
- **游戏开发与创意工作解决方案（产品侧）**：11月2日，Kimi 发布「游戏开发与创意工作解决方案」，基于 Kimi K3.1 系列模型、Kimi Code 与 Kimi Work 系列 Agent 产品，以及 Unity、Unreal Engine、Blender 等专业工具插件，可直接衔接团队现有工作流、操作专业工具与编辑器、输出可继续编辑的文件并留存操作记录（来源：[Kimi 发布游戏开发与创意工作解决方案](https://www.kimi.com/news/kimi-game-solutions)，2026-11-02）。

#### 3.5.3 价格与开放策略

- **开放权重（核心动态）**：11月5日（北京时间凌晨），月之暗面宣布正式对外放出 Kimi K3.1 Pro 完整模型权重（MXFP4 格式，Hugging Face 仓库约 1.56 TB、96 个 safetensors 分片），并同步推出托管智能体服务（来源：[月之暗面Kimi K3.1 Pro开放权重](https://www.zgcsb.com/news/keJi/2026-11/06/ma_699868.html)，2026-11-06；[Kimi K3.1 Pro 权重发布](https://www.orcarouter.ai/zh-CN/blog/kimi-k3-1-pro-weights-released-self-hosting-cost)，2026-11-04）。
- **许可证**：权重在月之暗面自有许可证下公开，原则上可免费商用（存在特定条款限制），并非标准开源协议（来源：[Kimi K3.1 Proの重み公開、無償で商用利用も原則可能](https://pc.watch.impress.co.jp/docs/news/2153969.html)，2026-11-05）。
- **API 定价**：月之暗面官方 API 定价为 $2 输入 / $10 输出（每百万 token），缓存输入 $0.20，约为 K3 的三分之二（来源：[Kimi K3.1 Pro Benchmarks, Pricing & Speed](https://benchlm.ai/models/kimi-3-1-pro)，2026-11-23；[Kimi K3.1 (K3.1 Pro)](https://www.morphllm.com/kimi-k3-1)，2026-11-09）。
- **生态响应**：英伟达 AI 官方账号公开发文祝贺，海外技术社区引发讨论（来源：[月之暗面Kimi K3.1 Pro开放权重](https://www.zgcsb.com/news/keJi/2026-11/06/ma_699868.html)，2026-11-06）。

#### 3.5.4 基准与评测

- **Terminal-Bench-Science 榜单**：moonshotai/Kimi-K3.1-Pro 以 38.1 分位列第一，领先第二名 deepseek-ai/DeepSeek-V4.1-Flash-1017（来源：[Who is #1 on terminal-bench-science?](https://quantid-huggingface-official-benchmark-leaderboards.static.hf.space/b/harborframework-terminal-bench-science.html)，2026-11-11）。
- **Artificial Analysis Intelligence Index v5**：Kimi K3.1 Pro 得 46 分，被列为最强的开放权重模型；Terminal-Bench 4.0 测得 67%（来源：[Kimi K3.1 (K3.1 Pro)](https://www.morphllm.com/kimi-k3-1)，2026-11-09）。
- **自报对比（月之暗面）**：Terminal-Bench 4.0 为 65.7，对照 Claude Opus 5.5 的 66.4；BrowseComp 92.1（来源：[Kimi K3.1 (K3.1 Pro)](https://www.morphllm.com/kimi-k3-1)，2026-11-09）。
- **相对短板（第三方）**：在 Program Bench（31.5 vs 65.0）与 Terminal-Bench-Science 0.1（38.1 vs 63.3）上仍落后于 Opus 5.5（来源：[Kimi K3.1 (K3.1 Pro)](https://www.morphllm.com/kimi-k3-1)，2026-11-09）。

#### 3.5.5 其他相关动态

- **算力相关报道**：11月5日报道称，月之暗面正寻求通过欧洲数据中心租用英伟达 Blackwell GPU（涉至少 8,000 颗芯片的算力集群），以应对美国先进芯片出口限制（来源：[#Kimi 新聞](https://anuenews.cnyes.com/tag/Kimi)，2026-11-05）。此为媒体援引知情人士消息，非官方公告。

### 3.6 DeepSeek

#### 3.6.1 模型发布与版本更新

- **本期无新模型发布**。需特别澄清：DeepSeek V4.1 Flash（9月10日发布）与其 1017 版更新（10月17日发布）均在窗口之前；DeepSeek V3.2 / V3.2-Speciale 正式版实际发布于 2025-12-01（上一年度），均不属于 2026-11 窗口（来源：[DeepSeek Release Notes](https://releasebot.io/updates/deepseek)，窗口前条目；[DeepSeek-V3.2正式版及高计算版发布](https://www.163.com/dy/article/KFQ7ASGS0514R9OJ.html?referFrom=)，2025-12-02）。
- 窗口内 DeepSeek 的主要动态为能力开放（3.6.2）与算力基础设施（3.6.5），而非型号迭代。

#### 3.6.2 能力与特性

- **“全家桶应用 API”开放（11月13日）**：DeepSeek 宣布正式开放应用 API，将原先仅在 DeepSeek App（含网页端）中的能力通过 API 面向开发者开放——联网搜索、深度思考搜索、文件输入、阅读链接、模型安全校验等通过原有 API 参数开启，工具调用与上下文拼接由服务端完成；OCR、ASR、TTS、Search、Fetch 等另开放独立接口。上述对话能力由 V4.1-Flash 支持（来源：[DeepSeek 开放全家桶 API](https://tidenews.com.cn/news.html?id=3614347&from_channel=5d8b4d25cf8dfd0001a4143c&top_id=3614350)，2026-11-13；[突发！DeepSeek 重磅更新，全家桶 API 来了](https://www.eet-china.com/mp/a539178.html)，2026-11-13）。

#### 3.6.3 价格与开放策略

- **开放模型定位**：DeepSeek 的开放权重路线延续——V4.1 系列以 MIT 协议开放权重（来源：[DeepSeek V4.1: Release Date, What Changed From V4](https://www.morphllm.com/deepseek-v4-1)，2026-11-09）。
- **定价（V4.1 Flash 1017）**：第三方记录为 $0.30 输入 / $1.20 输出（每百万 token），API 调用方式与价格自升级后保持不变（来源：[DeepSeek V4.1 Flash 1017 (high) benchmarks](https://benchmarks.chatbench.org/models/deepseek-v4-1-flash-1017-high)，2026-11-24）。官方 API 文档当前列有 deepseek-flash 与 deepseek-v4-pro 两个别名（来源见 keyword.md 中的官方定价页引用约定）。
- 本期窗口内未发现 DeepSeek 的价格调整公告（检索未发现可核实动态）。

#### 3.6.4 基准与评测

- **V4.1 Flash 1017 升级基准（10月发布，供背景参考）**：HLE（无工具）42.6、Terminal-Bench 4.0 42.3、DeepSWE v1.1 77.0、ProgramBench 29.1、Automation-Bench v1.0.6 60.5、Agents' Last Exam 35.4 等（来源：[DeepSeek-V4.1-Flash-1017 Update](https://releasebot.io/updates/deepseek)，2026-10-16 条目）。此为窗口前版本数据，仅作当期模型能力的背景参照，非本期新动态。
- 本期窗口内 DeepSeek **无新基准/跑分可核实的动态**（检索未发现可核实动态）。

#### 3.6.5 其他相关动态

- **下一代 V5 算力路线（11月3日）**：多家产业链信源及《科创板日报》记者确认，DeepSeek 下一代大模型 **DeepSeek V5 计划基于华为昇腾 950 芯片进行预训练**，将是首款原生依托昇腾开展训练的大模型，节奏指向 2027 年落地（此前昇腾主要承担 DeepSeek 推理任务；此次训练仍不涉及基础预训练）。另有报道称 DeepSeek 已针对华为 128 卡昇腾 950 Atlas SuperPoD 优化工作负载，Model FLOPS Utilization 达 45%（来源：[DeepSeek V5：计划基于华为昇腾算力进行训练](https://www.21jingji.com/article/20261103/herald/df246f239d7506af28155ef462e1233e.html)，2026-11-03；[DeepSeek optimizes its AI stack for Huawei Ascend chips](https://gdeltcloud.com/events/deepseek-optimizes-its-ai-stack-for-huawei-ascend-chips--cameoplus_e833fd500549c498)，2026-11-03）。此为产业链信源与媒体报道，DeepSeek 官方尚未发布正式公告。
- **代码库线索**：10月28日（窗口前）有用户发现 DeepSeek 官方代码库出现 DeepSeek-V5、V5-open、V5-next 等标识（来源：[DeepSeek代码库现V5系列标识](https://ai.zol.com.cn/1266/12661782.html)，2026-10-28）。此为窗口前线索，与上述 V5 训练路线相互印证，记录备考。

## 4. 横向对比与趋势

### 4.1 旗舰模型对比

| 厂商 | 旗舰模型 | 上下文长度 | API 定价档（输入/输出，每百万 token） | 开放程度 |
| --- | --- | --- | --- | --- |
| Anthropic | Claude Fable 5.2 | 1M tokens（输出上限 128K） | $8 / $40（快速档 $16 / $80） | 闭源；Mythos 5.2 受限访问 |
| OpenAI | GPT-6.2 Astra | ~1.05M tokens | $8 / $40（缓存输入 $0.40） | 闭源 |
| Google | Gemini 4 Neon | 1M tokens | $3 / $15 | 闭源（Gemma 4 为 Apache 2.0 开放权重） |
| 智谱 GLM | GLM-5.4 | 1M tokens | 无按量定价（仅订阅 $18/$80/$168） | 闭源（官方计划后续开源权重） |
| Kimi | Kimi K3.1 Pro | 1M tokens | $2 / $10（缓存输入 $0.20） | 开放权重（自有许可证） |
| DeepSeek | DeepSeek-V4.1-Flash（in-window 无新旗舰） | 1M tokens | $0.30 / $1.20 | 开放权重（MIT） |

> 说明：上表为窗口内各厂“最先进/最受关注在售模型”的快照对比，非同一评测口径的排序。DeepSeek 在本窗口未发布新旗舰，表中以其当期在售主力 deepseek-flash（V4.1 Flash 1017）代表，其 API 命名仍有 deepseek-v4-pro 承载更高端模型。

### 4.2 本月趋势观察

1. **价格战从“降价”升级到“价格对标 + 单任务成本”**：Anthropic 与 OpenAI 的旗舰模型（Fable 5.2 与 GPT-6.2 Astra）定价完全一致（$8/$40），OpenAI 更以“单任务成本仅对手 5%”作为主叙事。人工分析机构将 Astra 评价为“占据单位任务成本 Pareto 前沿的大部分”，显示竞争焦点已从绝对跑分转向“单位智能的成本效率”（来源：[OpenAI has the #2 model in the Intelligence Index](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/)，2026-11-17）。

2. **开放权重成为中国厂商争夺生态位的主战场**：Kimi K3.1 Pro（2.8T/104B）公开权重后被 Artificial Analysis 列为最强开放权重模型、Terminal-Bench-Science 登顶第一；DeepSeek 延续 MIT 开源路线。与此同时智谱 GLM-5.4 反向选择“订阅制先行、权重延后”，在国产阵营中形成“全面开放 vs 付费先行”的路线分化（来源：[GLM-5.4 vs Kimi K3.1 Pro](https://www.orcarouter.ai/zh-CN/blog/glm-5-4-vs-kimi-k3-1-pro)，2026-11-23；[Kimi K3.1 Pro Goes Open](https://benchlm.ai/blog/posts/llm-news-november-7-2026)，2026-11-07）。

3. **架构创新重新成为差异化亮点**：智谱 GLM-5.4 的 Loop Transformer 在“不增参数量”的前提下提升推理深度，“以 750B 达到 2T–3T 参数级能力”的宣称使“架构效率”与“参数规模”的争论重回台前（来源：[智谱发布7000亿参数GLM-5.4大模型](https://ai.zol.com.cn/1276/12763391.html)，2026-11-23）。

4. **国产算力底座成为战略变量**：DeepSeek 下一代 V5 计划基于华为昇腾 950 预训练，月之暗面则被曝寻求欧洲数据中心租用 Blackwell 算力。在美国先进芯片出口限制背景下，“国产/海外算力”路线选择直接塑造下一轮模型训练的基础设施格局（来源：[DeepSeek V5：计划基于华为昇腾算力进行训练](https://www.21jingji.com/article/20261103/herald/df246f239d7506af28155ef462e1233e.html)，2026-11-03；[#Kimi 新聞](https://anuenews.cnyes.com/tag/Kimi)，2026-11-05）。

## 附录 A：参考来源

1. [Anthropic、Claude Fable 5.2 / Claude Mythos 5.2 を発表](https://forest.watch.impress.co.jp/docs/news/2154982.html) — Impress Watch，2026-11-10
2. [Anthropic 支持中心“当前支持模型”](https://support.claude.com/ko/articles/15425695-%ec%a7%80%ec%9b%90-%eb%aa%a8%eb%8d%b8) — Anthropic 支持中心，2026-11-09
3. [Anthropic, PBC — SEC 提交文件](http://archive.fast-edgar.com/20261119/AAZHIQ2COZ22NZ6F22ZO2ZZ2H9BNZ22IZ286/) — SEC/EDGAR 存档，2026-11-19
4. [从“造操作系统”到“形式化费马大定理”](https://laoyaoba.com/html/share/news/1138193?fromShare=pc&news_id=1138193&source=h5) — 老杳吧，2026-11-09
5. [Anthropic's 2 Frontier Models Follow Slowdown Call](https://shattered.io/anthropic-two-frontier-models-since-amodei-slowdown-call-ipo-2026/) — Shattered，2026-11-10
6. [Claude Fable 5.2 and Mythos 5.2: 30% Faster](https://shattered.io/anthropic-fable-5-2-mythos-5-2-30-percent-faster-8-40-pricing-2026/) — Shattered，2026-11-09
7. [Anthropic launches Claude Fable and Mythos 5.2 with 20% price cut](https://dataconomy.com/2026/11/10/anthropic-launches-claude-fable-and-mythos-52-with-20/) — Dataconomy，2026-11-10
8. [Claude Fable 5.2: Anthropic's Long-Horizon Model Gets Cheaper](https://llm-stats.com/blog/research/claude-fable-5-2-launch) — LLM Stats，2026-11-09
9. [Claude Fable 5.2 vs 5.1: Pricing, Benchmarks, What Changed](https://www.lindy.ai/blog/claude-fable-5-2) — Lindy，2026-11-12
10. [最强Fable 5.2震撼发布](https://www.163.com/dy/article/LBBS9ELO0511ABV6.html?referFrom=) — 新智元（网易），2026-11-10
11. [Anthropic Unveils Fable 5.2 and Mythos 5.2 With Major Upgrades Ahead of IPO](https://www.journaldunet.com/en/1557825-anthropic-unveils-fable-5-2-and-mythos-5-2-with-major-upgrades-ahead-of-ipo/) — Journal du Net，2026-11-10
12. [Claude Fable 5.2 发布解读：1000 个 Agent 造操作系统、30 小时形式化证明费马大定理](https://developer.aliyun.com/article/1783134) — 阿里云开发者社区，2026-11-13
13. [GPT-6.2 Astra 与 Sol 突袭发布](https://www.36kr.com/p/4074370835977092) — 36kr，2026-11-17
14. [OpenAI has the #2 model in the Intelligence Index](https://artificialanalysis.ai/articles/openai-has-the-2-model-in-the-intelligence-index-with-the-release-of-gpt-6-2-astra-and-gpt-6-2-sol/) — Artificial Analysis，2026-11-17
15. [OpenAI Introduces GPT-6.2 Astra and Sol Models](https://www.gadgets360.com/ai/news/openai-gpt-6-2-astra-sol-ai-models-launch-price-features-12344030?technology) — Gadgets360，2026-11-18
16. [GPT-6.2 Astra and GPT-6.2 Sol on BenchGecko](https://benchgecko.ai/blog/gpt-6-2-on-benchgecko) — BenchGecko，2026-11-18
17. [OpenAI releases GPT-6.2 Astra and Sol](https://www.dutchstartup.ai/en/news/openai-releases-gpt-6-2-astra-and-sol-with-astra-cheaper-than-its-predecessor) — DutchStartup AI，2026-11-19
18. [OpenAI's GPT 6.2 Astra Challenges Anthropic on Price](https://tech.yahoo.com/ai/chatgpt/articles/openais-gpt-6-2-astra-214602224.html) — Yahoo Tech，2026-11-17
19. [Best OpenAI Models (November 2026)](https://benchlm.ai/best/openai-models) — BenchLM，2026-11-23
20. [LLM Leaderboard & AI Model Benchmarks — Nov 2026](https://benchlm.ai/) — BenchLM，2026-11-23
21. [Sam Altman kündigt an: Das GPT-Modell zur Lösung der Millennium-Probleme](https://eu.36kr.com/de/p/4053181904114823) — 36kr（德语），2026-11-03
22. [Gemini 4 Hydrogen 正式发布](https://china.googleblog.com/search?updated-max=2026-11-18T09:56:00%2B08:00&max-results=15&m=0) — Google 黑板报，2026-11-13
23. [Google launches Gemini 4 Hydrogen AI model](https://timesofindia.indiatimes.com/technology/tech-news/google-launches-gemini-4-hydrogen-ai-model-for-faster-coding-search-and-everyday-tasks/articleshowprint/135797173.cms) — Times of India，2026-11-13
24. [Gemini 4 Hydrogen Launches for Agentic Workflows](https://emergent.sh/news/gemini-4-hydrogen-launches-agentic-workflows) — Emergent，2026-11-12
25. [Gemini 4 Neon 发布](https://china.googleblog.com/2026/11/?m=1) — Google 黑板报，2026-11-19
26. [Gemini 4 Neon: Benchmarks & Security](https://neuraltrust.ai/blog/gemini-4-neon) — NeuralTrust，2026-11-19
27. [Google continues to accelerate its release cadence with Gemini 4 Neon](https://artificialanalysis.ai/es/articles/gemini-4-neon-intelligence-gain) — Artificial Analysis，2026-11-18
28. [New Google AI Models: Oct-Nov 2026 Guide](https://dev.to/yardphantom/new-google-ai-models-oct-nov-2026-guide-2ie2) — DEV Community，2026-11-21
29. [Google Unveils New Gemini 4 Version Targeted to Surpass GPT-6.2 Sol](https://eu.36kr.com/en/p/4075845199402119) — 36kr（英语），2026-11-19
30. [Google Gemma 官方微调中心上线](https://hub.baai.ac.cn/view/60039) — BAAI，2026-11-26
31. [Fine-tune Gemma 4 models](https://gemma.ai/tuning/) — Gemma 官方文档，2026-11-20
32. [Google DeepMind AI Models: Latest Releases & Timeline](https://www.startrise.io/models/google) — StartRise，2026-11-27
33. [Google Models & API Pricing (Nov 2026)](https://llmlearner.com/providers/google) — LLMLearner，2026-11
34. [智谱发布GLM-5.4 首次引入Loop Transformer架构](https://www.cnstock.com/commonDetail/832288?commTag=true) — 上海证券报，2026-11-23
35. [智谱GLM-5.4上线](https://www.cnstock.com/commonDetail/832502) — 上海证券报，2026-11-23
36. [智谱，重大发布！](https://m.sohu.com/coo/zmtq/1105410083_115433?scm=10008.7964_13-7964_13-1111_1111.0-0.0-1-0-0-0.0&spm=smwp.content-zmtq.fd-d.1.1795447248216qDb0TOo&_trans_=000020_zgzx) — 搜狐，2026-11-24
37. [智谱发布7000亿参数GLM-5.4大模型](https://ai.zol.com.cn/1276/12763391.html) — 中关村在线，2026-11-23
38. [Z.ai promette un'IA da 750 miliardi](https://www.hwupgrade.it/news/scienza-tecnologia/zai-promette-un-ia-da-750-miliardi_162502.html) — HWUpgrade，2026-11-24
39. [智谱发布新一代大模型GLM-5.4](https://i.iheima.com/article-404589.html) — 黑马网，2026-11-24
40. [智谱GLM-5.4大模型发布：仍是开源最强](https://www.chinaz.com/2026/1123/1790043.shtml) — ChinaZ，2026-11-23
41. [GLM-5.4 vs Kimi K3.1 Pro](https://www.orcarouter.ai/zh-CN/blog/glm-5-4-vs-kimi-k3-1-pro) — Orcarouter，2026-11-23
42. [GLM-5.4 对比 Mistral Large 4.0](https://www.orcarouter.ai/zh-CN/blog/glm-5-4-vs-mistral-large-4-0) — Orcarouter，2026-11-26
43. [智谱 GLM-5.4：面向工程 Agent 的原生多模态编码模型](https://cndba.cn/article/17168) — 中国DBA社区，2026-11-23
44. [Paweł Huryn 实测 GLM-5.4](https://hub-assets-cache.baai.ac.cn/view/60001) — BAAI，2026-11-25
45. [国内哪个模型最接近 Opus 5.5？](https://news.qiniu.com/articles/domestic-models-vs-opus) — 七牛云，2026-11-27
46. [China se hizo un hueco regalando sus modelos de IA](https://www.xataka.com/robotica-e-ia/china-se-hizo-hueco-regalando-sus-modelos-ia-para-competir-openai-anthropic-z-ai-lanza-glm-5-4-primero-pago) — Xataka，2026-11-24
47. [月之暗面Kimi K3.1 Pro开放权重](https://www.zgcsb.com/news/keJi/2026-11/06/ma_699868.html) — 中国新闻财经（澎湃），2026-11-06
48. [Kimi K3.1 Pro Goes Open, GPT-6 Cyber Stays Gated](https://benchlm.ai/blog/posts/llm-news-november-7-2026) — BenchLM，2026-11-07
49. [Kimi K3.1 Pro 权重发布](https://www.orcarouter.ai/zh-CN/blog/kimi-k3-1-pro-weights-released-self-hosting-cost) — Orcarouter，2026-11-04
50. [Kimi K3.1 Pro大模型有哪些技术特点](https://www.zpedu.com/it/ai/49858.html) — 企业IT培训，2026-11-18
51. [Kimi K3.1 Pro: Benchmarks, Pricing and Open Weights](https://www.lindy.ai/blog/kimi-k3-1-pro) — Lindy，2026-11-10
52. [Kimi K3.1 Proの重み公開、無償で商用利用も原則可能](https://pc.watch.impress.co.jp/docs/news/2153969.html) — PC Watch，2026-11-05
53. [Kimi K3.1 Pro Benchmarks, Pricing & Speed](https://benchlm.ai/models/kimi-3-1-pro) — BenchLM，2026-11-23
54. [Kimi K3.1 (K3.1 Pro): Benchmarks, Pricing, Open Weights](https://www.morphllm.com/kimi-k3-1) — MorphLLM，2026-11-09
55. [Who is #1 on terminal-bench-science?](https://quantid-huggingface-official-benchmark-leaderboards.static.hf.space/b/harborframework-terminal-bench-science.html) — Hugging Face 排行榜，2026-11-11
56. [Kimi 发布游戏开发与创意工作解决方案](https://www.kimi.com/news/kimi-game-solutions) — Kimi 官方，2026-11-02
57. [#Kimi 新聞](https://anuenews.cnyes.com/tag/Kimi) — 鉅亨網，2026-11-05
58. [DeepSeek V5：计划基于华为昇腾算力进行训练](https://www.21jingji.com/article/20261103/herald/df246f239d7506af28155ef462e1233e.html) — 21世纪经济报道（科创板日报），2026-11-03
59. [DeepSeek optimizes its AI stack for Huawei Ascend chips](https://gdeltcloud.com/events/deepseek-optimizes-its-ai-stack-for-huawei-ascend-chips--cameoplus_e833fd500549c498) — GDELT Cloud，2026-11-03
60. [DeepSeek 开放全家桶 API](https://tidenews.com.cn/news.html?id=3614347&from_channel=5d8b4d25cf8dfd0001a4143c&top_id=3614350) — 泰德新闻，2026-11-13
61. [突发！DeepSeek 重磅更新，全家桶 API 来了](https://www.eet-china.com/mp/a539178.html) — EET-China，2026-11-13
62. [DeepSeek Release Notes（含 V4.1 Flash 发布与 1017 更新）](https://releasebot.io/updates/deepseek) — Releasebot（聚合官方更新记录），2026-11-14
63. [DeepSeek V4.1 Flash 1017 (high) benchmarks](https://benchmarks.chatbench.org/models/deepseek-v4-1-flash-1017-high) — ChatBench，2026-11-24
64. [DeepSeek V4.1: Release Date, What Changed From V4](https://www.morphllm.com/deepseek-v4-1) — MorphLLM，2026-11-09
65. [DeepSeek-V3.2正式版及高计算版发布](https://www.163.com/dy/article/KFQ7ASGS0514R9OJ.html?referFrom=) — 环球网（网易），2025-12-02
66. [DeepSeek代码库现V5系列标识](https://ai.zol.com.cn/1266/12661782.html) — 中关村在线，2026-10-28
67. [OpenAI — ChangeRadar](https://changeradar.ai/tools/openai-news) — ChangeRadar，2026-11-27
68. [Artificial Intelligence News](https://gadgetsnow.indiatimes.com/topic/Artificial-Intelligence/news/6) — Gadgets Now，2026-11-22
