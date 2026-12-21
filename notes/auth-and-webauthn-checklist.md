# Authentication, Session & Token Security Checklist

General-purpose static review checklist for web application and API authentication layers.

## 1. Session & Credential Lifecycle

- Enforce short TTLs and atomic single-use consumption on all one-time challenges, password-reset tokens, magic links, and MFA nonces.
- Always validate expected challenge/nonce values for non-empty string type and minimum entropy before comparing against client-supplied assertions.
- Invalidate active sessions and refresh tokens upon password change, MFA reset, or role downgrade.
- Wrap cryptographic/assertion verification calls in error handling that increments brute-force lockout counters on every failed attempt.

## 2. JWT & OAuth / OIDC Verification

- Explicitly allowlist signing algorithms (`RS256`, `ES256`, `EdDSA`); reject `alg: "none"` and prevent symmetric/asymmetric key-confusion attacks.
- Verify `exp`, `nbf`, `iss`, and `aud` claims on every protected endpoint, and confirm `jwks_uri` / `kid` headers cannot trigger SSRF or path traversal.
- Bind OAuth `state`, OIDC `nonce`, and PKCE `code_verifier` to the initiating session and enforce exact `redirect_uri` matching (no open prefix/substring matches).

## 3. Multi-Factor Ordering

- Verify that Step-2 MFA endpoints explicitly confirm Step-1 authentication state server-side rather than trusting client-controlled step indicators or challenge presence alone.
- Confirm rate limits and account lockouts apply uniformly across legacy API versions (`v1`/`v2`/`v3`) as well as current endpoints.
