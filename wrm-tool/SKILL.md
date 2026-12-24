---
name: wrm-tool
author: furniss
keywords: microservice code-generation api service mcp web wrm wormscript build deploy docker azure

description: Operate WormScript (WRM) to create and build projects — .wrm scripts, project initialisation, feature selection, composite models, Docker, Azure, and local deployment. Use when the user wants to create a WRM project, write or edit a .wrm script, run the wrm CLI, generate an API or MCP, build web components, or deploy. Does NOT design SQL schemas — use wrm-data-builder for that.
---

# WormScript Tool Skill (wrm-tool)

This skill covers everything needed to create, configure, build, and deploy a WRM project. It operates the `wrm` CLI and writes `.wrm` build scripts.

**This skill is for people who use WRM.** It matches WRM 3.11.1 and does not cover how the tool itself is built.

| Need | Skill |
|------|-------|
| Build a project as a user (this skill) | `wrm-tool` |
| Design a PostgreSQL schema for WRM | `wrm-data-builder` |

**Tool**: `wrm` (installed via `dotnet tool install --global Wrm`; needs the .NET 11 SDK)

Reference files:
- [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) — Complete `.wrm` script syntax
- [FEATURES.md](FEATURES.md) — All WRM features, what they create, and their dependencies
- [EXAMPLES.md](EXAMPLES.md) — Real-world `.wrm` build scripts and project patterns
- [SQL_CONVENTIONS.md](SQL_CONVENTIONS.md) — Brief SQL conventions (defers to `wrm-data-builder`)

---

## Typical Use Cases

- User wants to create a new WRM project from a database or SQL file and get a running .NET API
- User wants to write or edit a `.wrm` build script
- User wants to regenerate models, API, or components from an existing database
- User wants to add a feature (AUTH, GRAPHQL, MCP, etc.) to an existing project
- User wants to run the result, build Docker images, or deploy to Azure or AWS

---

## Workflow

### Step 1: Gather Requirements

Ask the user about:

1. **Project name** — PascalCase, no spaces or underscores (e.g. `MyProject`, `BookingApp`)
2. **What the application does** — to recommend the right features
3. **Database situation** — see [Step 3](#step-3-handle-the-database-schema)
4. **Features needed** — see [Feature Selection Guide](#feature-selection-guide) and [FEATURES.md](FEATURES.md)
5. **Frontend type** — React, CoreUI or TailComplete?
6. **Database connection** — host, port, database name, credentials
7. **Delete strategy** — soft delete (recommended) or hard delete?
8. **Deployment target** — local, Docker, Azure Container Apps, Azure Functions, AWS?

---

### Step 2: Initialise the Project

```bash
wrm init <ProjectName> <react|coreui>
cd <ProjectName>
```

This creates `.wrm/<ProjectName>.wrm` and `.wrm/<ProjectName>.sql` starter files. `<ProjectName>` is optional — running `wrm init` on its own uses the current folder name.

---

### Step 3: Handle the Database Schema

Determine which of these three scenarios applies:

#### Scenario A — Database already exists with tables
The user has a running PostgreSQL database that already contains their tables. WRM reads the schema from the live database at build time.

- Do **not** write a `.sql` file
- Do **not** include `DATABASE RUN` in the `.wrm` script
- Ensure the `CONNECTION` string points to the existing database

#### Scenario B — User has existing SQL files
The user has `.sql` or `.psql` files ready to use.

- Do **not** write new SQL files (use theirs)
- Include a `DATABASE RUN` line in the `.wrm` script for each file
- The database must exist first: `createdb -U postgres <ProjectName>`

```wrm
DATABASE RUN '.wrm/<Name>.sql';
DATABASE RUN 'sql/additional-tables.sql';
```

#### Scenario C — Schema needs to be designed from scratch
The user describes what they need but has no SQL yet.

**Defer to `wrm-data-builder`.** Tell the user:

> "To design a WRM-compatible schema I'll use the `wrm-data-builder` skill — it produces correctly annotated SQL with the right column conventions, ENUM/PAGED classifications, and FindBy comments. Once that's done I'll write the `.wrm` build script around it."

Then invoke `/wrm-data-builder` (or ask the user to do so). Once the SQL is produced, return here to complete Steps 4–6.

---

### Step 4: Write the `.wrm` Build Script

See [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) for full syntax. Write keywords in capitals and end every command with `;`.

**With DATABASE RUN** (Scenarios B and C):
```wrm
CREATE PROJECT <Name>
    FEATURE SWAGGER
    FEATURE SOFT DELETE
    CONNECTION POSTGRES 'Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=<Name>'
    HTTP <port> HTTPS <port+1>
    FEATURE <feature1>
    FEATURE <feature2>;

DATABASE RUN '.wrm/<Name>.sql';

CREATE TESTDATA IFEMPTY TESTCASES 10;
CREATE MODELS;
CREATE API CONTROLLERS SERVICE OVERWRITE;
CREATE COMPONENTS REACT;
```

**Database already exists** (Scenario A — no DATABASE RUN):
```wrm
CREATE PROJECT <Name>
    FEATURE SWAGGER
    FEATURE SOFT DELETE
    CONNECTION POSTGRES 'Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=<Name>'
    HTTP <port> HTTPS <port+1>
    FEATURE <feature1>
    FEATURE <feature2>;

CREATE MODELS;
CREATE API CONTROLLERS SERVICE OVERWRITE;
CREATE COMPONENTS REACT;
```

---

### Step 5: Run the Build

**Scenario A** (database exists):
```bash
wrm build
```

**Scenarios B and C** (SQL needs executing):
```bash
createdb -U postgres <ProjectName>   # create the empty database first
wrm build                             # DATABASE RUN inside the script populates it
```

---

### Step 6: Report Results

After build completes tell the user:
- What was generated (models, controllers, components)
- How to run the API: `wrm run` (from the project root)
- Swagger URL: `http://localhost:<HTTP_PORT>/swagger/` (the web app's API Docs item opens the same address)
- With `FEATURE AUTH`: how to sign in the first time (see [First sign-in and secrets](#first-sign-in-and-secrets))
- Any next steps (seed data, deployment, etc.)

---

### Step 7: Run the Service

Start a generated API or MCP service locally without leaving the project root. Script selection follows the same rule as `wrm build` (uses the single `.wrm` file in `./.wrm`, or one named explicitly).

```bash
wrm run                       # API service from the default .wrm script
wrm run <script>              # API service from a named script
wrm run api [<script>]        # Explicit API target
wrm run mcp [<script>]        # MCP service
```

The script must contain **exactly one** `CREATE API SERVICE` (for `wrm run` / `wrm run api`) or **exactly one** `CREATE MCP SERVICE` (for `wrm run mcp`). Each of `CREATE API SERVICE`, `CREATE API CONTROLLERS`, `CREATE MCP SERVICE`, `CREATE MCP CONTROLLERS` may appear at most once. The CLI shells out to `dotnet run` against the project's csproj.

> ⚠️ **`wrm run`, `wrm deploy` and most `wrm list` modes read the script first, and reading it touches the database.** They create missing feature tables and execute the script's `DATABASE RUN` and `DATABASE SEED` files. If `CREATE PROJECT` contains `SCHEMA <name> DROP`, they **drop that schema too**. Take `DROP` out of the script as soon as the reset build is done. `wrm test connection`, `wrm database`, `wrm list connection` and `wrm list features` do not do this.

---

### Step 8: Deploy

`wrm deploy` runs the API project's `make-devcert.ps1` (HTTPS dev cert, in `<ProjectName>Api/Development/`) followed by the chosen `publish-<target>.ps1` script, which lives in the **solution-root** `Development/` folder (alongside `Development/Docker/`).

```bash
wrm deploy                       # default → publish-docker.ps1
wrm deploy docker                # full local Docker stack (API + DB)
wrm deploy docker-api            # API container only
wrm deploy docker-mcp            # MCP service container
wrm deploy docker-cloudflare     # Docker image with Cloudflare tunnel
wrm deploy docker-single         # web app, API and PostgreSQL in one container
wrm deploy dotnet                # plain dotnet publish (self-contained binaries)
```

Errors clearly when the requested `publish-<target>.ps1` is not found in the solution's `Development/` folder.

---

### Step 9: Check the Deployed Project (do this every time)

Before telling the user a new or rebuilt project works, open it and check these. Each one has been wrong before.

1. **Api Docs menu item.** In the web app, open the sidebar's API Docs link. It must open Swagger on the **API's own port** (`http://localhost:<HTTP_PORT>/swagger/`, the `HTTP` port from `CREATE PROJECT`), not the web server's port. The link is built into the web bundle by TailComplete's `vite.config.ts` from that port; a production build with no port refuses to build rather than guessing. To point it somewhere else, set `VITE_SWAGGER_URL` in the build environment. `publish-docker.ps1` prints `API Docs: … (Swagger answered)` when it is right.
2. **File uploads** (FILEHANDLING). Upload a profile picture and an attachment. Uploads go through `Documents:VirusScanner`: empty means the Windows Defender command line on Windows and **no scan** on Linux (Docker); set `CLAMAV`/`COMMAND` with `VirusExe`/`VirusArgs` for a real scanner, or `NONE`. Files live under `/app/data` in the container, on the `<project>-api-data` volume.
3. **Every generated page is in the sidebar** under "Data tables", and a table added after the first build is visible to Admin (its permissions are granted to the seeded roles on the next build).

Projects built with an older WRM keep their old copies of WRM's own files (Security, Entities, Config…) unless the build uses `CREATE API SERVICE OVERWRITE`. The same goes for MCP and RPC: use `OVERWRITE` on both `SERVICE` and `CONTROLLERS`. OVERWRITE keeps the secrets already in the `.env.*` files. The steps for moving a project to 3.11.1 are in the changelog on the [NuGet page](https://www.nuget.org/packages/Wrm).

### First sign-in and secrets

With `FEATURE AUTH`:

- **Secrets file.** The build writes `.env.<projectname>` in the solution folder. It holds the first administrator's password (`SYSTEM_ADMIN_INITIAL_PASSWORD`) and the JWT signing key, both random for each project. Git ignores it. Never commit it or paste its contents into chat.
- **First administrator.** `systemadmin@example.com`, or `superadmin@example.com` with `FEATURE ORGANISATIONS`. Tell the user to change the password after signing in.
- **Registration is off.** `POST /api/auth/register` answers 403 until `AllowRegistration` is `true` in `appsettings.json`.
- **MCP and RPC need sign-in too.** Both take the API's bearer token over HTTP and check the same permissions. A STDIO MCP server has no sign-in, because it runs as the local user.

---

## Feature Selection Guide

See [FEATURES.md](FEATURES.md) for full details on what each feature creates.

| User Need | How to enable |
|---|---|
| Audit timestamps (created_at, updated_at, is_deleted) | `FEATURE BASE` |
| Multiple organisations / tenants | `FEATURE ORGANISATIONS` (auto-includes BASE + AUTH + USERS) |
| User accounts, profiles, groups | `FEATURE USERS` (auto-includes BASE) |
| Login, JWT auth, roles, permissions | `FEATURE AUTH` (auto-includes BASE + USERS; does NOT include ORGANISATIONS) |
| File uploads, document attachments | `FEATURE FILEHANDLING` (auto-includes BASE, USERS, AUTH — add `FEATURE ORGANISATIONS` too for multi-tenant attachments) |
| Key-value metadata on entities | `FEATURE ENTITYCONFIG` (auto-includes BASE) |
| GraphQL API layer | `FEATURE GRAPHQL` |
| Sign in with LinkedIn (OIDC) | `FEATURE LINKEDIN` (auto-includes AUTH → BASE + USERS) |
| In-app AI chatbot widget | `FEATURE CHATBOT` (standalone; server-side proxy to an MCP/AI service) |
| Redis caching | `FEATURE REDIS '<conn>'` (the connection string is optional; the legacy `REDIS '<conn>'` subcommand was removed) |
| JSON-RPC 2.0 service | `CREATE RPC SERVICE CONTROLLERS;` (top-level command; `FEATURE RPC` is accepted but generates nothing) |
| AI / Model Context Protocol integration | `CREATE MCP SERVICE;` (top-level command — **not** a `FEATURE`) |
| RabbitMQ publishing | `FEATURE RABBITMQ '<conn>'` (per-table `PUBLISH=RABBITMQ` picks which entities publish) |
| Direct messages, conversations, notifications | `FEATURE MESSAGING` (auto-includes BASE + USERS + AUTH) |
| Checklists, inspections, surveys, user-defined forms | `FEATURE FORMS` (auto-includes BASE + USERS + AUTH) |
| Subscription tiers / user subscriptions | `FEATURE SUBSCRIBERS` (auto-includes BASE + USERS + AUTH) |
| Several applications sharing one service | `FEATURE MULTIAPP` (auto-includes AUTH → BASE + USERS) |
| External-system connections / entity mappings | `FEATURE INTEGRATIONS` (auto-includes BASE) |
| Hand-written endpoints on every entity | `FEATURE ADDITIONAL` (or the `ADDCONTROLLER` annotation for one table) |
| Azure deployment | `CREATE AZURE CONTAINER ... ;` / `CREATE AZURE FUNCTIONS ... ;` (top-level commands — **not** features) |
| AWS deployment | `CREATE AWS CONTAINER ... ;` (top-level command — **not** a feature) |

**Dependency graph (FEATURE auto-inclusions):**
```
AUTH ──────► USERS ──────► BASE          (AUTH does NOT pull in ORGANISATIONS)
ORGANISATIONS ─► AUTH ─► USERS ─► BASE   (the reverse IS true — ORGANISATIONS forces the auth stack)
FILEHANDLING ─► AUTH ─► USERS ─► BASE    (ORGANISATIONS NOT included — add it for multi-tenant attachments)
ENTITYCONFIG ─► BASE
INTEGRATIONS ─► BASE
USERS ────────► BASE
MESSAGING ────► AUTH ─► USERS ─► BASE
SUBSCRIBERS ──► AUTH ─► USERS ─► BASE
FORMS ────────► AUTH ─► USERS ─► BASE
MULTIAPP ─────► AUTH ─► USERS ─► BASE
SOFT DELETE ──► BASE
LINKEDIN ─► AUTH ─► USERS ─► BASE
CHATBOT  (standalone — no auto-inclusions)
GRAPHQL / ADDITIONAL / RPC / REDIS / RABBITMQ / HARD DELETE / SWAGGER  (standalone)
```

**Quick rules:**
- "login", "authentication", "roles", "permissions" → `FEATURE AUTH`
- "organisations", "tenants", "multi-tenant" → `FEATURE ORGANISATIONS`
- "users", "accounts", "profiles" → `FEATURE USERS`
- "file upload", "attachments", "documents" → `FEATURE FILEHANDLING`
- "GraphQL" → `FEATURE GRAPHQL`
- "sign in with LinkedIn", "LinkedIn login", "social login" → `FEATURE LINKEDIN`
- "AI assistant", "chatbot", "chat widget" → `FEATURE CHATBOT`
- "Redis" / "caching" → `FEATURE REDIS 'host:port'`
- "forms", "checklists", "surveys" → `FEATURE FORMS`
- "AI tools", "MCP", "Model Context Protocol" → `CREATE MCP SERVICE;` (NOT a feature)
- "Azure" / "deploy to Azure" → `CREATE AZURE CONTAINER ...` (NOT a feature)
- Most real-world apps need at least `FEATURE AUTH`

---

## Delete Strategy

Hard delete is the default when the script names neither. Do not write both.

| Strategy | When | Command |
|---|---|---|
| **Soft Delete** | Most apps — records marked `is_deleted = true`, supports audit/undo | `FEATURE SOFT DELETE` |
| **Hard Delete** | Simple apps, test projects, GDPR permanent removal | `FEATURE HARD DELETE` |

---

## Composite Models

| Type | When to Use | Syntax |
|---|---|---|
| **Standard** | Single table, normal CRUD | Auto-created by `CREATE MODELS` |
| **Flat** | Read-only denormalised join across tables | `CREATE MODEL FLAT <Name> FROM <table> WHERE\|WITH <subtables>` |
| **Tree**, child holds the foreign key | Parent with a list of children | `CREATE MODEL TREE <Name> FROM <table> WHERE\|WITH <subtables>` |
| **Tree**, parent holds the foreign key | Parent with the referenced record nested inside | `CREATE MODEL TREE <Name> FROM <table> EXPANDING\|HAVING <subtables>` |

- `WITH` — every parent; children empty or null where there is no match
- `WHERE` — only parents that have a match
- `EXPANDING` — every parent; the nested record may be null
- `HAVING` — only parents whose reference is set

Name each sub-table. `ALL` is not accepted.

Must appear **after** `CREATE MODELS` in the script.

---

## Frontend Type

| Type | When to Use |
|---|---|
| `react` | Modern React components |
| `coreui` | Bootstrap-based admin dashboard (CoreUI) |
| `tailcomplete` | Complete React/Tailwind admin site, downloaded from npm. Written in the script: `CREATE WEBSITE TAILCOMPLETE` for the app, then `CREATE COMPONENTS TAILCOMPLETE` for the page per table |

Custom templates: `CREATE COMPONENTS USER TEMPLATES "<path>" PATH "<path>"`

---

## Deployment

### Docker (local)
The build emits Docker assets at the **solution root**: `Development/Docker/` (`docker-compose*.yml`, `Dockerfile.api`/`.mcp`/`.subscriber`) and `Development/publish-*.ps1` scripts. The simplest path is:
```bash
wrm deploy docker
```
This runs the API project's `make-devcert.ps1` then the solution-root `publish-docker.ps1`. To run the raw compose stack manually instead: `cd Development && docker compose -f Docker/docker-compose.yml up`.

### Docker (one container)
Runs the web app (nginx), the API and PostgreSQL in a single container, for one machine. Needs a WRM version later than 3.11.0.
```bash
wrm deploy docker-single
```
Or run `Development\publish-docker-single.ps1` directly.

- **When it is generated:** only for a PostgreSQL project with a web project that has an `nginx.conf`, and with no MCP, RPC, subscriber or worker service, Redis or RabbitMQ. When the files are left out, `wrm build -v` says why.
- **First run:** creates `Development/.env.single` (not in git) and copies in the development database. Its container is found by its port; to name it, run the script with `-SeedFrom <container>`.
- **Later runs:** rebuild the app and keep the container's data. Schema changes are **not** copied in; apply them to the container's database yourself.
- **Ports:** set `WEB_PORT` (default 8084) and `API_HTTP_PORT` in `.env.single`, then run it again. The API port is the same one the other Docker setups use, so stop those first or change it.

### Azure Container Apps
```wrm
CREATE AZURE CONTAINER
    REGISTRY "<registry>.azurecr.io"
    RESOURCE_GROUP "<rg>"
    LOCATION "uksouth"
    BICEP
    GITHUB_ACTIONS;
```

### Azure Functions (serverless)
```wrm
CREATE AZURE FUNCTIONS
    RUNTIME "dotnet-isolated"
    TRIGGER "http"
    RESOURCE_GROUP "<rg>"
    LOCATION "uksouth";
```

See [COMMAND_REFERENCE.md — CREATE AZURE](COMMAND_REFERENCE.md#create-azure) for all options.

---

## Re-running Part of a Build

Leave out the commands you don't need. Each command reads the schema itself when it has to, so a script can hold `CREATE PROJECT` and one other command. Keep the same `FEATURE` lines as the main script:

```wrm
-- .wrm/BookingAppUI.wrm: regenerate only the web components
CREATE PROJECT BookingApp
    FEATURE SWAGGER
    FEATURE SOFT DELETE
    CONNECTION POSTGRES 'Host=localhost;Port=5432;Username=postgres;Password=postgres;Database=BookingApp'
    HTTP 5000 HTTPS 5001
    FEATURE AUTH;

CREATE COMPONENTS COREUI OVERWRITE;
```

Run it with `wrm build BookingAppUI`.

---

## Common `.wrm` Patterns

| Goal | Pattern |
|---|---|
| Full build from scratch | `CREATE MODELS; CREATE API CONTROLLERS SERVICE; CREATE COMPONENTS REACT;` |
| Regenerate everything cleanly | Add `OVERWRITE CLEAR` to CREATE API and CREATE COMPONENTS |
| Multiple SQL scripts | Multiple `DATABASE RUN` commands (one per file) |
| Regenerate components only | A second script with `CREATE PROJECT …;` and `CREATE COMPONENTS COREUI OVERWRITE;` |
| Add a flat/tree model | `CREATE MODEL FLAT <Name> FROM <table> WITH <subtables>;` after `CREATE MODELS` |
| Custom frontend templates | `CREATE COMPONENTS USER TEMPLATES "<path>" PATH "<path>"` |

---

## Questions to Ask

### Always ask
- What is the project name? (PascalCase, no spaces)
- Do you have an existing database, SQL files, or do you need the schema designed? (determines Scenario A/B/C)

### Ask if not clear
- Do you need user authentication and roles? → AUTH
- Will this be multi-tenant? → ORGANISATIONS
- Do you need file upload/attachment support? → FILEHANDLING
- Soft delete or hard delete?
- React, CoreUI or TailComplete frontend?
- Database connection details (host, port, database name, credentials)?

### Ask for advanced use cases
- Flat or tree composite models needed?
- Deploying to Docker, Azure Container Apps, Azure Functions, or AWS?
- Custom frontend templates?
- Re-running only part of the build?
