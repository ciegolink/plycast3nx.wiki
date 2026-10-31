# License: Free & Pro

Every installation starts with a **30-day Pro trial**, then continues as **Free** – fully usable for one channel, no activation. **Pro** unlocks up to four channels, SCTE-104, As-Run export to MariaDB/MySQL and unlimited Logos, CGs and users.

| | Free | Pro |
|---|---|---|
| Licensing | Free forever | Yearly subscription per installation |
| Activation | None, no time limit | Online activation |
| Trial | All Pro functions for the first 30 days | – |
| Channels | 1 | Up to 4 |
| SCTE-104 via DeckLink and IP | – | ✓ |
| As-Run export to MariaDB / MySQL | – | ✓ |
| Logos / CGs | 1 / 1 | Unlimited |
| Users | 2 | Unlimited |
| Updates | Included | Included |

**Included in both:** playlists, templates and emergency list · plugins and APIs · Media Convert (all modules) · web upload and SFTP · output monitoring and email alerts.

**Upgrade to Pro** directly in PlyCast under **Settings → License**.

## 30-day Pro trial

- Starts automatically with the **first start** of PlyCast – no key, no sign-up, no internet needed.
- All Pro functions are available: up to four channels, SCTE-104, MariaDB export, unlimited Logos, CGs and users.
- **Settings → License** shows *PlyCast Pro Trial – n days left* and the end date; the footer shows *Pro Trial*. From seven days before the end a notice appears.
- Afterwards PlyCast continues as **Free** automatically – see [When Pro ends](#when-pro-ends). A running broadcast is never interrupted.
- Activating a key during the trial switches to the paid license right away.
- Installations updated from an older version also get the 30 days, counted from the first start of 3.0.11.
- The trial is stored on the computer and cannot be restarted by reinstalling.

## Privacy

**Free and the trial send nothing to CiegoLink.** The license server (`api.ciegolink.com`) is only contacted once a Pro key has been activated. The update notice asks GitHub for the latest release – without any installation or computer ID – and can be switched off with `"updates": {"check": false}`.

## Activate Pro

1. After the purchase you receive the license key by e-mail (`PLY3-…`). It is also printed on every invoice.
2. As administrator open **Settings → License**, enter the key and click **Activate**. PlyCast needs an internet connection (HTTPS to `api.ciegolink.com`).
3. The key is now bound to this computer. Channels 2–4 become available after the CasparCG configuration has them.

- **Daily check:** PlyCast confirms the license once a day in the background. Without internet, Pro keeps working for 14 days after the last successful check.
- **Renewal:** the yearly subscription renews automatically – PlyCast picks up the new date by itself.
- **Support ID:** shown under Settings → License – identifies this installation (`FREE-…`, `TRIAL-…` or `PRO-…`).

## Move to another computer

- **Planned:** click **Deactivate** on the old computer, then activate the key on the new one.
- **Old computer broken:** simply activate the key on the new computer and confirm the transfer. The old computer falls back to Free at its next check.
- Up to three transfers per 30 days.
- **Lost the key?** It is in your purchase e-mail and on every invoice.

## When Pro ends

If the trial or the subscription ends, or the license cannot be checked for 14 days, PlyCast falls back to Free. **A running broadcast is never interrupted:**

- Channels 2–4 keep running until the next restart.
- SCTE-104 cues are no longer sent and the MariaDB export stops.
- Only the first Logo and the first CG are played; further ones stay saved and work again with Pro.
- Only the first two users can sign in (administrators first); the others are kept and become active again with Pro.

## Broadcast Hub (SaaS)

Channels operated on the CiegoLink Broadcast Hub run with Pro automatically. The license is managed by CiegoLink, bound to the Hub server and never expires. [Try the live demo](https://ciegolink.com/demo) – enter your e-mail, receive a login code, sample data ready in a minute.
