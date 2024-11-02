Welcome to the FitSync Wiki!

Running Migrations

At **root** folder of the project:

```bash
dotnet ef migrations add InitialCreate --context FitSyncDbContext --project FitSync.Infrastructure --startup-project FitSync.API
```


