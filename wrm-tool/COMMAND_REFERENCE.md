# WRM Command Reference

This file documents both the `wrm` CLI subcommands and the `.wrm` script syntax executed by `wrm build`.

It matches WRM 3.11.1.

---

## CLI Commands

The `wrm` CLI is invoked from a project root containing a `.wrm/` folder. When a command takes an optional `<script>`, it follows the same selection rule as `wrm build`: if no name is given, the single `.wrm` file in `./.wrm` (or `../.wrm`, `../../.wrm`) is used; otherwise the named script is required.

| Command | Description |
|---|---|
| `wrm init [<ProjectName>] [react\|coreui]` | Scaffolds `.wrm/<ProjectName>.wrm` and `.wrm/<ProjectName>.sql` starter files. `<ProjectName>` is optional — if omitted, the current folder name is used |
| `wrm build [<script>]` | Executes the build script — reads schema, generates models/controllers/components |
| `wrm run [<script>]` | Runs the generated API service via `dotnet run` |
| `wrm run api [<script>]` | Same as `wrm run` (explicit API target) |
| `wrm run mcp [<script>]` | Runs the generated MCP service via `dotnet run` |
| `wrm deploy [<target>]` | Runs `make-devcert.ps1` then `publish-<target>.ps1`. Default target is `docker` |
| `wrm test connection [<script>]` | Tests the database connection defined by the script |
| `wrm list <mode> [<script>]` | Lists `scripts\|config\|connection\|entities\|models\|ports\|templates\|tables\|features` |
| `wrm database` | Opens the connection in the selected script and shows its details |
| `wrm help [<topic>]` | Shows usage help (`init`, `build`, `run`, `deploy`, `test`, `list`) |

> ⚠️ **`run`, `deploy` and most `list` modes change the database.** They read the script first, which creates missing feature tables and executes its `DATABASE RUN` and `DATABASE SEED` files. With `SCHEMA <name> DROP` in the script they **drop that schema**. Only `test connection`, `database`, `list connection` and `list features` are free of this. Remove `DROP` once the reset build is done.

Global options: `-h` help, `-c` connection string, `-d` database engine, `-ns` namespace, `-v` verbose, `-k` wait for a key at the end.

### `wrm run` rules

The selected script must contain **at most one** of each of these phrases:

- `CREATE API SERVICE`
- `CREATE API CONTROLLERS`
- `CREATE MCP SERVICE`
- `CREATE MCP CONTROLLERS`

Plus, depending on the target:

- `wrm run` / `wrm run api` → exactly one `CREATE API SERVICE`
- `wrm run mcp` → exactly one `CREATE MCP SERVICE`

`CREATE API CONTROLLERS` alongside `CREATE API SERVICE` is fine. Two `CREATE API SERVICE` lines is not.

### `wrm deploy` targets

`wrm deploy <target>` runs the API project's `make-devcert.ps1` (in `<ProjectName>Api/Development/`), then invokes `publish-<target>.ps1` from the **solution-root** `Development/` folder. Default target is `docker`. The publish scripts and Docker assets live at the solution root (`<Solution>/Development/` and `<Solution>/Development/Docker/`):

| Target | Script | Purpose |
|---|---|---|
| `docker` | `publish-docker.ps1` | Full local Docker stack (API + Postgres) |
| `docker-api` | `publish-docker-api.ps1` | API container only (no DB) |
| `docker-mcp` | `publish-docker-mcp.ps1` | MCP service container |
| `docker-cloudflare` | `publish-docker-cloudflare.ps1` | API + Cloudflare tunnel |
| `docker-prod` | `publish-docker-prod.ps1` | Production Docker config |
| `docker-single` | `publish-docker-single.ps1` | Web app, API and PostgreSQL in one container. Only generated for some projects: see [SKILL.md](SKILL.md#docker-one-container) |
| `dotnet` | `publish-dotnet.ps1` | Plain `dotnet publish` self-contained build |

Any custom `publish-<name>.ps1` that you drop into the solution-root `Development/` folder is also dispatchable via `wrm deploy <name>`.

---

## .wrm Script Syntax

Complete syntax for all `.wrm` script commands. Write keywords in capitals. End every command with a semicolon. Comments use `--` or `//` (including inline).

---

## CREATE PROJECT

**Must be the first command in every .wrm script.** Defines project configuration.

```wrm
CREATE PROJECT <ProjectName>
    CONNECTION <POSTGRES|MYSQL|MSSQL|MARIADB|COSMOSDB> '<connection-string>'
    SCHEMA <name> [DROP]
    FEATURE SWAGGER
    FEATURE <SOFT|HARD> DELETE
    HTTP <port> HTTPS <port>
    APPID '<app-id>'
    VERSION '<version>'
    FEATURE <feature-name>
    FEATURE <feature-name> [OVERWRITE]
    PATH '<project-path>';
```

| Option | Required | Description |
|--------|----------|-------------|
| `FEATURE SWAGGER` | No | Explicitly enable Swagger/OpenAPI documentation (enabled by default) |
| `FEATURE NOSWAGGER` | No | Disable Swagger documentation |
| `FEATURE SOFT DELETE` | No | Mark records as deleted (is_deleted column) |
| `FEATURE HARD DELETE` | No | Permanently delete records. This is the default; do not write both |
| `CONNECTION` | Yes | Database connection string (see [Connection Strings](#connection-strings)) |
| `SCHEMA <name>` | No | Database schema name (Postgres) |
| `SCHEMA <name> DROP` | No | Drop and recreate the named schema before building — destroys **everything** in it, including your own tables. Use only for a first-run/reset build, never against a database with real data. It also runs on `wrm run`, `wrm deploy` and most `wrm list` modes, so remove `DROP` straight after the reset build. Without `DROP`, the schema (and anything already in it) is left alone. |
| `HTTP <port>` | No | HTTP port for the API service (default `5000`) |
| `HTTPS <port>` | No | HTTPS port for the API service (default `5001`) |
| `APPID '<id>'` | No | Application identifier |
| `VERSION '<ver>'` | No | Application version string |
| `FEATURE <name>` | No | Enable a feature (repeatable, see [FEATURES.md](FEATURES.md)) |
| `FEATURE <name> OVERWRITE` | No | Opt this feature's own tables into being dropped and recreated on this build (see below). Without it, a feature's tables are created only if absent — rebuilding never touches existing rows. |
| `PATH '<path>'` | No | Override default project output path |

### Feature tables: create-if-absent by default

Every `FEATURE` schema script (roles, permissions, entity config, attachments, messaging, etc.)
creates its tables with `CREATE TABLE IF NOT EXISTS` — enabling a feature, or rebuilding a project
that already has it, does **not** touch existing data. To force a specific feature's own tables to
be dropped and recreated from scratch (e.g. after hand-editing one of its columns), add `OVERWRITE`
after that feature on `CREATE PROJECT`:

```wrm
FEATURE ENTITYCONFIG OVERWRITE   -- drops and recreates entity_configs/entity_tags/entity_allowed_tags this build only
```

This is unrelated to `SCHEMA <name> DROP` above, which drops the *entire* schema (including your
own, non-feature tables) — `FEATURE ... OVERWRITE` only ever touches that one feature's own tables.

### Connection Strings

```wrm
-- PostgreSQL (recommended)
CONNECTION POSTGRES 'Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=MyProject'

-- MySQL
CONNECTION MYSQL 'Server=localhost;Database=mydb;User=user;Password=pass'

-- SQL Server
CONNECTION MSSQL 'Server=localhost;Database=mydb;User Id=user;Password=pass'

-- MariaDB
CONNECTION MARIADB 'Server=localhost;Database=mydb;User=user;Password=pass'

-- Cosmos DB
CONNECTION COSMOSDB '<cosmos-connection-string>'
```

Note: Port can also be specified as part of Host: `Host=localhost:5432`

---

## DATABASE RUN

Execute SQL script files against the connected database during the schema creation phase. Can be called multiple times for different scripts.

**When to use:** Use `DATABASE RUN` for scripts that create or modify table schemas, add constraints, or set up database structure that must exist before code generation.

**Execution timing:** DATABASE RUN scripts execute during the `CREATE MODELS` stage, after feature schemas are created but before code generation.

```wrm
DATABASE RUN '<path-to-sql-file>';
```

**Options:**
| Option | Description |
|--------|-------------|
| `'<path-to-sql-file>'` | Relative or absolute path to SQL script. Can be called multiple times. |

**Examples:**
```wrm
DATABASE RUN '.wrm/MyProject.sql';
DATABASE RUN 'sql/network.sql';
DATABASE RUN 'sql/geometry.sql';
DATABASE RUN 'sql/custom-functions.psql';
```

---

## DATABASE SEED

Execute SQL script files to populate the database with reference data or seed records. Runs AFTER all schema creation and code generation is complete. Can be called multiple times for different seed scripts.

**When to use:** Use `DATABASE SEED` for scripts that populate lookup tables (ENUMs), insert default records, or load initial data after the schema is fully established. This prevents conflicts with feature-generated seed data.

**Execution timing:** DATABASE SEED scripts execute at the very end of the build process, after all tables, features, and user schemas are created. This ensures they don't conflict with feature-generated seed data.

**Common use cases:**
- Seeding ENUM lookup tables with reference data
- Populating organisation hierarchies
- Loading default roles and permissions
- Inserting initial user data
- Setting up configuration records

```wrm
DATABASE SEED '<path-to-sql-file>';
```

**Options:**
| Option | Description |
|--------|-------------|
| `'<path-to-sql-file>'` | Relative or absolute path to SQL seed script. Can be called multiple times. |

**Examples:**
```wrm
-- Seed reference data after schema is complete
DATABASE SEED '.wrm/seed-enums.sql';
DATABASE SEED 'sql/seed-default-roles.sql';
DATABASE SEED 'sql/seed-organisations.sql';
DATABASE SEED 'sql/seed-permissions.sql';
```

**Important:** Seeds run AFTER all code generation and feature creation, avoiding conflicts with WRM-generated seed data (e.g., from the `AUTH` or `ORGANISATIONS` features).

---

## CREATE MODELS

Generate C# DbModel, DTO, Mapper, and Repository files for all database tables.

```wrm
CREATE MODELS [OVERWRITE] [CLEAR] [FORMAT] [PATH '<path>'];
```

| Option | Description |
|--------|-------------|
| `OVERWRITE` | Replace existing model/repository files |
| `CLEAR` | Remove old models and repositories before generating |
| `FORMAT` | Auto-format generated C# code |
| `PATH '<path>'` | Override output path for repositories |

---

## CREATE MODEL FLAT / TREE

Generate composite read-only models that join data from multiple tables.

```wrm
CREATE MODEL FLAT <ModelName> FROM <TableName> <WHERE|WITH> <SubTable1>, <SubTable2>, ...;
CREATE MODEL TREE <ModelName> FROM <TableName> <WHERE|WITH|EXPANDING|HAVING> <SubTable1>, <SubTable2>, ...;
```

| Keyword | Meaning |
|---------|---------|
| `FLAT` | Denormalised single-row model joining columns from related tables |
| `TREE` | Hierarchical model with nested sub-objects (uses Dapper multi-mapping) |
| `FROM` | The primary/source table |

### Choosing the join keyword

**FLAT — use `WHERE` or `WITH` only.** FK direction is detected automatically (forward: parent holds the reference; reverse: child holds the parent's ID), so the keyword controls only which rows are returned:

| Keyword | JOIN | Rows returned |
|---------|------|---------------|
| `WHERE` | INNER | only parents with a match |
| `WITH` | LEFT OUTER | all parents; child columns `null` where unmatched |

**TREE — the keyword must match the FK direction.** This is the most common source of errors:

| FK lives on | Keyword | JOIN | Output shape |
|---|---|---|---|
| the **child** (`bookings.camp_id → camps`) | `WHERE` | INNER | `List<ChildDto>`; only parents with ≥1 child |
| the **child** | `WITH` | LEFT OUTER | `List<ChildDto>`; all parents, empty list if none |
| the **parent** (`users.organisation_id → organisations`) | `EXPANDING` | LEFT OUTER | FK replaced by nested object; `null` if unmatched |
| the **parent** | `HAVING` | INNER | FK replaced by nested object; always non-null |

> ⚠️ `EXPANDING` and `HAVING` read the opposite way round to what the names suggest: `EXPANDING` is the permissive one (LEFT OUTER, nullable ref), `HAVING` is the filtered one (INNER).

If you use a child-side keyword on a TREE model whose FK is held by the parent, the build fails with `child table 'X' does not have FK column '<parent>_id'` — that message means the FK runs the other way, so switch to `EXPANDING`.

### Table naming

Sub-table names may be written either as the database table name (`user_roles`) or as the PascalCase model name (`UserRoles`); both resolve. Multi-word tables in PascalCase were rejected before v3.9.2.

Examples:
```wrm
-- Tree: camp with its nested bookings (bookings.camp_id -> camps, child holds the FK)
CREATE MODEL TREE Registrations FROM camps WITH bookings;

-- Flat: only camps that actually have bookings (INNER)
CREATE MODEL FLAT BookedCamps FROM camps WHERE bookings;

-- Flat: user joined with their organisation (users.organisation_id -> organisations);
-- FLAT auto-detects the direction, so WITH is correct here too
CREATE MODEL FLAT UserDetail FROM users WITH organisations;

-- Tree: star system with nested stars and planets (stars.star_system_id -> star_systems, child holds FK)
CREATE MODEL TREE StarSystemTree FROM star_systems WITH stars, planets;

-- Tree: submission with its user expanded to a nested object (submissions.user_id -> users, parent holds FK)
CREATE MODEL TREE SubmissionDetail FROM submissions EXPANDING users;
```

Name every sub-table: `ALL` is not accepted.

**Must appear after `CREATE MODELS`** since table metadata must be loaded first.

---

## CREATE API

Generate API controllers and service project structure. **At least one of `SERVICE` or `CONTROLLERS` must be specified** — `CREATE API;` alone is a parse error. Both may appear in the same command.

```wrm
CREATE API SERVICE [CONTROLLERS] [OVERWRITE] [CLEAR] [FORMAT] [BUILD] [SWAGGER|NOSWAGGER] [TIMINGS];
CREATE API CONTROLLERS [OVERWRITE] [CLEAR] [FORMAT] [BUILD] [PATH '<path>'] [ROUTE '<group>'] [TABLES <table1> <table2> ...];
```

| Option | Description |
|--------|-------------|
| `CONTROLLERS` | Generate per-entity REST controller and controller-service files |
| `SERVICE` | Scaffold the full API service project (Program.cs, appsettings.json, Docker, middleware, etc.) |
| `OVERWRITE` | Overwrite existing files without deleting anything first |
| `CLEAR` | **Behaviour depends on mode — see warning below** |
| `FORMAT` | Auto-format generated C# code |
| `BUILD` | Build the service project after generation |
| `SWAGGER` | `SERVICE` only. Override global setting: enable Swagger for this API |
| `NOSWAGGER` | `SERVICE` only. Override global setting: disable Swagger for this API |
| `TIMINGS` | `SERVICE` only. Log how long requests take |
| `PATH '<path>'` | `CONTROLLERS` only. Override output path for controllers |
| `ROUTE '<group>'` | `CONTROLLERS` only. Put the controllers under `api/<group>/` |
| `TABLES <t1> <t2> ...` | `CONTROLLERS` only. Generate only these tables. Separate names with spaces, and put this option last |

**`CLEAR` behaviour by mode:**

| Mode | What `CLEAR` deletes |
|------|----------------------|
| `CONTROLLERS CLEAR` | Only the `Controllers\` and `Services\` subfolders inside the API project. All other project files are left untouched. |
| `SERVICE CLEAR` | ⚠️ **The entire `{ProjectName}Api\` folder** — including any `.git` repository, all custom code, Docker config, middleware, and every file you have ever written or edited in that folder. |
| `SERVICE CONTROLLERS CLEAR` | Same as `SERVICE CLEAR` — the whole folder is deleted before scaffolding, then controllers are generated fresh. |

> ⚠️ **`CREATE API SERVICE CLEAR` is destructive and permanent.** It wipes the entire API project directory with no confirmation prompt — including any `.git` repository inside it, all code you have written or customised, all configuration, Docker files, and middleware. Back up or commit everything to a remote repository before using it. If you only want to remove stale generated controllers, use `CREATE API CONTROLLERS CLEAR` instead.

Common combinations:
```wrm
CREATE API SERVICE CONTROLLERS;           -- Scaffold project + generate controllers (preserve existing)
CREATE API SERVICE CONTROLLERS OVERWRITE; -- Scaffold + generate; overwrite all existing files
CREATE API SERVICE;                        -- Scaffold the project only (no per-entity controllers)
CREATE API CONTROLLERS;                    -- Generate controllers only (project already exists)
CREATE API CONTROLLERS CLEAR;             -- Remove stale controllers, then regenerate
CREATE API SERVICE CLEAR;                 -- ⚠️ Delete entire project folder, then scaffold fresh
```

---

## CREATE MCP

Generate a Model Context Protocol (MCP) server project alongside the main API.

```wrm
CREATE MCP [CONTROLLERS] [SERVICE] [STDIO] [HTTP=<port>] [HTTPS=<port>] [OVERWRITE] [CLEAR] [FORMAT] [BUILD] [PATH '<path>'] [TABLES <table1> <table2> ...];
```

| Option | Description |
|--------|-------------|
| `CONTROLLERS` | Generate MCP controller files for each table (or the filtered TABLES list) |
| `SERVICE` | Generate the MCP service project (Program.cs, config, Docker, etc.) |
| `STDIO` | Use stdio JSON-RPC transport instead of HTTP/SSE. No certificate is required; no ports are allocated. Use for desktop AI clients (Claude Desktop, VS Code Copilot) that launch the MCP server as a subprocess. |
| `HTTP=<port>` | HTTP port for the MCP project. Default `5010`. Must differ from the API HTTP port. |
| `HTTPS=<port>` | HTTPS port for the MCP project. Default `5011`. Must differ from the API HTTPS port. |
| `OVERWRITE` | Replace existing MCP files |
| `CLEAR` | Remove old MCP files before generating |
| `FORMAT` | Auto-format generated C# code |
| `BUILD` | Build the MCP service project after generation |
| `TABLES <t1> <t2> ...` | Restrict controller generation to the named tables only. Separate names with spaces, no commas or brackets, and put this option last |
| `PATH '<path>'` | Override output path for controllers |

> **Port conflict guard:** When `SERVICE` is specified without `STDIO`, WRM raises a hard error if the MCP HTTP/HTTPS ports clash with the main API ports. Use `HTTP=` and `HTTPS=` to resolve conflicts explicitly.

Common combinations:
```wrm
-- HTTP/SSE transport (remote clients, Azure Container Apps)
CREATE MCP SERVICE CONTROLLERS OVERWRITE;

-- stdio transport (Claude Desktop, local AI tools)
CREATE MCP SERVICE CONTROLLERS STDIO OVERWRITE;

-- Ports written out (these are the defaults); change them if the API uses the same ones
CREATE MCP SERVICE CONTROLLERS HTTP=5010 HTTPS=5011 OVERWRITE;

-- Generate MCP controllers for a subset of tables only
CREATE MCP CONTROLLERS TABLES (products, orders, customers);
```

`CREATE MCP` must appear **after** `CREATE MODELS` in the script.

**Sign-in.** With `FEATURE AUTH`, the HTTP server needs the API's bearer token (from `POST /api/auth/login`) and checks the same permissions as the API. `STDIO` has no sign-in, because it runs as the local user. An MCP project built before 3.11.1 needs one build with `OVERWRITE` on both `SERVICE` and `CONTROLLERS` to get this.

---

## CREATE RPC

Generate a JSON-RPC 2.0 service project alongside the main API. Each entity gets a single `POST /rpc/{entity}` endpoint that dispatches to standard methods (`GetById`, `GetAll`, `Insert`, `Update`, `Delete`) plus any `FindBy*` methods defined via `##` column annotations.

**At least one of `SERVICE` or `CONTROLLERS` must be specified** — `CREATE RPC;` alone is a parse error. Both may appear in the same command.

```wrm
CREATE RPC <SERVICE|CONTROLLERS|SERVICE CONTROLLERS> [OVERWRITE] [CLEAR] [FORMAT] [BUILD]
           [HTTP=<port>] [HTTPS=<port>] [PATH '<path>'] [TABLES <table1> <table2> ...];
```

| Option | Description |
|--------|-------------|
| `SERVICE` | Scaffold the full RPC service project (`Program.cs`, appsettings, csproj, base classes, JSON-RPC models) |
| `CONTROLLERS` | Generate per-entity JSON-RPC 2.0 dispatcher controllers |
| `OVERWRITE` | Overwrite existing files without deleting anything first |
| `CLEAR` | Remove old files before generating. For `SERVICE`: deletes the entire `{ProjectName}Rpc\` folder. For `CONTROLLERS` only: clears the `Controllers\` subfolder. |
| `FORMAT` | Auto-format generated C# code |
| `BUILD` | Build the RPC project after generation |
| `HTTP=<port>` | HTTP port for the RPC project. Default `5020`. Must differ from the API HTTP port. |
| `HTTPS=<port>` | HTTPS port for the RPC project. Default `5021`. Must differ from the API HTTPS port. |
| `TABLES <t1> <t2> ...` | Restrict controller generation to the named tables only. Separate names with spaces, no commas or brackets, and put this option last |
| `PATH '<path>'` | Override output path for the RPC project |

> **Port conflict guard:** WRM raises a hard error if the RPC HTTP/HTTPS ports clash with the main API ports. Use `HTTP=` and `HTTPS=` to set different ports.

**Generated project structure:**

```
ProjectNameRpc/
  Controllers/
    RpcBaseController.cs          ← base class (helper methods: JsonRpcResult, JsonRpcError, etc.)
    {Entity}RpcController.cs      ← per-entity dispatcher (one per non-hidden, non-composite table)
  Models/
    JsonRpcRequest.cs             ← request envelope + TryGetParam<T> / GetDto<T> helpers
    JsonRpcResponse.cs            ← response envelope
    JsonRpcError.cs               ← error record + JSON-RPC 2.0 error codes
  Services/
    ServiceRegistrations.cs       ← DI registrations for repos / services
  Program.cs
  appsettings.json
  {ProjectName}Rpc.csproj         ← references {ProjectName}Data.csproj
```

**JSON-RPC 2.0 protocol:**

```
POST /rpc/{entity}
Content-Type: application/json

{ "jsonrpc": "2.0", "method": "GetById", "params": { "{entity_id}": 1 }, "id": 1 }
```

**Methods auto-generated per entity:**

| Method | Description |
|--------|-------------|
| `GetById` | Fetch a single record by primary key |
| `GetAll` | Fetch all records (org-scoped if `ORGANISATIONS` feature active) |
| `Insert` | Create a new record from `params` DTO |
| `Update` | Update an existing record from `params` DTO |
| `Delete` | Soft-delete (`is_deleted = true`) or hard-delete depending on the feature |
| `FindBy{Column}` | One method per `##` column annotation |

Read-only (`READONLY` annotation) and composite tables are skipped.

Common combinations:
```wrm
-- Scaffold RPC project + generate all entity controllers
CREATE RPC SERVICE CONTROLLERS;

-- Regenerate controllers only (project already scaffolded)
CREATE RPC CONTROLLERS CLEAR;

-- Custom ports (the defaults are API 5000/5001, MCP 5010/5011, RPC 5020/5021)
CREATE RPC SERVICE HTTP=5030 HTTPS=5031 CLEAR;
CREATE RPC CONTROLLERS CLEAR;

-- Generate controllers for a subset of tables only
CREATE RPC CONTROLLERS TABLES (products, orders);
```

`CREATE RPC` must appear **after** `CREATE MODELS` in the script.

**Sign-in.** With `FEATURE AUTH`, every call needs the API's bearer token. Without one the service answers 401; without the permission it returns JSON-RPC error `-32003`. An RPC project built before 3.11.1 needs one build with `OVERWRITE` on both `SERVICE` and `CONTROLLERS`.

---

## CREATE RABBITMQ SERVICE / SUBSCRIBERS

Generate a standalone hosted-service project that consumes messages published by the API project. Requires `FEATURE RABBITMQ` in `CREATE PROJECT`.

```wrm
CREATE RABBITMQ SERVICE [OVERWRITE] [BUILD];
CREATE RABBITMQ SUBSCRIBERS [NOTIFY] [CLEAR] [OVERWRITE] [BUILD] [TABLES <t1> <t2> ...];
```

| Option | Description |
|--------|-------------|
| `SERVICE` | Scaffold the `{ProjectName}Subscriber/` project once (`Program.cs`, appsettings, shared `INotifier<T>`/`NoNotifier<T>`/`RabbitMqConnectionHolder`) |
| `SUBSCRIBERS` | Generate a `{Entity}RabbitMqSubscriber.cs` per table with `PUBLISH=RABBITMQ`; re-run whenever the schema changes |
| `NOTIFY` | Inject `INotifier<T>` so each subscriber fires a downstream notification after a successful write |
| `CLEAR` | Delete existing subscriber files before generating (`SUBSCRIBERS` only) |
| `OVERWRITE` | Overwrite existing files without deleting first |
| `BUILD` | Run `dotnet build` on the subscriber project after generation |
| `TABLES t1 t2 ...` | Separate names with spaces, and put this option last. Restrict `SUBSCRIBERS` generation to the listed tables (default: all `PUBLISH=RABBITMQ` tables) |

```wrm
CREATE RABBITMQ SERVICE;
CREATE RABBITMQ SUBSCRIBERS NOTIFY CLEAR;
```

Docker assets (`Dockerfile.subscriber`, `docker-compose.subscriber.yml`) are routed to the **solution root**, not shipped inside the subscriber project.

---

## CREATE SERVICE WORKER

Scaffold a standalone `.NET` Worker Service project (`{ProjectName}Worker/`) — a bare `BackgroundService` referencing the Data project, with no HTTP surface and no feature-specific wiring. Not gated on any `FEATURE`.

```wrm
CREATE SERVICE WORKER [PATH '<dir>'] [CLEAR] [OVERWRITE] [BUILD] [FORMAT];
```

`WORKER` is the only accepted sub-keyword — `CREATE SERVICE;` alone is a parse error.

| Option | Description |
|--------|-------------|
| `PATH '<dir>'` | Override the output path for the worker project |
| `CLEAR` | Delete the existing worker project folder (including its `.git` history) before generating |
| `OVERWRITE` | Overwrite existing scaffold files instead of skipping ones that already exist |
| `BUILD` | Run `dotnet build` on the worker project after generation |
| `FORMAT` | Run `dotnet format` on the generated project after generation |

```wrm
CREATE SERVICE WORKER;
CREATE SERVICE WORKER CLEAR OVERWRITE BUILD;
```

Generates `Program.cs`, `Worker.cs` (a `BackgroundService` stub to fill in), `Config/AppConfig.cs`, `Logging/*`, `appsettings*.json`. Gets its own `.git` repo and is added to `ProjectNameAll.sln`. Docker assets (`Dockerfile.worker`, `docker-compose.worker.yml`) are routed to the solution root.

---

## CREATE LOOKUP

Generate additional finder methods (repository + API endpoint) for specific columns.

```wrm
CREATE LOOKUP ["<custom-name>"] ON '<table_name>' BY '<field1>[&field2&field3]';
```

| Part | Required | Description |
|------|----------|-------------|
| `"<custom-name>"` | No | Custom method name. If omitted, auto-generates `FindBy<Field1>[And<Field2>...]` |
| `ON '<table>'` | Yes | Database table name (snake_case) |
| `BY '<fields>'` | Yes | Column name(s), joined with `&` for compound lookups |

Examples:
```wrm
-- Single field lookup
CREATE LOOKUP ON 'attachments' BY 'attachment_type';

-- Multi-field compound lookup
CREATE LOOKUP ON 'entity_attachments' BY 'entity_id&entity_type&organisation_id';

-- Custom-named lookup
CREATE LOOKUP "FindActiveByOrg" ON 'entity_attachments' BY 'availability_policy_id&organisation_id';
```

**Must appear after `CREATE MODELS`.**

---

## CREATE TESTDATA

Generate test rows for your own tables. Feature tables, `ENUM`, `READONLY` and history tables are left alone. PostgreSQL only.

```wrm
CREATE TESTDATA [IFEMPTY] TESTCASES <number>;
```

| Option | Description |
|--------|-------------|
| `IFEMPTY` | Only insert test data if tables are empty |
| `TESTCASES <n>` | Number of test rows to generate per table. `USECASES` means the same |

Examples:
```wrm
CREATE TESTDATA TESTCASES 10;           -- Always insert 10 rows per table
CREATE TESTDATA IFEMPTY TESTCASES 10;   -- Only if tables are empty
```

Without `IFEMPTY`, every build adds more rows.

---

## CREATE TESTTABLE

Create one table that has a column of every supported data type, to see what WRM generates for each. Put it before `CREATE MODELS`.

```wrm
CREATE TESTTABLE [<name>];   -- the default name is testfields
```

---

## CREATE WEBSITE

Scaffolds the whole-app web project only — package.json, index.html, App shell, routing, etc. —
with **no per-entity components** and no database read required. `wrm init <ProjectName> react`
runs this under the hood, so a freshly-initialised project has a working (empty) web app straight
away, before `CREATE MODELS`/`CREATE API` have even run.

```wrm
CREATE WEBSITE <REACT [JS|JSX|TSX]|COREUI|TAILCOMPLETE|VUE|ANGULAR|USER> [VERSION '<ver>'] [TEMPLATES '<path>'] [PATH '<path>'] [OVERWRITE] [CLEAR];
```

| Option | Description |
|--------|-------------|
| `REACT` | Scaffold the React app shell (JSX by default; write `REACT JS` or `REACT TSX` for JavaScript or TypeScript) |
| `COREUI` | Scaffold the CoreUI (Bootstrap admin) app shell |
| `TAILCOMPLETE` | Fetch/scaffold the **TailComplete** feature-complete React/Tailwind admin site from the external NPM package `@furniss/wrm-tailcomplete` (see below). Follow it with `CREATE COMPONENTS TAILCOMPLETE` for the page per table |
| `VERSION '<ver>'` | Pin the NPM template package version (TailComplete). Omit for `latest` |
| `TEMPLATES '<path>'` | Path to custom template directory. For `TAILCOMPLETE`, use a **local checkout** of the package instead of downloading from npm |
| `PATH '<path>'` | Target output path for the web project |
| `OVERWRITE` | Replace existing scaffold files |
| `CLEAR` | Remove old scaffold before generating |

Examples:
```wrm
CREATE WEBSITE REACT;
CREATE WEBSITE COREUI OVERWRITE;
CREATE WEBSITE TAILCOMPLETE PATH "MyAppWeb";                     -- downloads @furniss/wrm-tailcomplete@latest
CREATE WEBSITE TAILCOMPLETE VERSION '1.2.0' PATH "MyAppWeb";     -- pins a version
CREATE WEBSITE TAILCOMPLETE TEMPLATES "C:/src/WebTemplates/TailComplete" PATH "MyAppWeb";  -- local checkout, no npm
```

### TailComplete web templates

`TAILCOMPLETE` generates a complete, polished admin website whose surface is driven by the
**FEATUREs** enabled on your `CREATE PROJECT` — not by your schema. WRM strips the areas you
haven't enabled:

- No `AUTH` → the app opens straight to the dashboard (no sign-in).
- No `ORGANISATIONS` → no org switcher/overview, no organisation header.
- `USERS` → People admin; `FILEHANDLING` → Files; `MESSAGING` → notifications;
  `INTEGRATIONS` → integrations; `LINKEDIN` → Sign-in-with-LinkedIn; `CHATBOT` → AI chat widget.

WRM resolves the template in this order: a local checkout given via `TEMPLATES '<path>'`, then a
local cache, then a download of `@furniss/wrm-tailcomplete` (`npm pack`) into
`%LOCALAPPDATA%\wrm\web-templates\`. The raw package also runs standalone (`npm install && npm
run build`) as the "all features on" app — the `//WRM_IF` markers are ordinary TS comments.

---

## CREATE COMPONENTS

Generate per-entity frontend web components for all tables — requires the database schema to have
been read (`CREATE MODELS` or earlier), unlike `CREATE WEBSITE`.

```wrm
CREATE COMPONENTS <REACT [JS|JSX|TSX]|COREUI|TAILCOMPLETE|VUE|ANGULAR|USER> [TEMPLATES '<path>'] [VERSION '<ver>'] [PATH '<path>'] [OVERWRITE] [CLEAR] [CASE <convention>];
```

| Option | Description |
|--------|-------------|
| `REACT` | Generate React components |
| `COREUI` | Generate CoreUI (Bootstrap admin) components |
| `TAILCOMPLETE` | Generate the TailComplete page, form and menu entry for each table |
| `VUE` | Generate Vue.js components |
| `ANGULAR` | Generate Angular components |
| `USER` | Use custom user-provided templates |
| `TEMPLATES '<path>'` | Path to a custom template directory |
| `VERSION '<ver>'` | Pin the npm template package version (TailComplete) |
| `PATH '<path>'` | Target output path for components |
| `OVERWRITE` | Replace existing component files |
| `CLEAR` | Remove old components before generating |
| `CASE <conv>` | Naming convention: `CAMEL`, `PASCAL`, `KEBAB`, `SNAKE`, `LOWER` |

The type is required: `CREATE COMPONENTS;` alone is an error. If the script has no earlier
`CREATE WEBSITE`, the web project is scaffolded on first use, with a warning that suggests the
two-command form.

Examples:
```wrm
CREATE COMPONENTS REACT;
CREATE COMPONENTS COREUI OVERWRITE;
CREATE COMPONENTS TAILCOMPLETE;
CREATE COMPONENTS USER TEMPLATES "MyReact/UXTemplates" PATH "MyReact" OVERWRITE;
```

---

## CREATE AZURE

Generate Azure deployment artifacts. Two deployment targets available.

### Azure Container Apps

```wrm
CREATE AZURE CONTAINER
    REGISTRY "<registry-url>"
    RESOURCE_GROUP "<resource-group>"
    LOCATION "<azure-region>"
    SUBSCRIPTION "<subscription-id>"
    [BICEP | NO_BICEP]
    [GITHUB_ACTIONS | NO_GITHUB_ACTIONS]
    [APPINSIGHTS | NO_APPINSIGHTS]
    [KEYVAULT | NO_KEYVAULT]
    [MANAGED_IDENTITY | NO_MANAGED_IDENTITY];
```

### Azure Functions

```wrm
CREATE AZURE FUNCTIONS
    RUNTIME "<runtime>"
    TRIGGER "<trigger-type>"
    RESOURCE_GROUP "<resource-group>"
    LOCATION "<azure-region>"
    SUBSCRIPTION "<subscription-id>"
    [BICEP | NO_BICEP]
    [GITHUB_ACTIONS | NO_GITHUB_ACTIONS]
    [APPINSIGHTS | NO_APPINSIGHTS]
    [KEYVAULT | NO_KEYVAULT]
    [MANAGED_IDENTITY | NO_MANAGED_IDENTITY];
```

| Option | Default | Description |
|--------|---------|-------------|
| `REGISTRY` | None (Container) | Azure Container Registry URL. Needed to deploy, but WRM does not check it |
| `RUNTIME` | `dotnet-isolated` | Functions runtime |
| `TRIGGER` | `http` | Functions trigger type |
| `RESOURCE_GROUP` | None | Azure Resource Group name. Needed to deploy, but WRM does not check it |
| `LOCATION` | `uksouth` | Azure region |
| `SUBSCRIPTION` | Optional | Azure Subscription ID |
| `BICEP` | On | Generate Bicep IaC templates |
| `GITHUB_ACTIONS` | On | Generate CI/CD workflow |
| `APPINSIGHTS` | On | Enable Application Insights |
| `KEYVAULT` | On | Enable Key Vault for secrets |
| `MANAGED_IDENTITY` | On | Enable managed identity auth |

---

## CREATE AWS

Generate AWS deployment artifacts. One deployment target is currently supported: ECS Fargate
(serverless containers).

```wrm
CREATE AWS CONTAINER
    REGION "<aws-region>"
    REGISTRY "<account-id>.dkr.ecr.<region>.amazonaws.com"
    CLUSTER "<ecs-cluster-name>"
    [CLOUDFORMATION | NO_CLOUDFORMATION]
    [GITHUB_ACTIONS | NO_GITHUB_ACTIONS]
    [CLOUDWATCH | NO_CLOUDWATCH]
    [SECRETS_MANAGER | NO_SECRETS_MANAGER]
    [IAM_ROLE | NO_IAM_ROLE]
    [RDS | NO_RDS];
```

| Option | Default | Description |
|--------|---------|-------------|
| `REGION` | `eu-west-2` | AWS region, e.g. `'eu-west-2'`, `'us-east-1'` |
| `REGISTRY` | Optional | ECR registry URI. The AWS account id is derived from its first label, so set this if you want account-qualified output |
| `CLUSTER` | Optional | ECS cluster name |
| `CLOUDFORMATION` | On | Generate CloudFormation infrastructure-as-code templates |
| `GITHUB_ACTIONS` | On | Generate the CI/CD workflow |
| `CLOUDWATCH` | On | CloudWatch log group and monitoring |
| `SECRETS_MANAGER` | On | Hold database credentials in Secrets Manager |
| `IAM_ROLE` | On | Generate the IAM task role for the ECS container |
| `RDS` | On | Generate RDS PostgreSQL infrastructure |

Every toggle is on by default, so a bare `CREATE AWS CONTAINER;` emits the full set. Each has a
matching `NO_` form to switch it off — `NO_RDS` when you already have a database, for example.

`CONTAINER` is required: `CREATE AWS;` on its own is an error, as is any other target.

---

## Script Ordering Rules

Commands run in the order you write them. These orders matter:

1. `CREATE PROJECT` comes first.
2. `DATABASE RUN` comes before `CREATE MODELS`, so your tables exist when the schema is read.
3. `CREATE TESTTABLE` comes before `CREATE MODELS`.
4. `CREATE MODEL FLAT/TREE` and `CREATE LOOKUP` come after `CREATE MODELS`, and before the `CREATE API` that should include them.
5. `CREATE MCP`, `CREATE RPC` and `CREATE RABBITMQ` come after `CREATE MODELS`. RabbitMQ also needs `FEATURE RABBITMQ`.
6. `CREATE WEBSITE` comes before `CREATE COMPONENTS` when you use both.

The rest can go anywhere after `CREATE PROJECT`. A command that needs the schema reads it if it is not loaded yet, so to redo one part of a build, write a second script with the same `CREATE PROJECT` block and only that command:

```wrm
CREATE PROJECT BookingApp
    CONNECTION POSTGRES 'Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=BookingApp'
    FEATURE SOFT DELETE
    FEATURE AUTH;

CREATE COMPONENTS COREUI OVERWRITE;
```
