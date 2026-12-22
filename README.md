# Logistics Supply Chain Dashboard (Power BI)

Cleaned a messy 51,714-row shipment dataset in Power Query and built a one-page Power BI dashboard on carrier performance, delivery success and claims.

![Dashboard](dashboard.png)

**Tools:** Power BI Desktop, Power Query (M), DAX

## Dataset
51,714 shipment records (51,000 after removing duplicates), 36 columns: carrier, origin/destination, weight, cost, pickup and delivery dates, delay reason, claims, CO₂ and customer satisfaction.

## Data cleaning (Power Query / M)
1. **Duplicates:** removed 714 fully duplicate rows.
2. **Inconsistent text:** standardised country names (e.g. `GERMANY`, `Deutschland`, `DE` → `Germany`) and the casing of status values.
3. **Mixed date formats:** each of the three date columns mixed 4 formats (ISO, DD/MM/YYYY, MM/DD/YYYY, DD-MM-YYYY, DD Mon YYYY). Wrote custom M logic to parse each one; ambiguous slash dates were resolved by treating the number above 12 as the day.
4. **Invalid date sequences:** about a third of rows had impossible dates (e.g. delivery before pickup). Instead of deleting them, added a `date_sequence_valid` flag; time-based visuals use valid rows only.
5. **Invalid values:** nulled weights ≤ 0 kg or > 500 kg (282 rows), made 87 negative shipping costs positive, filled missing insurance cost with 0 and missing delay reason with "No Delay", and cleared claim amounts on 3,715 shipments where no claim was filed.
6. **Restructuring:** split `package_dimensions_cm` into `length_cm`, `width_cm`, `height_cm`.

## Dashboard
- KPI cards: Claim Rate, Average Claim Amount
- Shipment issues (damaged / delayed / lost) by carrier
- Delivery success rate by destination country
- Shipping cost vs distance
- Monthly shipment volume (valid dates only)
- Delivery success rate over time (valid dates only)

## Key findings
- Damaged, delayed and lost rates are almost the same across all 9 carriers.
- Delivery success rate (28–33%) barely changes by destination country.
- Shipping cost shows no clear link to distance.
- About 50% of shipments have a claim filed; the average claim is €379.36.
- A large share of records had inconsistent delivery dates — flagged, not discarded.

**Note:** the very even results suggest the dataset is synthetic, so the main value of this project is the data cleaning and validation work.

## Files
| File | Description |
|---|---|
| `logistics_dashboard-FINAL.pbix` | Power BI report |
| `logistics_report.pdf` | Short project report |
| `logistics_supply_chain.csv` | Raw data |
| `logistics_supply_chain_cleaned.csv` | Cleaned data |
