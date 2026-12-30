# 001 — Verify only the requested change

**Accepted**

## Context

An operator requests voicemail activation. Between the runner’s initial GET and its verification GET, a customer enables call forwarding. Both changes are legitimate.

## Decision

Record sanitized evidence before and after the change. Send only the requested field in the PATCH. Compare that field with the requested value. An unrelated difference alone must never stop execution, fail verification or trigger rollback.

If the target value conflicts or verification is unavailable, preserve the evidence and escalate for investigation. Never restore the previous snapshot automatically.

## Consequences

The snapshot supports investigation. Replaying it could erase the customer’s forwarding change. Even a matching final value proves only the observed state, not who set it.

A separate design question remains for competing writes to the same field. The lab should test that race explicitly before claiming concurrency protection.
