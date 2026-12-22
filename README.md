# Navisworks Clash Detection: Structure vs Mechanical (Practice Project)

**Britt Voltz** · VDC / BIM Automation · [github.com/bvoltz](https://github.com/bvoltz)

A full coordination cycle in **Navisworks Manage 2027** on Autodesk's **Snowdon Towers** sample building: federate the models, build sets per trade, run hard clash tests at two tolerances, review results, separate real conflicts from modeling noise, group clashes into issues, assign owners, publish reports, then **fix a clash in Revit and re-run the test to confirm it Resolved**.

> **Practice project.** I used Autodesk's public Snowdon Towers sample models with a Navisworks educational license (non-commercial, learning use). This repo holds only my screenshots, reports and write-up; no model files.

***

## At a glance

| | |
|---|---|
| **Models** | Snowdon Towers Sample **Structural** + **HVAC** (Revit → NWC) |
| **Test** | Structural Framing **vs** Ducts · Hard clash |
| **Results at 0" tolerance** | **23 clashes** |
| **Results at 1" tolerance** | **1 clash** |
| **After review and grouping** | **6 issues**: 4 Active, 2 Reviewed, all assigned to Mechanical |
| **Closing the loop** | Lowered one duct 1½" in Revit → refreshed → re-ran: **2 clashes Resolved, 0 new**. A first attempt on the A-9 clash edited the wrong duct, and checking element IDs against the clash data caught it |
| **Deliverables** | Grouped HTML clash report, XML export, 11 screenshots |

**The takeaway:** 23 raw clashes were really **6 coordination issues**. Most repeated at the same grid lines on the typical floors (L3–L5), so a few duct-routing fixes would clear most of the list. And before editing the model, **confirm the element ID against the clash data** (see [section 7](#7-closing-the-loop-fix-in-revit-re-run-resolved)).

***

## 1. Setup

| Step | What I did |
|---|---|
| Federate | Appended the Structural and HVAC models (`.nwc`) and saved a working **NWF**, so updated models can be refreshed later. I kept a separate 4-model NWF (STR, HVAC, Plumbing, Electrical) for later tests. |
| Organize | Built sets per trade: **`STR - Structural Framing`** and **`MECH - Ducts`** (selected by Revit category from the Selection Tree's Properties view). |
| Units | My Navisworks is metric, so tolerances were entered in meters: **1" = 0.0254 m**. |

**NWC vs NWF vs NWD:** NWC is the converted cache of one model; NWF is the working file that links to the models and refreshes; NWD is a published snapshot for people who only need to view.

***

## 2. Clash test at zero tolerance: 23 clashes

![23 clashes at zero tolerance](images/01_str-vs-mech_tol0_23-clashes.png)

**What I'm seeing:** 23 hard clashes between steel framing and ductwork, on **L2, L3, L4, L5 and the M1 mezzanine**. Sorting by grid showed the same locations (**D-8(1)**, **E-5**, **C(2)**) repeating on L3, L4 and L5: one duct run per location, repeated on each typical floor.

### How deep do the overlaps go? (from the XML export)

| Overlap | ≈ Inches | Clashes |
|---|---|---|
| 0.026 m | **≈ 1.0"** | 1 |
| 0.011–0.014 m | ≈ 0.4–0.55" | 2 |
| 0.009–0.010 m | ≈ 0.35–0.4" | 8 |
| 0.004 m | ≈ 0.16" | 5 |
| 0.003 m | ≈ 1/8" | 7 |

***

## 3. Same test at 1" tolerance: 1 clash

![1 clash at 1-inch tolerance](images/02_str-vs-mech_1in_1-clash.png)

Raising the tolerance to 1" dropped the list from **23 to 1**: 22 overlaps were under an inch.

**Why I didn't stop there:** tolerance is a judgment call that should come from the project's **BIM Execution Plan**. A half-inch overlap with steel is still a duct that can't be installed as modeled, and insulation makes it worse. So I reviewed the sub-inch clashes instead of filtering them away.

***

## 4. Reviewing clashes: real vs. noise

### Real clash: duct into a beam (L2, grid A-9)
![Real clash at L2 A-9](images/03_real-clash_L2-A9.png)

- **Items:** W18x55 steel beam vs. round duct
- **Overlap:** 0.026 m (**≈ 1.0"**), the largest in the model
- **Read:** a vertical round duct (Element ID 1408231) runs about an inch into the beam's bottom flange.
- **Proposed fix:** Mechanical shortens or lowers the duct to clear the steel. No penetration in the beam. Still open (see [section 7](#7-closing-the-loop-fix-in-revit-re-run-resolved)).

### False alarm: duct touching a joist chord (L3, grid E-5)
![False alarm at L3 E-5](images/04_false-alarm_L3-E5.png)

- **Items:** 16K6 open-web steel joist vs. round duct
- **Overlap:** 0.003 m (**≈ 1/8"**)
- **Read:** the duct crosses the joist and grazes the top chord. That's modeling precision, not an installation problem. In the field, the duct sits a hair lower.
- **Decision:** marked **Reviewed**, not dismissed. Mechanical is still asked to confirm clearance.

### Small but real: duct running inside a joist (L5, grid D-5)
![Small real clash at L5 D-5](images/05_small-real_L5-D5.png)

- **Items:** 16K2 open-web joist vs. round duct
- **Overlap:** 0.010 m (**≈ 0.4"**)
- **Read:** the duct runs along the inside of the joist. Ducts often pass through joist web openings by design, but 0.4" into the chord needs to be confirmed.
- **Decision:** **Active**. Mechanical to confirm the duct fits through the web openings.

***

## 5. Grouping: 23 clashes → 6 issues

I grouped clashes by **location and root cause** and gave every issue the same naming format (`Levels – What vs what – Grid`), so it reads clearly in a coordination meeting.

| # | Issue | Clashes | Steel | Worst overlap | Status | Owner | Proposed action |
|---|---|---|---|---|---|---|---|
| 1 | **L2 – Duct into beam – Grid A-9** | 1 | W18x55 beam | ≈ 1.0" | Active | MECH | Shorten or lower the vertical duct to clear the beam |
| 2 | **M1 – Duct vs framing – Grid B/D-5** | 3 | 16K6 joists | ≈ 0.55" | Active | MECH | Reroute or lower the ducts below the joists on the mezzanine |
| 3 | **L5 – Duct inside joist – Grid D-5** | 1 | 16K2 joist | ≈ 0.4" | Active | MECH | Confirm the duct fits through the web openings; adjust if not |
| 4 | **L3–L5 – Duct vs beams – Grid D-8(1)** | 6 | W18x55 beams | ≈ 0.4" | Active (2 of 6 Resolved) | MECH | Same duct layout on 3 floors: lowering the L5 duct 1½" resolved 2; the other 4 are on other duct elements |
| 5 | **L3–L5 – Duct vs joists – Grid E-5** | 9 | 16K6 joists | ≈ 0.16" | Reviewed | MECH | Modeling precision; confirm clearance |
| 6 | **L3–L5 – Duct vs joists – Grid C(2)** | 3 | 16K6 joists | ≈ 0.16" | Reviewed | MECH | Modeling precision; confirm clearance |

**Why all to Mechanical:** ducts are far easier to move than structural steel. In a typical MEP coordination priority, structure and gravity systems hold position and ductwork adjusts.

### Issue 1: L2 – Duct into beam – Grid A-9
![Group L2 A-9](images/06_group_L2-A9.png)

### Issue 2: M1 – Duct vs framing – Grid B/D-5
![Group M1 B/D-5](images/07_group_M1-B-D5.png)

### Issue 4: L3–L5 – Duct vs beams – Grid D-8(1)
![Group L3-L5 D-8](images/08_group_L3-L5-D8.png)

The same duct layout crosses the same beams on **L3, L4 and L5**, stacked directly above each other. That's why 6 clashes are **one** issue: one design change, applied on each floor. But each floor's ducts are separate Revit elements, so lowering the L5 duct cleared only the 2 clashes on that duct and its neighboring piece; the other 4 are on other duct elements in the group (see section 7).

***

## 6. Reports

| File | Purpose |
|---|---|
| [`reports/STR_vs_MECH_grouped.html`](reports/STR_vs_MECH_grouped.html) | The meeting handout: 6 grouped issues with images, status, owner, element IDs and comments. **Download the `reports` folder and open the HTML in a browser.** GitHub shows HTML as source code. |
| [`reports/STR_vs_MECH_tol0.xml`](reports/STR_vs_MECH_tol0.xml) | All 23 clashes as structured data: distance, grid, element IDs. Input for a Python clash tracker (next step). |

***

## 7. Closing the loop: fix in Revit, re-run, Resolved

The goal: change the model where the clash comes from, bring the update into Navisworks, re-run the test, and see the clash marked **Resolved**. It took two attempts, and the failed one taught the bigger lesson.

### Attempt 1: L2 A-9, the largest clash (wrong element)

| Step | What happened |
|---|---|
| Find the element | Read a duct's Revit **Element ID** from Navisworks Properties (1453125), then used **Select by ID** in Revit |
| Fix: lower it 2" | Changed that duct's Middle Elevation by 2" (enough for the 1.0" overlap plus clearance), saved, rebuilt the cache, re-ran |
| Result | Still **Active**, overlap still exactly **0.026 m**. A sideways move of the same duct was also refused by Revit, because it's locked in by connected fittings at both ends |
| Root cause | Checking the clash data (XML export and HTML report) showed Clash1 is beam **627740** vs duct **1408231**. Duct 1453125 isn't in any of the 23 clashes. Navisworks Properties shows whatever was *last clicked*, and the **Pan** tool was active, so the panel was still showing an earlier object |
| Outcome | Reverted the change. A-9 stays **Active** for MECH, with the correct duct ID noted |

![A-9 still Active after editing the wrong duct](images/09_a9-still-active-after-lowering.png)

**Lesson:** before editing a model, **confirm the element ID against the clash report or XML**, not just the Properties panel. If a fix doesn't change the clash at all, suspect the element before the geometry. Also: a duct between fittings can't be moved on its own; on a real project the trade's detailer moves the whole run.

### Attempt 2: D-8(1), duct under a beam (resolved)

This time I selected the clash with the **Select** tool active, so Properties showed the right duct (Element ID 1467553, which matches Clash5 in the XML: beam 701426 vs duct 1467553), and looked at the geometry first. I skipped L5 D-5 (the duct threads through the joist web) and picked a duct crossing **under** a solid W18x55 beam: an overlap of 0.010 m (≈ 0.4") that lowering the duct would clear.

![Clash5 before: duct crossing under the W18x55 beam](images/11_d8-clash5-before.png)

| Step | What happened |
|---|---|
| Fix | Lowered the duct's Middle Elevation by **1½"** (10' 10" → 10' 8½"): clears the 0.4" overlap with about 1" to spare |
| Update | Saved the Revit model, rebuilt the HVAC cache, reopened the NWF |
| Re-run | **Clash5 and Clash11 → Resolved.** Clash11 is the same beam against duct piece 1467555; it resolved too, most likely because it's connected and moved with the change |
| Side effects | **0 new clashes**: the lower duct didn't create a conflict anywhere else |

![Clash5 and Clash11 Resolved after the re-run](images/12_d8-clash5-11-resolved.png)

***

## 8. Problems I solved along the way

| Problem | What I did |
|---|---|
| Revit models linked to each other, so linked geometry could load **twice** in Navisworks | Appended each discipline model on its own and checked the Selection Tree for duplicate geometry |
| Broken link paths when opening the sample models in Revit | Checked *Manage Links* to see which models each file references |
| Laptop with integrated graphics couldn't navigate the full building | Loaded only the 2 models the test needed, used Shaded/Head Light, and reviewed clashes one at a time with Hide Other + Auto-zoom |
| *Find Items* crashed Navisworks every time | Built the sets from the Selection Tree's **Properties** view instead |
| Navisworks units in meters | Converted tolerances (1" = 0.0254 m) and documented it |
| A test's tolerance was changed after it ran, so results showed **Old** | Reset the tolerance, re-ran and saved: one test per tolerance |
| Revit wouldn't save: *"read-only or opened by someone else"* | The model copies kept the read-only flag from the Autodesk samples folder; cleared it on the file I was editing |
| **Refresh** didn't pick up the Revit change | The NWF loads the `.nwc` cache, and Refresh only reloads files that changed. This laptop's Revit has no NWC exporter, so I opened the updated `.rvt` in Navisworks to rebuild the cache, then reopened the NWF |
| Tab-selecting the duct grabbed the **linked Electrical model** instead, and moved it | Caught it in Properties ("Linked Revit Model"), closed Revit without saving and reopened clean |
| Clicks in Navisworks weren't selecting objects, so Properties kept showing an older object, which led to editing the wrong duct in Attempt 1 | The **Pan** tool was active; switched back to **Select**, and now cross-check element IDs with the XML |

***

## 9. Key concepts applied

- **Hard vs. clearance clashes:** physical overlap vs. too close (access, insulation, code clearance)
- **Tolerance:** filters small overlaps; set by the BEP, applied with judgment
- **Statuses:** New → Active (found again, not fixed) → Reviewed → Approved → Resolved. After re-running, my clashes moved from *New* to *Active*; after the Revit fix, two moved to **Resolved**. That's how progress is tracked between model updates.
- **Element IDs:** the Revit Element ID ties a Navisworks clash back to the exact object in Revit; verify it against the clash data before editing
- **Connected elements:** ducts and pipes are tied to their fittings, so fixes usually move a whole run, not one piece
- **Grouping:** one root cause = one issue, so the meeting talks about decisions, not 23 rows
- **Ownership:** every issue gets an assignee, a comment and a next step

***

## 10. Next steps

- [x] **Close the loop:** fix a clash in Revit → refresh in Navisworks → re-run → confirm **Resolved** (D-8, Clash5 and Clash11)
- [ ] Fix A-9 on the correct duct (1408231), and apply the same fix to the other 4 clashes in D-8(1)
- [ ] Run the remaining tests: MECH vs PLMB, STR vs PLMB, and an electrical **clearance** test (cable trays vs. ducts and pipes)
- [ ] **Python clash tracker:** read the XML export and summarize open vs. resolved issues by trade and level over time

***

*Snowdon Towers sample models © Autodesk, used for learning with an educational license. Screenshots and write-up are my own.*
