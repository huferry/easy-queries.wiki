# Single-Origin Deployment

The backend can serve the frontend's built files itself — one IIS site, one published output, no CORS. This is built into the app today:

- `Program.cs` calls `UseDefaultFiles()` / `UseStaticFiles()`, serving whatever's in `wwwroot`.
- The frontend's `API_BASE` (`src/App.jsx`) is `http://localhost:5052` under `npm run dev`, but resolves to a relative path (`''`) in a production build (`npm run build`), via Vite's `import.meta.env.DEV` flag — so a production build's API calls are same-origin wherever it's hosted.

This page covers the automated script that deploys this way, and what to do by hand if you'd rather not use it. See [Hosting on IIS](Hosting-on-IIS) for the alternative two-site, CORS-based approach instead.

## Automated: `install-single-origin.ps1`

Run `install-single-origin.ps1` (repo root) **as Administrator**, on the target IIS server, with the .NET 10 SDK and Node.js/npm on PATH.

It prompts for:

| Prompt | Default |
|---|---|
| SQL Server connection string | *(required, no default)* |
| Application pool name | `Easy-Queries` |
| Where to put the published app | `D:\easy-queries\app` |
| Binding host name | *(blank = no host header)* |
| Where the data files live | `D:\easy-queries\data` |
| Password for the account running the script | *(prompted via a credential dialog; username defaults to whoever's running the script)* |

What it then does, in order:

1. **Builds the frontend** (`npm install && npm run build`) and copies its output into `backend/EasyQueries.Api/wwwroot`.
2. **Stops the application pool first**, if it exists and is running, and waits until it's actually reported as stopped — otherwise a redeploy can fail with locked-file errors, since the running worker process still holds the old DLLs open.
3. **Publishes the backend** to the deploy path (`dotnet publish -c Release`), after confirming with you if that path already has content that's about to be replaced.
4. **Pins `ASPNETCORE_ENVIRONMENT=Production` explicitly in the generated `web.config`.** This matters more than it sounds: IIS worker processes inherit whatever `ASPNETCORE_ENVIRONMENT` happens to be set at the machine or user level on that box, and a machine that's ever run `dotnet run` locally often has it set to `Development` persistently. Without pinning it, the deployed app can silently pick up the wrong `appsettings` file.
5. **Removes any stray `appsettings.Development.json`** that `dotnet publish` might have copied along from the source checkout, so a developer's local connection string doesn't end up sitting on the server unused.
6. **Writes `appsettings.Production.json`** with the connection string and data directory you provided.
7. **Sets up the data directory** — reuses it as-is if it already has content, copies the local repo's `data/` folder in if the target is empty, or creates an empty skeleton (with a reminder to populate it — see [Setup](Setup) and [Writing SQL Queries](Writing-SQL-Queries)) if neither exists.
8. **Configures the IIS application pool**: creates it if missing, sets **.NET CLR version = "No Managed Code"**, and — importantly — sets its identity to **the account running the script** rather than leaving it as the default virtual `ApplicationPoolIdentity`. That virtual account has no real network credentials, so a connection string using `Integrated Security=True` shows up at SQL Server as `NT AUTHORITY\ANONYMOUS LOGON` and fails; running the pool as a real account fixes that (that account still needs an actual SQL Server login granted, same as always).
9. **Creates the IIS site**, or reuses one already pointed at the same physical path (e.g. the built-in "Default Web Site" if you kept the default deploy path), adding a host-header binding only if you supplied one.
10. **Starts the application pool back up**, once every prior step has succeeded — if anything above fails, the script stops immediately and the pool is left however it was, rather than coming back up half-configured.

It's written to be safe to re-run: running it again with the same answers updates the existing application pool and site in place instead of creating duplicates.

## Doing it by hand

If you'd rather not run the script — or you're deploying somewhere it can't reach — here's what it automates:

1. Build the frontend and drop its output into the backend's `wwwroot` before publishing:
   ```bash
   cd frontend
   npm install
   npm run build
   # copy the contents of frontend/dist into backend/EasyQueries.Api/wwwroot
   ```
2. `dotnet publish backend/EasyQueries.Api -c Release -o <deploy path>`
3. Create `appsettings.Production.json` in the deploy folder with your real connection string and an absolute `DataDirectory` (see [Setup](Setup)).
4. **Pin the environment explicitly** rather than trusting the server's ambient `ASPNETCORE_ENVIRONMENT` — add this inside the `<aspNetCore>` element of the generated `web.config`:
   ```xml
   <environmentVariables>
     <environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Production" />
   </environmentVariables>
   ```
5. Create the application pool with **.NET CLR version = "No Managed Code"**, and — if the connection string uses Integrated Security — set its identity to a real account (Advanced Settings → Identity → Custom account) instead of leaving it as `ApplicationPoolIdentity`, or SQL Server will see the connection as `NT AUTHORITY\ANONYMOUS LOGON`.
6. Point a site at the deploy folder, using that application pool, with whatever binding you need.

## Relationship to the other pages

- [Hosting on IIS](Hosting-on-IIS) documents the alternative two-site, CORS-based approach — pick that instead if you specifically want the frontend and backend to be independently deployable.
- [Aspire and Azure Container Apps](Aspire-and-Azure-Container-Apps) is a different alternative again, aimed at Azure/container hosting rather than IIS.
