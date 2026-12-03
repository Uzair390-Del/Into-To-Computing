# 📈 Week 5: Spreadsheet Tools – Data Analysis & Charts (MS Excel / Google Sheets)

In Week 4 you learned how to **enter, format, calculate, validate, filter and sort** data. This lab takes you to the next level: turning raw numbers into **visual stories (charts)**, **instant business summaries (pivot tables)** and **money calculations (budgets, loans, savings)**. These are the exact skills used by analysts, accountants, shop owners and managers to make real decisions.

> 🎯 **CLO-3:** Use productivity software tools (spreadsheets) to organize, analyze, and present data for practical business problems.

---

## 📌 Lab Overview

| Item                 | Details                                                                              |
| -------------------- | ------------------------------------------------------------------------------------ |
| **Course**           | Introduction to Computing                                                            |
| **Topic**            | Spreadsheet Tools: Data Analysis & Charts                                            |
| **Tools**            | MS Excel (2016 or later / Microsoft 365) **or** Google Sheets                        |
| **Prerequisite**     | Week 4 lab (formulas, absolute references, SUMIF/COUNTIF, formatting, filtering)     |
| **Estimated time**   | ~6 hours (split into 2–3 lab sessions)                                               |
| **Difficulty**       | Intermediate                                                                         |
| **Files you create** | `Lab5_Sales_Analysis` and `Lab5_Budget_Finance` (spreadsheet files)                  |

### 🎓 Learning Objectives

By the end of this lab, you will be able to:

1. Choose the **right chart type** for a given business question.
2. Create and format **column, bar, pie, line and combo** charts.
3. Build **pivot tables** to summarize large datasets in seconds.
4. Use **filters, slicers, grouping, "show values as"** and **calculated fields** in pivot tables.
5. Interpret pivot results to make **business decisions** (where to invest, whom to reward, what to stock).
6. Design a **monthly budgeting sheet** (income, expenses, variance, savings rate) using formulas.
7. Apply **financial functions** (`PMT`, `FV`) and formulas for interest, ROI and break-even.
8. Combine everything into a one-page **management dashboard**.

### 🧠 Quick Recap from Week 4 (you will need these)

| Concept                       | Example                                | Used in this lab for…                        |
| ----------------------------- | -------------------------------------- | -------------------------------------------- |
| Formula starts with `=`       | `=G2*H2`                               | Calculating revenue per order                |
| Absolute reference            | `$B$6`                                 | Dividing every expense by the same income    |
| `SUM`, `AVERAGE`, `MAX`, `MIN`| `=SUM(C10:C19)`                        | Budget totals                                |
| `SUMIF` / `COUNTIF`           | `=SUMIF(E:E,"Mobiles",I:I)`            | Building chart tables from raw data          |
| `IF`                          | `=IF(D10>C10,"Over Budget","OK")`      | Budget status                                |
| Conditional formatting        | Red if less than 0                     | Highlighting deficits                        |
| Currency / percent formats    | `Rs 85,000`, `24.7%`                   | Professional-looking reports                 |

### 🗺️ Lab Roadmap

| Part  | Section                                              | Approx. Time |
| ----- | ---------------------------------------------------- | ------------ |
| **0** | 33. Lab Setup & Sales Dataset                        | 20 min       |
| **A** | 34. Introduction to Charts                           | 15 min       |
| **A** | 35. Column & Bar Charts                              | 35 min       |
| **A** | 36. Pie Charts                                       | 20 min       |
| **A** | 37. Line Charts                                      | 20 min       |
| **A** | 38. Combo Charts                                     | 25 min       |
| **A** | 39. Chart Formatting & Best Practices                | 15 min       |
| **B** | 40. Introduction to Pivot Tables                     | 15 min       |
| **B** | 41. Building Pivot Tables Step by Step               | 45 min       |
| **B** | 42. Filters, Slicers, Calculated Fields, Pivot Charts| 30 min       |
| **B** | 43. Pivot Tables for Business Decision Making        | 25 min       |
| **C** | 44. Budgeting Concepts                               | 10 min       |
| **C** | 45. Build a Monthly Budget Sheet                     | 40 min       |
| **C** | 46. Financial Calculations (PMT, FV, Interest, ROI)  | 40 min       |
| —     | 47. Common Errors & Troubleshooting                  | 10 min       |
| —     | 48. 📝 Task List (Graded)                            | 60 min       |
| —     | 49. Quiz, Rubric & Submission                        | 15 min       |
| —     | 50. Week 5 Recap & Cheat Sheet                       | 10 min       |

> 📌 **How to use this lab:** Read the short explanation, then do the **✋ Hands-On Activity**, then compare with the **✅ Expected Result**. Do not skip the checkpoints, because later activities build on earlier ones. The graded **Task List** is in Section 48.

---

# 0️⃣ PART 0: LAB SETUP

---

## 33. Lab Setup & Sales Dataset

You will analyze the sales of **TechMart**, an electronics shop with four regional branches (North, South, East, West) and five salespersons. All charts and pivot tables in Parts A and B come from this one dataset, so build it carefully.

### ✋ Hands-On Activity 33.1: Create the Sales Sheet

1. Open Excel / Google Sheets and create a new workbook. Save it as **Lab5_Sales_Analysis**.
2. Rename `Sheet1` to **Sales**.
3. Type the headers in **A1:K1** and the data in **A2:H25** exactly as shown below (24 orders, January–June 2026).

| Order ID | Date       | Region | Salesperson | Category    | Product        | Qty | Unit Price |
| -------- | ---------- | ------ | ----------- | ----------- | -------------- | --- | ---------- |
| S001     | 2026-01-05 | North  | Ali         | Laptops     | Laptop Pro 14  | 2   | 150000     |
| S002     | 2026-01-12 | South  | Sara        | Mobiles     | Phone X        | 5   | 80000      |
| S003     | 2026-01-20 | East   | Usman       | Accessories | Wireless Mouse | 20  | 2500       |
| S004     | 2026-01-28 | West   | Ayesha      | Tablets     | Tab Lite       | 4   | 45000      |
| S005     | 2026-02-03 | North  | Ali         | Mobiles     | Phone X        | 6   | 80000      |
| S006     | 2026-02-10 | South  | Sara        | Laptops     | Laptop Pro 14  | 1   | 150000     |
| S007     | 2026-02-18 | East   | Usman       | Tablets     | Tab Lite       | 3   | 45000      |
| S008     | 2026-02-25 | West   | Ayesha      | Accessories | Keyboard       | 15  | 4000       |
| S009     | 2026-03-02 | North  | Hamza       | Laptops     | Laptop Air 13  | 3   | 120000     |
| S010     | 2026-03-09 | South  | Sara        | Mobiles     | Phone Y        | 7   | 60000      |
| S011     | 2026-03-16 | East   | Usman       | Accessories | Wireless Mouse | 30  | 2500       |
| S012     | 2026-03-24 | West   | Ayesha      | Laptops     | Laptop Pro 14  | 2   | 150000     |
| S013     | 2026-04-04 | North  | Ali         | Tablets     | Tab Lite       | 5   | 45000      |
| S014     | 2026-04-11 | South  | Hamza       | Accessories | Keyboard       | 25  | 4000       |
| S015     | 2026-04-19 | East   | Usman       | Mobiles     | Phone Y        | 8   | 60000      |
| S016     | 2026-04-27 | West   | Ayesha      | Mobiles     | Phone X        | 4   | 80000      |
| S017     | 2026-05-06 | North  | Hamza       | Laptops     | Laptop Air 13  | 4   | 120000     |
| S018     | 2026-05-13 | South  | Sara        | Tablets     | Tab Lite       | 6   | 45000      |
| S019     | 2026-05-21 | East   | Ali         | Accessories | Keyboard       | 18  | 4000       |
| S020     | 2026-05-29 | West   | Ayesha      | Laptops     | Laptop Air 13  | 2   | 120000     |
| S021     | 2026-06-03 | North  | Ali         | Mobiles     | Phone X        | 9   | 80000      |
| S022     | 2026-06-10 | South  | Sara        | Laptops     | Laptop Pro 14  | 3   | 150000     |
| S023     | 2026-06-17 | East   | Usman       | Tablets     | Tab Lite       | 4   | 45000      |
| S024     | 2026-06-25 | West   | Hamza       | Accessories | Wireless Mouse | 40  | 2500       |

4. Add **three calculated (helper) columns**, type the formula in row 2, then double-click the fill handle to copy it down to row 25:

| Cell | Header      | Formula (row 2)                | Purpose                                              |
| ---- | ----------- | ------------------------------ | ---------------------------------------------------- |
| I1   | **Revenue** | `=G2*H2`                       | Qty × Unit Price                                     |
| J1   | **Month**   | `=TEXT(B2,"mm-mmm")`           | Gives `01-Jan`, `02-Feb`... so months sort in order  |
| K1   | **Quarter** | `="Q"&ROUNDUP(MONTH(B2)/3,0)`  | Gives `Q1` (Jan–Mar) or `Q2` (Apr–Jun)               |

5. Format **Unit Price** and **Revenue** as currency (`Rs`, no decimals) and **Date** as `DD-MMM-YYYY`.
6. Format the header row (bold, white text, dark-blue fill) and **freeze the top row**.

> 💡 **Why helper columns?** Pivot tables work best when every value you want to group by (month, quarter) already exists as a column in the data.

> 🌟 **Excel tip:** Click inside the data and press **Ctrl + T** (*Insert → Table*) to convert it into an **Excel Table**. Tables auto-expand when you add rows, so your charts and pivots stay up to date. (Google Sheets: formatting as a table is optional.)

### 🔍 Data Quality Checklist (always do this before charting or pivoting)

| ✔ Check                                               | Why it matters                                                  |
| ----------------------------------------------------- | --------------------------------------------------------------- |
| One header row, no blank rows or columns in the data  | Pivot tables stop at blank rows/columns                         |
| Every column has a **unique, non-blank header**       | Pivot field names come from headers                             |
| Numbers are **numbers** (right-aligned), not text     | Text values cannot be summed                                    |
| Spelling is consistent (`North`, not `north `)        | `North` and `north ` become two different groups                |
| No subtotal or grand-total rows inside the data       | They would be double-counted                                    |

### ✅ Checkpoint 33

| Check                              | Expected value |
| ---------------------------------- | -------------- |
| Number of orders (rows)            | **24**         |
| `=SUM(I2:I25)` (total revenue)     | **6,547,000**  |
| `=SUM(G2:G25)` (total units sold)  | **226**        |
| Revenue of order S001              | **300,000**    |
| Month of order S010                | **03-Mar**     |
| Quarter of order S015              | **Q2**         |

If your total is different, find the typing mistake **before** continuing.

---

# 🅰️ PART A: CHARTS

---

## 34. Introduction to Charts

### Why Use Charts?

A table of 24 rows is hard to understand at a glance. A **chart** converts numbers into shapes (bars, lines, slices) so patterns, comparisons and problems become visible in seconds.

> 📖 **Rule of thumb:** *Tables are for looking up exact values. Charts are for seeing patterns.*

### Anatomy of a Chart

| Element              | Meaning                                                     | Example                    |
| -------------------- | ----------------------------------------------------------- | -------------------------- |
| **Chart title**      | What the chart is about                                     | "Revenue by Category"      |
| **Category axis (X)**| The groups being compared (labels)                          | Mobiles, Laptops, Tablets  |
| **Value axis (Y)**   | The numeric scale                                           | 0 to 3,000,000             |
| **Data series**      | One set of related values (one color/line)                  | "Revenue"                  |
| **Data point**       | A single value in a series                                  | Mobiles = 2,820,000        |
| **Legend**           | Explains which color means which series                     | Q1 ■  Q2 ■                 |
| **Data labels**      | Numbers printed on the chart                                | 2.8M                       |
| **Axis titles**      | Names + units of the axes                                   | "Revenue (Rs)"             |
| **Gridlines**        | Light guide lines behind the data                           | Horizontal lines           |

### 🧭 Which Chart Should I Use?

| Business question                                | Best chart                   | Avoid            |
| ------------------------------------------------ | ---------------------------- | ---------------- |
| Compare values across a few categories           | **Column** chart             | Pie              |
| Compare many categories / long names / rankings  | **Bar** chart (horizontal)   | Column (labels overlap) |
| Show **parts of a whole** (share, %)             | **Pie / Doughnut** (≤ 5 slices) | Pie with 10+ slices |
| Show change **over time** (trend)                | **Line** chart               | Pie              |
| Compare two groups side by side                  | **Clustered column**         | 3D charts        |
| Show totals **and** their composition            | **Stacked column**           | —                |
| Show two measures with **different units** (Rs and %) | **Combo** chart         | Two separate cluttered charts |

### How to Insert a Chart (any type)

| Step | MS Excel                                                           | Google Sheets                                              |
| ---- | ------------------------------------------------------------------ | ---------------------------------------------------------- |
| 1    | Select the data **including headers**                              | Select the data **including headers**                      |
| 2    | **Insert →** pick a chart group (Column, Line, Pie…) → choose a style | **Insert → Chart** (Sheets suggests one automatically)   |
| 3    | Format with **Chart Design** & **Format** tabs, or the **＋** (Chart Elements) button | Use the **Chart editor** side panel: **Setup** and **Customize** tabs |
| 4    | Move/resize by dragging; right-click → **Move Chart** for its own sheet | Drag to move; use the ⋮ menu for options             |

**Handy Excel shortcuts:** `Alt + F1` = instant chart on the same sheet · `F11` = instant chart on a new chart sheet.

### The 5-Step Chart Recipe (use it every time)

1. **Question:** What do I want the viewer to understand?
2. **Data:** Select a clean, small summary table (not the raw data).
3. **Type:** Choose the chart from the table above.
4. **Format:** Title, axis titles, labels, colors, sorting.
5. **Message:** Write one sentence stating what the chart shows ("Mobiles generate the most revenue").

### ✋ Hands-On Activity 34.1: Create the Chart Data Sheet

Charts should be built from **small summary tables**, not from 24 raw rows. Add a new sheet named **Chart_Data** and build the four tables below. They are placed side by side so cell addresses are easy to follow.

#### Table 1: Revenue by Category (cells A2:B7)

| Cell | Content                                                                    |
| ---- | -------------------------------------------------------------------------- |
| A2   | `Revenue by Category` (title)                                              |
| A3   | `Category`                                                                 |
| B3   | `Revenue`                                                                  |
| A4:A7| `Mobiles`, `Laptops`, `Tablets`, `Accessories`                             |
| B4   | `=SUMIF(Sales!$E$2:$E$25,A4,Sales!$I$2:$I$25)` → fill down to B7           |

#### Table 2: Revenue by Salesperson (cells D2:E8)

| Cell | Content                                                                    |
| ---- | -------------------------------------------------------------------------- |
| D2   | `Revenue by Salesperson` (title)                                           |
| D3 / E3 | `Salesperson` / `Revenue`                                               |
| D4:D8| `Ali`, `Sara`, `Ayesha`, `Hamza`, `Usman`                                  |
| E4   | `=SUMIF(Sales!$D$2:$D$25,D4,Sales!$I$2:$I$25)` → fill down to E8           |

#### Table 3: Q1 vs Q2 Revenue by Region (cells G2:I7)

| Cell | Content                                                                                                  |
| ---- | -------------------------------------------------------------------------------------------------------- |
| G2   | `Quarterly Revenue by Region` (title)                                                                    |
| G3 / H3 / I3 | `Region` / `Q1` / `Q2`                                                                            |
| G4:G7| `North`, `South`, `East`, `West`                                                                         |
| H4   | `=SUMIFS(Sales!$I$2:$I$25,Sales!$C$2:$C$25,$G4,Sales!$K$2:$K$25,H$3)` → fill **right to I4**, then **down to row 7** |

> 💡 Notice the **mixed references** (`$G4` locks the column, `H$3` locks the row). This is why one formula can be copied across *and* down. This is the Week 4 reference concept in action.

#### Table 4: Monthly Revenue, Cost & Profit (cells K2:O9)

| Cell | Content                                                                                   |
| ---- | ----------------------------------------------------------------------------------------- |
| K2   | `Monthly Performance` (title)                                                             |
| K3:O3| `Month`, `Revenue`, `Cost`, `Profit`, `Margin %`                                           |
| K4:K9| `Jan`, `Feb`, `Mar`, `Apr`, `May`, `Jun`                                                  |
| L4   | `=SUMIF(Sales!$J$2:$J$25,"*"&K4,Sales!$I$2:$I$25)` → fill down to L9                      |
| M4:M9| **Type these costs (Rs):** `700000`, `640000`, `860000`, `850000`, `800000`, `1060000`    |
| N4   | `=L4-M4` → fill down (Profit = Revenue − Cost)                                            |
| O4   | `=N4/L4` → fill down, then format as **Percentage (1 decimal)**                           |

> 💡 The `"*"&K4` is a **wildcard**: it matches `01-Jan` because the text ends with `Jan`. If your SUMIF returns 0, simply type the revenue values from the checkpoint below instead.

### ✅ Checkpoint 34 – Your tables should show:

| Category    | Revenue   |   | Salesperson | Revenue   |
| ----------- | --------- | - | ----------- | --------- |
| Mobiles     | 2,820,000 |   | Ali         | 1,797,000 |
| Laptops     | 2,280,000 |   | Sara        | 1,690,000 |
| Tablets     | 990,000   |   | Ayesha      | 1,100,000 |
| Accessories | 457,000   |   | Hamza       | 1,040,000 |
|             |           |   | Usman       | 920,000   |

| Region | Q1        | Q2        |   | Month | Revenue   | Cost      | Profit  | Margin % |
| ------ | --------- | --------- | - | ----- | --------- | --------- | ------- | -------- |
| North  | 1,140,000 | 1,425,000 |   | Jan   | 930,000   | 700,000   | 230,000 | 24.7%    |
| South  | 970,000   | 820,000   |   | Feb   | 825,000   | 640,000   | 185,000 | 22.4%    |
| East   | 260,000   | 732,000   |   | Mar   | 1,155,000 | 860,000   | 295,000 | 25.5%    |
| West   | 540,000   | 660,000   |   | Apr   | 1,125,000 | 850,000   | 275,000 | 24.4%    |
|        |           |           |   | May   | 1,062,000 | 800,000   | 262,000 | 24.7%    |
|        |           |           |   | Jun   | 1,450,000 | 1,060,000 | 390,000 | 26.9%    |

---

## 35. Column & Bar Charts

### What are they?

Both charts compare **values across categories** using the length of rectangles.

| Chart             | Direction  | Best for                                                    |
| ----------------- | ---------- | ----------------------------------------------------------- |
| **Column chart**  | Vertical   | Few categories (≤ 7), short labels, time periods            |
| **Bar chart**     | Horizontal | Many categories, **long names**, **rankings** (top 10)      |

### Sub-types

| Sub-type                  | What it shows                                     | Example                              |
| ------------------------- | ------------------------------------------------- | ------------------------------------ |
| **Clustered**             | Bars side by side for each category               | Q1 vs Q2 for each region             |
| **Stacked**               | Series piled on top of each other (total + parts) | Revenue per month split by category  |
| **100% Stacked**          | Each bar = 100%; shows proportions                | Category mix per region              |

> ⚠️ **Golden rule:** The value axis of a column/bar chart **must start at 0**. A truncated axis exaggerates small differences and misleads the viewer.

### ✋ Hands-On Activity 35.1: Column Chart – Revenue by Category

**Goal:** Show which product category earns the most.

1. On **Chart_Data**, select **A3:B7** (headers included).
2. *Excel:* **Insert → Column or Bar Chart → 2-D Clustered Column.**
   *Sheets:* **Insert → Chart → Chart type: Column chart.**
3. Add a chart title: **"Revenue by Product Category (Jan–Jun 2026)"**.
4. Add **axis titles**: Y = `Revenue (Rs)`, X = `Category`.
5. Add **data labels** (Excel: ＋ → Data Labels; Sheets: Customize → Series → Data labels).
6. Delete the legend (only one series, so it is unnecessary).
7. Make the values easier to read: *Excel:* right-click the Y-axis → **Format Axis → Display units: Millions** (or Thousands). *Sheets:* **Customize → Vertical axis → Number format**.

**✅ Expected Result:** Four columns; **Mobiles is the tallest (2.82 M)**, then Laptops (2.28 M), Tablets (0.99 M), Accessories (0.457 M, the smallest).

### ✋ Hands-On Activity 35.2: Bar Chart – Salesperson Ranking

**Goal:** Rank the sales team from best to worst.

1. Select **D3:E8**.
2. *Excel:* **Insert → Column or Bar Chart → 2-D Clustered Bar.**
   *Sheets:* **Chart type → Bar chart.**
3. Title: **"Sales Ranking by Salesperson"**; add data labels; remove the legend.
4. **Fix the order (important!):** Bar charts draw the *first* row at the **bottom**, so Ali would appear last.
   *Excel:* double-click the vertical (category) axis → tick **Categories in reverse order**.
   *Sheets:* **Customize → Vertical axis → Reverse axis order** (or sort the table descending, which you already did).
5. Make the top performer stand out: click Ali's bar → give it a **different color** (e.g., green) and keep the others gray/blue.

**✅ Expected Result:** Ali (1.797 M) is at the **top**, followed by Sara (1.69 M), Ayesha (1.10 M), Hamza (1.04 M) and Usman (0.92 M).

### ✋ Hands-On Activity 35.3: Clustered Column – Q1 vs Q2 by Region

**Goal:** Compare two periods for every region.

1. Select **G3:I7**.
2. Insert a **2-D Clustered Column** chart.
3. Title: **"Q1 vs Q2 Revenue by Region"**; add axis titles; keep the **legend** (two series now!).
4. Use two clearly different colors (e.g., light gray for Q1, dark blue for Q2).
5. If Excel groups the wrong way (Region as series instead of Q1/Q2): **Chart Design → Switch Row/Column**.

**✅ Expected Result:** For North, East and West the **Q2 bar is taller**. For **South the Q2 bar is shorter** (970,000 → 820,000), a decline worth investigating. East shows the largest jump (260,000 → 732,000).

### ✋ Hands-On Activity 35.4: Stacked Column (Intermediate)

1. Right-click your clustered column chart from 35.3 → **Change Chart Type → Stacked Column.**
2. Observe: each column now shows the region's **half-year total**, split into Q1 and Q2.
3. Switch to **100% Stacked Column** and observe how the chart now emphasizes the *share* of Q1 vs Q2 in each region.

> 🧠 **Think:** Which version (clustered or stacked) answers the question *"Which region grew the most?"* better? *(Answer: clustered, because bars are directly comparable side by side.)*

---

## 36. Pie Charts

### What is a Pie Chart?

A **pie chart** shows **parts of a whole**. The full circle = 100% and each slice = one category's share.

### When to use a pie, and when NOT to

| ✅ Use a pie when…                         | ❌ Do NOT use a pie when…                         |
| ------------------------------------------ | ------------------------------------------------- |
| You show the **share** of a single total   | Categories do not add up to a meaningful whole    |
| There are **2–5 slices**                   | There are more than 6 slices (unreadable)         |
| One slice clearly dominates                | Slices are almost equal (hard to compare)         |
| Values are all positive                    | There are negative values or zero                 |
| You only need to show **one point in time**| You need to show a **trend over time** (use line) |

**Variants:** *Pie of Pie / Bar of Pie* (breaks out small slices), *Doughnut* (ring with empty centre; good for a KPI in the middle).

### ✋ Hands-On Activity 36.1: Revenue Share by Category

1. Select **A3:B7** (the same data as the column chart).
2. *Excel:* **Insert → Pie or Doughnut Chart → 2-D Pie.** *Sheets:* **Chart type → Pie chart.**
3. Title: **"Share of Total Revenue by Category"**.
4. Show **percentages** instead of values:
   *Excel:* ＋ → Data Labels → right-click a label → **Format Data Labels** → tick **Percentage**, untick **Value**.
   *Sheets:* **Customize → Pie chart → Slice label: Percentage.**
5. Place the legend on the right or label slices directly with **Category Name + Percentage**.
6. *(Optional)* Drag the biggest slice slightly outward (**explosion**) to emphasize it.

**✅ Expected Result (percentages must add up to 100%):**

| Category    | Share  |
| ----------- | ------ |
| Mobiles     | 43.1%  |
| Laptops     | 34.8%  |
| Tablets     | 15.1%  |
| Accessories | 7.0%   |

> 🧠 **Insight:** Mobiles + Laptops together make up **about 78%** of revenue. Accessories are only 7% of revenue, even though they are the **most-sold items by units** (148 of 226). You will see this again in Section 43.

---

## 37. Line Charts

### What is a Line Chart?

A **line chart** connects data points with a line to show **change over time**: days, months, quarters or years. It is the best way to reveal **trends, seasonality, growth and decline**.

| Feature          | Guideline                                                                 |
| ---------------- | ------------------------------------------------------------------------- |
| X-axis           | Time (in correct chronological order)                                     |
| Multiple lines   | 2–4 lines maximum; use different colors and a legend                      |
| Markers          | Add markers (dots) when there are few points (e.g., 6 months)             |
| Y-axis           | Does **not** have to start at 0 for line charts, but be honest about the scale |

### ✋ Hands-On Activity 37.1: Monthly Revenue vs Cost Trend

1. On **Chart_Data**, select **K3:M9** (Month, Revenue, Cost, headers included).
2. *Excel:* **Insert → Line or Area Chart → Line with Markers.** *Sheets:* **Chart type → Line chart.**
3. Title: **"Monthly Revenue vs Cost (Jan–Jun 2026)"**; axis titles: X = `Month`, Y = `Amount (Rs)`.
4. Keep the legend (two lines). Make **Revenue** a thick blue line and **Cost** a thinner orange line.
5. Add **data labels only to the last point** of each line (click the point → add label) to avoid clutter.
6. *(Optional)* Add a **trendline**: *Excel:* click the Revenue line → ＋ → **Trendline → Linear.** *Sheets:* **Customize → Series → Trendline.**

**✅ Expected Result:**

- Revenue dips in **February (825,000)**, recovers in March, and reaches its **peak in June (1,450,000)**.
- The **gap between the lines** is the profit; it is smallest in Feb (185,000) and largest in June (390,000).
- The overall trend is **upward**.

### ✋ Hands-On Activity 37.2: Profit Line Chart

1. Select **K3:K9** and then, holding **Ctrl**, select **N3:N9** (Month + Profit).
2. Insert a **Line with Markers** chart titled **"Monthly Profit"**.
3. Which month is the lowest? *(Answer: February, Rs 185,000.)* Which is the highest? *(June, Rs 390,000.)*

---

## 38. Combo Charts

### What is a Combo Chart?

A **combo chart** combines **two chart types in one** (usually **columns + a line**). It is used when two measures have **different units or very different scales**, for example **Revenue in Rupees** and **Profit Margin in %**.

Without a combo chart, a margin of 0.25 would be invisible next to revenue of 1,000,000.

### The Secret: The Secondary Axis

| Axis               | Position | Used for                    |
| ------------------ | -------- | --------------------------- |
| **Primary axis**   | Left     | Columns, Revenue (Rs)       |
| **Secondary axis** | Right    | Line, Margin (%)            |

### ✋ Hands-On Activity 38.1: Revenue (Columns) + Profit Margin % (Line)

**Method for Excel**

1. Select **K3:L9**, then hold **Ctrl** and select **O3:O9** (Month, Revenue and Margin %).
2. **Insert → Combo Chart → Create Custom Combo Chart.**
3. Set **Revenue** → *Clustered Column*; set **Margin %** → *Line with Markers* and tick **Secondary Axis**.
4. Click **OK**.

*(Alternative: build a column chart of Revenue + Margin, right-click the Margin series → **Change Series Chart Type** → choose Line, tick Secondary Axis.)*

**Method for Google Sheets**

1. Select the same ranges (use **Ctrl/Cmd** to select multiple ranges) → **Insert → Chart.**
2. In **Chart editor → Setup → Chart type**, choose **Combo chart.**
3. **Customize → Series →** select **Margin %** → change *Format* to **Line** and *Axis* to **Right axis.**

**Formatting steps (both tools)**

1. Title: **"Monthly Revenue and Profit Margin"**.
2. Left axis title: `Revenue (Rs)`. Right axis title: `Profit Margin (%)`.
3. Set the right axis number format to **Percentage**.
4. Color the columns blue and the margin line orange. Show data labels for the margin line only.

**✅ Expected Result:** Six blue columns (June tallest) with an orange line that moves between **22.4% (Feb, lowest)** and **26.9% (Jun, highest)**.

> 🧠 **Insight:** June has both the **highest revenue and the best margin**, so growth in June was *profitable* growth. February is weak on both measures.

### More Real-Life Combo Chart Ideas

| Columns (left axis)    | Line (right axis)             |
| ---------------------- | ----------------------------- |
| Monthly sales (Rs)     | Number of customers           |
| Rainfall (mm)          | Temperature (°C)              |
| Budget (Rs)            | Percentage of budget used (%) |
| Units sold             | Average selling price (Rs)    |

---

## 39. Chart Formatting & Best Practices

### Chart Formatting Toolbox

| Task                           | Excel                                                | Google Sheets                              |
| ------------------------------ | ---------------------------------------------------- | ------------------------------------------ |
| Change chart style/colors      | **Chart Design → Change Colors / Styles**            | **Customize → Chart style**                |
| Add/remove elements            | **＋ Chart Elements** button                         | **Customize** tab sections                 |
| Change data range              | **Chart Design → Select Data**                       | **Setup → Data range**                     |
| Swap rows/columns              | **Chart Design → Switch Row/Column**                 | **Setup → Switch rows/columns**            |
| Change chart type              | **Chart Design → Change Chart Type**                 | **Setup → Chart type**                     |
| Axis scale (min, max, units)   | Double-click axis → **Format Axis**                  | **Customize → Axis → Min / Max**           |
| Move to its own sheet          | Right-click → **Move Chart**                         | ⋮ menu → **Copy chart** / publish          |

### ✅ Do / ❌ Don't: The Chart Checklist

| ✅ Do                                                    | ❌ Don't                                              |
| -------------------------------------------------------- | ----------------------------------------------------- |
| Write a **clear, specific title** (what, where, when)    | Leave the default title "Chart Title"                 |
| Label axes with **units** (Rs, %, units)                 | Show numbers with no units                            |
| **Sort** bars (largest → smallest) unless order is natural (months) | Leave categories in random order            |
| Use **one highlight color** and neutral colors for the rest | Use rainbow colors for no reason                   |
| Keep the chart **simple**: remove clutter, unneeded gridlines | Use 3-D effects, shadows and heavy backgrounds    |
| Start column/bar axes at **0**                           | Truncate the axis to exaggerate differences           |
| Use a **legend only when there is more than one series** | Keep a legend for a single series                     |
| Make text readable (≥ 10 pt)                             | Use tiny, overlapping labels                          |

### 🧪 Activity 39.1: Spot the Mistakes

Look at each description and say what is wrong and how to fix it.

| # | Description of the chart                                                      | What's wrong?                          | Fix                                    |
| - | ----------------------------------------------------------------------------- | -------------------------------------- | -------------------------------------- |
| 1 | A pie chart with 12 monthly slices                                            | Too many slices; months = time series  | Use a **line** or **column** chart     |
| 2 | A column chart whose Y-axis starts at 800,000                                 | Truncated axis exaggerates differences | Start the axis at **0**                |
| 3 | A bar chart with 10 salespeople in random order                               | Hard to rank                           | **Sort** descending                    |
| 4 | A chart titled "Chart Title" with no axis labels                              | No context                             | Add title, axis titles, units          |
| 5 | A 3-D pie with an exploded slice and shadows                                  | Distorts the size of slices            | Use a flat 2-D chart                   |
| 6 | Revenue (Rs) and Margin (%) plotted on the **same** axis                      | Margin line looks flat at zero         | Use a **combo** chart with secondary axis |

---

# 🅱️ PART B: PIVOT TABLES

---

## 40. Introduction to Pivot Tables

### What is a Pivot Table?

A **pivot table** is an interactive summary tool that **groups, counts, sums and averages** large datasets **without writing formulas**. With drag-and-drop you can answer questions like *"What are total sales by region and category?"* in seconds, and re-arrange the answer just as quickly.

> 💬 **Think of it like this:** SUMIF answers *one* question per formula. A pivot table answers *hundreds* of questions from the same data by simply re-arranging fields.

### Pivot Table vs Formulas

| Feature                   | SUMIF / COUNTIF formulas             | Pivot Table                                  |
| ------------------------- | ------------------------------------ | -------------------------------------------- |
| Speed to build            | Slow, one formula per cell           | **Fast**, drag and drop                      |
| Changing the layout       | Rewrite formulas                     | **Drag fields** to a new position            |
| Totals & subtotals        | Manual                               | **Automatic**                                |
| Updates when data changes | Automatic                            | **Manual:** click **Refresh**                |
| Best for                  | Fixed reports with set formulas      | **Exploring** data and ad-hoc analysis       |

### The Four Areas of a Pivot Table

| Area                | Purpose                                              | In our example                |
| ------------------- | ---------------------------------------------------- | ----------------------------- |
| **Rows**            | Categories listed **down** the left side             | Region                        |
| **Columns**         | Categories listed **across** the top                 | Quarter                       |
| **Values**          | The numbers to calculate (Sum, Count, Average…)      | Sum of Revenue                |
| **Filters**         | Limits the whole pivot to certain items              | Category = Mobiles            |

```
              Columns (Quarter)  →
            ┌───────────┬─────────┬─────────┬─────────────┐
 Rows       │           │   Q1    │   Q2    │ Grand Total │
 (Region)   ├───────────┼─────────┼─────────┼─────────────┤
    ↓       │ North     │  Sum of Revenue values appear   │
            │ South     │  here (the VALUES area)         │
            │ East      │                                 │
            │ West      │                                 │
            └───────────┴─────────┴─────────┴─────────────┘
 Filters (top): Category = All
```

### Pivot Table Rules (very important)

1. Source data must be a **clean table** (see the checklist in Section 33).
2. **Numbers go in Values; text categories go in Rows/Columns/Filters.**
3. Pivot tables **do not update automatically**: after changing the data, click **Refresh** (Excel: *PivotTable Analyze → Refresh* or right-click → *Refresh*; Sheets refreshes itself).
4. **Never type inside** the pivot's result area; change the layout via the field panel.

### Terms to Know

| Term               | Meaning                                                             |
| ------------------ | ------------------------------------------------------------------- |
| **Field**          | A column from your source data (e.g., Region)                       |
| **Item**           | A unique value within a field (e.g., "North")                       |
| **Aggregation**    | The calculation: Sum, Count, Average, Max, Min                      |
| **Grand Total**    | Total of all rows/columns                                           |
| **Slicer**         | Clickable buttons that filter the pivot                             |
| **Refresh**        | Re-read the source data to update the pivot                         |
| **Drill down**     | Double-click a number to see the source rows behind it              |

---

## 41. Building Pivot Tables Step by Step

### 41.1 Creating the First Pivot Table

**MS Excel**

1. Click **any cell** inside the Sales data (e.g., `C5`).
2. **Insert → PivotTable** (shortcut `Alt, N, V`). Check that the range is `Sales!A1:K25` (or the table name).
3. Choose **New Worksheet** → **OK**.
4. The **PivotTable Fields** panel appears on the right. Drag fields into the four areas below.
5. Rename the new sheet **Pivot_Analysis**.

**Google Sheets**

1. Select the data (**Ctrl+A** inside the data).
2. **Insert → Pivot table → New sheet → Create.**
3. In the editor on the right, click **Add** next to *Rows, Columns, Values, Filters*.
4. Rename the new sheet **Pivot_Analysis**.

### ✋ Pivot 1: Total Revenue by Region

| Area       | Field        |
| ---------- | ------------ |
| **Rows**   | Region       |
| **Values** | Revenue (Sum)|

Format the Revenue values as **currency without decimals** (Excel: right-click a value → *Number Format*; Sheets: *Format → Number*). Sort from largest to smallest (Excel: right-click → *Sort → Largest to Smallest*; Sheets: sort order in the editor).

**✅ Expected Result:**

| Region      | Sum of Revenue |
| ----------- | -------------- |
| North       | 2,565,000      |
| South       | 1,790,000      |
| West        | 1,200,000      |
| East        | 992,000        |
| **Grand Total** | **6,547,000** |

> ✅ **Verify:** The grand total must equal `=SUM(Sales!I2:I25)` = **6,547,000**. A pivot total that does not match the source means something is wrong with the data or the range.

### ✋ Pivot 2: Region × Category Matrix

Click the pivot and rearrange (or create a new pivot on a new sheet):

| Area       | Field         |
| ---------- | ------------- |
| **Rows**   | Region        |
| **Columns**| Category      |
| **Values** | Revenue (Sum) |

**✅ Expected Result:**

| Region          | Accessories | Laptops   | Mobiles   | Tablets | **Grand Total** |
| --------------- | ----------- | --------- | --------- | ------- | --------------- |
| East            | 197,000     |           | 480,000   | 315,000 | **992,000**     |
| North           |             | 1,140,000 | 1,200,000 | 225,000 | **2,565,000**   |
| South           | 100,000     | 600,000   | 820,000   | 270,000 | **1,790,000**   |
| West            | 160,000     | 540,000   | 320,000   | 180,000 | **1,200,000**   |
| **Grand Total** | **457,000** | **2,280,000** | **2,820,000** | **990,000** | **6,547,000** |

> 💡 **Blank cells** mean *no sales happened* in that combination (e.g., no Laptops sold in the East; no Accessories sold in the North). Right-click → *PivotTable Options → For empty cells show: 0* to display zeros instead.

### ✋ Pivot 3: Salesperson Performance (Count, Sum, Average)

A pivot table can calculate **different things from the same field**.

1. Create a pivot with **Rows = Salesperson**.
2. Drag **Revenue** to Values **three times**.
3. Change each calculation:
   *Excel:* click the field in the Values area → **Value Field Settings → Summarize values by** → *Count*, *Sum*, *Average*. Rename them `Orders`, `Total Revenue`, `Avg Order Value`.
   *Sheets:* in the Values editor, change **Summarize by** to *COUNTA*, *SUM*, *AVERAGE*.

**✅ Expected Result:**

| Salesperson | Orders | Total Revenue | Avg Order Value |
| ----------- | ------ | ------------- | --------------- |
| Ali         | 5      | 1,797,000     | 359,400         |
| Ayesha      | 5      | 1,100,000     | 220,000         |
| Hamza       | 4      | 1,040,000     | 260,000         |
| Sara        | 5      | 1,690,000     | 338,000         |
| Usman       | 5      | 920,000       | 184,000         |
| **Grand Total** | **24** | **6,547,000** | **272,792** |

### ✋ Pivot 4: Monthly Trend

| Area       | Field         |
| ---------- | ------------- |
| **Rows**   | Month         |
| **Values** | Revenue (Sum) |

Because our `Month` helper column is `01-Jan`, `02-Feb`… the months appear in the correct order automatically.

**✅ Expected Result:**

| Month  | Revenue   |
| ------ | --------- |
| 01-Jan | 930,000   |
| 02-Feb | 825,000   |
| 03-Mar | 1,155,000 |
| 04-Apr | 1,125,000 |
| 05-May | 1,062,000 |
| 06-Jun | 1,450,000 |

### ✋ Pivot 5: Units Sold per Product (Count vs Sum)

1. **Rows = Product**, **Values = Qty (Sum)**. Sort largest to smallest.

**✅ Expected Result:**

| Product        | Units Sold |
| -------------- | ---------- |
| Wireless Mouse | 90         |
| Keyboard       | 58         |
| Phone X        | 24         |
| Tab Lite       | 22         |
| Phone Y        | 15         |
| Laptop Air 13  | 9          |
| Laptop Pro 14  | 8          |
| **Grand Total**| **226**    |

> ⚠️ **Common mistake:** Dragging `Qty` or `Revenue` into Values and getting **"Count of Revenue"** instead of **"Sum of Revenue"**. This happens when the column has blank cells or text. Fix: Value Field Settings → *Sum*, and clean your data.

---

## 42. Filters, Slicers, Calculated Fields & Pivot Charts

### 42.1 Filtering a Pivot Table

| Technique                 | How (Excel)                                                   | How (Sheets)                          |
| ------------------------- | ------------------------------------------------------------- | ------------------------------------- |
| **Report filter**         | Drag a field (e.g., Category) into **Filters**                | Add → **Filters** → choose field      |
| **Row/column label filter** | Click the ▼ next to *Row Labels* → tick/untick items        | Click the **Showing all items** dropdown |
| **Value filter**          | ▼ → *Value Filters → Top 10…*                                 | Filter by condition on the value      |

### ✋ Pivot 6: Mobiles Only, by Region

1. Start from the **Region (Rows) / Revenue (Values)** pivot.
2. Drag **Category** to **Filters** and select **Mobiles**.

**✅ Expected Result:**

| Region | Mobiles Revenue |
| ------ | --------------- |
| North  | 1,200,000       |
| South  | 820,000         |
| East   | 480,000         |
| West   | 320,000         |
| **Total** | **2,820,000** |

### 42.2 Slicers: Click-to-Filter Buttons

Slicers are **visual filter buttons**, perfect for dashboards.

- *Excel:* click the pivot → **PivotTable Analyze → Insert Slicer** → tick **Category** → OK. Click buttons to filter; hold **Ctrl** to select several; use the ✖ icon to clear.
- *Google Sheets:* **Data → Add a slicer** → choose the column → use the slicer's filter menu.

### ✋ Pivot 7: Q1 vs Q2 with a Slicer

| Area       | Field         |
| ---------- | ------------- |
| **Rows**   | Region        |
| **Columns**| Quarter       |
| **Values** | Revenue (Sum) |

Add a **Category slicer**.

**✅ Expected Result (no slicer filter applied):**

| Region          | Q1        | Q2        | Grand Total |
| --------------- | --------- | --------- | ----------- |
| East            | 260,000   | 732,000   | 992,000     |
| North           | 1,140,000 | 1,425,000 | 2,565,000   |
| South           | 970,000   | 820,000   | 1,790,000   |
| West            | 540,000   | 660,000   | 1,200,000   |
| **Grand Total** | **2,910,000** | **3,637,000** | **6,547,000** |

Click **Laptops** on the slicer. The numbers change to show only laptop sales; click **Clear Filter** to reset.

### 42.3 Show Values As (% of Total)

Raw numbers are good, but **percentages** make comparison easier.

1. Build **Rows = Category, Values = Revenue (Sum)**.
2. Drag **Revenue** to Values a second time.
3. *Excel:* click the second field → **Value Field Settings → Show Values As → % of Grand Total.**
   *Sheets:* in the second Revenue value, **Show as → % of grand total.**
4. Rename the columns `Revenue` and `% of Total`.

**✅ Expected Result:**

| Category    | Revenue   | % of Total |
| ----------- | --------- | ---------- |
| Mobiles     | 2,820,000 | 43.07%     |
| Laptops     | 2,280,000 | 34.83%     |
| Tablets     | 990,000   | 15.12%     |
| Accessories | 457,000   | 6.98%      |

*Other useful "Show Values As" options:* **% of Row Total**, **% of Column Total**, **Running Total**, **Difference From** (e.g., compare each month with the previous one).

### 42.4 Calculated Field: Average Selling Price per Unit

A **calculated field** adds your own formula to the pivot table, using other fields.

- *Excel:* click the pivot → **PivotTable Analyze → Fields, Items & Sets → Calculated Field…** → Name: `Avg Price per Unit`, Formula: `=Revenue/Qty` → **Add → OK.**
- *Google Sheets:* in the pivot editor, **Values → Add → Calculated field** → formula `=SUM(Revenue)/SUM(Qty)`.

Use **Rows = Category** and show only the new field.

**✅ Expected Result:**

| Category    | Avg Price per Unit |
| ----------- | ------------------ |
| Laptops     | 134,118            |
| Mobiles     | 72,308             |
| Tablets     | 45,000             |
| Accessories | 3,088              |

> 💡 **Why not just average the Unit Price column?** Because a plain average ignores *how many* units were sold at each price. `Revenue ÷ Qty` gives the **true weighted average**.

### 42.5 Grouping and Drill-Down

- **Drill down:** Double-click any value in a pivot (e.g., North's 2,565,000). A new sheet opens listing the **6 source orders** behind that number.
- **Grouping dates (Excel):** If you add the real `Date` field to Rows, right-click a date → **Group → Months / Quarters / Years.** (This is why we added the helper columns, which work in both tools.)

### 42.6 Pivot Charts

A **PivotChart** is a chart linked to a pivot table; when you filter or rearrange the pivot, the chart updates.

- *Excel:* click the pivot → **PivotTable Analyze → PivotChart** → choose a type (e.g., Clustered Column).
- *Google Sheets:* select the pivot table → **Insert → Chart** (it uses the pivot's output).

### ✋ Activity 42.1: Region Pivot Chart

1. Use the **Region × Quarter** pivot (Pivot 7).
2. Insert a **Clustered Column PivotChart**.
3. Title it **"Quarterly Revenue by Region"**.
4. Click a slicer button (e.g., **Mobiles**) and watch the chart change.

> ⚠️ **Do not** copy the pivot numbers and make a normal chart if you want the chart to update; use a PivotChart (Excel) or chart the pivot directly (Sheets).

---

## 43. Pivot Tables for Business Decision Making

A pivot table is only useful if it leads to a **decision**. In business, the process is:

```
 Business question  →  Pivot table  →  Insight  →  Decision / Action
```

### 43.1 Pivot Questions Managers Ask

| Business question                                      | Pivot setup                               |
| ------------------------------------------------------ | ----------------------------------------- |
| Which branch earns the most?                           | Rows = Region, Values = Sum of Revenue    |
| Who are our best (and weakest) salespeople?            | Rows = Salesperson, Values = Sum / Count  |
| Which products should we stock more of?                | Rows = Product, Values = Qty and Revenue  |
| Is business growing? Which months are busiest?         | Rows = Month, Values = Sum of Revenue     |
| Which region is growing or shrinking?                  | Rows = Region, Columns = Quarter          |
| What is our product mix in each branch?                | Rows = Region, Columns = Category         |

### ✋ Activity 43.1: Read the Data and Make Decisions

Using the pivot tables you built, answer each business question. Compare your answers with the key.

| # | Business question                                                       | Which pivot? |
| - | ----------------------------------------------------------------------- | ------------ |
| 1 | Which region should get the **biggest marketing budget**?               | Pivot 1, 7   |
| 2 | Which category is the **backbone** of the business?                     | Pivot 2, 42.3|
| 3 | Which product sells the most **units**? Does it also earn the most **revenue**? | Pivot 5, Pivot 2 |
| 4 | In which month should the shop **stock extra inventory**?               | Pivot 4      |
| 5 | Which salesperson should receive the **"Top Performer" award**? Who needs **training**? | Pivot 3 |
| 6 | Which region needs **urgent attention**?                                | Pivot 7      |

<details>
<summary>✅ Click to reveal the analysis</summary>

1. **North** earns **2,565,000 (39.2%)** of total revenue, the best region. But **East** grew from 260,000 in Q1 to 732,000 in Q2 (**+181.5%**), so it has the strongest *momentum* and may deserve growth investment too. A good manager would invest in **North to defend** the lead and in **East to grow**.
2. **Mobiles** (2,820,000 = **43.1%**) and **Laptops** (2,280,000 = **34.8%**) together bring in about **78%** of revenue.
3. **Wireless Mouse** sells the most units (**90**), but its revenue is only **225,000**. **Phone X** sells 24 units yet earns the highest revenue (**1,920,000**). *High volume ≠ high revenue.* Accessories are useful for customer traffic, but the profit engine is phones and laptops.
4. **June** (1,450,000) is the busiest month; **February** (825,000) is the slowest. Stock up *before* the late-spring/early-summer peak; run promotions in February.
5. **Ali** has the highest revenue (**1,797,000**) and the highest average order (**359,400**), so he is the top performer. **Usman** has the lowest revenue (**920,000**) because he sells only accessories, tablets and mobiles, with **no laptop sales**: he needs training/coaching on high-value products. *(Note: Hamza has the most units, 72, but they are mostly low-priced accessories.)*
6. **South** is the only region where revenue **fell** (970,000 → 820,000, **−15.5%**). Also, **Sara produces 1,690,000 of South's 1,790,000 (about 94%)**, so the region depends heavily on one person, a business risk.

**Overall growth:** Q1 = 2,910,000 → Q2 = 3,637,000, an increase of **about 25.0%**.

</details>

### 43.2 Writing an Insight Statement

Good analysts do not just report numbers; they explain what the numbers mean. Use this formula:

> **"[Finding with a number] → [Why it matters] → [Recommended action]."**

**Example:** *"The South region's revenue fell 15.5% from Q1 to Q2, and 94% of it depends on one salesperson. → This is a risk to the branch. → Recruit/train a second salesperson and review South's marketing."*

### ✋ Activity 43.2: Management Memo

Write **5 insight statements** (one for each of: best region, product mix, seasonality, team performance, risk) in a text box or on a sheet named **Insights** inside `Lab5_Sales_Analysis`.

---

# 🅲 PART C: FINANCIAL CALCULATIONS

---

## 44. Budgeting Concepts

A **budget** is a plan for how you will earn, spend and save money in a given period. A **budget sheet** compares what you **planned** with what **actually happened**, so you can control spending.

### Key Terms

| Term                  | Meaning                                                              | Example                    |
| --------------------- | -------------------------------------------------------------------- | -------------------------- |
| **Income**            | Money coming in                                                      | Salary, freelance work     |
| **Expense**           | Money going out                                                      | Rent, food, transport      |
| **Fixed expense**     | Same amount every month                                              | Rent, tuition fee          |
| **Variable expense**  | Changes month to month                                               | Groceries, dining out      |
| **Savings**           | Money set aside for the future                                       | Emergency fund             |
| **Budget (planned)**  | The amount you plan to spend                                         | Groceries: Rs 15,000       |
| **Actual**            | The amount really spent                                              | Groceries: Rs 16,500       |
| **Variance**          | Difference between budget and actual                                 | Rs −1,500                  |
| **Surplus**           | Income is **more** than spending (good)                              | +Rs 5,000                  |
| **Deficit**           | Spending is **more** than income (bad)                               | −Rs 3,000                  |
| **Savings rate**      | Savings ÷ Income × 100                                               | 15%                        |

### Variance Sign Convention (used in this lab)

```
Variance = Budget − Actual
  Positive (+)  →  spent LESS than planned   (Under budget ✅)
  Negative (−)  →  spent MORE than planned   (Over budget  ⚠️)
```

### A Popular Guideline: The 50/30/20 Rule

| Share of income | Category                    | Examples                                |
| --------------- | --------------------------- | --------------------------------------- |
| **50%**         | **Needs**                   | Rent, utilities, groceries, transport   |
| **30%**         | **Wants**                   | Dining out, entertainment               |
| **20%**         | **Savings / debt repayment**| Emergency fund, investments             |

*(It is a guideline, not a law. Adjust to your situation.)*

---

## 45. Build a Monthly Budget Sheet

You will build a personal monthly budget for **Hassan**, a young professional. Create a **new workbook** named **Lab5_Budget_Finance** and rename the first sheet **Budget**.

### 45.1 Layout Plan

```
Row 1        Title: "Monthly Budget – March 2026"
Rows 3–6     INCOME block        (columns A–B)
Rows 8–20    EXPENSES table      (columns A–H)
Rows 22–30   SUMMARY block       (columns A–B)
Columns J–L  EXPENSE TYPE SUMMARY (for a pie chart)
```

### ✋ Step 1: Title and Income (A1:B6)

| Cell | Content                       |
| ---- | ----------------------------- |
| A1   | `Monthly Budget – March 2026` (merge A1:H1, bold, size 16, centered) |
| A3   | `Income Source` (header)      |
| B3   | `Amount (Rs)` (header)        |
| A4 / B4 | `Salary` / `85000`         |
| A5 / B5 | `Freelance Work` / `15000` |
| A6   | `Total Income` (bold)         |
| B6   | `=SUM(B4:B5)`  → **100,000**  |

### ✋ Step 2: Expenses Table (A9:H20)

Put the section title `Monthly Expenses` in **A8**, then the headers in row 9 and the data in rows 10–19.

| Cell | A: Category   | B: Type  | C: Budget | D: Actual |
| ---- | ------------- | -------- | --------- | --------- |
| 9    | **Category**  | **Type** | **Budget**| **Actual**|
| 10   | Rent          | Fixed    | 25000     | 25000     |
| 11   | Groceries     | Variable | 15000     | 16500     |
| 12   | Utilities     | Variable | 8000      | 9200      |
| 13   | Transport     | Variable | 7000      | 6500      |
| 14   | Education     | Fixed    | 10000     | 10000     |
| 15   | Dining Out    | Variable | 6000      | 8000      |
| 16   | Health        | Variable | 4000      | 2500      |
| 17   | Entertainment | Variable | 5000      | 6500      |
| 18   | Savings       | Savings  | 15000     | 15000     |
| 19   | Miscellaneous | Variable | 5000      | 3800      |

> 💡 Apply **Data Validation** (Week 4) to **B10:B19** with a drop-down list: `Fixed, Variable, Savings`. This prevents typos that would break the SUMIF in Step 5.

### ✋ Step 3: Calculated Columns (E, F, G, H)

Add headers and enter these formulas in **row 10**, then fill down to **row 19**.

| Column | Header         | Formula (row 10)                                       | Meaning                                  |
| ------ | -------------- | ------------------------------------------------------ | ---------------------------------------- |
| **E**  | **Variance**   | `=C10-D10`                                             | Budget − Actual                          |
| **F**  | **Variance %** | `=E10/C10`                                             | Variance as a % of budget (format as %)  |
| **G**  | **% of Income**| `=D10/$B$6`                                            | Share of income spent (**absolute** `$B$6`!) |
| **H**  | **Status**     | `=IF(D10>C10,"Over Budget",IF(D10<C10,"Under Budget","On Budget"))` | Nested IF                    |

> ⚠️ **Why `$B$6`?** Every expense must be divided by the **same** income cell. Without the `$`, filling down would change B6 → B7 → B8… and give wrong answers or `#DIV/0!`.

### ✋ Step 4: Totals Row (Row 20)

| Cell | Formula        | Result    |
| ---- | -------------- | --------- |
| A20  | `TOTAL`        |           |
| C20  | `=SUM(C10:C19)`| 100,000   |
| D20  | `=SUM(D10:D19)`| 103,000   |
| E20  | `=C20-D20`     | −3,000    |
| F20  | `=E20/C20`     | −3.0%     |
| G20  | `=D20/$B$6`    | 103.0%    |

### ✅ Checkpoint 45.1: Expenses Table

| Category      | Type     | Budget  | Actual  | Variance | Variance % | % of Income | Status       |
| ------------- | -------- | ------- | ------- | -------- | ---------- | ----------- | ------------ |
| Rent          | Fixed    | 25,000  | 25,000  | 0        | 0.0%       | 25.0%       | On Budget    |
| Groceries     | Variable | 15,000  | 16,500  | −1,500   | −10.0%     | 16.5%       | Over Budget  |
| Utilities     | Variable | 8,000   | 9,200   | −1,200   | −15.0%     | 9.2%        | Over Budget  |
| Transport     | Variable | 7,000   | 6,500   | 500      | 7.1%       | 6.5%        | Under Budget |
| Education     | Fixed    | 10,000  | 10,000  | 0        | 0.0%       | 10.0%       | On Budget    |
| Dining Out    | Variable | 6,000   | 8,000   | −2,000   | −33.3%     | 8.0%        | Over Budget  |
| Health        | Variable | 4,000   | 2,500   | 1,500    | 37.5%      | 2.5%        | Under Budget |
| Entertainment | Variable | 5,000   | 6,500   | −1,500   | −30.0%     | 6.5%        | Over Budget  |
| Savings       | Savings  | 15,000  | 15,000  | 0        | 0.0%       | 15.0%       | On Budget    |
| Miscellaneous | Variable | 5,000   | 3,800   | 1,200    | 24.0%      | 3.8%        | Under Budget |
| **TOTAL**     |          | **100,000** | **103,000** | **−3,000** | **−3.0%** | **103.0%** |        |

### ✋ Step 5: Summary Block (A22:B30)

| Cell | Label                           | Formula                                                    | Result                       |
| ---- | ------------------------------- | ---------------------------------------------------------- | ---------------------------- |
| A22  | **Budget Summary** (header)     |                                                            |                              |
| A23  | Total Income                    | `=B6`                                                      | 100,000                      |
| A24  | Total Spending (Actual)         | `=D20`                                                     | 103,000                      |
| A25  | **Net Balance**                 | `=B23-B24`                                                 | **−3,000**                   |
| A26  | Savings Rate                    | `=D18/B6`                                                  | **15.0%**                    |
| A27  | Spending Ratio                  | `=D20/B6`                                                  | **103.0%**                   |
| A28  | Categories Over Budget          | `=COUNTIF(H10:H19,"Over Budget")`                          | **4**                        |
| A29  | Biggest Overspend (category)    | `=INDEX(A10:A19,MATCH(MIN(E10:E19),E10:E19,0))`            | **Dining Out**               |
| A30  | Verdict                         | `=IF(B25<0,"⚠ Deficit: reduce spending","✅ Surplus")`      | **⚠ Deficit: reduce spending** |

> 🧠 **How does `INDEX/MATCH` work?** `MIN(E10:E19)` finds the most negative variance (−2,000). `MATCH` finds its **position** in the list (6th row). `INDEX` returns the category name at that position: **Dining Out**.

### ✋ Step 6: Summary by Expense Type (J9:L12)

This small table feeds a clean pie chart (3 slices instead of 10).

| Cell | Content                                                              |
| ---- | -------------------------------------------------------------------- |
| J9 / K9 / L9 | `Type` / `Budget` / `Actual` (headers)                       |
| J10:J12 | `Fixed`, `Variable`, `Savings`                                    |
| K10  | `=SUMIF($B$10:$B$19,$J10,C$10:C$19)` → fill right to L10, then down to row 12 |

**✅ Expected Result:**

| Type     | Budget | Actual |
| -------- | ------ | ------ |
| Fixed    | 35,000 | 35,000 |
| Variable | 50,000 | 53,000 |
| Savings  | 15,000 | 15,000 |

### ✋ Step 7: Make It Visual

**(a) Conditional formatting (from Week 4)**

| Range    | Rule                                      | Format                    |
| -------- | ----------------------------------------- | ------------------------- |
| **E10:E20** | Cell value **less than 0**             | Light red fill, dark red text |
| **E10:E20** | Cell value **greater than 0**          | Light green fill, dark green text |
| **H10:H19** | Text **contains** `Over Budget`        | Red text, bold            |
| **B25**  | Cell value **less than 0**                | Red fill, white bold text |

**(b) Clustered column chart: Budget vs Actual by Category**

1. Select **A9:A19**, then hold **Ctrl** and select **C9:D19** (Category, Budget, Actual).
2. Insert a **Clustered Column** chart. Title: **"Budget vs Actual Spending by Category"**.
3. Use gray for *Budget* and blue for *Actual*. Add axis titles and rotate category labels if needed.

**(c) Pie chart: Spending by Type**

1. Select **J9:J12**, then **Ctrl** + select **L9:L12** (Type and Actual).
2. Insert a **Pie chart**. Title: **"Where the Money Went (Actual)"**. Show **percentages**.

**✅ Expected pie result:** Fixed 34.0%, Variable 51.5%, Savings 14.6%.

> 🧠 **Why not make a pie of all 10 categories?** Ten slices are hard to compare. Grouping into 3 types follows the pie-chart rules from Section 36.

### ✋ Step 8: What-If Analysis

A spreadsheet's power is **"What if?"** Change an input and watch everything update.

**Scenario:** Hassan decides to cut **Dining Out** from 8,000 to **6,000** and **Entertainment** from 6,500 to **5,000**.

1. Edit **D15** to `6000` and **D17** to `5000`.
2. Check the **Net Balance** and the **Verdict**.

**✅ Expected Result:** Total spending drops to **99,500**; Net Balance becomes **+500** (surplus ✅); the Verdict changes to **✅ Surplus**; "Categories Over Budget" falls to **2** (Groceries and Utilities).

*(Undo the changes or save a second copy afterward so your main Budget sheet keeps the original 103,000.)*

---

## 46. Financial Calculations

Add a new sheet named **Finance_Calc** in `Lab5_Budget_Finance`. For each calculator, put **inputs** in cells (blue text) and **formulas** below them, so you can change an input and see the result instantly.

### 46.1 Important Financial Functions

| Function | Purpose                                         | Syntax                                |
| -------- | ----------------------------------------------- | ------------------------------------- |
| **PMT**  | Regular payment for a loan                      | `=PMT(rate, nper, pv)`                |
| **FV**   | Future value of regular savings                 | `=FV(rate, nper, pmt)`                |
| **PV**   | Present value (today's worth of future money)   | `=PV(rate, nper, pmt)`                |
| **RATE** | Interest rate per period                        | `=RATE(nper, pmt, pv)`                |
| **NPER** | Number of payments needed                       | `=NPER(rate, pmt, pv)`                |

**Argument meanings**

| Argument | Meaning                                                                 |
| -------- | ----------------------------------------------------------------------- |
| `rate`   | Interest rate **per period** (annual rate ÷ 12 for monthly payments)    |
| `nper`   | **Number of periods** (years × 12 for monthly)                          |
| `pv`     | Present value = loan amount today                                       |
| `pmt`    | Payment made each period                                                |

> ⚠️ **Cash-flow sign convention:** Excel treats money you **receive** as **positive** and money you **pay** as **negative**. That is why `PMT` shows a negative result (you pay it out). Use a minus sign (`-`) in front of the loan amount (or the whole function) to display a positive number.

> ⚠️ **Rate and period must match!** For monthly payments use `annual_rate/12` and `years*12`. Mixing annual rates with monthly periods is the #1 error in finance formulas.

### ✋ 46.2 Loan Calculator (PMT)

**Scenario:** Hassan buys a laptop on a **Rs 300,000** loan at **12% annual interest** for **24 months**. What is his monthly installment?

| Cell | Label                   | Value / Formula                | Result         |
| ---- | ----------------------- | ------------------------------ | -------------- |
| A1   | **Loan Calculator** (title) |                            |                |
| A2 / B2 | Loan Amount (Rs)     | `300000`                       |                |
| A3 / B3 | Annual Interest Rate | `12%`                          |                |
| A4 / B4 | Loan Term (months)   | `24`                           |                |
| A5 / B5 | **Monthly Payment**  | `=-PMT(B3/12,B4,B2)` (or `=PMT(B3/12,B4,-B2)`) | **14,122.04** |
| A6 / B6 | Total Amount Paid    | `=B5*B4`                       | **≈ 338,929**  |
| A7 / B7 | **Total Interest Paid** | `=B6-B2`                    | **≈ 38,929**   |

> 💡 Tiny differences (a few paisas) may appear depending on rounding. That is normal.

**What-if: How does the loan term change things?** Change B4 and record the results:

| Term (months) | Monthly Payment | Total Interest |
| ------------- | --------------- | -------------- |
| 12            | 26,654.64       | 19,855.64      |
| 24            | 14,122.04       | 38,929.00      |
| 36            | 9,964.29        | 58,714.55      |

> 🧠 **Insight:** A longer term gives a **smaller monthly payment**, but you pay **much more total interest**. Banks and borrowers constantly balance these two.

### ✋ 46.3 Mini Loan Schedule (Amortization, first 3 months)

Every installment is split into **interest** (on the remaining balance) and **principal** (reduces the debt). Build this using the loan above:

| Month | Opening Balance | Payment   | Interest            | Principal           | Closing Balance     |
| ----- | --------------- | --------- | ------------------- | ------------------- | ------------------- |
| 1     | `=B2`           | `=$B$5`   | `=B10*$B$3/12`      | `=C10-D10`          | `=B10-E10`          |
| 2     | `=F10`          | `=$B$5`   | `=B11*$B$3/12`      | `=C11-D11`          | `=B11-E11`          |
| 3     | `=F11`          | `=$B$5`   | `=B12*$B$3/12`      | `=C12-D12`          | `=B12-E12`          |

*(Put the headers in row 9 and Month 1 in row 10. Adjust the row numbers if your layout differs.)*

**✅ Expected Result:**

| Month | Opening Balance | Payment   | Interest | Principal | Closing Balance |
| ----- | --------------- | --------- | -------- | --------- | --------------- |
| 1     | 300,000.00      | 14,122.04 | 3,000.00 | 11,122.04 | 288,877.96      |
| 2     | 288,877.96      | 14,122.04 | 2,888.78 | 11,233.26 | 277,644.70      |
| 3     | 277,644.70      | 14,122.04 | 2,776.45 | 11,345.59 | 266,299.11      |

> 🧠 **Observe:** The interest part **decreases** every month while the principal part **increases**, because the balance is shrinking.

### ✋ 46.4 Savings Planner (FV)

**Scenario:** Hassan saves **Rs 10,000 every month** for **5 years** in an account paying **8% annual interest** (compounded monthly). How much will he have?

| Cell | Label                      | Value / Formula                  | Result        |
| ---- | -------------------------- | -------------------------------- | ------------- |
| B2   | Monthly Deposit (Rs)       | `10000`                          |               |
| B3   | Annual Interest Rate       | `8%`                             |               |
| B4   | Years                      | `5`                              |               |
| B5   | **Future Value**           | `=FV(B3/12,B4*12,-B2)`           | **734,768.56**|
| B6   | Total Deposited            | `=B2*B4*12`                      | 600,000       |
| B7   | **Interest Earned**        | `=B5-B6`                         | **134,768.56**|

**Goal-based version:** *How much must Hassan save each month to reach Rs 1,000,000 in 5 years at 8%?*

| Formula                                    | Result        |
| ------------------------------------------ | ------------- |
| `=-PMT(B3/12,B4*12,0,1000000)`             | **13,609.73** |

*(Here `pv = 0` and the 4th argument is the **future value** goal.)*

### ✋ 46.5 Simple vs Compound Interest

**Scenario:** Rs 100,000 invested at 10% per year for 3 years.

| Cell | Label                 | Formula          | Result      |
| ---- | --------------------- | ---------------- | ----------- |
| B2   | Principal (P)         | `100000`         |             |
| B3   | Rate (r)              | `10%`            |             |
| B4   | Years (t)             | `3`              |             |
| B5   | **Simple Interest**   | `=B2*B3*B4`      | **30,000**  |
| B6   | **Compound Amount**   | `=B2*(1+B3)^B4`  | **133,100** |
| B7   | Compound Interest     | `=B6-B2`         | **33,100**  |

| Type         | Formula                | Interest earned on…                   |
| ------------ | ---------------------- | ------------------------------------- |
| **Simple**   | `P × r × t`            | The original principal only           |
| **Compound** | `P × (1 + r)^t − P`    | Principal **plus** previously earned interest |

> 🧠 **Insight:** Compound interest earns **Rs 3,100 more** over 3 years, and the gap grows quickly over longer periods. That is why starting to save early matters.

### ✋ 46.6 Business Calculators: % Change, ROI, Break-Even

**(a) Percentage Change** (growth or decline)

`=(New − Old) / Old`

Revenue grew from **930,000 (Jan)** to **1,450,000 (Jun)**:

| Formula                    | Result      |
| -------------------------- | ----------- |
| `=(1450000-930000)/930000` | **55.9%**   |

**(b) Return on Investment (ROI)**

`ROI = (Gain − Cost) / Cost`

A shop invests **Rs 500,000** in new equipment and earns **Rs 650,000** from it:

| Formula                     | Result      |
| --------------------------- | ----------- |
| `=(650000-500000)/500000`   | **30.0%**   |

**(c) Break-Even Point**

The **break-even** is the number of units you must sell before you start making a profit.

| Input                      | Value   |
| -------------------------- | ------- |
| Fixed costs (rent, salaries) | 120,000 |
| Selling price per unit     | 500     |
| Variable cost per unit     | 300     |

| Cell | Label                         | Formula                  | Result      |
| ---- | ----------------------------- | ------------------------ | ----------- |
| B5   | Contribution per unit         | `=B3-B4`                 | **200**     |
| B6   | **Break-even units**          | `=B1/B5` (fixed ÷ contribution) | **600** |
| B7   | **Break-even revenue**        | `=B6*B3`                 | **300,000** |

> 🧠 **Meaning:** Each unit sold contributes Rs 200 toward covering the Rs 120,000 fixed costs. After **600 units**, every extra unit is **profit**.

### 📌 Quick Reference: Financial Formulas

| Calculation          | Formula                                     |
| -------------------- | ------------------------------------------- |
| Monthly payment      | `=-PMT(annual_rate/12, years*12, loan)`     |
| Future value of savings | `=FV(annual_rate/12, years*12, -deposit)` |
| Simple interest      | `=P*r*t`                                    |
| Compound amount      | `=P*(1+r)^t`                                |
| % Change             | `=(New-Old)/Old`                            |
| ROI                  | `=(Gain-Cost)/Cost`                         |
| Savings rate         | `=Savings/Income`                           |
| Break-even units     | `=Fixed Costs/(Price-Variable Cost)`        |

---

## 47. Common Errors & Troubleshooting

### Chart Problems

| Problem                                         | Cause                                               | Fix                                                        |
| ----------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| Chart shows the wrong series / is "flipped"     | Excel guessed rows vs columns incorrectly           | **Chart Design → Switch Row/Column**                       |
| Months appear in alphabetical order             | Month stored as text without a sort helper          | Use `01-Jan` style labels or sort by month number          |
| Top-ranked item is at the **bottom** of a bar chart | Bar charts plot the first category at the bottom | Format axis → **Categories in reverse order**              |
| Chart includes the "Total" row                  | Total row was selected                              | Re-select only the data (without totals)                   |
| Margin % line is flat at zero                   | Same axis as large values                           | Put it on the **secondary axis** (combo chart)             |
| Pie slices do not add to 100%                   | Negative or blank values, or wrong range            | Check the data; use only positive parts of a whole         |
| Chart did not update after adding data          | Data range is fixed                                 | Use an **Excel Table** (Ctrl + T) or extend the range      |

### Pivot Table Problems

| Problem                                          | Cause                                         | Fix                                                      |
| ------------------------------------------------ | --------------------------------------------- | -------------------------------------------------------- |
| *"The PivotTable field name is not valid"*       | A header cell is blank                        | Give every column a header                               |
| Pivot shows **Count** instead of **Sum**         | Column contains text or blanks                | Clean the data; set **Value Field Settings → Sum**       |
| Pivot does not show new data                     | Pivot not refreshed / range too small         | **Refresh**; or use an Excel Table as the source         |
| "North" and "north " appear as two groups        | Inconsistent spelling or extra spaces         | Clean the data (`=TRIM()`), then refresh                 |
| Dates cannot be grouped by month                 | Dates stored as text                          | Convert to real dates; or use a Month helper column      |
| Grand total ≠ source total                       | Pivot range does not include all rows         | Change the data source range                             |
| Typing in the pivot gives an error               | Pivot area cannot be edited                   | Change fields in the Pivot Field panel instead           |

### Formula & Finance Problems

| Error / Problem          | Meaning                                           | Fix                                                        |
| ------------------------ | ------------------------------------------------- | ---------------------------------------------------------- |
| `#DIV/0!`                | Dividing by zero or an empty cell                 | Check the denominator, or `=IFERROR(E10/C10,0)`            |
| `#REF!`                  | A referenced cell/sheet was deleted               | Rebuild the formula                                        |
| `#NAME?`                 | Misspelled function name                          | Check spelling (e.g., `SUMIF`, not `SUMIFF`)               |
| `#VALUE!`                | Text used where a number is needed                | Convert text to numbers                                    |
| `###`                    | Column too narrow for the value                   | Widen the column (double-click the border)                 |
| `PMT` result is **negative** | Cash-flow sign convention                     | Put `-` before `PMT` or before the loan amount             |
| Loan payment is far too large/small | Annual rate with monthly periods       | Use `rate/12` and `years*12`                               |
| Percentages look like `0.15`| Cell is not formatted as %                     | Apply **Percentage** format                                |
| Total ≠ expected after copying a formula | Missing `$` (absolute reference)      | Use `$B$6` where the reference must not move               |

---

# 📝 48. TASK LIST (GRADED)

> 🧾 Complete **all tasks** in order. Each task has a **✅ Check value**; if your answer does not match, review the related section. Take a **screenshot** of each completed chart/pivot for your submission file where indicated (📸).

**Files to use:**
`Lab5_Sales_Analysis` → Tasks 1–16 · `Lab5_Budget_Finance` → Tasks 17–27 · New file `Lab5_Cafe_Practice` → Tasks 28–32 · Capstone → Tasks 33–35

---

## 🔷 Task Group 1: Charts (Lab5_Sales_Analysis → Chart_Data sheet)

| #  | Task                                                                                                                                         | ✅ Check value                                           | 📸 |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -- |
| 1  | Create a **column chart** of **Revenue by Category** (Table 1) with a title, axis titles, data labels and **no legend**.                     | Mobiles tallest = 2,820,000                             | 📸 |
| 2  | Create a **bar chart** of **Revenue by Salesperson** (Table 2), top performer at the **top**, highlighted in a different color.              | Ali = 1,797,000 at top                                  | 📸 |
| 3  | Create a **clustered column chart** comparing **Q1 and Q2** for each region (Table 3), with a legend.                                        | South Q2 (820,000) < Q1 (970,000)                       | 📸 |
| 4  | Convert Task 3's chart into a **stacked column** and write one sentence on how its message differs from the clustered version.              | East total = 992,000                                    |    |
| 5  | Create a **pie chart** of **Revenue share by Category** showing **percentages** and category names.                                          | Mobiles 43.1%, Accessories 7.0%                         | 📸 |
| 6  | Create a **line chart with markers** for **Monthly Revenue and Cost** (Table 4). Add a linear trendline to Revenue.                          | Peak = Jun 1,450,000; low = Feb 825,000                 | 📸 |
| 7  | Create a **combo chart**: **Revenue as columns** and **Margin % as a line on the secondary axis**. Label both axes with units.               | Margin range 22.4% (Feb) to 26.9% (Jun)                 | 📸 |
| 8  | **Chart selection:** For each case, write the best chart type and one reason: **(a)** daily temperature for 30 days; **(b)** market share of 4 mobile brands; **(c)** marks of 8 students in ranked order; **(d)** Sales (Rs) and number of customers per month. | (a) Line, (b) Pie, (c) Bar/column sorted, (d) Combo    |    |

---

## 🔷 Task Group 2: Pivot Tables (Lab5_Sales_Analysis → Pivot_Analysis sheet)

| #  | Task                                                                                                                                         | ✅ Check value                                           | 📸 |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -- |
| 9  | Build **Pivot 1:** Total Revenue by **Region**, sorted from largest to smallest, formatted as currency.                                      | North = 2,565,000; Grand Total = 6,547,000              | 📸 |
| 10 | Build **Pivot 2:** **Region (rows) × Category (columns)** with grand totals. Show **0** for empty cells.                                     | South–Laptops = 600,000                                 | 📸 |
| 11 | Build **Pivot 3:** Salesperson with **Orders (Count), Total Revenue (Sum), Avg Order Value (Average)**.                                      | Sara avg = 338,000                                      | 📸 |
| 12 | Build **Pivot 4:** **Monthly revenue trend**. Then add a **second Revenue column** showing **% of Grand Total**.                             | Jun = 1,450,000 (22.1%)                                 | 📸 |
| 13 | Build **Pivot 5:** **Units sold per Product**, sorted largest → smallest.                                                                    | Wireless Mouse = 90 units; total = 226                  | 📸 |
| 14 | Build **Pivot 7:** Region × Quarter, add a **Category slicer**, and apply the **Tablets** filter. Record the **Grand Total** for Q2 under this filter. | Tablets: Q1 = 315,000, Q2 = 675,000                     | 📸 |
| 15 | Add a **calculated field** "Avg Price per Unit" by Category.                                                                                 | Laptops = 134,118; Accessories = 3,088                  | 📸 |
| 16 | Insert a **PivotChart** (clustered column) from Task 14's pivot (slicer cleared). Then write **5 insight statements** on an **Insights** sheet using the format *Finding → Why it matters → Action*. | Q2 growth over Q1 ≈ 25.0%                               | 📸 |

---

## 🔷 Task Group 3: Budget & Financial Calculations (Lab5_Budget_Finance)

| #  | Task                                                                                                                                         | ✅ Check value                                           | 📸 |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -- |
| 17 | Build the **Income block** and **Expenses table** (Sections 45.1–45.2) with a **drop-down (data validation)** for the Type column.            | Total Income = 100,000                                  |    |
| 18 | Add formulas for **Variance, Variance %, % of Income, Status** and the **Totals row**. Use an **absolute reference** for income.             | Total Actual = 103,000; Variance = −3,000               | 📸 |
| 19 | Build the **Budget Summary** block (Net Balance, Savings Rate, Spending Ratio, Categories Over Budget, Biggest Overspend, Verdict).           | Net = −3,000; Savings rate = 15%; Over budget = 4; Dining Out | 📸 |
| 20 | Apply **conditional formatting** (3+ rules): negative variance red, positive green, "Over Budget" bold red, deficit highlighted.             | Negative variances are red                              | 📸 |
| 21 | Create the **Type Summary** (SUMIF) and a **pie chart** of Actual Spending by Type; create a **Budget vs Actual clustered column chart**.    | Variable = 53,000 (51.5%)                               | 📸 |
| 22 | **What-if analysis:** Reduce **Dining Out** to 6,000 and **Entertainment** to 5,000. Record the new Net Balance and Verdict, then restore the original values. | Net = +500; Surplus                                     |    |
| 23 | Build the **Loan Calculator** (Rs 300,000, 12%, 24 months) with `PMT`, Total Paid and Total Interest.                                        | 14,122.04; Interest ≈ 38,929                            | 📸 |
| 24 | Create the **loan-term comparison** (12, 24, 36 months) and write **one sentence** on the trade-off between payment size and total interest. | 36 months: payment 9,964.29; interest 58,714.55         |    |
| 25 | Build the **3-month amortization schedule**.                                                                                                 | Month 3 closing balance ≈ 266,299.11                    | 📸 |
| 26 | Build the **Savings Planner** with `FV` (Rs 10,000/month, 8%, 5 years) and the goal-based monthly deposit for Rs 1,000,000.                  | FV = 734,768.56; deposit = 13,609.73                    | 📸 |
| 27 | Build the **Simple vs Compound interest**, **ROI** and **Break-even** calculators.                                                           | 30,000 vs 133,100; ROI 30%; break-even = 600 units      | 📸 |

---

## 🔷 Task Group 4: Independent Practice – *FreshBite Café* (new file `Lab5_Cafe_Practice`)

Apply everything **without step-by-step help**. Type the data below in a sheet named **Cafe**.

**Monthly performance**

| Month | Revenue (Rs) | Expenses (Rs) |
| ----- | ------------ | ------------- |
| Jan   | 220,000      | 170,000       |
| Feb   | 240,000      | 175,000       |
| Mar   | 260,000      | 190,000       |
| Apr   | 255,000      | 200,000       |
| May   | 300,000      | 210,000       |
| Jun   | 330,000      | 225,000       |

**Sales by menu category (6-month total)**

| Category  | Revenue (Rs) |
| --------- | ------------ |
| Fast Food | 640,000      |
| Beverages | 520,000      |
| Desserts  | 260,000      |
| Snacks    | 185,000      |

| #  | Task                                                                                                                                         | ✅ Check value                                           | 📸 |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -- |
| 28 | Add **Profit** (`Revenue − Expenses`) and **Profit Margin %** columns. Add a totals row for Revenue, Expenses and Profit.                    | Totals: 1,605,000 / 1,170,000 / 435,000                 |    |
| 29 | Create a **combo chart**: Revenue and Expenses as **columns**, Profit Margin % as a **line (secondary axis)**.                               | Margin: Jun = 31.8% (highest), Apr = 21.6% (lowest)     | 📸 |
| 30 | Create a **pie chart** of Category sales with percentages. Add a one-line insight.                                                           | Fast Food 39.9%, Snacks 11.5%                           | 📸 |
| 31 | The café wants an oven on a **Rs 450,000 loan, 18% annual interest, 36 months**. Calculate the monthly payment, total paid and total interest. | Payment ≈ 16,268.58; total interest ≈ 135,668.81        |    |
| 32 | Using only your **Sales** data from Lab 5 (no new data), create a pivot table answering: *"Which salesperson sold the most **units**?"* and create a bar chart from it. | Hamza = 72 units; Usman = 65; Ali = 40                  | 📸 |

---

## 🏆 Task Group 5: Capstone – Executive Dashboard (Lab5_Sales_Analysis → new sheet **Dashboard**)

Managers rarely read raw data. They want **one page** with the key numbers and charts. Build a one-page **TechMart Executive Dashboard**.

| #  | Task                                                                                                                                         | ✅ Check value                                           | 📸 |
| -- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | -- |
| 33 | Create **4 KPI cells** with formulas (large bold numbers, colored boxes): **Total Revenue** `=SUM(Sales!I2:I25)`, **Total Orders** `=COUNTA(Sales!A2:A25)`, **Average Order Value** `=Total Revenue / Total Orders`, **Top Region** using `INDEX/MATCH` on the Region pivot or Table 3. | 6,547,000 · 24 · ≈ 272,792 · North                      | 📸 |
| 34 | Place **three charts** on the Dashboard: **(1)** Revenue by Category (pie or column), **(2)** Monthly Revenue & Margin (combo), **(3)** Q1 vs Q2 by Region (clustered column). Align and resize them neatly in a grid. | All three charts visible on one screen                  | 📸 |
| 35 | Add a **title**, a **"Key Insights"** text box with 3 bullet insights, and a **"Recommended Actions"** box with 2 actions. Hide gridlines (*View → untick Gridlines*) and use a consistent color theme. | Professional, readable one-page layout                  | 📸 |

> 🌟 **Bonus (+2):** Add a **slicer** connected to your Region × Quarter pivot on the Dashboard, so the viewer can filter by Category by clicking buttons.

### 🎨 Dashboard Design Rules

| ✅ Do                                              | ❌ Don't                                      |
| -------------------------------------------------- | --------------------------------------------- |
| Put the **most important KPIs at the top**         | Bury key numbers below the charts             |
| Use **2–3 colors** consistently                    | Use a different color scheme per chart        |
| Align charts in a **grid** with equal sizes        | Scatter charts randomly                       |
| Give each chart a **clear title** and units        | Leave default titles                          |
| Leave **white space**                              | Fill every cell                               |
| Hide gridlines and unused rows/columns             | Show raw data on the dashboard                |

---

# 49. Self-Assessment Quiz, Rubric & Submission

### 🧠 Self-Assessment Quiz

**Q1.** Which chart type is best for showing a **trend over time**?
**Q2.** Why should a column chart's value axis start at 0?
**Q3.** When should you **avoid** a pie chart? Give two situations.
**Q4.** What is a **combo chart**, and why do we use a **secondary axis**?
**Q5.** Name the **four areas** of a pivot table.
**Q6.** What is the difference between **Sum of Revenue** and **Count of Revenue** in a pivot?
**Q7.** You changed the source data, but the pivot still shows old numbers. What should you do?
**Q8.** What is a **slicer**?
**Q9.** Why is `Revenue ÷ Qty` (calculated field) a better "average price" than averaging the Unit Price column?
**Q10.** In a budget, what does a **negative variance** mean (Variance = Budget − Actual)?
**Q11.** Write the formula for the **monthly payment** of a Rs 500,000 loan at 15% annual interest for 3 years (36 months).
**Q12.** Why do we use `$B$6` in `=D10/$B$6`?
**Q13.** What is the difference between **simple** and **compound** interest?
**Q14.** Calculate the **ROI** if you invest Rs 200,000 and receive Rs 260,000.
**Q15.** Your `PMT` formula gives a negative number. Is it an error? How do you display it as positive?

<details>
<summary>✅ Click to reveal answers</summary>

1. A **line chart**.
2. A truncated axis exaggerates differences between bars and misleads the viewer. The length of a bar should be proportional to its value.
3. (Any two) More than 5–6 slices; slices of nearly equal size; showing trends over time; negative values; parts that do not make up a whole.
4. A combo chart combines two chart types (e.g., columns + line) in one. A **secondary axis** gives the second measure its own scale, so values with different units (Rs and %) are both readable.
5. **Rows, Columns, Values, Filters.**
6. **Sum** adds up the numeric values; **Count** just counts how many entries exist (it usually appears when the column has text or blanks).
7. **Refresh** the pivot table (and check that the source range includes the new rows).
8. A **slicer** is a set of clickable buttons used to filter a pivot table (and its PivotChart) visually.
9. Because the average of Unit Price ignores how many units were sold at each price. `Revenue ÷ Qty` is the **weighted** average actually realized.
10. A negative variance means **Actual was higher than Budget**: the category is **over budget** (overspent).
11. `=-PMT(15%/12,36,500000)` → about **Rs 17,332.66** per month.
12. It is an **absolute reference**: when the formula is filled down, `$B$6` (total income) does not move, so every expense is divided by the same income value.
13. **Simple** interest is calculated only on the original principal; **compound** interest is calculated on the principal **plus** previously earned interest.
14. ROI = (260,000 − 200,000) / 200,000 = **0.30 = 30%**.
15. No. Excel shows money you **pay** as negative. Put a minus sign in front: `=-PMT(...)`.

</details>

### 📋 Grading Rubric (Suggested, 25 Marks)

| Criteria                                                                                                 | Marks |
| -------------------------------------------------------------------------------------------------------- | ----- |
| **Charts (Tasks 1–8):** correct chart type, titles, axis titles, labels, readable formatting             | 6     |
| **Pivot tables (Tasks 9–16):** correct fields, correct totals, slicer, calculated field, insights        | 6     |
| **Budget sheet (Tasks 17–22):** correct formulas, absolute references, conditional formatting, charts    | 4     |
| **Financial calculations (Tasks 23–27):** PMT, FV, interest, ROI, break-even with correct results        | 3     |
| **Independent practice (Tasks 28–32):** applies concepts without guidance                                | 2     |
| **Capstone dashboard (Tasks 33–35):** KPIs, three charts, insights, professional layout                  | 3     |
| **Overall presentation & accuracy:** clean sheets, named tabs, consistent formatting                     | 1     |
| **Total**                                                                                                | **25**|

### 📤 Submission Checklist

- [ ] `Lab5_Sales_Analysis` file with sheets: **Sales**, **Chart_Data**, **Pivot_Analysis**, **Insights**, **Dashboard**
- [ ] `Lab5_Budget_Finance` file with sheets: **Budget**, **Finance_Calc**
- [ ] `Lab5_Cafe_Practice` file (Tasks 28–32)
- [ ] All charts have **titles, axis titles and the correct type**
- [ ] Pivot totals match the check values (6,547,000 grand total)
- [ ] Screenshots (📸) of the required charts/pivots in one document or folder
- [ ] File names follow the format: `RollNo_Name_Lab5_...xlsx`

---

## 50. Week 5 Quick Recap

✅ **Charts** turn numbers into visuals: use **column/bar** to compare, **pie** for parts of a whole (≤ 5 slices), **line** for trends, and **combo** for two measures with different units
✅ A good chart has a **clear title, labeled axes, sorted data, a simple design**, and starts column/bar axes at **0**
✅ A **pivot table** summarizes large data using **Rows, Columns, Values and Filters**, with no formulas needed
✅ **Slicers, "Show Values As", calculated fields and PivotCharts** make pivots interactive and insightful; always **Refresh** after data changes
✅ Analysis is only valuable when it ends in a **decision**: *Finding → Why it matters → Action*
✅ A **budget sheet** compares **planned vs actual**: Variance = Budget − Actual; negative variance = over budget
✅ **Financial functions**: `PMT` for loans, `FV` for savings; remember **rate/12** and **years×12** for monthly calculations
✅ Spreadsheets let you do **what-if analysis**: change an input and see all results update instantly

### 🧾 Chart Cheat Sheet

| Chart            | Use for                          | Key rule                                  |
| ---------------- | -------------------------------- | ----------------------------------------- |
| Column           | Compare categories               | Axis starts at 0                          |
| Bar              | Rankings, long labels            | Sort; reverse axis so #1 is on top        |
| Clustered        | Compare 2+ series side by side   | Use a legend and contrasting colors       |
| Stacked          | Total + composition              | Hard to compare inner segments            |
| Pie / Doughnut   | Share of a whole                 | Max 5 slices; show %                      |
| Line             | Trends over time                 | Time on X-axis in order                   |
| Combo            | Two measures, different units    | Put the second measure on a secondary axis|

### 🧾 Function & Tool Cheat Sheet

| Tool / Function  | Syntax / Location                                   | Purpose                              |
| ---------------- | --------------------------------------------------- | ------------------------------------ |
| `SUMIF`          | `=SUMIF(range, criteria, sum_range)`                | Build chart tables from raw data     |
| `SUMIFS`         | `=SUMIFS(sum_range, range1, crit1, range2, crit2)`  | Sum by multiple conditions           |
| `TEXT`           | `=TEXT(date, "mm-mmm")`                             | Extract month text from a date       |
| `INDEX/MATCH`    | `=INDEX(list, MATCH(value, range, 0))`              | Find the name for a min/max value    |
| `PMT`            | `=-PMT(rate/12, years*12, loan)`                    | Monthly loan installment             |
| `FV`             | `=FV(rate/12, years*12, -deposit)`                  | Future value of regular savings      |
| `IFERROR`        | `=IFERROR(formula, "message")`                      | Hide errors like `#DIV/0!`           |
| PivotTable       | **Insert → PivotTable** (`Alt, N, V`)               | Summarize data by drag and drop      |
| Slicer           | **PivotTable Analyze → Insert Slicer**              | Click-to-filter buttons              |
| Excel Table      | `Ctrl + T`                                          | Data range that expands automatically|
| Quick chart      | `Alt + F1` / `F11`                                  | Instant chart on sheet / new sheet   |

### 🔀 Excel vs Google Sheets: Key Differences in This Lab

| Feature              | MS Excel                                      | Google Sheets                                           |
| -------------------- | --------------------------------------------- | ------------------------------------------------------- |
| Create a chart       | **Insert → Charts group**                     | **Insert → Chart** + Chart editor                       |
| Combo chart          | **Insert → Combo → Custom Combination**       | **Chart type → Combo chart**; set series axis to Right  |
| Create a pivot       | **Insert → PivotTable**                       | **Insert → Pivot table**                                |
| Refresh a pivot      | Manual (**Refresh** button)                   | Updates automatically                                   |
| Slicer               | **PivotTable Analyze → Insert Slicer**        | **Data → Add a slicer**                                 |
| Calculated field     | **Fields, Items & Sets → Calculated Field**   | **Values → Add → Calculated field**                     |
| PivotChart           | **PivotTable Analyze → PivotChart**           | Insert a chart from the pivot                           |
| Financial functions  | `PMT`, `FV` ✅                                | `PMT`, `FV` ✅ (same syntax)                            |

---

### 📚 Recommended Next Step

Take a **real dataset** (your own monthly expenses for 3 months, your class attendance, or a small shop's sales) and produce a **mini analytics report**:

1. Clean the data (consistent spelling, no blanks).
2. Build **one pivot table** that answers a real question.
3. Create **two charts** (one comparison, one trend) with professional formatting.
4. Write **three insight statements** with recommended actions.

This is exactly the workflow analysts use every day, and now you can do it. 🚀

### 🔗 Helpful Resources

- [Microsoft Support – Create a chart from start to finish](https://support.microsoft.com/excel)
- [Microsoft Support – Create a PivotTable to analyze worksheet data](https://support.microsoft.com/excel)
- [Google Sheets Help – Create & use pivot tables](https://support.google.com/docs/topic/9054603)
- [Google Sheets Help – Add & edit a chart](https://support.google.com/docs/topic/9054603)
- [Google Sheets Function List](https://support.google.com/docs/table/25273)
