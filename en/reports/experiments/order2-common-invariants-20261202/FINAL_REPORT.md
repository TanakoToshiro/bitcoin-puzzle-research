> [Русский оригинал / Russian source](../../../../ru/reports/experiments/order2-common-invariants-20261202/FINAL_REPORT.md)

# Common target parities across second-order coefficients

2 December 2026. The synthetic selected‑25 experiment enumerated the exact union of classes that match five equally spaced full states of the original sequence after a common field translation.

The 664 eligible grids yielded 3,295 distinct classes with 384 coefficient pairs. Exactly one of these classes satisfies all 83 masks. Its target set consists of two distinct 70-bit words, with 43 fixed bits and 26 additional independent XOR equations. That gives 69 independent constraints. For any two distinct 70-bit words this count follows because their difference spans a one-dimensional space.

The exact result applies to the union constrained by the five full states. Whether the parity holds across the family defined by the 83 masks alone remained open after the [two-encoding check](../order2-selected25-xor-extended-20261203/FINAL_REPORT.md).

In a small synthetic example modulo 11, exhaustive enumeration found four compatible models spanning two coefficient pairs. The possible three-bit targets are \(\{0,2,5\}\). Each of the three bits varies, and the parity \(y_0\oplus y_2=0\) is the same across all compatible models. [Field and grid experiments](../order2-field-grid-20261201/FINAL_REPORT.md).

[Latest results](../../../docs/LATEST_RESULTS.md).
