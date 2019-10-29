puck supports both Postgresql and Mysql as well as SQL Server and Sqlite.

there are some changes you need to make though.

for Postgres, comment out the SQL Server block in `ConfigureServices` (in `Startup.cs`). then uncomment the Postgres block:
```cs
/* POSTGRES */
services.AddEntityFrameworkNpgsql().AddDbContext<PuckContext>(options =>
   options.UseNpgsql(
       Configuration.GetConnectionString("DefaultConnection"))
       , optionsLifetime: ServiceLifetime.Transient);
```

for mysql, uncomment the Mysql block:
```cs
/* MYSQL */
services.AddEntityFrameworkMySql().AddDbContext<PuckContext>(options =>
   options.UseMySql(
       Configuration.GetConnectionString("DefaultConnection"))
       , optionsLifetime: ServiceLifetime.Transient);
```

the final thing to do is delete the migrations in the `core` projects `Migrations` folder including the `PuckContextModelSnapshot.cs`. these migrations were created for SQL Server so they won't work with different providers. This is only a temporary solution and moving forward the project will aim to maintain migrations for all providers.

you will then need to add an initial migration by typing the following in the package manager console:
```
add-migration initial -Context PuckContext
```
this will generate the sql to create the database schema using provider/database specific sql.

you can then either run the app, and the migration will be applied in code or run the migration manually from the package manager console:
```
update-database -Context PuckContext
```