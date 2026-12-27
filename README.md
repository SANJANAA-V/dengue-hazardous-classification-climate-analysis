# 🦟 Dengue Risk & Climate Analytics Prototype (Academic Submission)

[![Platform](https://img.shields.io/badge/Modeling-Altair%20AI%20Studio%20%2F%20RapidMiner-0b2545?style=flat-square)](#)
[![Format](https://img.shields.io/badge/Dashboard-Single--File%20HTML%2FCSS%2FJS-0f766e?style=flat-square)](#)
[![Scope](https://img.shields.io/badge/Scope-Academic%20Competition%20Prototype-0284c7?style=flat-square)](#)
[![Live Demo](https://img.shields.io/badge/Live%20Dashboard-Netlify-13315c?style=flat-square)](https://dengue-hazardous-classification.netlify.app)

> **Competition & Methodology Note:** This is an academic/competition analytics prototype — **not** an official government portal and **not** affiliated with or endorsed by any ministry or public-health agency. Public reference links are provided for attribution only; local/derived CSV artifacts represent modeling experiments rather than live clinical surveillance.

---

## 📌 Project Overview

**Dengue Risk & Climate Analytics Prototype** combines lagged meteorological variables, district-level dengue records, and multi-branch machine learning workflows in **Altair AI Studio (RapidMiner)** to classify hazardous outbreak conditions, estimate case/mortality burdens, and surface anomaly candidates in an interactive, competition-ready dashboard.

```text
🌦️ Weather & District Data ──▶ 🔗 Lagged Feature Join (46 Features) ──▶ 🤖 RapidMiner 3-Branch Pipeline ──▶ 📊 Interactive Dashboard & Simulator
```

### Key Highlights
* **Civic-Style Academic UI:** High-contrast navy layout, wrapping section navigation (no horizontal overflow), print-ready report view, and sample CSV preview export.
* **Multi-Branch Modeling:** Combines hazard classification (`is_hazardous`), multi-target case/death modeling, and anomaly auditing (`anomalies_dl_final.csv`).
* **Offline-Safe Visuals:** Inline SVG charts for model accuracy vs. error, gains/runtime, lag timelines (`Wk -4` to `Wk 0`), class balance, and district risk snapshots.
* **Interactive Risk Simulator:** Lets reviewers test 28-day rainfall and lagged temperature sliders to inspect prototype risk tiers.

---

## 🗂️ Project Artifacts & Files

| File / Artifact | Type | Description |
| :--- | :--- | :--- |
| `index.html` | Dashboard | Self-contained single-file web dashboard (HTML/CSS/JS + inline SVG + simulator + CSV preview export). |
| `dengue_climate_analytics_deck.html` | Presentation | Competition slide deck summarizing problem framing, pipeline design, benchmarks, and takeaways. |
| `weather_daily.csv` | Input (Local) | Daily meteorological records aligned to district coordinates (rainfall, temperature, humidity, wind, pressure, LAI). |
| `dengue_events.csv` / `Final_data` | Input (Local) | Cleaned/compiled district-level dengue sheet used for project experimentation. |
| `studio_98.csv` / `merged_final.csv` | Derived (Local) | Merged dataset with lagged weather features (`rain_lag1-4`, `temp_lag1-4`, `humidity_lag1-4`, `rain_28d`) and cyclical month encodings. |
| `dengue_rm_acc_97.csv` | Artifact (Local) | RapidMiner Auto Model evaluation export supporting the benchmark summary. |
| `anomalies_dl_final.csv` | Output (Local) | Predicted vs. observed comparison artifacts used to flag outbreak anomalies. |
| `README.md` | Documentation | Judge-facing setup, methodology, attribution, and deployment guide. |

---

## 🧠 Problem Statement & Proposed Solution

### Problem
Vector-borne dengue surges rarely respond to same-day weather alone; transmission reflects multi-week incubation, breeding, and reporting lags across districts. Competition judges also look for transparent separation between raw public references, engineered features, and model roles.

### Proposed Solution
1. **Lag & Interaction Engineering:** Constructs 46-feature climate-lag and seasonal representations (including `rain_temp_index`) around the merged 528-row district modeling ledger.
2. **3-Branch RapidMiner Architecture:** Separates hazard classification from case/death burden estimation and joins predictions for anomaly review.
3. **Auditable Presentation Layer:** Pairs accuracy/error tables with a dedicated **What This Model Does** column so every algorithm's role is defensible during Q&A.

---

## 🔄 System Execution Flow

1. **Ingest & Align** — Load weather, dengue, and population inputs and align by district and date.
2. **Feature & Lag Join** — Build lagged climate windows and cyclical time features (`studio_98.csv` / `merged_final.csv`).
3. **Hazard Classification Branch** — Predict `is_hazardous` classes and probability gains.
4. **Cases & Deaths Branches** — Estimate expected case counts and mortality burden across branches.
5. **Anomaly & Dashboard Review** — Inspect `anomalies_dl_final.csv` outputs, charts, print report, and simulator in `index.html`.

---

## 📊 Datasets, Sources & Model Benchmarks

### Verified Reference Sources
* **Weather Reference:** [NASA POWER on Registry of Open Data on AWS](https://registry.opendata.aws/nasa-power/) (documentation: `https://power.larc.nasa.gov/docs/`)
* **Dengue Surveillance Reference:** [OpenDengue Data](https://opendengue.org/data.html)

> Local/derived files (`dengue_events.csv`, `Final_data`, `studio_98.csv`, `merged_final.csv`, `dengue_rm_acc_97.csv`, `anomalies_dl_final.csv`) are **not** published as standalone external download URLs here.

### Model Comparison Summary (RapidMiner Auto Model / Pipeline View)

| Model | Reported Accuracy / Error | What This Model Does (Role in Pipeline) |
| :--- | :--- | :--- |
| **Random Forest** | `97.4%` (`2.6%` error, Gains `102`) | Primary ensemble classifier capturing non-linear weather interactions. |
| **Gradient Boosted Trees (Multi-Target)** | `96.8%` (`3.2%` error) | Sequential boosting across cases and deaths branches to reduce residual error. |
| **Logistic Regression** | `96.7%` (`3.3%` error, Gains `86`) | Interpretable linear baseline for calibrated risk probabilities. |
| **Fast Large Margin** | `66.0%` (`34.0%` error) | Linear/margin benchmark for comparing thresholded decision boundaries. |
| **Support Vector Machine** | `34.0%` (`66.0%` error) | Margin baseline included for ablation and comparison notes. |

---

## 🚀 Deployment & Verification

### Deploy `index.html`
* **Netlify Drop:** Place `index.html` in a folder (e.g., `dengue-dashboard/`) and drag it onto Netlify Drop (or use **Drop new files** on an existing site).
* **GitHub Pages:** Upload `index.html` to a repository, open **Settings → Pages**, select your branch, and save.
* **Vercel:** Import the repository containing `index.html` for automatic deployments.

### Pre-Submission Checklist
* Open the live URL in an incognito window and verify zero horizontal scrollbar on the navigation bar.
* Confirm all inline SVG charts, the **What This Model Does** column, **Print Report**, and **Download Dataset CSV** (`dengue_sample_preview.csv`) work offline/online.
* Verify that your slides and exported CSV headers match the exact run you are defending.

---

## 💡 Use Cases & Conclusion

* **Academic & Competition Demos** — Clear ablation storytelling across linear baselines, ensembles, and anomaly checks.
* **Resource Prioritization Mockups** — Illustrative district triage workflows comparing rainfall/temperature regimes.
* **Reproducible Reporting** — Single-file delivery that works even under tight conference Wi-Fi.

This prototype shows how disciplined feature engineering, transparent model roles, and clean civic UI design can make climate-linked dengue analytics easier to audit without overstating real-world authority.

---

## ✍️ Author & Credits

* **Author:** SANJANAA V
* **Context:** Academic Competition Submission — Dengue Risk & Climate Analytics Prototype
