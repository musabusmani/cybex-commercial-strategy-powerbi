Commercial Strategy Analysis (2023-2025): Power BI

An interactive Power BI dashboard analysing revenue, gross margin, discounting and channel mix for a simulated juvenile-products brand (car seats, strollers, carriers, kids furniture, accessories) across 8 markets and 4 sales channels.

Disclaimer: This is an independent portfolio project, not affiliated with or endorsed by CYBEX or any other company. All data is synthetic, generated with a script and AI assistance to practise commercial analytics. It is not real company data, and any resemblance to real results is coincidental.

<img width="1198" height="672" alt="Screenshot 2026-12-12 030656" src="https://github.com/user-attachments/assets/47b07982-c7a9-4d35-9acc-bb80cd6711eb" />


Business questions
How are revenue and gross margin developing year over year?
Which channels drive revenue, and which ones weaken margin?
How do discounting and margin differ by category?
Where does revenue come from by region?
What the dashboard shows (simulated data)
Headline KPIs: total revenue 10.31M EUR, revenue growth +9.8% YoY, gross margin 31.3%, average discount 8.3%.
Growth with thinning margin: revenue rises every year (2023 to 2025) while gross margin declines from about 32.1% to 30.7%.
Channel economics: Specialty Retail brings the most revenue and profit; Marketplaces earn the lowest margin and their margin falls from about 17% to about 10% between 2023 and 2025, while the other channels stay stable.
Mix: Western Europe and DACH are the largest regions; Car Seats and Strollers lead on units.
Data

commercial_sales_simulated.csv - about 10,500 rows, monthly, Jan 2023 - Dec 2025.

Column	Description
Date	Month start
ProductID, Product, Category	10 products in 5 categories
Market, Region	8 markets in 6 regions
Channel	Specialty Retail, Online DTC, Marketplaces, Department Stores
Units	Units sold
NetRevenue, COGS, GrossProfit	Amounts in EUR (GrossProfit also deducts channel fees)
AvgDiscount	Average discount off list price
Data model and measures
Sales fact table linked to a Date table (marked as date table).
DAX measures: Revenue, Gross Profit, Gross Margin %, Units, Avg Discount % (revenue-weighted), Revenue PY, Revenue YoY % (SAMEPERIODLASTYEAR), Margin Change (pp), Channel Share % (ALLSELECTED).
Tools

Power BI Desktop, DAX, Power Query, data modelling, custom report theme.

Files
ProjectC.pbit - Power BI template (open it and point it to the CSV when prompted)
ProjectC.pdf - exported report
ThemeProjectC.json - custom Power BI theme
commercial_sales_simulated.csv - dataset
Screenshot 2026-12-12 030656.png - preview image
How to open
Download commercial_sales_simulated.csv and ProjectC.pbit.
Open the template in the free Power BI Desktop (Windows) and select the CSV when asked.
Or just open ProjectC.pdf to see the report without installing anything.
Author

Muhammad Musab Usmani - MSc International Information Systems, FAU Erlangen-Nürnberg LinkedIn
