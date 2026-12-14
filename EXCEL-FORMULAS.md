# 100 Excel Formulas

## Math Formulas

| Formula | Example | Use |
|---|---|---|
| SUM | `=SUM(A1:A10)` | Total of a range |
| AVERAGE | `=AVERAGE(A1:A10)` | Mean value |
| MIN | `=MIN(A1:A10)` | Lowest value |
| MAX | `=MAX(A1:A10)` | Highest value |
| COUNT | `=COUNT(A1:A10)` | How many cells hold numbers |
| COUNTA | `=COUNTA(A1:A10)` | How many cells are not empty |
| COUNTBLANK | `=COUNTBLANK(A1:A10)` | How many cells are empty |
| ROUND | `=ROUND(A1,2)` | Round to 2 decimals |
| ROUNDUP | `=ROUNDUP(A1,0)` | Round away from zero |
| ROUNDDOWN | `=ROUNDDOWN(A1,0)` | Round toward zero |
| ABS | `=ABS(A1)` | Value without its sign |
| MOD | `=MOD(A1,5)` | Remainder after dividing by 5 |
| INT | `=INT(A1)` | Round down to a whole number |
| CEILING | `=CEILING(A1,5)` | Next multiple of 5 upward |
| FLOOR | `=FLOOR(A1,5)` | Next multiple of 5 downward |
| PRODUCT | `=PRODUCT(A1:A5)` | Multiply a range |
| SUMPRODUCT | `=SUMPRODUCT(A1:A5,B1:B5)` | Multiply pairs, then add |
| POWER | `=POWER(A1,2)` | Raise to a power |
| SQRT | `=SQRT(A1)` | Square root |
| RAND | `=RAND()` | Random number from 0 up to 1 |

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

## Text Formulas

| Formula | Example | Use |
|---|---|---|
| LEFT | `=LEFT(A1,3)` | First characters |
| RIGHT | `=RIGHT(A1,4)` | Last characters |
| MID | `=MID(A1,3,5)` | Characters from the middle |
| LEN | `=LEN(A1)` | Text length |
| TRIM | `=TRIM(A1)` | Remove extra spaces |
| UPPER | `=UPPER(A1)` | All capitals |
| LOWER | `=LOWER(A1)` | All small letters |
| PROPER | `=PROPER(A1)` | Capitalise each word |
| CONCATENATE | `=CONCATENATE(A1," ",B1)` | Join text |
| TEXTJOIN | `=TEXTJOIN(", ",TRUE,A1:A5)` | Join with a separator, skip blanks |
| TEXT | `=TEXT(A1,"dd-mmm-yyyy")` | Number or date as formatted text |
| SUBSTITUTE | `=SUBSTITUTE(A1,"old","new")` | Replace matching text |
| REPLACE | `=REPLACE(A1,3,2,"XX")` | Replace by position |
| FIND | `=FIND("@",A1)` | Position, case-sensitive |
| SEARCH | `=SEARCH("@",A1)` | Position, ignores case |

## Date and Time Formulas

| Formula | Example | Use |
|---|---|---|
| TODAY | `=TODAY()` | Current date |
| NOW | `=NOW()` | Current date and time |
| DATE | `=DATE(2026,6,15)` | Build a date |
| YEAR | `=YEAR(A1)` | Year part |
| MONTH | `=MONTH(A1)` | Month part |
| DAY | `=DAY(A1)` | Day part |
| WEEKDAY | `=WEEKDAY(A1,2)` | Day of week, Monday = 1 |
| WEEKNUM | `=WEEKNUM(A1)` | Week of the year |
| DATEDIF | `=DATEDIF(A1,B1,"Y")` | Full years between dates |
| NETWORKDAYS | `=NETWORKDAYS(A1,B1)` | Working days between dates |
| EOMONTH | `=EOMONTH(A1,0)` | Last day of the month |
| EDATE | `=EDATE(A1,3)` | Date 3 months later |

## Statistical and Conditional Formulas

| Formula | Example | Use |
|---|---|---|
| COUNTIF | `=COUNTIF(A:A,">100")` | Count with one condition |
| COUNTIFS | `=COUNTIFS(A:A,">100",B:B,"Y")` | Count with several conditions |
| SUMIF | `=SUMIF(A:A,"Jan",B:B)` | Sum with one condition |
| SUMIFS | `=SUMIFS(C:C,A:A,"Jan",B:B,"N")` | Sum with several conditions |
| AVERAGEIF | `=AVERAGEIF(A:A,"Jan",B:B)` | Average with one condition |
| AVERAGEIFS | `=AVERAGEIFS(C:C,A:A,"Y",B:B,">0")` | Average with several conditions |
| MEDIAN | `=MEDIAN(A1:A100)` | Middle value |
| MODE | `=MODE(A1:A100)` | Most frequent value |
| STDEV | `=STDEV(A1:A100)` | Sample standard deviation |
| VAR | `=VAR(A1:A100)` | Sample variance |
| PERCENTILE | `=PERCENTILE(A:A,0.9)` | 90th percentile |
| RANK | `=RANK(A1,A:A,0)` | Rank, largest first |
| LARGE | `=LARGE(A:A,3)` | 3rd largest |
| SMALL | `=SMALL(A:A,3)` | 3rd smallest |
| FREQUENCY | `=FREQUENCY(A1:A100,C1:C5)` | Count values per bin |
| CORREL | `=CORREL(A:A,B:B)` | Correlation of two sets |
| FORECAST.LINEAR | `=FORECAST.LINEAR(12,B:B,A:A)` | Predict from a straight-line trend |
| SUBTOTAL | `=SUBTOTAL(9,A1:A100)` | Sum that skips filtered rows |
