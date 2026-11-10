# Templates & plugins

## Templates

1. Select playlist entries and click **+** next to Templates to save them as a reusable block.
2. In the template editor drag media in from the left, functions or plugins from the right, reorder by dragging, double-click a function to edit, × to remove.
3. Save with a descriptive name. Groups are kept.

> **Fixstart in a template:** a Fixstart keeps its saved date. Tick **Adopt the date on insert** in the Fixstart (marked ↻) to use only its time – the date is then set when the template is inserted. See [Fixstart](Playlist-Functions#fixstart-gaps-overruns-and-repeating-days).

### Ad break template

1. Add an SCTE-104 Break Start with empty duration (automatic), the spots and a Break End.
2. Save as template.
3. On each insertion PlyCast calculates the duration from start to end and generates a new event ID.

> Leave the event ID at `0` in the template – a fixed ID would give every break the same ID.

> Plugins are not executed in the template editor – they run when inserted into the playlist. Test custom automation off air.

## Plugins: insert a station ident

Plugins are Python scripts in the `plugins` folder – create `StationIdent.py` there or use **Plugin editor → + New** as administrator. Replace the example path with a real, indexed path relative to the media collection.

```python
# StationIdent.py
def InitLoad():
    # inserted below the plugin entry
    return ["Idents/StationIdent.mxf"]

def Cue():
    import os; print("cue", os.environ.get("PLYCAST_ITEM_ID"))

def OnAir():
    import os; print("on air", os.environ.get("PLYCAST_STARTTIME_MS"))
```

1. In the editor run **Test → InitLoad** to check the return value without inserting anything.
2. Drag StationIdent into a test playlist – the returned clip should appear below it. If not, correct the path or re-index.
3. Run a controlled test to observe `Cue()` and `OnAir()`.

| Hook | Runs |
|---|---|
| `InitLoad()` | On insertion – dragged in, inserted as a function or with a template. Returns what is inserted, see below. |
| `Cue()` | At the cue interval before the start (`playout.cue_time` in `config.json`, default 3 s). |
| `OnAir()` | At the start time – also for a plugin entry at the very end of the playlist. |

A plugin entry has no duration: it starts together with the item below it. `Cue()` and `OnAir()` run only while playout is running, once per entry and start time.

### What InitLoad returns

| Return value | Result |
|---|---|
| `["a.mxf", "b.mxf"]` or `{"files": [...]}` | Clips are inserted below, the plugin entry is removed. |
| `"a.mxf"` | The same with one clip. |
| `{"files": [...], "keep": True}` | Clips are inserted and the plugin entry **stays** – its `Cue()` and `OnAir()` run when the first inserted item starts. |
| `{"template": "Name"}` or `{"template": ["A", "B"]}` | Templates are inserted below the plugin entry, before any files. |
| `{"template": "Name"}` **inside** `"files"` | The template is inserted at exactly that position between the clips. |
| `None` or `[]` | Nothing is inserted, the entry stays. |

Filenames can be index paths relative to the media collection, absolute paths inside the media folder, or absolute paths outside it (analysed and added as external files). Missing files are listed in a warning; the rest is still inserted. Templates in templates may contain plugins again – up to 3 levels deep.

> When you save a template, include the plugin entry but not the items it loaded – otherwise they appear twice.

### Environment and runtime

| Variable | Content |
|---|---|
| `PLYCAST_ACTION` | `load`, `cue` or `onair` |
| `PLYCAST_PLUGIN` | Plugin name |
| `PLYCAST_ITEM_ID` | ID of the plugin entry (`editor-test` from the editor's test buttons) |
| `PLYCAST_STARTTIME_MS` | Scheduled start, epoch ms (empty for `load`) |
| `PLYCAST_CHANNEL` | Channel number |

- Each hook runs in its own process with a 60 s timeout. Nothing stays in memory between calls; the working directory is the `plugins` folder.
- Names may contain letters, digits, underscores and hyphens. Files starting with `_` are helper modules: they don't appear in the list, and plugins can import them (`import _helpers`). Changes apply at the next call.
- Plugins run on the Python bundled with PlyCast – use the standard library.
- **Test** runs the saved file – press `Ctrl`+`S` first.
- For the current and next clips use the [Now playing API](Now-Playing-API), not PlyCast's internal files.

> **Background processes.** PlyCast waits until the plugin's output is closed. Start a background process with its own output, e.g. `subprocess.Popen([...], stdin=subprocess.DEVNULL, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, creationflags=subprocess.CREATE_NO_WINDOW)`.

## Insert a template from a plugin

In the Plugin editor click **📋 Templates** and pick a template:

- cursor **inside a function** (indented line): `return {"template": "Name"}` is inserted,
- cursor **outside** a function: a complete `def InitLoad():` with that return is inserted.

Example – 10 random music clips, then the ad break template (with its SCTE-104 entries), and again:

```python
import os, random

MEDIA_FOLDER = r"D:\MEDIA\MUSIC"
AD_TEMPLATE = "Ad break"
MAX_CLIPS = 10


def InitLoad():
    music = [os.path.join(MEDIA_FOLDER, f) for f in os.listdir(MEDIA_FOLDER) if f.lower().endswith(".mxf")]
    random.shuffle(music)
    items = []
    for i in range(0, len(music), MAX_CLIPS):
        block = music[i:i + MAX_CLIPS]
        items.extend(block)
        if len(block) == MAX_CLIPS:
            items.append({"template": AD_TEMPLATE})
    return {"files": items}
```

Each inserted ad break template gets its own SCTE-104 duration and event ID, just like dragging it in by hand.

> **Common mistake:** `TypeError: unhashable type: 'slice'` – the `return {"template": ...}` landed in a helper function, which now returns a dictionary instead of a list. Move it to the end of `InitLoad()`.

## Random clips from a folder

1. In the Plugin editor use **📁 Folders** and click your media folder – the full path is inserted as a quoted Python string at the cursor.
2. Paste it after `MEDIA_FOLDER =`.
3. The example lists files with `.mp4`, `.mov` and `.mxf` (adjust the filter) and returns one random file on insertion.
4. Run **Test → InitLoad** and confirm the returned file is indexed before using it on air.

PlyCast maps absolute paths inside the media directory back to their index entries – the folder must contain indexed clips.

> The editor's **Cue** and **OnAir** test buttons really execute those hooks. Use them only when side effects are safe.
