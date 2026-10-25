# Playlist functions & emergency list

## Functions

Drag a function from the right panel into the playlist and edit its settings. Double-clicking a function inserts it before the selection or at the end.

| Function | Behaviour |
|---|---|
| **Comment** | Operator note – no duration, no playback. |
| **Wait** | Duration in `HH:mm:ss`. The video layer is cleared during the wait. |
| **Pause** | Holds the last frame on air until **TAKE** or **NEXT**. The clip below is cued and starts immediately on release; the playlist shows “waiting for TAKE”. Start times after a Pause are estimates. Typical use: waiting for a live link. |
| **Fixstart** | Sets a server date and time for the following item. Earlier material may be cut, arriving early leaves a gap. A past time is ignored when Play is pressed. |
| **Goto** | Jumps to the item below a chosen Comment, creating a loop. The Comment must contain text and sit above the Goto; entries after the Goto can't be reached while the loop runs. To end the loop, stop playout or deliberately change the playlist. |
| **SCTE-104** (Pro) | Ad-insertion or segmentation cues – see below. |
| **HTTP API** | Calls a URL at the item's start time – see below. |

### Example: repeating playlist

1. Drag a Comment to the top of the block and name it, e.g. `Loop start`. It must not be empty – it's a jump marker and is not played.
2. Place one or more clips below it. At least one item between Comment and Goto must have a positive duration.
3. Drag a Goto below the last clip, double-click it and choose `Loop start` as target.
4. Check the order **Comment → clips → Goto**, start playout and watch the first jump back.

## SCTE-104 (Pro)

Sends ad-insertion or segmentation cues at a scheduled time. Choose the output in the function – new entries take over the output and address used last.

| Output | How it works |
|---|---|
| **DeckLink · VANC via CasparCG** | PlyCast sends the message over AMCP to the DeckLink consumer of the CasparCG channel; it goes into the VANC of the SDI output. |
| **IP · SCTE-104 over TCP** | PlyCast connects directly to an inserter or encoder – CasparCG is not involved. Host and port (default `5167`); under *Advanced* AS index and DPI PID index. Sequence: `init_request` → message → check `inject_response`. |

1. **DeckLink only – prepare CasparCG:** in the CasparCG form enable VANC for the DeckLink consumer, set pixel format to 10-bit YUV and set `scte104-line` (0 = off). Restart CasparCG.
2. **Insert start and end item:** Break Start before the segment, Break End after it. The duration is calculated automatically; the end takes the event ID of the start.
3. **Choose the signal:** `splice_request` (program ID, avail num, avails expected) or `time_signal` + segmentation descriptor (segmentation type, UPID type, UPID; under *Advanced* segment numbers and delivery restrictions).
4. **Check timing and output:** pre-roll (default 6000 ms), output delay CasparCG → SDI (default 120 ms, subtracted from the pre-roll), DeckLink device or inserter IP.

> **Pre-roll.** What arrives downstream is the set value minus output delay and send time. Encoders often reject cues with less than about 4 s pre-roll (result code `122`, “pre-roll too small”) – then no SCTE-35 is created. Keep 6000 ms; entries from older versions keep 4000 ms and should be changed.

- **Duration:** empty = automatic until the matching end · `00:00:00` = open.
- **Event ID:** `0` = automatic.
- **Verify:** sent messages appear in the As-Run log with the reply – `202` from CasparCG, `100` from an IP inserter. Check the encoder's SCTE-104 counters or splice event list and the SCTE-35 PID in the transport stream:

```
tsp -I srt --caller host:port -P tables --pid 500 -O drop
```

For a reusable ad break see [Templates & plugins](Templates-and-Plugins#ad-break-template).

## HTTP API

- Calls a URL with GET or POST at the item's start time (`http://` or `https://`).
- For POST enter a JSON body – sent as `application/json`.
- Called only while playout runs, at most 2 s late, timeout after 5 s.
- No duration, no effect on timing. The result (HTTP status or error) appears in the As-Run log.

> **Before a live transmission** review Fixstart, Goto, Pause and SCTE-104 entries – they change the expected playlist end, may interrupt content and can trigger external systems.

## Emergency list – never black, never frozen

Each channel has its own emergency list. It loops when the playlist ends or a clip cannot play (e.g. a missing file) and stops as soon as the next playlist item starts.

1. Click **Emergency List** in the playlist header.
2. Drag media from the left into the list – up to 500 clips. The list saves automatically and shows clip count and total duration.
3. **Back to playlist** returns, **Clear** removes all clips.

- On air, the interface shows which clip is playing. Start and end are logged as “Emergency list” and “Emergency list ended”.
- A Goto loop never reaches the playlist end – the emergency list is not triggered while the loop runs.

> **Keep it short and safe:** station idents, trailers or a neutral loop that always fits on air. Make sure the clips are indexed.
