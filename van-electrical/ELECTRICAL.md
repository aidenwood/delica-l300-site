# 12V house electrical — context

**Started 3 Nov 2026.** Van: 1991 P25W, 4D56 2.5L 4WD — see `../HANDOVER.md` for identity,
rego and the parts sheet.

Interactive diagram: `out/index.html`. Serve it with
`python3 -m http.server 8731` from `out/` and open `http://localhost:8731/`.
It holds the schematic, the plan view, the circuit schedule, the cut list and the
sizing maths. **This file is the prose record; the HTML is the drawing.** If they
disagree, fix both — don't fork one.

---

## READ THIS FIRST — what is actually known

The plan is built from Aiden's Amazon order history (screenshots, 3 Nov) plus what he
described in conversation. Almost nothing has been physically measured yet.

| Fact | Status |
|---|---|
| Parts delivered and their models | **Confirmed** — read off the order list |
| Solar: 150 W panel + controller, already fitted | **Confirmed** — Aiden, 3 Nov |
| Solar controller has a LiFePO4 profile | **Confirmed** — Aiden, 3 Nov |
| Solar controller make / model / amp rating | **UNKNOWN** — photo coming |
| COB strip actual wattage | **UNKNOWN** — assumed 10–14 W/m, must be measured |
| Downlights dimmable? | **UNKNOWN** — photo coming |
| Fuse block total amp rating | **UNKNOWN** — printed on the box |
| Every cable length in the cut list | **ASSUMED** — from a guessed layout |
| House battery, DC-DC, busbars, main fuse | **Not bought** |

Aiden is photographing all the gear (shot list is in the HTML, 12 shots). Nothing
should be cut to length until those land.

---

## The system

One house battery behind the driver's seat, charged from two sources, feeding one
12-way fuse block. No inverter, and none planned — that is why the whole trunk is 8 gauge
rather than 2 B&S.

```
Alternator ──> DC-DC charger ──┐
                               ├──> Positive busbar ──[60A]──> FUSE BLOCK ──> loads
Solar 150W ──> Controller ─────┘            ^
                                            │
House battery + ──[60A ANL]──> Isolator ────┘

House battery − ──> SmartShunt ──> Negative busbar ──> chassis bond
                                        ^
                              fuse block − bus, DC-DC −, solar −
```

**Peak load is ~28 A.** That is the number that collapsed the original over-spec plan.

---

## Non-negotiables

1. **The shunt's battery side touches the battery negative post and nothing else.**
   Everything else — loads, DC-DC, solar controller, chassis bond — lands on the load
   side stud. A negative that bypasses the shunt makes the state-of-charge reading
   fiction, and it fails silently.
2. **Solar controller: battery side connected before the PV side**, every time. The
   controller reads system voltage off the battery to decide 12 V vs 24 V.
3. **Never use the solar controller's "load" output** for the fuse block. Low current,
   and its own low-voltage cutoff will switch the fridge off at a voltage nobody chose.
4. **Both chargers get the same LiFePO4 setpoints** — absorption 14.2–14.6 V, float
   13.5 V or disabled, equalisation OFF, temperature compensation OFF. Two chargers with
   different absorption voltages means the higher one does all the work.
5. **Equalisation must be confirmed off, not merely unselected.** Some controllers run a
   periodic equalise on a timer regardless of the selected profile.

---

## Parts — delivered

| Item | Detail |
|---|---|
| illuburg COB LED strip | 5 m · 12 V · 2700 K · 528 LED/m · CRI90+ · dimmable |
| Obeaming LED downlights | 4 × 12 V |
| Clearhill PWM dimmer | 60 W · 2 channel · panel mount |
| tutooper fuse block | 12-way marine, built-in negative bus, per-way blown-fuse LEDs |
| AUSELECT fuse kit | 420 pcs, 2 A–40 A blade |
| Victron SmartShunt | IP65 · 500 A · Bluetooth |
| Battery isolator switch | 12 V heavy duty rotary |
| 8 AWG twin OFC | red/black — the entire trunk |
| 14 AWG twin tinned OFC | 20 m — every branch circuit |
| 18 AWG twin **CCA** | 100 ft — see gotcha 1 |
| Anderson plugs | 20 × SB50-style |
| Heat shrink | 400 pcs, 3:1 adhesive lined |
| JINdanju USB panel | 108 W · 2 × PD + 2 × QC3.0 + voltmeter |
| Solar panel + controller | 150 W, already on the van |
| Kings sliding fridge | has an Anderson port |

### Three gotchas in that pile

**1. The 18 AWG is CCA — copper-clad aluminium.** Carries ~61% of the current of copper
for the same size, and cold-flows under a crimp, so a terminal that is tight today goes
loose and high-resistance later. **Signal wire only** — the tailgate switch and nothing
else. Better still, use 14 AWG offcuts and keep one less cable type in the van.
**Do not buy copper 18 AWG to replace it** — there is no job for it.

**2. The dimmer may be undersized.** It is 60 W. A 5 m 528 LED/m COB strip is typically
10–14 W/m, so 50–70 W. **Measure the strip's actual draw at full brightness before
installing the dimmer.** Under 4.5 A fine; over 5 A, run part of the strip through it or
buy bigger. Do not take the number off the listing.

**3. Short on 14 AWG.** 20 m in hand, cut list needs ~17 m across six runs. Three metres
of margin on a first build is not margin. **Order a second 20 m roll**, plus 3–4 m of
12 AWG for the fridge Anderson.

---

## Parts — still to buy

- House battery — **100 Ah LiFePO4** (sizing below)
- DC-DC charger — size once the battery is chosen
- Positive + negative busbars, 4-stud each
- 60 A ANL or MIDI fuse + holder
- Ring terminals / lugs for 8 AWG, and a decent ratchet crimper
- Battery box or hold-down — ~11 kg behind the driver's seat must be restrained
- Second 20 m roll of 14 AWG tinned twin, plus 12 AWG offcut
- Tailgate plunger or reed switch
- Fuse for the solar controller output, sized to the controller not the panel
- Rocker switches; aluminium channel or clips for the COB strip
- Cable glands, split loom, labels

---

## Decisions made, and why

**8 gauge for the whole trunk, not 2 B&S.** Total realistic peak is ~28 A with no
inverter. 8 AWG (8.4 mm²) handles 50–60 A on short runs. This removes the heavy cable,
the hydraulic crimper and the 125 A terminal fuse from the build, and drops the main fuse
to 60 A. **If an inverter is ever added it gets its own direct battery feed** — not a
share of this one.

**100 Ah LiFePO4.** Consumption is ~48 Ah/day, dominated by the fridge (~32 Ah). 100 Ah
gives two full days with no charging at all. 50 Ah hits the BMS cutoff after one overcast
day; 200 Ah is weight and money with nothing to spend it on. Get one with a built-in
**low-temperature charge cutoff**.

**Daily budget:** fridge 32 Ah · COB strip 7.5 Ah · USB 8 Ah · downlights 1 Ah ≈ 48 Ah/day.

**150 W of solar does not cover it.** ~4.5 peak sun hours × 0.75 derate ≈ 500 Wh ≈
**42 Ah/day** against 48 Ah/day consumption. Net −6 Ah/day, and worse with shade or heat.
Fine while driving (the DC-DC covers everything); the shortfall only bites when the van
sits still, which is exactly when camped. **Upgrade target 300–400 W.**
**The controller's amp rating caps the upgrade, not the roof space** — 150 W is ~12.5 A,
a 20 A controller tops out near 240 W and a 30 A near 360 W. Establish MPPT vs PWM from
the label at the same time; if PWM, a new controller may beat more panel. The existing PV
cable is sized for 150 W — check the gauge before doubling the current.

**Anderson plugs are for the fridge, the DC-DC link and a future solar inlet only.**
SB50-style contacts are made for 10–12 AWG; **14 AWG will not crimp properly** — the
strand bundle rattles in the barrel and pulls out. Fridge run uses 12 AWG. Do not put
50 A connectors on 1 A light circuits.

**The fuse block's built-in negative bus changes the wiring shape.** Every load is
two-core back to one place: positive to its fuse way, negative to the matching screw on
the block. One 8 AWG cable carries the whole block's return out to the negative busbar.

---

## Lighting layout — settled 3 Nov

| | Where | Notes |
|---|---|---|
| COB strip, 5 m | Above head, along the bed | Feed **both ends** — at 5 m the tail dims and colour-shifts |
| DL1 + DL2 | Low in the **boot frame** | Fixed to the frame, not the tailgate — no flexing cable |
| DL3 + DL4 | Bedside table / drawers | |
| Under-bed | **Deferred** — LED strip later | Keep fuse way 5 free; pull a draw string now |

**Nothing in this build has a moving cable.** An earlier plan put two downlights on the
sliding bed section; mounting them in the boot frame instead removed the single biggest
long-term failure mode. Keep it that way.

- **COB strip:** cut only on the marked lines and **solder the joins**. The clip-on
  connectors supplied with COB tape are the number-one cause of a section going flickery
  after a year of corrugations. The self-adhesive backing will not survive a van roof —
  back it with aluminium channel or clips every 300 mm.
- **Boot lights:** add a plunger or reed switch on the tailgate so they come on when it
  opens, with a manual rocker in parallel. Keep the lights and every join **inside the
  tailgate seal**, and run cable along the top of the frame, not the bottom where water
  tracks. Aim them down and slightly out.
- Boot pair and bedside pair share a fuse but are **separate legs**, so one fault at the
  wet end does not take out the bedside lights.
- Downlights stay on a different fuse from the strip, so a dimmer failure never leaves
  the van dark.

---

## Circuit schedule

| Way | Circuit | Amps | Fuse | Cable |
|---|---|---|---|---|
| 1 | COB strip, via dimmer ch 1 | 4.2–5.8 | 10 A | 14 AWG * |
| 2 | Downlights ×4 — boot + bedside | 1.0 | 5 A | 14 AWG |
| 3 | USB / charging panel | 9.0 | 15 A | 14 AWG * |
| 4 | Kings fridge — Anderson | 4.0 | 15 A | 12 AWG |
| 5 | Under-bed LED strip (held) | — | 10 A | 14 AWG |
| 6 | Roof fan / water pump (future) | 3–5 | 10 A | 14 AWG |
| 7–12 | Spare | | | |

\* **Volt drop over 3% on 14 AWG.** The COB strip (0.58 V / 4.8% at 6 m) and the USB panel
(0.60 V / 5.0% at 4 m) are the two that push past spec, purely on current. Fixes: keep the
dimmer near the strip or run 8 AWG to a junction close to it; mount the USB panel within
2 m of the fuse block. Everything else is comfortably inside spec. A volt drop on LEDs
trips nothing — it shows as the far end being visibly dimmer and warmer in colour, which
on 2700 K CRI90+ is noticeable.

---

## Cut list

**Provisional — do not cut to these.** Generated from a guessed layout. Lengths include a
15% dressing allowance, rounded up to the next 100 mm. Full table with terminal types and
stamp text is in `out/index.html`.

Trunk (8 AWG): battery+ → main fuse 0.3 · fuse → isolator 0.5 · isolator → +busbar 0.4 ·
battery− → shunt 0.3 · shunt → −busbar 0.4 · −busbar → chassis 0.6 · +busbar → fuse
block 0.5 · fuse block − → −busbar 0.5 · alternator → DC-DC 2.0 · DC-DC → +busbar 1.0 ·
solar + → +busbar 1.5 · solar − → −busbar 1.5

Branches: fridge 3.0 (12 AWG, Anderson) · fuse block → dimmer 0.4 · COB near end 1.5 ·
COB far end 5.5 · bedside downlights 3.0 · boot downlights 5.0 · USB panel 1.5 ·
tailgate switch 1.0 (signal)

### Crimping rules
- **Cut long, crimp one end, fit it, then cut the second end in place.** Pre-cutting both
  ends off a drawing produces a bin of expensive offcuts.
- **Stamp or label both ends before it goes in**, not after.
- Heat shrink every crimp with the adhesive-lined 3:1.

---

## Build order

1. **Measure the COB strip's actual draw.** Everything about the dimmer depends on it.
2. Check whether the downlights dim — decides if dimmer channel 2 is used or spare.
3. Buy the battery.
4. Mount battery, shunt, isolator, busbars and fuse block on a board **outside the van**
   and bench the lot.
5. Shunt + battery + main fuse only → confirm VictronConnect reads **0.0 A**.
6. Negative busbar → shunt load side, chassis bond on → still 0.0 A.
7. Fuse block in, all ways fused but empty → still 0.0 A.
8. Run ceiling and frame cable **before** lining and insulation go back in. Label both
   ends as you pull. Pull the under-bed draw string now.
9. Downlights first — simple, easy to fault-find. Confirm ~1.0 A.
10. COB strip and dimmer. Confirm draw scales smoothly with the knob.
11. Rewire the solar controller's negative to the shunt load side.
12. DC-DC last, engine off. Start engine, confirm charge current reads positive.

---

## Open — blocking the final cut list

1. Solar controller make, model, **amp rating**, MPPT or PWM.
2. What the solar controller is currently wired to. **If it has been charging the starter
   battery, that connection comes off** when the house battery goes in — otherwise the two
   batteries are bridged through the controller, which defeats the DC-DC entirely.
3. COB strip measured amps at full brightness.
4. Are the downlights dimmable?
5. Fuse block total amp rating.
6. Kings fridge model, and where the slide physically lives.
7. The seven measurements listed in the HTML: seat → battery · battery → fuse board ·
   battery → fridge Anderson (along the route, not straight line) · bed length and slide
   travel · drawer unit position · ceiling height and strip route · USB panel position.

## Layout as described (3 Nov, unmeasured)

Battery behind the driver's seat, ~50 cm further back; that point is the start of the bed.
Bed runs to the rear of the van and slides toward the passenger side to make a near-full
double, with legroom left between the bed and the bedside table even fully extended.
Bedside table / drawers on the passenger side over the wheel arch. Starter battery under
the passenger seat. Engine under the front seats — so the **alternator-to-DC-DC run is
short**, around 2 m, not the 4 m a conventional van would need.
