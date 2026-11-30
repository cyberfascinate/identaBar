# IdentaBar Browser Extension - Roadmap

The browser extension is the **web browsing identity and AI security layer** for the Creduent Protocol and the open agentic web. Its role is to automatically detect AI agent declarations and hidden prompt-injection vectors on websites a user visits and surface real-time cryptographic trust signals in the browser toolbar, page HUD, and DevTools.

> [!NOTE]
> **Status:** `v2.0.0` released. Published on Mozilla Add-ons (Firefox); `v2.0.0` Chrome Web Store, Firefox AMO, and Edge Add-ons submissions in progress.
> This roadmap tracks against Creduent Protocol and IdentaBar product milestones.

---

## Phase 1: Core Browser Integration - Complete

**Goal:** Build a stable, privacy-first agent trust verifier that works silently in the background across all major browsers.
**Creduent Alignment:** Protocol Phases 1-3 (Foundation, Ecosystem, Scale).

- [x] **Automated Agent Detection:** Background service worker scans visited domains for `<meta name="creduent-agent">` tags, HTTP link headers, and `/.well-known/creduent.json` files without any user action.
- [x] **Toolbar Trust Badges:** Real-time trust state displayed in the browser toolbar (`Trusted`, `Verified`, `Warning`, `Danger`, `Unverified`) backed by live registry lookups against `creduent.idevsec.com`.
- [x] **Local Ed25519 Verification:** Zero-latency, zero-dependency signature checking using the native Web Crypto API (`crypto.subtle`) - no external library or server roundtrip required for cryptographic checks.
- [x] **DevTools Playground Panel:** Dedicated verification inspector in the browser DevTools allowing developers to test payloads, inspect raw signatures, and debug Creduent resolution handshakes.
- [x] **Privacy First:** No browsing history, cookies, or user identifiers are collected or stored (`data_collection_permissions: { required: ["none"] }`).
- [x] **Cross-Browser Compatibility:** Manifest V3 with `browser-compat.js` shim for unified Chrome/Edge/Brave/Firefox/Safari handling.
- [x] **Firefox Add-on Release:** Published to the official Mozilla Add-ons directory.

---

## Phase 2: v2.0 X-Ray, Multi-Protocol & Cross-Browser Packaging - Complete (Store Submissions Pending)

**Goal:** Unify local DOM prompt-injection inspection, neutral multi-protocol AI surface discovery, offline verification, and clean per-browser distribution builds.
**Creduent Alignment:** Protocol v2.4.0 (`creduent://` URI scheme, Offline Verification, Cache TTL).

- [x] **Local Prompt-Injection X-Ray (`v2.0`):** Zero-telemetry client-side detection of hidden DOM/CSS vectors, CSS `::before`/`::after` `content:`, open Shadow DOMs, SVG text/metadata, Unicode Tag smuggling (`U+E0000-U+E007F`), and Bidi/zero-width overrides with live on-page highlighting and an isolated Shadow-DOM Floating HUD.
- [x] **Copy & Paste-Safe Guard:** Optional auto-stripping of invisible Unicode/Bidi sequences on `copy` and on `paste` inside AI workspaces.
- [x] **Multi-Protocol Surface Discovery:** Neutral inspection of `creduent.json`, Google A2A (`agent-card.json`), Anthropic MCP (`mcp.json`), `ai-plugin.json`, `llms.txt` / `llms-full.txt`, `robots.txt` AI crawler rules, and WebMCP (`navigator.modelContext`).
- [x] **3-Tab Dark-Glass Popup & Audit Export:** Trust Score Ring, 6-vector X-Ray breakdown, inline manifest previews, per-domain policies, 7-day expiry warnings, and Shareable Markdown Audit export.
- [x] **Local Cache Optimization (5-min TTL) & Offline Mode:** 5-minute in-memory cache TTL, HTTP `410` revocation purge, and cached root-key offline Ed25519 verification.
- [x] **Public Platform Trust Cards:** Non-obtrusive inline trust pills on GitHub repositories, Hugging Face model cards/Spaces, and npm package pages.
- [x] **Clean Per-Browser Builds (`build-ext.js`):** Automated generation of `dist/chrome/`, `dist/firefox/`, and `dist/safari/` target bundles.
- [ ] **Store Submissions (`v2.0.0`):** Ship `v2.0.0` across Chrome Web Store, Mozilla Add-ons (AMO), and Microsoft Edge Add-ons.

---

## Phase 3: Delegation, Hardware Trust & Standards - 2027+

**Goal:** Render the full cryptographic proof chain and hardware-attested trust tiers directly in the browser.
**Creduent Alignment:** Protocol Phase 5 (CDT Specification CREDUENT-007, Prompt Integrity CREDUENT-006, TPM Attestation, DID Interoperability).

- [ ] **CDT Chain Popup View:** Parse and render Creduent Delegation Token (CDT) chains in the popup card - showing the full authorization provenance path (Agent A authorized Agent B to call Service C) in a collapsible, human-readable format.
- [ ] **Intent-to-Action Audit Badge:** Surface a distinct badge state for agents that publish cryptographically signed intent-to-action execution traces per CREDUENT-007.
- [ ] **Hardware-Attested Trust Tier Badge:** Render a distinct `Hardware Verified` toolbar badge when an agent's attestation includes a verified TPM 2.0 quote or Intel SGX/AWS Nitro enclave measurement.
- [ ] **Prompt & Model Integrity Indicator (CREDUENT-006):** Display a verification state in the popup for agents that publish cryptographically signed system prompt hashes and model version identifiers.
- [ ] **DID Resolution Support:** Resolve `did:creduent` and `did:web` decentralized identifiers natively inside the background service worker.
- [ ] **Native `creduent://` URI Handler:** Register the browser extension as a protocol handler for `creduent://` URIs for one-click address-bar resolution.
