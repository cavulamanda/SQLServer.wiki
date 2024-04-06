
### Query1 : Dynamic XPATH Query exmpale
below code is useful to query XML document 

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