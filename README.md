# Cookie Cats A/B Test

This project analyzes an A/B test of the first progression gate in the mobile game *Cookie Cats*. It compares the existing gate at level 30 with a proposed gate at level 40, focusing on whether the change affects player retention.

## Result

**Recommendation: keep the first gate at level 30.** In the analyzed sample, moving the gate to level 40 was associated with lower 7-day retention:

| Metric | Gate 30 (control) | Gate 40 (treatment) | Difference (treatment − control) | p-value |
|---|---:|---:|---:|---:|
| 7-day retention (primary) | 19.02% | 18.20% | −0.82 percentage points (−4.31% relative) | 0.0016 |
| 1-day retention | 44.82% | 44.23% | −0.59 percentage points | 0.0744 |
| Game rounds played | — | — | No statistically significant difference | 0.3759 |

The 95% confidence interval for the 7-day retention difference is approximately −1.33 to −0.31 percentage points. At the observed effect size, that corresponds to about 820 fewer day-7-retained players per 100,000 installs. This is a projection from the experiment, not a measured production impact.

## Experiment

- **Dataset:** 90,189 players from the `cookie_cats.csv` dataset (44,700 in `gate_30`; 45,489 in `gate_40`).
- **Primary metric:** 7-day retention (`retention_7`).
- **Secondary metrics:** 1-day retention (`retention_1`) and total game rounds (`sum_gamerounds`).
- **Significance level:** 0.05, two-sided tests.
- **Analysis:** two-proportion z-tests for retention and Welch's t-test for game rounds. The notebook also checks sample ratio mismatch, data quality, statistical power, and engagement distributions.

## Reproduce the analysis

1. Open `Cookie Cats A_B Test.ipynb` in Jupyter Notebook, JupyterLab, or VS Code with the Jupyter extension.
2. Install the required Python packages:

   ```bash
   python -m pip install kagglehub pandas numpy plotly scipy statsmodels matplotlib
   ```

3. Run the notebook cells from top to bottom. The notebook uses `kagglehub` to download the dataset and reads `cookie_cats.csv` from the downloaded dataset directory. An internet connection is needed for the initial download.

## Project files

- `Cookie Cats A_B Test.ipynb` — data checks, exploratory analysis, statistical tests, visualizations, and recommendation.
- `gate change read out.md` — detailed executive readout content and suggested presentation structure.

## Caveats

- The sample split is mildly imbalanced (49.56% vs. 50.44%; sample-ratio-mismatch test p = 0.0086). The assignment pipeline should be checked; the imbalance warrants caution when interpreting the results.
- The analysis is intent-to-treat. The dataset does not identify which players actually reached or experienced the gate.
- The dataset does not include revenue or lifetime value, crashes, uninstalls, or other product guardrails.
- This is a reanalysis of an existing dataset, not a newly run experiment. The sample size and experiment duration were predetermined.
