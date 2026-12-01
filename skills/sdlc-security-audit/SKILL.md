---
name: sdlc-security-audit
description: Use when performing a security audit, checking for CVEs/vulnerabilities, scanning for secret leaks, or verifying OWASP Top 10:2025 / ASVS 5.0 compliance before deployment.
---

# Pre-Deployment Security & Vulnerability Audit Workflow

Execute this 4-phase audit to identify vulnerabilities, secret leaks, and security regressions before shipping code.

---

## Phase 1: Secrets & Credential Leak Scanning
1. **Repository & Git History Scan**:
   - Verify no `.env`, `.pem`, `.key`, or credentials files are tracked in Git.
   - Run a quick scan for exposed high-entropy strings or common token patterns (e.g., `ghp_`, `AKIA`, `Bearer`, `sk-`) across source files, tests, seed scripts, and config examples.
   - Check `.gitignore` to ensure secret and local artifact patterns are strictly ignored.

## Phase 2: Dependency & Supply Chain Vulnerability Check (OWASP A03:2025)
Run the native ecosystem vulnerability scanner for the repository's package manager:
- **Node.js / TypeScript**: `npm audit` or `pnpm audit`
- **Python**: `pip-audit` or `safety check`
- **Rust**: `cargo audit`
- **Go**: `govulncheck ./...`
- **General / Containers**: `trivy fs .` (if installed)

Triage findings: Distinguish between exploitable runtime vulnerabilities and benign dev-dependency warnings. Verify lockfiles are committed and third-party CI actions/scripts are version-pinned.

## Phase 3: Code-Level Adversarial Audit (OWASP Top 10:2025 & ASVS 5.0)
Inspect all changed code and external boundaries for:
1. **Request Pipeline & Input Validation (ASVS V2/V4)**: Verify strict execution order on every entry point: abuse/payload bounds → Authentication → Authorization → strict schema/allowlist validation (types, bounds, `Content-Type`, unknown-field stripping to prevent mass assignment) → business logic. Confirm authenticated/authorized callers are still strictly validated.
2. **Access Control & Network Boundaries (A01:2025)**: Verify default-deny server-side enforcement across function-level permissions (BFLA) and object/tenant ownership (BOLA/IDOR), unauthenticated public endpoints, permissive CORS configurations, and SSRF in outbound requests.
3. **Authentication, Tokens & Sessions (A07:2025, ASVS V6/V9/V10)**: Verify cryptographic signature and claim checks (`alg` pinning, `iss`, `aud`, `exp`) on JWTs/tokens, brute-force/rate limits on auth flows, and secure session cookies (`HttpOnly`, `Secure`, `SameSite`).
4. **Injection, Path Traversal & Sink Safety (A05:2025, ASVS V1)**: Audit SQL/NoSQL parameterization, raw shell command execution (`exec`, `system`, `subprocess` with `shell=True`), template evaluation, context-aware output encoding (XSS), and canonicalized path containment against a base directory.
5. **Cryptography, Integrity & Misconfiguration (A02/A04/A08:2025)**: Flag weak hashing or custom crypto, plaintext sensitive storage, unsafe deserialization, unsigned webhooks (missing HMAC/replay checks), debug modes enabled, or insecure defaults.
6. **Fail-Closed Error Handling, Logging & Business Logic (A06/A09/A10:2025)**: Audit for fail-open `catch`/fallback branches, TOCTOU/race conditions on quota or financial operations, trusted client-supplied roles/prices/tenant IDs, and sensitive data (passwords, tokens, PII, stack traces) leaked in logs or error responses.

## Phase 4: Security Audit Artifact & Remediation
1. Generate an audit report summarizing:
   - **Vulnerability Matrix**: Severity (Critical, High, Medium, Low), file location, and description.
   - **Exploit Scenario**: How an attacker could abuse the vulnerability.
   - **Remediation Plan**: Surgical code changes to resolve each vulnerability.
2. Gate approval: Require resolution of all Critical and High vulnerabilities before allowing deployment or merge.
