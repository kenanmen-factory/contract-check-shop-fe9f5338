# Contract check shop

An app for a contract check shop that refunds what each ticket asks for, up to what the customer paid, and tells the customer. Change check-change-1: Post every refund in the #approvals channel as well. Effective: refunds processed after the change.

Built by **verified-delivery-harness**, version 1.1.0. Nobody wrote or reviewed this code by hand.

- `mold.json`: what the client's people said: every rule with its source, every default marked with its reason.
- `src/logic.ts`: this product's decisions, written by the builder model from the mold.
- `src/frame.ts`, `src/app.ts`: the harness's frame, the same for every product (exactly-once calls, approvals, webhooks, safe reading of customer text).

The examiner's checks are kept outside this repository, where the builder cannot read them. Gate for this version: 5/5 checks passed, 0 critical failed: PASSED
