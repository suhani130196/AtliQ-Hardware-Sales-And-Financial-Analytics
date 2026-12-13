# AtliQ Hardware: Sales and Financial Analytics in Excel

## Project overview

This project uses Microsoft Excel to analyze AtliQ Hardware's sales and financial performance. The reports compare customers, products, divisions and markets, and examine net sales, cost of goods sold (COGS) and gross margin across fiscal years 2019–2021.

The analysis supports business questions such as which markets generate the most revenue, how sales compare with targets, and whether sales growth is accompanied by stronger margins.

## Objectives

- Evaluate customer and market sales performance across fiscal years.
- Compare 2021 market sales with targets.
- Analyze products by sales growth, quantity sold and first appearance in 2021.
- Compare division-level net sales and growth.
- Examine gross margin by market, fiscal month, quarter and sub-zone.

## Tools and skills

- **Microsoft Excel:** PivotTables, filtering, sorting and financial reporting.
- **Power Query and Excel Data Model:** query connections and model-backed PivotTables for reporting.
- **Business analysis:** year-over-year comparison, target variance, product and market analysis.
- **Financial metrics:** net sales, COGS, gross margin and gross margin percentage.

## Reports

| Report                         | Analysis                                                                                                    |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Customer net sales performance | Customer sales for 2019–2021 and comparison between 2020 and 2021.                                          |
| Market performance vs target   | Country-level sales and 2021 target variance.                                                               |
| Product performance            | Selected products by sales growth, highest and lowest quantities, and products with no reported 2020 sales. |
| Division report                | Net sales and growth for N&S, P&A and PC.                                                                   |
| Profit and loss                | Net sales, COGS, gross margin and GM% by fiscal year, month and market.                                     |
| Gross margin by sub-zone       | Quarterly GM% comparisons for fiscal years 2019–2021.                                                       |

## Business questions and findings

All monetary values below are in **USD millions**, as displayed in the reports. Reported values are rounded.

### 1. Which products showed the highest net sales growth from 2020 to 2021?

The workbook’s “Top 10 Products” PivotTable uses **net sales** as its top-10 filter, not the growth measure. The table below sorts those selected products by their reported growth percentage. It therefore does not establish the top 10 products by growth across the full dataset.

| Product                              | 2020 net sales ($M) | 2021 net sales ($M) |   Growth |
| ------------------------------------ | ------------------: | ------------------: | -------: |
| AQ Mx NB                             |                0.03 |                 1.4 | 5,623.5% |
| AQ Smash 2                           |                0.43 |                11.2 | 2,489.5% |
| AQ LION x3                           |                0.07 |                 1.2 | 1,692.3% |
| AQ LION x2                           |                0.05 |                 0.9 | 1,668.9% |
| AQ LION x1                           |                0.05 |                 0.8 | 1,619.5% |
| AQ Home Allin1                       |                0.67 |                 5.2 |   669.0% |
| AQ Electron 4 3600 Desktop Processor |                3.02 |                19.4 |   541.3% |
| AQ Pen Drive DRC                     |                0.65 |                 3.8 |   487.7% |
| AQ GT 21                             |                0.78 |                 4.4 |   461.1% |
| AQ Zion Saga                         |                0.69 |                 3.6 |   428.5% |

High growth percentages can reflect a small starting value. The displayed sales values are rounded, so recalculating from them may not reproduce the reported growth exactly.

### 2. How did each division perform?

| Division  | 2020 net sales ($M) | 2021 net sales ($M) |     Growth |
| --------- | ------------------: | ------------------: | ---------: |
| N&S       |                51.4 |                94.7 |      84.4% |
| P&A       |               105.2 |               338.4 |     221.5% |
| PC        |                40.1 |               165.8 |     313.7% |
| **Total** |           **196.7** |           **598.9** | **204.5%** |

P&A generated the highest net sales in 2021, while PC recorded the highest percentage growth among the three divisions.

### 3. Which products had the highest and lowest quantities sold?

The report displays quantity in millions and does not specify a time filter for these tables. Values are rounded, so ties and products displayed as 0.0M cannot be ranked more precisely from the PDF.

| Report group | Product                  | Quantity (millions) |
| ------------ | ------------------------ | ------------------: |
| Top 5        | AQ Master wired x1 Ms    |                 4.2 |
| Top 5        | AQ Master wireless x1 Ms |                 4.1 |
| Top 5        | AQ Gamers Ms             |                 4.0 |
| Top 5        | AQ Gamers                |                 3.4 |
| Top 5        | AQ Master wireless x1    |                 3.4 |
| Bottom 5     | AQ Gamer 1               |                 0.1 |
| Bottom 5     | AQ GEN Z                 |                 0.1 |
| Bottom 5     | AQ Home Allin1           |                 0.0 |
| Bottom 5     | AQ HOME Allin1 Gen 2     |                 0.0 |
| Bottom 5     | AQ Smash 2               |                 0.0 |

### 4. Which products were identified as new in 2021?

The report identifies the following products as new in 2021, with no 2020 sales shown. Together they generated **$176.2M** in 2021 net sales.

| Product                              | 2021 net sales ($M) |
| ------------------------------------ | ------------------: |
| AQ Qwerty                            |                22.0 |
| AQ Trigger                           |                20.7 |
| AQ Gen Y                             |                19.5 |
| AQ Trigger Ms                        |                17.9 |
| AQ Wi Power Dx3                      |                17.2 |
| AQ Qwerty Ms                         |                15.4 |
| AQ Electron 3 3600 Desktop Processor |                14.2 |
| AQ Maxima Ms                         |                13.7 |
| AQ GEN Z                             |                11.7 |
| AQ Marquee P3                        |                 4.9 |
| AQ Clx3                              |                 4.4 |
| AQ Lumina Ms                         |                 4.2 |
| AQ HOME Allin1 Gen 2                 |                 3.5 |
| AQ MB Lito                           |                 2.8 |
| AQ MB Lito 2                         |                 2.3 |
| AQ Marquee P4                        |                 1.7 |

A missing or zero 2020 sales value is a useful flag for investigation, but it does not by itself prove a product launched in 2021. Growth from a zero baseline is undefined, even if a report displays 0%.

### 5. What were the top five countries by 2021 net sales?

| Rank | Country        | 2021 net sales ($M) |
| ---: | -------------- | ------------------: |
|    1 | India          |               161.3 |
|    2 | USA            |                87.8 |
|    3 | South Korea    |                49.0 |
|    4 | Canada         |                35.1 |
|    5 | United Kingdom |                34.2 |

These five countries contributed **$367.2M**, approximately **61.3%** of total 2021 net sales.

## P&L business questions and findings

The following questions use the P&L reports for fiscal years, months, markets, and sub-zones. Monetary values are in USD millions and rounded as displayed.

### 6. How did sales, costs and gross margin change across fiscal years?

| Metric         | FY 2019 | FY 2020 | FY 2021 |
| -------------- | ------: | ------: | ------: |
| Net sales      |  $87.5M | $196.7M | $598.9M |
| COGS           |  $51.2M | $123.4M | $380.7M |
| Gross margin   |  $36.2M |  $73.3M | $218.2M |
| Gross margin % |   41.4% |   37.3% |   36.4% |

Net sales and gross margin increased each year, but the gross margin percentage fell by **5.0 percentage points** between FY 2019 and FY 2021. This means a smaller share of sales remained after COGS; the reports alone do not establish why.

### 7. Did costs grow faster than sales in FY 2021?

Yes. The P&L report shows COGS increased by approximately **209%**, compared with approximately **204%** for net sales from FY 2020 to FY 2021. Gross margin percentage decreased from 37.3% to 36.4%. Growth figures are rounded as shown in the P&L report.

### 8. Which fiscal month generated the highest net sales in FY 2021?

**December**, in fiscal Q2, generated the highest monthly net sales at **$78.1M**. Its COGS was $49.8M and gross margin was $28.3M, with a 36.3% gross margin. The report uses a September–August fiscal year.

### 9. Which markets had the highest and lowest gross margin percentages in FY 2021?

Among the markets listed, **New Zealand** had the highest GM% at **48.2%**, while **Germany** had the lowest at **26.2%**. Their net sales were $11.40M and $12.01M respectively. Margin percentage shows the share of sales remaining after COGS; it does not indicate which market generated the most gross margin dollars.

### 10. How did India’s FY 2021 P&L compare with the overall business?

India generated **$161.3M** in net sales and **$51.6M** in gross margin, with a **32.0% GM**. The overall business reported a **36.4% GM**, so India’s margin rate was **4.4 percentage points lower**. India still had the highest net sales among the markets shown.

### 11. How did gross margin vary by sub-zone and quarter in FY 2021?

The **SE sub-zone** had the highest full-year GM% among the listed sub-zones at **38.5%**, while **India** had the lowest at **32.0%**. India’s quarterly GM% ranged from **31.8% in Q2** to **32.3% in Q1**. These figures describe performance; further analysis would be needed to determine the causes.

## Additional financial insights

- **Sales growth:** Total net sales rose from $196.7M in 2020 to $598.9M in 2021, an increase of approximately **204.5%**.
- **Gross margin:** Gross margin increased from $73.3M to $218.2M, while GM% declined from **37.3% to 36.4%**—a decrease of **0.9 percentage points** based on displayed values.
- **Target gap:** 2021 net sales of $598.9M were $54.9M below the $653.8M target, based on the displayed figures.
- **Market comparison:** India had the highest net sales in 2021, but its 32.0% GM was below the overall 36.4% GM.

## Key calculations

- **Net sales growth %** = (Current-year net sales − Previous-year net sales) ÷ Previous-year net sales × 100.
- **Gross margin** = Net sales − COGS.
- **Gross margin %** = Gross margin ÷ Net sales × 100.
- **Target variance** = Actual net sales − Target net sales.

The customer report's “2021 vs 2020” percentages appear to show 2021 sales as a percentage of 2020 sales rather than the percentage increase. For example, the total of 304.5% corresponds to approximately 204.5% growth. The growth figures above follow the increase formula and the P&L/division reports.

## Project files

- `Sales_Atliq-Hardware-Project.xlsx` — customer, market, product and division PivotTable reports.
- `P&L_Atliq-Hardware-Project.xlsx` — fiscal, market and sub-zone financial PivotTable reports.
- `Sales_Atliq-Hardware-Project.pdf` and `P&L_Atliq-Hardware-Project.pdf` — exported report views.

The workbooks contain an Excel Data Model and Power Query connections. Refreshing the data may require access to the original sources and a compatible version of Excel. The product list above reflects the saved PivotTable selection; it has not been independently re-ranked across the full underlying dataset.
