<img width="1459" height="812" alt="image" src="https://github.com/user-attachments/assets/87f26713-e8ef-4f5a-a6a3-541929066a69" />

# HR Insights – People Analytics Dashboard
A Power BI dashboard for analyzing workforce size, attrition, and salary costs across company branches. It has three pages with page navigation and Year/Month slicers.


@@ **About the report** @@ 

This report  gives HR and leadership a snapshot of workforce size, turnover, and cost, with breakdowns by branch, gender, and nationality


@@ **What I did** @@  

 Wrote optimized SQL queries utilizing multi-table JOINs, GROUP BY aggregations, Subqueries, and CTEs to evaluate
user engagement and churn metrics.
• Identified key trends in customer drop-off rates through cohort and root-cause analysis, providing operational insights to
streamline retention workflows.
• Exported query results into Excel for secondary data validation, Pivot Table summaries, conditional formatting, and
presentation-ready ad-hoc reporting


@@ **Project Viewing** @@ 

## Page 1: Overview
<img width="1458" height="808" alt="image" src="https://github.com/user-attachments/assets/44aa35ba-54c8-4ad4-bc12-73ba293daa55" />

- **Headline KPIs:** 1,898 active employees, 178 who have left, an average salary penetration ratio of 2.17, and a total cost of $11.61M.
- **Active and Left by Year:** Headcount over time, with a peak of 443 around 2014 and a sharp rise again near 2020.
- **Attrition Rate by Branch:** Fleet / Warehouse has the highest attrition (16.7%), followed by Civil Projects (9.9%) and Marine Projects (7.9%). Nitaqat has the lowest (1.4%).
- **Median Salary by Branch:** Alumco Projects ($5.6K) and Office ($5.0K) are highest, while Civil Projects is lowest ($1.3K).

## Page 2: Salary Page
- <img width="1466" height="814" alt="image" src="https://github.com/user-attachments/assets/3eaa9449-864e-4860-bbda-d24e16994c5b" />

- **KPIs:** Total cost $11.61M, average total cost per employee 5.59K, and total salary 8M.
- **Penetration Ratio by Branch:** Marine Projects (2.50) and Civil Projects (2.34) are highest. Nitaqat sits at 1.00.
- **Expenses Breakdown:** Housing Allowance ($877,979) and Food Allowance ($668,839) are the largest cost components.
- **Employee Map:** Employee geographic distribution, concentrated in the Middle East, South Asia, and North Africa.
- **Total Salary by Branch:** Civil Projects accounts for the most salary spend (3.7M), followed by Office (1.8M).
- **Branch Summary Table:** Total, active, and left employees, attrition rate, total cost, total salary, and department median salary, 

## Page 3: Employees Page


<img width="1464" height="815" alt="image" src="https://github.com/user-attachments/assets/f404fc2f-53c7-40d8-aeb8-6df514900c46" />


- **Employee-level table:** Name, branch, salary, salary penetration ratio, total cost, department median salary, employment status (Active / Vacation / Left), age, and nationality.
- **Salary Penetration Ratio** is each employee's salary divided by their department's median salary. It is color-coded so employees paid well below or above the median stand out.
- **Search filter** to look up specific employees by name.

-** ## Schema ## **
<img width="1154" height="670" alt="image" src="https://github.com/user-attachments/assets/be7e5669-d483-4628-8564-52d39b884258" />


## Tools
 -SQL,Power BI, DAX
