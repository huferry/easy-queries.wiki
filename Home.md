# Easy Quries

Easy Quries is a small internal tool for browsing a curated set of predefined SQL queries and running them against a chosen SQL Server database, without needing SSMS or direct database access for routine, read-only lookups.

## What it does

- **Pick a database.** A dropdown lists your "favorite" databases by default (a short curated list), so you're not scrolling through every database on the server.
- **Pick a query.** The query list is automatically filtered to only show queries that apply to the selected database — a query can target one specific database, or a wildcard pattern that matches a whole family of similarly-shaped databases (e.g. one query definition that works across every customer's copy of the same schema).
- **Fill in optional filters.** Each query can define its own set of filter fields (declared right in the `.sql` file — see the [Writing SQL Queries](Writing-SQL-Queries) page). Only the filters you actually fill in get applied; the rest are left out of the `WHERE` clause entirely.
- **Cap the result size.** A "max results" field (defaulting to 500) controls the `TOP (n)` applied to the query, so you don't accidentally pull back a huge table.
- **Run it and inspect the result.** Results are shown in a sortable table (click a column header to sort ascending/descending/off), with each column labeled by its SQL type. Click any cell to copy its value to the clipboard. Hover the little icon in the "Result" panel's header to see the exact SQL statement that was executed, WHERE clause and all.
- **Light/dark mode**, remembered per browser.

## Who writes the queries

Queries live as plain `.sql` files with a bit of metadata in SQL comments — no code changes needed to add a new query, just drop a file in the right folder. See [Writing SQL Queries](Writing-SQL-Queries) for the full syntax and worked examples.

## Pages

- [Setup](Setup) — installing prerequisites, configuring the connection string, setting up the query data folder, and running the app.
- [Writing SQL Queries](Writing-SQL-Queries) — the `.sql` file format, filter syntax, and extensive examples.
- [Hosting on IIS](Hosting-on-IIS) — publishing and deploying the backend and frontend to IIS as two independent sites.
- [Single-Origin Deployment](Single-Origin-Deployment) — deploying as one IIS site with the backend serving the frontend, including the automated `install-single-origin.ps1` script.
- [Aspire and Azure Container Apps](Aspire-and-Azure-Container-Apps) — what .NET Aspire is, and what using it for local orchestration or Azure deployment would involve.
