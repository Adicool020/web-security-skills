---
name: csrf-check
description: Verify state-changing requests require a token or a strict same-site policy.
---

# csrf-check

## When to use

Use this skill to verify state-changing requests require a token or a strict same-site policy. Work only on targets you are authorized to test.

## Steps

1. List state-changing endpoints and their methods.
2. Check token presence, unpredictability, and binding to the session.
3. Review cookie SameSite, CORS, and content-type handling together.
4. Replay a cross-site form post against your own test account.

## Evidence to record

Endpoint list, token behavior, cookie flags, and cross-site test result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
