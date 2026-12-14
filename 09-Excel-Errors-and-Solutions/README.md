# Module 09: Errors and Solutions

| Error | Common cause | Fix |
|---|---|---|
| #DIV/0! | Dividing by zero or an empty cell | Check the divisor or use IFERROR |
| #N/A | Lookup value not found | Check spelling and spaces; use IFNA |
| #VALUE! | Wrong data type | Make sure numbers are not stored as text |
| #REF! | A referenced cell was deleted | Undo or rewrite the reference |
| #NAME? | Misspelt or unsupported function | Check spelling, quotes and Excel version |
| #NUM! | Invalid or too large number | Check the inputs |
| #NULL! | Ranges that do not intersect | Use a comma or colon |
| #SPILL! | Something blocks a dynamic array | Clear the spill area |
| ##### | Column too narrow or negative date | Widen the column or check the date |

## Dates Stored as Text
Use `=DATEVALUE(A1)`, Data > Text to Columns, or Power Query.

## Auditing
Formulas tab: Trace Precedents, Trace Dependents and Evaluate Formula.

---

**Next:** [Practical Exercises](../10-Hands-On-Projects/README.md)
