<h1 align="center">Hey, I'm Eshanth 👋</h1>

<p align="center">
  <em>Systematic Trader · Finance @ UT Austin McCombs · Trader @ V2 Trading</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Systematic_Trading-1f6feb?style=flat-square&logo=tradingview&logoColor=white" />
  <img src="https://img.shields.io/badge/Markets-US_Equities_/_Futures-3776ab?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Stack-Python_/_C++_/_TS-22c55e?style=flat-square" />
  <img src="https://img.shields.io/badge/Mode-Build_in_public-f59e0b?style=flat-square" />
</p>

---

## 📊 GitHub at a glance

<p align="center">
  <a href="https://github.com/EshanthsaiVanam">
    <img alt="EshanthsaiVanam's GitHub streak"
         src="https://github-readme-streak-stats.herokuapp.com/?user=EshanthsaiVanam&theme=tokyonight&hide_border=true&card_width=420"
         height="180" />
  </a>
  <a href="https://github.com/EshanthsaiVanam">
    <img alt="Most used languages"
         src="https://github-readme-stats.vercel.app/api/top-langs/?username=EshanthsaiVanam&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&hide=shell&size_weight=0.5&count_weight=0.5"
         height="180" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/EshanthsaiVanam">
    <img alt="Contribution activity graph"
         src="https://github-readme-activity-graph.vercel.app/graph?username=EshanthsaiVanam&theme=tokyo-night&hide_border=true&area=true&radius=8" />
  </a>
</p>

---

## 🎯 What I'm Working On

Right now there are two main things eating my time, and they feed into each other:

- **AI Quantitative Research Assistant** — an AI-powered tool I'm building to accelerate the full systematic strategy development cycle. The whole point is to remove the steps where you can fool yourself: automated bias audits, out-of-sample validation, Monte Carlo stress testing, and a built-in prop firm simulator. I use this tool on my own strategies before they go anywhere near live capital.
- **Trading systematically on prop firms** — multi-strategy portfolio of uncorrelated systematic strategies (SPY/TLT and QQQ/TQQQ rebalancing systems, plus discretionary ES/NQ intraday). All of it goes through the same pipeline: research → backtest → forward test → live deployment. Bootstrapped Monte Carlo on every strategy before it touches a live account.

Outside of those, I also keep small public learning repos as a way to think out loud and have receipts for the patterns I keep using.

---

## 📦 Projects

### 🧠 AI Quantitative Research Assistant *(private)*

An end-to-end AI tool for systematic strategy development. Designed to compress the strategy research cycle by **60–75%** and surface the kinds of mistakes (overfitting, regime bias, look-ahead) that quietly kill live performance.

**What it does:**

- **Automated bias audit** — 45-item rubric that hard-gates a strategy before it can be promoted out of research
- **Out-of-sample validation** — auto-flags symptoms of overfitting (in-sample/OOS Sharpe drop, fold-by-fold variance, parameter sensitivity)
- **Monte Carlo stress testing** — 10,000 block-bootstrap paths to see the *distribution* of outcomes, not just the realized one
- **Prop firm simulator** — FTMO, The5ers, and full risk-rule sweeps (daily loss limits, max drawdown, profit targets) so you know if a strategy survives the funded-account math
- **Regime conditioning** — 9 regime templates so a strategy is checked across calm / stressed / trending / chop conditions, not just a single backtest window
- **Relationship validation** — statistical tests on the alpha hypothesis itself, not just the resulting equity curve

Status: actively under development.

### 💸 Prop Firm Empire *(private)*

A multi-strategy systematic trading portfolio of three uncorrelated strategies, run across multiple prop firm accounts for capital-efficient diversification.

| Strategy | Edge | CAGR | Sharpe | Trades |
|---|---|---|---|---|
| **SPY/TLT Rebalancing** | Exploits institutional end-of-month rebalancing flows between stocks and bonds | 16.4% | 1.44 | 275+ |
| **QQQ/TQQQ Rebalancing** | Targets end-of-day rebalancing of leveraged QQQ on ≥1% days | >23.86% | >1.12 | 800+ |
| **ES & NQ Futures Intraday** | Discretionary intraday using technical, fundamental, orderflow (volume profile, footprint, Bookmap) | — | ~1.67 | ~62% win rate, ~1.95 avg R/R |

Pipeline: research → backtest → forward test → live deployment, with bootstrapped Monte Carlo stress-testing across thousands of return paths and custom prop firm simulators that optimize pass time, cost, and expected value.

### 🧮 [algo-practice](https://github.com/EshanthsaiVanam/algo-practice)

Worked solutions to algorithmic problems in **Python, C++, Java, and TypeScript**. Each file includes problem description, approach, and complexity analysis. Good muscle-memory practice and a reference for when I forget which patience-sort variant solves LIS in O(n log n).

### 📈 [quant-resources](https://github.com/EshanthsaiVanam/quant-resources)

Curated reading list, paper summaries, glossary, learning path, and skepticism checklist for self-taught quantitative finance. Plus a few research notebooks (mean reversion, factor exposures, Black-Scholes Greeks). Built so I have one place to send people who ask "where do I start?"

### 🔬 quant-finance-lab *(private)*

A 5-project hands-on lab covering portfolio analytics, SMA backtester, options Greeks, Monte Carlo risk simulator, and an educational web page. Private while it iterates.

---

## 🛠 Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599c?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ed8b00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178c6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-f37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-f7df1e?style=for-the-badge&logo=javascript&logoColor=black" />
</p>
<p>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/SciPy-8caaee?style=for-the-badge&logo=scipy&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-ff4b4b?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=matplotlib&logoColor=white" />
  <img src="https://img.shields.io/badge/Plotly-3f4f75?style=for-the-badge&logo=plotly&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/React-61dafb?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/HTML5-e34f26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572b6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-f05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088ff?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007acc?style=for-the-badge&logo=visualstudiocode&logoColor=white" />
</p>

**Trading-specific tooling:** Volume profile, footprint charts, Bookmap, Level 2 / order flow, prop firm risk-rule simulators.

---

## 🔗 Connect

<p>
  <a href="https://eshanthsai-vanam.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-1f6feb?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
  <a href="https://www.linkedin.com/in/eshanthsaivanam/">
    <img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://x.com/EshuBeta">
    <img src="https://img.shields.io/badge/X_(Twitter)-000000?style=for-the-badge&logo=x&logoColor=white" />
  </a>
  <a href="https://www.youtube.com/@TheV2Trading">
    <img src="https://img.shields.io/badge/YouTube-ff0000?style=for-the-badge&logo=youtube&logoColor=white" />
  </a>
  <a href="https://www.instagram.com/eshanthsai_vanam/">
    <img src="https://img.shields.io/badge/Instagram-e4405f?style=for-the-badge&logo=instagram&logoColor=white" />
  </a>
  <a href="mailto:eshanth10@gmail.com">
    <img src="https://img.shields.io/badge/Email-d14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

<sub>Nothing here is investment advice. Trading is risky, systematic or otherwise — please do your own research.</sub>
