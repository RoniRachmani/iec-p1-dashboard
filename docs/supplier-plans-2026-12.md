# Private electricity supplier plans (Israel, Dec 2026)

Source: Supermarker electricity comparison ([supermarker.themarker.com/bills/electricity](https://www.supermarker.themarker.com/bills/electricity)), supplier terms verified 02/10/2026–12/12/2026.

The dashboard's "Supplier plans" card uses these 23 offers, coded in [`tariffs/plans.json`](../tariffs/plans.json). All discounts are off the IEC uniform residential energy charge (`63.52 ag/kWh` incl. 18% VAT, unchanged from the [July 2026 IEC tariff sheet](reference/tariffs/iec-electricity-tariffs-2026-07.pdf)). Fixed distribution, supply, and kVA capacity charges remain undiscounted.

Supersedes the [July 2026 snapshot](supplier-plans-2026-07.md).

## Summary of offers

| Supplier | Plan | Discount | When | Notes / Fees |
|---|---|---|---|---|
| Super Power (Electra) | Fixed (POWER) | 6.5% | All hours | |
| Super Power (Electra) | Day (מסלול יום) | 21% | Sun–Thu 07:00–17:00 | Smart meter (up from 16% in Jul 2026) |
| Super Power (Electra) | 10X10 | 10% | Sun–Thu 10:00–22:00 | Smart meter |
| Super Power (Electra) | Night Plus (לילה פלוס) | 21% | Sun–Thu 23:00–07:00 | Smart meter |
| Bezeq Energy | Fixed (24/7) | 6% | All hours | |
| Bezeq Energy | Smart day (חוסכים חכם ביום) | 15% | Sun–Thu 07:00–17:00 | Smart meter; excludes Israeli holidays & eves |
| Bezeq Energy | Smart night (חוסכים חכם בלילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter; excludes Israeli holidays & eves |
| Bezeq Energy | Smart weekend (חוסכים חכם בסופ״ש) | 25% | Fri 12:00–Sat 18:00 | Smart meter |
| Cellcom Energy | Weekdays (חסכון משתלם) | 7.5% | Sun–Thu, all hours | No Fri–Sat discount |
| Cellcom Energy | Day (חסכון ביום) | 20% | Sun–Thu 07:00–17:00 | Smart meter (up from 15% in Jul 2026) |
| Cellcom Energy | Afternoon / evening (חסכון למשפחות) | 18% | Sun–Thu 14:00–20:00 | Smart meter |
| Cellcom Energy | Night (חסכון בלילה) | 15% | Every day 23:00–07:00 | Smart meter; all 7 nights/week |
| Hot Energy | Fixed (24/7) | 5% | All hours | Open to all; excludes solar meters |
| Hot Energy | Fixed, Hot / Next customers | 6% | All hours | Hot or Next TV customers only (was 7% in Jul 2026) |
| Hot Energy | Day (חוסכים ביום) | 15% | Sun–Thu 07:00–17:00 | Smart meter; excludes solar meters |
| Hot Energy | Night (חוסכים בלילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter; excludes solar meters |
| Amisragaz | Fixed | 6% | All hours | Open to all |
| Amisragaz | Fixed, gas customers | 7% | All hours | Amisragaz central/tank gas customers only |
| Pazgas | Fixed (חוסכים קבוע) | 6% | All hours | **₪2.90/mo fixed fee** incl. VAT (~₪35/yr) |
| Pazgas | Accumulation (צוברים קבוע) | 10% cashback | All hours | Credit in Yellow app, capped at **₪50/mo** (₪600/yr); **₪2.90/mo** bill fee; pinned outside bill-discount ranking |
| Partner | Fixed | 5% / 6% / 7% | All hours | Year 1 / Year 2 / Year 3+ (evaluated at Year 1 = 5%) |
| Partner | Work from home (עובדים מהבית) | 15% | Sun–Thu 07:00–17:00 | Smart meter |
| Partner | Night (חיות לילה) | 20% | Sun–Thu 23:00–07:00 | Smart meter |

## Modelling notes

- **Holidays (`exclude_holidays`):** `server.py` includes Israeli statutory holidays and holiday eves for 2025–2028 and skips them for plans marked `"exclude_holidays": true` (Bezeq Smart day & Smart night).
- **Overnight windows (`23:00–07:00`):** By default a window with `to < from` belongs to the night it starts on (Sun–Thu nights include Fri 00:00–07:00 and exclude Sun 00:00–07:00). Set `"calendar_day": true` on a plan to match each hour's own calendar day instead.
- **Mandatory monthly fees (`fee_monthly`):** Prorated over the evaluated period and subtracted from bill savings.
- **IEC CSV import:** `POST /api/plans/csv` (or the **Import IEC CSV** button on the dashboard) evaluates all plans against an IEC smart-meter export (`meter_LP_*.csv`, v2024 3-column or v2025 6-column) without modifying the live SQLite log.
