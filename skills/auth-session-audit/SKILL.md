---
name: auth-session-audit
description: Review login, session fixation, timeout, and logout behavior.
---

# auth-session-audit

## When to use

Use this skill to review login, session fixation, timeout, and logout behavior. Work only on targets you are authorized to test.

## Steps

1. Check session id rotation on login and privilege change.
2. Review cookie flags: HttpOnly, Secure, SameSite, and scope.
3. Test idle and absolute timeouts against the documented policy.
4. Verify logout invalidates the session server-side, not only the cookie.

## Evidence to record

Cookie attributes, rotation points, timeout values, and logout test.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
