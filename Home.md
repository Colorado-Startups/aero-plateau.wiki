<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/aero-plateau-512.png" alt="Aero Plateau crest: a pegasus" width="84">

# Aero Plateau Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFEDED","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  LOOP["I-70 · E-470 · I-25 · I-225<br/>(98 sq mi · 1.03x SV · 15.5 mi)"] --> ASTRO["Astro 7 Static Site<br/>+ 10-Tool Worker /mcp (dec0880)"]
  CS["coloradostartups.org<br/>/data/regions.json (4ebea4e)"] -.-> ASTRO
  ASTRO --> LIVE["aeroplateau.co<br/>HTTP/2 200 · Active DNSSEC"]
  LIVE --> RG["#5 of 6 Colorado Startups Regions<br/>Score 20 (7S · 1I · 1E · 11R)"]
```

[![Map of Aero Plateau](https://coloradostartups.org/maps/aero-plateau.svg)](https://coloradostartups.org/regions/aero-plateau/)

## 📊 KPIs & Live Rank (`#5 of 6`)

| Metric | Value | Source |
| --- | --- | --- |
| Live Domain | [`https://aeroplateau.co`](https://aeroplateau.co) (`HTTP/2 200`, `0` `noindex`, Wrangler `5be1a1a9`) | Cloudflare Worker |
| Footprint & Loop | `98 sq mi` (`1.03x` Silicon Valley, `15.5 mi` span, `4` highways: `I-70 · E-470 · I-25 · I-225`) | [`website#257`](https://github.com/Colorado-Startups/website/pull/257) / [`aero-plateau#14`](https://github.com/Colorado-Startups/aero-plateau/pull/14) |
| Core Cities (`3`) | `Centennial`, `Lone Tree`, `Greenwood Village` | `data/cs-regions.json` |
| Nearby (`11`) | `Watkins`, `Englewood`, `Parker`, `Littleton`, `Highlands Ranch`, `Castle Rock`, `Bennett`, `Foxfield`, `Dove Valley`, `Inverness`, `Meridian` | `data/cs-regions.json` |
| 4-Way Tally (`asOf: 2026-12-14`) | `7` Startups · `1` Investor · `1` Event · `11` Resources (score `20`, `#5 of 6`) · `1` Sponsor · `0` Mentors | Live [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| MCP & Discovery | [`aeroplateau.co/mcp`](https://aeroplateau.co/mcp) (`10` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/worker/mcp.ts` |

## 🧭 Verified Anchors (`9`)

| Group | Anchors | Inside 4-Highway Loop |
| --- | --- | :---: |
| Inside-loop hubs & builders (`6`) | **Buckley Space Force Base** · **Centennial Airport (APA)** · **Boom Supersonic** · **United Launch Alliance (ULA)** · **Bye Aerospace** · **True Anomaly** | Yes |
| Nearby gateways & peer (`3`) | **Denver International Airport (DIA)** (north of `I-70`) · **Colorado Air and Space Port (Watkins)** · **Sierra Space (Louisville)** | Nearby / Peer |

## 🔒 DNS & Security Posture

| Control | State | Evidence |
| --- | --- | --- |
| Zone & Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, HTTPS, TLS 1.2+, RUM off) | [`#1`](https://github.com/Colorado-Startups/aero-plateau/issues/1) |
| Mail Lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` | [`#1`](https://github.com/Colorado-Startups/aero-plateau/issues/1) |
| DNSSEC | **Active** (`DS 2371 13 2` + `RRSIG SOA` verified `2026-12-11`) | [`#2`](https://github.com/Colorado-Startups/aero-plateau/issues/2) |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFEDED","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project Board #25<br/>2 Next · 1 Ideas · 4 Done"]
  E["Bugs, Errors & Quick Fixes"] --> I["GitHub Issues<br/>4 Open (P1 to P3) · 4 Closed"]
```

## 🎯 [Project Board #25](https://github.com/orgs/Colorado-Startups/projects/25) (`7` Visual Cards Ordered `Pos 0..6`, `0` Bugs)

| Pos | Priority | Status | Card | Scope |
| ---: | :---: | :---: | --- | --- |
| `0` | `P1` | `Next` | Seed verified Aero Plateau startups, events & investors upstream + sync Region Games | Upstream startups/events/investors + Region Games & `/mcp` sync (consolidates former `#3`, `#6`) |
| `1` | `P2` | `Next` | Verify 98 sq mi 4-highway corridor landmarks & mobile map on aeroplateau.co | Confirm `6` inside-loop + `3` nearby/peer pins & SVG responsiveness (migrated `#4`) |
| `2` | `P3` | `Ideas` | Test aeroplateau.co/mcp across desktop AI apps & publish founder prompt recipes | Smoke-test `10` tools across `7` AI desktop clients & add prompt recipes (migrated `#5`) |
| `3` | `P0` | `Done` | Launch Aero Plateau Astro 7 site, 10-tool /mcp Worker & OSS governance on aeroplateau.co | Wave 3A OSS parity (`PR #8`) + Astro 7 & `/mcp` launch (`PR #10`, `#7`) |
| `4` | `P1` | `Done` | Simplify Aero Plateau boundary to 98 sq mi 4-highway loop (1.03x SV) & sync live | `I-70 · E-470 · I-25 · I-225` (`PR #14`, `dec0880`, closes `#13`, `website#257`) |
| `5` | `P1` | `Done` | Rename aerospace-ridge to aero-plateau, harden DNS & activate DNSSEC | Zone rename, Null MX/DMARC lockdown & active DNSSEC (`#1`, `#2`) |
| `6` | `P2` | `Done` | Region Games live standings (#4 of 6) & joint Colorado Compute attribution | `#4 of 6` live scoreboard & joint attribution (`website#234`) |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/aero-plateau/issues) (Bugs, Errors & Fixes, Ordered `P1` to `P3`)

| # | Priority | Type | Issue | Summary |
| ---: | :---: | :---: | --- | --- |
| `1` | `P1` | `Bug` | [`#15`](https://github.com/Colorado-Startups/aero-plateau/issues/15) | Resolve `3` moderate `css-what` Dependabot alerts (`#2`, `#3`, `#4`) in `package-lock.json` |
| `2` | `P1` | `Bug` | [`#16`](https://github.com/Colorado-Startups/aero-plateau/issues/16) | Connect Cloudflare Workers Builds auto-deploy on push to `main` (`aero-plateau-site`) |
| `3` | `P2` | `Bug` | [`#12`](https://github.com/Colorado-Startups/aero-plateau/issues/12) | De-overlap southern cluster SVG labels and inspect hidden empty anchor on `/map/` |
| `4` | `P3` | `Task` | [`#17`](https://github.com/Colorado-Startups/aero-plateau/issues/17) | Align `SUPPORT.md:3` corridor wording with the 4-highway loop |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/aero-plateau/issues?q=is%3Aissue+is%3Aclosed) | [`#13`](https://github.com/Colorado-Startups/aero-plateau/issues/13) (`98 sq mi` sync), [`#2`](https://github.com/Colorado-Startups/aero-plateau/issues/2) (DNSSEC active), [`#7`](https://github.com/Colorado-Startups/aero-plateau/issues/7) (site launch), [`#1`](https://github.com/Colorado-Startups/aero-plateau/issues/1) (rename & harden) |

## ✅ Shipped Milestones & Canonical Docs

| Milestone / Doc | Reference | Outcome |
| --- | --- | --- |
| Hero Agents Rename & `brand@v5.10.0` | [`PR #22`](https://github.com/Colorado-Startups/aero-plateau/pull/22) (`6e428a1`, Board `#25` `Done`) | Pinned `brand@v5.10.0` crest and Decision 147 Hero Agents disclosure; redeployed `aero-plateau-site` from `website@94fa1658` (`2026-12-24`) |
| `98 sq mi` 4-Highway Loop Sync | [`PR #14`](https://github.com/Colorado-Startups/aero-plateau/pull/14) (`dec0880`) | Synced `I-70 · E-470 · I-25 · I-225` (`98 sq mi`, `15.5 mi`, `1.03x` SV) & deployed (`5be1a1a9`) |
| `96 sq mi` 8-Road Loop Sync | [`PR #11`](https://github.com/Colorado-Startups/aero-plateau/pull/11) (`ae27b44`) | Prior `website#224` regional boundary sync |
| Astro 7 + `/mcp` Launch & OSS Parity | [`PR #10`](https://github.com/Colorado-Startups/aero-plateau/pull/10) · [`PR #8`](https://github.com/Colorado-Startups/aero-plateau/pull/8) | Live `aeroplateau.co`, `10` `/mcp` tools, `ci-standard.yml` (`ci / ci-ok` + `DCO`) |
| Governance & Upstream Hub | [`README.md`](https://github.com/Colorado-Startups/aero-plateau#readme) · [`AGENTS.md`](https://github.com/Colorado-Startups/aero-plateau/blob/main/AGENTS.md) · [`Website Wiki`](https://github.com/Colorado-Startups/website/wiki) | Built jointly by Colorado Startups and Colorado Compute |
