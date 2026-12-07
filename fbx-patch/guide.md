# FBX Patch Tool 1.2.1

Complete Windows x64 command reference. No Max, Unity or Qt installation is needed.

Audit and repair existing FBX libraries: materials, textures, UVs, vertex colors, collisions, normals, smoothing, units, axes, geometry and metadata. Process multiple files and folders in one run.

Download: https://github.com/SashaRX/MaxModelBatch-Releases/releases/tag/patch-fbx-v1.2.1

## Quick start

Extract the ZIP and open PowerShell beside patch_fbx.exe. This is a console program. Quote paths containing spaces; Unicode paths are supported.

```powershell
.\patch_fbx.exe --version
.\patch_fbx.exe --help
.\patch_fbx.exe -r -v --report-file audit.md "D:\Models"
.\patch_fbx.exe --inspect "D:\Models\SM_Chair.fbx"
.\patch_fbx.exe -n -r --strip-tbn --strip-col-data "D:\Models"
```

Without repair flags the tool only audits. -n previews repairs without FBX/backup writes; --inspect always reads only. --report-file can write a report during a dry run.


Shared diffuse textures used by meshes with different UV0 names are reported as UVSET-CONFLICT. Their UVSet is preserved; rename the source UV0 channels consistently or use separate texture/material bindings before retrying that repair.

## All 72 user-facing options

### Run and output

| Option | Behavior |
|---|---|
| `--recursive` / `-r` | Scan nested folders. Without it, directories are scanned at the top level only. |
| `--dry-run` / `-n` | Preview enabled repairs without writing FBX files or backups. A report can still be written. |
| `--inspect` | Print scene, mesh and material details. Always read-only; bypasses repairs, workers and the report-file pipeline. |
| `--report-file PATH` | Write a UTF-8 report grouped by finding category. .md selects Markdown; other extensions select plain text. Overwrites an existing report. |
| `--jobs N` / `-j` | Limit parallel worker processes: one FBX per process. Default is CPU-based auto selection, capped at 64; -j 1 processes files sequentially. |
| `--verbose` / `-v` | Print results for each file rather than only the summary. Parallel output can interleave. |
| `--short-paths` | Shorten displayed paths from the first Assets or Content directory. Input paths and files are not changed. |
| `--no-backup` | Disable the default .fbx.bak backup during a rewrite. Does not make a repair read-only. |
| `--help` / `-h` | Print the complete built-in help and exit with code 0. No input path is needed. |
| `--version` | Print tool and linked FBX SDK versions and exit. No input path is needed. |

### Materials

| Option | Behavior |
|---|---|
| `--apply-materials-patch` | Enable render-mesh texture shading, fill empty relative texture paths and bind diffuse textures to UV0. Conflicting shared UV bindings are reported and preserved. These repairs are off by default. |
| `--fix-mat-layers` | Repair render-mesh material layers: move a valid assignment to layer 0 and remove eNone placeholders. Geometry channels stay intact. |
| `--upgrade-material-to-phong` | Convert Lambert or generic materials to Phong while keeping names, diffuse values and diffuse textures; zero specular/reflection. |
| `--create-default-material-from-pool` | Give render meshes with no material a Phong material based on the most frequent pool entry. Needs --material-pool and a usable donor in the input set. |

### Textures and material pool

| Option | Behavior |
|---|---|
| `--guess-textures` | Resolve missing diffuse connections from material names, e.g. M_Chair → T_Chair_Albedo. Search the FBX folder, nearby Textures folders, mirrored Meshes/Textures paths and the optional texture root. |
| `--texture-root PATH` | Extra recursively indexed search root for --guess-textures. It supplements the search near each FBX. |
| `--rebind-missing-textures` | Also resolve existing diffuse connections whose file paths are broken. Needs --guess-textures; otherwise no rebinding is performed. |
| `--material-pool` | Survey all input FBX files first, selecting the most frequent diffuse texture per material name. Supplies --guess-textures or --create-default-material-from-pool; adds a survey pass. |
| `--debug-textures` | Print candidate texture stems for unresolved materials. Needs --guess-textures; use Preview to inspect the lookup without saving. |

### UV channels

| Option | Behavior |
|---|---|
| `--clamp-uv1` | Clamp the second UV channel (FBX index 1) to [0, 1]. Discards tile coordinates outside that range; does not unwrap. |
| `--clamp-uv2` | Clamp the third UV channel (FBX index 2) to [0, 1]. Does not unwrap or pack islands. |
| `--fill-missing-uv1` | Add a missing second UV channel with constant (1, 1) values on render meshes. This is deterministic shader data, not lightmap UV generation. |
| `--fill-missing-uv2` | Add a missing third UV channel with constant (1, 1) values on render meshes. Existing UV2 is preserved. |
| `--uv2-y-zero` | Use (1, 0) instead of (1, 1) when --fill-missing-uv2 creates a channel. Does not change existing UV2 values. |
| `--strip-broken-uv-layers` | Detach empty or invalid UV elements/index tables. Runs before missing-UV fill; also affects collision meshes. |

### Vertex colors

| Option | Behavior |
|---|---|
| `--fill-missing-vcolor` | Add missing vertex colors as opaque white RGBA (1, 1, 1, 1). |
| `--clamp-vcolor` | Clamp existing vertex color RGBA values to [0, 1]. |
| `--strip-extra-vcolor-layers` | Keep one vertex-color layer on render meshes. If layer 0 is empty, preserve the first non-empty higher layer before removing extras. |

### Collisions

| Option | Behavior |
|---|---|
| `--strip-col-data` | Remove UV and vertex-color data from collision meshes. Shared render-mesh data is preserved. Does not remove collider geometry. |
| `--strip-col-mat-layers` | Repair malformed material-layer placeholders specifically on collision meshes, which --fix-mat-layers skips. |
| `--replace-col-placeholder-materials` | Replace Lit/Default/Material collider placeholders with a render-mesh donor from the same FBX. Leaves them unchanged when no suitable donor exists. |

### Normals, smoothing and tangents

| Option | Behavior |
|---|---|
| `--detect-broken-normals` | Report render meshes with missing, non-finite or near-zero normals. Does not rebuild them. |
| `--detect-missing-smoothing` | Report missing layer-0 smoothing data or all-zero groups (every edge hard). |
| `--detect-faceted-normals` | Compare stored corner normals with geometric face normals and report faceted shading. Does not change intended hard edges. |
| `--detect-broken-tbn` | Report render meshes with explicit tangents and mixed UV winding, a possible mirrored-UV handedness problem. Not a general tangent validator. |
| `--strip-tangents-binormals` / `--strip-tbn` | Remove all tangent and binormal layers so the importer can rebuild them. Normals, smoothing and UVs are preserved. |
| `--bake-tangents` / `--bake-tbn` | Generate fresh FBX SDK tangents/binormals from UV0 with ignoreTangentFlip=true; skip collisions. Strip runs first when both flags are selected. In Unity choose Tangents: Import to use them. |
| `--rebuild-normals-from-smoothing` | Regenerate render-mesh corner normals from existing polygon smoothing groups. Does nothing where no smoothing layer exists. |
| `--rebuild-shading` | Use valid smoothing groups, or derive them from matching existing corner normals; then regenerate normals. Needs usable smoothing or normal data. |
| `--rebuild-shading-from-uv` | Derive smoothing from UV0 islands: UV seams become hard boundaries, then normals are regenerated. Use only when UV seams match intended shading seams. |
| `--fix-normal-w` / `--zero-normal-w` | Set the homogeneous W component of normal entries to 0. Does not rebuild normal XYZ components. |

### Units and transforms

| Option | Behavior |
|---|---|
| `--convert-to-meters` | Convert scene system units to meters via the FBX SDK. Pair with scale baking when you also want identity node scales. |
| `--bake-non-identity-scale` | Bake accumulated node scales into vertices/child translations and reset local scales to (1, 1, 1). Non-uniform ancestor scale combined with rotation can introduce shear; pivots and Geometric* are not baked. |
| `--bake-geometric-transforms` | Bake FBX GeometricTranslation/Rotation/Scaling into mesh control points, then reset these properties. This is separate from node local transforms. |
| `--detect-negative-scale` | Report accumulated scales with negative determinant: an odd number of flipped axes. Does not fix polygon winding. |

### Axes

| Option | Behavior |
|---|---|
| `--detect-broken-axis` | Audit scene axis/unit header and missing axis-conversion stamps. Reports suspicious metadata; does not convert the scene. |
| `--detect-axis-mismatch` | Compare geometric face normals and stored normals on render meshes to flag possible coordinate-system disagreement. A heuristic, not proof of the source axes. |
| `--fix-axis-system` | Correct supported axis-header/data problems and convert to Y-up. Automatically enables both axis audits. Changes transforms, vertices and normals; inspect the preview carefully. |

### Geometry

| Option | Behavior |
|---|---|
| `--remove-orphan-vertices` | Remove control points no polygon uses, on every mesh once (render, _COL, shared). Survivors keep their order; every layer value is copied and read back. Deformed or unsupported meshes are skipped (CLEANUP-SKIPPED). Combines with strict modes. See "Mesh cleanup". |
| `--remove-degenerate-polys` | Remove polygons with fewer than 3 distinct corners or zero area (size-relative tolerance). A repeated corner on a real face is kept (REPEATED-CORNER-POLYS). Same rules as above. See "Mesh cleanup". |
| `--strip-empty-meshes` | Remove nodes whose mesh has zero control points or zero polygons. |
| `--prune-orphan-points` | Remove control points no polygon of their own geometry uses by editing the binary FBX in place, without the SDK re-export. Only Vertices, PolygonVertexIndex and per-control-point (ByVertice) layer arrays change; the FBX version and the content of every other record are kept (record offsets, array headers and footer padding are recomputed). A file is skipped with the exact reason if any mesh with orphans fails a check (bounds change, deformer, damaged index, unknown layer); nothing is written and there is no fallback to a re-export. Always keeps a verified backup; replaces the file atomically. Runs alone (only --short-paths, -n, -v, -r, -j, --report-file). See "Orphan points without a re-export". |
| `--remove-exact-zero-area-triangles` | Remove triangles whose area is exactly zero (cross product of two edges zero on the stored coordinates, evaluated exactly; no epsilon) by editing the binary FBX in place, without the SDK re-export. Slivers of non-zero area, quads and n-gons are never removed or triangulated; control points are never removed. Only PolygonVertexIndex, per-corner and per-polygon layers, Edges and per-edge layers lose the removed entries; every other record is kept. A file is skipped with the exact reason if a mesh fails a check (ambiguous Edges renumbering, a material slot left empty, bounds change, deformer, unknown layer); nothing is written and there is no fallback to a re-export. Always keeps a verified backup; replaces the file atomically. Runs alone (only --short-paths, -n, -v, -r, -j, --report-file). See "Zero-area triangles without a re-export". |
| `--strip-collider-materials` | For meshes a collision manifest confirms as collision-only, remove the Material → Model links, the geometry's LayerElementMaterial and its Layer entries, a Material no other Model uses (with its Texture links; Texture objects and paths stay) and its Definitions count, by editing the binary FBX in place without an SDK re-export. A material shared with a render mesh stays bound to it. Requires --collision-manifest; a _COL suffix alone is never enough. Same verification, backup and atomic replace as --prune-orphan-points. Runs alone. See "Collider materials". |
| `--collision-manifest PATH` | The audit's list of collision-only meshes, one `<fbx path> TAB <model name>` line each. Required by --strip-collider-materials; with --remove-exact-zero-area-triangles a confirmed collision-only mesh is exempt from the MikkTSpace tangent check. A listed mesh counts only if the file has exactly one Mesh Model of that name and no unlisted Model shares its geometry. |

### Scene cleanup

| Option | Behavior |
|---|---|
| `--strip-animation` | Remove animation stacks, layers, curve nodes and curves. Intended for static-model cleanup; animation is discarded. |
| `--strip-embedded-media` | Clear embedded texture bytes from FBX videos. Keep external textures available for reimport. |
| `--strip-non-mesh-nodes` | Remove cameras, lights, skeletons and other non-mesh attributes; retain mesh/null hierarchy. Suitable for static props, not a skinned-animation cleanup preset. |
| `--strip-hidden-nodes` | Remove nodes hidden by their FBX Visibility property, while keeping hidden collision nodes. |
| `--strip-empty-dummies` | Remove leaf null/dummy nodes with no children and identity transform. Keep non-empty groups and transformed helpers. |

### File encoding

| Option | Behavior |
|---|---|
| `--convert-ascii-to-binary` | Re-save every ASCII FBX as binary through the FBX SDK; being ASCII is enough to trigger the rewrite. Binary inputs are not rewritten by this flag. The scene is written as imported, at the SDK's native FBX version (FBX 2020), with a .fbx.bak of the ASCII original unless --no-backup. Not combinable with the strict modes or --prune-orphan-points. |

### Names and source diagnostics

| Option | Behavior |
|---|---|
| `--restore-mesh-names-from-node` | Replace generic mesh-attribute names (Scene, Geometry, Mesh, etc.) with the owning node name. Does not rename the node itself. |
| `--restore-texture-names-from-file` | Replace default texture-object labels such as DiffuseColor_Texture with the referenced filename stem. Does not rename texture files. |
| `--detect-non-ascii-names` | Report Cyrillic/CJK names, Windows-illegal characters and controls in names, channel labels and texture paths. A pipeline compatibility check, not a quality judgement. |
| `--detect-modified` | Flag missing/empty scene application metadata as a possible re-save. Does not prove a file was edited. |
| `--detect-unity-modified` | Report Unity in the original or last-saving application/vendor metadata. |
| `--classify-source` | Group files by source metadata: empty, Blender, stock Max/Maya, Unity FBX, custom Max SDK or other named source. Adds SOURCE-* report categories. |

### Strict modes

Opt-in and independent; any combination is allowed, also with --remove-degenerate-polys and --remove-orphan-vertices. Other legacy repair flags are rejected (exit code 1). See "Strict modes in detail" below.

| Option | Behavior |
|---|---|
| `--normalize-render-channels` | On render meshes (not _COL, not shared with a _COL node) add each missing UV0/UV1/UV2 on its own layer, filled with (0, 0), (0, 0) and (1, 0); a missing UV1 next to an authored UV0 is an exact copy of UV0 instead, because Unity lightmaps a mesh without TexCoord1 through TexCoord0. Add opaque white colour on layer 0 when no layer has one. Remove UVs on layers ≥ 3, and extra colours when layer 0 holds a valid one. A damaged UV0–UV2 or layer-0 colour is an error: the whole file is left untouched and the run exits 2. Ambiguous layouts are reported and the mesh is skipped. Existing valid channels are never rewritten. |
| `--restore-missing-smoothing` | On render meshes with no smoothing element, derive 3ds Max smoothing groups that reproduce the authored normals exactly (1e-5 equality, not an angle) and write them on layer 0. Faceted faces get distinct non-zero groups; only when more than 32 bits would be needed do isolated faceted faces fall back to group 0. A split that groups cannot express, or a mesh with damaged UV0–UV2/colour, is reported and skipped. Normals and tangents are never changed. |
| `--clean-col-geometry` | On _COL meshes remove UVs, vertex colours, normals, tangents, binormals, smoothing and material elements, and disconnect the node's materials without destroying them. Geometry, names and transforms are kept. Shared or deformed _COL meshes are reported and skipped. |
| `--split-by-material` | A render mesh whose polygons use N materials becomes N child nodes of the original node, one material and one Unity submesh each, named `<node>_<material>` with `_LODn` / collision suffix kept last. Grouped by material object, never by name. Polygons, winding, positions and every layer value are copied exactly (never welded or triangulated) and read back; the node keeps its name, transform, pivots and children. _COL nodes, deformed or animated meshes and unreadable material data are skipped (SPLIT-SKIPPED). Runs after the other strict modes. The original mesh is gone, so Unity references to it must be re-pointed. |
| `--split-manifest PATH` | With --split-by-material and --report-file: write a JSON manifest old mesh → new meshes, built from the report rows. Nothing is written next to the FBX files. |

## Strict modes in detail

**Channel names.** UV0/UV1/UV2 are FBX layers 0/1/2, which Unity imports as TexCoord0/1/2 (`Mesh.uv`, `Mesh.uv2`, `Mesh.uv3`). The tool's UV2 is not Unity's `Mesh.uv2`, which is TexCoord1, the tool's UV1.

**--normalize-render-channels.**
- Missing UV0 is added as (0, 0); missing UV2 as (1, 0), by-polygon-vertex / index-to-direct. Missing UV1 copies authored UV0 exactly, including mapping, reference mode, values and indices. If UV0 is also missing, the new UV1 uses (0, 0).
- The added UV is named `UVChannel_{k+1}` unless the mesh already has a UV set with that name. 3ds Max exports map channels 1 and 3 as `UVChannel_1` and `UVChannel_3`, so an added UV2 then becomes `UVChannel_4` (one past the highest existing `UVChannel_<n>`). Duplicate names would make Max overwrite one channel on re-import. The report's `uvnames=` shows the names used.
- A mesh with no colour gets white (1, 1, 1, 1) on layer 0.
- The main colour is a valid layer-0 colour; colours on other layers are then removed. Colour only on higher layers is ambiguous: the mesh is skipped (CHANNEL-AMBIGUOUS).
- Diffuse UVs on layers 3 and up are removed.
- Damaged is not missing, and it is an error. A UV0–UV2 or layer-0 colour element with an unsupported mapping or reference (including legacy eIndex), an empty or short value array, a wrong index count, an out-of-range index or NaN/Inf values is never replaced. It is reported (CHANNEL-DAMAGED) and the whole file is left untouched: no mesh in it is rewritten, no backup is made, an ERROR row is written and the run exits 2. A dry run reports the same error. Values outside [0, 1] are not damage; damage on UV3+ or on a colour that would be removed does not block.
- A UV gap (e.g. UV0 + UV2 only), a UV in a non-diffuse slot, or UV0–UV2 element order differing from layer order skips the mesh (CHANNEL-AMBIGUOUS, not an error). Only layers 0–2 are compared for element order, since higher UVs are removed.

**--restore-missing-smoothing.**
- Runs only when the mesh has no smoothing element and exactly one valid normal element mapped by polygon-vertex or by control point. By control point means all manifold edges are soft.
- An edge is soft only when both faces carry equal normals at both ends. Equal means 1e-5 per component after normalisation: a float round-trip tolerance, not an angle threshold.
- The groups are verified against a simulation of Max's smoothing rule. A seam, a hard edge ending inside a smooth region, a non-manifold or inconsistently wound edge, or more than 32 groups gives SMOOTHING-UNREPRESENTABLE and no change. It never falls back to smooth-all or an angle threshold.
- Regions are greedy-coloured, faceted faces included, so a hard-edged cube gets non-zero groups and is not later detected as missing smoothing. Only if that needs more than 32 bits, isolated faceted faces (a single face whose corner normals no other face shares) get group 0 and use no bit, so a faceted fan or cone with 33+ faces at one apex still succeeds. If every face ends up at 0 the SMOOTHING-RESTORED row carries allzero=1.
- A mesh with a damaged UV0–UV2 or layer-0 colour is skipped (reason damaged-channels), even without --normalize-render-channels.
- Contrast with --rebuild-shading:
  - It destroys all normal elements and rebuilds them from smoothing.
  - Or, when there is no smoothing, it derives smoothing by connectivity (dot ≥ 0.9999). That can merge hard edges such as a cylinder seam, and more than 32 islands wrap.
  - Tangents are left stale.
  - Every run rewrites the file.
  - The strict modes therefore never enable it.

**--clean-col-geometry.**
- Kept: control points, polygons and their order, edges, hole/visibility elements, user data, names, hierarchy and transforms.
- Materials are disconnected, never destroyed. A material still used by a render node stays connected there. One left with no user is reported (COL-MATERIALS-ORPHANED).
- A _COL mesh shared with a render node (COL-SHARED-SKIPPED), with any deformer such as a skin (COL-DEFORMED-SKIPPED), or whose geometry is not a mesh (COL-NOT-MESH-SKIPPED) is skipped.
- Unity Physics Materials, BallisticMaterial and collider components are out of scope.

**Safety.**
- Classification uses the scene as imported. A mesh used by both a render and a _COL node is skipped by every mode (SHARED-MESH-SKIPPED).
- Render meshes with blend shapes or vertex caches are skipped (RENDER-DEFORMED-SKIPPED); skin-only meshes are processed.
- Backups:
  - The backup is mandatory, flushed to disk and verified byte for byte before staging.
  - A failed backup leaves the file untouched and exits 2.
  - --no-backup together with a strict flag is rejected (exit 1); legacy runs still accept it.
- Only FBX 7.1–7.5 and 7.7 are accepted, written back at the same version and encoding. Anything else gives UNSUPPORTED-FBX-VERSION and is skipped.
- A second run plans nothing and writes nothing, so the .bak is kept.
- -n previews without writing an FBX, backup or staging file.
- --inspect stays read-only. Only with a strict flag does it add each mesh's kind and layer slots; plain --inspect output is unchanged.
- .meta files are never touched.
- Any mesh error (STRICT-MESH-ERROR) or damaged channel (CHANNEL-DAMAGED) discards the scene before writing.
- In strict runs neither the per-file lines nor the summary suggest legacy flags.

**Combinations.** --remove-degenerate-polys and --remove-orphan-vertices combine with every strict mode; they run last, in a fixed order. Any strict flag plus any other legacy repair flag exits 1 before any file is opened, because those passes are not adapted to the strict modes' verified, version-preserving rewrite. Examples are --fill-missing-uv1, --strip-col-data, --rebuild-shading, --strip-tbn, --apply-materials-patch, --guess-textures and --convert-to-meters. --no-backup is rejected too. Allowed alongside: --detect-*, --classify-source, --debug-textures, --inspect, -n, -v, -r, -j, --report-file and --short-paths.

**Report rows.** Every row carries node='…' mesh='…' kind=render|col|shared.

| Row | Meaning |
|---|---|
| RENDER-CHANNELS-NORMALIZED | before/after inventories, the added and removed labels, and `uvnames` of added UVs |
| CHANNEL-DAMAGED | reason; an error, the file is not written |
| CHANNEL-AMBIGUOUS | reason; the mesh is untouched |
| SMOOTHING-RESTORED | groups (bits used, 0 when every face is faceted) and polygon count |
| SMOOTHING-UNREPRESENTABLE | reason and detail |
| COL-GEOMETRY-CLEANED | what was removed and how many materials were disconnected |
| COL-SHARED-SKIPPED, COL-DEFORMED-SKIPPED, COL-NOT-MESH-SKIPPED, SHARED-MESH-SKIPPED, RENDER-DEFORMED-SKIPPED | the mesh was skipped |
| MESH-ANOMALY | structural problems, reported only |
| STRICT-MESH-ERROR | an error; the file is not written |
| COL-MATERIALS-ORPHANED, UNSUPPORTED-FBX-VERSION | file-level rows |
| ERROR | file level: channel damaged or backup failed, file untouched |
| PATCHED | backup='…' |

An inventory such as `uv,col|uv|uv` lists layers in order. `!` marks damage, `*` a UV in another slot and `~order` an order mismatch.

```powershell
.\patch_fbx.exe -n -r -v --report-file strict.txt --normalize-render-channels --restore-missing-smoothing --clean-col-geometry "D:\Models"
.\patch_fbx.exe -r --normalize-render-channels "D:\Models"
.\patch_fbx.exe -r --restore-missing-smoothing "D:\Models"
.\patch_fbx.exe -r --clean-col-geometry --report-file col.md "D:\Models"
```

**Windows verification for 1.1.1:** MSVC 19.44 / FBX SDK 2020.3.9: all 3 CTest suites pass; the extracted ZIP passes 262 CLI integration checks on generated fixtures. The strict round trip changes FBX object UniqueIDs (34 of 34 in the fixture); ID stability is not guaranteed. The long-path case passes; the FBX 6.x rejection fixture is handwritten.

**Not verified:** Unity import/TexCoord mapping and sub-asset fileID stability, native 3ds Max smoothing, and every supported FBX version. The generated-fixture results do not establish production-asset compatibility. Unity mesh compression may requantize UVs after adding a channel; smoothing affects Normals=Calculate, not imported authored normals.

## Mesh cleanup

--remove-degenerate-polys and --remove-orphan-vertices look at every mesh once: render, _COL and meshes shared by both.

- Degenerate: fewer than 3 distinct control points, or zero area (every corner within the tolerance of the line through the two farthest corners). Tolerance = max(1e-6 × bounding-box diagonal, 8 × FLT_EPSILON × largest coordinate): it follows the mesh's size and units and keeps small well-shaped polygons. A repeated corner on a polygon that still spans an area is kept and reported (REPEATED-CORNER-POLYS).
- Orphans: control points no polygon uses. Removing polygons never renumbers control points; --remove-orphan-vertices drops the unused ones in order, including those removed polygons leave behind.
- A changed mesh is rebuilt in place (same mesh object, name and connections), every value is copied and read back; a failure leaves the file untouched (CLEANUP-ERROR).
- Skipped with a reason (CLEANUP-SKIPPED): deformed meshes, broken topology, unsupported or damaged layer elements, a cleanup that would leave no polygon.
- Order: strict modes, split, degenerate polygons, orphan points — whatever the flag order. A dry run shows exactly what a real run removes; a second run is a no-op.
- Rows: CLEANUP-MESH (polygonsRemoved, controlPointsRemoved, tolerance), CLEANUP-SKIPPED (degenerate, orphans, reason, detail), CLEANUP-ERROR, REPEATED-CORNER-POLYS.

```powershell
.\patch_fbx.exe -n -r -v --remove-degenerate-polys --remove-orphan-vertices --normalize-render-channels "D:\Models"
.\patch_fbx.exe -r --report-file cleanup.md --remove-degenerate-polys --remove-orphan-vertices --normalize-render-channels "D:\Models"
```

## Orphan points without a re-export

--remove-orphan-vertices saves the scene again through the FBX SDK, which rewrites the whole file. --prune-orphan-points is a separate opt-in mode that edits the binary file as bytes and never calls the SDK.

- Orphan: a control point no polygon of its own Mesh Geometry references. Unity's imported mesh, LODs and coinciding coordinates are not consulted.
- Edited: Vertices, PolygonVertexIndex (same polygons and corners in the same order, renumbered) and ByVertice / ByVertex layer arrays: normals, tangents, binormals (with W), UVs, colours, vertex creases. Direct: the removed points' tuples are dropped. IndexToDirect: their index entries are dropped; the value pool stays. Sizes and index ranges are checked first.
- Untouched: per-corner, per-polygon, per-edge and AllSame data, Edges, materials, objects, connections, properties and the content of every other record. The FBX version is kept; record offsets, array headers and footer padding are recomputed (FBX SDK and Blender footer layouts are both preserved).
- All or nothing per file: if one mesh with orphans (or a damaged index) fails a check, nothing is written; meshes that passed are listed as file-skipped. No fallback to an SDK re-export.
- Mesh skip reasons: bounds-change, deformed, unsupported-connection, invalid-polygon-index, unterminated-polygon, unsupported-layer-element, unsupported-mapping, unsupported-reference, unknown-layer-field, unknown-geometry-field, layer-size-mismatch, layer-index-out-of-range, non-finite-control-point, unsupported-array, would-empty-mesh, unreadable-geometric-rotation.
- File skip reasons: ascii-fbx, not-binary-fbx, unsupported-fbx-version (only 7.1–7.5 and 7.7), unknown-binary-layout, unknown-document-structure, selection-node-present, hard-linked-input, read-only-input, input-state-unknown, mesh-blocked.
- bounds-change compares the exact axis-aligned box of all control points with that of the used ones, in the geometry's frame and, for a node whose GeometricRotation is not a multiple of 90°, in the rotated frame too, with the node's GeometricScaling applied first. unreadable-geometric-rotation also covers a GeometricScaling that cannot be read or is not finite.
- Transaction: read once; build and verify in memory; write a temporary sibling, flush, read back, verify again; copy the original to a backup and compare it; re-read the input (must be unchanged); name the backup; open the input without sharing write access, compare it once more through that handle and replace it with one rename while it is held, so nothing another program writes in between is lost (an input open for writing elsewhere is an error). A failure before the rename removes the temporaries and leaves the input as it was. If the rename went through and only the check of the new file afterwards failed, the error says the file was replaced; the original is in the backup it names. .meta files are never opened.
- A backup is always kept; --no-backup and every other mode or repair flag are rejected (exit 1). -n, -v, -r, -j, --report-file and --short-paths apply as usual. A skipped file is exit 0; a failed write or verification is exit 2.
- Rows: PRUNE-MESH (removed, points, arrays), PRUNE-MESH-SKIPPED (orphans, points, reason, detail), PRUNE-FILE-SKIPPED (reason, detail), PRUNE-VERIFIED (object / connection / polygon / byte counts), PRUNE-ERROR.
- Limits: the replace is a rename (new file object; hard-linked and read-only inputs are skipped). It uses POSIX rename semantics (Windows 10, NTFS or ReFS); on a file system without them the run ends in an error and the input is unchanged. A convex collider whose hull, but not box, depends on an orphan is not detected. Degenerate polygons, duplicates, welding and UV repair are not part of this mode.

```powershell
.\patch_fbx.exe -n -v --prune-orphan-points --report-file prune.md -r "D:\Copies\Models"
.\patch_fbx.exe -v --prune-orphan-points -r "D:\Copies\Models"
```

## Zero-area triangles without a re-export

--remove-degenerate-polys uses a size-relative tolerance and re-saves through the FBX SDK. --remove-exact-zero-area-triangles is a separate opt-in mode that edits the binary file as bytes, like --prune-orphan-points.

- Removed: a polygon with exactly three corners whose (p1 - p0) x (p2 - p0) is zero in every component, evaluated exactly on the stored doubles. No epsilon; slivers stay. Quads and n-gons are never examined, split or triangulated. Kind: coincident (shared point or equal position) or collinear.
- Edited by dropping entries only: PolygonVertexIndex; ByPolygonVertex layers (Direct data and W lose the tuples, IndexToDirect loses index entries, the pool stays); ByPolygon layers (materials, smoothing, holes, polygon groups); Edges (renumbered; an edge only a removed triangle had is dropped) and ByEdge layers. Control points, Vertices and ByVertice layers are never touched, even for points left unused.
- Kept: order and values of the remaining polygons and corners, winding, objects, connections, transforms, materials, texture paths, the FBX version.
- All or nothing per file. Extra skip reasons: ambiguous-edge-remap, by-edge-without-edges, material-slot-emptied, coordinate-out-of-exact-range, computed-tangents-may-change (the triangle has a UV0 area that is not exactly zero and shares position, normal and UV0 with a remaining corner, so MikkTSpace tangents computed on import would change there); the --prune-orphan-points reasons (bounds-change for a point left unused outside the box of the points in use, deformed, unknown layer / field, would-empty-mesh, ascii-fbx, ...) apply too. No fallback to a re-export.
- Same transaction, backup and option rules as --prune-orphan-points; .meta files are never opened; a second run changes no byte.
- Rows: ZERO-AREA-MESH (removed, triangles, edgesRemoved, edgesMoved, pointsLeftUnused, arrays), ZERO-AREA-TRIANGLE (mesh, polygon, corner, points, kind), ZERO-AREA-MESH-SKIPPED, ZERO-AREA-FILE-SKIPPED, ZERO-AREA-VERIFIED, ZERO-AREA-ERROR.

```powershell
.\patch_fbx.exe -n -v --remove-exact-zero-area-triangles --report-file zero.md -r "D:\Copies\Models"
.\patch_fbx.exe -v --remove-exact-zero-area-triangles -r "D:\Copies\Models"
```

## Collider materials

- Collision manifest: UTF-8, `<fbx path> TAB <model name>` per line, `#` comments, BOM/CRLF allowed; the path matches by whole components from the end, case-insensitively. Confirmation per mesh: exactly one Mesh Model of that name, geometry used by no unlisted Model (reasons: collider-not-found, collider-name-ambiguous, collider-not-a-mesh, collider-geometry-unknown, collider-geometry-shared).
- --strip-collider-materials removes only: OO links Material → confirmed collider, the collider geometry's LayerElementMaterial and Layer entries naming it, Material objects no other Model uses (with their Texture OP links), the Definitions Material count and total. Kept: render materials and slots, Texture/Video objects and paths, other layers, geometry, transforms, global settings. Unity's built-in Default-Material is not affected.
- Skip reasons: no-collision-manifest-entry, collider-not-confirmed, collider-material-link-type, collider-material-has-other-links, unknown-material-layer, definitions-count-mismatch, and the --prune-orphan-points file reasons. Rows: COLMAT-UNBIND, COLMAT-MATERIAL, COLMAT-LAYER, COLMAT-COLLIDER, COLMAT-FILE-SKIPPED, COLMAT-VERIFIED, COLMAT-ERROR.
- With --remove-exact-zero-area-triangles the manifest exempts confirmed collision-only meshes from computed-tangents-may-change only; every other check stays.

```powershell
.\patch_fbx.exe -n -v --strip-collider-materials --collision-manifest D:\Audit\colliders.tsv --report-file colmat.md -r "D:\Copies\Assets"
.\patch_fbx.exe -v --strip-collider-materials --collision-manifest D:\Audit\colliders.tsv -r "D:\Copies\Assets"
.\patch_fbx.exe -v --remove-exact-zero-area-triangles --collision-manifest D:\Audit\colliders.tsv -r "D:\Copies\Assets"
```

### Generate a collision manifest in Unity

Extract the complete ZIP. From the folder containing `patch_fbx.exe` and `RunCollisionManifestAudit.ps1`, run this command with Unity Editor 6000.2.6f2 installed. Replace the paths with your project, an existing model folder and a work directory outside the project. Allow enough disk space for a physical copy of Assets, Packages and ProjectSettings.

```powershell
.\RunCollisionManifestAudit.ps1 -SourceProject 'D:\Game' -ModelFolders 'Assets/Models' -WorkDirectory 'D:\CollisionAudit'
```

On success the runner prints the path to `collision-manifest.tsv`. Review the exclusions in `audit-meshes.tsv` and their references in `audit-report.json` before passing the manifest to `--collision-manifest`. The default requires a MeshCollider reference and a `_COL` node name. A renderer, including a disabled one, excludes the mesh. The audit checks scenes, prefabs and imported package assets. It excludes models in Resources or assigned to AssetBundles and stops on binary scenes or prefabs. Runtime uses created by scripts still require project-specific review.

## ASCII to binary

A rewrite keeps the input's encoding: ASCII stays ASCII. --convert-ascii-to-binary is the opt-in exception and re-saves every ASCII FBX as binary through the FBX SDK.

- Trigger: the input is ASCII FBX. Binary inputs are not rewritten by this flag; other repair flags of the same run apply to both as usual.
- The flag adds no edit of its own, but it is an SDK re-save, not a byte-level edit: the file is written at the SDK's native FBX version (FBX 2020, 7.7), and object IDs, property order and the creator stamp are the SDK's.
- Check before publishing: the staged export is read back and must start with the binary FBX header, otherwise the file is left untouched (exit 2).
- Backup: .fbx.bak holds the ASCII original unless --no-backup. As in every legacy rewrite, a backup that cannot be created is a warning and the file is still converted. .meta files are never opened. A second run finds a binary file and does nothing.
- Output: -n prints "ASCII FBX (would convert to binary with --convert-ascii-to-binary)"; a real run with -v prints "converted from ASCII to binary FBX". Report row ASCII-ENCODING; summary line "ASCII files". Runs without the flag print and report what they did before.
- Rejected (exit 1) next to the strict modes, which keep the encoding and the FBX version, and next to --prune-orphan-points, which skips ASCII files (ascii-fbx). Convert first, then run those in a separate pass.

```powershell
.\patch_fbx.exe -n -v --convert-ascii-to-binary -r "D:\Copies\Models"
.\patch_fbx.exe -v --convert-ascii-to-binary -r "D:\Copies\Models"
.\patch_fbx.exe -n -v --prune-orphan-points -r "D:\Copies\Models"
```

## Internal arguments

The dispatcher also accepts three internal worker arguments: --child-mode STATS_PATH (one-file patch worker), --survey-mode STATS_PATH (read-only pool survey worker), and --load-material-pool PATH (load the dispatcher-generated pool). They are implementation protocols, not normal library-processing commands, and are not included in the builder.

## Channels, operation order and backups

UV0/UV1/UV2 are FBX indices 0/1/2, corresponding to Max map channels 1/2/3. Constant UV fill is not unwrapping. Collision suffixes _COL, _Collider and _Collision are case-insensitive and support numeric tails.

Flag order does not control repair order. The tool orders its own passes: axes before units and mesh patches; TBN stripping before baking; UV-based shading before the general rebuild. Use UV-based shading only when chart seams match intended hard edges.

A successful rewrite creates .fbx.bak, the original, which is never replaced: a later rewrite keeps its backup as .fbx.bak.2, .bak.3, ... and lists every version (UTC time, size, SHA-256, tool version) in .fbx.bak.manifest. Audits, -n and no-op repairs write nothing. --no-backup disables it for legacy repairs and is rejected with strict modes and with --prune-orphan-points. An FBX SDK re-save is not byte-identical to the input. Vertex colours outside [0, 1], which the SDK reader clamps on import, are read from the file and restored (COLOR-RANGE-RESTORED); if they cannot be verified a strict rewrite refuses the file and a legacy rewrite warns (COLOR-RANGE-UNVERIFIED).

Exit codes: 0 completed (findings alone are not failure), 1 invalid CLI/no eligible inputs, 2 at least one file failed.

Online builder: https://sasharx.github.io/fbx-patch/
