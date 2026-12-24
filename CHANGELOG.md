# Changelog

Changes to this mirror of the Onshape FeatureScript Standard Library, newest first. Each library entry covers
one sync from the Onshape std document (see `_export_manifest.json`). Most files in every sync change only their
`FeatureScript <N>;` header and `import(... version : "<N>.0")` lines, so the entries below list only the real
changes. The `V<N>_*` names are the new `FeatureScriptVersionNumber` values in `featurescriptversionnumber.gen.fs`.

## 3149 (2026-12-24)

Exported from the document's **workspace**, not a named version, so `versionName` in `_export_manifest.json` is
`null`. File headers and imports say `3149`. 153 `.fs` files changed, 1 added, none removed.

New version numbers, V3143 to V3149: `ASSIGNMENT_TARGET_EXPRESSIONS`, `UNIFORM_SCALE_CHECK`,
`SPLIT_DISAMBIGUATION`, `MATERIAL_BUGS`, `MBD_ANGULAR_DIMENSIONS`, `CHECK_PART_SECOND_CLASS_TOPOLS`,
`MATERIAL_LIBRARY_REFERENCE`. No other library file refers to these yet.

### Added
- **New module `tessellationquality.gen.fs`**: `TessellationQuality` enum (`AUTO`, `COARSE`, `MEDIUM`, `FINE`,
  `VERY_FINE`), re-exported by `properties.fs`.
- **Tessellation quality property** (`propertytype.gen.fs`, `properties.fs`): `setProperty` and `getProperty`
  support the new `PropertyType.TESSELLATION_QUALITY`, with a `TessellationQuality` value. It can't be set as a
  `CUSTOM` property.
- **Material variables** (`variable.fs`): variables of type "Other" get a second choice, "Any" or "Material" (new
  `OtherVariableType` enum), in both the Variable feature and variable studios. A material variable holds a
  `Material`, displays its name, and fails with "Select material." when none is selected.
- **Materials** (`properties.fs`): new `MaterialParameter` type for material parameters, and `Material` accepts
  the optional fields `materialId`, `libraryName` (both strings) and `libraryReference`.
- **Parameter libraries** (`configurationInfo.fs`): internal `ParameterLibraryElementInfo` and
  `ParameterLibrarySelection` types describe the selected library element to editing logic, which can change the
  selected configuration.
- `curvetype.gen.fs`: `CurveType.INTERSECTION` and `CurveType.CONIC`.
- `surfacetype.gen.fs`: `SurfaceType.OFFSET`.
- `errorstringenum.gen.fs`: `MATERIAL_VARIABLE_NOT_MATERIAL`, `SELECT_MATERIAL_DATA`,
  `IMPORT_STUDIO_TRANSLATION_REQUEST_UNAVAILABLE`, `IMPORT_STUDIO_INTERMEDIATE_UNAVAILABLE`.

### Changed
- `variabletype.gen.fs`: `VariableType.ANY` is now labeled "Other" instead of "Any". The enum value is the same.
- **Fillet manipulator** (`edgeBlendCommon.fs` `onFilletControlManipulatorChange`): new required
  `nonCircularRadiusFieldName` parameter before `widthFieldName`. Code that calls this function must be updated.
- **Sweep** (`sweep.fs` `sweepEditLogic`): removed the unused `isCreating` parameter.
- `errorstringenum.gen.fs`: `MATERIAL_ASSIGNMENT_REQUIRED_FOR_SIMULATION` now says only non-fixed components need a
  material.

### Fixed
- **Sheet metal corner break** (`sheetMetalCornerBreak.fs`): dragging the fillet manipulator with a
  non-circular cross section now updates the feature's `radius` parameter. It used to write to
  `nonCircularRadius`, which this feature doesn't have.

## 3132 (2026-11-29)

Exported from the document's **workspace**, not a named version, so `versionName` in `_export_manifest.json` is
`null`. File headers and imports say `3132`. 151 files changed, no files added or removed.

New version numbers, V3123 to V3132: `DCM_VERSION_77_5_11`, `UPDATE_MBD_ANGULAR_DIMENSION`,
`SUPPORT_HOLES_ON_FORMS_ALPHA`, `NOT_CONVERTIBLE_TO_EXPRESSION`, `BOOLEAN_EDGE_MATCHING`,
`PATTERN_COLLAPSED_WALLS`, `BOOLEAN_KEEP_TOOLS_COPY_RECORDS`, `ROUTING_CURVE_POINT_OVERLAP_FEEDBACK`,
`THIN_FEATURE_SKETCH_DIMENSION_FACES`, `COSMETIC_ENUM_DEFAULT_ALWAYS_VISIBLE`.

### Added
- **Routing curve** (`routingCurve.fs`): "Previous" and "Next" buttons step through points in single-point edit
  mode. From V3130, the points manipulator flags points that overlap or nearly overlap.
- **Manipulators** (`manipulator.fs` `pointsManipulator`): optional `omittedPoint` and `highlightCloseNeighbors`
  fields.
- **Thin extrude** (`extrude.fs`, `tolerance.fs` `registerThinWallSketchDimensions`, `feature.fs`
  `setThinWallOneSided`): tells the annotation manager whether a thin wall is one-sided, so toleranced sketch
  dimensions across the wall attach to the right faces (V3131).
- **Sheet metal pattern** (`sheetMetalPattern.fs`): collapsed-wall attributes are reapplied to patterned edges
  (V3128).
- `uihint.gen.fs`: `UIHint.NOT_CONVERTIBLE_TO_EXPRESSION` (internal) hides "Convert to expression" for a
  parameter.
- `errorstringenum.gen.fs`: `ASSEMBLY_COSMETIC_CONFIG_NOT_AT_DEFAULT`, `FGS_SOLID_MESH_WITH_BOUNDARY_EDGES`.

### Changed
- `configurationInfo.fs`: removed the internal `ParameterLibraryInfo` type, plus the `selectedElementId` and
  `selectedConfiguration` fields of `TabLibraryInfo` and `name` of `TabInfo`, all added in 3112.

### Fixed
- **Hole** (`hole.fs` `displayToolErrorEntities`): with "Start from selected plane", the error preview tool now
  starts on the selected plane.
- `holetables.gen.fs`: ANSI tapped hole table, 7/8" size: tap drill changed from 0.7812 in to 0.8125 in (and the
  "None" hole diameter with it).

## 3112.0 (2026-10-30)

Synced from 3083.0 directly, skipping 3095. 152 files changed.

New version numbers, V3092 to V3112: `MULTIPLE_PLANES_SECTION_SUPPORT`, `LOFT_SINGLE_PROFILE`,
`SWEEP_EXTEND_PATH_PRESERVES_OPERATION_TYPE`, `LARGE_INTEGER_LITERALS`, `HOLE_NO_INNER_LOOPS`,
`MASS_OVERRIDE_FIX`, `FIX_BOOLEAN_ERROR_DISPLAY`, `SM_SPLIT_BODY_RECORDS`, `FIX_FRAME_TRIM_BUG`,
`REVOLVE_PER_PROFILE_CAP_DATA`, `GTOL_ALLOW_MATERIAL_PROJ_COMBO`, `ADD_FAULT_TYPES`, `MATERIAL_AS_PARAMETER`.

### Added
- **New module `configurationInfo.fs`**: `ConfigurationInfo` and related types, passed to library validation
  functions and editing logic for parameter libraries.
- **Tag** (`tag.fs`): new `TagPurpose.STANDARD_CONTENT` tags one solid or composite part as standard content for
  a custom standard content library. It fails on feature patterns, parts already tagged, and consumed parts, and
  reports info when a composite has more than 50 constituents.
- **Library validation** (`libraryValidation.fs`): `libraryVerify` helper, and validators can now take an optional
  `ConfigurationInfo`.
- **Sheet metal formed library validation** (`sheetMetalFormedLibraryValidation.fs`): `validate` now takes a
  `ConfigurationInfo`. It requires a `thickness` length parameter covering 0.00002 m to 1 m, and its messages are
  now localizable resource keys.
- **Manipulators** (`manipulator.fs`): internal `revertLibraryDrivenParameters` undoes editing-logic changes to
  parameters that a parameter library drives.
- **Tables** (`table.fs`): optional `titleSuffix`, which stays visible when the title is cut off in a narrow pane,
  via a new `table(title, columns, rows, entities, titleSuffix)` overload.
- **Routing curve** (`routingCurve.fs`): a `#curveLength` at the end of the feature name goes into the cutlist
  table's `titleSuffix`, so the length stays visible.
- **PCB** (`pcbStart.fs`, `sheetMetalUtils.fs`): "Default bend K Factor" parameter, bounded by the new
  `PCB_K_FACTOR_BOUNDS` (0 to 1, default 0).
- `constrainttype.gen.fs`: `ConstraintType.EQUAL_CURVATURE_G3` for the sketch flow constraint.
- `faulttype.gen.fs`: about 30 new geometry and mesh fault types (`MESH_SELF_INT`, `FACE_SELF_INT`,
  `TOPOL_NOT_G1`, …) (V3111).
- `errorstringenum.gen.fs`: errors for the flow constraint (`SKETCH_EQUAL_FLOW_*`) and standard content tagging.

### Changed
- **Sheet metal** (`sheetMetalJoint.fs`): the K-factor lower bound went from -1.5 to -1000.
- **Boolean heuristics** (`booleanHeuristics.fs`): toggling a sweep's "Extend to full path" no longer changes the
  operation type (V3094).
- Reworded some simulation and flex PCB error messages in `errorstringenum.gen.fs`.
- `faulttype.gen.fs`: one existing fault was relabeled "Open or non-periodic curve on ring edge".

### Fixed
- **Revolve** (`revolve.fs`): dimension data is now captured per profile, so revolves with several profiles keep
  their witness lines on every instance (V3109).
- **Hole** (`hole.fs`): blind holes with a depth limit and no bound now check targets with a blind probe tool and
  `evCollision`, not a through-hole raycast.

## 3083.0 (2026-09-22)

First export: 280 files (about 170 hand-written modules and 100 generated enums), plus `LICENSE`, the std
README and `_export_manifest.json`.

## Repository

Changes to the files this repo owns (`README.md`, `AGENTS.md`, `CLAUDE.md`, `.devin/wiki.json`,
`CHANGELOG.md`). Library files are never edited by hand.

- **2026-11-29**: Added `CHANGELOG.md`.
- **2026-10-30**: Added `configurationInfo.fs` to the DeepWiki structure.
- **2026-09-27**: Added `AGENTS.md`, `CLAUDE.md` and the DeepWiki page structure in `.devin/wiki.json`.
- **2026-09-22**: Added the README with a link to the FeatureScript manual.
