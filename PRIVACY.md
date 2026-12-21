# Privacy Policy

NonChess stores your profiles, logins, cookies, and Game Review data **on your device only**. No Chess.com or Lichess credentials, games, or analytics are collected by NonChess.

## Data Stored Locally
- **Profile settings & engine preferences:** Stored inside app-private Android storage.
- **Session cookies & saved credentials:** Isolated per profile using WebView `dataDirectorySuffix` and encrypted at rest using Android Keystore **AES-256-GCM** (`SessionCookieVault.kt`).
- **Account transfer bundles (`.ncacc`):** Encrypted with **PBKDF2 (600,000 iterations) + AES-256-GCM** using a password you choose. Bundles only leave your device when you explicitly export or share them.

## External Network Requests
NonChess only connects directly from your device to the services you use:
- **Chess.com / Lichess:** Loaded directly inside isolated WebViews when you browse or play, and queried via their public APIs when you open Game Review.
- **Temp Mail providers (optional):** Only contacted when you manually open the Sign-Up Helper / Temp Mail inbox.
- **GitHub Releases (optional):** Checked when looking for app updates.
- **NonChess License API (optional):** Used only for plan/quota validation (`Free`, `Test`, `Pro`) using a salted device key hash and APK certificate signature. Game Review stays offline from NonChess servers.

## Permissions
- **Foreground Service (`dataSync`) & Wake Lock:** Used only while an active session keep-alive notification is running so Android does not suspend your open game.
- **Notifications:** Used for live match status, game-over summaries, and stop controls.
- **No tracking SDKs or third-party ad networks.** Built-in subresource blocking drops common tracker hosts.
