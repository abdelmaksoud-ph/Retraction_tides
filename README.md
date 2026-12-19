# 🌊 Retraction Tides

> *The tide of retractions rises and falls. In 2023 it surged. This repo asks, carefully, whether the ChatGPT wave is what moved it.*

A reproducible analysis of **44,639 retraction notices** issued between 2019 and 2026, measured against the ocean of works registered in Crossref — and a separate look at whether papers *published* after ChatGPT's release (30 Nov 2022) were retracted within fixed 12/24-month windows more or less often than earlier cohorts.

**The honest headline:** the tide rose in 2023, but the surge was mostly a single publisher's investigations (Hindawi), not an AI-assisted wave. Excluding Hindawi, the water level barely moved.

---

## ❓ The question

Did retraction rates change after the public release of ChatGPT on **2022-11-30**?

This study measures **temporal association only**. It cannot and does not claim causation: retraction notices lag publication by years, and no paper-level AI-use measure exists in these data.

---

## 📈 The tide, year by year

Retraction notices per year (bar ≈ 1,400 notices):

```
2019  ██          2,907
2020  ██          3,151
2021  ███         3,957
2022  ████        5,594
2023  ██████████ 13,377   ← the surge
2024  █████       6,523
2025  ████        6,042
2026* ██          3,088   ← Jan–Aug only
```

And the Hindawi share of those notices:

```
2019   1.5%
2020   1.7%
2021   1.1%
2022   6.3%
2023  72.3%   ← the surge is one publisher
2024  17.1%
2025   0.0%
2026*  0.0%
```

---

## 🔎 What the tide revealed

| Measure | All notices | Excluding Hindawi |
| --- | --- | --- |
| Pooled rate ratio, complete post years vs 2019–22 | **1.70** (1.67–1.74) | **1.03** (1.00–1.05) |
| ITS immediate level change at 2022-12 (IRR) | **2.24** (1.30–3.87) | **0.77** (0.56–1.04) |
| 24-month publication-cohort rate ratio | **0.47** (0.46–0.49) | **0.96** (0.93–1.00) |

- In 2023, **72%** of all notices came from Hindawi.
- The negative control (expressions of concern + corrections) moved the *other* way: IRR **0.37** (0.19–0.72) at the step.
- Shifting the step later (+6/+12/+18 months) *weakens* the effect (2.85 → 0.90 → 0.50), which is not the lagged signature you'd expect from an AI effect.
- Publication cohorts with a full 24 months of follow-up: **5.99** per 10,000 retracted pre-ChatGPT vs **2.83** for post cohorts — lower, not higher, and the gap nearly vanishes without Hindawi (**0.96**).

The 2023 crest is the Hindawi investigations coming ashore, not a ChatGPT tide.

---

## 🔀 Two ways to ask the same question

| Design | What it counts | What it can show | What it can't |
| --- | --- | --- | --- |
| **A. Notice-date activity** | Retraction *notices issued* per month/year ÷ works registered | How the retraction system behaved over time | Notices in Dec 2022 can't be about papers written with ChatGPT |
| **B. Publication-cohort exposure** | Papers *published* before/after Nov 2022, retracted within fixed 12/24 months | The population that could plausibly be affected | Follow-up, secular trends and publisher targeting confound it |

Both are in the notebook; both are reported above.

---

## 🖼️ Figures

| | |
| --- | --- |
| ![Annual notices stacked by Hindawi](materials/figure1_annual_stacked_hindawi.png) | ![Monthly notices, all vs excluding Hindawi](materials/figure2_monthly_all_vs_excl_hindawi.png) |
| **Fig 1** — Annual notices, stacked by publisher group | **Fig 2** — Monthly notices, all vs excluding Hindawi |
| ![Annual rates](materials/figure3_annual_rates.png) | ![24-month cohort](materials/figure4_cohort_24m.png) |
| **Fig 3** — Annual notices per 10,000 works | **Fig 4** — Retraction within 24 months by publication cohort |
| ![Monthly cohort](materials/figure5_monthly_cohort.png) | ![ITS excluding Hindawi](materials/figure6_its_excl_hindawi.png) |
| **Fig 5** — Monthly trend-adjusted cohort model | **Fig 6** — Interrupted time series, excluding Hindawi |
| ![Lag grid forest](materials/figure7_lag_grid_forest.png) | |
| **Fig 7** — Forest plot of the lag grid (+0/+6/+12/+18 months) | |

---

## ⚠️ What this is *not*

- **Not causal.** A step at 2022-12 is a temporal marker, not an AI-effect estimate.
- **Not an AI-content detector.** Nothing here identifies AI-generated text.
- **Not a complete survival analysis.** Cohort analyses use DOI-linked Retraction Watch records with fixed windows.
- **Not only journal articles.** The Crossref denominator counts *all* registered work types.
- **Not only editorial activity.** Notice-date rates measure editorial behaviour; those notices describe papers lagged years behind publication.

---

## 🗄️ Data

| Source | Use |
| --- | --- |
| **Retraction Watch Database** (Crossref GitLab export, retrieved 2026-12-19) | Retraction notices, expressions of concern, corrections |
| **Crossref REST API** (`basis=pub`, `work_type=all`) | Monthly/annual denominator of registered works |

Data-quality audit (`materials/data_quality_audit.csv`):

```
Retraction Watch records        74,813
Retraction records used         69,319
Control records (EoC + corr.)     5,327
Missing original DOI             5,890  (8.5%)
Missing publication date             0
Missing retraction date              0
Unique original DOIs            63,264
```

Notice types used: **69,319** retractions, **3,750** expressions of concern, **1,577** corrections, **167** reinstatements.

The raw `materials/retraction_watch.csv` is large (~66 MB) and `unique_retracted_papers_by_cohort.csv` is ~38 MB — mind your clone.

---

## 🗺️ Repo map

```
Retraction_tides/
├── Notebook.ipynb          # the whole pipeline, documented end to end
├── README.md
└── materials/
    ├── annual_results.csv                  # annual notices, rates, Hindawi share
    ├── monthly_analysis.csv                # monthly notices, denominators, rates
    ├── model_summary.csv                   # NB ITS + cohort models (C1–C3, N1–N6)
    ├── derived_effects_all_models.csv      # derived IRRs and intervals
    ├── its_lag_grid.csv                    # step at +0/+6/+12/+18 months
    ├── rate_ratio_tests.csv                # pooled pre/post rate ratios
    ├── publication_cohort_analysis.csv     # 12/24-month cohort rates by year
    ├── cohort_pooled_prepost.csv           # pooled cohort rate ratios
    ├── monthly_cohort_exposure.csv         # monthly cohort exposure table
    ├── unique_retracted_papers_by_cohort.csv
    ├── retraction_watch.csv                # raw Retraction Watch export
    ├── crossref_*.csv                      # cached Crossref denominators
    ├── data_quality_audit.csv              # audit of the notice data
    ├── notice_type_audit.csv               # notice-type counts
    ├── missing_doi_by_year_publisher.csv   # where DOIs are missing
    ├── january_check_*.csv                 # January-boundary checks
    ├── figure1–7*.png                      # the figures above
    ├── draft_methods_results.md            # methods + results in prose
    └── study_metadata.json                 # run metadata, versions, SHA-256s
```

---

## 🧪 Reproduce it

Open `Notebook.ipynb` in Jupyter and run it top to bottom. The pipeline caches Crossref responses, so reruns are cheap and deterministic.

Pinned environment (from `study_metadata.json`):

```
Python 3.12.3 · pandas 2.2.3 · numpy 2.1.0 · statsmodels 0.15.0
scipy 1.15.2 · matplotlib 3.10.0 · seaborn 0.13.2
```

Retraction file SHA-256: `42d1e52935f03ad6a6ffba7873a50587d25f0c9809dc7b5cb71ccef369741fee`

---

## 🌊 One-line summary

> The retraction tide did rise after ChatGPT's release date — but take Hindawi out of the water and the level barely changes. The wave in 2023 was a publisher's investigation surge, and these data cannot say AI caused anything.

*Temporal association only. Not causal. Not about AI-generated content.*
