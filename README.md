# CorrelaLab Pro Studio

**Interactive 2D & 3D Scatter Plot, Correlation, Multiple Regression & Biostatistics Studio**

[![Launch Live App](https://img.shields.io/badge/Launch_Live_App-CorrelaLab_Pro_Studio-22d3ee?style=for-the-badge)](https://sandeepxphere.github.io/Correlab/)
[![HTML5](https://img.shields.io/badge/HTML5-Canvas_HiDPI-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://sandeepxphere.github.io/Correlab/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B_Engine-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://sandeepxphere.github.io/Correlab/)
[![Made by Sandeep](https://img.shields.io/badge/Made_by-Sandeep-34d399?style=for-the-badge)](https://www.instagram.com/sandeepxphere)

> **Live Application:** [https://sandeepxphere.github.io/Correlab/](https://sandeepxphere.github.io/Correlab/)  
> **Zero Installation:** Runs directly in any mobile, tablet, or desktop web browser with instant offline-capable computation.

---

## Table of Contents

1. [About the Project](#about-the-project)
2. [Who It Is Built For](#who-it-is-built-for)
3. [Complete 8-Tab Workspace Architecture](#complete-8-tab-workspace-architecture)
4. [Statistical & Mathematical Engine](#statistical--mathematical-engine)
5. [2D & 3D Visualization & Diagnostic Suite](#2d--3d-visualization--diagnostic-suite)
6. [Curated Scientific Datasets & Paradox Traps](#curated-scientific-datasets--paradox-traps)
7. [Export, Theme & Customization Studio](#export-theme--customization-studio)
8. [How to Use the Live App](#how-to-use-the-live-app)
9. [Privacy, Consent & Data Security](#privacy-consent--data-security)
10. [Repository Structure](#repository-structure)
11. [Author & Connect](#author--connect)

---

## About the Project

**CorrelaLab Pro Studio** is a comprehensive, browser-based statistical visualization and analytical workbench built to bridge textbook theory and research-grade data analysis. Instead of treating correlation and regression as static numbers, CorrelaLab lets students, educators, and researchers manipulate observations in real time across **2D plots and 3D interactive cubes**, test statistical assumptions with formal hypothesis tests, generate step-by-step worked solutions, and practice with auto-graded drills.

### Core Design Pillars
- **Adaptive Knowledge Depth:** Switch seamlessly between **Foundational**, **Undergraduate (UG)**, **Master's**, and **PhD** complexity levels to reveal or simplify advanced overlays, diagnostics, and equations.
- **High-Scale Performance:** Renders crisp HiDPI vector graphics for standard datasets and automatically switches to **2D Density Rasterization** for large synthetic datasets (`10,000` to `100,000+` observations) without browser lag.
- **Numerical Rigor:** Uses **Householder QR decomposition**, exact **Student-*t* quantiles**, **Breusch–Pagan**, **Jarque–Bera**, and **Nested *F*-tests**, verified against SciPy and NIST reference benchmarks.

---

## Who It Is Built For

| Audience | How CorrelaLab Helps |
| :--- | :--- |
| **Foundational & High-School Learners** | Visualizes positive, negative, and zero correlation with quadrant centroids, residual droplines, SSE residual squares, and plain-language D-F-S-O (Direction, Form, Strength, Outliers) summaries. |
| **Undergraduate (UG) Students** | Provides a 10-mode step-by-step Question Solver with raw-score summation tables, tie-corrected Spearman ranks, OLS equations, and an auto-graded Practice Arena. |
| **Master's & Postgraduate Researchers** | Delivers 3D multiple regression planes, partial/semi-partial correlations, Variance Inflation Factors (VIF), Theil–Sen robust lines, LOESS smoothing, and multi-model AIC/BIC comparison. |
| **Biomedical, Clinical & Lab Analysts** | Includes built-in datasets for BMI vs. Blood Pressure, Glucose vs. HbA1c, Drug Dose-Response, Enzyme Kinetics, Toxicology, and direct CSV/JSON import with APA & LaTeX citation export. |

---

## Complete 8-Tab Workspace Architecture

### 1. Workspace (Interactive Plotting & Data Studio)
- **Dataset Presets & Unlimited *n* Generator:** Load 35+ curated scientific datasets or generate reproducible synthetic datasets (`Mulberry32` seeded PRNG) with custom sample size *n*, target *r*, and noise spread *σ*.
- **Axis & Series Naming:** Customize chart titles, X/Y/Z axis names, measurement units, and subgroup legend labels.
- **Axis Transformations:** Apply `Log₁₀(X)`, `Log₁₀(Y)`, `Log–Log`, `Square-Root (√)`, `Z-Score Standardization`, or `Rank Transform` in one click.
- **Dedicated Data Editor:** Filter rows (All, Outliers, High Leverage, or by Subgroup), sort by any axis or residual magnitude, add/duplicate/delete points, inject outliers, trim flagged outliers, add Gaussian jitter, normalize to `[0, 1]`, or paste/upload CSV/TSV files.
- **Quick Prediction & Audit:** Compute point predictions `ŷ` with exact **95% Confidence Intervals** and **95% Prediction Intervals**, automatic interpolation vs. extrapolation warnings, and a real-time assumption quality meter.

### 2. Scientific Workbench
- **Complete Correlation Suite:** Computes Pearson *r* (with Fisher-*z* 95% CI), Spearman *ρ*, Kendall *τ*b, Distance Correlation (`dCor`), 5% Winsorized robust *r*, Partial Correlation `r_{XY·Z}`, Cosine Similarity, and Shannon Mutual Information (bits).
- **Multi-Model Regression Comparison Matrix:** Evaluates **OLS Linear**, **Theil–Sen Robust**, **Orthogonal (Deming PCA)**, **Quadratic (QR Deg 2)**, **Cubic (QR Deg 3)**, **Logarithmic**, **Exponential**, and **Power-Law** models side-by-side using `R²`, `RMSE`, `MAE`, `AIC`, and `BIC`.
- **Pairwise, Partial & VIF Matrix:** Color-coded `X · Y · Z` correlation matrix with first-order partial correlations and multicollinearity diagnostics.
- **Non-Parametric Bootstrap CI Simulator:** Runs `500`, `1,000`, or `2,000` empirical bootstrap resamples to plot the sampling distribution of *r* and compute empirical 95% confidence intervals without normality assumptions.
- **Power Analysis & Fisher-*z* Comparator:** Calculates required sample size *n* for target `|r|`, `α`, and statistical power, and tests whether two independent correlations (`r₁` vs. `r₂`) differ significantly.
- **Formal Assumption Tests & Validation Suite:** Displays exact *p*-values for Student-*t*, Koenker Breusch–Pagan, Jarque–Bera, and Nested *F*-tests alongside an automated **15-point SciPy/NIST benchmark verification suite**.

### 3. Question Solver (10 Step-by-Step Modes)
Generates complete worked solutions with formatted mathematical equations and summation tables:
1. **Pearson's Correlation (*r*) & Covariance** (raw-score summation table & substitution)
2. **Spearman's Rank Correlation (*ρ*)** (automatic tie detection & tie-correction factor)
3. **Simple Linear Regression (`Y on X` & `X on Y`)** (normal equations & centroid intersection)
4. **Forward & Inverse Prediction** (point estimate, exact 95% CI, and 95% PI)
5. **Coefficient of Determination (`R²`) & ANOVA** (`SST = SSR + SSE` decomposition)
6. **Hypothesis Test for Correlation (`H₀: ρ = 0`)** (*t*-statistic, *F*-statistic, exact *p*-value, Fisher-*z* CI)
7. **3D Multiple Regression & Partial Correlation** (`Ŷ = b₀ + b₁X + b₂Z`, `r_{XY·Z}`, and VIF)
8. **Outlier, Leverage & Cook's Distance Diagnostics** (row-by-row `hᵢᵢ`, `zᵢ`, and `Dᵢ` audit)
9. **Robust Theil–Sen, Distance Correlation (`dCor`) & AIC/BIC Winner**
10. **Statistical Power, Required Sample Size & Fisher-*z* Derivation**

### 4. Practice Arena
- Generates randomized, interactive problems across **Foundational**, **UG**, **Master's**, and **PhD** tiers covering Scatter Diagnosis, Pearson's *r*, Spearman's *ρ*, Linear Regression, `R²` Variance Decomposition, and Hypothesis Testing.
- Includes inline mini-scatter previews, hints, partial-credit grading (`0–4` marks), streak tracking, and 1-click loading of any practice problem into the main Visualizer.

### 5. Full Analysis Dashboard
- **D-F-S-O & Assumption Audit:** Summarizes Direction, Form/Linearity, Strength, Outliers/Cook's *D*, Homoscedasticity, and Durbin–Watson autocorrelation.
- **Publication Narratives:** Generates both a plain-English analytical summary and a formatted **APA-style statistical report**.
- **Complete Univariate & Bivariate Tables:** Full descriptive statistics (`n`, Mean, Median, SD, Variance, IQR, Min, Max, Skewness, Kurtosis) for `X`, `Y`, and `Z`.

### 6. Reference & Global Finder
- Searchable encyclopedia covering every tool, regression formula, below-graph diagnostic plot, aspect ratio, theme control, and statistical trap with 1-click jump navigation.

### 7. My Dashboard (Personal Progress & Cross-Device Save)
- Displays your personal session timer, action velocity sparkline, feature breakdown, and saved project snapshots.
- **Optional Permanent Account:** Create a personal **User ID & Password** to save and restore your projects across any phone or computer.

### 8. Owner Control Center
- Server-verified administrative dashboard for monitoring aggregate platform usage, daily activity trends, and exporting global analytics reports (`.xls`, `.pdf`, `.csv`, `.json`).

---

## Statistical & Mathematical Engine

| Category | Implemented Methods & Formulas |
| :--- | :--- |
| **Linear & Rank Correlation** | Pearson *r*, Fisher-*z* 95% CI, Spearman *ρ* (exact mid-rank tie handling), Kendall's *τ*b |
| **Non-Linear & Robust Measures** | Distance Correlation (`dCor`), Shannon Mutual Information (bits), Cosine Similarity, 5% Winsorized *r*, Theil–Sen Median Slope, Orthogonal (Deming PCA) Regression |
| **Multivariate & Polynomial** | Householder QR Multiple Regression (`Ŷ = b₀ + b₁X + b₂Z`), Standardized Quadratic & Cubic Polynomials, First-Order Partial Correlations (`r_{XY·Z}`), Semi-Partial Correlations, Variance Inflation Factor (`VIF`) |
| **Formal Hypothesis Tests** | Two-tailed Student-*t* (`df = n - 2`), Exact Student-*t* Inverse Quantiles (`tInv`), Koenker Studentized Breusch–Pagan (`χ²₁`), Jarque–Bera Normality (`χ²₂`), Nested Quadratic *F*-Test (`F_{1, n-3}`), Durbin–Watson (`DW`) |
| **Influence & Outlier Diagnostics** | Hat Matrix Leverage (`hᵢᵢ`), Internally & Externally Studentized Residuals (`rᵢ`, `tᵢ`), Cook's Distance (`Dᵢ` with `4/n` threshold), With-vs.-Without Outlier Comparison |

---

## 2D & 3D Visualization & Diagnostic Suite

- **2D View Modes:** Standard Scatter, 2D Density Heatmap, Bubble (Size = Z), and Bubble (Size = Cook's *D*).
- **2D Color Encodings:** Subgroup, Z-Value Gradient, Residual Magnitude `|eᵢ|`, Leverage `hᵢᵢ`, and Quadrant (`Q1–Q4`).
- **2D Aspect Ratios:** Auto Fluid, `1:1` Square, `4:3` Academic, `16:9` Widescreen, `16:10` Studio, `3:2` Publication, `2:1` Panoramic, `1.618:1` Golden Ratio, `3:4` Portrait, `9:16` Vertical Mobile, and `1:1` Equal Data Units.
- **Interactive 2D Tools:** Mouse-wheel zoom, drag pan, `+ Add Point` click mode, 2-point Distance & Slope Ruler (`Measure`), coordinate crosshair, `Swap X↔Y`, `Auto-Best Fit`, and `Shift+Click` point deletion.
- **3D Interactive Cube:** Drag-to-orbit rotation, 7 camera angle presets (*Isometric, Opposite Iso, XY Top, XZ Front, YZ Side, Horizon, Bird's-Eye*), Perspective/Orthographic toggle, Auto-Orbit, 3D Regression Plane, Wall Shadows (`XY/XZ/YZ`), 3D Residual Droplines, and PC1 Vector.
- **5 Below-Graph Diagnostic Sub-Plots:**
  1. **Residuals vs. Fitted**
  2. **Normal Q-Q Plot**
  3. **Cook's Distance Bar Chart**
  4. **Scale–Location Plot** (`√|Std Residual|` vs. Fitted)
  5. **Leverage vs. Standardized Residual**

---

## Curated Scientific Datasets & Paradox Traps

CorrelaLab ships with **35+ built-in datasets** across 6 domains:
- **3D Multivariate Studies:** Study Hours & Sleep vs. Exam Score, Age & BMI vs. Serum Cholesterol, Temp & Pressure vs. Reaction Yield, Rainfall & Fertilizer vs. Crop Yield, Exercise & Diet vs. Longevity Index.
- **Classic Correlation Patterns:** Perfect Positive (`r = +1`), Strong/Moderate/Weak Positive, Uncorrelated Random Cloud (`r ≈ 0`), Weak/Strong/Perfect Negative (`r = -1`).
- **Diagnostic Traps & Paradoxes:** **Anscombe's Quartet (Sets I–IV)**, **Simpson's Paradox** (2 subgroups & 3 cohorts), Curvilinear Enzyme Activity vs. pH, Harmonic Sine Wave (`dCor` detection), Single Extreme Outlier Distortion, Bimodal Clusters, Heteroscedastic Funnel, and Range Restriction Trap.
- **Biomedical & Clinical:** BMI vs. Systolic BP, Resting HR vs. VO₂ Max, Fasting Glucose vs. HbA1c, Drug Dose vs. Receptor Binding, Arsenic Exposure vs. Mortality, Antibiotic Conc. vs. Bacterial CFU, Sleep vs. Cortisol, Altitude vs. Hemoglobin, Serum Vitamin D vs. BMD.
- **Physics & Chemistry:** Hooke's Law, Boyle's Law, Radioactive Decay, Arrhenius Kinetics.
- **Climate, Economics & Sports:** Atmospheric CO₂ vs. Temp Anomaly, GDP per Capita vs. Life Expectancy, Cricket T20 Strike Rate vs. Season Runs, Ad Spend vs. Revenue, Urbanization vs. Renewable Grid Share.

---

## Export, Theme & Customization Studio

- **Granular Save & Share Studio:** Choose exact components (*Main Chart, Diagnostic Plot, KPI Header, Full Stats Tables, Model Matrix, D-F-S-O & APA Narrative, Raw Dataset, Theme Config*) and export as:
  - **1× / 2× / 3× Retina PNG**
  - **Printable PDF Report**
  - **Multi-Sheet Excel Workbook (`.xls`)**
  - **CSV Dataset**
  - **JSON Project Bundle** (re-importable anytime)
  - **APA & LaTeX Citations** or **Shareable Project URL**
- **Theme & Backdrop Studio:**
  - **8 Curated Scientific Themes:** *Cosmic Slate, Glacial Light, Bio-Lab, Astrolabe, Monograph, Oceanic, Solar Obsidian, Botanical*.
  - **Unlimited Custom Theme Builder:** Adjust Page, Surface, Canvas, Primary, Secondary, and Text colors with Brightness, Hue, and Glass Transparency sliders, plus save custom themes.
  - **14 Procedural Scientific Backgrounds + Custom Image Upload:** *Observatory Astrolabe, Constellation Network, Isometric 3D Lattice, Coordinate Blueprint, DNA Helix & Hex Lattice, Cellular Voronoi Mosaic, Gaussian Bell Curves, Lissajous Phase Curves, Wave Interference, Spectral Aurora, Neural Synapse Mesh, Topographic Contours, Polar Radar, Instrument Circuitry*.

---

## How to Use the Live App

1. Open **[https://sandeepxphere.github.io/Correlab/](https://sandeepxphere.github.io/Correlab/)** in Chrome, Safari, Edge, or Firefox on mobile or desktop.
2. Enter your display name, review the **Privacy & Activity Notice**, check the consent box, and click **Agree & Continue to CorrelaLab**.
3. Pick a dataset from **1.1 Dataset Presets**, generate custom data in **1.2 Unlimited *n* Generator**, or paste/upload your own CSV in **3.1 Dedicated Data Editor**.
4. Toggle between **2D Plot** and **3D Cube** in the top bar, explore overlays below the stage, and switch across tabs **1–7** to run statistical tests, solve textbook problems, or export reports.

---

## Privacy, Consent & Data Security

- **Explicit Pre-Consent Gate:** No analytics or geolocation requests execute until a user reads the Privacy Notice and checks the consent box.
- **What Is Logged (With Consent):** Chosen display name/User ID, browser/device metadata, approximate city/region (via IP/timezone), referral source, datasets/edits entered, and solver/practice results—used solely to restore saved projects across devices and improve the educational tool.
- **Server-Side Security:** Owner credentials and user password hashes are verified strictly on the server; no administrative passwords or other users' records exist in `index.html`.
- **User Best Practices:** Users are advised never to enter sensitive personal information into datasets and never to reuse personal Google or banking passwords when creating a study ID.

---

## Repository Structure

```text
Correlab/
├── index.html   # Complete self-contained CorrelaLab Pro Studio web application
└── README.md    # Full project documentation, mathematical reference & usage guide
