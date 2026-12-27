# Xchecklist checklists for X-Plane 12 aircraft

**710 interactive checklists (`clist.txt`)** for the
[Xchecklist](https://github.com/sparker256/xchecklist) plugin, covering a
large X-Plane 12 hangar: airliners, bizjets, turboprops, GA aircraft,
warbirds, military jets, helicopters, gyroplanes, ultralights and the
VSKYLABS RC models.

## Why

Xchecklist shows a checklist in a window in X-Plane and can tick items off
by itself when a dataref reaches the right value (parking brake set,
beacon on, flaps at 10°...). Most add-ons ship no checklist for it. These
files give each aircraft a checklist that works with that aircraft's own
cockpit.

## How they were made

Every checklist was written for the specific `.acf` it sits next to, and
the datarefs were taken from that aircraft (its `.acf`, cockpit objects and
plugins) so that automatic items really react in that model. There are two
kinds, and the header of each file says which one it is:

| Type | Files | What it is |
|---|---|---|
| **document-based** | 539 | Follows the aircraft's own documentation: the manual or checklist PDF that came with the add-on, a real-world POH/AFM or operator manual for the type, or another public source. The steps are paraphrased, not copied. The `# Source:` line names the document and pages. Items added because the model needs them (for example a cold and dark start) are marked. |
| **generic** | 171 | For aircraft with no usable documentation. Built from the `.acf` data (engine type, gear, flaps, systems) and the switches that actually exist in the 3D cockpit. Marked `GENERIC ... NOT taken from a POH`. |

Items with a dataref are checked automatically; items without one have to
be clicked. Things the simulator cannot show (circuit breakers, tie-downs,
control locks...) are left out.

[`AIRCRAFT.md`](AIRCRAFT.md) lists the aircraft models covered,
[`CHECKLISTS.md`](CHECKLISTS.md) every file with its type and source.

## Installation

The folders under [`Aircraft/`](Aircraft/) mirror the X-Plane 12
`Aircraft` folder (`Aircraft/<manufacturer>/<package>/...`).

1. Install the Xchecklist plugin.
2. Find your aircraft's folder in `Aircraft/` and copy the checklist file
   into the same folder in your X-Plane install, next to the `.acf`.
   - `<acf name>_clist.txt` is used for that `.acf` only.
   - `clist.txt` is used for every `.acf` in that folder.
3. Load the aircraft and open the checklist from **Plugins → Xchecklist**.

Folder names come from the versions installed when the checklists were
written. If your package folder has a different name (a newer version, for
example), copy the file into your folder anyway. The file name has to match
your `.acf`, or be `clist.txt`.

Back up any `clist.txt` that the aircraft author already ships before you
replace it.

## Notes

- For flight simulation only. Not for real-world flying.
- Aircraft and product names belong to their respective owners. No files
  from the aircraft add-ons are included, and checklists that ship with
  add-ons are not part of this repository.
- If a dataref doesn't react in your version of an aircraft, issues and
  pull requests are welcome.

Little Navmap performance profiles for the same aircraft:
[501NotImplemented/LittleNavMap](https://github.com/501NotImplemented/littlenavmap).
