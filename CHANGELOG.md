# 3.0.1.2 (Forge 1.20.1 hotfix candidate)

- Fix a dedicated-server crash when a mob checks ladder/trapdoor climbability against an Additional Placements stair: delegate to the vanilla parent block using its converted state, rather than recursively calling the wrapper.
- Correct converted-state delegation for slime, sticky-block and piston push-reaction hooks.
- Add a dedicated-server Forge GameTest reproducing the converted stair/trapdoor hook; structural Python regression checks remain as a fast supplementary guard.
