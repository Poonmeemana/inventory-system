# API reference

Interactive documentation (Swagger UI) is at `/docs` on the running API.

| Method | Endpoint | Description | Success | Errors |
|---|---|---|---|---|
| GET | `/products` | List active products | 200 | |
| GET | `/products/{id}` | Get one product | 200 | 404 |
| POST | `/products` | Create a product (`quantity` is the starting stock) | 201 | 409, 422 |
| PUT | `/products/{id}` | Update a product (a quantity change is recorded as `ADJUST`) | 200 | 404, 409, 422 |
| DELETE | `/products/{id}` | Hide a product (soft delete) | 204 | 404 |
| POST | `/products/{id}/receive` | Receive stock: `{ quantity, reason? }` | 200 | 404, 422 |
| POST | `/products/{id}/issue` | Issue stock: `{ quantity, reason? }` | 200 | 404, 409, 422 |
| GET | `/products/{id}/movements` | Stock ledger, newest first (max 200) | 200 | 404 |
| GET | `/categories` | List categories | 200 | |
| POST | `/categories` | Create a category: `{ name }` | 201 | 409, 422 |
| GET | `/suppliers` | List suppliers | 200 | |
| POST | `/suppliers` | Create a supplier: `{ name, phone?, email? }` | 201 | 409, 422 |
| GET | `/reports/low-stock` | Products below their reorder level | 200 | |
| GET | `/reports/value-by-category` | Inventory value per category | 200 | |
| GET | `/reports/top-issued?days=30&top=3` | Most-issued products per category (`days` 1–3650, `top` 1–20) | 200 | 422 |

- **404:** product not found or already deleted. **409:** duplicate data or not enough stock. **422:** invalid input.
- Errors return `{ "detail": "..." }`. For 422 validation errors from FastAPI, `detail` is a list of field errors.
- Timestamps are stored and returned in UTC without a timezone suffix (e.g. `2026-12-05T17:01:44`). The frontend reads them as UTC and shows them in Asia/Bangkok time.

Example: issuing more than is in stock returns 409 and changes nothing.

```bash
curl -i -X POST http://localhost:8000/products/1/issue \
  -H "Content-Type: application/json" \
  -d '{"quantity": 9999, "reason": "test"}'
```

```http
HTTP/1.1 409 Conflict
content-type: application/json

{"detail":"สต็อกไม่เพียงพอ"}
```

## Database errors

Database errors map to HTTP status codes:

| SQL error | HTTP | Meaning |
|---|---|---|
| 50001 | 404 | Product not found |
| 50002 | 409 | Not enough stock |
| 50003 | 422 | Quantity must be greater than 0 |
| Constraint violation | 409 | Duplicate SKU, duplicate category / supplier name, or a category / supplier that doesn't exist |
