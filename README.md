<div align="center">

# Chenhao Xi

**MS in Quantitative Finance Candidate · NYU Stern School of Business**

*Empirical Macro & Quantitative Research · Systems & Full-Stack Engineering*

[![Portfolio](https://img.shields.io/badge/Portfolio_%26_CV-wuyu233.cn-0071E3?style=flat-square)](https://wuyu233.cn)
[![Resume PDF](https://img.shields.io/badge/1--Page_CV-PDF-0F766E?style=flat-square)](https://wuyu233.cn/assets/files/Xi_Chenhao_CV_Macro_Research.pdf)
[![Email](https://img.shields.io/badge/Email-yeshiwuyu%40gmail.com-1B365D?style=flat-square)](mailto:yeshiwuyu@gmail.com)
[![Focus](https://img.shields.io/badge/Research-Macro_%7C_Quant_%7C_Cross--Market-2A7B88?style=flat-square)](#quantitative--macro-research)
[![Systems](https://img.shields.io/badge/Engineering-Swift_%7C_Python_%7C_Home_Automation-C8962E?style=flat-square)](#systems--product-engineering)

</div>

---

## About

I build reproducible empirical research pipelines across macro, FX, commodities, and China A-share equities—and engineer native macOS/iPadOS utilities and modular smart-home systems on the side. My work focuses on causal backtesting discipline, econometric rigor, and clean zero-bloat system design.

> **Live Interactive Portfolio & Step-by-Step Walkthroughs:** **[https://wuyu233.cn](https://wuyu233.cn)** · **[1-Page Resume PDF](https://wuyu233.cn/assets/files/Xi_Chenhao_CV_Macro_Research.pdf)**

---

## Quantitative & Macro Research

| Project | Focus | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[macro-usd-gold-cnh-research](https://github.com/yeshiwuyu233/macro-usd-gold-cnh-research)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=macro-gold) | Cross-Market Macro & Precious Metals | Endogenous Sup-F break (`2022-03-25`), China–US 10Y spread & USD/CNH transmission, exact 3-factor RMB gold decomposition, SGE Mainboard vs. Intl. Board premiums, dual-leg OOS hedging (`95.1%` 12W HE), and 13-page institutional PDF report. | `Python` · `Statsmodels` · `VAR/GIRF` |
| **[china-microcap-rotation](https://github.com/yeshiwuyu233/china-microcap-rotation)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=china-microcap) | China A-Share Style Rotation & Asset Allocation | Market Breadth + Active Order Flow backtest framework with `T → T+1 → T+2` signal-to-execution lag (`Dec 2013 – Apr 2026`, `10 bps` one-way cost; see [limitations](https://github.com/yeshiwuyu233/china-microcap-rotation#honest-limitations-research-disclaimer--license) incl. fixed-snapshot industry mapping): `Combined Rotation` backtest achieves `42.54%` CAGR (`1.62` Sharpe) and outperforms the `50/50` daily-rebalanced benchmark in `13/13` calendar periods (`2014–2026 YTD`, partial year for `2026`); illustrative `60% Rotation + 40% AU9999.SGE Gold` backtest reaches `1.79` Sharpe (`Rf = 2%`). Includes bilingual PDF reports & 21-slide deck. | `Python` · `Polars` · `Backtesting` |
| **[quant-platform-analyse-public](https://github.com/yeshiwuyu233/quant-platform-analyse-public)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=quant-platform) | Quant Research & Execution Replay Snapshot | Sanitized review-only source snapshot covering point-in-time CSI constituent screening, 6-state CFFEX (`IF/IC/IM`) futures timing replay, corporate-action & price-limit adjustments, and append-only pre-open signal journaling with dual-file SHA-256 verification. | `Python` · `Flask` · `Pandas` |

---

## Systems & Product Engineering

| Project | Focus | Highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[WuyuDisplay](https://github.com/yeshiwuyu233/WuyuDisplay)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=wuyu-display) | macOS & iPadOS Second-Display App | Open-source USB/Wi-Fi extended display for Mac & iPad built on ScreenCaptureKit and VideoToolbox—featuring touch, Magic Keyboard, Core Audio two-way sound, freeze/annotate, and live multi-region monitoring. | `Swift` · `ScreenCaptureKit` · `Core Audio` |
| **[home-atlas-ha](https://github.com/yeshiwuyu233/home-atlas-ha)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=home-atlas) | Modular Smart-Home Architecture | Production Home Assistant OS blueprint featuring a zero-build 3D interactive floorplan UI, TeslaMate cockpit with pure-stdlib PostgreSQL exporter, ESPHome Dooya curtain UART firmware, LocalTuya 5.2.3 patches, and Apple HomeKit tuning. | `JavaScript (ESM)` · `Python` · `ESPHome` |
| **[ai-prediction](https://github.com/yeshiwuyu233/ai-prediction)**<br>[Interactive Walkthrough ↗](https://wuyu233.cn/project.html?id=ai-prediction) | Consumer AI Product Specification | Open-source MVP design and architecture blueprint for *AI Prediction Arena*, a Chinese-first virtual-credit event prediction game with multi-persona LLM analysis. | `Product Spec` · `Architecture` |

---

## Technical Stack

- **Quantitative & Data:** Python (`Polars`, `Pandas`, `NumPy`, `Statsmodels`, `SciPy`, `Matplotlib`), SQL / PostgreSQL, Econometrics (Sup-F, HAC OLS, VAR / GIRF / FEVD), Causal Backtesting & Execution Simulation.
- **Systems & Applications:** Swift (`ScreenCaptureKit`, `VideoToolbox`, `Core Audio`), JavaScript (Zero-Build ES Modules / Web Components), Flask, Home Assistant OS, ESPHome / ESP32-C3, Git & Linux.
