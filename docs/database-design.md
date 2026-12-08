# Database Design · Restaurant Management Software

## Reference relational model


```mermaid
erDiagram
    RESTAURANT_ORDER ||--o{ ORDER_ITEM : relates_to
    RESTAURANT_ORDER ||--o{ KITCHEN_TICKET : relates_to
    RESTAURANT_ORDER ||--o{ TENDER_SPLIT : relates_to
    RESTAURANT_ORDER {
        uuid id PK
        string venue_id
        string table_id
        int order_version
        string status
    }
    ORDER_ITEM {
        uuid id PK
        string order_id
        string menu_item_id
        int quantity
        string modifiers
    }
    KITCHEN_TICKET {
        uuid id PK
        string order_id
        string station_id
        string send_key
        string ticket_revision
    }
    TENDER_SPLIT {
        uuid id PK
        string order_id
        string payment_key
        int amount_paisa
        string tender_kind
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `restaurant_order` | `id` | venue_id, table_id, order_version, status |
| `order_item` | `id` | order_id, menu_item_id, quantity, modifiers |
| `kitchen_ticket` | `id` | order_id, station_id, send_key, ticket_revision |
| `tender_split` | `id` | order_id, payment_key, amount_paisa, tender_kind |

**Constraints and indexes:** unique station/send key; ticket revision increases; payment sum cannot exceed remaining balance. New tickets bind to unsent lines under one order lock. A delivery worker can retry independently while kitchen deduplicates by ticket and revision. Voided work remains in history. Payments charge the unsettled balance only.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
