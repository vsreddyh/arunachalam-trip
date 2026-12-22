# Sleeper check — Hyderabad → Chennai, Thu 24 Dec 2026 (multi-site, LB Nagar rule) — capture 22 Dec 2026 21:49 IST (run 4)

Compiled and captured **22 Dec 2026, 21:49 IST** (`2026-12-22T21:49:00+05:30`, a full datetime capture, not date-only; run 4 of the day, superseding the 19:37 capture). Earlier captures (25 Nov–21 Dec; pre-14 Dec used the old avg-of-10 method) remain in the HTML dashboard charts, and the 12:20, 16:10 and 19:37 captures are preserved unchanged as their own series.

**Selection rule:** sleeper buses whose **LB Nagar departure is ≥19:30** (post-midnight counts, e.g. MRM 00:20; SRP departure time no longer matters) with a **Koyambedu (CMBT) drop**. **Dep/Arr columns show LB Nagar / Koyambedu times.** Fare = cheapest site's average of the **6 cheapest remaining sleeper berths** (berth-only; rearmost row per deck and verified half-sold doubles removed), **excl-tax** (avg6). Older captures remain avg8 historical. Website = every site tied at the **rounded** lowest price (e.g. ₹3,275.71 → ₹3,276). Seats = **lowest kept count across all valid priced sites** (whole numbers; after normalizing site field semantics; error/duplicate/over-count rows ignored; no median, mean or fraction). Sorted by cost, lowest first. **39 tracked buses, 38 priced** (total avg6 **₹130,750.92**; **511** seats); the 1 unpriced tracked row is flagged below, not fabricated.

## Run 3 → run 4

| Metric | Run 3 (19:37) | Run 4 (21:49) | Δ |
|---|---|---|---|
| Tracked | 39 | 39 | +0 |
| Priced | 38 | 38 | +0 |
| Total avg6 ₹ | 131,942.58 | 130,750.92 | −1,191.66 |
| Seats sum | 528 | 511 | −17 |
| Fare up / down / unchanged | — | 8 / 16 / 14 (of 38 compared) | same fare+seats 7; newly priced 0; still unpriced 1 |

## Buses (LB Nagar ≥19:30), sorted by cost (38 priced of 39 tracked)

| Dep (LB Nagar) | Operator | Avg fare ₹ (avg6, excl-tax) | Kept / Avail | Arr (Koyambedu) | Website (cheapest, ties listed) | Flags | Dept stop | Arr stop |
|---|---|---|---|---|---|---|---|---|
| 23:15 | Sri Tulasi Tours | 2,441 | 18 / 23 | 10:30 | AbhiBus | — | LB Nagar | Koyambedu |
| 21:30 | 7Hills Roadways | 2,516 | 21 / 28 | 09:05 | AbhiBus | — | LB Nagar | Koyambedu |
| 22:00 | SBM TRAANSPORT | 2,686 | 16 / 24 | 08:40 | AbhiBus | — | LB Nagar | Koyambedu SBM Office |
| 19:30 | Sri Sugam Bus Tours and Travels | 2,783 | 20 / 24 | 06:30 | MMT, ixigo | — | LB Nagar | Koyambedu |
| 23:10 | LION Travels | 2,809 | 21 / 27 | 10:45 | AbhiBus | — | LB Nagar | Koyambedu Royal Plaza Hotel |
| 22:25 | Vikram Travels | 2,849 | 12 / 18 | 10:00 | AbhiBus | — | LB Nagar | Koyambedu |
| 20:40 | V Kaveri Travels | 2,853 | 19 / 27 | 08:00 | AbhiBus | — | LB Nagar | Koyambedu |
| 20:30 | Mayuri Travels | 2,932 | 23 / 29 | 07:50 | AbhiBus | EMT empty layout | LB Nagar | Koyambedu |
| 19:50 | Sri Krishna Travels | 2,982 | 13 / 22 | 06:55 | AbhiBus | — | LB Nagar | Koyambedu |
| 22:55 | Sri Krishna Travels | 2,982 | 16 / 24 | 10:00 | AbhiBus | — | LB Nagar | Koyambedu |
| 23:00 | Bharathi Travels | 2,986 | 10 / 19 | 09:45 | goibibo | — | LB Nagar | Koyambedu Office |
| 21:30 | Sri Sugam Bus Tours and Travels | 2,992 | 19 / 23 | 08:30 | AbhiBus | — | LB Nagar | Koyambedu |
| 22:05 | ZENZU BUS | 2,999 | 20 / 27 | 09:50 | redBus, AbhiBus, MMT, EMT, Yatra, ixigo, goibibo | — | LB Nagar (Pickup Van/Bus) | Koyambedu |
| 21:10 | BSR Tours And Travels | 3,080 | 16 / 22 | 08:50 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, goibibo, Paytm | EMT empty layout | LB Nagar | Koyambedu |
| 23:10 | V Kaveri Travels | 3,090 | 18 / 24 | 10:00 | redBus, AbhiBus, MMT, EMT, Travelyaari, goibibo, Paytm | — | LB Nagar | Koyambedu |
| 21:00 | Pramukh Travels | 3,137 | 5 / 11 | 07:50 | AbhiBus | kept<6 | LB Nagar | Koyambedu |
| 21:30 | Madesh Travels | 3,147 | 14 / 24 | 08:10 | AbhiBus, goibibo | — | LB Nagar | Koyambedu |
| 23:35 | AVK Travels | 3,219 | 10 / 16 | 09:20 | AbhiBus, ixigo, goibibo, Paytm | — | LB Nagar (No Dinner Stop) | Koyambedu |
| 20:20 | IntrCity SmartBus | 3,225 | 15 / 20 | 08:20 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, ixigo, goibibo, Paytm, IntrCity direct | — | LB Nagar | Koyambedu |
| 19:55 | IntrCity SmartBus | 3,280 | 14 / 21 | 07:40 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, goibibo, Paytm, Cleartrip, IntrCity direct | — | LB Nagar (Van Pickup) | Koyambedu |
| 20:55 | IntrCity SmartBus | 3,280 | 10 / 15 | 08:50 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, ixigo, goibibo, Paytm, IntrCity direct | — | LB Nagar | Koyambedu |
| 22:00 | IntrCity SmartBus | 3,280 | 8 / 12 | 10:00 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, ixigo, goibibo, Paytm, IntrCity direct | — | LB Nagar | Koyambedu |
| 23:30 | IntrCity SmartBus | 3,280 | 10 / 16 | 11:30 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, ixigo, goibibo, Paytm, IntrCity direct | — | LB Nagar | Koyambedu |
| 23:45 | IntrCity SmartBus | 3,280 | 12 / 16 | 12:00 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, ixigo, goibibo, Paytm, IntrCity direct | — | LB Nagar | Koyambedu |
| 19:30 | zingbus plus | 3,280 | 17 / 24 | 07:30 | MMT | — | LB Nagar (Pickup By Van) | Koyambedu Royal Plaza Opp flower Market |
| 22:30 | Khaja Sardar Travels Hyd | 3,299 | 8 / 16 | 09:49 | redBus, AbhiBus, MMT, EMT, Yatra, goibibo | — | LB Nagar | Koyambedu |
| 21:30 | Vikram Travels | 3,384 | 16 / 21 | 08:10 | AbhiBus | — | LB Nagar | Koyambedu |
| 19:45 | FlixBus | 3,446 | 6 / 12 | 07:55 | AbhiBus | EMT empty layout | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu Canara Bank |
| 21:30 | FlixBus | 3,446 | 2 / 6 | 10:10 | AbhiBus | kept<6; EMT empty layout | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu (infront of election commission) |
| 20:00 | FlixBus | 3,475 | 1 / 8 | 08:20 | goibibo | kept<6 | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu (infront of election commission) |
| 20:30 | FlixBus | 3,531 | 1 / 9 | 08:55 | AbhiBus | kept<6; EMT empty layout | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu (infront of election commission) |
| 19:50 | Vikram Travels | 3,579 | 16 / 21 | 06:50 | AbhiBus, Paytm | — | LB Nagar | Koyambedu |
| 23:00 | Bharathi Travels | 3,760 | 20 / 30 | 09:45 | Paytm | — | LB Nagar | Koyambedu Office |
| 19:30 | FlixBus | 3,832 | 4 / 9 | 07:40 | goibibo | kept<6; AbhiBus unpriced (0/9) | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu Canara Bank |
| 20:20 | zingbus Maxx | 3,859 | 22 / 30 | 08:50 | MMT | — | LB Nagar (Pickup By Van) | Koyambedu |
| 20:05 | FlixBus | 4,755 | 2 / 8 | 08:25 | MMT | kept<6 | Hyderabad - LB Nagar (S) (Van Pickups) | Chennai - Koyambedu Canara Bank |
| 00:20 | MRM Travels | 5,999 | 12 / 17 | 12:10 | redBus, AbhiBus, MMT, EMT, Yatra, Travelyaari, goibibo, Paytm | — | LB Nagar | Koyambedu |
| 23:20 | Maharaja Tour and Travels LLP | 8,999 | 24 / 30 | 18:30 | redBus, MMT, Yatra, goibibo, Paytm | — | LB Nagar | Koyambedu |
| 23:30 | Madesh Travels | — | — | 10:15 | — | unpriced / absent today; no old fare carried | LB Nagar | Koyambedu |

Two 23:00 Bharathi rows are distinct services: Volvo 9600 SLX ₹2,985.67 (10 seats) and Scania ₹3,760 (20 seats). Two Vikram rows at 21:30 and 22:25 are also distinct services. Kept / Avail = lowest normalized kept count across all valid priced sites / availableCount at that site.

**Unpriced tracked row (1) — flagged, no fare invented and no old fare carried:**
- **23:30 Madesh Travels → Koyambedu 10:15:** no site returned a priced berth layout for it in run 4 (absent from all 15 site files; unverified layout). No fare was carried over from 21 Dec or the earlier 22 Dec captures.

## Flags / changes vs the 19:37 capture (run 3)

- **Capture datetime:** this pass is `2026-12-22T21:49:00+05:30`; the chart plots full datetimes with date + HH:MM IST labels, so the newest point is labelled **"22 Dec 21:49 IST"** while older date-only points stay plain dates. The 12:20, 16:10 and 19:37 series are preserved.
- **Notable fare moves vs 19:37:** **20:20 zingbus Maxx** 4,364 → 3,858.75 (−505.25); **21:30 Sri Sugam Bus Tours and Travels** 2,699.27 → 2,992.33 (+293.06); **21:30 Vikram Travels** 3,632.33 → 3,384 (−248.33); **19:30 Sri Sugam Bus Tours and Travels** 2,958.3 → 2,782.55 (−175.75); **22:25 Vikram Travels** 3,022.33 → 2,849 (−173.33); **22:00 SBM TRAANSPORT** 2,855.67 → 2,685.67 (−170.00); **23:00 Bharathi Travels** 3,613.33 → 3,760 (+146.67); **23:10 LION Travels** 2,909 → 2,809 (−100.00); **21:30 FlixBus** 3,516.75 → 3,445.5 (−71.25); **20:30 Mayuri Travels** 2,999 → 2,932.33 (−66.67); **20:20 IntrCity SmartBus** 3,280 → 3,225.33 (−54.67); **21:30 7Hills Roadways** 2,565.83 → 2,515.83 (−50.00).
- **20:20 zingbus Maxx:** now **₹3,858.75 on MMT**, the cheapest site. ZingBus direct raw gstFare stays **₹4,364** (no promo applied); MMT's lower displayed fare wins under the lowest-site rule.
- **23:30 Madesh Travels:** absent again from every site → still unpriced (no old fare carried).
- **IntrCity direct partner labels:** run 4 direct rows are labelled Ramesh Smart Commute (19:55), AVK (20:20, 22:00), Universal (20:55), Lion (23:30) and VM Babu (23:45) on the same NXS service IDs used by EMT/Paytm/redBus. Canonical operator remains IntrCity SmartBus per majority/run 3; no new buses were split out.
- **Travelyaari duplicate RouteBusIds** collapsed per site to one canonical bus: Bharathi Volvo SLX (34/48), Bharathi Scania (35/41), Sri Tulasi (23/47). Priced rows 32 → 29 unique.
- **EMT PARTIAL:** 45 qualifying rows / 40 priced; 5 empty layouts (FlixBus 19:45, 20:30, 21:30; Mayuri 20:30 duplicate; BSR 21:10 duplicate). Duplicate EMT listings were collapsed; the 23:00 Sri Krishna listing was folded into the canonical 22:55 row (same operator, Koyambedu 10:00, 2,999 / 17 kept).
- **ixigo PARTIAL:** only 11 of 47 services priced (timebox) — missing fares were not inferred. The 19:30 Sri Sugam row had no koyTime and was matched by serviceId 5138251960 (same service as AbhiBus/Yatra).
- **7 Hills 21:30 arrival:** majority **09:05** adopted; Yatra's 08:25 is an outlier and was not adopted (its 2,609 fare / 21 kept still count).
- **Seat minima:** Maharaja 23:20 kept **24** (Paytm shows 25); Pramukh 21:00 kept **5** (AbhiBus 6, Paytm 7; true minimum across valid sites is 5).
- **AbhiBus FlixBus 19:30** kept **0/9** → unpriced at that site only; excluded from the seats pool (bus priced from other sites).
- **Cleartrip PARTIAL:** only 3 services priced before HTTP 403; fares are SUP_TF/1.05 (already excl-tax).
- **Kept <6 (avg over remaining, flagged):** FlixBus 19:30 (4), 20:00 (1), 20:05 (2), 20:30 (1), 21:30 (2); Pramukh 21:00 (5). FlixBus direct fares are net of GST (gross/1.05) and were normalized to the same excl-tax basis.
- **Fresh Bus OUT** (no HYD→CHN service) and **YoloBus BLOCKED** (Chennai destination absent): 0 rows each.
- **No new buses:** all 317 site rows mapped to the 39-bus run-3 roster (after the collapses above); no TGSRTC, no-LB-Nagar or no-Koyambedu row was substituted. goibibo needed no caption remap this run.
- **Stops / time variants:** Dep/Arr stops are shown per row; where a bus has several LB Nagar boarding points the latest main-bus point is used. **MRM LB 00:20 is 25 Dec** (post-midnight, arrives 12:10). Maharaja 23:20 → Koyambedu 18:30.
- **Roster:** no NEW LB Nagar ≥19:30 sleeper bus with a Koyambedu drop beyond the 39-bus roster on any site. Same service on two sites is not a duplicate (each site keeps one listing).

## Site coverage (22 Dec 2026 21:49 IST run 4, 15 sites)

- **redBus:** OK, 38 / 38; includes zingbus Maxx 20:20.
- **AbhiBus:** OK, 37 / 36; FlixBus 19:30 kept 0/9 unpriced.
- **goibibo:** OK, 38 / 38; no caption remaps needed.
- **MakeMyTrip:** OK, 38 / 38.
- **EaseMyTrip:** PARTIAL, 45 / 40; 5 empty layouts (FlixBus 19:45/20:30/21:30, Mayuri duplicate, BSR duplicate).
- **Yatra:** OK, 25 / 25; Maharaja base fare used.
- **Travelyaari:** OK, 32 / 32 → 29 unique after duplicate collapse.
- **ixigo:** PARTIAL, 11 / 11; only 11 of 47 services priced (timebox).
- **Cleartrip:** PARTIAL, 3 / 3 priced before HTTP 403; SUP_TF/1.05 basis.
- **IntrCity direct:** OK, 6 / 6 qualifying; partner fleet labels kept under IntrCity SmartBus.
- **ZingBus direct:** OK, 2 / 2 qualifying; raw gstFare.
- **FlixBus direct:** OK, 6 / 6; net = gross/1.05.
- **Paytm:** OK, 36 / 36; site-displayed fares.
- **Fresh Bus:** OUT, 0 / 0; no Hyderabad→Chennai service.
- **YoloBus:** BLOCKED, 0 / 0; Chennai destination absent.

## Method notes

- One row per tracked bus (operator + LB Nagar time, with Koyambedu drop), HYD→CHN, Thu 24 Dec 2026, after collapsing each site's duplicate listings.
- Per bus, fare = the lowest site avg6, where avg6 = mean of the 6 cheapest remaining sleeper berths (excl-tax). Ties at the rounded lowest are all listed in Website; the table shows the rounded cheapest value.
- Seat counts are whole integers only: lowest kept among valid priced rows after berth-only/rearmost/half-sold exclusions and field-semantics normalization (no median or mean). EMT `keptCount` is post-drop; IntrCity kept is post-drop. Avail is the availableCount at the lowest-kept site.
- Price normalization: Cleartrip SUP_TF/1.05 (FlixBus channel excepted), Yatra base fare, FlixBus direct net = gross/1.05, IntrCity outbound base, ZingBus raw gstFare (before any discount), other sites as displayed; GST is never added and no promo is applied.
- goibibo rows were remapped only where fare + kept + Koyambedu time + serviceId unambiguously identified another known service; otherwise they were left unpriced, never guessed.
- Rearmost = last longitudinal cross-section per deck (max X; never the max-Y lane); a half-sold double is dropped only where the mate was verified unavailable; intact pairs are kept. Berth-only pools (seater chairs and RB_*/pseudo seats excluded).
- Post-midnight LB times count as ≥19:30 (MRM 00:20 = 24:20). Where a bus has several LB Nagar boarding points the latest main-bus point is used.
- Read-only throughout: no seats selected, held, booked or paid; no promo checkout; promo-codes.json untouched; only the tabs opened by each run were used.

The HTML dashboard keeps the promo-ranking chip (promo-ranking-24dec-2026.html); no promo table is repeated here.
