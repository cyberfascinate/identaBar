# IdentaBar VS Code Extension - Roadmap

The VS Code extension is the **developer workspace identity and AI security layer** for the Creduent Protocol. Its role is to surface cryptographic agent trust signals, prompt-injection diagnostics, and identity lifecycle tooling directly inside the IDE where agents are built, configured, and deployed.

> [!NOTE]
> **Status:** `v2.0.0` released. Published on Open VSX Registry (`IDevSec.identabar`) and Visual Studio Marketplace (`IDevSec.identabar`).
> This roadmap tracks against Creduent Protocol and IdentaBar product milestones.

---

## Phase 1: Core Workspace Integration - Complete

**Goal:** Build a stable, cryptographically correct agent identity verifier native to the VS Code developer workflow.
**Creduent Alignment:** Protocol Phases 1-3 (Foundation, Ecosystem, Scale).

- [x] **Local Ed25519 Verification:** Zero-dependency signature checking using Node.js native `crypto.verify()` with RFC 8785 JCS canonicalization.
- [x] **Real-Time Workspace Watching:** File system events on `creduent.json` / `agent.json` files trigger automatic re-verification.
- [x] **Dynamic Status Bar Badge:** Live trust level display in the VS Code status bar (`TRUSTED`, `VERIFIED`, `EXPIRED`, `REVOKED`, `UNVERIFIED`).
- [x] **Multi-Section Sidebar Explorer:** Workspace Agents, Detected Frameworks, Registries, and Help and Feedback views.
- [x] **AI Framework Detection & One-Click Registration:** Scans `package.json`, `requirements.txt`, and `pyproject.toml` with inline registration defaults.
- [x] **Zero-Trust Task Gating & Detached File Signing:** `strict` mode blocks tasks on unverified/revoked agents; context menu creates `.sig` signatures.
- [x] **VS Code Marketplace & Open VSX Releases:** Published as `IDevSec.identabar` on both registries.
- [x] **Security Hardening:** `0o600` key file permissions, 5-second registry fetch timeouts, and startup task gating.

---

## Phase 2: Diagnostics, Lifecycle & Polyglot Support (`v2.0`) - Complete

**Goal:** Surface inline Problems-panel diagnostics for prompt injections and manifests, secure key lifecycle management, and polyglot Rust/MCP detection.
**Creduent Alignment:** Protocol v2.4.0 (`creduent://` URI scheme, Offline Verification, Cache TTL).

- [x] **Inline Editor & X-Ray Diagnostics (`xrayDiagnostics.ts`):** Problems-panel squiggles for `creduent.json` validation errors, expired attestations, and hidden prompt-injection vectors (Unicode Tag smuggling, Bidi overrides, suspicious HTML comments) in `SKILL.md`, `AGENTS.md`, `.cursorrules`, `.mcp.json`, and `README.md`.
- [x] **Agent Identity Lifecycle (`lifecycle.ts`):** Multi-agent workspace profiles, Claim, Import, and Key Rotation commands backed by `vscode.SecretStorage` and `.bak` overwrite backups.
- [x] **Polyglot Rust & MCP Framework Detection:** Expanded scanner to parse `Cargo.toml` and MCP SDK configurations alongside Python and JS/TS.
- [x] **Offline Verification Mode & Cache Tuning:** Cached registry root-key offline verification, HTTPS-only registry enforcement (outside `localhost`), and HTTP `410` revocation purge.
- [x] **Trusted Publishing CI (`publish-vscode.yml`):** Automated OIDC-based publishing to Open VSX and Visual Studio Marketplace without long-lived PATs.

---

## Phase 3: Delegation, Hardware Trust and Governance - 2027+

**Goal:** Visualize the full cryptographic proof chain that Creduent Phase 5 introduces inside the developer's primary tool.
**Creduent Alignment:** Protocol Phase 5 (CDT Specification CREDUENT-007, Prompt Integrity CREDUENT-006, TPM Attestation, DID Interoperability).

- [ ] **CDT Chain Visualizer (Sidebar):** Parse and render Creduent Delegation Token (CDT) chains in the Explorer panel.
- [ ] **Intent-to-Action Trace Panel:** Display cryptographically signed execution traces per CREDUENT-007 to verify runtime actions match declared authorization scope.
- [ ] **Prompt and Model Integrity Indicator (CREDUENT-006):** Surface verification badges for signed system prompt hashes and model version identifiers.
- [ ] **Hardware-Attested Trust Tier (Status Bar):** Display a `HARDWARE VERIFIED` status bar state for TPM 2.0 / Intel SGX / AWS Nitro enclave measurements.
- [ ] **DID Resolution Support:** Resolve `did:creduent` and `did:web` identifiers natively inside the workspace scanner.
