# Users, SFTP & API access

## Accounts and roles

Administrators manage accounts under **Settings → Users**: username, initial password (min. six characters), role, then **Add**. New accounts must change the initial password at first sign-in. PlyCast Free allows two users; with [Pro](License) there is no limit.

| Role | Permissions |
|---|---|
| **User** | Works with media, playlists, playout and templates. Can assign existing categories, Logos and CGs. No system settings, users or graphic definitions. |
| **Administrator** | Everything a User can, plus Settings, account management, creating and editing categories/Logos/CGs, Plugin editor and server controls. |

### Passwords

- **Reset another user:** **Password** in the user's row, enter a temporary password and share it securely. Current sessions become invalid; the user must change it at next sign-in.
- **Change your own:** user menu → **Change password**. Previous sessions are invalidated.
- **“Password pending”** means the user still has to set a personal password.

## SFTP upload

- Tick **Upload** in a User's row – same credentials. It allows uploading via SFTP and uploading, moving and deleting in the [web interface](Media#upload-move-and-delete). Via SFTP users can upload and manage folders but not delete files. Administrators always have access and are the only ones to see `/_Overlays` and `/_CG`.
- **Auto re-index:** about 10 s after the last video upload finishes – several uploads trigger one re-index, and uploaded files are indexed right away. `/_Overlays` and `/_CG` need none.
- **Brute-force protection:** after 5 failed logins the IP is blocked for 10 minutes.
- **On-air protection:** a file on air, cued or scheduled within 15 minutes cannot be overwritten, renamed or deleted – the client shows “file is on air or cued, try again later”.
- SFTP login is unavailable while a password change is pending.

### Connect with FileZilla

| Field | Value |
|---|---|
| Protocol | SFTP – SSH File Transfer Protocol (not FTP or FTPS) |
| Host | IP or hostname of the PlyCast computer (`sftp://[server IP]` also works) |
| Port | SFTP port from **Settings → Info → Ports** (e.g. 8001) |
| Logon type | Normal |
| User / Password | Your PlyCast credentials |

Accept the host key only after verifying the machine. If login fails, check the SFTP permission, a pending password change and whether the port is reachable.

## API permission

- Tick **API** in an account's row to allow `/api/nowplaying` and `/api/alarms` with HTTP Basic Auth – applies to all roles, including administrators. Unticking removes access immediately.
- Blocked while a password change is pending; after a reset, clients must use the new password.

> **Tip:** use a separate API-only account for websites, displays and HTML CGs – the password is stored in those pages. See [Now playing API](Now-Playing-API).
