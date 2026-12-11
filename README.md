# Castlevania: Belmont's Curse — LiveSplit

Choose from **18 boss encounters** and **two endings** in LiveSplit. The autosplitter starts on first movement after creating a new save and removes visible loading screens from Game Time. Each selected event advances the current segment in gameplay order. You can name the segments anything you like.

The original ten boss events are enabled by default. The other eight encounters and both endings are optional.

## Included files

| File | Purpose |
| --- | --- |
| [BelmontsCurse-Bosses.asl](BelmontsCurse-Bosses.asl) | Boss and ending checks, auto-start, and loading removal. |
| [BelmontsCurse-Bosses-MovementStart.lsl](BelmontsCurse-Bosses-MovementStart.lsl) | Layout with the Scriptable Auto Splitter component. Choose the script during setup. |
| [BelmontsCurse-Bosses-Talos-First.lss](BelmontsCurse-Bosses-Talos-First.lss) | Ten-boss labels with Talos before Carmilla and embedded portraits. |
| [BelmontsCurse-Bosses-Carmilla-First.lss](BelmontsCurse-Bosses-Carmilla-First.lss) | Ten-boss labels with Carmilla before Talos and embedded portraits. |
| [BelmontsCurse-Bosses-All.lss](BelmontsCurse-Bosses-All.lss) | All 18 boss encounters with embedded portraits and blank times. |
| [Portrait PNGs](assets/portraits) | Individual 128 × 128 icons for custom splits, including both endings. |

## Setup

1. Select **Code → Download ZIP** on GitHub and extract it into a permanent folder. Keep the script, layout, and route files together.
2. In LiveSplit, right-click **Open Splits → From File** and choose a supplied `.lss`. Keep your own file if it contains PBs or other times you want to preserve.
3. Right-click **Open Layout → From File** and choose `BelmontsCurse-Bosses-MovementStart.lsl`.
4. Open **Edit Layout**, double-click **Scriptable Auto Splitter**, and browse to `BelmontsCurse-Bosses.asl`. The supplied layout starts with a blank script path. When updating, reselect the new script. Leave **Starting** and **Splitting** enabled.
5. Select your events under **Boss defeats** and **Endings**, then save the layout. For `BelmontsCurse-Bosses-All.lss`, enable all 18 boss checkboxes. Loading the splits file alone leaves the settings unchanged.
6. Reset the timer **before creating a new save**. The first accepted directional input on that save starts timing. Reset manually between attempts and create another new save.

The normal Start/Split hotkey remains available. Auto-start and loading removal work independently of the selected events.

## Choose your events

### Boss defeats

The two ten-row files use The Fallen, Joan (first encounter), Medusa, Death 1, Isaac 1, Talos, Carmilla, Death 2, Isaac 2, and Dracula's final beast. The following eight checkboxes are off by default.

| Portrait | Additional encounter | When it splits |
| --- | --- | --- |
| <img src="assets/portraits/brauner.png" width="40" alt=""> | Brauner | Breaking his statue starts the scripted encounter. |
| <img src="assets/portraits/saint-louis.png" width="40" alt=""> | Saint Louis | The scales trial is complete. |
| <img src="assets/portraits/mammon.png" width="40" alt=""> | Mammon | The game records Mammon's defeat. |
| <img src="assets/portraits/succubus.png" width="40" alt=""> | Succubus | The game records the Succubus's defeat. |
| <img src="assets/portraits/arthur.png" width="40" alt=""> | Arthur | The game records Arthur's defeat. |
| <img src="assets/portraits/joan.png" width="40" alt=""> | Joan 2 (rematch) | The game records the rematch victory. |
| <img src="assets/portraits/doppelganger.png" width="40" alt=""> | Doppelganger | The game records the Doppelganger's defeat. |
| <img src="assets/portraits/dracula-first-form.png" width="40" alt=""> | Dracula (first form) | The game records the first form's defeat. The final beast has a separate HP check. |

For a shorter route you can select just Medusa, Carmilla, and final Dracula and create three matching segments. Arrange labels in the order you expect to play. The script does not enforce a specific order or row count.

### Endings

**True Absolution ending** and **Bad ending** each split when the game first records that ending. Unlocking the true ending route, getting the normal ending, or reaching zero boss HP alone cannot trigger these checks. You can turn off **Boss defeats** and time just an ending.

- To finish **on an ending**, enable that ending and make it your last segment. Deselect any boss events you do not want to time, including final Dracula if you are replacing that split.
- To time **both the final beast and True Absolution**, leave the final beast enabled, select True Absolution, and append one segment after Dracula. That gives the All Bosses file 19 rows.

## Add portraits to your own splits

All three templates have embedded portraits. In **All Bosses**, Joan, Death, and Isaac reuse their portraits for rematches. Dracula has separate [first form](assets/portraits/dracula-first-form.png) and [final beast](assets/portraits/dracula-final-beast.png) icons.

To keep your existing times, open **Edit Splits**, select the icon cell beside a segment, and choose a PNG from [assets/portraits](assets/portraits). Save the splits file to embed the image. Selecting an event in the layout leaves your segment names and icons unchanged.

| Portrait | Ending | File |
| --- | --- | --- |
| <img src="assets/portraits/true-absolution.png" width="40" alt="Cleansed Rose"> | True Absolution | [true-absolution.png](assets/portraits/true-absolution.png) |
| <img src="assets/portraits/bad-ending.png" width="40" alt="Rose with the spreading curse"> | Bad ending | [bad-ending.png](assets/portraits/bad-ending.png) |

## Edit labels or keep existing times

Reset the timer, then open **Edit Splits**. Rename, add, remove, or reorder rows to match the selected events in your expected gameplay order, then save. Any labels work, including duplicates. The names, category, and old route metadata do not choose which boss splits.

You can keep your existing `.lss` with its PBs, comparisons, best segments, history, and portraits. Tags from an older version, such as `[talos]`, are now ordinary visible text; remove them from the **Name** column if you want plain labels. You do not need to replace your splits file. Use **Save Splits As** first to keep an untouched copy.

Event selections are saved with the layout when using the supplied Scriptable Auto Splitter component. Save that layout after changing selections.

## What happens during a run

- **Selected events advance the current row in gameplay order.** Each event can split at most once per attempt. Joan, Death, Isaac, and Dracula each have two separate checks.
- **No historical catch-up.** Disabled progression checks are still observed and consumed. Enabling the final beast starts a fresh HP observation; an initial zero does not split. Multiple selected events observed in the same poll produce one split, with no queued splits afterward.
- **Manual split, skip, and undo remain available.** They do not rearm consumed checks. A selected event can split whichever row is current. To time manually, disable **Splitting** or both event groups while keeping the component enabled for auto-start and loading removal.
- **Historical events are ignored.** Attaching, starting, and loading an existing save establish a baseline without replaying completed events. Keep the timer running when you want an event to split.
- **Auto-start needs a newly created save.** Holding a direction through the opening starts timing when the game accepts movement. Keyboard and controller work; jump or attack alone does not start it. Loading an existing save or attaching during an already-created new-save intro does not arm a late start. Resetting on the same save does not rearm it.
- **Reset remains manual.** Create another new save after resetting for the next attempt.

When final Dracula is selected, the HP detector operates regardless of the current row's name or position. It must observe the final beast form alive, then see it reach 0 HP in the same encounter. First-form zero HP, the beast's temporary 1-HP grab protection, and an initial sample already at zero cannot trigger the final beast split. LiveSplit ends the run when its last segment is completed.

## Game Time and compatibility

The script and bundled layout use **Game Time**; LiveSplit also records Real Time. Visible room-to-room loading icons pause Game Time. Menu and save loads pause it only while the full-screen red-and-gold **Loading** artwork is visible. The bat curtains before and after the artwork, normal menus, background room prefetch, and missing-player intervals do not pause it by themselves. Boundaries are observed at 30 samples per second.

Supports **Steam 1.1.5 (build 27097039)**, **1.1.4 (build 26485918)**, and **1.1.3 (build 25975867)** with **LiveSplit 1.8.25 on 64-bit Windows**. The script reads game memory without modifying it or the save files. It uses the SHA-256 hash of `GameAssembly.dll` to select offsets. A changed binary requires a script update.

## Validation

The progression IDs were checked against the Steam 1.1.5 assets, including the game's achievement criteria for both endings. LiveSplit 1.8.25 loaded all three splits files and compiled the script. Simulated runs in its ASL engine covered both ten-boss orders, the 18-boss route, and each ending with boss checks disabled.

Earlier live checks verified the final beast's 0 HP finish, loading removal, and protection against historical splits after reloading. The new encounters and endings still need live gameplay verification. See the [development notes](docs/DEVELOPMENT.md) for details and test instructions.
