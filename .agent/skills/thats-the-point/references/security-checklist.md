# Security & Supply-Chain Verification Checklist

## Threat Modeling

Before adding controls, map the attack surface:
- Trust boundaries: HTTP requests, uploads, webhooks, third-party APIs, LLM output, and local values written by untrusted processes.
- Named assets: credentials, PII, payment tokens, admin actions, filesystem deletes.
- Run STRIDE per boundary (Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege) and pair each use case with an abuse case.

## Pre-Commit Checks

- Verify staged diffs contain no secrets (`git diff --cached -i -G'password|secret|api_key|token' --name-only`).
- Ensure `.gitignore` excludes `.env`, `.env.local`, `*.pem`, and `*.key`.

## Authentication & Authorization

- Hash passwords with bcrypt (12+ rounds), scrypt, or argon2.
- Set session cookies to `HttpOnly`, `Secure`, and `SameSite=Lax`.
- Enforce rate limits on login endpoints and short-lived single-use reset tokens (`<= 1` hour).
- Verify both authentication and resource ownership/role on every protected route (prevent IDOR).
- Validate JWT signature, expiration, and issuer; scope API keys to least privilege.

## Input Validation & Destructive Path Containment

- Validate external inputs at system boundaries using strict allowlists, bounded string lengths, and numeric ranges.
- Parameterize all SQL queries; encode output via auto-escaping; allowlist redirect targets and server-side fetch destinations (block private/reserved IPs to prevent SSRF).
- For destructive filesystem operations (`delete` / `move` / `overwrite`), resolve symlinks on both the allowlisted root and candidate path first, check `relative(root, target)` without naive prefix bugs (`..cache`), enforce minimum depth, and verify ownership from authenticated state rather than untrusted file markers alone:

```typescript
import { realpath } from 'node:fs/promises';
import { resolve, relative, isAbsolute, sep } from 'node:path';

async function resolveSafeTarget(candidate: string, allowedRoots: string[], minDepth = 1) {
  const target = await realpath(resolve(candidate));
  const roots = await Promise.all(allowedRoots.map((r) => realpath(r)));
  const inside = roots.some((root) => {
    const rel = relative(root, target);
    if (rel === '' || rel === '..' || rel.startsWith(`..${sep}`) || isAbsolute(rel)) return false;
    return rel.split(sep).length >= minDepth;
  });
  if (!inside) {
    throw new Error(`Refusing operation outside allowlisted root: ${target}`);
  }
  return target;
}
```

## Security Headers, CORS & Error Handling

- Apply `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and restrictive `Permissions-Policy`.
- Configure explicit CORS allowlists; never ship `origin: '*'` with credentials.
- Return generic error payloads in production (`code`, `message`); never expose `err.stack`, SQL strings, or filesystem paths.

## Dependency & Supply-Chain Hygiene

- Commit one authoritative lockfile per project boundary and enforce frozen installs in CI (`npm ci`, `pnpm install --frozen-lockfile`, `yarn install --immutable`).
- Gate lifecycle install scripts with `--ignore-scripts` / `strict-allow-scripts=true` / `strictDepBuilds: true` and audit changes before approval.
- Triage critical/high advisories for reachability; never blind-run `audit fix --force`.
- Vet new packages for maintenance, release age, ownership changes, provenance, transitive weight, and typosquatting.

## AI / LLM Feature Security

- Treat all model output as untrusted data; never pass directly to `eval`, shell commands, SQL, `innerHTML`, or filesystem paths.
- Enforce authorization in code outside system prompts, isolate multi-tenant retrieval data, keep secrets out of prompts, confirm destructive tool calls, and bound tokens, rates, and recursion depth.

## OWASP Top 10:2025 & LLM Top 10 Reference

| ID | Category | Core Control |
|---|---|---|
| A01:2025 | Broken Access Control & SSRF | Server-side ownership checks + allowlisted outbound URLs |
| A02:2025 | Security Misconfiguration | Minimal permissions, strict headers, hardened defaults |
| A03:2025 | Software Supply Chain | Lockfile pinning, script gates, dependency audits |
| A04:2025 | Cryptographic Failures | TLS everywhere, strong KDFs, zero hardcoded secrets |
| A05:2025 | Injection | Parameterized queries, strict allowlists, output encoding |
| A06:2025 | Insecure Design | Boundary threat modeling before implementation |
| A07:2025 | Authentication Failures | Rate limiting, MFA for sensitive ops, bounded sessions |
| A08:2025 | Integrity Failures | Signed releases/checksums, no untrusted deserialization |
| A09:2025 | Logging & Alerting | Audit security events without logging tokens or PII |
| A10:2025 | Exceptional Conditions | Fail closed with generic external errors |
| LLM01–LLM10 | Prompt Injection to Consumption | Code-enforced authz, untrusted output handling, bounded loops |
