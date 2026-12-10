# Assignment-4-DAX-n-Data-Visualization
E-Commerce Sales Analysis 
Step 1-Loaded List of Orders.csv,Order Date.csv,Sales target into power query
a)List of Orders has 60 completely blank rows (560 rows, only 500 real orders). Use Remove Rows → Remove Blank Rows.
b)Order Date is dd-mm-yyyy. Set the type to Date using Locale, with English (India) or English (UK). Otherwise the days and months can swap.
Step 2- Close and load to power bi
1.Calculated columns (Order Details)
Answer.
a.Selected new column option-DAX:Category Type = 'Order Details'[Category] & " - " & 'Order Details'[Sub-Category]
b.Selected new column option-DAX:Revenue = 'Order Details'[Amount] * 'Order Details'[Quantity]
c.Found Average amount by selection calculated measure Average amount=Average('Order Details'[Amount]).Average amount=287.67.Then Create new column  using the DAX-
Sales Category =IF('Order Details'[Amount]>=287.67,"Above Average", "Below Average")
2. Measures
Total Sales  = SUM('Order Details'[Amount])
Total Target = SUM('Sales target'[Target])
Order Count  = DISTINCTCOUNT('Order Details'[Order ID])

Avg Profit Delhi =
CALCULATE(AVERAGE('Order Details'[Profit]), 'List of Orders'[City] = "Delhi")

FIND
Min Date = CALCULATE(MIN('List of Orders'[Order Date])
Max Date = MAX('List of Orders'[Order Date])
Create a table called "Date Table"
Date Table =
ADDCOLUMNS(
    CALENDAR(DATE(2018,4,1), DATE(2019,3,31)),
    "Month Year", FORMAT([Date], "mmm-yy"),
    "Month Sort", YEAR([Date]) * 100 + MONTH([Date])
)
Created relationship with the table
List of Orders[Order ID]	to Order Details[Order ID],Date Table[Date]	to List of Orders[Order Date]),Date Table[Date] to	Sales target[Month Date]

YTD Sales =
CALCULATE(
    [Total Sales],
    DATESBETWEEN(Date Table[Date], [Min Date], [Max Date])
)


3. Data Visualisation

Created visual chart on the page 'Visualization' and 'Map' Pages.

a.Sales Target Achievement by Category: Compare actual sales with sales targets by
category using a clustered column chart.
Created Clustered column as	X: Category. Y: Total Sales, Total Target

b.Max Profit Margin by Sub-Category: Analyze the maximum profit margin for each
sub-category of products using a donut chart.
Created Donut as	Legend: Sub-Category. Values: Max Profit Margin

c.Monthly Sales Trend: Show the trend of monthly sales over time using a line chart.
Created Line chart as	X: Date Table[Month Year]. Y: Total Sales

d.Comparison of Profit and Quantity by Sub-Category: Compare the relationship between
profit and quantity sold for different sub-categories using a scatter chart.
created Scatter diagram as	Values: Sub-Category. X: Sum of Quantity. Y: Sum of Profit

e.Comparison of Total Sales Amount and Target: Create cards to succinctly display the total
sales amount alongside the sales target for quick comparison and analysis. Also, create a
multi-row card to display the minimum target for each segment.
Created Cards	as Total Sales, Total Target,Created Multi-row card as Category and Min Target

f.Sales Performance Matrix: Build a matrix view to analyze how actual sales compare to
sales targets across different categories and months.
Created Matrix	as Rows: Category. Columns: Month Year. Values: Total Sales, Total Target


g.Geographic Sales Analysis: Visualize total sales on a map by city to identify regional sales
patterns.On the page 'Map' Map	 as Location: State and City. Size: Total Sales

h.Sales Distribution by Sub-Category: Represent the sales distribution across different
sub-categories using a treemap.On the page 'Map' created Treemap	as Group: Sub-Category. Values: Total Sales

i.Order Count Analysis by State: Create a funnel chart to visualize the distribution of order
counts across different states.
On the page 'Map' created Funnel	Group: State. Values: Order Count, sorted descending.

