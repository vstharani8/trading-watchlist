# Momentum Scan Performance Audit — 2026-12-28

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 332. With forward data: 332.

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
| EXTENDED | 202 | 41.3% | -3.86% | 35.9% | -9.1% | 39.1% | -10.31% |
| TIGHT | 98 | 31.8% | -2.59% | 22.7% | -8.75% | 27.3% | -10.39% |
| EARLY | 19 | 35.7% | -3.03% | 28.6% | -5.53% | 28.6% | -5.07% |
| BELOW85 | 8 | 12.5% | -7.84% | 0.0% | -15.99% | 12.5% | -21.24% |
| PULLBACK | 5 | 0.0% | -2.06% | 0.0% | -2.06% | 0.0% | -2.06% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 260 | 37.8% | -3.6% | 32.2% | -8.95% | 34.8% | -10.58% |
| 90-94 | 33 | 40.0% | -2.09% | 33.3% | -6.77% | 30.0% | -6.9% |
| 85-89 | 22 | 45.0% | -2.11% | 25.0% | -7.75% | 50.0% | -5.18% |
| <85 | 17 | 6.7% | -7.19% | 0.0% | -14.3% | 6.7% | -19.07% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 15 | 14.3% | -3.29% | 14.3% | -4.02% | 28.6% | -6.11% |
| lifted (0..+5) | 108 | 34.0% | -2.75% | 23.4% | -9.46% | 25.5% | -11.35% |
| extended (>+5) | 202 | 41.3% | -3.86% | 35.9% | -9.1% | 39.1% | -10.31% |
| pullback (-5..-2) | 6 | 0.0% | -7.01% | 0.0% | -7.09% | 20.0% | -1.85% |
| deep-pb (<-5) | 1 | 0.0% | -2.03% | 0.0% | -2.03% | 0.0% | -2.03% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 136 | 31.7% | -3.31% | 24.4% | -9.05% | 29.3% | -10.54% |
| 30-49% | 127 | 44.7% | -3.21% | 36.8% | -9.35% | 38.6% | -10.73% |
| 50+% | 69 | 32.8% | -4.56% | 29.5% | -7.84% | 34.4% | -8.88% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 5 | 75.0% | 1.83% |
| Commercial Services | 3 | 66.7% | 0.2% |
| Technology Services | 122 | 57.3% | -3.25% |
| Health Technology | 98 | 27.2% | -5.54% |
| Industrial Services | 6 | 0.0% | -6.3% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 85 | 15.2% | -23.72% |
| Producer Manufacturing | 5 | 0.0% | -26.66% |
| Finance | 7 | 0.0% | -31.27% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| MRNA | 10-01 | EARLY | 99.8 | +43.6% | 188.94 | 222.76 | +17.9% |
| MRNA | 10-02 | TIGHT | 99.8 | +34.7% | 190.01 | 221.72 | +16.7% |
| NLST | 12-18 | EXTENDED | 99.8 | +29.1% | 5.43 | 6.25 | +15.1% |
| GRAL | 09-30 | EXTENDED | 98.9 | +70.3% | 140.12 | 157.88 | +12.7% |
| ABSI | 10-01 | EXTENDED | 99.1 | +24.2% | 10.75 | 12.10 | +12.6% |
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 21.53 | +12.2% |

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
