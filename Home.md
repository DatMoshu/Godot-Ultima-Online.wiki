# Godot Ultima Online documentation

Godot Ultima Online (GUO) brings Classic Ultima Online to Godot .NET. It carries over
ClassicUO's C# game logic, networking and data readers, with Godot hosting
the rendering, input, audio and editor tools. You provide your own legally
obtained UO installation; the repository contains no client data.

**Pre-release.** Source coverage is not a promise of complete gameplay or
pixel parity. The December 3 audit used `6e58e2d1`. The updated feature guidance was checked against public `main` at `bd5059af`. Historical results and experimental features carry their own dates and labels. See [Feature Coverage](Feature-Coverage) for evidence and gaps.

## Choose your starting point

| I want to… | Start here |
|---|---|
| Install, build or update GUO | [Getting Started](Getting-Started), [Install and Update](Install-and-Update) |
| Connect and play | [Servers and Accounts](Servers-and-Accounts), [Gameplay and Settings](Gameplay-and-Settings) |
| Change rendering or recover a broken view | [Renderer and Performance](Renderer-and-Performance), [Troubleshooting](Troubleshooting) |
| Use a controller, touch or a second screen | [Controller](Controller), [Mobile UI](Mobile-UI), [Dual Screen](Dual-Screen) |
| Browse and edit UO assets | [Assets and Fiddler Workflows](Assets-and-Fiddler), [Editor](Editor) |
| Build worlds, multis or server content | [World Editing](World-Editing), [Building Multis](Building-Multis), [Author UO Data](Author-UO-Data) |
| Run a server or check compatibility | [Dev Shard](Dev-Shard), [Server Compatibility](Server-Compatibility) |
| Automate GUO or use editor AI | [AI and MCP](AI-and-MCP), [Scripted Runs and Probes](Scripted-Runs-and-Probes) |
| Extend or contribute | [Modding](Modding), [Architecture](Architecture), [Contributing](Contributing) |

## Where features run

| Surface | Boundary |
|---|---|
| Desktop client | Faithful port plus player settings; production Depth World on supported rendering methods, canvas recovery path |
| Optional presentation | Enhanced HD, regional audio, Enhanced lighting and ambient effects have separate settings. Fresh profiles without a saved template start with Lighting water. |
| Godot editor | Assets, World, Gumps, MapGen, Multis, Store, Admin, experimental Pixelorama and AI tools; editor code is excluded from exported clients |
| Labs | Explicit `GuoLabs=true` Debug build; experiments are excluded from all exports |
| Platforms | [Platform Support](Platform-Support) covers [Windows](Windows-Build), [Linux](Linux), [macOS](macOS), [Android](Android-Build), [Steam Deck](Steam-Deck), [Web](Web-Client); evidence differs by target |

For exact boundaries see [Feature Layers](Feature-Layers). For every
documented tool and launcher see the [Tool Reference](Tool-Reference)
and [Launcher Reference](Launcher-Reference). These inventories describe
available source entry points, not proof that every workflow has been run.

## Visual guides and evidence

[Visual Guide](Visual-Guide) records real captures and their limits.
Architecture, asset and automation diagrams explain the paths below the UI.
Screenshots illustrate GUO; they do not distribute the source game data.

## Project and licensing

[What is GUO?](What-Is-GUO) · [Known Issues](Known-Issues) ·
[FAQ](FAQ) · [Roadmap](Roadmap) · [Community and Support](Community-and-Support)

GUO and ClassicUO use BSD 2-Clause; Godot is MIT. See the repository
[license](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/LICENSE) and [upstream notices](https://github.com/DatMoshu/Godot-Ultima-Online/tree/main/docs/upstream).
Ultima Online is a trademark of Electronic Arts. This is an unofficial fan
project, unaffiliated with Electronic Arts or Broadsword Online Games.
