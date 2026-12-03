> [Русский оригинал / Russian source](../../../../ru/reports/experiments/order2-selected25-xor-extended-20261203/FINAL_REPORT.md)

# Selected-25: rerunning the XOR check for bits 0 and 66

3 December 2026. Both Z3 reruns returned `UNKNOWN`. Whether the parity can be violated remains open.

The test used the synthetic selected‑25 instance. It kept the same 83 masks on the second-order affine recurrence, with free coefficients and initial states and the condition \(b\ne0\). In the known shift class, the XOR of bits 0 and 66 at position 71 is 1. The query required an XOR of 0. The five-full-state condition was absent.

| Z3 encoding | Result | Check time | Windows peak allocated memory |
|---|---|---:|---:|
| Finite field | `UNKNOWN`, time limit | 600.07 s | 1,188.62 MiB |
| Bit vectors | `UNKNOWN`, allocation failure | 83.36 s | 7,388.73 MiB |

Each run had limits of 600 seconds and 8 GiB. The runs were sequential. A Windows Job Object enforced the memory cap for each process. The queries were byte-identical to those of 2 December. The earlier finite-field run timed out at 150.08 s and the earlier bit-vector run reached a memory limit at 23.78 s.

The finite-field solver recorded 367 native checks and 366 conflicts. These counters do not measure search coverage. The bit-vector peak counts successful allocations. The log does not establish why a specific allocation failed.

Neither encoding produced a SAT witness for a violation or a proof of unsatisfiability. The result concerns synthetic masks.

[Exact check of classes under the additional condition](../order2-common-invariants-20261202/FINAL_REPORT.md).

[Latest results](../../../docs/LATEST_RESULTS.md).
