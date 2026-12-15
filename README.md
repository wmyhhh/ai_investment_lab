# AI Investment Lab — Project Roadmap

> An agentic research platform for financial analysis, paper trading, and reproducible experiments.

基于 LLM Multi-Agent System 的投资研究、模拟交易与自主决策实验平台。

本文档用于明确项目的总体方向、系统架构与开发顺序。它不是固定的时间表或详细任务清单，具体实现可以随着项目进展调整。

## 1. Project Vision

项目的目标不是简单地让 AI 自动炒股，而是搭建一个能够持续观察市场、分析信息、形成决策、执行模拟交易、复盘和接受科学评价的 Agentic AI 研究环境。

项目围绕三条主线展开：

- **Engineering：** 建立稳定、模块化、可扩展的金融数据与智能体工作流。
- **Research：** 研究 Multi-Agent、Memory、Reflection 等机制对长期决策能力的影响。
- **Platform：** 构建可视化、可观测、可复现、便于协作和展示的研究平台。

初期聚焦美股日频决策与 Alpaca Paper Trading，仅使用虚拟资金，不接入实盘账户、不做高频交易。优先打通最小闭环，再逐步增加系统复杂度。

## 2. System Architecture

```mermaid
flowchart TD
    U[Human Supervisor] <--> OC[OpenClaw Lab Director]
    OC --> ORCH[Python Orchestrator]
    SCH[Scheduler] --> ORCH
    DATA[Market Data / News / Financial Reports] --> SNAP[Observation Snapshot]
    SNAP --> ORCH
    LLM[SJTU Model API] --- OC
    LLM --- ORCH
    ORCH --> R[Research Agents: Macro / Fundamental / News / Quant]
    R --> PM[Portfolio Manager]
    PM --> CR[Optional Critic and Revision]
    CR --> RISK[Deterministic Risk Engine]
    RISK -->|Approved| OMS[Order Management]
    OMS --> B[Broker Interface]
    B --> A[Alpaca Paper Trading]
    B -. Future .-> H[Historical Replay / Local Simulator]
    A --> DB[(Experiment Store)]
    H --> DB
    ORCH -->|Snapshots and decisions| DB
    RISK -->|Rejections| DB
    DB --> REF[Reflection Agent]
    REF --> MEM[(Long-term Memory)]
    MEM -. Controlled retrieval .-> ORCH
    DB --> EVAL[Evaluator]
    EVAL --> DASH[Research Dashboard]
    DB --> DASH
    DASH --> U
```

各层的职责边界：

| Module | Responsibility |
| --- | --- |
| OpenClaw | Lab Director：人机交互、任务管理、状态查询与研究汇报 |
| Python Orchestrator | 控制核心实验工作流、Agent 调用顺序、状态、预算及异常处理 |
| Data Service | 获取、验证并冻结市场观测数据，提供统一数据接口 |
| Multi-Agent System | 分析市场、形成投资假设、提出组合决策、批判与反思 |
| Risk Engine & OMS | 确定性风控、订单转换、状态同步及成交对账 |
| Broker Interface | 初期连接 Alpaca Paper API，后续扩展历史回放与本地模拟 |
| Experiment Store | 保存数据快照、决策、成交、账户状态与实验记录 |
| Evaluator & Dashboard | 计算实验指标、展示投资表现与完整决策过程 |

OpenClaw 负责实验室管理，Python 负责可控、可复现的核心实验，LLM 负责语义理解和推理。交易执行与风险控制始终由独立的确定性程序负责。

## 3. Development Plan

以下阶段按照系统依赖关系组织，并非固定时间安排。研究记录、测试和文档从第一阶段开始逐步积累。

### Stage 1 — Infrastructure & Financial Environment

首先完成偏工程性的基础框架，使系统在不依赖 LLM 决策的情况下也能完成一次模拟交易闭环。

- 在 ThinkBook 上原生安装 Ubuntu（可以替换 Windows，也可以采用双系统），配置 Python、Git、OpenClaw 和开发环境。
- 接入交大致远一号 API，建立统一的 ModelClient、配置管理、日志和共享限流机制。
- 接入 Alpaca Paper Trading 和 Market Data API，验证行情权限、模拟账户、持仓及订单接口。
- 建立 Data Service、Observation Snapshot、Broker Interface、Risk Engine、OMS 和基本实验账本。

### Stage 2 — Multi-Agent MVP

将 LLM 接入已经建立的金融环境，形成最小可运行的智能体决策闭环。

- Research Agent：读取市场观测并生成研究报告。
- Portfolio Agent：综合证据与账户状态，提出目标仓位和决策理由。
- Critic Agent（可选）：检查证据、风险和逻辑漏洞，支持有限次数修订。
- 使用 Python Orchestrator 和 JSON Schema / Pydantic 组织工作流；保留 Single Agent 作为比较基线。
- 让 OpenClaw 查询和触发受控研究任务，保存从观测、决策到模拟成交的完整轨迹。

### Stage 3 — Advanced Multi-Agent System

在 MVP 稳定后完善智能体团队，而不是一开始就建立大量相互调用的 Agent。

| Agent | Main responsibility |
| --- | --- |
| Macro Agent | 宏观经济、利率、货币政策与市场环境 |
| Fundamental Agent | 财报、估值、商业模式与行业竞争 |
| News Agent | 新闻事件、信息来源与市场预期变化 |
| Quant Agent | 解读传统程序计算的量化指标，提出可验证的策略假设 |
| Portfolio Manager | 整合研究报告并提出投资组合 |
| Critic Agent | 寻找反面证据、事实错误与潜在风险 |
| Reflection Agent | 复盘历史决策，提取待验证的经验 |

进一步研究结构化通信、专业化分工、并行协作、异构模型、Agent Debate、Long-term Memory 与 Reflection。记忆中的候选经验应与已验证经验区分，不允许 Agent 自动修改风控规则或污染其他实验组的记忆。

### Stage 4 — Evaluation & Research Environment

建立标准化实验环境，将系统从工程项目发展为科研平台。

- 建立 Buy & Hold、等权组合、传统动量等非 LLM 基线。
- 完善 Evaluator、实验配置、数据版本、Prompt 版本、调用成本和决策记录。
- 在 Alpaca 实时模拟交易之外，拓展 Historical Replay / Local Simulator，支持快速重复实验和独立虚拟账户。
- 实现多实验组比较、消融实验、统一观测快照与交易执行假设，防止 Look-ahead Bias。

### Stage 5 — Visualization & Research Platform

使用 Streamlit + Plotly 构建首版 Dashboard，后续根据需求考虑 FastAPI + React。

- **Portfolio：** 净值曲线、收益、持仓、风险、订单及成交。
- **Agent Activity：** Agent 状态、模型调用、Token 消耗与运行轨迹。
- **Decision Explorer：** 从市场数据、研究报告、Critic 意见到最终决策、风控及模拟成交的完整链路。
- **Experiment Comparison：** 对照组表现、风险收益指标、计算成本及实验报告。
- **Memory & System Health：** 投资假设、历史经验、任务状态、错误及数据质量。

Dashboard 初期只读，不直接调用交易写接口。

### Stage 6 — Autonomous Operation

使实验室能够在受控权限下持续运行，并积累前瞻性实验数据。

- 按交易所日历安排数据采集、Agent 决策、模拟执行、对账、评估与复盘。
- 完善限流、超时、任务持久化、幂等订单、断网恢复、日志、备份及暂停机制。
- 验证 Ubuntu 宿主机长期运行、休眠和重启后的恢复行为；双系统切换至 Windows 时任务将停止。
- 开展固定策略版本的 Forward Paper Trading。早期即可开始归档数据和人工触发试验，不必等可视化平台完成。

### Stage 7 — Further Research & Open-source Collaboration

利用已建成的实验平台开展系统性研究，整理实验结果和失败案例，形成研究报告、可复现代码与 Demo。根据科研问题逐步拓展 Reinforcement Learning、Agent Collaboration、Memory、模型效率和跨市场研究，而不是无目的地增加功能。

## 4. Daily Decision Workflow

```mermaid
flowchart LR
    A[Collect data] --> B[Freeze snapshot]
    B --> C[Research]
    C --> D[Portfolio proposal]
    D --> E[Optional critique and revision]
    E --> F{Risk checks}
    F -->|Pass| G[Alpaca paper orders]
    F -->|Fail| H[No new orders]
    G --> I[Reconcile and evaluate]
    H --> I
    I --> J[Reflection and memory]
```

日频实验默认在交易日收盘后形成决策，在下一有效交易日按预先规定的规则提交模拟订单；成交价以 Alpaca 返回为准。所有对照组共享相同的市场观测快照，但各自维护独立的投资组合和实验状态。

## 5. Research Directions

**Core question:** Can multi-agent collaboration, persistent memory and reflective reasoning improve the reliability, adaptability and risk-adjusted performance of LLM-based financial decision-making?

| Research direction | Experimental comparison |
| --- | --- |
| Multi-Agent Collaboration | Single Agent vs. Multi-Agent，包含等计算预算对照 |
| Critic / Debate | 有无批判机制、不同协作方式及修订轮次 |
| Memory & Reflection | 无记忆、固定历史记忆、动态反思更新 |
| Model & Compute Efficiency | DeepSeek Chat / Reasoner / Qwen、异构分工、Token 与推理预算 |
| Financial Performance | 与 Buy & Hold、等权、传统动量策略比较，研究风险调整后价值与 Alpha |
| Robustness & Adaptation | 不同市场环境、交易成本、数据质量及系统故障 |
| Future Extensions | RL / Gymnasium / FinRL、LLM 与量化策略融合、跨市场泛化 |

评价维度包括收益率、最大回撤、Sharpe Ratio、Alpha/Beta、换手率、交易成本、事实准确性、任务成功率、Token Usage 和 Latency。对照实验应统一股票池、初始虚拟资金、市场观测、执行规则与风险限制，并记录模型随机性及统计不确定性。

Historical Replay 适合快速比较，但 LLM 可能已在预训练中获知历史结果；Forward Paper Trading 提供更可信的前瞻性评价。两者均不能直接证明真实市场中的稳定盈利能力。若 Alpaca 无法提供足够独立的模拟账户，使用统一执行机制的独立本地账本开展对照，不混用同一个账户。

## 6. Technology Stack

| Module | Initial choice | Possible extension |
| --- | --- | --- |
| Host | ThinkBook + native Ubuntu | Linux server / Docker |
| Agent harness | OpenClaw | More agent integrations |
| LLM | SJTU Model API + OpenAI Python SDK | Additional model providers |
| Orchestration | Python + Pydantic | LangGraph |
| Trading | Alpaca Paper API / alpaca-py | Local Simulator / LEAN |
| Data | Alpaca Market Data, SEC EDGAR, FRED / ALFRED | Other authorized datasets |
| Storage | SQLite + Parquet / JSON | PostgreSQL |
| Evaluation | pandas, NumPy, vectorbt | FinRL / Qlib / LEAN |
| Visualization | Streamlit + Plotly | FastAPI + React |
| Automation | Python Scheduler / OpenClaw Cron | Persistent task queue |
| Collaboration | GitHub, Git, pytest | CI / experiment automation |

模型初期使用交大致远一号提供的 `deepseek-chat`、`deepseek-reasoner`、`qwen`（或授权通知中的 `qwen3.8-27b`）。共享配额为 10 RPM、300K TPM、1B tokens/week，以实际授权为准。需验证校内网络访问、Tool Calling、结构化输出及 Alpaca 行情/账户权限。

## 7. Repository Organization

```text
AI-Investment-Lab/
├── README.md
├── ROADMAP.md
├── configs/
├── src/
│   ├── models/
│   ├── data/
│   ├── agents/
│   ├── orchestration/
│   ├── broker/
│   ├── risk/
│   ├── execution/
│   ├── memory/
│   └── evaluation/
├── integrations/openclaw/
├── dashboard/
├── experiments/
├── research/
├── docs/
└── tests/
```

目录按实际开发需要逐步创建。使用 GitHub Issues / PR 记录具体任务和架构变更，不在总体路线图中维护细粒度进度。密钥、私人账户信息及未经授权的数据不得提交到 GitHub；已暴露的密钥应更换。仅连接 Paper Trading，LLM 不得直接访问交易密钥或绕过独立风控；对外部数据中的提示词注入保持防护。

## 8. References

- [SJTU OpenClaw](https://claw.sjtu.edu.cn/) · [SJTU Model API Guide](https://claw.sjtu.edu.cn/guide/sjtu-api/)
- [OpenClaw Documentation](https://docs.openclaw.ai/) · [LangGraph](https://github.com/langchain-ai/langgraph)
- [Alpaca Paper Trading](https://docs.alpaca.markets/us/docs/paper-trading) · [alpaca-py](https://github.com/alpacahq/alpaca-py)
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) · [StockBench](https://stockbench.github.io/)
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) · [Qlib](https://github.com/microsoft/qlib) · [LEAN](https://github.com/QuantConnect/Lean)

---

**End state:** 一个可以持续观察真实市场、使用虚拟资金交易、解释智能体决策、比较不同 Agent 架构，并支持进一步科研和开源协作的 AI Investment Lab。

**Disclaimer:** Research and education only. Simulated funds only; not a live trading system or investment advisory service.
