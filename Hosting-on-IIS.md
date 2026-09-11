# Hosting on IIS

This app has two independently deployable pieces, and on IIS they're set up as two separate sites (or a site plus a sub-site/binding):

- **Backend** (`backend/EasyQueries.Api`) — an ASP.NET Core app, hosted via the **ASP.NET Core Module** (ANCM) in IIS.
- **Frontend** (`frontend`) — a static single-page app (plain HTML/CSS/JS after building), hosted as an ordinary static IIS site. It talks to the backend over HTTP from the browser, so it needs CORS to be allowed on the backend.

If you'd rather avoid CORS entirely by serving both from one origin, see [Alternative: single-origin deployment](#alternative-single-origin-deployment) at the bottom — that requires a small code change that isn't part of the app as it stands today.

## Prerequisites on the IIS server

- **IIS** with the "Web Server (IIS)" role installed, including the Static Content feature (needed to serve the frontend's built files).
- **.NET 10 Hosting Bundle** installed on the server — this is what registers the ASP.NET Core Module with IIS. Get it from the [.NET download page](https://dotnet.microsoft.com/download) ("Hosting Bundle" under ASP.NET Core Runtime, not just the SDK). After installing it, restart IIS entirely (`iisreset`) — a plain app pool recycle isn't enough, since the module registers at the IIS level.
- Network/firewall access from the IIS server to your SQL Server instance.
- If the connection string uses `Integrated Security=True` (as in the default setup — see [Setup](Setup)), the IIS application pool needs to run as an identity that has a SQL Server login. The default `ApplicationPoolIdentity` almost never has this — you'll typically want to run the pool as a domain service account that's been granted access in SQL Server.

## 1. Publish and deploy the backend

From the repo, build a release output:

```bash
dotnet publish backend/EasyQueries.Api -c Release -o C:\inetpub\easy-queries-api
```

Before (or after) publishing, make sure the deployed folder has an `appsettings.Production.json` with your real settings — the committed `appsettings.json` only has placeholder values (see [Setup](Setup)), and `appsettings.Development.json` shouldn't be what you ship to a server:

```json
{
  "ConnectionStrings": {
    "database": "Server=your-prod-server;Database=YourDefaultDatabase;Integrated Security=True;Encrypt=True;MultipleActiveResultSets=True"
  },
  "DataDirectory": "D:/EasyQueriesData"
}
```

A couple of things specific to a published/IIS deployment:

- **`DataDirectory` needs to be an absolute path here.** The default (`../../data`, relative to the project folder) assumes the dev repo layout with `backend/EasyQueries.Api` two levels under the repo root — that layout doesn't exist in a published output folder. Point it at wherever you've placed your `favorites.json` and `queries/*.sql` on the server instead (see [Setup](Setup) and [Writing SQL Queries](Writing-SQL-Queries) for what goes in there).
- `dotnet publish` for a Web SDK project automatically generates a `web.config` in the output folder that wires up the ASP.NET Core Module. You shouldn't need to write one by hand — just confirm it's there after publishing.

### Create the IIS site

1. **Application pool**: create a new one (e.g. `EasyQueriesApi`), with **.NET CLR version = "No Managed Code"** — ASP.NET Core doesn't run through the classic CLR pipeline, so this setting is required, not optional.
2. **Site**: point it at `C:\inetpub\easy-queries-api`, bind it to whatever port/hostname you want the API reachable on (e.g. `https://easyqueries-api.internal`).
3. Grant the app pool identity **read access** to the published folder and to the `DataDirectory` folder.
4. If using integrated SQL auth, grant that same identity a login in SQL Server with the permissions the queries need.

## 2. Build and deploy the frontend

The frontend currently has its backend URL hardcoded (`const API_BASE = 'http://localhost:5052'` in `frontend/src/App.jsx`), which is fine for local dev but needs to point at wherever you hosted the backend in step 1. Update that constant to your backend's real URL, then build:

```bash
cd frontend
npm install
npm run build
```

This produces static output in `frontend/dist`. Copy that folder's contents (not the folder itself) to somewhere like `C:\inetpub\easy-queries-web`.

### Create the IIS site

1. **Site**: point it at `C:\inetpub\easy-queries-web`, bind it to your desired port/hostname (e.g. `https://easyqueries.internal`). No special application pool settings are needed here — it's just static files, so the pool can even be "No Managed Code" with the default IIS static file handler.
2. Make sure `index.html` is registered as a default document (IIS does this out of the box).
3. This app has no client-side routing (it's a single page, no react-router), so there's no need for a URL Rewrite fallback rule to `index.html` for deep links.

## 3. Allow the frontend's origin in the backend's CORS policy

The backend's CORS policy is currently hardcoded in `backend/EasyQueries.Api/Program.cs`:

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Frontend", policy =>
    {
        policy.WithOrigins("http://localhost:5173")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});
```

Change `"http://localhost:5173"` to your frontend's actual deployed URL (e.g. `"https://easyqueries.internal"`), then republish the backend (step 1). Without this, the browser will block every request from the deployed frontend to the deployed backend with a CORS error, even though both are reachable.

## 4. Verify

- Browse directly to `https://<backend-host>/api/databases` — you should get back a JSON array.
- Browse to the frontend site — it should load, the database dropdown should populate, and executing a query should return results.

## Troubleshooting

- **HTTP 502.5 / "ANCM failed to start within startup time limit"** — the .NET Hosting Bundle isn't installed, or IIS wasn't restarted (`iisreset`) after installing it.
- **CORS error in the browser console** — the frontend's origin doesn't match what's in `Program.cs`'s CORS policy. Double-check scheme (`http` vs `https`), hostname, and port all match exactly, then republish the backend.
- **SQL login failures** — the app pool's identity doesn't have a SQL Server login. Either switch the pool to run as a domain service account that does, or move to SQL authentication in the connection string.
- **Queries or databases don't show up** — `DataDirectory` isn't pointing at a real folder on the server, or the app pool identity can't read it.

## Alternative: single-origin deployment

If you'd rather not deal with CORS and separate sites at all, you could have the backend serve the built frontend directly (via `app.UseStaticFiles()` / `app.UseDefaultFiles()` pointed at the frontend's `dist` output, copied into the backend's `wwwroot`), and host it as a single IIS site. Everything would then be same-origin, and the CORS policy in `Program.cs` could be removed entirely. This isn't how the project is currently wired up — it would need that static-file-serving code added to `Program.cs` — but it's a reasonable direction if you outgrow the two-site setup described above.
