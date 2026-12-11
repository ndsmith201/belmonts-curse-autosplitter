# Castlevania: Belmont's Curse — LiveSplit

A ten-boss autosplitter with **two route orders**, **custom split names**, **first-movement auto-start**, **loading-screen removal**, and a compact layout with embedded boss portraits.

| Talos first | Carmilla first |
| :---: | :---: |
| <img src="assets/livesplit-layout.png" alt="Talos-first LiveSplit route with all ten boss portraits" width="280"> | <img src="assets/livesplit-carmilla-first.png" alt="Carmilla-first LiveSplit route with all ten boss portraits" width="280"> |

## Included files

| File | Purpose |
| --- | --- |
| [BelmontsCurse-Bosses.asl](BelmontsCurse-Bosses.asl) | Detects movement, boss defeats, Dracula's final HP, and loading screens. |
| [BelmontsCurse-Bosses-MovementStart.lsl](BelmontsCurse-Bosses-MovementStart.lsl) | LiveSplit layout with a scriptable autosplitter component. Select the script during setup. |
| [BelmontsCurse-Bosses-Talos-First.lss](BelmontsCurse-Bosses-Talos-First.lss) | Talos → Carmilla route with embedded portraits. |
| [BelmontsCurse-Bosses-Carmilla-First.lss](BelmontsCurse-Bosses-Carmilla-First.lss) | Carmilla → Talos route with embedded portraits. |

Both routes use the same script and layout. Each supplied `.lss` saves its route separately from the displayed names, so every split can be renamed, including using duplicate names. Keep all ten positions in the selected boss order. To switch routes, reset the timer, then load the other `.lss` before creating a new save.

## Setup

1. Select **Code → Download ZIP** on GitHub and extract it into a permanent folder. Keep the script, layout, and route files together.
2. In LiveSplit, right-click **Open Splits → From File** and choose either `BelmontsCurse-Bosses-Talos-First.lss` or `BelmontsCurse-Bosses-Carmilla-First.lss`. Both are blank routes with no recorded times; keep your own `.lss` if it contains PBs you want to preserve.
3. Right-click **Open Layout → From File** and choose `BelmontsCurse-Bosses-MovementStart.lsl`.
4. Open **Edit Layout**, double-click **Scriptable Auto Splitter**, and browse to `BelmontsCurse-Bosses.asl` in the folder you just extracted. The bundled layout starts with a blank script path. When updating an existing layout, reselect the script to replace the saved path to your older copy. Keep **Starting** and **Splitting** enabled, then save the layout.
5. Load the layout and reset the timer **before creating a new save**. Creating that save arms auto-start; your first directional movement starts the timer once gameplay controls become available. Keyboard and controller movement both work.
6. Reset manually between attempts, then create another new save. The normal Start/Split hotkey remains available.

## Renaming splits and keeping existing times

Reset the timer, then right-click **Edit Splits**. Change the entries in the **Name** column, click **OK**, and right-click **Save Splits**. Any names work, including duplicates. Renaming a label does not change which boss belongs to that position or select a different route.

Older files with the original ten boss names or the category **Boss Route (Talos First)** or **Boss Route (Carmilla First)** are recognized automatically and receive the route ID in memory. Let the game attach, then use **Save Splits** to retain that ID and your existing PBs and other times.

If an older file is already fully renamed, has no route ID, and has an unrecognized category, open **Edit Layout → Scriptable Auto Splitter** and choose exactly one of these checkboxes:

- **Older renamed file: Talos before Carmilla**
- **Older renamed file: Carmilla before Talos**

Both options are off by default. Choose the order that matches the existing rows, let the game attach, then use **Save Splits**. You do not need to replace your file or discard its times. Files that already have a route ID ignore these legacy options.

## Reordering or removing splits

Reset the timer before editing. Use **Save Splits As** to keep a separate copy if the current file contains PBs or other times you want to preserve.

1. Right-click LiveSplit and select **Edit Splits**.
2. Select the boss row you want to change.
3. To reorder it, use **Move Up** or **Move Down** until it reaches the desired position. The boss portrait moves with the row.
4. To remove it, select the row and click **Remove Segment**.
5. Click **OK**, then right-click **Save Splits As** and save the edited route under a new name.

**Autosplitter compatibility:** changing labels is safe, but moving or removing rows does not update the saved boss mapping. Automatic starting and splitting require exactly ten segments in the selected route's boss order. Files with a different segment count are rejected. To swap Talos and Carmilla, reset the timer and load the other included `.lss`.

For a custom route, open **Edit Layout → Scriptable Auto Splitter**, turn off **Starting** and **Splitting**, and use your LiveSplit hotkeys to start and split manually. Leave the component enabled to keep loading-screen removal, and keep the timer on **Game Time**. Save the layout after changing its settings.

## Timing behavior

- **Auto-start:** a newly created save arms the timer. Holding a direction through the opening starts timing when the game first accepts movement. Jump or attack alone does not start it.
- **Existing saves:** loading an existing save does not arm or start the timer. Attaching during an already-created new-save intro does not trigger a late start.
- **Game Time:** room-to-room loading still pauses the clock. When quitting to the main menu or loading a save, the clock pauses only while the full-screen red-and-gold **Loading** artwork is displayed. Time before that artwork appears, after it disappears, and in normal menus counts normally. The script and included layout use Game Time; LiveSplit also records Real Time.
- **Boss splits:** the first nine bosses split when their live defeat flags appear. Dracula finishes the run when his final beast form's health drops from above zero to **0 HP**. Keep all ten positions in your selected route's boss order and keep the timer running during boss defeats. Labels can be changed freely. Previously defeated bosses are ignored when attaching, starting, or loading an existing save. Other route orders are not supported.
- **Reset:** resets remain manual. Resetting on the same save does not rearm auto-start; create another new save for the next attempt.

### Loading-screen boundaries

Menu and save-loading removal follows the loading artwork's own visibility. Bat-curtain transitions before and after that artwork count normally. Engine loading flags, a prepared loading scene, and a missing player do not pause the clock by themselves. Visible room-loading icons independently pause the clock; background room prefetch does not. Boundaries are observed on the next script poll, at 30 samples per second.

## Boss order

| # | Talos first | Carmilla first |
| --- | --- | --- |
| 1 | The Fallen | The Fallen |
| 2 | Joan | Joan |
| 3 | Medusa | Medusa |
| 4 | Death 1 — Catacombs | Death 1 — Catacombs |
| 5 | Isaac 1 — first encounter | Isaac 1 — first encounter |
| 6 | **Talos** | **Carmilla** |
| 7 | **Carmilla** | **Talos** |
| 8 | Death 2 | Death 2 |
| 9 | Isaac 2 | Isaac 2 |
| 10 | Dracula — final beast form | Dracula — final beast form |

Dracula's first-form defeat does not finish the run. The final split uses the beast form's actual health instead of waiting for its defeat flag or death sequence. The temporary 1-HP protection during a grab does not finish the run. Loading a boss already at zero HP does not trigger a late finish.

## Compatibility and validation

Supports **Steam 1.1.5 (build 27097039)**, **Steam 1.1.4 (build 26485918)**, and **Steam 1.1.3 (build 25975867)** with **LiveSplit 1.8.25 on 64-bit Windows**. The script locates the running game automatically and reads memory without modifying the game or its save files. Route information is kept in the LiveSplit `.lss` when you save splits. All portraits are embedded in each splits file.

The script uses the SHA-256 of `GameAssembly.dll` to select the offsets for each supported build. A changed game binary requires an updated script.

### Steam 1.1.5 validation

LiveSplit's ASL engine attached to build 27097039 and read the loading state in the main menu. All ten boss defeat IDs matched the updated game assets. Both routes passed simulated movement-start, load-removal, and ten-boss split checks, including the final beast's drop to 0 HP. A complete live run on 1.1.5 is still pending.

### Steam 1.1.4 validation

The updated script attached to build 26485918 in LiveSplit and read the active save, boss progression, and loading state. All ten boss defeat IDs matched the updated game assets. Both ten-boss routes passed simulated splits in LiveSplit's native ASL engine, including the final beast's drop to 0 HP. A complete live route on 1.1.4 is still pending.

### Steam 1.1.3 validation

Both route orders passed ten-boss checks in LiveSplit's native ASL engine, along with movement-start, loading-pause, and zero-HP safety checks. The route files and all portraits were loaded and rendered with LiveSplit.

Loading checks use an independent test timer. Native tests cover separate room and full-screen visibility, normal menu time, background loading flags, transient read failures, and restored boss flags appearing during loading without causing a split.

A live quit-and-reload check confirmed the artwork boundaries within one script poll. The timer counted the bat-only quit transition, the main-menu wait, and the final bat exit; it excluded about four seconds while the loading artwork was displayed. Reloading caused no historical boss splits. A separate reader also found the actual visible artwork with its cache cleared, verifying attachment during an existing load.

Custom names were checked on both routes, including duplicate, blank, and non-English labels. Native clone, save, and reload checks preserved the route, PBs, best segments, and history. The route ID does not appear in the layout title.

**The final-beast finish is verified live.** During a real fight, the published script ended an independent LiveSplit test timer at **0 HP**, while Dracula's defeat flag was still unset. Live checks also confirmed that first-form Dracula at zero HP is ignored and that the beast's temporary 1-HP protection does not cause an early finish. The test only read game memory and did not change the game or the user's saved splits.

A complete ten-boss run has not yet been verified live, so check the route in practice before relying on it for a PB.
