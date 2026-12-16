---
name: websocket-authz
description: Verify websocket messages enforce the same authorization as HTTP endpoints.
---

# websocket-authz

## When to use

Use this skill to verify websocket messages enforce the same authorization as HTTP endpoints. Work only on targets you are authorized to test.

## Steps

1. Capture the handshake and check origin and session validation.
2. Send messages for other rooms or users with your own two test accounts.
3. Check per-message authorization, not only connection-level checks.
4. Review rate limits and message-size limits on the socket.

## Evidence to record

Handshake checks, cross-account message results, and limit behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
