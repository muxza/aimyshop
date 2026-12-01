# AIMYSHOP Skill

**An agent skill that runs a cross-border storefront end to end — not just writes copy.**

[![version](https://img.shields.io/badge/version-6.0.0-orange)](changelog/v6-release.md)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](INSTALL.md)
[![apis](https://img.shields.io/badge/documented%20APIs-709-informational)](docs/api-index.md)
[![modules](https://img.shields.io/badge/backend%20modules-99-informational)](docs/capabilities.json)

English · **[简体中文](README.zh-CN.md)**

![AIMYSHOP Skill](assets/banner.jpg)

---

## Why this repo exists

Most "e-commerce AI agents" stop at the copy: they write product descriptions, then hand you a
checklist. The hard part was never the text — it is everything after it: 500 SKUs × 5 languages,
theme builds, structured data, `llms.txt`, shipping rules, order lookups, and a backend that will
happily delete a collection if the model guesses an endpoint.

This skill is the opposite bet:

| Problem with generic agents | What this skill does instead |
| --- | --- |
| Invents API paths, gets `404` / half-applied writes | **709 documented endpoints / 99 modules**, reachable only through a doc router (`api-doc.js`) — an endpoint that is not in the index cannot be called |
| Reads a 20 MB manual into context and drowns | **3-layer docs**: `SKILL.md` → feature `index.md` → detail file, loaded on demand |
| Deletes / publishes / resets on a guess | **Two-phase confirmation**: the first call returns `NEED_CONFIRM`; a 10-minute, single-use challenge bound to session + store + request body is required |
| Marks work "done" without looking | **Real-browser acceptance** for theme work: PC / tablet / mobile, actual Chrome, real load and interaction — headless screenshots do not count |
| Leaks credentials into shell history and logs | Tokens and API keys only via **stdin / restricted file / env**, never as CLI arguments |

---

## Live demo

A real storefront this skill built, seeded and keeps: **<https://5172bbaa85.aimyshop.com/>**
— 15 fabric SKUs, 4 collections, English, USD, half-metre cuts.

Three things are worth a look, because they are the point:

- **`/llms.txt`** and **`/capi/geo/product/info?handle=…`** — the machine-readable layer. An assistant
  reads JSON here instead of scraping HTML.
- **Home page head** — one `<h1>`, a real `<title>` and description, and `WebSite` + `SearchAction` JSON-LD.
- **Product pages** — generated GEO fields: summary, key features, FAQ, search terms, each one traceable
  to that product's own copy.

| Desktop | Mobile |
| --- | --- |
| ![Demo store, desktop view](assets/demo/desktop.jpg) | ![Demo store, mobile view](assets/demo/mobile.jpg) |

![Product page with generated GEO data](assets/demo/product.jpg)

No admin URL and no token live in this repository — the demo is public and read-only.

---

## What you can hand to the agent

Each line below is a single prompt to Claude Code, Codex, or any host that reads `SKILL.md`:

- *"Bind this store, then list the 30 best-selling products with their current SEO title."*
- *"Import this 500-row XLSX, report what will be created, and wait for my confirmation."*
- *"Rebuild the home page for a furniture store, then check it on PC, tablet and phone."*
- *"Rewrite these 40 product descriptions with real specs and add FAQ — no marketing fluff."*
- *"Give every product, collection, page and blog post a GEO score, then fix the bottom 20."*
- *"Generate the panel images for this collection from the real product photos, then compress to WebP."*
- *"Set up zone-based shipping for DE/FR/UK and verify the checkout totals."*

---

## Install (60 seconds)

```bash
# Claude Code
git clone https://github.com/muxza/aimyshop.git ~/.claude/skills/aimyshop-skill

# Codex / other hosts that discover SKILL.md
git clone https://github.com/muxza/aimyshop.git ~/.codex/skills/aimyshop-skill

cd ~/.claude/skills/aimyshop-skill
npm ci --omit=dev          # only native dependency: @resvg/resvg-js (SVG → image)
node scripts/base/env-check.js
```

Then bind your store — the token goes in through **stdin**, never through `argv`:

```bash
printf '%s' "$AIMYSHOP_TOKEN" | node scripts/base/save-config.js "https://your-store.com/apimanager666" --token-stdin
node scripts/base/preflight-check.js     # code 200 → ready
```

Now just talk to your agent: *"这家店现在有哪些商品？"*

> **You need an AIMYSHOP store.** This skill drives the AIMYSHOP SaaS backend
> (`/apimanager666`). The repo is the *client*; the service itself is not included.
> No store yet? [Create one at aimyshop.com](https://www.aimyshop.com/) — 30-day trial, no credit card.
> Then take the API token from the store admin and bind it above.

---

## What's inside

| Area | Coverage |
| --- | --- |
| Catalog | products, variants, attributes, tags, groups, FAQs, reviews, related items, bulk import (CSV / XLSX / ODS), image sets |
| Merchandising | collections, sorting, collection ads, group buy, seckill, coupons, rebates, wholesale, B2B inquiry sheets |
| Storefront | DIY pages, theme install / build / publish, menus, popups, notice bars, festival decorations |
| **GEO** | semantic summaries, categories, key features, FAQ, retrieval terms and scores for 5 entity types; `llms.txt`; public `/capi/geo/*` endpoints |
| Orders & ops | orders, invoices, remarks, shipping zones and rules, tax, payment, refunds, customer & VIP tiers |
| Infrastructure | multi-language / multi-currency, SEO, sitemap, redirects, Typesense search, CDN & storage, webhooks, 160+ plugins |
| Media | uploads, WebP conversion, AI image generation with real product photos as reference |

Everything is described in the repo: `docs/` is the manual the agent reads, `scripts/` is what it runs.

---

## Coming from Shopify?

AIMYSHOP is Shopify-shaped on purpose — same concepts, same theme layout, same template language — with one
difference that matters here: **the entire admin is an API, so an agent can actually operate it.**

- **Products** — import a Shopify product export CSV as-is (`detect-shopify-csv.js` → `import-shopify-csv.js`;
  multi-row variants and image-only rows are grouped by `handle`), or pull the data straight from a live store
  through the `shopify` plugin with an Admin API token (GraphQL is the way now; REST still works for legacy apps).
  Sync covers products, collections, blog collections, articles and custom pages, **with their relations preserved**.
- **Themes** — the theme tree is the Shopify one (`layout/`, `templates/`, `sections/`, `snippets/`, `assets/`,
  `config/settings_data.json`), the templating language is Liquid, and section schemas accept Shopify aliases
  (`image_picker`, `collection`, `page`, `link_list`). A Shopify theme's sections can be ported and rebuilt here —
  by hand, or by the agent, with the skill's browser acceptance as the pass/fail gate.
- **The one deviation that bites** — in the new architecture `section.blocks` is an object: iterate
  `section.block_order` and index `section.blocks[key]`, not Shopify's `{% for block in section.blocks %}`.
  The theme rules encode this, so ported markup gets flagged instead of silently rendering empty.
- **SEO** — keep old paths alive with the URL-redirect module, then let the GEO pass regrade every entity.

What this is **not**: a one-click theme importer, and checkout is not theme-editable (same as Shopify's hosted
checkout). It is a port-and-rebuild path — which is exactly the part an agent is good at.

---

## The GEO part, in one paragraph

AI answer engines now take the click before it happens. Being *ranked* is no longer the same as being
*quoted*. This skill turns each entity (product, collection, page, blog collection, blog article) into
machine-readable facts — specs, constraints, real FAQ, retrieval terms — scores it, and maintains
`llms.txt` plus open `/capi/geo/*` read endpoints, so an assistant can find, parse, and cite the store.

```text
"高品质、便携的折叠桌"                        →  广告语，AI 无法引用
"60 秒展开 · 承重 50kg · 收纳厚度 8cm"        →  事实，AI 可以直接回答
```

---

## How it stays safe

- `api-call.js` validates parameters by default; every `danger` / `need_permit` endpoint is gated.
- Destructive calls return `NEED_CONFIRM` and exit `4`; confirmation is bound to *session + store
  binding + endpoint + request body hash*, expires in 10 minutes, and is single-use.
- A timeout is treated as **unknown**, not failed: read back first, never blind-replay.
- No telemetry. No third-party analytics. Nothing phones home.
- Runtime artifacts go to `<OS temp>/aimyshop-skill/sessions/<id>/`, never inside the skill.

---

## Works with

| Host | Status |
| --- | --- |
| Claude Code | ✅ `~/.claude/skills/aimyshop-skill` |
| Codex CLI | ✅ `~/.codex/skills/aimyshop-skill` |
| Cursor / other `SKILL.md` hosts | ✅ with `AIMYSHOP_SESSION` set |
| Any MCP-less agent | ✅ plain Node CLIs, JSON output |

Native image generation and real-browser acceptance are used **only when the host actually has them** —
the skill probes capability and reports what is missing instead of pretending.

---

## Repository map

```text
SKILL.md                 # layer 1: entry + global rules
docs/                    # layer 2/3: feature routers + detail docs + API index
scripts/base/            # config, preflight, runtime paths, confirmations, release checks
scripts/proxy/           # api-doc.js (router) + api-call.js (validated caller)
scripts/{product,theme,geo,builder,...}/  # feature workflows
changelog/               # per-area change log
INSTALL.md               # runtime matrix, sessions, dependency notes
```

---

## FAQ

**Is the backend open source?** No. The skill is the client; AIMYSHOP is a hosted SaaS.
**Do I need Python?** Only for the image pipeline (WebP + Pillow) and XLSX import (pandas).
**Do I need a real browser?** For theme acceptance, yes — that is deliberate.
**Can I use it for B2B?** Yes; `shop_type` 20 (B2B) is a first-class path, not a fork.

---

## Contributing

Issues and PRs are welcome — especially host adapters, doc translations, and GEO scoring ideas.
Start with `CONTRIBUTING.md`, run `npm test` before opening a PR.

MIT licensed. "AIMYSHOP" is a trademark of its owner; the license covers this repository's code and docs.
