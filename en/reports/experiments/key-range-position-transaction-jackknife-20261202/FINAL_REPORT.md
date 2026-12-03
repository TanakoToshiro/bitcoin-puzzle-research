> [Русский оригинал / Russian source](../../../../ru/reports/experiments/key-range-position-transaction-jackknife-20261202/FINAL_REPORT.md)

# Key positions with shared transactions taken into account

1–2 December 2026. The existing quarter-parity test used \(Q_x\), \(z\) and normalized \(s^*=2\min(s,n-s)/n\). The archive has 73 published keys and 208 signatures. For \(z\) and \(s^*\), one median per key was used.

## Removing one group at a time

Transaction links yielded 40 single evaluated keys and five groups of 15, 6, 6, 4 and 2. The full archive yielded 47/73 matches, or 64.38%. Removing each group in turn kept the match fraction above 50%, between 62.32% and 70.69%. Removing the largest group yielded 41/58, or 70.69%. Removing the group of puzzles #47–50 yielded 43/69, or 62.32%.

This is descriptive stability on the same data used to select the test. The original result did not pass correction for the family of tests. Independent predictive validation is absent.

## Sensitivity on synthetic data

Resampling whole transaction components gave 60/1024 (5.9%) and 48/1024 (4.7%) runs with at least one false positive across 48 tests, for full ranges and preserved quarters, respectively. Resampling by key yielded 54/1024 and 57/1024.

At a simulated mean accuracy of 60%, power for the chosen test after correction for 48 tests was 5.5% and 3.3% in the two group-resampling scenarios. At 70%, it reached 57.5% and 44.3%. These estimates depend on the donor bank and the method used to inject the association. Even a substantial synthetic association often went undetected.

[Earlier series of 48 tests](../key-range-position-coordinate-signature-triplets-20261113/FINAL_REPORT.md).

[Latest results](../../../docs/LATEST_RESULTS.md).
