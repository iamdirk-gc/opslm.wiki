Draft v0.1, October 10, 2026. Spec and review: Nicole. Generator: Gerry (task 3.1).

## 1. Purpose

Synthetic data supplies volume for training and targeted stress tests. Real documents supply truth and measurement.

Headline benchmark results come only from the real holdout set. Any synthetic test slice is reported separately and labeled as synthetic.

## 2. How synthetic data relates to the real documents

| | Real documents | Synthetic cases |
|---|---|---|
| **Role** | Benchmark, pattern source, reality check | Training volume and targeted hard cases |
| **Companies** | Public companies on the Source Documents tab | Fictional companies only |
| **Labels** | Hand-labeled and adjudicated | Set by the generator before any text is written |
| **Used for** | Frozen holdout set; some training pairs from pattern companies | Training, dev, optional synthetic test slice |

**One-way flow:** real filings → patterns (wording, formats, definitions, value ranges, traps) → generator templates → synthetic cases. No real company names, figures or holdout wording appear in synthetic cases.

**Company split:** each source company is either **Holdout** (benchmark pairs only, never mined for templates) or **Pattern source** (mined for templates, may supply real training pairs). Both groups include subscription, lookalike and non-subscription companies.

**Reality check:** if a model scores well on synthetic test cases but clearly worse on real ones, the generator is too easy or too uniform. Find the missing patterns in the real documents and add them.

## 3. Requirements

- **Coverage.** Generate from a grid of metric × reason code × label, based on the Metric Definitions tab. Each cell is marked required, optional or impossible.
- **Label mix.** Overweight hard cases in training (definition, period and entity mismatches, true conflicts, insufficient evidence). Keep a dev set with a realistic mix.
- **Correct by construction.** The generator fixes the label, reason codes, evidence spans and rationale first, then renders the text. Every case validates against the schema. Cases the labeling guidelines don't settle are not generated.
- **Realism.** Use real surface forms ("(in thousands)", parentheses for losses, fiscal labels such as FY26, footnote definitions) and plausible values. Fictional companies only; no employer or customer data.
- **Hard negatives.** Include equal numbers for different concepts (ARR equal to revenue) and different-looking numbers that are equivalent (scale, rounding, sign).
- **No shortcuts.** Vary templates, randomize fact order, and balance phrasing across labels. A model trained on surface features alone must score near chance. Hold some templates and fictional companies out of training.
- **LLM use.** Labels and values always come from code. An LLM may only rephrase text. Check the provider's terms on training models with its outputs.
- **Reproducible.** Each case records generator version, seed, config and source = synthetic.
- **Quality gate.** Nicole reviews a random sample of each release (proposed: 50 cases). The release is blocked if more than 2% of labels are wrong.
- **Volume.** Start with a few thousand pairs. Add more only while the dev-set learning curve is still rising.

## 4. Open decisions (Nicole, before October 15)

- [ ] Holdout vs. pattern-source assignment for the 15 companies
- [ ] Coverage grid and target label mix
- [ ] Whether to report a synthetic test slice
- [ ] Review sample size and pass threshold
- [ ] Whether LLMs may rephrase text, and which provider
- [ ] Starting volume
