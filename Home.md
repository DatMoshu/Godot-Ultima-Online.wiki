# GodotUO (GUO)

**GodotUO** ports the Classic Ultima Online client to **Godot 4.7 .NET**. It
is a transplant of [ClassicUO](https://github.com/ClassicUO/ClassicUO), not a
rewrite: the network stack, the file readers and the game logic are carried
across as C#, and only the parts that genuinely bind to FNA (the renderer, the
input layer, the audio and the game loop) are reimplemented on Godot.

You supply your own Ultima Online installation. No game data is distributed
with the project, and the client only ever reads your install.

## Status in one screen

| | |
|---|---|
| **Release state** | Pre-release. Playable on a local shard; not yet at pixel parity with ClassicUO. |
| **Port coverage** | 396 / 396 upstream files present, by the audit's count (`docs/port_status.md`). "Ported" means present and compiling, not proven working. |
| **What is verified** | Logs in, walks, opens gumps and hosts assistant plugins against a local ModernUO shard (`launchers\dev\playtest.bat`, `plugin_probe.bat`). Side-by-side sweeps against ClassicUO in eight places: `docs/parity_2026-09-23.md`, `docs/parity_2026-09-26_night.md`. |
| **Platforms** | Windows 10/11 x64 (developed and exported). Android 12+ ARM64 debug APK, run on one device and in GUO's own emulator (ADR-0017). Steam Deck (SteamOS, Linux x86_64) export (ADR-0018). Web: plays on a local shard in Chrome (Firefox to the login screen) on a community engine build, see [Web Client](Web-Client). |
| **Options and packs** | Enhanced HD art and regional audio with recorded voices are options, off by default, fed by installed [Content Packs](Content-Packs). Every feature sits in a [layer](Feature-Layers). |
| **Engine** | Godot 4.7.2 stable, mono/.NET build, pinned and fetched by the bootstrap step. The non-mono build will not work. |
| **Language** | C# on `net8.0` (`net9.0` for the Android export), Python 3.12 tooling. |

## Where to go

- New here: [Getting Started](Getting-Started), then [Configuration](Configuration).
- Want a build: [Windows Build](Windows-Build), [Android Build](Android-Build), [Steam Deck](Steam-Deck), [Web Client](Web-Client), [Dual Screen](Dual-Screen), or [Download a build](Getting-Started#download-a-build).
- Playing: [Servers and Accounts](Servers-and-Accounts), [Controller](Controller), [Asset Store](Asset-Store), [Content Packs](Content-Packs).
- Playing on a phone: [Mobile UI](Mobile-UI), [Canvas Background](Canvas-Background).
- Something wrong: [Troubleshooting](Troubleshooting), [Known Issues](Known-Issues), [Community and Support](Community-and-Support).
- Building content: [Building Multis](Building-Multis), [Author UO Data](Author-UO-Data).
- Contributing: [Contributing](Contributing), [Working with AI Agents](Working-With-AI-Agents), [Roadmap](Roadmap), [Glossary](Glossary).
- A different look for the world: [Screen Effects](Screen-Effects).
- Moving water instead of still tiles: [Water](Water).
- Planning player helpers: [Player command index and controller research](https://github.com/DatMoshu/GodotUO/blob/main/docs/player-command-and-controller-research.md).
- Planning the second screen: [OpenMW-DS comparison, tabs, gump transfer, and pinch scaling](https://github.com/DatMoshu/GodotUO/blob/main/docs/second-screen-ui-research.md).
- Resizing or moving windows: [Gump size and screen controls](Gump-Size-and-Screen).
- Need a server: [Dev Shard](Dev-Shard).
- Working on the port: [Launchers and Tools](Launchers-and-Tools), [Scripted Runs and Probes](Scripted-Runs-and-Probes), [Parity and Drift](Parity-and-Drift), [Architecture](Architecture), [Editor](Editor), [Manage Your Shard From the Editor](Manage-Your-Shard-From-The-Editor), [Admin Tab](Admin-Tab), [Author UO Data](Author-UO-Data), [Feature Layers](Feature-Layers), [Contributing](Contributing).
- New to GUO: [What is GUO?](What-Is-GUO), and how it differs from ClassicUO.
- Short answers: [FAQ](FAQ).
- What does not work yet: [Known Issues](Known-Issues).

## Licence

GUO is **BSD 2-Clause**, the same licence as ClassicUO. Ported files keep
their upstream copyright header; the licence text and the reviewed upstream
commit are in `docs/upstream/`. The `.claude/` agents and skills are MIT, adapted from
Claude Code Game Studios. Godot is MIT and is fetched, not redistributed.

Ultima Online is a registered trademark of Electronic Arts Inc. GUO is an
unofficial, fan-made project with no affiliation to Electronic Arts or
Broadsword Online Games, and it contains none of their game data.

## How this wiki is kept honest

Every "works" statement on these pages traces to one of three things: an
ADR's Validation section (`docs/architecture/`), a tool README's run log
(`tools/*/README.md`, the "what has actually been run" tables), or a commit
message that names the evidence. Where the sources themselves say a thing is
written but not exercised, the page says **written, not verified**.
