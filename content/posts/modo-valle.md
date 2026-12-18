---
title: "I went through all 546 Spanish electricity retailers so you don't have to"
date: "2026-12-18"
description: "Switching electricity tariffs in Spain is a mess of hidden PDFs, mixed units, and lead forms. So I built Modo Valle, free open data and an MCP server for household tariffs."
---

Lately I've been really into home energy. Between solar panels, a home battery, an electric car, and Home Assistant automations shifting consumption to off-peak hours (horas valle), you start paying close attention to every kilowatt-hour.

That's when you hit the real problem: switching electricity tariffs in Spain is a huge pain, and half the time you don't even know what offers actually exist.

If you try to compare tariffs on your own, you run into the same friction everywhere. Comparison sites rank sponsored retailers first or ask for your phone number before showing real numbers. Retailer pages mix tax-included and pre-tax prices, hide the power term in footnotes, or tuck surplus compensation away inside a PDF. Smaller cooperatives and digital-only brands rarely show up at all, simply because they don't spend money on ads or affiliate commissions.

So I started [Modo Valle](https://modovalle.app), a free open-data project (CC BY 4.0) that collects Spain's household electricity retailers and tariffs in a clean, structured dataset, with a free MCP server so any AI assistant can query it directly.

## What's actually inside the CNMC census

In Spain, every electricity retailer has to register in the public CNMC census. On paper, that sounds like a neat starting point. Going through it one by one has been eye-opening.

There are 956 registered legal entities in the census: 410 are already deregistered and 546 are active. When you visit those 546 active websites looking for real household (2.0TD) tariffs, the picture gets messy quickly.

137 retailers actively sell to households with publicly visible prices (380+ tariffs so far), while another 168 sell to households without publishing straightforward prices online, only quote forms or calculators.

Units and labels are all over the place. Power terms show up in €/kW·day, €/kW·month, or €/kW·year, and you occasionally bump into typos like €/kWh/day, broken "#" buttons on tariff cards, or a "without taxes" toggle that still leaves optional services with VAT included.

Then there is the multi-brand twist. The CNMC census tracks legal entities (tax IDs), not consumer brands. Some brands share a license, like Chippio and Nordy both operating under Escandinava de Electricidad, S.L.U. Others outlive their original company: Pepeenergy's original legal entity deregistered in 2024, yet the brand is still live today under the license of Energía Colectiva, S.L. (Lucera).

No wonder nobody wants to switch tariffs. Even when you try to do the homework, the market makes it exhausting.

## Open data, verifiable, and ready for agents

I didn't want to build another comparison portal with lead forms. I wanted a reliable, open dataset that anyone, or any assistant, can check and trust.

Everything lives on GitHub in [ModoValle/data](https://github.com/ModoValle/data). Every retailer and tariff is a plain JSON file validated against JSON Schemas and an automated linter in CI. Each price keeps its published power unit, stores pre-tax figures where available (and marks when they were derived from tax-included tables), and records lock-in terms, mandatory fees, optional add-ons, and surplus compensation alongside direct links to the retailer's own public page or PDF.

Instead of opening twenty tabs and five PDFs, you can connect the free Modo Valle MCP server (`https://mcp.modovalle.app`) to your AI assistant and ask it to compare real tariffs against your actual consumption pattern.

## Still early

I'm still working through the long tail: mapping multi-brand white-labels, rechecking retailers without public tables, and keeping tariffs up to date as quarterly and annual price sheets roll over.

No commissions, no sales calls, no sponsored placements. Just open data on Spain's electricity market, so checking whether you're overpaying stops feeling like a chore.

You can check it out at [modovalle.app](https://modovalle.app) or explore the dataset at [github.com/ModoValle/data](https://github.com/ModoValle/data). If you spot a missing brand or an outdated tariff, issues and pull requests are very welcome.
