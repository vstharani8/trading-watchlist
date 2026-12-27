# Momentum Scan Performance Audit — 2026-12-27

Lookback: 90 calendar days. Forward windows: [5, 10, 20] trading days.
Total scan appearances: 335. With forward data: 315.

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
| EXTENDED | 195 | 45.4% | -3.76% | 39.9% | -9.19% | 43.2% | -10.59% |
| TIGHT | 92 | 40.0% | -1.92% | 28.2% | -8.72% | 32.9% | -10.6% |
| EARLY | 14 | 30.8% | -1.88% | 23.1% | -4.57% | 23.1% | -4.08% |
| BELOW85 | 9 | 22.2% | -5.12% | 11.1% | -12.67% | 11.1% | -19.37% |
| PULLBACK | 5 | 60.0% | -0.02% | 40.0% | -2.24% | 40.0% | -5.33% |

## Performance by RS Bucket

| RS | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 95+ | 247 | 43.3% | -3.2% | 36.4% | -8.88% | 39.0% | -10.85% |
| 90-94 | 31 | 51.7% | -1.95% | 44.8% | -6.95% | 41.4% | -6.92% |
| 85-89 | 21 | 45.0% | -2.07% | 25.0% | -8.06% | 50.0% | -4.99% |
| <85 | 16 | 13.3% | -5.67% | 6.7% | -12.96% | 6.7% | -18.96% |

## Performance by dist10 Bucket

| dist10 zone | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| tight (-2..0) | 14 | 23.1% | -1.92% | 23.1% | -2.71% | 38.5% | -4.96% |
| lifted (0..+5) | 99 | 40.2% | -1.96% | 27.2% | -9.24% | 28.3% | -11.53% |
| extended (>+5) | 195 | 45.4% | -3.76% | 39.9% | -9.19% | 43.2% | -10.59% |
| pullback (-5..-2) | 6 | 50.0% | -4.75% | 33.3% | -6.67% | 50.0% | -4.88% |
| deep-pb (<-5) | 1 | 0.0% | -0.44% | 0.0% | -0.44% | 0.0% | -0.44% |

## Performance by 1M Momentum Bucket

| 1M% | N | 5d Win% | 5d Avg% | 10d Win% | 10d Avg% | 20d Win% | 20d Avg% |
|---|---:|---:|---:|---:|---:|---:|---:|
| 20-29% | 129 | 37.5% | -3.14% | 27.5% | -9.37% | 32.5% | -11.21% |
| 30-49% | 123 | 48.3% | -2.53% | 40.5% | -8.91% | 41.4% | -10.7% |
| 50+% | 63 | 42.4% | -4.25% | 39.0% | -7.62% | 44.1% | -8.58% |

## Top 12 Sectors (by 20d avg)

| Sector | N | 20d Win% | 20d Avg% |
|---|---:|---:|---:|
| Consumer Services | 5 | 75.0% | 4.59% |
| Commercial Services | 3 | 100.0% | 2.2% |
| Technology Services | 105 | 58.5% | -3.8% |
| Health Technology | 97 | 39.8% | -4.54% |
| Industrial Services | 7 | 0.0% | -6.14% |
| Health Services | 1 | 0.0% | -13.3% |
| Electronic Technology | 86 | 18.1% | -23.83% |
| Finance | 8 | 0.0% | -28.29% |
| Producer Manufacturing | 3 | 0.0% | -38.65% |

## Top 10 — 20d Returns

| Ticker | Date | Setup | RS | 1M% | Scan$ | 20d$ | Return |
|---|---|---|---:|---:|---:|---:|---:|
| MRNA | 10-06 | EXTENDED | 99.8 | +32.3% | 187.46 | 228.44 | +21.9% |
| GRAL | 10-01 | EXTENDED | 98.9 | +77.4% | 132.56 | 158.92 | +19.9% |
| CAI | 10-06 | TIGHT | 90.3 | +22.1% | 27.45 | 32.85 | +19.6% |
| NTSK | 10-05 | TIGHT | 90.9 | +27.3% | 18.42 | 22.00 | +19.4% |
| MRNA | 10-01 | EARLY | 99.8 | +43.6% | 188.94 | 222.76 | +17.9% |
| MRNA | 10-02 | TIGHT | 99.8 | +34.7% | 190.01 | 221.72 | +16.7% |
| RPD | 12-23 | TIGHT | 97.7 | +27.8% | 19.19 | 21.83 | +13.8% |
| GRAL | 09-30 | EXTENDED | 98.9 | +70.3% | 140.12 | 157.88 | +12.7% |
| ABSI | 10-01 | EXTENDED | 99.1 | +24.2% | 10.75 | 12.10 | +12.6% |
| MRNA | 09-30 | EXTENDED | 99.9 | +48.3% | 192.57 | 214.16 | +11.2% |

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
