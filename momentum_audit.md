# Momentum Scan Performance Audit — 2026-12-21

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 339. With forward data: 339.

Setup proxies are DERIVED (no native label in momentum_scan):
- **TIGHT**: RS≥85 AND dist10 in [-2%, +4%] — same filter as momentum_tight
- **EXTENDED**: dist10 > +5% — already run, late entry
- **PULLBACK**: RS≥85 AND dist10 < -2%
- **EARLY**: RS≥85 AND dist10 in (+4%, +5%]
- **WATCH**: RS≥85 but doesn't fit cleanly
- **BELOW85**: RS<85 (passes momentum criteria but low RS)

## Performance by Setup Proxy

| Setup | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| EXTENDED | 224 | 40.6% | -3.41% | 26.1% | -11.13% | 25.0% | -17.16% |
| TIGHT | 87 | 40.8% | -2.42% | 22.5% | -10.81% | 19.7% | -15.95% |
| BELOW85 | 13 | 23.1% | -5.38% | 15.4% | -13.43% | 7.7% | -21.82% |
| EARLY | 11 | 60.0% | 1.03% | 40.0% | -2.27% | 20.0% | -8.84% |
| PULLBACK | 4 | 50.0% | 0.74% | 50.0% | -2.72% | 0.0% | -21.89% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 256 | 41.7% | -2.82% | 25.5% | -10.95% | 21.6% | -17.96% |
| 90-94 | 32 | 50.0% | -2.34% | 42.3% | -7.96% | 34.6% | -8.25% |
| <85 | 30 | 28.6% | -5.14% | 17.9% | -11.91% | 7.1% | -22.36% |
| 85-89 | 21 | 33.3% | -3.49% | 11.1% | -11.1% | 38.9% | -7.35% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 11 | 28.6% | -5.04% | 28.6% | -5.0% | 28.6% | -19.12% |
| lifted (0..+5) | 98 | 42.4% | -1.97% | 23.5% | -10.6% | 16.5% | -16.09% |
| extended (>+5) | 224 | 40.6% | -3.41% | 26.1% | -11.13% | 25.0% | -17.16% |
| pullback (-5..-2) | 5 | 25.0% | -6.84% | 25.0% | -8.67% | 25.0% | -11.71% |
| deep-pb (<-5) | 1 | — | — | — | — | — | — |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 148 | 36.0% | -3.16% | 20.0% | -11.22% | 16.8% | -18.93% |
| 30-49% | 136 | 46.4% | -2.12% | 30.0% | -10.21% | 23.6% | -15.77% |
| 50+% | 55 | 39.0% | -5.25% | 29.3% | -10.92% | 36.6% | -13.06% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Commercial Services | 2 | 100.0% | 0.15% |
| Consumer Services | 2 | 0.0% | -2.92% |
| Health Technology | 94 | 45.8% | -5.06% |
| Industrial Services | 10 | 0.0% | -9.49% |
| Process Industries | 1 | 0.0% | -12.28% |
| Health Services | 1 | 0.0% | -13.3% |
| Technology Services | 101 | 26.1% | -14.27% |
| Electronic Technology | 114 | 9.3% | -25.48% |
| Finance | 12 | 0.0% | -28.69% |
| Producer Manufacturing | 2 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| NTSK | 09-28 | TIGHT | 93.1 | +33.9% | 17.85 | 25.21 | +41.2% |
| NTSK | 09-25 | EXTENDED | 94.2 | +31.7% | 17.67 | 24.28 | +37.4% |
| MRNA | 09-23 | EXTENDED | 99.9 | +37.1% | 182.11 | 245.81 | +35.0% |
| IOVA | 09-24 | EARLY | 99.6 | +26.1% | 10.80 | 14.14 | +30.9% |
| IOVA | 09-25 | EXTENDED | 99.7 | +32.4% | 11.00 | 14.09 | +28.1% |
| IOVA | 09-28 | EXTENDED | 99.7 | +31.9% | 10.99 | 13.78 | +25.4% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |

## Bottom 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| XRPN | 10-05 | EXTENDED | 99.7 | +274.7% | 38.65 | 11.70 | -69.7% |
| QMCO | 10-05 | EXTENDED | 99.8 | +43.5% | 34.01 | 16.73 | -50.8% |
| AEHR | 10-05 | EXTENDED | 98.8 | +37.3% | 104.40 | 51.47 | -50.7% |
| AEHR | 10-02 | TIGHT | 98.9 | +30.4% | 107.21 | 54.89 | -48.8% |
| INTC | 10-05 | TIGHT | 98.5 | +34.3% | 116.19 | 59.97 | -48.4% |
| QMCO | 10-06 | EXTENDED | 99.7 | +39.0% | 33.47 | 17.67 | -47.2% |
| QMCO | 10-02 | EXTENDED | 99.8 | +33.7% | 34.50 | 18.27 | -47.0% |
| INTC | 10-06 | TIGHT | 97.5 | +25.7% | 112.50 | 60.55 | -46.2% |
| FCEL | 10-06 | EXTENDED | 95.1 | +24.4% | 20.65 | 11.21 | -45.7% |
| RIOT | 09-24 | EXTENDED | 83.7 | +23.3% | 23.48 | 12.89 | -45.1% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup proxy to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: 1M momentum threshold]
