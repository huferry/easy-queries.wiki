# Writing SQL Queries

Every `.sql` file under `data/queries/` becomes one entry in the app's query list. There's no code to touch — drop a file in, restart the backend (or just re-select the database in the UI, since the list is re-read on every request), and it shows up.

A query file is just... SQL, plus a handful of metadata lines written as SQL comments. This page covers the format in detail and then walks through several full examples.

## Metadata directives

| Directive | Example | Meaning |
|---|---|---|
| `-- #name: <label>` | `-- #name: Docked Ships` | The display name shown in the Queries list. Optional — defaults to the filename (without `.sql`) if omitted. |
| `-- #db: <pattern>` | `-- #db: Starport` or `-- #db: Starport_Colony*` | Which database name(s) this query applies to. `*` works as a wildcard. Repeat the line for multiple patterns. A query is only shown (and can only be executed) against a database whose name matches at least one pattern, case-insensitively. |
| `-- # [paramName] \| <clause>` | `-- # [captain] \| Captain like '[captain]%'` | Declares one optional filter. `paramName` is both the label shown in the UI and the placeholder token you can use inside `<clause>`. Repeat the line once per filter. |

Everything else in the file — the actual `SELECT ... FROM ...` — is the query body. Metadata lines are stripped out before the query is shown or executed; you can put them anywhere in the file (top, bottom, interleaved), though top-and-bottom (as in the examples below) reads most naturally.

## How filters are applied

- A filter only gets applied if the user actually typed something into it. Empty filters are silently skipped — they never generate an empty `AND x = ''`.
- When one or more filters are applied, the app adds `WHERE <clause1> AND <clause2> ...` to the end of the query — or `AND` instead of `WHERE` if the query body already contains a `WHERE` (see [Example 5](#example-5-a-query-that-already-has-a-where-clause) below).
- **Quoting is automatic and safe.** For each filter, the app looks at where `[paramName]` sits inside your `<clause>` template:
  - If it's already inside a quoted string literal in your template (like `'[captain]%'` in the LIKE example above), the typed value is substituted in as-is — no extra quotes are added, so your `%` wildcard or other literal characters around it are preserved.
  - Otherwise, if the typed value looks purely numeric, it's substituted unquoted (so a numeric/bit column comparison like `CrewCount = [crewCount]` becomes `CrewCount = 5`, not `CrewCount = '5'`).
  - Otherwise, it's wrapped in single quotes automatically (so `HullStatus = [hullStatus]` filled with `Damaged` becomes `HullStatus = 'Damaged'`).
  - In every case, any single quote in the typed value is escaped (doubled) first, so you can't break out of the generated SQL by typing a quote character into a filter box.
- **The "max results" field** in the UI controls a `TOP (n)` clause, which is added right after `SELECT` — or replaces one that's already there if your query body already has its own `TOP (...)`.
- **The database qualifier in your `FROM`/`JOIN` is stripped before execution.** You write `FROM [Starport].[dbo].[tblDockedShips]` for clarity and so the file works nicely if you ever open it directly against that database in SSMS — but at execution time the leading `[Starport].` part is removed, and the query actually runs against whichever database the user selected in the UI (with that database set as the connection's `Initial Catalog`). This is what makes a wildcard `#db` pattern like `Starport_Colony*` actually useful — the same query file runs correctly no matter which specific colony database it's pointed at.

## Example 1: a minimal query, no filters

The simplest possible query file — just a name, a database, and a `SELECT`.

`data/queries/docked-ships.sql`:

```sql
-- #name: Docked Ships
-- #db: Starport

SELECT [Id]
      ,[ShipName]
      ,[Captain]
      ,[Docked]
  FROM [Starport].[dbo].[tblDockedShips]
```

This shows up as "Docked Ships" whenever the `Starport` database is selected, with no filter inputs at all — just the "max results" field and the Execute button.

## Example 2: text and exact-match filters

Add a couple of filters by appending `-- # [name] | clause` lines. Here, `captain` does a prefix search, and `hullStatus` does an exact match:

`data/queries/docked-ships.sql`:

```sql
-- #name: Docked Ships
-- #db: Starport

SELECT [Id]
      ,[ShipName]
      ,[Captain]
      ,[HullStatus]
      ,[Docked]
  FROM [Starport].[dbo].[tblDockedShips]
-- # [captain] | Captain like '[captain]%'
-- # [hullStatus] | HullStatus = [hullStatus]
```

Typing `Kir` into "captain" and `Damaged` into "hullStatus" and clicking Execute runs:

```sql
SELECT [Id]
      ,[ShipName]
      ,[Captain]
      ,[HullStatus]
      ,[Docked]
  FROM [dbo].[tblDockedShips]
WHERE Captain like 'Kir%' AND HullStatus = 'Damaged'
```

(Note the `Starport.` qualifier is gone from the `FROM`, and `HullStatus` got single-quoted automatically even though the template didn't include quotes — because `Damaged` isn't numeric.)

Leaving "captain" empty and only filling "hullStatus" would instead produce just `WHERE HullStatus = 'Damaged'`.

## Example 3: a numeric/bit filter

Filters aren't limited to strings. A crew-count filter on a numeric column, and a docked/undocked filter on a bit column, both work without needing quotes in the template:

`data/queries/docked-ships.sql` (extending Example 2):

```sql
-- #name: Docked Ships
-- #db: Starport

SELECT [Id]
      ,[ShipName]
      ,[Captain]
      ,[CrewCount]
      ,[Docked]
  FROM [Starport].[dbo].[tblDockedShips]
-- # [captain] | Captain like '[captain]%'
-- # [minCrew] | CrewCount >= [minCrew]
-- # [docked] | Docked = [docked]
```

Filling "minCrew" with `12` and "docked" with `1` runs:

```sql
... WHERE CrewCount >= 12 AND Docked = 1
```

Both values are substituted unquoted because they're numeric — no manual casting needed.

## Example 4: a wildcard `#db` pattern for multi-tenant databases

Say every colony has its own database, all named `Starport_Colony_<name>`, all with the same `Colonist` table. One query file, using a wildcard pattern, covers all of them:

`data/queries/colonists.sql`:

```sql
-- #name: Colonists
-- #db: Starport_Colony*

SELECT [ColonistId]
      ,[FullName]
      ,[Occupation]
  FROM [Starport_Colony_Kepler].[cx].[Colonist]
-- # [fullName] | FullName like '[fullName]%'
-- # [occupation] | Occupation = [occupation]
```

This query shows up for `Starport_Colony_Kepler`, `Starport_Colony_Titan`, `Starport_Colony_Whatever` — any database whose name starts with `Starport_Colony`. It doesn't matter that the `FROM` is written against `Starport_Colony_Kepler` specifically: that qualifier is stripped before execution, and the query runs against whichever colony database was actually selected.

You can also list specific databases instead of (or alongside) a wildcard, by repeating `#db`:

```sql
-- #db: Starport_Colony_Kepler
-- #db: Starport_Colony_Titan
```

That would restrict the query to just those two named databases, with no wildcard match against any other colony.

## Example 5: a query that already has a `WHERE` clause

If your query body already filters on something fixed, applied filters get combined with `AND` instead of a fresh `WHERE`:

`data/queries/active-crew.sql`:

```sql
-- #name: Active Crew
-- #db: Starport

SELECT [CrewId]
      ,[FullName]
      ,[Rank]
  FROM [Starport].[dbo].[tblCrew]
 WHERE [Retired] = 0
-- # [rank] | [Rank] = [rank]
```

Filling in "rank" with `Ensign` runs:

```sql
... WHERE [Retired] = 0
AND [Rank] = 'Ensign'
```

## Example 6: commenting out columns

Since metadata lines are just recognized SQL comments, ordinary `--`-commented-out lines elsewhere in the file are left completely alone and passed straight through as part of the query — handy for temporarily disabling a column without deleting it:

`data/queries/cargo-manifest.sql`:

```sql
-- #name: Cargo Manifest
-- #db: Starport

SELECT [ManifestId]
      ,[ShipId]
      ,[ItemName]
      ,[Quantity]
--    ,[HazardClass]
--    ,[InsuredValue]
  FROM [Starport].[dbo].[tblCargoManifest]
-- # [itemName] | ItemName like '[itemName]%'
```

`HazardClass` and `InsuredValue` are simply left out of the result set — nothing special needs to happen for these lines; they're not `#name`/`#db`/`# [param] |`-shaped, so the parser just leaves them as part of the query text, and SQL Server itself skips over them as ordinary comments.
