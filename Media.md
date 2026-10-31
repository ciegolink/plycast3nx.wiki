# Media

## Media and indexing

- Browse folders with the breadcrumb or use search. Each clip shows thumbnail, waveform, duration, resolution and measured loudness.
- Thumbnails and waveforms are built in the background after each re-index (task *Creating preview*).
- New files are detected automatically: PlyCast checks the media folder every 15 s and indexes new clips as soon as the copy is complete. A short note above the list shows that indexing is coming up. The refresh button starts a re-index manually; the file-check button verifies that playlist files still exist.
- The list updates by itself when files change elsewhere – via SFTP, another user or a plugin.
- Drag clips into the playlist and use the [In/Out editor](#inout-editor) to set the playable part.
- The panel shows the free disk space on the media drive.
- Dropping a folder adds all its clips – hold `Ctrl` while dropping for random order.
- **Indexing never changes your files** unless you switch on modules under [Media Convert](#media-convert). Let indexing finish in the Tasks panel and review the result before air.

> **Index protection.** If the folder appears empty, or more than half of the indexed files vanish at once, an automatic re-index stops and keeps the existing index – a drive or share that is briefly unavailable never empties your playlists. When you start the re-index yourself, PlyCast asks whether the missing entries should be removed. If the media folder is missing completely, nothing is removed.

## Upload, move and delete

Available to administrators and users with the **Upload** permission.

- **Upload:** click **⬆** in the media bar, or drag files from the desktop into the media list. The upload window shows the target folder (editable – new folders are created), the limits and a progress bar per file. Several files at once are fine; the window can be closed while uploading.
- **Limits:** video files only, max. 2048 MB per file – larger files via [SFTP](Users-SFTP-API#sftp-upload). Change the limit with `"media": {"web_upload_max_mb": 4096}`. Existing files are never overwritten.
- **Move:** select clips, click **📁→** and choose or type the target folder. Playlists, templates, emergency lists, categories and comments follow automatically – nothing is converted again.
- **Delete:** double-click a clip and choose **Delete**. If the clip is still used in a playlist, template or emergency list, PlyCast lists where and asks again. The `.bak` original is removed too, and the deletion is written to the As-Run log.
- Uploads via web and SFTP are indexed immediately; files copied in by other means wait until they have not changed for 30 s, so half-copied files are never converted.

> Clips that are on air or scheduled within the next 15 minutes cannot be moved or deleted.

## Media info, categories and comments

- Double-click a clip to open **Media info**. With several clips selected (`Shift` or `Ctrl`/`⌘`), edits apply to all.
- **Preview:** `Space` plays/pauses, `←`/`→` moves one frame (with `Shift` about one second). Click the waveform to jump.
- **Details:** duration, video and audio format, loudness, peak, applied gain, **modules met** (which Media Convert modules the file already fulfils), size, modification date, path and original file (or *deleted* if removed automatically).
- **Categories:** tick the ones that apply. A mixed state means only some files have it – clicking applies it to all. Administrators create, rename and delete categories; all users can assign them.
- **Comment:** free note shown in the clip tooltip. With several files and differing comments, leave it empty to keep them unchanged.
- Save with the button or `Ctrl`+`Enter`. Categories and comments survive re-indexing and are separate from the playlist categories used for AutoMatch.
- **Delete** (bottom left) removes the selected files from the disk – see [Upload, move and delete](#upload-move-and-delete).

## Media Convert

Administrators find **Settings → Media Convert**. It is built from six modules that can be switched on and off individually.

**Every enabled module first checks the file.** Only what does not match is converted – what already matches stays untouched. Video and audio are handled separately: if only the loudness is off, only the audio is rewritten and the video is copied 1:1.

**All modules off (default, also after updating from an older version):** PlyCast only indexes – analysis, loudness for the waveforms, thumbnails – and never touches the original files.

| # | Module | What is checked | What happens if it doesn't match |
|---|---|---|---|
| 1 | **Match PlyCast settings** | Resolution, frame rate, interlacing and 48 kHz stereo against the CasparCG channel | Scaled (black bars, 16:9), frame rate and interlacing converted, audio resampled |
| 2 | **Audio level (normalisation)** | Loudness (LUFS, EBU R128) or peak (dBFS) against the target | Only the audio is rewritten with the gain; within ±0.5 dB nothing happens |
| 3 | **Uniform file format** | Container and codec: **MXF** (XDCAM HD422 / DNxHR, PCM) or **MP4** (H.264 + AAC, video and audio bitrate selectable) | Converted; a matching codec in another container is only rewrapped. MP4 is re-encoded only from 20 % above the set bitrate |
| 4 | **Broadcast-safe levels** | Measures Y 16–235 and Cb/Cr 16–240 (max. 1 % of the pixels of a frame outside) | Full range → TV range, then limited |
| 5 | **Colour space** | Matrix, primaries, transfer and range (HD: BT.709, SD: BT.601) | Converted to the broadcast standard |
| 6 | **Delete originals** | – | Deletes the `.bak` original after each successful conversion, including existing ones. Cannot be restored |

- **Originals:** a converted file replaces the original, which is kept as `.bak` – e.g. `Film.mp4` becomes `Film.mp4` (converted) plus `Film.mp4.bak`, or with module 3 `Film.mxf` plus `Film.mp4.bak`. CasparCG ignores `.bak` files.
- **Renamed files** (e.g. `.mp4` → `.mxf`) are updated in playlists, templates and emergency lists automatically.
- **Without module 3,** files keep their container. AVI, WMV, FLV, MPG and DV are written as MOV if they have to be converted.
- **Nothing is converted twice.** What a file fulfils is stored in the index and in the file itself – even after a lost `mediaindex.json`. Switching a module off never converts anything. Files converted by older versions are recognised.
- **On air:** clips that are on air or cued are converted later.
- **MP4 recommendation for HD:** 8–15 Mbit/s video, 192–320 kbit/s audio.
- `transcode.max_parallel` limits simultaneous conversions, `transcode.reserve_gb` sets the disk space that must stay free.

> **Conversion is CPU-intensive.** After saving, the media folder is re-indexed and checked for the enabled modules. Plan large conversions off air.

> **Broadcast-safe levels, how exact?** The measurement samples keyframes (max. two per second) – very short overshoots between keyframes can be missed. A file that is really within the range is never converted by mistake.

Settings are stored in `config.json` under `"convert"`. Preview proxies are configured under **Settings → PlyCast** – see [Cache tab](Administration#cache-tab).

## In/Out editor

Double-click a clip in the playlist (or an indexed clip in a template) to open preview and In/Out editor. Changes apply only to that entry – the media file itself is never trimmed. A waveform runs under the timeline.

**Preview proxy:** the editor always loads a small 540p preview proxy – it opens much faster than the original. The first time:

- **H.264 MP4 / MOV** plays the original immediately while the proxy is created in the background. The status line shows *Creating preview… 45 % (playing the original meanwhile)*; when it is ready, the player switches to the proxy at the same position.
- **MXF, ProRes, DNxHD and others** show the progress and start as soon as the proxy is ready.

Proxies have exactly the same frames as the original, so IN/OUT are frame-accurate. Unused proxies are deleted after the configured days.

1. Play the preview or drag along the timeline to find a frame.
2. Press **IN** (`I`) on the first frame and **OUT** (`O`) on the end point – the OUT frame itself is not played. Both timecodes can also be typed directly.
3. **▶ IN–OUT** previews only the range and shows its length. **Reset** clears both marks, **Apply** keeps them.
4. Optional: open **Scope** to measure the current frame (black/white levels, content outside 16–235).
5. Back in the playlist, check the IN/OUT badge, the effective duration and the updated start times.

| Key | Action |
|---|---|
| `Space` | Play / pause preview |
| `←` / `→` | One frame back / forward |
| `Shift` + `←` / `→` | About one second |
| `I` | Set IN at current frame |
| `O` | Set OUT at current frame (excluded from playback) |
| `Shift` + `I` | Jump to IN point |
| `Shift` + `O` | Jump to OUT point |

- The frame grid is the frame rate of the **channel**, frame-accurate also at 29.97 and 59.94 fps. On interlaced channels (e.g. 1080i50) cuts are made on full frames.

> A clip that has already played or is on air opens in preview-only mode – make timing changes before it reaches air.
