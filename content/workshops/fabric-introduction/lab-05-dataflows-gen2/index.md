+++
title = "Lab 5: Dataflows Gen2"
weight = 50
+++

## Introduction

In Lab 3, you copied the orders API response into your lakehouse as `orders.json`. Each order in the file contains a nested list of order lines. In this lab, you’ll use Dataflow Gen2 to turn that JSON into a table in your lakehouse.

Dataflow Gen2 uses Power Query Online to connect to data and build transformation steps. As in Lab 4, this is part of the **Silver layer**: we’re refining the original Bronze data so it is easier to use in later analysis.

## Create a Dataflow Gen2

First task is to create a dataflow from the **Get data** task in your workspace. The dataflow will hold the query, its transformation steps, and the destination for the resulting table.

> [!NOTE]Instructions
> 1. On the **Get data** task, select **New item**.
> 1. Select **Dataflow Gen2** from the pane on the right.
> 1. Name the dataflow `Orders Data flow`.
> 1. Select **Create**.

![Screenshots of the above instructions](<create dataflow.png>)

## Load the JSON File

Next we will connect the dataflow to your lakehouse and select the JSON file from the **Files** area. This is the original file saved by your orders pipeline.

> [!NOTE]Instructions
> 1. In the empty dataflow, select **Get data from another source**.
> 1. From the OneLake Catalog box select your lakehouse
> 1. Select the lakehouse connection and connect.
> 1. Expand **Files** in the lakehouse.
> 1. Select the checkbox for `orders.json`.
> 1. Select **Create**.

![Screenshots of the above instructions](<connect data.png>)

The imported JSON appears as a list rather than a table. The **Applied steps** pane shows the navigation steps used to reach the file; as you transform the data, further steps are added to the query.

## Renaming the Query

It is good practice to rename your queries. This dataflow only has one query but a dataflow could have many queries and future editors will need to navigate them.

> [!NOTE]Instructions
> 1. Look in the Query settings pane on the left
> 1. Type in a new name `Orders`.

![Query settings pane with name box](<rename query.png>)

The query name will also be used as the default name for the destination table.

## Convert the List into a Table

Now we need to convert the list into a table before expanding its records. This changes the outer structure into rows and a column, but it does not yet expose the individual fields inside each record.

> [!NOTE]Instructions
> 1. Open the **List Tools** ribbon.
> 1. Select **To Table**.
> 1. Accept the default settings.
> 1. Select **OK**.

![Screenshots of the above instructions](<to table.png>)

The table now contains a column of records that still need to be expanded.

## Expand Nested Records and Lists

Each record contains the fields for an order. Expand the first column to bring those fields into the table as separate columns.

> [!NOTE]Instructions
> 1. In the first column, select the expand icon (double-headed arrow).
> 1. Leave all fields selected.
> 1. Select **OK**.

![Screenshots of the above instructions](expand1.png)

This expands the top-level order fields. The **Order Lines** column still contains lists because an order can have more than one line. Expand the lists into rows, then expand the resulting records to expose the fields for each line.

> [!NOTE]Instructions
> 1. In the **Order Lines** column, select the expand icon, top right, to expand the list into records.
> 1. Select the expand icon again to expand the records.
> 1. Leave all fields selected.
> 1. Select **OK**.

![Screenshots of the above instructions](expand2.png)

Orders with multiple lines now appear on multiple rows, repeating the order details for each line. For example, an order with two lines produces two rows. This is expected in the Silver table; the Gold transformation later in the workshop will split the data into two separate tables.

## Detect Data Types

The columns initially have the generic `ABC 123` variant type, meaning a specific type has not been assigned. Detecting data types is required before saving this data as a table.

> [!NOTE]Instructions
> 1. Select a column, such as **Order ID**.
> 1. Press **Ctrl+A** to select all columns.
> 1. Open the **Transform** ribbon.
> 1. Select **Detect data type**.

![Screenshots of the above instructions](<data types.png>)

The detected types include a number for the order ID and text for the customer ID. Review the column types and check that they make sense for the data, as automatic detection may not always choose the type you need.

## Configure the Lakehouse Destination

Now we have finished the transformations, it is time to select the destination. The query defines the transformations; the destination tells the dataflow where to write their results.

> [!NOTE]Instructions
> 1. In the lower-right corner, under **Data destination**, select **+**.
> 1. Select **Lakehouse**.
> 1. Select the correct connection, then select **Next**.
> 1. Expand the current workspace and the workshop lakehouse.
> 1. Expand the `dbo` schema and select it as the destination.
> 1. Confirm that a new table will be created in `dbo`, then select **Next**.

Review the destination settings, including the column names, data types, update method, and **Dynamic schema** option. The example uses **Replace** as the update method, so the destination data is replaced when the dataflow runs again. Dynamic schema can pick up changes to the query’s schema. The automatic settings can also be changed if different column names or types are needed.

## Save and Run the Data Flow

Save the dataflow and run it to apply the transformation steps and write the results to the destination.

> [!NOTE]Instructions
> 1. Open the **Home** ribbon.
> 1. Select **Save and Run**.
> 1. When the run starts, return to the workspace and monitor the dataflow status.

The dataflow shows a running indicator while it refreshes. When the run succeeds, a green tick appears in the status column. Open the lakehouse to check the table it created.

> [!NOTE]Instructions
> 1. Open the lakehouse.
> 1. Open the `orders` table and check its columns.

## Lab 5 Complete

You should now have a dataflow named `Orders Data flow` and an `orders` table in the `dbo` schema of your workshop lakehouse. The table contains the expanded order and order-line data, with detected data types. Orders with multiple lines appear on multiple rows here; the Gold transformation later in the workshop splits the data into two tables.

## Useful References

- [Microsoft Learn - Ingest data with Dataflows in Microsoft Fabric](https://learn.microsoft.com/en-us/training/modules/use-dataflow-gen-2-fabric/?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Dataflow Gen2 data destinations and managed settings](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-data-destinations-and-managed-settings?wt.mc_id=DX-MVP-5003563)
- [Microsoft Support - Work with a List, Record, or Table structured column in Power Query](https://support.microsoft.com/en-us/excel/work-with-a-list-record-or-table-structured-column-power-query)
- [Microsoft Learn - Data types in Power Query](https://learn.microsoft.com/en-us/power-query/data-types?wt.mc_id=DX-MVP-5003563)
