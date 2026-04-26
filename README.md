# Voluntrack Platform Usability Study

Quantitative usability study comparing **two iterations of the Voluntrack
volunteer-management platform** — a single-modal (text-only) interface and a
multi-modal (text + voice) interface. Each clinician evaluated both interfaces
in a within-subjects design and rated them on the **System Usability Scale
(SUS)**.

The analysis answers two operational questions:

1. Does the multi-modal interface produce measurably higher usability than the
   single-modal interface?
2. How many participants does a follow-up A/B test need to detect a targeted
   lift in task-completion rate?

## Key findings

- **Multi-modal interface significantly preferred.** Paired t-test on SUS
  scores returns **p = 0.00082** — well below α = 0.05 — and the multi-modal
  mean is both higher and tighter than the single-modal mean.
- **Sample size for follow-up study: ~78 participants total** (39 per arm)
  to detect a 50 % → 80 % task-completion rate lift at α = 0.05 with 80 %
  power, derived via Monte Carlo simulation (10 000 iterations per candidate
  sample size).

## Methods

| Analysis | Why |
|---|---|
| Side-by-side boxplots with 95 % CI error bars | Visualise both spread and estimation precision |
| Paired t-test on SUS scores | Each clinician rates both interfaces — paired design controls for person-level variation |
| Monte Carlo power simulation (`rbinom` + `prop.test`) | Empirically size the follow-up study without distributional assumptions beyond the binomial |

## Repository layout

```
.
├── voluntrack_usability_analysis.Rmd   ← R Markdown analysis (knit to PDF)
├── main_sheet_sus_with_scores.csv      ← clinician × interface SUS scores
└── README.md
```

## Run it

```r
# In RStudio: open the .Rmd and click "Knit"
# Or from R console:
rmarkdown::render("voluntrack_usability_analysis.Rmd")
```

Requires R packages: base R only (no extra installs needed).
