---
name: cache-poisoning-check
description: Find unkeyed inputs that can poison shared caches for other visitors.
---

# cache-poisoning-check

## When to use

Use this skill to find unkeyed inputs that can poison shared caches for other visitors. Work only on targets you are authorized to test.

## Steps

1. List headers and parameters reflected in cached responses.
2. Check which inputs are part of the cache key.
3. Test poisoning only on your own test paths and purge afterward.
4. Review cache rules for authenticated and personalized pages.

## Evidence to record

Unkeyed input list, cache-key behavior, and isolated test result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
