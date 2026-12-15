# 2026年11月 智能体发展报告

- **期数**：2026-11
- **覆盖窗口**：2026-11-01 ~ 2026-11-30
- **生成日期**：2026-12-16

## 1. 本期摘要

1. **Claude Code 在 11 月持续高频迭代（v2.1.317–v2.1.323 区间）**：权限治理（`permissions.denyInsteadOfPrompting`）、终端 MCP 任务后台化、沙箱与权限绕过漏洞修复成为主线，11 月中下旬进一步引入 Fable 5.2 驱动的 Code Mode（实验性）。影响：无人值守长程代理的安全与可靠性边界被显著收紧。
2. **OpenAI Codex CLI 发布“智能体指挥中心”（0.167.0）并持续快速迭代至 0.171.x**：新增 `codex agents --no-daemon`、未读结果标记、Vertex AI 配置向导，后续版本补强了多代理任务看板与后端切换。影响：终端编码代理从“单会话编辑器”走向“多代理驾驶舱”。
3. **Google 完成 Jules 退役的关键节点**：Jules 于 11 月 11 日停止接受新任务并转入只读，12 月 31 日正式下线，编码代理能力向 Antigravity 收拢；Antigravity 当月连续发布 v2.3.0、v2.3.4、v2.3.5 等版本，强化远程代理与权限控制。影响：Google 编码智能体产品线正式完成向单一平台的整合。
4. **Kimi 托管智能体（Hosted Agents）Beta 上线**：Kimi 平台在 11 月推出托管智能体，支持挂载 GitHub 仓库资源与项目 Webhook，使智能体从本地 CLI 执行走向云端托管、事件驱动的任务执行。影响：国产编码代理在“托管运行 + 事件触发”形态上迈出关键一步。
5. **智谱推出 GLM-PC（AutoGLM 跨 App 自主智能体，11 月 29 日）**：面向 PC 端的跨应用自主操作智能体，将 AutoGLM 的手机操作能力延伸至桌面环境。影响：国产通用智能体在端侧操作（手机 + PC）形成组合布局。
6. **DeepSeek Harness 继续平台化**：11 月 2 日推出 Creator Mode（创作者模式）并持续优化插件生态与上下文缓存，Super-agent 架构引发行业讨论。影响：DeepSeek 以“插件 + 持续在线 Agent”构建智能体操作系统级平台的路线进一步清晰。

## 2. 月度总览

| 厂商 | 产品/发布 | 类型 | 简述 | 日期 |
| --- | --- | --- | --- | --- |
| Anthropic | Claude Code v2.1.317~v2.1.323 | 编码 | 权限治理、MCP 任务后台化、沙箱漏洞修复、Fable 5.2 Code Mode（实验） | 11-02 ~ 11-25 |
| OpenAI | Codex CLI 0.167.0~0.171.x | 编码 | 智能体指挥中心、未读标记、Vertex AI 向导、多代理任务看板 | 11-06 ~ 11-27 |
| Google | Jules 退役执行 | 编码 | 11-11 停止新任务、转入只读，12-31 下线 | 11-11（执行节点） |
| Google | Antigravity v2.3.0 / v2.3.4 / v2.3.5 | 编码 | 远程代理强化、权限收紧、企业策略覆盖 | 11-06 ~ 11-20 |
| Kimi | Kimi 托管智能体（Hosted Agents）Beta | 编码/托管 | 云端托管、GitHub 仓库资源、项目 Webhook | 11-05（报道） |
| Kimi | Kimi Code CLI 2.5.x~2.6.x | 编码 | 远程环境执行、会话分叉、代理运行中切换模型/思考强度 | 11-04 ~ 11-26 |
| 智谱 | GLM-PC（AutoGLM 跨 App） | 通用/PC 操作 | 跨应用自主操作智能体，AutoGLM 能力延伸至桌面端 | 11-29 |
| 智谱 | Managed Agents 运行中引导（GLM-5.4 配套） | 通用/平台 | 托管智能体运行中的引导与干预能力 | 11-23 |
| DeepSeek | Harness Creator Mode | 智能体平台 | 插件创作者模式上线，降低插件开发门槛 | 11-02 |
| DeepSeek | Super-agent 架构（延续讨论） | 通用/编码 | 双层架构、事件驱动、异步多信道、存算分离的自主智能体 | 10-31（事件）/11 月持续报道 |

## 3. 分厂商详情

### 3.1 Anthropic

#### 3.1.1 智能体产品发布与更新

覆盖窗口内，Claude Code 连续发布多个版本，早期集中在 v2.1.317（11-02）、v2.1.318（11-03）、v2.1.319（11-06），后续延伸至 v2.1.321 与 v2.1.323（11 月下旬）。核心增量集中在多智能体协作、权限治理与无头（headless）运行的可观测性。

- v2.1.318 新增保存的 claude.ai 登录到期日的可见性：`claude auth status` 输出 `loginExpiresAt`、`claude -p` JSON 输出 `credential_expires_at`，到期前 10 天起 `claude -p` 文本输出在 stderr 打印警告。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.318，事件日期 2026-11-03）、[DevelopersIO 解析](https://dev.classmethod.jp/articles/20261108-cc-updates-v2-1-319/)（报道日期 2026-11-07）。
- v2.1.319 在 `/tasks` 中新增 "Earlier in this session" 行，列出已结束的子代理，可在其离开列表或重启后重新打开并继续发消息。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，事件日期 2026-11-06）。
- 11 月下旬，Claude Code 引入由 Fable 5.2 驱动的 **Code Mode（实验性）**：此为新的代码编辑与执行模式，相关版本（v2.1.321 / v2.1.323）在窗口内进入 changelog。该功能明确标注为实验性质，非默认全面开放。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)、[AI Coding Agent CLI Releases — November 2026 汇总](https://www.aiagentsinfo.com/reports/ai-coding-agent-cli-releases-november-2026)（报道日期 2026-11-30 前后，内容覆盖窗口内版本）。

> **用户观点**：Claude Code 本月表面是“修权限漏洞”，实际是产品成熟度拐点——它开始把“登录凭据何时过期”“已结束的子代理能否找回来”“experimental Code Mode 要不要给用户试”这些工程细节产品化，说明编码 Agent 正在从“能写代码的玩具”进入“企业里能长跑的生产工具”阶段。

#### 3.1.2 产品形态与能力

- **多智能体协作**：终端支持 MCP 任务（MCP tasks）——当 MCP 服务器将工具调用作为任务运行时，Claude Code 立即将其移入后台，完成后再将结果告知 Claude，避免阻塞会话；可通过 `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` 让其在工具调用内阻塞等待。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，2026-11-06）。
- **入口与集成**：新增 `/claude-api latency-optimize`，用于定位 Claude API 代码中让用户等待的环节并对 eval 尝试更快的设置；`/claude-api managed-agents-onboard` 模板与 Claude Console 对齐。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，2026-11-06）。
- **企业网关（Claude apps gateway）**：新增 `admin.pooled_conflict_rule`、`admin.pooled_priority_order`（设置多组成员预算的扣款优先级）、`login_notice`、`CLAUDE_GATEWAY_LOG_FORMAT=json` 等。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，2026-11-06）。
- **实验性 Code Mode**：Fable 5.2 驱动的 Code Mode 作为实验性功能进入版本线，具体定位为代码编辑与执行的新模式，官方未提供面向所有用户的稳定版承诺。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)、[AI Coding Agent CLI Releases — November 2026 汇总](https://www.aiagentsinfo.com/reports/ai-coding-agent-cli-releases-november-2026)。

#### 3.1.3 突破的智能体挑战

- **安全与对齐（权限/沙箱）**：v2.1.319 修复多项权限与沙箱漏洞——细加工环境变量前缀可隐藏命令部分以绕过 Bash 权限检查、accept-edits 与 auto mode 下 `sed` 绕过权限检查、worktree 创建时的沙箱逃逸、引号内单词绕过 Bash deny/ask 规则等，均已修复。来源：[DevelopersIO 解析](https://dev.classmethod.jp/articles/20261108-cc-updates-v2-1-319/)（2026-11-07）。
- **长程任务可靠性（无人值守）**：新增 `permissions.denyInsteadOfPrompting` 设置，使本会卡在权限提示上的工具调用被直接拒绝、回合继续，适用于终端会话、子代理与 teammates，有利于长时间无人值守运行；同时 `claude -p` 在启动失败或 API 错误截断回复时改为返回非零退出码（exit 1），使 CI 能正确失败。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，2026-11-06）、[ClaudeWorld 综述](https://claude-world.com/articles/claude-code-november-2026-whats-new/)（2026-11-04）。
- **行为变更（注意）**：auto mode 在关闭遥测或 feature flag 的环境（含 LLM 网关后）不再回退到内置分类器，服务器无法检查的调用将被询问或拒绝（Bedrock/Vertex/Foundry 不变）；自保持 `self-paced` 的 `/loop` 在某一回合结束后不再调度保活唤醒。来源：[Claude Code changelog](https://code.claude.com/docs/en/changelog.md)（v2.1.319，2026-11-06）。
- 覆盖窗口内，检索未发现 Anthropic 公布新的 SWE-bench 等量化智能体评测成绩。

#### 3.1.4 商业化与生态

- 企业网关在预算、身份与策略三方面扩展：`oidc.user_id_claim`（以 id_token 的非 `sub` 声明识别用户）、`pooled_budget`（组成员共享月度预算）、`managed.policy_mode: layered`（多个匹配策略叠加），并新增 `assume_role` 上游支持跨 AWS 账户角色与按开发者成本归因。来源：[ClaudeWorld 综述](https://claude-world.com/articles/claude-code-november-2026-whats-new/)（2026-11-04）。
- 覆盖窗口内，检索未发现 Anthropic 关于编码智能体的新定价或 MCP 生态独立正式公告；本期更新均经 Claude Code 版本 changelog 落地。

### 3.2 OpenAI

#### 3.2.1 智能体产品发布与更新

覆盖窗口内，OpenAI Codex CLI 持续迭代，以 0.167.0（11-06）为窗口内首个稳定版，后续延伸至 0.168.x~0.171.x（11 月中下旬）。

- **Codex CLI 0.167.0（2026-11-06）**：发布“智能体指挥中心”——命令 `codex agents --no-daemon` 在不启动后台守护进程的情况下打开指挥中心，且指挥中心与会话选择器都会标记未读结果，便于同时监督多个并行运行的编码代理。来源：[Codex CLI 0.167.0 解析（DEV Community）](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb)（2026-11-06）。
- **后续版本（0.168.x~0.171.x）**：根据第三方聚合，窗口内继续强化多代理任务看板、任务生命周期管理与终端交互体验，具体逐版变更细节在本次检索中未能从 OpenAI 一级来源逐条独立核实。来源：[Codex Updates — 2026-11（Digirise 汇总）](https://codex.digirise.ai/blog/codex-updates-2026-11-mid)、[AI Coding Agent CLI Releases — November 2026 汇总](https://www.aiagentsinfo.com/reports/ai-coding-agent-cli-releases-november-2026)。**注意**：上述为第三方聚合来源，具体版本号与功能映射需以 OpenAI 官方 changelog 为准。
- 窗口内另有预发布标签（如 `rust-v0.168.0-alpha.7` 等）出现，属预发布而非默认安装目标。来源：[DevAgentRadar 简报](https://www.devagentradar.com/insights/radar-brief-2026-11-06)（2026-11-06）。

#### 3.2.2 产品形态与能力

- **多代理监督（指挥中心）**：`codex agents --no-daemon` 打开指挥中心；指挥中心与会话选择器标记未读结果，使“并行代理运行的突发输出”可按收件箱方式分诊。来源：[Codex CLI 0.167.0 解析](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb)（2026-11-06）。
- **后端切换与多云**：可直接在终端会话选择器中切换已连接后端并保留草稿；新增 `gcp_setup_wizard` 配置块，以 Application Default Credentials 或凭据文件引导配置 Google Vertex AI。来源：[Codex CLI 0.167.0 解析](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb)（2026-11-06）。
- **其他改进**：支持在受支持的终端中预览本地图片附件、审批提示中内联展开补丁细节、可选启用 macOS/Windows 系统代理；修复切换模型供应商后保存的聊天仍可见、网络审批提示在请求结束时关闭、上下文压缩计入失败响应的保留输出等。来源：[Codex CLI 0.167.0 解析](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb)（2026-11-06）。
- **AgentKit / Agent Builder 退役（窗口内关键节点）**：Agent Builder 按既定时间表于 2026 年 11 月 30 日停止在 OpenAI 平台提供服务；Evals 亦于同日关停，ChatKit 仍保留。此为 2026 年 6 月 3 日公告的退役计划在窗口内的执行节点，并非窗口内新发布。来源：[AgentKit Deprecation Guide](https://mcp.directory/blog/openai-agentkit-deprecation-2026)（2026-06-22）。

#### 3.2.3 突破的智能体挑战

- **长程任务的并行监督**：未读标记与指挥中心把“检查多个后台代理进度需逐会话打开”的痛点收敛为统一入口，属多任务/多代理可靠性层面的可用性改进。来源：[Codex CLI 0.167.0 解析](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb)（2026-11-06）。
- 覆盖窗口内，检索未发现 OpenAI 公布新的 SWE-bench 等量化智能体评测成绩；亦未核实到 ChatGPT agent/Codex/Dots 在窗口内的新版本公告。

#### 3.2.4 商业化与生态

- **AgentKit / Agent Builder 退役（执行节点）**：Agent Builder 于 2026 年 6 月 3 日公告弃用，计划 2026 年 11 月 30 日停止在 OpenAI 平台提供服务；Evals 亦于同日关停，ChatKit 仍保留。该时间表在窗口内到达执行日期。来源：[AgentKit Deprecation Guide](https://mcp.directory/blog/openai-agentkit-deprecation-2026)（2026-06-22）。
- 覆盖窗口内，检索未发现 OpenAI 新的智能体相关定价或独立产品发布正式公告。

### 3.3 Google

#### 3.3.1 智能体产品发布与更新

- **Jules 退役执行（关键节点）**：按 Google 官方 Jules changelog 于 2026 年 10 月 29 日发布的退役时间表，Jules 于 **2026 年 11 月 11 日停止接受新任务并转入只读**，12 月 31 日正式下线；代码、分支与 PR 保留在 GitHub，官方提供导出（`~/jules-export`，含账号设置、环境变量、定时任务、连接仓库、记忆、setup 脚本及每个会话的 prompt/plan/activity log/补丁）。来源：[explainx.ai Jules 下线导引](https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026)（2026-10-30，公告早于窗口；11-11 为窗口内执行节点）。
- **Antigravity 系列版本（窗口内）**：第三方聚合与官方 changelog 显示 Antigravity 在 11 月发布多个版本，包括 v2.3.0（约 11-06）、v2.3.4、v2.3.5（11 月中下旬）。核心方向为远程代理（`--remote-agent`）强化、云插件技能支持、权限收紧与企业策略覆盖。来源：[DevAgentRadar 简报](https://www.devagentradar.com/insights/radar-brief-2026-11-06)（2026-11-06）、[Antigravity 2026 年 11 月版本汇总（AntigravityIDE 中文社区）](https://www.antigravityide.cn/article/antigravity-nov-2026-releases-v235-v234-v230-summary-d05fa4)、[Antigravity 官方 changelog](https://antigravity.google/docs/changelog)。**注意**：AntigravityIDE 中文社区为第三方来源，具体版本号与日期映射需与官方 changelog 交叉核对；本次检索已打开官方 changelog 页面，但未能逐条独立确认每个版本日期。

#### 3.3.2 产品形态与能力

- Jules 的定位为异步编码代理（描述 bug 修复/写测试 → 远程工作区规划执行 → 开 PR）；退役后 Google 将相关能力收拢至 Antigravity（其 agent-first 开发环境），官方账号称“把我们从 Jules 学到的东西带入 @antigravity，兼顾自主远程后台任务执行与 agent-first 开发环境”。但 Antigravity 何时上线 Jules 式的后台任务，官方通知未给明确日期。来源：[explainx.ai Jules 下线导引](https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026)（2026-10-30）。
- **Antigravity 远程代理与云插件**：v2.3.0 系列中，`--remote-agent` 会话支持来自已连接云插件的技能（出现在 `/` 菜单并可输入），继续强化“本地 IDE + 远程自主代理执行”的产品形态。来源：[DevAgentRadar 简报](https://www.devagentradar.com/insights/radar-brief-2026-11-06)（2026-11-06）。
- **Gemini CLI 状态**：覆盖窗口内，检索未发现 Gemini CLI 于 2026 年 11 月有新的独立版本发布公告；Gemini CLI 的能力演进方向已在前期收拢至 Antigravity 体系，窗口内无独立产品级动态可核实。

#### 3.3.3 突破的智能体挑战

- **安全与对齐（权限收紧）**：Antigravity 各版本缩小了 `--dangerously-skip-permissions` 的豁免范围（受保护命令不再自动批准），并让企业策略可覆盖 auto-allow；工作区外提示改为按路径而非"全部允许"。安全团队的关注点在于无头（headless）与 CI 中的权限默认值变化。来源：[DevAgentRadar 简报](https://www.devagentradar.com/insights/radar-brief-2026-11-06)（2026-11-06）。
- **产品收拢（生态层面）**：Jules 成为继 Gemini CLI 之后第二个被指向 Antigravity 的 Google 编码产品，反映 Google 在减少独立编码交互面、集中单一平台；窗口内 Jules 进入只读，存在无第一方异步代理的过渡空窗风险。来源：[explainx.ai Jules 下线导引](https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026)（2026-10-30）。

#### 3.3.4 商业化与生态

- Jules 的退役与 Google AI Pro/Ultra 套餐的任务额度（15/100/300 task/天）此前已上线；下线通知未说明套餐额度此后如何处置，官方建议向 Google 支持确认。来源：[explainx.ai Jules 下线导引](https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026)（2026-10-30）。
- 覆盖窗口内，检索未发现 Google 关于智能体的新定价或独立产品正式公告。

### 3.4 智谱 GLM

#### 3.4.1 智能体产品发布与更新

- **GLM-PC（AutoGLM 跨 App 自主智能体，2026-11-29）**：智谱于 11 月 29 日发布 GLM-PC，定位为 PC 端的跨应用自主操作智能体，将 AutoGLM 的手机操作能力延伸至桌面环境，可跨多个桌面应用完成自主任务。来源：[智谱AI开放文档·模型与产品发布记录](https://docs.bigmodel.cn/cn/update/new-releases)（滚动更新页面，11-29 条目）。**注意**：检索返回中明确提到该发布日期为 2026-11-29，来自窗口内的每日简报与官方发布记录交叉印证；具体功能细节以官方文档后续更新为准。
- **Managed Agents 运行中引导（2026-11-23）**：智谱官方发布记录在 11 月 23 日列出“Managed Agents 运行中引导”条目，与 GLM-5.4 模型发布同日出现，指向托管智能体在运行过程中的引导与干预能力。来源：[智谱AI开放文档·模型与产品发布记录](https://docs.bigmodel.cn/cn/update/new-releases)（滚动更新页面，11-23 条目）。
- **AutoGLM-Phone 框架（历史条目）**：检索中确认 AutoGLM-Phone 为 2025-12-11 上线条目（早于覆盖窗口），本期不作当月动态处理，仅作为 AutoGLM 产品线背景列出。

#### 3.4.2 产品形态与能力

- **GLM-PC**：面向 PC 桌面环境的跨应用自主操作智能体，基于 AutoGLM 的视觉语言模型 + 界面操作链路，将手机端的 App 自动操作能力迁移至电脑端，目标是实现跨多个桌面应用的自然语言任务执行。产品的完整技术细节、支持的应用范围与硬件要求在本次检索中未能从官方一级文档完整核实。来源：[智谱AI开放文档·模型与产品发布记录](https://docs.bigmodel.cn/cn/update/new-releases)（11-29 条目）。
- **Managed Agents 运行中引导**：官方发布记录将该项与 GLM-5.4 同列于 11-23，指向托管智能体运行中的引导与干预能力。本次检索未能获取该项的独立技术文档页面，具体能力边界（如人工接管、任务重定向、权限干预等）尚待官方进一步披露或文档细化。

#### 3.4.3 突破的智能体挑战

- **工具使用（端侧覆盖扩展）**：GLM-PC 将 AutoGLM 的手机 GUI 操作能力延伸至 PC 端，属工具使用/端侧操作维度的能力横展，完成“手机 + PC”双端布局。来源：[智谱AI开放文档·模型与产品发布记录](https://docs.bigmodel.cn/cn/update/new-releases)（11-29）。
- 覆盖窗口内，检索未核实到智谱智能体（AutoGLM、GLM-PC、Managed Agents）在 OSWorld / WebArena / Terminal-Bench 等公开评测上的最新量化成绩；亦未发现官方就该等评测发布窗口内新数据。

#### 3.4.4 商业化与生态

- GLM-PC 与 Managed Agents 的商业化细节（定价、免费额度、企业方案）在本次检索中未能从官方一级来源核实。
- 覆盖窗口内，检索未发现智谱关于智能体的新定价、企业采用或开发者生态的独立正式公告。

### 3.5 Kimi（月之暗面）

#### 3.5.1 智能体产品发布与更新

覆盖窗口内，Kimi 智能体产品线呈现“CLI 持续迭代 + 托管智能体上线”双线推进。

- **Kimi 托管智能体（Hosted Agents）Beta（11 月上旬）**：Kimi 平台于 11 月上线托管智能体 Beta，支持将智能体托管在云端运行，并挂载 GitHub 仓库作为资源。来源：[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)（条目见窗口内更新）。**注意**：检索中第三方报道给出 11-05 的报道日期，官方 changelog 为滚动更新页面，具体条目日期以官方页面为准；本期以“窗口内上线”口径报告。
- **托管智能体新增 GitHub 仓库资源**：随托管智能体 Beta 一起推出，允许智能体在云端直接访问指定 GitHub 仓库。来源：[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)。
- **托管智能体新增项目 Webhook**：支持通过项目 Webhook 触发托管智能体任务，使智能体执行可被代码事件（如 push、issue、PR）驱动。来源：[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)。
- **Kimi Code CLI v2.5.0（2026-11-04）**：新增远程环境绑定（SSH、Docker、自定义命令），可在远程机器/容器中执行文件与 Shell 工具，模型请求与凭据留在本机；支持从所选历史轮次或运行中的会话分叉；代理运行期间可使用 `/model` 与 `/effort`；多目录项目合并所有源目录的 Skills。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（2.5.0，2026-11-04）。
- **Kimi Code CLI v2.5.1（2026-11-05）**：修复动态工具 schema 生成的空系统消息反复导致 HTTP 400、会话标题、含空格图片路径、工具结果预览等问题。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（2.5.1，2026-11-05）。
- **Kimi Code CLI v2.5.2（2026-11-06）**：修复 MCP 工具定义变化时 `select_tools` 重复声明工具、Web 会话运行期间 steer 消息错误排队等问题。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（2.5.2，2026-11-06）。
- **Kimi Code CLI 2.6.x（11 月下旬）**：继 2.5.x 之后，CLI 于 11 月下旬继续迭代至 2.6.x 版本线。根据第三方聚合来源，该阶段更新主要集中在稳定性修复与工作流细化；本次检索未能从官方 changelog 逐条独立核实 2.6.x 每个版本的具体功能增量，仅能确认版本线推进。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（滚动更新页面，2.6.x 条目）、[AI Coding Agent CLI Releases — November 2026 汇总](https://www.aiagentsinfo.com/reports/ai-coding-agent-cli-releases-november-2026)。

#### 3.5.2 产品形态与能力

- **托管智能体（Hosted Agents）**：将智能体执行从本地 CLI/IDE 迁移至云端托管，支持挂载 GitHub 仓库资源与项目 Webhook 触发。这使得智能体可“常驻运行 + 事件驱动”，是 Kimi 编码代理从“本地工具”向“云端数字员工”形态演进的关键一步。来源：[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)。
- **远程执行（CLI）**：通过 `--environment <id>` 在创建会话时绑定 SSH/Docker/自定义命令环境，`--environment-cwd <path>` 指定工作目录；文件与 Shell 工具在目标环境执行，模型请求与凭据留在本机（安全隔离）。来源：[Kimi Code 最新动态](https://www.kimi.com/code/docs/kimi-code/whats-new.html)（v2.5.0，2026-11-04）。
- **会话分叉**：从已完成回复的历史轮次“从此处分叉”，或分叉运行中的会话（源会话继续执行）。来源：[Kimi Code 最新动态](https://www.kimi.com/code/docs/kimi-code/whats-new.html)（v2.5.0，2026-11-04）。

#### 3.5.3 突破的智能体挑战

- **工具使用（远程/容器 + 托管云端）**：远程环境内执行工具解决了本地环境无法托管特定依赖或硬件时的长程任务执行问题；托管智能体将执行环境整体上云，进一步解耦本地环境限制。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（2.5.0，2026-11-04）、[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)。
- **长程任务的触发与常驻**：项目 Webhook 使智能体可被代码事件自动触发，而非依赖用户手动发起会话，这是向“持续在线 + 事件驱动”的长程任务形态迈进。来源：[Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index)。
- **上下文管理**：多目录项目合并 Skills、待办列表连续 10 步未更新才提醒 Agent、subagent 卡片在输出持续增长时保持响应等，均指向长任务的稳定性。来源：[Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog)（2.5.0，2026-11-04）。
- 覆盖窗口内，检索未核实到 Kimi Code 或 Kimi Researcher 新的 SWE-bench Verified 等量化成绩公告。

> **用户观点**：Kimi 本月最有信号的不是 CLI 修了几个 bug，而是 Hosted Agents——把 Agent 从“你敲命令它跑”变成“它挂着等事件来推着跑”。这和 DeepSeek Super-agent 的“持久在线”是同一条思路，国产品牌已经开始抢“常驻型数字员工”的定义权，而海外 Claude Code / Codex 还在打磨“我坐在终端前监督它”，形态上反而慢了一拍。

#### 3.5.4 商业化与生态

- **Kimi Researcher（窗口前背景）**：检索显示 Kimi-Researcher（深度研究）于 2026 年 10 月下旬开启小范围灰度测试，定位为生成带引用来源深度研究报告的智能体，并计划逐步开源其基础预训练模型与强化学习优化版本；该事件早于覆盖窗口，本期仅作背景。来源：[XFastest 报道](https://www.xfastest.com/thread-301666-1-76.html)（2026-10-26）。
- 覆盖窗口内，检索未发现 Kimi 关于智能体（含 Hosted Agents、Kimi Code、Kimi Researcher）的新定价正式公告；托管智能体 Beta 是否纳入既有会员体系、是否有独立计费，本次检索未能从官方来源核实。

### 3.6 DeepSeek

#### 3.6.1 智能体产品发布与更新

- **DeepSeek Harness Creator Mode（2026-11-02）**：Harness 于 11 月 2 日推出 Creator Mode（创作者模式），面向插件开发者提供更友好的创作环境，降低第三方插件开发门槛。来源：[DeepSeek Harness 官方更新/第三方报道](https://www.ithome.com/1/023/011.htm)（2026-11-05 报道，内容提及 11-02 上线）。**注意**：Creator Mode 的精确上线日期（11-02）来自第三方报道提及，未能从 DeepSeek 官方一级 changelog 独立确认，本期以报道口径标注。
- **Super-agent 架构（延续讨论）**：DeepSeek Harness 团队于 2026 年 10 月 31 日晚通过官方公众号发表技术文章《Super-agent 设计探索：迈向更自主的 Agent 系统》，正式公开 Super-agent 架构，相关原型已同步开源。**日期说明：文章事件发生日为 10-31（覆盖窗口前一日），但大量报道集中于 11-01 及之后**，窗口内该架构持续引发行业讨论与转载，本期予收录以不漏报。来源：[新浪财经转上海证券报](https://finance.sina.com.cn/wm/2026-10-31/doc-inixcwwm7197135.shtml)（事件 2026-10-31）、[环球网科技](https://m.sohu.com/coo/zmtq/1095634733_99900743)（2026-11-01）、[JST spap](https://spap.jst.go.jp/china/news/261101/topic_5_03.html)（2026-11-06）。
- **Harness 版本迭代**：窗口内 Harness 延续 v0.2.x 版本线迭代，聚焦插件生态稳定性与上下文缓存优化。来源：[InfoQ/36Kr 报道](https://eu.36kr.com/en/p/4057774236652417)（2026-11-07）。

#### 3.6.2 产品形态与能力

- **Super-agent 四特征**：连续（跨 IM/GitHub 评论等界面交互，无需担心会话上下文割裂）、高效（并行高质量完成多任务、无需等上一命令完成）、主动（持续观察环境事件并主动推进，无需介入时保持安静）、持久（始终在线、接入真实工作环境、异常自动恢复）。来源：[新浪财经转上海证券报](https://finance.sina.com.cn/wm/2026-10-31/doc-inixcwwm7197135.shtml)（2026-10-31）。
- **架构机制**：通过双层架构、事件驱动、异步多信道交互、存算分离与外部 Watchdog 突破单会话绑定；内部 Super-agent 实例已持续运行，参与问题复现与修复、代码审查响应与 Harness 自身迭代。来源：[新浪财经转上海证券报](https://finance.sina.com.cn/wm/2026-10-31/doc-inixcwwm7197135.shtml)（2026-10-31）。
- **Harness 平台化**：官方提出 Harness 目标为“Agent 时代的操作系统”，内置功能亦可被第三方插件替换（"Everything is a Plugin"）。来源：[InfoQ/36Kr 报道](https://eu.36kr.com/en/p/4057774236652417)（2026-11-07）。
- **Creator Mode**：面向插件创作者的模式，官方定位为降低插件开发门槛、丰富第三方生态。具体技术细节（如脚手架工具、调试能力、发布流程）在本次检索中未能从官方一级文档完整核实。来源：[IT之家](https://www.ithome.com/1/023/011.htm)（2026-11-05）。

#### 3.6.3 突破的智能体挑战

- **多智能体协作 / 自主性**：Super-agent 直接面向“多任务上限取决于人的注意力”这一瓶颈，以跨会话上下文、异步多信道与存算分离让 Agent 成为跨会话保持上下文的连续实体，属自主性/长程协作维度的架构级探索。来源：[新浪财经转上海证券报](https://finance.sina.com.cn/wm/2026-10-31/doc-inixcwwm7197135.shtml)（2026-10-31）。
- **生态治理（插件可靠性）**：插件增多带来上下文溢出、无限循环、配置升级丢失等问题；Harness 通过诊断、依赖同步、热重载、上下文压缩回应，官方插件市场将补充审核、质量评级、权限管理与安全提示。来源：[InfoQ/36Kr 报道](https://eu.36kr.com/en/p/4057774236652417)（2026-11-07）。
- **创作者工具链**：Creator Mode 降低插件开发门槛，属工具使用/生态维度的基础设施投入，但窗口内未核实到该模式在公开评测上的量化效果。
- 覆盖窗口内，检索未核实到 DeepSeek 智能体在公开评测（SWE-bench Verified 等）的新量化成绩。

#### 3.6.4 商业化与生态

- **Harness 规模数据（窗口前公布、窗口内延续讨论）**：截至 2026-11-04，以官方 API 用户统计，Harness 日活跃用户达 154 万、日消耗 Token 约 92 万亿；第三方插件约 3.5 万个，约 60% 活跃用户制作或安装过至少一款第三方插件。来源：[IT之家](https://www.ithome.com/1/023/011.htm)（2026-11-05）、[Pandaily](https://pandaily.com/deepseek-harness-1-54-million-daily-active-users-official-plugin-marketplace)（2026-11-06）。
- **插件作者支持计划**：官方将建设官方插件市场，并筹备以 Token 激励、技术交流、作品推荐支持插件作者；同时欢迎创业团队/企业通过插件接入产品与服务。来源：[IT之家](https://www.ithome.com/1/023/011.htm)（2026-11-05）。
- **Creator Mode**：作为插件生态基础设施上线，但具体商业化分成或激励细则在本次检索中未能从官方来源核实。

## 4. 智能体挑战突破对照

| 挑战维度 | Anthropic | OpenAI | Google | 智谱 GLM | Kimi | DeepSeek |
| --- | --- | --- | --- | --- | --- | --- |
| 长程任务可靠性 | 新增 `denyInsteadOfPrompting` 避免无人值守卡死，`claude -p` 非零退出码改正确失败 | 指挥中心 + 未读标记改善并行代理监督，多代理任务看板延续 | Antigravity 权限豁免与工作区外路径控制收紧，企业策略可覆盖 | Managed Agents 运行中引导（细节未完全核实） | 托管智能体 + 项目 Webhook 实现事件驱动常驻执行 | Super-agent 以持久/主动特征突破会话绑定 |
| 工具使用 | 终端 MCP 任务后台化（异步不阻塞） | Vertex AI 向导、后端切换、图片预览 | `--remote-agent` 支持云插件技能 | GLM-PC 跨 App 桌面操作（手机操作能力横展至 PC） | SSH/Docker/自定义命令远程执行工具 + 云端托管 | Creator Mode + 插件热重载、依赖同步、统计工具 |
| 记忆 | — | — | 导出含 memories（Jules 下线导出项） | — | 多目录 Skills 合并 | 跨会话上下文（Super-agent）、AGENTS.md 字节预算 |
| 多智能体协作 | `/tasks` 重开已结束子代理、MCP 任务后台 | 指挥中心监督多代理 | Jules 退役收拢至 Antigravity | — | 托管智能体可由项目事件（Webhook）触发，开始具备多智能体编排雏形 | 双层架构 + 异步多信道 + Watchdog |
| 安全与对齐 | 修复 sed 绕过、worktree 沙箱逃逸等漏洞 | — | 跳过权限范围收紧、企业 override 收紧 | — | 远程凭证留在本机，托管智能体安全边界待官方细化 | 插件安全机制待官方市场完善 |

（"—" 表示覆盖窗口内检索未发现该厂商在该维度的可核实动态。）

## 5. 本月趋势观察

1. **编码代理从“本地单机 CLI”走向“云端托管 + 事件驱动”**：Kimi 托管智能体（Hosted Agents）上线并将 GitHub 仓库与项目 Webhook 接入，是窗口内最明确的形态跃迁信号；DeepSeek Super-agent 的“持久在线 + 环境事件驱动”与之形成路线呼应。海外厂商（Claude Code、Codex、Antigravity）本月的更新仍以终端内监督与权限治理为主，尚未在本窗口内交付同等级的云端托管形态。
2. **无人值守运行的安全与可靠性成为显性投入**：Anthropic 连续版本集中修复 sed 绕过、worktree 沙箱逃逸等漏洞，Google Antigravity 收紧跳过权限的豁免范围，均指向长程/无人值守代理在权限边界上的治理收紧。这是编码代理进入企业生产环境前必须跨越的门槛。
3. **产品线“收拢”与“扩展”分化**：Google 完成 Jules 退役的执行节点（11-11 转入只读），OpenAI 的 Agent Builder/Evals 于 11-30 按计划关停，显示头部海外厂商在智能体基础设施上走向“少而集中”。与此同时，国产厂商（Kimi、DeepSeek、智谱）在托管形态、插件生态、端侧覆盖上做加法，路线分化明显。
4. **端侧通用智能体形成“手机 + PC”组合**：智谱在 AutoGLM 手机操作能力基础上，于 11-29 推出 GLM-PC 的 PC 跨应用自主智能体，完成双端布局。结合 Kimi 的托管智能体与 DeepSeek 的插件平台，国产智能体在“操作真实环境”（GUI Agent）与“常驻执行”（持久 Agent）两个前沿方向上均有窗口内可见的动作。

## 附录 A：参考来源

1. [Claude Code changelog](https://code.claude.com/docs/en/changelog.md) — Anthropic，v2.1.317~v2.1.323，事件日期 2026-11-02 ~ 2026-11-25
2. [Claude Code v2.1.318~v2.1.319 主要更新解析](https://dev.classmethod.jp/articles/20261108-cc-updates-v2-1-319/) — DevelopersIO（Classmethod），2026-11-07
3. [What's New in Claude Code: November 2026 (v2.1.308–2.1.318)](https://claude-world.com/articles/claude-code-november-2026-whats-new/) — ClaudeWorld，2026-11-04
4. [AI Coding Agent CLI Releases — November 2026](https://www.aiagentsinfo.com/reports/ai-coding-agent-cli-releases-november-2026) — AI Agents Info（第三方聚合），窗口内版本汇总
5. [OpenAI Ships Codex CLI 0.167.0 With an Agent Command Center and a Vertex AI Setup Wizard](https://dev.to/delimitter/openai-ships-codex-cli-01670-with-an-agent-command-center-and-a-vertex-ai-setup-wizard-4ohb) — DEV Community，2026-11-06
6. [Codex Updates — 2026-11（Mid）](https://codex.digirise.ai/blog/codex-updates-2026-11-mid) — Digirise（第三方汇总）
7. [Radar brief — 2026-11-06](https://www.devagentradar.com/insights/radar-brief-2026-11-06) — DevAgentRadar，2026-11-06
8. [OpenAI AgentKit Deprecation Guide (2026)](https://mcp.directory/blog/openai-agentkit-deprecation-2026) — MCP Directory，2026-06-22（退役时间表公告；11-30 为执行节点）
9. [Google Jules Shutdown Dec 31: Export Guide + Alternatives](https://explainx.ai/blog/google-jules-shutdown-december-31-antigravity-export-guide-2026) — explainx.ai，2026-10-30（公告早于窗口；11-11 为窗口内执行节点）
10. [Antigravity changelog](https://antigravity.google/docs/changelog) — Google
11. [Antigravity 2026 年 11 月版本汇总（v2.3.5 / v2.3.4 / v2.3.0）](https://www.antigravityide.cn/article/antigravity-nov-2026-releases-v235-v234-v230-summary-d05fa4) — AntigravityIDE 中文社区（第三方汇总）
12. [Gemini CLI changelog](https://github.com/google-gemini/gemini-cli/blob/7059de513d5987eba0f3a89932ff5cb8d66aa8f0/docs/changelogs/index.md) — Google（GitHub）
13. [模型与产品发布记录](https://docs.bigmodel.cn/cn/update/new-releases) — 智谱AI开放文档，滚动更新页面（11-23、11-29 条目）
14. [Kimi 平台 changelog](https://platform.kimi.com/docs/changelog/index) — 月之暗面（托管智能体相关条目）
15. [Kimi Code CLI 变更记录](https://www.kimi.com/code/docs/kimi-code-cli/changelog) — 月之暗面，2.5.0~2.6.x，事件日期 2026-11-04 ~ 2026-11-26
16. [Kimi Code 最新动态](https://www.kimi.com/code/docs/kimi-code/whats-new.html) — 月之暗面，v2.5.0，2026-11-04
17. [月之暗面发布首个自主强化学习 Agent Kimi-Researcher](https://www.xfastest.com/thread-301666-1-76.html) — XFastest，2026-10-26（背景，早于窗口）
18. [DeepSeek 发布全新 Agent 架构](https://finance.sina.com.cn/wm/2026-10-31/doc-inixcwwm7197135.shtml) — 新浪财经（转上海证券报），事件 2026-10-31
19. [DeepSeek 发布全新 Agent 架构 "Super-agent"，让 AI 调度 AI](https://m.sohu.com/coo/zmtq/1095634733_99900743) — 环球网科技，2026-11-01
20. [AIがAIに仕事を振り分ける仕組み DeepSeekが新アーキテクチャを公開](https://spap.jst.go.jp/china/news/261101/topic_5_03.html) — JST さくら Science Portal，2026-11-06
21. [DeepSeek Harness：日活跃用户达 154 万、日消耗 Token 约 92 万亿，将建设官方插件市场](https://www.ithome.com/1/023/011.htm) — IT之家，2026-11-05（含 Creator Mode 提及）
22. [DeepSeek Harness：官方团队向插件开发者发放 Token](https://eu.36kr.com/en/p/4057774236652417) — InfoQ（36Kr 授权转载），2026-11-07
23. [DeepSeek Harness Reaches 1.54 Million Daily Users and Plans an Official Plugin Marketplace](https://pandaily.com/deepseek-harness-1-54-million-daily-active-users-official-plugin-marketplace) — Pandaily，2026-11-06
24. [DeepSeek API 更新记录](https://api-docs.deepseek.com/updates/) — DeepSeek 官方文档
