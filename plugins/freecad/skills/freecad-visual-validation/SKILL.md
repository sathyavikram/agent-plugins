---
name: freecad-visual-validation
description: >
  FreeCAD Visual Validation — instructions for rendering all required views of a part or
  assembly, analysing each image, and returning a structured pass/fail report.
  Updated for server v3 which splits functionality into 4 focused tools: render_freecad_script,
  inspect_freecad_assembly, section_freecad_model, and check_interference.
---

# Skill: FreeCAD Visual Validation (v3)

Validates a FreeCAD part or assembly visually and analytically.
Determine mode from the script filename: `assembly.py` → assembly; part scripts (`<part_name>.py`) → per-part.

---

## Tools (v3)

The MCP server has 4 focused tools, registered under the `freecad` server name:

### 1. `render_freecad_script`
Execute a FreeCAD Python script and return rendered PNG image(s) with geometry metadata. Use this for standard rendering, camera controls, custom angles, and multi-view bursts.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `script_path` | string | **required** | Absolute or `~`-relative path to a FreeCAD Python (`.py`) file. |
| `render_views` | string[] | — | Render multiple preset views in one call — returns a labelled PNG per view. Example: `["Isometric","Front","Top","Right"]`. When set, `view_angle` and `elevation`/`azimuth` are ignored. |
| `view_angle` | string | `Isometric` | Single preset: `Top`, `Bottom`, `Front`, `Back`, `Left`, `Right`, `Isometric`. |
| `elevation` | number | — | Custom camera elevation in degrees (-90 to 90). |
| `azimuth` | number | — | Custom camera azimuth in degrees (0–360). |
| `zoom` | number | `1.0` | `1.0` = fit-all, `2.0` = 2× closer, `0.5` = 2× farther. |
| `width` | integer | `1600` | Output image width in pixels. |
| `height` | integer | `1200` | Output image height in pixels. |
| `background` | string | `#0d1117` | Background hex colour (e.g. `#ffffff`). |

### 2. `inspect_freecad_assembly`
Visually inspect a FreeCAD assembly or multi-body part. Use to explode parts, highlight specific parts, focus on a single part, or draw dimension labels.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `script_path` | string | **required** | Absolute path to the FreeCAD Python script. |
| `view_angle` | string | `Isometric` | Camera preset. |
| `zoom` | number | `1.0` | Zoom factor. |
| `explode_factor` | number | `0.0` | Displace parts outward. `0.0` = normal, `1.0` = moderate, `2.0` = wide. |
| `highlight_objects` | string[] | — | Render these objects at full opacity; all others dimmed. |
| `focus_object` | string | — | Render only this object, zoomed to fit. |
| `show_dimensions` | boolean | `false` | Draw overall W × D × H in mm at the corner and centroid labels. |

### 3. `section_freecad_model`
Render diagnostic views of a FreeCAD model: cross-section cuts, wireframe, surface normal map, curvature heat-map, and orientation checks.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `script_path` | string | **required** | Absolute path to the FreeCAD Python script. |
| `view_angle` | string | `Isometric` | Camera preset. |
| `zoom` | number | `1.0` | Zoom factor. |
| `section_plane` | string or object | — | Clip model. `"XY"`, `"XZ"`, `"YZ"`, or `{"normal":[nx,ny,nz],"origin":[ox,oy,oz]}`. |
| `section_offset` | number | `0.5` | Cut position along the bounding box (0.0–1.0). |
| `render_mode` | string | `shaded` | `shaded`, `wireframe`, `shaded+wireframe`, `normals`, or `curvature`. |
| `orientation_check` | boolean | `false` | Return orientation details in metadata (`dimensions_mm`, `center_of_mass`, `estimated_print_face`). |

### 4. `check_interference`
Compute the Boolean intersection volume (mm³) between named object pairs. No image produced.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `script_path` | string | ✅ | Absolute path to the FreeCAD Python script. |
| `pairs` | `[[str, str]]` | ✅ | Object label pairs to check. Example: `[["Body","Body001"]]` |

---

## Per-part validation — required calls

Run for every part script (`<part_name>.py`) after creation or modification:

### Step 1 — Multi-view burst (using `render_freecad_script`)
```json
{
  "script_path": "...",
  "render_views": ["Isometric", "Front", "Top", "Right"],
  "zoom": 1.0
}
```
Checks: overall shape, proportions, front/top/side profiles, wall thickness.

### Step 2 — Orientation & dimensions check (using `inspect_freecad_assembly` and `section_freecad_model`)
- To view overall bounding box dimensions (W × D × H) and centroid labels:
  Use `inspect_freecad_assembly`:
  ```json
  {
    "script_path": "...",
    "view_angle": "Isometric",
    "show_dimensions": true
  }
  ```
- To perform print orientation check (estimated print face, center of mass, aspect ratios):
  Use `section_freecad_model`:
  ```json
  {
    "script_path": "...",
    "view_angle": "Isometric",
    "orientation_check": true
  }
  ```

### Step 3 — Detail close-up (using `render_freecad_script` for complex features only: threads, snap tabs, knuckles)
```json
{
  "script_path": "...",
  "azimuth": 45,
  "elevation": 30,
  "zoom": 3.0
}
```
Plus opposite side:
```json
{
  "script_path": "...",
  "azimuth": 225,
  "elevation": 20,
  "zoom": 3.0
}
```

### Step 4 — Cross-section (using `section_freecad_model` for internal features: bores, threads, snap depth)
```json
{
  "script_path": "...",
  "section_plane": "XZ",
  "section_offset": 0.5,
  "zoom": 1.5
}
```

### Step 5 — Wireframe (using `section_freecad_model` for topology / mesh quality)
```json
{
  "script_path": "...",
  "view_angle": "Isometric",
  "render_mode": "wireframe"
}
```

---

## Assembly validation — required calls

### Step 1 — Full multi-view burst (using `render_freecad_script`)
```json
{
  "script_path": "assembly.py",
  "render_views": ["Isometric", "Front", "Top", "Right", "Back"],
  "zoom": 1.0
}
```
From the response **metadata**, read:
- `touching_pairs` — which parts are mated/touching
- `joints` — declared joints parsed from `# @joint` comments
- `shape_info[].centroid` — detect misaligned parts
- `shape_info[].color_rgb` — verify distinct colours (same colour = missing ShapeColor)

### Step 2 — Exploded view & dimensions (using `inspect_freecad_assembly`)
```json
{
  "script_path": "assembly.py",
  "view_angle": "Isometric",
  "explode_factor": 1.2,
  "show_dimensions": true
}
```
Confirms every part is present and correctly shaped when separated, with W × D × H dimensions.

### Step 3 — Highlight each joint interface (using `inspect_freecad_assembly`)
For every pair in `touching_pairs`:
```json
{
  "script_path": "assembly.py",
  "highlight_objects": ["BodyA", "BodyB"],
  "view_angle": "Isometric",
  "zoom": 2.0
}
```

### Step 4 — Interference check (using `check_interference` on all `touching_pairs`)
```json
{
  "script_path": "assembly.py",
  "pairs": [["BodyA", "BodyB"], ["BodyA", "BodyC"]]
}
```
`overlap_volume_mm3 > 0.001` on a clearance joint = ❌ design error.

### Step 5 — Focus per suspect part (using `inspect_freecad_assembly`)
If any part looks wrong in the multi-view burst:
```json
{
  "script_path": "assembly.py",
  "focus_object": "BodyA",
  "zoom": 1.2,
  "show_dimensions": true
}
```

### Step 6 — Cross-section at primary joint (using `section_freecad_model`)
```json
{
  "script_path": "assembly.py",
  "section_plane": "XZ",
  "section_offset": 0.5,
  "zoom": 1.5
}
```
Reveals thread engagement, snap-lock depth, bore alignment.

---

## What to check in every image

- **No floating geometry** — every part at its intended position.
- **No unexpected intersections** — use `check_interference`; do not rely on visual only.
- **Correct proportions** — if `spec/reference-images/` exist, silhouette must match.
- **Wall thickness visible** — distinct surfaces, not paper-thin slivers.
- **Features present** — holes, ribs, grooves, tabs, knuckles correctly placed.
- **Assembly completeness** — all parts from `assembly.py` visible; none missing.
- **Colour coding** — each part distinct colour; same-colour adjacent parts → missing `ShapeColor`.
- **Dimension labels correct** — W×D×H from `show_dimensions` must match design spec.
- **Touching pairs complete** — all intended joints appear in `metadata.touching_pairs`.
- **Joints declared** — if `# @joint` DSL is used, all declared joints must appear in `metadata.joints`.
- **Orientation** — `estimated_print_face` makes sense for the part's intended orientation.

---

## Output format

```
VISUAL VALIDATION REPORT
Script: <script_path>
Type: Part | Assembly

PASS / FAIL

Checks:
  [ ] No floating geometry
  [ ] No unexpected intersections
  [ ] Correct proportions
  [ ] Wall thickness visible
  [ ] Features present
  [ ] Assembly completeness
  [ ] Colour coding
  [ ] Dimension labels correct
  [ ] Touching pairs complete
  [ ] Interference clear (from check_interference)

Defects:
  1. <view / call #> — <what was observed> — <file and line to fix>

Next steps:
  - <fix instruction>
```

**Rendered Images** (output as normal Markdown *outside* any code block so links are clickable):
- [<view / step name>](file:///absolute/path/to/image.png)

Always include clickable `file://` links to all rendered images produced during validation outside of code blocks so the user can click and inspect them directly.
If all checks pass: `PASS` and `All checks passed. No defects found.`
If any check fails: `FAIL`, list every defect, stop to resolve.

---

## Joint annotation DSL (Enhancement 10)

Add structured comments to any FreeCAD script to declare joints.
The renderer parses them and returns them in `metadata.joints`.

```python
# @joint BodyA.Face3 -> BodyB.Face1  type=sliding  clearance=0.2mm
# @joint BodyA.Face5 -> BodyC.Face1  type=press
# @constraint BodyA  coaxial  BodyB  axis=Z
```

Validation step: verify every `metadata.joints` entry has a corresponding `touching_pairs` entry.
Mismatch → declared joint is not geometrically mated.
