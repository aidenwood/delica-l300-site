---
title: "Front Wheel Bearing Replacement (4WD, Automatic Free-Wheeling Hub)"
description: "Replacing the front wheel bearings on a 4WD L300 / Delica Star Wagon with automatic free-wheeling hubs, converted from the factory service manual — includes the exact bearing preload sequence, which is easy to get wrong."
group: "Front Suspension"
manualGroup: "Group 26 — Front Axle (4WD)"
manualPages: "26-26 to 26-32 (4WD, automatic free-wheeling hub)"
applicability: "L300 / Delica Star Wagon, 4WD, automatic free-wheeling hubs. Manual hubs use a simpler cover, not covered here."
tools:
  - "MB990628 — snap ring remover"
  - "MB998360 — automatic free-wheeling hub removal tool"
  - "MB990954 — lock nut socket (discontinued; 4 pins, 5–5.5mm, ~60mm pitch circle, 1/2\" drive — see sourcing section. A brass drift and hammer will substitute)"
  - "MB990939, MB990938, MB990935 (or MB990925) — bearing outer/inner race press tools"
  - "MB990955 — oil seal installer"
  - "Spring scale, 0–20 N / 0–2 kg (for the step C turning resistance measurement) and a dial gauge (for end play / drive shaft axial play)"
lastUpdated: "2026-09-29"
totalTime: "PT2H30M"
---

## Before you start

Removing the caliper is part of this job — do it with the brake hose still connected and **wire the caliper up to the upper arm** so it isn't hanging on the hose. Don't twist the brake hose while it's suspended.

## Torque specifications

| Fastener | Nm | ft·lbs |
|---|---|---|
| Caliper mounting bolts | 80–100 | 58–72 |
| Brake disc to front hub | 50–60 | 36–43 |
| Auto free-wheeling hub cover | 18–35 | 13–25 |

## Removal steps

![Factory manual exploded diagram — axle hub and free-wheeling hub, page 26-26](/images/guides/front-wheel-bearing/manual-26-26-hub-exploded.jpg)
*Factory service manual (PWWE8608), page 26-26.*

1. Set the free-wheeling hub to the free condition (shift the transfer to 2H, reverse 1–2 m), then remove the hub cover — use an oil filter wrench with a protective cloth if it won't loosen by hand.
2. Remove the snap ring from the drive shaft.
3. Remove the shim.
4. Remove the caliper assembly, brake hose still attached, and wire it up out of the way.
5. Remove the automatic free-wheeling hub assembly with the removal tool (MB998360).
6. Remove the shim underneath it.
7. Remove the lock washer.
8. Remove the lock nut with the lock nut socket (MB990954).
9. Remove the front hub assembly from the knuckle, **together with the inner and outer bearings**. Don't drop the outer bearing's inner race — it's loose once the hub comes off.

## Inspection

- Check the wheel bearing for seizure, discoloration, or a rough raceway surface.
- Check the front hub for cracks.
- Check the oil seals for cracks or damage.
- Check that the brake disc and front hub bolts aren't loose.
- Check there's still grease in the inner front hub.

## Bearing replacement (hub disassembly)

![Factory manual diagram — brake disc removal and bearing outer race press tooling, page 26-31](/images/guides/front-wheel-bearing/manual-26-31-bearing-replacement.jpg)
*Factory service manual (PWWE8608), page 26-31.*

1. Remove the oil seal.
2. Wipe the old grease out of the hub interior.
3. Drive out the inner and outer bearing outer races with the special tool, tapping evenly around the circumference so it doesn't cock sideways.
4. Grease the outside surface of the **new** inner and outer bearing outer races with multipurpose grease (SAE J310, NLGI No. 2).
5. Press the new outer races in with the special tools. **The bearing inner race and outer race are replaced as a matched pair, never mixed old/new.**

Reassembly: grease the oil seal lip and the hub's inside surface, grease the inner bearing's inner race and seat it in the hub, then press the new oil seal in flush with the hub's end face.

## The wheel bearing preload sequence — the part that's easy to get wrong

This isn't a single torque value — it's a tighten/loosen/retighten sequence, then a measured check.

1. **Tighten** the lock nut to 130–200 Nm (94–145 ft·lbs), turning the hub as you go so the bearing races seat.
2. **Loosen** it fully to 0 Nm.
3. **Retighten** to 25 Nm (18 ft·lbs).
4. Loosen the lock nut approximately **30–40°** to set the hub's turning resistance and axial play.
5. Check against these standard values:
   - **Turning resistance:** 0.3–1.3 Nm (spring scale reading 5–18 N)
   - **End play:** 0.05 mm or less
6. If the measurements are outside spec, adjust the lock nut position and recheck. If you can't get it into spec at all, the bearing is likely installed incorrectly — check it and the lubrication before assuming the bearing itself is faulty.
7. Fit the lock washer. If its tabs don't line up with the lock nut's holes, loosen the nut slightly (no more than 20°) to align them — don't force it on misaligned.

### Two manual revisions disagree — aim for the overlap

![Factory manual, revised printing — installation service points A, B and C](/images/guides/front-wheel-bearing/manual-rev-installation-service-points.png)
*A later manual revision covering the same three installation service points. Note the numbers differ from PWWE8608.*

| | PWWE8608 (pages 26-26 to 26-32) | Later revision |
|---|---|---|
| Seat the races | 130–200 Nm | 127–196 Nm |
| Back off after 25 Nm | 30–40° | ~30° |
| **Step C — turning resistance** | **5–18 N** (0.3–1.3 Nm) | **7–26 N** (0.5–1.8 Nm) |
| End play | 0.05 mm or less | not stated |

The torque difference is a rounding artefact — 94–145 ft·lbs is identical in both, so either Nm figure lands you in the same place. The **turning resistance bands genuinely differ**, and that's the measurement that decides whether the bearings last.

**Target 10–15 N.** That sits inside both bands, so you're correct whichever revision applies to your chassis. Don't chase the edges of either range.

### How to take the step C measurement

The later revision calls it "hub rotary sliding resistance (hub rotation starting torque)" — same thing.

- Hook the spring scale on a **wheel stud** and pull square to the radius (90° to a line from hub centre through that stud). The N figure is the Nm figure divided by the ~70 mm stud circle radius, which is why it's read there and nowhere else.
- Read the value **at the moment the hub starts to move** — starting torque, not the lower rolling figure once it's turning.
- Brakes off, hub spinning free, scale zeroed hanging vertically first.
- A 0–20 N / 0–2 kg school-lab spring balance is the right instrument — the whole target band sits mid-scale where it reads cleanest. About $20 from Supercheap or Bunnings.
- **Re-check after the lock washer goes on.** Seating the washer can shift the reading.

## Sourcing MB990954 — the lock nut socket (Australia)

Mitsubishi discontinued MB990954 and never published the nut's dimensions; the manual's special-tools table lists it as nothing more than *"Lock nut wrench — removal and adjustment of the lock nut."* Every dimension below came from tool vendors, not from Mitsubishi.

**What the tool has to be:** a deep **cylindrical socket** with **four free-standing round pins** on a flat end face, pins on a **~60 mm pitch circle**, **5–5.5 mm** pin diameter, **1/2" square drive**. The nut has four holes drilled in its *face*, so any tool that grips lugs or notches on the nut's outside edge is the wrong engagement type, whatever its diameter.

### Where to actually buy one

| Option | Where | Notes |
|---|---|---|
| **OEMTOOLS 25969** | Amazon AU | 4 free-standing pins, 1/2" drive, cylindrical. Sold as a Toyota 4WD lock-out hub tool — the pin pattern is what matters, not the badge. Best available match. |
| **OTC 7941** | Amazon AU | The original of that design; T&E's 2-7941 is the licensed clone. Same 5 mm pin / 60 mm PCD spec. |
| **Luso Overland VT-LO-MB990954** | lusooverland.com (US, ships intl) | Purpose-built replica of the factory tool. ~US$73. The only one explicitly sold as the Mitsubishi part, and the source of the 60.5 mm pin-centre figure. 2–3 weeks to AU. |
| **Genuine MB990954V** | PartSouq / Amayama (JP) | Still listed. Slow and usually dearer than the replicas. |
| **T&E Tools 2-7941** | tetools.com (Yennora NSW) | 4 pins / 5 mm round / 60 mm PCD / 1/2" drive. Correct spec and Australian-held — but out of stock at time of writing. Worth an email to sales@tetools.com. |

### Tools that look right and aren't

- **T&E A1056 (44.5 mm, 6 mm pin)** — correct 2-pin socket style, but it's for Mitsubishi **FWD** hubs. Wrong circle diameter.
- **PKTool / Roadsafe 4H501** — 2-pin, fits Nissan Patrol GQ/GU. Wrong pattern.
- **T&E 1950–1960 "4 pin lock nut socket" sets (22–75 mm)** and **Endeavour ET1961 series** — these are *4-tooth external bearing nut sockets*. The teeth sit on the bore wall and grip notches on the nut's outer edge, not holes in its face. The quoted "dia" is the nut diameter, not a pitch circle — the pin circle runs roughly 10 mm smaller. Endeavour's product pages carry no photograph, which is how this one wastes your afternoon.

  T&E's own spec table makes the trap explicit once you find it. For **1957-A**, the one badged "60mm": socket **outer dia 75 mm**, size (outer) **59.5 mm**, size (inner) **50 mm**, pin **5.5 mm**, 1/2" drive, 60 mm long — and T&E note that "size (inner) is the distance between the two pins." The 5.5 mm pin diameter matches what we need and the "60mm" reads right, which is exactly why it keeps getting recommended. It's still the wrong engagement type. **Endeavour ET1961-60 and T&E 1957-A are the same tool from the same tooling**, and the whole range maps 1:1 (ET1961-20/24/27/30/35/41/60 ↔ T&E 1950-A…1957-A). **Toledo 320100** (10pc, Ø20–72 mm, pins Ø2.5–5.5 mm, 60 mm length, ~$470–515) is the same set again under a third badge, and Toledo only sells it as a set — there is no individual Toledo 60 mm.
- **T&E 2-7941 listings describing it as an open wrench** — incorrect; it's a cup socket. Trust the product photo.

### Australian retailers checked, and what they actually stock

Every product page below was opened and read on **29 September 2026**. None of these retailers stocks a face-pin socket in the pattern this job needs — they are recorded here so the same afternoon isn't spent twice.

| Retailer | What they stock | Verdict |
|---|---|---|
| **Online Auto Parts** (onlineautoparts.com.au) | `ZPN-03279` NPRS-12 $16.95 (round hub nut, Patrol GQ/GU, Navara D22 — no pins); `ZPN-05520` THS05520 $16.95 (**3 prong**, Landcruiser rear, alt to Toyota 09509-25011); `ZPN-39484` BP-4HSS $49.95 (5pc set, 50/52/54 mm, **2 + 3 pin only**); `ZPN-33066` / `ZPN-03868` Patrol nut+socket kits | No 4-pin of any kind. Their site search also misses their own stock — browse `/category/tools` directly rather than searching. |
| **Auto Parts Supply** (autopartssupply.com.au) | Tools category is 33 SKUs: Genius air impact/ratchet wrenches, Fragram, Lion tie-downs, Raceworks cutters | No lock nut sockets at all. `search.php` 404s. |
| **Burson** (burson.com.au) | No public webshop — catalogue is behind a trade login | Counter only: 1300 287 766. They carry Toledo, so the only 4-pin they can order is the 320100 set. |
| **Machter** | All 54 mm Toyota/Patrol hub sockets, $40–69 | Wrong size and wrong pattern. |
| **Western Tool** (westerntool.com.au) | T&E **1957-A** $76.23 — the only one of these actually *in stock* anywhere | **Wrong engagement type** — see the "looks right and isn't" list above. Noted because it is the tempting one. |
| **Australian Online Car Parts** / **The Car Parts Shop** | T&E 1957-A $52.08 | Same wrong tool, and sold out at both. |

### You don't strictly need it

A long-standing Delica Forum thread's answer to this exact problem is that no tool was findable, the poster machined one, and *"you can install it all using a drift to hammer the locknut around."*

That holds up against the manual. Steps 1–4 above only exist to seat the bearing races and get you in the ballpark — a brass drift and hammer does that fine, and "as tight as you dare with a drift" is about right for the initial 130–200 Nm. **It is step C, the measured turning resistance, that determines whether the bearings last.** Get the spring scale reading into the 10–15 N overlap and the tool becomes a convenience, not a requirement.

## Reinstalling the free-wheeling hub

- Coat the free-wheeling hub body and front hub contact surfaces evenly with sealant (3M ATD Part No. 8661 or 8663) — **no excess on the outside surface** of the hub, it's cosmetic-visible and can attract dirt.
- Align the brake (B) key with the knuckle spindle keyway and loosely fit the hub assembly, then push it lightly against the hub proper and turn it until it seats fully.
- Re-measure turning resistance after fitting the free-wheeling hub and subtract the reading you took before fitting it — that difference is the free-wheeling hub's own turning resistance. Limit: **1 Nm** (spring scale 14 N). Over that, pull it back apart and reassemble.

## Drive shaft axial play

![Factory manual diagram — dial gauge setup for drive shaft axial play, page 26-30](/images/guides/front-wheel-bearing/manual-26-30-axial-play-disassembly.jpg)
*Factory service manual (PWWE8608), page 26-30.*

After the shim and snap ring go back on: rotate the drive shaft forward and back to find the position where it feels "heaviest" for each direction, set it midway between those two points, then measure axial play with a dial gauge. Standard value is **0.4–0.7 mm** — add or remove shims to bring it into range.

## Brake contact surface height

Measure at two points with a depth gauge. Standard value: **11.7–12.3 mm**. If the average is out of spec, correct it with shims — this affects how the auto hub's internal brake mechanism engages, not the wheel brakes.

---

*Converted from the Mitsubishi factory service manual (document PWWE8608), Group 26 — Front Axle (4WD), automatic free-wheeling hub section, printed pages 26-26 to 26-32. Internal disassembly of the free-wheeling hub mechanism itself (drive gear, slide gear, cam) is a separate, deeper job than a bearing swap and isn't covered here — only pull it apart if the hub mechanism itself is suspect.*
