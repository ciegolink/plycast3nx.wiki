# Playlist functions & emergency list

## Functions

Drag a function from the right panel into the playlist and edit its settings. Double-clicking a function inserts it before the selection or at the end.

| Function | Behaviour |
|---|---|
| **Comment** | Operator note – no duration, no playback. |
| **Wait** | Duration in `HH:mm:ss`. The video layer is cleared during the wait. |
| **Pause** | Holds the last frame on air until **TAKE** or **NEXT**. The clip below is cued and starts immediately on release; the playlist shows “waiting for TAKE”. Start times after a Pause are estimates. Typical use: waiting for a live link. |
| **Fixstart** | Sets a server date and time for the following item. Earlier material may be cut, arriving early leaves a gap. A past time is ignored when Play is pressed. See [below](#fixstart-gaps-overruns-and-repeating-days). |
| **Goto** | Jumps to the item below a chosen Comment, creating a loop. The Comment must contain text and sit above the Goto; entries after the Goto can't be reached while the loop runs. To end the loop, stop playout or deliberately change the playlist. |
| **SCTE-104** (Pro) | Ad-insertion or segmentation cues – see below. |
| **HTTP API** | Calls a URL at the item's start time – see below. |

### Example: repeating playlist

1. Drag a Comment to the top of the block and name it, e.g. `Loop start`. It must not be empty – it's a jump marker and is not played.
2. Place one or more clips below it. At least one item between Comment and Goto must have a positive duration.
3. Drag a Goto below the last clip, double-click it and choose `Loop start` as target.
4. Check the order **Comment → clips → Goto**, start playout and watch the first jump back.

**End a loop:** select its start Comment and press `Delete` – also when it has already played. PlyCast asks first; the playlist then continues after the Goto. *Remove played* never deletes a loop start while a Goto still points to it.

## Fixstart: gaps, overruns and repeating days

Each Fixstart row shows what happens before it:

| Shown | Meaning |
|---|---|
| *Gap of 00:12:30 before* (blue) | The material before ends early – this much more fits. |
| *Overrun 00:04:10 – will be cut* (red) | The material before is too long and is cut at the Fixstart. |
| *On time* (green) | The material ends exactly at the Fixstart. |
| *In the past – ignored* (grey) | The time has passed; the Fixstart has no effect. |

`≈` marks an estimate – after a Pause the real times are only known after TAKE.

**Adopt the date on insert** (checkbox in the Fixstart, marked ↻): the Fixstart keeps its time and takes the date of the day the playlist reaches it – when a template is inserted and on every pass of a Goto loop. Up to 1 h late still counts as the same day. Without the tick the Fixstart keeps its date.

Typical use: save a whole day – sign-on, programmes, breaks, off-air – as one template with ↻ Fixstarts and drop it in on any day, or loop a daily schedule.

## SCTE-104 (Pro)

Sends ad-insertion or segmentation cues at a scheduled time. Choose the output in the function – new entries take over the output and address used last.

| Output | How it works |
|---|---|
| **DeckLink · VANC via CasparCG** | PlyCast sends the message over AMCP to the DeckLink consumer of the CasparCG channel; it goes into the VANC of the SDI output. |
| **IP · SCTE-104 over TCP** | PlyCast connects directly to an inserter or encoder – CasparCG is not involved. Host and port (default `5167`); under *Advanced* AS index and DPI PID index. Sequence: `init_request` → message → check `inject_response`. |

1. **DeckLink only – prepare CasparCG:** in the CasparCG form enable VANC for the DeckLink consumer, set pixel format to 10-bit YUV and set `scte104-line` (0 = off). Restart CasparCG.
2. **Insert start and end item:** Break Start before the segment, Break End after it. The duration is calculated automatically; the end takes the event ID of the start.
3. **Choose the signal:** `splice_request` (program ID, avail num, avails expected), `time_signal` + segmentation descriptor (segmentation type, UPID type, UPID; under *Advanced* segment numbers and delivery restrictions) or [your own XML](#own-xml).
4. **Check timing and output:** pre-roll (default 6000 ms), output delay CasparCG → SDI (default 120 ms, subtracted from the pre-roll), DeckLink device or inserter IP.

> **Pre-roll.** What arrives downstream is the set value minus output delay and send time. Encoders often reject cues with less than about 4 s pre-roll (result code `122`, “pre-roll too small”) – then no SCTE-35 is created. Keep 6000 ms; entries from older versions keep 4000 ms and should be changed.

- **Duration:** empty = automatic until the matching end · `00:00:00` = open.
- **Event ID:** `0` = automatic.
- **Verify:** sent messages appear in the As-Run log with the reply – `202` from CasparCG, `100` from an IP inserter. Check the encoder's SCTE-104 counters or splice event list and the SCTE-35 PID in the transport stream:

```
tsp -I srt --caller host:port -P tables --pid 500 -O drop
```

### Own XML

Some inserters, encoders or partners supply the exact SCTE-104 message they need. Choose the signal **Custom XML (SCTE104 multiple_operation_message)** and paste it – in the format of the [Medialooks SDK](https://support.medialooks.com/hc/en-us/articles/7220545354898-SCTE-104-List-of-available-Multiple-Operation-Message-and-XML). **Insert example** fills in a working template (time_signal + segmentation, Break Start).

PlyCast translates the XML into the binary SCTE-104 message and sends it like the other signals – via DeckLink (VANC) or IP. Output, pre-roll, output delay and event ID work as usual.

```xml
<SCTE104 line=12>
    <multiple_operation_message>
        <message_number>auto</message_number>
        <ops>
            <op>
                <opID>260</opID>
                <data>
                    <time_signal_request_data>
                        <pre-roll_time>auto</pre-roll_time>
                    </time_signal_request_data>
                </data>
            </op>
            <op>
                <opID>267</opID>
                <data>
                    <insert_segmentation_descriptor_request_data>
                        <segmentation_event_id>auto</segmentation_event_id>
                        <duration>120</duration>
                        <segmentation_upid_type>9</segmentation_upid_type>
                        <segmentation_upid>SIGNAL:ABC123</segmentation_upid>
                        <segmentation_type_id>34</segmentation_type_id>
                    </insert_segmentation_descriptor_request_data>
                </data>
            </op>
        </ops>
    </multiple_operation_message>
</SCTE104>
```

- **`auto`** (or leaving the field out) for `message_number`, `splice_event_id` / `segmentation_event_id` and `pre_roll_time`: PlyCast fills in the event ID and the remaining pre-roll at send time. All other values are sent exactly as in the XML.
- **Supported operations:** `splice_request` (257), `splice_null` (258), `time_signal` (260), `insert_descriptor` (264), `DTMF` (265), `avail` (266), `segmentation` (267, incl. sub-segment fields), `proprietary_command` (268), `insert_tier` (271), `insert_time_descriptor` (272), `inject_section_data` (256). Any other opID: put its data as hex directly into `<data>`.
- **Checked when saving:** a faulty XML is rejected with a clear message, e.g. *SCTE-104 XML invalid: <segmentation_type_id> missing* – never only on air.
- Only `multiple_operation_message` can be pasted. `single_operation_message` (init, alive …) belongs to the TCP handshake, which PlyCast does itself.
- `line=12` is read but not used – the VANC line is set on the DeckLink consumer (`scte104-line`).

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
