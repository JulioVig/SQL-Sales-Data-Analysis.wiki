# Sales Data Analysis

***
## About
This analysis aims to explore AdventureWork's business performance over 4 years.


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

344	Mountain-100 Silver, 38	93839.54	Bikes
358	Mountain-200 Black, 38	93438.96	Bikes
351	Mountain-100 Black, 48	93149.54	Bikes
369	Road-250 Red, 48	79164.54	Bikes
319	Road-450 Red, 52	62984.88	Bikes
373	Road-250 Black, 44	54975.48	Bikes
312	Road-150 Red, 48	47233.12	Bikes
573	Touring-1000 Blue, 46	42913.20	Bikes
353	Mountain-200 Silver, 38	41759.70	Bikes
378	Road-250 Black, 52	41048.28	Bikes