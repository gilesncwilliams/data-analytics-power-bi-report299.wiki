## Bulding the Data Model

Once all the tables were in Power BI, I set up a dates table, the star-based schema for the database and established the relationships and cardinality between the tables and primary keys. 

![Static Badge](https://img.shields.io/badge/Dates%20Table-red)

In order to make use of Power BI's time intelligence functions, I created a Date table with a contiguous set of dates from the date of the business's first order date until the end of the 'current' year of the dataset (2023) using the below function:

Dates = CALENDAR(MIN(Orders[Order Date]), DATE(2023,12,31))

I had observed that the first order was 01/01/2010 and the last was in June 2023. So I used the MIN(Orders[Order Date]) function to create the earliest date, and, as I needed to include all dates to the year end from the last date in the Orders['Shipping Date'] column, I used the specfic date 31/12/2023 in the measure to complete the date range.

I then created several new columns in the Date table and established a hierarchy for use when building the visuals in the report.

Some examples of the DAX functions I used for the new date columns are:
- Day Of Week = FORMAT('Dates'[Date], "dddd") 
- Month Number = MONTH(Dates[Date])
- Year = YEAR(Dates[Date]) 
- Start Of Week = Dates[Date] - WEEKDAY(Dates[Date],2) + 1
- Start Of Quarter = STARTOFQUARTER(Dates[Date])
- Quarter = FORMAT(Dates[Date], "\Qq")

When using the FORMAT function for the Quarter column, I wanted the format to be easily readible so opted for Q1 format, which was achieve buy using the \Qq format_string.

The Dates tables was then marked as a Date Table in Power BI to ensure the measure I created later in the project would work with the time intelligence functions . 

![Static Badge](https://img.shields.io/badge/Star%20Schema%20and%20Table%20Relationships-red)

To build the star-based schema, I used Power BI's Relationship Manager to set up the relationships between each of the tables using :

- Products[Product Code] to Orders[Product Code]
- Stores[store code] to Orders[Store Code]
- Customers[User UUID] to Orders[User ID]
- Dates[Date] to Orders[Order Date] (ACTIVE)
- Dates[Date] to Orders[Shipping Date]


All the relationships' cardinality was set to one to many in a single direction between the dimension tables and the Orders fact table. And The Date[Date] to Order[Order Date] was set as the active relationship between those to tables. 

Below is a image of the star-based schema displaying each of the tables and their connecting relationships. 

![alt text](<README_images_and_gifs/Screenshot 2025-01-30 at 11.48.03.png>)


![Static Badge](https://img.shields.io/badge/Measures%20and%20Calculated%20Columns-red)


After creating a dedicated Measures table, I wrote the below measures using DAX formula language for specific calculations to be used in the report:

- Total Orders = COUNTROWS(Orders)

- Total Quantity = SUM(Orders[Product Quantity])

- Total Revenue = SUMX(Orders, Orders[Product Quantity] * RELATED(Products[Sale Price]))

- Total Profit = SUMX(Orders, (RELATED(Products[Sale Price]) - RELATED(Products[Cost Price])) * Orders[Product Quantity])

- Total Customers = DISTINCTCOUNT(Orders[User ID])

- Revenue YTD = TOTALYTD([Total Revenue], Orders[Order Date])

- Profit YTD = TOTALYTD([Total Profit], Orders[Order Date])

In the Stores table, I needed to create some additional columns for some of the visualisations used in the report. A new Country column was created using the Switch function to apply the country name to each store based on its Country Code. And a new Geography column was created by concatenating the text strings from the Country Region and new Country columns together using the & operator.

Finally, a geography heirarchy was created for use in the map visualisation in the report.