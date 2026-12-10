# ✈️ Aero Plateau Wiki

```mermaid
flowchart LR
  DEN["Denver International Airport"] --> CASP["Colorado Air and Space Port"]
  CASP --> BKB["Buckley Space Force Base and Aurora"]
  BKB --> APA["Centennial Airport"]
  APA --> DOM["aeroplateau.co"]
  classDef hub fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  class DEN,CASP,BKB,APA hub
  class DOM live
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Role | DEN and CASP through Aurora and Buckley Space Force Base to Centennial Airport |
| Focus | Aviation, supersonic, horizontal spaceflight, commercial aerospace |
| Landform | Colorado High Plains plateau |
| Live domain | `https://aeroplateau.co` |

## 🧭 Architecture and Anchors

| Group | Verified anchors |
| --- | --- |
| Aviation and spaceports | Denver International Airport; Colorado Air and Space Port, FAA horizontal-launch spaceport; Buckley Space Force Base; Centennial Airport |
| Aerospace | Boom Supersonic; ULA HQ; True Anomaly; Sierra Space; Bye Aerospace |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Cost | `$0` Free Cloudflare zone |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;` |
| Null DKIM | `*._domainkey` live |
| Transport | HTTPS on, TLS 1.2+, `www` 301, RUM off |
| Registrar | `email_verified: true` |
| DNSSEC | `pending`; automatic DS in 1 to 2 days |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | Work |
| --- | --- | --- |
| `Done/P1` | `#1` | Rename and hardening |
| `Next/P1` | scaffold | Astro site, map, claims register, keeper MCP |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Ideas/P2` | deploy | Workers Builds deploy with RUM off |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Project `#25` | https://github.com/orgs/Colorado-Startups/projects/25 |
| Repository | https://github.com/Colorado-Startups/aero-plateau |
| Live domain | https://aeroplateau.co |
