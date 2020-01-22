
***

### Example 1 : Output Values from Dynamic SQL
The below code gets the value generated within the dynamic sql query and outputs to external variable.
```Tsql
DECLARE @myValue int, @sql NVARCHAR(100)
SET @sql = 'SELECT @CodeValue = 10'
EXEC sp_executesql @sql, N'@CodeValue int OUTPUT', @CodeValue = @myValue OUTPUT;
SELECT @myValue;
```

***
