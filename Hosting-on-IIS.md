# Hosting on IIS

This app has two independently deployable pieces, and on IIS they're set up as two separate sites (or a site plus a sub-site/binding):

- **Backend** (`backend/EasyQueries.Api`) — an ASP.NET Core app, hosted via the **ASP.NET Core Module** (ANCM) in IIS.
- **Frontend** (`frontend`) — a static single-page app (plain HTML/CSS/JS after building), hosted as an ordinary static IIS site. It talks to the backend over HTTP from the browser, so it needs CORS to be allowed on the backend.

If you'd rather avoid CORS entirely by serving both from one origin, see [Alternative: single-origin deployment](#alternative-single-origin-deployment-backend-serves-the-frontend) at the bottom — that requires a small code change that isn't part of the app as it stands today.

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

## Alternative: single-origin deployment (backend serves the frontend)

Everything above treats the backend and frontend as two independently deployable pieces, on two IIS sites, talking cross-origin. If you'd rather have just **one** deployable and **one** IIS site — no CORS, no second site to keep in sync — the backend can serve the frontend's built files itself, the same way a lot of small full-stack .NET apps are shipped.

This is not how the project is wired up today. Getting there needs three changes: a small `Program.cs` change, a build/copy step for the frontend, and a tweak to how the frontend calls the API. None of this is large, but it's worth understanding before you commit to it — see [Tradeoffs](#tradeoffs) at the end of this section.

### 1. Serve static files from the backend

Add static-file serving to `backend/EasyQueries.Api/Program.cs`, near the top of the middleware pipeline (before the endpoint mappings):

```csharp
app.UseDefaultFiles();
app.UseStaticFiles();
```

- `UseDefaultFiles()` makes a request for `/` serve `wwwroot/index.html`.
- `UseStaticFiles()` serves everything else `wwwroot` contains — the built JS/CSS bundles and any other assets Vite produced.

Because this app is a single page with no client-side routing (no react-router), that's the whole story — there's no need for the `MapFallbackToFile("index.html")` catch-all that SPA-with-routing tutorials usually tell you to add. The only routes that exist are the API's own (`/api/queries`, `/api/databases`, `/api/queries/execute`) and everything else falls through to static files.

### 2. Get the frontend's build output into `wwwroot`

`npm run build` produces `frontend/dist`. That needs to end up as the contents of `backend/EasyQueries.Api/wwwroot` before you `dotnet publish` — the Web SDK automatically includes whatever's in `wwwroot` in the publish output, so once it's there, publishing "just works."

Two ways to get it there:

- **Manually**, as a step in your release process: run `npm run build` in `frontend`, then copy the contents of `frontend/dist` into `backend/EasyQueries.Api/wwwroot` (creating that folder if it doesn't exist) before running `dotnet publish`.
- **Automated**, by adding an MSBuild target to `EasyQueries.Api.csproj` that runs `npm run build` and copies the output as part of the build/publish process, so a single `dotnet publish` does both. This is more convenient but is itself a small amount of MSBuild XML to write and maintain — reasonable if you'll be publishing often, probably not worth it for occasional deploys.

### 3. Make the frontend's API calls relative

The frontend currently hardcodes an absolute backend URL:

```js
const API_BASE = 'http://localhost:5052'
```

Once the backend serves the frontend itself, requests should go to a **relative** path (`/api/queries`, etc.) so they resolve against whatever origin the page was actually loaded from — you don't want a production build still pointing at `localhost:5052`. But local development (`npm run dev` on port 5173, backend separately on port 5052) still needs the absolute URL, since those really are two different origins at dev time. Vite's built-in `import.meta.env.DEV` flag (true under `npm run dev`, false in a production build) lets both cases coexist in the same source file:

```js
const API_BASE = import.meta.env.DEV ? 'http://localhost:5052' : ''
```

With `API_BASE` as `''`, a fetch like `` `${API_BASE}/api/queries` `` becomes just `/api/queries` — relative to the page's own origin, which is exactly what you want once the backend is serving the page.

Keep the existing CORS policy in `Program.cs` as-is for this to keep working — it's still needed for `npm run dev`'s cross-origin requests to the locally-running backend. It simply becomes unused in production, since production requests are same-origin and never hit the CORS check at all.

### 4. Deploy as a single IIS site

With the above in place, deployment collapses to the backend's steps only:

1. Build the frontend and get its output into `backend/EasyQueries.Api/wwwroot` (step 2 above).
2. `dotnet publish backend/EasyQueries.Api -c Release -o C:\inetpub\easy-queries` — the publish output now contains the API *and* the frontend's static files.
3. Create **one** IIS site/application pool (following [Create the IIS site](#create-the-iis-site) above), pointed at that single output folder.
4. Browsing to the site's root now serves the app's UI; `/api/*` under that same site serves the API. There's no second site, and no CORS origin to configure — the "3. Allow the frontend's origin in the backend's CORS policy" step above is no longer needed for production traffic (though the policy can stay in the code for local dev, as noted above).

### Tradeoffs

- **One artifact, one release cadence.** Any frontend-only change now requires rebuilding and republishing the backend too, and vice versa. If you want the frontend and backend to ship independently (e.g. different people/schedules own them), the two-site setup described in the rest of this page is a better fit.
- **Easy to forget the rebuild step.** `wwwroot` is a snapshot of whatever `frontend/dist` looked like the last time someone copied it in — if that's forgotten before a publish, you'll ship stale frontend code with no error or warning.
- In exchange, you get one less moving part in production: no CORS configuration to get wrong, and one IIS site instead of two to provision and monitor.
