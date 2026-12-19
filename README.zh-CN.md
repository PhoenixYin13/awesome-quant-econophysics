# awesome-quant-econophysics

[![GitHub stars](https://img.shields.io/github/stars/PhoenixYin13/awesome-quant-econophysics?style=social)](https://github.com/PhoenixYin13/awesome-quant-econophysics/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[English version | 英文版](README.md)**

> 最全面的双语（中文 / EN）量化金融与经济物理学资源库——教材、论文、代码、数据、求职，全都有。
> The most comprehensive bilingual (EN/中文) resource list for quantitative finance & econophysics — textbooks, papers, code, data, career prep.

> 编制日期：2026-12-07 · 规模：约 237 条精选条目 · 许可：CC BY 4.0

## 目录

- [★ 重点推荐](#top-picks)
- [1. 基础教材与专著](#section-1)
- [2. 关键综述与奠基性论文](#section-2)
- [3. 前沿研究方向 2023–2026](#section-3)
- [4. GitHub 仓库](#section-4)
- [5. 开源库与工具](#section-5)
- [6. 数据集](#section-6)
- [7. 课程、讲义与博客](#section-7)
- [8. 期刊与会议](#section-8)
- [9. 中文资源](#section-9)
- [10. 面试求职](#section-10)
- [11. 播客 / Newsletter / YouTube](#section-11)
- [12. 比赛](#section-12)
- [13. 高频交易专著](#section-13)
- [14. 风险管理](#section-14)
- [15. 统计 / 时间序列基础](#section-15)
- [附录：快速检索清单](#appendix)

# 量化金融与经济物理学（Quantitative Finance & Econophysics）前沿资源包

> 编制日期：2026-12-07 · 语言：中文标题 + 英文原名 · 规模：约 237 条精选条目
>
> **覆盖范围**：量化金融、经济物理学、金融市场统计物理、市场微观结构、基于主体的模型（ABM）、金融复杂网络、市场中的非平衡态与临界现象、金融机器学习、高频交易、风险建模、衍生品定价、中文资源、面试求职、播客与 Newsletter、量化竞赛、风险管理、统计与时间序列基础。
>
> **如何使用**
> - 零基础入门：先读 §1 的 1–5，再读 §2 的 1–3，最后跑 §4–§5 的代码。
> - 做研究 / 写论文：§2 + §3 是主线，§6 的数据集是弹药，§8 是投稿目标。
> - 想动手交易 / 回测：§4 + §5 + §6 直接上手，但**先读风险提示**：回测高收益几乎总是过拟合、幸存者偏差或交易成本假设不现实造成的，任何开源策略都只能当起点，不能直接实盘。
> - 想系统补基础：§15（统计/时间序列）先行，再读 §1；中文读者从 §9 入手，数据与平台都在那。
> - 要求职 / 面试：§10 是主线，§11 的播客通勤时听，§12 的比赛是简历上最硬的实证。
> - 链接说明：本文件所有链接均来自 2026-12-07 的网络检索核验；没有免费链接的书只给书名、作者、年份，不编造链接。GitHub 星数是检索时（2026-12 月初）的大致数值，会随时间变化，以仓库页面为准。
>
> **推荐阅读路径（3 条线）**
> 1. 经济物理线：Mantegna & Stanley → Bouchaud & Potters → Lux & Marchesi / Samanidou 等综述 → §3.1 / §3.2
> 2. 量化实务线：Hull / Shreve → Stefan Jansen《Machine Learning for Trading》→ Qlib / FinRL / backtrader → Fama-French + LOBSTER 数据
> 3. AI 金融线：BloombergGPT / FinGPT → TradingAgents → FinRL → ICAIF 论文

---

<a id="top-picks"></a>
## ★ 重点推荐（Lin 精选 — 先读这 9 个，别贪多）

> **阅读顺序：先读 Mantegna，再读 Bouchaud，再读 López de Prado；先跑 Qlib，再跑 FinRL，再跑 TradingAgents。这 9 个跑完，经济物理 + 量化 + AI 金融三条线就通了。**

### ★ 书 — 先读这 3 本
| 优先级 | 书 | 为什么重点推荐 |
|---|---|---|
| ★★★ 第 1 本 | **Mantegna & Stanley《经济物理学导论》**（§1.1） | 经济物理的开山入门。随机游走、标度律、长程相关、Lévy 分布，用最短篇幅讲清“物理怎么看金融”。先读这本。 |
| ★★★ 第 2 本 | **Bouchaud & Potters《金融风险理论与衍生品定价》**（§1.2） | 物理学家写给量化的风险书。重尾、极值统计、随机矩阵、组合优化。Bouchaud 是 CFM 联合创始人，理论与实务兼备。 |
| ★★★ 第 3 本 | **López de Prado《金融机器学习进阶》**（§1.11） | 金融 ML 的分水岭。标签方法（triple-barrier）、回测过拟合、组合构建的正确姿势。每一章都在纠正常见错误，做 AI 金融必读。 |

### ★ 论文 — 先读这 3 篇
| 优先级 | 论文 | 为什么重点推荐 |
|---|---|---|
| ★★★ 第 1 篇 | **Samanidou et al. 2007, Agent-based Models of Financial Markets**（§2.1） | ABM 金融综述的标杆。Lux-Marchesi、Cont-Bouchaud 等模型逐个讲清。入门 ABM 第一篇。 |
| ★★★ 第 2 篇 | **Lux & Marchesi 1999, *Nature* 397, 498–500**（§2.7） | 基本面交易者 + 图表交易者相互作用，自发产生波动聚集与肥尾。ABM 金融最常被引用的论文之一。 |
| ★★★ 第 3 篇 | **TradingAgents: Multi-Agents LLM Financial Trading Framework**（§3.1.3） | 多智能体 LLM 交易：基本面 / 情绪 / 技术分析师 + 多空辩论 + 风控，AAAI 2025 口头。代码超 10 万星。注意：回测需警惕前视偏差与过拟合。 |

### ★ GitHub / 代码 — 先跑这 3 个
| 优先级 | 仓库 | 为什么重点推荐 |
|---|---|---|
| ★★★ 第 1 个 | **microsoft/qlib**（§4.3） | 微软 AI 量化投资平台，从数据处理、因子库、模型训练到回测执行的全流程。做因子挖掘 / 模型研究的首选框架。 |
| ★★★ 第 2 个 | **AI4Finance-Foundation/FinRL**（§4.14） | 深度强化学习交易的事实标准库（DQN / DDPG / PPO / SAC）。先跑通它的教程再谈 DRL 交易。 |
| ★★★ 第 3 个 | **TauricResearch/TradingAgents**（§4.1） | 现在最热的 FinLLM 多智能体框架，2026 年 GitHub 金融类最热项目。跑一遍就知道 LLM 交易是怎么做的。 |

> 其余条目按需查阅：想补微观结构读 §1.3 Bouchaud《Trades, Quotes and Prices》；想做操纵检测读 §2.6 / §3.3；想做财富分布读 §2.2 Greenberg & Gao 2023。

---

<a id="section-1"></a>
## 1. 基础教材与专著（Foundational Textbooks & Books）

| # | 书名 | 作者 | 年份 / 出版社 | 为什么重要 |
|---|---|---|---|---|
| 1.1 | *An Introduction to Econophysics: Correlations and Complexity in Finance*《经济物理学导论》 | Rosario N. Mantegna, H. Eugene Stanley | 1999/2000, Cambridge University Press | 经济物理学的开山入门书。随机游走、标度律、长程相关、Lévy 分布，用最短篇幅讲清“物理怎么看金融”。先读这本。免费前言 PDF：https://assets.cambridge.org/97805216/20086/frontmatter/9780521620086_frontmatter.pdf |
| 1.2 | *Theory of Financial Risk and Derivative Pricing: From Statistical Physics to Risk Management*《金融风险理论与衍生品定价》 | Jean-Philippe Bouchaud, Marc Potters | 2003（第 2 版）, Cambridge University Press | 物理学家写给量化的风险书。重尾、极值统计、随机矩阵、组合优化、期权定价的物理视角。Bouchaud 是 CFM 联合创始人，理论与实务兼备。 |
| 1.3 | *Trades, Quotes and Prices: Financial Markets Under the Microscope*《交易、报价与价格》 | Jean-Philippe Bouchaud, Julius Bonart, Jonathan Donier, Martin Gould | 2018, Cambridge University Press | 市场微观结构的圣经级教材。限价单簿、价格冲击、订单流、做市商，全部来自真实数据。做高频 / 微观结构必读。 |
| 1.4 | *A First Course in Random Matrix Theory: For Physicists, Engineers and Data Scientists*《随机矩阵理论第一课》 | Marc Potters, Jean-Philippe Bouchaud | 2020, Cambridge University Press | 协方差矩阵清洗、组合风险、去噪的核心工具。理解“样本协方差为什么不可信”就靠它。 |
| 1.5 | *Options, Futures, and Other Derivatives*《期权、期货及其他衍生产品》 | John C. Hull | 第 11 版 2022, Pearson | 衍生品定价的行业标准教材。Black-Scholes、Greeks、波动率微笑、信用衍生品，先有这本再谈定价。 |
| 1.6 | *Stochastic Calculus for Finance I & II*《金融随机分析 I、II》 | Steven Shreve | 2004, Springer | 数学金融的数学基础。二项式模型到连续时间、测度变换、随机微分方程，写得最清楚的教材之一。 |
| 1.7 | *The Concepts and Practice of Mathematical Finance*《数学金融的概念与实践》 | Mark S. Joshi | 2008（第 2 版）, Cambridge University Press | 从交易员视角讲数学金融，注重直觉与数值实现，适合不想只看定理的人。 |
| 1.8 | *Paul Wilmott on Quantitative Finance*（三卷本） | Paul Wilmott | 2006（第 2 版）, Wiley | 量化实务百科全书。PDE、Monte Carlo、奇异期权、波动率建模，偏工程实现。 |
| 1.9 | *Active Portfolio Management*《积极投资组合管理》 | Richard C. Grinold, Ronald N. Kahn | 1999（第 2 版）, McGraw-Hill | 因子投资、信息比率、Alpha 拆解的经典框架。做多因子 / 组合构建必读。 |
| 1.10 | *Quantitative Equity Portfolio Management* | Edward E. Qian, Ronald H. Hua, Eric H. Sorensen | 2007, Chapman & Hall/CRC | 截面因子模型、组合优化、风险模型，偏实盘的量化选股教材。 |
| 1.11 | *Advances in Financial Machine Learning*《金融机器学习进阶》 | Marcos López de Prado | 2018, Wiley | 金融 ML 的分水岭之作。标签方法（triple-barrier）、样本权重、回测过拟合、组合构建的正确姿势。每一章都在纠正常见错误。 |
| 1.12 | *Machine Learning for Asset Managers* | Marcos López de Prado | 2020, Cambridge University Press | 上一本的姊妹篇，讲协方差去噪、层次聚类组合（HRP）、因子去伪等实务方法。 |
| 1.13 | *Machine Learning for Trading*（第 3 版） | Stefan Jansen | 2023, Packt | 从数据获取到实盘执行的全流程实战书，代码全部开源（见 §4）。第 3 版覆盖 LLM 与强化学习。 |
| 1.14 | *The Econometrics of Financial Markets*《金融市场计量经济学》 | John Y. Campbell, Andrew W. Lo, A. Craig MacKinlay | 1997, Princeton University Press | 资产定价实证的学术基础。收益率可预测性、事件研究、CAPM / 多因子检验的规范写法。 |
| 1.15 | *Empirical Asset Pricing: The Cross Section of Stock Returns* | Turan G. Bali, Robert F. Engle, Scott Murray | 2016, Wiley | 截面收益率、异象、因子 zoo 的系统梳理，适合做因子研究的人。 |
| 1.16 | *Market Microstructure Theory* | Maureen O'Hara | 1995, Wiley-Blackwell | 微观结构的经济学基础：信息不对称、买卖价差、价格发现。读 Bouchaud 之前先读它，理解“为什么”。 |
| 1.17 | *Algorithmic Trading and DMA*《算法交易与直接市场接入》 | Barry Johnson | 2010, 4Myeloma Press | 算法执行、订单类型、交易成本分析（TCA）、VWAP/TWAP 的实务手册。做执行算法必读。 |
| 1.18 | *Evidence-Based Technical Analysis* | David Aronson | 2006, Wiley | 用统计检验给技术分析“祛魅”：哪些信号真的有效，哪些只是数据挖掘。培养反过拟合意识的好书。 |

> 延伸：想补统计物理基础，可读 H. Eugene Stanley《Introduction to Phase Transitions and Critical Phenomena》（1971, Oxford）；想补复杂网络基础，可读 Mark Newman《Networks》（2018, Oxford，第 2 版）与 Albert-László Barabási《Network Science》（2016, Cambridge，作者主页有免费版）。

---

<a id="section-2"></a>
## 2. 关键综述与奠基性论文（Key Reviews & Seminal Papers）

| # | 标题 | 作者 / 年份 | 出处 / 链接 | 要点 |
|---|---|---|---|---|
| 2.1 | Agent-based Models of Financial Markets | Samanidou, Zschischang, Stauffer & Lux, 2007 | *Rep. Prog. Phys.* 70, 409–450 · https://arxiv.org/pdf/physics/0701140 | ABM 金融综述的标杆。Kim-Markowitz、Levy-Levy-Solomon、Cont-Bouchaud、Lux-Marchesi 等模型逐个讲清。入门 ABM 第一篇。 |
| 2.2 | Twenty-five years of random asset exchange modeling | Max Greenberg & H. Oliver Gao, 2023 | https://arxiv.org/abs/2309.12418 | 财富 / 收入分布的随机资产交换模型 25 年全景综述。Dragulescu-Yakovenko、Chakraborti-Chakrabarti、Bouchaud-Mézard 三大奠基模型讲透，适合做财富不平等与经济物理的人。 |
| 2.3 | Short Research Review: Applications of Statistical Physics Investigating Financial and Other Social Systems | Gontis, Kononovičius & Ruseckas, 2024 | https://arxiv.org/pdf/2403.10899 | 维尔纽斯小组 2008–2022 年的工作小结：随机建模、ABM、微观–宏观综合，展示统计物理方法论的完整链条。 |
| 2.4 | A Look at Financial Dependencies by Means of Econophysics and Financial Economics | Raddant & Di Matteo, 2023 | https://arxiv.org/abs/2302.08208 | 金融依赖结构的综述：经济物理（复杂网络）与金融经济学（Copula / 因子模型）两条线如何汇合。做相关性网络、系统性风险必读。 |
| 2.5 | An Empirical Analysis on Financial Markets: Insights from the Application of Statistical Physics | Haochen Li, Yi Cao, Maria Polukarov & Carmine Ventre, 2023–2024 | https://arxiv.org/abs/2308.14235 | 用统计物理模型做波动率预测与订单簿分析（Level 3 数据），展示物理模型如何落地到可检验的预测。 |
| 2.6 | Detecting Financial Market Manipulation with Statistical Physics Tools | Haochen Li, Maria Polukarova & Carmine Ventre, 2023 | https://arxiv.org/abs/2308.08683 | 把订单簿动力学看作粒子运动，定义“动量”度量，检测 spoofing / layering，在 LUNA 闪崩中发现广泛操纵。统计物理工具 + 市场操纵检测的范例。 |
| 2.7 | Scaling and criticality in a stochastic multi-agent model of a financial market | Thomas Lux & Michele Marchesi, 1999 | *Nature* 397, 498–500 | Lux-Marchesi 模型原文：基本面交易者 + 图表交易者的相互作用自发产生波动聚集与肥尾。ABM 金融最常被引用的论文之一。 |
| 2.8 | The variation of certain speculative prices（收益率肥尾的开山之作） | Benoit Mandelbrot, 1963 | *J. Business* 36, 394–419 | 首次系统论证价格变化服从重尾分布、方差可能无限，动摇了高斯假设。经济物理的史前史。 |
| 2.9 | The behavior of stock-market prices（随机游走与有效市场） | Eugene F. Fama, 1965 | *J. Business* 38, 34–105 | 收益率序列的统计性质、随机游走假说的实证检验。所有后续工作的对照组。 |
| 2.10 | A theory of power-law distributions in financial market fluctuations | Xavier Gabaix, Parameswaran Gopikrishnan, Vasiliki Plerou & H. Eugene Stanley, 2003 | *Nature* 423, 267–270 | 收益率与交易量的幂律指数（~3）的理论解释，连接微观交易者行为与宏观统计律。 |
| 2.11 | Statistical properties of the volatility of price fluctuations | Yanhui Liu et al., 1999 | *Phys. Rev. E* 60, 1390 | 波动率的长程相关与多重分形性质的实证奠基。 |
| 2.12 | Common risk factors in the returns on stocks and bonds | Eugene F. Fama & Kenneth R. French, 1993 | *J. Financ. Econ.* 33, 3–56 | 三因子模型原文。因子投资的起点，所有因子研究的参照系。数据见 §6.1。 |
| 2.13 | Luck versus skill in the cross-section of mutual fund returns | Eugene F. Fama & Kenneth R. French, 2010 | *J. Finance* 65, 1915–1947 | 用 bootstrap 区分基金经理的运气与能力，实证方法论的典范。 |
| 2.14 | Trades, quotes and prices — 订单流与价格冲击（综述） | Jean-Philippe Bouchaud et al., 2009–2018 | 见 §1.3 专著；另见 Bouchaud, Farmer & Lillo, *Handbook of Financial Markets*（2009）第 2 章 | 订单流长期记忆、价格冲击的凹性与非线性，是微观结构理论的基石。 |
| 2.15 | Financial networks（金融网络综述） | Tiziana Di Matteo, Tomaso Aste 等 | 见 §2.4；另见 *Quantitative Finance* 相关综述 | 相关性网络、最小生成树、系统性风险的网络度量，适合做网络金融的人。 |
| 2.16 | The physics of econophysics | Yougui Wang, Jinshan Wu & Zengru Di, 2024 | https://arxiv.org/pdf/cond-mat/0401025 | 从三个实证例子讲“物理在经济物理学里到底起了什么作用”，适合思考学科定位的人。注：arXiv 编号为 cond-mat/0401025 的版本为早期讲稿，引用时请核对最新版。 |
| 2.17 | Lattice φ⁴ field theory as a multi-agent system of financial markets | Dimitrios Bachtis, 2024 | https://arxiv.org/abs/2411.15813 | 新尝试：用连续场论（φ⁴ 格点场论 + 挫败动力学）做多主体市场模型，复现肥尾与波动聚集。思路新颖但采样器有争议，读时带批判眼光。 |
| 2.18 | Herd behaviour, bubbles and crashes（信息级联与羊群行为） | Rama Cont & Jean-Philippe Bouchaud, 2000 | *Macroecon. Dyn.* 4, 170–196 | Cont-Bouchaud 模型原文：异质主体 + 随机交互产生肥尾与崩盘，是 ABM 金融的另一条主线。 |

> 注：2.8–2.15 的经典论文没有在本次检索中逐一核验链接，故只给期刊 / 年份，不附链接；用标题 + 作者在 Google Scholar / arXiv / 期刊官网检索即可找到。

---

<a id="section-3"></a>
## 3. 前沿研究方向 2023–2026（Frontier Topics）

### 3.1 金融大语言模型（FinLLM）与智能体交易

| # | 论文 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.1.1 | BloombergGPT: A Large Language Model for Finance — Wu et al. | 2023 · https://arxiv.org/abs/2303.17564 | 首个金融领域 50B 专用大模型，363B token 金融语料。证明了领域预训练的价值，也暴露了封闭数据的天花板。 |
| 3.1.2 | FinGPT: Open-Source Financial Large Language Models — Yang et al. | 2023 · https://arxiv.org/abs/2306.06031 | 开源 FinLLM 的标杆：数据中心方法 + LoRA 轻量微调，代码在 https://github.com/AI4Finance-Foundation/FinGPT 。民主化金融 LLM 的起点。 |
| 3.1.3 | TradingAgents: Multi-Agents LLM Financial Trading Framework — Xiao et al. | 2024–2025 · https://arxiv.org/abs/2412.20138 | 多智能体 LLM 交易框架：基本面 / 情绪 / 技术分析师 + 多空辩论 + 风控团队，AAAI 2025 口头。代码在 https://github.com/TauricResearch/TradingAgents ，2026 年初已超 10 万星。注意：回测收益需警惕前视偏差与过拟合。 |
| 3.1.4 | Evaluation and Benchmarking Suite for Financial LLMs and Agents | 2025–2026 · https://arxiv.org/abs/2602.19073 | FinLLM 评测与治理：FinBen / MultiFinBen、FinLLM 排行榜、AgentOps 框架，2023 探索 → 2024 就绪 → 2025 治理的三阶段总结。做 FinLLM 评测先读这篇。 |

### 3.2 深度强化学习交易（FinRL）与 AI 投资平台

| # | 论文 / 资源 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.2.1 | FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance — Liu et al. | 2020 起持续更新 · 代码 https://github.com/AI4Finance-Foundation/FinRL | DRL 交易的事实标准库（DQN / DDPG / PPO / SAC / A2C / TD3），NeurIPS 2020 论文 + 持续更新的教程。先跑通它的教程再谈 DRL 交易。 |
| 3.2.2 | Qlib: An AI-oriented Quantitative Investment Platform — Yang et al., Microsoft Research | 2020 起持续更新 · 代码 https://github.com/microsoft/qlib | 从数据处理、因子库、模型训练到回测执行的全流程 AI 量化平台。做因子挖掘 / 模型研究的首选框架。 |
| 3.2.3 | FinRL Contest @ ICAIF 2024 / 2025 与 RLMF（Reinforcement Learning from Market Feedback） | 2024–2025 · 见 §8 ICAIF | 市场反馈强化学习：用市场收益本身当奖励信号，不依赖人工标签，是 2024–2026 年 FinRL 最值得关注的方向。 |

### 3.3 统计物理方法检测市场操纵与闪崩

| # | 论文 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.3.1 | Detecting Financial Market Manipulation with Statistical Physics Tools | 2023 · https://arxiv.org/abs/2308.08683 | 见 §2.6。订单簿“动量”度量检测 spoofing / layering。 |
| 3.3.2 | An Empirical Analysis on Financial Markets（统计物理波动率预测） | 2023–2024 · https://arxiv.org/abs/2308.14235 | 见 §2.5。Level 3 订单簿 + 物理模型预测波动率与收益。 |
| 3.3.3 | Finite-size effects, heavy tails, and transient impact in absorbing margin-liquidation cascades | 2026 · *Phys. Rev. E* | 保证金清算级联：有限尺寸效应、重尾与瞬时价格冲击的模型。清算、去杠杆与闪崩机制的前沿。 |

### 3.4 财富分布、随机资产交换与不平等

| # | 论文 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.4.1 | Twenty-five years of random asset exchange modeling | 2023 · https://arxiv.org/abs/2309.12418 | 见 §2.2。财富分布的 ABM 全景。 |
| 3.4.2 | Emergence of speculation in a hierarchical agent-based model — Meine & Vvedensky | 2023 · *Physica A* 620, 128619 | Lux-Marchesi + 层级交互：层级强度到一定程度会出现投机泡沫与崩盘。适合做“层级 / 社交媒体驱动泡沫”的人。 |

### 3.5 金融网络、依赖结构与系统性风险

| # | 论文 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.5.1 | A Look at Financial Dependencies by Means of Econophysics and Financial Economics | 2023 · https://arxiv.org/abs/2302.08208 | 见 §2.4。 |
| 3.5.2 | How news affect the trading behavior of different categories of investors | Lillo, Miccichè, Tumminello et al., 2012–2015 | *Quantitative Finance* 15(2), 213–229。新闻如何影响不同类别投资者的交易行为，投资者异质性的实证。 |

### 3.6 生成式模型与合成金融数据

| # | 论文 | 年份 / 链接 | 要点 |
|---|---|---|---|
| 3.6.1 | MacroVAE: Counterfactual Financial Scenario Generation via Macroeconomic Conditioning — Kubiak et al. | 2025 · ICAIF '25 | 变分自编码器 + 宏观经济条件生成反事实收益率序列，用于情景分析与压力测试。 |
| 3.6.2 | Generative Adversarial Networks applied to synthetic financial scenarios — Rizzato et al. | 2023 · *Physica A* 623, 128899 | GAN 生成合成金融场景，保留相关性结构，用于回测与风险模拟。注意：生成数据的统计保真度需严格检验。 |

> 前沿方向的阅读建议：不要只追热点。FinLLM / TradingAgents 的回测结果普遍存在前视偏差（look-ahead bias）与过拟合问题，读论文时先看它的数据切分、交易成本与样本外检验，再看收益数字。

---

<a id="section-4"></a>
## 4. GitHub 仓库（GitHub Repositories）

> 星数均为检索时（2026-12 月初）的大致值，来源为 Quant Arena / 检索结果，以仓库页面实时数字为准。只收录本次检索中核验到所有者与仓库名的项目。

| # | 仓库 | 星数（约） | 描述 | 链接 |
|---|---|---|---|---|
| 4.1 | TauricResearch / TradingAgents | ~125k | 多智能体 LLM 交易框架，见 §3.1.3。2026 年 GitHub 金融类最热项目。 | https://github.com/TauricResearch/TradingAgents |
| 4.2 | freqtrade / freqtrade | ~57k | 免费开源加密货币交易机器人：回测、模拟盘、实盘、FreqAI 机器学习。加密货币量化首选。 | https://github.com/freqtrade/freqtrade |
| 4.3 | microsoft / qlib | ~51k | 微软 AI 量化投资平台，见 §3.2.2。 | https://github.com/microsoft/qlib |
| 4.4 | ccxt / ccxt | ~45k | 加密货币交易所统一 API 库，支持 100+ 交易所行情与交易接口。做加密数据先接它。 | https://github.com/ccxt/ccxt |
| 4.5 | wilsonfreitas / awesome-quant | ~31k | 量化金融资源总目录：500+ 库、包与资源的精选列表，按语言与用途分类。本文件 §5 的总地图。 | https://github.com/wilsonfreitas/awesome-quant |
| 4.6 | nautechsystems / nautilus_trader | ~32k | 高性能事件驱动回测与实盘交易平台（Rust 核心 + Python），支持 Tick 级回放。做高频 / 严肃回测可考虑。 | https://github.com/nautechsystems/nautilus_trader |
| 4.7 | mementum / backtrader | ~24k | Python 回测库的经典之作，事件驱动，文档完善。注意：最后一次提交为 2024-08，处于稳定维护而非活跃开发状态，适合学习。 | https://github.com/mementum/backtrader |
| 4.8 | QuantConnect / Lean | ~23k | QuantConnect 的开源算法交易引擎（C# / Python），支持多资产、多市场回测与实盘。 | https://github.com/QuantConnect/Lean |
| 4.9 | stefan-jansen / machine-learning-for-trading | ~22k | 《Machine Learning for Trading》第 3 版配套代码：从数据获取到实盘执行的完整流程。 | https://github.com/stefan-jansen/machine-learning-for-trading |
| 4.10 | AI4Finance-Foundation / FinGPT | ~22k | 开源金融大语言模型，见 §3.1.2。 | https://github.com/AI4Finance-Foundation/FinGPT |
| 4.11 | quantopian / zipline | ~20k | Quantopian 的 Python 算法交易库（已停止维护，社区分支见 zipline-reloaded）。学习价值高，生产请用分支。 | https://github.com/quantopian/zipline |
| 4.12 | stefan-jansen / zipline-reloaded | — | zipline 的社区维护分支，集成 pyfolio 与 alphalens，是今天实际可用的版本。 | https://github.com/stefan-jansen/zipline-reloaded |
| 4.13 | hummingbot / hummingbot | ~21k | 开源做市与套利机器人框架，跨交易所，支持高频做市策略。 | https://github.com/hummingbot/hummingbot |
| 4.14 | AI4Finance-Foundation / FinRL | ~17k | 金融深度强化学习库，见 §3.2.1。 | https://github.com/AI4Finance-Foundation/FinRL |
| 4.15 | virattt / ai-hedge-fund | ~64k（2026 年检索值，不同榜单差异较大） | LLM 多智能体模拟对冲基金（LangGraph），分析师 / 量化 / 情绪智能体协作。研究性质，不可直接实盘。 | https://github.com/virattt/ai-hedge-fund |
| 4.16 | openbb-finance / OpenBB | ~76k | 面向分析师、量化研究员与 AI 智能体的开放数据平台，统一行情、财报、宏观数据接口。 | https://github.com/OpenBB-finance/OpenBB |
| 4.17 | polakowo / vectorbt | ~7k | 向量化回测引擎（NumPy / Numba），适合快速参数扫描与大规模策略研究。 | https://github.com/polakowo/vectorbt |
| 4.18 | lballabio / quantlib | ~7k | QuantLib（C++，Python 绑定），衍生品定价的行业标准库，见 §5.1。 | https://github.com/lballabio/quantlib |
| 4.19 | robertmartin8 / PyPortfolioOpt | ~6k | 投资组合优化（均值-方差、Black-Litterman、风险平价、有效前沿），基于 cvxpy。 | https://github.com/robertmartin8/PyPortfolioOpt |
| 4.20 | ranaroussi / yfinance | ~22k | Yahoo Finance 数据下载库，几行代码把行情拉进 pandas。注意：Yahoo 数据有使用条款限制，不适合商用。 | https://github.com/ranaroussi/yfinance |

> 更多仓库：Quant Arena 每周更新的开源金融项目榜单 https://quantarenas.com/github/ ；AI Quant Nav 的回测框架分类 https://aiquantnav.com/en/category/backtest

---

<a id="section-5"></a>
## 5. 开源库与工具（Open-Source Libraries & Tools）

### 5.1 定价与风险

| 库 | 语言 | 用途 | 链接 |
|---|---|---|---|
| QuantLib | C++ / Python | 衍生品定价、风险管理、利率模型，行业标准 | https://www.quantlib.org |
| PyQL | Python | QuantLib 的 Python 绑定 | https://github.com/enthought/pyql |
| QuantLib.jl | Julia | QuantLib 的 Julia 纯实现 | 见 awesome-quant 列表 https://github.com/wilsonfreitas/awesome-quant |
| numpy-financial | Python | 金融函数（NPV、IRR、PMT 等），NumPy 生态 | https://github.com/numpy/numpy-financial |
| pyfolio | Python | 投资组合与风险分析、回测 tearsheet | https://github.com/quantopian/pyfolio |
| empyrical | Python | 风险与绩效统计（Sharpe、最大回撤、Alpha/Beta 等） | https://github.com/quantopian/empyrical |
| Riskfolio-Lib | Python | 组合优化与风险分析（现代组合理论、HRP、CVaR 等） | https://github.com/dcajasn/Riskfolio-Lib |
| skfolio | Python | 基于 scikit-learn 的组合优化与风险建模，生产级 | 检索见 §4 相关榜单；仓库名为 skfolio（GitHub 搜索 skfolio 即可） |

### 5.2 回测与交易

| 库 | 语言 | 用途 | 链接 |
|---|---|---|---|
| backtrader | Python | 事件驱动回测 + 实盘，文档最完善的入门框架 | https://github.com/mementum/backtrader |
| zipline-reloaded | Python | Quantopian zipline 的社区维护版 | https://github.com/stefan-jansen/zipline-reloaded |
| vectorbt | Python | 向量化回测，快速参数扫描 | https://github.com/polakowo/vectorbt |
| freqtrade | Python | 加密交易机器人 + FreqAI | https://github.com/freqtrade/freqtrade |
| Qlib | Python | AI 量化全流程平台 | https://github.com/microsoft/qlib |
| FinRL | Python | 深度强化学习交易 | https://github.com/AI4Finance-Foundation/FinRL |
| NautilusTrader | Rust / Python | 高性能 Tick 级回测与实盘 | https://github.com/nautechsystems/nautilus_trader |
| vnpy / VeighNa | Python | 国内最流行的开源量化交易框架，支持 A 股 / 期货 / 期权 | https://github.com/vnpy/vnpy |
| QUANTAXIS | Python | A 股 / 期货 / 期权数据、回测、模拟交易、本地化方案 | 检索见 §4 相关榜单；仓库 https://github.com/yutiansut/QUANTAXIS |
| Lean（QuantConnect） | C# / Python | 多资产回测引擎 | https://github.com/QuantConnect/Lean |

### 5.3 数据与因子

| 库 | 语言 | 用途 | 链接 |
|---|---|---|---|
| yfinance | Python | Yahoo Finance 行情下载 | https://github.com/ranaroussi/yfinance |
| AKShare | Python | 中国市场数据（A 股、期货、基金、宏观） | 检索见 awesome-quant；仓库 https://github.com/akfamily/akshare |
| ccxt | Python / JS | 加密交易所统一 API | https://github.com/ccxt/ccxt |
| pandas-datareader | Python | FRED、Stooq、Fama-French 等数据源的适配器 | https://github.com/pydata/pandas-datareader |
| alphalens | Python | 因子研究：因子收益、IC、分组回测（配合 zipline） | https://github.com/quantopian/alphalens |
| quantstats | Python | 回测报告：收益曲线、统计指标、图表一键生成 | https://github.com/ranaroussi/quantstats |

> 提示：工具选型先看三点——最近一次提交时间、有没有文档、有没有测试。星数高不代表适合生产，backtrader 与 zipline 的例子就是明证。

---

<a id="section-6"></a>
## 6. 数据集（Datasets）

| # | 数据集 | 内容 / 覆盖 | 获取方式 / 链接 | 许可与注意 |
|---|---|---|---|---|
| 6.1 | Kenneth R. French Data Library（Fama-French 因子库） | 美股 / 国际因子（市场、规模、价值、盈利、投资、动量）、行业组合、断点，月度数据自 1926 年起 | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html | 免费，无需注册。学术资产定价的金标准，ZIP/CSV 下载。注意 CRSP 修订后历史会被重算，做复现要存档版本。 |
| 6.2 | FRED（Federal Reserve Economic Data） | 美国宏观经济数据：利率、GDP、通胀、就业等，数十万条序列 | https://fred.stlouisfed.org | 免费，API 需注册 key。宏观因子与情景分析的首选。 |
| 6.3 | LOBSTER — Limit Order Book System | NASDAQ 限价单簿重建数据，纳秒级订单事件，2010-04-27 至今 | https://lobsterdata.com ；学术版 https://lobster.wiwi.hu-berlin.de ；样例 https://lobster.wiwi.hu-berlin.de/sampledata | 学术免费（大学邮箱注册），商业需付费。微观结构 / 高频研究的事实标准。注意：学术订阅约 £4,897/年（2026 年检索值），先确认学校是否已有订阅。 |
| 6.4 | Global Markets OHLCV（Kaggle） | ~12k 只股票 / 指数 / 利率 / 期货 / 加密 / 外汇的日、周、月、季 OHLCV，来自 Yahoo Finance，每日更新 | https://www.kaggle.com/datasets/benjaminpo/finance-dataset | CC0。适合快速做截面 / 因子研究的起点，Yahoo 数据有条款限制，不适合商用。 |
| 6.5 | S&P 500 & NASDAQ 100 Daily OHLCV（Kaggle） | S&P 500、NASDAQ 100、SPY、QQQ 日 OHLCV，每日更新 | https://www.kaggle.com/datasets/guillemservera/sp500-nasdaq-spy-qqq-ohlcv-data | 免费。做指数研究的轻量起点。 |
| 6.6 | NQ Futures 1-min Bar 2022–2025（Kaggle） | E-mini NASDAQ 100 期货 1 分钟 OHLCV，约 105 万行，2022-12 至 2025-12 | https://www.kaggle.com/datasets/tgtanalytics/nq-futures-1min-bar-2022-2025 | 免费，研究与教育用途。注意期货换月（rollover）与滑点。 |
| 6.7 | USA 514 Stocks Prices NASDAQ NYSE（Kaggle + GitHub） | 514 只美股多时间框架 OHLCV，约 11 GB | https://www.kaggle.com/datasets/olegshpagin/usa-stocks-prices-ohlcv | 免费。适合机器学习 / 神经网络训练。 |
| 6.8 | WRDS — Wharton Research Data Services（CRSP / Compustat / TAQ / OptionMetrics） | 美股价格（CRSP）、公司财报（Compustat）、逐笔成交（TAQ）、期权（OptionMetrics），学术实证的金标准 | https://wrds-www.wharton.upenn.edu/ | 机构订阅制，需大学账号。绝大多数已发表金融论文都用 WRDS 数据。 |
| 6.9 | AQR Data Library | AQR 因子与另类风险溢价数据集 | https://www.aqr.com/Insights/Datasets | 免费下载（部分文件有许可限制，使用前核对）。 |
| 6.10 | SEC EDGAR | 美国上市公司财报（10-K / 10-Q / 8-K）、招股书全文 | https://www.sec.gov/edgar | 免费公开。FinLLM / 财报 NLP 的原始语料，FinanceBench 等评测的数据源。 |
| 6.11 | Hugging Face 金融数据集 | 股票日线 / 分钟线、财报文本、金融 NLP 数据集（如 paperswithbacktest / mito0o852 等） | https://huggingface.co/datasets （搜索 stocks / finance / OHLCV） | 各数据集许可不同，使用前核对 README 与许可。注意：部分数据集无明确许可，不可直接商用。 |
| 6.12 | NASDAQ TotalView-ITCH（原始订单流） | NASDAQ 原始订单消息（二进制），所有订单提交、取消与成交 | https://www.nasdaq.com/solutions/nordic-historical-data （历史数据产品页） | 商业订阅，不免费。LOBSTER 的上游数据源；除非需要原始消息，否则用 LOBSTER 即可。 |
| 6.13 | EdgeDepth 订单流回放库（EdgeDepth Replay Library） | 4 段币安合约市场的精选行情，每段 27 至 30 分钟。可对比同一价位的挂单深度变化与实际成交。 | [文件清单](https://replays.edgedepth.com/library/v1/manifest.json) · [格式说明](https://github.com/edgedepthhq/edgedepth-terminal/blob/master/docs/EDPACK.md) | 可免费用于个人研究与学习。仅含选定事件，不提供连续历史数据。[数据使用条款](https://edgedepth.com/legal/data-license) |

> 数据质量提醒：免费 OHLCV（Yahoo / Kaggle）常有复权错误、异常值与缺失值，做研究前先做清洗与交叉验证；因子研究优先用 French 图书馆与 WRDS，微观结构优先用 LOBSTER。

---

<a id="section-7"></a>
## 7. 课程、讲义与博客（Courses / Lecture Notes / Blogs）

| # | 资源 | 内容 | 链接 |
|---|---|---|---|
| 7.1 | MIT 18.642 — Topics in Mathematics with Applications in Finance（Fall 2024） | 线性代数、概率、随机过程、回归、时间序列、波动率建模在量化金融中的应用，22 讲，含视频、讲义、习题与投资游戏 | https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/ |
| 7.2 | MIT 15.401 — Finance Theory I（Andrew Lo） | 金融理论导论：现值、固定收益、股票、远期 / 期货、期权、风险与收益、CAPM / APT、有效市场，20 讲视频 + 习题与考试答案 | MIT OCW 搜索 “15.401 Finance Theory I” |
| 7.3 | MIT 15.450 — Analytics of Finance | 金融计量、统计推断、时间序列、随机分析、Monte Carlo、动态优化、衍生品、组合与风险管理，研究生进阶课 | MIT OCW 搜索 “15.450 Analytics of Finance” |
| 7.4 | MIT 15.433 — Investments | 投资学：组合、资产定价、固定收益、衍生品 | MIT OCW 搜索 “15.433 Investments” |
| 7.5 | The Free Quant Syllabus（QuantFrame） | MIT + Stanford 五门免费课的系统学习路径（15.401 → 18.642 → EE364A → CS229 → 15.450），每门课后附动手项目 | https://www.quantframe.io/article/free-quant-syllabus |
| 7.6 | Free Quantitative Finance Learning Resources（GitHub Gist） | 免费量化学习路线图：金融基础、数学、统计、编程、量化研究的课程、讲义与习题全集 | https://gist.github.com/geminigooner/57e123257d49d3fc221fab2ca79af6ad |
| 7.7 | Stevens FE575 — Introduction to Econophysics | 经济物理学课程主页，教材为 Mantegna & Stanley，含课程资源 | https://fsc.stevens.edu/fe575-introduction-to-econophysics/ |
| 7.8 | QuantStart / QuantInsti 博客 | 量化交易入门文章、回测教程、职业路径（偏实务） | 搜索 QuantStart（quantstart.com）与 QuantInsti 博客 |
| 7.9 | Marcos López de Prado 博客与论文页 | 金融 ML 的实务文章：标签、回测、组合构建，配合 §1.11 / §1.12 阅读 | 搜索 “Marcos Lopez de Prado” 官网 / SSRN |
| 7.10 | AI4Finance Foundation | FinRL / FinGPT / FinRobot 的官方组织，含教程、论文与社区 | https://github.com/AI4Finance-Foundation |
| 7.11 | TradingAgents 官网 | TradingAgents 框架的介绍、文档与演示 | https://TradingAgents-AI.github.io |
| 7.12 | arXiv q-fin 分类 | 量化金融最新预印本，按子领域浏览（q-fin.TR 微观结构、q-fin.CP 计算金融、q-fin.ST 统计金融、q-fin.MF 数学金融、q-fin.PM 组合管理） | https://arxiv.org/list/q-fin/recent |

> 学习建议：MIT OCW 的课先看 15.401（语言）→ 18.642（数学工具）→ 15.450（进阶），每门课后做一个动手项目（例如：用 Qlib 复现一个因子、用 backtrader 跑一个策略并写出样本外检验），只看视频不写代码等于没学。

---

<a id="section-8"></a>
## 8. 期刊与会议（Journals & Conferences）

### 8.1 期刊

| 期刊 | 领域 / 定位 | 备注 |
|---|---|---|
| *Quantitative Finance*（Taylor & Francis） | 量化金融的主流期刊：定价、风险、微观结构、计量 | 投稿前先读最近两年的目录，确认方法论与数据标准。 |
| *Journal of Financial Economics* / *Journal of Finance* / *Review of Financial Studies* | 金融学顶刊（“三大顶刊”） | 因子、资产定价、公司金融的主战场；审稿周期长、标准极高。 |
| *Mathematical Finance*（Wiley） | 数学金融理论：随机分析、定价、优化 | 偏理论，适合数学背景强的投稿。 |
| *Finance and Stochastics*（Springer） | 随机金融、定价理论 | 同上，偏理论。 |
| *Physica A: Statistical Mechanics and its Applications*（Elsevier） | 经济物理学的主阵地：统计物理方法、ABM、网络、生成模型 | §3.4 / §3.6 的很多论文发在这里。适合物理背景的投稿。 |
| *Quantitative Finance and Economics* / *Journal of Economic Dynamics and Control* | 计量与动态经济模型 | ABM 与复杂系统经济学常投。 |
| *Journal of Financial Data Science* | 金融数据科学：ML、因子、组合 | López de Prado 相关工作常出现，偏实务与方法。 |
| *Chaos, Solitons & Fractals* | 非线性、复杂系统在金融中的应用 | 经济物理与复杂系统方向的常见投稿地。 |
| *International Journal of Forecasting* | 预测方法：波动率、收益率预测 | 做预测模型的人可关注。 |
| *Physical Review E*（APS） | 统计物理：含 Econophysics 栏目 | 物理背景的理论工作可投，见 §3.3.3。 |

### 8.2 会议

| 会议 | 定位 / 链接 | 备注 |
|---|---|---|
| ACM ICAIF — International Conference on AI in Finance | AI 金融的旗舰会议。2025 年第 6 届在新加坡（ICAIF '25），2026 年第 7 届在米兰。录用论文见 https://icaif25.org/accepted-papers/ | FinLLM、FinRL、生成式金融、强化学习的主战场。本文件 §3 的很多前沿都首发于此。 |
| NeurIPS / ICML / ICLR — AI for Finance / FinML Workshop | 顶会 workshop：机器学习在金融中的应用 | 适合投方法论文与负结果论文，录取率高于主会。 |
| Econophysics Colloquium / Asia-Pacific Econophysics Conference（APEC） | 经济物理学专门会议 | 物理背景的研究者交流的主场，规模小、讨论深。 |
| QuantCon / Quant Finance Conference（行业） | 行业量化会议 | 偏实务，适合了解业界在用什么方法。 |

> 投稿建议：经济物理方向先投 *Physica A* / *Quantitative Finance*，AI 金融方向先投 ICAIF / NeurIPS FinML Workshop，数学金融理论先投 *Mathematical Finance* / *Finance and Stochastics*。不要同时一稿多投。

---

<a id="section-9"></a>
## 9. 中文资源（Chinese-Language Resources）

| # | 名称 | 作者 / 年份 / 出版社 | 链接 | 为什么重要 |
|---|---|---|---|---|
| 9.1 | 《量化投资：策略与技术》 | 丁鹏；初版 2012-01，精装改版 2016-09；电子工业出版社 | https://e.dangdang.com/products/1901125239.html | 国内第一本系统讲量化投资策略的中文原创著作，60 多个案例覆盖选股、择时、股指/商品期货套利、统计套利、期权套利与算法交易，是中文量化入门的“大全式”起点。 |
| 9.2 | 《量化交易：如何建立自己的算法交易事业》*Quantitative Trading* | Ernest P. Chan（欧内斯特·陈），黄嵩 译；中文版 2014-01，东北财经大学出版社；英文原书 Wiley 2008 | 无免费链接 | 写给个人交易者的实操手册：从找策略、回测、资金与风险管理到搭建自动交易系统，步骤完整；是中文世界最常被推荐的“一人量化”入门书。 |
| 9.3 | 《打开量化投资的黑箱（原书第2版）》*Inside the Black Box* | Rishi K. Narang（里什·纳兰），上官丽英、王思洋、王锦炎 译；2016-05，机械工业出版社 | 无免费链接 | 几乎不用公式讲清 Alpha 模型、风控与执行成本，适合向非技术背景的投资者、从业者解释“量化到底在做什么”，也是评估量化基金的入门读物。 |
| 9.4 | 《Python金融大数据分析》*Python for Finance*（第2版） | Yves Hilpisch（伊夫·希尔皮斯科），姚军 译；中文第2版 2020；人民邮电出版社 | 无免费链接 | 中文世界最系统的 Python 金融编程书之一：NumPy/pandas、数据可视化、机器学习与蒙特卡洛期权定价一站式覆盖，是从“会 Python”到“会做金融计算”的桥梁。 |
| 9.5 | Tushare（Tushare Pro） | 2015 年前后创建的开源项目/数据服务；PyPI 包 `tushare` | https://tushare.pro | 国内 A 股量化研究最常用的数据接口之一：日行情、财务报表、指数成分等字段文档齐全，免费 120 积分档可取不复权日线；是 AKShare 之外最现实的中文数据选择。GitHub 约 15.4k stars（2026 年 9 月第三方记录，仅供参考）。 |
| 9.6 | 聚宽 JoinQuant | 北京小龙虾科技，2015 年创立 | https://www.joinquant.com/ | 国内最老牌的云端量化投研平台之一：数据、回测、模拟交易与社区打包在一起，Python 入门门槛最低，常被用作中文量化“第一站”。 |
| 9.7 | 米筐 RiceQuant | 深圳米筐科技 | https://www.ricequant.com/welcome/ | Python 味最正的中文平台之一，配套开源回测引擎 RQAlpha 可本地运行，数据包可下载到本地；适合有代码基础、想把研究握在自己手里的人。 |
| 9.8 | 掘金量化 MyQuant | 深圳天软科技 | https://www.myquant.cn/ | 老牌量化终端：支持 Python、C++、C#、MATLAB 等多语言，数据、回测、仿真到实盘通道齐全，是中文平台里最贴近实盘落地的一家。 |
| 9.9 | BigQuant（宽邦科技） | 成都宽邦科技，2016 年成立，2017 年 8 月开放注册 | https://bigquant.com/ | 以 AI/机器学习为卖点的中文量化平台：2000+ 因子库、可视化策略搭建与 AutoML，适合想用机器学习做因子挖掘、又不想从零搭 pipeline 的研究者。 |
| 9.10 | 优矿 Uqer | 通联数据旗下 | https://uqer.io | 背靠通联数据的研究平台，卖点是数据质量与因子分析工具（因子 IC、分层回测），Jupyter 研究环境；注重数据口径的研究型用户常首选它。 |
| 9.11 | 《经济物理学导论：金融中的相关性与复杂性》*An Introduction to Econophysics* | Rosario N. Mantegna、H. Eugene Stanley；中文版 2006，中国人民大学出版社 | https://book.douban.com/subject/1506355/ | 经济物理学（econophysics）的奠基性中文译本：用统计物理的随机动力学、标度与相关性概念讲金融时间序列，是本清单里最直接的“统计物理学进金融市场”入口。 |
| 9.12 | 《经济物理学——用物理学的方法或思想探讨一些经济或金融问题》 | 黄吉平；2013-09，高等教育出版社 | https://mall.hep.com.cn/goods-17636.html | 国内学者写的经济物理学中文教材：分“实证经济物理学”（截尾 Lévy、幂律、Hurst 指数等）与“实验经济物理学”（El Farol 酒吧问题、少数者博弈）两部分，可作课程教材。 |
| 9.13 | 《Python与量化投资：从基础到实战》 | 王小川 等主编；2018，电子工业出版社 | 无免费链接 | 零基础 Python + 量化策略双轨的中文实战书：前半讲 Python 与 pandas/NumPy/scikit-learn，后半在优矿平台上实现行业轮动、市场中性、多因子、CTA 等策略并开源代码。 |
| 9.14 | 微信公众号“量化投资与机器学习”（QIML） | 公众号 ID：`ZXL_LHTZ_JQXX` | 无免费链接（微信内搜索公众号 ID） | 中文量化圈最活跃的自媒体之一：覆盖量化投资、对冲基金、FinTech 与机器学习，常发论文深度解读（QIML Insight）与量化招聘信息，是跟踪中文量化前沿与求职动态的入口。 |

---

<a id="section-10"></a>
## 10. 面试求职（Interview & Career Prep）

| # | 名称 | 作者 / 年份 / 出版社 | 链接 | 为什么重要 |
|---|---|---|---|---|
| 10.1 | *Heard on the Street: Quantitative Questions from Wall Street Job Interviews* | Timothy Falcon Crack；第 26 版 2025-08-25（作者自营出版） | http://www.foundationsforscientificinvesting.com/books.htm | 量化面试题集的“祖师爷”：246 道取自真实面试的量化题 + 278 道非量化题，覆盖概率、逻辑、金融经济与衍生品，面试官多年重复使用同类题目，刷完等于摸过题库。 |
| 10.2 | *A Practical Guide to Quantitative Finance Interviews*（绿皮书 / "the Green Book"） | Xinfeng Zhou；初版 2008（Lulu），第 2 版 2020 | https://books.google.com/books?id=LoTgwAEACAAJ&newbks=0 | 公认的量化面试第一本书：200 多道真题，脑筋急转弯、概率、随机过程与金融各成体系，解法严谨且可复用；研究岗尤其要啃第 4–5 章。 |
| 10.3 | *A Primer for the Mathematics of Financial Engineering* | Dan Stefanica；初版 2008，第 2 版 2011，FE Press | https://mfe.baruch.cuny.edu/dan-stefanica/ | Baruch MFE 指定数学预备教材，覆盖期权定价与 Greeks 计算基础。 |
| 10.4 | *Quant Job Interview Questions and Answers* | Mark Joshi、Nick Denson、Andrew Downes；初版 2008，第 2 版 2013，Pilot Whale Press | https://www.google.fr/books/edition/_/y7qEOgAACAAJ?hl=en&sa=X&ved=2ahUKEwjMnb6ap5GYAxWdk2oFHYp8FAEQre8FegQIEBAC | 225+ 道真实面试题配详解，覆盖概率、期权定价与 C++。 |
| 10.5 | *Frequently Asked Questions in Quantitative Finance* | Paul Wilmott；初版 2006/2007，第 2 版 2009，Wiley | https://www.google.fr/books/edition/_/yP6wVJTAfMkC?hl=en&sa=X&ved=2ahUKEwien9j7k8OXAxWMKFkFHTrRDAEQ8fIDegQIDxAR | 问答体梳理量化金融核心概念，适合面试前快速查漏补缺。 |
| 10.6 | QuantNet | QuantNet 社区；MFE 排名每年更新 | https://quantnet.com/ | 最权威的 MFE 项目排名与申请论坛，含录取数据与面经。 |
| 10.7 | LeetCode | LeetCode；算法刷题平台 | https://leetcode.com/ | 量化研究员/开发岗在线笔试与算法面试的标准练兵场。 |
| 10.8 | HackerRank | HackerRank；编程测评平台 | https://www.hackerrank.com/ | 多数量化机构用其做在线编程筛选，含 Python/C++ 题库。 |
| 10.9 | QuantStart | Michael Halls-Moore 创办，2012 年；量化职业指南网站 | https://www.quantstart.com/ | 分岗位自学路线图（quant dev / quant analyst / trader）配代码教程。 |
| 10.10 | eFinancialCareers | eFinancialCareers；金融招聘平台 | https://www.efinancialcareers.com/ | 量化研究员/开发岗职位最集中的招聘站，可看薪资与岗位要求。 |
| 10.11 | *150 Most Frequently Asked Questions on Quant Interviews* | Dan Stefanica、Rados Radoicic、Tai-Ho Wang；初版 2013，第 3 版 2024，FE Press | https://www.google.co.in/books/edition/150_Most_Frequently_Asked_Questions_on_Q/sjHxngEACAAJ | Baruch 系面试题库，第 3 版新增统计与机器学习题。 |
| 10.12 | *The Complete Guide to Capital Markets for Quantitative Professionals* | Alex Kuznetsov；2006 年 11 月电子版 / 2007 年精装，McGraw-Hill | https://searchworks.stanford.edu/view/9640346 | 给理工背景转行者讲华尔街业务与岗位分工的入门书。 |
| 10.13 | *Challenging Brainteasers for Interviews* | Rados Radoicic、Ivan Matic、Dan Stefanica；2023，FE Press | https://baruch.cuny.edu/profiles/faculty/Rados-Radoicic | 专练脑筋急转弯题，补 Green Book 与 150 问之外的概率谜题。 |

> 注：Stefanica《Primer》在中文圈有时被称为“红宝书”，但本次检索未找到可靠来源佐证该绰号，故不采用；Joshi 的面试书实核书名为《Quant Job Interview Questions and Answers》，另有免费短文《On Becoming a Quant》（2007）。

---

<a id="section-11"></a>
## 11. 播客 / Newsletter / YouTube（Podcasts, Newsletters & YouTube）

| # | 名称 | 作者/主办方 / 年份 | 链接 | 为什么重要 |
|---|---|---|---|---|
| 11.1 | Chat With Traders（与交易员对话） | Aaron Fifield 创立（2015–2022），现任主持 Kevin Avery | https://chatwithtraders.com | 实盘交易员长访谈，谈风险与执行。 |
| 11.2 | Top Traders Unplugged（顶级交易员） | Niels Kaastrup-Larsen | https://toptradersunplugged.com | 趋势跟踪/CTA 基金经理访谈。 |
| 11.3 | The Meb Faber Show | Meb Faber，Cambria | https://themebfabershow.com | 价值与量化投资访谈。 |
| 11.4 | Odd Lots | Joe Weisenthal、Tracy Alloway，Bloomberg | https://podcasts.apple.com/us/podcast/odd-lots/id1056200096 | 宏观与市场机制热点解析。 |
| 11.5 | Flirting with Models（与模型调情） | Corey Hoffstein，Newfound，2018– | https://podcasts.apple.com/gb/podcast/flirting-with-models/id1402620531 | 量化策略设计者访谈。 |
| 11.6 | Invest Like the Best | Patrick O'Shaughnessy，Colossus，2016 | https://colossus.com/series/invest-like-the-best/ | 顶级投资者与创始人长访谈。 |
| 11.7 | The Derivative | Jeff Malec，RCM Alternatives，2021– | https://rcmalternatives.com/the-derivative-podcast/ | 另类投资与对冲基金策略访谈。 |
| 11.8 | The Diff | Byrne Hobart | https://thediff.co | 金融与科技拐点深度长文。 |
| 11.9 | Net Interest | Marc Rubinstein，2020– | https://netinterest.co | 银行、金融基础设施深度分析。 |
| 11.10 | Money Stuff | Matt Levine，Bloomberg | https://bloomberg.com/account/newsletters/money-stuff | 每日市场结构与交易法律解读。 |
| 11.11 | FT Alphaville | Financial Times，2006 | https://ft.com/alphaville | 免费市场评论与技术分析。 |
| 11.12 | Quantocracy | Quant Mashup 聚合 | https://quantocracy.com | 量化博客聚合，每日更新。 |
| 11.13 | The Overshoot | Matthew C. Klein | https://theovershoot.co | 全球资本流动与宏观图表分析。 |
| 11.14 | QuantPy | Jonathon Emerick，2017– | https://youtube.com/@QuantPy | Python 量化实操教程。 |
| 11.15 | Hudson & Thames | Hudson & Thames Quantitative Research | https://youtube.com/channel/UC8hI87gt0dmTAIEupEcsckA | 金融机器学习与回测讲座。 |
| 11.16 | Patrick Boyle | Patrick Boyle | https://youtube.com/@pboyle | 衍生品、市场与金融史讲解。 |
| 11.17 | The Plain Bagel | Richard Coffin，CFA，2017 | https://youtube.com/@ThePlainBagel | 证据型投资科普，无个股推荐。 |
| 11.18 | Ben Felix / Common Sense Investing | Ben Felix，PWL Capital，2017 | https://youtube.com/@BenFelixCSI | 因子与学术投资研究解读。 |
| 11.19 | sentdex | Harrison Kinsley，2012 | https://youtube.com/@sentdex | Python 金融与机器学习教程。 |
| 11.20 | QuantInsti | QuantInsti | https://youtube.com/@QuantInsti | 算法交易讲座与从业者访谈。 |

---

<a id="section-12"></a>
## 12. 比赛（Competitions）

| # | 名称 | 主办方 / 年份 | 链接 | 为什么重要 |
|---|---|---|---|---|
| 12.1 | Kaggle 竞赛平台 | Kaggle（Google） | https://kaggle.com/competitions | 金融竞赛总入口，含历史赛题与解法。 |
| 12.2 | Jane Street Market Prediction | Jane Street，2020，$100k 奖金 | https://kaggle.com/c/jane-street-market-prediction | 真实市场数据交易决策预测。 |
| 12.3 | Jane Street Real-Time Market Data Forecasting | Jane Street，2024，$120k 奖金 | https://kaggle.com/competitions/jane-street-real-time-market-data-forecasting | 生产系统实时数据预测，赛后实盘评分。 |
| 12.4 | Optiver Realized Volatility Prediction | Optiver，2021，$100k 奖金 | https://kaggle.com/c/optiver-realized-volatility-prediction | 10 分钟波动率预测，做市核心问题。 |
| 12.5 | Optiver — Trading at the Close | Optiver，2023，$100k 奖金 | https://kaggle.com/competitions/optiver-trading-at-the-close | 纳斯达克收盘拍卖价格预测。 |
| 12.6 | G-Research Crypto Forecasting | G-Research，2022，$125k 奖金 | https://kaggle.com/competitions/g-research-crypto-forecasting | 14 币种 15 分钟收益预测。 |
| 12.7 | Numerai Tournament | Numerai | https://numer.ai | 众包股票预测，可用 NMR 质押。 |
| 12.8 | Numerai Signals | Numerai | https://signals.numer.ai | 自带数据/信号参赛。（2027-01-01 起并入主赛。） |
| 12.9 | WorldQuant BRAIN / International Quant Championship | WorldQuant，2026 年第六届 | https://worldquantbrain.com/IQC | Alpha 挖掘全球赛，14 万+报名。 |
| 12.10 | QuantConnect Quant League | QuantConnect | https://quantconnect.com/league | 学生算法实盘赛，对接招聘。 |
| 12.11 | Rotman International Trading Competition（RITC） | 多伦多大学 Rotman，2027 年第 23 届 | https://rotman.utoronto.ca/faculty-and-research/education-labs/bmo-financial-group-finance-research-and-trading-lab/rotman-international-trading-competition/ | 40+ 高校实时模拟交易赛。 |
| 12.12 | IMC Prosperity | IMC，2023– | https://prosperity.imc.com | STEM 学生手动+算法模拟交易赛。 |
| 12.13 | DrivenData | DrivenData | https://drivendata.org/competitions | 通用 ML 竞赛平台，金融/反欺诈赛偶有。 |
| 12.14 | Quantopian Open【已停运】 | Quantopian，2020 年停运 | https://en.wikipedia.org/wiki/Quantopian | 众包 Alpha 先驱，社区平台 2020-11-14 关闭。 |

---

<a id="section-13"></a>
## 13. 高频交易专著（HFT Books）

| # | 书名 | 作者 | 年份 / 出版社 | 链接 | 为什么重要 |
|---|---|---|---|---|---|
| 13.1 | 《高频交易》*High-Frequency Trading*（第 2 版） | Irene Aldridge | 2013，Wiley | 无免费链接 | HFT 实务入门，策略、系统、评估全流程。 |
| 13.2 | 《市场流动性的金融数学》*The Financial Mathematics of Market Liquidity* | Olivier Guéant | 2016，Chapman & Hall/CRC | 无免费链接 | 做市与最优执行的数学专著：库存风险、报价优化、市场冲击建模，学术与实务之间的桥梁。 |
| 13.3 | 《算法交易》*Algorithmic Trading* | Ernest P. Chan | 2013，Wiley | 无免费链接 | 均值回归与动量策略的原理与检验。 |
| 13.4 | 《机器交易》*Machine Trading* | Ernest P. Chan | 2017，Wiley | 无免费链接 | 机器学习、因子与日内策略的进阶应用。 |
| 13.5 | 《高频交易的困境》*The Problem of HFT* | Haim Bodek | 2013，自出版 | 无免费链接 | 前高频交易员从内部揭露订单类型滥用与市场结构漏洞，理解 HFT 争议的原始材料。 |
| 13.6 | 《交易与交易所》*Trading and Exchanges* | Larry Harris | 2003，Oxford University Press | 无免费链接 | 市场微观结构经典教材，交易机制总览。 |
| 13.7 | 《算法与高频交易》*Algorithmic and High-Frequency Trading* | Álvaro Cartea、Sebastian Jaimungal、José Penalva | 2015，Cambridge University Press | 无免费链接 | 最优执行与做市的数学建模，硕博水平。 |
| 13.8 | 《实践中的市场微观结构》*Market Microstructure in Practice*（第 2 版） | Charles-Albert Lehalle、Sophie Laruelle 主编 | 2018，World Scientific | 无免费链接 | Reg NMS/MiFID 后市场碎片化与订单簿实证。 |
| 13.9 | 《算法交易与组合管理科学》*The Science of Algorithmic Trading and Portfolio Management* | Robert Kissell | 2013，Academic Press | 无免费链接 | 交易成本、市场冲击与算法评估的实务体系。 |
| 13.10 | 《闪电男孩》*Flash Boys* | Michael Lewis | 2014，W. W. Norton | 无免费链接 | HFT“抢跑”争议的纪实叙事，IEX 起源。 |
| 13.11 | 《暗池》*Dark Pools* | Scott Patterson | 2012，Crown | 无免费链接 | 暗池与机器交易崛起史，Flash Boys 前传。 |
| 13.12 | 《破解市场的人》*The Man Who Solved the Market* | Gregory Zuckerman | 2019，Portfolio | 无免费链接 | 西蒙斯与文艺复兴的量化革命传记。 |

> 注：Ernest Chan《Quantitative Trading》与 Narang《Inside the Black Box》已收录于 §9 中文版（9.2、9.3），本节不再重复。另：Narang 英文原书已有第 3 版，本表 §9.3 所列中文版译自第 2 版。

---

<a id="section-14"></a>
## 14. 风险管理（Risk Management）

| # | 书名 | 作者 | 年份 / 出版社 | 链接 | 为什么重要 |
|---|---|---|---|---|---|
| 14.1 | 《风险价值》*Value at Risk*（第 3 版） | Philippe Jorion | 2007，McGraw-Hill | 无免费链接 | VaR 行业标准教材，含巴塞尔与极值理论。 |
| 14.2 | 《随机漫步的傻瓜》*Fooled by Randomness* | Nassim Nicholas Taleb | 2001，Texere | 无免费链接 | 论运气与生存偏差，Incerto 系列开篇。 |
| 14.3 | 《黑天鹅》*The Black Swan* | Nassim Nicholas Taleb | 2007，Random House | 无免费链接 | 极端事件不可预测性及其事后合理化。 |
| 14.4 | 《反脆弱》*Antifragile* | Nassim Nicholas Taleb | 2012，Random House | 无免费链接 | 从波动中受益的设计原则，风险管理反面。 |
| 14.5 | 《定量风险管理》*Quantitative Risk Management*（第 2 版） | Alexander J. McNeil、Rüdiger Frey、Paul Embrechts | 2015，Princeton University Press | 无免费链接 | 市场、信用、操作风险的数学处理全集。 |
| 14.6 | 《与天为敌》*Against the Gods* | Peter L. Bernstein | 1996，Wiley | 无免费链接 | 风险思想史，从概率起源到现代金融。 |
| 14.7 | 《市场的（误）行为》*The (Mis)Behavior of Markets* | Benoit Mandelbrot、Richard L. Hudson | 2004，Basic Books | 无免费链接 | 分形视角批判正态假设，强调肥尾。 |
| 14.8 | 《风险管理与金融机构》*Risk Management and Financial Institutions*（第 5 版） | John C. Hull | 2018，Wiley | 无免费链接 | 金融机构风险与监管的完整教科书。 |
| 14.9 | 《天才的失败》*When Genius Failed* | Roger Lowenstein | 2000，Random House | 无免费链接 | LTCM 崩盘纪实，模型傲慢的警示案例。 |
| 14.10 | 《大空头》*The Big Short* | Michael Lewis | 2010，W. W. Norton | 无免费链接 | 次贷危机中做空者的叙事，理解系统性风险。 |
| 14.11 | 《预期收益》*Expected Returns* | Antti Ilmanen | 2011，Wiley | 无免费链接 | 跨资产风险溢价的实证综述，价值/动量/利差。 |
| 14.12 | 《适应性市场》*Adaptive Markets* | Andrew W. Lo | 2017，Princeton University Press | 无免费链接 | 以进化论调和有效市场与行为金融。 |
| 14.13 | 《我们自己设计的魔鬼》*A Demon of Our Own Design* | Richard Bookstaber | 2007，Wiley | 无免费链接 | 前摩根士丹利风险经理从内部讲模型风险与复杂系统如何放大危机，LTCM 与 2008 年的亲历视角。 |
| 14.14 | 《风险管理的失败》*The Failure of Risk Management* | Douglas W. Hubbard | 2009，Wiley | 无免费链接 | 批判 VaR 与传统风险度量的伪精确性，主张用校准概率与蒙特卡洛代替点估计。 |

---

<a id="section-15"></a>
## 15. 统计 / 时间序列基础（Statistics & Time-Series Foundations）

| # | 书名 | 作者 | 年份 / 出版社 | 链接 | 为什么重要 |
|---|---|---|---|---|---|
| 15.1 | 《金融时间序列分析》*Analysis of Financial Time Series*（第 3 版） | Ruey S. Tsay | 2010，Wiley | 无免费链接 | 金融计量入门首选，波动率与高频数据俱全。 |
| 15.2 | 《时间序列分析》*Time Series Analysis* | James D. Hamilton | 1994，Princeton University Press | 无免费链接 | VAR、单位根、GMM 的研究生级权威参考。 |
| 15.3 | 《时间序列与预测导论》*Introduction to Time Series and Forecasting*（第 3 版） | Peter J. Brockwell、Richard A. Davis | 2016，Springer | 无免费链接 | ARMA/状态空间的本科高年级友好教材。 |
| 15.4 | 《时间序列分析：预测与控制》*Time Series Analysis: Forecasting and Control*（第 5 版） | George E. P. Box、Gwilym M. Jenkins、Gregory C. Reinsel、Greta M. Ljung | 2015，Wiley | 无免费链接 | Box-Jenkins 方法的源头经典，ARIMA 奠基作。 |
| 15.5 | 《计量经济分析》*Econometric Analysis*（第 8 版） | William H. Greene | 2018，Pearson | 无免费链接 | 研究生计量大部头，面板与非线性覆盖广。 |
| 15.6 | 《计量经济学导论》*Introductory Econometrics: A Modern Approach*（第 7 版） | Jeffrey M. Wooldridge | 2019，Cengage | 无免费链接 | 本科计量最常用教材，政策评估导向。 |
| 15.7 | 《概率论初级教程》*A First Course in Probability*（第 10 版） | Sheldon M. Ross | 2019，Pearson | 无免费链接 | 概率入门经典，例题丰富，直觉清晰。 |
| 15.8 | 《概率论导论》*Introduction to Probability*（第 2 版） | Dimitri P. Bertsekas、John N. Tsitsiklis | 2008，Athena Scientific | 无免费全本，仅 MIT OCW 节选 | MIT 概率课教材，严谨且配大量习题解答。 |
| 15.9 | 《概率与统计》*Probability and Statistics*（第 4 版） | Morris H. DeGroot、Mark J. Schervish | 2011，Pearson | 无免费链接 | 古典与贝叶斯并重的概率统计通识教材。 |
| 15.10 | 《统计学习基础》*The Elements of Statistical Learning*（第 2 版） | Trevor Hastie、Robert Tibshirani、Jerome Friedman | 2009，Springer | https://hastie.su.domains/ElemStatLearn/ | 统计学习圣经，作者官网免费 PDF。 |
| 15.11 | 《统计学习导论》*An Introduction to Statistical Learning*（第 2 版） | Gareth James、Daniela Witten、Trevor Hastie、Robert Tibshirani | 2021，Springer | https://www.statlearning.com | ESL 的通俗版，R 实战，官网免费。 |
| 15.12 | 《预测：原理与实践》*Forecasting: Principles and Practice*（第 3 版） | Rob J. Hyndman、George Athanasopoulos | 2021，OTexts | https://otexts.com/fpp3/ | 免费在线预测教材，ETS/ARIMA 配 R 代码。 |
| 15.13 | 《概率模型导论》*Introduction to Probability Models*（第 12 版） | Sheldon M. Ross | 2019，Academic Press | 无免费链接 | 随机过程教材：马尔可夫链、排队论、布朗运动，金融工程随机建模的工具箱。 |
| 15.14 | 《时间序列分析及其应用》*Time Series Analysis and Its Applications*（第 4 版） | Robert H. Shumway、David S. Stoffer | 2017，Springer | http://www.stat.pitt.edu/stoffer/tsa4/ | R 驱动的时间序列教材，状态空间与频域方法讲得最友好的一本，作者站有免费 PDF。 |
| 15.15 | 《统计学全貌》*All of Statistics* | Larry Wasserman | 2004，Springer | 无免费链接 | 一学期讲完统计推断全貌：估计、检验、回归、bootstrap，ML 方向的统计速通手册。 |
| 15.16 | 《金融工程的统计与数据分析》*Statistics and Data Analysis for Financial Engineering*（第 2 版） | David Ruppert、David S. Matteson | 2015，Springer | 无免费链接 | 直接面向金融工程的统计教材：重尾、GARCH、Copula、因子模型，配 R 代码。 |

---

<a id="appendix"></a>
## 附录：快速检索清单（Cheat Sheet）

- **想找书**：先去 §1，再去 awesome-quant https://github.com/wilsonfreitas/awesome-quant
- **想找综述**：§2.1（ABM）、§2.2（财富分布）、§2.4（金融依赖）、§2.3（统计物理方法）
- **想找前沿**：§3.1（FinLLM）、§3.2（FinRL / Qlib）、§3.3（操纵检测）、§3.6（生成式金融）
- **想动手**：§4.2 freqtrade、§4.3 Qlib、§4.14 FinRL、§4.7 backtrader；数据用 §6.1 + §6.3
- **想投稿**：§8.1 按方向选刊，§8.2 ICAIF 是 AI 金融的首选会
- **想看中文资源**：§9（中文书、Tushare / 聚宽 / 米筐 / 掘金等平台）
- **想准备面试**：§10（Heard on the Street、绿皮书、QuantNet、LeetCode）
- **想听播客/看视频**：§11（Chat With Traders、The Diff、QuantPy、sentdex）
- **想打比赛**：§12（Kaggle、Numerai、WorldQuant BRAIN、IMC Prosperity）
- **想补高频**：§13（Aldridge、Bodek、Ernest Chan、Harris）
- **想补风控**：§14（Jorion、Taleb、McNeil、Bookstaber）
- **想补统计基础**：§15（Tsay、Hamilton、ESL / ISL 免费 PDF、Hyndman 免费在线教材）
- **arXiv 订阅**：在 https://arxiv.org/list/q-fin/recent 订阅 q-fin 新论文邮件，或在 arXiv 搜索 `econophysics` / `market microstructure` / `FinLLM`

---

*本文件仅供学习与研究使用，不构成投资建议。任何策略在实盘前都必须经过样本外检验、交易成本建模与风险控制；历史回测收益不代表未来收益。*
