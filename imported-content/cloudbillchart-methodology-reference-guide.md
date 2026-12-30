---
description: "See real monthly cloud TCO across hyperscalers and value VPS hosts—factoring in internet egress bandwidth, static IPv4, block storage, managed Postgres"
---

# CloudBillChart Methodology & Reference Guide

CloudBillChart exposes the real monthly infrastructure bill hidden behind headline vCPU prices. DevOps engineers, startups, and self-hosters can compare AWS, GCP, Azure, Hetzner, Netcup, OVHcloud, RackNerd, DigitalOcean, and managed database providers side by side—with bandwidth egress overages, static IPv4 fees, NVMe storage, domain renewal curves, and proxy per-GB rates modeled transparently.

## Key Scope & Highlights

- Hyperscaler vs. value VPS monthly TCO calculator including egress and IPv4 fees
- Managed Postgres, block storage, and object storage bandwidth comparisons
- Domain registrar registration and multi-year renewal price benchmarks
- Residential and datacenter proxy per-GB effective rate comparison

## Methodology & FAQ Topics

- Methodology: how CloudBillChart ingests multi-region compute, managed Postgres, object storage, proxy, and domain registrar rates (ERP Live APIs + verified rate cards, ECB FX reference rates dated 2026-12-21)
- Data dictionary: cloud_pricing_catalog (updated 2026-12-22), proxies_catalog (updated 2026-12-18, 8 rotating + 4 static ISP providers), domains_catalog (updated 2026-12-16, 8 registrars x 8 TLDs)
- FAQ: how internet egress bandwidth and static IPv4 fees change the real monthly bill vs. headline vCPU pricing; when value VPS beats a hyperscaler; how domain renewal curves differ from Year-1 promos
- Outbound canonical link: https://cloudbillchart.com/ (summary + deep link only, no dataset dump)

## Data Sources & Attribution

- **Intended audience**: DevOps engineers, indie developers, SaaS CTOs, and self-hosting enthusiasts

---

*Explore the live interactive calculator & full verified dataset on [CloudBillChart](https://cloudbillchart.com).*
