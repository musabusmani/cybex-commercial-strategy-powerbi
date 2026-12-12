# Commercial Strategy & Channel Margin Dashboard (2023-2025)

An interactive **Power BI** dashboard analysing revenue, gross margin, discounting and channel mix for a **simulated** juvenile-products brand (car seats, strollers, carriers, kids furniture, accessories) across 8 markets and 4 sales channels.

> **Disclaimer:** All data in this project is **synthetic**. It was generated with a script (with AI assistance) to practise commercial analytics. It does not come from, and is not affiliated with, any real company. Any resemblance to a real company's results is coincidental.

![Dashboard preview](dashboard-preview.png)

## Business questions
- How are revenue and gross margin developing year over year?
- Which channels and markets drive growth, and which ones erode margin?
- Where does discounting hurt profitability?
- How is the channel mix shifting (retail, online DTC, marketplaces, department stores)?

## Key findings (on the simulated data)
- **Growth with thinning margin:** revenue grew from 3.09M EUR (2023) to 3.77M EUR (2025), about +10% in 2025, while gross margin slipped from 32.1% to 30.7%.
- **Marketplaces are the margin leak:** marketplace gross margin fell from 17.0% to 10.3%. In Italy and Spain it turned negative in 2025 as average discounts rose to about 34%.
- **Channel mix is shifting:** Online DTC grew from 15.4% to 24.8% of revenue, while department stores fell from 17.3% to 11.0%. DTC holds roughly a 33% margin.
- **Seasonality:** November and December account for about 22% of annual revenue.
- **Suggested action:** cap marketplace discounting in Italy and Spain and test shifting volume to Online DTC.

## Data
`commercial_sales_simulated.csv` - about 10,500 rows, monthly, Jan 2023 - Dec 2025.

| Column | Description |
|---|---|
| Date | Month start |
| ProductID, Product, Category | 10 products in 5 categories |
| Market, Region | 8 markets in 6 regions |
| Channel | Specialty Retail, Online DTC, Marketplaces, Department Stores |
| Units | Units sold |
| NetRevenue, COGS, GrossProfit | Amounts in EUR (GrossProfit also deducts channel fees) |
| AvgDiscount | Average discount off list price |

## Data model and measures
- Star-style model: `Sales` fact table linked to a `Date` table (marked as date table).
- Key DAX measures: Revenue, Gross Profit, Gross Margin %, Units, Avg Discount % (revenue-weighted), Revenue PY and Revenue YoY % (`SAMEPERIODLASTYEAR`), Margin Change (pp), Channel Share % (`ALLSELECTED`), Margin Status (flag for loss-making or low-margin segments).

## Tools
Power BI Desktop, DAX, Power Query, data modelling.

## Files
- `Commercial_Dashboard.pbix` - Power BI report
- `Commercial_Dashboard.pdf` - exported report pages
- `commercial_sales_simulated.csv` - dataset
- `README.md` - this file

## How to open
Download the `.pbix` and open it with the free Power BI Desktop (Windows). The PDF shows all pages without installing anything.

## Author
Muhammad Musab Usmani - MSc International Information Systems, FAU Erlangen-Nürnberg
[LinkedIn](https://linkedin.com/in/musab-usmani-443548203)
