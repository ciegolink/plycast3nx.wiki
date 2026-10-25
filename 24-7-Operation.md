# 24/7 operation

## Checklist

1. **Automatic sign-in** for the Windows user – otherwise PlyCast won't start after a restart until someone signs in.
2. **Windows Update:** no automatic restarts during transmission – schedule a maintenance window.
3. **Virus scanner:** exclude the PlyCast and media folders from real-time scanning.
4. **Power settings:** never sleep, never turn off disks.
5. **Alerts:** enable and test email alerts – without an open browser they're your main notice of problems.
6. **External monitoring** (optional): poll the [alarms endpoint](Now-Playing-API#alarms-endpoint), or set `"monitoring": {"heartbeat_url": "https://…", "heartbeat_interval": 60}` – PlyCast pings the URL every 60 s while CasparCG is connected.
7. **Testing:** run a new version for a day or two on the playout computer before using it on air.

## Settings in config.json

| Key | Default | Effect |
|---|---|---|
| `launcher.memory_limit_mb` | `"auto"` | Memory limit for PlyCast and FFmpeg: installed memory minus 6 GB, min. 4 GB. `0` = no limit. CasparCG not included. |
| `casparcg.watchdog_interval` | `10` | Seconds between CasparCG checks; `0` = off. |
| `casparcg.hang_restart_s` | `60` | Restart CasparCG if unresponsive this long; `0` = off. |
| `media.watch_interval` | `15` | Seconds between checks for new files in the media folder; `0` = off (e.g. very large network shares). |
| `media.web_upload_max_mb` | `2048` | Maximum file size for the web upload. |
| `media.allow_mass_remove` | `false` | Lets an automatic re-index remove more than half the index at once. Not needed for manual re-index – PlyCast asks. |
| `output_monitor` | see [Output monitoring](Playlist-and-On-Air#output-monitoring) | Freeze and silence detection. |
