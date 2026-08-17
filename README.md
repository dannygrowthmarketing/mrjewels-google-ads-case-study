<div align="center">

<img src="assets/hero.png" alt="MR Jewels Google Ads case study — ₹62.9 L spend, ₹2.82 Cr revenue, 4.48× blended ROAS" width="100%">

# MR Jewels — Google Ads Performance Review & Search Layer Restructure

**A 26-month e-commerce paid-search audit built from 1.58 million search-term rows**

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-View-d4af37?style=for-the-badge)](https://dannygrowthmarketing.github.io/mrjewels-google-ads-case-study/)
[![Channel](https://img.shields.io/badge/Channel-Google_Ads-4285F4?style=flat-square&logo=googleads&logoColor=white)](#)
[![Vertical](https://img.shields.io/badge/Vertical-E--commerce_Jewellery-9c5eee?style=flat-square)](#)
[![Market](https://img.shields.io/badge/Market-India-339c69?style=flat-square)](#)
[![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)](LICENSE)

**₹62.9 L spend · ₹2.82 Cr revenue · 4.48× blended ROAS · 8.6 lakh unique search terms**

</div>

---

## At a glance

| Metric | Value |
|---|---|
| Analysis window | 9 Jul 2024 – 17 Aug 2026 (26 months) |
| Media spend | **₹62,89,776** |
| Revenue (purchase conversion value) | **₹2,82,00,000** |
| Blended ROAS | **4.48×** |
| Purchases | 5,028 |
| Average order value | ₹5,609 |
| Impressions / clicks | 6.73 Cr / 10.80 L |
| Campaigns analysed | 30 |
| Search-term rows processed | **15,77,944** |
| Unique search terms | 8,60,452 |
| Data sources reconciled | 8 Google Ads exports |

---

## The business

MR Jewels is a Bengaluru jewellery retailer running a Shopify storefront alongside a single physical showroom on 100 Feet Road, Indiranagar. The catalogue is Indian fine-fashion jewellery — polki, kundan, jadau, meenakari, hasli, temple work, pearl and gemstone sets — at an average order value of roughly ₹5,600.

The account had been running for 26 months across 30 campaigns and four campaign types, scaling from zero delivery to over ₹7 lakh a month at peak. Nobody had ever reconciled it end to end.

---

## The question

> The account spends. It converts. Is the money in the right place?

Straightforward to ask, and unanswerable from the Google Ads UI alone — because the interface aggregates away the two things that decide the answer: **which queries actually convert**, and **which channel actually earns**.

---

## Method

Everything here comes from raw Google Ads exports, processed locally. No estimates, no modelled attribution.

| # | Source | Scale |
|---|---|---|
| 1 | Overview cards CSV bundle | 14 dashboards |
| 2 | **Search terms report (All time)** | **380 MB · 15,77,944 rows · UTF-16LE** |
| 3 | Landing page report (All time) | 21,295 URL rows → 4,188 unique pages |
| 4 | Asset groups report | 16 PMax asset groups incl. conversion value |
| 5 | Ad report | 40 ads across 4 ad types |
| 6 | Per store report | Local actions for the Indiranagar showroom |
| 7 | Monthly time series | 26 months |
| 8 | Conversions summary (goals) | Funnel + goal configuration state |

**Processing notes.** The search terms report was too large to open in Excel or Sheets — it was converted from UTF-16LE and aggregated in a single streaming pass in Python. Google's `Total:` summary rows were stripped before aggregation (they inflate totals by 4.6× if left in). Search terms were then clustered into intent buckets with an exclusive first-match rule, so no conversion is double-counted across themes.

**Reconciliation.** The three cost layers do not agree by default, and the difference is the finding:

```
Account total (all time)                 ₹62,89,776   100.0%
├── Visible at search-term level         ₹39,36,329    62.6%
├── "Other search terms" (Google-hidden) ₹16,63,213    26.4%
└── Demand Gen (reports no query data)   ₹ 6,30,049    10.0%
```

Every figure in this case study is stated against the layer it came from.

---

## Findings

### 1 — One channel earns ₹24 per rupee. The rest earn ₹2.74.

| Channel | Spend | % spend | Revenue | % revenue | ROAS |
|---|---|---|---|---|---|
| **Performance Max** | ₹5,09,273 | **8.1%** | ₹1,23,61,988 | **43.8%** | **24.27×** |
| All other channels | ₹57,80,503 | 91.9% | ₹1,58,38,012 | 56.2% | **2.74×** |
| Account | ₹62,89,776 | 100% | ₹2,82,00,000 | 100% | 4.48× |

Two asset groups inside a single PMax campaign produced ₹1.19 crore of the ₹1.24 crore.

### 2 — Budget and results point in opposite directions

| Campaign type | % of spend | % of conversions | CPA | Conv. rate |
|---|---|---|---|---|
| Shopping | **80.9%** | 63.3% | **₹1,145.53** | 0.62% |
| Demand Gen | 10.0% | 5.6% | ₹1,588.46 | 0.05% |
| Performance Max | 8.1% | 18.8% | ₹385.75 | 1.04% |
| **Search** | **1.0%** | 12.3% | **₹73.45** | **3.21%** |

Search converts at **15.6× better CPA** than Shopping, on **1/80th** of the budget. Search impression share sits below Google's 10% reporting threshold — meaning Auction Insights returns no data at all, and there is unclaimed inventory on queries the Shopping feed is already matching.

### 3 — 8.6 lakh search terms. 2,692 of them converted.

| Cut | Terms | Share |
|---|---|---|
| Unique search terms | 8,60,452 | 100% |
| **Terms with ≥1 conversion** | **2,692** | **0.31%** |
| Terms with spend and zero conversions | 1,13,752 | ₹25,90,595 — **65.8% of term-level spend** |
| Terms with impressions and zero clicks | 7,44,014 | 86.5% — 66.6 lakh wasted impressions |
| Top 72 terms | 72 | 50% of all cost |

1,042 terms carry ≥₹300 of spend and zero conversions — **₹6,33,931** recoverable through a single negative list.

### 4 — Brand is 1.3% of spend and 24.8% of conversions

| Bucket | Terms | % spend | % conversions | CPA |
|---|---|---|---|---|
| **Brand (MR Jewels)** | **207** | **1.3%** | **24.8%** | **₹46** |
| Non-brand (all) | 8,60,245 | 98.7% | 75.2% | ₹1,159 |
| Competitor brands | 50,716 | 9.2% | 6.7% | ₹1,215 |

A separate finding inside this: **"MR Jewellers" is an unrelated business in several Indian cities.** ₹1,518 of spend went to Mumbai, Kolkata, Hyderabad, Jind, Madhyamgram, Taloja and Madipakkam variants of a competitor's brand name.

### 5 — Google's Ad Strength score is inversely correlated with revenue here

| Ad Strength | Asset groups | Spend | Conv. value | ROAS |
|---|---|---|---|---|
| Average | 8 | ₹4,45,531 | ₹1,22,02,807 | **27.39×** |
| Poor | 5 | ₹34,596 | ₹39,337 | 1.14× |
| Excellent | 2 | ₹29,146 | ₹1,19,844 | **4.11×** |

Ad Strength measures asset completeness, not commercial fit. Optimising toward the score would have moved budget the wrong way. Four asset groups carry **zero creative assets** — no headlines, no descriptions, no images — and ran on the product feed alone.

### 6 — The efficient landing pages hold 4.2% of the budget

| Page type | Pages | % spend | CTR | CPC |
|---|---|---|---|---|
| Product pages | 3,830 | **92.9%** | 1.30% | ₹6.53 |
| **Collection pages** | 149 | **4.2%** | **1.35%** | **₹4.03** |
| Home page | 4 | 2.4% | **0.62%** | ₹6.29 |

`/collections/studs` and `/collections/necklaces` run 2.00–2.24% CTR at ₹3.57–3.71 CPC. Three structural defects also surfaced: an unresolved `{ignore}` ValueTrack parameter in a live final URL (₹32,289 absorbed across 18,561 clicks), two un-canonicalised home-page variants splitting data, and 189 `/en-us/` locale pages serving impressions at a ₹58.55 CPC.

### 7 — The conversion funnel is inverted

| Stage | Results | Status |
|---|---|---|
| Page views | 22,809 | Active |
| **Purchases** | **5,028** | Needs attention · 27 of 30 campaigns |
| Begin checkout | 321 | ⊘ **Misconfigured** · 0 primary actions |
| Store visits | 54 | Active |
| Add to cart | 33 | ⊘ **Misconfigured** · 0 primary actions |

Purchases outnumber Begin checkout by **15.7×** and Add to cart by **152×** — structurally impossible in a correctly tagged store. Separately, **Submit lead form is a primary conversion on 13 of 30 campaigns**, meaning Smart Bidding on those campaigns optimises toward form fills on an account with a ₹5,609 AOV.

### 8 — The showroom takes 0.22% of the budget

| Metric | Value | Cost per action |
|---|---|---|
| Driving directions | 434 | **₹32.57** |
| Store visits | 54 | ₹261.80 |
| Website visits | 28 | ₹504.89 |
| Call clicks | 27 | ₹523.60 |

Direction requests are the cheapest high-intent signal anywhere in the account — in a category where the purchase closes in person.

---

## What we changed

The audit converted into a prioritised programme. Items 1–3 are recoverable spend already sitting in the account; 4–6 are structural; item 7 is the foundation everything else rests on.

| # | Action | Priority | Measure |
|---|---|---|---|
| 1 | Build the Search layer from 1.0% to 8–10% of budget | P0 | ₹4–6 L reallocated at 3–8× better CPA |
| 2 | Deploy the 1,042-term negative list | P0 | ₹6.34 L recoverable |
| 3 | Fix the three landing-page defects | P0 | ₹47,175 at stake + clean attribution |
| 4 | Scale PMax against the two proven asset groups | P1 | 24.3× ROAS on 8.1% of budget |
| 5 | Route spend to collection pages | P1 | −45% CPC vs product pages |
| 6 | Fund the showroom properly | P1 | ₹32.57 per direction vs ₹896 blended CPA |
| 7 | Repair the conversion goals | **P0** | 13 of 30 campaigns bidding to the wrong action |

### The Search restructure

The account ran **two overlapping brand campaigns** competing in the same auction. Diagnosis and rebuild:

```mermaid
graph LR
  subgraph BEFORE["BEFORE — Q3 2026 CPA ₹165"]
    A1["Brand_3june<br/>₹29 CPA · 850 conv"]
    A2["Search Brand Bangalore<br/>₹1,601 CPA · 8 conv<br/>broad match, no themes"]
  end
  subgraph AFTER["AFTER — target CPA under ₹100"]
    B1["Campaign 1 — BRAND<br/>₹200/day cap<br/>AG00 winner untouched<br/>AG01 variants exact"]
    B2["Campaign 2 — NON-BRAND<br/>₹800/day, scale weekly<br/>5 themed ad groups<br/>phrase + exact only"]
  end
  A1 --> B1
  A2 --> B2
```

The Search layer's CPA had deteriorated from **₹17 in Q2 2026 to ₹165 in Q3 2026** — a 10× regression caused by budget entering a brand campaign that had only ~₹64/day of genuine brand demand to absorb it. With nothing brand-shaped left to buy, broad match spent the difference on category traffic at brand-campaign settings.

| Quarter | Cost | Conversions | CTR | CPC | CPA |
|---|---|---|---|---|---|
| 2026-Q1 | ₹4,980 | 242.6 | 37.88% | ₹0.98 | ₹21 |
| 2026-Q2 | ₹2,821 | 164.0 | **39.44%** | **₹0.69** | **₹17** |
| **2026-Q3** | **₹16,508** | 100.0 | **10.77%** | **₹4.18** | **₹165** |

**The non-brand build**, sized on 1,246 converting terms:

| Ad group | Converting terms | Historic conv. | CPA | CPC |
|---|---|---|---|---|
| AG01 · Men's Brooch | 138 | 291.9 | ₹472 | ₹13.14 |
| AG02 · Pearl | 136 | 174.6 | **₹285** | ₹6.31 |
| AG03 · Bangles, Kadas & Bracelets | 264 | 355.2 | ₹355 | ₹9.01 |
| AG04 · Earrings & Jhumkas | 375 | **494.8** | **₹285** | ₹9.39 |
| AG05 · Chokers & Necklace Sets | 333 | 341.3 | ₹400 | ₹7.31 |

Polki — the flagship category by spend — was deliberately **held back to phase 2**. It runs a ₹733 CPA at a 1.22% conversion rate, the least efficient of every major theme. The campaign earns its bidding history on the efficient themes first.

---

## How this will be judged

Named targets, set before the work, measurable from the platform:

| Metric | Day 14 | Day 30 | Programme goal |
|---|---|---|---|
| Non-brand CPA | < ₹600 | < ₹400 | — |
| Non-brand conversion rate | > 1.5% | > 2.0% | — |
| Brand campaign CPA | < ₹60 | < ₹45 | — |
| Blended Search CPA | < ₹200 | < ₹120 | **< ₹100 by 30 Sep** |
| Search share of account spend | — | — | **8–10%** (from 1.0%) |
| Search impression share | — | > 10% | Auction Insights becomes readable |

---

## Repository contents

```
.
├── README.md                              This case study
├── docs/
│   └── index.html                         Interactive dashboard (GitHub Pages)
├── data/
│   ├── campaign-type-performance.csv      Spend, conversions and CPA by channel
│   ├── monthly-performance.csv            26-month series
│   ├── search-layer-quarterly.csv         Search-only quarterly regression
│   ├── search-term-intent-buckets.csv     8.6 L terms clustered by intent
│   ├── asset-group-roas.csv               16 PMax asset groups with revenue
│   ├── landing-page-types.csv             4,188 pages by type
│   └── nonbrand-adgroup-plan.csv          The five-ad-group build plan
└── playbooks/
    ├── 01-search-layer-restructure.md     Full two-campaign rebuild + keyword lists
    ├── 02-brand-adgroup-build-spec.md     Ad group spec: keywords, RSAs, negatives
    └── 03-full-data-tables.md             All 23 reconciled data tables
```

**[→ Open the interactive dashboard](https://dannygrowthmarketing.github.io/mrjewels-google-ads-case-study/)** — 9 sections, 16 charts, responsive, with a table view behind every visualisation.

---

## Notes on rigour

Things worth stating plainly, because a case study that only shows wins is not a case study.

- **A claim in the first draft was wrong.** The initial review stated that only Performance Max reported revenue and that 81% of spend had no revenue signal. The conversions summary later showed Purchase is an account-default action carrying ₹2.82 crore across 27 of 30 campaigns. The inference was presented as a finding when it should have been flagged as an inference. It is corrected in the dashboard and here.
- **A recommendation produced the opposite of its forecast.** "Reallocate ₹4–6 L to Search at 3–8× better CPA" was acted on — but the budget entered a *brand* campaign rather than a non-brand structure, and Search CPA went from ₹17 to ₹165. The strategy was right; the recommendation failed to specify the container. Fixed in the restructure playbook.
- **Landing page cost double-counts.** The LP report totals ₹75.49 L against an account total of ₹62.90 L, because Shopping and PMax log both the advertiser-specified and auto-selected URL for the same click. LP figures are used for relative comparison only.
- **Search-term conversion rates are Shopping-attributed.** Absolute Search CVR will differ. The relative ranking across intent buckets is what the ad group plan is built on.
- **Revenue is displayed to three significant figures** in the Google Ads conversions summary. Derived ROAS and AOV carry a matching rounding tolerance.
- **Demographic data covers ~4% of impressions** and is treated as directional only.

---

## Skills demonstrated

`Google Ads` · `Performance Max` · `Shopping campaigns` · `Search campaign architecture` · `Search term analysis at scale` · `Conversion tracking audit` · `Attribution reconciliation` · `Python data processing` · `Data visualisation` · `E-commerce analytics` · `Budget allocation strategy` · `Feed and landing page diagnostics`

---

## About

**Daniel Deepak** — Growth Marketing Specialist · Google Ads, SEO, Analytics, AI Automation
Bangalore, India

[Website](https://dannygrowthmarketing.com) · [GitHub](https://github.com/dannygrowthmarketing) · danieldeepak3519@gmail.com

<sub>Published with the client's knowledge. Figures are drawn from platform exports for the stated window. Released under the MIT License — the analysis method and code approach are reusable; the account data is illustrative of method, not a performance guarantee.</sub>
