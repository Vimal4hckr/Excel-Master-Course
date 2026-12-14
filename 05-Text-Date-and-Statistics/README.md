# Module 05: Text, Date and Statistical Functions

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

## Practice
Split full names into first and last names, then count how many start with A.

---

**Next:** [Data Analysis and Pivot Tables](../06-Data-Analysis-and-Pivot-Tables/README.md)
