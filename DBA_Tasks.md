All the DBA tasks are covered here

## 1.Hide other databases to the Users
```sql
DENY VIEW ANY DATABASE TO [PUBLIC]
```
## 2.Check the user server permissions
```sql
select * from sys.fn_my_permissions(null,'server')

select * from sys.fn_my_permissions('ca_projects','database')

select * from sys.fn_my_permissions('vw_t1','object')
```

## 3.Execute as a specific user to check their permissions
```sql
execute as user= 'user1_DBOnly'
select user
select * from sys.fn_my_permissions('ca_projects','database')
revert --rollback to original user
select user
```
## 4. Revoke all permissions dynamically
```sql
EXEC sp_MSforeachtable @command1 = 'REVOKE SELECT on ? TO [Role] AS [dbo]'
```