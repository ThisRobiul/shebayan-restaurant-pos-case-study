# Architecture presentation

1. Introduce restaurants with floor staff, kitchen and cashier and the workflow issue. Repeated sends and late edits can make the kitchen prepare a dish twice or miss a cancellation.
2. Show the workflow: Take table order and modifiers → Send currently unsent items to a station → Move ticket from preparing to ready → Settle and reconcile split payment.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Ticket revisions avoid silently mutating work already acknowledged by the kitchen. Offline service can stage drafts and reconcile with the authoritative ticket store.
5. Demonstrate a failure scenario: Server double-taps Send after reconnect.
6. Close with the current status and [roadmap](../docs/roadmap.md).
