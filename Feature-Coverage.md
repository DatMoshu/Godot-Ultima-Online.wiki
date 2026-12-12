# Feature coverage and evidence

December 3 audit source pin `6e58e2d1` (2026-12-03). The Windows Release export and source
client logged in to the pinned ModernUO shard, entered the world and opened
the backpack. The seven-step smoke and its contract checks passed, as did
1,532 pooled Python tests. Classic water render data matched ClassicUO at
two sites. Six performance scenes matched baseline draw counts. This source
and test record is independent of public release availability.

Availability notes were checked against public source at `bd5059af`. The test results above retain their December 3 source pin.

## How to read this coverage

- **Source** proves a setting, command or implementation exists at the audit baseline.
- **Historical proof** applies only to the recorded build, case, device and date.
- **Capture** proves the pictured state/layout at its recorded build and resolution.
- **Opt-in / editor / Labs** are delivery boundaries, not release readiness.
- Missing captures or unrun cases remain gaps; a diagram cannot replace a real screenshot.

**Verified at pin** identifies specific checks with recorded results. **Unverified** denotes an implemented workflow awaiting a current run. Experimental features have limited acceptance. Work in progress and missing features remain on the [Roadmap](Roadmap).

## Feature families

| Feature | Availability / evidence limit | User guide | Source or scoped proof | Current visual coverage |
|---|---|---|---|---|
| Core gameplay / login / gumps | Windows login, world entry and backpack verified at pin; broader playtest is historical | [Gameplay and Settings](Gameplay-and-Settings) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/port_plan.md) | [Layout/state](Visual-Guide#login) |
| Production Depth World / canvas recovery | Depth World verified at pin on Windows; canvas recovery unverified at pin | [Renderer and Performance](Renderer-and-Performance) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Render/DepthWorldProbe.cs) | No new capture of this feature |
| Zoom and saved camera | Depth World max 5; retained login zoom capped 2.5 | [Renderer and Performance](Renderer-and-Performance) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | No new capture of this feature |
| Full-size world / gump scaling / transfer | Profile/platform-dependent; see detailed controls | [Gump Size and Screen](Gump-Size-and-Screen) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/tall_gumps.md) | No new capture of this feature |
| Modern Options / modern gumps | Shared profile state; source/layout guide | [Gameplay and Settings](Gameplay-and-Settings) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/modern/options.md) | No new capture of modern Options |
| Controller and prompts | Cross-platform input path; hardware-specific proof differs | [Controller](Controller) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/thor-controller-layout.md) | No new capture of this feature |
| Touch / mobile layout / fold / rotation | Geometry/emulator and physical-device evidence differ | [Mobile UI](Mobile-UI) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/adaptive_devices.md) | No new capture of this feature |
| Android test manager | Development emulator/device workflow; not physical firmware proof | [Mobile UI](Mobile-UI) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/device_test_manager.md) | No new capture of this feature |
| Dual screen / shelf / second-screen pregame | Requires display/simulator; dated device limitations retained | [Dual Screen](Dual-Screen) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/second_screen_pregame.md) | No new capture of this feature |
| Grid containers / loot / placement | Platform-dependent defaults | [Gameplay and Settings](Gameplay-and-Settings) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/grid_container.md) | No new capture of this feature |
| Canvas backgrounds / screensaver | Profile setting and mobile low-power behaviour | [Canvas Background](Canvas-Background) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/architecture/ADR-0016-canvas-background.md) | No new capture of this feature |
| Enhanced HD / HD filtering | Experimental; off by default; synthetic pack checks | [Content Packs](Content-Packs) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | No new capture of this feature |
| Regional audio / NPC recordings | Experimental; synthetic checks; live recorded NPC speech unverified | [Content Packs](Content-Packs) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | No new capture of this feature |
| Enhanced / spell lighting | Experimental; off by default; synthetic contracts at pin | [Renderer and Performance](Renderer-and-Performance) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | No new capture of this feature |
| Ambient fog / leaves / dust / UO+ | Experimental; off by default; synthetic contracts at pin | [Gameplay and Settings](Gameplay-and-Settings) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | [Layout/state](Visual-Guide#uoplus-options) |
| Styled water / ripples | Classic parity verified at two sites; fresh-profile Lighting and styled water workflow unverified at pin | [Water](Water) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/water_authoring.md) | [Layout/state](Visual-Guide#water-authoring) |
| PostFX / looks / LUTs | Optional presentation; no parity/performance promise | [Screen Effects](Screen-Effects) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/postfx/README.md) | No new capture of this feature |
| Content Store / typed packs / verification | Separate install from activation; no executable packs | [Asset Store](Asset-Store) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/asset_store/README.md) | [Layout/state](Visual-Guide#content-store) |
| Localization / journal translation | Experimental translation; off by default and uses a local model service | [Gameplay and Settings](Gameplay-and-Settings) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/localization-runtime.md) | No new capture of this feature |
| Embedded scripting | Experimental client scripting subset; script tests | [Modding](Modding) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/embedded-scripting.md) | No new capture of this feature |
| Desktop mod ABI / packet handlers | Explicit load, shard scope; Android/web unsupported | [Modding](Modding) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/modding/surface_2026-10-18.md) | No new capture of this feature |
| Assistant plugins / managed CLR host | Windows test-plugin history; real assistants and overlays lack proof | [Modding](Modding) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/plugin_probe/README.md) | No new capture of this feature |
| Windows build/export | Windows x64 source and Release export verified at pin | [Windows Build](Windows-Build) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/windows/README.md) | No new capture of this feature |
| Linux desktop | Dedicated guide; not Windows validation equivalence | [Linux](Linux) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/wiki/Linux.md) | No new capture of this feature |
| Android ARM64 | Debug export/device workflow; not all Android devices certified | [Android Build](Android-Build) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/android/README.md) | No new capture of this feature |
| Steam Deck | Linux export/SSH workflow; device testing separate | [Steam Deck](Steam-Deck) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/steamdeck/README.md) | No new capture of this feature |
| Web | Community engine + WebSocket bridge; Chrome/Firefox evidence differs | [Web Client](Web-Client) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/web/README.md) | No new capture of this feature |
| World editor / overlay / live tier | Editor-only; live bridge requires supported server | [World Editing](World-Editing) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/editor_live/README.md) | [Layout/state](Visual-Guide#world-tools) |
| Asset browser / fields / working documents | Editor-only; source/replacement/stage distinct | [Assets and Fiddler](Assets-and-Fiddler) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor_staticstudio.md) | [Layout/state](Visual-Guide#assets-workbench) |
| Fiddler exchanges / hue / cliloc / multis | Format-specific proof; no blanket UOFiddler parity | [Assets and Fiddler](Assets-and-Fiddler) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/fiddler_parity/README.md) | [Layout/state](Visual-Guide#hue-operations) |
| Pixelorama / PNG-sidecar / uopack | Experimental Pixelorama on Windows; staged native editing is a separate workflow | [Assets and Fiddler](Assets-and-Fiddler) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/uopack/README.md) | No new capture of this feature |
| Extracted asset sets / animation sets | Local derived data; no redistribution of original art | [Assets and Fiddler](Assets-and-Fiddler) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/art_extract/README.md) | No new capture of this feature |
| Gump Studio / runtime capture/apply | Editor authoring; custom control limits | [Editor](Editor) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/gump_studio.md) | [Layout/state](Visual-Guide#gump-studio) |
| MapGen / districts / layout import | Offline generation, validation and authoring inputs | [World Editing](World-Editing) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/mapgen/README.md) | No new capture of this feature |
| Multis / decoration / native slot staging | Staged output; original install read-only | [Building Multis](Building-Multis) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/multi/README.md) | [Layout/state](Visual-Guide#multi-browser) |
| Server content / backend adapters | Trusted generators produce server definitions | [Author UO Data](Author-UO-Data) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/server_adapters/README.md) | No new capture of this feature |
| Server/client profiles / workspace / slots | Editor selection and separate run slots | [Servers and Accounts](Servers-and-Accounts) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/server_manager/README.md) | No new capture of this feature |
| Admin / godview / account / backup / audit | Local-server authority required; mutations explicit | [Admin Tab](Admin-Tab) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/editor_shard/README.md) | No new capture of this feature |
| ModernUO / ServUO / UOX3 / Sphere lab | Historical case grid; not-run remains not-run | [Server Compatibility](Server-Compatibility) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/server_lab/README.md) | No new capture of this feature |
| PlayerBots / Linux shard scripts | Optional development tools; scripts require review before execution | [Dev Shard](Dev-Shard) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/playerbots/README.md) | No new capture of this feature |
| AI hub / workspace / generation / queue | Editor-only; outer AI gate, provider/dependency requirements | [AI and MCP](AI-and-MCP) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/ai_hub/README.md) | [Layout/state](Visual-Guide#ai-chat) |
| Client MCP | Debug/source desktop only, token/loopback, no release listener | [AI and MCP](AI-and-MCP) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/guo_mcp/README.md) | No new capture of this feature |
| Editor MCP / F3 tools / permissions | AI gate, per-group policy, explicit mutation approval | [AI and MCP](AI-and-MCP) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/editor_mcp/README.md) | No new capture of this feature |
| guoasset reference MCP | Upstream loaders; separate from runtime control | [AI and MCP](AI-and-MCP) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/guoasset/README.md) | No new capture of this feature |
| Scenario runner / probes / tours | Expectations and provenance; planned commands not implemented | [Scripted Runs and Probes](Scripted-Runs-and-Probes) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/scenario_run/README.md) | No new capture of this feature |
| Fit Lab / SpriteMotion | Experimental; optional service and first-use browser download | [Editor](Editor) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/spritemotion/README.md) | No new capture of this feature |
| Labs | GuoLabs=true Debug only; never exported | [Feature Layers](Feature-Layers) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Labs/README.md) | No new capture of this feature |
| Parity / sort / pixel / performance diagnostics | Bounded proofs; no current speedup inferred | [Parity and Drift](Parity-and-Drift) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/perf/performance_gate.md) | No new capture of this feature |
| Port audit / drift / upstream sync | Presence counts are not working gameplay | [Architecture](Architecture) | [Source / proof](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/port_audit/README.md) | No new capture of this feature |
| Options search | Unverified at pin; options flow smoke does not exercise search | [Gameplay and Settings](Gameplay-and-Settings) | [Index](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/options_search.md) | Capture pending |
| World overview and clouds | Experimental | [Gameplay and Settings](Gameplay-and-Settings) | [Profile](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Configuration/Profile.cs) | Capture pending |
| Terrain layers | Source controls through `-relayers`; unverified at pin | [World Editing](World-Editing) | [World workspace](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/world_workspace.md) | Capture pending |
| Staged-map water | Scenario available; unverified at pin | [Water](Water) | [Water authoring](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/water_authoring.md) | Capture pending |
| Shard water policy | Unverified live; separate consent and limited style list | [Water](Water) | [Policy](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/godot/GUO/src/Store/StoreWaterPolicy.cs) | Capture pending |
| New-player gate | Historical scenarios; rerun pending | [Launchers and Tools](Launchers-and-Tools) | [Gate](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/newplayer_gate/README.md) | Capture pending |
| One-screen drawer | Unverified hardware; probe available | [Mobile UI](Mobile-UI) | [Controller](Controller) | Capture pending |

## Entry-point coverage

- [125 Windows launchers and their shell twins](Launcher-Reference).
- [103 top-level tool READMEs](Tool-Reference), including diagnostic and maintenance jobs.
- [73 active launcher defaults](Configuration-Reference); local-only/commented overrides stay in the source configuration guide.
- [Profile properties and base initializers](Profile-Reference), with platform migration caveats.
- [47 scenario definitions](Scenario-Catalogue), including format-specific Fiddler slices and expectation files.
- [Visual Guide](Visual-Guide): capture provenance and remaining visual gaps.

## Runtime discovery

[Runtime Reference](Runtime-Reference) indexes C# user-argument and environment literals, including editor, Labs and probe contexts.

## Additional user guides

[Platform Support](Platform-Support) separates export paths from device
evidence. [Scripts and Languages](Scripting-and-Languages) records actual
syntax, stop/recovery controls, local translation boundaries and queue limits.

## Remaining acceptance limits

This audit is not a new full gameplay/server matrix, device certification,
performance comparison or validation of every external AI service. The
server-generated [compatibility grid](Server-Compatibility) preserves
not-run and failed cells. Source-only tools and settings are explicitly
identified in the references. The visual register keeps screenshot gaps visible.
