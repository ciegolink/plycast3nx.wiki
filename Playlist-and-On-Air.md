# Playlist & on air

## Build a playlist

1. Drag media into the playlist at the required position; reorder by dragging.
2. Click to select, use multi-selection for several items, then move or remove the selection.
3. Check start times, durations and filenames. The header offers **Go to ON AIR**, **Clean up** (*Remove played* · *Clear playlist*), **Emergency List** and the search field.
4. The top bar shows the on-air countdown, the next item and the playlist end with its date – Fixstarts included – plus the time to the next Fixstart. With an active Goto loop it shows *Loop*.

Dates show the month as a word, e.g. *Thu 5 Nov*. Set your own format under **Settings → PlyCast → Date format**, e.g. `ddd DD/MM/YYYY` (`ddd` Thu · `dddd` Thursday · `D`/`DD` day · `M`/`MM` month · `MMM`/`MMMM` month name · `YY`/`YYYY` year · `[text]` as is). It applies to this browser; empty = browser format.

> Playlist edits are saved on the server. If another tab changes the playlist, the interface may reload – recheck the order before going on air.

## Groups

Groups bundle playlist or template entries into a named, collapsible block that moves as one unit.

| Task | How |
|---|---|
| Create a group | Select entries, then **Group** or `Ctrl`+`G`. Non-adjacent entries are gathered below the first selected one. |
| Name the group | Type a name – a leading Comment's text is suggested. |
| Collapse / expand | Arrow or double-click on the header. |
| Rename | `F2` |
| Move the group | Drag its header. |
| Add / remove an entry | Drop it onto the group / drag it out. |
| Remove the group | **Ungroup** or `Ctrl`+`Shift`+`G` – entries are kept. |

- Groups only change the view – playout treats every entry as ungrouped, also in collapsed groups.
- The collapsed state is remembered per browser. Groups are saved with templates; **Settings → PlyCast → Insert templates as collapsed group** inserts each template as one collapsed group.

> Expand a collapsed group if it contains the on-air item, so you can use Take or edit nearby entries safely.

## Selection, shortcuts and drag-and-drop

Shortcuts work when the playlist has focus and you are not typing in a field or dialog.

| Action | How |
|---|---|
| Select | Click. `Shift`+click selects a range, `Ctrl`/`⌘`+click toggles single items. |
| Select all | `Ctrl`+`A` / `⌘`+`A` |
| Search | `Ctrl`+`K` – shows only matching items and selects them. `Enter`, then `Delete` removes them all. `Esc` shows everything again. |
| Delete | `Delete` or `Backspace` – also played items above ON AIR, e.g. a loop start. |
| Remove played | `Ctrl`+`Shift`+`F5` – deletes everything played; a loop start stays while a Goto points to it. |
| Copy | `Ctrl`+`C` / `⌘`+`C` |
| Paste | `Ctrl`+`V` / `⌘`+`V` – before the first selected item, or at the end. |
| Add media | Drag a file from the media browser; drag a folder to add all its media; hold `Ctrl` while dropping to shuffle. |
| Reorder | Drag items – a selection moves together. |
| Group | `Ctrl`+`G` group · `Ctrl`+`Shift`+`G` ungroup · `F2` rename |

> Played items and the locked on-air portion cannot be changed.

## Apply a Logo or CG

- **One clip:** drag a Logo or CG from the right panel onto the clip.
- **Several clips:** select them, then double-click the Logo or CG.
- **Selected group:** drag onto one of the selected clips. Dropping onto an unselected clip applies it to that clip only.
- **Remove:** click the badge on the playlist item.

See [Logos, CGs & categories](Graphics).

## On-air controls

| Button | Action |
|---|---|
| **Play** | Starts playlist playout. |
| **Stop** | Stops playout after confirmation. Check the on-air state before leaving the system. |
| **Next** | Advances to the next playlist entry. |
| **Take** | Starts the one selected item after its cue time. Also releases a Pause. |

**Preview and live stream:** the preview shows still images or a live stream with mute control and audio meter.

**External live stream (output monitoring):** under **Settings → PlyCast → External live stream** enter the HLS address (`.m3u8`) of the stream that actually goes out. The live preview then shows the real output – also when a router switches away from PlyCast – and PlyCast starts no stream of its own. Per channel. The stream server must allow browser access (CORS); with HTTPS for PlyCast the stream must use HTTPS too. RTMP, SRT and NDI can't be played directly. Administrators set the stream quality under **Settings → PlyCast**; a running stream restarts with the new quality. The stream only runs while someone is watching and playout is running. The video server indicator is independent of the browser preview.

| Quality | Resolution | Bitrate |
|---|---|---|
| Low | 240p | 0.45 Mbit/s |
| Medium | 360p | 0.7 Mbit/s |
| High | 540p | 1 Mbit/s |
| Maximum | 720p | 1.5 Mbit/s |

## Scope

Waveform and luma histogram of the current preview image. Open it with the scope button beside the preview, click to enlarge. It works in image mode only (live mode shows “Image mode only”). In the In/Out editor, **Scope** measures the current frame directly from the file. The readings show black and white levels and the share of the picture outside 16–235.

## Output monitoring

PlyCast checks the programme output of every channel. While a clip is on air it raises an alarm if the picture is **frozen or black for 10 s** or audio stays **below −60 dBFS for 10 s**. Only the picture centre is checked, so corner logos and lower thirds don't hide a freeze. Stop, Wait, Pause and the gap before a Fixstart are not checked. The browser does not need to be open.

Alarms appear in:

- As-Run log: “Freeze/black on air”, “No audio on air” and when each ends.
- [Alarms endpoint](Now-Playing-API#alarms-endpoint) of the Now playing API.
- Email, if enabled under **Settings → Alerts → Freeze / black / no audio on air**.

| `output_monitor` key | Default | Effect |
|---|---|---|
| `enabled` | `true` | Turns monitoring on. |
| `freeze_seconds` | `10` | Freeze alarm delay; `0` = no freeze alarm. |
| `silence_seconds` | `10` | Audio alarm delay; `0` = no audio alarm. |
| `silence_db` | `-60` | Silence threshold. |
| `crop_center` | `true` | Checks only the picture centre. |
| `port` | `8010` | Channel 2 uses 8011, and so on. |

> **Intentional stills.** Test cards, still images or silent clips longer than the limit also trigger alarms. Increase the seconds or set them to `0` if that is normal for your channel.
