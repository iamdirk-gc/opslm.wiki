Draft v0.4, November 3, 2026. Spec and review: Nicole. Generator: Gerry (task 3.1).

Changes since v0.3 (Oct 12): the November 3 labeling decisions that affect synthetic cases (section 3), the split rule's wording, and the coverage grid's new due date (Nov 6).

## 1. Purpose

Synthetic data supplies volume for training and targeted stress tests. Real documents supply truth and measurement.

Headline benchmark results come only from the real holdout set. Any synthetic test slice is reported separately and labeled as synthetic.

Synthetic cases test reconciliation only: they start from known facts, so they say nothing about extraction quality. End-to-end results come from real documents.

## 2. How synthetic data relates to the real documents

| | Real documents | Synthetic cases |
|---|---|---|
| **Role** | Benchmark, pattern source, reality check | Training volume and targeted hard cases |
| **Companies** | The 15 public companies in the source document set | Fictional companies only |
| **Source text** | 10-Ks, earnings releases, decks, letters, supplemental workbooks | Fictional snippets written by the generator in the same formats |
| **Labels** | Hand-labeled and adjudicated | Set by the generator before any text is written |
| **Used for** | Frozen holdout set; some training pairs from pattern companies | Training, dev, optional synthetic test slice |

**One-way flow:** real filings → patterns (wording, formats, definitions, value ranges, traps) → generator templates → synthetic cases. No real company names, figures or holdout wording appear in synthetic cases.

**Company split:** each source company is either **Holdout** (benchmark pairs only, never mined for templates) or **Pattern source** (mined for templates, may supply real training pairs). Both groups include subscription, lookalike and non-subscription companies. A trap that appears only at a holdout company can't be templated from that company's text; write it from the metric definitions instead.

**Reality check:** if a model scores well on synthetic test cases but clearly worse on real ones, the generator is too easy or too uniform. Find the missing patterns in the real documents and add them.

**Source document set:** one folder per company (10-K, Q4 earnings release for the same fiscal year, and the investor deck or its equivalent) with a `manifest.csv` recording each file's source URL, retrieval date and SHA-256 hash.

### The 15 source companies

Roles decided October 12, 2026. The split keeps subscription, partial-ARR, lookalike and non-subscription companies in both groups.

| Company | Ticker | Business model | Fiscal year end | Reports ARR? | Documents in the set | What it tests | Role |
|---|---|---|---|---|---|---|---|
| CrowdStrike | CRWD | Subscription security software | Jan 31 | Yes | 10-K FY2026, Q4 FY2026 release (deck not downloaded) | Fiscal year ends in January; ARR vs. subscription revenue; GAAP vs. non-GAAP operating income | Holdout |
| Zscaler | ZS | Subscription security software | Jul 31 | Yes | 10-K FY2026, Q4 FY2026 release, shareholder letter, supplemental workbook (xlsx) | July fiscal year end; ARR vs. billings vs. remaining performance obligations; spreadsheet source | Holdout |
| SentinelOne | S | Subscription security software | Jan 31 | Yes | 10-K FY2026, Q4 FY2026 release, Q4 earnings presentation | ARR vs. revenue; GAAP vs. non-GAAP margins | Holdout |
| Rapid7 | RPD | Subscription security software | Dec 31 | Yes | 10-K FY2025, Q4 2025 release, Q4 investor deck | ARR vs. revenue; adjusted EBITDA vs. net income | Holdout |
| Samsara | IOT | Subscription IoT software | 52/53 weeks, Saturday nearest Jan 31 | Yes | 10-K FY2026, Q4 FY2026 release, investor presentation, shareholder letter | ARR vs. revenue; 52/53-week fiscal year labeled a year ahead of the calendar | Holdout |
| PagerDuty | PD | Subscription software | Jan 31 | Yes | 10-K FY2026, Q4 FY2026 release, investor presentation | ARR vs. revenue; GAAP vs. non-GAAP | Holdout |
| Palo Alto Networks | PANW | Security hardware and subscriptions | Jul 31 | Partial (one segment) | 10-K FY2026, Q4 FY2026 release, earnings presentation, supplemental financials | Segment ARR related to but different from company revenue; product vs. subscription revenue | Holdout |
| Snowflake | SNOW | Consumption-based data platform | Jan 31 | No | 10-K FY2026, Q4 FY2026 release, investor presentation | Product revenue vs. total revenue; negative cases for ARR | Holdout |
| Uber | UBER | Marketplace (mobility and delivery) | Dec 31 | No | 10-K FY2025, Q4 2025 release, supplemental data, prepared remarks | Gross bookings vs. revenue; adjusted EBITDA; net income attributable vs. including noncontrolling interests | Holdout |
| Dropbox | DBX | Subscription software | Dec 31 | Yes | 10-K FY2025, Q4 2025 release, Q4 2025 and Q2 2026 investor presentations | Constant-currency ARR vs. reported; GAAP vs. non-GAAP operating margin | Pattern source |
| Sprout Social | SPT | Subscription software | Dec 31 | Yes | 10-K FY2025, Q4 2025 release, Q4 investor presentation | ARR vs. revenue; GAAP vs. non-GAAP operating income | Pattern source |
| Toast | TOST | Restaurant software and payments | Dec 31 | Yes, includes payments | 10-K FY2025, Q4 2025 release, prepared remarks | ARR built from subscription and payments fees (definition mismatch); adjusted EBITDA | Pattern source |
| DigitalOcean | DOCN | Usage-based cloud infrastructure | Dec 31 | Lookalike (revenue run-rate) | 10-K FY2025, Q4 2025 release, Q4 earnings presentation | "ARR" calculated as quarterly revenue × 4; adjusted EBITDA; net income attributable to common stockholders | Pattern source |
| Airbnb | ABNB | Marketplace (travel) | Dec 31 | No | 10-K FY2025, Q4 2025 release, shareholder letter | Gross booking value vs. revenue; adjusted EBITDA vs. net income | Pattern source |
| Shake Shack | SHAK | Restaurants | 52/53 weeks, last Wednesday of December | No | 10-K FY2025, Q4 2025 release, shareholder letter, preliminary Q4 update (January) | Net income attributable vs. including noncontrolling interests; preliminary vs. final results; adjusted EBITDA vs. Shack-level operating profit | Pattern source |

**Mix:** 9 holdout companies (6 subscription with ARR, 1 partial ARR, 1 lookalike, 1 marketplace) and 6 pattern-source companies (2 subscription with ARR, 1 hybrid ARR, 1 run-rate lookalike, 2 non-subscription). The four companies with the most unusual traps (Dropbox, Toast, DigitalOcean, Shake Shack) are pattern sources, so those traps can be templated; Palo Alto Networks, Snowflake and Uber keep comparable traps in the holdout.

## 3. Decisions (settled October 12, 2026)

- **Company split:** 9 holdout and 6 pattern-source companies, as listed in section 2.
- **Label set:** four labels (equivalent, related but different, conflicting, insufficient evidence). Explainable differences such as GAAP vs. adjusted or restatements are captured in reason codes, not a fifth label.
- **Number agreement:** two values agree if they differ by no more than the rounding implied by the less precise figure (42.5M agrees with 42.54M, not with 42.7M).
- **Synthetic test slice:** reported in the published results in its own table, clearly labeled synthetic. Headline numbers come only from the real holdout set.
- **Review gate:** 50-case review per release; 2 or more wrong labels blocks the release. Raise to 150 cases before the synthetic slice is published.
- **First release volume:** about 2,000 pairs.
- **Training label mix:** about 25% per label. The dev set keeps a realistic mix.
- **Schema:** synthetic cases use the same schema as real cases (currently v0.2.0), with source = synthetic.

Decided November 3, 2026 ([[Decisions for the Project Owner]], X-17 to X-26), and binding on synthetic cases too:

- **Restatements and preliminary results:** the original and the restated (or preliminary and final) values are separate facts; the pair is conflicting, with reason `restatement` or `preliminary_vs_final`; resolution picks the latest or final value.
- **Currencies:** v1 is USD only. A pair in different currencies is insufficient evidence (`currency_mismatch`), with no conversion.
- **Periods:** compare exact dates when available, otherwise normalized labels and fiscal year; if still unclear, insufficient evidence. Facts record full start and end dates (or the as-of date for ARR) whenever the source text states them.
- **Definitions for ARR and adjusted EBITDA** are attached to each fact with an evidence span, per company and period: matching definitions are the same concept, different ones are related but different (`definition_mismatch`), none is insufficient evidence (`missing_definition`).
- **Unrelated pairs** (revenue vs headcount) are not generated.

## 4. Requirements

- **Scope.** The [[v1 metric set|OpsLM v1 Metric Set]] on the wiki: revenue, gross margin, adjusted EBITDA and net income (core), plus ARR (optional, subscription businesses only).
- **Coverage.** Generate from a grid of metric × reason code × label. Each cell is marked required, optional or impossible.
- **Label mix.** About 25% per label in training, which overweights the hard cases relative to real data rooms (definition, period and entity mismatches, true conflicts, insufficient evidence). Keep a dev set with a realistic mix.
- **Correct by construction.** The generator fixes the label, reason codes and rationale first, then writes the fictional source snippets (a 10-K table row, a deck line, a footnote definition) and records the evidence spans that support the label. Every case validates against the schema. Cases the labeling guidelines don't settle are not generated.
- **Realism.** Use the surface forms seen in the real set: "(in thousands)" headers, parentheses for losses, fiscal labels such as FY26, footnote definitions, prepared-remarks prose and supplemental workbook rows. Plausible values only. Fictional companies only; no employer or customer data.
- **Hard negatives.** Equal numbers for different concepts, and different-looking numbers that are equivalent (scale, rounding, sign). Core-metric examples:
  - GAAP vs. non-GAAP gross margin
  - Net income attributable to the company vs. including noncontrolling interests
  - EBITDA vs. adjusted EBITDA
  - Gross profit in dollars vs. gross margin percent

  Traps seen in the real set (template only from pattern-source companies):
  - ARR reported on a constant-currency basis next to reported figures
  - ARR that includes payments fees, not just subscriptions
  - "ARR" calculated as quarterly revenue × 4
  - Preliminary results that differ from final results for the same quarter
- **No shortcuts.** Vary templates, randomize fact order, and balance phrasing across labels. A model trained on surface features alone must score near chance.
- **Splits.** Split by fictional company and scenario (each scenario is one document family), never by individual pair; a company appears in one split only. Hold some templates and fictional companies out of training entirely.
- **LLM use (open).** Labels and values always come from code. Whether an LLM may rephrase template text is not yet decided; see section 5.
- **Reproducible.** Each case records generator version, seed, config and source = synthetic.
- **Quality gate.** Nicole reviews 50 random cases from each release; 2 or more wrong labels blocks it. This is a smoke test, since 50 cases can't confirm an error rate as low as 2%. Review about 150 cases before the synthetic test slice is published.
- **Volume.** First release of about 2,000 pairs. Add more only while the dev-set learning curve is still rising.

## 5. Open decisions

- [ ] **Coverage grid:** which metric × reason code × label cells are required, optional or impossible. Due Nov 6 (tracker task 3.6, D-29); Gerry drafts, Nicole marks up.
- [ ] **LLM rephrasing** (D-30). Options and trade-offs:

| Option | For | Against |
|---|---|---|
| Templates only (no LLM) | Fully reproducible; no provider terms to check; easiest to debug; labels can't drift | Less varied wording, so a model can learn template phrasing; needs more hand-written templates |
| Open-weight model rephrases locally | More variety; license can allow training on outputs; no API cost or data leaving the machine | Lower phrasing quality; needs GPU or slow CPU runs; rephrasing can still change meaning, so outputs need checks |
| Frontier API rephrases | Best wording variety and realism | Some providers restrict using outputs to train other models; API cost; rephrasing can change meaning (for example, drop "adjusted"), which silently corrupts labels |

Whatever is chosen, rephrased text must pass an automatic check that every metric name, number, unit, period and qualifier from the template survives unchanged; cases that fail are dropped.
