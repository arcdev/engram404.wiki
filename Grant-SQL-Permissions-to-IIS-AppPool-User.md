originally posted 2017-11-25 at https://engram404.net/grant-sql-permissions-to-iis-apppool-user/

Really, I’m just tired of looking for this repeatedly…

When you create a new AppPool in IIS, by default, it uses an **Identity** of ApplicationPoolIdentity.  
This actual creates a local Windows users called `IIS AppPool\PoolName`.
For example, if you create an AppPool named **BelfastPool**, then the user name will be `IIS AppPool\BelfastPool`.

If it tries to access SQL Server, then you need to tell SQL Server to allow the AppPool user to have access.  
You’ll also need to add that SQL user to appropriate roles. (For developers, we’re lazy, so we can just use **db_owner**.)  
Here’s the T-SQL (for a database named `BelfastDB` and an AppPool named `BelfastPool`):

```sql
USE BelfastDB;
GO

CREATE LOGIN [IIS APPPOOL\BelfastPool] FROM WINDOWS;
CREATE USER BelfastPool FOR LOGIN [IIS APPPOOL\BelfastPool];
GO

ALTER ROLE [db_owner] ADD MEMBER [BelfastPool];
GO

-- or if you want to grant readonly permissions...
ALTER ROLE [db_datareader] ADD MEMBER [BelfastPool];
GO

-- and/or you want to add write permissions...
ALTER ROLE [db_datawriter] ADD MEMBER [BelfastPool];
GO
```

See Also
--------

[How to add the ApplicationPoolIdentity to a SQL Server Login](https://blogs.msdn.microsoft.com/ericparvin/2015/04/14/how-to-add-the-applicationpoolidentity-to-a-sql-server-login/)

PS – how to UNDO all of the above
---------------------------------
```sql
ALTER ROLE [db_datareader] DROP MEMBER [BelfastPool];
GO

ALTER ROLE [db_datawriter] DROP MEMBER [BelfastPool];
GO

ALTER ROLE [db_owner] DROP MEMBER [BelfastPool];
GO

DROP USER BelfastPool;
DROP LOGIN [IIS APPPOOL\BelfastPool];
GO
```