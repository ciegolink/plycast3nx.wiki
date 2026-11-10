# Logos, CGs & categories

Administrators create categories, Logos and CGs in the right panel. PlyCast Free allows one Logo and one CG; with [Pro](License) there is no limit.

- **AutoMatch:** categories can have a colour and filename rules, applied when media is added to a playlist. Separate terms with commas; exclusion terms suppress a match; `*` matches everything and works as wildcard inside a pattern.
- Playlist categories for AutoMatch are separate from media categories.

## Choose a graphic source

| Source | How |
|---|---|
| **File** | Upload alpha graphics (supported MOV, PNG or TGA) to `/_Overlays` via SFTP with an administrator account. They are stored in `overlays/` and appear in the picker without re-index. Make sure CasparCG can play the codec and alpha format. |
| **URL / HTML** | An external `http(s)://` page, or an HTML file uploaded to `/_CG` – e.g. `http://localhost:8000/cg/lower-third.html` when CasparCG and PlyCast share a host. If CasparCG runs elsewhere, use an address that machine can reach. |

> **`/cg/` needs the setting “Allow /cg/ without login”** under **Settings → API** (administrators, off by default) – otherwise CasparCG gets PlyCast's login page. Anyone who can reach the server can then read these files, so never put passwords in them.

### Clip data in the URL

Nothing is added to a URL by itself – a Logo spanning several clips doesn't reload. To pass clip data to an HTML page, write placeholders into the URL. PlyCast fills them in for each clip, URL-encoded:

| Placeholder | Value |
|---|---|
| `{title}` | Comment from the media info, otherwise the file name |
| `{comment}` | Comment from the media info |
| `{categories}` | Media categories, comma-separated |
| `{filename}` | Path relative to the media folder |
| `{start}` / `{end}` | Clip start / end, epoch ms |
| `{next_title}`, `{next_comment}`, `{next_categories}`, `{next_filename}` | The same for the next clip |
| `{next_start}` | Start of the next event, epoch ms – e.g. for a countdown |

Example: `http://localhost:8000/cg/lower-third.html?show={categories}&title={title}&next={next_title}` – the page reads the values with `new URLSearchParams(location.search)`. A Logo with placeholders reloads whenever its values change. For more data use the [Now playing API](Now-Playing-API).

## Set CG timing

- **Logo:** stays visible on the clips it is assigned to.
- **CG:** timing is relative to each assigned clip – **In after** (time after clip start), **Duration** (how long it stays), optional **In at remaining time** (second appearance at this countdown value; leave empty for a single appearance).
- Times as `HH:mm:ss`. Check the result in the timeline preview – a CG is always cleared at clip end.

To apply Logos and CGs to clips see [Playlist & on air](Playlist-and-On-Air#apply-a-logo-or-cg).

> Review source, layer, assignment and timing in a test playlist before transmission.
