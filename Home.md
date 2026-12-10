<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.2/dist/crests/aero-plateau-512.png" alt="Aero Plateau crest: a pegasus" width="96">

# Aero Plateau Wiki

```mermaid
flowchart LR
  CORR["DEN & CASP (Watkins)<br/>-> Buckley SFB -> Centennial (APA)"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> CORR
  ASTRO --> DOM["aeroplateau.co (Wave 4E)"]
  DOM --> NET["#4 of 6 Colorado Startups Places"]
```

[![Colorado 6-region map](https://coloradostartups.org/maps/colorado.svg)](https://coloradostartups.org/regions/)

## 📊 KPIs & Rank (`#4 of 6`)

| Metric | Value | Source |
|---|---|---|
| Target Domain | `https://aeroplateau.co` (Wave 4E Astro 7 + Worker deploy) | Brand Decision `#125` |
| Place Loop Cities | Centennial, Lone Tree, Greenwood Village (`105 sq mi`, `1.11x` SV) | `website/data/geo` |
| Brand Towns | Centennial, Watkins, Littleton, Lone Tree (`Colorado High Plains plateau`) | Brand `v5.0.0-rc.2` |
| Baseline 4-Way Tally | `6` Startups · `0` Investors · `1` Event · `5` Resources (`12` total) | `coloradostartups.org` |

## 🧭 Architecture & Anchors

| Group | Verified anchors |
|---|---|
| Aviation & spaceports | Denver International Airport; Colorado Air and Space Port (FAA horizontal-launch spaceport); Buckley Space Force Base; Centennial Airport |
| Aerospace builders | Boom Supersonic; ULA HQ; True Anomaly; Sierra Space; Bye Aerospace |

## 🔒 DNS and Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS |

## 🎯 Issues & Project Board (`#25`)

| Priority | Item | State |
|---|---|---|
| `In Progress` | `#7` | Wave 3-A OSS/CI/Wiki parity (`#8` ready for merge) + Wave 4E `aeroplateau.co` Astro 7 & `/mcp` deploy |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Done` | `#1` | Rename (`aerospace-ridge` -> `aero-plateau`) & mail/DNS hardening |
| Board | [`Project #25`](https://github.com/orgs/Colorado-Startups/projects/25) | Complete history & backlog |
