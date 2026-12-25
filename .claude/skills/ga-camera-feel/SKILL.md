---
name: ga-camera-feel
description: "Game camera: framing, follow, look-ahead, zoom, shake, occlusion and motion comfort. Use when steering feels blind, floaty or dizzy."
---

> **In this repository** (see `.claude/docs/third-party-skills.md`): imported from Game-Anything without its `ga` command
> line or host tools. Where the text names `play_game`, `compare_routes`, `inspect_scene`,
> `player_report` or a `ga` command, make the same check by driving the page in a browser with real
> input and looking at the screenshots. Where it names `find_parts`, `preview_part` or `use_part`,
> write the part yourself. Do not run `npx game-anything`. Items marked *(not included)* stayed
> upstream.

# Budget the view in seconds

Measure the useful space ahead after reserving UI and touch controls. A turn visible 18 m ahead at 15 m/s gives 1.2 s to read and act. Subtract braking or steering time. If the sign disappears behind scenery for half that interval, increasing contrast alone will do little.

Start with the frame steady. For a follower, keep a small neutral area and anticipate the useful direction. Smooth by elapsed time with a blend of 1 − exp(−dt / τ). A longer τ delays a reversal. Cut on teleport, clamp against the viewport extent at the current zoom and test backing into a wall.

Compare the same approach at low and high render rates. Pause on the last safe input. Check the target stays visible during impact and in reduced motion. [Composition](references/visual.md).

For a browser camera, check the 3D scene scale and renderer *(not included)* before compensating with a wider lens.

## Further reading

Test a moving frame during aiming *(not included)*

[visual](references/visual.md)

Follow and exposure implementation *(not included)* includes focus blending and bounded shake.

[Camera and game feel](workflow.md)
