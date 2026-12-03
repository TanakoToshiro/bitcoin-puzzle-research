> [Русский оригинал / Russian source](../../../../ru/reports/experiments/order2-field-grid-20261201/FINAL_REPORT.md)

# Field, observation grid and information about a missing state

1–2 December 2026. Exhaustive enumeration of second-order affine recurrences covered 146,410 parameter tuples for \(p=11\) and 1,336,336 for \(p=17\). All tuples had equal weight. The target was \(Y=s_{71}\bmod8\). Observations \(O\) included the low bits at positions 69 and 70 and 13 later bits. The two grids were positions 75, 80, …, 135 and 76, 81, …, 136.

| Field | Grid | Target entropy after observations, bits | Best new bit | Additional information, bits |
|---:|---|---:|---:|---:|
| 11 | original | 2.610 | #131 | 0.695 |
| 11 | shifted +1 | 1.602 | #125 | 0.052 |
| 17 | original | 2.553 | #119 | 0.241 |
| 17 | shifted +1 | 2.673 | #103 | 0.353 |

The leading positions did not move by one step with the grid. For \(p=11\), the linear part of the 60-step transition is scalar for 90.91% of models. Information gained from a new bit also depends on how much the base grid already reveals.

## Distances 32 and 48 for p=17

On the shifted grid the extra bits at positions 103 and 119 give 0.353 and 0.344 bits across the full domain. Let \(Q\) be the smallest power at which the transition matrix becomes scalar. For true \(Q=9,17\), revealing membership in the joint class \(\{9,17,18\}\) suffices to make distance 48 the leader. For \(Q=18\), distance 32 leads even with the exact class known.

Removing candidate models with \(Q=16\) changes the leader for both true \(Q=9\) and \(Q=17\). Removing \(Q=3\) alone changes it only for \(Q=17\). Removing both increases the advantage of 48 by less than the sum of the individual effects. The same pair of class shares can occur with opposite interaction signs. Complete class elimination accounts for 53.01% and 45.95% of the total interaction for true \(Q=9\) and \(Q=17\), respectively. The remainder is due to changing shares among surviving classes.

## Seven coverage cases

In seven selected synthetic cases, four for true \(Q=9\) and three for \(Q=17\), every subset of the original observations that admits a true model also admits a \(Q=16\) candidate with zero affine drift after conditioning on \(Y\) and the bit at distance 48. Changing the observation pattern on the same grid yields counterexamples to coverage. Some studied pairs also share an entire infinite trajectory. Those shared trajectories are constant for \(Q=9\). For \(Q=17\), some are nonconstant and lie on a common invariant affine line.

These results apply to the exhaustively enumerated small fields and chosen observations. Applicability of the model to the published Puzzle keys remains unestablished.

[Latest results](../../../docs/LATEST_RESULTS.md).
