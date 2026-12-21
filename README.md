# appsec-research-notes

Practical application security, authentication, and client-isolation notes distilled from static source reviews across TypeScript, Go, Python, and C# codebases.

All notes are generic engineering checklists and contain no vendor-specific or embargoed material.

## Contents

- [`notes/auth-and-webauthn-checklist.md`](notes/auth-and-webauthn-checklist.md) — WebAuthn/FIDO2 server verification, OAuth/OIDC/JWT validation, and session state invariants.
- [`notes/desktop-mobile-client-hardening.md`](notes/desktop-mobile-client-hardening.md) — Embedded WebView isolation, SOCKS5/Tor proxy enforcement, permission prompts, and mobile file-export hygiene.
- [`notes/api-and-sdk-trust-boundaries.md`](notes/api-and-sdk-trust-boundaries.md) — Unauthenticated write bounds, database aggregation DoS, archive/symlink confinement, and URL path-segment encoding.
