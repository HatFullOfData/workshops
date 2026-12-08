+++
title = "Lab 7: Explore with SQL"
weight = 70
draft = true
+++

## Introduction

In the previous labs, you loaded cleaned data into your lakehouse: the `Products`, `Customers`, and `Orders` tables in the `dbo` schema. In this lab, we will explore that data using SQL. First in the lakehouse through its **SQL analytics endpoint**, and then from the warehouse, which can query the lakehouse directly. Finally, we will create the views that the Gold layer transformations will use in the next lab.

This is not a course to learn SQL, so the queries are kept simple and any longer ones are provided for you to copy and paste.

## Explore the Lakehouse Tables

Before writing any SQL, have a look at the tables the previous labs created.

> [!NOTE]Instructions
> 1. Open the workspace and select the **Store data** task to show just the lakehouse.
> 1. Open the lakehouse.
> 1. Expand **Tables**, then expand `dbo`. You should see your three tables.
> 1. If the tables are missing, open the **...** menu on `dbo` and select **Refresh**.
> 1. Select a table to see the data inside it.

![Explore panel and Customers table opened in the Lakehouse](<explore customers.png>)

## Lakehouse SQL Endpoint

Browsing a table shows the data, but that is not SQL. The lakehouse has a SQL analytics endpoint, a view of the same data that lets you run SQL queries.

> [!NOTE]Instructions
> 1. In the top-right corner of the lakehouse, drop down the arrow next to **Analyze data with**.
> 1. Select **SQL analytics endpoint**.
> 1. In the Explorer pane, expand **Schemas**, then `dbo`, then **Tables**, to see the three tables.
> 1. On the `Customers` table, open the **...** menu, hover over **New SQL query**, and select **SELECT TOP 100**.

![Explorer pane with customers table selected and a query to select the top 100](<top 100 query.png>)

A query window opens, named something like `SQL query 1`, with a short query written for you, and it runs automatically so the data appears below. The code selects the **TOP 100** rows, lists the field names, and reads **FROM** `dbo.Customers` — `dbo` is the schema name and `Customers` is the table name.

## Filtering with a WHERE Clause

Repeat the same steps on the `Products` table to generate its query. Running it returns 22 rows. Now add a filter to the query.

> [!NOTE]Instructions
> 1. On the `Products` table, open the **...** menu and select **New SQL query** > **SELECT TOP 100**.
> 1. Run the query and note the row count: 22 rows.
> 1. Add a new line at the bottom of the query: `WHERE Active = 1`.
> 1. Select **Run**.

![Screenshot of the unfiltered and filtered queries and their results](<where clause.png>)

The results are now filtered to the active products, returning 20 rows.

## Saving Queries

Every query you run is kept, and renaming the useful ones is a handy way to build up a library of SQL you want to keep.

> [!NOTE]Instructions
> 1. In the Explorer pane, scroll down to **Queries** and expand **My queries**. Each query you have run is listed.
> 1. On the query with the `WHERE` clause, open the **...** menu and select **Rename**.
> 1. Rename it `Active Products`.

![Renaming a query](<rename query.png>)

## Joining Tables

More complicated SQL also works here: joins, grouping, aggregates, and so on. As an example, this query returns the total value of delivered orders for each customer. It joins `Customers` to `Orders` where the customer number matches the customer ID, filters to orders with a status of delivered, and groups the rows so the order values can be summed.

> [!NOTE]Instructions
> 1. On the ribbon, select **New SQL query**.
> 1. Copy and paste the query below.
> 1. Select **Run**.

```sql
SELECT 
	cust.[Cust_Number],
	cust.[Customer],
	SUM(ord.Quantity*ord.UnitPrice) as TotalSales
FROM [dbo].[Customers] as cust
JOIN [dbo].[Orders] as ord on cust.Cust_Number = ord.CustomerID
WHERE ord.Status = 'delivered'
GROUP BY 
	cust.[Cust_Number],
	cust.[Customer];
```

![Query with the results](<join query.png>)

The results show each customer with a total sales column.

> [!NOTE]
> The SQL analytics endpoint is **read only**. You can query the lakehouse tables, but you cannot create or delete tables or update data from here.

## Warehouse Queries

Now let's move to the warehouse, which supports both reading and writing. 

> [!NOTE]Instructions
> 1. Staying in the Lakehouse, copy the SQL for the Top 100 Customers.
> 1. Return to the workspace
> 1. Select the **Gold Layer** task, and open the warehouse.

![Warehouse in workspace and empty warehouse explorer pane](<warehouse open.png>)

The warehouse drops you straight into a SQL view. Expanding **Schemas** > `dbo` > **Tables** shows there are no tables, because we have not created any here yet. There is no data in the warehouse to query — but we can query the lakehouse from the warehouse.

> [!NOTE]Instructions
> 1. On the **Home** ribbon, select **New SQL query**.
> 1. Paste in the Customers query you copied. This SQL will not work as the `Customers` table does not exist in the warehouse.
> 1. On the `FROM` line, add the name of your lakehouse and a dot before `dbo.Customers`, for example `LGB_Workshop_Lakehouse.dbo.Customers`.
> 1. Remove the `TOP (100)` from line 1 to remove the row limit.
> 1. Select **Run**.

![SQL querying lakehouse, SQL plus the result](<warehouse query1.png>)

The `Customers` table from the lakehouse appears, even though the warehouse has no tables of its own. This three-part naming (`item.schema.table`) is a cross-database query, and it is what lets the Gold layer build on the Silver data without copying it first.

> [!TIP]
> Square brackets [ ] are optional around simple names, but are required when names contain spaces, special characters or reserved SQL keywords.

## Creating Views

The customers data is already clean, so we can wrap that query up as a view in the warehouse. The next lab will use these views to build the Gold layer.

> [!NOTE]Instructions
> 1. Highlight the query text that just ran successfully.
> 1. On the ribbon above the query, select **Save as view**.
> 1. Keep the `dbo` schema and name the view `vw_Customers`.
> 1. Review the generated SQL statement that will create the view, then select **OK**.
> 1. In the Explorer pane, expand **Views** to see `vw_Customers`.
> 1. Select the view to open its panel, showing the fields and other details.
> 1. Select **Data preview** (rather than **Overview**) to see the data.

![Creating a view in the warehouse](<create view.png>)

The `vw_` prefix keeps view names distinct from table names. We will eventually create a `Customers` table in the Gold layer, so the views need to be named differently.

## Exercise - Create the Remaining Views

The next lab needs views for customers, products, orders, and order lines. You have already created `vw_Customers`; use the SQL below to create the rest.

> [!NOTE]Exercise
> Using the warehouse SQL editor, copy the following SQL and replace the LAKEHOUSE_NAME to match yours 
> Then check the SQL works before creating the three views `vw_Products`, `vw_Orders`, and `vw_OrderLines`.
> Finally check all four views appear under **Views** in the Explorer pane and show the data you expect.


### vw_Products
```sql
SELECT 
	[Product_ID],
	[Product],
	[Category],
	[Base_Price],
	Case
		WHEN Active = 1 THEN 'Active'
		ELSE 'Inactive'
	END AS Product_Status
FROM <LAKEHOUSE_NAME>.[dbo].[Products]
```

### vw_Orders
```sql
SELECT DISTINCT 
	[OrderID],
	[OrderDate],
	[CustomerID] as Cust_Number,
	[Status]
FROM <LAKEHOUSE_NAME>.[dbo].[Orders]
```

### vw_OrderLines
```sql
SELECT 
	[OrderID],
	[LineNumber],
	[ProductID],
	[Quantity],
	[UnitPrice]
FROM <LAKEHOUSE_NAME>.[dbo].[Orders]
```

## Lab 7 Complete

![Explorer showing 4 views created](<Exercise complete.png>)

We have learnt how we can use SQL to explore the data and save that SQL as queries and views.  Your warehouse now contains four views — `vw_Customers`, `vw_Products`, `vw_Orders`, and `vw_OrderLines` — each querying the Silver tables in the lakehouse using three-part names. The next lab uses these views to build the Gold layer.

## Useful References

- [Microsoft Learn - What is the SQL analytics endpoint for a lakehouse?](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-sql-analytics-endpoint?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Query using the SQL query editor](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-query-editor?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Query the Warehouse or SQL analytics endpoint](https://learn.microsoft.com/en-us/fabric/data-warehouse/query-warehouse?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - CREATE VIEW (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-view-transact-sql?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn Module - Query a data warehouse in Microsoft Fabric](https://learn.microsoft.com/en-us/training/modules/query-data-warehouse-microsoft-fabric/?wt.mc_id=DX-MVP-5003563)
