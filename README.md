# Cookie Cats A/B Test Analysis

A confirmatory analysis of the [Cookie Cats](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing)
mobile-game experiment: when new players were randomised to meet the game's first progression
"gate" at level 30 (control, `gate_30`) or level 40 (treatment, `gate_40`), did moving the gate
change player retention?

**Everything lives in one notebook:** [`cookie_cats_ab_test.ipynb`](cookie_cats_ab_test.ipynb)
(committed with outputs, so it is readable without running anything).

## Hypothesis

The analysis plan was fixed before inspecting outcomes:

- **Primary metric:** 7-day retention (binary, per player). Chosen because the gate sits at
  level 30+, which few players reach on day 1, and because D7 retention is the standard early
  proxy for long-term value in free-to-play games.
- **H₀:** the probability of day-7 retention is the same in both arms (p_T = p_C).
- **H₁ (two-sided):** moving the gate changes day-7 retention (p_T ≠ p_C), α = 0.05.
- **Secondary metric:** 1-day retention, judged against a Bonferroni-corrected threshold (0.025).

## Method

- Data-quality checks (duplicates, missing values) and a **sample ratio mismatch test** on the
  group split (90,189 players; 44,700 vs 45,489).
- The retention metrics are binary, so each arm is a binomial proportion: the appropriate test is
  a **pooled two-proportion z-test**, cross-checked with Pearson's chi-squared (algebraically
  identical for a 2×2 table). Normal-approximation validity is verified from per-cell counts
  (smallest cell ≈ 8,300 ≫ 10).
- Effect size reported as the absolute difference with a **95% Newcombe confidence interval**,
  plus relative lift and Cohen's h, with a 10,000-resample bootstrap CI as a robustness check.
- Design sensitivity via the **minimum detectable effect** at 80% power (deliberately not
  "post-hoc power", which is uninformative).

Implemented with pandas, scipy, and statsmodels.

## Result

| Metric | gate_30 | gate_40 | Difference | 95% CI | p-value |
|---|---|---|---|---|---|
| Day-7 retention (primary) | 19.02% | 18.20% | **−0.82 pp** | [−1.33, −0.31] pp | **0.0016** |
| Day-1 retention (secondary) | 44.82% | 44.23% | −0.59 pp | [−1.24, +0.06] pp | 0.074 (n.s. at 0.025) |

Moving the gate to level 40 **reduced** 7-day retention by 0.82 percentage points (−4.3%
relative; z = −3.16). The result is statistically significant after multiplicity correction and
practically meaningful: per 100,000 installs it implies roughly 820 fewer players still active at
day 7, in a metric tightly linked to long-term revenue. The experiment's minimum detectable
effect was ≈ 0.74 pp, so it was adequately powered for an effect of this size.

**Recommendation: do not ship the change — keep the first gate at level 30.**

## Limitations (read before trusting the headline number)

- **Sample ratio mismatch:** the 49.56/50.44 split is unlikely under clean 50/50 randomisation
  (χ² p ≈ 0.009). Small in magnitude and below typical industry alarm thresholds, but in a live
  experiment this would warrant a pipeline audit that a static public dataset doesn't allow.
- **No pre-treatment covariates**, so balance between arms can't be verified beyond group sizes.
- **Multiple testing:** two retention metrics were tested; the primary result survives Bonferroni
  correction. `sum_gamerounds` was kept descriptive only (it also contains an obvious outlier —
  one player with 49,854 rounds in 14 days).
- **Short horizon / novelty effects:** outcomes are capped at 14 days post-install; steady-state
  retention and revenue effects beyond day 7–14 are unobserved.
- **Unknown sample period:** no install dates, so seasonality or campaign contamination can't be
  checked.
- The conclusion is specific to this game and this gate comparison, not a general rule about
  gate placement.

## How to run

Requires Python 3.10+ and the Kaggle dataset at `data/cookie_cats.csv`
(columns: `userid, version, sum_gamerounds, retention_1, retention_7`).

```bash
# note: python refuses to create a venv inside this folder because the folder
# name contains ":" (a PATH separator) — put the venv somewhere else, e.g.:
python3 -m venv ~/.venvs/cookie-cats
source ~/.venvs/cookie-cats/bin/activate

pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace cookie_cats_ab_test.ipynb
# or open it interactively:
jupyter notebook cookie_cats_ab_test.ipynb
```

Runs in well under a minute on a laptop; the only nondeterministic step (bootstrap) is seeded.
