# Launcher configuration reference

Audit baseline: `main` `6e58e2d1`, 2026-12-03.
These are source-discovered entry points, not new execution receipts.
Read the linked README/source before running a tool; dependencies, approvals,
output paths and destructive verbs differ. Generated output belongs outside
the checkout. A shell twin may explain a Windows-only limitation.

This table indexes 73 active `if not defined … set` defaults from
`launchers/_shared/config.bat`. It omits commented examples and refers readers to source for account and signing settings. Unset means off or supplied by another layer,
depending on the key. Percent expressions resolve when the launcher runs.
Use [Configuration](Configuration) for precedence and meanings.

Required/local-only settings such as `UO_CLIENT_DATA`, optional engine/upstream
overrides and credentials are documented next to their comments in
[config.bat](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat). Shell counterparts live in
[config.sh](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.sh). Never paste your local values
into an issue or this table.

| Key | Committed default expression | Source |
|---|---|---|
| `GODOT_VERSION` | `4.7.2-stable` | [config.bat line 28](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L28) |
| `GODOT_FLAVOR` | `mono_win64` | [config.bat line 29](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L29) |
| `GUO_WEATHER_PROOF` | Unset | [config.bat line 32](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L32) |
| `GUO_WEATHER_PROOF_DIR` | See source configuration | [config.bat line 33](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L33) |
| `GUO_LABS_PAGING` | Unset | [config.bat line 36](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L36) |
| `GUO_LABS_PAGING_RESIDENT` | Unset | [config.bat line 37](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L37) |
| `UO_CLIENT_VERSION` | `7.0.107.76` | [config.bat line 62](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L62) |
| `UO_BUILD_DIR` | `%UO_ROOT%\build` | [config.bat line 70](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L70) |
| `UO_CACHE_DIR` | `%LOCALAPPDATA%\GUO\cache` | [config.bat line 75](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L75) |
| `GUO_EDITOR_MCP_PORT` | Unset | [config.bat line 89](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L89) |
| `GUO_EDITOR_MCP_PYTHON` | Unset | [config.bat line 90](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L90) |
| `UO_AGENT_QUEUE` | `%APPDATA%\GUO\agent_queue.db` | [config.bat line 95](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L95) |
| `UO_WORLD_PROJECT` | `%UO_BUILD_DIR%\world\default` | [config.bat line 108](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L108) |
| `UO_MAPGEN_DATA` | `%LOCALAPPDATA%\GUO\mapgen` | [config.bat line 114](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L114) |
| `UO_EDITOR_LIVE_HOST` | `127.0.0.1` | [config.bat line 119](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L119) |
| `UO_EDITOR_LIVE_PORT` | `2595` | [config.bat line 120](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L120) |
| `UO_EDITOR_NAME` | `%USERNAME%` | [config.bat line 121](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L121) |
| `UO_SHARD_HOST` | `127.0.0.1` | [config.bat line 124](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L124) |
| `UO_SHARD_PORT` | `2593` | [config.bat line 125](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L125) |
| `UO_SHARD_NAME` | `GUO Dev` | [config.bat line 131](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L131) |
| `UO_SHARD_REPO` | `https://github.com/modernuo/ModernUO.git` | [config.bat line 132](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L132) |
| `UO_SHARD_REF` | `4d9e2b6af2aaa9ff75472d1a12dbb47f38904457` | [config.bat line 134](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L134) |
| `UO_SHARD_SRC` | `%UO_ROOT%\tools\modernuo\src` | [config.bat line 135](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L135) |
| `UO_SHARD_DIST` | `%UO_SHARD_SRC%\Distribution` | [config.bat line 136](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L136) |
| `UO_SHARD_DFI` | `1` | [config.bat line 140](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L140) |
| `UO_PLAYERBOTS_DIR` | `%UO_BUILD_DIR%\playerbots` | [config.bat line 143](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L143) |
| `UO_PLAYERBOTS_PORT` | `2640` | [config.bat line 144](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L144) |
| `UO_SHARD_BIND` | `127.0.0.1` | [config.bat line 149](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L149) |
| `UO_SHARD_OWNER` | See source configuration | [config.bat line 159](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L159) |
| `UO_SHARD_GM_ACCOUNTS` | See source configuration | [config.bat line 165](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L165) |
| `UO_SHARD_UPDATE_RANGE` | `72` | [config.bat line 174](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L174) |
| `UO_ANDROID_SDK` | `%LOCALAPPDATA%\Android\Sdk` | [config.bat line 181](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L181) |
| `UO_ANDROID_JDK` | `%JAVA_HOME%` | [config.bat line 185](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L185) |
| `UO_ANDROID_KEYSTORE` | See source configuration | [config.bat line 189](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L189) |
| `UO_ANDROID_KEYSTORE_USER` | See source configuration | [config.bat line 190](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L190) |
| `UO_ANDROID_KEYSTORE_PASSWORD` | See source configuration | [config.bat line 191](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L191) |
| `UO_ANDROID_RELEASE_KEYSTORE` | See source configuration | [config.bat line 198](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L198) |
| `UO_ANDROID_RELEASE_KEYSTORE_USER` | See source configuration | [config.bat line 199](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L199) |
| `UO_ANDROID_RELEASE_KEYSTORE_PASSWORD` | See source configuration | [config.bat line 200](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L200) |
| `UO_ANDROID_PACKAGE` | `org.guo.client` | [config.bat line 203](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L203) |
| `UO_ANDROID_DEVICE` | Unset | [config.bat line 204](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L204) |
| `UO_ANDROID_CLIENT_DATA` | `/sdcard/Android/data/%UO_ANDROID_PACKAGE%/files/uo` | [config.bat line 209](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L209) |
| `UO_ANDROID_SECOND_DISPLAY` | Unset | [config.bat line 215](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L215) |
| `UO_ANDROID_ACCOUNT` | Unset | [config.bat line 219](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L219) |
| `UO_WEB_PORT` | `8060` | [config.bat line 228](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L228) |
| `UO_WS_BRIDGE_PORT` | `2594` | [config.bat line 232](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L232) |
| `UO_WEB_LAN` | `0` | [config.bat line 238](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L238) |
| `UO_WEB_LAN_HOST` | Unset | [config.bat line 239](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L239) |
| `UO_WEB_GODOT` | `%UO_ROOT%\tools\godot_web\Godot_v4.7.2-stable_mono_web_export_win64\Godot_v4.7.2-stable_mono_web_export_win64_console.exe` | [config.bat line 243](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L243) |
| `UO_DECK_HOST` | Unset | [config.bat line 252](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L252) |
| `UO_DECK_USER` | `deck` | [config.bat line 254](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L254) |
| `UO_DECK_SSH_KEY` | Unset | [config.bat line 257](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L257) |
| `UO_DECK_KNOWN_HOSTS` | Unset | [config.bat line 260](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L260) |
| `UO_DECK_INSTALL_DIR` | `~/GUO` | [config.bat line 263](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L263) |
| `UO_DECK_CLIENT_DATA` | `~/UO` | [config.bat line 268](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L268) |
| `UO_DECK_ACCOUNT` | Unset | [config.bat line 271](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L271) |
| `UO_LAYOUT_CDDA_DIR` | Unset | [config.bat line 274](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L274) |
| `UO_LAYOUT_ZOMBOID_DIR` | Unset | [config.bat line 275](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L275) |
| `UO_PYTHON` | `python` | [config.bat line 278](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L278) |
| `UO_BUILD_TIMEOUT` | `180` | [config.bat line 281](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L281) |
| `UO_LOG_LEVEL` | `INFO` | [config.bat line 285](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L285) |
| `UO_STORE_DIR` | `build/store_cdn` | [config.bat line 288](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L288) |
| `UO_STORE_URL` | `http://127.0.0.1:18865` | [config.bat line 289](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L289) |
| `UO_STORE_SIGNING_KEY` | Unset | [config.bat line 293](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L293) |
| `UO_STORE_CATALOGUE_ID` | `local` | [config.bat line 294](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L294) |
| `UO_STORE_CATALOGUE_TITLE` | `Local GUO packs` | [config.bat line 295](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L295) |
| `UO_STORE_BASE_URL` | Unset | [config.bat line 296](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L296) |
| `UO_ART_EXCHANGE` | `%UO_BUILD_DIR%\art_exchange` | [config.bat line 304](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L304) |
| `UO_PIXELORAMA` | Unset | [config.bat line 305](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L305) |
| `UO_PINTA` | Unset | [config.bat line 306](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L306) |
| `UO_COMFY_URL` | `http://127.0.0.1:8188` | [config.bat line 307](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L307) |
| `UO_COMFY_DIR` | Unset | [config.bat line 308](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L308) |
| `UO_COMFY_WORKFLOWS` | `%UO_BUILD_DIR%\art_exchange\workflows` | [config.bat line 309](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/launchers/_shared/config.bat#L309) |
