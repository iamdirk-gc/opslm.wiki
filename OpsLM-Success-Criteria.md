Decided November 3, 2026, before any results exist. Owner: Nicole. Decision IDs X-28 to X-32 in [[Decisions for the Project Owner]].

The release is a success even if the answer is "the small model is not competitive yet," as long as results are judged against these targets.

## Headline metric

**False-match rate:** how often a system says two facts are the same when they are not. It is the costly error, because a wrong merge silently corrupts downstream analysis.

Reported alongside it:

- **Macro-F1:** label accuracy averaged across the four labels, each weighted equally ([see below](#how-macro-f1-is-calculated)).
- **Cost per 1,000 pairs.**

## 1. The benchmark is trustworthy

All of these must hold:

- At least **150 labeled holdout cases** from the 9 holdout companies.
- The two reviewers **agree on at least 80%** of the overlap cases before adjudication.
- Extraction is **at least 95% correct** on the hand-checked fact sample.

## 2. A small model is competitive with the frontier model

All of these must hold:

| | Target |
|---|---|
| **Quality** | Macro-F1 within 5 points of the frontier model |
| **Safety** | False-match rate at most 5%, and no more than 2 points above the frontier model |
| **Cost** | At most 20% of the frontier model's cost per 1,000 pairs (5x cheaper) |
| **Speed** | p95 latency no slower than the frontier model |

**How self-hosted cost is measured:** GPU-hours at a published hourly price, at a stated volume (for example 100,000 pairs a month), so idle time at benchmark scale does not distort the comparison.

## 3. Fine-tuning is worth it

The go/no-go decision is made on **November 23**, after the baselines.

- **Go** if the untuned small model meets the cost target but misses the quality or safety target. That is the gap fine-tuning could close.
- **No-go** if it already meets every target (nothing to fix), or if it misses on cost (fine-tuning will not fix that).
- **Fine-tuning worked** if it improves macro-F1 by at least 5 points over the untuned small model and lowers the false-match rate.

## Reporting rule

Every number is reported with its confidence interval, and a difference is claimed only when the intervals support it. With 150 to 200 cases, differences under about 5 points are close to noise.

## How macro-F1 is calculated

**F1 for one label**, for example conflicting. Suppose the holdout has 20 truly conflicting pairs, and the system labels 15 pairs as conflicting, 12 of them correctly:

- **Precision** (of the pairs it called conflicting, how many were): 12 / 15 = 0.80
- **Recall** (of the truly conflicting pairs, how many it caught): 12 / 20 = 0.60
- **F1** (harmonic mean of the two): 2 × 0.80 × 0.60 / (0.80 + 0.60) = 0.69

**Macro-F1** is the plain average of the four labels' F1 scores:

| Label | F1 |
|---|---|
| Equivalent | 0.92 |
| Related but different | 0.85 |
| Conflicting | 0.69 |
| Insufficient evidence | 0.50 |
| **Macro-F1** | **0.74** |

Every label counts equally, so a system cannot score well by doing only the common, easy label (equivalent) right. "Within 5 points" means: if the frontier model scores 0.80, the small model needs at least 0.75.
