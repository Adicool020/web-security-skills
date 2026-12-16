---
name: oauth-flow-audit
description: Review OAuth and OIDC flows for redirect, state, and code-handling flaws.
---

# oauth-flow-audit

## When to use

Use this skill to review OAuth and OIDC flows for redirect, state, and code-handling flaws. Work only on targets you are authorized to test.

## Steps

1. Map the flow: grant type, redirect URIs, scopes, and token storage.
2. Check state and PKCE are required and validated.
3. Test redirect URI matching for open-redirect and subdomain tricks.
4. Verify tokens are bound to the right client and audience.

## Evidence to record

Flow diagram, redirect test results, and state/PKCE behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
