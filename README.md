# awesome-quant-econophysics

The most comprehensive bilingual (EN/中文) resource list for quantitative finance & econophysics — textbooks, papers, code, data, career prep.

**[中文版 | Chinese version](README.zh-CN.md)**

[![GitHub stars](https://img.shields.io/github/stars/PhoenixYin13/awesome-quant-econophysics?style=social)](https://github.com/PhoenixYin13/awesome-quant-econophysics/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## About

This is a curated list of ~237 resources for quantitative finance and econophysics — foundational textbooks, seminal and frontier papers, open-source code, datasets, courses, journals, and career preparation. It is built for students, researchers, and practitioners who want to go from first principles to research and real trading systems. Three things make it different: every entry is bilingual (English original titles with Chinese annotations), it treats econophysics — statistical physics, agent-based models, and market microstructure — as a first-class citizen alongside mainstream quant finance, and it comes with three guided learning paths so you always know what to read next.

> Compiled: 2026-12-07 · Language: Chinese annotations + English original titles · Size: ~237 curated entries
>
> **Scope**: quantitative finance, econophysics, statistical physics of financial markets, market microstructure, agent-based models (ABM), financial complex networks, non-equilibrium and critical phenomena in markets, financial machine learning, high-frequency trading, risk modelling, derivatives pricing, Chinese-language resources, interview and career prep, podcasts and newsletters, quant competitions, risk management, and statistics / time-series foundations.

## How to Use

- **Complete beginner**: read §1 entries 1–5 first, then §2 entries 1–3, then run the code in §4–§5.
- **Research / writing a paper**: §2 + §3 are the main thread, §6 datasets are the ammunition, §8 is where to submit.
- **Hands-on trading / backtesting**: go straight to §4 + §5 + §6 — but **read the risk warnings first**: sky-high backtest returns are almost always overfitting, survivorship bias, or unrealistic transaction-cost assumptions. Any open-source strategy is only a starting point, never something to trade live as-is.
- **Filling in foundations systematically**: start with §15 (statistics / time series), then read §1; Chinese readers should start with §9, where the data and platforms live.
- **Job hunting / interviews**: §10 is the main thread, §11 podcasts are for the commute, and §12 competitions are the strongest evidence on a résumé.
- **About links**: every link in this file was verified by web search on 2026-12-07. Books with no free link are listed by title, author, and year only — no links are invented. GitHub star counts are approximate values at search time (early December 2026) and change over time; the repository page is authoritative.

## Learning Paths (3 Tracks)

1. **Econophysics track**: Mantegna & Stanley → Bouchaud & Potters → Lux & Marchesi / Samanidou et al. reviews → §3.1 / §3.2
2. **Quant practitioner track**: Hull / Shreve → Stefan Jansen, *Machine Learning for Trading* → Qlib / FinRL / backtrader → Fama-French + LOBSTER data
3. **AI finance track**: BloombergGPT / FinGPT → TradingAgents → FinRL → ICAIF papers

## Table of Contents

- [How to Use](#how-to-use)
- [Learning Paths (3 Tracks)](#learning-paths-3-tracks)
- [★ Top Picks](#-top-picks)
- [1. Foundational Textbooks & Books](#1-foundational-textbooks--books)
- [2. Key Reviews & Seminal Papers](#2-key-reviews--seminal-papers)
- [3. Frontier Topics 2023–2026](#3-frontier-topics-20232026)
- [4. GitHub Repositories](#4-github-repositories)
- [5. Open-Source Libraries & Tools](#5-open-source-libraries--tools)
- [6. Datasets](#6-datasets)
- [7. Courses, Lecture Notes & Blogs](#7-courses-lecture-notes--blogs)
- [8. Journals & Conferences](#8-journals--conferences)
- [9. Chinese-Language Resources](#9-chinese-language-resources)
- [10. Interview & Career Prep](#10-interview--career-prep)
- [11. Podcasts, Newsletters & YouTube](#11-podcasts-newsletters--youtube)
- [12. Competitions](#12-competitions)
- [13. High-Frequency Trading Books](#13-high-frequency-trading-books)
- [14. Risk Management](#14-risk-management)
- [15. Statistics & Time-Series Foundations](#15-statistics--time-series-foundations)
- [Appendix: Quick-Find Cheat Sheet](#appendix-quick-find-cheat-sheet)

---

## ★ Top Picks

> **Reading order: read Mantegna first, then Bouchaud, then López de Prado; run Qlib first, then FinRL, then TradingAgents. Once these 9 are done, the econophysics + quant + AI finance tracks all connect.**

### ★ Books — Read These 3 First

| Priority | Book | Why it is a top pick |
|---|---|---|
| ★★★ #1 | **Mantegna & Stanley, *An Introduction to Econophysics* (§1.1)** | The founding introduction to econophysics. Random walks, scaling laws, long-range correlations, Lévy distributions — the shortest route to understanding "how physics sees finance". Read this first. |
| ★★★ #2 | **Bouchaud & Potters, *Theory of Financial Risk and Derivative Pricing* (§1.2)** | A risk book for quants written by physicists. Fat tails, extreme-value statistics, random matrices, portfolio optimisation. Bouchaud is a co-founder of CFM, combining theory with practice. |
| ★★★ #3 | **López de Prado, *Advances in Financial Machine Learning* (§1.11)** | The watershed book for financial ML. Labelling methods (triple-barrier), backtest overfitting, and the right way to build portfolios. Every chapter corrects a common mistake; essential for AI finance. |

### ★ Papers — Read These 3 First

| Priority | Paper | Why it is a top pick |
|---|---|---|
| ★★★ #1 | **Samanidou et al. 2007, Agent-based Models of Financial Markets (§2.1)** | The benchmark ABM finance review. Lux-Marchesi, Cont-Bouchaud, and other models explained one by one. The first paper to read for ABM. |
| ★★★ #2 | **Lux & Marchesi 1999, *Nature* 397, 498–500 (§2.7)** | Fundamentalist + chartist interaction spontaneously generates volatility clustering and fat tails. One of the most cited papers in ABM finance. |
| ★★★ #3 | **TradingAgents: Multi-Agents LLM Financial Trading Framework (§3.1.3)** | Multi-agent LLM trading: fundamental / sentiment / technical analysts + bull-bear debate + risk control, AAAI 2025 oral. Code has 100k+ stars. Caution: watch for look-ahead bias and overfitting in backtests. |

### ★ GitHub / Code — Run These 3 First

| Priority | Repository | Why it is a top pick |
|---|---|---|
| ★★★ #1 | **microsoft/qlib (§4.3)** | Microsoft's AI quant investment platform, covering the full pipeline from data processing and factor library to model training and backtest execution. The first-choice framework for factor mining / model research. |
| ★★★ #2 | **AI4Finance-Foundation/FinRL (§4.14)** | The de facto standard library for deep reinforcement learning trading (DQN / DDPG / PPO / SAC). Work through its tutorials before talking about DRL trading. |
| ★★★ #3 | **TauricResearch/TradingAgents (§4.1)** | The hottest FinLLM multi-agent framework right now, the most popular finance project on GitHub in 2026. One run shows you how LLM trading works. |

> For everything else, browse by need: for microstructure read §1.3 Bouchaud, *Trades, Quotes and Prices*; for manipulation detection read §2.6 / §3.3; for wealth distributions read §2.2 Greenberg & Gao 2023.

---

## 1. Foundational Textbooks & Books

| # | Book | Author | Year / Publisher | Why it matters |
|---|---|---|---|---|
| 1.1 | *An Introduction to Econophysics: Correlations and Complexity in Finance* (《经济物理学导论》) | Rosario N. Mantegna, H. Eugene Stanley | 1999/2000, Cambridge University Press | The founding introduction to econophysics. Random walks, scaling laws, long-range correlations, Lévy distributions — the shortest route to understanding "how physics sees finance". Read this first. Free frontmatter PDF: https://assets.cambridge.org/97805216/20086/frontmatter/9780521620086_frontmatter.pdf |
| 1.2 | *Theory of Financial Risk and Derivative Pricing: From Statistical Physics to Risk Management* (《金融风险理论与衍生品定价》) | Jean-Philippe Bouchaud, Marc Potters | 2003 (2nd ed.), Cambridge University Press | A risk book for quants written by physicists. Fat tails, extreme-value statistics, random matrices, portfolio optimisation, and the physics view of option pricing. Bouchaud is a co-founder of CFM, combining theory with practice. |
| 1.3 | *Trades, Quotes and Prices: Financial Markets Under the Microscope* (《交易、报价与价格》) | Jean-Philippe Bouchaud, Julius Bonart, Jonathan Donier, Martin Gould | 2018, Cambridge University Press | The bible-level textbook on market microstructure. Limit order books, price impact, order flow, market making — all from real data. Essential for high-frequency trading / microstructure. |
| 1.4 | *A First Course in Random Matrix Theory: For Physicists, Engineers and Data Scientists* (《随机矩阵理论第一课》) | Marc Potters, Jean-Philippe Bouchaud | 2020, Cambridge University Press | The core tool for covariance-matrix cleaning, portfolio risk, and denoising. The key to understanding "why sample covariance cannot be trusted". |
| 1.5 | *Options, Futures, and Other Derivatives* (《期权、期货及其他衍生产品》) | John C. Hull | 11th ed. 2022, Pearson | The industry-standard textbook on derivatives pricing. Black-Scholes, Greeks, volatility smile, credit derivatives — start here before talking about pricing. |
| 1.6 | *Stochastic Calculus for Finance I & II* (《金融随机分析 I、II》) | Steven Shreve | 2004, Springer | The mathematical foundation of mathematical finance. From binomial models to continuous time, measure change, and stochastic differential equations — one of the clearest textbooks available. |
| 1.7 | *The Concepts and Practice of Mathematical Finance* (《数学金融的概念与实践》) | Mark S. Joshi | 2008 (2nd ed.), Cambridge University Press | Mathematical finance from a trader's perspective, emphasising intuition and numerical implementation — for readers who do not want theorems only. |
| 1.8 | *Paul Wilmott on Quantitative Finance* (3 vols.) | Paul Wilmott | 2006 (2nd ed.), Wiley | An encyclopaedia of quant practice. PDEs, Monte Carlo, exotic options, volatility modelling, with an engineering slant. |
| 1.9 | *Active Portfolio Management* (《积极投资组合管理》) | Richard C. Grinold, Ronald N. Kahn | 1999 (2nd ed.), McGraw-Hill | The classic framework for factor investing, information ratio, and alpha decomposition. Essential for multi-factor / portfolio construction work. |
| 1.10 | *Quantitative Equity Portfolio Management* | Edward E. Qian, Ronald H. Hua, Eric H. Sorensen | 2007, Chapman & Hall/CRC | Cross-sectional factor models, portfolio optimisation, and risk models — a quant stock-selection textbook leaning toward live trading. |
| 1.11 | *Advances in Financial Machine Learning* (《金融机器学习进阶》) | Marcos López de Prado | 2018, Wiley | The watershed book for financial ML. Labelling methods (triple-barrier), sample weights, backtest overfitting, and the right way to build portfolios. Every chapter corrects a common mistake. |
| 1.12 | *Machine Learning for Asset Managers* | Marcos López de Prado | 2020, Cambridge University Press | The companion to the previous book: covariance denoising, hierarchical clustering portfolios (HRP), factor de-biasing, and other practical methods. |
| 1.13 | *Machine Learning for Trading* (3rd ed.) | Stefan Jansen | 2023, Packt | A hands-on book covering the full pipeline from data acquisition to live execution, with all code open-sourced (see §4). The 3rd edition covers LLMs and reinforcement learning. |
| 1.14 | *The Econometrics of Financial Markets* (《金融市场计量经济学》) | John Y. Campbell, Andrew W. Lo, A. Craig MacKinlay | 1997, Princeton University Press | The academic foundation of empirical asset pricing. Return predictability, event studies, and the standard way to test CAPM / multi-factor models. |
| 1.15 | *Empirical Asset Pricing: The Cross Section of Stock Returns* | Turan G. Bali, Robert F. Engle, Scott Murray | 2016, Wiley | A systematic survey of cross-sectional returns, anomalies, and the "factor zoo" — for anyone doing factor research. |
| 1.16 | *Market Microstructure Theory* | Maureen O'Hara | 1995, Wiley-Blackwell | The economics foundation of microstructure: information asymmetry, bid-ask spreads, price discovery. Read it before Bouchaud to understand the "why". |
| 1.17 | *Algorithmic Trading and DMA* (《算法交易与直接市场接入》) | Barry Johnson | 2010, 4Myeloma Press | The practical handbook for algorithmic execution, order types, transaction cost analysis (TCA), and VWAP/TWAP. Essential for execution algorithms. |
| 1.18 | *Evidence-Based Technical Analysis* | David Aronson | 2006, Wiley | Uses statistical testing to demystify technical analysis: which signals actually work and which are just data mining. A good book for building anti-overfitting instincts. |

> Further reading: for a statistical physics foundation, see H. Eugene Stanley, *Introduction to Phase Transitions and Critical Phenomena* (1971, Oxford); for a complex networks foundation, see Mark Newman, *Networks* (2018, Oxford, 2nd ed.) and Albert-László Barabási, *Network Science* (2016, Cambridge — a free version is on the author's homepage).

---

## 2. Key Reviews & Seminal Papers

| # | Title | Author / Year | Venue / Link | Key points |
|---|---|---|---|---|
| 2.1 | Agent-based Models of Financial Markets | Samanidou, Zschischang, Stauffer & Lux, 2007 | *Rep. Prog. Phys.* 70, 409–450 · https://arxiv.org/pdf/physics/0701140 | The benchmark ABM finance review. Kim-Markowitz, Levy-Levy-Solomon, Cont-Bouchaud, Lux-Marchesi, and other models explained one by one. The first paper to read for ABM. |
| 2.2 | Twenty-five years of random asset exchange modeling | Max Greenberg & H. Oliver Gao, 2023 | https://arxiv.org/abs/2309.12418 | A 25-year panoramic review of random asset exchange models of wealth / income distributions. Covers the three founding models — Dragulescu-Yakovenko, Chakraborti-Chakrabarti, and Bouchaud-Mézard — in depth. For anyone working on wealth inequality and econophysics. |
| 2.3 | Short Research Review: Applications of Statistical Physics Investigating Financial and Other Social Systems | Gontis, Kononovičius & Ruseckas, 2024 | https://arxiv.org/pdf/2403.10899 | A summary of the Vilnius group's 2008–2022 work: stochastic modelling, ABM, and micro–macro synthesis, showing the full methodological chain of statistical physics. |
| 2.4 | A Look at Financial Dependencies by Means of Econophysics and Financial Economics | Raddant & Di Matteo, 2023 | https://arxiv.org/abs/2302.08208 | A review of financial dependency structures: how the econophysics line (complex networks) and the financial economics line (copula / factor models) converge. Essential for correlation networks and systemic risk. |
| 2.5 | An Empirical Analysis on Financial Markets: Insights from the Application of Statistical Physics | Haochen Li, Yi Cao, Maria Polukarov & Carmine Ventre, 2023–2024 | https://arxiv.org/abs/2308.14235 | Uses statistical physics models for volatility forecasting and order-book analysis (Level 3 data), showing how physics models translate into testable predictions. |
| 2.6 | Detecting Financial Market Manipulation with Statistical Physics Tools | Haochen Li, Maria Polukarova & Carmine Ventre, 2023 | https://arxiv.org/abs/2308.08683 | Treats order-book dynamics as particle motion, defines a "momentum" measure, and detects spoofing / layering, finding widespread manipulation in the LUNA flash crash. A model example of statistical physics tools + market manipulation detection. |
| 2.7 | Scaling and criticality in a stochastic multi-agent model of a financial market | Thomas Lux & Michele Marchesi, 1999 | *Nature* 397, 498–500 | The original Lux-Marchesi paper: interaction between fundamentalist and chartist traders spontaneously generates volatility clustering and fat tails. One of the most cited papers in ABM finance. |
| 2.8 | The variation of certain speculative prices (the founding work on fat-tailed returns) | Benoit Mandelbrot, 1963 | *J. Business* 36, 394–419 | The first systematic argument that price changes follow heavy-tailed distributions and variance may be infinite, shaking the Gaussian assumption. The prehistory of econophysics. |
| 2.9 | The behavior of stock-market prices (random walks and market efficiency) | Eugene F. Fama, 1965 | *J. Business* 38, 34–105 | The statistical properties of return series and empirical tests of the random-walk hypothesis. The control group for all subsequent work. |
| 2.10 | A theory of power-law distributions in financial market fluctuations | Xavier Gabaix, Parameswaran Gopikrishnan, Vasiliki Plerou & H. Eugene Stanley, 2003 | *Nature* 423, 267–270 | A theoretical explanation of the power-law exponents (~3) of returns and trading volume, connecting microscopic trader behaviour with macroscopic statistical laws. |
| 2.11 | Statistical properties of the volatility of price fluctuations | Yanhui Liu et al., 1999 | *Phys. Rev. E* 60, 1390 | The empirical foundation for the long-range correlations and multifractal properties of volatility. |
| 2.12 | Common risk factors in the returns on stocks and bonds | Eugene F. Fama & Kenneth R. French, 1993 | *J. Financ. Econ.* 33, 3–56 | The original three-factor model paper. The starting point of factor investing and the reference frame for all factor research. Data: see §6.1. |
| 2.13 | Luck versus skill in the cross-section of mutual fund returns | Eugene F. Fama & Kenneth R. French, 2010 | *J. Finance* 65, 1915–1947 | Uses bootstrap to separate fund managers' luck from skill — a model of empirical methodology. |
| 2.14 | Trades, quotes and prices — order flow and price impact (review) | Jean-Philippe Bouchaud et al., 2009–2018 | See the monograph in §1.3; also Bouchaud, Farmer & Lillo, *Handbook of Financial Markets* (2009), Ch. 2 | Long memory of order flow and the concavity / nonlinearity of price impact — the cornerstone of microstructure theory. |
| 2.15 | Financial networks (review of financial networks) | Tiziana Di Matteo, Tomaso Aste, et al. | See §2.4; also related reviews in *Quantitative Finance* | Correlation networks, minimum spanning trees, and network measures of systemic risk — for anyone working on network finance. |
| 2.16 | The physics of econophysics | Yougui Wang, Jinshan Wu & Zengru Di, 2024 | https://arxiv.org/pdf/cond-mat/0401025 | Explains "what role physics actually plays in econophysics" through three empirical examples — for readers thinking about where the field stands. Note: the arXiv version cond-mat/0401025 is an early lecture draft; check the latest version when citing. |
| 2.17 | Lattice φ⁴ field theory as a multi-agent system of financial markets | Dimitrios Bachtis, 2024 | https://arxiv.org/abs/2411.15813 | A new attempt: using continuous field theory (φ⁴ lattice field theory + frustrated dynamics) as a multi-agent market model, reproducing fat tails and volatility clustering. Novel idea, but the sampler is contested — read critically. |
| 2.18 | Herd behaviour, bubbles and crashes (information cascades and herding) | Rama Cont & Jean-Philippe Bouchaud, 2000 | *Macroecon. Dyn.* 4, 170–196 | The original Cont-Bouchaud paper: heterogeneous agents + random interaction generate fat tails and crashes — another main line of ABM finance. |

> Note: links for the classic papers 2.8–2.15 were not individually verified in this round of searching, so only journal / year are given, without links. Search by title + author on Google Scholar / arXiv / the journal's website to find them.

---

## 3. Frontier Topics 2023–2026

### 3.1 Financial Large Language Models (FinLLM) & Agent Trading

| # | Paper | Year / Link | Key points |
|---|---|---|---|
| 3.1.1 | BloombergGPT: A Large Language Model for Finance — Wu et al. | 2023 · https://arxiv.org/abs/2303.17564 | The first 50B finance-specific LLM, trained on 363B tokens of financial text. Proved the value of domain pre-training — and exposed the ceiling imposed by closed data. |
| 3.1.2 | FinGPT: Open-Source Financial Large Language Models — Yang et al. | 2023 · https://arxiv.org/abs/2306.06031 | The benchmark open-source FinLLM: data-centric approach + lightweight LoRA fine-tuning, code at https://github.com/AI4Finance-Foundation/FinGPT . The starting point for democratising financial LLMs. |
| 3.1.3 | TradingAgents: Multi-Agents LLM Financial Trading Framework — Xiao et al. | 2024–2025 · https://arxiv.org/abs/2412.20138 | A multi-agent LLM trading framework: fundamental / sentiment / technical analysts + bull-bear debate + risk-control team, AAAI 2025 oral. Code at https://github.com/TauricResearch/TradingAgents , 100k+ stars by early 2026. Caution: backtest returns need watching for look-ahead bias and overfitting. |
| 3.1.4 | Evaluation and Benchmarking Suite for Financial LLMs and Agents | 2025–2026 · https://arxiv.org/abs/2602.19073 | FinLLM evaluation and governance: FinBen / MultiFinBen, FinLLM leaderboards, and the AgentOps framework, summarised in three stages — 2023 exploration → 2024 readiness → 2025 governance. Read this first for FinLLM evaluation. |

### 3.2 Deep Reinforcement Learning Trading (FinRL) & AI Investment Platforms

| # | Paper / Resource | Year / Link | Key points |
|---|---|---|---|
| 3.2.1 | FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance — Liu et al. | 2020, continuously updated · code https://github.com/AI4Finance-Foundation/FinRL | The de facto standard library for DRL trading (DQN / DDPG / PPO / SAC / A2C / TD3), NeurIPS 2020 paper + continuously updated tutorials. Work through its tutorials before talking about DRL trading. |
| 3.2.2 | Qlib: An AI-oriented Quantitative Investment Platform — Yang et al., Microsoft Research | 2020, continuously updated · code https://github.com/microsoft/qlib | A full-pipeline AI quant platform, from data processing and factor library to model training and backtest execution. The first-choice framework for factor mining / model research. |
| 3.2.3 | FinRL Contest @ ICAIF 2024 / 2025 and RLMF (Reinforcement Learning from Market Feedback) | 2024–2025 · see §8 ICAIF | Market-feedback reinforcement learning: market returns themselves are the reward signal, with no reliance on human labels — the most noteworthy FinRL direction of 2024–2026. |

### 3.3 Statistical Physics Methods for Detecting Market Manipulation & Flash Crashes

| # | Paper | Year / Link | Key points |
|---|---|---|---|
| 3.3.1 | Detecting Financial Market Manipulation with Statistical Physics Tools | 2023 · https://arxiv.org/abs/2308.08683 | See §2.6. An order-book "momentum" measure detects spoofing / layering. |
| 3.3.2 | An Empirical Analysis on Financial Markets (statistical-physics volatility forecasting) | 2023–2024 · https://arxiv.org/abs/2308.14235 | See §2.5. Level 3 order-book data + physics models to forecast volatility and returns. |
| 3.3.3 | Finite-size effects, heavy tails, and transient impact in absorbing margin-liquidation cascades | 2026 · *Phys. Rev. E* | Margin-liquidation cascades: finite-size effects, heavy tails, and transient price impact. The frontier of liquidation, deleveraging, and flash-crash mechanisms. |

### 3.4 Wealth Distributions, Random Asset Exchange & Inequality

| # | Paper | Year / Link | Key points |
|---|---|---|---|
| 3.4.1 | Twenty-five years of random asset exchange modeling | 2023 · https://arxiv.org/abs/2309.12418 | See §2.2. The panoramic view of ABM wealth distributions. |
| 3.4.2 | Emergence of speculation in a hierarchical agent-based model — Meine & Vvedensky | 2023 · *Physica A* 620, 128619 | Lux-Marchesi + hierarchical interaction: once hierarchical intensity passes a threshold, speculative bubbles and crashes appear. For anyone working on "hierarchy / social-media-driven bubbles". |

### 3.5 Financial Networks, Dependency Structures & Systemic Risk

| # | Paper | Year / Link | Key points |
|---|---|---|---|
| 3.5.1 | A Look at Financial Dependencies by Means of Econophysics and Financial Economics | 2023 · https://arxiv.org/abs/2302.08208 | See §2.4. |
| 3.5.2 | How news affect the trading behavior of different categories of investors | Lillo, Miccichè, Tumminello et al., 2012–2015 | *Quantitative Finance* 15(2), 213–229. How news affects the trading behaviour of different investor categories — empirical evidence on investor heterogeneity. |

### 3.6 Generative Models & Synthetic Financial Data

| # | Paper | Year / Link | Key points |
|---|---|---|---|
| 3.6.1 | MacroVAE: Counterfactual Financial Scenario Generation via Macroeconomic Conditioning — Kubiak et al. | 2025 · ICAIF '25 | A variational autoencoder + macroeconomic conditioning generates counterfactual return sequences for scenario analysis and stress testing. |
| 3.6.2 | Generative Adversarial Networks applied to synthetic financial scenarios — Rizzato et al. | 2023 · *Physica A* 623, 128899 | GANs generate synthetic financial scenarios that preserve correlation structure, for backtesting and risk simulation. Caution: the statistical fidelity of generated data needs rigorous testing. |

> Reading advice for frontier topics: do not chase hype alone. Backtest results for FinLLM / TradingAgents commonly suffer from look-ahead bias and overfitting — when reading a paper, look at its data splits, transaction costs, and out-of-sample tests before looking at the return numbers.

---

## 4. GitHub Repositories

> Star counts are approximate values at search time (early December 2026), sourced from Quant Arena / search results; the repository page's live number is authoritative. Only projects whose owner and repository name were verified in this round of searching are included.

| # | Repository | Stars (approx.) | Description | Link |
|---|---|---|---|---|
| 4.1 | TauricResearch / TradingAgents | ~125k | Multi-agent LLM trading framework, see §3.1.3. The hottest finance project on GitHub in 2026. | https://github.com/TauricResearch/TradingAgents |
| 4.2 | freqtrade / freqtrade | ~57k | Free open-source crypto trading bot: backtesting, paper trading, live trading, and FreqAI machine learning. The first choice for crypto quant. | https://github.com/freqtrade/freqtrade |
| 4.3 | microsoft / qlib | ~51k | Microsoft's AI quant investment platform, see §3.2.2. | https://github.com/microsoft/qlib |
| 4.4 | ccxt / ccxt | ~45k | A unified API library for crypto exchanges, covering market data and trading interfaces for 100+ exchanges. Connect here first for crypto data. | https://github.com/ccxt/ccxt |
| 4.5 | wilsonfreitas / awesome-quant | ~31k | A master directory of quant finance resources: 500+ curated libraries, packages, and resources, organised by language and use. The master map for §5 of this file. | https://github.com/wilsonfreitas/awesome-quant |
| 4.6 | nautechsystems / nautilus_trader | ~32k | A high-performance event-driven backtesting and live-trading platform (Rust core + Python), supporting tick-level replay. Worth considering for high-frequency / serious backtesting. | https://github.com/nautechsystems/nautilus_trader |
| 4.7 | mementum / backtrader | ~24k | The classic Python backtesting library, event-driven with thorough documentation. Note: last commit 2024-08 — in stable maintenance rather than active development; good for learning. | https://github.com/mementum/backtrader |
| 4.8 | QuantConnect / Lean | ~23k | QuantConnect's open-source algorithmic trading engine (C# / Python), supporting multi-asset, multi-market backtesting and live trading. | https://github.com/QuantConnect/Lean |
| 4.9 | stefan-jansen / machine-learning-for-trading | ~22k | Companion code for *Machine Learning for Trading*, 3rd ed.: the complete pipeline from data acquisition to live execution. | https://github.com/stefan-jansen/machine-learning-for-trading |
| 4.10 | AI4Finance-Foundation / FinGPT | ~22k | Open-source financial large language model, see §3.1.2. | https://github.com/AI4Finance-Foundation/FinGPT |
| 4.11 | quantopian / zipline | ~20k | Quantopian's Python algorithmic trading library (no longer maintained; community fork: zipline-reloaded). High learning value; for production use the fork. | https://github.com/quantopian/zipline |
| 4.12 | stefan-jansen / zipline-reloaded | — | The community-maintained fork of zipline, integrated with pyfolio and alphalens — the version actually usable today. | https://github.com/stefan-jansen/zipline-reloaded |
| 4.13 | hummingbot / hummingbot | ~21k | An open-source market-making and arbitrage bot framework, cross-exchange, supporting high-frequency market-making strategies. | https://github.com/hummingbot/hummingbot |
| 4.14 | AI4Finance-Foundation / FinRL | ~17k | Financial deep reinforcement learning library, see §3.2.1. | https://github.com/AI4Finance-Foundation/FinRL |
| 4.15 | virattt / ai-hedge-fund | ~64k (2026 search value; varies considerably across different leaderboards) | An LLM multi-agent simulated hedge fund (LangGraph), with analyst / quant / sentiment agents collaborating. Research in nature — not for live trading. | https://github.com/virattt/ai-hedge-fund |
| 4.16 | openbb-finance / OpenBB | ~76k | An open data platform for analysts, quant researchers, and AI agents, with a unified interface for market data, financial statements, and macro data. | https://github.com/OpenBB-finance/OpenBB |
| 4.17 | polakowo / vectorbt | ~7k | A vectorised backtesting engine (NumPy / Numba), good for fast parameter sweeps and large-scale strategy research. | https://github.com/polakowo/vectorbt |
| 4.18 | lballabio / quantlib | ~7k | QuantLib (C++, with Python bindings), the industry-standard library for derivatives pricing, see §5.1. | https://github.com/lballabio/quantlib |
| 4.19 | robertmartin8 / PyPortfolioOpt | ~6k | Portfolio optimisation (mean-variance, Black-Litterman, risk parity, efficient frontier), built on cvxpy. | https://github.com/robertmartin8/PyPortfolioOpt |
| 4.20 | ranaroussi / yfinance | ~22k | A Yahoo Finance data-download library — a few lines of code pull market data into pandas. Note: Yahoo data has terms-of-use restrictions and is not suitable for commercial use. | https://github.com/ranaroussi/yfinance |

> More repositories: Quant Arena's weekly-updated leaderboard of open-source finance projects — https://quantarenas.com/github/ ; AI Quant Nav's backtest-framework category — https://aiquantnav.com/en/category/backtest

---

## 5. Open-Source Libraries & Tools

### 5.1 Pricing & Risk

| Library | Language | Use | Link |
|---|---|---|---|
| QuantLib | C++ / Python | Derivatives pricing, risk management, interest-rate models — the industry standard | https://www.quantlib.org |
| PyQL | Python | Python bindings for QuantLib | https://github.com/enthought/pyql |
| QuantLib.jl | Julia | A pure-Julia implementation of QuantLib | See the awesome-quant list: https://github.com/wilsonfreitas/awesome-quant |
| numpy-financial | Python | Financial functions (NPV, IRR, PMT, etc.), part of the NumPy ecosystem | https://github.com/numpy/numpy-financial |
| pyfolio | Python | Portfolio and risk analysis, backtest tearsheets | https://github.com/quantopian/pyfolio |
| empyrical | Python | Risk and performance statistics (Sharpe, max drawdown, alpha/beta, etc.) | https://github.com/quantopian/empyrical |
| Riskfolio-Lib | Python | Portfolio optimisation and risk analysis (modern portfolio theory, HRP, CVaR, etc.) | https://github.com/dcajasn/Riskfolio-Lib |
| skfolio | Python | scikit-learn-based portfolio optimisation and risk modelling, production-grade | See the §4 leaderboards; the repository is named skfolio (search GitHub for skfolio) |

### 5.2 Backtesting & Trading

| Library | Language | Use | Link |
|---|---|---|---|
| backtrader | Python | Event-driven backtesting + live trading, with the most complete documentation for beginners | https://github.com/mementum/backtrader |
| zipline-reloaded | Python | The community-maintained version of Quantopian's zipline | https://github.com/stefan-jansen/zipline-reloaded |
| vectorbt | Python | Vectorised backtesting, fast parameter sweeps | https://github.com/polakowo/vectorbt |
| freqtrade | Python | Crypto trading bot + FreqAI | https://github.com/freqtrade/freqtrade |
| Qlib | Python | Full-pipeline AI quant platform | https://github.com/microsoft/qlib |
| FinRL | Python | Deep reinforcement learning trading | https://github.com/AI4Finance-Foundation/FinRL |
| NautilusTrader | Rust / Python | High-performance tick-level backtesting and live trading | https://github.com/nautechsystems/nautilus_trader |
| vnpy / VeighNa | Python | China's most popular open-source quant trading framework, supporting A-shares / futures / options | https://github.com/vnpy/vnpy |
| QUANTAXIS | Python | A-share / futures / options data, backtesting, paper trading, and a localised solution | See the §4 leaderboards; repository: https://github.com/yutiansut/QUANTAXIS |
| Lean (QuantConnect) | C# / Python | Multi-asset backtesting engine | https://github.com/QuantConnect/Lean |

### 5.3 Data & Factors

| Library | Language | Use | Link |
|---|---|---|---|
| yfinance | Python | Yahoo Finance market-data downloads | https://github.com/ranaroussi/yfinance |
| AKShare | Python | China market data (A-shares, futures, funds, macro) | See awesome-quant; repository: https://github.com/akfamily/akshare |
| ccxt | Python / JS | Unified API for crypto exchanges | https://github.com/ccxt/ccxt |
| pandas-datareader | Python | Adapters for FRED, Stooq, Fama-French, and other data sources | https://github.com/pydata/pandas-datareader |
| alphalens | Python | Factor research: factor returns, IC, grouped backtests (used with zipline) | https://github.com/quantopian/alphalens |
| quantstats | Python | Backtest reports: return curves, statistics, and charts in one click | https://github.com/ranaroussi/quantstats |

> Tip: when choosing a tool, check three things first — the date of the latest commit, whether it has documentation, and whether it has tests. A high star count does not mean it is production-ready; backtrader and zipline are the proof.

---

## 6. Datasets

| # | Dataset | Content / Coverage | Access / Link | Licence & notes |
|---|---|---|---|---|
| 6.1 | Kenneth R. French Data Library (Fama-French factor library) | US / international factors (market, size, value, profitability, investment, momentum), industry portfolios, breakpoints, monthly data from 1926 | https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html | Free, no registration. The gold standard for academic asset pricing, ZIP/CSV downloads. Note: history is recalculated after CRSP revisions — archive the version you use for reproducibility. |
| 6.2 | FRED (Federal Reserve Economic Data) | US macroeconomic data: interest rates, GDP, inflation, employment, etc., hundreds of thousands of series | https://fred.stlouisfed.org | Free; API requires a registered key. The first choice for macro factors and scenario analysis. |
| 6.3 | LOBSTER — Limit Order Book System | Reconstructed NASDAQ limit order book data, nanosecond-level order events, from 2010-04-27 to the present | https://lobsterdata.com ; academic version: https://lobster.wiwi.hu-berlin.de ; samples: https://lobster.wiwi.hu-berlin.de/sampledata | Free for academics (university email registration); commercial use is paid. The de facto standard for microstructure / high-frequency research. Note: an academic subscription costs about £4,897/year (2026 search value) — check first whether your university already subscribes. |
| 6.4 | Global Markets OHLCV (Kaggle) | ~12k stocks / indices / rates / futures / crypto / FX, daily, weekly, monthly, and quarterly OHLCV, from Yahoo Finance, updated daily | https://www.kaggle.com/datasets/benjaminpo/finance-dataset | CC0. A good starting point for quick cross-sectional / factor research; Yahoo data has terms-of-use restrictions and is not suitable for commercial use. |
| 6.5 | S&P 500 & NASDAQ 100 Daily OHLCV (Kaggle) | S&P 500, NASDAQ 100, SPY, QQQ daily OHLCV, updated daily | https://www.kaggle.com/datasets/guillemservera/sp500-nasdaq-spy-qqq-ohlcv-data | Free. A lightweight starting point for index research. |
| 6.6 | NQ Futures 1-min Bar 2022–2025 (Kaggle) | E-mini NASDAQ 100 futures 1-minute OHLCV, ~1.05M rows, Dec 2022–Dec 2025 | https://www.kaggle.com/datasets/tgtanalytics/nq-futures-1min-bar-2022-2025 | Free, for research and education. Watch out for futures rollover and slippage. |
| 6.7 | USA 514 Stocks Prices NASDAQ NYSE (Kaggle + GitHub) | 514 US stocks, multi-timeframe OHLCV, ~11 GB | https://www.kaggle.com/datasets/olegshpagin/usa-stocks-prices-ohlcv | Free. Suitable for machine learning / neural network training. |
| 6.8 | WRDS — Wharton Research Data Services (CRSP / Compustat / TAQ / OptionMetrics) | US stock prices (CRSP), company financials (Compustat), tick-by-tick trades (TAQ), options (OptionMetrics) — the gold standard for academic empirical work | https://wrds-www.wharton.upenn.edu/ | Institutional subscription, university account required. The vast majority of published finance papers use WRDS data. |
| 6.9 | AQR Data Library | AQR factor and alternative risk premia datasets | https://www.aqr.com/Insights/Datasets | Free download (some files have licence restrictions — check before use). |
| 6.10 | SEC EDGAR | US listed-company filings (10-K / 10-Q / 8-K) and prospectuses, full text | https://www.sec.gov/edgar | Free and public. The raw corpus for FinLLM / financial-statement NLP, and the data source for benchmarks such as FinanceBench. |
| 6.11 | Hugging Face finance datasets | Daily / minute stock bars, financial-statement text, financial NLP datasets (e.g. paperswithbacktest / mito0o852, etc.) | https://huggingface.co/datasets (search stocks / finance / OHLCV) | Licences vary by dataset — check the README and licence before use. Note: some datasets have no explicit licence and cannot be used commercially as-is. |
| 6.12 | NASDAQ TotalView-ITCH (raw order flow) | Raw NASDAQ order messages (binary): every order submission, cancellation, and execution | https://www.nasdaq.com/solutions/nordic-historical-data (historical data product page) | Commercial subscription, not free. The upstream data source for LOBSTER; unless you need the raw messages, LOBSTER is enough. |
| 6.13 | AllRatesToday Central Bank Exchange Rates | Official reference exchange rates from 141 central banks (Fed H.10, ECB, BoE, PBoC, RBI, BCB PTAX, etc.), each with the bank's own rate date; history back to 1999, longer for some banks (SNB from 1914) | https://allratestoday.com/central-bank-rates-api/ | Commercial API, key required. Latest rates are on the free plan (non-commercial use); history and CSV downloads are paid. Useful for FX panels that need official fixings, including managed and thinly traded currencies. Note: these are reference rates, not tradable quotes. |

> Data-quality reminder: free OHLCV (Yahoo / Kaggle) often contains adjustment errors, outliers, and missing values — clean and cross-validate before doing research. For factor research, prefer the French library and WRDS; for microstructure, prefer LOBSTER.

---

## 7. Courses, Lecture Notes & Blogs

| # | Resource | Content | Link |
|---|---|---|---|
| 7.1 | MIT 18.642 — Topics in Mathematics with Applications in Finance (Fall 2024) | Linear algebra, probability, stochastic processes, regression, time series, and volatility modelling applied to quant finance, 22 lectures, with videos, lecture notes, problem sets, and an investment game | https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/ |
| 7.2 | MIT 15.401 — Finance Theory I (Andrew Lo) | Introduction to finance theory: present value, fixed income, equities, forwards / futures, options, risk and return, CAPM / APT, market efficiency, 20 lecture videos + problem sets and exam answers | Search MIT OCW for "15.401 Finance Theory I" |
| 7.3 | MIT 15.450 — Analytics of Finance | Financial econometrics, statistical inference, time series, stochastic analysis, Monte Carlo, dynamic optimisation, derivatives, portfolios, and risk management — an advanced graduate course | Search MIT OCW for "15.450 Analytics of Finance" |
| 7.4 | MIT 15.433 — Investments | Investments: portfolios, asset pricing, fixed income, derivatives | Search MIT OCW for "15.433 Investments" |
| 7.5 | The Free Quant Syllabus (QuantFrame) | A systematic learning path across five free MIT + Stanford courses (15.401 → 18.642 → EE364A → CS229 → 15.450), with a hands-on project after each course | https://www.quantframe.io/article/free-quant-syllabus |
| 7.6 | Free Quantitative Finance Learning Resources (GitHub Gist) | A free quant learning roadmap: courses, lecture notes, and problem sets covering finance foundations, mathematics, statistics, programming, and quant research | https://gist.github.com/geminigooner/57e123257d49d3fc221fab2ca79af6ad |
| 7.7 | Stevens FE575 — Introduction to Econophysics | An econophysics course homepage, using Mantegna & Stanley as the textbook, with course resources | https://fsc.stevens.edu/fe575-introduction-to-econophysics/ |
| 7.8 | QuantStart / QuantInsti blog | Introductory quant trading articles, backtesting tutorials, and career paths (practice-oriented) | Search for QuantStart (quantstart.com) and the QuantInsti blog |
| 7.9 | Marcos López de Prado's blog and paper page | Practical financial-ML articles on labelling, backtesting, and portfolio construction — read alongside §1.11 / §1.12 | Search for the "Marcos Lopez de Prado" official site / SSRN |
| 7.10 | AI4Finance Foundation | The official organisation behind FinRL / FinGPT / FinRobot, with tutorials, papers, and a community | https://github.com/AI4Finance-Foundation |
| 7.11 | TradingAgents website | Introduction, documentation, and demos for the TradingAgents framework | https://TradingAgents-AI.github.io |
| 7.12 | arXiv q-fin category | The latest quant finance preprints, browsable by subfield (q-fin.TR microstructure, q-fin.CP computational finance, q-fin.ST statistical finance, q-fin.MF mathematical finance, q-fin.PM portfolio management) | https://arxiv.org/list/q-fin/recent |

> Study advice: for the MIT OCW courses, watch 15.401 first (the language) → 18.642 (the mathematical tools) → 15.450 (advanced). After each course, build a hands-on project (e.g. reproduce a factor with Qlib, or run a strategy in backtrader with an out-of-sample test). Watching videos without writing code is the same as not learning.

---

## 8. Journals & Conferences

### 8.1 Journals

| Journal | Field / Positioning | Notes |
|---|---|---|
| *Quantitative Finance* (Taylor & Francis) | The mainstream quant finance journal: pricing, risk, microstructure, econometrics | Before submitting, read the last two years' contents to confirm the methodology and data standards. |
| *Journal of Financial Economics* / *Journal of Finance* / *Review of Financial Studies* | The top three finance journals ("the big three") | The main arena for factors, asset pricing, and corporate finance; long review cycles and extremely high standards. |
| *Mathematical Finance* (Wiley) | Mathematical finance theory: stochastic analysis, pricing, optimisation | Theory-oriented; suited to submissions with a strong mathematics background. |
| *Finance and Stochastics* (Springer) | Stochastic finance, pricing theory | As above, theory-oriented. |
| *Physica A: Statistical Mechanics and its Applications* (Elsevier) | The home base of econophysics: statistical physics methods, ABM, networks, generative models | Many papers in §3.4 / §3.6 were published here. A good target for physics-background submissions. |
| *Quantitative Finance and Economics* / *Journal of Economic Dynamics and Control* | Econometrics and dynamic economic models | ABM and complex-systems economics are often submitted here. |
| *Journal of Financial Data Science* | Financial data science: ML, factors, portfolios | Work related to López de Prado often appears here; practice- and methods-oriented. |
| *Chaos, Solitons & Fractals* | Nonlinear and complex systems applied to finance | A common venue for econophysics and complex-systems work. |
| *International Journal of Forecasting* | Forecasting methods: volatility and return prediction | Worth following for anyone building prediction models. |
| *Physical Review E* (APS) | Statistical physics, including an econophysics section | Theoretical work with a physics background can be submitted here; see §3.3.3. |

### 8.2 Conferences

| Conference | Positioning / Link | Notes |
|---|---|---|
| ACM ICAIF — International Conference on AI in Finance | The flagship AI-finance conference. The 6th edition (ICAIF '25) was in Singapore, the 7th (2026) in Milan. Accepted papers: https://icaif25.org/accepted-papers/ | The main arena for FinLLM, FinRL, generative finance, and reinforcement learning. Many of the frontier items in §3 of this file debuted here. |
| NeurIPS / ICML / ICLR — AI for Finance / FinML Workshop | Top-conference workshops on machine learning in finance | Suitable for methods papers and negative-result papers, with higher acceptance rates than the main conferences. |
| Econophysics Colloquium / Asia-Pacific Econophysics Conference (APEC) | Dedicated econophysics conferences | The home turf for physics-background researchers — small scale, deep discussion. |
| QuantCon / Quant Finance Conference (industry) | Industry quant conferences | Practice-oriented; good for seeing what methods the industry actually uses. |

> Submission advice: for econophysics, submit first to *Physica A* / *Quantitative Finance*; for AI finance, first to ICAIF / NeurIPS FinML Workshop; for mathematical finance theory, first to *Mathematical Finance* / *Finance and Stochastics*. Never submit the same paper to multiple venues simultaneously.

---

## 9. Chinese-Language Resources

| # | Name | Author / Year / Publisher | Link | Why it matters |
|---|---|---|---|---|
| 9.1 | 《量化投资：策略与技术》(*Quantitative Investing: Strategies and Techniques*) | Ding Peng; first edition 2012-01, hardcover revised edition 2016-09; Publishing House of Electronics Industry | https://e.dangdang.com/products/1901125239.html | The first systematic Chinese original book on quant investing strategies, with 60+ cases covering stock selection, market timing, index / commodity futures arbitrage, statistical arbitrage, options arbitrage, and algorithmic trading — the "encyclopaedic" starting point for quant in Chinese. |
| 9.2 | 《量化交易：如何建立自己的算法交易事业》(*Quantitative Trading*) | Ernest P. Chan, translated by Huang Song; Chinese edition 2014-01, Dongbei University of Finance and Economics Press; English original, Wiley 2008 | No free link | A hands-on manual for individual traders: finding strategies, backtesting, money and risk management, and building an automated trading system, step by step. The most commonly recommended "one-person quant" starter book in the Chinese-speaking world. |
| 9.3 | 《打开量化投资的黑箱（原书第2版）》(*Inside the Black Box*) | Rishi K. Narang, translated by Shangguan Liying, Wang Siyang, and Wang Jinyan; 2016-05, China Machine Press | No free link | Explains alpha models, risk control, and execution costs with almost no formulas — for explaining "what quant actually does" to non-technical investors and practitioners, and a starter read for evaluating quant funds. |
| 9.4 | 《Python金融大数据分析》(*Python for Finance*, 2nd ed.) | Yves Hilpisch, translated by Yao Jun; Chinese 2nd ed. 2020; Posts & Telecom Press | No free link | One of the most systematic Chinese books on Python for finance: NumPy/pandas, data visualisation, machine learning, and Monte Carlo option pricing in one place — the bridge from "knowing Python" to "doing financial computation". |
| 9.5 | Tushare (Tushare Pro) | An open-source project / data service created around 2015; PyPI package `tushare` | https://tushare.pro | One of the most used data interfaces for A-share quant research in China: daily quotes, financial statements, index constituents, and well-documented fields. The free 120-point tier covers unadjusted daily bars. The most realistic Chinese data choice alongside AKShare. GitHub ~15.4k stars (September 2026 third-party record, for reference only). |
| 9.6 | JoinQuant (聚宽) | Beijing Xiaolongxia Technology, founded 2015 | https://www.joinquant.com/ | One of China's oldest cloud quant research platforms: data, backtesting, paper trading, and community bundled together, with the lowest Python entry barrier. Often used as the "first stop" for quant in Chinese. |
| 9.7 | RiceQuant (米筐) | Shenzhen RiceQuant Technology | https://www.ricequant.com/welcome/ | One of the most Python-native Chinese platforms, with the open-source backtesting engine RQAlpha that runs locally and downloadable data packages — for readers with a coding background who want to keep their research in their own hands. |
| 9.8 | MyQuant (掘金量化) | Shenzhen Tianruan Technology | https://www.myquant.cn/ | A veteran quant terminal supporting Python, C++, C#, MATLAB, and more, with data, backtesting, simulation, and live-trading channels — the Chinese platform closest to live-trading deployment. |
| 9.9 | BigQuant (宽邦科技) | Chengdu Kuangbang Technology, founded 2016, open registration August 2017 | https://bigquant.com/ | A Chinese quant platform selling AI / machine learning: a 2000+ factor library, visual strategy building, and AutoML — for researchers who want to use ML for factor mining without building a pipeline from scratch. |
| 9.10 | Uqer (优矿) | Under Tonglian Data | https://uqer.io | A research platform backed by Tonglian Data, selling data quality and factor-analysis tools (factor IC, layered backtests) in a Jupyter research environment — often the first choice for research-oriented users who care about data definitions. |
| 9.11 | 《经济物理学导论：金融中的相关性与复杂性》(*An Introduction to Econophysics*) | Rosario N. Mantegna, H. Eugene Stanley; Chinese edition 2006, China Renmin University Press | https://book.douban.com/subject/1506355/ | The foundational Chinese translation of econophysics: it explains financial time series with statistical-physics concepts of stochastic dynamics, scaling, and correlations — the most direct "statistical physics enters financial markets" entry point in this list. |
| 9.12 | 《经济物理学——用物理学的方法或思想探讨一些经济或金融问题》(*Econophysics*) | Huang Jiping; 2013-09, Higher Education Press | https://mall.hep.com.cn/goods-17636.html | A Chinese econophysics textbook by a domestic scholar, split into "empirical econophysics" (truncated Lévy, power laws, Hurst exponent, etc.) and "experimental econophysics" (El Farol bar problem, minority games) — usable as a course textbook. |
| 9.13 | 《Python与量化投资：从基础到实战》(*Python and Quantitative Investing: From Basics to Practice*) | Wang Xiaochuan et al., eds.; 2018, Publishing House of Electronics Industry | No free link | A dual-track Chinese hands-on book for zero-background Python + quant strategies: the first half covers Python with pandas/NumPy/scikit-learn, the second implements industry rotation, market-neutral, multi-factor, and CTA strategies on the Uqer platform with open-source code. |
| 9.14 | WeChat public account "量化投资与机器学习" (QIML) | Public account ID: `ZXL_LHTZ_JQXX` | No free link (search the account ID inside WeChat) | One of the most active Chinese quant self-media accounts, covering quant investing, hedge funds, FinTech, and machine learning, with regular in-depth paper explainers (QIML Insight) and quant job postings — an entry point for tracking the Chinese quant frontier and job market. |

---

## 10. Interview & Career Prep

| # | Name | Author / Year / Publisher | Link | Why it matters |
|---|---|---|---|---|
| 10.1 | *Heard on the Street: Quantitative Questions from Wall Street Job Interviews* | Timothy Falcon Crack; 26th ed. 2025-08-25 (self-published by the author) | http://www.foundationsforscientificinvesting.com/books.htm | The "founding father" of quant interview question books: 246 real-interview quant questions + 278 non-quant questions, covering probability, logic, financial economics, and derivatives. Interviewers reuse the same kinds of questions year after year, so working through it is like having seen the question bank. |
| 10.2 | *A Practical Guide to Quantitative Finance Interviews* (the Green Book / "绿皮书") | Xinfeng Zhou; first edition 2008 (Lulu), 2nd ed. 2020 | https://books.google.com/books?id=LoTgwAEACAAJ&newbks=0 | The recognised #1 quant interview book: 200+ real questions, with brainteasers, probability, stochastic processes, and finance each forming a system, and rigorous, reusable solutions. Research roles should especially work through chapters 4–5. |
| 10.3 | *A Primer for the Mathematics of Financial Engineering* | Dan Stefanica; first edition 2008, 2nd ed. 2011, FE Press | https://mfe.baruch.cuny.edu/dan-stefanica/ | The designated mathematics prep textbook for Baruch MFE, covering option pricing and Greeks computation foundations. |
| 10.4 | *Quant Job Interview Questions and Answers* | Mark Joshi, Nick Denson, Andrew Downes; first edition 2008, 2nd ed. 2013, Pilot Whale Press | https://www.google.fr/books/edition/_/y7qEOgAACAAJ?hl=en&sa=X&ved=2ahUKEwjMnb6ap5GYAxWdk2oFHYp8FAEQre8FegQIEBAC | 225+ real interview questions with detailed solutions, covering probability, option pricing, and C++. |
| 10.5 | *Frequently Asked Questions in Quantitative Finance* | Paul Wilmott; first edition 2006/2007, 2nd ed. 2009, Wiley | https://www.google.fr/books/edition/_/yP6wVJTAfMkC?hl=en&sa=X&ved=2ahUKEwien9j7k8OXAxWMKFkFHTrRDAEQ8fIDegQIDxAR | A Q&A tour of the core concepts of quantitative finance — good for rapid gap-checking before interviews. |
| 10.6 | QuantNet | QuantNet community; MFE rankings updated annually | https://quantnet.com/ | The most authoritative MFE programme rankings and application forum, with admissions data and interview write-ups. |
| 10.7 | LeetCode | LeetCode; algorithm practice platform | https://leetcode.com/ | The standard training ground for the online coding tests and algorithm interviews of quant researcher / developer roles. |
| 10.8 | HackerRank | HackerRank; programming assessment platform | https://www.hackerrank.com/ | Many quant firms use it for online programming screening, with Python/C++ question banks. |
| 10.9 | QuantStart | Founded by Michael Halls-Moore, 2012; quant career guide website | https://www.quantstart.com/ | Self-study roadmaps by role (quant dev / quant analyst / trader) with code tutorials. |
| 10.10 | eFinancialCareers | eFinancialCareers; finance recruitment platform | https://www.efinancialcareers.com/ | The job board with the densest concentration of quant researcher / developer roles, with salary and job-requirement information. |
| 10.11 | *150 Most Frequently Asked Questions on Quant Interviews* | Dan Stefanica, Rados Radoicic, Tai-Ho Wang; first edition 2013, 3rd ed. 2024, FE Press | https://www.google.co.in/books/edition/150_Most_Frequently_Asked_Questions_on_Q/sjHxngEACAAJ | The Baruch-series interview question bank; the 3rd edition adds statistics and machine learning questions. |
| 10.12 | *The Complete Guide to Capital Markets for Quantitative Professionals* | Alex Kuznetsov; electronic edition November 2006 / hardcover 2007, McGraw-Hill | https://searchworks.stanford.edu/view/9640346 | An introductory book on Wall Street business lines and role divisions for readers switching in from a STEM background. |
| 10.13 | *Challenging Brainteasers for Interviews* | Rados Radoicic, Ivan Matic, Dan Stefanica; 2023, FE Press | https://baruch.cuny.edu/profiles/faculty/Rados-Radoicic | Dedicated brainteaser practice, filling the probability-puzzle gap beyond the Green Book and the 150 questions. |

> Note: Stefanica's *Primer* is sometimes called the "红宝书" (Red Book) in Chinese circles, but this round of searching found no reliable source confirming that nickname, so it is not used here. Joshi's interview book was verified to be titled *Quant Job Interview Questions and Answers*; there is also a free short essay, *On Becoming a Quant* (2007).

---

## 11. Podcasts, Newsletters & YouTube

| # | Name | Author / Host / Year | Link | Why it matters |
|---|---|---|---|---|
| 11.1 | Chat With Traders | Founded by Aaron Fifield (2015–2022), current host Kevin Avery | https://chatwithtraders.com | Long interviews with live traders, on risk and execution. |
| 11.2 | Top Traders Unplugged | Niels Kaastrup-Larsen | https://toptradersunplugged.com | Interviews with trend-following / CTA fund managers. |
| 11.3 | The Meb Faber Show | Meb Faber, Cambria | https://themebfabershow.com | Value and quant investing interviews. |
| 11.4 | Odd Lots | Joe Weisenthal, Tracy Alloway, Bloomberg | https://podcasts.apple.com/us/podcast/odd-lots/id1056200096 | Hot takes on macro and market mechanics. |
| 11.5 | Flirting with Models | Corey Hoffstein, Newfound, 2018– | https://podcasts.apple.com/gb/podcast/flirting-with-models/id1402620531 | Interviews with quant strategy designers. |
| 11.6 | Invest Like the Best | Patrick O'Shaughnessy, Colossus, 2016 | https://colossus.com/series/invest-like-the-best/ | Long interviews with top investors and founders. |
| 11.7 | The Derivative | Jeff Malec, RCM Alternatives, 2021– | https://rcmalternatives.com/the-derivative-podcast/ | Alternative investments and hedge-fund strategy interviews. |
| 11.8 | The Diff | Byrne Hobart | https://thediff.co | In-depth long-form writing on finance and technology inflection points. |
| 11.9 | Net Interest | Marc Rubinstein, 2020– | https://netinterest.co | Deep analysis of banks and financial infrastructure. |
| 11.10 | Money Stuff | Matt Levine, Bloomberg | https://bloomberg.com/account/newsletters/money-stuff | Daily takes on market structure and the law of trading. |
| 11.11 | FT Alphaville | Financial Times, 2006 | https://ft.com/alphaville | Free market commentary and technical analysis. |
| 11.12 | Quantocracy | Quant Mashup aggregation | https://quantocracy.com | A quant-blog aggregator, updated daily. |
| 11.13 | The Overshoot | Matthew C. Klein | https://theovershoot.co | Global capital flows and macro chart analysis. |
| 11.14 | QuantPy | Jonathon Emerick, 2017– | https://youtube.com/@QuantPy | Hands-on Python quant tutorials. |
| 11.15 | Hudson & Thames | Hudson & Thames Quantitative Research | https://youtube.com/channel/UC8hI87gt0dmTAIEupEcsckA | Lectures on financial machine learning and backtesting. |
| 11.16 | Patrick Boyle | Patrick Boyle | https://youtube.com/@pboyle | Derivatives, markets, and financial history explained. |
| 11.17 | The Plain Bagel | Richard Coffin, CFA, 2017 | https://youtube.com/@ThePlainBagel | Evidence-based investing explainers, no individual stock recommendations. |
| 11.18 | Ben Felix / Common Sense Investing | Ben Felix, PWL Capital, 2017 | https://youtube.com/@BenFelixCSI | Factor and academic investing research explained. |
| 11.19 | sentdex | Harrison Kinsley, 2012 | https://youtube.com/@sentdex | Python finance and machine learning tutorials. |
| 11.20 | QuantInsti | QuantInsti | https://youtube.com/@QuantInsti | Algorithmic trading lectures and practitioner interviews. |

---

## 12. Competitions

| # | Name | Organiser / Year | Link | Why it matters |
|---|---|---|---|---|
| 12.1 | Kaggle competitions | Kaggle (Google) | https://kaggle.com/competitions | The master entry point for finance competitions, with historical problems and solutions. |
| 12.2 | Jane Street Market Prediction | Jane Street, 2020, $100k prize | https://kaggle.com/c/jane-street-market-prediction | Predicting trading decisions on real market data. |
| 12.3 | Jane Street Real-Time Market Data Forecasting | Jane Street, 2024, $120k prize | https://kaggle.com/competitions/jane-street-real-time-market-data-forecasting | Forecasting on production-system real-time data, scored live after the competition. |
| 12.4 | Optiver Realized Volatility Prediction | Optiver, 2021, $100k prize | https://kaggle.com/c/optiver-realized-volatility-prediction | 10-minute realised volatility prediction — a core market-making problem. |
| 12.5 | Optiver — Trading at the Close | Optiver, 2023, $100k prize | https://kaggle.com/competitions/optiver-trading-at-the-close | Predicting NASDAQ closing-auction prices. |
| 12.6 | G-Research Crypto Forecasting | G-Research, 2022, $125k prize | https://kaggle.com/competitions/g-research-crypto-forecasting | 15-minute return forecasting across 14 cryptocurrencies. |
| 12.7 | Numerai Tournament | Numerai | https://numer.ai | Crowdsourced stock prediction, with NMR staking. |
| 12.8 | Numerai Signals | Numerai | https://signals.numer.ai | Compete with your own data / signals. (Merged into the main tournament from 2027-01-01.) |
| 12.9 | WorldQuant BRAIN / International Quant Championship | WorldQuant, 6th edition in 2026 | https://worldquantbrain.com/IQC | A global alpha-mining competition, 140k+ registrants. |
| 12.10 | QuantConnect Quant League | QuantConnect | https://quantconnect.com/league | A student algorithmic live-trading competition, connected to recruiting. |
| 12.11 | Rotman International Trading Competition (RITC) | University of Toronto Rotman, 23rd edition in 2027 | https://rotman.utoronto.ca/faculty-and-research/education-labs/bmo-financial-group-finance-research-and-trading-lab/rotman-international-trading-competition/ | A real-time simulated trading competition with 40+ universities. |
| 12.12 | IMC Prosperity | IMC, 2023– | https://prosperity.imc.com | A simulated trading competition for STEM students, manual + algorithmic. |
| 12.13 | DrivenData | DrivenData | https://drivendata.org/competitions | A general ML competition platform; finance / anti-fraud competitions appear occasionally. |
| 12.14 | Quantopian Open | Quantopian, shut down in 2020 | https://en.wikipedia.org/wiki/Quantopian | The crowdsourced-alpha pioneer; the community platform closed on 2020-11-14. |

---

## 13. High-Frequency Trading Books

| # | Book | Author | Year / Publisher | Link | Why it matters |
|---|---|---|---|---|---|
| 13.1 | *High-Frequency Trading* (《高频交易》, 2nd ed.) | Irene Aldridge | 2013, Wiley | No free link | An HFT practice primer covering strategies, systems, and evaluation end to end. |
| 13.2 | *The Financial Mathematics of Market Liquidity* (《市场流动性的金融数学》) | Olivier Guéant | 2016, Chapman & Hall/CRC | No free link | The mathematical monograph on market making and optimal execution: inventory risk, quote optimisation, and market-impact modelling — a bridge between academia and practice. |
| 13.3 | *Algorithmic Trading* (《算法交易》) | Ernest P. Chan | 2013, Wiley | No free link | The principles and testing of mean-reversion and momentum strategies. |
| 13.4 | *Machine Trading* (《机器交易》) | Ernest P. Chan | 2017, Wiley | No free link | Advanced applications of machine learning, factors, and intraday strategies. |
| 13.5 | *The Problem of HFT* (《高频交易的困境》) | Haim Bodek | 2013, self-published | No free link | A former high-frequency trader exposing order-type abuse and market-structure loopholes from the inside — primary material for understanding the HFT controversy. |
| 13.6 | *Trading and Exchanges* (《交易与交易所》) | Larry Harris | 2003, Oxford University Press | No free link | The classic market-microstructure textbook, a survey of trading mechanisms. |
| 13.7 | *Algorithmic and High-Frequency Trading* (《算法与高频交易》) | Álvaro Cartea, Sebastian Jaimungal, José Penalva | 2015, Cambridge University Press | No free link | Mathematical modelling of optimal execution and market making, at master's / PhD level. |
| 13.8 | *Market Microstructure in Practice* (《实践中的市场微观结构》, 2nd ed.) | Charles-Albert Lehalle, Sophie Laruelle, eds. | 2018, World Scientific | No free link | Market fragmentation and order-book empirics after Reg NMS / MiFID. |
| 13.9 | *The Science of Algorithmic Trading and Portfolio Management* (《算法交易与组合管理科学》) | Robert Kissell | 2013, Academic Press | No free link | A practical system for trading costs, market impact, and algorithm evaluation. |
| 13.10 | *Flash Boys* (《闪电男孩》) | Michael Lewis | 2014, W. W. Norton | No free link | The documentary narrative of the HFT "front-running" controversy and the origins of IEX. |
| 13.11 | *Dark Pools* (《暗池》) | Scott Patterson | 2012, Crown | No free link | The history of dark pools and the rise of machine trading — the prequel to *Flash Boys*. |
| 13.12 | *The Man Who Solved the Market* (《破解市场的人》) | Gregory Zuckerman | 2019, Portfolio | No free link | The biography of Jim Simons and Renaissance Technologies' quant revolution. |

> Note: Ernest Chan's *Quantitative Trading* and Narang's *Inside the Black Box* are already listed in their Chinese editions in §9 (9.2, 9.3) and are not repeated here. Also: Narang's English original now has a 3rd edition, while the Chinese edition listed in §9.3 was translated from the 2nd edition.

---

## 14. Risk Management

| # | Book | Author | Year / Publisher | Link | Why it matters |
|---|---|---|---|---|---|
| 14.1 | *Value at Risk* (《风险价值》, 3rd ed.) | Philippe Jorion | 2007, McGraw-Hill | No free link | The industry-standard VaR textbook, including Basel and extreme-value theory. |
| 14.2 | *Fooled by Randomness* (《随机漫步的傻瓜》) | Nassim Nicholas Taleb | 2001, Texere | No free link | On luck and survivorship bias; the opening volume of the Incerto series. |
| 14.3 | *The Black Swan* (《黑天鹅》) | Nassim Nicholas Taleb | 2007, Random House | No free link | The unpredictability of extreme events and their after-the-fact rationalisation. |
| 14.4 | *Antifragile* (《反脆弱》) | Nassim Nicholas Taleb | 2012, Random House | No free link | Design principles for benefiting from volatility — the other side of risk management. |
| 14.5 | *Quantitative Risk Management* (《定量风险管理》, 2nd ed.) | Alexander J. McNeil, Rüdiger Frey, Paul Embrechts | 2015, Princeton University Press | No free link | The complete mathematical treatment of market, credit, and operational risk. |
| 14.6 | *Against the Gods* (《与天为敌》) | Peter L. Bernstein | 1996, Wiley | No free link | A history of risk thinking, from the origins of probability to modern finance. |
| 14.7 | *The (Mis)Behavior of Markets* (《市场的（误）行为》) | Benoit Mandelbrot, Richard L. Hudson | 2004, Basic Books | No free link | A fractal critique of the normality assumption, emphasising fat tails. |
| 14.8 | *Risk Management and Financial Institutions* (《风险管理与金融机构》, 5th ed.) | John C. Hull | 2018, Wiley | No free link | The complete textbook on financial-institution risk and regulation. |
| 14.9 | *When Genius Failed* (《天才的失败》) | Roger Lowenstein | 2000, Random House | No free link | The documentary account of the LTCM collapse — a cautionary case of model arrogance. |
| 14.10 | *The Big Short* (《大空头》) | Michael Lewis | 2010, W. W. Norton | No free link | The narrative of the short-sellers of the subprime crisis — for understanding systemic risk. |
| 14.11 | *Expected Returns* (《预期收益》) | Antti Ilmanen | 2011, Wiley | No free link | An empirical survey of cross-asset risk premia: value / momentum / carry. |
| 14.12 | *Adaptive Markets* (《适应性市场》) | Andrew W. Lo | 2017, Princeton University Press | No free link | Reconciles market efficiency with behavioural finance through an evolutionary lens. |
| 14.13 | *A Demon of Our Own Design* (《我们自己设计的魔鬼》) | Richard Bookstaber | 2007, Wiley | No free link | A former Morgan Stanley risk manager on model risk and how complex systems amplify crises, from the inside — an eyewitness perspective on LTCM and 2008. |
| 14.14 | *The Failure of Risk Management* (《风险管理的失败》) | Douglas W. Hubbard | 2009, Wiley | No free link | Critiques the false precision of VaR and traditional risk measures, arguing for calibrated probabilities and Monte Carlo simulation instead of point estimates. |

---

## 15. Statistics & Time-Series Foundations

| # | Book | Author | Year / Publisher | Link | Why it matters |
|---|---|---|---|---|---|
| 15.1 | *Analysis of Financial Time Series* (《金融时间序列分析》, 3rd ed.) | Ruey S. Tsay | 2010, Wiley | No free link | The first-choice introduction to financial econometrics, covering volatility and high-frequency data. |
| 15.2 | *Time Series Analysis* (《时间序列分析》) | James D. Hamilton | 1994, Princeton University Press | No free link | The graduate-level authoritative reference for VAR, unit roots, and GMM. |
| 15.3 | *Introduction to Time Series and Forecasting* (《时间序列与预测导论》, 3rd ed.) | Peter J. Brockwell, Richard A. Davis | 2016, Springer | No free link | An upper-undergraduate-friendly textbook on ARMA / state-space models. |
| 15.4 | *Time Series Analysis: Forecasting and Control* (《时间序列分析：预测与控制》, 5th ed.) | George E. P. Box, Gwilym M. Jenkins, Gregory C. Reinsel, Greta M. Ljung | 2015, Wiley | No free link | The source classic of the Box-Jenkins method, the founding work on ARIMA. |
| 15.5 | *Econometric Analysis* (《计量经济分析》, 8th ed.) | William H. Greene | 2018, Pearson | No free link | The big graduate econometrics volume, with broad coverage of panel and nonlinear methods. |
| 15.6 | *Introductory Econometrics: A Modern Approach* (《计量经济学导论》, 7th ed.) | Jeffrey M. Wooldridge | 2019, Cengage | No free link | The most used undergraduate econometrics textbook, oriented toward policy evaluation. |
| 15.7 | *A First Course in Probability* (《概率论初级教程》, 10th ed.) | Sheldon M. Ross | 2019, Pearson | No free link | The classic probability introduction, with rich examples and clear intuition. |
| 15.8 | *Introduction to Probability* (《概率论导论》, 2nd ed.) | Dimitri P. Bertsekas, John N. Tsitsiklis | 2008, Athena Scientific | No free full text, only MIT OCW excerpts | The MIT probability course textbook, rigorous with many worked problem solutions. |
| 15.9 | *Probability and Statistics* (《概率与统计》, 4th ed.) | Morris H. DeGroot, Mark J. Schervish | 2011, Pearson | No free link | A probability and statistics survey covering classical and Bayesian approaches together. |
| 15.10 | *The Elements of Statistical Learning* (《统计学习基础》, 2nd ed.) | Trevor Hastie, Robert Tibshirani, Jerome Friedman | 2009, Springer | https://hastie.su.domains/ElemStatLearn/ | The statistical learning bible, with a free PDF on the authors' website. |
| 15.11 | *An Introduction to Statistical Learning* (《统计学习导论》, 2nd ed.) | Gareth James, Daniela Witten, Trevor Hastie, Robert Tibshirani | 2021, Springer | https://www.statlearning.com | The accessible version of ESL, with R in practice, free on the official website. |
| 15.12 | *Forecasting: Principles and Practice* (《预测：原理与实践》, 3rd ed.) | Rob J. Hyndman, George Athanasopoulos | 2021, OTexts | https://otexts.com/fpp3/ | A free online forecasting textbook, ETS / ARIMA with R code. |
| 15.13 | *Introduction to Probability Models* (《概率模型导论》, 12th ed.) | Sheldon M. Ross | 2019, Academic Press | No free link | A stochastic processes textbook: Markov chains, queueing theory, Brownian motion — the toolbox for stochastic modelling in financial engineering. |
| 15.14 | *Time Series Analysis and Its Applications* (《时间序列分析及其应用》, 4th ed.) | Robert H. Shumway, David S. Stoffer | 2017, Springer | http://www.stat.pitt.edu/stoffer/tsa4/ | An R-driven time-series textbook — the friendliest treatment of state-space and frequency-domain methods, with a free PDF on the authors' site. |
| 15.15 | *All of Statistics* (《统计学全貌》) | Larry Wasserman | 2004, Springer | No free link | All of statistical inference in one semester: estimation, testing, regression, bootstrap — a statistics crash course for the ML direction. |
| 15.16 | *Statistics and Data Analysis for Financial Engineering* (《金融工程的统计与数据分析》, 2nd ed.) | David Ruppert, David S. Matteson | 2015, Springer | No free link | A statistics textbook aimed directly at financial engineering: heavy tails, GARCH, copula, factor models, with R code. |

---

## Appendix: Quick-Find Cheat Sheet

- **Looking for books**: start with §1, then awesome-quant — https://github.com/wilsonfreitas/awesome-quant
- **Looking for reviews**: §2.1 (ABM), §2.2 (wealth distributions), §2.4 (financial dependencies), §2.3 (statistical physics methods)
- **Looking for the frontier**: §3.1 (FinLLM), §3.2 (FinRL / Qlib), §3.3 (manipulation detection), §3.6 (generative finance)
- **Want to build something**: §4.2 freqtrade, §4.3 Qlib, §4.14 FinRL, §4.7 backtrader; data from §6.1 + §6.3
- **Want to submit a paper**: pick a journal by direction in §8.1; §8.2 ICAIF is the first-choice conference for AI finance
- **Want Chinese-language resources**: §9 (Chinese books, Tushare / JoinQuant / RiceQuant / MyQuant and other platforms)
- **Preparing for interviews**: §10 (Heard on the Street, the Green Book, QuantNet, LeetCode)
- **Podcasts / videos**: §11 (Chat With Traders, The Diff, QuantPy, sentdex)
- **Want to compete**: §12 (Kaggle, Numerai, WorldQuant BRAIN, IMC Prosperity)
- **Want high-frequency trading**: §13 (Aldridge, Bodek, Ernest Chan, Harris)
- **Want risk management**: §14 (Jorion, Taleb, McNeil, Bookstaber)
- **Want statistics foundations**: §15 (Tsay, Hamilton, free ESL / ISL PDFs, Hyndman's free online textbook)
- **arXiv subscriptions**: subscribe to new q-fin paper emails at https://arxiv.org/list/q-fin/recent , or search arXiv for `econophysics` / `market microstructure` / `FinLLM`

---

*This file is for learning and research only and does not constitute investment advice. Any strategy must pass out-of-sample testing, transaction-cost modelling, and risk controls before live trading; historical backtest returns do not guarantee future returns.*

Licensed under [CC BY 4.0](LICENSE). This list is for learning and research only — not investment advice.
