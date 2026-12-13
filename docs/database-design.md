# Database design

Detailed reference for the SQL Server database. For the overview, entity-relationship diagram and design decisions, see the [README](../README.md#database-design).

The database is built from three scripts in `database/`, which `init_db.py` runs in order:

| Script | Contents |
|---|---|
| `schema.sql` | Tables, constraints and indexes. Safe to re-run: each object is created only if missing. |
| `procedures.sql` | Stored procedures (`CREATE OR ALTER`) |
| `seed.sql` | Sample data, inserted only when the `products` table is empty |

## Contents

- [Which procedures use which tables](#which-procedures-use-which-tables)
- [Tables](#tables)
- [Indexes](#indexes)
- [Stored procedures](#stored-procedures)
- [Product lifecycle](#product-lifecycle)
- [Inside sp_IssueStock](#inside-sp_issuestock)
- [How the top-issued report is built](#how-the-top-issued-report-is-built)
- [Custom error codes](#custom-error-codes)
- [Transactions and concurrency](#transactions-and-concurrency)
- [Sample data](#sample-data)

## Which procedures use which tables

Solid arrows write data; dotted arrows only read.

```mermaid
flowchart LR
    subgraph Writes
        CP[sp_CreateProduct]
        UP[sp_UpdateProduct]
        DP[sp_DeactivateProduct]
        RS[sp_ReceiveStock]
        IS[sp_IssueStock]
    end
    subgraph Tables
        P[(products)]
        M[(stock_movements)]
        C[(categories)]
        S[(suppliers)]
    end
    subgraph Reports
        R1[sp_GetLowStockReport]
        R2[sp_GetInventoryValueByCategory]
        R3[sp_GetTopIssuedByCategory]
    end
    CP -- "INSERT" --> P
    CP -- "INSERT RECEIVE" --> M
    UP -- "UPDATE" --> P
    UP -- "INSERT ADJUST" --> M
    DP -- "is_active = 0" --> P
    RS -- "quantity +" --> P
    RS -- "INSERT RECEIVE" --> M
    IS -- "quantity −" --> P
    IS -- "INSERT ISSUE" --> M
    P -.-> R1
    C -.-> R1
    S -.-> R1
    P -.-> R2
    C -.-> R2
    M -.-> R3
    P -.-> R3
    C -.-> R3
```

Categories and suppliers are not written by procedures: `repository.py` inserts them with a plain `INSERT ... OUTPUT INSERTED.*`, since the only rule is a unique name, which a constraint already enforces.

## Tables

### `categories`

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| `id` | `INT IDENTITY` | No | auto | Primary key |
| `name` | `NVARCHAR(100)` | No | | Unique (`UQ_categories_name`) |
| `created_at` | `DATETIME2(0)` | No | `SYSUTCDATETIME()` | UTC |

### `suppliers`

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| `id` | `INT IDENTITY` | No | auto | Primary key |
| `name` | `NVARCHAR(150)` | No | | Unique (`UQ_suppliers_name`) |
| `phone` | `NVARCHAR(30)` | Yes | | |
| `email` | `NVARCHAR(150)` | Yes | | |
| `created_at` | `DATETIME2(0)` | No | `SYSUTCDATETIME()` | UTC |

### `products`

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| `id` | `INT IDENTITY` | No | auto | Primary key |
| `sku` | `NVARCHAR(50)` | Yes | | Unique when set (filtered index `UX_products_sku`) |
| `name` | `NVARCHAR(200)` | No | | |
| `description` | `NVARCHAR(1000)` | No | `N''` | |
| `price` | `DECIMAL(12,2)` | No | | `CHECK (price >= 0)` |
| `quantity` | `INT` | No | `0` | `CHECK (quantity >= 0)`: stock can never go negative |
| `reorder_level` | `INT` | No | `5` | `CHECK (reorder_level >= 0)`; below this is "low stock" |
| `category_id` | `INT` | Yes | | FK → `categories.id` |
| `supplier_id` | `INT` | Yes | | FK → `suppliers.id` |
| `is_active` | `BIT` | No | `1` | `0` means soft-deleted (hidden) |
| `created_at` | `DATETIME2(0)` | No | `SYSUTCDATETIME()` | UTC |
| `updated_at` | `DATETIME2(0)` | No | `SYSUTCDATETIME()` | Updated by every procedure that changes the row |

### `stock_movements`

The stock ledger: one row per quantity change, recording **what** changed and **when**. It does not record **who** made the change, because the app has no user accounts.

Rows are add-only: no code path updates or deletes them. The deployed API's user (`database/app_user.sql`) has no permission to do so. Locally the app connects as `sa`, so there it is only a convention.

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| `id` | `BIGINT IDENTITY` | No | auto | Primary key; `BIGINT` because this table grows fastest |
| `product_id` | `INT` | No | | FK → `products.id` |
| `movement_type` | `VARCHAR(10)` | No | | `RECEIVE`, `ISSUE` or `ADJUST` |
| `quantity_change` | `INT` | No | | Positive = in, negative = out |
| `quantity_after` | `INT` | No | | Stock level after this movement; `CHECK (>= 0)` |
| `reason` | `NVARCHAR(200)` | Yes | | Free text, e.g. "ขายหน้าร้าน" |
| `created_at` | `DATETIME2(0)` | No | `SYSUTCDATETIME()` | UTC |

The `CK_stock_movements_type` check ties the type to the sign of the change:

| `movement_type` | Allowed `quantity_change` | Created by |
|---|---|---|
| `RECEIVE` | `> 0` | `sp_ReceiveStock`, or `sp_CreateProduct` for the starting stock |
| `ISSUE` | `< 0` | `sp_IssueStock` |
| `ADJUST` | `<> 0` | `sp_UpdateProduct` when the quantity is edited directly |

## Indexes

No query plans or timings have been measured; the "Designed for" column states the intent of each index.

| Index | Table | Columns | Designed for |
|---|---|---|---|
| `UX_products_sku` | `products` | `sku` **UNIQUE**, `WHERE sku IS NOT NULL` | Enforcing unique SKUs while allowing many products with no SKU |
| `IX_products_category` | `products` | `category_id` INCLUDE `price, quantity, is_active` | The value-by-category report, which groups products by category |
| `IX_products_supplier` | `products` | `supplier_id` | Indexing the foreign-key column (no current query filters on it) |
| `IX_stock_movements_product_created` | `stock_movements` | `product_id, created_at DESC` INCLUDE `movement_type, quantity_change, quantity_after` | One product's history, newest first |
| `IX_stock_movements_type_created` | `stock_movements` | `movement_type, created_at` INCLUDE `product_id, quantity_change` | The top-issued report's "ISSUE movements in the last N days" filter |

Primary keys are clustered indexes; the unique constraints on category and supplier names create their own indexes.

## Stored procedures

| Procedure | Parameters | What it does | Errors |
|---|---|---|---|
| `sp_CreateProduct` | `@Name, @Description, @Price, @InitialQuantity, @Sku, @ReorderLevel, @CategoryId, @SupplierId` | Inserts the product and, if the starting stock is above 0, a `RECEIVE` movement ("สต็อกเริ่มต้น"). Returns the new `id`. | Constraint errors (duplicate SKU, unknown category / supplier) |
| `sp_UpdateProduct` | `@Id` + same fields, with `@Quantity` | Locks the row, updates it, and logs an `ADJUST` movement when the quantity changed | 50001 |
| `sp_DeactivateProduct` | `@Id` | Soft delete: sets `is_active = 0` | 50001 |
| `sp_ReceiveStock` | `@ProductId, @Quantity, @Reason` | Locks the row, adds stock, logs `RECEIVE`, returns the new quantity | 50001, 50003 |
| `sp_IssueStock` | `@ProductId, @Quantity, @Reason` | Locks the row, checks there is enough stock, subtracts it, logs `ISSUE`, returns the new quantity | 50001, 50002, 50003 |
| `sp_GetLowStockReport` | — | Active products with `quantity < reorder_level`, with category and supplier (3-table `LEFT JOIN`), sorted by shortage | — |
| `sp_GetInventoryValueByCategory` | — | `COUNT`, `SUM(quantity)` and `SUM(quantity * price)` per category (`GROUP BY`); products with no category are grouped as "(ไม่ระบุหมวดหมู่)" | — |
| `sp_GetTopIssuedByCategory` | `@Days = 30, @TopN = 3` | A CTE totals issues in the period, then `ROW_NUMBER() OVER (PARTITION BY category ORDER BY units DESC)` keeps the top N per category | — |

## Product lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: sp_CreateProduct
    Active --> Active: receive / issue / edit
    Active --> Inactive: sp_DeactivateProduct
    Inactive --> [*]
    note right of Active
        Every quantity change writes
        a row to stock_movements
    end note
    note right of Inactive
        Hidden from product lists, the catalog,
        the low-stock and value reports.
        Further changes return error 50001.
        History is kept, and past issues still
        count in the top-issued report.
    end note
```

A soft-deleted product keeps its SKU, so that SKU cannot be given to a new product.

## Inside `sp_IssueStock`

```mermaid
flowchart TD
    A(["EXEC sp_IssueStock"]) --> B{"@Quantity > 0?"}
    B -- no --> E3[["THROW 50003 → HTTP 422"]]
    B -- yes --> C["BEGIN TRANSACTION"]
    C --> D["SELECT quantity WITH (UPDLOCK, ROWLOCK)"]
    D --> F{"Product exists and is active?"}
    F -- no --> E1[["ROLLBACK, THROW 50001 → HTTP 404"]]
    F -- yes --> G{"quantity ≥ @Quantity?"}
    G -- no --> E2[["ROLLBACK, THROW 50002 → HTTP 409"]]
    G -- yes --> H["UPDATE products: quantity − @Quantity"]
    H --> I["INSERT stock_movements: ISSUE, −@Quantity"]
    I --> J["COMMIT"]
    J --> K(["Return new quantity → HTTP 200"])
```

`sp_ReceiveStock` follows the same steps without the stock check.

## How the top-issued report is built

```mermaid
flowchart LR
    A[("stock_movements")] --> B["Filter: movement_type = 'ISSUE' and within @Days"]
    B --> C["CTE issued: SUM units per product, JOIN products"]
    C --> D["CTE ranked: ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY units_issued DESC)"]
    D --> E["Keep rank_in_category ≤ @TopN"]
    E --> F["LEFT JOIN categories for the name"]
```

## Custom error codes

The procedures raise these with `THROW`; the API turns them into HTTP responses.

| Code | Message | HTTP |
|---|---|---|
| 50001 | ไม่พบสินค้า (product not found or already deleted) | 404 |
| 50002 | สต็อกไม่เพียงพอ (not enough stock) | 409 |
| 50003 | จำนวนต้องมากกว่า 0 (quantity must be greater than 0) | 422 |

## Transactions and concurrency

The three procedures that change an existing product's stock (`sp_UpdateProduct`, `sp_ReceiveStock`, `sp_IssueStock`) follow this pattern:

```sql
SET NOCOUNT ON;
BEGIN TRY
    BEGIN TRANSACTION;

    SELECT @Current = quantity
    FROM dbo.products WITH (UPDLOCK, ROWLOCK)   -- lock this product's row
    WHERE id = @ProductId AND is_active = 1;

    -- validate, UPDATE products, INSERT INTO stock_movements

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;   -- pass the error on to the API
END CATCH
```

- **No lost updates:** `UPDLOCK` makes a second request for the same product wait until the first one commits, so two requests can't both issue the last item.
- **All or nothing:** the stock change and its ledger row are saved together or not at all.

The other write procedures differ:

| Procedure | Transaction | Row lock | Why |
|---|---|---|---|
| `sp_CreateProduct` | Yes, with `TRY/CATCH` | No | The row is new, so nothing else can be changing it; the transaction keeps the product and its starting-stock movement together |
| `sp_DeactivateProduct` | No | No | A single `UPDATE` statement is atomic on its own; `@@ROWCOUNT = 0` means the product wasn't found |

The SQLAlchemy engine runs in `AUTOCOMMIT` mode, so Python never wraps a second transaction around a procedure.

How issuing stock works from start to finish:

```mermaid
sequenceDiagram
    participant UI as Next.js
    participant API as FastAPI
    participant DB as SQL Server
    UI->>API: POST /products/1/issue {quantity: 3}
    API->>DB: EXEC sp_IssueStock @ProductId=1, @Quantity=3
    DB->>DB: BEGIN TRAN, lock row (UPDLOCK)
    alt enough stock
        DB->>DB: UPDATE products, INSERT stock_movements (ISSUE, -3)
        DB->>DB: COMMIT
        DB-->>API: SELECT new quantity
        API-->>UI: 200 {quantity}
    else not enough stock
        DB->>DB: ROLLBACK, THROW 50002
        DB-->>API: error 50002
        API-->>UI: 409 "สต็อกไม่เพียงพอ"
    end
```

## Sample data

`seed.sql` inserts:

- 3 categories: อุปกรณ์อิเล็กทรอนิกส์, อุปกรณ์เสริม, เครื่องใช้สำนักงาน
- 2 suppliers
- 7 products with SKUs `ELEC-001`–`002`, `ACC-001`–`002`, `OFF-001`–`003`
- 9 sales (`ISSUE`) and 1 restock (`RECEIVE`), so every report has data straight after setup

Products and movements are created through the stored procedures, so the sample ledger is consistent with real use.
