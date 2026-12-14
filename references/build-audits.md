# Vehicle-only build method and audits

The general method (build layout, see-through / z-fight / floating / texel / faceting audits, hidden-face strip, LODs,
file size, pipe routing) is in `fivem-prop-workflow`, `references/model-audits.md`. This file adds what only vehicles
need.

## Vehicle audits

| Audit | How | Typical finds |
|---|---|---|
| See-through, vehicle points | Cast from the seats, the load area and a ring round the car, also with doors and bonnet posed open. | Open hems where a grille used to be; lamp chrome through open pillars |
| Poke-in | A ray from each mod vertex to an interior point; unobstructed = seen from inside. | Roof parts through a thin skin: conform feet and bases to the surface |
| Mod clash | Intersecting triangles for every pair of mods in different slots. Extras count as their own slots: an extra can be on with any mod. | Accept bolted-through mounts after looking; fix the rest |
| Mod vs body | Intersecting triangles between each mod or extra and the chassis + wheels, named by the body material hit; skip faces lying flat on the floor. | Hoops in a roof's corner radius (take the roof minimum across the bar, not at x = 0), ribs and lashing eyes, shocks through the floor |
| Poke-out, low band | Rays at the sides low down that flag only load-area materials. | Linings placed against the chassis that miss a separate bumper |
| Mirror twins | Exterior parts with no mirrored twin. | Single-side parts left from an RHD source |
| Stock under mod | Show each mod with its `turnOffBones` (and their child bones) hidden, as the game does. | Stock bumper rendering through a replacement |

## Vehicle LODs

- Near-only parts (engine bay, cab detail, cargo extras) stop at MEDIUM; everything else needs every level.
- Mark the shell with doors closed and glass not blocking. LOW keeps shell + margin and no shuts or inner door
  structure, like vanilla. VERYLOW is one hull on `chassis`, lamps a quad each (main skill, Model files and LODs).
- Lamps and glass decimate whole on their own ratios; base glass stays whole for the shatter windows.
- Wheels: HIGH ~0.4 of the `_hi` wheel; no VERYLOW (the body's wheel blocks stand in).
- Thin black seams (roof / step seals, ~1 cm) come out of aggressive decimation (LOW) as 5 cm wedges that read as spikes
  from a distance. When the triangle cap is tight, repaint the long thin black faces in body colour (same triangles)
  instead of adding any; look at LOW from the roof step before shipping.

## Mod kit from code

- One catalogue row per part: (id, VMT slot, slot label, item label, attach bone, builder, stock bones to hide, linked
  parts). The build exports each part as `<car>_<id>.yft`, rewrites carcols `visibleMods` and `slotNames`, and writes
  the client `AddTextEntry` block from the same table, so labels can't drift.
- A builder returns its meshes, plus any extra bones in the part's own skeleton (exhaust smoke points).
- Geometry-less bones (sockets for generic parts, such as a plate surround) come from a socket table: name, parent,
  matrix.
- Place parts from the real surface: take a bumper face from the bumper's vertices, because rays at intake height fall
  through the openings.

## Body pressings (recesses, swage lines)

- Build the section from arcs, not a smoothstep: a straight draw wall between a small convex radius off the skin and a
  larger concave one onto the floor, one ring per arc facet. A smoothstep leaves a steep last facet whose smooth normal
  bleeds the wall into the floor as a shaded band.
- Rings are the outline offset at each profile step, same point count, joined by quads. Triangulate only the flat
  floor and the rim strip.
- Near pillars and corners the skin is not a pure extrusion: give each first-ring point a correction (real skin minus
  extruded section), interpolated where the old geometry can't be read.
