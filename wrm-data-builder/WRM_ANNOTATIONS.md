# WRM Annotation Reference

WRM reads PostgreSQL `COMMENT ON` statements to configure code generation behaviour. Comments are parsed at build time by `CommentParser.cs`.

---

## Table-Level Annotations

Set with: `COMMENT ON TABLE table_name IS 'KEYWORD[, KEYWORD, optional description]';`

Multiple keywords are comma-separated. A human-readable description can follow the keywords and is used in generated documentation.

| Keyword | Effect on WRM Code Generation |
|---|---|
| `ENUM` | Marks as enumeration/reference table. No pagination. Read-only API endpoints. No `LIKE base.tracking`. Pre-seeded rows appear in generated test data seed scripts. |
| `PAGED` | All list endpoints require `skip`/`take` parameters. Generated components include pagination controls. Use when row count expected > 10,000. |
| `READONLY` | No Create, Update, or Delete endpoints generated. GET only. Used for system-managed tables. |
| `EVENT` | Treated as an append-only audit/event log. No update or delete. No `LIKE base.tracking` needed (events record their own timestamp). |
| `HIDE` | Table is excluded entirely from generated API, repositories, and components. Useful for internal or infrastructure tables. |
| `ATTACHMENTS` | Generated API includes file attachment endpoints for this entity. Requires FILEHANDLING feature. |
| `NOATTACHMENTS` | Explicitly suppresses attachment endpoints even when FILEHANDLING feature is active. Use on tables that would normally inherit attachment support. |
| `TREE` | Generates hierarchical tree model. Entity has a self-referencing parent FK. Generated API includes recursive tree queries. |
| `FLAT` | Generates a flat/denormalised read model joining multiple tables. Read-only. |
| `USESERVICE` | Forces generation of a service layer class even if the table wouldn't normally get one. |
| `ASQUERY` | Repository uses raw SQL queries instead of ORM-style Dapper mapping. Auto-applied to tables with a geometry column or a `jsonb` column (Dapper.Contrib's Insert()/Update() silently drops jsonb columns otherwise) — no need to add it by hand for those. |
| `NOTESTCASES` | Skips test data generation for this table. ⚠️ **Not a parsed keyword.** `CommentParser` does not recognise it, so it falls through into the table's `Description`; `TestDataWriter` matches it with a raw `Comment.Contains("NOTESTCASES")` substring test. It therefore works, but it also matches a description that merely mentions the word, and it shows up in generated descriptions. Avoid it in new schemas until it is promoted to a real keyword. |
| `HISTORY` | Keep every version of every row. WRM creates a shadow table `<table>_history` plus triggers that archive the outgoing row on update and on delete, and generates `GET api/<entity>/{id}/history`. See below. |
| `SORT <col> [ASC\|DESC]` | Sets the default sort order for `GetAll` / `GetAllAsync` queries on this table. `<col>` is the snake_case column name. Direction defaults to `ASC` if omitted. Example: `SORT last_name ASC`. |

### Examples

```sql
COMMENT ON TABLE order_statuses IS 'ENUM';
COMMENT ON TABLE orders IS 'PAGED, ATTACHMENTS';
COMMENT ON TABLE audit_events IS 'EVENT, READONLY, NOATTACHMENTS';
COMMENT ON TABLE system_configs IS 'READONLY, HIDE';
COMMENT ON TABLE products IS 'PAGED, Catalogue of sellable products';
COMMENT ON TABLE employees IS 'SORT last_name ASC';
COMMENT ON TABLE news_articles IS 'SORT published_at DESC';
```

---

## `HISTORY` — keeping every version

Add `HISTORY` to a table whose past matters — a contract, a price, a consent record, anything you
may be asked to account for later:

```sql
CREATE TABLE contracts (
    contract_id     INTEGER PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
    LIKE base.tracking INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    contract_ref    VARCHAR(50)  NOT NULL UNIQUE,
    contract_title  VARCHAR(255) NOT NULL,
    contract_value  DECIMAL(12,2) NOT NULL DEFAULT 0
);
COMMENT ON TABLE contracts IS 'HISTORY';
```

WRM then creates `contracts_history` — the same columns, plus its own key
`contract_history_id`, a `history_recorded_at` timestamp and a `history_operation` flag (`'U'`
superseded, `'D'` became deleted) — and two database triggers that copy the outgoing row into it
whenever a row is updated or deleted.

**What you get.** `GET api/contracts/{id}/history` returns the current record followed by every
superseded version, newest first, as ordinary `ContractDto`s. Nothing else changes: no new DTO to
learn, and no model, repository or controller is generated for the shadow table at all.

**Only superseded versions are archived.** A record nobody has touched has no history rows — the
full story is the current row plus its history. A no-op update archives nothing.

**It does not change how deletes work.** Under `FEATURE SOFT DELETE` a delete still marks
`is_deleted` on the main table, and `GetDeleted`, `includeDeleted` and `restore` behave exactly as
they do on any other table — a restore simply archives the deleted version on its way out. Under
`FEATURE HARD DELETE` the row leaves the main table and its last version is in the shadow. You do
not choose between `HISTORY` and a delete strategy: they are independent.

**It is safe alongside a `UNIQUE` business key.** Re-inserting the business key of a soft-deleted
row reuses that row (WRM's restore-on-insert) — and because the trigger archives the dead version
first, nothing is lost by the reuse.

**Combining it with `PAGED` or `CACHED`.** Both are worth knowing before you annotate:

| Also annotated | Effect on the history endpoint |
|---|---|
| `PAGED` | It pages too, taking the same `skip` / `take` as the table's other list endpoints. One window covers the current row and its earlier versions as a single sequence, so page one starts at the current version. Worth having on any table whose history will grow. |
| `CACHED` | History is served **uncached**, deliberately — the cache holds current rows by id and cannot hold a list of versions for one id. The table's ordinary reads are still cached. |
| `PAGED, CACHED` | Nothing is cached at all. `PAGED` suppresses `CACHED` across the whole table, history or not, and the build now warns when it does. |

**What the endpoint enforces.** The same checks as `GET api/<entity>/{id}`: an unknown id is a 404,
and in a project with `FEATURE ORGANISATIONS` a record outside the caller's organisation is a 403.
Ownership is read from the live row. One consequence under `FEATURE HARD DELETE`: once the row is
physically gone, its archive is no longer reachable through the API, though it remains in the
shadow table.

### What to know before you use it

| | |
|---|---|
| Write it as | `HISTORY`, bare. No parameters, no second keyword. |
| Needs | A single-column primary key. Ignored with a warning on `READONLY` and `ENUM` tables, which never change. |
| Volume | Every modification writes a row, so a hot table's shadow outgrows it. WRM generates no retention or archiving policy — plan one yourself for high-churn tables. |
| `TRUNCATE` | Bypasses row triggers, so truncating the table archives nothing. |
| Adding a column later | Fine — each build reconciles the shadow's columns with the parent's. |
| An existing `<table>_history` | If you already have a table of that name that WRM did not create, the build fails rather than altering it. Rename yours first. |

The triggers are installed by `CREATE MODELS`, so a script that only runs
`CREATE API CONTROLLERS` will not create them.

---

## Column-Level Annotations

Set with: `COMMENT ON COLUMN table_name.column_name IS 'KEYWORD[, description]';`

| Keyword | Effect on WRM Code Generation |
|---|---|
| `##` | Generates a `FindBy{ColumnName}()` repository method and corresponding API endpoint. Apply to natural lookup keys and all FK columns. |
| `##&{field}` | Generates a `FindBy{ColumnName}By{Field}()` method — a scoped/filtered lookup. The `{field}` is a second column on the same table used to filter results (typically `organisation_id`). |
| `## PAGED` | Same as `##` but the generated FindBy method is paginated. Use when the lookup could return many rows. |
| `##, SORT <col> [ASC\|DESC]` | As `##`, and the generated `FindBy` method includes an `ORDER BY <col>` clause. Direction defaults to `ASC`. |
| `##, TOP <n>` / `##, LIMIT <n>` | As `##`, and the generated `FindBy` method includes a `LIMIT <n>` / `TOP` clause. `TOP` and `LIMIT` are synonyms. |
| `##, SORT <col> [ASC\|DESC] TOP <n>` | Combines sort and limit — generates `FindByOrdered{Sorted}Limited{ColumnName}()`. |
| `NAME` | Marks this column as the primary human-readable name/title for the entity. Used in generated dropdowns, labels, and display components. |
| `HIDE` | Column is excluded from generated DTOs and API responses. Data exists in the database and DbModel but is never exposed. Use for password hashes, internal tokens, system flags. |
| `SHOW` | Explicitly includes a column in responses in soft-delete scenarios where it might otherwise be suppressed. |

### `##` — FindBy lookup (most common annotation)

Apply `##` to:
- Natural business keys: `email`, `user_name`, `reference_code`, `product_sku`, `slug`
- All FK columns: `organisation_id`, `user_id`, `category_id`, `status_id`, etc.
- Any column a developer would commonly search or filter by

WRM automatically generates the `FindBy` methods from `##` annotations — **do not add `CREATE LOOKUP` commands manually**.

### `##&field` — Scoped FindBy

Use when a FK lookup must be filtered by a second column on the same table:

```sql
-- Find role_permissions by role_id, filtered to a specific organisation
COMMENT ON COLUMN role_permissions.role_id IS '##&organisation_id';

-- Find entity_configs by entity_type and entity_id together
COMMENT ON COLUMN entity_configs.entity_type IS '##&entity_id';
```

### `##, SORT` / `##, TOP` / `##, LIMIT` — ordered and limited FindBy

After the comma in a `##` comment you can place `SORT <col> [ASC|DESC]` and/or `TOP <n>` / `LIMIT <n>` directives (space-separated, order does not matter). WRM uses these to generate specialised method variants:

| Directives | Generated method prefix | Example method name |
|---|---|---|
| (none) | `FindBy` | `FindByOrganisationId()` |
| `SORT col` | `FindByOrdered` | `FindByOrderedOrganisationId()` |
| `TOP n` / `LIMIT n` | `FindByLimited` | `FindByLimitedOrganisationId()` |
| `SORT col TOP n` | `FindByOrderedLimited` | `FindByOrderedLimitedOrganisationId()` |

Tables that use any SORT/LIMIT annotation automatically use the raw-SQL repository template (`RepoAsQuery = true`) because Dapper ORM cannot parameterise `ORDER BY` / `LIMIT`.

```sql
-- Most recent 10 events for a connection
COMMENT ON COLUMN sync_events.connection_id IS '##, SORT synced_at DESC TOP 10';

-- All records for a user, ordered by name
COMMENT ON COLUMN items.owner_user_id IS '##, SORT item_name ASC';

-- Scoped lookup with limit (##& syntax also supports SORT/LIMIT)
COMMENT ON COLUMN messages.sender_user_id IS '##&organisation_id, SORT sent_at DESC LIMIT 50';
```

The same column can carry only one `##` directive — if you need both a plain `FindBy` and an ordered variant, use `CREATE LOOKUP` for the second form.

### Examples

```sql
COMMENT ON COLUMN users.email IS '##';
COMMENT ON COLUMN users.user_name IS '##';
COMMENT ON COLUMN users.passhash IS 'HIDE';
COMMENT ON COLUMN users.display_name IS 'NAME';

COMMENT ON COLUMN orders.order_ref IS '##';
COMMENT ON COLUMN orders.organisation_id IS '##&organisation_id';
COMMENT ON COLUMN orders.order_status_id IS '##';
COMMENT ON COLUMN orders.assigned_user_id IS '##';

COMMENT ON COLUMN products.product_sku IS '##';
COMMENT ON COLUMN products.product_name IS 'NAME';
COMMENT ON COLUMN products.category_id IS '##';
```

---

## LIKE Clauses — Base Schema Tables

WRM's base schema provides reusable column sets via PostgreSQL's `LIKE` clause. These are not annotations — they are SQL DDL that physically copies column definitions from a `base.*` table.

| Base Table | Columns Provided | When to Use |
|---|---|---|
| `base.tracking` | `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`, `is_deleted BOOLEAN DEFAULT FALSE`, `created_by INTEGER`, `updated_by INTEGER` | Every standard user table (not ENUM, not EVENT, not pure junction tables) |
| `base.address` | `address_line_1`, `address_line_2`, `town_city`, `county`, `postcode`, `country_code` | Any entity that has a physical address |
| `base.gps` | `latitude DOUBLE PRECISION`, `longitude DOUBLE PRECISION`, `altitude DOUBLE PRECISION` | Any entity with GPS/geolocation data |
| `base.event` | Base columns for event/audit log entries | Custom event tables (usually EVENT tables extend this) |

### LIKE syntax

```sql
-- Always after PK, before other columns
CREATE TABLE orders (
    order_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    LIKE base.tracking INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    organisation_id INTEGER NOT NULL REFERENCES organisations(organisation_id),
    -- ... remaining columns
);
```

Multiple LIKE clauses are allowed:

```sql
CREATE TABLE venues (
    venue_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    LIKE base.tracking INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    LIKE base.address INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    LIKE base.gps INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    organisation_id INTEGER NOT NULL REFERENCES organisations(organisation_id),
    venue_name VARCHAR(200) NOT NULL
);
```

---

## Special Column Type Handling

WRM detects certain PostgreSQL column types and adjusts generated code automatically — **no `COMMENT ON COLUMN` annotation is required**.

### JSONB / JSON columns

Columns with data type `jsonb` or `json` are handled transparently:

- **DapperWriter:** INSERT, UPDATE, and UPSERT SQL include an explicit `::jsonb` cast so Dapper can write the column correctly (e.g. `@config::jsonb`).
- **ModelWriter:** The DbModel property receives `[Write(false)]` (Dapper.Contrib attribute), which tells Dapper.Contrib to skip this column in its auto-generated SQL. WRM's own `DapperWriter`-generated SQL handles the column directly with the `::jsonb` cast.

No `COMMENT ON COLUMN` is needed. Simply declare the column as `JSONB`:

```sql
CREATE TABLE integration_connections (
    integration_connection_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    LIKE base.tracking INCLUDING DEFAULTS INCLUDING CONSTRAINTS,
    name             TEXT  NOT NULL,
    connection_config JSONB,          -- WRM handles ::jsonb cast automatically
    is_active         BOOLEAN NOT NULL DEFAULT TRUE
);
```

> **HIDE annotation + JSONB:** If the JSONB column stores sensitive data (credentials, configuration) that should not appear in API responses, combine with the `HIDE` annotation:
> ```sql
> COMMENT ON COLUMN integration_connections.connection_config IS 'HIDE';
> ```
