# Changelog

The installed version is shown under **Settings → Info**. How to update: [Installation → Updates and version](Installation#updates-and-version). Downloads: [Releases](https://github.com/ciegolink/plycast3nx/releases).

## 3.0.10 – Latest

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
