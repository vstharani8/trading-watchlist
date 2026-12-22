# Momentum Scan Performance Audit — 2026-12-22

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 350. With forward data: 350.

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
| EXTENDED | 224 | 37.8% | -3.23% | 25.4% | -9.8% | 26.3% | -14.28% |
| TIGHT | 96 | 38.4% | -2.13% | 22.1% | -9.14% | 20.9% | -13.19% |
| BELOW85 | 13 | 23.1% | -5.38% | 15.4% | -13.43% | 7.7% | -21.82% |
| EARLY | 11 | 44.4% | -0.31% | 22.2% | -5.56% | 22.2% | -7.3% |
| PULLBACK | 6 | 75.0% | 1.16% | 75.0% | -0.57% | 50.0% | -10.16% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 266 | 38.1% | -2.72% | 24.6% | -9.52% | 23.8% | -14.67% |
| 90-94 | 34 | 51.7% | -1.84% | 41.4% | -7.06% | 37.9% | -6.14% |
| <85 | 28 | 25.9% | -5.17% | 14.8% | -12.16% | 3.7% | -22.65% |
| 85-89 | 22 | 33.3% | -3.28% | 14.3% | -9.81% | 38.1% | -6.6% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 14 | 30.0% | -3.45% | 20.0% | -4.17% | 30.0% | -12.37% |
| lifted (0..+5) | 104 | 38.5% | -2.01% | 21.9% | -9.79% | 17.7% | -14.14% |
| extended (>+5) | 224 | 37.8% | -3.23% | 25.4% | -9.8% | 26.3% | -14.28% |
| pullback (-5..-2) | 7 | 40.0% | -5.21% | 40.0% | -6.68% | 40.0% | -9.11% |
| deep-pb (<-5) | 1 | 100.0% | 1.86% | 100.0% | 1.86% | 100.0% | 1.86% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 152 | 34.1% | -3.15% | 18.1% | -10.56% | 18.1% | -16.54% |
| 30-49% | 139 | 41.9% | -2.01% | 27.9% | -8.94% | 24.8% | -13.17% |
| 50+% | 59 | 38.9% | -4.3% | 33.3% | -8.37% | 38.9% | -9.78% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Commercial Services | 3 | 100.0% | 1.11% |
| Consumer Services | 3 | 50.0% | 0.38% |
| Health Technology | 101 | 40.7% | -4.94% |
| Industrial Services | 10 | 0.0% | -8.93% |
| Technology Services | 110 | 30.2% | -9.63% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 110 | 8.4% | -24.87% |
| Finance | 10 | 0.0% | -29.64% |
| Producer Manufacturing | 2 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| NTSK | 09-28 | TIGHT | 93.1 | +33.9% | 17.85 | 25.21 | +41.2% |
| NTSK | 09-25 | EXTENDED | 94.2 | +31.7% | 17.67 | 24.28 | +37.4% |
| IOVA | 09-24 | EARLY | 99.6 | +26.1% | 10.80 | 14.14 | +30.9% |
| IOVA | 09-25 | EXTENDED | 99.7 | +32.4% | 11.00 | 14.09 | +28.1% |
| IOVA | 09-28 | EXTENDED | 99.7 | +31.9% | 10.99 | 13.78 | +25.4% |
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| RBRK | 09-28 | TIGHT | 95.5 | +21.0% | 113.09 | 133.40 | +18.0% |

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
