# Momentum Scan Performance Audit — 2026-12-29

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 327. With forward data: 327.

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
| EXTENDED | 194 | 43.9% | -2.97% | 40.7% | -7.44% | 42.9% | -8.93% |
| TIGHT | 98 | 42.6% | -2.24% | 35.1% | -7.4% | 38.3% | -9.07% |
| EARLY | 21 | 42.1% | -1.85% | 36.8% | -3.86% | 36.8% | -3.52% |
| BELOW85 | 8 | 0.0% | -10.02% | 0.0% | -17.91% | 14.3% | -23.83% |
| PULLBACK | 6 | 0.0% | -3.41% | 0.0% | -3.41% | 0.0% | -3.41% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 254 | 42.2% | -2.67% | 38.9% | -7.12% | 40.6% | -8.91% |
| 90-94 | 34 | 45.5% | -2.5% | 39.4% | -6.68% | 36.4% | -6.8% |
| 85-89 | 21 | 47.6% | -2.03% | 28.6% | -7.01% | 47.6% | -5.14% |
| <85 | 18 | 18.8% | -7.34% | 18.8% | -13.39% | 25.0% | -17.83% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 15 | 33.3% | -3.21% | 33.3% | -3.9% | 46.7% | -5.85% |
| lifted (0..+5) | 110 | 41.7% | -2.32% | 34.0% | -7.83% | 35.0% | -9.66% |
| extended (>+5) | 194 | 43.9% | -2.97% | 40.7% | -7.44% | 42.9% | -8.93% |
| pullback (-5..-2) | 7 | 0.0% | -7.04% | 0.0% | -7.11% | 16.7% | -2.74% |
| deep-pb (<-5) | 1 | 0.0% | -3.65% | 0.0% | -3.65% | 0.0% | -3.65% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 134 | 40.5% | -2.39% | 35.9% | -7.31% | 40.5% | -8.79% |
| 30-49% | 124 | 45.8% | -2.96% | 40.7% | -7.92% | 41.5% | -9.31% |
| 50+% | 69 | 36.9% | -3.55% | 33.8% | -6.54% | 35.4% | -8.33% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 5 | 80.0% | 2.0% |
| Commercial Services | 3 | 100.0% | 1.05% |
| Technology Services | 127 | 64.5% | -1.33% |
| Health Technology | 93 | 29.7% | -5.92% |
| Industrial Services | 5 | 20.0% | -6.55% |
| Health Services | 1 | 0.0% | -13.3% |
| Producer Manufacturing | 6 | 40.0% | -15.89% |
| Electronic Technology | 80 | 13.0% | -22.94% |
| Finance | 6 | 0.0% | -35.42% |
| Retail Trade | 1 | — | — |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| NLST | 12-18 | EXTENDED | 99.8 | +29.1% | 5.43 | 6.52 | +20.1% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 22.76 | +18.6% |
| MRNA | 10-01 | EARLY | 99.8 | +43.6% | 188.94 | 222.76 | +17.9% |
| MRNA | 10-02 | TIGHT | 99.8 | +34.7% | 190.01 | 221.72 | +16.7% |
| RPD | 12-22 | EXTENDED | 98.4 | +36.5% | 20.19 | 22.76 | +12.7% |
| ABSI | 10-01 | EXTENDED | 99.1 | +24.2% | 10.75 | 12.10 | +12.6% |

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
| INTC | 10-02 | TIGHT | 98.7 | +38.2% | 119.33 | 65.76 | -44.9% |

## Suggested Rules (placeholder — finalize after reading the data)

- [FILL: which setup proxy to prioritize]
- [FILL: RS threshold]
- [FILL: dist10 zone preference]
- [FILL: 1M momentum threshold]
