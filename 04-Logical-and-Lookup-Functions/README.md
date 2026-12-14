# Module 04: Logical and Lookup Functions

## Logical Formulas

| Formula | Example | Use |
|---|---|---|
| IF | `=IF(A1>100,"High","Low")` | Choose between two results |
| IFS | `=IFS(A1<50,"F",A1<70,"D",TRUE,"Pass")` | Test conditions in order |
| AND | `=AND(A1>10,B1<50)` | TRUE if every test passes |
| OR | `=OR(A1>10,B1>10)` | TRUE if any test passes |
| NOT | `=NOT(A1=0)` | Flip TRUE and FALSE |
| IFERROR | `=IFERROR(A1/B1,0)` | Fallback for any error |
| IFNA | `=IFNA(VLOOKUP(A1,D:E,2,0),"Not found")` | Fallback for #N/A only |
| SWITCH | `=SWITCH(A1,1,"Jan",2,"Feb","Other")` | Match a value against cases |
| CHOOSE | `=CHOOSE(A1,"Mon","Tue","Wed")` | Pick an item by position |
| TRUE | `=TRUE()` | The logical value TRUE |
| FALSE | `=FALSE()` | The logical value FALSE |
| XOR | `=XOR(A1>0,B1>0)` | TRUE if an odd number of tests pass |
| ISBLANK | `=ISBLANK(A1)` | Is the cell empty? |
| ISNUMBER | `=ISNUMBER(A1)` | Is it a number? |
| ISTEXT | `=ISTEXT(A1)` | Is it text? |

## Lookup and Reference Formulas

| Formula | Example | Use |
|---|---|---|
| VLOOKUP | `=VLOOKUP(A1,B:D,2,0)` | Search first column, return from the right |
| HLOOKUP | `=HLOOKUP(A1,1:3,2,0)` | Search first row, return from below |
| XLOOKUP | `=XLOOKUP(A1,B:B,C:C,"N/A")` | Flexible modern lookup |
| INDEX | `=INDEX(B:B,5)` | Value at a position |
| MATCH | `=MATCH(A1,B:B,0)` | Position of a value |
| INDEX+MATCH | `=INDEX(C:C,MATCH(A1,B:B,0))` | Lookup in any direction |
| OFFSET | `=OFFSET(A1,2,1)` | Cell 2 down, 1 right (B3) |
| INDIRECT | `=INDIRECT("A"&B1)` | Turn text into a reference |
| ADDRESS | `=ADDRESS(2,3)` | Cell address as text |
| ROW | `=ROW(A1)` | Row number |
| COLUMN | `=COLUMN(A1)` | Column number |
| ROWS | `=ROWS(A1:A10)` | Count of rows |
| COLUMNS | `=COLUMNS(A1:D1)` | Count of columns |
| TRANSPOSE | `=TRANSPOSE(A1:C3)` | Swap rows and columns |
| FILTER | `=FILTER(A2:A100,B2:B100>100)` | Keep matching rows |
| SORT | `=SORT(A1:A10)` | Sorted copy of a range |
| SORTBY | `=SORTBY(A2:A100,B2:B100,-1)` | Sort by another column |
| UNIQUE | `=UNIQUE(A1:A100)` | Distinct values |
| SEQUENCE | `=SEQUENCE(10,1,1,1)` | Generate a number series |
| XMATCH | `=XMATCH(A1,B:B)` | Newer version of MATCH |

## Tips
- `XLOOKUP`, `FILTER`, `SORT`, `UNIQUE` and `SEQUENCE` need Microsoft 365 or a recent version of Excel.
- Without `XLOOKUP`, use `INDEX` with `MATCH`.

## Practice
Look up a student's mark from an ID and show "Not found" for a wrong ID.

---

**Next:** [Text, Date and Statistical Functions](../05-Text-Date-and-Statistics/README.md)
