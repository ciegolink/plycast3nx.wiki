# Playlist & on air

## Build a playlist

1. Drag media into the playlist at the required position; reorder by dragging.
2. Click to select, use multi-selection for several items, then move or remove the selection.
3. Check start times, durations and filenames. The header offers **Go to ON AIR** and **Clean Playlist** (removes items already played).
4. The top bar shows the on-air countdown, the next item and the estimated playlist end.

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
| Delete | `Delete` or `Backspace` |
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

**Preview and live stream:** the preview shows still images or a live stream with mute control and audio meter. Administrators set the stream quality under **Settings → PlyCast**; a running stream restarts with the new quality. The stream only runs while someone is watching and playout is running. The video server indicator is independent of the browser preview.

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
