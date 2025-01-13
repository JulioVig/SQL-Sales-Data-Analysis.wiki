# Sales Data Analysis
***
# Project Goal
Stakeholders plan to increase revenue through expansion. The Manufacturer Reps team has discussed plans to introduce new territories and work with distributors from those locations to reach new markets.

# Presentation

***
## Data Processing
### Data type conversion
![Sql](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/ff3b2385-1e65-4510-9db9-c5143bfca38f)

**Upon trying to do calculations with the sales numbers I kept getting zero as my result. Discovering the data type as text I converted the column into decimals.**
#### Step 1
`
CREATE temporary Table Product_Sales `

`SELECT `Sales`, 
CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) AS ProductSale, ProductKey`

`FROM sales`

`WHERE CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) > 0;
`
#### Step 2
![sql1](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/b6cc853c-4aa3-49f3-b9b5-128007157d5d)

**I decided to add the ProductSale Column into the original Sales table.**

`
ALTER TABLE sales ADD COLUMN ProductSale decimal(10,2) UNSIGNED NOT NULL DEFAULT 0;`

`UPDATE sales`

`INNER JOIN Product_Sales`

`ON sales.ProductSale = Product_Sales.ProductSale`

`SET sales.ProductSale = Product_Sales.ProductSale;
`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/6c3a9092-737a-426d-931f-e2cba72d74f1)

### Removing/Checking for Duplicates
#### Sales Table
`
SELECT DISTINCT*`

`FROM adveture_works.sales;
`

#### Products Table
`
SELECT DISTINCT* `

`FROM adveture_works.product
`
#### Reseller Table
`
SELECT DISTINCT* `

`FROM adveture_works.reseller;
`

All tables returned the same number of rows after adding the DISTINCT clause.
### Checking for missing values
#### Sales Table
`
SELECT *`

`FROM adveture_works.sales`

`WHERE SalesOrderNumber IS NULL OR OrderDate IS NULL OR ProductKey IS NULL
OR ResellerKey IS NULL OR EmployeeKey IS NULL OR SalesTerritoryKey IS NULL 
OR Quantity IS NULL OR ProductSale IS NULL;
`
#### Reseller Table
`
SELECT * `

`FROM adveture_works.reseller`

`WHERE ResellerKey IS NULL OR `Business Type` IS NULL OR  
Reseller IS NULL OR  City IS NULL OR  `State-Province` IS NULL OR  
`Country-Region` IS NULL;
`
#### Product Table
`
SELECT *`

`FROM adveture_works.product`

`WHERE ProductKey IS NULL OR Product IS NULL OR `Standard Cost` IS NULL OR Color 
IS NULL OR Subcategory IS NULL OR Category IS NULL OR `Background Color Format` IS NULL;
`

All tables contained no NULL values.
### Standardizing Column Names
![sql2](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/682bbf42-bc53-47cd-a0a8-011e760dd47b)

`ALTER TABLE reseller RENAME COLUMN `Business Type` TO BusinessType;`

`ALTER TABLE reseller RENAME COLUMN `State-Province` TO StateProvince;`

`ALTER TABLE reseller RENAME COLUMN `Country-Region` TO CountryRegion;`

Querying with column names that contain spaces can lead to errors and is more inefficient having to use `` backticks. For this reason, I standardized column names to camalCase.

## Analysis

**Top 10 Products for Revenue**

`SELECT product.ProductKey, product.Product, Sum(ProductSale) AS Total_Sales, product.Category`

`FROM product`

`JOIN sales`

`ON product.ProductKey = sales.ProductKey`

`GROUP BY 1

`ORDER BY 3 DESC`

`LIMIT 10;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/1693d9b4-9e43-4aed-b147-fa837ee17733)

**Top 10 Products in terms of profit**

`WITH profit AS` 

`(SELECT `Cost`, CAST(REPLACE(REPLACE(IFNULL(`Cost`,0),',',''),'$','') AS DECIMAL(10,2)) AS Pcost, ProductSale, ProductKey`

`FROM sales`

`WHERE CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) > 0)`

`SELECT (SUM(Pcost) - SUM(ProductSale)) AS Profit, profit.ProductKey, `

`product.Product, product.Category`

`FROM profit`

`JOIN product`

`ON profit.ProductKey = product.ProductKey`

`GROUP BY 2`

`ORDER BY 1 DESC`

`LIMIT 10;`


![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/28456ef8-f4aa-4ebb-98a6-185f3d0ce088)

**Revenue per Product Category**

`SELECT ROUND(SUM(ProductSale),0) AS Revenue, product.Category`

`FROM adveture_works.salesv2`

`JOIN product`

`ON salesv2.ProductKey = product.ProductKey`

`GROUP BY Category`

`ORDER BY 1 DESC;`

![image](https://github.com/user-attachments/assets/bee2ad05-91a5-474e-ba97-a4e1337c1fef)

Not only are bikes bringing in the most revenue but they also prove to be the most profitable items in the catalog.

**Distributors ranked by revenue**

`WITH revenue AS (SELECT ResellerKey, SUM(ProductSale) AS total_revenue`

`FROM adveture_works.sales`

`GROUP BY 1`

`ORDER BY 2 DESC`

`LIMIT 10)`

`SELECT revenue.ResellerKey, revenue.total_revenue, reseller.BusinessType`

`FROM revenue`

`JOIN reseller`

`ON revenue.ResellerKey = reseller.ResellerKey;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/b1c4018c-b28b-4f5e-a917-0982293e0da7)

**Distributor ranked by profit**

`WITH DistProfit AS`

`(SELECT Cost, CAST(REPLACE(REPLACE(IFNULL(Cost,0),',',''),'$','') AS DECIMAL(10,2)) AS Pcost, ProductSale, ResellerKey`

`FROM sales`

`WHERE CAST(REPLACE(REPLACE(IFNULL(Sales,0),',',''),'$','') AS DECIMAL(10,2)) > 0)`

`SELECT (SUM(Pcost) - SUM(ProductSale)) AS Profit, Distprofit.ResellerKey,`

`reseller.BusinessType`

`FROM DistProfit`

`JOIN reseller`

`ON DistProfit.ResellerKey = reseller.ResellerKey`

`GROUP BY 2`

`ORDER BY 1 DESC`

`LIMIT 10;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/0ab407ef-ab72-4925-84ef-1a2e85404a68)


**Distributor type ranked by revenue**

`WITH revenue AS (SELECT ResellerKey, SUM(ProductSale) AS total_revenue`

`FROM adveture_works.sales`

`GROUP BY 1`

`ORDER BY 2 DESC)`

`SELECT SUM(revenue.total_revenue) AS revenue, reseller.BusinessType`

`FROM revenue`

`JOIN reseller`

`ON revenue.ResellerKey = reseller.ResellerKey`

`GROUP BY 2`

`ORDER BY 1 DESC;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/05fd38e1-12e1-434d-889e-72c97e02d3ad)

**Distributor Type Ranked by Revenue**

`WITH DistRank AS( SELECT * FROM (WITH DistProfit AS`

`(SELECT Cost, CAST(REPLACE(REPLACE(IFNULL(Cost,0),',',''),'$','') AS DECIMAL(10,2)) AS Pcost, ProductSale, ResellerKey`

`FROM sales`

`WHERE CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) > 0)`

`SELECT (SUM(Pcost) - SUM(ProductSale)) AS Profit, Distprofit.ResellerKey,`

`reseller.BusinessType`

`FROM DistProfit`

`JOIN reseller`

`ON DistProfit.ResellerKey = reseller.ResellerKey`

`GROUP BY 2`

`ORDER BY 1 DESC`

`LIMIT 50) DistRank )`

`SELECT BusinessType, SUM(Profit) AS profit`

`FROM DistRank`

`GROUP BY 1`

`ORDER BY 2 DESC;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/fcb555fe-0413-4a57-b5c7-7cd48a804f00)

**Total Revenue generated at North American locations**

`WITH regional_sales AS (SELECT ProductSale, sales.ResellerKey, reseller.StateProvince, CountryRegion`

`FROM adveture_works.reseller`

`JOIN sales`

`ON reseller.ResellerKey = sales.ResellerKey)`

`SELECT SUM(ProductSale) AS Total_Revenue, StateProvince, CountryRegion`

`FROM regional_sales`

`GROUP BY 2, 3`

`ORDER BY 1 DESC;`

![image](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/22f18bbe-2b01-462d-8b44-e744bdc09768)
