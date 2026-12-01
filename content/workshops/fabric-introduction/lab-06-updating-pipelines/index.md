+++
title = "Lab 6: Updating the Pipelines"
weight = 60
+++

## Introduction

In this lab, we will bring the parts built in previous labs together in pipelines. In Lab 3 you ingested the API data with copy activities, in Lab 4 you wrote a notebook to clean the products data, and in Lab 5 you built a dataflow to transform the orders data. Now we will add the notebook and the dataflow into their pipelines, so each pipeline handles the Bronze ingestion and the Silver transformation for its own part of the data.

## Adding Products Silver Notebook

First we will update the products pipeline. The pipeline already contains the `Get Products JSON file` copy data activity from Lab 3; we are going to add a **Notebook** activity after it to run the Silver transformation.

> [!NOTE]Instructions
> 1. Open the workspace and find the **Get data** task.
> 1. Open `Products_Pipeline`.
> 1. Open the **Activities** ribbon and select **Notebook** to add a notebook activity.
> 1. Link the activities: drag the green tick from the side of the copy data activity and drop it onto the notebook activity.
> 1. On the **General** tab, name the activity `Silver Products`.

The green tick means **on success**: the notebook only runs when the copy data activity completes successfully. Activities can also be linked to run on failure of a previous activity, which is useful for error handling.

Next, configure the notebook activity to run the notebook created in Lab 4.

> [!NOTE]Instructions
> 1. Open the **Settings** tab of the notebook activity.
> 1. Leave **Connection** empty; a connection is optional for a notebook activity and is not needed here.
> 1. Keep the current workspace selected.
> 1. In the **Notebook** dropdown, select `Products_Silver_Notebook`.
> 1. Leave the parameters and advanced settings alone; none are needed.
> 1. On the **Home** ribbon, select **Save**.
> 1. Once the save is complete, select **Run**.

The run will take a little while as it works through all the activities. When it finishes, both activities should show as **Succeeded** in the output pane: the copy data activity refreshes `products.json` in the lakehouse, and the notebook rebuilds the `products` Silver table.

## Adding Orders Silver Dataflow

With the products pipeline done, we will do the same for orders. This time the Silver transformation is the dataflow created in Lab 5, so we will add a **Dataflow** activity to the orders pipeline.

> [!NOTE]Instructions
> 1. Return to the workspace and the **Get data** task.
> 1. Open `Orders_Pipeline`.
> 1. Open the **Activities** ribbon and select **Dataflow** to add a dataflow activity.
> 1. Link the activities: drag the green tick from the copy data activity and drop it onto the dataflow activity.
> 1. On the **General** tab, name the activity `Orders Silver Transformations`.

Now configure the dataflow activity to run the Lab 5 dataflow.

> [!NOTE]Instructions
> 1. Open the **Settings** tab of the dataflow activity.
> 1. Keep the current workspace selected.
> 1. In the **Dataflow** dropdown, select `Orders Data flow`.
> 1. There are no parameters or other settings to fill in.
> 1. On the **Home** ribbon, select **Save**.
> 1. Once the save is complete, select **Run**.

Dataflow runs can take a few minutes, so carry on with the exercise below while it runs. When it completes, both activities should show as **Succeeded**: the copy data activity refreshes `orders.json` and the dataflow rebuilds the `orders` Silver table.

## Exercise - Build the Customers process

We have updated the products and orders pipelines, but in Lab 3 you also brought a customers file into the lakehouse as `customers.json`. The exercise is to build the Silver transformation for customers and add it into the pipeline:

1. Create either a **notebook** (as in Lab 4) or a **dataflow** (as in Lab 5) that reads `customers.json` from the lakehouse **Files** area and writes a cleaned `customers` table. Either approach is fine; pick whichever you want more practice with.
1. Open `Customers_Pipeline` and add the matching **Notebook** or **Dataflow** activity.
1. Link the copy data activity to the new activity with the green on-success tick.
1. Save and run the pipeline, then check that the `customers` table appears in the lakehouse.

## Lab 6 Complete

You should now have three pipelines that each ingest their API data and then run a Silver transformation: `Products_Pipeline` running `Products_Silver_Notebook`, `Orders_Pipeline` running `Orders Data flow`, and `Customers_Pipeline` running your customers notebook or dataflow. The lakehouse should contain `products`, `orders`, and `customers` tables.

## Useful References

- [Microsoft Learn - Use the notebook activity to run a notebook](https://learn.microsoft.com/en-us/fabric/data-factory/notebook-activity?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Use the Dataflow Gen2 activity to run a dataflow](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-activity?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Activity overview in Data Factory](https://learn.microsoft.com/en-us/fabric/data-factory/activity-overview?wt.mc_id=DX-MVP-5003563)
- [Microsoft Learn - Monitor pipeline runs](https://learn.microsoft.com/en-us/fabric/data-factory/monitor-pipeline-runs?wt.mc_id=DX-MVP-5003563)