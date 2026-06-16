# OilFlow Physical-Commodity Tradability Matrix (open dataset)

**Version:** 1.0 · **License:** CC-BY-4.0 · **Source:** https://oilflow.us/regulatory

A compiled, machine-readable reference of **private-party tradability** for physical
petroleum products (crude, refined, LPG, LNG, bitumen) across 235 jurisdictions
(818 country/product rows). For each pair it states whether private parties can
trade the product (`allowed` / `restricted` / `blocked`), the licence typically
required, and a short note.

## What this is — and is NOT
- It **is** a restatement of public regulatory positions, compiled by OilFlow Network.
- It is **NOT** legal advice, and **NOT** a clearance. Regulations change; always
  **verify with the named national regulator** before structuring a deal. Every row
  carries a `verify_with` reminder and a `reference_url` to the human-readable page.
- It contains **no** fraud, sanctions, or counterparty-risk data. OilFlow's fraud-cluster
  intelligence and sanctions screening are separate products and are not in this dataset.

## Attribution (required by CC-BY-4.0)
Cite **"OilFlow Network — Regulatory Matrix (https://oilflow.us/regulatory)"** in any
derivative. The full, continuously-updated matrix + a query API (per-pair licence and
payment-term detail) is the Regulatory Matrix API: https://oilflow.us/pricing

## Columns
`country_code, country, product, status, license_required, notes, reference_url, verify_with`

## Files
- `oilflow-regulatory-matrix.csv`
- `oilflow-regulatory-matrix.json`
