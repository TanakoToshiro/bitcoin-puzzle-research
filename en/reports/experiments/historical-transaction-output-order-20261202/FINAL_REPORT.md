> [Русский оригинал / Russian source](../../../../ru/reports/experiments/historical-transaction-output-order-20261202/FINAL_REPORT.md)

# The original 2015 payment: output order, fee and change

2 December 2026. The original transaction spent one input of 32.900 BTC, distributed 32.896 BTC across 256 outputs, and paid 0.004 BTC in fees. It had no separate change output.

## TXORDER-01. Output order

The experiments varied the input order and amount profiles for synthetic recipients. The tested Bitcoin Core 0.9.3, Electrum 1.9.8 list, and My Wallet paths preserve recipient order. Bitcoinj 0.12 shuffles outputs by default at completion and provides an option to disable it. The tested final stages of Armory and mSIGNA also shuffle outputs. A shuffled order can still match by chance.

The direct Electrum 1.9.8 JSON path under the tested Windows x86 CPython 2.7.9 environment reduced ten payments by one satoshi each. This exact path with the specified input is incompatible with the original amounts. The Electrum list path is compatible with both amounts and order.

## TXFEE-01. Default policy in Core 0.9.3

On regtest with a sole available UTXO of 32.900 BTC, default `sendmany` produced 0.0031 BTC in change and a fee of 0.0009 BTC. With a different set of available UTXOs, the same binary under its default settings reproduced one 32.900 BTC input, the 256 outputs, and a 0.004 BTC fee without change. A fee increased during initial coin selection can persist after a second selection with fewer inputs.

The final transaction records the inputs ultimately used. The coins available to the historical wallet and the program that assembled the payment remain unknown.

[Earlier review of historical operations](../signature-point-relations-20261111/FINAL_REPORT.md).

[Latest results](../../../docs/LATEST_RESULTS.md).
