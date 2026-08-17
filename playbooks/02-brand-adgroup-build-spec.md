# MR Jewels — AG04 Build Spec
### Campaign: `Search | Brand | Sales | Bangalore | Aug 2026 | MR | Danny`
**Prepared 17 Aug 2026 · every asset character-count verified against Google limits**

---

## 0. Ad group name

```
AG04 | Brand Exact | Variants + Misspellings
```

Follows your existing convention (`AG01 | Brand Broad | Discovery`, `AG02 | Brand Phrase | Category + Location`, `AG03 | Brand Exact | Bangalore`). The third segment states the *targeting slice*, which is what AG04 adds: every way a customer spells the brand wrong.

**Evidence base:** 168 variant terms, ₹23,313 all-time spend, **277.0 conversions at ₹84 CPA.** None of it is currently owned by an exact-match ad group.

---

## 1. Ad group settings

| Setting | Value | Why |
|---|---|---|
| Status | Enabled | — |
| Default max CPC | **₹12.00** | Variant cluster runs ₹2.64–₹7.86 CPC. ₹12 gives headroom without inviting AG01's ₹27.66 problem. |
| Ad rotation | Optimise (campaign level) | — |
| Final URL | `https://mrjewels.in/` | Brand intent → home. Not a collection page. |
| Final URL suffix | `utm_source=google&utm_medium=cpc&utm_campaign=brand_search&utm_content=ag04_variants` | Landing page report currently has 8.3% of rows with no utm at all — tag this one properly from day one. |
| Tracking template | **Leave blank** | Do not inherit. One live URL in this account already carries an unresolved `{ignore}` parameter that has absorbed ₹32,289. |
| Audience | Observation only — Website visitors, Customer Match | Never *Targeting* on a brand ad group; it would suppress new-customer brand searches. |

**Bidding note:** bid strategy is campaign-level, not ad-group-level. The campaign has 8 conversions all-time, which is far below the 30/month Target CPA needs. Run **Maximize Clicks with a ₹12 max CPC cap** until AG04 alone clears ~30 conversions/month, then move the campaign to Target CPA ₹120.

---

## 2. Keywords — exact match only

Do not add phrase match to this ad group. Phrase on `"mr jewellers"` is precisely what drags in the other-city traffic handled in §4.

### Tier 1 — proven converters

| # | Keyword | All-time cost | Clicks | Conv. | CPA | CPC | Bid |
|---|---|---|---|---|---|---|---|
| 1 | `[mrj jewellers]` | ₹1,058 | 139 | **88.64** | **₹12** | ₹7.61 | ₹14 |
| 2 | `[m r jewels]` | ₹2,118 | 802 | 33.10 | ₹64 | ₹2.64 | ₹8 |
| 3 | `[mr jewellers online shopping]` | ₹951 | 159 | 32.83 | ₹29 | ₹5.98 | ₹12 |
| 4 | `[mr jewellers]` | ₹5,757 | 1,038 | 30.21 | ₹191 | ₹5.55 | ₹10 |
| 5 | `[mr jewellery]` | ₹2,948 | 635 | 29.84 | ₹99 | ₹4.64 | ₹10 |
| 6 | `[mr jewellery collection]` | ₹2,199 | 682 | 24.19 | ₹91 | ₹3.23 | ₹9 |
| 7 | `[mr jewel]` | ₹948 | 247 | 10.53 | ₹90 | ₹3.84 | ₹9 |
| 8 | `[m r jewellers]` | ₹3,003 | 382 | 7.70 | ₹390 | ₹7.86 | ₹9 |
| 9 | `[m r jewellery]` | ₹1,398 | 235 | 7.00 | ₹200 | ₹5.95 | ₹9 |
| 10 | `[gold plated mr jewellers]` | ₹558 | 77 | 6.00 | ₹93 | ₹7.24 | ₹10 |

**Tier 1 totals: ₹20,938 · 4,396 clicks · 270.0 conversions · ₹78 CPA**

### Tier 2 — low volume, add for coverage

| # | Keyword | Conv. | Note |
|---|---|---|---|
| 11 | `[mr jewellery near me]` | 2.00 | ₹6 CPA on 2 clicks |
| 12 | `[mr jewelry]` | 1.44 | US spelling |
| 13 | `[mr jewelers]` | 1.00 | US spelling |
| 14 | `[mr jewell]` | 1.00 | Typo — cap bid at ₹8, has hit ₹341 CPC once |
| 15 | `[mr jewellers near me]` | 0.85 | — |
| 16 | `[mr jewels brooch]` | 0.50 | Only brand × category term with any volume |

### Tier 3 — zero-volume coverage (add, bid ₹8)

`[mrjewel]` · `[mr jewells]` · `[mrj jewellery]` · `[m r jewel]` · `[mr jeweller]` · `[mrjewells]` · `[mr jewellary]` · `[mr jwellers]` · `[mr jwellery]` · `[mrjewels official]`

Costs nothing if nobody searches them; catches the tail if they do.

---

## 3. Ad group negatives (prevent cross-contamination)

Add inside **AG04** so core brand queries stay with AG01/AG03:

```
mr jewels
mrjewels
mr jewels bangalore
mrjewels bengaluru
mr jewels indiranagar
```
*(all exact match negatives)*

Add inside **AG01 | Brand Broad | Discovery** so AG04 owns its slice — otherwise AG01's broad match keeps buying these at its ₹27.66 CPC:

```
mr jewellers
mr jewellery
mrj jewellers
m r jewels
m r jewellers
m r jewellery
mr jewel
mr jewelry
mr jewelers
```
*(all phrase match negatives)*

---

## 4. Campaign-level negative list — "Other-City MR Jewellers"

**MR Jewellers is a different, unrelated business in several Indian cities.** You have paid ₹1,518 across 27 terms for their brand traffic. AG04 targets `[mr jewellers]` directly, so this list must go live *at the same time* as the ad group, not after.

Create a shared negative list named `NEG | Other-City MR Jewellers` and attach it to every Search and Shopping campaign:

| Negative (phrase) | Cost to date | Conv. |
|---|---|---|
| `"mr jewellers mumbai"` | ₹652 | 3.52 |
| `"mr jewellers kolkata"` | ₹216 | 2.38 |
| `"mr jewellers hyderabad"` | ₹178 | 0.00 |
| `"mr jewellers jind"` | ₹157 | 0.00 |
| `"mr jewellers madhyamgram"` | ₹131 | 1.26 |
| `"m r jewellers mumbai"` | ₹50 | 0.00 |
| `"mr jewellers madipakkam"` | ₹43 | 0.00 |
| `"mr jewellers taloja"` | ₹36 | 0.00 |
| `"mrj heavenly jewellers chennai"` | ₹23 | 0.00 |
| `"m r jewellers madhyamgram"` | ₹14 | 0.00 |
| `"mr jewellery mumbai"` | ₹11 | 0.00 |
| `"mr jewellers patna"` | ₹4 | 0.00 |

Plus these as broad-coverage city negatives:

```
mumbai · kolkata · hyderabad · chennai · delhi · pune · jaipur · surat
patna · ranchi · nagpur · thane · howrah · siliguri · guwahati · indore
jind · madhyamgram · taloja · madipakkam
```

Also add generic non-brand blockers so the ad group stays pure:

```
job · jobs · vacancy · salary · career · owner · wikipedia · complaint
franchise · dealership · wholesale · distributor · scam · fraud
```

---

## 5. RSA #1 — Primary

**Final URL:** `https://mrjewels.in/`
**Display paths:** `/Official-Store` · `/Indiranagar`

### Headlines (15 × ≤30 chars — all verified)

| # | Headline | Chars | Pin |
|---|---|---|---|
| 1 | MR Jewels – Official Site | 25 | **Position 1** |
| 2 | MR Jewels – Bangalore | 21 | **Position 1** |
| 3 | MR Jewels Indiranagar | 21 | **Position 1** |
| 4 | Shop MR Jewels Online | 21 | — |
| 5 | MR Jewels Official Store | 24 | — |
| 6 | MR Jewels Jewellery | 19 | — |
| 7 | 100 Feet Rd, Indiranagar | 24 | — |
| 8 | Kundan, Polki & Bridal Sets | 27 | — |
| 9 | Necklaces, Chokers & Sets | 25 | — |
| 10 | Earrings, Bangles & Kadas | 25 | — |
| 11 | Free Shipping Across India | 26 | — |
| 12 | Visit Our Bangalore Store | 25 | — |
| 13 | New Arrivals Just Dropped | 25 | — |
| 14 | Handcrafted Indian Jewellery | 28 | — |
| 15 | Shop The Full Collection | 24 | — |

**On pinning:** three headlines pinned to position 1, not one. Google still rotates among the three, so combination variety survives and Ad Strength holds — but position 1 *always* carries the brand name. On a misspelling ad group that disambiguation is the job: a Mumbai searcher looking for a different MR Jewellers should read "Bangalore" and not click. Google's advice is "pin sparingly," and this is the case that earns it.

### Descriptions (4 × ≤90 chars — all verified)

| # | Description | Chars |
|---|---|---|
| 1 | Official MR Jewels store in Indiranagar, Bangalore. Shop Kundan, Polki & bridal sets. | 85 |
| 2 | Handcrafted necklaces, chokers, earrings and bangles. Free shipping across India. | 81 |
| 3 | Visit our 100 Feet Road showroom in Indiranagar or shop the full collection online. | 83 |
| 4 | Looking for MR Jewels? You are in the right place — Bangalore's own jewellery house. | 84 |

Description 4 is the misspelling-specific line. It exists to reassure someone who typed "mr jewellery" that they found the right shop.

---

## 6. RSA #2 — Variant (required: minimum 2 RSAs per ad group)

**Final URL:** `https://mrjewels.in/`
**Display paths:** `/Bangalore` · `/Indiranagar`

### Headlines (15 × ≤30 chars — all verified)

| # | Headline | Chars | Pin |
|---|---|---|---|
| 1 | MR Jewels – Official Website | 28 | **Position 1** |
| 2 | MR Jewels Store Bangalore | 25 | **Position 1** |
| 3 | Official MR Jewels Site | 23 | **Position 1** |
| 4 | Buy MR Jewels Jewellery | 23 | — |
| 5 | MR Jewels – Shop Online | 23 | — |
| 6 | Bangalore's MR Jewels | 21 | — |
| 7 | Indiranagar Jewellery Store | 27 | — |
| 8 | Polki, Kundan & Jadau Sets | 26 | — |
| 9 | Bridal & Wedding Jewellery | 26 | — |
| 10 | Chokers, Haars & Hasli Sets | 27 | — |
| 11 | Pearl & Gemstone Jewellery | 26 | — |
| 12 | Book A Store Visit | 18 | — |
| 13 | Shop New Arrivals Today | 23 | — |
| 14 | Free Delivery All Over India | 28 | — |
| 15 | Explore The Collection | 22 | — |

### Descriptions (4 × ≤90 chars — all verified)

| # | Description | Chars |
|---|---|---|
| 1 | Browse new arrivals in polki, kundan, pearl and gemstone jewellery. Shop online now. | 84 |
| 2 | MR Jewels: bridal sets, chokers, jhumkas and kadas. Buy direct from our Bangalore store. | 88 |
| 3 | Official MR Jewels store in Indiranagar, Bangalore. Shop Kundan, Polki & bridal sets. | 85 |
| 4 | Visit our 100 Feet Road showroom in Indiranagar or shop the full collection online. | 83 |

RSA #2 differs on the category axis (polki/jadau/hasli/pearl vs necklaces/bangles) so the A/B test has one clear variable: **which category vocabulary pulls better on a misspelled brand query.**

---

## 7. Extensions (ad group level where possible)

### Sitelinks (text ≤25 · description lines ≤35 — all verified)

| Sitelink text | Description line 1 | Description line 2 | URL |
|---|---|---|---|
| Bridal & Wedding Sets | Kundan, polki & temple styles | Shop the bridal collection | `/collections/necklaces` |
| Necklaces & Chokers | Haars, hasli & choker sets | Handcrafted in Bangalore | `/collections/necklaces` |
| Visit Our Showroom | 100 Feet Rd, Indiranagar | Get directions to the store | `/pages/contact` |
| New Arrivals | Fresh designs added weekly | Shop the latest drop | `/collections/studs` |

Sitelinks point at **collection pages**, not product pages. `/collections/studs` and `/collections/necklaces` run 2.24% and 2.00% CTR at ₹3.57–₹3.71 CPC against 1.30% and ₹6.53 for product pages — the most efficient destinations in the account.

### Callouts (≤25 chars — all verified)

```
Free Shipping in India   (22)
Indiranagar Showroom     (20)
Handcrafted Designs      (19)
Kundan & Polki Experts   (22)
Bridal Sets Available    (21)
Shop Online or In-Store  (23)
```

### Structured snippet — header `Product`

```
Necklaces · Earrings · Bangles · Chokers · Bridal Sets · Brooches · Kadas · Jhumkas
```

### Also enable

- **Location extension** — link the Google Business Profile for 100 Feet Rd, Indiranagar 560038. Driving directions cost ₹32.57 each in this account, the cheapest high-intent signal you have.
- **Call extension** — +91 70423 06142, scheduled to showroom hours only.
- **Image extension** — 3–4 square lifestyle shots. Skip if assets aren't ready; don't let it delay launch.

---

## 8. Launch checklist

- [ ] `NEG | Other-City MR Jewellers` shared list created and attached to **all** Search + Shopping campaigns
- [ ] AG01 phrase negatives added (§3) — otherwise AG01 keeps outbidding AG04 at ₹27.66
- [ ] AG04 created, 26 exact keywords loaded, default max CPC ₹12
- [ ] Both RSAs live, Ad Strength ≥ Good, three position-1 pins applied
- [ ] Final URL suffix UTMs verified in a test click, tracking template confirmed blank
- [ ] Sitelinks pointing at collection pages, not PDPs
- [ ] Location + call extension live
- [ ] Campaign daily budget **capped at ₹150–200** — see the note below

---

## 9. The budget caveat, restated

Brand search demand in this account is **₹50,790 across 26 months ≈ ₹64/day.** AG04 adds ₹23,313 of that. A ₹3,100/day budget on a campaign named "Brand" is roughly 48× the available brand inventory — and Google will spend it, just not on brand. AG01 is already showing exactly that failure: ₹27.66 CPC against a ₹1.09 brand click, 4.70% CTR against 30.80% on the old Brand_3june RSA.

**Cap this campaign at ₹150–200/day.** The remaining ~₹2,900 belongs in a separate non-brand Search campaign, launched against men's brooch (₹387 CPA, 534 conversions, 337 converting terms), bangles/kada (₹257) and pearl (₹272) — not polki, which at ₹733 CPA and 1.22% conversion rate is the least efficient major theme in the account despite being the flagship category.

---

## 10. Week-1 monitoring thresholds

| Check | Threshold | Action if breached |
|---|---|---|
| Avg. CPC, AG04 | > ₹15 | Lower bids; audit search terms for non-brand leakage |
| CTR, AG04 | < 15% | Ad copy or match-type problem — brand queries should run 20–30% |
| Search terms containing a city name | any | Add to the shared negative list same day |
| Conversions after 7 days | < 5 | Check conversion tracking before touching bids |
| Impression share lost (budget) | > 20% | Real brand demand exists — raise the cap in ₹50 steps, not to ₹3,100 |

Review the search terms report **daily for the first week.** A misspelling ad group is the single easiest place for broad-match spill to hide.
