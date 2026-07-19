# Power BI Build Guide — Customer Retention & Churn Dashboard

Data source: `data/powerbi_flat_export.csv` (1,000 rows, one row per order, already
joined with customer info and pre-computed retention flags — no relationships needed).

## 1. Get the Data
1. Open **Power BI Desktop** → **Home → Get Data → Text/CSV**
2. Select `powerbi_flat_export.csv` → **Load** (Transform not required, data is clean)
3. Confirm column types: `Order_Date` → Date, `Total_Sales`/`Unit_Price` → Decimal,
   `Quantity`/`Customer_Total_Orders`/`Age` → Whole Number, rest → Text

## 2. Create the KPI Measures
Go to **Modeling → New Measure** and add each of these (paste as-is):

```DAX
Total Revenue = SUM(powerbi_flat_export[Total_Sales])

Total Orders = COUNTROWS(powerbi_flat_export)

Total Customers = DISTINCTCOUNT(powerbi_flat_export[Customer_ID])

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Repeat Customers =
CALCULATE(
    DISTINCTCOUNT(powerbi_flat_export[Customer_ID]),
    powerbi_flat_export[Customer_Type] = "Repeat"
)

Repeat Purchase Rate % = DIVIDE([Repeat Customers], [Total Customers]) * 100

Customer Churn Rate % = 100 - [Repeat Purchase Rate %]

Revenue per Customer = DIVIDE([Total Revenue], [Total Customers])
```

## 3. Build the KPI Cards (top row)
Insert → **Card** visual, once for each measure:
`Total Revenue`, `Average Order Value`, `Repeat Purchase Rate %`, `Customer Churn Rate %`, `Revenue per Customer`

Format each card: Data label size 28pt, add a title matching the KPI name.

## 4. Build the Deep-Dive Visuals
| Visual | Type | Fields |
|---|---|---|
| Repeat Rate by Age Group | Clustered bar chart | Axis: `Age_Group`, Value: `Repeat Purchase Rate %` (or use `Customer_Type` as legend with count) |
| Repeat Rate by City | Bar chart / Map | Axis: `City`, Value: `Repeat Purchase Rate %`; or a **Filled Map** with `City` on Location, `Total Revenue` on Color saturation |
| Category Revenue Contribution | Donut / Pie chart | Legend: `Category`, Value: `Total Revenue` |
| New vs Repeat Orders Trend | Line/stacked column chart | Axis: `Order_Month`, Legend: `Order_Type`, Value: Count of `Order_ID` |
| Customer Type Split | Donut chart | Legend: `Customer_Type`, Value: `Total Customers` measure |

To build "Repeat Rate by X" bars directly: put `Age_Group` (or `City`) on Axis and
drag `Customer_ID` to Values as **Count Distinct**, then add a second measure using
the `Repeat Customers` DAX pattern filtered by that column, and set it to show as
% of the total via a quick measure, OR simply visualize `Customer_Type` count by
segment (stacked bar of One-Time vs Repeat) — this is the simplest and still tells
the story clearly.

## 5. Add Interactivity
1. Insert → **Slicers** for: `City`, `Category`, `Gender`, `Age_Group`, `Order_Month`
2. Arrange slicers in a left-hand panel or top filter bar
3. Enable **cross-filtering**: click any visual and confirm other visuals update
   (Format → Edit Interactions if you need to fine-tune which visuals filter which)

## 6. Polish
- Page title: "ApexPlanet Customer Retention & Churn Dashboard"
- Use a consistent color theme (View → Themes)
- Add a text box under the KPI cards summarizing the headline finding:
  *"94.5% of customers never return after their first order"*

## 7. Publish & Share the Live Link
1. **Home → Publish** → sign in / sign up for a free Power BI account → choose
   "My Workspace" → Publish
2. In the browser, open the published report → **File → Embed report → Publish to web (public)**
   (only if the data is not sensitive — this dataset is synthetic/anonymized, so it's fine)
3. Copy the **Publish to web** link — this is your "live dashboard" link for GitHub and LinkedIn
4. Alternative if you don't want a public link: use **Share** to generate a link that
   requires a Microsoft/Power BI account to view

## 8. Add the Link to GitHub
Add this line to the main `README.md`:
```markdown
## Live Dashboard
🔗 [View the interactive Power BI dashboard](PASTE_YOUR_PUBLISH_TO_WEB_LINK_HERE)
```
