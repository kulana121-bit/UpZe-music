# Privacy Policy — UpZe

**Effective Date:** November 24, 2026  
**Developer:** Ravi Jangra (`kulana121-bit`)

UpZe is a free, open-source music player for Android licensed under GPL-3.0.

## 1. Data Stored Locally
Your playlists, liked songs, playback history, EQ settings, and preferences are stored locally on your device. UpZe does not operate any central user-tracking servers or sell any personal data.

## 2. Google Drive Backup (`drive.appdata`)
If you choose to connect your Google account in **Settings → Backup & restore**:
- UpZe requests access **only** to the hidden, app-specific `https://www.googleapis.com/auth/drive.appdata` folder.
- UpZe **cannot** view, read, modify, or delete any other files or folders in your Google Drive.
- Your backup file (`upze-backup.json`) is uploaded directly from your device to your own Google Drive `appDataFolder` over HTTPS and is used solely to back up and restore your UpZe library and settings.
- Optional account sign-ins (YouTube Music / Spotify) are only included if you explicitly enable **"Include sign-ins"** and protect them with a password you choose (encrypted locally before upload).
- You can disconnect your Google account and stop scheduled backups at any time from **Settings → Backup & restore → Disconnect Google Drive**.

## 3. Third-Party Services
When streaming audio, lyrics, or using Listen Together, UpZe communicates directly with the services you choose to enable (such as YouTube Music, JioSaavn, LRCLIB, or the ntfy.sh relay for Listen Together).

## 4. Contact
For questions or privacy requests, open an issue on [GitHub](https://github.com/kulana121-bit/UpZe-music) or contact `@jus7_rv`.
