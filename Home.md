# Sales Data Analysis

***
## About
This analysis aims to explore AdventureWork's business performance over 4 years.










## Data Processing
![Sql](https://github.com/JulioVig/SQL-Sales-Data-Analysis/assets/166774192/ff3b2385-1e65-4510-9db9-c5143bfca38f)

Upon trying to do calculations with the sales numbers I kept getting zero as my result. Discovering the data type as text I converted the column into decimals.
#### Step 1
`**CREATE** temporary Table Product_Sales SELECT `Sales`, 
CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) AS ProductSale, ProductKey
**FROM** sales
**WHERE** CAST(REPLACE(REPLACE(IFNULL(`Sales`,0),',',''),'$','') AS DECIMAL(10,2)) > 0;`