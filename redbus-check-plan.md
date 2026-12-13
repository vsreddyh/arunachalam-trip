# Base plan — RedBus sleeper check, Hyderabad → Chennai, Thu 24 Dec 2026

Status: **draft** (not yet scheduled). Related: `trip-plan-24-28-dec-2026.html` (Plan C, FlixBus 21:15 baseline).

## Goal

Confirm what sleeper inventory actually exists on RedBus for the outbound leg, and shortlist
the buses that leave late enough to be a real alternative to the FlixBus 21:15.

## Search parameters (fixed)

| Field | Value |
|---|---|
| From | Hyderabad |
| To | Chennai |
| Journey date | Thu, 24 Dec 2026 |
| UI departure filter | 18:00 – 24:00 (redBus preset bucket) |
| Report window | 21:30 – 23:45 (filter rows after capture; ignore the rest) |
| Bus type | Sleeper |
| Sort | Departure time, **descending** (latest first) |
| Action | Read-only. No booking, no seat hold, no payment. |

## Output to capture, per bus

- Operator / service name
- Bus type as RedBus labels it (A/C Sleeper, Non A/C Sleeper, Sleeper + Seater, etc.)
- Departure time, arrival time, duration
- Fare (₹) = average of the 10 cheapest available **sleeper** berths in the seat layout
 - Seats left = available **sleeper** berths only (exclude seater berths)

## Target band

Only buses departing **21:30 – 23:45** matter — everything outside this window is dropped.
Compare against the FlixBus 21:15 / ~08:20 arrival / ~₹1,200 / 10 lower berths
baseline in the trip plan.

> Resolved: "9:30 to 11:30" = **21:30–23:30 (9:30–11:30 PM)**, confirmed.
> 25 Nov: window widened to **21:30–23:45** and everything outside it scrapped per request.

## Method (for the scheduled run)

1. Open RedBus Hyderabad → Chennai, set date 24 Dec 2026 if the URL doesn't carry it.
2. Apply: departure 18:00–24:00, bus type Sleeper, sort by departure time descending.
3. Scroll / "load more" until every bus in the window is rendered; read the DOM snapshot,
   not screenshots.
4. Extract the fields above for every bus in the window (fare = avg of 10 cheapest sleeper berths via `/rpw/api/connectingSeatLayout`; seats = sleeper berths only).
5. Post back into **this thread**: the 21:30–23:45 table, latest first, with
   one line of commentary each. No buses outside the window.
6. On captcha / login wall / block / empty result: stop, report exactly what is blocking,
   leave the tab open. No retry loops.
7. Close the tab at the end unless the user is watching.

## Scheduled task

| Field | Value |
|---|---|
| ID | `scheduled-task:d7b614a9-b359-49aa-85f3-dd3f4c9c7f58` |
| Title | RedBus HYD→CHE sleeper check — 24 Dec 2026 |
| Trigger | Daily, 22:00 IST (`fixed_time`) |
| First run | Wed 25 Nov 2026, 22:00 IST |
| Delivery | **This thread** (`bindToCurrentThread`) |
| Context | Continues this session, so later runs can diff against earlier tables |

Prompt is self-contained: route, date, filters, sort order, fields to capture (avg-of-10 sleeper fare, sleeper seats only), the 21:30–23:45
table only, FlixBus baseline, and the captcha/block stop rule. Read-only throughout.

Pause/resume or delete via the task list (Settings → Scheduled tasks) once 24 Dec is booked.

## Run log

- **25 Nov 2026, ~21:52 IST** — blocked, no data. `browse` relay up but extension
  `paired-offline` (Chrome with the browse profile not open / extension off); in-app
  browser also not attached. Nothing scraped. Next attempt 22:00 IST.
- **25 Nov 2026, ~22:00 IST** — success. 41 sleeper buses in 18:00–24:00 (route shows 42
  incl. a 17:00 TGSRTC). 19 in 21:30–23:30, 20 up to 23:45. Table + shortlist saved to
  `redbus-24dec-2026.md`. Baseline discrepancy: FlixBus 21:15 is ₹2,761.90 on redBus,
  not the ₹1,200 in the trip plan.
- **25 Nov 2026, later** — pricing switched to avg of 10 cheapest sleeper berths, seats to
  sleeper berths only (seat-layout API). Window narrowed to 21:30–23:45 only; everything
  outside scrapped from `redbus-24dec-2026.md` and the dashboard already covers just the 20.


- **26 Nov 2026, ~22:00 IST** — success. 21 buses in 21:30–23:45 (route shows 44;
  43 in the 18:00–24:00 UI bucket). Notable moves vs 25 Nov: 23:45 IntrCity avg
  5250 → 3237.2; zingbus avg 5209 → 5075 with berths 39 → 29; Vikram 21:30
  (29-berth) avg 3013 → 3167; +1 new bus (22:00 IntrCity, avg 3237.2, 22 berths).
  Dashboard + `redbus-24dec-2026.md` updated; charts now draw 2-point lines.
- **27 Nov 2026, ~22:00 IST** — success. 22 buses in 21:30–23:45 (route shows 45).
  Moves vs 26 Nov: zingbus avg 5075 → 5411; Vikram 21:30 (29-berth) avg 3167 →
  2979; 23:30 IntrCity berths 22 → 20 (avg flat); +1 new bus (21:45 Maharaja,
  avg 8999, 30 berths, 20h15 run — disregarded). Dashboard holds 3 captures;
  fare axis rescaled 6k → 10k for the Maharaja outlier.
- **29 Nov 2026, ~22:00 IST** — success. 22 buses, same set. Moves vs 27 Nov:
  zingbus avg 5075 → 5555, berths 29 → 27; LION avg 4999 → 4179;
  Bharathi 22:50 avg 5000 → 4620. Dashboard holds 5 captures (28 Nov point
  backfilled: only zingbus berths 29 → 28 moved that night).
- **1 Dec 2026, ~22:00 IST** — success. 21 buses (40-berth 21:30 Vikram gone
  from inventory). Moves vs 29 Nov: Bharathi 22:00 avg 3843 → 3063; LION avg
  4179 → 2979; Bharathi 22:50 avg 4620 → 3728; zingbus avg 5555 → 5543;
  Sri Krishna 23:00 berths 30 → 29 (avg flat). Dashboard holds 6 captures.
- **2 Dec 2026, ~22:00 IST** — success. 21 buses, same set. Only move vs 1 Dec:
  Vikram 21:30 (29-berth) avg 2979 → 3079. Dashboard holds 7 captures.
- **3 Dec 2026, ~22:00 IST** — success (second attempt; first hit the offline-extension
  block, relay restarted mid-evening). 20 buses: V Kaveri retimed 22:00 → 23:10
  (same coach/fare/berths); Sri Krishna 23:00 avg 3000 → 1579 (double-checked);
  AVK avg 2699 → 3109, berths 22 → 14; Madesh avg 3099 → 3499;
  Bharathi 22:00 avg 3063 → 3083; Vikram 21:30 avg 3079 → 2979;
  Sri Tulasi berths 23 → 22; −1 bus (22:30 Sri Krishna gone from inventory).
  Dashboard holds 8 captures.
- **5 Dec 2026, ~22:00 IST** — success (one reconnect wait at start). 20 buses,
  same set. Moves vs 3 Dec: Madesh avg 3499 → 3999; Bharathi 22:00 avg
  3083 → 3463; Sri Krishna 23:00 berths 29 → 24 (avg flat 1579);
  zingbus avg 5543 → 5555. Dashboard holds 9 captures (no Dec 4 run).
- **6 Dec 2026, ~22:00 IST** — success (one reconnect wait at start). 20 buses,
  same set. Moves vs 5 Dec: Sri Krishna 23:00 avg 1579 → 2400 (berths steady
  at 24); Vikram 21:30 avg 2979 → 3021 (berths steady at 29).
  Dashboard holds 10 captures.
- **7 Dec 2026, ~22:00 IST** — success (one reconnect wait at start). 20 buses,
  same set. Moves vs 6 Dec: zingbus avg 5555 → 5795 (berths steady at 27);
  Sri Krishna 23:00 berths 24 → 23 (avg flat at 2400);
  Vikram 21:30 avg 3021 → 2979 (berths steady at 29).
  Dashboard holds 11 captures.
- **8 Dec 2026, ~22:00 IST** — success (one reconnect wait at start). 20 buses,
  same set. Moves vs 7 Dec: zingbus avg 5795 → 5667, berths 27 → 28;
  Sri Krishna 23:00 berths 23 → 21 (avg flat at 2400);
  ZENZU berths 36 → 35 (avg flat at 2999);
  Vikram 21:30 avg 2979 → 3031 (berths steady at 29).
  Dashboard holds 12 captures.
- **8 Dec 2026, ~22:00 IST** — success. 19 buses (Maharaja 21:45 gone from
  inventory). Moves vs 7 Dec: Madesh avg 3999 → 3109; Bharathi 22:00 avg
  3463 → 2995; zingbus avg 5667 → 5311 (berths steady at 28); Vikram 21:45
  avg 2935 → 2741; LION avg 2979 → 2789; AVK avg 3109 → 3229;
  IntrCity 23:30 avg 3254.5 → 3306.2, berths 20 → 19;
  Vikram 21:30 avg 3031 → 2981; Tulasi berths 22 → 20, Sri Krishna 23:00
  berths 21 → 20, IntrCity 22:00 berths 22 → 20 (avgs flat). Dashboard
  holds 12 captures.
- **12 Dec 2026, ~22:00 IST** — success (volatile night: several buses repriced
  mid-run, all movers re-verified in words-format). 19 buses, same set (no Dec 9–11
  runs). Moves vs 8 Dec: Sri Krishna 23:00 avg 2400 → 2800, berths 20 → 18;
  Madesh avg 3109 → 2909, berths 40 → 37; zingbus avg 5311 → 5146, berths 28 → 26;
  Tulasi avg 2199 → 2459; LION avg 2789 → 2819; IntrCity 22:00 avg 3237.2 → 3288.9,
  berths 20 → 19; Bharathi 22:50 avg 3728 → 3648; Vikram 21:45 avg 2741 → 2787;
  Vikram 21:30 avg 2981 → 2999; ZENZU berths 35 → 32 (avg flat 2999);
  IntrCity 23:30 berths 19 → 18 (avg flat 3306.2). Dashboard holds 13 captures.
- **12 Dec 2026, midday IST** — success. 19 buses, same set. No changes vs the
  filed 8 Dec capture on any bus (all fares + berth counts re-verified
  in words-format, several double-checked; volatile intraday flapping of
  ±1–2 berths observed during the session but all series settled at filed
  values). Dashboard unchanged.
- **13 Dec 2026, ~midday IST** — success (manual midday run, both legs).
  Outbound 20 buses (+1 NEW Madesh 23:30, 5000/40): IntrCity 23:30 repriced
  3306.2 → 5250 (re-verified, all 18 at 5250); SBM 3421.95 → 3558.45,
  berths 24 → 21; Madesh 21:30 2909 → 2849 (37 → 36); Bharathi 22:50
  3648 → 3598; Bharathi 22:00 2995 → 2953; LION 2819 → 2789 (30 → 29);
  Vikram 21:45 2787 → 2807; Vikram 21:30 2999 → 2991; FlixBus 21:40 berths
  35 → 36; Sri Krishna berths 18 → 17; Tulasi berths 20 → 19;
  IntrCity 23:45 berths 22 → 20 (avg flat). Dashboard holds 14 captures.
  Return 22 buses, same set: SREE KVR 3632 → 3530; Ziel 4429 → 4980;
  Mythri 18:46 3453/32 → 3323/30; Mythri 17:30 3661 → 3521;
  Rainbow 17:30 4679 → 4629; Jagan 15:20 4199 → 4034;
  Rainbow 19:15 berths 24 → 25. Dashboard holds 3 captures.
