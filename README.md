# Gopeed PikPak Shared Link Downloader

A Gopeed extension for PikPak shared links. Paste a link such as `https://mypikpak.com/s/<share_id>[/<parent_id>]` into Gopeed to list the files and download the selected items.

## How it works

- The extension lists files and sizes first; download URLs are resolved only when a selected file starts.
- Anonymous access can sometimes retrieve video playback URLs, which may be previews rather than the complete original file.
- With PikPak authentication configured, files can be transferred to your own drive and downloaded using their cloud-drive download URL.
- **Transfer videos to PikPak before downloading** is enabled by default in this modified build. When enabled and logged in, common video file types are transferred to your drive first instead of using the shared video URL.
- Other file types retain the existing behaviour: they are transferred to your drive when a direct download URL is unavailable.
- Previously transferred files are cached and reused, avoiding another transfer unless the saved cloud copy has been removed.

Cloud transfers use your PikPak storage and may count against account transfer limits. Keep `cleanup_after_download` set to Keep unless you specifically want the extension to move or permanently delete its own transferred copies after a successful download.

## Features

- Supports shared links on `mypikpak.com` and `mypikpak.net`.
- Optional PikPak login using username/password or a refresh token. Login state is cached and refreshed automatically.
- Optional share password.
- Recursive folder listing and pagination.
- Preserves filenames and folder structure.
- Select files before resolving their download URLs.
- Optional transcoded video URLs (may be lower quality).
- Optional transfer-first handling for video files.
- Retry and timeout handling for API requests.
- Optional cleanup of files transferred by this extension.

## Installation

### Install from a repository

In Gopeed's Extensions page, paste the repository URL:

`https://github.com/dddd-zdf/gopeed-extension-pikpak`

### Local development mode

1. In Gopeed's Extensions page, click the install button five times to enable developer mode.
2. Use the directory picker to select this extension's folder (the folder containing `manifest.json` and `index.js`).
3. Create a Gopeed task using a PikPak shared link.

## Settings

| Setting | Default | Description |
|---|---|---|
| API host | `api-drive.mypikpak.com` | PikPak Drive API host. |
| Captcha host | `user.mypikpak.com` | User host used for captcha initialisation. |
| Use transcoded video URL | Off | Prefer a transcoded playback URL. This may be lower quality; leave off for original downloads. |
| Transfer videos to PikPak before downloading | On | When logged in, transfer common video file types into your own drive first and download from there. |
| Share password | Blank | Enter the password if the shared link requires one. |
| PikPak username / password | Blank | Account credentials used to authenticate. |
| Refresh token | Blank | Use this if username/password login requires a CAPTCHA. |
| Cleanup after download | Keep | Optionally move or permanently delete only the copies transferred by this extension. |

**Security note:** Gopeed stores extension settings as plain text. Treat your PikPak password and refresh token as credentials.

## Getting a refresh token

1. Open a private browser window and sign in at <https://mypikpak.com/drive>.
2. Open the browser developer console and run:

   ```js
   JSON.parse(localStorage.getItem("credentials_YUMx5nI8ZU8Ap8pm")).refresh_token
   ```

3. Copy the returned string into the extension's Refresh token setting.
4. Close the private window without signing out; signing out may revoke the token.

The token rotates when refreshed. The extension stores the latest token internally. If it expires or is revoked, obtain a new one using the steps above.

## Network notes

PikPak may block requests from some data-centre IP ranges. If requests return `share_status: PROHIBITED`, try routing `mypikpak.com` and `mypikpak.net` through a residential or otherwise permitted connection. For Gopeed running in Docker, configure the proxy in Gopeed or pass the proxy environment variables into the container.

## Implementation notes

The extension uses PikPak's share APIs to list files, then resolves a download URL for each selected item. For transfer-first downloads it calls the share restore endpoint, waits for the transfer task, and retrieves the file from the user's own drive.

## Tests

Run the offline tests with:

```bash
node --test tests/resolve.test.cjs
```

## License

MIT.
