<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/aero-plateau-512.png" alt="Aero Plateau crest: a pegasus" width="96">

# Aero Plateau Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#FFEDED","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  CORR["DEN & CASP (Watkins)<br/>-> Buckley SFB -> Centennial (APA)"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> CORR
  ASTRO --> DOM["aeroplateau.co<br/>HTTP/2 200"]
  DOM --> NET["#4 of 6 Colorado Startups Places"]
```

[![Map of Aero Plateau](https://coloradostartups.org/maps/aero-plateau.svg)](https://coloradostartups.org/regions/aero-plateau/)

## 📊 KPIs & Live Rank (`#4 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://aeroplateau.co`](https://aeroplateau.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Footprint & Loop | `96 sq mi` (`1.01x` SV, `24.1 mi` span, `8` roads: `S Buckley/Airport Blvd · Peña Blvd · E 72nd/Jackson Gap · Imboden Rd · E 56th Ave · E-470 · I-25 · Arapahoe Rd`) | `website#224` / `aero-plateau#11` |
| Core & Nearby Cities | Core: `Centennial`, `Lone Tree`, `Greenwood Village` · Nearby: `Watkins`, `Englewood`, `Parker`, `Littleton`, `Highlands Ranch`, `Castle Rock` | `data/cs-regions.json` |
| 4-Way Tally | `6` Startups · `0` Investors · `2` Events · `5` Resources (`13` score) | Live `/data/cs-regions.json` |
| MCP & Discovery | [`aeroplateau.co/mcp`](https://aeroplateau.co/mcp) (10 tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/worker/mcp.ts` |

## 🧭 Verified Anchors

| Group | Anchors |
|---|---|
| Aviation & spaceports | Denver International Airport (DEN); Colorado Air and Space Port (CASP, Watkins); Buckley Space Force Base; Centennial Airport (APA) |
| Aerospace builders | Boom Supersonic; United Launch Alliance (ULA); True Anomaly; Sierra Space; Bye Aerospace |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS window ([`#2`](https://github.com/Colorado-Startups/aero-plateau/issues/2)) |

## 🎯 Project Board (`#25`)

| Priority | Status | Item | Scope |
|---|---|---|---|
| `P2` | `Next` | [`#12`](https://github.com/Colorado-Startups/aero-plateau/issues/12) | De-overlap southern cluster SVG labels and inspect hidden empty anchor |
| `P2` | `Next` | [`#2`](https://github.com/Colorado-Startups/aero-plateau/issues/2), [`#3`](https://github.com/Colorado-Startups/aero-plateau/issues/3), [`#4`](https://github.com/Colorado-Startups/aero-plateau/issues/4) | Auto-DNSSEC active check, local anchors, SV-scale landmark checks |
| `P3` | `Ideas` | [`#5`](https://github.com/Colorado-Startups/aero-plateau/issues/5), [`#6`](https://github.com/Colorado-Startups/aero-plateau/issues/6) | Test `/mcp` in desktop AI apps; add local startup events & investors |
| `P0`/`P1` | `Done` | [`#7`](https://github.com/Colorado-Startups/aero-plateau/issues/7) / [`#8`](https://github.com/Colorado-Startups/aero-plateau/pull/8) / [`#10`](https://github.com/Colorado-Startups/aero-plateau/pull/10) / [`#11`](https://github.com/Colorado-Startups/aero-plateau/pull/11) / [`#1`](https://github.com/Colorado-Startups/aero-plateau/issues/1) | Live `aeroplateau.co` launch + 8-road `96 sq mi` sync + Wave 3A OSS parity |
| Board | Live | [`Project #25`](https://github.com/orgs/Colorado-Startups/projects/25) | Complete prioritized backlog |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Aero Plateau` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #25`](https://github.com/orgs/Colorado-Startups/projects/25) |
| Co-Brand & Site | `aeroplateau.co` synchronized with `/regions/aero-plateau/` | [Issues](https://github.com/Colorado-Startups/aero-plateau/issues) |
