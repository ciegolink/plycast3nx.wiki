# Administration

## Settings

Tabs: **PlyCast · Media Convert · As-Run MariaDB · CasparCG Server · Alerts · Users · API · Cache · Restart · License · Info · Third-party licenses**

Every tab with **Save** also has **Save & Close** – it only closes the window when saving succeeded; on an error the tab stays open with the message.

- **PlyCast:** channel names, CasparCG connection, video layer, preview interval, live stream quality, [external live stream](Playlist-and-On-Air#on-air-controls), media folder, preview proxy retention and date format.
- **API:** endpoints, access and the option **Allow /cg/ without login** for HTML graphics – see [Graphics](Graphics#choose-a-graphic-source).
- **Media Convert** (administrators): six switchable modules that check every file and only convert what doesn't match – see [Media Convert](Media#media-convert).
- **Alerts (email):** video server disconnection, playlist end, rejected playback commands, missing files and frozen, black or silent output. After a crash the launcher emails the last console lines. Set SMTP and recipients, save, send a test email.
- **Info:** version, installation-specific web and SFTP ports, API links.
- **Third-party licenses:** open-source components included in PlyCast (CasparCG, FFmpeg …). Not to be confused with **License**, which shows your PlyCast edition.
- CasparCG connection changes apply within about a second; server configuration or video mode changes may need a restart – plan them off air.

Users: see [Users, SFTP & API](Users-SFTP-API). License: see [License](License).

## As-Run log and tasks

Open the As-Run log from the top controls and pick a date. It updates live; each row records time, channel, event, item, duration, user and details.

- **Filters:** event type (played, cued, plugin, operator, system, errors), free-text search, channel (incl. “System”), quick filters for errors/warnings and fallback/emergency events.
- **CSV export** from the log view. Administrators can clear the log – daily CSV files are kept.
- The **Tasks** panel (left) lists background work like indexing – wait for it before checking media availability.

### Export to MariaDB (Pro)

1. Under **Settings → As-Run MariaDB** enter host, port, user, password and database name.
2. Click **Connect & create database** – creates the database and table `plycast_asrun` (needs CREATE privileges).
3. Enable **Export completed clips to MariaDB** and save. Existing CSV entries are transferred.

The local CSV files remain the master copy. Export runs in the background about every 15 s and resumes after database errors without duplicates.

## CasparCG form editor

Edits `casparcg.config` as form or XML: add or remove channels and consumers, set video modes and names, DeckLink options such as VANC and `scte104-line`. Empty fields use the CasparCG default; `<paths>` can only be edited in XML view. Saving writes a `.bak` backup – use **Restart CasparCG** to apply (output is interrupted for a few seconds).

| Key | Default | Effect |
|---|---|---|
| `casparcg.watchdog_interval` | 10 s | Checks whether CasparCG is running; `0` = off. |
| `casparcg.hang_restart_s` | 60 s | Restarts CasparCG if it runs but doesn't answer; `0` = off. |

After each start CasparCG gets two minutes to load. If it keeps hanging, the wait doubles up to 30 minutes. Every restart is logged in the As-Run log.

## Cache tab

| Cache | Contents and effect of clearing |
|---|---|
| Thumbnails & waveforms | Images and waveforms for media list and In/Out editor. Rebuilt in the background; unused entries removed after 180 days. |
| Preview proxies | 540p proxies for In/Out editor and Media info. Recreated when a clip is opened; proxies being created are kept. Unused proxies removed after the configured days (1–365, default 14). |
| Clear all | Clears both. |

Media files are never touched. Files open at that moment are skipped and reported. The cache lives in the installation's `cache` folder.

## Restart tab

| Button | Effect |
|---|---|
| Restart server | Restarts only the PlyCast web server. |
| Restart CasparCG | Restarts CasparCG – output is briefly interrupted. |
| Restart computer | Restarts the OS and all services after confirmation. |

> SMTP and MariaDB passwords in `config.json` are stored encrypted. On Windows the key is bound to the computer – after moving to a new machine, re-enter these passwords.

## Language

English, Deutsch, Français, Italiano, Español, Português, Українська, Русский. Choose in the user menu (stored in the browser); default is the browser language, otherwise English. Server messages, tasks and alerts follow the same language – alert emails use the `language` key in `config.json`.

## Updates

See [Installation → Updates and version](Installation#updates-and-version).
