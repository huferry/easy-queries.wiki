# Aspire and Azure Container Apps

This page covers using [.NET Aspire](https://learn.microsoft.com/dotnet/aspire/get-started/aspire-overview) with this project. Aspire is *not* used by the project today — nothing here is set up in the repo yet — this describes what adding it would look like and whether it's worth doing, as an alternative to the plain local setup in [Setup](Setup) and the on-prem deployment in [Hosting on IIS](Hosting-on-IIS).

## What Aspire actually is

Aspire is Microsoft's tooling for building and running apps made of multiple services. It has two, fairly separate, halves:

1. **A local orchestrator.** You add one extra project — an "AppHost" — that declares every piece of your app (an API, a frontend, a database, a cache, whatever). Running the AppHost starts all of them together, wires them up to find each other automatically, and opens a dashboard showing live logs, traces, and metrics from every service in one place.
2. **A cloud deployment pipeline**, built around containers. Its primary supported target is **Azure Container Apps**, deployed via the Azure Developer CLI (`azd`) — it builds a container image per service, provisions the Azure resources, and deploys.

These two halves are independent: you can use the local orchestrator without ever deploying to Azure, and you don't have to use Aspire's own deployment pipeline just because you used its orchestrator locally.

## Option 1: Aspire for local development only

Instead of running `dotnet run` in one terminal and `npm run dev` in another (as described in [Setup](Setup)), an AppHost project could start both with a single command.

This would mean adding a new project, e.g. `apphost/EasyQueries.AppHost`, referencing `Aspire.Hosting.AppHost` and `Aspire.Hosting.NodeJs` (the frontend is a Vite app, not a .NET project, so it's launched via Aspire's generic Node.js process integration rather than the project-reference integration used for the API):

```csharp
var builder = DistributedApplication.CreateBuilder(args);

var api = builder.AddProject<Projects.EasyQueries_Api>("api");

builder.AddNpmApp("frontend", "../frontend", "dev")
       .WithReference(api)
       .WithExternalHttpEndpoints();

builder.Build().Run();
```

Running this AppHost starts the backend, starts `npm run dev` for the frontend, and opens the Aspire dashboard (a local web UI) with structured logs and traces from both.

**A real caveat worth knowing before doing this:** Aspire's `WithReference(...)` service discovery is designed for server-to-server calls (one .NET service calling another over `HttpClient`), where it injects environment variables the receiving service's config system understands. It does **not** automatically reach into browser-side JavaScript. This frontend currently hardcodes its backend URL as `const API_BASE = 'http://localhost:5052'` in `src/App.jsx` — Aspire wouldn't rewrite that for you. To actually benefit from Aspire here, you'd still need to change the frontend to read the backend URL from a Vite environment variable (e.g. `import.meta.env.VITE_API_BASE_URL`) and have the AppHost pass that in explicitly, rather than relying on the automatic discovery format meant for .NET-to-.NET calls.

Given that caveat, the honest value of this option for a two-service, two-terminal app like this one is mostly the unified dashboard and one-command startup — nice-to-haves, not something the app is currently missing in a way that blocks anyone.

## Option 2: deploying to Azure Container Apps via `azd`

If you want to run this in Azure instead of on a Windows Server/IIS, Aspire's deployment pipeline is the more common path for that, but it changes several assumptions the current setup makes:

- **Prerequisites**: an Azure subscription, the [Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd) (`azd`), and the AppHost project from Option 1 (the deployment pipeline is driven by it).
- **`azd init`** in the repo (pointed at the AppHost project), then **`azd up`** — this builds a container image for the API (using .NET's built-in container publishing, no Dockerfile needed) and for the frontend, provisions an Azure Container Apps environment, and deploys both with a public URL.
- **Configuration moves from `appsettings.*.json` files to environment variables / Azure secrets.** There's no server filesystem to drop an `appsettings.Production.json` onto anymore — the connection string would instead be set as a Container Apps secret/environment variable.
- **`DataDirectory` needs real thought.** Container Apps instances don't have a persistent local disk by default. Your `data/favorites.json` and `data/queries/*.sql` files would either need to be:
  - baked into the container image at build time (simplest, but means a rebuild-and-redeploy every time you add or edit a query), or
  - served from a mounted **Azure Files share** (works, but is extra setup you don't need with a plain filesystem folder on a Windows Server).
- **CORS still applies.** The frontend and API get separate container app URLs by default, so the same `Program.cs` CORS policy change described in [Hosting on IIS](Hosting-on-IIS) (pointing `WithOrigins(...)` at the real frontend URL) is still needed here.

## Should you actually do this?

- If you're staying on a Windows Server/on-prem setup, [Hosting on IIS](Hosting-on-IIS) is simpler and requires no new projects or Azure account — stick with that.
- If you're specifically looking to move this to Azure, Option 2 is the natural path, but budget time for the `DataDirectory`/container-filesystem question above — it's the one part of this app's design that doesn't map cleanly onto a container.
- Option 1 (Aspire just for local dev) is a "nice to have" you can add at any time independent of where you deploy — it doesn't commit you to Option 2.
