
### Query1 : Dynamic XPATH Query exmpale
Below code give some example of XPATH code to query xml document.

<details>
<summary>Show Code</summary>

```Tsql
declare @mystring varchar(max), @xml xml
set @mystring = 
'<?xml version="1.0" encoding="UTF-8"?>
<bookstore>
<book>
  <title lang="en" type = "1">Harry Potter</title>
  <price name="Hpp">29.99</price>
</book>
<book>
  <title lang="en" type = "2" >Learning XML</title>
  <price name="xmllearn">39.95</price>
</book>
</bookstore>
'


SELECT @xml= CONVERT(XML, @mystring)


select 
x.value('*[1]','varchar(100)')				as AllFirstElements			-- dynamic no name required
,x.value('(*)[1]','varchar(100)')			as AllFirstElementAttribute
,x.value('title[1]','varchar(100)')			as AllFirstElementsWithName
,x.value('(title/@type)[1]','varchar(100)')             as AllFirstElementAttribute
,x.value('(*/@*)[2]','varchar(100)')		        as AllFirstElementAttribute

,x.value('*[2]','varchar(100)')				as AllSecondElements		-- dynamic no name required
,x.value('price[1]','varchar(100)')			as AllSecondElementsWithName
,x.value('(price/@name)[1]','varchar(100)')             as AllSecondElementAttribute
,x.value('(*/@*)[3]','varchar(100)')		        as AllSecondElementAttribute

,x.value('(*/@*)[1]','varchar(100)')		        as AllFirstElementAttribute

from @xml.nodes('//book') as t(x)

```
</details>



### Query2: SSIS package- get Connection details
Below code shows how to query a SSIS package to get connection details.

<details>
<summary>Show Code</summary>

```Tsql
declare @xml xml, @ssispkg varchar(1000)
--set @ssispkg = 'D:\GitHub_Repo\SQL_BI\CA_ProjectSupport\SSIS_01\LoadCheck_Core-SunSystem (1).dtsx'
;WITH XMLNAMESPACES ('www.microsoft.com/SqlServer/Dts' AS DTS) 
SELECT @xml = CONVERT(XML, BulkColumn) FROM OPENROWSET(BULK 'D:\GitHub_Repo\SQL_BI\CA_ProjectSupport\SSIS_01\LoadCheck_Core-SunSystem (1).dtsx', SINGLE_BLOB) as x
--Alle Executables
SELECT 
concat(a.value('@*:ObjectName[1]','varchar(100)'),'.dtsx') as packagename
,Y.value('@*:CreationName[1]', 'varchar(100)') as fileType
,Y.value('(@*:ObjectName)[1]','varchar(100)') as ConnectionName
,Y.value('(*:PropertyExpression/@*:Name)[1]','nvarchar(max)')							as PropertyType
,Y.value('(*:PropertyExpression) [1]','nvarchar(max)')						as ConnectionParameters
,Y.value('(*:ObjectData/*:ConnectionManager/@*:ConnectionString)[1]','nvarchar(max)')	as ConnectionString

FROM   @xml.nodes('//*:ConnectionManagers/*:ConnectionManager') t(Y)
cross apply @xml.nodes('/*:Executable') m(a)

```
</details>

<details>
<summary> Dynamic Code - Pass variable to OPENROWSET</summary>

```Tsql

declare  @ssispkg varchar(1000),@sql varchar(max)
set @ssispkg = 'D:\GitHub_Repo\SQL_BI\CA_ProjectSupport\SSIS_01\LoadCheck_Core-SunSystem (1).dtsx'


set @sql = '
DECLARE @xml xml
;WITH XMLNAMESPACES (''www.microsoft.com/SqlServer/Dts'' AS DTS) 
SELECT @xml = CONVERT(XML, BulkColumn) FROM OPENROWSET(BULK '''+@ssispkg+''', SINGLE_BLOB) as x

SELECT 
concat(a.value(''@*:ObjectName[1]'',''varchar(100)''),''.dtsx'') as packagename
,Y.value(''@*:CreationName[1]'', ''varchar(100)'') as fileType
,Y.value(''(@*:ObjectName)[1]'',''varchar(100)'') as ConnectionName
,Y.value(''(*:PropertyExpression/@*:Name)[1]'',''nvarchar(max)'')							as PropertyType
,Y.value(''(*:PropertyExpression) [1]'',''nvarchar(max)'')						as ConnectionParameters
,Y.value(''(*:ObjectData/*:ConnectionManager/@*:ConnectionString)[1]'',''nvarchar(max)'')	as ConnectionString

FROM   @xml.nodes(''//*:ConnectionManagers/*:ConnectionManager'') t(Y)
cross apply @xml.nodes(''/*:Executable'') m(a)
'

--print @sql

exec (@sql)
```
</details>