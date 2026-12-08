# Problem Statement · Restaurant Management Software

## Workflow constraint

Repeated sends and late edits can make the kitchen prepare a dish twice or miss a cancellation.

The key handoff is **server → kitchen → cashier**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Repeated item, lost cancellation, settle race, untracked modifier can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A server sends each station the correct items once, and cashier can settle the visible order total.
