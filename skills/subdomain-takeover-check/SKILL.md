---
name: subdomain-takeover-check
description: Find dangling DNS records pointing at unclaimed third-party services.
---

# subdomain-takeover-check

## When to use

Use this skill to find dangling DNS records pointing at unclaimed third-party services. Work only on targets you are authorized to test.

## Steps

1. Enumerate subdomains and their CNAME targets from public sources.
2. Match targets against known takeover-prone services.
3. Verify the target is actually unclaimed before reporting.
4. Do not claim or register anything unless the program explicitly allows proof.

## Evidence to record

Subdomain, CNAME target, service fingerprint, and claim status evidence.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
