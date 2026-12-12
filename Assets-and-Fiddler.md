# Assets and Fiddler workflows

![Assets workbench in GUO](https://github.com/DatMoshu/Godot-Ultima-Online/raw/main/docs/images/guides/assets-workbench.png)

Library, paged art grid and item metadata. The harness requested 1366-wide logical sizing; the actual image is 2049 × 1350 because of desktop DPI. [Capture conditions and limits](Visual-Guide#assets-workbench).


GUO's editor combines a UO asset browser, working documents, staged native
exports and external editors. “Fiddler” describes compatibility workflows;
it does not mean every UOFiddler operation or file format is supported.
The exact format guides are linked below.

## Browse before editing

Open `launchers\editor\open_project.bat`, then UO Assets. Choose the asset
kind and search by name, decimal ID or hex ID. Asset fields elsewhere in
the editor accept IDs, suggestions, drag/drop and a picker; click their preview
to reveal the asset. [Editor](Editor#asset-fields) explains keyboard shortcuts.

The source installation is read-only. Work in a world/asset project, and
distinguish the source preview from the working replacement. Save the project
before closing; previewing a replacement is not a native-data deployment.

The Assets workbench has 12 categories. Format-specific checks cover individual exchanges with UOFiddler.

## Choose an editing path

| Task | Workflow and limits |
|---|---|
| Static art/land/gumps/textures | Browse, create a working replacement, compare source, review export; [Static Studio](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor_staticstudio.md) |
| External pixel editing | Export PNG/sidecar, edit in Pixelorama or your editor, import and validate; [uopack](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/uopack/README.md), [Pixelorama](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/pixelorama/README.md) |
| Hue editing | Review a complete native hue candidate and its stage; [native hue staging](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor/hue_native_staging.md) |
| String tables | Choose the declared text encoding and review conversion; [cliloc CSV](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor/cliloc_csv_exchange.md), [custom sources](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor/cliloc_custom_sources.md) |
| Multi exchange | Select the specific Fiddler format; [TXT/UOA](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/editor/multi_fiddler_txt.md); other supported formats have separate guides in the [editor reference](https://github.com/DatMoshu/Godot-Ultima-Online/tree/main/docs/editor) |
| Layouts and gumps | [Gump Studio](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/ui/gump_studio.md): classic layout and native forms, capture/apply limits |
| New native slots/animations | [Author UO Data](Author-UO-Data), [uodata_write](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/uodata_write/README.md) |
| Extracted asset sets | [Art extraction](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/docs/art_extract.md), [art_extract tool](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/art_extract/README.md); output is your local derived data |

## Review and stage

```mermaid
flowchart LR
  A[Read-only UO install] --> B[Asset browser]
  B --> C[Working project / replacement]
  C --> D[Compare and export review]
  D --> E[Disposable native stage]
  E --> F[Read-back / parity check]
  F --> G[Explicit deployment]
```

[Diagram image](https://github.com/DatMoshu/Godot-Ultima-Online/raw/main/docs/images/guides/asset-pipeline.png) ·
[SVG](https://github.com/DatMoshu/Godot-Ultima-Online/raw/main/docs/images/guides/asset-pipeline.svg)

![Asset workflow from read-only data through a working project, export review, stage and verification](https://github.com/DatMoshu/Godot-Ultima-Online/raw/main/docs/images/guides/asset-pipeline.png)

1. Preserve the source and the working project. Choose the target stage explicitly.
2. Inspect unsupported fields, ranges, hue loss and quantization before applying.
   A permissive import does not imply a lossless export.
3. Confirm the native apply step, then read the stage back independently.
4. Deploy only the reviewed stage to a scratch client/server before real use.

[Fiddler parity](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/fiddler_parity/README.md) documents independent
read-back oracles, pinned upstream evidence and the limits of each proof.
Static-art or TXT proof does not certify every other asset or multi format.
[Asset roundtrip](https://github.com/DatMoshu/Godot-Ultima-Online/blob/main/tools/editor_asset_roundtrip/README.md) tests whether
project replacements actually reach the client.

## Recovery and distribution

Cancel a prepared export if the stage, format or loss report is wrong.
Use the workflow's recovery path to restore its prior stage state; do not
repair an unknown stage by overwriting your original install. Retain your
project and intentional authoring inputs independently of disposable outputs.
Publish only artwork/content you have rights to distribute. Never upload
extracted original UO art, archives or a staged data set to a public issue.

## All format and authoring guides

[Editor Authoring Reference](Editor-Authoring-Reference) links every audited asset workbench, metadata, hue, cliloc, sound, texture and multi interchange guide, with common limits and review boundaries.
