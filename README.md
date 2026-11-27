# ☕ Coffee Shop Sales Analysis
 
An Excel dashboard analysing **149,116 transactions** from **3 coffee shop locations** in New York (Astoria, Hell's Kitchen, Lower Manhattan) over **Jan to Jun 2023**.
 
> **Dataset:** sample / practice data, not real company data.
 
> **Headline:** Revenue doubled from January to June, Coffee and Tea bring in 67% of sales, and almost half of all revenue arrives in the 7 to 10 AM morning rush.
 
## 🔑 KPIs
 
| Metric | Value |
|---|---|
| Total Revenue | $698.8K |
| Transactions | 149,116 |
| Items Sold | 214,470 |
| Average Bill | $4.69 |
| Items per Transaction | 1.44 |
| Average Daily Revenue | about $3.9K |
| Stores | 3 |
| Products | 80 |
 
*(The dataset does not state a currency; $ is assumed from the New York locations.)*
 
## 📈 Key Findings
 
1. **Strong growth.** Monthly revenue rose from 81.7K (Jan) to 166.5K (Jun), up 104%. February dipped 6.8% (a shorter month), and growth slowed to 6.2% in June.
2. **Coffee and Tea dominate.** Coffee (270K, 38.6%) and Tea (196K, 28.1%) together make up 66.7% of revenue. Bakery adds 11.8% and Drinking Chocolate 10.4%.
3. **Barista Espresso is the top product type** at 91.4K (13.1% of revenue), followed by Brewed Chai tea (77.1K) and Hot chocolate (72.4K).
4. **Morning rush drives the business.** The 7 to 10 AM hours produce about 46% of revenue, peaking at 10 AM (12.7%). Revenue drops sharply after 11 AM and stays flat (about 6% per hour) through 5 PM. After 6 PM it contributes only about 9%.
5. **Stores perform almost equally.** Hell's Kitchen leads (236.5K), then Astoria (232.2K) and Lower Manhattan (230.1K), a gap of under 3%. Lower Manhattan has the highest average bill ($4.81) and sells the most items.
6. **Stores differ in product mix.** Hell's Kitchen sells much more Coffee beans (18.6K vs 10.2K in Astoria) but far less Branded merchandise (1.9K vs 5.5K to 6.2K elsewhere).
7. **Weekdays are very even.** Daily revenue ranges only from 96.9K (Saturday) to 101.7K (Monday), about 5%.
8. **Mostly small baskets.** 58% of transactions contain a single item, and only about 2% have 3 or more.
9. **Premium lines are niche but valuable.** Coffee beans (avg price $21) and Branded items (avg $17.7) have few transactions but a high price per sale.
## 💡 Recommendations
 
- **Staff and stock for the 7 to 10 AM rush**, and consider speed-of-service improvements (pre-orders, express lane).
- **Create afternoon and evening demand** with promotions, since revenue per hour is less than half the morning peak.
- **Raise basket size** through bundles, for example a drink plus a Bakery item, since most orders are a single item.
- **Grow premium lines** (Coffee beans, Branded merchandise), especially in Hell's Kitchen for Branded and in Astoria for Coffee beans, where each store lags.
- **Watch the growth slowdown** in June and test whether the Jan to May climb is seasonal or sustainable once more months of data are available.

## 🛠️ Tools & Skills
 
Microsoft Excel (PivotTables, charts, dashboard design) · Data Cleaning · Data Visualization · Business Analysis
 
## ⚠️ Data Notes
 
- Covers only **Jan to Jun 2023** (181 days), so yearly seasonality cannot be assessed.
- No missing values or duplicate transactions were found, and `Total_Bill` equals `quantity × unit price` on every row.
- **Size** is "Not Defined" for about 31% of revenue (for example bakery, beans and merchandise), so size analysis is limited.
- Profit and cost data are not available, so findings are about revenue, not profitability.
 
