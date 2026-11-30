# Weekly Sales Insights Report

**Project:** Retail Sales Performance Dashboard
**Data period:** January – December 2025 (10,000 sales)

> **Sample output.** The Azure DevOps pipeline was not run because no access was available.
> This report shows what the pipeline would produce each week. All numbers come from the
> project's real Week 3 and Week 4 results.

---

## 1. Key metrics

| Metric | Value |
|---|---|
| Total sales (rows) | 10,000 |
| Units sold | 35,212 |
| Total revenue | 3,243,990.99 |
| Total profit | 914,783.28 |
| Overall profit margin | 28.20% |
| Units returned | 1,891 (5.37%) |

---

## 2. Revenue and profit by product

| Product | Category | Units sold | Revenue | Profit | Margin | Return rate |
|---|---|---|---|---|---|---|
| Smart Watch | Electronics | 8,512 | 1,552,588.05 | 366,866.45 | 23.63% | 5.26% |
| Headphones | Electronics | 10,050 | 827,983.38 | 267,255.54 | 32.28% | 2.74% |
| Coffee Maker | Home | 7,642 | 417,563.15 | 122,006.93 | 29.22% | 4.15% |
| Running Jacket | Apparel | 5,304 | 360,870.89 | 124,577.69 | 34.52% | 14.40% |
| Yoga Mat | Sports | 3,704 | 84,985.52 | 34,076.67 | 40.10% | 2.35% |

## 3. Profit margin by category

| Category | Revenue | Profit | Profit margin |
|---|---|---|---|
| Sports | 84,985.52 | 34,076.67 | 40.10% |
| Apparel | 360,870.89 | 124,577.69 | 34.52% |
| Home | 417,563.15 | 122,006.93 | 29.22% |
| Electronics | 2,380,571.43 | 634,121.99 | 26.64% |

## 4. Top 3 best-selling products (by units sold)

| Rank | Product | Units sold | Revenue |
|---|---|---|---|
| 1 | Headphones | 10,050 | 827,983.38 |
| 2 | Smart Watch | 8,512 | 1,552,588.05 |
| 3 | Coffee Maker | 7,642 | 417,563.15 |

## 5. Underperforming products

A product is flagged if its revenue is below the average product revenue, or if more than 10% of
its units are returned.

| Product | Revenue | Return rate | Reason |
|---|---|---|---|
| Yoga Mat | 84,985.52 | 2.35% | Low sales |
| Running Jacket | 360,870.89 | 14.40% | Low sales + high returns |
| Coffee Maker | 417,563.15 | 4.15% | Low sales |

---

## 6. Top 5 lowest performing stores

Ranked by average monthly revenue, lowest first. This is the content of `bottom5_stores.log`.
The project has only 5 stores, so all of them are listed.

```
1. Store 1 - avg monthly revenue 52,071.57
2. Store 2 - avg monthly revenue 53,158.42
3. Store 3 - avg monthly revenue 53,343.20
4. Store 4 - avg monthly revenue 55,518.45
5. Store 5 - avg monthly revenue 56,240.94
```

| Rank | Store | Avg monthly revenue | Total revenue |
|---|---|---|---|
| 1 | Store 1 | 52,071.57 | 624,858.88 |
| 2 | Store 2 | 53,158.42 | 637,900.99 |
| 3 | Store 3 | 53,343.20 | 640,118.44 |
| 4 | Store 4 | 55,518.45 | 666,221.39 |
| 5 | Store 5 | 56,240.94 | 674,891.29 |

---

## 7. Key insights

- **Electronics drives the business.** It brings in about 73% of all revenue but has the lowest
  margin (26.64%).
- **Smart Watch earns the most revenue but the lowest margin** (23.63%) of all products.
- **Running Jacket has a return problem.** At 14.40%, its return rate is well above the 10% limit
  and about 2.7 times the overall rate (5.37%).
- **Yoga Mat sells the least but earns the best margin** (40.10%), so growing its sales would
  raise profit.
- **Stores perform similarly.** Store 5's average monthly revenue is only about 8% higher than
  Store 1's, so no store is far behind.

## 8. Suggested actions

1. Check why Running Jacket is returned so often (sizing, quality or description).
2. Review the discounts and costs on Smart Watch to improve its margin.
3. Consider a promotion for Yoga Mat, since each sale earns a high margin.
4. Look at what Store 5 does differently from Store 1.

---

*Source files: `cleaned_sales.csv`, `underperforming_products.csv`, `store_summary.csv`,
`bottom5_stores.csv` and `bottom5_stores.log`, as published by the pipeline.*
