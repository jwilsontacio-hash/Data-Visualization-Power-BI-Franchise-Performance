# Franchise Performance Dashboard

A Power BI dashboard I built to track how a coffee and food franchise is doing across 5 branches, from Oct 2022 to Oct 2026. It looks at revenue, ROI, expenses, sales, franchise fees, and flags branches that are doing badly.

This is my first project made purely to practice data visualization. The goal was to learn how to turn a big pile of numbers into pages that are easy to read and actually say something.

Open `DATA_VISUALIZATION.pbix` in Power BI Desktop to try it out. Every page has a date slicer and a branch filter.

## About the data

The data comes from the Kaggle dataset [Philippine Coffee Franchise Sales & ROI 2022-2026](https://www.kaggle.com/datasets/xkiritsugu/philippine-coffee-milk-tea-franchise-sales).

**It is simulated data, not real company records.** Real franchise data is very hard to get because of data privacy concerns and because businesses don't want to share numbers their competitors could use. So I went with a simulated dataset instead, since this project is about practicing visualization and not about reporting on a real business.

Even though it's simulated, it still has patterns you see in real data: busy and slow hours through the week, seasonal ups and downs in revenue, one branch that keeps losing money, and gaps in fee payments. That made it good material to practice on.

Please don't treat any of the numbers here as real business results.

## Pages

**Franchise Performance**
Revenue, ROI, transactions and net profit for each branch, plus how revenue and ROI changed month by month.

![Franchise Performance](images/1.%20franchise-performance.png)

**Expenses and Investments**
How much was invested per branch and what it went to (equipment, store build-out, franchise fee, etc.), and how expenses grew over time.

![Expenses and Investments](images/2.%20expenses-investments.png)

**Sales and Products**
Sales by product category and by item, void rate per branch, and a weekday/hour heatmap showing when the shops are busiest.

![Sales and Products](images/3.%20sales-products.png)

**Franchise Fees**
Royalty, marketing fund, one-off and late fees paid by each branch, the royalty gap per branch, and the latest payments.

![Franchise Fees](images/4.%20franchise-fees.png)

**Alerts**
Flags a branch when its ROI stays under 5% for 2 months in a row. Right now only Davao Matina Community Store is flagged.

![Alerts](images/5.%20alerts.png)

## Made with

Power BI Desktop and DAX. [add anything else you used]

## Author

John Wilson Tacio
[LinkedIn](https://www.linkedin.com/in/john-wilson-tacio-a12b593a3/)
