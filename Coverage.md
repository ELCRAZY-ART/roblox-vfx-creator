# Place1 · read-only coverage audit

Place 78302726338561, universe 10797400421. All 13,948 collection entries in G006–G136 matched the earlier snapshot by root, sibling-index path, class and name. The hierarchy includes other roots for context. The stored settings and layout dimensions come from the original scan. Reference properties were rechecked in Edit mode. No source, runtime or asset-delivery test was performed.

## Count rules

The 7,863 primary references (1,669 distinct numeric IDs) remain unchanged. Adding two property slots per ParticleEmitter gives 10,267 numeric references, 1,673 distinct IDs and 1,384 IDs referenced more than once. A reference indicates a stored value only. It does not establish authorship, access, loading or visible use. Repeated models remain separate. Object keys distinguish identically named siblings. A script can generate references dynamically and could change these findings at runtime.

| Particle field | Stored numeric ID | Occurrences |
|---|---|---:|
| DetailContent | 114817445425875 | 1,196 |
| DetailContent | 122825750317644 | 6 |
| WarpContent | 136564188360271 | 1,196 |
| WarpContent | 109051681185542 | 6 |

Both six-entry sets are on G134 Barrage. A further read was declined, so DetailEnabled, WarpEnabled, secondary layer settings and live world direction were not verified. No conclusion about visible secondary layers follows from these IDs.

## Coverage and omissions

- All 5,635 nonempty TextureContent fields matched existing references across 1,202 emitters, 30 beams, two trails, 4,397 decals and four mesh textures. MeshContent, ColorMap, ColorMapContent and AudioContent were also checked. Aliases appear in properties and count once per underlying slot. No separate Texture or SurfaceAppearance instances exist in these roots. There are no SurfaceAppearance maps to enumerate. Decal normal, roughness, metalness and emissive mask fields were empty.
- The 23 SpecialMeshes are procedural. MeshPart.MeshId and MeshContent are covered. The alternate MeshID spelling was inaccessible. Twelve UnionOperations and model geometry blobs were not decoded. Internal NetAssetRef, shared binary geometry, package history and SourceAssetId provenance are outside the numeric content count.
- Thirteen decals use rbxasset://textures/face.png. All 26 TextLabels use rbxasset://fonts/families/SourceSansPro.json. Both are built-in paths without numeric IDs. The latter are in Hierarchy.json under auditFields. No material variants, model or folder icon URIs, positive body asset IDs, populated avatar asset slots, accessories or emote records were returned. No animation instances were present.
- The disabled Script at G131/1, Workspace.Slash VFX.Read me!, had no populated LinkedSource. Source and cached source were deliberately unread. IDs embedded there, constructed at runtime, encoded in arbitrary strings or internal metadata, or nested inside referenced assets are unknown and excluded. No scripts were run or enabled. Attributes are captured separately and are not interpreted as asset fields.
- Hierarchy.json contains audit.spec (fields queried), audit.stats.checked (successful reads and nonempty/nonzero counts), audit.stats.errors (unreadable fields) and nonempty auditFields on individual objects. An empty property is not a missing numeric asset. No claim is made for fields unavailable to reflection.

## Dependencies

Object-links.csv records 342 non-self link slots, including 66 lowercase part1 aliases. All 276 canonical links resolve inside the source root, including 64 beam/trail endpoints. No incoming link was found from other roots in the scanned service set. This excludes implicit parenting, 7,183 self links, uninspected engine services, hidden properties, script logic, names and spatial dependencies. Model.LodEntity, Model.SlimAnimationTarget and both WeldConstraint internal endpoint properties were inaccessible. Public joint slots were checked. In particular, both WeldConstraints and all ten Snaps had empty Part1 slots. No repair was attempted.

## Layout screening, not a simulation

The original five row coordinates in Groups.csv remain proposals. Particle-spread.csv applies each translation to its stored anchor without moving anything in Studio. It screens all 1,202 emitters against other roots' XZ geometry boxes and other emitters' XZ disks. Root pairs are counted once. The active subset requires Enabled and Rate above zero for the emitter or both emitters in a disk comparison. There are 1,028 such emitters. The configured sum of their rates is about 21,514 per second before scaling, culling or throttling.

The screening radius adds half the host part diagonal (zero for an attachment), maximum absolute Speed times maximum Lifetime, half the acceleration magnitude times lifetime squared, one full peak Size including envelope and absolute ZOffset. For the single negative-drag emitter, G133/10/1/3, the travel term is inflated by 2^(abs(Drag) × lifetime) as a heuristic. Positive drag is ignored. Wind was zero. SpreadAngle and local emission direction are recorded. The disk treats all directions as possible and drops height. It assumes fixed hosts and does not model squash, visibility, time-varying hosts, inherited velocity, collisions, beams, trails or script-triggered events. These are broad screening estimates, not guaranteed bounds or observed collisions.

- 250 candidate root pairs across all emitters, 244 in the enabled positive-rate subset. 993 emitters flag another root, 834 in the subset. Ten disks extend beyond the plate and five come within 25 studs of the origin in XZ.
- G133/5/2/6, Workspace.Folder.charge big.Floor.Smoke1, dominates the screen at 2,428 studs because its speed reaches 1,200, lifetime reaches two seconds and the calculation ignores its drag of 100. This can substantially overstate actual travel.
- Keep the rows provisional. Prioritize G133 in isolation and review the largest disks before relying on the proposed gaps. Preserve whole roots, keep the spawn and practice lane clear, and avoid assuming that the geometry-only spacing separates active visuals. No relocation has been applied.
