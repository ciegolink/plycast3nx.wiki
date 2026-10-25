# Troubleshooting

| Symptom | Check |
|---|---|
| White, unstyled page with lots of text and images | Clear cookies and site data for the PlyCast address, reload (hard refresh) and confirm the address. |
| Port already in use | Stop the conflicting process or choose a free port in `config.json`, restart. Check AMCP separately from web, SFTP, live preview and output monitoring. |
| No media listed | Check the media directory, re-index, review Tasks. |
| Re-index fails after first installation | Create a `bin` folder inside `webdoc` if missing, restart PlyCast, re-index. |
| File unavailable | Run the playlist file check; confirm the file is in the media folder at the indexed path. |
| Server disconnected | Video server indicator, CasparCG host/port in Settings, As-Run log. |
| Unexpected timing | Compare server clock, clip IN/OUT and Wait, Fixstart and Goto entries. |
| No browser live preview | Try still-image mode and check playout state separately – a missing preview doesn't prove output is stopped. |
| Emergency list on air | Playlist ended or a clip failed. Check the As-Run log, fix file or playlist; playback continues with the next item. |
| No SCTE-104 downstream | DeckLink: VANC, 10-bit YUV, `scte104-line` and device in CasparCG form and function, restart CasparCG. Log should show VANC support at startup and `202 APPLY OK` per cue. Encoder: enable SCTE-104 extraction on the SDI input and include an SCTE-35 PID. |
| Encoder receives SCTE-104 but no SCTE-35 (error 122) | Pre-roll too small – set 6000 ms or more. |
| SCTE-104 over IP fails | Host, port (default 5167), firewall. As-Run shows the reply, e.g. `connection refused` or `ERROR init_response`. |
| HTTP API call failed | URL, method and JSON body – As-Run shows status or error. |
| “Update incomplete” | Run the new setup again and restart PlyCast. |
| SMTP/MariaDB password empty | `config.json` was copied from another computer – re-enter the passwords in Settings. |
| Command rejected | As-Run error filter, media path, server connection. Admins can enable command-error alerts. |
| Re-index stops: “Media folder appears empty” / “Only … files found” | Folder unreachable or incomplete; the index was kept. Check drive or share. Removed many files on purpose? Start the re-index yourself and confirm – see [index protection](Media#media-and-indexing). |
| A new file is not indexed | The log shows `not indexed` – the file is damaged or not a supported video. Replace it; it is picked up again as soon as it changes. |
| License: “License server not reachable” | Allow HTTPS to `api.ciegolink.com` in the firewall or proxy. Pro keeps running for 14 days without a check. |
| License: “This key is active on another computer” | Confirm the transfer, or deactivate it on the old computer first – see [Move to another computer](License#move-to-another-computer). |
| License: “Too many transfers in 30 days” | The limit is three transfers per 30 days – see [Move to another computer](License#move-to-another-computer). |
| SFTP: “file is on air or cued” | On air or scheduled within 15 min. Upload under a new name or wait until played. |
| No thumbnails in media list | Created after re-index – check Tasks. Still missing: clear **Thumbnails & waveforms** in Settings → Cache. |
| In/Out editor: “Preview could not be created” | File couldn't be read for the proxy. Check it exists and plays in CasparCG, clear proxies in Settings → Cache, reopen. |
| Freeze or silence alarm on a correct clip | Clip contains a still or silence longer than the limit – adjust `output_monitor`. |
| PlyCast doesn't start after Windows restart | Set up automatic sign-in for the Windows user. |
| API returns 401 | Username and password, **API** checkbox under Settings → Users, pending password change. |
