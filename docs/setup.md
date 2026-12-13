# Setup

## Prerequisites

- **Python 3.12 or 3.13.** Avoid 3.14 for now: `pyodbc` may not have a prebuilt package for it yet, and `pip install` then fails trying to compile it.
- **Node.js 20.9+** (required by Next.js 16)
- **Docker** to run SQL Server (or an existing SQL Server with a SQL login). With Docker Compose you only need Docker and Node.js.
- [**ODBC Driver 18 for SQL Server**](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server)

## Quick start: Docker Compose

Runs SQL Server, creates the database, and starts the API and n8n with one command. You only need Docker for this part, and Node.js for the frontend.

1. Copy `.env.example` to `.env` and set `DB_PASSWORD` (at least 8 characters, using three of: uppercase, lowercase, digits, symbols). Compose uses it as the SQL Server password.
2. Start everything:

   ```bash
   docker compose up -d --build
   ```

   | Service | What it does |
   |---|---|
   | `db` | SQL Server 2022. Data is kept in the `inventory-sql-data` volume. A healthcheck runs `SELECT 1` until it is ready. |
   | `init` | Waits for `db` to be healthy, runs `database/init_db.py` (tables, procedures, sample data), then exits. Safe to re-run. |
   | `api` | Starts only after `init` succeeds. FastAPI on http://localhost:8000 (Swagger UI at `/docs`). |
   | `n8n` | Workflow automation on http://localhost:5678, for the [low-stock alerts](low-stock-alerts.md). Workflows are kept in the `n8n-data` volume. The `api` service reaches it at `http://n8n:5678`. |

   Inside Compose the services reach the database at `db:1433`; from your machine it is `localhost:14333`. To connect from your machine (tests, the MCP server, or `uvicorn` outside Docker), set `DB_PORT=14333` in `.env`. Compose ignores `DB_PORT` and `DB_SERVER` from `.env` for its own services.

3. Run the frontend (step 5 below), then open http://localhost:3000.

```bash
docker compose ps        # status of each service
docker compose logs api  # API log
docker compose down      # stop and remove the containers (the data volume is kept)
```

To run the API outside Docker instead (for `--reload` while coding), follow the manual steps below.

## 1. Start SQL Server in Docker

```bash
docker run -d --name inventory-sql \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=YourStrong_Passw0rd" \
  -p 1433:1433 \
  -v inventory-sql-data:/var/opt/mssql \
  mcr.microsoft.com/mssql/server:2022-latest
```

PowerShell (one line):

```powershell
docker run -d --name inventory-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong_Passw0rd" -p 1433:1433 -v inventory-sql-data:/var/opt/mssql mcr.microsoft.com/mssql/server:2022-latest
```

- **Password rule:** at least 8 characters, using at least three of: uppercase letters, lowercase letters, digits, symbols. If it's too weak, the container stops right after starting (see `docker logs inventory-sql`).
- **Data is kept** in the named volume `inventory-sql-data`, even if the container is removed.
- Later, start it again with `docker start inventory-sql`.

## 2. Configure the backend

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Copy `.env.example` to `.env`. Use the same password as `MSSQL_SA_PASSWORD`:

```env
DB_SERVER=localhost
DB_PORT=1433
DB_NAME=InventoryDB
DB_USER=sa
DB_PASSWORD=YourStrong_Passw0rd
DB_DRIVER=ODBC Driver 18 for SQL Server
DB_TRUST_SERVER_CERTIFICATE=yes
```

## 3. Create the database

```bash
python database/init_db.py           # create or update (safe to re-run)
python database/init_db.py --reset   # drop the database and rebuild it from scratch
```

This creates the tables, stored procedures and sample data (Thai products, categories and suppliers).

## 4. Run the API

```bash
uvicorn main:app --reload
```

- API: http://localhost:8000
- Swagger UI: http://localhost:8000/docs

## 5. Run the frontend

```bash
cd web
npm install
npm run dev
```

Open http://localhost:3000.

Optional `web/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000    # default
NEXT_PUBLIC_SITE_URL=http://localhost:3000   # used for canonical / Open Graph URLs
```

## Frontend scripts

Run these from `web/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npx tsc --noEmit` | Type-check |

## Troubleshooting

| Problem | Fix |
|---|---|
| `pip install` fails while building `pyodbc` | Use Python 3.12 or 3.13 for the virtual environment |
| `Data source name not found and no default driver specified` | Install ODBC Driver 18, or set `DB_DRIVER` in `.env` to the exact name of the driver you have |
| `Login failed for user 'sa'` or connection timeout | Check the container is running (`docker ps`), port 1433 is free, and `DB_PASSWORD` matches `MSSQL_SA_PASSWORD` |
| `docker compose up` says port 14333 or 8000 is already allocated | Another container or program uses that port. Find it with `docker ps` and stop it (for example an older SQL Server container), or stop `uvicorn` running outside Docker |
| `init` exits with a code other than 0 | Read its output with `docker compose logs init`; usually the password in `.env` is too weak or wrong |
| Tests are skipped | SQL Server isn't reachable from your machine. Start it and check `DB_PORT` in `.env` (`14333` with Docker Compose) |
| SQL Server container stops right after `docker run` | The password is too weak; check `docker logs inventory-sql` and use a stronger one |
| API returns 503 after a minute and its log says `Cannot open database "InventoryDB"` | Run `python database/init_db.py` |
| The frontend shows "ไม่สามารถโหลดข้อมูลสินค้าได้" | Make sure the API is running on port 8000 (or set `NEXT_PUBLIC_API_URL`), and open the frontend at `http://localhost:3000`, which is an allowed CORS origin in `main.py` |
| Times from the API look 7 hours off | This is expected: the API returns UTC. The frontend converts to Bangkok time. |

## Project structure

```
.
├── main.py                 # FastAPI app and routes
├── models.py               # Pydantic request/response models
├── repository.py           # SQL / stored procedure calls
├── database.py             # SQLAlchemy engine (reads .env)
├── db_wait.py              # waits for a sleeping database when connecting
├── alerts.py               # instant low-stock alert to a webhook (n8n)
├── requirements.txt
├── requirements-mcp.txt    # + MCP SDK, for mcp_server/
├── requirements-dev.txt    # + pytest
├── pytest.ini              # test settings
├── .env.example
├── .mcp.json               # registers mcp_server with Claude Code
├── Dockerfile              # API image with ODBC Driver 18 (for Compose and Render)
├── docker-compose.yml      # local stack: SQL Server + database setup + API + n8n
├── n8n/
│   ├── instant-low-stock-alert.json  # n8n workflow: webhook from the API → Discord
│   └── low-stock-alert.json          # n8n workflow: daily low-stock alert to Discord
├── render.yaml             # Render web service definition
├── mcp_server/             # MCP server for AI assistants (see docs/mcp-server.md)
├── tests/                  # pytest: concurrency, MCP, alert and database wait tests
├── database/
│   ├── init_db.py          # creates the DB and runs the scripts below
│   ├── schema.sql          # tables, constraints, indexes
│   ├── procedures.sql      # stored procedures
│   ├── mcp.sql             # MCP plans + audit log tables
│   ├── seed.sql            # sample data
│   └── app_user.sql        # limited user for the deployed API (run by hand)
├── docs/
│   ├── *.md                # features, setup, API, database, MCP, alerts, deployment
│   └── screenshots/
└── web/                    # Next.js frontend
    ├── app/                # routes: / , /reports , /catalog
    ├── components/
    │   ├── products/       # table, dialogs, history sheet
    │   ├── reports/        # report sections
    │   ├── catalog/        # public catalog cards and filter
    │   ├── layout/         # shared header / nav
    │   ├── form/           # shared form pieces
    │   └── ui/             # shadcn/ui components
    ├── hooks/              # TanStack Query hooks + query keys
    ├── lib/                # API client, Zod schemas, formatters
    └── stores/             # Zustand UI store
```
