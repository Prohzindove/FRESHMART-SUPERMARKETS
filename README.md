<img width="1389" height="556" alt="image" src="https://github.com/user-attachments/assets/b75764cb-6e53-461a-a8ee-9bd13a7ceaa3" />

# Basket Analysis | Why Is Our Basket Getting Smaller?
A retail analytics case study using FreshMart’s representative 2025 transaction sample. The analysis investigates whether customers spent less and bought fewer items per transaction, where the decline was concentrated, and which interventions FreshMart could test.

# Data and workflow
The source workbook contains 64,330 transactions, 42 stores, and 119 stockout records. The Python notebook joins transactions to store attributes using the store ID and flags recorded stockouts using the store ID and transaction date. It compares January–June (H1) with July–December (H2), charts monthly basket trends, and examines differences by basket size, loyalty status, store format, province, nearby competition, and stockout status.

# Results
| Metric | H1 2025 (Jan–Jun) | H2 2025 (Jul–Dec) | Change |
|---|---:|---:|---:|
| Transactions | 31,109 | 33,221 | +6.79% |
| Sample revenue | R9,022,059.33 | R8,674,054.67 | −3.86% |
| Average basket value | R290.01 | R261.10 | −9.97% |
| Average items per basket | 14.22 | 12.72 | −10.56% |

- Smaller trips became more common. The share of baskets with 1–5 items rose from 28.48% in January to 40.76% in December. The share with 16–30 items fell from 51.65% to 39.64%.
- Declines were uneven. Average basket value fell by 12.29% for non-loyalty shoppers and 7.04% for loyalty shoppers. Large stores and Gauteng recorded the steepest declines within their respective comparisons.
- Nearby competition and recorded stockouts were associated with weaker baskets. Average basket value declined by 15.79% at stores with a nearby competitor and 7.20% at stores without one. Baskets averaged R232.24 on store-days with recorded stockouts and R275.49 on other store-days.

# Business recommendations
Run a 6–8 week pilot to test basket-building offers in Large stores and Gauteng, loyalty enrolment incentives for non-loyalty shoppers, targeted responses at stores with nearby competitors, and improvements in product availability. Compare pilot stores with matched control stores and track average basket value, items per basket, and the share of 1–5 item trips before deciding whether to scale.

# Limitations
The workbook is a sample of FreshMart transactions, and transaction counts serve as a proxy for store visits. Stockout records cover September to December 2025. The competition and stockout comparisons are observational, so their effects require further testing.
