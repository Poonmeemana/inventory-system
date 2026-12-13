# Deployment

The [live demo](https://inventory-system-t93q.vercel.app) runs on free plans: the frontend on **Vercel**, the API on **Render** (Docker) and the data in **Azure SQL Database**. n8n and the MCP server are not deployed.

1. **Create the database** in the Azure portal. With the free offer, choose to pause the database when the monthly limit is reached, so it can't create charges.
2. **Create the tables.** Put the Azure admin login in `.env`, with `DB_SERVER=<name>.database.windows.net` and `DB_TRUST_SERVER_CERTIFICATE=no`, and run `python database/init_db.py` from your machine. On Azure the script connects to that database directly and only runs the scripts; `--reset` isn't supported there.
3. **Create the API's own database user.** Run `database/app_user.sql` in the portal's Query editor, after replacing the password. This user can read, run the stored procedures, and add categories and suppliers, but can't change stock directly or drop tables.
4. **Create the API service** on Render from `render.yaml`. It builds the `Dockerfile`, which installs ODBC Driver 18. Set these environment variables in Render:

| Variable | Value |
|---|---|
| `DB_SERVER`, `DB_NAME` | Your Azure SQL server and database |
| `DB_USER`, `DB_PASSWORD` | `inventory_app` and its password, not the admin login |
| `ALLOWED_ORIGINS` | The deployed frontend URL(s), comma-separated, for CORS |

5. **Deploy the frontend** on Vercel with `web` as the root directory, and set `NEXT_PUBLIC_API_URL` to the Render API URL and `NEXT_PUBLIC_SITE_URL` to the frontend's own URL.

**Slow first visit.** On the free plans both the API and the database sleep when idle. The API waits up to a minute for the database to wake up, then returns 503. The web app keeps retrying reads for about two minutes and shows a "waking up" message. Requests that change data are never retried, so stock can't be issued twice.
