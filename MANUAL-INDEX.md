# Factory manual — index and extraction state

**What an agent needs to know before reaching for a manual page.** This is the lookup layer
over the factory workshop manual extracts that live in `public/images/guides/`.

---

## READ THIS FIRST — what is actually here

| | Status |
|---|---|
| Cropped manual pages, named by group-page | **17 images** — indexed below |
| Captions describing each one | **Yes** — written into the guides |
| **Source scanned manual (PDF)** | **NOT IN THIS REPO** |
| **OCR'd / searchable manual text** | **Does not exist** |
| **Page-by-page breakdown of the full manual** | **Does not exist** |

**So: there is no AI-readable memory of the manual.** What exists is 17 hand-cropped
diagrams, each pulled for a specific job and captioned by hand. An agent can find and cite
those 17. It cannot search the manual, because the manual isn't here.

The only PDF in the repo is `public/references/lower-ball-joint-questions-forum-thread.pdf`
— a forum thread, not a manual.

**To close that gap:** drop the scanned manual PDFs into `references/manual/` and they can
be OCR'd and indexed page by page. Until then this file covers the extracted 17 only, and
anything outside those pages needs the paper manual.

---

## Group numbering

The filenames follow the factory scheme — `manual-<group>-<page>`. So
`manual-33-26-lower-arm-bushing.jpg` is **group 33, page 26**.

| Group | Covers | Extracted here |
|---|---|---|
| 15 | Intake & exhaust | 2 pages |
| 26 | Front axle / hub | 3 pages |
| 33 | Front suspension | 7 pages |
| 35 | Service brakes | 3 pages |

Groups with **nothing extracted**: engine (11), cooling (21), fuel (22), engine electrical
(23), rear axle (27), rear suspension (34), steering (37), body (51). If a job touches
those, there is no manual page in this repo for it.

---

## The 17 extracts

### Group 15 — intake & exhaust

| Page | Shows | Guide | File |
|---|---|---|---|
| 15-10 | Air cleaner assembly, exploded (diesel) | `air-cleaner-diesel` | `air-cleaner-diesel/manual-15-10-air-cleaner-exploded.jpg` |
| 15-11 | Inspection points, clearing a clogged element | `air-cleaner-diesel` | `air-cleaner-diesel/manual-15-11-inspection.jpg` |

### Group 26 — front axle / hub

| Page | Shows | Guide | File |
|---|---|---|---|
| 26-26 | Axle hub + free-wheeling hub, exploded | `front-wheel-bearing` | `front-wheel-bearing/manual-26-26-hub-exploded.jpg` |
| 26-30 | Dial gauge setup for drive shaft axial play | `front-wheel-bearing` | `front-wheel-bearing/manual-26-30-axial-play-disassembly.jpg` |
| 26-31 | Brake disc removal, bearing outer race press tooling | `front-wheel-bearing` | `front-wheel-bearing/manual-26-31-bearing-replacement.jpg` |
| *rev.* | Installation service points A, B and C | `front-wheel-bearing` | `front-wheel-bearing/manual-rev-installation-service-points.png` |

> **`manual-rev-installation-service-points.png` is from a *revised printing*, not the same
> edition as the numbered pages.** It has no group-page number. Where it disagrees with the
> numbered pages, it supersedes them — that's the point of a revision. Flagged because a
> future session will otherwise treat the two as interchangeable.

### Group 33 — front suspension

| Page | Shows | Guide | File |
|---|---|---|---|
| 33-23 | Shock absorber + lower arm, exploded | `front-suspension-ball-joints` | `ball-joints/manual/manual-33-23-shock-lower-arm.jpg` |
| 33-26 | Lower arm bushing removal + press-in tools | `front-suspension-ball-joints` | `ball-joints/manual/manual-33-26-lower-arm-bushing.jpg` |
| 33-26 | Front bushing remove/press tooling | `lower-arm-bushings` | `lower-arm-bushings/manual-33-26-bushing-remove-press.jpg` |
| 33-27 | Bushing pull-out and press-in tooling | `lower-arm-bushings` | `lower-arm-bushings/manual-33-27-bushing-pullout-pressin.jpg` |
| 33-27-1 | Rear bushing remove/press tooling | `lower-arm-bushings` | `lower-arm-bushings/manual-33-27-1-rear-bushing.jpg` |
| 33-28 | Upper arm, exploded | `front-suspension-ball-joints` | `ball-joints/manual/manual-33-28-upper-arm.jpg` |
| 33-30 | Upper ball joint starting-torque tool, dust cover sealant/grease points | `front-suspension-ball-joints` | `ball-joints/manual/manual-33-30-upper-ball-joint-checks.jpg` |
| 33-34 | Stabilizer bar, exploded | `stabilizer-bar` | `stabilizer-bar/manual-33-34-stabilizer-bar.jpg` |

> **Page 33-26 is cropped twice**, in two different folders, for two different guides. They
> are crops of the same manual page, not two pages. Don't treat a difference between them
> as a contradiction in the manual — it's a difference in framing.

### Group 35 — service brakes

| Page | Shows | Guide | File |
|---|---|---|---|
| 35-79 | Rear drum brake shoe, leading/trailing, 4WD, exploded | `rear-brake-shoes` | `rear-brake-shoes/manual-35-79-rear-brake-exploded.jpg` |
| 35-81 | Grease points, sealant, shoe outer diameter adjustment | `rear-brake-shoes` | `rear-brake-shoes/manual-35-81-grease-adjust.jpg` |
| 35-83 | Brake drum removal, wheel cylinder return spring tool | `rear-brake-shoes` | `rear-brake-shoes/manual-35-83-wheel-cylinder.jpg` |

---

## Lookup by job

| Working on | Pages |
|---|---|
| Front wheel bearing / free-wheeling hub | 26-26, 26-30, 26-31, + the revised service-points sheet |
| Upper ball joint | 33-28, 33-30 |
| Lower ball joint / lower arm | 33-23, 33-26 |
| Control arm bushings | 33-26, 33-27, 33-27-1 |
| Sway bar | 33-34 |
| Rear drum brakes | 35-79, 35-81, 35-83 |
| Air cleaner (diesel) | 15-10, 15-11 |
| **Anything else** | **No manual page here — use the paper manual** |

---

## Adding an extract

1. Crop from the manual at a resolution where the **torque figures and part callouts are
   readable**. A diagram you can't read the numbers off is decoration.
2. Name it `manual-<group>-<page>-<what-it-shows>.jpg`. Keep the group-page prefix — it's
   what makes this index possible and what lets anyone check the crop against the paper.
3. Save under `public/images/guides/<guide-slug>/`, or `<guide-slug>/manual/` where a guide
   has both manual diagrams and job photos (see `ball-joints/`).
4. Caption it in the guide with the page number: `![Factory manual … , page 33-28](…)`.
5. **Add a row to the table above in the same commit.** An extract that isn't indexed here
   is invisible to the next session.

## Copyright

These are extracts from a factory service manual, reproduced for repair reference on a
public repo. Crops are limited to the specific diagram needed for a documented job rather
than the whole manual — worth keeping that way, and worth not committing a full scan to a
public repository even once the PDFs exist locally. Keep source scans in
`references/manual/` and gitignore them; index and cite the pages here instead.
