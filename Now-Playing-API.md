# Now playing API

## Endpoints

| Request | Returns |
|---|---|
| `GET /api/nowplaying` | All channels. |
| `GET /api/nowplaying?ch=2` | One channel. Unknown channel → 404. |
| `GET /api/nowplaying?upcoming=10` | The next 10 clips in `upcoming` (default 3, max 20; `0` leaves it out). Combines with `ch`. |
| `GET /api/alarms` | Active alarms and recent problems. `?limit=` sets the count (default 50, max 500). |

Example: `http://[server IP]:8000/api/nowplaying` – web port from **Settings → Info → Ports**. CORS `*` is allowed.

## Response

- Top level: `server_time` (ISO 8601 with offset), `server_time_ms` (epoch ms), `channels`.
- Each channel: `channel`, `name`, `playing`, `current`, `next`, `upcoming`. With `playing: false`, `current` and `next` are `null` and `upcoming` is empty.
- `current` / `next` / `upcoming[]`: `type` (`clip` or function such as `wait`, `pause`), `title`, `filename` (relative to media folder; `null` for functions), `item_id`, `start`, `end`, `start_ms`, `end_ms`, `duration` (after IN/OUT), `position`, `remaining` – in seconds – plus `comment` and `categories` (`id`, `name`, `color`) from the [media info](Media).
- `next` and `upcoming` contain real clips only – Wait, Comment and Goto are skipped, loops are followed. `next` is the first entry of `upcoming`.

### Example: show it on a web page

```javascript
const auth = 'Basic ' + btoa('display:password');
async function load() {
  const r = await fetch('http://SERVER:8000/api/nowplaying?ch=1', { headers: { Authorization: auth } });
  const c = (await r.json()).channels[0];
  now.textContent  = c.playing ? (c.current.comment || c.current.title) : 'Off air';
  next.textContent = c.next ? (c.next.comment || c.next.title) : '';
}
load(); setInterval(load, 5000); // countdown: end_ms − server_time_ms
```

For countdowns, calculate from `end_ms` and `server_time_ms` instead of polling every second.

## Alarms endpoint

`ok` is `false` as soon as an active alarm has level `error`. `active` lists current problems per channel, `recent` the error and warning events of today and yesterday from the As-Run log. Works independently of email alerts.

Alarm types:

- CasparCG not reachable
- Emergency list on air
- Rejected PLAY (5 min)
- Freeze / black / no audio
- Playout not running
- Playlist ended / ending soon
- Missing files

## Access with username and password

HTTP Basic Auth with an account that has the API right (see [Users, SFTP & API](Users-SFTP-API#api-permission)). Missing or wrong credentials, a missing API right or a pending password change return `401` (after a one-second delay).

```
curl -u display:password http://[server IP]:8000/api/alarms
```

> **Security.** A password in a public page is visible to everyone – use a dedicated API-only account and keep the endpoint on a trusted network. To expose it externally use a reverse proxy or VPN only, never the whole web interface. The old `public_api.token` key is no longer used.
