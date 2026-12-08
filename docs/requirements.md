# Requirements · Restaurant Management Software

## Functional requirements

| ID | Module | Primary role | Preconditions | Behaviour and acceptance |
| --- | --- | --- | --- | --- |
| RESTAURANT-POS-01 | Menus and modifiers | Server | Scope and state must be valid | Configure the scoped record; unauthorized or invalid transitions return an actionable error. |
| RESTAURANT-POS-02 | Tables | Kitchen | Scope and state must be valid | Operate the scoped record; unauthorized or invalid transitions return an actionable error. |
| RESTAURANT-POS-03 | Tickets and kitchen display | Cashier | Scope and state must be valid | Review the scoped record; unauthorized or invalid transitions return an actionable error. |
| RESTAURANT-POS-04 | Split settlement | Cashier | Scope and state must be valid | Control the scoped record; unauthorized or invalid transitions return an actionable error. |
| RESTAURANT-POS-05 | Stock ingredients and reports | Cashier | Scope and state must be valid | Reconcile the scoped record; unauthorized or invalid transitions return an actionable error. |

Primary operation requires a scoped actor, valid fields (`order`, `station`, `client_key`) and a valid state. The service shall reject an invalid payload, a stale version or missing permissions without committing business effects. Repeat the command with its original request key to retrieve its result where replay is supported.

### Feature acceptance scenarios

- Repeat Send when the device reconnects.
- Void one item during preparation.
- Split bill across two tenders.
- Reject contradictory station status updates.

### Scope inventory

- Menu Management
- POS Billing
- Table Management
- Dine-in Orders
- Takeaway Orders
- Kitchen Order Tickets
- Kitchen Display System
- Inventory Management
- Sales Reports
- Staff Roles
- QR Menu
- Recipe-based Inventory
- Split Bills
- Order Modifiers
- Kitchen Status Tracking
- Multi-branch Management
- Offline POS

## Non-functional requirements

- **Performance:** Index the operator’s scoped search path and measure list and posting latency using a representative test fixture. Establish numeric budgets during discovery.
- **Reliability:** Persist domain writes atomically. Introduce a durable outbox for job delivery that crosses the transaction boundary.
- **Availability and recovery:** Carry out a staged backup restore and verify persisted records and authorization before approving production cutover.
- **Accessibility and localization:** Support keyboard-only navigation, accessible names and status announcements. Format locale-specific amounts and dates according to the operator’s configured locale.
- **Maintainability:** Keep domain transitions behind a service interface with targeted input contracts and versioned migrations.
- **Observability:** Record operation outcomes and latency with correlation IDs and alert on failed jobs or inconsistent projections. Apply purpose-specific retention.
