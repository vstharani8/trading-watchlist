# Pattern Performance Audit — 2026-12-29

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 191. With forward data: 191.

> Each scan appearance is treated as an independent entry signal. Tickers appearing
> on consecutive days are NOT deduped — pattern repeat-ability is part of the answer.

## Performance by Setup Type

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 📐 Tight | 111 | 35.0% | -1.98% | 24.3% | -7.19% | 35.0% | -5.72% |
| 🌀 Coil | 55 | 63.0% | 0.9% | 61.1% | -2.21% | 55.6% | -2.45% |
| 📍 Near | 25 | 30.4% | -1.41% | 30.4% | -4.52% | 34.8% | -5.44% |

## Performance by Tier

| Tier | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tier2 | 108 | 31.7% | -2.18% | 26.7% | -6.21% | 34.7% | -5.77% |
| tier1 | 83 | 57.0% | 0.41% | 48.1% | -4.26% | 49.4% | -3.34% |

## Performance by RS Bucket

| RS Bucket | N | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|
| 95+ | 107 | 34.0% | -6.49% | 40.0% | -6.83% |
| 90-94 | 51 | 50.0% | -3.19% | 47.9% | -2.31% |
| 85-89 | 33 | 21.9% | -5.07% | 34.4% | -1.64% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| REPL | 10-06 | 📐 Tight | 96.4 | 13.25 | 20.65 | +55.9% |
| NTSK | 10-01 | 📍 Near | 90.3 | 17.85 | 26.19 | +46.7% |
| TENB | 10-01 | 🌀 Coil | 88.9 | 36.11 | 51.78 | +43.4% |
| TENB | 10-02 | 🌀 Coil | 88.7 | 36.85 | 50.75 | +37.7% |
| NTSK | 10-02 | 📍 Near | 91.2 | 17.75 | 24.30 | +36.9% |
| REPL | 10-02 | 📐 Tight | 97.3 | 13.07 | 17.61 | +34.7% |
| REPL | 10-01 | 📐 Tight | 97.1 | 13.45 | 17.39 | +29.3% |
| TENB | 10-05 | 🌀 Coil | 89.4 | 38.51 | 47.45 | +23.2% |
| CAI | 10-06 | 📐 Tight | 90.3 | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | 📐 Tight | 90.9 | 18.42 | 22.00 | +19.4% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|
| INTC | 10-05 | 📍 Near | 98.5 | 116.19 | 59.97 | -48.4% |
| INTC | 10-06 | 📍 Near | 97.5 | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | 🌀 Coil | 95.1 | 20.65 | 11.21 | -45.7% |
| FCEL | 10-05 | 🌀 Coil | 95.3 | 18.07 | 10.50 | -41.9% |
| NBIS | 10-06 | 📐 Tight | 93.2 | 249.87 | 151.64 | -39.3% |
| NBIS | 10-05 | 📐 Tight | 95.7 | 232.57 | 141.39 | -39.2% |
| TTMI | 10-06 | 📐 Tight | 89.2 | 132.71 | 81.63 | -38.5% |
| COHR | 10-02 | 🌀 Coil | 94.7 | 337.04 | 210.32 | -37.6% |
| SNDK | 10-05 | 📐 Tight | 99.9 | 213.02 | 134.38 | -36.9% |
| ALAB | 10-05 | 📍 Near | 96.9 | 362.34 | 229.67 | -36.6% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup type to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: tier preference]
