# Technical Decisions · Restaurant Management Software

## Decision record

**Workflow:** Give every kitchen ticket a guarded lifecycle.

Commit order and station-specific ticket with an outbox event. Repeated sends return the original ticket. Kitchen accepts progressive states and tracks a revision or explicit void once work has started. Reconcile split tender against the bill total.

**Trade-off:** Ticket revisions avoid silently mutating work already acknowledged by the kitchen. Offline service can stage drafts and reconcile with the authoritative ticket store.

**Technology:** Relational order store, outbox delivery and a simple polling kitchen display before realtime upgrades.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot ticket and payment retries preserve one intended order, or when measured throughput or regulatory requirements justify a different model.
