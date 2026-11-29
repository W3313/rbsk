---
name: roblox-3d-modeling
description: Blender to Roblox 3D pipeline for props, vehicles, buildings, pets and icons. Use when making, importing, fixing or reviewing any mesh for Roblox - MeshPart import, triangle and part budgets, naming and marker conventions, pivot and scale, SurfaceAppearance / PBR vs baked colour ramps, collision fidelity, NaN and degenerate geometry checks, round wheels resting on the ground, preview renders, and keeping designs original (no real logos or badges).
---

# Roblox 3D modeling: Blender -> Studio

Goal: models that read well on a phone, stay inside budget, import the same way every time, and can be rebuilt from
a script or a saved `.blend` instead of being fixed by hand in Studio.

## Ground rules

- **Units:** 1 stud = 0.28 m (character scale), so 1 m = 3.57 studs. Model in metres in Blender.
- **Don't trust importer scale or axes.** FBX from Blender can land 100x too big, 0.3x too small, or with up on -Z or
  -X, and it is not consistent between files. Get scale and orientation from markers (below) or from a known size.
- **Front and pivot:** pick one convention for the whole project and write it down. A good one: Blender +Y = the
  model's front = Studio `LookVector`, +Z = up, origin on the ground at the footprint centre. Pivot = ground centre,
  so `model:PivotTo(CFrame.lookAt(floorPoint, floorPoint + facing))` just works.
- **Rebuildable:** prefer a generator script (`blender -b --factory-startup --python build_x.py -- <out>`) or a kept
  `.blend` with modifiers. Deterministic: seeded randomness, so a rebuild gives the same model.
- **Original designs.** Recognisable shapes are fine; real logos, badges, wordmarks, plate text, brand emblems and
  copied trade dress are not. Use parody names in game. Delete badge geometry (often small islands at the front and
  rear centre, wheel hubs, fuel doors) and check close-ups. Licensed source models: CC0 / CC-BY only, keep a credits
  file, reject game rips (tell-tale material or node names from other games, duplicate uploads).

## Budgets

| Item | Target | Hard limit |
|---|---|---|
| One mesh (MeshPart) | under 8,000 tris | 20,000 tris (Roblox refuses larger meshes) |
| Small prop | under 4,000 tris total | |
| Hero prop / vehicle | 15k-40k tris split over parts | each part under 20k |
| Parts per model | as few as the materials need | every part is a draw call |
| Textures | 512 for small props, 1024 for heroes | phones run out of memory first |

- Fewer materials = more merging = fewer triangles and draw calls.
- Merge coplanar faces of the same material (in bmesh: `bm.normal_update()` first, or nothing merges), dissolve
  limited, then triangulate. Remove faces nobody can see (bottoms on the ground, interiors).
- Geometry must be watertight, have volume (no zero-thickness planes) and avoid n-gons (Roblox's mesh spec).

## Naming contract (what the Studio setup script relies on)

| In the FBX | Meaning |
|---|---|
| One empty per prop, named after it (`Crate`) | becomes one `Model` |
| One mesh per material under it: `Name_HEX[_N][_Tnn]` (`Wood_8B5A2B`, `Glow_FFE08A_N`, `Glass_BFE8FF_T40`) | part colour from the hex, `N` = Neon, `Tnn` = nn % transparent; the part is renamed to `Name` |
| `AxisOrigin`, `AxisUp`, `AxisNose` marker cubes, 1 m apart | origin, up and front; scale = marker distance in studs / 1 m; markers are deleted after setup |

The setup script (run in the Edit command bar after import) paints, scales, orients, sets collisions and moves each
prop to its template folder. Core of it:

```lua
local STUDS_PER_METER = 1 / 0.28
local function placeByMarkers(model: Model, target: CFrame)
	model.PrimaryPart = nil -- a PrimaryPart drags the importer's rotation into the pivot
	local m = {}
	for _, p in model:GetDescendants() do
		if p:IsA("BasePart") and p.Name:match("^Axis") then m[p.Name:gsub("%.%d+$", "")] = p end
	end
	assert(m.AxisOrigin and m.AxisUp and m.AxisNose, model.Name .. ": missing Axis markers")
	local d = (m.AxisUp.Position - m.AxisOrigin.Position).Magnitude
	model:ScaleTo(model:GetScale() * STUDS_PER_METER / d) -- ScaleTo is absolute: multiply by GetScale()
	local o = m.AxisOrigin.Position
	local from = CFrame.fromMatrix(o, (m.AxisNose.Position - o).Unit, (m.AxisUp.Position - o).Unit)
	local move = target * from:Inverse()
	for _, p in model:GetDescendants() do
		if p:IsA("BasePart") then p.CFrame = move * p.CFrame end
	end
	for _, mk in m do mk:Destroy() end
	model.WorldPivot = target
end
```

Size things by bounding box, not by scale: `m:ScaleTo(m:GetScale() * wanted / longestSide)`.

## Getting it into Studio

1. **Export** FBX (metres). Embed textures if the upload path takes a single file.
2. **Pre-flight checks** (script them, run every export):
   - NaN / inf vertex coordinates: a single NaN vertex has crashed Studio's importer. Common source: `x ** p` on a
     tiny negative number; clamp with `max(0.0, x)` first.
   - Degenerate faces (zero area), loose vertices, flipped normals, non-manifold edges.
   - Re-import the FBX in a background Blender: parts and markers are all there.
   ```python
   import bpy, math
   bad = [(o.name, i) for o in bpy.data.objects if o.type == 'MESH'
          for i, v in enumerate(o.data.vertices) if not all(math.isfinite(c) for c in v.co)]
   print("NaN/inf vertices:", bad)  # must print []
   ```
3. **Upload:** Studio Import 3D, or the Open Cloud Assets API (see `roblox-open-cloud`). Upload as the owner of the
   experience: a group game needs group-owned assets. An API-uploaded model can arrive as a package: delete the
   `PackageLink` so the template is a plain copy.
4. **Setup script** (above) in Edit mode, then save the templates in `ServerStorage` (server-only) or
   `ReplicatedStorage` (clients clone them, e.g. ViewportFrame icons).
5. **Place with code**, from a re-runnable builder (`template:Clone():PivotTo(cf)`), not by hand only.

## Surfaces: pick one per model

| Approach | When | Notes |
|---|---|---|
| Part colour per material (no texture) | stylised / voxel / toon | cheapest, recolourable at runtime by part name |
| Baked colour ramp / palette atlas | stylised with gradients, many colours in one material | one small texture, UV islands placed on swatches, one draw call |
| `SurfaceAppearance` (PBR: ColorMap, NormalMap, MetalnessMap, RoughnessMap) | realistic vehicles, hero props | memory heavy on phones; keep maps 1024 or less |
| Recolourable paint | car paint, team colours | a white / light grey ColorMap tinted by the part `Color`, or `AlphaMode = Overlay` so `Color` shows through transparent areas |

Glass: a separate part with `Transparency`, few triangles. Headlights: a separate part, so they can glow (Neon).

## Collision and physics

- Decor: `CanCollide = false`, `CanTouch = false`, `CanQuery = false`, `CollisionFidelity = Box`.
- Things players stand on or bump: `Box` or `Hull`. Use `PreciseConvexDecomposition` only when the shape truly needs
  it (it costs memory and physics time).
- Anchor static props. `CastShadow = false` on tiny parts. `Massless` for welded tool parts.

## Vehicles: wheels and stance

- Wheels are round: 24-32 segments around the tyre. Check an orthographic side view; a hexagon reads at once.
- All four wheels touch the ground: the lowest tyre point sits exactly at the model's ground plane (origin height).
  No floating, no sinking. Check front and side ortho views.
- Wheel arches clear the tyres; tyres don't clip the body when parked.
- Split parts by role: Paint, Body, Wheels, Interior, Lights, Glass, each with its own budget.
- Underbody: trim floor pans that stick out past tapered bumpers.

## Preview renders and review

- Render a contact sheet of every model (front, side, top, and one review angle) before importing. Fix silhouettes
  and colours there; it costs seconds instead of an import round trip.
- Look at it at phone distance (small), not only full screen.
- **UI icons are rendered flat and face-on** (straight front or straight side camera), never a 3/4 tilt, unless the
  owner asks for an angle. See `roblox-ui-ux`.
- After import, screenshot the model in Studio next to a character for scale.

## Traps (all seen in real projects)

| Trap | Fix |
|---|---|
| Importer reads scale / up axis differently per file | marker-based setup, never a constant |
| Model moved but parts rotated oddly | set `PrimaryPart = nil` before moving parts |
| `ScaleTo(2)` shrank a model | `ScaleTo` is absolute: `ScaleTo(GetScale() * 2)` |
| Unions built by a script in Edit showed in Studio, invisible on live servers | use imported MeshParts for anything players see; verify in a live test server |
| ViewportFrame icon hidden behind its card | ScreenGui `ZIndexBehavior = Sibling` |
| A logo survived on a hub cap or fuel door | close-up renders of wheels, rear and grille before upload |
| Mesh over 20k tris rejected | split by material / median, or decimate |
| One triangle-heavy prop per plot multiplies with players | budget per plot x max players; see `roblox-performance` |

## Checklist

- [ ] Generator or `.blend` saved; rebuild gives the same model
- [ ] Triangles per part under 8k (hard 20k), prop total within budget
- [ ] NaN / degenerate / normals check prints clean
- [ ] Naming contract and markers present; setup script ran without asserts
- [ ] Pivot at ground centre, front = LookVector, size checked next to a character
- [ ] Collisions set by role; static parts anchored
- [ ] Wheels round and on the ground (ortho views)
- [ ] No real logos, badges, wordmarks or plate text; licence and credits recorded
- [ ] Contact sheet reviewed; icons flat and face-on
- [ ] Assets owned by the experience owner (group game = group assets); PackageLink removed
