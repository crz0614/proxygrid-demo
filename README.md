# ProxyGrid Template

**A storefront, a customer dashboard and a reseller admin in one Next.js template.** Built for proxy providers, white-label resellers and the teams that launch proxy brands.

Launch a branded proxy business site, let customers generate endpoints and top up bandwidth, and manage pricing, promo codes and quotas from one admin panel.

## Live demo

| Page | URL |
| --- | --- |
| Marketing storefront | https://crz0614.github.io/proxygrid-demo/ |
| Customer dashboard | https://crz0614.github.io/proxygrid-demo/dashboard/ |
| Reseller admin | https://crz0614.github.io/proxygrid-demo/admin/ |

The demo runs on sample data stored in your browser. Balances, usage, orders and generated proxy credentials are not real.

## Preview

### Marketing storefront

![ProxyGrid marketing storefront](assets/marketing-desktop.png)

### Customer dashboard

![ProxyGrid customer dashboard](assets/dashboard-desktop.png)

### Reseller admin

![ProxyGrid reseller admin](assets/admin-desktop.png)

## What is included

### Marketing storefront
- Deep forest-green hero with an interactive endpoint builder: switch HTTP or SOCKS5, country and rotating or sticky sessions, and the proxy string and curl command update instantly.
- Product tabs for residential, static ISP and datacenter pools.
- GB pricing calculator with a bandwidth slider, monthly or pay-as-you-go billing and automatic volume discounts.
- Searchable global coverage table with region filters.
- Code examples for cURL, Python, Node.js and Go, plus an FAQ and a custom integration call to action.

### Customer dashboard
- Overview with balance, remaining bandwidth, active proxies, success rate and a usage chart.
- Bulk proxy generator with pool, country, format, rotation and count, plus copy, TXT and CSV export.
- Plans and top-up with GB bundles, custom amounts and promo codes.
- Orders and invoices with filters, search and downloadable receipts.
- Sub-users with GB quotas, pause and revoke.

### Reseller admin
- Edit price per GB for each volume tier and pick the featured tier.
- Create promo codes and switch them on or off.
- Review and adjust customer bandwidth quotas.

### Built for resale and customization
- Rebrand from one file: `src/config/brand.ts` holds the company name, domains, support email, pricing tiers, bundles, promo codes, pools and countries.
- A provider adapter interface (`src/lib/provider-adapter.ts`) keeps the dashboard independent of any single upstream API. The included mock adapter powers the demo.
- Static export, so it can be hosted on Vercel, Cloudflare Pages, Netlify, GitHub Pages or any static host.
- Responsive layout, scroll reveals and hover motion, with reduced-motion support.

## Tech stack

Next.js (App Router), React, TypeScript and Tailwind CSS v4.

## Get the Full Next.js + TypeScript Source Code

This repository is the public demo only. The full source code, including the marketing site, customer dashboard, reseller admin, brand config, provider adapter and commercial license, is sold separately.

**[Buy Full Source Code on Gumroad ($99 / $149)](https://ruozhu.gumroad.com/l/qznqoo)**

- **Standard License**: one brand or project, full source code.
- **Extended / Agency License**: unlimited client and reseller deployments.

## Custom white-label and integration

Need the template rebranded, connected to an upstream proxy provider API, or set up with Stripe or crypto checkout and deployed? Contact Vesper Chen at [chenruozhu0614@gmail.com](mailto:chenruozhu0614@gmail.com?subject=ProxyGrid%20custom%20integration).

---

Designed & Developed by Vesper Chen.
