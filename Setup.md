# Setup

Easy Quries has two parts you run separately:

- **`backend/EasyQueries.Api`** — .NET 10 minimal API. Talks to SQL Server and serves the query/database metadata and query results.
- **`frontend`** — React + Vite, styled with Bootstrap. The browser UI.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) (v20+) and npm
- Network access to a SQL Server instance, with a Windows/SQL login that has read access to whichever databases you want to query

## 1. Clone the repo

```bash
git clone git@github.com:huferry/easy-queries.git
cd easy-queries
```

## 2. Configure the connection string

The connection string is **not** committed to the repo. Create `backend/EasyQueries.Api/appsettings.Development.json` (it's git-ignored) with:

```json
{
  "ConnectionStrings": {
    "database": "Server=your-server;Database=YourDefaultDatabase;Integrated Security=True;Encrypt=True;MultipleActiveResultSets=True"
  }
}
```

Notes:

- The `Database=` part of this connection string is only used as the *initial* catalog when the process starts up. Every actual query execution reconnects with `Initial Catalog` set to whichever database the user picked in the dropdown — so this connection string really just needs to point at the right *server*.
- `appsettings.json` (the file that **is** committed) has a placeholder version of this block with obviously-fake values, purely so the expected shape is documented in source control. Don't put real credentials there.

## 3. Set up the query data folder

The list of favorite databases and the query definitions themselves also live outside source control, in a `data/` folder — this content tends to be specific to your environment/customers, so it's git-ignored. Create it at the repo root:

```
data/
  favorites.json
  queries/
    <any-name>.sql
    <any-name>.sql
    ...
```

- **`favorites.json`** — a plain JSON array of database names to show in the dropdown by default, e.g. `["Starport", "Starport_Colony_Kepler"]`.
- **`queries/*.sql`** — one file per query. See [Writing SQL Queries](Writing-SQL-Queries) for the full format and examples.

By default the API looks for this folder two levels up from the backend project folder (`backend/EasyQueries.Api/../../data`, i.e. `<repo-root>/data`). If you'd rather keep it somewhere else entirely (a shared network location, outside the repo checkout, etc.), point `DataDirectory` at it in `appsettings.json` or `appsettings.Development.json`:

```json
{
  "DataDirectory": "D:/shared/easy-queries-data"
}
```

`DataDirectory` can be an absolute path, or a path relative to the backend project folder.

## 4. Run the backend

From `backend/EasyQueries.Api`:

```bash
dotnet run
```

By default it listens on `http://localhost:5052`.

## 5. Run the frontend

From `frontend`, in a separate terminal:

```bash
npm install
npm run dev
```

Then open `http://localhost:5173` in your browser.

Start the backend first (or at least before loading the page) — the frontend fetches the database and query lists from it on load. The frontend's CORS policy on the backend is currently hardcoded to allow `http://localhost:5173`, so if you run the dev server on a different port you'll need to update that in `Program.cs`.
