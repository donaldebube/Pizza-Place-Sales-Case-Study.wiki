## Brief Introduction:

**Plato's Pizza Place** has submitted transactional data for the past year in order for them to evaluate the data and create a report to help them uncover chances to increase sales and work more efficiently.

In this case study, I focused mostly on the year's revenues in relation to customer orders to determine how the pizzeria might save money while remaining extremely efficient.


## Business Task Statement:

The dataset includes a year's worth of sales from **Plato's Pizza Place**.

The dataset utilized for this study contains the following information: the date and time of each order, as well as the pizzas served, as well as additional information on the kind, size, number, price, and ingredients.

The goal of this case study is to discover the pizzas with the highest sales rate as well as the areas in which the pizzeria has to improve in order to increase sales in the coming year.


## Ask Phase:

We asked the following questions here:

* What are the types of pizza sold in 2015?
* How many types of pizza types were sold in 2015?
* What was the total number of orders made?
* What was the total revenue for the year?
* What were the pizzas that had the highest order request?
* What were the most preferred days for customers to order?
* Out of the 5 pizza sizes, what is the total quantity for each?
* Out of the 5 pizza sizes, what is the total revenue for each?
* What was the revenue for each month of the year, 2015?

**Key Objectives:**

**1. Consider Key Stakeholders:**

     C.E.O of Plato’s Pizza Place – Jeff Plato
     Branch Manager – Russo Alfredo
     Plato’s Pizza Staff

**2. The Business Task:**

     Conduct a study using a comprehensive dataset obtained directly from the pizzeria to 
     discover the pizzas with the greatest sales rate as well as the areas in which the 
     pizzeria has to improve to enhance sales in the following year.



## Prepare Phase:

Maven Analytics Community provided the dataset utilized to generate insights for this project. During this step, the appropriate dataset will be investigated, sourced, and delivered for analysis.

**Guiding Questions:**

**Where is the dataset located?**

The dataset is located on the Maven Analytics Platform

**How is the dataset arranged and organized?**

The dataset used in this analysis upon the initial raw form comes in a csv format with over 7,100 rows of uncleaned data.

**Are there issues with bias or credibility in this data? Does your data ROCCC?**

No, there is no issue with bias or credibility of this data. It was gotten directly from the source.

**How are you addressing licensing, privacy, security, and accessibility?**

For licensing, the dataset was posted and made public directly on the Maven community, which therefore means that it is open to the public to use for analysis.

**How did you verify the data’s integrity?**

For this dataset, I ensured to check the dataset for accuracy, completeness, consistency, and trustworthiness of the data throughout its lifecycle and by doing this, it shows that the dataset has consistent columns, and each column has the essential type of data required.

**Are there any problems with the data?**

Personally, I would have preferred that the dataset had more insightful data that could be used to aid the analysis. 


## Process Phase:

This phase will prepare the dataset for analysis by ensuring that it has been properly built, filtered, sorted, and cleaned.

**Guiding Questions:**

**What tools are you choosing to use for the analysis and why?**

Microsoft Power BI and Microsoft SQL Server Management Studio and VSCode

**Have you ensured your data’s integrity?**

Yes, I have ensured my data’s integrity.

**Cleaning Activities:**

**Step 1:** Download the dataset from Maven Analytics Community platform.
**Step 2:** Import the different datasets into the Microsoft SQL Server Management Studio.
**Step 3:** Clean the dataset in the Microsoft SQL Server Management Studio by filtering in order to perform an exploratory analysis on the dataset.
**Step 4:** Perform a sense check to ensure that the dataset has all the necessary info required for the analysis.


## Analyze Phase:

At this point, I was able to fully appreciate the various data in the "cleaned dataset" and realize how I could gain insights that would be vital and valuable to a successful study.

I was able to uncover relevant data to support my analysis in the dataset.

These are some of the many conclusions I could draw from the data.


**Analysis Insights:**

**Types of pizza Sold in 2015**
```SQL
SELECT DISTINCT pizza_id
FROM OrderDetails
GO
```

**Number of Pizza types sold**
```SQL
SELECT COUNT(DISTINCT pizza_id) AS [Total Number]
FROM OrderDetails
GO
```

**Total number of Orders made**
```SQL
SELECT COUNT(order_id) AS [Total Orders]
FROM Orders
GO
```

**Total number of Pizza Sold from Jan 1, 2015 to 31 Dec, 2015**
```SQL
SELECT COUNT([date]) AS [Total Number of Pizza Sold]
FROM Orders
GO
```

**Total Number of Pizza Sold in 2015**
```SQL
SELECT DISTINCT SUM(quantity) AS [Total Pizza Sold]
FROM OrderDetails
GO
```

**Total revenue throughout the year**
```SQL
SELECT ROUND(SUM(price), 0) AS [Total Price]
FROM Pizzas P
INNER JOIN OrderDetails OD
    ON P.pizza_id = OD.pizza_id
GO
```

** Most ordered Pizzas**
```SQL
SELECT DISTINCT 
    pizza_id, 
    SUM(quantity) AS total_quantity
FROM OrderDetails
GROUP BY pizza_id
ORDER BY total_quantity DESC
GO
```

**Date with the highest number of pizzas delivered**
```SQL
SELECT DISTINCT TOP 20  
    COUNT(quantity) AS quantity, 
    CAST([date] AS DATE) AS date, 
    DATENAME([WEEKDAY],[date]) AS [Day of the Week]
FROM OrderDetails OD
INNER JOIN Orders O
    ON OD.order_id = O.order_id
GROUP BY CAST([date] AS DATE), DATENAME([WEEKDAY],[date])
ORDER BY [quantity] DESC
GO
```

**Most preferred days for customers to order throughout the year based on the quantity of orders each weekday**
```SQL
SELECT DISTINCT  
    SUM(quantity) AS [Quantity for Sunday], 
    DATENAME([WEEKDAY],[date]) AS [Day of the Week]
FROM OrderDetails OD
INNER JOIN Orders O
    ON OD.order_id = O.order_id
GROUP BY DATENAME([WEEKDAY],[date])
HAVING 
    DATENAME([WEEKDAY],[date]) = 'Sunday' OR 
    DATENAME([WEEKDAY],[date]) = 'Monday' OR
    DATENAME([WEEKDAY],[date]) = 'Tuesday' OR
    DATENAME([WEEKDAY],[date]) = 'Wednesday' OR
    DATENAME([WEEKDAY],[date]) = 'Thursday' OR
    DATENAME([WEEKDAY],[date]) = 'Friday' OR
    DATENAME([WEEKDAY],[date]) = 'Saturday' 
ORDER BY [Quantity for Sunday] DESC
GO
```

**List of pizzas that customers do not order**
```SQL
SELECT DISTINCT  
    P.pizza_id AS [Not Ordered By Customers]
FROM OrderDetails OD
FULL OUTER JOIN Pizzas P
    ON OD.pizza_id = P.pizza_id
WHERE OD.pizza_id IS NULL 
GO
```

**List of pizzas that customers order**
```SQL
SELECT DISTINCT  
    P.pizza_id AS [Ordered By Customers]
FROM OrderDetails OD
FULL OUTER JOIN Pizzas P
    ON OD.pizza_id = P.pizza_id
WHERE OD.pizza_id IS NOT NULL 
GO
```

**Top most expensive Pizza Types**
```SQL
SELECT 
    P.pizza_type_id, 
    P.price,P.[size], 
    PT.name, 
    PT.category, 
    SUM(OD.quantity) AS total_quantity
FROM Pizzas P
INNER JOIN PizzaTypes PT
    ON P.pizza_type_id = PT.pizza_type_id
INNER JOIN OrderDetails OD 
    ON P.pizza_id = OD.pizza_id
GROUP BY P.pizza_type_id, P.price,P.[size], PT.name, PT.category
ORDER BY total_quantity DESC
GO
```

**Total pizza quantity by the 5 different sizes**
```SQL
SELECT DISTINCT
    pizzas.size, 
    SUM(OrderDetails.quantity) AS quantity
FROM orders 
    INNER JOIN OrderDetails
        ON orders.order_id = OrderDetails.order_id
    INNER JOIN pizzas 
        ON pizzas.pizza_id = OrderDetails.pizza_id
    INNER JOIN pizzatypes
        ON PizzaTypes.pizza_type_id = Pizzas.pizza_type_id
GROUP BY Pizzas.size
ORDER BY quantity DESC
GO
```

**Total pizza price by the 5 different sizes**
```SQL
SELECT DISTINCT
    pizzas.size, 
    ROUND(SUM(pizzas.price), 0) AS price
FROM orders 
    INNER JOIN OrderDetails
        ON orders.order_id = OrderDetails.order_id
    INNER JOIN pizzas 
        ON pizzas.pizza_id = OrderDetails.pizza_id
    INNER JOIN pizzatypes
        ON PizzaTypes.pizza_type_id = Pizzas.pizza_type_id
GROUP BY Pizzas.size
ORDER BY price DESC
GO
```

**% quantity for the year, for each category of pizza**
```SQL
SELECT
    ROUND (SUM
        (
            CASE WHEN pizzatypes.category = 'Chicken' THEN orderdetails.quantity ELSE NULL END
        )/SUM(OrderDetails.quantity) * 100,2)  AS 'Chicken %',
    ROUND (SUM
        (
            CASE WHEN pizzatypes.category = 'Classic' THEN orderdetails.quantity ELSE NULL END
        )/SUM(OrderDetails.quantity) * 100,2)  AS [Classic %],
    ROUND (SUM
        (
            CASE WHEN pizzatypes.category = 'Supreme' THEN orderdetails.quantity ELSE NULL END
        )/SUM(OrderDetails.quantity) * 100,2)   AS [Supreme %],
    ROUND (SUM
    (
        CASE WHEN pizzatypes.category = 'Veggie' THE orderdetails.quantity   ELSE NULL END
    )/SUM(OrderDetails.quantity) * 100,2)   AS 'Veggie %'
FROM orders 
    INNER JOIN orderdetails 
        ON orders.order_id = orderdetails.order_id
    INNER JOIN pizzas 
        ON pizzas.pizza_id = orderdetails.pizza_id
    INNER JOIN pizzatypes
        ON pizzatypes.pizza_type_id = pizzas.pizza_type_id
GO
```

**Revenue for each month by price**
```SQL
SELECT 
    DATENAME(MONTH,Orders.[date]) AS Month, 
    --MONTH(orders.date) AS Month,
    SUM(OrderDetails.quantity) AS [Total Quantity],
    ROUND(SUM(pizzas.price), 0) AS Price
FROM orders 
    INNER JOIN orderdetails 
        ON orders.order_id = orderdetails.order_id
    INNER JOIN pizzas 
        ON pizzas.pizza_id = orderdetails.pizza_id
GROUP BY DATENAME(MONTH,Orders.[date])
ORDER BY [Month] 
GO
```

## Share Phase (Complete Report):
![Plato's Pizza Place  Report](https://github.com/donaldebube/Pizza-Place-Sales-Case-Study/blob/main/Pizza%20Place%20Case%20Study.png)