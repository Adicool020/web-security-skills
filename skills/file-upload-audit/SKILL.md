---
name: file-upload-audit
description: Review upload type checks, storage location, and serving behavior.
---

# file-upload-audit

## When to use

Use this skill to review upload type checks, storage location, and serving behavior. Work only on targets you are authorized to test.

## Steps

1. Check validation uses content sniffing, not only extension or MIME header.
2. Verify uploaded files cannot execute or be served as active content.
3. Test double extensions, null bytes, and oversized or polyglot files.
4. Confirm per-user isolation and unpredictable file names.

## Evidence to record

Validation rules found, bypass attempts, and how files are served.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
