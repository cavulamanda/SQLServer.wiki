The below code is used for nested nodes:

```sql
declare @myxml xml  =(
SELECT[EmployeeKey] "@EmpID"
        
	,[FirstName]
      ,[LastName]
      ,[Title]
      ,[HireDate]
      ,[BirthDate]
      ,[LoginID]
      ,[EmailAddress] "Contact/Email"
	  ,[EmailAddress] "Contact/Email2"
      ,[Phone] "Contact/Phone"
      ,[MaritalStatus]
      
  FROM [AdventureWorksDW2017].[dbo].[DimEmployee]

  for xml path ('Employee'),root('Employees')
  )


--select 
--a2.query('./Contact')
--from @myxml.nodes('Employees/Employee') as t1(a2)




select 
a.query('.') "FirstName"
, a.value('(@EmpID)[1]','varchar(50)') as EmpID
--, a.value('(Employee/FirstName)[1]','varchar(50)')as FirstName
--, a.value('(./LastName)[1]','varchar(50)')as LastName
, a2.value('(./text())[1]','varchar(50)')
,a2.value('(Phone/text())[1]','varchar(50)')
,a2.value('local-name(.)','nvarchar(50)')
,a2.query('.')
from @myxml.nodes('Employees/Employee') as t(a)
outer apply t.a.nodes('Contact/*') as t1(a2)

```sql