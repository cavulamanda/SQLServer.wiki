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



## 2. Generate Create External Table script dynamically

``` sql
create proc #getDDLTableCreate (@TableName varchar(50))
as 
BEGIN

DECLARE @sep NVARCHAR(max) = ', ';  -- or you can use CHAR(13)+CHAR(10)
SELECT

  @sep = concat('create external table ',quotename(table_schema),'.',quotename(Table_Name), '(',Char(10))
 + STUFF(
    (
	SELECT ',' + quotename(COLUMN_NAME)+' ' +case 
												when DATA_TYPE in ('char','nvarchar','varchar') then concat(data_type,'(',CHARACTER_MAXIMUM_LENGTH, ')') 
												when DATA_TYPE in ('decimal') then concat(data_type,'(',Numeric_precision,',',Numeric_scale, ')')
												else DATA_TYPE end+CHAR(10)
     FROM INFORMATION_SCHEMA.COLUMNS t2
     WHERE t1.table_name = t2.table_name
	 FOR XML PATH('')
    )
	, 1, 1, '')
	+CHAR(10)+')
	
	WITH(  DATA_SOURCE = sql_prod_db )
	
	;'
FROM information_schema.tables t1
where table_type = 'BASE TABLE' and Table_Name = @TableName
GROUP BY [table_schema],[table_Name]

exec (@sep)
print(@sep)
END

```