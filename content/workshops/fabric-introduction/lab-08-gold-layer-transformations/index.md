+++
title = "Lab 8: Gold Layer Transformations"
weight = 80
+++

## Introduction

In Lab 7, you created warehouse views over the Silver data. In this lab, you’ll use those views to load typed tables in the **Gold layer**, ready for the Direct Lake semantic model in Lab 9. You’ll create the tables, then load them with a SQL Script activity and a Copy data activity.

## Create the Gold Tables

The warehouse views define the column names for the Gold tables and give us a good guide for data types. We’ll use their schemas to create empty tables with matching columns and deliberate data types. 

### Example SQL for Products

Using the Overview of the views we can determine the column types for the tables. We can shorten some of the varchar columns from 8000 characters and any currency columns should be set to decimal. If we use decimal(9,2) that will allow for a maximum value of 9,999,999.99. `NULL` means a value can be left blank; `NOT NULL` means it is required. 

![Overview of a view, screen shot of the SQL code below and the table created](<create tables.png>)

Using Products as the example, show above in the image, here is the SQL.

```SQL
CREATE TABLE dbo.Products (
    Product_ID BIGINT NOT NULL,
    Product VARCHAR(200) NULL,
    Category VARCHAR(60) NULL,
    Base_Price DECIMAL(9,2) NULL,
    Product_Status VARCHAR(8) NOT NULL
);
```
> [!NOTE]Instructions
> 1. Using the above code as a pattern write SQL for Customers, Orders and OrderLines
> 1. Run each statement for all 4 tables
> 1. Confirm the tables are created

The tables are empty for now. 

## Prepare the Customer Load SQL

First, test a SQL statement that clears the customers table and reloads it from the `vw_Customers` view. The target columns must match the view’s columns and order because this query selects all columns.

> [!NOTE]Instructions
> 1. In the warehouse SQL editor, select **New SQL query**.
> 1. Enter the SQL code from below
> 1. Select **Run** and check the messages for the number of records affected.
> 1. Open `dbo.Customers` and select **Data preview** to confirm the rows were loaded.


```sql
-- Clear the table
TRUNCATE TABLE dbo.Customers;

-- Load data from the view
INSERT INTO dbo.Customers
SELECT * FROM dbo.vw_Customers;
```

The `TRUNCATE TABLE` statement makes each run a full refresh: it clears existing rows before inserting the latest view data. This means we have a script that works, we can do a test run and make sure that the table only contains one copy of the data

## Add the Customer Script Activity

Add a SQL Script activity to `Customers_Pipeline` so the customer table is refreshed after the existing Silver transformation.

> [!NOTE]Instructions
> 1. Return to the workspace, select the **Get Data** task, and open `Customers_Pipeline`.
> 1. On the **Activities** ribbon, select **Script** to add a Script activity.
> 1. On the **General** tab, name the activity `Customers Gold`.
> 1. Connect the green success connector from the existing customer Silver transformation to the Script activity.
> 1. On the **Settings** tab, select **Browse all** for the connection and choose your warehouse. 
> 1. Click the edit button next to the Script to open the code editor
> 1. Enter the SQL you tested above and click OK to close the script editor
> 1. On the **Home** ribbon, select **Save**, then select **Run**.
> 1. Once complete, check `dbo.Customers` in the warehouse to verify it contains data.

![Screenshots of the above instructions](<script activity.png>)

## Add the Orders Copy Activity

For orders, we will use a Copy data activity to copy rows from the warehouse view into the matching Gold table.

> [!NOTE]Instructions
> 1. In the workspace, select the **Get data** task and open `Orders_Pipeline`.
> 1. On the **Activities** ribbon, select **Copy data**, then choose **Add copy data activity**.
> 1. Connect the green success connector from the existing `Silver Orders` activity to the Copy data activity.
> 1. On the **General** tab, name the activity `Gold Orders`.
> 1. On the **Source** tab, select **Browse all** and choose your warehouse. 
> 1. Select `dbo.vw_Orders` as the source table.

![Screenshots of the above instructions](<copy data source.png>)

> [!NOTE]Instructions
> 1. On the **Destination** tab, for connection select **Browse all**, and choose your warehouse
> 1. Select `dbo.Orders` as the destination table.
> 1. Write behaviour options do not include overwrite, so select Insert
> 1. Expand Advanced and put `TRUNCATE TABLE dbo.Orders` into Pre-copy script so the table is cleared before the insert.
> 1. Import the schemas on the **Mapping** tab and check that the source columns map to the matching destination columns.
> 1. Select **Save**, then **Run**. Confirm the pipeline succeeds and check the rows in `dbo.Orders`.

![Screenshots of the above instructions](<copy data destination.png>)

## Upsert Version

Instead of **Insert** with a `TRUNCATE TABLE` pre-copy script, you can choose **Upsert** and set `OrderID` as the key column. Upsert updates destination rows when the source and destination keys match, and inserts rows when there is no match. The key must exist in both source and destination, and source key values must be unique. A destination `UNIQUE` constraint is not required. Unlike a full refresh, Upsert does not remove destination rows that are no longer in the source.

![Destination using Upsert as described above](upsert.png)

## Exercise - Complete Products and Order Lines

Use the two loading patterns from this lab to load the remaining views into the Gold tables.

> [!NOTE]Exercise
> 1. In `Orders_Pipeline`, add an activity after `Silver Orders` to load `dbo.vw_OrderLines` into `dbo.OrderLines`. Use either a SQL Script or Copy data activity.
> 1. In `Products_Pipeline`, add an activity after `Silver Products` to load `dbo.vw_Products` into `dbo.Products`. Use either a SQL Script or Copy data activity.
> 1. Save and run the pipelines, then check that the order-line and product tables contain data.
> 1. Run the pipelines again to make sure data is not duplicated

If you want an extra challenge, try implementing one of the loads with a notebook or dataflow instead.

## Lab 8 Complete

Your warehouse should contain populated `dbo.Customers`, `dbo.Orders`, `dbo.OrderLines`, and `dbo.Products` tables. The pipelines now carry the data from the Bronze files through their Silver transformations and into the Gold tables, ready for the semantic model in Lab 9.

## Useful References

- [Microsoft Learn - Create Tables in the Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/create-table?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Use the Script Activity](https://learn.microsoft.com/en-us/fabric/data-factory/script-activity?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Configure a warehouse in a copy activity](https://learn.microsoft.com/en-us/fabric/data-factory/connector-data-warehouse-copy-activity?wt.mc_id=DX-MVP-5003563)
