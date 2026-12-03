> [Русский оригинал / Russian source](../../../../ru/reports/experiments/puzzle-key-transform-probability-20261202/FINAL_REPORT.md)

# MAP-02: probabilities for ten masking methods

2 December 2026. The study compared the output distributions of ten MAP‑01 transformations for uniformly distributed integer inputs on \([0,2^{256})\), including values with leading zeroes. It used the 83 published solutions. The probability of an output is determined by the number of inputs mapping to it.

| Transformations | Result for a uniform source |
|---|---|
| Eight methods | Identical uniform distributions for individual outputs. With independent inputs, the distributions of whole sequences are also identical. |
| T08 | The error probability on one uniform input is \(2^{-252}\), bounding the difference from the uniform distribution. |
| T09 | Puzzle #69 requires an input fitting in 61 bits. The probability of such an input among at most 256 uniform values is bounded by \(256\cdot2^{61-256}=2^{-187}\). |

The T09 bound only requires uniform marginal input distributions. It applies to the combination of this string transformation and a uniform source. MAP‑02 did not identify the creator’s transformation or source distribution.

[Original MAP‑01 structural compatibility check](../puzzle-key-transform-audit-20261102-v2/RESULTS.md).

[Latest results](../../../docs/LATEST_RESULTS.md).
