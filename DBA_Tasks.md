All the DBA tasks are covered here

## 1.Hide other databases to the Users
```sql
DENY VIEW ANY DATABASE TO [PUBLIC]
```
## 2.Check the user server permissions
```sql
select * from sys.fn_my_permissions(null,'server')

select * from sys.fn_my_permissions('ca_projects','database')
```