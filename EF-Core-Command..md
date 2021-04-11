## Migration command
* Command for generating Migrate cs file.
`dotnet ef migrations add TestMigration --context OrderDBContext`             
* Command for updating in sql server.
`dotnet ef database update --context OrderDBContext`



## When database table is changed
`Scaffold-DbContext "<ConnectionString>" Microsoft.EntityFrameworkCore.SqlServer -t <tablename> -f`