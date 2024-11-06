Welcome to the FitSync Wiki!

Running Migrations

At **root** folder of the project:

```bash
dotnet ef migrations add InitialCreate --context FitSyncDbContext --project FitSync.Infrastructure --startup-project FitSync.API
```


Running the Application

at **FitSync.Infrastructure** folder run 

```bash 
docker compose up -d
```
The containers will start, and you can run the project by selecting the FitSync.API and click run.