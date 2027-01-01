# 80/20 Lab Browser Tools

**Zero-network, single-file browser workspaces your team, customers, and AI tools can run on your own subdomain in 5 minutes.**

Popular free web diagrammers download 30 MB across 150+ requests before a single box hits the canvas. Every SaaS, data, fintech, or engineering company can ship:

- **`bpmn.<yourdomain>.com`**: BPMN 2.0 & agentic process modeler with live token simulation, standard `.bpmn` XML round-trip, and a built-in formal deadlock & soundness prover
- **`gantt.<yourdomain>.com`**: Enterprise Gantt scheduler with WBS rollups, working-day/holiday/PTO calendars, FS/SS/FF/SF dependencies, CPM critical path and float, baselines, resource leveling, What-If slip simulation, and MS Project XML (MSPDI) round-trip
- **`texteditor.<yourdomain>.com`**: Large-file, CSV, regex, diff, and column-edit workbench
- **`sketch.<yourdomain>.com`**: Keyboard-driven flow diagram board
- **`mindmap.<yourdomain>.com`**: Mind map & flowchart studio with custom brand-color theming

Each tool is **one static HTML file** with **zero backend**, **zero sign-in**, **zero trackers**, browser-enforced `connect-src 'none'`, and a built-in `/llms.txt` + JavaScript API so AI tools can generate diagrams, mind maps, and `#d=` share links directly.

> **Why host these on your own domain?**
> Employees and customers routinely paste sensitive CSVs, JSON logs, and architecture diagrams into random ad-filled web utilities. Hosting zero-network workspaces on your own subdomain eliminates that Shadow IT leak and gives prospects a branded utility they keep bookmarked.

---

## Live Demos

| Tool | Live Demo | What It Does | AI Interface |
|---|---|---|---|
| **BPMN** | [bpmn.8020lab.com](https://bpmn.8020lab.com/) | BPMN 2.0 & agentic process canvas (AI Agent, RPA Bot, User, Service, Sub-Process, Pools & Swimlanes, XOR/AND/OR/Event gateways), standard `.bpmn` XML export & import, live token simulator, formal Petri-net soundness prover (deadlock & lack-of-sync counterexamples), reopenable PNG & SVG exports, Mermaid import | [`/llms.txt`](https://bpmn.8020lab.com/llms.txt) · `window.bpmn` · `#d=` |
| **Gantt** | [gantt.8020lab.com](https://gantt.8020lab.com/) | WBS summary rollups, integer UTC working-day/holiday/part-time/PTO calendars, FS/SS/FF/SF links with lags/leads, constraints & deadlines, CPM float & critical path, flag-by-default conflict warnings with opt-in auto-shift, baselines, resource workload histogram & leveling, What-If slip simulator, MS Project XML (MSPDI) round-trip, reopenable PNG & SVG exports | [`/llms.txt`](https://gantt.8020lab.com/llms.txt) · `window.gantt` · `#d=` |
| **TextEditor** | [texteditor.8020lab.com](https://texteditor.8020lab.com/) | Virtualized 100k+ line editor, RFC-4180 CSV cell mode, regex/batch replace, box/column edit, side-by-side diff, JSON macro recorder, a workspace file that saves every tab and reopens it later | [`/llms.txt`](https://texteditor.8020lab.com/llms.txt) · `window.textEditor` · `#d=` |
| **Sketch** | [sketch.8020lab.com](https://sketch.8020lab.com/) | Flowcharts, decision diamonds, right-angle auto-routing, animated path playback, Save as file and Open a file, PNG and SVG exports that reopen as the drawing, Mermaid flowcharts out and in | [`/llms.txt`](https://sketch.8020lab.com/llms.txt) · `window.sketch` · `#d=` |
| **Mindmap** | [mindmap.8020lab.com](https://mindmap.8020lab.com/) | Radial, tree, org, and flowchart layouts, outline paste, `#brand=` palette extraction, Save as file and Open a file, OPML and Markdown out and in, Mermaid flowcharts in, PNG and SVG exports that reopen as the map | [`/llms.txt`](https://mindmap.8020lab.com/llms.txt) · `window.mindmap` · `#d=` |
| **Healthcare Glossary** | `./healthcare-glossary/` *(ready to deploy)* | 45-term plain-English symptom search glossary covering CARC/RARC denial codes, Group Codes, X12 5010, FHIR R4 / Da Vinci, and payer tactics, with inline SVG claim flows | `./healthcare-glossary/llms.txt` · `window.glossary` · `#q=` |

---

## Deploy on Your Own Subdomain in 5 Minutes (Cloudflare Pages)

No database, no build step, no API keys, and **$0/month** on Cloudflare Pages' free tier.

### Option A: CLI (`wrangler`)

```bash
# 1. Authenticate once with Cloudflare
npx wrangler login

# 2. Deploy any (or all) of the five folders
npx wrangler pages deploy ./bpmn       --project-name my-bpmn
npx wrangler pages deploy ./gantt      --project-name my-gantt
npx wrangler pages deploy ./texteditor --project-name my-texteditor
npx wrangler pages deploy ./sketch     --project-name my-sketch
npx wrangler pages deploy ./mindmap    --project-name my-mindmap
```

### Option B: Cloudflare Dashboard (Drag & Drop)

1. Go to **Cloudflare Dashboard → Workers & Pages → Create → Pages → Direct Upload**.
2. Upload the `bpmn/`, `gantt/`, `texteditor/`, `sketch/`, or `mindmap/` folder directly (each folder already includes `index.html`, `llms.txt`, `_headers`, and `404.html`).
3. Open **Custom domains → Set up a custom domain** and add:
   - `bpmn.yourdomain.com`
   - `gantt.yourdomain.com`
   - `texteditor.yourdomain.com`
   - `sketch.yourdomain.com`
   - `mindmap.yourdomain.com`
4. If your DNS is hosted outside Cloudflare, add the `CNAME` record Cloudflare shows (pointing `<subdomain>` → `<project>.pages.dev`). HTTPS certificates issue automatically.

> **Other static hosts (Netlify, Vercel, GitHub Pages, S3/CloudFront, Nginx):** Copy the headers from `_headers` into your host's response-header config so the browser enforces `connect-src 'none'`, `form-action 'none'` and `X-Frame-Options: DENY`. A host that cannot set response headers serves the pages without that protection.

---

## Custom Brand Theming (Mindmap)

Mindmap includes built-in brand color extraction and contrast-safe palette generation:

- Open **Brand Colors Setup** in the side panel and paste your website CSS, SVG logo, Tailwind tokens, or hex codes (`mindmap.extractColors(css)`).
- Or link directly to a pre-branded map via `#brand=<base64url JSON>`:
  ```json
  { "name": "Acme", "mode": "auto", "style": "soft", "paper": "#ffffff", "card": "#ffffff", "ink": "#141413", "root": "#1f5f4a", "a2": "#1f3fae", "branches": ["#1f5f4a", "#1f3fae", "#a3331f"] }
  ```

---

## Optional Cross-Tool Switcher Menu (BPMN, Gantt, Sketch, Mindmap & TextEditor)

Each tool ships standalone (`<script id="app-tools" type="application/json">[]</script>` in `<head>`), so single-tool deployments show a plain static brand label with zero outbound links.

If you host two or more tools on your own subdomains, replace `[]` inside `<script id="app-tools" type="application/json">` near the top of each `index.html` with your deployed tools:

```html
<script id="app-tools" type="application/json">{"label":"Acme Tools","hosts":[".acme.com"],"tools":[{"id":"sketch","name":"Sketch","desc":"Flow diagrams","url":"https://sketch.acme.com/"},{"id":"mindmap","name":"Mindmap","desc":"Mind maps & outlines","url":"https://mindmap.acme.com/"},{"id":"bpmn","name":"BPMN","desc":"BPMN 2.0 processes","url":"https://bpmn.acme.com/"},{"id":"gantt","name":"Gantt","desc":"WBS, CPM & MS Project XML","url":"https://gantt.acme.com/"},{"id":"texteditor","name":"TextEditor","desc":"Large files, CSV & regex","url":"https://texteditor.acme.com/"}]}</script>
```

- **Auto-hide:** fewer than 2 valid tools, a non-matching host, or an embedded `<iframe>` automatically degrades the switcher back to a static label.
- **Built-in icons:** `sketch`, `mindmap`, `bpmn`, `gantt`, and `texteditor` have built-in icons; any custom `id` uses a generic tile icon.
- **Strict CSP safe:** the config is inline JSON (no network `fetch` required), and only `https://`, `http://`, or relative `/` URLs are accepted.

---

## Security & Privacy Model (Zero Login, Zero Backend)

Having **no login and no server database** makes cross-user privacy strictly stronger than cloud tools:

- **Cross-user isolation:** Nothing is ever uploaded. Documents, diagrams, and mind maps exist only in each visitor's own browser (`localStorage` + page memory), isolated per origin by the browser's Same-Origin Policy, and in the files a visitor chooses to save to their own computer.
- **Browser-enforced network block (`_headers`):** Every tool ships with:
  ```text
  Content-Security-Policy: default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'
  X-Frame-Options: DENY
  Cross-Origin-Opener-Policy: same-origin
  Referrer-Policy: no-referrer
  X-Content-Type-Options: nosniff
  ```
  Any security reviewer can verify in Chrome DevTools → **Network** & **Headers** that `connect-src 'none'` causes the browser itself to block `fetch`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, and `EventSource`, that `default-src 'none'` blocks images, scripts, style sheets, frames, and fonts from any other site, and that `form-action 'none'` blocks form posts. A response header cannot stop a visitor from following a link to another site.
- **Stateless `#d=` share links are bearer links:** When a user clicks **Share link**, the document is base64url-encoded in the URL `#hash`. Hashes are never sent to the server in HTTP requests, **but** anyone who receives the link (via Slack, email, or browser history) can read its contents, and there is no server-side revocation.
- **Shared computers:** Data saved in `localStorage` stays in that browser profile until cleared. On shared or kiosk computers, use a private/incognito window or clear browser storage when done.
- **Cookie hygiene for SaaS teams:** If your main SaaS app sets session cookies, scope them to `app.yourdomain.com` (not wildcard `Domain=.yourdomain.com`) so static utility subdomains never receive authentication cookies.

---

## AI Tool Usage (`/llms.txt`)

Every tool serves a plain-text specification at `/llms.txt`:
- **With browser automation:** call `window.bpmn.load(...)`, `window.sketch.load(...)`, `window.mindmap.load(...)`, or `window.textEditor` to render a full process/diagram/map/document in one call.
- **Without a browser:** encode the JSON payload as UTF-8 base64url and hand the user `https://<subdomain>/#d=<payload>`.
- **As files:** each tool saves and reopens its own JSON file (`.bpmn.json`, `.sketch.json`, `.mindmap.json`, `.texteditor.json`); BPMN also exports and imports standard BPMN 2.0 XML (`.bpmn`); BPMN, Sketch, and Mindmap also open a Mermaid flowchart (`.mmd`). The formats are in each `/llms.txt`.

---

## Attribution, Support & Done-For-You Setup

Licensed under **MIT**: free to self-host, customize, and deploy commercially. Optional Cloudflare Pages config templates live under `wrangler/` (kept outside the published static folders so `wrangler.toml` is never uploaded to public URLs).

- **Support boundary:** Provided as-is under MIT with no SLA. Focused bug reports with a minimal repro and small pull requests are welcome; feature requests are triaged as time permits.
- **Done-for-you setup:** Want a custom-branded suite deployed on your domain (custom presets, logo, brand palette, or internal MCP companion)? Write to **hello@8020lab.com** or visit **[8020lab.com](https://8020lab.com/)**.
