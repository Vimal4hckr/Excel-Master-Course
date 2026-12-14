# Module 12: Interview Questions

## Beginner

**Q1. What is a cell reference?**

The address of a cell. It can be relative, absolute or mixed.

**Q2. COUNT vs COUNTA?**

COUNT counts numbers only; COUNTA counts every non-empty cell.

**Q3. How do you freeze panes?**

View > Freeze Panes, after selecting the cell below and right of what should stay.

**Q4. What does AutoFill do?**

Continues a series or copies a formula when you drag the fill handle.

**Q5. How do you remove duplicates?**

Data > Remove Duplicates, then pick the columns to compare.

**Q6. What is Flash Fill?**

Ctrl+E fills a column by following the pattern in your example.

**Q7. Workbook vs worksheet?**

A workbook is the file; a worksheet is one tab in it.

**Q8. What is a named range?**

A readable name for a cell or range, which makes formulas clearer.

**Q9. How do you hide a column?**

Right-click its header and choose Hide.

**Q10. What causes #VALUE!?**

A formula received the wrong type of data.

**Q11. Save vs Save As?**

Save overwrites; Save As creates a file with a new name, place or type.

**Q12. How do you show currency?**

Press Ctrl+1 and choose Currency.

**Q13. What does TRIM do?**

Removes leading, trailing and repeated spaces.

**Q14. How do you sort data?**

Data > Sort, then choose columns and order.

**Q15. What is Conditional Formatting?**

Formatting applied automatically when a rule is met.

## Intermediate

**Q16. What are VLOOKUP's limits?**

It only returns from the right, and column numbers can break when columns are inserted.

**Q17. Why use INDEX+MATCH?**

It looks in any direction and survives inserted columns.

**Q18. What is a Pivot Table?**

A quick summary of large data without writing formulas.

**Q19. What is Power Query?**

A tool that imports and reshapes data, then repeats the steps on refresh.

**Q20. SUMIF vs SUMIFS?**

One condition versus many. SUMIFS takes the sum range first.

**Q21. Why is XLOOKUP better?**

Exact match by default, any direction and a built-in not-found value.

**Q22. What is Data Validation?**

Rules limiting what can be typed, such as a dropdown list.

**Q23. How do you link sheets?**

Use a reference such as =Sheet2!A1.

**Q24. FIND vs SEARCH?**

FIND is case-sensitive; SEARCH ignores case and accepts wildcards.

**Q25. How is IFERROR used?**

`=IFERROR(A1/B1,0) shows 0 instead of an error.`

**Q26. What is a dynamic array?**

A formula whose results spill into several cells.

**Q27. How do you make a dropdown?**

Data Validation > List, then type items or select a range.

**Q28. What is DATEDIF?**

It gives years, months or days between two dates.

**Q29. What is NETWORKDAYS?**

Working days between dates, skipping weekends and listed holidays.

**Q30. How do you make a running total?**

Use =SUM($A$1:A1) and copy it down.

**Q31. When do you use SUBTOTAL?**

For totals that should follow a filter.

**Q32. How do you protect a sheet?**

Unlock input cells, then use Review > Protect Sheet.

**Q33. Why might a date not calculate?**

It may be stored as text; convert it with DATEVALUE.

**Q34. How do you combine text?**

Use the & operator, CONCATENATE or TEXTJOIN.

**Q35. How do you highlight a whole row?**

Use a formula rule with a locked column, such as =$B1>1000.

## Advanced

**Q36. What is an array formula?**

One that works on many values at once. Older Excel needs Ctrl+Shift+Enter.

**Q37. What is Power Pivot?**

A data model with table relationships and DAX measures.

**Q38. Explain OFFSET.**

It returns a range shifted from a start point. =OFFSET(A1,2,1) is B3.

**Q39. What is LAMBDA?**

A way to create reusable custom functions without VBA.

**Q40. How does Goal Seek work?**

It changes one input until a formula reaches your target.

**Q41. Exact vs approximate match?**

0 or FALSE is exact; 1 or TRUE needs sorted data and suits bands such as tax slabs.

**Q42. How do you audit formulas?**

Trace Precedents, Trace Dependents and Evaluate Formula.

**Q43. What is a Slicer?**

A clickable filter for tables and pivot tables.

**Q44. What is GETPIVOTDATA?**

It pulls a named value from a pivot table.

**Q45. Give a SUMPRODUCT use.**

Weighted average: =SUMPRODUCT(qty,price)/SUM(qty).

## Real Scenarios

**Q46. Fetch salary for 10,000 employees from a master table?**

Use XLOOKUP on the employee ID, or INDEX+MATCH in older Excel.

**Q47. Summarise five regional sheets by product?**

Append them in Power Query, then build a pivot table.

**Q48. Build a monthly sales dashboard?**

Clean the data, pivot by month and region, add charts and slicers, then arrange.

**Q49. Imported dates are text. What now?**

Use Text to Columns, DATEVALUE or a Power Query date type.

**Q50. Flag Sales staff absent more than 5 times?**

`=IF(AND(B2>5,C2="Sales"),"Flag","")`

---

**Back to:** [Course home](../README.md)
