# Gameplay and settings

![UO+ options in GUO](https://github.com/DatMoshu/Godot-Ultima-Online/raw/main/docs/images/guides/uoplus-options.png)

1280 × 720 local UI probe: touch mode, experimental zoom, water and ambient toggles. This is a probe fixture, not a player profile recommendation. [Capture conditions and limits](Visual-Guide#uoplus-options).


Start with a server you are allowed to use. GUO's local ModernUO validation
does not establish support for every public shard or every server script.
The [compatibility grid](Server-Compatibility) records individual cases,
including failures and cases that have never run.

## First session

1. Set `UO_SHARD_HOST`, `UO_SHARD_PORT` and the client version for the shard.
   Launch through `launchers\game\play.bat` and log in normally.
2. Open the paperdoll, backpack, status, skills and journal. Verify the shard
   has sent your character/items before testing interactions.
3. Use the shard's normal movement, targeting, macros and item interactions.
   Dragging an item, equipping it, buying something and trading all need a
   server response; a local cursor or animation alone is not success.
4. Arrange gumps and save your profile. [Gump Size and Screen](Gump-Size-and-Screen)
   covers scaling, handles and screen transfer. [Controller](Controller)
   and [Mobile UI](Mobile-UI) cover other input methods.

The historical playtest exercises walking, gumps, targeting, equipment,
combat, shopping and trade. Its scope is described in
[the port plan](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/port_plan.md) and [probes](Scripted-Runs-and-Probes).
This documentation audit does not rerun those gameplay cases.

## Settings families

| Area | What to adjust | Guide/source |
|---|---|---|
| Screen and camera | Full-size game area, zoom, saved scale, gump placement | [Gump controls](Gump-Size-and-Screen), [profile fields](Profile-Reference) |
| Video and presentation | Classic art or optional HD; lights, water and screen effects | [Renderer](Renderer-and-Performance), [Water](Water), [Screen Effects](Screen-Effects) |
| Sound | Music, sound effects, footsteps/combat music; optional regional audio/recorded NPC clips | [Content Packs](Content-Packs), [profile source](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) |
| Input | Mousewheel zoom, pathfinding, controller prompts, touch macro row | [Controller](Controller), [Mobile UI](Mobile-UI) |
| Containers | Classic/large/grid containers, item scale, grid loot and placement | [Grid containers](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/grid_container.md), [Profile Reference](Profile-Reference) |
| Accessibility and text | Speech/journal settings, interface language and translation | [Localization](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/localization-runtime.md), [Profile Reference](Profile-Reference) |
| Scripts and extensions | Macros, embedded scripts, desktop mods and assistant plugins | [Scripts and languages](Scripting-and-Languages), [Modding](Modding) |
| Server/client selection | Separate editor server and client profiles and four run slots per pair | [Servers and Accounts](Servers-and-Accounts), [workspace](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/server_manager/README.md) |

The classic Options window and modern options surfaces share profile state.
Their layouts are documented in [Modern Options](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/modern/options.md).
The [Profile Reference](Profile-Reference) lists scalar property initializers;
the platform migrations can change the effective value. Prefer the UI to
editing JSON while a client is running.

Use **Search** in Options to find a setting by name or keyword, including
settings in GUO panels. [Options search](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/options_search.md) describes the index.

## Shortcuts and chat commands

| Entry | Opens or controls |
|---|---|
| **Ctrl+Shift+E** or `-postfx` | Screen effects |
| `-water` | Live Water panel |
| `-speedmode` | Experimental Enhanced lighting |
| `-relayers` | Terrain layer controls |
| `-splat` | Splat status and controls; world activation is unavailable |
| `-voice`, `-audiozones` | Voice and regional audio tools |
| `-musiczone`, `-sfxzone` | Music and sound-effect zone tools |
| `-translate` | Experimental journal translation; requires a local model service |

See [Scripts and Languages](Scripting-and-Languages#optional-journal-translation)
for setup and translation limits.

## Optional enhancements and their limits

In **Options → UOHD compatibility**, **Current shard** shows whether the
connected shard supports sub-tile walking. **Prefer sub-tile walking (next
login)** is off by default. Enable it and sign in again to walk in half-steps
on shards that allow them. Pathfinding uses whole tiles. You can play with
classic art and animations in either mode.

`EnhancedHD`, `ContentAudioEnabled`, `SpellLighting`, `AmbientFog`,
`AmbientLeaves` and `AmbientDust` start off. Spell lighting requires
experimental **Enhanced lighting**. Fresh profiles without a saved default
template start with **Lighting** water and use the settings described in
[Water](Water). Saved profiles can keep or migrate their own tuning.
HD needs matching verified art; regional audio needs installed content.
Enabling a setting does not generate or download missing content.
The original-art path uses nearest sampling. See the
[profile source](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) and
[Feature Layers](Feature-Layers) before treating a visual enhancement as parity.

Ambient density starts at 50 percent and its cap at 128; the source comments
define density 0–100 and cap 0–512. Existing styled-water profiles can migrate
to preserve their ripples. Those migrations are distinct from a new profile's defaults.

For a problem report, include the commit/build, platform, actual viewport,
rendering method, changed options, shard/version and reproducible steps.
Redact account names, chat, tokens and personal paths. [Troubleshooting](Troubleshooting)
has recovery paths and [Known Issues](Known-Issues) keeps dated limitations.
