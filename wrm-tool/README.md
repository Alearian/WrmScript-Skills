This skill lets your AI agent or tool use WRM to build a REST API, GraphQL, MCP and RPC services, and web components from your database schema.

# WormScript (WRM)

**Stop writing boilerplate. Start building features.**

**Website:** [wrm.furnissdesign.co.uk](https://wrm.furnissdesign.co.uk)

WormScript turns your database schema into a complete, ready-made prototype .NET application — API, data layer, and web UI — in minutes. No manual CRUD coding, no repetitive scaffolding. Just run a command and get a fully functional prototype you can deploy and extend.

Perfect for:
- **Rapid prototyping** — Go from schema to running API in under a minute
- **MVP delivery** — Get a working full-stack app to validate your idea, then enhance it
- **Internal tools** — Generate CRUD apps for internal workflows without the overhead
- **Reducing handoff friction** — Designers and PMs can see a live interface while you focus on logic

What you get out of the box:
Reads your PostgreSQL or MySQL schema and generates:
- **A Complete API** — A Multi-platform Service supporting RESTful controllers with CRUD operations, paging, filtering, and auto-generated Swagger documentation
- **Clean data layer** — Type-safe Dapper repositories with automatic mapping between database and API (DTO) models
- **Ready-to-use UI** — React components (forms, tables, cards, dropdowns) wired directly to your API
- **Authentication & authorization** — Optional JWT-based role and organization-scoped access control
- **Deployment-ready** — Docker Compose setup, PowerShell deployment scripts, and production configurations included. Run a script to create fully functioning Docker containers for your API, database, MCP Server, Redis and RabbitMQ. Add Cloudflare with a command.
- **Easy customization** — Add SQL comments to tables to control behavior (soft/hard deletes, paging, visibility, custom finders)
- **Advanced features** 
  - CREATE an MCP service with a single command
  - Add REDIS in in-memory caching with a simple TABLE COMMENT
  - Publish changes to RabbitMQ with a single annotation on the table
  - Add GraphQL endpoints with a single FEATURE toggle
  - Add user-handling, file uploads, multi-tenancy hiearchical organisations, user-subscribers, event publishing with simple FEATURE toggles

## Basic Usage

1. Initialize a new project with `wrm init MyProject React`.
2. Edit the generated `.wrm/MyProject.wrm` with your connection string.
3. Add features  and SQL files as needed.  
4. Run `wrm build`.
5. Sit back and watch your application-starter being generated!

## Table of Contents


- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
  - [Commands](#commands)
  - [WRM Script Syntax](#wrm-script-syntax)
  - [Features System](#features-system)
- [Project Structure](#project-structure)
- [Generated Output](#generated-output)
- [Configuration](#configuration)
- [Database Support](#database-support)
- [Examples](#examples)
- [Supported Technologies](#supported-technologies)

**Skill files:**
- [SKILL.md](SKILL.md) — User workflow and step-by-step guide
- [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md) — Complete CLI and `.wrm` script syntax
- [FEATURES.md](FEATURES.md) — Every feature: tables, generated code, dependencies
- [EXAMPLES.md](EXAMPLES.md) — Worked build scripts
- [SQL_CONVENTIONS.md](SQL_CONVENTIONS.md) — SQL conventions (defers to `wrm-data-builder`)

---

## Installation

Install WormScript as a global .NET tool:

```bash
dotnet tool install --global Wrm
```

Verify installation:

```bash
wrm help
```

---

## Quick Start

### 1. Initialize a New Project

Choose the name of your project wisely, it will be used throughout the generated code. No spaces or underlines. Case sensitive.

```bash
wrm init MyProject react
cd MyProject
```

This creates:
- `.wrm/MyProject.wrm` - Build script
- `.wrm/MyProject.sql` - Database schema

### 2. Define Your Database Schema

Edit `.wrm/MyProject.sql`:

```sql
-- STAR-SYSTEMS
DROP TABLE IF EXISTS star_systems;
CREATE TABLE star_systems(
    star_system_id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    system_name VARCHAR(255) NOT NULL
);

-- STARS - Stars that belong in a star-system
DROP TABLE IF EXISTS stars;
CREATE TABLE stars(
    star_id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    star_system_id INTEGER,
    star_name VARCHAR(255) NOT NULL
);

-- PLANETS
DROP TABLE IF EXISTS planets;
CREATE TABLE planets(
    planet_id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    star_id INTEGER,
    planet_name VARCHAR(255) NOT NULL,
    planet_code VARCHAR(25) NOT NULL
);
```

### 3. Create and Run Your Database

Create a PostgreSQL database named `MyProject` and run the SQL script to set up the schema.

**Optionally** don't use the `DATABASE RUN` command in the Wrm script and rely on an existing database.

### 4. Configure Your Wrm Script

Edit `.wrm/MyProject.wrm`:

```wrm
CREATE PROJECT MyProject
    CONNECTION POSTGRES 'Host=localhost:5432;Username=postgres;Password=postgres;Database=MyProject'
    FEATURE SWAGGER
    FEATURE SOFT DELETE;

DATABASE RUN '.wrm/MyProject.sql';

CREATE TESTDATA IFEMPTY USECASES 10;
CREATE MODELS;
CREATE API CONTROLLERS;
CREATE API SERVICE;
CREATE COMPONENTS REACT;
```

### 5. Build Your Project

```bash
wrm build
```

Your application-starter is now generated!

---

## Usage

### Commands

`wrm <init|build|run|deploy|test|list|database|help> [options]`

- `init`    - Initialize a new project
- `build`   - Build the project
- `run`     - Run the generated API or MCP project
- `deploy`  - Run one of the project's publish scripts
- `test`    - Test database connectivity
- `list`    - List project components for debugging
- `database` - Check the project's database connection
- `help`    - Show help

#### `wrm init [ProjectName] [WebComponentType]`

Creates a new WormScript project structure (a `.wrm/` folder with starter `<ProjectName>.wrm` and `<ProjectName>.sql` scripts). A base set of components is created for each entity table in the required web framework form.

`ProjectName` is optional — if omitted, the current folder name is used as the project name:

```bash
wrm init                      # uses the current folder name as the project name
wrm init MyProject            # explicit project name
wrm init MyProject react      # React components
wrm init MyProject coreui     # CoreUI components
```

#### `wrm build`

Executes the .wrm script and generates all code.

```bash
wrm build
```

If the `.wrm` folder holds more than one script, name the one to use: `wrm build MyProject`.

#### `wrm run [api|mcp] [script]`

Runs the generated API (the default) or MCP project.

```bash
wrm run
wrm run mcp
```

#### `wrm deploy [target]`

Runs `publish-<target>.ps1` from the solution's `Development/` folder. The default is `docker`; others are `docker-api`, `docker-mcp`, `docker-cloudflare`, `docker-single` and `dotnet`.

```bash
wrm deploy
wrm deploy docker-single
```

> ⚠️ `wrm run`, `wrm deploy` and most `wrm list` options read the script first, and with it run the feature scripts, `DATABASE RUN` and `DATABASE SEED`. If the script has `SCHEMA <name> DROP`, they drop that schema too. `wrm list features`, `wrm list connection` and `wrm test connection` stop before any of that.

#### `wrm test connection`

Tests database connectivity.

```bash
wrm test connection
```

#### `wrm list [OPTION]`

Lists project components for debugging.

Options:
- `ENTITIES` - All entity tables
- `MODELS` - Generated models
- `PORTS` - API ports configuration
- `TEMPLATES` - Available templates
- `TABLES` - Database tables
- `FEATURES` - Enabled features
- `SCRIPTS` - The `.wrm` scripts in the project
- `CONFIG` - Configuration settings
- `CONNECTION` - Database connection info (masked)

```bash
wrm list tables
wrm list features
```

#### `wrm database`

Opens the script's database connection to check it, and shows the database type.

```bash
wrm database
```

#### `wrm help [command]`

Shows help information.

```bash
wrm help
wrm help init
wrm help build
```

---

### WRM Script Syntax

WormScript uses a simple, declarative syntax. Keywords are written in capitals, and every `CREATE` command ends with a semicolon:

#### Basic Structure

```wrm
-- Comments start with -- or //

CREATE PROJECT ProjectName
    CONNECTION POSTGRES 'Host=localhost;Database=mydb;Username=user;Password=pass'
    FEATURE SWAGGER              -- Enable Swagger docs
    FEATURE SOFT DELETE;         -- Use soft delete (is_deleted column)
    -- FEATURE HARD DELETE       -- Alternative: permanent deletion (the default)

DATABASE RUN '.wrm/schema.sql';

CREATE MODELS;              -- Generate model classes
CREATE API CONTROLLERS;     -- Generate API controllers
CREATE API SERVICE;         -- Generate microservice code
CREATE COMPONENTS REACT;          -- Generate web components
CREATE TESTDATA IFEMPTY USECASES 10; -- Generate test data
```

#### Commands

| Command | Description |
|---------|-------------|
| `CREATE PROJECT <name>` | Initialize project configuration (required first) |
| `DATABASE RUN '<filepath>'` | Execute SQL script during schema creation phase (before code generation) |
| `DATABASE SEED '<filepath>'` | Execute seed script AFTER schema and code generation (for reference data, no conflicts) |
| `CREATE MODELS` | Generate C# model classes from database tables |
| `CREATE API SERVICE` | Generate the API project (`{Name}Api/`) |
| `CREATE API CONTROLLERS` | Generate a controller for each table |
| `CREATE MCP SERVICE` | Generate Model Context Protocol (MCP) server project |
| `CREATE RPC SERVICE` | Generate JSON-RPC 2.0 server project (`{Name}Rpc/`) with `POST /rpc/{entity}` endpoints |
| `CREATE RABBITMQ SERVICE` / `CREATE RABBITMQ SUBSCRIBERS` | Generate the RabbitMQ subscriber project / per-entity consumer classes (requires `FEATURE RABBITMQ`) |
| `CREATE SERVICE WORKER` | Generate a standalone Worker Service project (`{Name}Worker/`) — bare `BackgroundService`, no HTTP surface |
| `CREATE WEBSITE <REACT\|COREUI\|TAILCOMPLETE>` | Scaffold the whole-app web project shell (one-time; per-entity components then come from `CREATE COMPONENTS`) |
| `CREATE COMPONENTS <REACT\|COREUI\|TAILCOMPLETE>` | Generate per-entity web UI components |
| `CREATE AZURE CONTAINER` / `CREATE AZURE FUNCTIONS` | Generate Azure deployment artifacts (Bicep, GitHub Actions) |
| `CREATE AWS CONTAINER` | Generate AWS ECS Fargate deployment artifacts (CloudFormation, GitHub Actions, ECR/RDS) |
| `CREATE LOOKUP ON '<table>' BY '<fields>'` | Generate lookup/finder methods (see [CREATE LOOKUP](#create-lookup)) |
| `CREATE MODEL FLAT <name> FROM <t> WHERE\|WITH (<tables>)` | Generate a flat (horizontally joined) read model |
| `CREATE MODEL TREE <name> FROM <t> WHERE\|WITH\|EXPANDING\|HAVING (<tables>)` | Generate a hierarchical (nested) read model |
| `CREATE TESTDATA [IFEMPTY] [USECASES <n>]` | Add random rows to your own tables |
| `CREATE TESTTABLE [name]` | Create a table with one column of each data type; goes before `CREATE MODELS` |


#### Connection Strings

```wrm
-- PostgreSQL
CONNECTION POSTGRES 'Host=localhost:5432;Database=mydb;Username=user;Password=pass'

-- MySQL
CONNECTION MYSQL 'Server=localhost;Database=mydb;User=user;Password=pass'
```

#### DATABASE RUN vs DATABASE SEED

Two commands execute SQL scripts at different stages:

**DATABASE RUN** — Executes during schema creation (early in the build):
- Used for: Creating tables, adding columns, defining schemas, custom functions
- Timing: Runs during `CREATE MODELS` stage
- Use when: Tables need to exist before code generation

```wrm
DATABASE RUN '.wrm/MyProject.sql';          -- Main schema
DATABASE RUN 'sql/custom-functions.sql';   -- Database functions
```

**DATABASE SEED** — Executes at the very end (after everything is built):
- Used for: Populating lookup tables, seeding reference data, inserting default records
- Timing: Runs after all code generation and features are processed
- Use when: Data should be inserted after the schema is complete to avoid conflicts with WRM-generated seed data

```wrm
DATABASE SEED 'sql/seed-enums.sql';        -- Populate ENUM tables
DATABASE SEED 'sql/seed-organisations.sql'; -- Create default organisations
DATABASE SEED 'sql/seed-roles.sql';        -- Seed default roles/permissions
```

**Key difference:** Use `DATABASE SEED` to avoid conflicts when features (like `AUTH` or `ORGANISATIONS`) also seed data.

---

### Composite Models — FLAT and TREE

Composite models join two or more tables and generate a read-only API endpoint with a flattened or nested JSON structure.

#### FLAT models

Produce a horizontally joined result set — one row per child match (Cartesian expansion).

```wrm
-- INNER JOIN: only parents that have a matching child
CREATE MODEL FLAT UserSubmissions FROM submissions WHERE (users);

-- LEFT JOIN: all parents, null columns if no child match
CREATE MODEL FLAT EventDetails FROM events WITH (locations);
```

Generated JSON (FLAT):
```json
[
  { "submissionId": 1, "submissionTitle": "My Entry", "userId": 3, "userName": "Alice", "email": "alice@example.com" }
]
```

#### TREE models — child collections

Produce a hierarchical result with `List<ChildDto>` properties.

```wrm
-- LEFT JOIN: all parents, empty list if no children
CREATE MODEL TREE UserWithSubmissions FROM users WITH (submissions);
```

Generated JSON (TREE WITH):
```json
[
  { "userId": 1, "userName": "Alice", "submissions": [
      { "submissionId": 1, "submissionTitle": "My Entry" }
  ]}
]
```

#### TREE models — FK expansion

`EXPANDING` and `HAVING` replace a foreign key column on the parent with a full nested object.

```wrm
-- Replace location_id on events with a full LocationDto object
CREATE MODEL TREE EventWithLocation FROM events EXPANDING (locations);

-- Expand multiple FK references in one model
CREATE MODEL TREE SubmissionExpanded FROM submissions EXPANDING (users, events);
```

Generated JSON (TREE EXPANDING):
```json
[
  {
    "submissionId": 1,
    "submissionTitle": "My Entry",
    "user": { "userId": 3, "userName": "Alice" },
    "event": { "eventId": 2, "eventName": "Hackathon 2026" }
  }
]
```

#### Join variant summary

| Variant | JOIN type | Result |
|---------|-----------|--------|
| `WHERE` | INNER JOIN | only parents with ≥1 matching child |
| `WITH` | LEFT OUTER JOIN | all parents; null columns / empty list if no match |
| `EXPANDING` | LEFT OUTER JOIN | FK column replaced by nested object; object is `null` if FK is null or ref missing |
| `HAVING` | INNER JOIN | FK column replaced by nested object; only parents with a non-null matched reference returned |

---

### Features System

WormScript includes a modular feature system. Enable features with the `FEATURE` sub command:

```wrm
CREATE PROJECT <name>
    CONNECTION POSTGRES '...'
    FEATURE SWAGGER              -- OpenAPI/Swagger documentation (enabled by default; use NOSWAGGER to disable)
    FEATURE SOFT DELETE          -- Soft delete (is_deleted column); mutually exclusive with HARD DELETE
    -- FEATURE HARD DELETE       -- Alternative: permanent deletion
    FEATURE BASE                 -- Base tracking columns (created_at, updated_at, is_deleted); auto-included by most features
    FEATURE ORGANISATIONS        -- Multi-tenancy: org hierarchy, scoped queries; auto-includes BASE + AUTH + USERS
    FEATURE USERS                -- User accounts, profiles, groups, communications; auto-includes BASE
    FEATURE AUTH                 -- JWT authentication, roles, permissions (RBAC); auto-includes BASE + USERS
    FEATURE FILEHANDLING         -- File attachment endpoints; auto-includes BASE + USERS + AUTH (add FEATURE ORGANISATIONS for org-scoped files)
    FEATURE ENTITYCONFIG         -- Key-value metadata on any entity; auto-includes BASE
    FEATURE GRAPHQL              -- HotChocolate GraphQL API layer
    FEATURE MULTIAPP             -- Multi-application project layout; auto-includes AUTH + BASE + USERS
    FEATURE SUBSCRIBERS          -- Event subscriber scaffolding; auto-includes BASE + USERS + AUTH
    FEATURE MESSAGING            -- Direct messages, conversations, system notifications; auto-includes BASE + USERS + AUTH
    FEATURE INTEGRATIONS         -- External-system connections and entity mappings; auto-includes BASE
    FEATURE FORMS                -- User-defined forms, schedules and submissions; auto-includes BASE + USERS + AUTH
    FEATURE LINKEDIN             -- "Sign In with LinkedIn" (OIDC); server-side token exchange; auto-includes AUTH (+ USERS + BASE)
    FEATURE CHATBOT              -- In-app AI chatbot; server-side proxy to an MCP/AI service; standalone (composes with AUTH)
    FEATURE ADDITIONAL           -- Per-entity <Entity>Additional.cs partial controller for hand-written endpoints; never overwritten on rebuild
    FEATURE REDIS 'localhost:6379'                       -- Redis distributed caching
    FEATURE RABBITMQ 'amqp://guest:guest@localhost:5672/'; -- RabbitMQ event publishing/notification
```

See [FEATURES.md](FEATURES.md) for full list and descriptions.

**Feature Dependencies:**

Features automatically enable their dependencies. For example:
- `ORGANISATIONS` auto-includes `BASE`, `AUTH`, and `USERS` (forces full auth stack)
- `USERS` auto-includes `BASE`
- `AUTH` auto-includes `BASE` and `USERS` (does NOT auto-include `ORGANISATIONS`)
- `FILEHANDLING` auto-includes `BASE`, `USERS` and `AUTH`. It does **not** auto-include `ORGANISATIONS` — declare that alongside it if you want organisation-scoped attachments (org-filtered lookups, per-organisation root folders, and an `organisationId` argument on the attachment service/controller methods)
- `ENTITYCONFIG` auto-includes `BASE`
- `MESSAGING` auto-includes `BASE`, `USERS` and `AUTH`
- `SUBSCRIBERS` auto-includes `BASE`, `USERS`, and `AUTH`
- `MULTIAPP` auto-includes `AUTH` (and transitively `BASE` + `USERS`)
- `INTEGRATIONS` auto-includes `BASE`
- `FORMS` auto-includes `BASE`, `USERS` and `AUTH`
- `LINKEDIN` auto-includes `AUTH` (and transitively `USERS` + `BASE`)
- `CHATBOT` is standalone — no auto-includes (composes with `AUTH` for user context)

> ⚠️ **`FEATURE MCP` does not exist.** MCP is enabled via `CREATE MCP SERVICE` / `CREATE MCP CONTROLLERS`; writing `FEATURE MCP` is a syntax error, as is `FEATURE AZURE` / `FEATURE AWS`. `FEATURE RPC` is accepted by the parser but generates nothing on its own — use `CREATE RPC SERVICE` / `CREATE RPC CONTROLLERS`.

---

## Project Structure

After running `wrm init MyProject react` and `wrm build`, you get:

```
MyProject/
├── .wrm/
│   ├── MyProject.wrm              # Build script
│   └── MyProject.sql              # Database schema
│
├── MyProjectData/                 # Data Access Layer
│   ├── Config/
│   │   └── DbConnectionConfig.cs
│   ├── Database/
│   │   └── BaseRepository.cs      # Base repository class
│   ├── Models/
│   │   ├── IDatabaseModel.cs      # Model interface
│   │   ├── UserDbModel.cs         # Entity models
│   │   ├── UserFlatModel.cs       # Flat/joined models
│   │   └── UserTreeModel.cs       # Hierarchical models
│   ├── Repositories/
│   │   ├── UserRepository.cs      # Dapper CRUD operations
│   │   └── ...
│   └── MyProjectData.csproj
│
├── MyProjectApi/                  # API Service Layer
│   ├── Controllers/
│   │   ├── UserController.cs
│   │   └── ...
│   ├── GraphQL/                   # (if GRAPHQL feature enabled)
│   │   ├── UserQLQuery.cs
│   │   └── UserQLMutation.cs
│   ├── Security/                  # (if AUTH feature enabled)
│   │   ├── AuthController.cs
│   │   └── JwtTokenService.cs
│   ├── Config/
│   ├── Logging/
│   ├── Program.cs
│   ├── appsettings.json
│   └── MyProjectApi.csproj
│
├── MyProjectMCP/                  # MCP server (CREATE MCP SERVICE)
│
├── MyProjectReact/                # Web UI (React)
│   ├── src/
│   │   ├── components/
│   │   │   └── project/
│   │   │       └── User/
│   │   │           ├── UserApi.js
│   │   │           ├── UserForm.jsx
│   │   │           ├── UserTable.jsx
│   │   │           ├── UserCard.jsx
│   │   │           └── UserDropdown.jsx
│   │   ├── routes/
│   │   └── layouts/
│   └── package.json
│
├── MyProject.Tests/               # Unit Tests
│   ├── UserDbFullTests.cs
│   ├── UserDbQuickTests.cs
│   └── MyProject.Tests.csproj
│
├── Development/                   # Solution-root Docker & deployment (not per-project)
│   ├── Docker/
│   │   ├── docker-compose.yml
│   │   ├── docker-compose.prod.yml
│   │   ├── Dockerfile.api
│   │   ├── Dockerfile.mcp         # when an MCP project is generated
│   │   └── Dockerfile.subscriber  # when a RabbitMQ subscriber is generated
│   ├── publish-docker*.ps1        # deployment scripts
│   └── .env                       # compose variables (ports, cert)
│
├── .env.myproject                 # Project secrets (JWT key, first admin password) — not in git
│
├── Documentation/                 # Markdown guides (Features, Docker-Development, …)
│
└── MyProject.sln                  # Solution file
```

> Each backend project (`MyProjectApi`, `MyProjectMCP`, …) keeps only a slim `Development/` folder for project-specific bits (`make-devcert.ps1`, app `.env.*`, `.gitignore`).

---

## Generated Output

### API Controllers

For each table, WormScript generates:

**UserController.cs:**
```csharp
[ApiController]
[Route("api/[controller]")]
public class UserController : ControllerBase
{
    private readonly UserRepository _repository;

    [HttpGet]
    public async Task<IActionResult> GetAll() { ... }

    [HttpGet("paged")]
    public async Task<IActionResult> GetAllPaged(int page, int pageSize) { ... }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id) { ... }

    [HttpPost]
    public async Task<IActionResult> Create([FromBody] UserDbModel model) { ... }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, [FromBody] UserDbModel model) { ... }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id) { ... }

    // Custom finder methods based on column annotations
    [HttpGet("email/{email}")]
    public async Task<IActionResult> FindByEmail(string email) { ... }
}
```

### Data Models

WormScript generates a dual-model architecture:

**DbModels (internal, snake_case for Dapper):**
```csharp
internal class UserDbModel : IDatabaseModel
{
    public int user_id { get; set; }
    public DateTime created_at { get; set; }
    public int? created_by { get; set; }
    public bool is_deleted { get; set; }
    public string username { get; set; }
    public string email { get; set; }
}
```

**DTOs (public, PascalCase for API with XML docs):**
```csharp
public class UserDto
{
    /// <summary>
    /// Unique identifier for the User
    /// </summary>
    [JsonIgnore]
    public int Id { get; set; }

    /// <summary>
    /// Username (required)
    /// </summary>
    public string Username { get; set; }

    /// <summary>
    /// Email (required)
    /// </summary>
    public string Email { get; set; }
}
```

**Mappers** are generated to convert between DbModel and DTO internally in the repository layer. Controllers and services work exclusively with DTOs.

**Flat Models:** Read-only models for joined queries across tables (see [Flat and Tree Models](#flat-and-tree-models)).

**Tree Models:** Hierarchical models with nested sub-objects for parent-child relationships.

### Dapper Repositories

**UserRepository.cs:**
```csharp
public class UserRepository : BaseRepository
{
    public async Task<UserDbModel> GetById(int id) { ... }
    public async Task<IEnumerable<UserDbModel>> GetAll() { ... }
    public async Task<PagedResult<UserDbModel>> GetAllPaged(int page, int pageSize) { ... }
    public async Task<int> Create(UserDbModel model) { ... }
    public async Task<bool> Update(UserDbModel model) { ... }
    public async Task<bool> Delete(int id) { ... }
    public async Task<bool> Upsert(UserDbModel model) { ... }

    // Custom finders based on ## annotations
    public async Task<UserDbModel> FindByEmail(string email) { ... }
}
```

### Web Components

**UserApi.js:**
```javascript
const API_BASE = '/api/user';

export const UserApi = {
    getAll: () => fetch(API_BASE),
    getById: (id) => fetch(`${API_BASE}/${id}`),
    create: (data) => fetch(API_BASE, { method: 'POST', body: JSON.stringify(data) }),
    update: (id, data) => fetch(`${API_BASE}/${id}`, { method: 'PUT', body: JSON.stringify(data) }),
    delete: (id) => fetch(`${API_BASE}/${id}`, { method: 'DELETE' }),
};
```

---

## Configuration

### Database Annotations

Use SQL comments to control code generation:

```sql
CREATE TABLE users(
    userId INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    email VARCHAR(255) NOT NULL,           
    username VARCHAR(255) NOT NULL,
    organization_id INTEGER,                -- '_id' allows for automatic foreign key detection
    nickname VARCHAR(100)
);
COMMENT ON COLUMN users.email IS '##';       -- Creates FindByEmail() method in API
COMMENT ON COLUMN users.username IS '##';    -- Creates FindByUsername() method in API
COMMENT ON COLUMN users.nickname IS 'HIDE';  -- field is hidden from API and UI

COMMENT ON TABLE users IS 'PAGED';          -- API must use the skip & take parameters for paging
```

The `##` annotation tells WormScript to generate a finder method for that column. Only `COMMENT ON` statements are read: a `-- ##` comment in the SQL file does nothing. A column has one comment, so combine keywords in it, with `##` first: `'##, NAME'`.

### Special Comment Annotations

#### FindBy
Creation of a lookup/finder method for the field.

```sql
COMMENT ON COLUMN table.field IS '##'           -- FindBy{Field}()
COMMENT ON COLUMN table.field IS '## PAGED'     -- FindBy{Field}() with skip/take pagination
COMMENT ON COLUMN table.field IS '##, SORT col ASC'       -- FindByOrdered{Field}() with ORDER BY
COMMENT ON COLUMN table.field IS '##, TOP 10'             -- FindByLimited{Field}() with LIMIT
COMMENT ON COLUMN table.field IS '##, SORT col DESC TOP 5' -- FindByOrderedLimited{Field}()
```

`SORT <col> [ASC|DESC]` adds an `ORDER BY` clause to the generated query. `TOP n` / `LIMIT n` (synonyms) add a row limit. Tables with any SORT or LIMIT annotation use the raw-SQL repository template automatically.

#### Name
Marks the field as a "name" field for display purposes.
```sql
COMMENT ON COLUMN table.field IS 'NAME'
```
Every table should have one field as the designated name field. If one is not specified, WormScript will look for common candidates like `name`, `title`, or `description`.
This may be used in dropdowns and other UI elements. It doesn't have to be unique.

#### Hide 
Hides the field from API and UI.
```sql
COMMENT ON COLUMN table.field IS 'HIDE'
```
    
#### Enumeration tables 
Defines the table as an enumeration.
```sql
COMMENT ON TABLE table IS 'ENUM'
```

#### PAGED tables
Marks the table for paginated API endpoints. Generated controllers and repositories will include `skip` and `take` parameters.
```sql
COMMENT ON TABLE table IS 'PAGED'
```

#### Default sort order
Sets the default `ORDER BY` for `GetAll` / `GetAllAsync` queries on the table. Column name is snake_case; direction defaults to `ASC`.
```sql
COMMENT ON TABLE employees IS 'SORT last_name ASC'
COMMENT ON TABLE news_articles IS 'SORT published_at DESC'
```

#### READONLY tables
Marks a table as read-only. No insert, update, or delete methods are generated.
```sql
COMMENT ON TABLE table IS 'READONLY'
```

#### HISTORY tables
Keeps every version of a row. WRM creates a shadow table `<table>_history` and two triggers that copy the outgoing row into it before an update or delete replaces it, and generates `GET api/<entity>/{id}/history` returning the current record followed by each superseded version, newest first. Nothing is generated *for* the shadow table — it is read only through the parent's history endpoint.
```sql
COMMENT ON TABLE contracts IS 'HISTORY'
```
It does not change how the table deletes. Under `FEATURE SOFT DELETE` a delete is still an `UPDATE` setting `is_deleted`, and `GetDeleted()`, `Restore()` and the `includeDeleted` parameters still read from the main table as usual — the trigger just records each superseded version along the way. Restore-on-insert also stays enabled: it overwrites a soft-deleted row, so the trigger archives that version first and nothing is lost by reusing the row.

The history endpoint is guarded like `Get`: 404 on an unknown id, and with `FEATURE ORGANISATIONS` a 403 for a record outside the caller's organisation (decided from the live row, so a hard-deleted record's archive is no longer reachable). On a `PAGED` table it takes the same `skip`/`take` as the other list endpoints, the window covering the current row and its archive together; on a `CACHED` table history is served uncached.

Note that `TRUNCATE` bypasses row triggers and archives nothing, and that archive volume is unmanaged — every modification writes a row.

#### Attachment support
When the `FILEHANDLING` feature is enabled, attachment endpoints are generated for tables that opt in. By default, tables must explicitly include the `ATTACHMENTS` keyword in their table comment. If `FileHandlingByDefault` is enabled in config, all eligible tables get attachments unless they opt out with `NOATTACHMENTS`.
```sql
COMMENT ON TABLE documents IS 'PAGED, ATTACHMENTS'    -- opt-in to file attachments
COMMENT ON TABLE lookups IS 'ENUM, NOATTACHMENTS'      -- explicitly opt-out
```

#### Route grouping (`ROUTE=<group>`)
Controls the URL prefix of the generated controller. By default, controllers are generated at `api/<table>`. Adding `ROUTE=<group>` to the table comment routes that controller under `api/<group>/<table>`, letting you partition the API surface by domain without splitting projects.

```sql
COMMENT ON TABLE archimate_exchange_files IS 'PAGED, ROUTE=archimate';
-- generated route: api/archimate/archimateexchangefiles

COMMENT ON TABLE ai_agents IS 'PAGED, ROUTE=ai';
-- generated route: api/ai/aiagents
```

The annotation is parsed out of the table comment before other keywords — it can appear in any position alongside `ENUM`, `PAGED`, `TREE`, `FLAT`, etc. Values are case-sensitive and must not contain whitespace, commas, or semicolons.

**Precedence** (highest to lowest):
1. `ROUTE 'api/<group>'` on the `CREATE API CONTROLLERS` script command (see below) — overrides every table's annotation for that batch
2. `ROUTE=<group>` in the table comment
3. Default `api`

#### `CREATE API CONTROLLERS` script overrides
The `.wrm` script can generate controllers in batches with an explicit route prefix and/or a filtered table list. This is how multi-service layouts are assembled — one `CREATE API CONTROLLERS` per route group, writing into its own project folder.

```wrm
CREATE API CONTROLLERS ROUTE 'api/archimate' TABLES archimate_exchange_files archimate_element_classifications;
CREATE API CONTROLLERS ROUTE 'api/ai' TABLES ai_agents ai_skills ai_suggestions;
CREATE API CONTROLLERS;   -- everything else at default api/<table>
```

- `ROUTE '<prefix>'` — sets the URL prefix for every controller generated in this batch. Overrides any `ROUTE=` annotation on the included tables.
- `TABLES t1 t2 ...` — restricts generation to the listed tables. Separate the names with spaces, not commas, and put it last: the list runs to the semicolon. Omit to include all tables.

A common pattern is to pair this with SQL annotations so architecture-as-data drives the default layout, and the build script only overrides when the distribution needs to change.

#### `SERVICE=<suffix>` (reserved)
Reserved for multi-project scaffolding (Option B). Parsed and stored on the table model but not yet emitted by the generator.

### Column Naming Conventions
Columns with certain names are treated specially for UI generation:

| Column Name Contains |  UX Effect |
|----------------------|------------|
| latitude | UX builds data-entry and validation relevant to a latitude or longitude |
| longitude | UX builds data-entry and validation relevant to a latitude or longitude |
| email| Email UX and validation |
| password| Password UX and validation |
| enum| Builds radio selection based on the referenced ENUM TABLE |
| w3w | UX data-entry and handling for What3Words |



## Database Support

### PostgreSQL (Recommended)

```sql
CREATE TABLE users(
    userId INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    username VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Features:**
- `GENERATED ALWAYS AS IDENTITY` for auto-increment
- `LIKE` clause for table inheritance
- `TIMESTAMPTZ` for timestamps
- JSON/JSONB support
- Schema support

### MySQL (Partial support)

```sql
CREATE TABLE users(
    userId INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Examples

### Complete Example

**1. Create project:**
```bash
wrm init BlogApp react
cd BlogApp
```

**2. Define schema (.wrm/BlogApp.sql):**
```sql
DROP TABLE IF EXISTS posts;
CREATE TABLE posts(
    post_id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    author_id INTEGER NOT NULL,
    published_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    is_deleted BOOLEAN NOT NULL DEFAULT FALSE
);
COMMENT ON COLUMN posts.author_id IS '##';

DROP TABLE IF EXISTS comments;
CREATE TABLE comments(
    comment_id INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    post_id INTEGER NOT NULL,
    content TEXT NOT NULL,
    author_name VARCHAR(255),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    is_deleted BOOLEAN NOT NULL DEFAULT FALSE
);
COMMENT ON COLUMN comments.post_id IS '##';
```

**3. Configure build (.wrm/BlogApp.wrm):**
```wrm
CREATE PROJECT BlogApp
    CONNECTION POSTGRES 'Host=localhost:5432;Database=blogapp;Username=postgres;Password=postgres'
    FEATURE SWAGGER
    FEATURE SOFT DELETE
    FEATURE BASE
    FEATURE USERS;

DATABASE RUN '.wrm/BlogApp.sql';

CREATE TESTDATA IFEMPTY USECASES 20;
CREATE MODELS;
CREATE API SERVICE;
CREATE API CONTROLLERS;
CREATE COMPONENTS REACT;
```

**4. Build:**
```bash
wrm build
```

**5. Run API:**
```bash
cd BlogAppApi
dotnet run
```

Your API is now running with:
- `GET /api/posts` - Get all posts (with `skip` and `take` if the table is `PAGED`)
- `GET /api/posts/{id}` - Get post by ID
- `GET /api/posts/findbyauthorid` - Get posts by author
- `POST /api/posts` - Create post
- `PUT /api/posts` - Update post
- `DELETE /api/posts/delete/{id}` - Soft delete post
- `PUT /api/posts/restore/{id}` - Restore a deleted post
- `GET /api/comments/findbypostid` - Get comments by post

---

## Flat and Tree Models

WormScript can generate composite models that join data from multiple tables. These are read-only models useful for API responses that combine related data.

### Flat Models

Flat models join columns from related tables into a single denormalized model.

**FLAT takes `WHERE` or `WITH`, and the choice is only about which rows come back** — FK direction is detected automatically, so the same keyword works whether the parent holds the reference (`users.organisation_id`) or the child holds the parent's ID (`stars.star_system_id`):

| Keyword | JOIN | Rows returned |
|---------|------|---------------|
| `WHERE` | INNER | only parents with a match |
| `WITH` | LEFT OUTER | all parents; child columns `null` where unmatched |

`EXPANDING` and `HAVING` are **TREE-only** — see [Tree Models](#tree-models) below.

```wrm
-- Child holds the FK: star_system_id appears in stars and planets
CREATE MODEL FLAT StarSystemDetail FROM star_systems WITH stars, planets;

-- Parent holds the FK: organisation_id appears in the users table - same keyword, direction auto-detected
CREATE MODEL FLAT UserDetail FROM users WITH organisations;

-- Only star systems that actually have stars (INNER JOIN)
CREATE MODEL FLAT PopulatedSystems FROM star_systems WHERE stars;
```

### Tree Models

Tree models create hierarchical structures with nested sub-objects using Dapper multi-mapping. The generated repository uses SQL joins and splits results into parent/child objects.

```wrm
CREATE MODEL TREE StarSystemTree FROM star_systems WITH stars, planets;
```

This generates a model where `StarSystemTree` contains nested collections of `Star` and `Planet` objects.

---

## CREATE LOOKUP

The `CREATE LOOKUP` command generates additional finder methods (repository + API endpoint) for a table, allowing you to query records by one or more columns. This is the script-based equivalent of using `##` column comments but gives you explicit control over multi-column lookups and custom naming.

### Syntax

```wrm
CREATE LOOKUP ["<name>"] ON '<table_name>' BY '<field_list>';
```

| Part | Required | Description |
|------|----------|-------------|
| `"<name>"` | No | Optional custom name for the generated method. If omitted, WormScript generates one automatically as `FindBy<Field1>[And<Field2>...]` |
| `ON '<table_name>'` | Yes | The database table to create the lookup for. Must be a table already read by `CREATE MODELS` |
| `BY '<field_list>'` | Yes | One or more column names to look up by, joined with `&` for compound lookups |

### Examples

**Single-column lookup:**
```wrm
CREATE LOOKUP ON 'attachments' BY 'attachment_type';
```
Generates `FindByAttachmentType(string attachmentType)` — returns all attachments matching the given type.

**Multi-column lookup:**
```wrm
CREATE LOOKUP ON 'entity_attachments' BY 'entity_id&entity_type&organisation_id';
```
Generates `FindByEntityIdAndEntityTypeAndOrganisationId(int entityId, string entityType, int organisationId)` — returns all entity attachments for a specific entity within an organisation.

**Custom-named lookup:**
```wrm
CREATE LOOKUP "FindActiveByOrg" ON 'entity_attachments' BY 'availability_policy_id&organisation_id';
```
Generates `FindActiveByOrg(int availabilityPolicyId, int organisationId)` instead of the auto-generated name.

### What Gets Generated

For each `CREATE LOOKUP`, WormScript generates:

1. **Repository method** — A Dapper query method in the entity's repository class that accepts the lookup column(s) as parameters and returns matching records.
2. **API endpoint** — A `GET` route on the entity's controller, e.g. `GET /api/entityattachment/attachmenttype/{attachmentType}`.
3. **FindBy API endpoint** — A controller method wired to call the repository finder.

### Usage Notes

- `CREATE LOOKUP` must appear **after** `CREATE MODELS` in your `.wrm` script, as the table metadata must be loaded first.
- The table name should match the database table name (snake_case), not the model name.
- Column names in the `BY` clause must be actual database column names (snake_case).
- Duplicate lookups (same fields on the same table) are silently skipped.
- Features like `AUTH` and `FILEHANDLING` automatically register their own lookups via internal `.wrm` scripts — you don't need to add those manually.

### Real-World Example

```wrm
CREATE PROJECT MyApp
    CONNECTION POSTGRES 'Host=localhost;Database=myapp;Username=postgres;Password=postgres'
    FEATURE ORGANISATIONS        -- attachments get an organisation_id
    FEATURE FILEHANDLING;

DATABASE RUN '.wrm/MyApp.sql';

CREATE MODELS;

-- Custom lookups beyond what ## annotations provide
CREATE LOOKUP ON 'attachments' BY 'attachment_type';                        -- All attachments of a given type
CREATE LOOKUP ON 'attachments' BY 'storage_type_id&organisation_id';        -- All attachments for an org stored a certain way
CREATE LOOKUP ON 'entity_attachments' BY 'entity_id&entity_type&organisation_id';  -- All attachments for a specific entity

CREATE API SERVICE;
CREATE API CONTROLLERS;
CREATE COMPONENTS REACT;
```

---

## Template Fragment System (WRM_APPLY)

Templates can include reusable fragment files using the `//WRM_APPLY` directive. Fragment files are prefixed with `#` and contain reusable code blocks.

```csharp
// In a controller template:
//WRM_APPLY "#GetAllPaged.cs"
//WRM_APPLY "#MetaData.cs"
//WRM_APPLY "#JsonSchema.cs"
```

At build time, each `//WRM_APPLY` directive is replaced with the contents of the referenced fragment file. Fragment files support all the same WRM conditional blocks and token replacements as regular templates.

Available fragment templates:
| Fragment | Description |
|----------|-------------|
| `#GetAllPaged.cs` | GetAll endpoint with optional pagination |
| `#FindBy.cs` | Repository FindBy method |
| `#FindByApi.cs` | Controller FindBy endpoint |
| `#FindByOrg.cs` | Organisation-scoped FindBy method |
| `#MetaData.cs` | Metadata endpoint returning entity field definitions |
| `#JsonSchema.cs` | JSON Schema endpoint for the entity DTO |
| `#HardDelete.cs` | Permanent delete endpoint |
| `#SoftDelete.cs` | Soft-delete endpoint with optional force-delete |

---

## Naming Conventions

WormScript intelligently converts between naming conventions:

| Context | Convention | Example |
|---------|------------|---------|
| Database | snake_case | `user_profile` |
| C# Classes | PascalCase | `UserProfile` |
| C# Properties | PascalCase | `UserProfile` |
| JavaScript | camelCase | `userProfile` |
| UI Labels | Spaced | `User Profile` |
| Singular Forms | Auto | `users` -> `User` |

---

## Dependencies

### Runtime Requirements
- .NET 11 SDK
- Database server (PostgreSQL or MySQL)

### Generated Project Dependencies

The generated projects include:
- ASP.NET Core (.NET 11)
- Dapper 2.1.100
- Npgsql (for PostgreSQL)
- Serilog (logging)
- Swashbuckle.AspNetCore + Annotations (Swagger/OpenAPI)
- Optional: JWT Bearer, Entity Framework Core, HotChocolate (GraphQL)

---

## License

Copyright (c) 2026 Furniss Software. All rights reserved.
Working the wording on an AGPL licence but bascially:
- I own the tool and license it to you use as you want;
- the code it generates is all yours to do with with whatever you want;
- however where it generates code that comes from 3rd party templates its up to you to verify if and how you can use it.

---

## Support

- **Documentation:** Check `.wrm/` folder examples after running `wrm init`
- **Issues:** Report them at [Alearian/WrmScript-Skills](https://github.com/Alearian/WrmScript-Skills/issues)
- **Changelog:** On the [NuGet page](https://www.nuget.org/packages/Wrm)
- **Database Connection:** Use `wrm test connection` to diagnose connectivity
- **Debugging:** Use `wrm list` commands to inspect project state

---

## Supported Technologies

### Backend
- **.NET 11** - Core framework
- **ASP.NET Core** - Web API
- **Entity Framework Core** - Schema reading
- **Dapper** - Generated CRUD operations with multi-mapping
- **Serilog** - Logging

### Frontend
- **React** - Modern UI library
- **React JSX** - Advanced component patterns
- **CoreUI** - Bootstrap-based admin templates

### Databases
- **PostgreSQL** (primary, fully supported)
- **MySQL** (supported)

### Docker
- **Docker** - Containerization of database + API
- **Docker Compose** - Multi-container orchestration

---

**Happy Coding with WormScript!**

*Transform your database into a ready-to-start application in minutes.*

**Version:** 3.11.1
**Framework:** .NET 11
**License:** Furniss Software (c) 2026