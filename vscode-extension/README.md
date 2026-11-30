<h1 align="center">IdentaBar Client for VS Code</h1>

<p align="center">
  <strong>Cryptographic AI agent attestation, Prompt-Injection X-Ray diagnostics, and identity lifecycle tooling built directly into VS Code, implementing the Creduent protocol.</strong>
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=IDevSec.identabar">Visual Studio Marketplace</a>
  &nbsp;&bull;&nbsp;
  <a href="https://open-vsx.org/extension/IDevSec/identabar">Open VSX Registry</a>
</p>

---

## Features (v2.0)

- **Multi-Section Sidebar Explorer:** Organized into four dedicated views: **Workspace Agents**, **Detected Frameworks**, **Registries**, and **Help and Feedback**.
- **Polyglot AI & MCP Framework Detection:** Automatically scans `package.json`, `requirements.txt`, `pyproject.toml`, and `Cargo.toml` to detect Python, JS/TS, Rust, and MCP SDK agent frameworks (LangChain, CrewAI, AutoGen, LlamaIndex, Semantic Kernel, OpenAI Agents SDK, Anthropic, Google Generative AI, Haystack, `rig-core`, MCP).
- **Prompt-Injection X-Ray & Manifest Diagnostics (`xrayDiagnostics.ts`):** Surfaces native VS Code Problems-panel squiggles for Unicode Tag smuggling (`U+E0000-U+E007F`), Bidi overrides, and suspicious hidden HTML comments inside `SKILL.md`, `AGENTS.md`, `.cursorrules`, `.mcp.json`, and `README.md`, alongside inline `creduent.json` schema/expiry/signature validation.
- **Agent Identity Lifecycle (`lifecycle.ts`):** Supports multi-agent workspace profiles, **Claim Existing Agent**, **Import Agent Identity**, and **Rotate Key & Renew Attestation** with OS-backed `vscode.SecretStorage` key persistence, `0o600` `.creduent/` file permissions, and `.bak` overwrite backups.
- **One-Click Agent Registration & Wizard:** Inline action on detected framework items auto-generates an Ed25519 keypair, canonicalizes via RFC 8785 JCS, runs DNS TXT pre-flight checks, creates `.creduent/creduent.json`, and appends private keys to `.gitignore`.
- **Real-Time Workspace Watching & Offline Mode:** Watches `**/creduent.json` and `**/agent.json` for instant re-verification, caches registry root keys for offline fallback, and purges cached attestations on HTTP `410` revocation.
- **Dynamic Status Bar Badge:** Displays live trust ratings (`TRUSTED`, `VERIFIED`, `EXPIRED`, `REVOKED`, `UNVERIFIED`).
- **Zero-Trust Task Gating & Detached Signing:** `strict` mode blocks task execution on unverified/revoked agents; Explorer context menu signs any workspace file with a detached `.sig` signature.

---

## Configuration Settings

Configure the extension via VS Code Settings (`Ctrl+,`):

| Setting | Default | Description |
| --- | --- | --- |
| `identabar.registryUrl` | `https://creduent.idevsec.com` | Endpoint for the Creduent registry resolver (HTTPS required outside `localhost`). |
| `identabar.enableAutomaticScanning` | `true` | Automatically scans workspace directories on startup. |
| `identabar.attestationStrictness` | `standard` | `strict` blocks tasks on unverified agents; `standard` warns on missing or expired credentials; `lax` logs only. |

---

## Available Commands

Open the Command Palette (`Ctrl+Shift+P`) and type `IdentaBar` to access:

- `IdentaBar: Verify Workspace Agents` - Manual scan, bypasses attestation cache, updates badges and sidebar.
- `IdentaBar: Clear Attestation Cache` - Purges the resolved identity memory cache and resets status indicators.
- `IdentaBar: Initialize Agent Identity` - Launches the key generation wizard, creates `.creduent/creduent.json` and stores keys securely.
- `IdentaBar: Claim Existing Agent` - Claims and links an existing Creduent agent identity into the current workspace.
- `IdentaBar: Import Agent Identity` - Imports an existing Ed25519 keypair and manifest into `SecretStorage` / `.creduent/`.
- `IdentaBar: Rotate Key & Renew Attestation` - Rotates the agent Ed25519 keypair with `.bak` backup protection and renews attestation.
- `IdentaBar: Sign File with Agent Key` - Available via File Explorer context menu. Generates a `.sig` signature for the selected file.

---

## Troubleshooting: Signature Verification Against a Local Registry

If you are running the registry server locally (`http://localhost:3000`) and the extension reports `Attestation signature validation failed`:

1. Your local development registry uses attestations signed by the production private key.
2. Fetching `/public-key` from `http://localhost:3000` returns the local development public key, causing a key mismatch.

**Solution:** Set `identabar.registryUrl` in VS Code settings to `https://creduent.idevsec.com`, or copy the production public key string into your local registry environment configuration (`CREDUENT_REGISTRY_PUBKEY`).

---

## Developer Build Instructions

1. Clone the repository and navigate to `vscode-extension/`.
2. Install dependencies:
    ```bash
    npm install
    ```
3. Compile TypeScript (automatically syncs `../shared/` into `src/shared/` and `out/shared/`):
    ```bash
    npm run compile
    ```
4. Press `F5` in VS Code to launch an Extension Development Host session.
5. Package a `.vsix` file for distribution:
    ```bash
    npx @vscode/vsce package --no-yarn
    ```

---

## License

Apache 2.0 - See the root `LICENSE` file for terms.
