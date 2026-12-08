# Restaurant Management Software

**Concept / Architecture Study** · Shebayan technology

Repeated sends and late edits can make the kitchen prepare a dish twice or miss a cancellation. **Give every kitchen ticket a guarded lifecycle.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![Restaurant Management Software cover showing table service and kitchen display.](assets/cover.png)

## Product and scope

For restaurants with floor staff, kitchen and cashier. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

ওয়েটার থেকে কিচেন এবং ক্যাশিয়ার পর্যন্ত অর্ডার, রান্নার অবস্থা ও বিলের প্রবাহ।



## Engineering decisions

- **Architecture:** Order workspace → Ticket and bill service → Orders and kitchen tickets. Relational order store, outbox delivery and a simple polling kitchen display before realtime upgrades.
- **Consistency:** New tickets bind to unsent lines under one order lock. A delivery worker can retry independently while kitchen deduplicates by ticket and revision. Voided work remains in history. Payments charge the unsettled balance only.
- **Trade-off:** Ticket revisions avoid silently mutating work already acknowledged by the kitchen. Offline service can stage drafts and reconcile with the authoritative ticket store.

![Reference architecture for Restaurant Management Software](assets/diagrams/architecture.png)

## Follow the workflow

1. Take table order and modifiers.
2. Send currently unsent items to a station.
3. Move ticket from preparing to ready.
4. Settle and reconcile split payment.

Intended outcome: A server sends each station the correct items once, and cashier can settle the visible order total.

## Features and operating roles

- Menus and modifiers
- Tables
- Tickets and kitchen display
- Split settlement
- Stock ingredients and reports

Server takes orders and requests changes. Kitchen updates assigned stations. Cashier settles bills. Manager approves voids and reconciles.

## Data, API and security

The core model covers `restaurant_order` and related records. The reference write route is `POST /v1/kitchen-tickets` with a scoped server. Commit order and station-specific ticket with an outbox event. Repeated sends return the original ticket. Kitchen accepts progressive states and tracks a revision or explicit void once work has started. Reconcile split tender against the bill total.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
