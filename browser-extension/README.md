# IdentaBar Web Browser Client

IdentaBar is a local, zero-telemetry browser extension (Manifest V3) for AI agent trust inspection, **Prompt-Injection X-Ray**, and [Creduent Protocol](https://creduent.idevsec.com) verification.

**Browser Extension Idea Originator (v1.0):** [Madhura Suryawanshi](https://www.linkedin.com/in/madhura-suryawanshi-9ba285309/)

---

## Features (v2.0)

- **Prompt-Injection X-Ray (`content/content.js`):** Local, zero-telemetry detection of hidden DOM/CSS vectors (`display:none`, `opacity:0`, `same-color`, `clip-path`, `text-indent`, `user-select:none`), CSS `::before`/`::after` `content:`, open Shadow DOMs, SVG `<text>`/`<title>`/`<desc>`, `aria-label`/`img[alt]`/HTML comments, Unicode Tag smuggling (`U+E0000-U+E007F`), and Bidi/zero-width overrides. Includes live on-page highlighting and an isolated Shadow-DOM Floating HUD.
- **Copy & Paste-Safe Guard:** Optionally auto-strips invisible Unicode/Bidi sequences on `copy` events and on `paste` inside AI workspaces (`chatgpt.com`, `claude.ai`, `perplexity.ai`, `gemini.google.com`).
- **Multi-Protocol Surface Discovery (`background/background.js`):** Neutrally discovers and previews `/.well-known/creduent.json` (with `agent.json` fallback), Google A2A (`/.well-known/agent-card.json`), Anthropic MCP (`/.well-known/mcp.json`), `/.well-known/ai-plugin.json`, `/llms.txt`, `/llms-full.txt`, `/robots.txt` AI crawler rules, WebMCP (`navigator.modelContext`), and `<link rel="alternate" type="text/markdown">` on live domains and `localhost` dev servers.
- **3-Tab Dark-Glass Popup (`Overview`, `X-Ray`, `Surfaces`):** Displays a Trust Score Ring, 6-vector X-Ray breakdown, inline manifest previews, per-domain policies, 7-day pre-expiry warnings, and one-click **Copy Audit Report** Markdown export.
- **Public Platform Trust Pills:** Non-obtrusive inline Creduent status pills on GitHub repositories, Hugging Face model cards/Spaces, and npm package pages.
- **Local Ed25519 Verification & Offline Mode:** Verifies signatures locally using Web Crypto (`crypto.subtle`) and RFC 8785 JCS canonicalization, with a 5-minute resolution cache TTL, HTTP `410` revocation purge, and cached root-key **Offline Verification Mode** when the registry is unreachable.
- **DevTools Playground:** Dedicated verification inspector panel in Chromium DevTools (`F12`) for testing payloads, inspecting signatures, and debugging resolution handshakes.
- **Privacy First:** Zero telemetry, zero analytics, and zero external LLM API calls (`data_collection_permissions: { required: ["none"] }`).

---

## Supported Browsers

- **Google Chrome / Microsoft Edge / Brave / Arc / Opera** (`dist/chrome/`, Manifest V3)
- **Mozilla Firefox 142+** (`dist/firefox/`, Manifest V3 with `browser-compat` shim and `data_collection_permissions`)
- **Safari WebKit** (`dist/safari/`, Manifest V3 bundle)

_Note: DevTools panels are exclusive to Chromium-based browsers; Firefox does not support custom DevTools views containers._

---

## Local Build & Installation

1. Clone this repository.
2. From the root directory, sync shared verification modules and build clean per-browser bundles:
    ```bash
    node sync-shared.js
    node build-ext.js
    ```
    This generates `dist/chrome/`, `dist/firefox/`, and `dist/safari/`.
3. **Chromium (Chrome / Edge / Brave):**
    - Open `chrome://extensions/` (or `edge://extensions/`), enable **Developer mode**, click **Load unpacked**, and select `dist/chrome/`.
4. **Mozilla Firefox:**
    - Open `about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and select `dist/firefox/manifest.json` (or package with `web-ext build --source-dir ./dist/firefox`).

---

## Directory Structure

```text
browser-extension/
├── manifest.json         # Base MV3 manifest (compiled per-browser by build-ext.js)
├── assets/
│   └── icons/            # Identity Bar icon16/32/48/128.png + vector SVG source
├── background/
│   └── background.js     # Service worker: multi-protocol discovery, cache, offline mode
├── content/
│   └── content.js        # Prompt-Injection X-Ray, Floating HUD, Copy/Paste guard, trust pills
├── devtools/
│   ├── devtools.html     # Loads DevTools panel
│   ├── panel.html        # DevTools Inspector UI view
│   └── panel.js          # Signature checks and verifier playground
├── lib/
│   └── browser-compat.js # Cross-browser chrome vs browser namespace shim
├── popup/
│   ├── popup.html        # 3-tab dark-glass popup (Overview, X-Ray, Surfaces)
│   ├── popup.css         # Dark-glass styling & Trust Score Ring
│   └── popup.js          # Populates trust scores, X-Ray vectors, and surface previews
└── shared/               # Link/Copy of the root-level shared/ verification module
```

---

## Credits & Attribution

- **Creator, Architect & Lead Developer:** Kashish Kanojia *(v2.0 Prompt-Injection X-Ray, Multi-Protocol Discovery, Offline Mode, and Creduent architecture)*
- **Browser Extension Idea Originator (v1.0):** [Madhura Suryawanshi](https://www.linkedin.com/in/madhura-suryawanshi-9ba285309/)
- **Stewardship:** IDevSec

---

## License

Apache 2.0 - See the root `LICENSE` file for terms.
