# Client & Wallet Application Hardening Checklist

General-purpose security engineering checklist for desktop, mobile, and browser-extension applications handling cryptographic keys or sensitive user data.

## 1. Network Transport & Boundary Hygiene

- Enforce TLS certificate validation everywhere (no disabled hostname/CA checks in release builds) and pin critical update/metadata endpoints where practical.
- When an application offers privacy/proxy routing modes, verify that auxiliary HTTP clients, WebSocket connections, DNS lookups, and embedded web views respect the same transport policy without silent fallback to clearnet.
- Validate and restrict deep links, custom URI schemes, and IPC bridges (`postMessage`, Electron `contextBridge`, native WebView JS interfaces) to an explicit allowlist of methods and origins.

## 2. Embedded Browser & Frame Isolation

- Apply least-privilege `sandbox` attributes and strict `Content-Security-Policy` headers on embedded web content and third-party iframes.
- Require explicit user confirmation and origin checks before granting device capabilities (camera, microphone, clipboard, USB/HID/WebBluetooth).
- Block untrusted navigations to dangerous schemes (`file://`, `javascript:`, `data:`, `intent://`) inside embedded web views.

## 3. Local Storage & Secret Handling

- Keep private keys, seeds, and session secrets in OS-backed secure storage (Keychain / Keystore / DPAPI / hardware signer) and avoid persisting sensitive exports in world-readable or uncleaned temporary directories.
- Ensure crash dumps, diagnostic logs, and analytics telemetry redact mnemonics, private keys, authorization headers, and personal identifiers.
