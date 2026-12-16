---
name: password-reset-flow
description: Audit reset tokens for entropy, expiry, reuse, and account enumeration.
---

# password-reset-flow

## When to use

Use this skill to audit reset tokens for entropy, expiry, reuse, and account enumeration. Work only on targets you are authorized to test.

## Steps

1. Request resets for existing and non-existing accounts and compare responses.
2. Check token length, randomness, expiry, and single use.
3. Test host-header influence on reset links.
4. Verify old sessions are invalidated after a reset.

## Evidence to record

Response comparison, token properties, expiry test, and session behavior.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
