# Cookie Cats A/B Test

## Moving the first gate from Level 30 to Level 40

**Audience:** Product & Growth Leadership  
**Sample:** 90,189 players  
**Status:** Decision ready

> **Recommendation: Do not ship the change. Keep the first progression gate at Level 30.**
>
> Moving the gate to Level 40 reduced 7-day retention by **0.82 percentage points** (**4.31% relative**, *p* = 0.0016). At 100,000 installs, that difference projects to approximately **820 fewer day-7-retained players**.

## Experiment overview

The experiment evaluated whether delaying the first progression gate from Level 30 (`gate_30`, control) to Level 40 (`gate_40`, treatment) improves player retention.

| Design element | Details |
|---|---|
| Total sample | 90,189 players |
| Control (`gate_30`) | 44,700 players |
| Treatment (`gate_40`) | 45,489 players |
| Primary metric | 7-day retention (`retention_7`) |
| Secondary metrics | 1-day retention (`retention_1`) and total game rounds (`sum_gamerounds`) |
| Significance level | α = 0.05 |
| Power / detectable effect | 96.6% power for a 1.00 percentage-point shift; 80% power for a 0.74 percentage-point minimum detectable shift |

## Results

| Metric | Control (`gate_30`) | Treatment (`gate_40`) | Difference (treatment − control) | Significant at α = 0.05? |
|---|---:|---:|---:|---|
| **7-day retention (primary)** | 19.02% | 18.20% | **−0.82 pp (−4.31% relative)** | **Yes** (*p* = 0.0016) |
| 1-day retention | 44.82% | 44.23% | −0.59 pp (−1.32% relative) | No (*p* = 0.0744) |
| Total game rounds | — | — | No significant difference | No (*p* = 0.3759) |

### What the results suggest

- **Longer-term retention declined.** The 95% confidence interval for the 7-day retention difference is **−1.33 to −0.31 percentage points**, ruling out a positive lift within that interval.
- **Short-term retention was not significantly different.** Day-1 retention trended lower in the treatment group, but the result was not statistically significant.
- **Overall play volume was not significantly different.** Total game rounds did not show a statistically significant change.
- **Engagement is unevenly distributed.** Game rounds are heavily right-skewed (median: 16 rounds), and retention is concentrated among higher-engagement players. The analysis suggests the treatment loses ground across most game-round quantiles, despite a small treatment advantage in the highest quantile.

## Estimated business impact

Applying the observed 7-day retention difference to **100,000 new installs** projects approximately **820 fewer day-7-retained players** if the Level 40 gate were shipped. Based on the 95% confidence interval, the estimated loss is approximately **312 to 1,328 retained players per 100,000 installs**.

This is a projection from the experiment, not a measured production outcome. The dataset does not include revenue or lifetime value, so the downstream financial impact cannot be assessed.

## Risks and caveats

- **Sample-ratio mismatch:** The split was 49.56% control and 50.44% treatment; the mismatch test returned *p* = 0.0086. This is below a 0.01 threshold but above a 0.001 threshold. The 0.001 threshold was selected after observing the split, so it should not be treated as a prespecified pass criterion. Audit assignment telemetry before relying on future experiments; investigate by platform, operating system, and geography.
- **Gate exposure is unknown:** The dataset does not show which players reached or experienced the gate. These intent-to-treat results may dilute the effect among players who actually encounter it.
- **Guardrail data is missing:** Revenue/LTV, crashes, and uninstalls are not available.
- **Mechanism is uncertain:** A Level 30 gate may provide a useful pacing break, but this analysis does not establish why retention declined after moving it.

## Recommended next steps

1. **Keep the Level 30 gate** and close out the test without shipping the Level 40 change.
2. **Audit the assignment pipeline** and investigate the observed group imbalance across platform, operating system, and geography.
3. **Improve experiment instrumentation:** record gate-reached events and include monetization/LTV and technical guardrails in future tests.
4. **Test alternative pacing ideas**—for example, an earlier gate around Levels 20–25 or softer cooldown mechanics—and analyze effects among players with confirmed gate exposure.
