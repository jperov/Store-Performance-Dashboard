
## Dataset

* **Source:** item-level sales transactions across all stores (from POS provider)
* **Time Period:** Jan 1st, 2024 - November 30th, 2026
* **Number of rows:** 1.57M
* **Table Name:** "Item-Level_Sales_2024-Nov2026"

  **Schema**

  <img src="images/Item-Level_Sales_2024-Nov2026_Schema.PNG" width="250" height="500" />


<br>


## SQL Queries
The following query was used to gather the data that was uploaded to Tableau and used in the dashboard:

<br>

### Store Performance Dashboard SQL Query

```SQL
-- 
WITH CleanedData AS (
    SELECT
      Date,
      `Ticket #` AS Ticket_Id,
      TRIM(REPLACE(REPLACE(Location, ' ', '_'), ',', '')) AS Location,
      TRIM(REPLACE(REPLACE(`Payment methods`, ' ', '_'), ',', ''))  AS Payment_Methods,
      TRIM(REPLACE(REPLACE(`Product name`, ' ', '_'), ',', ''))  AS Product_Name,
      TRIM(REPLACE(REPLACE(Category, ' ', '_'), ',', '')) AS Category,
      Quantity,
     `Net sales_ _` AS Net_Sales
    FROM Item-Level_Sales_2024-Nov2026
)


  SELECT 
    Date,
    Location,
    Payment_Methods,
    Ticket_id,   
    Category,
    Product_Name,
    Quantity,
    Net_Sales
  FROM CleanedData
  ORDER BY
    Date, Location

```


Example Output:

<img src="images/Example_SQL-Query_Dashboard_Output.PNG" width="900" height="800" />

<br>


