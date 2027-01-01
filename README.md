# E Commerce Sales Dashboard (Power BI)

This is the Power BI dashboard for my EDA project on Amazon India apparel sales (31 March to 29 June 2022). It uses the cleaned dataset from my Google Colab notebook and shows the main results of the analysis on seven pages.

Notebook: [Open in Google Colab](https://colab.research.google.com/drive/1mADWL0uNRAuQhy9xBxRrLk4fdxeAZDeL)

Video presentation: [Watch on Google Drive](https://drive.google.com/file/d/1vntcKldosjNyuaGuyvzHq00mV0ejWAa4/view?usp=sharing)

## Files

* **Manisha_test.pbix:** the Power BI dashboard
* **sales_dataset_cleaned.csv:** the cleaned dataset downloaded from the Colab notebook

## Data

The dashboard imports **sales_dataset_cleaned.csv**, the file I cleaned in the notebook. It has 1,28,943 rows, and each row is one product in an order.

When the data loads, Power Query adds a few columns that the charts need, such as the status group, the actual amount, week ending and how many days an item has been pending. City and state names are changed to proper case (for example Maharashtra and Bengaluru). APO (Army Post Office) stays in capitals.

A small Date table is used to show the months in order and to compare one month with the one before.

## How the Orders Are Counted

The data has 13 order statuses, so I put them into groups:

* **Delivered:** Delivered to Buyer (28,771 items)
* **Shipped (not confirmed):** Shipped, Picked Up and Out for Delivery (78,772 items)
* **Pending:** Pending, Waiting for Pick Up and Shipping (947 items)
* **Cancelled:** Cancelled (18,338 items)
* **Returned:** Returned to Seller (1,953 items)
* **Returning:** Returning to Seller (145 items)
* **Rejected:** Rejected by Buyer (11 items)
* **Lost or Damaged:** Lost in Transit and Damaged (6 items)

* **Delivered** (₹1.87 crore) is the only amount with a delivery confirmation.
* **Shipped, not confirmed** (₹5.10 crore) has no delivery update, so it is shown separately and is not counted as completed sales.
* Pending, cancelled, returning, returned, rejected, lost and damaged items are not counted as sales.
* The 7,791 blank amounts filled with the median (₹605) are marked Estimated and are not used in any sales figure. They are shown on their own card (₹0.47 crore).
* Accounting net revenue and profit cannot be calculated, as there is no refund, tax or cost data.

## Pages

1. **Sales Overview:** delivered and shipped amounts, average order value, cancellation rate, return rate and pending items, with sales by month, category and state.
2. **Customer Insights:** top states and cities, cancellation rates by month, category and state, repeat areas by postal code, and B2B vs B2C.
3. **Financial Performance:** month by month change, weekly trend, top styles, sales per day, average order value by month, weekday and promotion.
4. **Logistics and Fulfilment:** Amazon vs Merchant, cancellations by shipping level, and pending items by status and by days since the order.
5. **Product and Inventory:** units by category, size and style, the share of each category, units by category and size, and slow styles.
6. **Returns and Cancellations:** return rates by category, size, state, style and order month, and cancellations and returns by category.
7. **Key Insights:** key findings, recommendations, what the data cannot show and the conclusion.

There is also a hidden **State Details** page used for drillthrough.

## Main Measures

* **Average order value:** actual amount divided by orders where every item is delivered or shipped and has an actual amount (₹694.94).
* **Cancellation rate:** cancelled items divided by all items except pending (14.33%). Pending items are left out, as their final result is not known yet.
* **Return rate:** returned items divided by items with a final outcome, which means delivered, returned, rejected, lost or damaged (6.35%).
* **Rejection rate:** rejected items divided by items with a final outcome (0.04%). It is kept separate from returns.
* **Sales per day:** used to compare months, because March has only 1 day of data, April 30, May 31 and June 29.
* Small groups are left out of some rates, for example states need at least 2,000 items for the cancellation rate.

## Features

* **Filters:** Month, Category, State and Fulfilment work together on the first six pages.
* **Page buttons:** the buttons at the top move between pages. In Power BI Desktop, hold Ctrl and click a button.
* **Drillthrough:** right click any state in a chart or table, then choose Drill through and State Details. The page shows that state's sales, monthly trend, categories, top cities, cancellations and Amazon vs Merchant. Use the Back button to return.
* **Tooltips:** hover over a rate to see the number of items behind it.

## Main Findings

* ₹1.87 crore is delivered and ₹5.10 crore is shipped with no delivery update.
* Sales per day fell 11.5% in May and 6.9% in June, because there were fewer orders.
* Set and Kurta make up 77% of the amount. Set fell the most, while Western Dress grew.
* Maharashtra and Karnataka are the top states, and Bengaluru is the top city.
* About 1 in 7 items is cancelled (14.33%). Merchant is higher than Amazon (17.71% vs 12.86%).
* 6.35% of items with a final outcome were returned. XS and S have the highest return rates among the main sizes.

## How to Open

1. Install Power BI Desktop.
2. Open **Manisha_test.pbix**. The data is already saved inside the file, so it opens without the CSV file.
3. To refresh the data, keep sales_dataset_cleaned.csv in the same folder and click Home, then Refresh. If the folder is moved, go to Transform data, then Data source settings, and choose the file again.

## Tools

* Power BI Desktop
* Power Query
* DAX
* Google Colab and Python for cleaning the data

## Author

Manisha Mali

LinkedIn: [www.linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
