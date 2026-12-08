# System Architecture · Restaurant Management Software

## Component boundary


```mermaid
flowchart LR
    A["Order workspace"] --> B["Ticket and bill service"]
    B --> C["Orders and kitchen tickets"]
    B --> D["Kitchen event delivery"]
```

| Component | Ownership |
| --- | --- |
| Order workspace | Collects role-scoped inputs and presents the result. |
| Ticket and bill service | Authorizes the operation, validates state and coordinates the write. |
| Orders and kitchen tickets | Owns transactions and canonical records for this case study. |
| Kitchen event delivery | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** Relational order store, outbox delivery and a simple polling kitchen display before realtime upgrades.

**Write path:** Commit order and station-specific ticket with an outbox event. Repeated sends return the original ticket. Kitchen accepts progressive states and tracks a revision or explicit void once work has started. Reconcile split tender against the bill total.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
