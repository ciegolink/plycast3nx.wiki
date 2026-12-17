# Installation & first run

## Download

**[⬇ Download the latest release](https://github.com/ciegolink/plycast3nx/releases/latest)**

Tested on Windows 11 with current updates and current Blackmagic DeckLink drivers. CasparCG needs suitable hardware, including a compatible GPU – check the [CasparCG system requirements](https://github.com/CasparCG/server#system-requirements) before installing.

## Install and configure: the correct order

The supplied configuration works without manual setup. CasparCG can be configured later under **Settings → CasparCG**; save `casparcg.config` and restart CasparCG to apply. Read the CasparCG Server Wiki before changing SDI, screen or other outputs.

Use this order for custom ports, multiple instances or a different CasparCG installation:

1. **Install PlyCast and CasparCG.** Locate `config.json` and `casparcg.config` (normally `assets/casparcg/casparcg.config`; alternative path via `casparcg.config_path`).
2. **Configure CasparCG first:** channel, video mode, output consumers, media path and AMCP listener. Make sure the AMCP TCP port is free and the media path points to the collection PlyCast indexes. Restart CasparCG after edits made while it runs.
3. **Configure PlyCast in `config.json`:** set `casparcg.host` and `casparcg.port`; choose free ports for `server.port`, `sftp.port` and `live.port`; set `media.directory` and `casparcg.layer`. Playlist 1 maps to CasparCG channel 1.
4. **Check for port collisions.** Several instances on one host each need their own web, SFTP and live ports.
5. **Start PlyCast.** The launcher can start a local CasparCG when `casparcg.autostart` is `true`. Verify the video server indicator and **Settings → Info → Ports**.

## Ports

| Service | Example | Direction and purpose |
|---|---|---|
| Web interface | `TCP 8000` | Incoming browser and API traffic (`server.port`). |
| SFTP upload | `TCP 8001` | Incoming file upload, if SFTP is enabled. |
| Live preview input | `TCP 8003` | Stream from CasparCG to PlyCast; channel 2 uses 8004, etc. Local only. |
| Output monitoring | `TCP 8010` | Small picture and sound feed from CasparCG to PlyCast; channel 2 uses 8011, etc. Local only. |
| CasparCG AMCP | `TCP 5250` | Outgoing control connection from PlyCast to CasparCG. |

Values from the supplied `config.json`, not reserved defaults. For remote access, open the web port and SFTP (if used) in the firewall – live preview and output monitoring stay local. The actual addresses are shown under **Settings → Info**.

## Tray icon and startup

On Windows the launcher shows a tray icon – double-click it to open the web interface.

| Tray item | Action |
|---|---|
| Open web interface | Opens `http://localhost:<server.port>`. Default action. |
| Restart | Confirms, then restarts the PlyCast server. Check playout first. |
| Quit | Confirms, stops the server and any locally managed CasparCG. Interrupts playout control. |

- On first start, PlyCast adds itself to Windows startup; **Start with Windows…** opens that list.
- The launcher restarts the server after a crash, but pauses after repeated crashes.
- A second launch simply opens the existing interface.
- Without tray support the launcher runs in a console window – stop it with `Ctrl`+`C`.
- Closing a browser tab is **not** the same as **Quit**.

## First run

1. Start PlyCast locally and double-click the tray icon to open the interface.
2. Allow access in the Windows Firewall prompt on the trusted network (usually *Private*). If other computers cannot connect, check the firewall rules for the ports under **Settings → Info → Ports**.
3. On a fresh install, sign in as `admin` / `admin` and set a new password (at least six characters) immediately. Existing accounts keep their passwords.
4. As administrator, open **Settings**: confirm media folder, CasparCG host, port, channel and video layer. Check the video server status.
   Optional: under **Settings → Media Convert** switch on the modules you want (playout format, loudness, MP4/MXF …). By default PlyCast only indexes and never changes your files – see [Media Convert](Media#media-convert).
5. Put media into the media folder, select **Re-index media** in the left panel, then browse or search.
6. Drag clips into the playlist in transmission order.
7. Check the next item and the playlist end estimate, then press **Play**.

> **Indexing fails on a new installation?** Create a folder named `bin` inside the installation's `webdoc` folder, restart PlyCast and re-index.

## Updates and version

1. PlyCast checks the [GitHub releases](https://github.com/ciegolink/plycast3nx/releases) for a newer version about every 12 hours – a notice appears next to the video server status. Click it to open the release page. Only the latest release is requested, no installation data is sent; switch it off with `"updates": {"check": false}`.
2. **Quit PlyCast via the tray icon.** This also stops CasparCG – the broadcast is interrupted.
3. Run the setup, then start PlyCast. Settings, playlists, users, media and your license are not affected.

> **Plan updates off air.** The setup also updates CasparCG, so both must be stopped. Install updates outside air time or in a maintenance window.

> **Betas 3.0.10 and earlier stopped on 1 December 2026** (Swiss time). Install the current setup over them – settings, playlists and media are kept. Since 3.0.13 PlyCast is no longer a beta.

> **Updating from 3.0.10 or earlier:** automatic conversion is now off until you switch on modules under **Settings → Media Convert**. Files already converted are recognised and not converted again.

Installed version: **Settings → Info**. “Update incomplete” means program and web interface versions don't match – run the setup again and restart PlyCast.
