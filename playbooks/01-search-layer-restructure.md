# MR Jewels — Search Layer Restructure
### Two campaigns, cleanly separated + the non-brand build
**Prepared 17 Aug 2026 · sized on 1,246 converting non-brand search terms**

---

## 0. Why this is urgent

| Quarter | Impr. | Clicks | Cost | Conv. | CTR | CPC | CPA |
|---|---|---|---|---|---|---|---|
| Q2 2025 | 1,233 | 350 | ₹1,996 | 17.1 | 28.39% | ₹5.70 | ₹117 |
| Q3 2025 | 9,133 | 2,487 | ₹3,599 | 112.0 | 27.23% | ₹1.45 | ₹32 |
| Q4 2025 | 14,993 | 4,967 | ₹7,772 | 222.8 | 33.13% | ₹1.56 | ₹35 |
| Q1 2026 | 13,357 | 5,060 | ₹4,980 | 242.6 | 37.88% | ₹0.98 | ₹21 |
| Q2 2026 | 10,406 | 4,104 | ₹2,821 | 164.0 | 39.44% | ₹0.69 | **₹17** |
| **Q3 2026** | **36,712** | 3,954 | **₹16,508** | **100.0** | **10.77%** | **₹4.18** | **₹165** |

July → August: impressions ×7.8, cost ×13.8, conversions ×1.15, **CPA ₹24 → ₹288.**

| Campaign | Cost | Conv. | CPA | Share of Search spend | Share of Search conv. |
|---|---|---|---|---|---|
| Brand_3june | ₹24,865 | 850.49 | **₹29.24** | 66% | **99.1%** |
| Search \| Brand \| Bangalore \| Aug 2026 \| Danny | ₹12,811 | 8.00 | **₹1,601** | 34% | **0.9%** |

**Diagnosis:** the budget increase went into a *brand* campaign. Brand demand in this account is ~₹64/day. With nothing brand-shaped left to buy, broad match spent the difference on category traffic at brand-campaign settings — no themed ad groups, no non-brand negatives, no relevant ad copy.

The strategy (build the Search layer to 8–10%) was right. The container was wrong.

---

## 1. TODAY — stop the bleed (~20 minutes)

| # | Action | Evidence |
|---|---|---|
| 1 | **Pause `AG01 \| Brand Broad \| Discovery`** | ₹10,299 · 5 conv · ₹2,060 CPA · ₹27.66 CPC · 4.70% CTR |
| 2 | **Pause keyword `mr jewellery` (Broad, Enabled)** | ₹7,577 · 187 clicks · **4.28% CTR** · **₹40.52 CPC**. Compare `mr jewels` broad: ₹0.87 CPC, 38.88% CTR |
| 3 | **Exclude Search partners** — both campaigns | 37 clicks at ₹12.25 CPC vs ₹1.81 on Google Search |
| 4 | **Turn off Display expansion** — both campaigns | 1,253 clicks, ₹1,773. Display has no business in a Search campaign |
| 5 | **Set new campaign budget to ₹200/day** | Not ₹3,100. See §4 for where the rest goes |

### Search terms the leak bought (add all as campaign negatives)
```
mangalsutra · jewellery website · imitation jewellery · imitation jewellery website
kalyan jewellers · pc jeweller · chain · ज्वेलरी · zeraki jewels · zivi fashion
virajewels · www madhura shop com · v v sons · mj jewellers · mejewels · mij jewels
mijjewels · zevar · caratlane · tanishq · bluestone · candere
```

---

## 2. CAMPAIGN A — Brand

**Rename** `Brand_3june` → `Search | Brand | Sales | India | MR`
**Budget ₹200/day** · Maximize Conversions · Target CPA ₹60 once 30 conv/month holds

| Ad group | Match | Status |
|---|---|---|
| `AG00 \| Relaunch 24July` | existing | **DO NOT TOUCH.** 850 conversions at ₹29. Leave the RSA, keywords and bids exactly as they are. |
| `AG01 \| Brand Core \| Exact` | Exact | New |
| `AG02 \| Brand Variants + Misspellings \| Exact` | Exact | **Move your existing AG04 here** |
| `AG03 \| Brand + Store & Local \| Exact` | Exact | New |

**No broad match anywhere in Campaign A.**

### AG01 | Brand Core | Exact — bid ₹6
```
[mr jewels]  [mrjewels]  [mr jewels bangalore]  [mrjewels bengaluru]
[mr jewels indiranagar]  [mr jewels online]  [mrjewels in]
```

### AG02 | Brand Variants + Misspellings | Exact
Move the 26-keyword list from the current AG04 build. Proven: ₹23,313 · 277 conversions · ₹84 CPA.

### AG03 | Brand + Store & Local | Exact — bid ₹8
```
[mr jewels store]  [mr jewels near me]  [mr jewels address]  [mr jewels showroom]
[mr jewels 100 feet road]  [mr jewels indiranagar bangalore]  [mr jewels reviews]
```

### Shared negative list — attach to Campaign A
`NEG | Other-City MR Jewellers` (from the AG04 spec) plus the §1 leak list above.

---

## 3. CAMPAIGN B — Non-Brand

**Rename** `Search | Brand | Sales | Bangalore | Aug 2026 | MR | Danny` → `Search | Non-Brand | Sales | India | Aug 2026 | MR | Danny`

**Remove every brand keyword from this campaign** (they move to Campaign A). Keep the campaign shell — its 8 conversions are too few to be worth preserving as learning, but the settings and negative lists are.

| Setting | Value |
|---|---|
| Budget | **₹800/day** to start. Scale +25%/week while CPA < ₹400 |
| Bidding | **Maximize Clicks, max CPC cap ₹18** until 30 conv/month, then Target CPA ₹400 |
| Networks | Google Search only. Partners OFF, Display OFF |
| Location | India, *Presence: people in your targeted locations* (not "interest") |
| Match types | **Phrase + Exact only.** No broad until Target CPA is live |
| Final URLs | Collection pages, not PDPs — `/collections/…` runs 2.0–2.24% CTR at ₹3.57–3.71 CPC vs 1.30% / ₹6.53 on product pages |

### Ad group structure

| Ad group | Converting terms | Historic cost | Conv. | CPA | CPC | Start bid |
|---|---|---|---|---|---|---|
| `AG01 \| Men's Brooch` | 138 | ₹1,37,762 | 291.9 | ₹472 | ₹13.14 | ₹16 |
| `AG02 \| Pearl` | 136 | ₹49,810 | 174.6 | ₹285 | ₹6.31 | ₹9 |
| `AG03 \| Bangles, Kadas & Bracelets` | 264 | ₹1,26,266 | 355.2 | ₹355 | ₹9.01 | ₹12 |
| `AG04 \| Earrings & Jhumkas` | 375 | ₹1,41,241 | 494.8 | ₹285 | ₹9.39 | ₹12 |
| `AG05 \| Chokers & Necklace Sets` | 333 | ₹1,36,672 | 341.3 | ₹400 | ₹7.31 | ₹10 |
| **Total** | **1,246** | **₹5,91,751** | **1,657.8** | **₹357** | — | — |

*Note: theme assignment is exclusive and first-match — e.g. "polki bangles" sits in AG03, not a polki group. Historic figures come from Shopping-attributed search-term data, so absolute Search CVR will differ; the relative ranking is what to trust.*

---

## 4. Keyword lists

### AG01 | Men's Brooch — LP `/collections/necklaces` (or a new /collections/brooches)
Largest proven cluster in the account and almost no competition on it.

| Keyword | Conv. | CPA | Bid |
|---|---|---|---|
| `[brooch for men]` · `"brooch for men"` | 35.22 | ₹803 | ₹16 |
| `[brooch]` | 23.32 | ₹402 | ₹15 |
| `[silver brooch]` | 13.42 | **₹172** | ₹10 |
| `[silver brooch for men]` | 11.44 | ₹598 | ₹9 |
| `[brooches for men]` | 11.22 | ₹880 | ₹17 |
| `[diamond brooch for men]` | 9.41 | **₹185** | ₹11 |
| `[mens brooch]` · `[men's brooch]` | 12.94 | ₹855 / ₹245 | ₹15 |
| `[elephant brooch for men]` | 8.12 | ₹678 | ₹13 |
| `[elephant brooch]` | 6.93 | ₹888 | ₹14 |
| `[men brooch]` | 6.00 | ₹699 | ₹16 |
| `[diamond elephant brooch]` | 5.42 | **₹124** | ₹8 |
| `[brooches]` | 4.00 | ₹1,114 | ₹14 |
| `[coat brooch for men]` | 11.00 | ₹0 | ₹8 |

**Ad group negatives:** `flower · wedding bouquet · badge · lapel pin cheap · diy · how to make · saree pin`

### AG02 | Pearl — LP `/collections/necklaces`
Best CPA tier. Note the competitor pearl houses converting well.

| Keyword | Conv. | CPA | Bid |
|---|---|---|---|
| `[hyderabad pearls]` | 24.00 | **₹11** | ₹9 |
| `[pearl bangles]` · `[real pearl bangles]` | 16.32 | ₹411 / ₹105 | ₹9 |
| `[big pearl earrings]` | 3.93 | ₹185 | ₹11 |
| `[krishna pearls]` | 3.89 | ₹254 | ₹7 |
| `[pearl necklace]` | 3.55 | ₹2,407 | ₹6 |
| `[pearl necklace set]` · `[pearl set]` | 6.00 | ₹808 / ₹753 | ₹6 |
| `[pearl bracelets]` | 3.00 | ₹39 | ₹9 |
| `[pearl earrings]` · `[pearl earrings for women]` | 4.67 | ₹1,064 / ₹495 | ₹8 |
| `[chandrani pearls]` | 2.65 | ₹835 | ₹6 |
| `[jagdamba pearls]` | 2.00 | ₹353 | ₹6 |
| `[gold and pearl necklace]` | 2.00 | ₹64 | ₹6 |

**Ad group negatives:** `oyster · farming · wholesale · loose pearls · cultured pearl price · jewellery making`

### AG03 | Bangles, Kadas & Bracelets — LP `/collections/necklaces` or a bangles collection
| Keyword | Conv. | CPA | Bid |
|---|---|---|---|
| `[polki bangles]` · `[polki bangles set]` | 25.91 | ₹1,087 / ₹236 | ₹14 |
| `[ruby bangles]` | 7.50 | ₹235 | ₹11 |
| `[kundan kada]` · `[kundan polki kadas]` | 13.62 | ₹305 / ₹158 | ₹12 |
| `[kundan kangan]` | 6.00 | **₹59** | ₹8 |
| `[polki bracelet]` | 6.17 | ₹397 | ₹15 |
| `[moissanite bangles]` | 5.45 | ₹567 | ₹11 |
| `[silver bracelet for men]` | 4.87 | ₹434 | ₹4 |
| `[silver bracelet for women]` | 4.00 | ₹572 | ₹5 |
| `[bangles for women]` | 4.42 | ₹540 | ₹11 |
| `[emerald bracelet]` | 4.15 | ₹550 | ₹18 |
| `[gemstone tennis bracelet]` | 5.00 | ₹8 | ₹6 |

**Ad group negatives:** `glass bangles · plastic · rubber · fitness band · smart band · thread · bangle size chart`

### AG04 | Earrings & Jhumkas — LP `/collections/studs`
Highest conversion volume and the best CVR of any theme (3.17%).

| Keyword | Conv. | CPA | Bid |
|---|---|---|---|
| `[ruby earrings]` | 19.06 | ₹235 | ₹11 |
| `[emerald earrings]` | 7.07 | ₹907 | ₹13 |
| `[polki earrings]` | 6.86 | ₹1,242 | ₹9 |
| `[earrings for women]` · `[women earrings]` | 11.05 | ₹745 / ₹26 | ₹10 |
| `[ear cuffs]` · `[ear cuff earrings]` | 11.01 | ₹914 / ₹652 | ₹10 |
| `[chandbali earrings]` | 5.79 | ₹785 | ₹11 |
| `[silver earrings]` | 5.00 | ₹446 | ₹9 |
| `[red and green kundan earrings]` | 52.00 | ₹1 | ₹12 |
| `[binni earrings]` | 10.00 | ₹29 | ₹12 |
| `[big pearl earrings]` → keep in AG02 | — | — | — |

**Ad group negatives:** `piercing · ear piercing · baby · kids · clip on cheap · airpods · earbuds · earphone`

### AG05 | Chokers & Necklace Sets — LP `/collections/necklaces`
| Keyword | Conv. | CPA | Bid |
|---|---|---|---|
| `[hasli]` | 21.32 | **₹111** | ₹10 |
| `[hasli necklace]` · `[meenakari hasli necklace]` | 9.11 | ₹1,614 / ₹168 | ₹8 |
| `[emerald necklace]` | 8.47 | ₹891 | ₹10 |
| `[kundan necklace set]` | 7.49 | ₹193 | ₹9 |
| `[swarovski necklace]` · `[swarovski necklace set]` | 8.52 | ₹441 / ₹81 | ₹8 |
| `[polki choker]` | 4.00 | ₹555 | ₹12 |
| `[polki necklace]` | 3.50 | ₹1,903 | ₹8 |
| `[kundan choker set]` | 3.00 | ₹696 | ₹10 |
| `[emerald mala]` | 3.34 | ₹189 | ₹7 |
| `[antique long necklace gold]` | 8.00 | ₹1 | ₹5 |

**Ad group negatives:** `mangalsutra · thali · chain for men · gold chain price · rope chain · dog collar`

### Phase 2 (after 30 conv/month) — add
`AG06 | Polki` (₹733 CPA, 1.22% CVR) · `AG07 | Kundan` (₹366) · `AG08 | Meenakari & Temple` (₹404)

Polki is the flagship category by spend and the **least efficient by CPA** of every major theme. Let the campaign earn its bidding history on the cheap themes first, then bring polki in with Target CPA already protecting it.

---

## 5. Budget allocation

| Campaign | Now | Recommended | Rationale |
|---|---|---|---|
| Brand (`Brand_3june`) | ~₹90/day | **₹200/day** | Total brand demand ≈ ₹64/day. ₹200 covers peaks with headroom |
| Non-Brand (renamed Aug 2026) | ₹3,100/day | **₹800/day**, +25%/week | Cold campaign, no history. ₹800 ≈ 89 clicks/day ≈ 2 conv/day ≈ 60/month — enough to feed Smart Bidding inside 30 days |
| **Total Search** | ₹3,100/day | **₹1,000/day** | 8.0% of a ₹12,500/day account. Exactly the 8–10% target from the review |

Scale the non-brand campaign, never the brand one. Brand has a hard ceiling; non-brand does not.

---

## 6. Success criteria — review at day 14 and day 30

| Metric | Day 14 target | Day 30 target | Action if missed |
|---|---|---|---|
| Non-brand CPA | < ₹600 | < ₹400 | Pause the worst ad group, reallocate to AG02/AG04 |
| Non-brand conv. rate | > 1.5% | > 2.0% | Landing page mismatch — check collection page relevance |
| Brand campaign CPA | < ₹60 | < ₹45 | Something is still leaking; re-audit search terms |
| Blended Search CPA | < ₹200 | < ₹120 | — |
| Search impression share | reported | > 10% | Below 10% means Google still won't show auction insights |
| Non-brand search terms reviewed | daily | 2×/week | Non-negotiable in the first fortnight |

**The number that proves this worked:** Search layer back under ₹100 blended CPA by 30 September, at 8–10% of account spend rather than 1.0%.
