# Dorm Utility Analysis

Data cleaning and analysis of one year of rent, electricity and water bills from a small 30-room dormitory in Thailand (my family's business).

**Data:** 360 monthly bills (30 rooms × 12 months), digitised from a handwritten ledger.
**Tools:** Google Sheets (cleaning rules), Python — pandas, NumPy, matplotlib, scikit-learn.

---

## Problem

The dorm's bills were kept in a paper notebook. Nobody could easily answer:

- Is the billing data correct?
- How does electricity use change through the year, and how much is driven by heat?
- Are any rooms using electricity or water abnormally (leaks, faulty meters)?
- Which rooms struggle to pay on time, and how can we support them?

## Data cleaning

| Issue found | Rows | How it was handled |
|---|---|---|
| Electricity read from the meter | 337 | Kept as is |
| Tenant pays the electricity company directly | 12 | Excluded from electricity analysis |
| Flat fee, meter not read | 6 | Excluded from usage analysis |
| Unreadable entry | 2 | Excluded |
| No data / water and electricity combined | 3 | Excluded |
| Typos (value not a multiple of the unit price) | 2 | Corrected — the total confirmed the right value |

**Recovering usage from money:** electricity is billed at 7 THB/unit and water at 17 THB/unit, so units = amount ÷ price.

**Reconciliation:** every row was checked against `rent + electricity + water = total`. All 23 mismatches are explained (separate air-conditioning charge 12, arrears/instalments 6, rounding ≤ 5 THB 3, discounts 2).

**Limitation:** 137 water rows (38%) are at the 100 THB minimum charge, so real water use is unknown for those months. Water results are less reliable than electricity results.

## Key findings

### Late payments are concentrated on the ground floor
| | Share of months paid late |
|---|---|
| Ground floor (6 rooms, rent 3,000 THB) | **37.5%** |
| Floors 2–3 (24 rooms, rent 1,600 THB) | **1.7%** |

- 27 of the 32 late months come from three ground-floor rooms.
- Correlation between a room's average bill and its late months: **0.48** (moderate).
- But the room with the **highest** average bill (6,378 THB/month) was **never** late, and two other ground-floor rooms were never late either — bill size alone does not explain late payment.
- With 30 rooms and one year of data this is an observation, not a causal conclusion (rent level and electricity use are both higher on the ground floor).

**Business suggestion:** offer instalment plans up front to ground-floor tenants and help check high-usage rooms for wasteful appliances — support tenants rather than screen them out.

### Seasonality, temperature and anomalies
See the notebook for: monthly electricity use per room, correlation with monthly temperature (Open-Meteo, regional average), and anomaly detection (per-room z-score compared with Isolation Forest) with a room × month heatmap.

## Privacy

- No tenant names, dorm name or exact location are included.
- Rooms are anonymised as `R01`–`R30`; ledger notes are removed from the public data.
- Temperature uses a city-centre location, not the dorm's address.

## Files

| File | Contents |
|---|---|
| `dorm_utility_analysis.ipynb` | Full analysis (run in Google Colab) |
| `utility_clean_public.csv` | Cleaned, anonymised data |

## Next steps

- Record actual meter readings (previous/current) so every bill can be verified.
- Collect a second year of data for forecasting.
- Get the building's total bills from the electricity and water authorities to measure losses (e.g. leaks in common areas).
