# Changelog

The installed version is shown under **Settings → Info**. How to update: [Installation → Updates and version](Installation#updates-and-version). Downloads: [Releases](https://github.com/ciegolink/plycast3nx/releases).

## 3.0.13 RC – Latest

- **Release candidate** for the first stable version, after the beta phase. The setup is now simply `PlyCast3NX-<version>_Setup.exe`.
- **SFTP-only users:** a new role that sees just one folder in the media folder via SFTP and may upload, rename and delete there – no web interface. [More](Users-SFTP-API#sftp-only-users)
- **Stay signed in while working:** the session renews itself with every use; sign-in is only needed again after 30 days without use. [More](Users-SFTP-API#sessions)
- Fixed: on long-running systems Windows could fail to start programs (`tasklist.exe` error 0xc0000142). The CasparCG watchdog no longer starts a process every 10 seconds.
- Windows error dialogs no longer pile up on unattended playout PCs; errors are still logged in the Event Viewer.
- Smaller setup: the CasparCG browser cache is no longer included.

## 3.0.12

- **Gaps and overruns at every Fixstart:** each Fixstart shows *gap*, *overrun – will be cut*, *on time* or *in the past*. [More](Playlist-Functions#fixstart-gaps-overruns-and-repeating-days)
- **Playlist end with date** that follows your Fixstarts, plus the time to the next Fixstart in the top bar. [More](Playlist-and-On-Air#build-a-playlist)
- **Fixstart “Adopt the date on insert”:** keeps the time and takes the date of the day the playlist reaches it – when a template is inserted and on every pass of a Goto loop. [More](Playlist-Functions#fixstart-gaps-overruns-and-repeating-days)
- **Unambiguous dates** (*Thu 5 Nov*) and an own date format per browser. [More](Playlist-and-On-Air#build-a-playlist)
- **Clean up** menu: *Remove played* (Ctrl+Shift+F5) and *Clear playlist*. Played items can be deleted with Del, also a loop start. [More](Playlist-and-On-Air#selection-shortcuts-and-drag-and-drop)
- **Search in the playlist** (Ctrl+K): shows only matching items – Enter, then Del deletes them all. **Ctrl+A** selects all.
- **Clip data in CG and Logo URLs** with placeholders such as `{title}` or `{next_title}`. [More](Graphics#clip-data-in-the-url)
- **/cg/ without login** (optional) so CasparCG can load HTML graphics from `/_CG`. [More](Graphics#choose-a-graphic-source)
- **External live stream for output monitoring:** the live preview can show the stream that actually goes out. [More](Playlist-and-On-Air#on-air-controls)
- **Now playing API:** comment and categories per clip, `?upcoming=N` for the next clips. [More](Now-Playing-API)
- **Plugins:** keep the plugin row (`keep`), insert templates – also between clips –, **📋 Templates** picker in the editor, helper modules, `PLYCAST_CHANNEL`. [More](Templates-and-Plugins)
- Fixed: Pro license activation (“Invalid answer from the license server”); a plugin as last playlist item gets its `OnAir()`; `InitLoad()` returning `{"files": [...]}`, a single name or `None`.

## 3.0.11

> **Important when updating:** automatic conversion is now off until you switch on modules under **Settings → Media Convert**. Files already converted by earlier versions are recognised and not converted again.

- **No expiry date:** this beta no longer stops on 1 December 2026.
- **Media Convert:** new settings tab with six switchable modules – match playout settings, audio level, uniform format (MXF or **MP4** with selectable bitrates), broadcast-safe levels, colour space, delete originals. Every module checks the file first and only converts what doesn't match; video and audio are handled separately. [More](Media#media-convert)
- With all modules off, PlyCast only indexes and never changes your files.
- **30-day Pro trial** for every installation, then Free automatically. [More](License#30-day-pro-trial)
- **Privacy:** Free and the trial send nothing to CiegoLink; the update notice now uses GitHub releases. [More](License#privacy)
- **SCTE-104 with your own XML** (Medialooks format, `multiple_operation_message`) – event ID and pre-roll filled in automatically. [More](Playlist-Functions#own-xml)
- **In/Out editor:** always uses the small preview proxy; MP4/MOV play immediately while the proxy is created, with progress. Frame-accurate also at 29.97 and 59.94 fps. [More](Media#inout-editor)
- **Save & Close** in all settings tabs.
- Settings tab *Licenses* renamed to **Third-party licenses**.
- All eight interface languages complete.

## 3.0.10

- **Free and Pro editions:** Free runs one channel, Pro adds up to four channels, SCTE-104, MariaDB export and unlimited Logos, CGs and users. [Compare](License)
- **License** tab: activate, check, deactivate and move Pro. [More](License)
- **Upload, move and delete** media in the web interface, with an upload window for several files. [More](Media#upload-move-and-delete)
- **New files are indexed automatically** – a note shows that indexing is coming up; web and SFTP uploads are indexed immediately.
- The media list updates by itself after changes via SFTP or by other users.
- Manual re-index asks before removing many missing files.
- **SCTE-104 over IP:** cues sent over TCP to an inserter or encoder (host, port 5167, AS index, DPI PID index). [More](Playlist-Functions#scte-104-pro)
- **SCTE-104 via DeckLink:** the bundled CasparCG enables VANC on DeckLink cards that support VANC only with 10-bit YUV (e.g. DeckLink Mini Monitor).
- SCTE-104 pre-roll default changed to **6000 ms**.
- **SCTE-104 in templates:** save a complete ad break – duration and event ID are calculated on each insertion. [More](Templates-and-Plugins#ad-break-template)

## 3.0.9 – Media & robustness

- **Groups:** named, collapsible blocks of playlist and template entries. [More](Playlist-and-On-Air#groups)
- Media list with thumbnails and waveforms, created in the background after indexing.
- **Media info:** preview player, technical details, loudness, user-defined categories and comments – all searchable.
- Preview for every format (MXF, ProRes, DNxHD …) via preview proxy, with waveform.
- Cache tab for thumbnails, waveforms and proxies.
- **Output monitoring:** alarms for frozen or black picture and missing audio on air.
- Live stream quality selectable from 240p to 720p · up to **four channels**.
- **24/7:** automatic CasparCG restart on hang, index protection, SFTP on-air protection, adaptive memory limit.
- Smaller installer; “Start with Windows” no longer starts PlyCast twice.

## 3.0.4 – Channels & automation

- Two channels, each with its own playlist, name, preview, emergency list and As-Run log.
- **Emergency list:** per-channel fallback loop. [More](Playlist-Functions#emergency-list--never-black-never-frozen)
- New functions: Pause, SCTE-104 and HTTP API.
- Media conversion to MXF in the channel's video standard – loudness, broadcast-safe levels, colour space, optional deletion of originals.
- Scope: waveform and luma histogram · As-Run export to MariaDB with channel filter.
- CasparCG form editor with XML view, Restart tab.
- Now playing API and alarms endpoint · eight interface languages · update notice.
- Logo/CG URLs loaded unchanged; passwords in `config.json` stored encrypted.
