# Product Inventory System

A full-stack stock management app that never sells more than it has, keeps a history of every stock change, and lets an AI assistant help safely.

**[Try the live demo](https://inventory-system-t93q.vercel.app)**: no sign-in needed, and the data is fake, so feel free to change it. It runs on free hosting that sleeps when idle, so the first visit can take a minute or two. The interface is in Thai.

![Products dashboard](docs/screenshots/products-dashboard.png)

[More screenshots and the full feature list](docs/features.md)

## Highlights

- **No overselling.** Stock changes run in SQL Server stored procedures that lock the product row. In an automated test, 50 simultaneous withdrawals against 10 units gave exactly 10 successes and 40 refusals.
- **AI access with human confirmation.** An MCP server lets Claude read stock and propose changes through a plan → confirm → commit flow, with viewer / clerk / manager roles and an audit log.
- **Low-stock alerts.** n8n posts to Discord as soon as an issue takes a product below its reorder level, and sends a summary every day at 9:00.
- **Limited database access.** The deployed API uses a database user that can read and run the stored procedures, but can't change stock directly or drop tables.

The MCP server and the n8n alerts run locally; they are not part of the live demo.

## What the MCP server can do

[MCP](https://modelcontextprotocol.io) is a standard way to give AI assistants tools. This server lets Claude work with the inventory in plain language:

| You ask | What Claude does | Minimum role |
|---|---|---|
| "How many staplers do we have?" | Searches products and reads the current stock | viewer |
| "Why did the stock drop?" | Reads the product's stock history, with times and reasons | viewer |
| "What should we reorder?" | Runs the low-stock report. Value by category and top issued are available too | viewer |
| "Issue 2 staplers for the meeting room" | Proposes the change, shows stock before → after, and applies it after you say yes | clerk |
| "Who changed stock through Claude today?" | Reads the audit log of every tool call | manager |

A proposed change works once and expires after 10 minutes. It is refused if the stock has changed since you saw it. Claude can't add, edit or delete products; that stays in the web app.

See [docs/mcp-server.md](docs/mcp-server.md) for all 12 tools and how to connect Claude Code.

## Architecture

```mermaid
flowchart LR
    browser["Browser"] --> web["Next.js<br/>(Vercel)"]
    browser --> api["FastAPI<br/>(Render)"]
    web -- "catalog page" --> api
    api --> db[("SQL Server<br/>(Azure SQL)")]
    claude["Claude"] -- "stdio" --> mcp["MCP server<br/>(local)"]
    mcp --> localdb[("SQL Server<br/>(Docker)")]
```

The web app and the MCP server call the same stored procedures, so the same stock rules apply to both. The names in brackets show where each part runs. With Docker Compose, the API also runs locally, next to SQL Server and n8n.

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Data, tables and forms | TanStack Query, TanStack Table, react-hook-form, Zod, Zustand |
| API | Python, FastAPI, Pydantic, SQLAlchemy (raw SQL), pyodbc |
| Database | Microsoft SQL Server, T-SQL stored procedures |
| AI and automation | MCP Python SDK, n8n |
| Tests and deployment | pytest, Docker Compose, Vercel, Render, Azure SQL |

## Database design

Four core tables hold the inventory. Two more support the MCP server: `mcp_plans` and `mcp_audit_log`.

```mermaid
erDiagram
    categories |o--o{ products : "groups"
    suppliers  |o--o{ products : "supplies"
    products   ||--o{ stock_movements : "has history"
    products   ||--o{ mcp_plans : "has proposed changes"

    categories {
        INT id PK
        NVARCHAR name UK
    }
    suppliers {
        INT id PK
        NVARCHAR name UK
    }
    products {
        INT id PK
        NVARCHAR sku UK "unique when not NULL"
        NVARCHAR name
        DECIMAL price
        INT quantity
        INT reorder_level
        INT category_id FK "nullable"
        INT supplier_id FK "nullable"
        BIT is_active
    }
    stock_movements {
        BIGINT id PK
        INT product_id FK
        VARCHAR movement_type
        INT quantity_change
        INT quantity_after
        NVARCHAR reason
    }
    mcp_plans {
        UNIQUEIDENTIFIER id PK
        INT product_id FK
        VARCHAR action
        INT quantity
        INT quantity_before
        VARCHAR status
    }
    mcp_audit_log {
        BIGINT id PK
        NVARCHAR actor
        VARCHAR role
        VARCHAR tool
        VARCHAR outcome
    }
```

The diagram shows the main columns. See [docs/database-design.md](docs/database-design.md) for the details of the core tables, indexes and procedures.

### Design decisions

| Decision | Reason |
|---|---|
| Business rules in stored procedures | The stock check, lock and history entry happen in one transaction, for every client |
| Row lock (`UPDLOCK`) before reading stock | A second request waits, then sees the real quantity |
| `CHECK` constraints as well as procedure checks | Stock can't go negative even if something writes to the table directly |
| `quantity` on the product **and** `quantity_after` in the history | Reading current stock is fast, and the history still shows every level |
| Soft delete (`is_active`) | A deleted product keeps its stock history |
| `DECIMAL` for money, `NVARCHAR` for text, UTC for times | No rounding errors, correct Thai text, one timezone in storage |

## Run it locally

You need Docker and Node.js 20.9+.

```bash
git clone https://github.com/Poonmeemana/inventory-system.git
cd inventory-system
cp .env.example .env
```

Set `DB_PASSWORD` in `.env`: at least 8 characters, using three of uppercase, lowercase, digits and symbols. Then start SQL Server, the database setup, the API and n8n:

```bash
docker compose up -d --build
```

Start the frontend:

```bash
cd web
npm install
npm run dev
```

Open http://localhost:3000. The API documentation is at http://localhost:8000/docs.

To run the API without Docker, or if something fails, see [docs/setup.md](docs/setup.md).

## Tests

40 automated tests cover the parts where a mistake would damage stock data:

| Area | Tests |
|---|---:|
| 50 simultaneous withdrawals on 10 units | 1 |
| MCP server: roles, plan / commit rules, audit log | 23 |
| Low-stock alerts | 8 |
| Waiting for a sleeping database, without repeating a stock change | 8 |

With the Python virtual environment from [docs/setup.md](docs/setup.md) active:

```bash
pip install -r requirements-mcp.txt -r requirements-dev.txt
pytest -v
```

Four of them need SQL Server and are skipped when it isn't reachable. With Docker Compose, set `DB_PORT=14333` in `.env` to run them.

## Known limitations

- **No login.** Anyone with the link can change the demo data, and the stock history doesn't record who made a change. The MCP role comes from a setting, not a verified identity.
- **Editing a product can overwrite a newer quantity.** The edit form also sends the quantity, so it can undo a stock change made while the form was open. Receiving and issuing at the same time is safe, because each request locks the product row.
- **Other users' screens don't update by themselves.** The database changes immediately, but an open page shows the old quantity until it is refreshed. Issuing still checks the real stock.
- **Confirmation depends on the AI assistant.** The MCP server requires a plan before every change and tells the assistant to ask, but it can't verify that a person said yes.
- **An instant alert can be missed.** It isn't retried if n8n is down; the daily summary still lists the product while it stays low.
- **Test coverage is partial.** The API routes and the frontend have no automated tests.

## More documentation

| Document | Covers |
|---|---|
| [Features](docs/features.md) | Every feature, SEO and all screenshots |
| [Setup](docs/setup.md) | Docker details, manual setup, project structure, troubleshooting |
| [API reference](docs/api.md) | Endpoints, status codes and error format |
| [Database design](docs/database-design.md) | Core tables, indexes, procedures, locking |
| [MCP server](docs/mcp-server.md) | Tools, roles, plan / commit, audit log |
| [Low-stock alerts](docs/low-stock-alerts.md) | How the n8n workflows work and how to set them up |
| [Deployment](docs/deployment.md) | Vercel, Render and Azure SQL |
