# Interface & channels

## Interface overview

| Area | Contents |
|---|---|
| **Left – Media browser** | Thumbnails and waveforms. |
| **Centre – Playlist** | The current playlist in transmission order. |
| **Right – Toolbox** | Templates, plugins, functions, categories, Logos and CGs. |

- **Top bar:** preview, transport controls, on-air and next item, estimated playlist end.
- **Below the playlist:** video server status and server clock.
- **Channel bar:** only appears with more than one channel.
- **Scope button** next to the preview; **Emergency List** button in the playlist header.
- **User menu** (top right): change password, language, sign out.
- An **update notice** appears next to the video server status when available.

> **Server time rules.** Scheduled starts and the timeline always follow the server clock, not the browser.

## Up to four channels

PlyCast Free plays one channel, [Pro](License) up to four. Playlist 1 plays on CasparCG channel 1, playlist 2 on channel 2, and so on. The number of channels follows the `<channel>` entries in `casparcg.config`; with one channel the channel bar stays hidden.

| Per channel | Shared |
|---|---|
| Playlist, playout state, transport controls, preview, emergency list and As-Run entries. | Media, templates, plugins, categories, Logos and CGs. |

- **Switching:** click a channel tab. Tabs show name and state (On air, Playing, Stopped). Open a channel directly with `?ch=2` in the address.
- **Names:** set per channel under **Settings → PlyCast** or in the CasparCG form. Empty means just “PlyCast”.
- **Video standard:** each channel uses the video mode of its CasparCG channel; media conversion follows that standard.

> **Several tabs, several channels.** Each browser tab can show a different channel – check the tab name before pressing Play, Stop or Take.
