# Logos, CGs & categories

Administrators create categories, Logos and CGs in the right panel. PlyCast Free allows one Logo and one CG; with [Pro](License) there is no limit.

- **AutoMatch:** categories can have a colour and filename rules, applied when media is added to a playlist. Separate terms with commas; exclusion terms suppress a match; `*` matches everything and works as wildcard inside a pattern.
- Playlist categories for AutoMatch are separate from media categories.

## Choose a graphic source

| Source | How |
|---|---|
| **File** | Upload alpha graphics (supported MOV, PNG or TGA) to `/_Overlays` via SFTP with an administrator account. They are stored in `overlays/` and appear in the picker without re-index. Make sure CasparCG can play the codec and alpha format. |
| **URL / HTML** | An external `http(s)://` page, or an HTML file uploaded to `/_CG` – e.g. `http://localhost:8000/cg/lower-third.html` when CasparCG and PlyCast share a host. If CasparCG runs elsewhere, use an address that machine can reach. |

> **URLs are loaded exactly as entered** – no query is added. Clip-specific data (title, countdown) should be fetched by the HTML page from the [Now playing API](Now-Playing-API). Because the URL doesn't change, a Logo spanning several clips doesn't reload.

## Set CG timing

- **Logo:** stays visible on the clips it is assigned to.
- **CG:** timing is relative to each assigned clip – **In after** (time after clip start), **Duration** (how long it stays), optional **In at remaining time** (second appearance at this countdown value; leave empty for a single appearance).
- Times as `HH:mm:ss`. Check the result in the timeline preview – a CG is always cleared at clip end.

To apply Logos and CGs to clips see [Playlist & on air](Playlist-and-On-Air#apply-a-logo-or-cg).

> Review source, layer, assignment and timing in a test playlist before transmission.
