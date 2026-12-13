# Estimated fit to your priorities

Assessed 2026-10-25.

Subjective editorial fit estimate out of 10, not an objective property, school or safety rating and not a weighted statistical score. Priority order: school safety first, academics second; then total monthly payment target, usable backyard/parks, direct busy-road exposure and flexible transit preference. Cost comparisons use the $5,000 total monthly payment target (mortgage + strata + property tax + maintenance + insurance + utilities, after modelled rent where a suite exists). Rent offsets count 50% of modelled gross rent. Unverified safety does not imply safety or danger.

Low for every example: school safety outcomes are not established, school assignments remain preliminary and exact unit/yard exposure is not verified. Scores compare this sample only; they do not endorse buying. Reassess when evidence changes.

On the site, top fits (7.0 and above) are marked 🟢 Top fit and their rows are tinted green; 6.0–6.5 are marked 🟡 Promising. The marks only rank this sample; they do not change the low confidence.

## How market fit is estimated

Each property carries a market-fit estimate: its asking $/sqft compared with the median asking $/sqft of comparable homes in this sample — same city and same home type when that group has at least 3 homes, otherwise the same home type across all cities when that group has at least 3. More than 10% below the median is "Below comparable asking prices", within ±10% is "In line", more than 10% above is "Above". Groups smaller than 3 get no estimate. The calculation is reproducible: `python3 research/compute_market_fit.py` (re-run after any sample change, before rebuilding).

This compares asking prices with asking prices inside this sample. It is not a valuation. $/sqft ignores age, condition, lot, layout and renovations, and it runs lower for larger homes — so a below-median figure on a big home (P38, P34) is not automatically a bargain, and an above-median figure on a new build (P27, 2024) is not automatically overpriced. Days on market and price changes are cited where verified (P36: 46 days, $80,000 cut; P39: 88 days, $20,000 cut). Third-party reference points are cited where available: P36's Zolo home-value estimate ($691,753 vs $699,900 asking) and P42's BC Assessment 2026 total ($1,169,000 vs $1,149,888 asking). For scale: recent pending/sold closes in this sample settled between 2.0% above and 5.9% below asking — asking prices here have recently run close to sale prices. A real market check needs comparable sold prices, which this sample does not yet have; a realtor's MLS sold data is the source for that.

| Fit estimate | Property | Judgment |
|---|---|---|
| 7.0/10 | P31 — 13-621 Langside Avenue | Promising research candidate — transit-strong |
| 7.0/10 | P36 — 23-12018 237 Street | Promising — lowest price in batch, $80k cut |
| 7.0/10 | P40 — 14-6945 185 Street | Promising — Clayton Park at the door |
| 7.0/10 | P53 — 1-18818 71 Avenue | Promising — 4-bed end unit, within target |
| 7.0/10 | P54 — 102-2915 Norman Avenue | Promising — lowest total in the batch |
| 6.5/10 | P05 — 94-8068 207 Street | Best current fit to investigate |
| 6.5/10 | P16 — 114-21928 48th Avenue | Strong additional family candidate |
| 6.5/10 | P27 — 17-8120 200a Street | Promising — newest build, fees verified, smallest floor area |
| 6.5/10 | P32 — 112-1225 Mitchell Street | Promising — newest build, Burke Mountain |
| 6.5/10 | P33 — 17-2560 Pitt River Road | Promising — Citadel, low strata |
| 6.5/10 | P35 — 21-12268 189a Street | Promising — Hoffmann Park at the door, WCE mornings |
| 6.5/10 | P37 — 30-13260 236 Street | Promising — Silver Valley, 4 bedrooms |
| 6.5/10 | P39 — 26-15850 85 Avenue | Promising — Fleetwood, low strata |
| 6.5/10 | P42 — 2663 275a Street | Promising — detached with suite, relisted Nov 15, 2026 at $1,149,888 |
| 6.5/10 | P51 — 110-8068 207 Street | Promising — fenced yard, within target |
| 6.5/10 | P55 — 81-688 Edgar Avenue | Promising — within target, 2-bed |
| 6.5/10 | P57 — 14-20350 68 Avenue | Promising — fenced yard, low total |
| 6.5/10 | P58 — 2-20761 Duncan Way | Promising — fenced yard, low total |
| 6.5/10 | P59 — 5-20582 67 Avenue | Promising — 4-bed, cul-de-sac, fenced yard |
| 6.5/10 | P61 — 19-16789 60 Avenue | Promising — 4-bed, fenced yard, low total |
| 6.5/10 | P62 — 11-11875 210 Street | Promising — fenced yard, lowest total of the new batch |
| 6.5/10 | P64 — 57-11252 Cottonwood Drive | Promising — huge fenced yard, newer build |
| 6.5/10 | P68 — 88-19551 66 Avenue | Promising — 4-bed Clayton, fenced yard, double garage |
| 6.5/10 | P69 — 71-7938 209 Street | Promising — fresh Willoughby listing, low total |
| 6.5/10 | P71 — 16-19480 66 Avenue | Promising — Clayton, fenced yard, low total |
| 6.5/10 | P72 — 14-13260 236 Street | Promising — Silver Valley end unit, fenced yard |
| 6.5/10 | P73 — 36-16488 64 Avenue | Promising — Cloverdale, fenced yard, newer build |
| 6.0/10 | P04 — 9-8968 208 Street | Promising if buffered from 208 Street |
| 6.0/10 | P13 — 8-19240 119 Avenue | Lower-cost yard candidate |
| 6.0/10 | P28 — 32-9525 204 Street | Promising — walk-out fenced yard, strong elementary lead |
| 6.0/10 | P29 — 51-4967 220 Street | Promising — lowest verified carrying cost, smallest floor area |
| 6.0/10 | P30 — 29-5515 199a Street | Promising — largest floor area, highest strata |
| 6.0/10 | P34 — 40-1355 Citadel Drive | Promising — largest floor area, 4 bedrooms |
| 6.0/10 | P38 — 4-11282 Cottonwood Drive | Promising — largest floor area, highest carrying cost |
| 6.0/10 | P41 — 11382 240 Street | Promising but busy-road tradeoff |
| 6.0/10 | P46 — 231 Balmoral Place | Promising research candidate — yard + transit, 3-bed |
| 6.0/10 | P47 — 461 Carlsen Place | Promising research candidate — 4-bed with yard |
| 6.0/10 | P48 — 520 Cardiff Way | Promising research candidate — largest floor area |
| 6.0/10 | P52 — 41-20222 96 Avenue | Promising — huge yard, just above target |
| 6.0/10 | P56 — 15-23281 Kanaka Way | Promising — within target, patio flagged |
| 6.0/10 | P60 — 25-315 Schoolhouse Street | Promising — renovated end unit, fenced yard |
| 6.0/10 | P63 — 30-21801 Dewdney Trunk Road | Promising — fenced yard, high tax |
| 6.0/10 | P65 — 44-21535 88 Avenue | Promising — 4-bed Walnut Grove, total near ceiling |
| 6.0/10 | P66 — 54-13499 92 Avenue | Promising — fenced yard, older build |
| 6.0/10 | P67 — 10256 243a Street | Promising — detached with suite, lowest price in its class |
| 5.5/10 | P02 — 27-1338 Hames Crescent | Promising home; school pathway unresolved |
| 5.5/10 | P03 — 1-19236 119 Avenue | Good outdoor/commute candidate; school tradeoff |
| 5.5/10 | P15 — 14-22128 48A Avenue | Good garage/outdoor option if two bedrooms suffice |
| 5.5/10 | P17 — 35-2450 Lobb Avenue | Outdoor/commute candidate; academic tradeoff |
| 5.5/10 | P19 — 3-98 Begin Street | Yard option; parking/tax evidence needs care |
| 5.5/10 | P20 — 2-2990 Mariner Way | Large-yard candidate; arterial/older strata checks |
| 5.5/10 | P21 — 11-23986 104 Avenue | Affordable yard/garage option; academic tradeoff |
| 5.5/10 | P23 — 77-20350 53 Avenue | Low-cost family-yard benchmark |
| 5.5/10 | P25 — 49-19760 55 Avenue | Newer yard townhouse; school/commute tradeoff |
| 5.5/10 | P26 — 37-20449 66 Avenue | Conditional — cheapest in batch, oldest build |
| 5.5/10 | P43 — 37-20460 66 Avenue | Benchmark — 2-bed townhouse comparator |
| 5.5/10 | P49 — 23-15 Forest Park Way | Conditional fit — yard + corner, 2-bed |
| 5.5/10 | P50 — 57-65 Foxwood Drive | Conditional fit — 3-bed Heritage Mountain, patio not yard |
| 5.0/10 | P06 — 15669 20 Avenue | Conditional smaller-home option |
| 5.0/10 | P70 — 20543 50a Avenue | Conditional — detached with advertised permitted suite, above target |
| 5.0/10 | P14 — 42-19141 124 Avenue | Budget/space fit; academic tradeoff |
| 5.0/10 | P22 — 38-11851 232 Street | Newer space/garage comparator; yard unresolved |
| 5.0/10 | P44 — 107-2228 Welcher Avenue | Benchmark — ground-floor yard apartment comparator |
| 5.0/10 | P45 — 4-12070 207a Street | Benchmark — 2-bed end-unit comparator |
| 4.5/10 | P01 — 3363 Sefton Street | Budget-friendly; evidence too weak to shortlist |
| 4.5/10 | P08 — 12326 Aurora Street | Strong yard; affordability/academics tradeoff |
| 4.5/10 | P18 — 109-550 Seaborne Place | Yard-apartment strategy comparator; status concern |
| 4.5/10 | P24 — 11-6555 192A Street | Lower-cost two-bedroom comparator |
| 4.0/10 | P07 — 24222 103 Avenue | Suite strategy comparator; weaker budget fit |
| 3.5/10 | P09 — 6926 190 Street | Conditional suite example; yard uncertain |
| 3.0/10 | P10 — 27191 28A Avenue | Hold: expensive unfinished rental plan |
| 2.5/10 | P11 — 20030 48 Avenue | Hold: conversion project exceeds current brief |
| 2.0/10 | P12 — 4536 208 Street | Weak current fit |

## P01 — 3363 Sefton Street

**4.5/10 · Budget-friendly; evidence too weak to shortlist · low confidence**

Total monthly planning estimate ~$4,052/mo, within the $5,000 total target; lowest mortgage in the sample (~$2,775) and an advertised small fenced yard; McLean Park has a modelled walking route.

Now pending (close $738,000, contract change 2026-09-13) — no longer an active candidate; retained as a pricing comparable. School assignments remain unresolved, so your two highest priorities cannot yet be assessed. Small yard and older strata need closer review. Do not advance on price alone.

Important notes:

- Pending as of Oct 25, 2026 (close $738,000 vs $739,000 asking); retained as a pricing comparable.
- Tax $2,990.63 (2025) and strata $370/mo verified from the Zolo listing page; school assignment still unresolved.
- School names shown are nearest-school fallbacks. Small advertised yard (~284 sqft) and older strata need review.

## P02 — 27-1338 Hames Crescent

**5.5/10 · Promising home; school pathway unresolved · low confidence**

Total monthly planning estimate ~$4,756/mo, within the $5,000 total target (mortgage ~$3,405); advertised yard and particularly close Galloway Park suit daily family use.

**Availability update 2026-10-25: pending** — Zolo shows status Pending with a $835,000 close price (contract status change 2026-09-24). No longer an active listing; retain as a Burke Mountain pricing comparable.

Elementary evidence conflicts and middle assignment remains unresolved, weakening confidence in your top priorities. Burke Mountain school completion is now scheduled for Fall 2027. Transit roughly 75–105 minutes; unit exposure needs checking.

Important notes:

- Elementary assignment conflicts; nearest Smiling Creek shown as a fallback.
- Burke Mountain school completion is scheduled for Fall 2027; do not assume current enrolment or assignment.
- Confirm yard rights and actual unit exposure near the school/sports fields.

## P03 — 1-19236 119 Avenue

**5.5/10 · Good outdoor/commute candidate; school tradeoff · low confidence**

**Availability update 2026-11-01: pending** — Zolo shows status Pending with an $800,000 close price. No longer an active listing; retain as a Pitt Meadows pricing comparable.

Total monthly planning estimate ~$4,907/mo, within the $5,000 total target (mortgage ~$3,404); larger advertised fenced yard and Hoffmann Park support outdoor life. Weekday WCE-based transit roughly 65–85 minutes is among the better options.

Elementary academic indicator is 5.0/10 and school safety is unproven. Catchment, yard rights, flood exposure and the peak-only WCE schedule require checking.

Important notes:

- Check flood exposure and insurance before advancing.
- West Coast Express is directional weekday peak service; off-peak travel is materially longer.
- Confirm exclusive-use rights to the advertised large yard.

## P04 — 9-8968 208 Street

**6.0/10 · Promising if buffered from 208 Street · low confidence**

**Availability update 2026-11-22: removed** — Zolo shows status Terminated, contract status change 2026-10-26; REALTOR.ca listing page now 404s. No close price shown; removal is not evidence of a sale. Note: the Oct 26 termination date precedes the Nov 1 relist note (new MLS R3178573 at $786,000) — the sequence is unresolved. No longer an active candidate; retain as a Walnut Grove pricing comparable.

Total monthly planning estimate ~$4,443/mo, within the $5,000 total target (mortgage ~$3,042); advertised fenced yard, park access and the strongest elementary academic indicator in this sample (7.3/10). K–7 pathway covers middle-school ages.

**Availability update 2026-10-25: confirmed active** — REALTOR.ca lists it for sale at $799,900, 16 days on site, open house Oct 25, 2:00–4:00 pm. Strata fee confirmed $481.42/month.

The complex is on an arterial corridor. Unit 9’s yard/front/rear exposure is a potential deal breaker under your preference; school safety is unproven. Transit roughly 80–110 minutes.

Important notes:

- 208 Street is an arterial: unit 9’s exact position and yard buffering could decide fit.
- Floor area differs across sources (1,686 vs 1,695 sqft); confirm strata fee and depreciation report.

## P05 — 94-8068 207 Street

**6.5/10 · Best current fit to investigate · low confidence**

Total monthly planning estimate ~$4,461/mo, within the $5,000 total target without relying on rent (mortgage ~$3,120); fenced yard, nearby Yorkson park and 6.8/10 elementary academic indicator.

**Availability update 2026-10-25: pending** — Zolo shows status Pending with a $785,000 close price (contract status change 2026-09-30). No longer an active listing; retain as a Willoughby pricing comparable.

School safety remains unproven; future secondary transition, yard usability and direct exposure near the 80/208 corridor need confirmation. Transit roughly 85–115 minutes exceeds your ideal.

Important notes:

- Secondary pathway is expected to change from R.E. Mountain to Emery Dosdall in September 2027; verify current district rules.
- Obtain depreciation report, fee inclusions and yard dimensions; check exposure near 80 Avenue/208 Street.

## P06 — 15669 20 Avenue

**5.0/10 · Conditional smaller-home option · low confidence**

**Availability update 2026-12-06: pending** — Zolo shows status Pending with a $685,000 close price (contract status change Nov 25, 2026). No longer an active listing; retain as a South Surrey pricing comparable.

Total monthly planning estimate ~$3,971/mo, within the $5,000 total target (mortgage ~$2,548); fenced yard and nearby park lead. Elementary academic indicator 6.4/10 offers a reasonable academic lead.

Only two bedrooms; 20 Avenue traffic exposure and shared duplex obligations remain unresolved. No-fee estimate is not proof of no shared costs. School safety is unproven; transit roughly 85–120 minutes.

Important notes:

- Only two bedrooms.
- Monthly strata uses a $0 comparable-based estimate; shared insurance and repair obligations remain unresolved.
- 20 Avenue frontage needs a traffic/noise check.

## P07 — 24222 103 Avenue

**4.0/10 · Suite strategy comparator; weaker budget fit · low confidence**

**Availability update 2026-12-13: removed** — Zolo shows status Terminated, contract status change Dec 8, 2026; no close price shown and no relist found. No longer an active candidate; retain as an Albion pricing comparable.

Advertised existing one-bedroom suite, fenced yard and Albion Park lead; newer $1.089M listing modestly improves cost versus the previous sample.

Total monthly planning estimate ~$5,974–$6,174/mo after modelled rent, above the $5,000 total target; needs ~$3,600/mo gross rent to meet it. Small lot limits yard; academics and school safety need evidence. Permits, tenancy and rent must be established.

Important notes:

- Suite permits, tenancy and achievable rent are unverified; total after modelled rent ~$5,974–$6,174/mo, above the $5,000 total target.
- Small 2,409 sqft lot limits outdoor space.
- Relisted at $1.089M under R3171788; prior $1.099M observation is preserved.

## P08 — 12326 Aurora Street

**4.5/10 · Strong yard; affordability/academics tradeoff · low confidence**

**Availability update 2026-11-01: confirmed active** — price reduced to $1,059,000 (was $1,099,000).

Large flat advertised backyard and Harry Hooge Park access; an existing-suite claim offers a rental strategy worth comparing.

Total monthly planning estimate ~$5,948–$6,148/mo after modelled rent, above the $5,000 total target; needs ~$3,550/mo gross rent to meet it. Elementary indicator is 3.1/10; safety, suite permits, tenancy and repair condition are unresolved.

Important notes:

- Large advertised backyard is a strength, but total after modelled rent ~$5,948–$6,148/mo is above the $5,000 total target.
- Verify suite permits, tenancy and repair condition; advertised tax figure is from 2024.

## P09 — 6926 190 Street

**3.5/10 · Conditional suite example; yard uncertain · low confidence**

Advertised existing suite and particularly close Hazelgrove Park; school conduct procedures are documented.

Total monthly planning estimate ~$5,968–$6,006/mo after modelled rent, above the $5,000 total target; needs ~$3,400/mo gross rent to meet it. Grass backyard is unestablished, elementary academic indicator is 4.9/10, and no school safety outcome comparison exists. Suite legality and exposure need checking.

Important notes:

- Grass backyard is not established; advertised outdoor area includes patio/gated parking.
- Verify suite permits and tenancy; total after modelled rent ~$5,968–$6,006/mo is above the $5,000 total target.
- Surrey crime series are affected by the police-service transition.

## P10 — 27191 28A Avenue

**3.0/10 · Hold: expensive unfinished rental plan · low confidence**

**Availability update 2026-11-01: relisted** — now under new MLS R3178751 at $1,099,000 (was R3147707 at $1,199,000); confirmed active.

Large yard/workshop, map-supported school pathway and a 6.4/10 elementary academic indicator.

Total monthly planning estimate ~$6,008/mo without verified rent, well above the $5,000 total target (mortgage ~$4,250). Suite is unfinished and measurements/claims conflict. Long transit (roughly 120–160 minutes), and park walk may exceed 30 minutes. School safety remains unproven.

Important notes:

- Unfinished suite: no rental income counted. Budget renovations and permits before considering rental offsets.
- Bedroom/bathroom and floor-area descriptions conflict.
- Long commute; rough park walk estimate can exceed 30 minutes.

## P11 — 20030 48 Avenue

**2.5/10 · Hold: conversion project exceeds current brief · low confidence**

Large lot and Sendall Gardens walking access; a separate middle-school pathway is identified preliminarily.

Total monthly planning estimate ~$7,423/mo without rent, plus conversion costs, well above the $5,000 total target (mortgage ~$5,385). Elementary academic indicator is 3.3/10. Junction exposure, school safety and legal suite feasibility are unresolved; transit roughly 95–130 minutes.

Important notes:

- Suite is conversion potential only: no rental income counted.
- Total monthly planning estimate ~$7,423/mo is well above the $5,000 total target before conversion costs; check frontage/turning traffic near 200 Street.

## P12 — 4536 208 Street

**2.0/10 · Weak current fit · low confidence**

**Availability update 2026-12-13: relisted** — now under new MLS R3188292 at $1,029,900 (was R3163557 at $1,099,000), listed ~Dec 7, 2026; confirmed active; open house Dec 13, 12:00–4:00 pm.

Newer construction and park/trail access may appeal; preliminary school pathway includes a separate middle school.

Total monthly planning estimate ~$6,279/mo at the relist price with no verified rental offset, above the $5,000 total target (mortgage ~$4,426). Usable backyard is unestablished; 208 Street arterial exposure directly conflicts with your quiet-street preference. GST, rental configuration and school safety remain unresolved.

Important notes:

- 208 Street arterial exposure and unestablished usable backyard conflict with key preferences.
- Wet bar/bedroom is not a verified rental suite; no rent offset counted.
- Confirm GST inclusion, rebate eligibility and any shared obligations.

## P13 — 8-19240 119 Avenue

**6.0/10 · Lower-cost yard candidate · low confidence**

**Availability update 2026-11-01: sold** — Zolo shows status Closed, close date 2026-10-29, close price $655,000. No longer an active listing; retain as a Pitt Meadows pricing comparable.

Total monthly planning estimate ~$3,847/mo, well within the $5,000 total target; strong budget margin, three bedrooms, unusually large advertised yard and storage.

Elementary academic indicator is moderate; safety, flood exposure, strata condition and yard rights still need verification.

Important notes:

- Elementary academic indicator is moderate; safety, flood exposure, strata condition and yard rights still need verification.
- Rough park walking range crosses the 30-minute target; verify a practical entrance/route.

## P14 — 42-19141 124 Avenue

**5.0/10 · Budget/space fit; academic tradeoff · low confidence**

**Availability update 2026-11-01: pending** — Zolo shows status Pending with a $701,000 close price (Zolo asking shown $733,000). No longer an active listing; retain as a Pitt Meadows pricing comparable.

Four advertised bedrooms, a fenced yard and a total monthly planning estimate ~$4,208/mo, within the $5,000 total target.

Highland Park elementary indicator is 3.1/10; verify school fit and safety. Only one parking space is advertised; Lougheed crossing/exposure needs checking.

Important notes:

- Highland Park elementary indicator is 3.1/10; verify school fit and safety. Only one parking space is advertised; Lougheed crossing/exposure needs checking.

## P15 — 14-22128 48A Avenue

**5.5/10 · Good garage/outdoor option if two bedrooms suffice · low confidence**

**Availability update 2026-11-01: confirmed active** — price reduced to $810,000 (was $814,900).

Total monthly planning estimate ~$4,386/mo, within the $5,000 total target; nearby activity park, newer build and unusually large advertised garage.

Only two bedrooms; long transit and unverified school safety are meaningful tradeoffs. Check garage dimensions, yard boundaries and strata documents.

Important notes:

- Only two bedrooms; long transit and unverified school safety are meaningful tradeoffs. Check garage dimensions, yard boundaries and strata documents.

## P16 — 114-21928 48th Avenue

**6.5/10 · Strong additional family candidate · low confidence**

Three bedrooms, a yard, a total monthly planning estimate ~$4,200/mo (within the $5,000 total target) and nearby activity park; James Hill academic indicator 6.0/10.

**Availability update 2026-10-25: removed** — source listing page states "Listing no longer available". No price or status detail shown; removal is not evidence of a sale. No longer an active candidate; retain as a Murrayville pricing comparable.

School safety remains unproven, commute is long, and older strata/depreciation and unit exposure require review.

Important notes:

- School safety remains unproven, commute is long, and older strata/depreciation and unit exposure require review.

## P17 — 35-2450 Lobb Avenue

**5.5/10 · Outdoor/commute candidate; academic tradeoff · low confidence**

**Availability update 2026-12-13: pending** — Active Under Contract as of Dec 8–9, 2026; no close price shown. No longer an active candidate; retain as a Port Coquitlam pricing comparable.

Three bedrooms, advertised fenced yard and access to Gates Park; total monthly planning estimate ~$4,757/mo, just within the $5,000 total target.

École Mary Hill Elementary has no verified Fraser Institute 2023/24 rating; catchment district-confirmed Dec 6, 2026: École Mary Hill Elementary (K–5) → École Pitt River Middle (6–8) → École Riverside Secondary (9–12) — Central Community Elementary is not the catchment elementary. Strata fee is relatively high, and school safety and unit exposure need review.

Important notes:

- École Mary Hill Elementary has no verified Fraser Institute 2023/24 rating; catchment district-confirmed Dec 6, 2026: École Mary Hill Elementary (K–5) → École Pitt River Middle (6–8) → École Riverside Secondary (9–12) — Central Community Elementary is not the catchment elementary. Strata fee is relatively high, and school safety and unit exposure need review.
- Rough park walking range crosses the 30-minute target; verify a practical entrance/route.

## P18 — 109-550 Seaborne Place

**4.5/10 · Yard-apartment strategy comparator; status concern · low confidence**

**Availability update 2026-11-01: pending confirmed** — Zolo shows status Pending with a $735,000 close price, resolving the prior listing-vs-Resider conflict in favour of Pending. No longer an active listing; retain as a yard-apartment strategy comparator.

Private yard without townhouse stairs, underground parking and total monthly planning estimate ~$4,082/mo, within the $5,000 total target; Blakeburn indicator 6.2/10.

Two bedrooms and higher strata fees; ground-floor privacy/flood/insurance and yard rights need checks. Confirmed Pending 2026-11-01 with a $735,000 close price shown — no longer an active candidate.

Important notes:

- Confirmed Pending 2026-11-01 (close price $735,000 shown); keep as a yard-apartment strategy comparator.
- Confirm legal/exclusive-use yard rights, ground-floor privacy and strata inclusions.

## P19 — 3-98 Begin Street

**5.5/10 · Yard option; parking/tax evidence needs care · low confidence**

Three bedrooms, fenced yard and total monthly planning estimate ~$4,701/mo, within the $5,000 total target; potentially shorter downtown access than outer suburbs.

Tax $2,843 (2025) filled from REW.ca Nov 15, 2026. Floating stall is not a second exclusive space; road noise, school assignment and safety need checking.

Important notes:

- Tax $2,843 (2025) filled from REW.ca Nov 15, 2026; was treated as missing (published $0 rejected as a placeholder).
- One assigned parking stall; floating second stall is not guaranteed.
- Tax $2,843 (2025) filled from REW.ca Nov 15, 2026. Floating stall is not a second exclusive space; road noise, school assignment and safety need checking.

## P20 — 2-2990 Mariner Way

**5.5/10 · Large-yard candidate; arterial/older strata checks · low confidence**

Three bedrooms, large advertised yard and total monthly planning estimate ~$4,906/mo, just within the $5,000 total target; existing rail access is worth testing.

Mariner Way site exposure may conflict with your preference. Older complex, higher fees, condition and school safety need review; school leads are preliminary.

Important notes:

- Mariner Way site exposure may conflict with your preference. Older complex, higher fees, condition and school safety need review; school leads are preliminary.

## P21 — 11-23986 104 Avenue

**5.5/10 · Affordable yard/garage option; academic tradeoff · low confidence**

**Availability update 2026-11-01: confirmed active** — price reduced to $699,900 (was $749,900).

Three bedrooms, total monthly planning estimate ~$3,961/mo (within the $5,000 total target), fenced yard and large advertised double garage.

Nearest elementary academic indicator is 4.2/10; assignment and school safety need checking. 104 Avenue exposure and longer transit weaken fit.

Important notes:

- Nearest elementary academic indicator is 4.2/10; assignment and school safety need checking. 104 Avenue exposure and longer transit weaken fit.
- Rough park walking range crosses the 30-minute target; verify a practical entrance/route.

## P22 — 38-11851 232 Street

**5.0/10 · Newer space/garage comparator; yard unresolved · low confidence**

**Availability update 2026-11-01: sold** — REALTOR.ca shows sold, sale date 2026-10-28; close price not shown (shown as “to come”). No longer an active listing; retain as a Maple Ridge pricing comparable.

Four bedrooms, double garage and total monthly planning estimate ~$4,342/mo, within the $5,000 total target; newer than many sample townhouses.

Backyard not verified, 232 Street exposure needs checking, and school safety is unproven. Older REW insight record has conflicting facts; use current MLS R3175211.

Important notes:

- Backyard not verified, 232 Street exposure needs checking, and school safety is unproven. Older REW insight record has conflicting facts; use current MLS R3175211.
- Rough park walking range crosses the 30-minute target; verify a practical entrance/route.

## P23 — 77-20350 53 Avenue

**5.5/10 · Low-cost family-yard benchmark · low confidence**

Total monthly planning estimate ~$2,536/mo — the lowest in the sample — well within the $5,000 total target; three bedrooms, fenced yard and adjacent Portage Park.

Older strata with pool/clubhouse creates repair/levy questions; $508 fees and one open stall. School assignment conflicts with aggregator labels, and safety must be established.

Important notes:

- Older strata with pool/clubhouse creates repair/levy questions; $508 fees and one open stall. School assignment conflicts with aggregator labels, and safety must be established.

## P24 — 11-6555 192A Street

**4.5/10 · Lower-cost two-bedroom comparator · low confidence**

**Availability update 2026-11-08: confirmed active** — price reduced to $634,880 (was $655,880).

Total monthly planning estimate ~$3,363/mo, well within the $5,000 total target, and three parking spaces advertised; Katzie nearby-school indicator 6.3/10.

Only two bedrooms and yard is unverified. Confirm exact unit details, garage layout, school assignment/safety and 192 Street buffering; older advertisements show $674,880.

Important notes:

- Only two bedrooms and yard is unverified. Confirm exact unit details, garage layout, school assignment/safety and 192 Street buffering; older advertisements show $674,880.
- Rough park walking range crosses the 30-minute target; verify a practical entrance/route.

## P25 — 49-19760 55 Avenue

**5.5/10 · Newer yard townhouse; school/commute tradeoff · low confidence**

**Availability update 2026-11-01: pending** — Zolo shows status Pending with a $760,000 close price. No longer an active listing; retain as a Langley City pricing comparable.

Three bedrooms, fenced yard, garage and total monthly planning estimate ~$4,118/mo, within the $5,000 total target; newer construction than older budget options.

Listing-labelled elementary indicator 3.3/10 and school safety need close attention. Tandem parking, rooftop maintenance and actual road exposure require review; future SkyTrain is not current service.

Important notes:

- Listing-labelled elementary indicator 3.3/10 and school safety need close attention. Tandem parking, rooftop maintenance and actual road exposure require review; future SkyTrain is not current service.

## P26 — 37-20449 66 Avenue

**5.5/10 · Conditional — cheapest in batch, oldest build · low confidence**

Lowest asking price in the batch ($734,900); total monthly planning estimate ~$3,983/mo at 4.75%/25yr with $250k down (mortgage-only ~$2,752/mo); strata $331.52/mo and tax $2,929.66 (2026) verified Nov 8, 2026; fenced yard; air conditioning; double tandem garage plus driveway for a 3rd vehicle; large 152-unit complex (Nature's Landing, built 2005-2006) with established grounds; Routley Park (playground, sports courts) roughly 10-20 min walk.

Oldest build in the batch (2006); strata and tax verified Nov 8, 2026 (see above); 82 days on market; elementary school lead (R.C. Garnett) has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- Strata $331.52/mo and tax $2,929.66 (2026) filled from Zolo Nov 8, 2026.
- Year built 2006 is confirmed from the strawhomes listing index for R3152853; complex built 2005-2006.
- Asking price is not a sale price.

## P27 — 17-8120 200a Street

**6.5/10 · Promising — newest build, fees verified, smallest floor area · low confidence**

Newest build in the batch (2024); corner unit with air conditioning; private fenced yard and sunny deck; double side-by-side garage; strata ($336.91/mo) and tax ($3,610.34, 2025) fully verified; Willoughby Elementary has a verified Fraser Institute 2023/24 score of 6.8; Yorkson Community Park (new accessible playground, spray park, pumptrack) roughly 9-18 min walk; open house Oct 25, 2:00 pm.

Highest asking price in the batch ($839,000) and smallest floor area (1,392 sqft); total monthly planning estimate ~$4,680/mo at 4.75%/25yr with $250k down — within the $5,000 total target; listing text once said offers to be presented Sep 15, 2026 (stale); now pending (close $825,000, checked Nov 15, 2026) — retained as a priced comparable; catchment and school safety unverified.

Important notes:

- Mortgage-only ~$3,342/mo; total monthly planning estimate ~$4,680/mo.
- Price change Sep 25, 2026: -$10,000 (implied original $849,000). A stale duplicate listing shows the same unit at $948,000 under old MLS R3117232 — not a price rise; the listing went pending Nov 15, 2026 (close $825,000); it was R3161671 at $839,000.
- Asking price is not a sale price.

## P28 — 32-9525 204 Street

**6.0/10 · Promising — walk-out fenced yard, strong elementary lead · low confidence**

**Availability update 2026-11-22: confirmed active** — price reduced to $749,900 (was $774,900; cut $25,000). Open house Nov 22, 2:00–3:30 pm.

Walk-out fenced backyard with a pathway to the complex playground; described as in the quieter part of the 106-unit TIME complex (built 2010); 1,477 sqft; Gordon Greenwood Elementary has a verified Fraser Institute 2023/24 score of 7.3, the strongest elementary lead in this batch; Walnut Grove Community Park (playground, community centre pool) roughly 14-26 min walk; listed Sep 28, 2026. Total monthly planning estimate ~$4,173/mo at 4.75%/25yr with $250k down — within the $5,000 total target; strata $422.25/mo and tax $3,020.08 (2026) verified Nov 8, 2026.

Strata $422.25/mo and tax $3,020.08 (2026) verified for unit 32 Nov 8, 2026; total ~$4,173/mo (mortgage-only ~$2,837/mo); same-complex unit 98 is pending at a $787,500 close price (Oct 7, 2026) — context only; catchment and school safety unverified.

Important notes:

- Unit 32's own figures ($422.25/mo strata, $3,020.08 tax, 2026) filled from Zolo Nov 8, 2026. Unit 98's fees ($478.40/mo strata, $2,756.31 tax for 2025) belong to a different unit and must not be attributed to unit 32.
- Floor area conflicts across sources (Redfin 1,294 sqft vs Zolo/vancouvernashdom/EstateBlock 1,477 sqft — record keeps 1,477).
- Asking price is not a sale price.

## P29 — 51-4967 220 Street

**6.0/10 · Promising — lowest verified carrying cost, smallest floor area · low confidence**

**Availability update 2026-11-22: confirmed active** — price $749,900 (cut $20,000 on Nov 5); open house Nov 22, 2:00–4:00 pm (listing text and Zolo agree; the earlier 1–3pm time appears superseded).

Lowest verified carrying cost in the batch: strata $381.68/mo and tax $2,528.19 (2026); total monthly planning estimate ~$4,092/mo at 4.75%/25yr with $250k down — within the $5,000 total target; price cut $20,000 (Nov 5) to $749,900; fenced yard off the kitchen; playground in the complex; 3 parking spaces (2 covered); east/west-facing layout; open house Nov 22, 2-4 pm; listing updated Nov 5, 2026.

Smallest floor area in the batch (1,337 sqft; listing text says 1,344 sqft — discrepancy to note); catchment district-confirmed Oct 25, 2026: James Hill Elementary (Fraser 2023/24 score 6.0) → H.D. Stafford Middle → Langley Secondary — Alex Hope is not the catchment elementary and Langley Fundamental is a choice school, not the catchment secondary; 59 days on market; school capacity, before/after care and school safety unverified.

Important notes:

- Floor area 1,337 sqft confirmed by three structured sources (vancouvernashdom data block, Zolo FAQ, Strawhomes); the 1,344 figure appears only in the listing's marketing prose.
- Mortgage-only ~$2,837/mo; total monthly planning estimate ~$4,092/mo.
- Asking price is not a sale price.

## P30 — 29-5515 199a Street

**6.0/10 · Promising — largest floor area, highest strata · low confidence**

**Availability update 2026-11-08: confirmed active** — price reduced to $749,000 (was $769,900).

Largest floor area in the batch (1,710 sqft); 2020 build; end unit; fenced yard plus patio plus rooftop deck; double tandem garage; Langley City location with Douglas Park (inclusive playground, seasonal spray park) roughly 8-16 min walk; listed Oct 15, 2026. Price cut $20,900 (Nov 3) to $749,000.

Highest strata fee in the batch ($443/mo); taxes $3,702 (2026); total monthly planning estimate ~$4,245/mo at 4.75%/25yr with $250k down — within the $5,000 total target; Nicomekl Elementary has no verified Fraser Institute 2023/24 score; 2 of the 4 baths are partial; catchment and school safety unverified.

Important notes:

- Tax year confirmed 2026 ($3,702) from Zolo Nov 8, 2026.
- Mortgage-only ~$2,832/mo; total monthly planning estimate ~$4,245/mo.
- Asking price is not a sale price.

## P31 — 13-621 Langside Avenue

**7.0/10 · Promising research candidate — transit-strong · low confidence**

Strata ($371.47/mo) and tax ($3,093.03, 2025) verified; underground garage with 2 side-by-side stalls plus a storage locker; private deck and fenced backyard; Burquitlam Park and Cottonwood Park roughly 6-12 min walk; transit 45-60 min to Waterfront Station via Burquitlam SkyTrain — the shortest transit range in this batch; 2010 build.

Asking $889,900 for 1,340 sqft — the highest price in the batch relative to floor area; total monthly planning estimate ~$4,981/mo at 4.75%/25yr with $250k down, just within the $5,000 total target; Mountain View Elementary has no verified Fraser Institute 2023/24 rating; catchment district-confirmed Oct 27, 2026: Mountain View Elementary (K–5) → École Banting Middle (6–8) → Port Moody Secondary (9–12) — Miller Park is not the catchment elementary and École Dr. Charles Best is the French Immersion choice secondary, reachable only via Program of Choice; school capacity, before/after care and school safety unverified.

Important notes:

- Mortgage-only ~$3,631/mo; total monthly planning estimate ~$4,981/mo.
- Asking price is not a sale price.

## P32 — 112-1225 Mitchell Street

**6.5/10 · Promising — newest build, Burke Mountain · low confidence**

**Availability update 2026-12-13: pending** — Zolo shows status Pending with an $825,000 close price (contract status change Nov 30, 2026). No longer an active candidate; retain as a Burke Mountain pricing comparable.

Newest build in the batch (2021); 3 bed / 3 bath; strata ($318.02/mo) and tax ($3,592.13, 2025) verified; private fenced backyard; double tandem garage; Riley Park (playground, lookout) roughly 14-22 min walk.

Bath-count discrepancy: listing text says 2.5 bath while the Zolo header says 3 bath — recorded as 3, verify; total monthly planning estimate ~$5,025/mo at 4.75%/25yr with $250k down — just above the $5,000 total target (by ~$25/mo); transit 60-80 min to Waterfront Station via Coquitlam Central; Leigh Elementary has a verified Fraser Institute 2023/24 score of 5.9; catchment and school safety unverified.

Important notes:

- Bath count is unresolved: listing text 2.5 bath vs Zolo header 3 bath.
- Mortgage-only ~$3,683/mo; total monthly planning estimate ~$5,025/mo.
- Asking price is not a sale price.

## P33 — 17-2560 Pitt River Road

**6.5/10 · Promising — Citadel, low strata · low confidence**

**Availability update 2026-11-22: confirmed active** — price reduced to $870,000 (was $879,000; cut $9,000 on Nov 19, 2026). Open house Nov 22, 2:00–4:00 pm.

Lowest strata in the batch ($295.73/mo); tax $3,199.40 (2025) verified; 2019 build; fenced yard/patio; double garage; Gates Park (playground, sports fields, Traboulay PoCo Trail) roughly 12-20 min walk; WCE/bus transit 55-80 min to Waterfront Station.

Unit position relative to busy Pitt River Road is unresolved — the complex fronts the arterial; total monthly planning estimate ~$4,793/mo at 4.75%/25yr with $250k down — within the $5,000 total target; Central Community Elementary has a verified Fraser Institute 2023/24 score of 3.9; catchment and school safety unverified.

Important notes:

- Unit position relative to Pitt River Road is unresolved — check on site.
- Mortgage-only ~$3,518/mo; total monthly planning estimate ~$4,793/mo.
- Asking price is not a sale price.

## P34 — 40-1355 Citadel Drive

**6.0/10 · Promising — largest floor area, 4 bedrooms · low confidence**

Largest floor area in the batch (1,917 sqft); 4 bedrooms; end unit with a private yard and balcony; strata ($408.42/mo) and tax ($3,414.68, 2025) verified; double garage; Castle Park (playground, splash park, trails) roughly 12-20 min walk; open house Oct 25, 2:00-5:00 pm.

Oldest build in the batch (1989); elementary catchment confirmed Hazel Trembath via the SD43 Baragar locator (Oct 25, 2026); Castle Park is not the catchment school; listing records pets No Cats, No Dogs — verify with strata; total monthly planning estimate ~$4,979/mo at 4.75%/25yr with $250k down — just within the $5,000 total target; transit 60-85 min to Waterfront Station.

Important notes:

- Elementary catchment confirmed: Hazel Trembath Elementary (K–5), École Citadel Middle (6–8), École Riverside Secondary (9–12) — district-confirmed via the SD43 Baragar locator, Oct 25, 2026.
- Listing data records pets as No Cats, No Dogs — verify with strata.
- Mortgage-only ~$3,569/mo; total monthly planning estimate ~$4,979/mo.
- Asking price is not a sale price.

## P35 — 21-12268 189a Street

**6.5/10 · Promising — Hoffmann Park at the door, WCE mornings · low confidence**

Private hedged rear yard and patio in Meadow Lane Estates; Hoffmann Park roughly 3-8 min walk — the closest park in the batch; double side-by-side garage; WCE weekday mornings from Pitt Meadows station (46 min on train) with a 55-75 min transit range to Waterfront Station; 1,611 sqft.

Tax $4,968 (2024) filled from REW Nov 8, 2026; strata fee still not shown, so true monthly cost is still unknown (mortgage-only ~$3,176/mo); 1993 build; Highland Park Elementary has a verified Fraser Institute 2023/24 score of 3.1; WCE runs weekday mornings only westbound — all-day bus + SkyTrain is materially longer; catchment and school safety unverified.

Important notes:

- Tax $4,968 (2024) filled from REW Nov 8, 2026; strata fee still not shown — verify from the listing sheet before any cost comparison.
- WCE runs weekday mornings only westbound; outside that window transit is materially longer.
- Building facts (bccondosandhomes): Meadow Lane Estates, built 1992, 55 units; pets allowed with restrictions; rentals not allowed.
- Asking price is not a sale price.

## P36 — 23-12018 237 Street

**7.0/10 · Promising — lowest price in batch, $80k cut · low confidence**

Lowest asking price in the batch ($699,900); total monthly planning estimate ~$3,863/mo at 4.75%/25yr with $250k down — within the $5,000 total target; 2023 build; fully fenced backyard, private patio and corner unit; double garage plus a 3rd space; strata ($324.82/mo) and tax ($4,126.16, 2025) verified; Maple Ridge Park roughly 14-20 min walk.

$80,000 price cut on Oct 13 — confirm the reason with the listing agent; tax is high for the price ($4,126.16, 2025); transit 75-105 min to Waterfront Station via Maple Meadows WCE; Blue Mountain Elementary has no verified Fraser Institute 2023/24 rating; catchment district-confirmed Oct 27, 2026: Blue Mountain Elementary (K–7) → Garibaldi Secondary (8–12) — Alexander Robinson is not the catchment elementary and Thomas Haney is not the catchment secondary; school capacity, before/after care and school safety unverified. SD42 warns a child may not be assigned to the catchment school if the building is at capacity.

Important notes:

- Price cut of $80,000 on Oct 13, 2026 (implied original $779,900) — no reason stated anywhere public; ask the listing agent before relying on the asking price.
- Mortgage-only ~$2,553/mo; total monthly planning estimate ~$3,863/mo.
- Asking price is not a sale price.

## P37 — 30-13260 236 Street

**6.5/10 · Promising — Silver Valley, 4 bedrooms · low confidence**

**Availability update 2026-11-29: relisted** — now under new MLS R3185791 at $730,000 (was R3177346 at $750,000); confirmed active; listed Nov 23, 2026. Open house Nov 29, 1:00–3:00 pm.

4 bedrooms; 2017 build; fully fenced front yard and corner unit; strata ($394.60/mo) and tax ($4,365.17, 2026) verified; Maple Ridge Park roughly 7-11 min walk — the closest park in the batch; single garage plus a 2nd space.

Total monthly planning estimate ~$4,136/mo at 4.75%/25yr with $250k down, within the $5,000 total target; tax is high ($4,365.17, 2026); transit 80-110 min to Waterfront Station — the longest range in the batch; Harry Hooge Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- Mortgage-only ~$2,724/mo; total monthly planning estimate ~$4,136/mo.
- Relisted Nov 29, 2026 under new MLS R3185791 at $730,000 (was $750,000); open house Nov 29, 1:00–3:00 pm.
- Asking price is not a sale price.

## P38 — 4-11282 Cottonwood Drive

**6.0/10 · Promising — largest floor area, highest carrying cost · low confidence**

**Availability update 2026-11-22: pending** — Zolo shows status Pending with a $775,000 close price (contract status change Oct 31, 2026). No longer an active listing; retain as a Maple Ridge pricing comparable.

Largest floor area in the batch (2,199 sqft); covered patio and fenced yard with a walk-out lower level; end unit; double garage plus 2 driveway spaces (4 total); strata ($513.28/mo) and tax ($4,599.57, 2025) verified; Kanaka Creek Regional Park roughly 20-28 min walk.

Highest strata and tax in the batch — total monthly planning estimate ~$4,700/mo at 4.75%/25yr with $250k down — within the $5,000 total target; desktop geocode puts the complex ~1.5 km south of Lougheed Hwy, so 'only seconds' is marketing — direct highway exposure unlikely, but check noise and the unit's position on site; 2007 build; Kanaka Creek Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- Desktop geocode (Oct 25, 2026) puts the complex ~1.5 km south of Lougheed Hwy — 'only seconds' is marketing; direct highway exposure unlikely, but check on site.
- Mortgage-only ~$3,120/mo; total monthly planning estimate ~$4,700/mo.
- Asking price is not a sale price.

## P39 — 26-15850 85 Avenue

**6.5/10 · Promising — Fleetwood, low strata · low confidence**

4 bedrooms; 2021 build; private fenced yard; lowest strata in the batch ($289.70/mo); tax $3,453.65 (2026) verified; Fleetwood Park roughly 7-12 min walk; single garage plus carport; drive 35-55 min and transit 60-85 min to Waterfront Station via Surrey Central/King George — the shortest ranges in the batch.

88 days on market with a $20,000 cut on Sep 21 — confirm the reason; Walnut Road Elementary confirmed closed to out-of-catchment registration for 2025-26; 2026-27 status not yet published, so capacity needs checking; total monthly planning estimate ~$4,230/mo at 4.75%/25yr with $250k down — within the $5,000 total target; Walnut Road Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- 88 days on market with a $20,000 cut Sep 21, 2026 — confirm the reason.
- Walnut Road Elementary confirmed closed to out-of-catchment registration for 2025-26 (Surrey Schools registration page); 2026-27 status not yet published — check capacity.
- Mortgage-only ~$2,979/mo; total monthly planning estimate ~$4,230/mo.
- Asking price is not a sale price.

## P40 — 14-6945 185 Street

**7.0/10 · Promising — Clayton Park at the door · low confidence**

**Availability update 2026-11-29: confirmed active** — live-browser check at $775,000 (MLS R3173710).

Fully fenced sunny turf yard; oversized double side-by-side garage; strata ($316.39/mo) and tax ($3,653.77, 2026) verified; Clayton Park roughly 4-8 min walk — the closest park in the batch; 2016 build; open house Oct 25, 2-4 pm.

Secondary catchment confirmed École Salish via the SD36 Baragar locator (Oct 25, 2026); elementary is Regent Road Elementary, not Hillcrest; total monthly planning estimate ~$4,273/mo at 4.75%/25yr with $250k down — within the $5,000 total target; the future Clayton SkyTrain station is not operating, so it is not counted; Hillcrest Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- Catchment confirmed: Regent Road Elementary (K–7) and École Salish Secondary (8–12) — district-confirmed via the SD36 Baragar locator, Oct 25, 2026.
- Mortgage-only ~$2,979/mo; total monthly planning estimate ~$4,273/mo.
- Asking price is not a sale price.

## P41 — 11382 240 Street

**6.0/10 · Promising but busy-road tradeoff · low confidence**

Detached house with an advertised legal, self-contained suite — the detached-plus-suite strategy in the sample at $1,099,999; 5 bed / 3 bath, 3,539 sqft; 2006 build; double garage plus RV/trailer parking (6 total spaces) and lane access; lot 6,005 sqft; tax $8,379 (year unverified).

Direct frontage on 240 Street, a busy collector/arterial — road noise flagged, and it fails the no-direct-busy-road preference; no private/fenced yard described; original roof and furnace (2006); suite permit and tenancy status unverified and no rent modelled, so the suite cannot be counted toward the $5,000 total target; total monthly planning estimate ~$6,988/mo at 4.75%/25yr with $250k down, well above the $5,000 total target; Kanaka Creek Regional Park is 25-40 min walk; transit 80-110 min to Waterfront Station.

Important notes:

- Suite is advertised legal/self-contained, but permit and tenancy are unverified and no rent is modelled — do not count rental income.
- Direct frontage on 240 Street: road noise needs an on-site check.
- Mortgage-only ~$4,823/mo; total monthly planning estimate ~$6,988/mo (no strata — detached).
- Asking price is not a sale price.

## P42 — 2663 275a Street

**6.5/10 · Promising — detached with suite, confirmed active · low confidence**

**Availability update 2026-11-01: confirmed active** — REW.ca lists it for sale at $1,198,888; the stale Zolo sitemap removal signal was not borne out on the live page.

Detached house with an existing suite — the detached-plus-suite strategy at $1,198,888; 5 bed / 4 bath, 2,952 sqft; 2017 build; double garage (4 total spaces); Bertrand Creek views; Bertrand Creek Dog Park / Aldergrove Regional Park roughly 10-18 min walk; Shortreed Community Elementary has a verified Fraser Institute 2023/24 score of 6.4.

Relisted Nov 15, 2026 under new MLS R3183505 at $1,149,888; confirmed active. suite permit and tenancy status unverified and no rent modelled; total monthly planning estimate ~$6,979/mo at 4.75%/25yr with $250k down, well above the $5,000 total target (mortgage alone ~$5,106/mo); transit 95-130 min to Waterfront Station — the longest range in the sample; no private yard described; catchment and school safety unverified.

Important notes:

- Availability confirmed Active 2026-11-01 on REW.ca; stale Zolo sitemap removal signal not borne out.
- Suite permit and tenancy are unverified and no rent is modelled — do not count rental income.
- Mortgage-only ~$5,106/mo; total monthly planning estimate ~$6,979/mo (no strata — detached).
- Asking price is not a sale price.

## P43 — 37-20460 66 Avenue

**5.5/10 · Benchmark — 2-bed townhouse comparator · low confidence**

**Availability update 2026-11-08: pending** — Zolo shows status Pending with a $600,000 close price (contract status change 2026-10-07). No longer an active listing; retain as a Willoughby pricing comparable.

Lowest asking price among the townhouses in this expansion ($615,999); total monthly planning estimate ~$3,305/mo at 4.75%/25yr with $250k down — within the $5,000 total target; ground-floor spacious fenced back yard and south-facing balcony; strata ($398.63/mo) and tax ($2,669.26, 2026) verified; R.C. Garnett Park roughly 15-19 min walk.

2 bedrooms only — a benchmark/comparator, not a family candidate at the 3-bedroom target; single garage and only 1 total parking space, with the listing data conflicting (1 space vs 2 covered places); 2004 build; R.C. Garnett Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- 2-bedroom benchmark/comparator only — not scored as a family candidate.
- Parking fields conflict: 1 total space vs 2 covered places listed — verify.
- Mortgage-only ~$2,077/mo; total monthly planning estimate ~$3,305/mo.
- Asking price is not a sale price.

## P44 — 107-2228 Welcher Avenue

**5.0/10 · Benchmark — ground-floor yard apartment comparator · low confidence**

Lowest asking price in the whole expansion ($544,900); large fully fenced private yard with private front/back entries — the yard is the point of this comparator; Gates Park roughly 10-13 min walk; drive 35-50 min and transit 55-80 min to Waterfront Station via Port Coquitlam WCE; 2009 build; total monthly planning estimate ~$2,891/mo.

2 bedrooms and 990 sqft — a benchmark/comparator, not a family candidate at the 3-bedroom target; ground-floor apartment, not a townhouse; strata $443.42/mo and tax $2,363 (2026) verified Nov 8, 2026; total monthly planning estimate ~$2,891/mo; parking unverified; Central Community Elementary has a verified Fraser Institute 2023/24 score of 3.9; catchment and school safety unverified.

Important notes:

- 2-bedroom ground-floor apartment benchmark/comparator only — not scored as a family candidate.
- Strata $443.42/mo and tax $2,363 (2026) filled from Zolo Nov 8, 2026; parking still unverified.
- Mortgage-only ~$1,673/mo; total monthly planning estimate ~$2,891/mo.
- Building facts (bccondosandhomes): Station Hill, built 2009, 37 units; pets allowed; rentals allowed.
- Asking price is not a sale price.

## P45 — 4-12070 207a Street

**5.0/10 · Benchmark — 2-bed end-unit comparator · low confidence**

**Availability update 2026-11-22: pending** — Zolo shows status Pending with a $575,000 close price (contract status change Oct 13, 2026). No longer an active listing; retain as a Maple Ridge pricing comparable.

2-bed end-unit townhouse at $599,900; private fenced yard with patio/deck; strata ($400/mo) and tax ($4,191.79, 2025) verified; total monthly planning estimate ~$3,335/mo at 4.75%/25yr with $250k down — within the $5,000 total target; Callaghan Park roughly 14-18 min walk; single carport.

2 bedrooms only — a benchmark/comparator, not a family candidate at the 3-bedroom target; 1988 build, the oldest in this expansion; tax is high for the price ($4,191.79, 2025); transit 75-105 min to Waterfront Station; Fairview Elementary has no verified Fraser Institute 2023/24 rating; catchment and school safety unverified.

Important notes:

- 2-bedroom benchmark/comparator only — not scored as a family candidate.
- Zolo's nearby-school text names a 'Westview' elementary, but no Westview Elementary exists in SD42 — Fairview Elementary is used as the lead; verify via the SD42 locator.
- Mortgage-only ~$1,986/mo; total monthly planning estimate ~$3,335/mo.
- Asking price is not a sale price.

## How to interpret the estimates

- **8–10:** Strong fit with major priorities supported by evidence; none currently qualifies.
- **6–7.5:** Promising research candidate with material verification gates.
- **4–5.5:** Conditional fit with substantial tradeoffs or weak evidence.
- **0–3.5:** Multiple current mismatches; hold or use as strategy comparator.

Availability update 2026-10-25: P05 and P02 are pending (close prices $785,000 and $835,000) and P16 is removed; none are active candidates. Second expansion 2026-10-25: the sample grows to 45 homes (P26–P45). New fit leaders at 7.0/10 are P31 (Coquitlam West), P36 (Maple Ridge) and P40 (Clayton); none scores above 7.0. P36 is the lowest-cost new family candidate (total monthly planning estimate ~$3,863/mo, within the $5,000 total target). P42's availability conflict resolved toward Active on Oct 25, 2026 (EstateBlock, vancouvernashdom and Strawhomes all Active; the Zolo sitemap 'Recently Removed' signal appears stale) — confirm with the listing agent if proceeding. P01 is now pending (close $738,000). Next research focuses on P04 (confirmed active), P36, P31 and P40 as the leading active candidates; P13 remains the lower-cost large-yard alternative. P04 remains conditional on unit buffering from 208 Street. Scores do not clear school safety or establish availability. On 2026-10-25 the monthly target changed from a $3,500 mortgage-only target to a $5,000 total monthly payment target; the fit notes above use the new target.

Availability update 2026-11-01: weekly refresh re-checked all 46 active candidates. Newly pending: P03 (close $800,000), P14 (close $701,000), P18 (close $735,000 — resolves the prior conflict in favour of Pending) and P25 (close $760,000). Newly sold: P13 (close $655,000, Oct 29) and P22 (sale Oct 28, close price not shown). Relisted under new MLS numbers at lower prices: P04 ($786,000, R3178573), P07 ($1,039,000, R3179229) and P10 ($1,099,000, R3178751). Price cuts on still-active homes: P08 to $1,059,000, P15 to $810,000, P21 to $699,900, P28 to $774,900 and P47 to $860,000. P42 confirmed Active, resolving the stale sitemap signal. Six replacements added (P51–P56), all townhouses verified Active Nov 1, 2026; the sample is now 56 homes with 40 active candidates. New fit leaders at 7.0/10: P53 (Clayton) and P54 (Ranch Park) join P31, P36 and P40; none scores above 7.0. P48, P49 and P50 strata/tax/year built filled from REW.ca. Open houses Nov 1: P04, P07, P12, P29, P37 and P47.

Availability update 2026-11-08: weekly refresh re-checked all 46 active candidates. Newly pending: P43 (close $600,000, contract change Oct 7). Price cuts on still-active homes: P24 to $634,880, P29 to $749,900 and P30 to $749,000. One replacement added (P57, 14-20350 68 Avenue, Willoughby Heights, $698,800, verified Active Nov 8, 2026); the sample is now 57 homes with 46 active candidates. Fit leaders unchanged at 7.0/10: P31, P36, P40, P53 and P54; none scores above 7.0. P57 scores 6.5/10 with the lowest 3-bed townhouse total in the sample (~$3,763/mo). Fills: P26 and P28 strata/tax, P44 strata/tax, P35 tax, P09 year built, P10 tax, P12/P30/P41/P42 tax years, P15 strata. P46's Oct 25 record was substantially wrong and is corrected from Zolo/REW (both agree): 3 beds (not 2), 1,385 sqft (not 1,287), built 1979 (not 2007), strata $403/mo, tax $3,431 (2025), 1 carport space; listed Oct 5, 2026, so the 241-days-on-market claim was also wrong. P29's market fit moved to Above (+16.1% vs the Township of Langley townhouse median) after its cut. Open houses Nov 8: P04, P07, P11, P12, P17 and P29. What could not be verified: P19's tax (still not shown on the listing page); P35's strata fee (still not shown); P20's year built (unit-level 1977 vs building 1978 — record keeps 1978).

Availability update 2026-11-15: weekly refresh re-checked all 46 active candidates. Newly pending: P27 (close $825,000, contract change Oct 24) and P36 (close $685,000, contract change Oct 23; close price shown in the Zolo page data block only). Newly sold: P51 (Zealty shows sold, published Oct 30; close price and sale date not publicly shown). All three leave the active comparison and are retained as priced comparables; P36 was a 7.0/10 fit leader, so the leaders are now P31, P40, P53 and P54. Relisted under new MLS numbers at lower prices: P06 ($699,000, R3183723), P19 ($839,000, R3183151) and P42 ($1,149,888, R3183505). Price cuts on still-active homes: P10 to $999,000, P15 to $795,000, P17 to $824,900, P44 to $544,900 and P47 to $849,000; P47's total (~$4,965/mo) is now within the $5,000 total target. P20 confirmed Active on REALTOR.ca at $849,000 — the $840,000 Sold entry in the Oct 2026 Ranch Park market report is a different unit in the complex, not unit 2. P50 confirmed Active on REALTOR.ca at $879,000 after Zolo/REW searches found no live listing. Three replacements added (P58–P60), all townhouses with private fenced yards verified Active Nov 15, 2026; the sample is now 60 homes with 46 active candidates. New fit leaders: none — P58 and P59 score 6.5/10, P60 scores 6.0/10; no home scores above 7.0. P59's nearest park (Willoughby Community Park) is ~30 min walk, at the edge of the 20–30 minute target. Fills: P19 tax $2,843 (2025) from REW.ca. Open houses Nov 15: P12 (12:00–5:00 pm) and P59 (listing text 1–3pm vs Zolo event block 12–2pm — times conflict). What could not be verified: P35's strata fee (still not shown on the listing page — the page data block lists Association Fee 0, not credible, left missing); P51's close price and sale date (masked behind sign-in walls); P60's return-to-market reason (prior $799,000 listing R3112163, Apr 2026).

Availability update 2026-11-29: weekly refresh re-checked all 46 active candidates. Newly pending: P48 (close $803,000, contract change Nov 6), P53 (close $779,500, contract change Nov 12) and P57 (close $698,000, contract change Nov 14). Newly removed: P50 (live-browser check found the listing terminated; no close price shown). All four leave the active comparison and are retained as priced comparables; P53 was a 7.0/10 fit leader, so the leaders are now P31, P40 and P54. Relisted under new MLS numbers: P37 ($730,000, R3185791, listed Nov 23), P47 ($849,000, R3186535, listed Nov 25; strata $561.06/mo and tax $3,947.94 for 2026 filled) and P55 ($799,000, R3185898, listed Nov 24; cut $40,900). P40 confirmed Active via live-browser check at $775,000. Four replacements added (P64–P67): three townhouses with fenced yards and one detached house with an advertised existing suite (P67, 10256 243a Street, Albion, $979,000), all verified Active Nov 29, 2026; the sample is now 67 homes with 46 active candidates. New fit leaders: none — P64 scores 6.5/10, P65, P66 and P67 score 6.0/10; no home scores above 7.0. Open house Nov 29: P37 (1:00–3:00 pm). What could not be verified: P35's strata fee (still listed as 0, not credible, left null); P49's strata fee and tax (not shown on any source found); district-confirmed catchments for P64–P67 (listing leads only).

Availability update 2026-12-06: weekly refresh re-checked all 46 active candidates. Newly pending: P06 (close $685,000, contract change Nov 25). It leaves the active comparison and is retained as a priced comparable. Price cuts on still-active homes: P17 to $824,800 (Zolo's history block is internally inconsistent on the change — flagged, not reconciled), P30 to $729,900 (cut $19,100 on Dec 1) and P65 to $825,000 (cut $24,000 on Nov 30; total now ~$4,708/mo). Three additions (P68–P70): two townhouses with fenced yards and one detached house with an advertised city-permitted suite (P70, 20543 50a Avenue, Langley City, $1,099,900), all verified Active Dec 6, 2026; the sample is now 70 homes with 48 active candidates. New fit leaders: none — P68 and P69 score 6.5/10, P70 scores 5.0/10; the leaders remain P31, P40 and P54 at 7.0/10, none scores above 7.0. Fills: P07 tax $7,379.33 (2026); precise strata/tax figures for P09, P11, P20, P23, P24, P30, P41, P44 and P46. Open houses Dec 6: P17 (1:00–3:00 pm) and P29 (2:00–4:00 pm). What could not be verified: P35's strata fee (still listed as 0, not credible, left null); P49's tax (still not shown on sources read; year-built sources conflict 2000/2001/2002 — record keeps 2002); same-day primary-page confirmation for P08, P12 and P21 (rate-limited; freshest reads Dec 1–2); district-confirmed catchments for P64–P70 (listing leads only).
