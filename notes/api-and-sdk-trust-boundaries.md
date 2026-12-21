# API & SDK Trust-Boundary Checklist

General-purpose static analysis checklist for backend APIs and multi-language developer SDKs (`TypeScript`, `Go`, `Python`).

## 1. Authorization & Object-Level Access Control (OWASP API1 / API5)

- Verify authentication and object ownership checks (`IDOR` / `BOLA`) on every state-mutating endpoint (`POST`, `PUT`, `PATCH`, `DELETE`) and every private `GET` lookup.
- Enforce strict separation between public read APIs and internal/admin endpoints, checking both router-level and controller-level middleware composition.
- Avoid leaking sensitive third-party account identifiers or PII in validation errors, conflict responses, or timing/oracle differences.

## 2. Input Bounds, Parsing & Resource Limits

- Enforce explicit limits on request body sizes, multipart uploads, array lengths, pagination `pageSize`, and numeric ranges at the schema validation layer before database writes or background queue fan-out.
- Protect against SSRF on any server-side URL fetcher: resolve DNS once, reject private/loopback/link-local/metadata IP ranges (IPv4 & IPv6), disable automatic HTTP redirects or re-validate each hop, and enforce strict timeouts.
- Guard against NoSQL/SQL injection, prototype pollution (`__proto__`, `constructor`, `prototype`), and catastrophic regex backtracking (`ReDoS`) on user-controlled query parameters.

## 3. SDK File, Archive & URL Safety

- **Archive & symlink confinement:** Resolve paths canonically using OS-native APIs before packaging or extracting local directories, checking both intermediate symlinks and cross-platform separators (`/` vs `\`).
- **URL path-segment encoding:** Percent-encode every interpolated path parameter consistently across all SDK languages to prevent path traversal (`../`), query injection (`?`), or fragment truncation (`#`).
- **Cross-language parity:** When maintaining parallel SDKs (`Go`, `TypeScript`, `Python`, `Rust`), diff security validations across implementations whenever a hardening fix lands in one language.
