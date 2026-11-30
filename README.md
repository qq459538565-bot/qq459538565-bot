### Hi, I'm Tao Zhu

I'm the independent developer behind **LocalLedger Studio** and **RiskOps Lab**. Ignore the auto-generated `-bot` suffix on this GitHub handle — real human here, writing plain JavaScript and Node.js without a VC deck or a sales team.

Two stubborn beliefs sit behind everything I ship:

> **Financial files shouldn't be uploaded to random clouds, and vendor security claims should be checked against live DNS instead of marketing PDFs.**

---

### Live Free Tools & Open Research (No Signup, No Tracking)

| Project | What it does | Link |
| :--- | :--- | :--- |
| **AdPack HTML5** | Free 0-upload HTML5 Ad ZIP Validator (Google Ads 600 KB, IAB 150 KB, DV360, Adform, App Campaigns), free `clickTag` snippet generator & Figma pure-CSS banner plugin | [ZIP Validator](https://adpack.localledgerstudio.xyz/?utm_source=github) · [clickTag Generator](https://adpack.localledgerstudio.xyz/clicktag-generator?utm_source=github) · [60s Fix Video](https://www.youtube.com/watch?v=0h3jyBYSXgU) · [Free Figma Kit](https://www.figma.com/community/file/1707694370398236181) |
| **MailPack HTML** | Free 0-upload Gmail 102 KB + Dual-Outlook VML Preflight Checker, free bulletproof Outlook VML button generator & Figma-to-ESP (Klaviyo/Mailchimp/Braze/HubSpot) plugin | [Email Preflight](https://mailpack.localledgerstudio.xyz/?utm_source=github) · [Outlook VML Generator](https://mailpack.localledgerstudio.xyz/outlook-vml-button-generator?utm_source=github) · [VML Video](https://www.youtube.com/watch?v=4SNUDoHD3Ys) · [102KB Video](https://www.youtube.com/watch?v=czDaUdKVnFw) · [Free Figma Kit](https://www.figma.com/community/file/1707694387497252374) |
| **SpecPack Handoff** *(Demo)* | Offline archival HTML redline inspector + `DESIGN.md` / W3C `tokens.json` / Tailwind v4 `@theme` ZIP spec for air-gapped teams & Cursor/Claude Code | [Live 5-Screen Demo + ZIP](https://qq459538565-bot.github.io/riskops-mcp-suite/specpack/) |
| **BoothMapPack** *(Demo)* | Flat `$49/event` interactive mobile SVG floor plan compiler for 100-500 booth regional expos (10-sec CSV status updates, zero monthly SaaS) | [Live 144-Booth Mobile Demo](https://qq459538565-bot.github.io/riskops-mcp-suite/boothmap/) |
| **LocalLedger Studio** | Browser-local single-file workbenches: EInvoiceLocal (XRechnung / ZUGFeRD), CRAGuard (EU CRA SBOM), PropGuard, TradeGuard & YC DNS datasets | [www.localledgerstudio.xyz](https://www.localledgerstudio.xyz/?utm_source=github) |
| **RiskOps MCP Suite** | Zero-dependency Node.js stdio MCP server + free web portal (`audit_vendor_security`, SEC 8-K filings, Google OSV.dev CVEs, IEEE-754 quant math) | [Repo](https://github.com/qq459538565-bot/riskops-mcp-suite) · [Portal](https://qq459538565-bot.github.io/riskops-mcp-suite/) |
| **LocalLedger Bank PDF -> CSV** | Converts digital US/UK/EU (`1.234,56 €`, `DD.MM.YYYY`) & Amex bank PDFs to QuickBooks/Xero CSV inside your browser tab — works with Wi-Fi off | [Try Live Demo](https://qq459538565-bot.github.io/riskops-mcp-suite/bank-converter/index.html) |
| **TickTieLocal** | Offline audit PDF tick-and-tie matcher for solo CPAs and small firms who don't want a five-figure annual DataSnipper contract | [Try Live Demo](https://qq459538565-bot.github.io/riskops-mcp-suite/tick-tie/index.html) |
| **112-SaaS & 24-AI DNS Benchmark** | Weekly Cloudflare DoH audit of DMARC, SPF, CAA, MX & Vanta/Drata Trust Centers (open CSV & JSON, CC BY 4.0) | [Read Report](https://qq459538565-bot.github.io/riskops-mcp-suite/reports/state-of-saas-security-2026.html) |

---

### Hosted MCP Servers & Commercial JS SDKs

- **8 Pay-Per-Event Apify MCP Actors** ([apify.com/durative_hairstreak](https://apify.com/durative_hairstreak)) — batch & scheduled endpoints for SEC EDGAR Form 8-K risk signals, SaaS Statuspage SLA uptime math, bulk B2B vendor DNS/Trust Center audits, OSS supply-chain CVE + CISA KEV checks, KYB/OFAC sanctions screening, US/EU/UK GovCon contract awards, SaaS pricing/subprocessor diffs, and deterministic DCF/Kelly/Sharpe finance math.
- **LocalLedger-JS Bank Statement Parser SDK** ([Codester #76737](https://www.codester.com/items/76737/localledger-js-bank-statement-parser-sdk)) — zero-dependency ES module (`statementParser.mjs`, 10/10 passing `node --test` specs) for teams embedding offline bank PDF parsing into their own apps.
- **QuantCalc-JS Financial Analysis Widget** ([Codester #76738](https://www.codester.com/items/76738/quantcalc-js-financial-analysis-widget)) — drop-in 4-tab JS widget (5-yr DCF + 5×5 sensitivity grid, Sharpe/Sortino/Max Drawdown/VaR, Half-Kelly sizing, Loan & Newton-Raphson IRR).
- **TickTie-JS Invoice Reconciliation SDK** ([Codester #76885](https://www.codester.com/items/76885/ticktie-js-invoice-reconciliation-sdk)) — browser-local audit & invoice matching SDK.

---

### What I Won't Pretend These Tools Do

- **No camera-photo OCR.** LocalLedger reads native selectable-text PDFs straight from online banking portals. If you feed it a crooked phone photo of a paper statement, it flags `SCANNED_PDF_DETECTED` honestly instead of guessing digits.
- **No cloud accounts or forced subscriptions.** Local tools run in browser memory so client numbers never touch my servers. Hosted Apify Actors charge per event only when you run bulk jobs.
- **Public data only.** Every security and filing tool queries official public sources (`data.sec.gov`, Cloudflare DoH, Atlassian Statuspage JSON, Google OSV.dev, CISA KEV) — zero scraping behind logins, zero personal PII.

---

### Fixed-Scope Async Engineering Sprints (Zero Retainer Lock-In)

Need fast, verifiable technical execution inside your own GitHub / staging account?
- **Supabase RLS & Vibe-Code Pre-Launch Security Audit (`$149–$399` fixed)**: 15-point audit + multi-tenant RLS/Storage/Stripe webhook hardening PR for Lovable, Bolt, Cursor, and Next.js apps.
- **Zapier / Make -> n8n Workflow Migration (`$199–$499` fixed)**: Hardened n8n workflows with Error Trigger alerts, deduplication, and retry/backoff (send 1 Zap screenshot for a free 12h `.json` proof).
- **Agency Figma-to-Outlook Hybrid HTML & CM360 HTML5 Overflow (`$99–$299` fixed)**: Dual-Outlook VML, `<102KB` Gmail-safe email builds & `<150KB` clickTag-verified banner sets.

### Reach Me Directly

Found a bug in a validator, need a fixed-scope sprint, or want to test our Figma/browser tools?

- Email: [support@localledgerstudio.xyz](mailto:support@localledgerstudio.xyz)
- YouTube: [@RiskOpsRadar](https://www.youtube.com/@RiskOpsRadar) · Web: [localledgerstudio.xyz](https://www.localledgerstudio.xyz/) · [riskops-mcp-suite](https://qq459538565-bot.github.io/riskops-mcp-suite/)
