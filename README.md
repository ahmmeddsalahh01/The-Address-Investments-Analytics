# The Address Investments Real Estate Analytics Dashboard

## Overview
An interactive Power BI dashboard that analyzes the performance of a real estate agency, The Address Investments, across 1,000 properties, 1,500 clients, 100 agents, 2,000 transactions, and 5,000 property visits in 5 US cities. It covers the agency overview, property portfolio, sales performance, agent performance, client insights, and visits and conversion. The goal is to show where sales come from, which agents, properties, and clients drive them, and where the agency can improve conversion and revenue.

![Landing Page](images/Landing_Page_1.png)

## Business Questions
1. How much does the agency sell, and how do sales and transactions change month to month?
2. How is the property portfolio distributed by location, type, size, and listing value?
3. Which property types and locations generate the most sales, and how do final sale prices compare with listing prices?
4. Who are the top and bottom performing agents, and how large is the gap between them?
5. How many clients visit, buy, and buy repeatedly, and which clients bring in the most revenue?
6. How concentrated is revenue among a small group of clients?
7. Which property types and locations convert visits into sales best?

## Data
- Source: Real estate agency sample dataset (fictional company)
- Currency: US dollars (USD)
- Period: 12 months of sales (January to December)
- Scale: 2,000 transactions, 1,000 properties, 1,500 clients, 100 agents, and 5,000 visits
- Locations: New York, Miami, Houston, Los Angeles, Chicago
- Property types: Apartment, Villa, Retail, Warehouse, Office
- Property size clusters: Mid Size, Small Size, Large Size, Studio
- Data model: a star-style schema with two fact tables (Sales and Visits) connected to the dimension tables Clients, Agents, Properties, and Calendar
- Calculated columns: Client Decile, Client Purchases, Client Rank, Client Revenue, Listing Price, Price Ratio, Size Clusters, and Business Days vs Weekends
- DAX measures: Total Sales, Total Transactions, Average Sales, Total Properties, Total Clients, Total Agents, Total Listing Price, UnSold Properties, Sale to List Ratio, Median Sale to List Ratio, Conversion Rate, Sales per Visit, Sales in Visit Period, Total Visits, Visits per Property, Visits per Client, Visited Properties, Visiting Clients, Clients Who Visited, Clients Who Bought, Repeated Clients, Buyer %, Visitor %, Average Purchase Value, Revenue % of Total, Cumulative Revenue %, Top 10 Agents Sales, Top 10 Agents Revenue Share, Best Agent Revenue, Worst Agent Revenue, Best-to-Worst Ratio, Revenue Spread, and Spread as % of Average

![Data Model](images/Model_1.png)

## Dashboard Pages

### 1. Landing Page
A cover page with the agency logo.

### 2. Agency Overview
KPI cards for Total Sales, Total Transactions, Average Sales, Total Properties, Total Clients, and Total Agents, plus sales by month and transactions by month.

![Agency Overview](images/Agency_Overview.png)

### 3. Property Portfolio
Total properties by location, type, and size, average property size by location, and listing price by property type.

![Property Portfolio](images/Property_Portfolio_1.png)

### 4. Sales Performance
Total sales by property type and by location, the sale-to-listing price ratio by property type and location, conversion rate by property type, and sales by month.

![Sales Performance](images/Sales_Performance_1.png)

### 5. Agent Performance
Top 10 and bottom 10 agents by sales, total sales by agent, and revenue by agent from best to worst.

![Agent Performance](images/Agent_Performance_1.png)

### 6. Client Insights
The funnel of total clients, clients who visited, and clients who bought, clients by number of purchases, top 5 clients by spending, and revenue share by client decile.

![Client Insights](images/Client_Insights_1.png)

### 7. Visits and Conversion
Total visits, visits per property and per client, sales per visit by property type, and total visits by property type and by location.

![Visits and Conversion](images/Visits_and_Conversion_1.png)

## Key Findings

### Overall performance
- The agency closed 2,000 transactions worth 1.55bn, an average of 772.81K per transaction, across 1,000 properties, 1,500 clients, and 100 agents.
- Sales are volatile. December (147M), April (145M), and May (144M) are the peak months, while August (108M), February (112M), and October (114M) are the lowest. December is about 36% above August.
- Q2 is the strongest quarter (about 414M) and Q3 the weakest (about 360M), roughly 13% lower.
- Both volume and deal size drive the swings. Transactions range from 148 (February) to 187 (December), but August had 161 transactions at an average deal of only about 671K, while April had 166 transactions at about 873K each.

### Property portfolio
- The portfolio is evenly spread, so sales differences come from performance and not from stock. New York has 206 properties, Miami 205, Houston 198, Los Angeles 198, and Chicago 193. By type, Apartment has 215, Villa 208, Retail 195, Warehouse 192, and Office 190.
- Mid Size properties dominate with 449 units (44.9%), followed by Small Size (238), Large Size (207), and Studio (106).
- Total listing value is 521M. Apartments (110M) and Villas (107M) have the highest listing value and Offices the lowest (100M), so listing values are similar across types.
- Miami (279) and Houston (275) have the largest average property size, while Los Angeles (258) has the smallest.

### Sales performance
- Apartments lead with 376.42M (about 24% of sales), followed by Villas with 326.48M (21%). Together they bring in about 45% of sales, while Warehouses are the lowest at 270.99M, about 28% below Apartments.
- Calculated from dashboard figures, each Apartment generates about 1.75M in sales compared with about 1.41M for each Warehouse.
- New York (334.46M) and Miami (330.15M) lead by location and together account for about 43% of sales. Chicago is the lowest at 283.18M, about 15% below New York.
- Properties sell for about 1.49 times their listing price on average. Apartments have the highest ratio (1.54) and Warehouses the lowest (1.45). Los Angeles has the highest ratio by location (1.58) and Chicago the lowest (1.36).
- Apartments in Los Angeles sell at about 2.01 times their listing price, while Offices in Chicago sell at only about 1.16 times.
- Chicago combines the lowest sales with the lowest sale-to-listing ratio.
- Conversion rate is highest for Apartments (23.26%) and Villas (21.95%), against 17.59% to 18.16% for Office, Warehouse, and Retail.

### Agent performance
- Mark is the top agent with 64.01M, about 4.1% of total sales and about 41% more than the second agent, Jennifer (45.3M).
- The top 10 agents generate about 409M, roughly 26% of total sales, averaging about 40.9M each. That is about 2.6 times the average agent (about 15.5M).
- The weakest agent (ID 99) sold 7.27M, so the best agent sells about 8.8 times more. All of the bottom 10 agents sold under about 10M.
- The bottom 10 agents together produce about 88M, only about 5.7% of total sales.

### Clients
- 97.07% of the 1,500 clients visited a property and 73.07% bought (about 1,096). About 27% (404 clients) never purchased.
- 526 clients bought once, 333 twice, 165 three times, and 72 four or more times. Repeat buyers number 570, about 52% of all clients who bought.
- Revenue is concentrated in a small group. The top decile of clients generates 25.63% of revenue, the top three deciles about 52%, and the bottom decile only 1.43%.
- The top client (ID 1227) spent 10.5M, almost twice the second client (5.3M). The top 5 clients together spent about 30.7M, only about 2% of total sales.

### Visits and conversion
- The agency recorded 5,000 visits across its properties, about 5.05 visits per visited property.
- Sales per visit varies widely by property type: Apartment 20.00%, Villa 16.85%, Warehouse 13.68%, Office 11.70%, and Retail 10.19%. Apartments convert about twice as well as Retail.
- Retail attracts the most visits (108) but converts the least, while Apartments convert best with fewer visits (100).
- Los Angeles records the most visits (116) but ranks only fourth in sales (296.93M). Houston has the fewest visits (81) yet ranks third in sales (300.89M).

## Recommendations
1. Launch an agent performance program. With the best agent selling about 8.8 times more than the weakest, and the bottom 10 agents producing about 5.7% of sales, pair weak agents with top mentors, set minimum productivity targets, and redistribute leads based on performance.
2. Reduce key-person risk. The top 10 agents bring in about 26% of sales, and Mark alone about 4.1%. Use retention bonuses, tiered commissions, and team structures so that top agents' client relationships are shared and documented.
3. Prioritize high-converting property types. Apartments and Villas convert at 23.26% and 21.95% and bring in about 45% of sales. Expand apartment and villa inventory, and give them more marketing budget and premium listing placement.
4. Fix the Retail conversion problem. Retail gets the most visits but the lowest sales per visit (10.19%). Pre-qualify clients before viewings, review pricing against the market, and standardize the follow-up process after each visit.
5. Turn around Los Angeles and Chicago, and learn from Houston. Los Angeles generates the most visits (116) but ranks fourth in sales, so strengthen closing support and follow-up there. Chicago has the lowest sales and sale-to-listing ratio, so review its pricing strategy and local marketing. Houston turns the fewest visits (81) into third place in sales, so replicate its approach and add marketing to drive more visits.
6. Use the sale-to-listing ratio to improve pricing. The ratio averages about 1.49 and ranges from about 1.16 to 2.01. Where it is very high (Los Angeles apartments), listings may be priced too low, so test higher listing prices. Where it is low (Chicago offices and warehouses), improve marketing and pricing to attract buyers.
7. Plan for seasonality. Q3 is about 13% weaker than Q2, with August at 108M and the lowest average deal (about 671K). Launch summer campaigns, buyer incentives, and agent contests, and focus on high-value listings in slow months. Staff up for the peaks in April, May, and December.
8. Build a VIP client program. The top decile of clients brings in 25.63% of revenue, and the top client spent 10.5M. Offer dedicated agents, early access to new listings, and investor-focused packages to the highest-value clients.
9. Re-engage clients who haven't bought. About 27% of clients (404) never purchased and 526 bought once, while 570 clients bought repeatedly. Run nurture campaigns for visitors who didn't convert, cross-sell additional properties to one-time buyers, and add a referral program for repeat buyers.
10. Extend the dashboard. Add agent-level conversion, average deal size per agent, unsold property tracking, and time-to-sale, since several of these measures are already in the model, to guide coaching and inventory decisions.

## Tools Used
- Power BI (data modeling, DAX measures, calculated columns, interactive dashboard design with page navigation)
- Power Query (data cleaning and transformation)
- Excel (source data)
