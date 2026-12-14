# Model steps (Power BI Desktop)

1. Load the 4 CSV files from `data/` (fact_sales, dim_product, dim_region, dim_date). In Power Query, set `Date` columns to Date type.
2. Open **Model view** and create relationships (many-to-one, single direction):
   - fact_sales[ProductID] -> dim_product[ProductID]
   - fact_sales[RegionID] -> dim_region[RegionID]
   - fact_sales[Date] -> dim_date[Date]
3. Select dim_date, then **Table tools > Mark as date table** and choose `Date`.
4. Sort `MonthName` by `MonthNumber` (Column tools > Sort by column).
5. Hide the key columns in report view (right click > Hide in report view): ProductID, RegionID, OrderID in fact_sales, and the key columns in the dimensions.
6. Add the measure `Total Sales = SUM(fact_sales[Amount])` and test it in a table by Quarter and Region.
7. Screenshots (Win + Shift + S): Model view, Mark as date table, a visual using Quarter and Region.

Check: Total Sales should be 114,670.

## Optional: build the date table with DAX instead of CSV
```
Date Table = CALENDAR(DATE(2026,1,1), DATE(2026,6,30))
```
