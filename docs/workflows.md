# Workflows · Restaurant Management Software

## Primary flow

1. Take table order and modifiers.
2. Send currently unsent items to a station.
3. Move ticket from preparing to ready.
4. Settle and reconcile split payment.

### Business process

```mermaid
flowchart TD
    S0["Take table order and modifiers"] --> S1
    S1["Send currently unsent items to a station"] --> S2
    S2["Move ticket from preparing to ready"] --> S3
    S3["Settle and reconcile split payment"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Server
    participant A as Ticket and bill service
    participant S as Orders and kitchen tickets
    U->>A: POST /v1/kitchen-tickets
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return SENT
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Sent
    Sent --> Preparing
    Preparing --> Ready
    Ready --> Served
    Sent --> Voided
    Preparing --> CorrectionRequired
```

Kitchen work states and tender collection are separate state machines. Once preparing, corrections record an explicit revision.
