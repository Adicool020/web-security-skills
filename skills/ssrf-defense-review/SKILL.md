---
name: ssrf-defense-review
description: Check server-side URL fetching against internal addresses and redirect tricks.
---

# ssrf-defense-review

## When to use

Use this skill to check server-side URL fetching against internal addresses and redirect tricks. Work only on targets you are authorized to test.

## Steps

1. Find every feature that fetches a user-supplied URL.
2. Test loopback, private ranges, DNS rebinding, and redirect chains.
3. Check allowlists match on parsed host, not string prefixes.
4. Confirm cloud metadata addresses are blocked in every fetch path.

## Evidence to record

Fetch points, blocked/allowed test matrix, and response differences.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
