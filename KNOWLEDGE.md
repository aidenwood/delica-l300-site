# Delica L300 — knowledge base

Everything known about this van, in one index. **1991 Mitsubishi Delica / L300 Starwagon,
P25W, 4D56 2.5L diesel, 4WD.**

> ⚠️ **This repository is public.** Rego, VIN, the parts-sheet URL and the service-account
> email are in **`PRIVATE.local.md`**, which is gitignored. Never quote those values into a
> tracked file, an issue, or a commit message. Model, variant and engine code are fine —
> they're what a repair guide needs.

---

## Start here, in this order

| | File | What it carries |
|---|---|---|
| 1 | **`HANDOVER.md`** | Live state: what's fitted, what's on order, open tasks, and one documented mistake not to inherit |
| 2 | **`PRIVATE.local.md`** | Identity + sheet access. Gitignored. |
| 3 | **`AGENTS.md`** / **`CLAUDE.md`** | How to work in this repo |
| 4 | This file | The map |

---

## The three bodies of work

### 1. Repair + parts reference — the public site

Eleven guides in `src/content/guides/`, rendered by Astro to a public reference site. This is
the part the repo exists for: an unofficial repair and parts reference for a vehicle whose
documentation is scattered, Japanese, or behind a paywall.

| Guide | Lines | Covers |
|---|---|---|
| `front-suspension-ball-joints.md` | 302 | Front suspension ball joint replacement, 4WD |
| `parts-cross-reference.md` | 229 | Filters, belts, suspension — OEM ↔ aftermarket |
| `front-wheel-bearing.md` | 170 | Front wheel bearing, 4WD, automatic free-wheeling hubs |
| `turbocharger-replacement.md` | 125 | TD04 replacement — AU suppliers, prices, 13-point pre-fit checklist |
| `steering-rack.md` | 94 | Power steering gear box — R&R, specs, rebuild |
| `rear-brake-shoes.md` | 82 | Rear drum brake shoes, 4WD |
| `lower-arm-bushings.md` | 70 | Front lower control arm bushings, 4WD |
| `stabilizer-bar.md` | 50 | Sway bar removal, 4WD |
| `air-cleaner-diesel.md` | 49 | Air cleaner / intake hose removal, diesel |
| `radiator-replacement.md` | 46 | Radiator replacement |
| `electrical-fuse-box.md` | 41 | **Factory** fuse box diagram — not the house system |

Images live under `public/images/guides/<guide-slug>/`. Reference scans in
`public/references/`.

**Factory manual extracts → [`MANUAL-INDEX.md`](MANUAL-INDEX.md).** 17 cropped pages from
the factory workshop manual, indexed by group-page with a lookup-by-job table.

> **The source manual is not in this repo**, and there is no OCR'd or searchable version of
> it. An agent can cite those 17 pages and nothing else. Groups with no extracts at all:
> engine, cooling, fuel, engine electrical, rear axle, rear suspension, steering, body.
> To close that gap, drop the scanned PDFs into `references/manual/` (gitignored) and they
> can be OCR'd and indexed page by page.

**Front axle diagrams** — `Front Axle Diagram Print*.png` / `.afdesign` / `.pdf` at the
repo root are the print-ready versions of the front axle exploded view. Source files are
Affinity Designer.

### 2. Parts sourcing — the Google Sheet

Four tabs, 153 parts, tracked outside the repo. Structure and access in `PRIVATE.local.md`;
current state and open sourcing tasks in `HANDOVER.md`.

**The one thing to carry forward:** Online Auto Parts holds a separate *Starwagon SG 4D56*
record from the *Express* catalogue, and guessing `?size=` URL slugs **silently falls back
to the Express catalogue instead of 404ing**. Four wrong slugs all returned the same list
and looked like confirmation. Set the vehicle through the garage picker; never edit the
URL. Front-end rows scraped under the wrong filter still need re-doing — see `HANDOVER.md`.

### 3. 12V house electrical — the camper build

→ **`van-electrical/ELECTRICAL.md`**

Full context: the system, the non-negotiables, parts delivered and what's wrong with three
of them, circuit schedule, cut list, build order, and what's still unmeasured.

Interactive diagram at `van-electrical/out/index.html` — schematic, plan view, circuit
schedule, cut list, sizing maths. Serve it:

```bash
cd van-electrical/out && python3 -m http.server 8731
# http://localhost:8731/
```

**`ELECTRICAL.md` is the prose record; the HTML is the drawing.** If they disagree, fix
both — don't fork one.

Headline state as of 3 Nov 2026: distribution and lighting parts delivered; **no house
battery, DC-DC, busbars or main fuse yet**. Solar (150 W + controller with a LiFePO4
profile) already on the van. Nothing cut to length — the cut list is provisional until
the van is measured.

---

## Conventions

- **One file owns a thing.** Edit in place. No `thing_v2.md`, no parallel "final" copy.
  Two live definitions of the same fact is how a wrong answer gets restored three times
  in a morning.
- **Label what's unverified.** Every doc here separates confirmed from assumed. A change
  without evidence is a hypothesis — say so rather than writing "verified working".
- **Record what proves it.** When a part number or a fitment is settled, name the source
  that settled it. Provenance is the difference between knowing and guessing.
- **Public repo discipline.** Before committing, check nothing private has crept in:

  ```bash
  git diff --cached | grep -iE "vin|rego|docs\.google|gserviceaccount" 
  ```

---

## Open questions, across all three

**Parts** — re-scrape the front-end categories under the Starwagon SG record; sweep Repco
and Supercheap for what OAP doesn't carry; verify the Amayama lower ball joints against the
VIN before ordering.

**Turbo** — the `49177-` number on the compressor housing ID plate is unread, so no supplier
option in `turbocharger-replacement.md` is confirmed as the right fitment yet. Photograph the
plate, then get a recon-exchange quote. None of the pre-fit checks have been done — track
them on the sheet's `Turbo Pre-Fit Checks` tab, which owns the state; the guide owns the why.

**Electrical** — solar controller make/model/amp rating and what it's currently wired to;
COB strip measured draw; whether the downlights dim; fuse block total rating; and the seven
van measurements that turn the provisional cut list into a real one.
