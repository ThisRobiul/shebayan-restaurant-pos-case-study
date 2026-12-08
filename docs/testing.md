# Testing · Restaurant Management Software

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A server sends each station the correct items once, and cashier can settle the visible order total. |
| Integration | Server double-taps Send after reconnect | Denied. No protected state changes. |
| API | unique station/send key; ticket revision increases; payment sum cannot exceed remaining balance | Cook updates a different station's ticket |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Take table order and modifiers → Send currently unsent items to a station → Move ticket from preparing to ready → Settle and reconcile split payment | Single kitchen ticket and visible status |
| Concurrency | Void one item during preparation | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Repeat Send when the device reconnects.
- Void one item during preparation.
- Split bill across two tenders.
- Reject contradictory station status updates.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
