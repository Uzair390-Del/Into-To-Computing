# MS Excel: Basic Spreadsheet Operations – Practical Lab

**Course:** Introduction to Computing  
**Lab:** MS Excel – Basic Spreadsheet Operations  
**Practice:** Ten hands-on tasks  
**Software:** Microsoft Excel (desktop or web version)  
**Suggested file name:** `StudentName_RollNumber_Excel_Practice.xlsx`

---

## Lab Overview

This practical lab introduces students to the fundamental features of Microsoft Excel. Students will create worksheets, enter and format data, write formulas, use built-in functions, organize records, apply conditional formatting, and create charts.

The tasks are arranged progressively, beginning with basic spreadsheet operations and moving towards practical data analysis.

## Learning Objectives

After completing this lab, students should be able to:

1. Understand workbooks, worksheets, rows, columns, cells, and cell references.
2. Enter, edit, and organize spreadsheet data.
3. Format cells, tables, numbers, and worksheet tabs.
4. Perform calculations using Excel formulas.
5. Use `SUM`, `AVERAGE`, `MAX`, `MIN`, and `COUNT`.
6. Use the `IF` function to make basic logical decisions.
7. Understand relative and absolute cell references.
8. Sort and filter records.
9. Apply conditional formatting.
10. Create and format basic charts.

## General Instructions

- Complete all ten tasks in Microsoft Excel.
- Create one separate worksheet for each task.
- Rename each worksheet using the name specified in its task.
- Enter the supplied data accurately.
- Use formulas and functions wherever requested; do not calculate results manually.
- Copy formulas using the Fill Handle where appropriate.
- Format worksheets so that the data is clear and readable.
- Save your work regularly.
- Save the final workbook as `StudentName_RollNumber_Excel_Practice.xlsx`.

> **Important:** Excel formulas normally begin with an equals sign (`=`). Formula examples in this lab assume that the first data row is row 2, immediately below the headings.

---

# Practical Tasks

## Task 1: Create Your First Excel Workbook

### Scenario

You are required to create a spreadsheet containing basic information about students in your class.

### Instructions

1. Open Microsoft Excel.
2. Create a new blank workbook.
3. Rename `Sheet1` to `Student_Information`.
4. Enter the following data:

| Student ID | Student Name | Department | Semester | Age |
|---:|---|---|---:|---:|
| 101 | Ali | CS | 2 | 20 |
| 102 | Ahmed | SE | 2 | 21 |
| 103 | Sara | CS | 2 | 19 |
| 104 | Ayesha | IT | 2 | 20 |
| 105 | Usman | SE | 2 | 22 |
| 106 | Hamza | CS | 2 | 21 |
| 107 | Fatima | IT | 2 | 19 |
| 108 | Zain | CS | 2 | 20 |
| 109 | Hira | SE | 2 | 21 |
| 110 | Bilal | IT | 2 | 22 |

### Requirements

1. Enter all records correctly.
2. Adjust column widths using **AutoFit**.
3. Make the heading row bold.
4. Apply a background color to the heading row.
5. Apply borders to the complete table.
6. Save the workbook as `Task1_Student_Information.xlsx`.

### Practice Questions

1. What is the difference between a workbook and a worksheet?
2. What is a cell?
3. How is a cell address formed?
4. What is the address of the first student's name?

**Expected Learning:** Workbooks, worksheets, rows, columns, cells, cell addresses, data entry, and basic formatting.

---

## Task 2: Create and Format an Employee Salary Sheet

### Scenario

A company wants to maintain employee records and their monthly salaries.

### Instructions

1. Create a new worksheet named `Employee_Salary`.
2. Enter the following information:

| Employee ID | Employee Name | Department | Basic Salary (Rs) |
|---|---|---|---:|
| E01 | Ali | IT | 45000 |
| E02 | Ahmed | HR | 40000 |
| E03 | Sara | Finance | 55000 |
| E04 | Ayesha | IT | 60000 |
| E05 | Usman | Marketing | 35000 |
| E06 | Fatima | HR | 42000 |
| E07 | Hamza | Finance | 50000 |

### Requirements

1. Format the heading row using bold text.
2. Apply a background color to the headings.
3. Format the Basic Salary column as currency or number with a thousands separator. Use an appropriate Pakistani rupee display if available.
4. Adjust column widths.
5. Apply borders to the complete table.
6. Align employee IDs and salary values appropriately.
7. Change the worksheet tab color.

### Practice Questions

1. What is cell formatting?
2. What is the purpose of the currency number format?
3. What does AutoFit do?
4. How can you change a worksheet's tab color?

**Expected Learning:** Font formatting, alignment, borders, number formatting, currency formatting, column sizing, and worksheet customization.

---

## Task 3: Perform Basic Mathematical Calculations

### Scenario

A stationery shop wants to calculate the total price of products sold.

### Instructions

1. Create a worksheet named `Stationery_Shop`.
2. Enter the following data:

| Product ID | Product Name | Quantity | Unit Price (Rs) |
|---|---|---:|---:|
| P01 | Notebook | 10 | 150 |
| P02 | Pen | 20 | 30 |
| P03 | Pencil | 15 | 20 |
| P04 | Marker | 8 | 80 |
| P05 | Register | 5 | 250 |
| P06 | Eraser | 12 | 15 |
| P07 | Sharpener | 10 | 25 |

### Requirements

1. Add a column named `Total Price`.
2. Calculate the total price of each product using multiplication.

   Example, if Quantity is in column C and Unit Price is in column D:

   ```excel
   =C2*D2
   ```

3. Add another column named `Discount`.
4. Calculate a 10% discount on each product's total price:

   ```excel
   =E2*10%
   ```

5. Add a column named `Final Price`.
6. Subtract the discount from the total price:

   ```excel
   =E2-F2
   ```

7. Copy the formulas to the remaining rows using the Fill Handle.
8. Format price columns appropriately.

### Practice Questions

1. Which symbol is used for multiplication in Excel?
2. Which symbol is used for subtraction?
3. What is the purpose of the Fill Handle?
4. What happens when you change a quantity after entering the formula?

**Expected Learning:** Arithmetic operators, formulas, multiplication, subtraction, percentage calculations, and AutoFill.

---

## Task 4: Use Basic Excel Functions

### Scenario

A teacher wants to calculate students' examination results.

### Instructions

1. Create a worksheet named `Student_Results`.
2. Enter the following data:

| Roll No | Student Name | English | Mathematics | Computer | Physics |
|---:|---|---:|---:|---:|---:|
| 01 | Ali | 75 | 80 | 90 | 85 |
| 02 | Ahmed | 65 | 70 | 75 | 80 |
| 03 | Sara | 90 | 95 | 92 | 88 |
| 04 | Ayesha | 85 | 80 | 90 | 95 |
| 05 | Usman | 60 | 65 | 70 | 68 |
| 06 | Fatima | 88 | 92 | 95 | 90 |
| 07 | Hamza | 70 | 75 | 80 | 72 |
| 08 | Hira | 95 | 90 | 98 | 96 |

### Requirements

1. Add a column named `Total Marks`.
2. Calculate total marks using `SUM`:

   ```excel
   =SUM(C2:F2)
   ```

3. Add a column named `Average Marks`.
4. Calculate the average marks using `AVERAGE`:

   ```excel
   =AVERAGE(C2:F2)
   ```

5. Find the highest marks in Mathematics using `MAX`:

   ```excel
   =MAX(D2:D9)
   ```

6. Find the lowest marks in Mathematics using `MIN`:

   ```excel
   =MIN(D2:D9)
   ```

7. Calculate the number of students using `COUNT` on the Roll No column:

   ```excel
   =COUNT(A2:A9)
   ```

8. Place the highest, lowest, and student-count calculations in a clearly labelled summary area.
9. Format average marks to two decimal places.

### Practice Questions

1. What is the purpose of the `SUM` function?
2. What is the difference between `MAX` and `MIN`?
3. What does `AVERAGE` calculate?
4. What does `COUNT` count?
5. What is the difference between a formula such as `=C2+D2` and a function such as `=SUM(C2:F2)`?

**Expected Learning:** Built-in functions, ranges, `SUM`, `AVERAGE`, `MAX`, `MIN`, and `COUNT`.

---

## Task 5: Calculate Student Grades Using the IF Function

### Scenario

A university wants to assign grades automatically according to students' examination percentages.

### Instructions

Continue using the `Student_Results` worksheet created in Task 4.

### Requirements

1. Add a column named `Percentage`.
2. Assume that the maximum total marks are 400.
3. Calculate each student's percentage. If Total Marks is in column G, use:

   ```excel
   =(G2/400)*100
   ```

4. Add another column named `Grade`.
5. Assign grades according to the following criteria:

| Percentage | Grade |
|---|---|
| 90 or above | A+ |
| 80 to less than 90 | A |
| 70 to less than 80 | B |
| 60 to less than 70 | C |
| 50 to less than 60 | D |
| Below 50 | F |

6. Use a nested `IF` formula to assign grades automatically. If Percentage is in column I, use:

   ```excel
   =IF(I2>=90,"A+",IF(I2>=80,"A",IF(I2>=70,"B",IF(I2>=60,"C",IF(I2>=50,"D","F")))))
   ```

7. Copy the formula to all student rows.
8. Format the Percentage column as a percentage value or as a number with a percent sign. If the formula already multiplies by 100, display it as a number with two decimal places followed by `%`, rather than applying Excel's percentage format again.
9. Check that the assigned grades match the grading criteria.

### Practice Questions

1. What is a logical function?
2. What does the `IF` function do?
3. What are the three main parts of an IF function?
4. Why is a nested IF function useful?
5. What grade will be assigned to a student with 48%?

**Expected Learning:** Logical tests, `IF`, nested `IF`, comparison operators, and automated decisions.

---

## Task 6: Understand Relative and Absolute Cell References

### Scenario

A shopping store wants to calculate product prices after applying a fixed sales tax rate.

### Instructions

1. Create a worksheet named `Sales_Tax`.
2. Enter the following data:

| Product | Original Price (Rs) |
|---|---:|
| Laptop | 120000 |
| Mobile | 80000 |
| Tablet | 45000 |
| Keyboard | 5000 |
| Mouse | 2500 |
| Monitor | 30000 |

3. In cell `E1`, enter the sales tax rate:

   `18%`

### Requirements

1. Add a column named `Tax Amount`.
2. Calculate the tax amount for each product.
3. Add a column named `Final Price`.
4. Calculate the final price by adding tax to the original price.

Assuming Original Price is in column B and Tax Amount is in column C, use:

**Tax Amount:**

```excel
=B2*$E$1
```

**Final Price:**

```excel
=B2+C2
```

5. Copy the formulas to all product rows using the Fill Handle.
6. Observe the difference between relative and absolute references.
7. Format the original price, tax amount, and final price as currency or numbers with thousands separators.

### Practice Questions

1. What is a relative cell reference?
2. What is an absolute cell reference?
3. What does `$E$1` mean?
4. Why is an absolute reference useful when the same tax rate is applied to many products?
5. What might happen if you use `=B2*E1` and copy the formula down without fixing the tax-rate reference?

**Expected Learning:** Relative references, absolute references, and the use of `$` in formulas.

---

## Task 7: Sort and Filter Data

### Scenario

A university administration department wants to organize student records according to different criteria.

### Instructions

1. Create a worksheet named `Student_Records`.
2. Enter the following data:

| Student ID | Student Name | Department | Semester | CGPA |
|---:|---|---|---:|---:|
| 101 | Ali | CS | 2 | 3.20 |
| 102 | Sara | SE | 4 | 3.85 |
| 103 | Ahmed | IT | 2 | 2.90 |
| 104 | Ayesha | CS | 4 | 3.70 |
| 105 | Usman | SE | 6 | 3.10 |
| 106 | Fatima | IT | 4 | 3.95 |
| 107 | Hamza | CS | 6 | 2.80 |
| 108 | Hira | SE | 2 | 3.60 |
| 109 | Bilal | IT | 6 | 3.40 |
| 110 | Zain | CS | 2 | 3.50 |

### Requirements

1. Sort students by CGPA from highest to lowest.
2. Sort the records alphabetically by Student Name.
3. Apply a filter to display only CS department students.
4. Apply a number filter to display students with CGPA greater than 3.50.
5. Display only students from Semester 4.
6. Clear all filters to display the complete dataset.
7. Ensure that sorting moves complete records together; do not sort a single column independently of the rest of the table.

### Practice Questions

1. What is sorting?
2. What is filtering?
3. What is the difference between ascending and descending order?
4. Does filtering delete records from the worksheet?
5. How can you display only students belonging to one department?

**Expected Learning:** Sorting, filtering, ascending and descending order, and data organization.

---

## Task 8: Apply Conditional Formatting

### Scenario

A teacher wants to identify students who have performed well or poorly in examinations.

### Instructions

Use the `Student_Results` worksheet created in Task 4.

### Requirements

1. Select the `Average Marks` column.
2. Apply conditional formatting to highlight:
   - Marks greater than or equal to 85 in green.
   - Marks between 60 and 84 in yellow.
   - Marks below 60 in red.
3. Apply Data Bars to the Average Marks column.
4. Apply a color scale to the Total Marks column.
5. Highlight the highest marks using the Top/Bottom Rules option.
6. Check that the formatting updates when a student's marks change.

### Practice Questions

1. What is conditional formatting?
2. Does conditional formatting change the actual value stored in a cell?
3. What are Data Bars used for?
4. How can colors help identify important values in a dataset?

**Expected Learning:** Conditional formatting, highlighting values, Data Bars, color scales, and visual data analysis.

---

## Task 9: Create a Basic Chart in Excel

### Scenario

A university wants to compare students' average marks in different subjects visually.

### Instructions

1. Create a worksheet named `Subject_Analysis`.
2. Enter the following data:

| Subject | Average Marks |
|---|---:|
| English | 78 |
| Mathematics | 82 |
| Computer | 91 |
| Physics | 85 |
| Chemistry | 74 |

### Requirements

1. Select the complete dataset.
2. Insert a Column Chart.
3. Give the chart the title `Subject-Wise Average Marks`.
4. Add appropriate axis titles:
   - X-axis: Subjects
   - Y-axis: Average Marks
5. Display data labels.
6. Change the chart style.
7. Create a second chart using a Pie Chart.
8. Compare both charts and identify which one is more suitable for comparing subject marks.
9. Resize and position the charts so they are easy to read.

### Practice Questions

1. What is a chart?
2. Why are charts useful?
3. What is the difference between a Column Chart and a Pie Chart?
4. Which chart would you choose to compare values across subjects, and why?
5. What is the purpose of chart titles and axis titles?

**Expected Learning:** Chart creation, data selection, chart formatting, and basic data visualization.

---

## Task 10: Create a Complete Monthly Expense Sheet

### Scenario

You are managing your monthly personal expenses and want to calculate how much money you spend and save.

### Instructions

1. Create a worksheet named `Monthly_Budget`.
2. Enter the following information:

| Expense Category | Budget (Rs) | Actual Expense (Rs) |
|---|---:|---:|
| Food | 15000 | 14000 |
| Transport | 8000 | 9500 |
| Internet | 3000 | 3000 |
| Electricity | 6000 | 5500 |
| Education | 10000 | 9000 |
| Shopping | 7000 | 8500 |
| Entertainment | 5000 | 4000 |
| Medical | 4000 | 3500 |

### Requirements

1. Add a column named `Difference`.
2. Calculate the difference between budget and actual expenses:

   ```excel
   =B2-C2
   ```

   A positive result means some budget remains; a negative result means the expense exceeded the budget.

3. Add a column named `Status`.
4. Use the `IF` function to identify whether an expense is within or above the budget:

   ```excel
   =IF(C2>B2,"Over Budget","Within Budget")
   ```

5. Copy both formulas to all rows.
6. Calculate the total budget using `SUM`:

   ```excel
   =SUM(B2:B9)
   ```

7. Calculate total actual expenses:

   ```excel
   =SUM(C2:C9)
   ```

8. Calculate the remaining overall budget by subtracting total actual expenses from total budget.
9. Identify the highest actual expense using `MAX`:

   ```excel
   =MAX(C2:C9)
   ```

10. Identify the lowest actual expense using `MIN`:

    ```excel
    =MIN(C2:C9)
    ```

11. Apply conditional formatting to highlight expenses exceeding the budget.
12. Create a Pie Chart showing actual expenses by category.
13. Format the complete worksheet professionally.
14. Add a clearly labelled summary area showing total budget, total actual expenses, remaining budget, highest expense, and lowest expense.

### Practice Questions

1. Why is a budget useful?
2. What does a negative value in the Difference column indicate?
3. How does the IF function help identify overspending?
4. Which expense category has the highest actual expense?
5. Is the total actual expense greater than or less than the total budget?
6. Which chart is suitable for showing the distribution of expenses?

**Expected Learning:** Combining formulas, functions, logical operations, formatting, conditional formatting, and charts in a practical spreadsheet.

---

# Final Submission Requirements

Students must complete all ten tasks and submit their Excel workbook.

## Submission Guidelines

1. Create a separate worksheet for each task.
2. Use the following worksheet names:

   - `Student_Information`
   - `Employee_Salary`
   - `Stationery_Shop`
   - `Student_Results`
   - `Sales_Tax`
   - `Student_Records`
   - `Subject_Analysis`
   - `Monthly_Budget`

   **Note:** Tasks 4 and 5 use the same `Student_Results` worksheet. This gives eight worksheets in total for the ten tasks.

3. Ensure that all formulas are working correctly.
4. Apply professional formatting to all worksheets.
5. Check that calculated results update when input values are changed.
6. Save the final workbook as:

   `StudentName_RollNumber_Excel_Practice.xlsx`

7. Submit the completed Excel file to the instructor through the specified submission method.

---

# Assessment Rubric

The instructor may evaluate the completed lab using the following 20-mark rubric:

| Assessment Criteria | Marks |
|---|---:|
| Data entry and worksheet management | 2 |
| Formatting and presentation | 2 |
| Mathematical formulas and functions | 4 |
| IF function and cell references | 3 |
| Sorting and filtering | 2 |
| Conditional formatting | 2 |
| Chart creation | 2 |
| Monthly budget task | 2 |
| Overall accuracy and completeness | 1 |
| **Total** | **20** |

---



---

**End of Lab**
