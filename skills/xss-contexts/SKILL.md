---
name: xss-contexts
description: Match payloads to the exact output context instead of spraying generic vectors.
---

# xss-contexts

## When to use

Use this skill to match payloads to the exact output context instead of spraying generic vectors. Work only on targets you are authorized to test.

## Steps

1. Find where input is reflected or stored and in which context: HTML, attribute, script, URL.
2. Check encoding applied per context, not just a global filter.
3. Test stored paths through every viewer role, including admin views.
4. Prove execution with a harmless marker and record the exact sink.

## Evidence to record

Source-to-sink path, context, payload used, and execution proof.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
