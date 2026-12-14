# Handover — 29 Sep 2026, end of day

Picking this up tomorrow: read this, then the Google Sheet, then
`src/content/guides/front-wheel-bearing.md` → "Sourcing MB990954".

**The van:** 1991 Mitsubishi Delica / L300 Starwagon, **P25W, 4D56 2.5L diesel, 4WD**, blue.

> ⚠️ **This repository is public.** Rego, VIN, the parts-sheet URL and the service-account
> email live in **`PRIVATE.local.md`**, which is gitignored. Read that file for those
> values. **Never quote them into a tracked file, an issue, or a commit message.**

**The sheet:** URL and the service-account details are in `PRIVATE.local.md`.
Four tabs, all written through a service account with Editor access (granted 29 Sep).
Python needs `google-api-python-client` + `google-auth` — already installed for
python3.9 under `--user`.

| Tab | gid | What it is |
|---|---|---|
| Parts Inventory | 301300786 | 162 rows. Master list. Column K = Status, added today. Rows 154–162 are Turbocharger, added 15 Dec. |
| Fitted & Owned | 1738597984 | 23 rows. Everything bought, fitted or on order. Green = done, amber = pending. |
| Work Done & Invoices | 1732422811 | Mechanic invoice, line by line, mapped to Parts Inventory rows. |
| Do Not Buy - Wont Fit | 1415756334 | 8 rows. Tools and parts that look right and aren't. Aiden created this tab; a duplicate I'd made was deleted. |
| Parts Replaced | 1801803204 | Empty. Aiden created it; nothing written to it yet. |
| Turbo Pre-Fit Checks | 1888928883 | Added 15 Dec. 14 checks before a new turbo goes on, Status column per row. The repo guide owns the "why"; this tab owns the state. |

The sheet is titled "1992" — the mechanic's invoice says build date **1991**. Not corrected
yet because renaming a shared doc is Aiden's call.

---

## ONE THING I GOT WRONG TODAY — don't inherit it

I told Aiden that every Australian retailer only catalogues the L300 as the **RWD Express**,
and wrote a fitment warning into the sheet saying so. **That was wrong.**

Online Auto Parts holds a separate **"Mitsubishi L300 Starwagon SG 4 cyl 4D56 2.5L 2477cc"**
record — it's what matched his Cozza 4x4 shocks. My mistake was guessing `?size=` URL slugs,
which **silently fall back to the Express catalogue instead of 404ing**, so four different
wrong slugs all returned the same 1,087-product Express list and looked like confirmation.

Row 149 of Parts Inventory has been corrected in place. The practical damage:

- The **45 AU-local rows (105–148)** were scraped under the **Express** filter.
- Engine, cooling, filters, belts, rear brakes — **fine**, shared across RWD and 4WD 4D56.
- **Wheel bearings, ball joints, front pads, front rotors, shocks, CV — re-scrape needed**
  under the Starwagon SG record before anyone orders off those prices.
- Proof the records differ: the Cozza 4x4 front shock at **$87.95 list** appears nowhere in
  the Express catalogue.

**Set the vehicle through OAP's garage picker (Make → Model → Year). Do not edit the URL.**

---

## REMAINING TASKS

### 1. Re-scrape the front-end categories under Starwagon SG — highest value
Set the vehicle in the OAP garage properly, then redo these categories and **overwrite**
rows 105–148 where they're front-end (do not append a second set — one row per part):

`wheel-bearing`, `ball-joint`, `disc-brake-pad`, `disc-rotor`, `shock-absorber`,
`sway-bar-link-bush`, `cv-boot`, `free-wheeling-hub`, `control-arm-bush`,
`tie-rod-relay-end`, `idler-arm`, `pitman-arm`

URL shape once the garage is set:
`https://www.onlineautoparts.com.au/category/<slug>?size=<vehicle-slug>`
Category slug list came from `top-seller-vehicle-categories.xml` — grep it for a known
vehicle to get the full ~73 slugs. OAP's own site search misses its own stock; browse
categories directly.

### 2. Suppliers not yet swept
Nothing has been checked at **Repco** or **Supercheap** by vehicle, for the parts OAP
doesn't carry at all:

engine mounts · transmission mounts · universal joints · brake master cylinder ·
rear wheel cylinders · tie rod ends · free-wheeling hub · control arm bushes ·
steering rack · air filter

Notes: Repco's search returns **0 results for aftermarket part numbers** like `BJ275` or
`DB1113` — they're under Repco SKUs, so search by vehicle, not by number.
**Sparesbox is dead** — closed to orders 8 Sep 2026, redirects to Repco's Performance Hub.
Any Sparesbox link in old notes is a dead end (logged at Parts Inventory row 148).

### 3. Three receipts would close three open rows
Aiden has the info, it just isn't recorded:
- **Repco front pad SKU** — he says "the standard cheaper brand". Row is marked DONE but
  part number is TBC, so we don't know if it's 4WD-spec.
- **Cozza 4x4 shock ZPN** — paid $83.55 ea (member, 5% off $87.95). Listing is Starwagon SG,
  but the ZPN wasn't captured, so there's no direct link.
- **Repco wiper part number** — fitted, brand unrecorded. OAP lists `450UE` single and
  `BBE450PR` pair for this vehicle as a reference for next time.

### 4. Verify the Amayama lower ball joints against the VIN — before ordering
Row 8 was resolved today: **MR296270** = BALL JOINT KIT, FR SUSP LWR ARM, **RH**, the pair to
MR296269 (LH). AUD 80.45 ex-Japan, free shipping, ETA 16 Oct. Aftermarket equivalents added
as rows 150–153: **555 SB7722L/R $56.10** and **CTR CBM23L/R $63.99**.

**But** Amayama's fitment list for both OEM numbers shows Challenger / Delica *Truck* / L200 /
Pajero / Montero / Strada and **does not list the L300 Starwagon**. Check the VIN (see
`PRIVATE.local.md`) against their diagram before anyone spends money. He has already bought
lower ball joints (Protex BJ278 LH, Cozza BJ277 RH) so this is a cross-reference, not a
purchase — keep it marked "Reference only".

### 5. The spring scale is the actual blocker on the wheel bearing job
A 0–20 N / 0–2 kg spring balance, ~$20 from Supercheap or Bunnings. Parts Inventory row 104,
Fitted & Owned row 19. Step C turning resistance (**target 10–15 N**, the overlap between the
two manual revisions) is the measurement that decides whether the bearings last. Everything
else for that job is sorted; this isn't.

---

## DONE TODAY — don't redo

**Guide** (`src/content/guides/front-wheel-bearing.md`):
- "Tools that look right and aren't" now carries T&E's own spec table proving
  **Endeavour ET1961-60 = T&E 1957-A = Toledo 320100** — one tooling, three badges, all the
  wrong engagement type (they grip notches on the nut's *outer edge*; the L300 nut has holes
  in its *face*).
- New table "Australian retailers checked, and what they actually stock", dated 29 Sep 2026.

**Sheet:**
- Column K "Status" added to Parts Inventory.
- Ball joints (upper + both lowers), Luso Overland tool → **BOUGHT**, green.
- Shocks all round → **INSTALLED**; 10 other shock listings greyed as superseded.
- Front pads → **DONE (Repco)**; 6 other front-pad listings greyed.
- Mechanic's invoice → 13 rows greyed as DONE (timing belt kit incl. balance shaft belt **and**
  water pump, seal kit, rocker cover gasket, alternator inc vac pump, coolant flush).
  **$2,889 inc GST** total.
- Row 8 resolved (MR296270), rows 150–153 added.
- Three tool rows + a spring scale row + 45 AU-local rows added earlier in the day.

**Watch for:** row indices shift when rows get deleted. The "Parts Inventory row" column in
Fitted & Owned holds hard row numbers — re-verify them after any delete. One was already
wrong today (control arm bushings pointed at row 38, the fan belt; corrected to 39/40) and
row 49, the rear brake drum, got greyed by mistake and was restored.

---

## STILL UNANSWERED
The daily tracker at `00 - Aidxn/Where stupid claudes go/daily-tracker.csv` has no row for
2026-09-29. Asked once, not answered — don't nag, just ask once more if the moment fits.
