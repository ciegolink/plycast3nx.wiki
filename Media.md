# Media

## Media and indexing

- Browse folders with the breadcrumb or use search. Each clip shows thumbnail, waveform, duration, resolution and measured loudness.
- Thumbnails and waveforms are built in the background after each re-index (task *Creating preview*).
- New files are detected automatically: PlyCast checks the media folder every 15 s and indexes new clips as soon as the copy is complete. A short note above the list shows that indexing is coming up. The refresh button starts a re-index manually; the file-check button verifies that playlist files still exist.
- The list updates by itself when files change elsewhere – via SFTP, another user or a plugin.
- Drag clips into the playlist and use the [In/Out editor](#inout-editor) to set the playable part.
- The panel shows the free disk space on the media drive.
- Dropping a folder adds all its clips – hold `Ctrl` while dropping for random order.
- New or changed files are converted to MXF during indexing. Let indexing finish in the Tasks panel and review the result before air.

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
- **Details:** duration, video and audio format, loudness, peak, applied gain, normalisation, size, modification date, path and original file (or *deleted* if removed automatically).
- **Categories:** tick the ones that apply. A mixed state means only some files have it – clicking applies it to all. Administrators create, rename and delete categories; all users can assign them.
- **Comment:** free note shown in the clip tooltip. With several files and differing comments, leave it empty to keep them unchanged.
- Save with the button or `Ctrl`+`Enter`. Categories and comments survive re-indexing and are separate from the playlist categories used for AutoMatch.
- **Delete** (bottom left) removes the selected files from the disk – see [Upload, move and delete](#upload-move-and-delete).

## Media conversion (MXF)

During indexing, media is converted to MXF in the channel's video standard. Video that already matches is copied 1:1, everything else is converted. The original is kept as `.bak` – e.g. `Film.mp4` becomes `Film.mxf` plus `Film.mp4.bak`. CasparCG ignores `.bak` files; older `…mp4original` backups are renamed automatically.

| Setting (Settings → PlyCast) | Effect |
|---|---|
| Audio normalisation | Off, peak (max. peak in dBFS) or LUFS (target, e.g. −23 LUFS). Applies at the next indexing. |
| Broadcast-safe levels | Limits video to Y 16–235 and Cb/Cr 16–240 (full range → TV range). |
| Colour space | HD → BT.709, SD → BT.601. |
| Delete originals automatically | Deletes `.bak` files after each successful conversion, including existing ones. Cannot be restored. |
| Preview proxies | Browser proxies are deleted after an unused period (1–365 days, default 14). See [Cache tab](Administration#cache-tab). |

- Changing loudness, levels, colour space or video standard reconverts all media at the next re-index.
- `transcode.max_parallel` limits simultaneous conversions; `transcode.reserve_gb` sets the disk space that must stay free.

> **Conversion is CPU-intensive.** Plan large re-conversions off air. Clips open in a running emergency list are not reconverted.

## In/Out editor

Double-click a clip in the playlist (or an indexed clip in a template) to open preview and In/Out editor. Changes apply only to that entry – the media file itself is never trimmed. H.264 MP4 and MOV play directly in the browser; MXF, ProRes, DNxHD and others use a 540p preview proxy, created at low priority on first open. A waveform runs under the timeline.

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

> A clip that has already played or is on air opens in preview-only mode – make timing changes before it reaches air.
