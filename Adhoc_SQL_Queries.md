This page contains adhoc SQL queries

## 1. Split delimited text to columns

``` sql
DROP TABLE IF EXISTS #srctbl
CREATE TABLE #srctbl (ValueToSplit varchar(50))
INSERT INTO #srctbl
VALUES('a-b-c-1-')
,('--d-a-f')
,('--r-z-')
SELECT
a.ValueToSplit
,Val1 = ltrim(rtrim(CAST ('<x>'+ replace(a.ValueToSplit,'-','</x><x>')+'</x>' as xml).value('/x[1]','varchar(max)')))
,Val2 = ltrim(rtrim(CAST ('<x>'+ replace(a.ValueToSplit,'-','</x><x>')+'</x>' as xml).value('/x[2]','varchar(max)')))
,Val3 = ltrim(rtrim(CAST ('<x>'+ replace(a.ValueToSplit,'-','</x><x>')+'</x>' as xml).value('/x[3]','varchar(max)')))
,Val4 = ltrim(rtrim(CAST ('<x>'+ replace(a.ValueToSplit,'-','</x><x>')+'</x>' as xml).value('/x[4]','varchar(max)')))
,Val5 = ltrim(rtrim(CAST ('<x>'+ replace(a.ValueToSplit,'-','</x><x>')+'</x>' as xml).value('/x[5]','varchar(max)')))
FROM #srctbl a
```
**results**
| ValueToSplit | Val1 | Val2 | Val3 | Val4 | Val5 |
|--------------|------|------|------|------|------|
| a-b-c-1-     | a    | b    | c    | 1    |      |
| --d-a-f-     |      |      | d    | a    | f    |
| --r-z-       |      |      | r    | z    |      |