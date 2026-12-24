# WormScript AI Skills

Expert AI skills for [WormScript (WRM)](https://www.nuget.org/packages/Wrm) — the .NET code scaffolding tool that generates complete APIs, Dapper repositories, and React components from your PostgreSQL schema.

These skills give AI assistants deep knowledge of WRM conventions, annotations, features, and patterns so they can help you design schemas and build projects correctly, first time.

**WRM Version:** 3.11.1  
**Supports:** Claude Code, Cursor, GitHub Copilot, Windsurf, and any tool that accepts a custom system prompt.

---

## Skills included

### `wrm-tool`
WRM project and build assistant. Use when you want to:
- Create a new WRM project and initialise it with `wrm init`
- Write or edit a `.wrm` build script
- Choose WRM features, configure ports, set up Docker
- Generate models, APIs, and web components with `wrm build`
- Run and deploy the result: locally, in Docker, on Azure or on AWS

> SQL schema design is **not** this skill's responsibility — use `wrm-data-builder` for that.

### `wrm-data-builder`
PostgreSQL schema designer for WRM. Use when you want to:
- Design a database schema that's compatible with WRM annotations
- Convert an existing schema to WRM conventions
- Add new tables to an existing WRM project
- Understand which WRM features fit your data requirements
- Get annotated SQL with correct `COMMENT ON` statements, `LIKE base.*` clauses, and a ready-to-paste `.wrm` snippet

> The two skills work together: `wrm-data-builder` designs the SQL → `wrm-tool` wraps it in a `.wrm` build script and runs the build.

---

## Quick install

### Install all skills for Claude Code

**macOS / Linux:**
```bash
git clone https://github.com/Alearian/WrmScript-Skills.git
cd WrmScript-Skills
bash install.sh
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/Alearian/WrmScript-Skills.git
cd WrmScript-Skills
.\install.ps1
```

Restart Claude Code. Skills load automatically.

---

### Install for other tools

`wrm-data-builder` has adapters for Cursor, GitHub Copilot and Windsurf. `wrm-tool` is a Claude Code skill only.

Run the installer from your project directory, or name that directory with `--project-dir <path>` (`-ProjectDir <path>` in PowerShell):

| Tool | macOS/Linux | Windows |
|---|---|---|
| Cursor | `bash install.sh --tool cursor` | `.\install.ps1 -Tool cursor` |
| GitHub Copilot | `bash install.sh --tool copilot` | `.\install.ps1 -Tool copilot` |
| Windsurf | `bash install.sh --tool windsurf` | `.\install.ps1 -Tool windsurf` |
| All tools | `bash install.sh --tool all` | `.\install.ps1 -Tool all` |

### Install a specific skill only

```bash
bash install.sh --skill wrm-data-builder               # macOS/Linux
.\install.ps1 -Skill wrm-data-builder                  # Windows

bash install.sh --skill wrm-data-builder --tool cursor # wrm-data-builder for Cursor only
.\install.ps1 -Skill wrm-data-builder -Tool cursor
```

### Any other tool (Zed, Aider, Continue, custom system prompt)

Copy the contents of `wrm-data-builder/adapters/generic.md` into your tool's system prompt or custom instructions field.

---

## Using the skills

### Claude Code

Trigger by name or naturally:

```
/wrm-data-builder
```
> *"Design a schema for a property management system"*
> *"I need tables for a helpdesk app — users can raise tickets, agents respond"*
> *"Add a subscription tier system to my WRM project"*

```
/wrm-tool
```
> *"Create a new WRM project called BookingApp with AUTH and FILEHANDLING"*
> *"Update my .wrm script to add GraphQL support"*
> *"Why isn't my wrm build finding my models?"*
> *"Deploy my project to Azure Container Apps"*

### Other tools

Once the adapter is installed, ask naturally — the AI will apply WRM rules automatically when it detects SQL, `.wrm` scripts, or WRM-related questions.

---

## Repo structure

```
README.md                           This file
install.sh                          macOS/Linux installer
install.ps1                         Windows installer

wrm-tool/
  SKILL.md                          Claude Code skill
  COMMAND_REFERENCE.md              .wrm script syntax
  FEATURES.md                       Feature system details
  SQL_CONVENTIONS.md                Redirect → see wrm-data-builder
  EXAMPLES.md                       Real project examples
  README.md                         Skill readme

wrm-data-builder/
  SKILL.md                          Claude Code skill
  WRM_ANNOTATIONS.md                COMMENT ON keyword reference
  WRM_CONFLICTS.md                  Reserved column names per feature
  FEATURE_ASSESSMENT.md             Feature detection heuristics
  SQL_PATTERNS.md                   Copy-paste SQL templates
  README.md                         Skill readme
  adapters/
    generic.md                      Any tool — paste as system prompt
    cursor.mdc                      Cursor rules (.cursor/rules/)
    copilot-instructions.md         GitHub Copilot (.github/)
    windsurf.rules                  Windsurf (.windsurfrules)
```

---

## Requirements

- [WormScript (WRM)](https://www.nuget.org/packages/Wrm) — `dotnet tool install --global Wrm`
- PostgreSQL 13+
- .NET 11 SDK (for the tool and for generated projects)

---

## Issues and contributions

- Skill issues / feature requests: [github.com/Alearian/WrmScript-Skills/issues](https://github.com/Alearian/WrmScript-Skills/issues)
- WRM tool: [wrm.furnissdesign.co.uk](https://wrm.furnissdesign.co.uk) and [NuGet](https://www.nuget.org/packages/Wrm). Report tool problems on the skills issue page above.

---

*WormScript and these skills are developed by [Furniss Software](https://github.com/Alearian).*
