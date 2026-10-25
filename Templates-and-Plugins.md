# Templates & plugins

## Templates

1. Select playlist entries and click **+** next to Templates to save them as a reusable block.
2. In the template editor drag media in from the left, functions or plugins from the right, reorder by dragging, double-click a function to edit, × to remove.
3. Save with a descriptive name. Groups are kept.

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
| `InitLoad()` | On insertion. Returns a list of filenames or `{"files": [...]}`. |
| `Cue()` | At the configured cue interval before the start. |
| `OnAir()` | At the start time. |

- Each hook runs in its own process with a 60 s timeout.
- Environment: `PLYCAST_ACTION`, `PLYCAST_PLUGIN`, `PLYCAST_ITEM_ID`, `PLYCAST_STARTTIME_MS`.
- Names may contain letters, digits, underscores and hyphens. Files starting with `_` are helper modules and don't appear in the list.

## Random clips from a folder

1. In the Plugin editor use **📁 Folders** and click your media folder – the full path is inserted as a quoted Python string at the cursor.
2. Paste it after `MEDIA_FOLDER =`.
3. The example lists files with `.mp4`, `.mov` and `.mxf` (adjust the filter) and returns one random file on insertion.
4. Run **Test → InitLoad** and confirm the returned file is indexed before using it on air.

PlyCast maps absolute paths inside the media directory back to their index entries – the folder must contain indexed clips.

> The editor's **Cue** and **OnAir** test buttons really execute those hooks. Use them only when side effects are safe.
