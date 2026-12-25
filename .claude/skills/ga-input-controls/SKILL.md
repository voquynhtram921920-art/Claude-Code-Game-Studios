---
name: ga-input-controls
description: "Pointer, key, touch and drag input: holds, releases, double taps, hit areas and focus loss. Use when controls feel late, miss or fire twice."
---

> **In this repository** (see `.claude/docs/third-party-skills.md`): imported from Game-Anything without its `ga` command
> line or host tools. Where the text names `play_game`, `compare_routes`, `inspect_scene`,
> `player_report` or a `ga` command, make the same check by driving the page in a browser with real
> input and looking at the screenshots. Where it names `find_parts`, `preview_part` or `use_part`,
> write the part yourself. Do not run `npx game-anything`. Items marked *(not included)* stayed
> upstream.

# Track ownership through release

Distinguish a new press from a hold and a release. Retain a brief tap between simulation ticks. Consume a buffered action once and test the last permitted tick, one tick later and just after pause. A key held while closing a menu can accidentally confirm the first choice in play.

Map client coordinates through the current canvas rectangle into the backing buffer, then invert the camera transform. Test corners after resize and zoom. Capture a drag by pointer ID. On cancellation, blur or capture loss, clear the gesture without committing a drop. Release held directions on focus loss.

Try alternating keyboard and touch. Both should reach the same rule transition. One tap producing a pointer action and a synthetic click can charge twice. Count commits, including when UI overlaps the play surface.

[Drag ownership through cancellation](references/implementation.md)

[A hit feels late or a cast seems to disappear](references/response.md)

[Controls and mobile play](workflow.md)
