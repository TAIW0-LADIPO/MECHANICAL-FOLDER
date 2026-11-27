# Development handoff — CAD-001

Checkpoint: Step 10.28.4.9 — audit existing TechDraw datum balloons A and B.
Software used: FreeCAD 1.1.4, MBD Workbench v0.1.0 (installed on Windows).
Native file: CAD-001_Bearing_Housin.FCStd (not yet uploaded).

## Resume on Mac
Install a compatible FreeCAD version and MBD Workbench via Addon Manager. Clone the repository, then open the native file from CAD/ once it has been uploaded. Pull before editing and commit/push saved changes before switching computers; avoid concurrent edits to the binary model.

```sh
git clone https://github.com/TAIW0-LADIPO/MECHANICAL-FOLDER.git
cd MECHANICAL-FOLDER/CAD-001_Bearing_Housing
```

## Completed
Parametric model, robustness checks, C45 material assignment, A3 engineering drawing, dimensional and surface-finish annotations. Three semantic datums A (Face16), B (Face25), C (Face7); two datum systems A-B and A-B-C. Seven FCFs: flatness 0.05 on Face16; axis perpendicularity Ø0.05 to A on Face25; shoulder perpendicularity 0.05 to B on Face23; position Ø0.20 to A-B-C on each of Face19, Face20, Face15 and Face18. User reported zero PMI validation issues and satisfactory visual inspection after temporary display corrections.

## Next action
Open TechDraw. Inspect existing balloons: Balloon (DAT01_Mounting_Face_A), Balloon001 (DAT02_Bearing_Axis_B). Datum B's filled triangle orientation and alignment with the Ø52 H7 dimension remain unresolved. Do not create duplicate balloons.

```python
doc = App.ActiveDocument
for b in (doc.Balloon, doc.Balloon001):
    print(b.Label, b.SourceView.Label, b.EndType, b.BubbleShape)
    print(b.X, b.Y, b.OriginX, b.OriginY, b.Rotation, b.KinkLength)
```

## Remaining work
- Correct drawing datum symbols A/B and add C, geometric tolerance callouts and basic dimensions.
- Resolve ISO/ASME conventions and justify tolerances and assembly fit.
- MBD runtime fixes for tolerance unit formatting and planar leader anchors disappear at restart; permanent work belongs in separate plugin development project. Windows toolbar/workbench customisations are not part of the model.
- Verify drawing presentation, AP242 export/reimport, and PDF export.
- Review before publishing or manufacturing.

Repository is public; do not upload confidential or unfinished native files unless publication is intended.
