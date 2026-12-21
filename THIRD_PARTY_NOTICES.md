# Third-Party Notices

Original NonChess code and branding are proprietary ([LICENSE](LICENSE)). The following third-party open-source components remain governed by their own upstream licenses:

## Bundled Engine & Assets

### Stockfish / stockfish.js (Stockfish 18 Lite Single-Threaded WASM)
- **Files:** `app/src/main/assets/stockfish/stockfish-18-lite-single.js`, `stockfish-18-lite-single.wasm`
- **Upstream:** <https://github.com/nmrugg/stockfish.js> and <https://github.com/official-stockfish/Stockfish>
- **License:** GNU General Public License v3.0 (GPL-3.0)
- **Note:** Corresponding source code for Stockfish and stockfish.js is available from the upstream repositories above. Note that distributing a combined binary that embeds a GPL-3.0 engine carries GPL-3.0 compliance obligations; to keep the host app strictly separate, Stockfish can alternatively be downloaded on first run instead of bundled.

### cburnett Chess Pieces
- **Files:** `app/src/main/res/drawable-nodpi/piece_*.webp`
- **Author:** Colin M. L. Burnett
- **Upstream:** <https://commons.wikimedia.org/wiki/Category:SVG_chess_pieces>
- **License:** Dual-licensed under GPL v2+ / CC BY-SA 3.0.

## Runtime Libraries

All AndroidX, Jetpack Compose, Material 3, and Kotlin runtime libraries declared in `gradle/libs.versions.toml` are licensed under the **Apache License 2.0**:

- `androidx.core:core-ktx`, `androidx.core:core-splashscreen`
- `androidx.lifecycle:lifecycle-runtime-ktx`, `androidx.lifecycle:lifecycle-runtime-compose`
- `androidx.activity:activity-compose`
- `androidx.compose.*` (BOM `2025.02.00`: UI, Graphics, Material 3, Material Icons Extended)
- `androidx.navigation:navigation-compose`
- `androidx.webkit:webkit`
- `org.jetbrains.kotlinx:kotlinx-serialization-json`

## Platform Notice

Chess.com and Lichess are trademarks of their respective owners. NonChess is an independent project and is not affiliated with, endorsed by, or sponsored by Chess.com or Lichess.
