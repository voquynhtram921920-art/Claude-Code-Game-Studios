---
name: ga-physics-tuning
description: "Tune motion and collision: stopping distance, turning, contact response and the same result at any frame rate. Use when movement feels wrong."
---

> **In this repository** (see `.claude/docs/third-party-skills.md`): imported from Game-Anything without its `ga` command
> line or host tools. Where the text names `play_game`, `compare_routes`, `inspect_scene`,
> `player_report` or a `ga` command, make the same check by driving the page in a browser with real
> input and looking at the screenshots. Where it names `find_parts`, `preview_part` or `use_part`,
> write the part yourself. Do not run `npx game-anything`. Items marked *(not included)* stayed
> upstream.

# Measure the maneuver

Draw the actual contact shape and the thinnest obstacle. At 12 units/s and 60 ticks/s a point crosses 0.2 units per tick. A thinner barrier can be skipped. Use a sweep for fast motion or substeps sized for relative travel. Enlarging every collider makes grazing feel unfair. Resolve the earliest hit and check the remaining motion at corners.

From rest on a flat approach, ideal braking distance is speed squared divided by twice the deceleration magnitude. Add distance traveled during input latency. Compare that sum with the visible warning distance. An impossible stop can look like sluggish steering.

Use fixed simulation steps and interpolate the picture. Compare identical timed presses at 30, 60 and 120 renders/s. Probe the last legal launch tick and first illegal one. Distinguish a missed input window from a trajectory that cannot reach the target. [Jump and timing examples](references/tuning.md).

## Further reading

[tuning](references/tuning.md)

[Physics tuning](workflow.md)
