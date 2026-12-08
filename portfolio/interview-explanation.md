# Interview walkthrough

Open with the user handoff: server → kitchen → cashier. Explain the consequence of failure using this scenario: Repeated sends and late edits can make the kitchen prepare a dish twice or miss a cancellation.

Describe how the service and datastore protect the primary write. Commit order and station-specific ticket with an outbox event. Repeated sends return the original ticket. Kitchen accepts progressive states and tracks a revision or explicit void once work has started. Reconcile split tender against the bill total.

Explain the trade-off. Ticket revisions avoid silently mutating work already acknowledged by the kitchen. Offline service can stage drafts and reconcile with the authoritative ticket store.

Close with the acceptance criteria and the evidence boundary. A server sends each station the correct items once, and cashier can settle the visible order total. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
