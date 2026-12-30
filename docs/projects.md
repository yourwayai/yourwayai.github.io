---
title: 所有开源项目与工具目录
description: YourwayAI 收录的所有优质开源项目、极客工具与技术文章完整列表，助您快速发现好用的自托管方案。
---

# 所有开源项目与工具目录

本页面是 YourwayAI 收录的所有优质开源项目、自托管软件以及微信公众号技术专栏文章的完整分类目录，方便搜索引擎建立索引与用户快速索引。

---

## 🤖 AI 与智能体 (99)

- [**ZeroChrome — 视频渲染引擎**](/tools/wx_20261230152524.html)：ZeroChrome 号称用 337KB 原生 ELF 替代 1GB 的 Chromium 加 Node 做视频渲染，实测四条命令仅 TSX 预览跑通，其余三条卡在作者本机路径，Rattle 编译器与 AnTT 证明器均未发布。
- [**A2UI — 生成式 UI 协议**](/tools/wx_20261230152359.html)：A2UI 是开源生成式 UI 协议，v1.0 已稳定，用 JSON Schema 约束模型只能输出白名单组件，界面即数据而非代码，支持邻接表增量更新、双向数据绑定与 React、Flutter 等六端原生渲染，适合 AI Agent 动态界面开发。
- [**Hallmark — 前端反AI味打分**](/tools/wx_20261230151823.html)：Together AI 开源 Hallmark 技能包，为 Claude Code、Cursor、Codex 生成的前端页面逐条打分。内置 50 套主题参考与 sloplint 静态检查器，零依赖即可检出 AI 味套路，实测部署与打分实录。
- [**AgentRun — 智能体操作系统**](/tools/wx_20261230150750.html)：Parcha 开源的 AgentRun 为 Claude Code、Codex 等 Agent Harness 加上自改进经验沉淀、持久化断点续跑与 Mission Control 控制平面，跑一次学一次，宕机不丢任务，Token 成本越用越低，支持云端、本地一键启动与自托管部署。
- [**AgentBus — 编码Agent统一网关**](/tools/wx_20261222223907.html)：跨厂商编码 Agent 中间件：给 Claude Code、Codex、Gemini 等装上统一网关，模型调用全留痕、成本全可视、Agent 间可互发任务，支持 Direct/Copy/Sandbox 隔离
- [**Obscura — Rust 无头浏览器**](/tools/wx_20261222214043.html)：Obscura 是 Rust + V8 自研的无头浏览器，单二进制仅 15 MB，原生 CDP 协议可直接对接 Puppeteer 与 Playwright，内置隐身反检测模式、渲染引擎与 MCP 服务器，支持 Docker 一键部署，适合爬虫抓取与 AI 自动化场景。
- [**Orchestrator — 编码Agent编排看板**](/tools/wx_20261217194605.html)：开源桌面工作区，为 25+ 编码 Agent 提供看板、Git Worktree 隔离、CI/Review 自动路由与手机遥控，把任务一路管到合并 PR
- [**Magnitude — 消费级硬件跑 MoE**](/tools/wx_20261217193756.html)：开源 Rust 推理引擎：把稀疏 MoE 模型切成专家切片，在 GPU 显存、内存与 NVMe SSD 三级存储间流式调度，让普通 Mac/PC 也能跑 671B 大模型
- [**yoji — 键盘驱动的 AI 工作台**](/tools/wx_20261217193301.html)：firecrawl 开源的桌面工作台，把任务、日历、Slack/Asana 收件箱和 AI Agent 聚合进一个键盘驱动的窗口，后端 Convex 可自建、数据完全自控
- [**LoopForge — 编码Agent交付流水线**](/tools/wx_20261217190329.html)：腾讯开源的自托管编码 Agent 交付编排平台，支持角色分工、Docker 沙箱隔离、人工确认闸与全链路留痕
- [**mcpfs — MCP挂载为本地文件系统**](/tools/wx_20261217190201.html)：OpenAI 开源的 Rust 工具，通过 Linux FUSE 或 virtio-fs 将 MCP 服务器挂载为本地只读文件系统，让 Shell 脚本直接调用 AI 能力
- [**Apple Design Skill — 苹果设计技能包**](/tools/wx_20261217185946.html)：将 123 页 Apple 官方 HIG 指南封装为 AI Agent 技能包，支持 7 大跨平台框架映射与 App Store 审核审计
- [**LlamaFactory — 零代码大模型微调**](/tools/wx_20261211220637.html)：统一高效微调 100+ 大语言模型与视觉语言模型的开源框架，支持零代码 WebUI、QLoRA、DeepSpeed 与 vLLM 推理
- [**mem0 — AI长期记忆层基础设施**](/tools/wx_20261211220406.html)：AI 智能体长期记忆层基础设施，v3 新一代记忆算法支持单遍 ADD-only 提取、实体链接与多信号检索
- [**Orca — 开源AI Agent IDE**](/tools/wx_20261130234311.html)：YC 孵化的开源 AI Agent IDE，自带订阅运行 Claude/Codex/Grok，支持多 Worker 编排、Worktrees 隔离与手机端批审
- [**MuseLink — Muse本地连接器**](/tools/wx_20261130232431.html)：专为 Muse 设计的 Windows 本地连接器，支持文件显式授权、写受限沙箱命令执行与 Tailscale/Cloudflare 公网隧道
- [**Heretic — 模型全自动去审查**](/tools/wx_20261126231908.html)：全自动语言模型去审查工具，通过定向消融与 Optuna TPE 优化大幅降低拒答率并保持模型能力
- [**PiBot — 多Agent团队桌面端**](/tools/wx_20261126231757.html)：开源本地优先多 Agent 团队桌面端，支持群聊分工、沙箱执行、审批审计与手机/Runner E2E 加密远程协作
- [**OpenMausBot — 多Bot协作桌面端**](/tools/wx_20261126231549.html)：开源本地优先的多 AI Bot 协作桌面端，每个联系人都是独立 Agent 并自带云电脑或本地桌面并行工作
- [**Modern Web Guidance — 现代Web技能包**](/tools/wx_20261126231333.html)：Chrome/Edge/Firefox/MDN 联合发布的 AI 编码 Agent 现代 Web 技能包，含 250+ 特性指南与 Legacy Scan 审计
- [**TokenEconomizer — 编码Agent省钱插件**](/tools/wx_20261126231213.html)：微软开源的编码 Agent 经验驱动黑盒成本控制插件，通过跨会话记忆、工具剪枝与循环防护降低 18-31% 运行成本
- [**moli — Agent级Rust无头浏览器**](/tools/wx_20261116223828.html)：专为 AI Agent 从零打造的 Rust 无头浏览器，内存仅 92 MiB，支持语义树直接提取、按需布局渲染与 CDP/BiDi 兼容。
- [**HyperFrames — HTML视频渲染引擎**](/tools/wx_20261116223616.html)：专为 AI Agent 打造的代码生视频引擎，将 HTML/CSS/GSAP 动画直接编译渲染为确定性 MP4 视频，支持帧级回溯与版本控制。
- [**Magpie — 编程助手跨模型网关**](/tools/wx_20261116220818.html)：让 Claude Code、Codex、Gemini CLI 等所有编程助手任意调用 DeepSeek、Kimi、GLM 等主流模型，支持配额耗尽静默切号与本地密钥遮罩。
- [**Claude Cage — 虚拟机防封隔离**](/tools/wx_20261116220452.html)：为 Claude 特化的轻量虚拟机工作区，内置全链路网络隔离、指纹伪装与开箱即用代理适配，彻底告别封号焦虑。
- [**ffmpeg-skill — Agent视频剪辑技能**](/tools/wx_20261111121639.html)：专为编码 Agent 打造的本地 FFmpeg 视频处理执行层，集成 42 个结构化工具、机器可读契约与 MCP 服务器，支持离线剪辑与多平台导出。
- [**Flint 1.0 — AI 生成图表**](/tools/wx_20261111121412.html)：微软开源的 AI 可视化中间语言与编译器，通过四层语义规格一套代码生成 Vega-Lite/ECharts/Plotly/Chart.js/Excel 原生可交互图表。
- [**billion-context — 代理上下文压缩**](/tools/wx_20261111121109.html)：插在 AI 编码代理与大模型之间的通用上下文压缩中间件，支持增量分层压缩、可逆解压、Prefix-Cache 友好及 20+ 客户端无缝接入。
- [**Hy-SimulMT — 开源实时同传模型**](/tools/wx_20261111120755.html)：腾讯混元开源的中英双向实时同传大模型（30B-A3B MoE），实现约 3 秒 StreamLAAL 低延迟、零样本声纹克隆与自托管流式推理服务。
- [**dsh-context — 智能体上下文透视**](/tools/wx_20261030001823.html)：DeepSeek Harness 官方推荐的上下文可视化插件，提供跨会话 Token 监控、Step 粒度趋势分析与多 Agent 家谱透视
- [**Agent Reach — 智能体全网路由层**](/tools/wx_20261030000420.html)：一键为 AI Agent 赋予全网访问能力的路由层，支持推特、小红书、B站等多平台多后端无缝热切换
- [**Ouroboros — 自进化 AI 智能体**](/tools/wx_20261029235936.html)：实测 Ouroboros 自我创造 AI Agent：具备持久记忆、Git 级自重写架构与专家 Agent 集群指挥能力
- [**lark-channel-bridge — 飞书连本地Agent**](/tools/wx_20261015100531.html)：轻量级桥接飞书/Lark与本地Claude Code及Codex CLI的会话桥
- [**LiveContext — 自托管AI自动化平台**](/tools/wx_20261015095301.html)：集聊天、工作流、AI Agent 与小应用构建于一体的自托管自动化基建平台
- [**Agentic Inbox — 边缘AI自托管邮箱**](/tools/wx_20261015095001.html)：基于 Cloudflare 边缘网络与 Workers AI 的下一代自托管智能邮件系统
- [**Fincept — 金融研报量化终端**](/tools/wx_20261015094741.html)：基于 C++20/Qt6 与嵌入式 Python 的类 Bloomberg 开源金融研究与量化交易终端
- [**NotFair — 营销运营Agent技能包**](/tools/wx_20261015094512.html)：整合 48 个营销与 SEO 专用技能及实时数据源的跨宿主 Agent 插件
- [**Claude Ads — 多平台广告审计Agent**](/tools/wx_20261015094257.html)：基于 Claude Code 的跨多平台广告审计与受控变更工程化 Agent 技能包
- [**Vibe-Trading — 个人量化交易Agent**](/tools/wx_20261015093602.html)：香港大学数据科学实验室开源的全链路量化研发与交易执行 Agent 平台
- [**AutoHedge — 自主智能体对冲基金**](/tools/wx_20261005120859.html)：基于 Swarms 框架的企业级自主多智能体对冲基金与链上量化交易系统。
- [**agtx — 编码智能体看板开发环境**](/tools/wx_20261005120649.html)：专为 Claude Code、Codex、Cursor 等打造的终端原生多 Agent 看板开发环境与协作黑板。
- [**ai-copywriter — 人性化 AI 文案技能库**](/tools/wx_20261005115836.html)：结合访谈式提炼与 33 条人性化反 AI 规则审计的专业文案写作技能库，消除点击诱饵与机器味
- [**OpenExecutive — 虚拟高管 Agent 团队**](/tools/wx_20261005115321.html)：基于 Claude 驱动的多智能体虚拟高管团队，内置 MBA 知识库与跨会话情景记忆，全天候赋能企业战略决策
- [**FastChat — 分布式 LLM 服务框架**](/tools/wx_20261005113410.html)：LMSYS 开源的分布式大模型训练、服务与评测一体化平台，支撑 Chatbot Arena 的核心底座
- [**WeKnora — 腾讯开源企业知识库**](/tools/wx_20260928193354.html)：腾讯开源的企业级知识框架，融合 RAG、ReAct Agent、Wiki 与沙箱代码执行
- [**kimi-k3-in-c — 极简 C 语言推理引擎**](/tools/wx_20260928192459.html)：纯 C99 实现的 2.78 万亿参数 Kimi K3 CPU 推理引擎，8GB 内存极限运行
- [**OpenHands — 开源 AI 软件工程师**](/tools/wx_20260928192307.html)：70K+ 星的开源 AI 软件工程师平台，模块化 SDK 重构与可扩展智能体框架
- [**FinRobot — 开源金融 AI Agent 平台**](/tools/wx_20260928191513.html)：首个面向金融分析的端到端开源 AI Agent 平台，全流程打通研报与估值自动化
- [**Open-Sora-Plan — 开源视频生成大模型**](/tools/wx_20260922150716.html)：北大团队发起的开源视频生成模型复现计划，采用小波流 VAE 与稀疏全局注意力，支持文生视频与昇腾国产算力全链路。
- [**img2threejs — 图像转 Three.js 过程化代码**](/tools/wx_20260922145242.html)：面向 AI 编码助手的 3D 技能包，将参考图重构为可读、可动画、带质量门禁的 Three.js 过程化 TypeScript 代码。
- [**prompt-master — 提示词工程技能库**](/tools/wx_20260915175524.html)：针对主流 AI 模型与 Agent 工具的提示词工程技能库，按 9 维度抽取与 13 类模型模板精准生成。
- [**DeepSeek Harness — 插件化 Agent 运行时**](/tools/wx_20260823173808.html)：DeepSeek 官方开源的微内核插件化 Agent 运行时，基于 Cordis 架构实现服务、事件与可逆副作用
- [**dgx-spark-qwen38 — Qwen3.8 极速推理部署**](/tools/wx_20260823173638.html)：基于 SGLang、NVFP4 4-bit 量化与 DSpark 投机解码加速技术，在 DGX Spark (GB10) 上实现 Qwen3.8-27B 一键极速部署
- [**agent-skills — AI 编码工程技能包**](/tools/wx_20260823173347.html)：Google 首席工程师 Addy Osmani 开源的 AI 智能体生产级工程技能库，涵盖 Spec、TDD、审查与全流程工作流
- [**Ironsmith — AI 原生应用生成器**](/tools/wx_20260823173222.html)：基于 Swift Package Manager 与多层修复闭环的 macOS 原生应用生成器，支持 Ollama 本地模型与云端 LLM
- [**Prime Agent — 自进化 RLM 智能体**](/tools/wx_20260823172809.html)：基于递归语言模型 (RLM) 与持久化 Harness 的自进化 AI 智能体，支持独立后台守护进程与 Agent 间直连通信
- [**Cloudflare Computer — Agent 运行时**](/tools/wx_20260823172645.html)：Cloudflare 开源的 Stateful Agent 运行时，基于 Durable Object 虚拟文件系统与 FUSE 挂载，为 AI Agent 分配专属电脑
- [**Octop — 自托管多智能体平台**](/tools/wx_20260823172503.html)：腾讯云开源的更聪明自托管 AI 助手，单进程极简部署，支持多用户隔离、16 种 MBTI 专家库与 IM 多渠道接入
- [**OpenHuman — 本地优先 AI 智能体**](/tools/wx_20260823172019.html)：Tauri 2 + Rust 驱动的本地优先个人 AI 超级智能体，结合 Memory Tree 与 Obsidian Vault 重塑 Agent 记忆
- [**Amphion — 音频语音音乐生成全家桶**](/tools/wx_20260815093448.html)：OpenMMLab 出品的开源音频、语音与音乐生成统一研发框架及预训练模型库
- [**ClaudeBar — macOS AI 编程配额监控**](/tools/wx_20260815092531.html)：聚合 13 家主流 AI 编程助手配额与使用量的 macOS 原生菜单栏监控神器
- [**ai-for-grant-writing — 学术标书撰写 AI 工作流**](/tools/wx_20260815092126.html)：基于大语言模型的科研基金标书撰写与模拟评审提示词开源工作流资产库
- [**TokenHub — 私有化企业级 AI 网关**](/tools/wx_20260807230325.html)：基于 Go 与 Next.js 构建的私有化企业 AI 统一网关与治理平台，支持多模型调度与成本归因。
- [**Understand Anything — 代码库架构直观仪表盘**](/tools/wx_20260807225907.html)：基于多智能体流水线扫描项目，自动提炼代码依赖图谱并生成 Web 可视化仪表盘与知识库。
- [**StaffDeck — 数字员工全生命周期管理平台**](/tools/wx_20260727161713.html)：清华/模速联合开源的数字员工管理平台，支持有限状态机 SOP、文档结构感知 RAG 与长周期记忆。
- [**ClawFeed — 开源 AI 资讯提炼与分发平台**](/tools/wx_20260727161635.html)：支持多源接入、自定义 AI 提示词与 OpenClaw 智能体技能集成的轻量 AI 资讯提炼平台。
- [**SenseNova-U1 — 商汤信息图生成与定点编辑大模型**](/tools/wx_20260727160720.html)：商汤开源 SenseNova-U1-V3 信息图垂直大模型，支持高密度信息图生成与精确定点编辑。
- [**PPT Master — PDF 到可编辑 PPT 自动化**](/tools/wx_20260722214006.html)：开源 PPT 自动化工作流，利用 LLM -> SVG 转化为原生的 100% 可二次编辑 PPTX 对象。
- [**Ponytail — AI 编码智能体极简主义约束**](/tools/wx_20260722213736.html)：为 Claude Code/Cursor 等 AI Agent 注入极简编程规则，防过度设计并大幅提升代码精简度。
- [**json-render — Vercel 开源生成式 UI 框架**](/tools/wx_20260722212844.html)：Vercel Labs 开源的 Generative UI 框架，让 AI 输出结构化 JSON 规避 UI 幻觉并实现跨端渲染。
- [**AirLLM — 低显存本地大模型推理**](/tools/wx_20260711133118.html)：使用 AirLLM 框架在受限硬件（甚至 4GB 显存）上本地运行 Llama 3 70B 等超大参数模型，解析其独特的层级化分块推理机制与局限性。
- [**TimesFM — 谷歌开源时序预测模型**](/tools/wx_20260711132813.html)：解析 Google Research 开源的 TimesFM 时序预测模型，采用 Patch 分块机制与 2 亿参数规模，提供强大的零样本（Zero-shot）预测与 LoRA 微调能力。
- [**MisoTTS — 8B 开源语音模型**](/tools/wx_20260711132559.html)：体验 MisoLabs 开源的 MisoTTS 8B 语音模型，结合 Llama 3.2 骨架与双 Transformer 架构，探索极致情绪表达与低延迟对话能力。
- [**Obsidian-Skills — 规范本地知识库**](/tools/wx_20260711131603.html)：解析 Obsidian 官方开源的 obsidian-skills 项目，探讨如何通过结构化的 Agent Skills 解决 AI 在生成本地知识库时的格式幻觉问题。
- [**Skills — AI 上下文约束**](/tools/wx_20260711124623.html)：解析 google/skills 项目，探讨如何通过结构化的 SKILL.md 规范约束 AI 编码行为，防范大模型幻觉并提供兜底策略。
- [**Supervision — 统一视觉模型输出**](/tools/wx_20260623201519.html)：Roboflow supervision 是一个开源计算机视觉工具包，提供 sv.Detections 数据模型抹平模型差异，完美统一不同视觉模型的输出与后处理可视化标准。
- [**Open Notebook — 本地化 NotebookLM 替代方案**](/tools/wx_20260612100000.html)：开源隐私优先的 NotebookLM 替代品 open-notebook，支持 18+ AI 供应商、多格式内容、专业播客生成与向量搜索，docker-compose 一键本地化部署。
- [**Anthropic Agent Skills — AI 定制化时代**](/tools/wx_20260611154756.html)：Anthropic 开源 Agent Skills 参考库，基于 agentskills.io 标准，提供了大模型按需动态加载专有知识和工作流的官方实现参考。
- [**NVIDIA Agent Skills — AI 助手精准接管**](/tools/wx_20260611153942.html)：NVIDIA 开源 Agent Skills，让 AI 助手精准接管 CUDA 与大模型开发，提供了一套官方验证过的外挂技能包，支持 24 条产品线的渐进式加载策略和极客级别的供应链安全验证
- [**Nanobot — 港大轻量开源 Agent**](/tools/wx_20260605173904.html)：港大开源Nanobot：轻量级智能代理框架，完美集成MCP，解放你的生产力！
- [**PilotDeck — Agent 生产力操作系统**](/tools/wx_20260605173728.html)：清华大学联合开源PilotDeck：Agent 时代的生产力操作系统，重塑 AI 工作流！
- [**TuriX-CUA — 开源桌面自动化助手**](/tools/wx_20260605173551.html)：开源效率神器 TuriX-CUA：零成本打造 24 小时全能桌面助理！
- [**VoxCPM2 — 未来语音大模型**](/tools/wx_20260605172524.html)：面壁×清华最新神作 VoxCPM2：用自然语言直接“凭空盲盒”设计音色，真正的未来语音大模型！
- [**Next AI Draw.io — 本地 AI 交互画图**](/tools/wx_20260605172228.html)：Next AI Draw.io：AI 画图利器开源了！支持本地断网部署，自然语言生成架构图，逆天的“以图画图”能力，原生支持 MCP，多模型支持，版本控制等特性。
- [**OmniVoice Studio — 本地 AI 配音**](/tools/wx_20260530171254.html)：GitHub 4K+ Star OmniVoice Studio：ElevenLabs 的终极开源平替，3秒克隆全语种人声！
- [**Vane — 本地 AI 搜索引擎**](/tools/wx_20260524214934.html)：GitHub热榜/隐私神器 Vane：本地部署的 AI 搜索引擎，彻底告别数据泄露焦虑！
- [**UI-TARS — 多模态 GUI Agent**](/tools/wx_20260524214734.html)：字节跳动开源 UI-TARS：下一代多模态 GUI Agent 神器，让 AI 接管你的电脑！
- [**financial-services — 金融 AI 智能体**](/tools/wx_20260524214529.html)：Claude重磅发布金融神器financial-services，颠覆华尔街工作流，一键生成Pitch Deck与财报研报！
- [**Supertonic — 极速本地 TTS 引擎**](/tools/wx_20260524214020.html)：硬核开源 Supertonic：极速本地TTS引擎发布，零显卡要求解决应用语音合成痛点！
- [**CLI-Anything — 软件Agent化终结者**](/tools/wx_20260524213854.html)：GitHub高赞CLI-Anything：让AI直接接管GUI应用，一行指令重塑软件Agent化终结者
- [**llmfit — 本地 LLM 模型硬件智能管家**](/tools/wx_20260524213111.html)：GitHub热榜：llmfit，大模型“量体裁衣”神器，一键测出电脑显存极限！
- [**Kronos — 金融大模型**](/tools/wx_20260518005849.html)：全球首个开源金融大模型Kronos，45个交易所数据喂出，个人也能跑通顶级量化策略！
- [**Project AIRI — 开源赛博女友终结者**](/tools/wx_20260518005642.html)：GitHub热榜Project AIRI：开源界最强“赛博女友”终结者，让你的大模型能玩会聊！
- [**Jellyfish — AI 短剧生产工作台**](/tools/wx_20260518005533.html)：开源黑马Jellyfish：首个打通AI短剧全流程的终结者，告别分镜与人设崩溃！
- [**Mercury Agent — 本地 AI 智能体**](/tools/wx_20260518005305.html)：GitHub热榜Mercury Agent：自带“第二大脑”的灵魂AI，告别金鱼记忆的效率神器！
- [**The Agency — AI 专家智能体**](/tools/wx_20260518003237.html)：GitHub热榜：The Agency，让你的AI瞬间裂变出144个顶级专家，告别“AI味”废话！
- [**Rapid-MLX — 本地 AI 加速引擎**](/tools/wx_20260511215328.html)：Rapid-MLX：本地大模型天花板，榨干Mac算力，不仅快还能跑满158B超级模型！
- [**Goose — 本地 AI 代理**](/tools/goose.html)：Block 出品的开源 AI Agent：不只是代码补全，而是能在你的机器上自主完成安装、执行、编辑和测试全流程的智能助手。
- [**Hermes Agent — 开源 AI 代理**](/tools/hermes-agent.html)：搭载长程记忆存储与技能成长系统，能够跨平台接驳 MCP 的下一代开源 Agent 框架。

## 🛠️ 系统与运维 (45)

- [**CasaOS — 家庭云系统**](/tools/wx_20261230151454.html)：CasaOS 是开源个人云系统，一条命令即可装进树莓派、旧笔记本或 NUC，Web 桌面点点鼠标就能部署 Jellyfin、HomeAssistant、Nextcloud、AdGuard 等 Docker 应用，零命令行门槛，适合家庭自建 NAS 替代群晖与 TrueNAS。
- [**TailRemote — 浏览器远程桌面**](/tools/wx_20261222223149.html)：TailRemote 是仅 0.5 MB 的纯原生远程桌面宿主端，无 Electron 与 WebView，自研 TailRTC 引擎支持硬件 HEVC 120fps，经 Tailscale P2P 浏览器直连，支持 macOS、Windows 与 Linux，AGPL-3.0 开源。
- [**rustnet — 终端网络监控与归因**](/tools/wx_20261217200000.html)：Rust 写的终端网络监控器：eBPF/PKTAP/ETW 内核级进程归因、10+ 协议深度解析、Health 视图聚合失败模式，启动后自动降权沙箱化
- [**Pit-Viper — 256MB小鸡专用轻量监控**](/tools/wx_20261217193537.html)：yourwayai 开源的纯 Go 自托管服务器与容器监控平台：Agent 默认只读、零监听端口，专为 256 MB 小内存 VPS 打造，内嵌 SQLite WAL
- [**OpenObserve — Rust开源可观测平台**](/tools/wx_20261211220525.html)：Rust 重写的开源可观测性平台，采用 Parquet + S3 原生架构与 OpenTelemetry 支持，大幅降低存储成本
- [**OpenScreens — 苹果生态远程桌面**](/tools/wx_20261211215646.html)：面向 Mac/iPhone/iPad 的开源远程桌面客户端，支持 Apple High Performance 模式、VNC、Tailscale/SSH 隧道与 SFTP
- [**Sea-Otter — AI开发环境体检清理**](/tools/wx_20261211215339.html)：yourwayai 开源的 AI 时代开发者环境体检与精细化清理工具，支持四级安全矩阵、端侧模型瘦身与原子隔离回滚
- [**CrossDesk — 开源跨平台远程桌面**](/tools/wx_20261130234557.html)：C++ 从零重写的轻量级开源远程桌面，支持 Web/终端/手机全端连接、DeskHub 多设备墙、自托管与 MCP AI 控制
- [**xnulinux — Linux原生跑macOS**](/tools/wx_20261130233239.html)：将 XNU 内核编译为 Linux 内核模块，无需 Hypervisor 即可在 Linux 上原生运行 macOS 用户态与桌面
- [**Neko Master — 网关流量仪表盘**](/tools/wx_20261111124333.html)：面向 Clash/OpenClash/Surge 网关的实时网络流量可视化与多维分析仪表盘，支持 SQLite 与 ClickHouse 双存储及多网关聚合。
- [**Beszel — 极简自托管监控**](/tools/wx_20261111124059.html)：基于 Go 与 PocketBase 的极简自托管服务器监控系统，单容器即包含多节点仪表盘、Docker 容器统计、内置 Web 终端与多渠道告警。
- [**Aerial — tvOS 风格桌面**](/tools/wx_20261111123102.html)：专为国产智能电视打造的开源 tvOS 风格无广告桌面，支持一行 ADB 脚本安装、开机自动接管、手机扫码配网及 HDMI 信号源直达。
- [**Komari — 轻量监控与Web终端**](/tools/wx_20261111122237.html)：单二进制/单容器 6MB 轻量级自托管服务器监控面板，集多节点指标监控、内置 Web Terminal、告警通知与主题/插件市场于一体。
- [**CleanYourTV — ADB 电视去广告**](/tools/wx_20261111120109.html)：通过 Wi-Fi ADB 安全停用 Android/Google TV 预装广告与遥测组件，并替换为 390KB 极简 Apple TV 风格原生桌面，全程支持自动备份与一键还原。
- [**nodeterm — 终端和 AI Agent 无限画布**](/tools/wx_20261111115848.html)：基于无限画布与 tmux 持久化会话的终端管理器，原生集成 Claude Code、Codex、Gemini 等 AI Agent 状态监控并支持三端同源访问。
- [**Supabase — 开源 Firebase 替代**](/tools/wx_20261030002040.html)：基于 Postgres 打造的可自托管 Firebase 开源替代方案，集成 PostgREST、Realtime、GoTrue、Edge Functions 与向量检索。
- [**Thaw — 开源 macOS 菜单栏管理**](/tools/wx_20261030001251.html)：实测开源无订阅的 macOS 菜单栏管理器 Thaw，支持深链调用、Raycast 扩展与键盘快捷搜索
- [**OpenMouse — 浏览器鼠标面板**](/tools/wx_20261030000903.html)：基于 WebHID 的开源浏览器鼠标控制面板，免装厂商全家桶驱动即可跨品牌配置鼠标 DPI、回报率与按键
- [**Habblaud — Claude Code 监控面板**](/tools/wx_20261029234450.html)：实测像素风监控面板 Habblaud，实时显示 Claude Code 和 Codex 活动、额度、等待、Shell 进度
- [**Checkstyle — Java代码风格检查**](/tools/wx_20261029223108.html)：实测Checkstyle在12万行Spring Boot项目中的接入体验，涵盖160+内置检查、增量分析、Suppression抑制机制与Spotless自动格式化集成
- [**ServerBox — 安卓免Root变Linux服务**](/tools/wx_20261015095952.html)：基于 PRoot 的 Android 免 Root 运行完整 Linux 发行版与常驻服务的环境工具
- [**Pluton — 开源可视化加密备份平台**](/tools/wx_20261005115032.html)：基于 Restic + Rclone 的现代化开源自托管备份平台，可视化管理 3-2-1 加密增量备份与多云灾备恢复
- [**OneTerm — 开源极简运维堡垒机**](/tools/wx_20261005112733.html)：基于 Go + Vue 的极简开源运维堡垒机，支持 SSH/RDP/VNC 统一代理、会话录像审计与 CMDB 资产同步
- [**Kudu — 开源无遥测系统清理**](/tools/wx_20261005111433.html)：开源、无广告无遥测的跨平台系统清理与维护套件，集成规则化清理、恶意软件扫描与隐私加固
- [**UpSnap — 现代化网络唤醒面板**](/tools/wx_20260928192649.html)：基于 SvelteKit + Go + PocketBase 的现代 Wake-on-LAN 网络唤醒管理面板
- [**CaskHub — Homebrew Cask 原生商店**](/tools/wx_20260922145954.html)：轻量优雅的 Homebrew Cask 原生 macOS 图形前端，支持已装应用一键采纳纳管、doctor 健康检查与磁盘空间深度清理。
- [**Appwrite — 开源自托管 BaaS 平台**](/tools/wx_20260922145813.html)：面向 Web、移动与 AI 应用的开源自托管 BaaS 平台，Docker 一键编排，内置 Auth、数据库、存储、实时通信与云函数。
- [**kickstart.nvim — 极简 Neovim 起手配置**](/tools/wx_20260922145500.html)：nvim-lua 官方出品的现代 Neovim 单文件起手配置，集成 lazy.nvim、LSP、Telescope、blink.cmp 与 Treesitter，全注释零魔法。
- [**x-cmd — POSIX Shell 增强标准库**](/tools/wx_20260915182214.html)：用 Shell + AWK 构建的现代 POSIX 工具包，1.1MB 核心内置 300+ 模块并按需管理 600+ 开源 CLI 工具。
- [**Mailu — Docker 开源邮件服务器**](/tools/wx_20260815092411.html)：基于 Docker 镜像与 Compose 编排的企业级自建邮件服务器与全栈 Web 邮局
- [**Home Lab Hub — 开源 Homelab 基础设施看板**](/tools/wx_20260807230942.html)：基于 Svelte 与 Flask 构建的自托管基础设施管理平台，支持可视化网络拓扑图与 Markdown 运维文档。
- [**Dokploy — 开源 Docker Swarm 自托管 PaaS 面板**](/tools/wx_20260727161558.html)：基于 Docker Swarm 架构的开源自托管 PaaS 平台，支持 Traefik 反向代理、自动证书与多节点扩容。
- [**Openship — 开源自托管容器化部署平台**](/tools/wx_20260727161521.html)：零配置 PaaS 级自托管部署平台，支持全自动技术栈检测、常用数据库与内置 MCP 协议。
- [**reed-solomon-turbo — Rust 高性能纠删码库**](/tools/wx_20260727161322.html)：基于 SIMD 路由与自停驻线程池的高性能 Rust 里德-所罗门纠删码库。
- [**franken_markdown — Rust零依赖 Markdown 渲染器**](/tools/wx_20260727161131.html)：零第三方依赖的纯 Rust Markdown 排版渲染器，支持 HTML 与 PDF 像素级代际一致渲染及原生矢量 SVG。
- [**pgrust — Rust 重写 Postgres 18.3**](/tools/wx_20260722214639.html)：用 Rust 完整重写 Postgres 18.3 内核，保持磁盘级兼容并用内存安全加速底层创新。
- [**Forel — macOS 本地文件自动化**](/tools/wx_20260711134309.html)：在 macOS 上部署 Forel 开源文件自动化工具，基于 FSEvents 实时监控、SQLite 本地存储和灵活规则引擎，让文件归档更高效私密。
- [**Apple Container — macOS 原生容器**](/tools/wx_20260711131141.html)：深度解析 Apple 开源原生容器框架 apple/container，采用 Swift 编写，提供亚秒级冷启动与硬件级 Micro-VM 安全隔离。
- [**Jujutsu — 极客版本地 Git**](/tools/wx_20260611155310.html)：Jujutsu 是一个全新的版本控制系统，提供了快照式工作区、自动化历史重写和全量操作日志等功能，极大降低了代码合并与回溯的门槛。
- [**OfficeCLI — 自动化 Office 工作流**](/tools/wx_20260611154651.html)：告别繁杂的 Python 库，用单文件 CLI 重构本地 Office 自动化工作流
- [**optimizerDuck — 免费 Windows 调优神器**](/tools/wx_20260530171710.html)：GitHub热榜推荐：optimizerDuck，一款开源免费的Windows调优神器，助你一键拯救卡顿老电脑
- [**DroidDesk — 轻松部署 Linux 桌面**](/tools/wx_20260530171455.html)：开源神器 DroidDesk：让闲置手机流畅运行VS Code与本地大模型！
- [**Prometheus — 云原生监控**](/tools/wx_20260511214354.html)：GitHub高热 Prometheus：从0到1构建自动化监控预警体系，云原生开发者必备护身符！
- [**FluentFlyout — 电池弹窗美化**](/tools/fluentflyout.html)：Windows 11 上最美的开源媒体浮层应用，完美融合 Fluent 2 设计语言，比微软官方做得更好。
- [**3x-ui — Xray 协议面板**](/tools/3x-ui.html)：支持目前最全代理通信协议与多出口配置的极客首选自建节点管理系统。

## 🔒 安全与隐私 (7)

- [**NodeWarden — 零服务器密码库**](/tools/wx_20261222223627.html)：NodeWarden 是兼容 Bitwarden 的自托管密码库服务端，可一键部署到 Cloudflare Workers，无需 VPS 与 Docker。支持 TOTP、Passkey、PWA 离线、WebDAV/S3 备份与邀请码多用户，适合个人家庭使用。
- [**Nutcracker — 本地API Key管家**](/tools/wx_20261211220022.html)：yourwayai 开源的原生桌面 API Key 管家，基于 Tauri v2 + Rust 实现 AES-256-GCM 加密与零云锁定
- [**Nyxis — 授权安全后端框架**](/tools/wx_20261111122820.html)：基于 Lean 4 与 Cedar 策略语言构建的授权安全后端框架，在编译期通过内核形式化证明杜绝越权访问与数据泄露。
- [**Bumblebee — 开源安全扫描工具**](/tools/wx_20260530171127.html)：Perplexity开源Bumblebee：AI搜索巨头内部御用外挂，一行代码排查开发机隐藏风险！
- [**Fcitx5 — 开源输入法**](/tools/wx_20260518005748.html)：GitHub热榜Fcitx5 for Android：硬核开源输入法，告别隐私泄露与臃肿广告！
- [**Vaultwarden — 轻量级密码库**](/tools/wx_20260511214924.html)：极客首选 Vaultwarden：用 Rust 打造的轻量级密码库，10MB 内存跑满全功能 Bitwarden！
- [**2FAuth — 自托管 2FA 令牌**](/tools/2fauth.html)：自托管的 Web 版两步验证（2FA）管理器，安全生成并管理你的动态密码。

## ✍️ 知识与协作 (10)

- [**claude-obsidian — AI 维基知识库**](/tools/wx_20261111121945.html)：基于 Obsidian 与 Claude Code 的本地优先 AI 第二大脑，提供可恢复事务写入、来源与主张账本溯源及 15 个可组合知识整理 Skills。
- [**TaskView — 自托管项目管理**](/tools/wx_20261029235625.html)：实测 TaskView 自托管项目管理平台，支持看板、工作流、依赖、时间追踪、财务报表等功能
- [**GenOffice — 开源 AI Office 套件**](/tools/wx_20261015100251.html)：支持字节级保真编辑 .docx/.xlsx/.pptx 的开源 AI Office 办公套件与 Agent 技能
- [**Fleetbase — 开源物流与供应链系统**](/tools/wx_20261005113729.html)：开源模块化物流与供应链操作系统（LSOS），涵盖车队调度、仓储、商城与跨端司机协同
- [**Papra — 极简自托管文档归档**](/tools/wx_20260928192910.html)：极简自托管文档归档与管理平台，支持全文检索、OCR、邮件收集与多组织标签
- [**Twenty — TypeScript 开源 CRM**](/tools/wx_20260611154932.html)：极客理念的现代开源 CRM 系统 Twenty，支持万物皆代码（CRM as Code），基于 NestJS/React 全栈 TypeScript 生态构建。
- [**Ghost — 开源博客系统**](/tools/wx_20260421130229.html)：开源神作 Ghost：两分钟部署企业级内容平台，让你的博客提速300%！
- [**Chatwoot — 全渠道客服中台**](/tools/chatwoot.html)：现代化、开源且支持自托管的客户支持平台与多渠道客服中心。
- [**Memos — 碎片化灵感笔记**](/tools/memos.html)：轻量的带有本地数据主权的碎片化灵感速记与状态共享引擎。
- [**Outline — 团队 Wiki 知识库**](/tools/outline.html)：开源且美观的团队 Wiki 与知识库平台，完美适配现代协作工作流。

## 📂 实用与提效 (40)

- [**Ghost Downloader — 全能下载器**](/tools/wx_20261230152011.html)：Ghost Downloader 是基于 PySide6 的开源下载器，支持 HTTP、BT/磁力链、FTP、M3U8、eD2k 与 B站/YouTube 等站点，覆盖 Windows、macOS、Linux 与 Android，并内置命令行模式可在无显示器服务器上运行。
- [**nodriver — 免驱动异步爬虫**](/tools/wx_20261222223415.html)：nodriver 是 undetected-chromedriver 官方继任者，免驱动全异步直连 CDP，默认绕过 Cloudflare 与 hCaptcha 反爬，两行代码即可采集渲染后页面。
- [**pdf2epub-ai — 扫描PDF转EPUB 3**](/tools/wx_20261217194011.html)：开源 PDF 转可重排 EPUB 3 工具：快速视觉管线处理版式，可选视觉 LLM 逐页复核，专治跨页插图、页眉页脚与扫描版老书
- [**文译 Wenyi — 长篇小说AI翻译**](/tools/wx_20261211215848.html)：开源长文本与小说 AI 翻译桌面工具，支持全书语境构建、术语一致性检测、三稿流水线与证据驱动复核
- [**Mister Download Manager — Rust版IDM**](/tools/wx_20261126232018.html)：纯 Rust 从零重写的开源下载管理器，像素级复刻 IDM 界面，支持 HTTP/BT/视频三合一与多连接加速
- [**Fox — Markdown AI 伴读工具**](/tools/wx_20261126231652.html)：yourwayai 开源的 Markdown AI 伴读工具，提供 Zed 分栏阅读、零复制划选提问与透明 Token 预算管理
- [**Google Maps Scraper — 地图数据采集**](/tools/wx_20261126231446.html)：用 Go 编写的开源 Google Maps 数据采集工具，支持 CLI、Web UI、REST API、SaaS 部署与 AI Agent Skill 原生集成
- [**FluentRead — 开源双语阅读扩展**](/tools/wx_20261126231048.html)：开源浏览器双语翻译扩展，覆盖网页/文档/图片/视频全模态翻译，支持本地 Ollama 模型与 AI 读书卡
- [**Horizon — AI双语新闻雷达简报**](/tools/wx_20261116221033.html)：开源 AI 驱动的新闻雷达与简报系统，通过 Profile 编辑流水线聚合 RSS 与多平台资讯，自动去重评分并生成每日双语简报。
- [**Pagekin — 本地 AI 写作桌面**](/tools/wx_20261111123332.html)：专为长篇小说与网文连载打造的本地优先 AI 写作桌面软件，覆盖设定、大纲蓝图、正文生成、AI 审稿到版本历史定稿全工作流，支持多模型与 Skill 插件。
- [**Trackr — 开源实时公交App**](/tools/wx_20261111122552.html)：基于 Kotlin 与 Compose Material 3 构建的开源 Android 实时公交追踪应用，支持高德 3D 底图、免 Key 矢量示意图兜底、雷达与桌面微件。
- [**LinkSwift — 网盘官方API直链提取**](/tools/wx_20261111120431.html)：零第三方服务器、不借用会员号池，纯浏览器端直连百度/阿里/夸克等 8 大网盘官方 API 提取直链并推送至 aria2/Motrix。
- [**WordCraft — 纯Rust复刻Word**](/tools/wx_20261030000204.html)：基于纯 Rust + egui + Wasm 构建的 Word 替代品，支持 .docx 极速排版、格式转换与原生 MCP 驱动
- [**Mimik — 自动化操作指南生成扩展**](/tools/wx_20261005120030.html)：轻量级开源浏览器扩展，自动捕获点击与输入并生成带标注截图的操作指南，数据纯本地存储
- [**MarkPDFDown — 视觉大模型转 Markdown**](/tools/wx_20261005112903.html)：基于多模态视觉大模型的高质量 PDF 转 Markdown 工具，所见即所得完美还原复杂表格、公式与手写批注
- [**DocStrange — AI 文档转 Markdown**](/tools/wx_20260928193230.html)：7B 模型驱动的文档结构化转 Markdown 工具，支持多引擎 OCR、全本地 GPU 推理与 MCP 接口
- [**Roam Control — iOS 原生定位模拟器**](/tools/wx_20260928193107.html)：无需越狱的开源 iOS GPS 定位模拟器，利用原生地图与开发者模式实现真实坐标模拟
- [**Snippai — 本地 AI 智能截图识别**](/tools/wx_20260928192153.html)：截图即思考，本地运行的 AI 截图工具，支持公式转 LaTeX、表格转 Excel 与代码解释
- [**Asyar — Tauri+Rust 开源启动器**](/tools/wx_20260922150523.html)：基于 Tauri v2 与 Rust 构建的开源跨平台桌面启动器，毫秒级唤起、本地优先、支持 Silent AI 选中文本就地替换与 MCP 协议集成。
- [**qxresearch-event-1 — 50个Python实战小工具**](/tools/wx_20260922145650.html)：50+ 个各仅 10 行核心代码的 Python 实战小应用，开箱即用，覆盖 PDF 合并加密、音视频处理、桌面通知与办公自动化。
- [**awesome-low-level-design — LLD与设计模式导航**](/tools/wx_20260922144047.html)：精选 400+ 面向对象低级设计（LLD/OOD）与设计模式面试资源导航，配 UML 图、多语言代码与高频变体追问。
- [**Maxun — 开源无代码 AI 爬虫平台**](/tools/wx_20260915182008.html)：开源无代码 Web 数据提取平台，结合真实浏览器录制与自然语言 AI 模式，一键生成自动化爬取 API 与表格。
- [**Decodo — Reddit 爬虫与 AI 舆情分析**](/tools/wx_20260915180231.html)：基于 Decodo API 与自托管 Forum-scraper 的 Reddit 数据采集与 AI 情感分析工作流实测。
- [**awesome-go — Go 生态精选导航**](/tools/wx_20260915175433.html)：Go 语言生态最全的精选资源导航图，按业务场景分类，涵盖 100+ 分类与数百个精选开源库。
- [**Python-Type-Challenges — Python 类型体操**](/tools/wx_20260915175340.html)：针对 Python 类型系统的交互式题集与验证场，覆盖从基础 Optional 到高级 ParamSpec/泛型协议。
- [**Windrecorder — Windows 屏幕时光机**](/tools/wx_20260915174948.html)：基于 Python + ffmpeg + Tesseract 的 Windows 本地录屏与多语言 OCR 检索工具，无需 NPU 离线复刻 Recall。
- [**office-website — 纯客户端 Wasm Office**](/tools/wx_20260915172525.html)：基于 WebAssembly 的纯客户端 Office 编辑器，将 ONLYOFFICE 搬进浏览器，支持 Word/Excel/PPT 离线编辑且零数据上传。
- [**Gander — 零权限全格式文件预览**](/tools/wx_20260823173053.html)：极简 8MB 零权限离线 Android 文件查看器，内嵌 JS 渲染库全面支持 PDF、Office 与多媒体
- [**Cling — macOS 全盘模糊搜索神器**](/tools/wx_20260823172937.html)：原生 Swift 打造的 macOS 极速全盘文件名模糊搜索工具，支持系统卷、隐藏文件与沙盒数据覆盖
- [**CloakBrowser — 源码级防检测浏览器**](/tools/wx_20260823172310.html)：基于 71 个 C++ 源码补丁重新编译的隐形 Chromium，完美通过 30+ 项机器人与指纹检测
- [**anydoc — 办公文档秒转 Markdown**](/tools/wx_20260823171805.html)：Firecrawl 开源的高性能文档转换库，Rust 核心驱动，14 种办公文档格式毫秒级转纯净 Markdown
- [**MD-This-Page — 网页一键转 Markdown**](/tools/wx_20260815093123.html)：一键将任意网页提取清洗为 LLM 就绪的干净 Markdown 的跨平台浏览器扩展
- [**LibreTranslate — 自托管离线翻译**](/tools/wx_20260711133932.html)：完整部署 LibreTranslate 开源本地化翻译服务，离线私有化运行，探索其在隐私保护、翻译质量与硬件性能方面的边界。
- [**AirTranslate — Mac全局音频翻译**](/tools/wx_20260530171544.html)：GitHub热榜AirTranslate：Mac全局音频无损翻译神器，告别啃生肉！
- [**LocalSend — 跨平台文件传输**](/tools/wx_20260511215131.html)：GitHub热榜推荐：LocalSend，全平台AirDrop终结者，局域网跨设备秒传大文件！
- [**RSSHub — 万物皆可 RSS**](/tools/rsshub.html)：🧡 万物皆可 RSS，一个开源、容易使用、易于扩展的 RSS 生成器
- [**Stirling-PDF — 全能 PDF 工具箱**](/tools/stirling-pdf.html)：本地托管的强大 PDF 瑞士军刀，满足你对 PDF 的一切操作需求。
- [**ConvertX — 格式转换利器**](/tools/wx_20260429211232.html)：开源神器 ConvertX：支持 1000+ 格式转换，数据 100% 自主掌控
- [**CookCLI — 菜谱管理命令行**](/tools/cookcli.html)：基于 Cooklang 的开源菜谱管理工具：命令行+内嵌 Web 服务器，让你的食谱库像代码仓库一样优雅管理。
- [**Open Chrome — 浏览器神器**](/tools/wx_20260413125458.html)：打破常规的浏览器效率神器玩法揭秘。

## 💰 金融与支付 (5)

- [**Claude 订阅 — 低价稳定合租方案**](/tools/wx_20260915175717.html)：告别封号与高价海外信用卡门槛，低至 $5.5/月稳定使用 Claude Pro/Max 的合租拼车与质保方案。
- [**InvoiceShelf — 开源财务管理**](/tools/wx_20260511214626.html)：开源财务管理神器 InvoiceShelf，帮你把报价、开票和收款全流程安排得明明白白！
- [**效率工具 — AI 时代神器推荐**](/tools/wx_20260421112236.html)：AI 时代必备的金融基础设施：N26 数字银行
- [**AI 订阅 — 支付宝付款全攻略**](/tools/wx_20260419212858.html)：2026最新保姆级教程：无需海外信用卡，使用支付宝直接订阅海外顶级 AI 大模型（ChatGPT Plus、Claude Pro、Gemini Advanced），合租独享可选，附10%专属优惠码与避坑指南。
- [**熊猫速汇 — 跨境汇款攻略**](/tools/wx_20260419212801.html)：跨境支付与手续费减免的独家福利资源分享。

## 🎨 设计与极客 (14)

- [**GNM — 开源3D头部模型**](/tools/wx_20261230152207.html)：Google 开源的参数化 3D 头部模型 GNM，含身份、表情、头部姿态与眼球转动，连眼球、上下牙和舌头都完成建模，支持 NumPy/PyTorch/JAX 后端与单图 3D 头部预测，Apache 2.0 可商用。
- [**Rune — 原生GPU渲染Rust UI**](/tools/wx_20261211215500.html)：原生 GPU 渲染的跨平台 Rust UI 框架，全栈自研渲染器/文本/布局/弹簧，原生支持无头模式供 AI Agent 驱动
- [**SeeCode — AI 原生图表渲染引擎**](/tools/wx_20261030000656.html)：专为 AI Agent 设计的轻量级可视化规范与渲染引擎，仅需少量 JSON 即可极速生成交互式架构图与图表
- [**bolt-slides — 交互式 React 幻灯片框架**](/tools/wx_20261005114716.html)：StackBlitz 开源的 React 交互式幻灯片开发框架，支持活数据交互、3D 模型渲染、代码运行与 AI 协作生成
- [**kumo — Cloudflare 开源设计系统**](/tools/wx_20260922150348.html)：Cloudflare 官方开源的生产级 React 组件库与设计系统，以 Base UI 为底座，内置 Tailwind v4 语义 Token 与 Figma 双向同步。
- [**Mitosis — 跨框架前端组件编译器**](/tools/wx_20260922150202.html)：一套 JSX Lite 源码编译到 React、Vue、Svelte、Solid 等主流框架的跨框架组件编译器，实现设计系统单一事实来源。
- [**vite-plugin-pwa — Vite 零配置 PWA 插件**](/tools/wx_20260915181404.html)：基于 Workbox 的 Vite 零配置 PWA 插件，开箱即用支持离线缓存、桌面安装与自动更新提示。
- [**Drawnix — 开源一体化白板与导图**](/tools/wx_20260823173518.html)：基于 Plait 框架的开源一体化白板工具，支持思维导图、可编辑流程图与自由手绘，开箱即用支持 Docker 部署
- [**PDFx — React 开源 PDF 组件库**](/tools/wx_20260815093312.html)：类 shadcn/ui 范式的 React 开源 PDF 组件库与零运行时 CLI 生成工具
- [**MoBrowser-App-Icon-Maker — AI 图标生成**](/tools/wx_20260530171623.html)：零基础程序员也能轻松生成macOS图标！开源工具MoBrowser-App-Icon-Maker，告别找设计外包，零成本生成苹果味儿十足的应用图标
- [**Penpot — 开源设计工具**](/tools/penpot.html)：开源设计协作平台：专为设计师与开发者团队打造，彻底替代 Figma 的自托管设计工具。
- [**Storybook — UI 组件开发环境**](/tools/storybook.html)：全球最受欢迎的 UI 组件开发、测试与文档编写独立工作台，支持 React、Vue、Angular 等几乎所有主流框架。
- [**V8 Engine — JS 运行引擎**](/tools/v8.html)：Google的开源高性能JavaScript和WebAssembly引擎。
- [**The Art of Command Line — 终端神技**](/tools/the-art-of-command-line.html)：终端环境日常操作的必备指南与极客神仙技巧。

## 🍿 影音与娱乐 (8)

- [**ytm-rs — 原生音乐客户端**](/tools/wx_20261230151638.html)：ytm-rs 是用 Rust 编写的原生 YouTube Music 桌面客户端，无 Electron、内存占用仅约 130 MB，支持逐字卡拉OK歌词、30 套主题与 Windows/macOS/Linux 三平台。
- [**StreamLingo — 直播实时字幕翻译**](/tools/wx_20261030001519.html)：实测基于本地 Whisper + Ollama 的直播双语字幕工具 StreamLingo，毫秒级实现 YouTube 实时语音识别与英中互译
- [**explainroo — AI 讲解视频生成工具**](/tools/wx_20261015095706.html)：基于本地开源模型让 AI Agent 自动生成手绘风讲解与产品演示视频的工具
- [**Lap — 离线优先本地 AI 相册**](/tools/wx_20260928192021.html)：离线优先的开源本地 AI 相册管理器，支持十万级照片秒开、自然语言搜索与人脸聚类
- [**Antra — 跨平台无损本地音乐库构建器**](/tools/wx_20260727160923.html)：自动化将流媒体链接解析并下载为高解析无损 FLAC 与完整元数据/歌词的本地音乐库构建器。
- [**Wizarr — 影音服务器自动化邀请**](/tools/wx_20260722214537.html)：为 Plex/Jellyfin/Emby 提供无缝准入与自动化分发的自托管向导邀请系统。
- [**video-autopilot-kit — 开源短视频自动化框架**](/tools/wx_20260722214409.html)：纯代码 (FFmpeg) 与 CapCut 辅助双路径的开源短视频自动化生成与 QA 框架。
- [**Jellyfin — 自建私人影院**](/tools/jellyfin.html)：掌握自己全高清影视与音频库的终极媒体中心解决方案，拒绝一切隐藏订阅门槛。

