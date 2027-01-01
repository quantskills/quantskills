# 🧭 QuantSkills

[简体中文](README.md) | **English** · [Browse the website](https://www.quantskills.ai/)

> A community catalog for quantitative Skills and Agents that are discoverable, installable, verifiable, and shareable.

QuantSkills is an open quantitative community initiative started by [PandaAI](https://www.pandaaiquant.com/); it is not an official PandaAI certification or investment advice. It gathers reusable research, data, validation, and automation capabilities so people and AI Agents can discover, install, review, and compose them more clearly.

## Community vision

Quantitative experience should be described, reproduced, and discussed openly: contributors publish inspectable capability packages and boundaries, while users verify claims from the stated data sources and risk limits. A catalog snapshot lists public metadata only; it is not a quality endorsement, return promise, or production-readiness guarantee.

## Join and contribute

- Read the [community rules](https://github.com/quantskills/join/blob/main/COMMUNITY_RULES.md) and start at [join](https://github.com/quantskills/join).
- Create a Skill with [skill-template](https://github.com/quantskills/skill-template), or an Agent with [agent-template](https://github.com/quantskills/agent-template). State data, assumptions, parameters, limitations, and risk boundaries.
- Submit display metadata through [registry](https://github.com/quantskills/registry), then share improvements through repository issues and pull requests.

## Key entry points

[All organization repositories](https://github.com/orgs/quantskills/repositories) · [navigation repository](https://github.com/quantskills/quantskills) · [registry](https://github.com/quantskills/registry) · [templates](https://github.com/quantskills/skill-template) · [join the community](https://github.com/quantskills/join)

## Catalog overview

A periodic snapshot of the community's public assets; browse the same snapshot in the [GitHub Pages catalog](https://quantskills.github.io/quantskills/).

<!-- CATALOG:START -->
<!-- catalog-snapshot: sha256:8a4341f3f30396ebb0c016c4991459ec44ca546f295ad6dc9fda0f4e35304fad -->
<table align="center"><tr>
<td align="center"><strong>315</strong><br><sub>Assets</sub></td>
<td align="center"><strong>10</strong><br><sub>Categories</sub></td>
<td align="center"><strong>1</strong><br><sub>Published endpoints</sub></td>
<td align="center"><strong>2027-01-01</strong><br><sub>Snapshot updated</sub></td>
</tr></table>

## Category summary
- [01 Data APIs & Warehouse](#cat-01) — 9 assets（Data Sources & Connectors / Warehouse & Cache / Normalization & Master Data / Market Data Governance / PIT & Data Quality）
- [02 Factor R&D Toolbox](#cat-02) — 72 assets（Factor Ideation / Factor Generation / Orthogonalization & Blending / Factor Selection / Factor Evaluation / Factor Pool & Online Serving）
- [03 Market & Instrument Analysis](#cat-03) — 60 assets（A-Share Equities / HK & US Equities / ETFs, Funds & Indices / Futures & Commodities / Options & Convertible Bonds / Macro & Cross-Asset）
- [04 Risk Monitoring & Alerts](#cat-04) — 32 assets（Market Regime / Flows & Crowding / Liquidity Risk / Corporate Events / Regulatory Compliance / Portfolio Stress Testing / Automated Alerts）
- [05 Backtesting & Trading](#cat-05) — 39 assets（Strategies & Signals / Portfolio Construction / Backtesting Engine / Performance Attribution / Transaction Costs / Market Microstructure / Positions & Orders / Paper & Live Execution）
- [06 Research Models & Replication](#cat-06) — 39 assets（Paper Replication / Strategy Replication / Statistical & ML Models / Investor Research Models / Experiment Registry & Reproducible Research）
- [07 Research Validation & Quality](#cat-07) — 23 assets（Lookahead & Data Leakage / Survivorship Bias / Walk-Forward & OOS / Signal Stability / Forecast Calibration / Numerical & Model Audit / Workflow Audit）
- [08 Information Search & Knowledge Analysis](#cat-08) — 13 assets（News & Disclosures / Institutional Research / Event Calendar / Daily Review / Document Extraction & Knowledge Organization）
- [09 Quant Agents & Automation](#cat-09) — 22 assets（Research Agent / Monitoring & Risk Agent / Trading Execution Agent / Workflow Orchestration Agent / Development & Review Agent）
- [10 Infrastructure & Templates](#cat-10) — 6 assets（Skill Template / Agent Template / Build & Release Tooling）

## Workflow map
- **数据基础 / Data foundation** (2 stages): data-ingestion, data-quality
- **研究信号 / Research signal** (4 stages): feature-engineering, factor-generation, factor-screening, modeling
- **组合验证 / Portfolio validation** (4 stages): portfolio-construction, backtesting, evaluation, risk
- **监控交易 / Monitoring & trading** (3 stages): monitoring, execution, reporting
- **编排 / Orchestration** (1 stages): orchestration

<a id="cat-01"></a>
<details>
<summary><strong>01 Data APIs & Warehouse</strong> — 9 assets, 1 with screenshots</summary>

### Data Sources & Connectors（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-pandadata-api](https://github.com/quantskills/skill-pandadata-api) | Provides Pandadata market and research API calls and contract lookup across agent runtimes. | data-ingestion | — | — | pending maintainer review / no public endpoint |  |
| [skill-us-sec-edgar-harvester](https://github.com/quantskills/skill-us-sec-edgar-harvester) | Harvests and structures public US SEC EDGAR filings. | data-ingestion | — | — | pending maintainer review / no public endpoint |  |

### Warehouse & Cache（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-pandadata-warehouse](https://github.com/quantskills/skill-pandadata-warehouse) | Manages local Pandadata DuckDB and Parquet quantitative data warehouses, caches, and queries. | data-ingestion | — | market-bar | published | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-pandadata-warehouse.png"><img src="assets/skill-pandadata-warehouse.png" width="260"></a> |
| [skill-research-dag-cache](https://github.com/quantskills/skill-research-dag-cache) | Pure-Python quantitative research DAG executor with stable cache keys, date-incremental updates, checkpoint resume, and audit reports. | orchestration | — | — | pending maintainer review / no public endpoint |  |

### Normalization & Master Data（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-equity-nature-mapper](https://github.com/quantskills/skill-equity-nature-mapper) | Fetches and normalizes A-share listed company ownership categories (SOE, private, foreign) from PandaData into Parquet tables. | data-ingestion | — | — | pending maintainer review / no public endpoint |  |

### Market Data Governance（3）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-corporate-action-adjustment-auditor](https://github.com/quantskills/skill-corporate-action-adjustment-auditor) | Audits split and cash-dividend consistency between raw and adjusted equity prices before research. | data-quality | — | — | pending maintainer review / no public endpoint |  |
| [skill-futures-roll-auditor](https://github.com/quantskills/skill-futures-roll-auditor) | Audits continuous-contract selection, roll gaps, and adjustment factors and produces a roll ledger. | data-quality | — | — | pending maintainer review / no public endpoint |  |
| [skill-intraday-data-quality-auditor](https://github.com/quantskills/skill-intraday-data-quality-auditor) | Audits normalized intraday OHLCV data for timestamp, gap, price, volume, and trading-date defects. | data-quality | — | — | pending maintainer review / no public endpoint |  |

### PIT & Data Quality（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-a-share-pit-fundamental-vintage-builder](https://github.com/quantskills/skill-a-share-pit-fundamental-vintage-builder) | Builds and audits point-in-time A-share financial data without later restatements. | data-quality | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-02"></a>
<details>
<summary><strong>02 Factor R&D Toolbox</strong> — 72 assets, 9 with screenshots</summary>

### Factor Ideation（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-factor-idea-generation](https://github.com/quantskills/skill-factor-idea-generation) | Generates candidate factor ideas with economic rationale and risk notes from the default data scope. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factormad-debate-factor-mining](https://github.com/quantskills/skill-factormad-debate-factor-mining) | Uses a FactorMAD-style multi-agent debate framework for interpretable stock-alpha mining. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-factormad-debate-factor-mining.png"><img src="assets/skill-factormad-debate-factor-mining.png" width="260"></a> |

### Factor Generation（31）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-a1-lhb-tracking](https://github.com/quantskills/skill-a1-lhb-tracking) | Generates an event-ranking factor from Dragon-Tiger seat history, win rate, payoff, and next-session premium. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-a06-hotmoney-reversal](https://github.com/quantskills/skill-alpha-a06-hotmoney-reversal) | Computes a hot-money seat cooling and reversal factor from Dragon-Tiger and market data with validation artifacts. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-a3-streak-leader-relay](https://github.com/quantskills/skill-alpha-a3-streak-leader-relay) | Event-driven top-N relay signal from daily A-share streak leaders: ten sub-factors, ICIR-shrinkage weights, rolling IC gate and sentiment filter; research-only candidate finder, not a strategy. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-f1-position-change](https://github.com/quantskills/skill-alpha-f1-position-change) | Computes a futures top-20-seat position-change factor and signal from net-position data. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-f5-member-position-concentration](https://github.com/quantskills/skill-alpha-f5-member-position-concentration) | Computes member-position concentration signals from institutional, hot-money, and northbound net positions. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-f6-family-position-reverse](https://github.com/quantskills/skill-alpha-f6-family-position-reverse) | Computes a futures family-position reversal signal from seat-position relationships. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-alpha-f8-family-main-divergence](https://github.com/quantskills/skill-alpha-f8-family-main-divergence) | Computes a futures family-versus-main-seat position-divergence factor signal. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-causal-alpha-discovery](https://github.com/quantskills/skill-causal-alpha-discovery) | Discover causal alpha factors from OHLCV data using causal discovery (PC + LiNGAM + NOTEARS), build Structural Causal Models, construct regime-invariant factor expressions, and validate through backtesting. Produces OHLCV-only alpha factors whose predictive power is grounded in causal mechanisms rather than spurious correlations. Use when an agent needs to discover stable alpha factors that survive regime changes, test whether existing factors are causal or merely correlational, or generate alpha factors with formal invariance guarantees on portable agent platforms such as Claude Code, Codex, or Codex-style skill systems. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-doc-to-alphas](https://github.com/quantskills/skill-doc-to-alphas) | Defines OHLCV alpha-expression formats and validation rules for document-derived factors. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-doc-to-alphas.png"><img src="assets/skill-doc-to-alphas.png" width="260"></a> |
| [skill-factor-alpha191-alpha101](https://github.com/quantskills/skill-factor-alpha191-alpha101) | Computes Alpha101 and Alpha191 factors from long-form OHLCV CSV and outputs wide CSV. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-calendar-formulas](https://github.com/quantskills/skill-factor-calendar-formulas) | Computes 241 Factor Calendar formulas from daily market data and point-in-time fundamentals. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-loop-evolve](https://github.com/quantskills/skill-factor-loop-evolve) | Local closed-loop factor research: generate, validate, backtest, diagnose, learn, iterate N rounds. Self-improving alpha discovery and optimization. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-mine](https://github.com/quantskills/skill-factor-mine) | Provides a factor-mining SOP from hypothesis and experiment notes through scoring and accept/rollback. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-factor-mine.png"><img src="assets/skill-factor-mine.png" width="260"></a> |
| [skill-factor-mining-pandaai](https://github.com/quantskills/skill-factor-mining-pandaai) | Mines factors with PandaAI data and feedback or extracts them from public documents. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-optimize](https://github.com/quantskills/skill-factor-optimize) | Runs parameter sweeps, ablations, and version refinements for existing equity or futures factors. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-fundamental-alpha](https://github.com/quantskills/skill-fundamental-alpha) | Generate alpha factor expressions from fundamental data (PandaData). Accepts a document, URL, natural language query, or model invention and returns validated point-in-time factors. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-fundamental-factor-analysis](https://github.com/quantskills/skill-fundamental-factor-analysis) | Computes and validates A-share valuation, quality, and growth factors from quarterly financial reports. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-futures-transition-crowding-factor](https://github.com/quantskills/skill-futures-transition-crowding-factor) | Build an auditable futures factor from contract transitions and crowding shifts | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-graph-spectral-diffusion-factor](https://github.com/quantskills/skill-graph-spectral-diffusion-factor) | Build auditable factor diffusion and residuals on point-in-time equity graphs | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-fundamental-factor](https://github.com/quantskills/skill-hk-us-fundamental-factor) | Build, standardize, compare, and validate multi-factor fundamental panels for Hong Kong and US equities from PandaAI operating, market-financial, industry-median, price-volume, and financial-statement APIs. Use for quality, value, growth, momentum, low-risk, composite-score, percentile-rank, or cross-market stock-screening tasks. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-llm-alpha-generator](https://github.com/quantskills/skill-llm-alpha-generator) | Mine formulaic alpha factors end to end: LLM 主导生成候选公式 → 三层校验（白名单/量纲/前视）→ warm-start 遗传编程精修 → AlphaEval 五维打分 → LLM 经济解释 → 自包含 HTML 报告，返回结构化因子结果。Use when the user wants to mine/discover alpha factors, generate formulaic (expression-tree) trading factors, run LLM+GP factor search, or evaluate factor predictive power (RankIC) on stocks or futures. 只挖因子、不做回测（回测归另一 skill）。 | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-a5-limitup-reopen-alpha](https://github.com/quantskills/skill-lsy-a5-limitup-reopen-alpha) | Computes and validates A-share limit-up break-and-reopen intraday alpha factors (A0501/A0502) with lookahead checks and backtests. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-a7-concept-heat-factor](https://github.com/quantskills/skill-lsy-a7-concept-heat-factor) | Develops and validates an A-share sector and concept overheating-reversal alpha factor using Shenwan industry activity. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-a8-overnight-call-auction](https://github.com/quantskills/skill-lsy-a8-overnight-call-auction) | Develops and validates an A-share overnight call-auction short-term reversal alpha factor (H=5) with lookahead checks. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-material-contract-alpha](https://github.com/quantskills/skill-material-contract-alpha) | A-share material contract alpha factor: cross-sectional ranking based on log-sum of contract amounts. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-minuteflow-alpha](https://github.com/quantskills/skill-minuteflow-alpha) | Generate alpha factor expressions from minute-level market data using PandaData (panda_data). Takes a research document or natural language query as input, fetches intraday OHLCV bars via get_market_min_data, extracts rich minute-level features (VWAP divergence, intraday momentum decay, order flow proxy, volatility curve shape, trade concentration, lead-lag signatures), and produces validated alpha expressions backed by a formula contract. Use when an agent needs to generate alpha ideas from academic papers, market commentary, or research notes that leverage intraday microstructure signals invisible in daily data. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-optimal-transport-cross-sectional-factor](https://github.com/quantskills/skill-optimal-transport-cross-sectional-factor) | Build auditable factors from point-in-time cross-sectional transport | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-overseas-equity-factor-miner](https://github.com/quantskills/skill-overseas-equity-factor-miner) | Discovers and validates HK and US cross-sectional alpha factors by IC, decay, and turnover. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-factor-directional-alpha](https://github.com/quantskills/skill-quant-factor-directional-alpha) | Provides an OHLCV directional-factor library for trend, breakout, and reversal research. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-quant-factor-directional-alpha.png"><img src="assets/skill-quant-factor-directional-alpha.png" width="260"></a> |
| [skill-quant-factor-risk-pattern-alpha](https://github.com/quantskills/skill-quant-factor-risk-pattern-alpha) | Provides an OHLCV factor library for volatility, chart-pattern, and drawdown-pressure research. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-quant-factor-risk-pattern-alpha.png"><img src="assets/skill-quant-factor-risk-pattern-alpha.png" width="260"></a> |
| [skill-quant-factor-volume-stat-alpha](https://github.com/quantskills/skill-quant-factor-volume-stat-alpha) | Provides an OHLCV factor library for volume and price-volume statistical research. | factor-generation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-quant-factor-volume-stat-alpha.png"><img src="assets/skill-quant-factor-volume-stat-alpha.png" width="260"></a> |

### Orthogonalization & Blending（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-factor-blend](https://github.com/quantskills/skill-factor-blend) | De-redundantly weights and combines multiple factor signals into a composite signal. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-orthogonalize](https://github.com/quantskills/skill-factor-orthogonalize) | Orthogonalizes cross-sectional factors with daily OLS and outputs residual factors and exposure diagnostics. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-rl-weighting](https://github.com/quantskills/skill-factor-rl-weighting) | Trains and validates dynamic long-only multi-factor blend weights with PPO actor-critic against static equal and ICIR baselines. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-ml-factor-ensemble](https://github.com/quantskills/skill-ml-factor-ensemble) | Ensembles machine-learning models into factor meta-signals with leakage-aware rolling validation. | modeling | — | — | pending maintainer review / no public endpoint |  |

### Factor Selection（22）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-affinity-propagation-factor-clustering](https://github.com/quantskills/skill-affinity-propagation-factor-clustering) | Train-only Affinity Propagation for direct exemplar factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-birch-factor-clustering](https://github.com/quantskills/skill-birch-factor-clustering) | Train-only Birch subclustering followed by Ward merging for representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-consensus-factor-clustering](https://github.com/quantskills/skill-consensus-factor-clustering) | Train-only consensus clustering across multiple methods for stable representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-dtw-factor-clustering](https://github.com/quantskills/skill-dtw-factor-clustering) | Train-only Dynamic Time Warping distance clustering on oriented factor curves. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-coverage-filter](https://github.com/quantskills/skill-factor-coverage-filter) | Factor coverage and data-integrity screening before downstream factor research. | data-quality | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-grouped-wrapper](https://github.com/quantskills/skill-factor-grouped-wrapper) | Wraps grouped factor-processing workflows and their pipeline diagrams. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-ranking-sage](https://github.com/quantskills/skill-factor-ranking-sage) | Runs mRMR or Marginal-SAGE on local factor and label data to produce Top-K rankings. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-gaussian-mixture-factor-clustering](https://github.com/quantskills/skill-gaussian-mixture-factor-clustering) | Train-only diagonal-covariance Gaussian Mixture clustering for representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-greedy-kmedoids](https://github.com/quantskills/skill-greedy-kmedoids) | Deterministic train-only greedy K-Medoids selection of real factor medoids. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-hdbscan-factor-clustering](https://github.com/quantskills/skill-hdbscan-factor-clustering) | Train-only HDBSCAN density clustering for factor clusters and outliers. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-hierarchical-average-linkage](https://github.com/quantskills/skill-hierarchical-average-linkage) | Train-only average-linkage agglomerative clustering for representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-hierarchical-complete-linkage](https://github.com/quantskills/skill-hierarchical-complete-linkage) | Train-only complete-linkage agglomerative clustering for representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-hierarchical-ward](https://github.com/quantskills/skill-hierarchical-ward) | Train-only Ward hierarchical clustering on standardized factor curve embeddings. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-kmeans-factor-clustering](https://github.com/quantskills/skill-kmeans-factor-clustering) | Train-only standard K-Means clustering for representative factor selection. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-kshape-factor-clustering](https://github.com/quantskills/skill-kshape-factor-clustering) | Train-only K-Shape shape clustering on oriented factor curves. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-large-pool-factor-clustering](https://github.com/quantskills/skill-large-pool-factor-clustering) | Train-only clustering and representative selection for large factor pools. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-leiden-factor-community](https://github.com/quantskills/skill-leiden-factor-community) | Train-only Leiden community detection on a factor similarity graph. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-markov-factor-clustering](https://github.com/quantskills/skill-markov-factor-clustering) | Train-only Markov Clustering on a factor similarity graph. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-pca-kmeans-selection](https://github.com/quantskills/skill-pca-kmeans-selection) | Train-only PCA loading embedding and KMeans selection of original factor representatives. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-residual-guided-factor-selection](https://github.com/quantskills/skill-residual-guided-factor-selection) | Selects factor combinations using residual IC and out-of-sample evaluation. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-return-curve-similarity](https://github.com/quantskills/skill-return-curve-similarity) | Train-only return-curve similarity selection for factor redundancy reduction. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-spectral-clustering](https://github.com/quantskills/skill-spectral-clustering) | Train-only spectral clustering from a factor-similarity affinity graph. | factor-screening | — | — | pending maintainer review / no public endpoint |  |

### Factor Evaluation（11）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-build-b10-factor-evaluation](https://github.com/quantskills/skill-build-b10-factor-evaluation) | Evaluates quantitative factors with IC, IR, stratified backtests, monotonicity, turnover, and decay diagnostics. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-drift-closure](https://github.com/quantskills/skill-factor-drift-closure) | Evaluates out-of-sample net value after factor-drift alerts and response actions. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-evaluate](https://github.com/quantskills/skill-factor-evaluate) | Scores a cross-sectional factor using IC, Sharpe, drawdown, monotonicity, and turnover. | evaluation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-factor-evaluate.png"><img src="assets/skill-factor-evaluate.png" width="260"></a> |
| [skill-factor-health-monitor](https://github.com/quantskills/skill-factor-health-monitor) | Monitors calendar-time factor decay using rolling IC/IR, negative CUSUM, and Kalman filtering to output health alerts and weight adjustments. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-ic-decay](https://github.com/quantskills/skill-factor-ic-decay) | Diagnose factor IC decay, ICIR, significance, rolling stability, and multi-horizon half-life. Evidence-first, no trading signals. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-mason](https://github.com/quantskills/skill-factor-mason) | Checks timing, IC/IR, costs, and neutralization quality in single-factor research. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-review](https://github.com/quantskills/skill-factor-review) | Scans a factor library and experiment logs for inventory, structural analysis, and research recommendations. | evaluation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-factor-review.png"><img src="assets/skill-factor-review.png" width="260"></a> |
| [skill-futures-cta-alpha](https://github.com/quantskills/skill-futures-cta-alpha) | Commodity-futures CTA factor library — computes a structured date×variety factor panel (time-series & cross-sectional momentum, carry/roll, term structure, positioning/COT, inventory, volatility). Use when the user asks for 商品期货因子、 CTA 信号、动量/carry/期限结构/库存/持仓因子, a factor panel for futures backtesting, or futures factor IC. Fills the ecosystem gap of ZERO futures factor libraries (vs 10 for equities). Emits factor values for the factor toolchain (factor-evaluate / ic-analysis / backtest), NOT human-readable reports. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-ic-analysis](https://github.com/quantskills/skill-ic-analysis) | Evaluates quantitative factors through IC, grouped performance, and predictive effectiveness. | evaluation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-ic-analysis.png"><img src="assets/skill-ic-analysis.png" width="260"></a> |
| [skill-q4-seat-alpha](https://github.com/quantskills/skill-q4-seat-alpha) | Evaluates four futures position factors and an equal-weight blend for out-of-sample performance, look-ahead bias and overfitting. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-strategy-diagnostics](https://github.com/quantskills/skill-quant-strategy-diagnostics) | Check recent strategy or factor deterioration using returns, IC, drawdown, turnover, benchmarks, and market regimes. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Factor Pool & Online Serving（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-factor-pool-evolution](https://github.com/quantskills/skill-factor-pool-evolution) | Generates mutation, crossover, and recommendations from evaluated seed factor pools. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-pandaai-factor-online](https://github.com/quantskills/skill-pandaai-factor-online) | Supports PandaAI factor onboarding, online mining, batch backtests, and cost review. | factor-generation | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-03"></a>
<details>
<summary><strong>03 Market & Instrument Analysis</strong> — 60 assets, 4 with screenshots</summary>

### A-Share Equities（19）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-a-share-dividend-arb](https://github.com/quantskills/skill-a-share-dividend-arb) | Builds and validates A-share cash ex-dividend event studies across pre-ex and post-ex recovery modes with tax and lookahead checks. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-a-share-market-participation](https://github.com/quantskills/skill-a-share-market-participation) | Analyze A-share cross-sectional market participation, turnover concentration, liquidity distribution, speculative crowding, leader dependence, and structural fragility from daily or intraday stock snapshots. Use when the user asks in Chinese or English to analyze A-share market breadth, participation, turnover concentration, crowding, whether an index rally is broad or narrow, or to generate a reproducible market-structure report. Use only bundled scripts with PandaData as the primary live source, AKShare as fallback, or user-provided local data; never search, browse, or scrape webpages for replacement market data, and fail closed when approved sources are unavailable. Do not use for order routing, fill simulation, slippage/TCA, live trade execution, or stock-level margin/northbound/block-trade capital-flow attribution. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-a-share-placement-discount-alpha](https://github.com/quantskills/skill-a-share-placement-discount-alpha) | Develops and validates an A-share private placement discount and lockup-unlock event-driven Alpha factor with backtest checks. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-a-share-stock-dossier](https://github.com/quantskills/skill-a-share-stock-dossier) | Uses Pandadata to produce a sourced A-share dossier covering fundamentals, corporate actions, holders, event risks, and market funds. | reporting | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-a-share-stock-dossier.png"><img src="assets/skill-a-share-stock-dossier.png" width="260"></a> |
| [skill-a-share-tradability-auditor](https://github.com/quantskills/skill-a-share-tradability-auditor) | A-share tradability-constraint auditor — replays a backtest or signal trade log against date-resolved price limits (10%/20%/30%; main-board ST was 5% until the 2026-07-06 rule change), locked vs intraday-opened limit bars, suspensions, T+1 settlement, the naked-short ban, the new-listing window and turnover participation caps, then splits headline PnL into executable PnL and phantom PnL. Use when the user asks 回测收益是不是真的能成交、涨停买不进、 跌停卖不出、停牌怎么处理、T+1 约束、一字板、可交易性/可成交性审计, or wants to know why a live account underperforms its backtest. Fills the ecosystem gap: the four existing auditors all check whether the DATA is right, none checks whether the EXECUTION ASSUMPTION is possible. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-buffett-moat-screener](https://github.com/quantskills/skill-buffett-moat-screener) | Screens A-share and US companies using moat, valuation, and point-in-time data for research records. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-buffett-moat-screener-lavine-version](https://github.com/quantskills/skill-buffett-moat-screener-lavine-version) | PandaData-only point-in-time Buffett moat hard screener for A-shares. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-concept-rotation-monitor](https://github.com/quantskills/skill-concept-rotation-monitor) | Monitors A-share concept and theme momentum, breadth, and rotation for research reports. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-dividend-yield-scan](https://github.com/quantskills/skill-dividend-yield-scan) | Calculates A-share rolling dividend yield, dividend continuity, and ex-dividend calendars. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-dragon-head-hunter](https://github.com/quantskills/skill-dragon-head-hunter) | Six-module A-share market-leader review skill covering leader scoring, concept heat, LHB seat analysis, and market regime diagnostics. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-equity-placard-watchlist](https://github.com/quantskills/skill-equity-placard-watchlist) | Rebuilds A-share shareholder placard events across the 5%-30% disclosure tiers from top-holder snapshots, with intent, lock-up period and near-threshold watchlist; research only. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-graham-netnet-screener](https://github.com/quantskills/skill-graham-netnet-screener) | 当需要开发、计算、验证 Graham 净净营运资本(NCAV) 因子时，使用此 skill。适用于 A 股全市场深度价值筛选，排除银行/房地产/非银金融，计算 NCAV 折价因子并生成 buy/sell/hold 信号。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-holder-structure-scan](https://github.com/quantskills/skill-holder-structure-scan) | Tracks A-share holder counts, top-holder concentration, and free float to assess ownership concentration. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-ipo-inquiry-risk](https://github.com/quantskills/skill-ipo-inquiry-risk) | Check IPO risk, disclosed institutional trades, peer momentum, trend and base recovery with matched entry and portfolio tests. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-post-market-screener](https://github.com/quantskills/skill-post-market-screener) | Screens A-share stocks after market close using technical patterns and capital-flow evidence. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-soros-reflexivity-detector](https://github.com/quantskills/skill-soros-reflexivity-detector) | Detects self-reinforcing reflexive regimes in A-shares with a fast/slow dual-loop model and outputs an eight-stage classification plus position discipline; no top or bottom forecasts. Research only. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-stock-score](https://github.com/quantskills/skill-stock-score) | skill stock score | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-stock-screener](https://github.com/quantskills/skill-stock-screener) | Screens A-share stocks from natural-language criteria and Pandadata evidence. | factor-screening | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-stock-screener.png"><img src="assets/skill-stock-screener.png" width="260"></a> |
| [skill-templeton-global-contrarian](https://github.com/quantskills/skill-templeton-global-contrarian) | 当需要开发、计算、验证 Templeton 全球价值多因子 V2 时，使用此 skill。适用于 A 股/港股/美股跨市场价值筛选，基于 EP/BP/SP/股息/ROE/杠杆/动量 七子因子截面打分，生成 buy/sell/hold 信号。 | reporting | — | — | pending maintainer review / no public endpoint |  |

### HK & US Equities（10）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-cross-listing-parity](https://github.com/quantskills/skill-cross-listing-parity) | Monitors A/H and China ADR cross-listing parity using prices, FX, and share ratios. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-stock-dossier](https://github.com/quantskills/skill-hk-stock-dossier) | Generates nine-dimension Hong Kong equity due-diligence reports from Pandadata interfaces. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-consensus-radar](https://github.com/quantskills/skill-hk-us-consensus-radar) | Summarizes HK/US sell-side ratings, target prices, growth expectations, and changes. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-consensus-revision-radar](https://github.com/quantskills/skill-hk-us-consensus-revision-radar) | Organizes cross-period HK/US target-price and rating revisions into a research report. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-dividend-events](https://github.com/quantskills/skill-hk-us-dividend-events) | Generates HK and US equity dividend-event reports using Pandadata overseas-market interfaces. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-insider-radar](https://github.com/quantskills/skill-hk-us-insider-radar) | Scans HK and US insider transactions, net direction, trading clusters, and holding changes. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-institutional-concentration](https://github.com/quantskills/skill-hk-us-institutional-concentration) | Build, compare, and validate institutional ownership structure panels for Hong Kong and US equities with PandaAI investor concentration, ranking, and shareholder-report APIs. Use for ownership breadth, top-holder dominance, HHI, controlling-holder risk, evidence confidence, or within-market institutional ownership screening. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-hk-us-quote-scan](https://github.com/quantskills/skill-hk-us-quote-scan) | Builds HK and US equity snapshots covering quotes, liquidity, valuation, and industry-relative position. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-stock-memory-analyzer-usa](https://github.com/quantskills/skill-stock-memory-analyzer-usa) | Performs multidimensional research analysis of US memory-chip stocks. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-us-sector-rotation](https://github.com/quantskills/skill-us-sector-rotation) | Generates factual reports on US sector performance, valuation, and rotation. | reporting | — | — | pending maintainer review / no public endpoint |  |

### ETFs, Funds & Indices（7）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-etf-arbitrage-monitor](https://github.com/quantskills/skill-etf-arbitrage-monitor) | Monitors A-share ETF primary/secondary-market premiums and redemption-basket feasibility. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-etf-fund-evaluator](https://github.com/quantskills/skill-etf-fund-evaluator) | Evaluates domestic non-QDII passive equity-index ETFs and comparable-index peers. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-etf-premium-scan](https://github.com/quantskills/skill-etf-premium-scan) | Scans A-share ETF premiums/discounts, self-computed IOPV, suspension/cash-substitution risks, and historical z-scores with Parquet outputs. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-fund-category-overview](https://github.com/quantskills/skill-fund-category-overview) | Generates a four-dimensional China fund market overview report covering categories, fee distributions, status, and ECharts visuals via PandaData. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-fund-holding-xray](https://github.com/quantskills/skill-fund-holding-xray) | Uses PandaAI fund data and ETF constituents to estimate holdings, concentration and sector/style exposure with risk notes; estimates do not replace full actual holdings. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-index-rebalance-event-study](https://github.com/quantskills/skill-index-rebalance-event-study) | Runs reproducible event studies for index additions, deletions, and weight changes. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-index-valuation-rotation](https://github.com/quantskills/skill-index-valuation-rotation) | Analyzes A-share index valuation percentiles, relative industry valuation, and rotation signals. | reporting | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-index-valuation-rotation.png"><img src="assets/skill-index-valuation-rotation.png" width="260"></a> |

### Futures & Commodities（14）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-ag-futures-seasonality](https://github.com/quantskills/skill-ag-futures-seasonality) | Computes monthly agricultural-futures seasonality from daily prices and overlays crop-calendar context. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-commodity-carry-cta](https://github.com/quantskills/skill-commodity-carry-cta) | Builds commodity-futures carry, time-series momentum, cross-sectional momentum, basis, and inventory factors for rotation backtests. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-futures-deepview-analyst](https://github.com/quantskills/skill-futures-deepview-analyst) | Turns futures DeepView natural-language requests into data-call plans and fact/inference-separated reports. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-futures-hedgecraft](https://github.com/quantskills/skill-futures-hedgecraft) | 当需要设计、审查或排错期货对冲、期货仓位 sizing、合约移仓、基差/carry 分析、日历价差、保证金压力测试或 CTA 风格期货配置时，使用此 skill。适用于股指期货、商品期货、利率期货和跨期价差场景，重点处理合约乘数、名义本金、保证金、期限结构、交割规则和压力损失。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-futures-investment-council](https://github.com/quantskills/skill-futures-investment-council) | Futures research Skill for analyzing, comparing, and screening futures markets with technical indicators, futures structure, and committee-style reports. Use when Codex needs to analyze a futures symbol, compare futures symbols, screen futures candidates, explain signal changes, or generate a structured futures research report without stock analysis, auto-trading, or deterministic buy/sell promises. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-global-commodity-term-structure](https://github.com/quantskills/skill-global-commodity-term-structure) | Uses public data to study global commodity-futures term structure, roll yield, and spreads. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q13-industry-chain-spread-arb](https://github.com/quantskills/skill-lsy-q13-industry-chain-spread-arb) | Compares fundamentally constrained soybean oil/meal (Y/M) chain spread arbitrage against pure statistical pairs with OOS failure audits. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q14-oi-trend-ablation](https://github.com/quantskills/skill-lsy-q14-oi-trend-ablation) | Pre-registered ablation testing whether open-interest expansion adds net-of-cost value to Chinese commodity and CFFEX futures trends. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q23-futures-session-split](https://github.com/quantskills/skill-lsy-q23-futures-session-split) | Decomposes futures returns into night session, day session, and close-to-open gap to compare holding windows under unified costs. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q26-weather-agri-chain](https://github.com/quantskills/skill-lsy-q26-weather-agri-chain) | Tests whether US Soybean Belt weather anomalies add OOS predictive power for DCE soybean meal beyond seasonality and fundamentals. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q30-commodity-sector-rotation](https://github.com/quantskills/skill-lsy-q30-commodity-sector-rotation) | Offline-reproducible Chinese commodity intra-sector relative-strength rotation study with archived PandaData feeds and placebo checks. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-qs-index-futures-basis-research](https://github.com/quantskills/skill-lsy-qs-index-futures-basis-research) | Evaluates long China index futures (IC/IM) basis management, maturity allocation, and 24 frozen roll configurations on listed contracts. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-oil-brief](https://github.com/quantskills/skill-oil-brief) | Combines futures, EIA, OPEC, and market data into Chinese crude-oil briefs. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-xingtai-catcher](https://github.com/quantskills/skill-xingtai-catcher) | Retrieves similar A-share and futures K-line patterns from text or image descriptions. | factor-screening | — | — | pending maintainer review / no public endpoint |  |

### Options & Convertible Bonds（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-cb-analyzer](https://github.com/quantskills/skill-cb-analyzer) | Analyzes A-share convertible bonds with double-low screening, terms, equity linkage, Greeks, and volatility. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-option-strategy-builder](https://github.com/quantskills/skill-option-strategy-builder) | Builds option strategies with legs, payoff charts, breakevens, Greeks, and margin analysis. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |
| [skill-options-vol-analyst](https://github.com/quantskills/skill-options-vol-analyst) | Analyzes option chains, implied and historical volatility, term structure, skew, and volatility premium. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-options-vol-analyst.png"><img src="assets/skill-options-vol-analyst.png" width="260"></a> |
| [skill-preferred-stock-monitor](https://github.com/quantskills/skill-preferred-stock-monitor) | Monitors China preferred stocks across dividend yield, DDM valuation, issuer exposure, liquidity, credit ratings, and AT1 conversion risk. | monitoring | — | — | pending maintainer review / no public endpoint |  |

### Macro & Cross-Asset（6）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-cross-market-executable-signal](https://github.com/quantskills/skill-cross-market-executable-signal) | Tests foreign-to-domestic commodity spillover signals with strict availability-timestamp alignment, FX conversion, and OOS placebos. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-global-macro-rates-fx-lab](https://github.com/quantskills/skill-global-macro-rates-fx-lab) | Produces sourced global macro briefs from public rates, central-bank, and FX data. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-qs-rates-curve-on-demand](https://github.com/quantskills/skill-lsy-qs-rates-curve-on-demand) | Diagnoses ChinaBond dense treasury yield curves, screens candidate CTDs via model IRR, and outputs DV01-neutral TS/TF/T/TL leg ratios. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-macro-altdata-nowcast](https://github.com/quantskills/skill-macro-altdata-nowcast) | Uses high-frequency alternative macro data for industry nowcasts and trend monitoring. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-macro-futures-scenario-analysis](https://github.com/quantskills/skill-macro-futures-scenario-analysis) | 基于 PandaData 的宏观事件—期货预期分析：读取宏观经济日历的实际值、市场预期与前值，结合期货价格、成交量、持仓量、基差、期限结构、库存与仓单，对沪金、沪铜、原油及用户指定品种输出基准、偏强、偏弱情景。当用户询问「美国CPI对期货影响」「宏观事件期货预期」「美联储对商品影响」「期货供需与宏观共振」「事件公布前情景」时触发。仅作条件化研究，不承诺涨跌或生成自动交易指令。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-macro-monitor](https://github.com/quantskills/skill-macro-monitor) | Monitors macro data, industry conditions, economic calendars, and recurring macro changes. | monitoring | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-04"></a>
<details>
<summary><strong>04 Risk Monitoring & Alerts</strong> — 32 assets, 1 with screenshots</summary>

### Market Regime（3）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-futures-trend-environment](https://github.com/quantskills/skill-futures-trend-environment) | Computes low-frequency CTA futures trend-environment metrics including trend SNR, range amplitude, and directional breadth from local caches. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-market-moving-average-width-scanning](https://github.com/quantskills/skill-market-moving-average-width-scanning) | Tracks market breadth across five Chinese equity universes using the share of stocks above each moving average. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-market-regime-analysis](https://github.com/quantskills/skill-market-regime-analysis) | Classifies A-share market regimes using index, macro, futures term-structure, and volatility features. | modeling | — | — | pending maintainer review / no public endpoint |  |

### Flows & Crowding（7）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-b7-lhb-monitor](https://github.com/quantskills/skill-b7-lhb-monitor) | Pulls the post-market A-share dragon-tiger list, tags broker seats as northbound, institution, hot-money, quant or branch, and builds a next-day watchlist with an HTML dashboard; research only. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-block-trade-radar](https://github.com/quantskills/skill-block-trade-radar) | Builds an A-share block-trade radar from discount or premium, volume, and price evidence. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-capital-flow-crowding-monitor](https://github.com/quantskills/skill-capital-flow-crowding-monitor) | Aggregates margin, northbound-holding, and block-trade data into consensus, divergence, and crowding-percentile signals. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-lhb-seat-classifier](https://github.com/quantskills/skill-lhb-seat-classifier) | Classifies A-share trading seats, aggregates net purchases by participant type and tests their relationship to subsequent returns. | feature-engineering | — | — | pending maintainer review / no public endpoint |  |
| [skill-northbound-margin-monitor](https://github.com/quantskills/skill-northbound-margin-monitor) | Monitors northbound flows, margin trading, and futures conditions with multiple risk signals. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-smart-money-profiler](https://github.com/quantskills/skill-smart-money-profiler) | Analyzes LHB seats, northbound activity, and capital-flow consensus or divergence. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-student-index](https://github.com/quantskills/skill-student-index) | Computes a contrarian A-share retail sentiment index (Student Index) from Guba and social discussions with an HTML dashboard. | monitoring | — | — | pending maintainer review / no public endpoint |  |

### Liquidity Risk（3）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-futures-capacity-boundary](https://github.com/quantskills/skill-futures-capacity-boundary) | Estimates futures strategy capacity from participation, impact costs, contract rolls and margin headroom across capital levels. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-microcap-stampede](https://github.com/quantskills/skill-microcap-stampede) | End-of-day China small-cap stress lights with next-open ETF targets, ten-day false alarms and costed drawdown comparisons. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-liquidity-stress-test](https://github.com/quantskills/skill-portfolio-liquidity-stress-test) | Estimates portfolio liquidation days, horizon cash, redemption shortfalls, and impact costs under volume stress. | risk | — | — | pending maintainer review / no public endpoint |  |

### Corporate Events（6）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-buyback-monitor](https://github.com/quantskills/skill-buyback-monitor) | Monitors A-share buyback lifecycles, purposes, price ranges, and intensity for research. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-event-risk-alert](https://github.com/quantskills/skill-event-risk-alert) | Scans watchlists or holdings for unlock, pledge, ownership-change, and earnings-event risks. | monitoring | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-event-risk-alert.png"><img src="assets/skill-event-risk-alert.png" width="260"></a> |
| [skill-klarman-special-situations](https://github.com/quantskills/skill-klarman-special-situations) | Researches private placements, restructurings, spin-offs, and distressed turnarounds as special situations. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-litigation-arbitration-tracker](https://github.com/quantskills/skill-litigation-arbitration-tracker) | Tracks global listed-company litigation, arbitration, and regulatory enforcement with source-traceable case schemas and materiality scoring. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-refinancing-monitor](https://github.com/quantskills/skill-refinancing-monitor) | Tracks A-share refinancing lifecycles, pricing, and dilution risk. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-related-party-transaction-audit](https://github.com/quantskills/skill-related-party-transaction-audit) | Audits A-share related-party disclosures, normalizes transaction amounts and summarizes counterparties and relationships. | risk | — | — | pending maintainer review / no public endpoint |  |

### Regulatory Compliance（5）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-accounting-red-flag-detector](https://github.com/quantskills/skill-accounting-red-flag-detector) | Screens A-share filings for seven accounting red flags using point-in-time evidence and identifies missing inputs. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-audit-opinion-scanner](https://github.com/quantskills/skill-audit-opinion-scanner) | Assesses A-share financial health from audit opinions, statements, and industry benchmarks with risk checks. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-csrc-approval-pipeline](https://github.com/quantskills/skill-csrc-approval-pipeline) | A-share CSRC approval pipeline tracking: categorization by announcement level, approval flow monitoring, and status report generation. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-delivery-regime-risk](https://github.com/quantskills/skill-delivery-regime-risk) | Builds futures delivery, position-limit, and margin event calendars and compares historical risk for early reduction and unchanged positions. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-regulatory-risk-radar](https://github.com/quantskills/skill-regulatory-risk-radar) | Aggregates and grades A-share regulatory and compliance risk events. | monitoring | — | — | pending maintainer review / no public endpoint |  |

### Portfolio Stress Testing（6）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-derivatives-pricing-stochastic-calculus](https://github.com/quantskills/skill-derivatives-pricing-stochastic-calculus) | Price options and other derivatives and quantify their risk from a contract specification and market inputs, covering Black-Scholes-Merton analytical pricing, the full set of Greeks, binomial-tree and Monte-Carlo numerical pricing with convergence checks, implied-volatility inversion, volatility smile/skew structure, and model-risk validation (put-call parity, no-arbitrage bounds, cross-method consistency). Use when the user asks for 期权定价、希腊字母计算、隐含波动率、波动率微笑/曲面、二叉树或蒙特卡洛定价、Black-Scholes、美式期权定价、看跌看涨平价校验, or a one-stop option pricing and risk dossier. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-guarantee-risk-scan](https://github.com/quantskills/skill-guarantee-risk-scan) | A-share cumulative guarantee risk scanning: guarantee ratio, excess guarantee, and high-debt-ratio guarantee monitoring and alerting. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-checkup](https://github.com/quantskills/skill-portfolio-checkup) | Aggregates concentration, benchmark deviation, valuation, quality, and risk exposures into a portfolio health report. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-portfolio-risk](https://github.com/quantskills/skill-quant-portfolio-risk) | Analyzes portfolio risk exposures, constraints, and stress scenarios. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-risk-model](https://github.com/quantskills/skill-risk-model) | Builds a multifactor risk model and performs risk attribution. | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-rolling-beta-exposure](https://github.com/quantskills/skill-rolling-beta-exposure) | Estimates rolling beta exposure of assets or portfolios relative to a benchmark. | risk | — | — | pending maintainer review / no public endpoint |  |

### Automated Alerts（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-a-share-market-risk-radar](https://github.com/quantskills/skill-a-share-market-risk-radar) | Scans A-share macro, funding, valuation, trend, sector-rotation, and event evidence into risk levels. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-b6-limitup-pool](https://github.com/quantskills/skill-b6-limitup-pool) | Maintains the daily A-share limit-up pool with streak, blow-up and re-seal marks, theme groups, special patterns and sentiment metrics; outputs tables and an HTML dashboard; research only. | monitoring | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-05"></a>
<details>
<summary><strong>05 Backtesting & Trading</strong> — 39 assets, 2 with screenshots</summary>

### Strategies & Signals（8）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-fund-quarterly-tracker](https://github.com/quantskills/skill-fund-quarterly-tracker) | Tracks mutual-fund top-ten entries and crowded cuts, with net next-open portfolio tests at three holding horizons. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-global-macro-trend-strategy](https://github.com/quantskills/skill-global-macro-trend-strategy) | Turns global signals and public daily prices into backtestable research strategies, positions, and risk rules. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q27-causal-trend-denoising-cta](https://github.com/quantskills/skill-lsy-q27-causal-trend-denoising-cta) | Evaluates whether causal trend denoising reduces SHFE gold (AU) 5-minute CTA false breakouts net of lag, turnover, and fees. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-ma-crossover-signal](https://github.com/quantskills/skill-ma-crossover-signal) | Computes moving-average crossover signals and reports trend state, latest cross, MA gap, and price bias. | factor-generation | — | — | pending maintainer review / no public endpoint |  |
| [skill-opinion-to-ruler](https://github.com/quantskills/skill-opinion-to-ruler) | Converts trading opinions into testable rule fields and evaluates extraction accuracy and historical results after costs. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-oversold-rebound](https://github.com/quantskills/skill-oversold-rebound) | Identifies A-share oversold-rebound conditions and screens candidate stocks. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-qbti](https://github.com/quantskills/skill-qbti) | Translates a five-part user questionnaire into factor directions and strategy parameters. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |
| [skill-sector-group-pocket-pivot](https://github.com/quantskills/skill-sector-group-pocket-pivot) | Scans and replays pocket pivot signals within sector groups and checks their price and volume conditions. | backtesting | — | — | pending maintainer review / no public endpoint |  |

### Portfolio Construction（8）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-dalio-all-weather](https://github.com/quantskills/skill-dalio-all-weather) | Provides an all-weather allocation and backtest workflow for A-share assets, bonds, gold, and commodities. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-blacklitterman](https://github.com/quantskills/skill-portfolio-blacklitterman) | Black-Litterman 组合优化 —— 用户问「跑一下 BL 组合」「基于视图的组合权重」「相对沪深300 的主动配置」「动量/反转/换手视图对权重的影响」类问题时触发。以沪深300 指数权重为先验，用动量/反转/换手率三条因子视图更新，输出长权重组合，按「样式② 结构化播报」呈现给用户。 | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-cvar-optim](https://github.com/quantskills/skill-portfolio-cvar-optim) | 当需要开发、计算、验证 CVaR 尾部风险最小化组合时，使用此 skill。在预期收益约束下最小化组合 95% CVaR，支持极值理论(EVT/GPD)尾部补样、组合权重求解、样本外验证。 | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-optimize](https://github.com/quantskills/skill-portfolio-optimize) | Turns alpha signals into optimized weights under weight, sector, exposure, and turnover constraints. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-risk-parity](https://github.com/quantskills/skill-portfolio-risk-parity) | 当需要开发、计算、验证风险平价（等风险贡献 ERC）组合时使用。手写 Ledoit-Wolf 收缩协方差稳定相关性，scipy SLSQP 求 ERC 权重，支持指数/期货/ETF 三类资产与月度 rebalance。 | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-q6-risk-budget](https://github.com/quantskills/skill-q6-risk-budget) | Compares equal weights, volatility targets and equal risk contributions under leverage, margin and turnover constraints. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |
| [skill-rl-portfolio-allocator](https://github.com/quantskills/skill-rl-portfolio-allocator) | skill rl portfolio allocator | risk | — | — | pending maintainer review / no public endpoint |  |
| [skill-signal-portfolio-optimize](https://github.com/quantskills/skill-signal-portfolio-optimize) | Converts one stock signal into benchmark-relative target weights with auditable risk, exposure, turnover, and cost controls. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |

### Backtesting Engine（3）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-backtest](https://github.com/quantskills/skill-backtest) | Provides a cross-sectional long-only backtest protocol with T+1 execution, fees, limit filters, and diagnostics. | backtesting | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-backtest.png"><img src="assets/skill-backtest.png" width="260"></a> |
| [skill-backtest-etf](https://github.com/quantskills/skill-backtest-etf) | Backtests ETF time-series and cross-sectional strategies using PandaData and local Parquet with explicit next-day execution, price and cost assumptions; research only. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-backtest](https://github.com/quantskills/skill-factor-backtest) | Runs long-only cross-sectional factor backtests on supplied factors and market data with diagnostics. | backtesting | — | — | pending maintainer review / no public endpoint |  |

### Performance Attribution（8）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-brinson-performance-attribution](https://github.com/quantskills/skill-brinson-performance-attribution) | Runs Brinson-Fachler or BHB attribution with HHI, contributor ranking, and Carino multi-period linking. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-e20-evo-pnl-attribution](https://github.com/quantskills/skill-lsy-e20-evo-pnl-attribution) | Traces AI trading workflow PnL across source parameters, order intents, replay fills, and cash ledgers with offline evidence verification. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-attribution](https://github.com/quantskills/skill-portfolio-attribution) | Attributes active portfolio returns to industry allocation, stock selection, interaction, and factor contributions. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-portfolio-pnl-attribution](https://github.com/quantskills/skill-portfolio-pnl-attribution) | Attributes realized portfolio returns by security and sector while reconciling fees, benchmarks, and input quality. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-risk-return-metrics](https://github.com/quantskills/skill-risk-return-metrics) | Calculates risk-return metrics for portfolios or strategies. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-strategy-lifecycle](https://github.com/quantskills/skill-strategy-lifecycle) | Replays point-in-time strategy states and compares exposure reductions, cooldown, retirement, and reactivation with costs. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-strategy-tearsheet-report](https://github.com/quantskills/skill-strategy-tearsheet-report) | Generates strategy-performance tearsheets with risk-adjusted metrics. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-trading-behavior-diagnostics](https://github.com/quantskills/skill-trading-behavior-diagnostics) | Diagnoses disposition effect, overtrading, return chasing, and loss-driven sizing escalation from a trader's own execution logs. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Transaction Costs（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-q2-roll-cta](https://github.com/quantskills/skill-q2-roll-cta) | Compares net returns, drawdowns and turnover under fixed-date, open-interest and gradual roll rules for one futures momentum signal. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-strategy-capacity-tca](https://github.com/quantskills/skill-strategy-capacity-tca) | Estimate strategy capacity and transaction costs from trades and ADV — participation, square-root/linear impact, capacity curve and breakeven vs alpha. Estimates only, no trade advice. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-transaction-cost-analysis](https://github.com/quantskills/skill-transaction-cost-analysis) | Decomposes fills against VWAP/TWAP into transaction-cost components. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-transaction-cost-calibration](https://github.com/quantskills/skill-transaction-cost-calibration) | Calibrates commission, spread, slippage, and market-impact assumptions from execution and market data. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Market Microstructure（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-microstructure-vwap-deviation](https://github.com/quantskills/skill-microstructure-vwap-deviation) | Minute-bar VWAP deviation strategy research and auditable SSQuant futures validation. Use for rolling VWAP deviation signals, confirmed mean reversion, trend guards, next-bar execution, execution-cost modeling, frozen-data backtests, and trade-result review. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-execution-microstructure](https://github.com/quantskills/skill-quant-execution-microstructure) | Converts approved trade targets into observable, cost-aware execution plans. | execution | — | — | pending maintainer review / no public endpoint |  |

### Positions & Orders（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-b11-auto-stop-loss-take-profit](https://github.com/quantskills/skill-b11-auto-stop-loss-take-profit) | Applies entry-date and open-price rules for take-profit, stop-loss, forced exits, and single-name position caps. | execution | — | — | pending maintainer review / no public endpoint |  |
| [skill-b12-intraday-position-manager](https://github.com/quantskills/skill-b12-intraday-position-manager) | Manages intraday multi-instrument positions using sellable and locked quantity, price, and cash inputs. | execution | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q11-pta-iv-position-sizing](https://github.com/quantskills/skill-lsy-q11-pta-iv-position-sizing) | Compares fixed, HV, pure IV, and HV+IV position sizing on a frozen PTA futures trend strategy across 2025–2026 OOS periods. | backtesting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q29-kelly-position-sizing](https://github.com/quantskills/skill-lsy-q29-kelly-position-sizing) | Benchmarks Fixed Risk, Volatility Target, Classic/Fractional Kelly, and KL-Robust Kelly sizing under drawdown and margin constraints. | portfolio-construction | — | — | pending maintainer review / no public endpoint |  |

### Paper & Live Execution（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-lsy-q16-futures-execution-regimes](https://github.com/quantskills/skill-lsy-q16-futures-execution-regimes) | Generates futures parent-order execution research schedules choosing among ASAP, TWAP, and volume-paced slicing by market regime. | execution | — | — | pending maintainer review / no public endpoint |  |
| [skill-ssquant-ai-trader](https://github.com/quantskills/skill-ssquant-ai-trader) | Orchestrates SSQuant strategy research, paper trading, and runtime checks. | execution | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-ssquant-ai-trader.png"><img src="assets/skill-ssquant-ai-trader.png" width="260"></a> |

</details>

<a id="cat-06"></a>
<details>
<summary><strong>06 Research Models & Replication</strong> — 39 assets, 6 with screenshots</summary>

### Paper Replication（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-paper-replication](https://github.com/quantskills/skill-paper-replication) | Supports paper search, data extraction, experiment reproduction, and research-result reporting. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-paper-replication.png"><img src="assets/skill-paper-replication.png" width="260"></a> |

### Strategy Replication（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-report-replication](https://github.com/quantskills/skill-report-replication) | Guides conversion of research reports into reproducible analysis workflows. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-report-replication.png"><img src="assets/skill-report-replication.png" width="260"></a> |

### Statistical & ML Models（19）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-dl-autoencoder-anomaly](https://github.com/quantskills/skill-dl-autoencoder-anomaly) | 深度自编码器无监督异常检测 —— 用户问「今天哪些股票走势最异常」「沪深300 异常股」「AE 跑一下」「找不像自己往常样子的股票」类问题时触发。对沪深300成分股用最近60日窗口重训一个MLP自编码器，输出T日重建误差Top-10异常股，按「样式② 结构化播报」呈现。 | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-dl-gnn-stock-graph](https://github.com/quantskills/skill-dl-gnn-stock-graph) | Builds A-share heterogeneous graphs for GNN stock selection and backtesting. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-dl-tcn-shortterm](https://github.com/quantskills/skill-dl-tcn-shortterm) | 使用因果扩张 Temporal Convolutional Network 对沪深 A 股分钟线执行未来 1、2、3、5 个交易日的横截面收益排序研究，并以同数据、切分和预算的 LSTM 作为基准，生成可审计的数据、训练、速度和预测效果证据。用于运行或诊断 TCN 短线预测、核验感受野与因果卷积、PIT/walk-forward/purge/embargo、防止未来泄漏、比较 RankIC/Top 区域指标与训练吞吐，或判断研究模型是否达到冻结候选条件；不用于组合换手优化、券商连接、实盘交易或收益承诺。 | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-dl-transformer-multiasset](https://github.com/quantskills/skill-dl-transformer-multiasset) | skill dl transformer multiasset | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-model-factorvae](https://github.com/quantskills/skill-factor-model-factorvae) | Synthesizes user-supplied multi-factor panels into cross-sectional stock signals with FactorVAE. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-model-tra](https://github.com/quantskills/skill-factor-model-tra) | Synthesizes user-supplied multi-factor panels into cross-sectional stock signals with TRA. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-llm-rag-financial-qa](https://github.com/quantskills/skill-llm-rag-financial-qa) | QA over A-share financial reports and announcements with exact numeric computation, BM25 retrieval and disclosure-sourced citations; refuses when the corpus lacks coverage. Research only. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-ml-purged-cv](https://github.com/quantskills/skill-ml-purged-cv) | 审计任意金融特征、可训练时序模型或候选策略收益，并执行防泄漏的 Purged K-Fold、Embargo、CPCV、Causal Walk-Forward、PBO、DSR、Governed Holdout 与 Temporal Forward Evidence。用于检查未来函数、信息区间重叠、特征可用时间和血缘、Fold-Local 预处理、CPCV Path 稳健性、策略选择过拟合、预测是否在标签成熟前登记，以及在接受金融模型或策略前生成结构化验证证据。 | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-model-doubleadapt](https://github.com/quantskills/skill-model-doubleadapt) | Trains DoubleAdapt on a supplied factor panel and exports cross-sectional stock signals. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-model-hpo-evidence-driven](https://github.com/quantskills/skill-model-hpo-evidence-driven) | Optimizes quantitative multi-factor model hyperparameters with fixed validation and trial-level evidence. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-model-label-blo](https://github.com/quantskills/skill-model-label-blo) | Trains a BLO-V2 model with multiple label horizons, validates it chronologically and exports cross-sectional equity predictions. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-model-stockmamba](https://github.com/quantskills/skill-model-stockmamba) | Trains a StockMamba-style state-space and attention model on factor sequences and exports stock signals. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-nam-factor-model](https://github.com/quantskills/skill-nam-factor-model) | Run reproducible cross-sectional factor experiments with a nam model, seed ensembles, OOS evaluation, and TopN backtests. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-pair-correlation](https://github.com/quantskills/skill-pair-correlation) | Computes and interprets asset-pair correlations, rolling relationships, and research uses. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-simons-pairs-trading](https://github.com/quantskills/skill-simons-pairs-trading) | Studies A-share pairs trading with cointegration, spreads, and execution constraints. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-statistical-arbitrage-time-series](https://github.com/quantskills/skill-statistical-arbitrage-time-series) | Builds statistical-arbitrage time-series research and produces traceable reports. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-tcn-factor-model](https://github.com/quantskills/skill-tcn-factor-model) | Run reproducible cross-sectional factor experiments with a tcn model, seed ensembles, OOS evaluation, and TopN backtests. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-time-series-analysis](https://github.com/quantskills/skill-time-series-analysis) | Diagnoses financial time series and produces analysis reports. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-time-series-analysis.png"><img src="assets/skill-time-series-analysis.png" width="260"></a> |
| [skill-timeseries-stat-arb](https://github.com/quantskills/skill-timeseries-stat-arb) | Time-series modeling suite combining ARCH/GARCH volatility forecasting and cointegration pairs-trading backtests with validation scripts. | modeling | — | — | pending maintainer review / no public endpoint |  |

### Investor Research Models（16）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-ah-share-relative-value-montior](https://github.com/quantskills/skill-ah-share-relative-value-montior) | Monitor FX-adjusted A/H premiums, historical extremes, dislocations, and daily cross-market price-discovery proxies. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-etf-flow-radar](https://github.com/quantskills/skill-etf-flow-radar) | 每日盘后 ETF 资金流雷达 —— 用户问「今天/最近 ETF 有什么异动」「ETF 资金流看下」「哪些 ETF 在被大量申购/赎回」「ETF 净申赎异动」类问题时触发。扫描主流权益 ETF，输出三类信号（净申赎异动 / 折溢价背离 / 连续多日大额同向），以「样式② 结构化播报」呈现给用户。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-gaetano-crux-capital-research-model](https://github.com/quantskills/skill-gaetano-crux-capital-research-model) | Uses public sources to structure research evidence and risks for photonics, optical-network, and AI-infrastructure companies. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-gaetano-crux-capital-research-model.png"><img src="assets/skill-gaetano-crux-capital-research-model.png" width="260"></a> |
| [skill-gao-shanwen-research-model](https://github.com/quantskills/skill-gao-shanwen-research-model) | Organizes, retrieves, and studies Gao Shanwen's public writings and articles. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-investment-decision](https://github.com/quantskills/skill-investment-decision) | Combines research evidence, valuation, and risk information into an auditable investment decision report. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-keynes-contrarian-investment](https://github.com/quantskills/skill-keynes-contrarian-investment) | Uses long-term expectations and contrarian analysis to identify optimism, pessimism, and value traps. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-kline-pattern-vision](https://github.com/quantskills/skill-kline-pattern-vision) | 用截图或只读 PandaData 行情识别股票/期货K线趋势结构、蜡烛线和候选图表形态，支持日线与1/5/10/15/30/60分钟线，输出证据、确认条件、失效条件和不确定性。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-lynch-peg-hunter](https://github.com/quantskills/skill-lynch-peg-hunter) | Screens and scores A-share growth stocks using Peter Lynch PEG valuation, earnings growth, cash-flow quality, and risk gates. | factor-screening | — | — | pending maintainer review / no public endpoint |  |
| [skill-munger-mental-model](https://github.com/quantskills/skill-munger-mental-model) | Applies a multidisciplinary mental-model framework to company investment research and judgment reports. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-performance-attribution](https://github.com/quantskills/skill-performance-attribution) | Use when an agent needs to attribute the returns of an A-share quant strategy or portfolio — decompose performance into Alpha/Beta/timing, Brinson allocation/selection/interaction effects by industry, and factor-return contributions (style factors, industry, residual Alpha). Outputs a unified AttributionReport (Markdown + JSON) with reconciliation checks. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-rotation-radar](https://github.com/quantskills/skill-rotation-radar) | 当需要分析市场状态、行业轮动、ETF 强弱排序、市场宽度、风格切换或战术配置信号时，使用此 skill。适用于 A 股、港股、美股和 ETF 池的行业轮动分析、risk-on/risk-off 状态识别、相对强弱排名、宽度确认、假突破过滤和轮动失效条件设计。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-serenity-research-model](https://github.com/quantskills/skill-serenity-research-model) | Reconstructs Serenity-style research logic from public X/Twitter evidence. | modeling | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-serenity-research-model.png"><img src="assets/skill-serenity-research-model.png" width="260"></a> |
| [skill-shortterm-mean-reversal](https://github.com/quantskills/skill-shortterm-mean-reversal) | Cost-aware A-share five-session cross-sectional return reversal research. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-tqx-data-research](https://github.com/quantskills/skill-tqx-data-research) | skill tqx research | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-trendline-breakdown-reversal](https://github.com/quantskills/skill-trendline-breakdown-reversal) | 计算A股日线下跌突破划线压力位反转因子，识别下破下降压力线后反转确认的个股；当用户提供交易日期、要求自动获取当日全市场A股行情、量化选股、因子研究或回测时使用。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-x-trader-builder](https://github.com/quantskills/skill-x-trader-builder) | Builds trader-specific research-model skills from public X/Twitter post data. | orchestration | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-x-trader-builder.png"><img src="assets/skill-x-trader-builder.png" width="260"></a> |

### Experiment Registry & Reproducible Research（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-quant-research](https://github.com/quantskills/skill-quant-research) | Guides quantitative research, backtest design, and statistical validation workflows. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-research-experiment-registry](https://github.com/quantskills/skill-quant-research-experiment-registry) | Registers quantitative experiments and audits their reproducibility evidence. | evaluation | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-07"></a>
<details>
<summary><strong>07 Research Validation & Quality</strong> — 23 assets, 1 with screenshots</summary>

### Lookahead & Data Leakage（2）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-backtesting-bias-avoidance](https://github.com/quantskills/skill-backtesting-bias-avoidance) | Builds look-ahead-safe backtests and audits leakage, survivorship, overfitting, costs, and out-of-sample checks. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-numerical-leak-check](https://github.com/quantskills/skill-numerical-leak-check) | Detects lookahead and data leakage in quantitative research workflows through numerical checks. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Survivorship Bias（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-survivorship-universe-auditor](https://github.com/quantskills/skill-survivorship-universe-auditor) | Audits point-in-time universe membership, identities, and delisting returns before backtests. | data-quality | — | — | pending maintainer review / no public endpoint |  |

### Walk-Forward & OOS（3）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-backtest-overfit](https://github.com/quantskills/skill-backtest-overfit) | Evaluates backtest overfitting and multiple-testing risk with DSR, PBO, purged cross-validation, and Harvey-Liu haircut. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-cta-parameter-generalization](https://github.com/quantskills/skill-cta-parameter-generalization) | Evaluates CTA parameter sharing, commodity grouping, and unseen-symbol/future-period generalization from exported backtest return panels. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-walk-forward-validator](https://github.com/quantskills/skill-walk-forward-validator) | Validates cross-sectional signals out of sample with purged and embargoed rolling windows. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Signal Stability（5）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-calendar-anomaly-scanner](https://github.com/quantskills/skill-calendar-anomaly-scanner) | Scans dated price changes for calendar anomalies using robust tests, bootstrap checks, and multiple-testing control. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-decay](https://github.com/quantskills/skill-factor-decay) | Analyzes decay in Rank IC, turnover, and bucket returns and estimates half-life. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-factor-drift-monitor](https://github.com/quantskills/skill-factor-drift-monitor) | Checks factor panels for drift, coverage, missing values, duplicates and distribution changes, with optional predictive degradation analysis; research only. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-e12-strategy-diversity](https://github.com/quantskills/skill-lsy-e12-strategy-diversity) | Detects AI-strategy homogeneity via four-channel similarity clustering and tests whether diversity constraints improve OOS portfolios. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-signal-stability-audit](https://github.com/quantskills/skill-signal-stability-audit) | Audits quantitative-signal stability across time and samples. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Forecast Calibration（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-forecast-calibration-audit](https://github.com/quantskills/skill-forecast-calibration-audit) | Audits probability-forecast calibration rather than sample ranking alone. | evaluation | — | — | pending maintainer review / no public endpoint |  |

### Numerical & Model Audit（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-factor-debug](https://github.com/quantskills/skill-factor-debug) | Provides a symptom, cause, and verification playbook for factor failures. | evaluation | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-factor-debug.png"><img src="assets/skill-factor-debug.png" width="260"></a> |

### Workflow Audit（10）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-backtest-assumption-check](https://github.com/quantskills/skill-backtest-assumption-check) | Use when an agent needs to independently audit the assumptions and biases behind a backtest / strategy code / research backtest report — execution timing and lookahead, trading costs, price limits and suspensions, survivorship bias, parameter freedom and multiple testing, data alignment and adjustment, turnover and capacity, benchmark and excess returns, and reporting transparency. Outputs a structured defect list (axis x evidence x severity x impact x fix). | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-constraint-stress-test](https://github.com/quantskills/skill-constraint-stress-test) | Evaluates trading safeguards in offline replay with duplicate input, prompt perturbation, missing quotes, and timeout retries. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-jev-history-replay](https://github.com/quantskills/skill-jev-history-replay) | Compares JEV watch conditions with historical replay offline and records differences in decisions, timing, entries, and exits. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-e05-strategy-gate](https://github.com/quantskills/skill-lsy-e05-strategy-gate) | Reviews six backtest risks, including look-ahead bias, overfitting and omitted costs, and reports whether the evidence supports release. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-e14-failure-memory](https://github.com/quantskills/skill-lsy-e14-failure-memory) | Records failed hypotheses and compares repeated work and false rejections with and without access to prior research. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-e17-ai-research-compute-scaling](https://github.com/quantskills/skill-lsy-e17-ai-research-compute-scaling) | Evaluates marginal quality gains vs. token costs across compute budget tiers (B0-B4) and validates stopping rules on holdout tasks. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-lsy-q15-ranking-flip-framework](https://github.com/quantskills/skill-lsy-q15-ranking-flip-framework) | Zero-dependency framework auditing whether strategy rankings flip or stay stable when moving from legacy rules to a unified benchmark. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-pandaai-workflow-audit](https://github.com/quantskills/skill-pandaai-workflow-audit) | Audits PandaAI workflow graphs, code, timing, parameters, and backtest-validation evidence. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-prompt-workflow-regression](https://github.com/quantskills/skill-prompt-workflow-regression) | Audits prompt and agent-workflow iterations locally by comparing repeated run records for quality, variability, latency, and cost regressions. | evaluation | — | — | pending maintainer review / no public endpoint |  |
| [skill-strategy-scoring](https://github.com/quantskills/skill-strategy-scoring) | Reviews strategy backtests across return quality, risk, stability, significance, robustness and capacity costs. | evaluation | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-08"></a>
<details>
<summary><strong>08 Information Search & Knowledge Analysis</strong> — 13 assets, 1 with screenshots</summary>

### News & Disclosures（6）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-announcement-scoring](https://github.com/quantskills/skill-announcement-scoring) | Uses rules and a language model to assess the direction and strength of A-share announcements and explain each score. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-disclosure-event-extractor](https://github.com/quantskills/skill-disclosure-event-extractor) | Turn unstructured A-share disclosure text from cninfo (巨潮) and the SSE/SZSE exchanges into a traceable, structured event table (监管问询/诉讼担保/重组/治理/ 停牌控制权变更/增减持/质押/业绩预告). Use when the user asks to scan A-share announcements, find 关注函/问询函/诉讼/停牌/易主 events, build an event table for factor or alert pipelines, or backtest disclosure events. Fills the information-search gap Pandadata does not cover. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-earnings-event-study](https://github.com/quantskills/skill-earnings-event-study) | Formal CAR event study around earnings/corporate events — abnormal returns, multi-window CARs, t-tests and sign tests, with sample and model disclosure; research only, no trading advice. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-earnings-season-tracker](https://github.com/quantskills/skill-earnings-season-tracker) | Scans earnings guidance, industry distributions, and qualified audit items during earnings seasons. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [skill-fin-news](https://github.com/quantskills/skill-fin-news) | Aggregates financial headlines and market data to select headlines and draft analysis articles. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-news-sentiment-analyst](https://github.com/quantskills/skill-news-sentiment-analyst) | Collects, verifies, and analyzes A-share financial-news sentiment for research reports. | modeling | — | — | pending maintainer review / no public endpoint |  |

### Institutional Research（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-institutional-research-tracker](https://github.com/quantskills/skill-institutional-research-tracker) | Monitors A-share institutional research activity, attention, and changes over time. | monitoring | — | — | pending maintainer review / no public endpoint |  |

### Event Calendar（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-disclosure-calendar](https://github.com/quantskills/skill-disclosure-calendar) | Compares A-share filing dates, earnings forecasts and preliminary results to flag delays and inconsistent disclosures. | monitoring | — | — | pending maintainer review / no public endpoint |  |

### Daily Review（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-daily-report](https://github.com/quantskills/skill-daily-report) | Aggregates cross-market prices, sectors, flows, and news into a daily Markdown review. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-market-daily-review](https://github.com/quantskills/skill-market-daily-review) | Generates Pandadata-based A-share after-close daily market review reports. | reporting | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-market-daily-review.png"><img src="assets/skill-market-daily-review.png" width="260"></a> |
| [skill-strategy-performance-report](https://github.com/quantskills/skill-strategy-performance-report) | Use when an agent needs to generate a periodic performance report for a LIVE A-share quant strategy — 日报/周报/月报/半年报/年报 or custom period — covering returns, risk, trade analysis, and position/turnover detail, with embedded visualizations. Outputs a self-contained offline HTML dashboard (interactive ECharts) plus Markdown + JSON. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [skill-trade-review](https://github.com/quantskills/skill-trade-review) | Trade review skill that turns trade records into attribution, pattern detection, per-trade review, and actionable advice. | reporting | — | — | pending maintainer review / no public endpoint |  |

### Document Extraction & Knowledge Organization（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-video-2-text](https://github.com/quantskills/skill-video-2-text) | Transcribes local audio and video to timestamped text with faster-whisper for review and subtitles. | reporting | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-09"></a>
<details>
<summary><strong>09 Quant Agents & Automation</strong> — 22 assets, 5 with screenshots</summary>

### Research Agent（6）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-cfe-ctd-irr](https://github.com/quantskills/agent-cfe-ctd-irr) | Reproduces CGB futures cheapest-to-deliver, implied repo, and net basis and examines financing and delivery-switch scenarios. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [agent-correlation-break-research](https://github.com/quantskills/agent-correlation-break-research) | Uses Pandadata price-series correlation changes to identify style shifts, diversification stress, and structural market moves. | monitoring | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/agent-correlation-break-research.png"><img src="assets/agent-correlation-break-research.png" width="260"></a> |
| [agent-feng-reverse](https://github.com/quantskills/agent-feng-reverse) | Tracks Weibo user "峰哥亡命天涯" (Feng Ge), a well-known A-share reverse indicator. Extracts stock/market opinions from his posts and generates contrarian trading signals. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [agent-investor-roundtable](https://github.com/quantskills/agent-investor-roundtable) | Orchestrates an A2A multi-agent research roundtable combining Buffett, Lynch, and Fisher fundamental lenses for A-share analysis. | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [agent-macro-driven-rotation](https://github.com/quantskills/agent-macro-driven-rotation) | Generates macro-driven industry-rotation research materials from clock phases, nowcasts, and valuation filters. | modeling | — | — | pending maintainer review / no public endpoint |  |
| [agent-world-model-scientist](https://github.com/quantskills/agent-world-model-scientist) | Recursive self-improving (RSI) cross-market causal world model scientist agent across US equities, commodities, and China A-shares using PandaData, surprise-driven causal graph reconstruction, and epistemic position sizing. | modeling | — | — | pending maintainer review / no public endpoint |  |

### Monitoring & Risk Agent（10）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-alpha-health-monitor](https://github.com/quantskills/agent-alpha-health-monitor) | Monitors Alpha factor outputs for timeliness, schema integrity, distribution drift, and recovery with auditable state logs. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [agent-alpha-portfolio-guardian](https://github.com/quantskills/agent-alpha-portfolio-guardian) | Multi-factor portfolio health guardian producing a health matrix, crowding alerts, retire/rebuild candidates, IC decay curves, and a research-only effectiveness backtest L4 page. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [agent-corporate-governance-scanner](https://github.com/quantskills/agent-corporate-governance-scanner) | Corporate governance scoring agent with 9-dimension risk scoring and evidence chains | reporting | — | — | pending maintainer review / no public endpoint |  |
| [agent-cross-market-event-radar](https://github.com/quantskills/agent-cross-market-event-radar) | Cross-market corporate event radar: aggregates A-share placement/unlock and earnings events with HK/US dividend, earnings, meeting, and IR events into a standardized daily dashboard. | monitoring | — | — | pending maintainer review / no public endpoint |  |
| [agent-crowding-risk-monitor](https://github.com/quantskills/agent-crowding-risk-monitor) | Monitors crowded-trade risk from Pandadata price, turnover, margin, and Dragon-Tiger heat evidence. | monitoring | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/agent-crowding-risk-monitor.png"><img src="assets/agent-crowding-risk-monitor.png" width="260"></a> |
| [agent-derivatives-skew-sentiment-monitor](https://github.com/quantskills/agent-derivatives-skew-sentiment-monitor) | Monitors derivatives sentiment from option implied volatility and underlying historical volatility. | monitoring | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/agent-derivatives-skew-sentiment-monitor.png"><img src="assets/agent-derivatives-skew-sentiment-monitor.png" width="260"></a> |
| [agent-earnings-surprise-hunter](https://github.com/quantskills/agent-earnings-surprise-hunter) | 财报季 Surprise/暴雷猎手 Agent。获取财报预告、一致预期、审计意见，计算偏离度并生成分析报告。支持A股/港股/美股。 | reporting | — | — | pending maintainer review / no public endpoint |  |
| [agent-intraday-rl-timing](https://github.com/quantskills/agent-intraday-rl-timing) | Research-only RL lab for intraday timing on minute bars: Gym env, baseline policies, leakage-aware walk-forward train/eval. No live orders. | reporting | — | — | pending maintainer review / no public endpoint |  |
| [agent-market-regime-monitor](https://github.com/quantskills/agent-market-regime-monitor) | Monitors market regimes from Pandadata index breadth, volatility, and funding evidence. | monitoring | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/agent-market-regime-monitor.png"><img src="assets/agent-market-regime-monitor.png" width="260"></a> |
| [agent-quant-failure-triage](https://github.com/quantskills/agent-quant-failure-triage) | Triages A-share strategy or factor deterioration with layered counterfactuals, retraining criteria, and review evidence. | risk | — | — | pending maintainer review / no public endpoint |  |

### Trading Execution Agent（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-ssquant](https://github.com/quantskills/agent-ssquant) | SSQuant Agent workflow for futures strategies, data services, CTP gates, and Chinese backtest reports. | execution | — | — | pending maintainer review / no public endpoint |  |

### Workflow Orchestration Agent（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-for-liangshuyuan-tasks](https://github.com/quantskills/agent-for-liangshuyuan-tasks) | Multi-agent collaboration framework for Liangshuyuan tasks, organizing quantitative tools, build workflows, and task roles. | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [agent-future-trading](https://github.com/quantskills/agent-future-trading) | Multi-agent futures research, strategy generation, backtesting, and research feedback workflow | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [agent-market-style-adaptive](https://github.com/quantskills/agent-market-style-adaptive) | Coordinates small-cap, global ETF, and low-volatility strategies by market regime, with research backtests and attribution. | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [agent-quantspace](https://github.com/quantskills/agent-quantspace) | AI-native quantitative research framework for reusable skills, strategy workflows, backtests, and reports. | orchestration | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/agent-quantspace.png"><img src="assets/agent-quantspace.png" width="260"></a> |

### Development & Review Agent（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-strategy-red-team](https://github.com/quantskills/agent-strategy-red-team) | Pre-release red team for futures strategies: searches plausible counterexamples, compares with a fixed stress list at equal budget, and regression-tests fixes; research only. | evaluation | — | — | pending maintainer review / no public endpoint |  |

</details>

<a id="cat-10"></a>
<details>
<summary><strong>10 Infrastructure & Templates</strong> — 6 assets, 1 with screenshots</summary>

### Skill Template（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-template](https://github.com/quantskills/skill-template) | Provides a template structure and instructions for QuantSkills skill projects. | orchestration | — | — | pending maintainer review / no public endpoint |  |

### Agent Template（1）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [agent-template](https://github.com/quantskills/agent-template) | Canonical template for portable QuantSkills agent projects. | orchestration | — | — | pending maintainer review / no public endpoint |  |

### Build & Release Tooling（4）

| Project | Bilingual summary | Primary stage | Inputs | Outputs | Interface status | Screenshot |
|---|---|---|---|---|---|---|
| [skill-jq-to-panda-converter](https://github.com/quantskills/skill-jq-to-panda-converter) | Converts JoinQuant strategy code into PandaAI JSON configurations runnable in backtests. | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [skill-pandaai-workflow-generator](https://github.com/quantskills/skill-pandaai-workflow-generator) | Generates importable PandaAI workflow JSON and embedded strategy or factor code from quant ideas. | orchestration | — | — | pending maintainer review / no public endpoint |  |
| [skill-quant-factor-skill-factory](https://github.com/quantskills/skill-quant-factor-skill-factory) | Batch-generates, validates, and packages framework-neutral OHLCV factor skills. | orchestration | — | — | pending maintainer review / no public endpoint | <a href="https://raw.githubusercontent.com/quantskills/quantskills/main/assets/skill-quant-factor-skill-factory.png"><img src="assets/skill-quant-factor-skill-factory.png" width="260"></a> |
| [skill-ssquant-trader-generator](https://github.com/quantskills/skill-ssquant-trader-generator) | Turns natural-language trading ideas into a reusable Trader Skill and delegates simulated deployment. | orchestration | — | — | pending maintainer review / no public endpoint |  |

</details>

## Infrastructure & community entry points

| Project | Link |
|---|---|
| .github | [https://github.com/quantskills/.github](https://github.com/quantskills/.github) |
| join | [https://github.com/quantskills/join](https://github.com/quantskills/join) |
| quantskills | [https://github.com/quantskills/quantskills](https://github.com/quantskills/quantskills) |
| registry | [https://github.com/quantskills/registry](https://github.com/quantskills/registry) |

---
## 🐼 PandaAI Community
<div align="center">
  <img src="assets/pandaai-community-qr.jpg" alt="PandaAI community QR code" width="220">
  <br>
  <sub>Scan to join the PandaAI community for QUANTSKILLS skills, agent workflows, and quant research.</sub>
</div>
<!-- CATALOG:END -->

## Maintenance and license

Maintained by [quantskills-GuoYJ](https://github.com/quantskills-GuoYJ) and the QuantSkills community. Each asset declares its own license; see this navigation repository's [LICENSE](LICENSE).
