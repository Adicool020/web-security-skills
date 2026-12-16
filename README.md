# web-security-skills

Web application security skills: XSS, auth flows, uploads, OAuth, and cache behavior. Authorized testing only.

## Skills

- [xss-contexts](skills/xss-contexts/SKILL.md): Match payloads to the exact output context instead of spraying generic vectors.
- [csrf-check](skills/csrf-check/SKILL.md): Verify state-changing requests require a token or a strict same-site policy.
- [ssrf-defense-review](skills/ssrf-defense-review/SKILL.md): Check server-side URL fetching against internal addresses and redirect tricks.
- [file-upload-audit](skills/file-upload-audit/SKILL.md): Review upload type checks, storage location, and serving behavior.
- [auth-session-audit](skills/auth-session-audit/SKILL.md): Review login, session fixation, timeout, and logout behavior.
- [password-reset-flow](skills/password-reset-flow/SKILL.md): Audit reset tokens for entropy, expiry, reuse, and account enumeration.
- [oauth-flow-audit](skills/oauth-flow-audit/SKILL.md): Review OAuth and OIDC flows for redirect, state, and code-handling flaws.
- [cache-poisoning-check](skills/cache-poisoning-check/SKILL.md): Find unkeyed inputs that can poison shared caches for other visitors.
- [websocket-authz](skills/websocket-authz/SKILL.md): Verify websocket messages enforce the same authorization as HTTP endpoints.
- [subdomain-takeover-check](skills/subdomain-takeover-check/SKILL.md): Find dangling DNS records pointing at unclaimed third-party services.

## License

MIT. See [LICENSE](LICENSE).
