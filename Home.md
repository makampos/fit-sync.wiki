Welcome to the FitSync Wiki!

Running Migrations

At **FitSync.Infrastructure** folder:

```bash
dotnet ef migrations add InitialCreate --context FitSyncDbContext --project FitSync.Infrastructure --startup-project FitSync.API
```


