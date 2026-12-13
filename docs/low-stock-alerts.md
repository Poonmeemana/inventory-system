# Low-stock alerts (n8n)

Two [n8n](https://n8n.io) workflows post low-stock alerts to a Discord channel:

| Workflow | Starts when | Sends |
|---|---|---|
| **Instant low-stock alert** | the API calls it, the moment an issue takes a product below its reorder level | one message for that product, within seconds |
| **Low-stock alert** (daily) | every day at 9:00 | one message listing every low product; nothing when none is low |

## Instant alert (event-driven)

```
POST /products/{id}/issue ─▶ stock crosses below reorder level? ─▶ POST http://n8n:5678/webhook/stock-low ─▶ Send to Discord
        (FastAPI)                   (alerts.py)                         (n8n Webhook node)
```

- After an issue succeeds, the API checks whether the product went from **not low to low** (`before >= reorder_level > after`). Only that crossing sends an alert, so issuing more of an already-low product doesn't repeat it.
- The call runs as a FastAPI **background task**, after the response is sent: the alert never slows down the issue, and a failed call is only logged.
- The API posts `{"event": "stock.low", "id", "sku", "name", "quantity", "reorder_level", "shortage"}` to `STOCK_ALERT_WEBHOOK_URL` (set for the `api` service in `docker-compose.yml`). Without that variable, no alert is sent.
- Only issues through the REST API trigger it; stock changes made through the MCP server or by editing the quantity don't (the daily alert still covers them).

## Daily alert (scheduled)

```
Every day at 9:00 ─┐
                   ├─▶ GET http://api:8000/reports/low-stock ─▶ Build one message ─▶ POST to Discord webhook
Run by hand ───────┘
```

- **Get low-stock products:** calls the API by its Compose service name, `api`. n8n turns the returned list into one item per product.
- **Build one message:** a Code node (run once for all items) joins the products into one text, so Discord gets one message instead of one per product. With no low products there are no items, so the next nodes don't run.
- **Send to Discord:** posts `{"content": "<message>"}` to a Discord webhook.

To set it up:

1. `docker compose up -d`, open http://localhost:5678 and create the local owner account.
2. Create a Discord webhook: channel settings → Integrations → Webhooks → New Webhook → Copy Webhook URL.
3. In n8n, import [`n8n/instant-low-stock-alert.json`](../n8n/instant-low-stock-alert.json) and [`n8n/low-stock-alert.json`](../n8n/low-stock-alert.json) (Workflows → Import from file).
4. In each, open **Send to Discord** and replace the placeholder URL with your webhook URL. Treat it like a password: don't commit it.
5. **Publish** both. The instant alert's webhook (`/webhook/stock-low`) only answers once it is published. Test the daily one with **Execute workflow**, and the instant one by issuing stock until a product drops below its reorder level.

The schedule uses Bangkok time (`GENERIC_TIMEZONE` in `docker-compose.yml`). It runs only while the Compose stack is up; a real deployment would run n8n on an always-on server.
