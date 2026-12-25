---
name: ga-audio
description: "Game sound and music: Web Audio unlock, mixing, music that changes with the situation or place, warning sounds and mute. Use for sound bugs, themes and transitions."
---

> **In this repository** (see `.claude/docs/third-party-skills.md`): imported from Game-Anything without its `ga` command
> line or host tools. Where the text names `play_game`, `compare_routes`, `inspect_scene`,
> `player_report` or a `ga` command, make the same check by driving the page in a browser with real
> input and looking at the screenshots. Where it names `find_parts`, `preview_part` or `use_part`,
> write the part yourself. Do not run `npx game-anything`. Items marked *(not included)* stayed
> upstream.

# Listen for the player's next cue

A sound can confirm a press, reveal a hidden change or express a result. Reserve a recognisable attack and frequency region for an urgent cue. A low engine rumble can mask a low warning. Audition them together at maximum activity on small speakers. Short attenuation of the bed around the warning may preserve more character than increasing every peak.

Resume a suspended audio context on a trusted gesture. Schedule envelopes on the audio clock. Ramp gain to avoid clicks, limit repeated voices and disconnect finished nodes. A frame condition that stays true for a second should rarely launch sixty identical sounds. Trigger on the transition.

For adaptive music, follow a perceptible signal with separate enter and leave thresholds so it does not chatter. Align musical changes to the pulse where useful. Keep safety cues immediate. Retry twice, switch tabs, toggle mute and confirm there is one music bed. Preserve a visible equivalent for essential timing.

## Audition a missed warning

Start with the actual transition. Capture one input that changes risk, another that leaves it unchanged and a retry. If the risk change went unnoticed, search `find_parts` for “船笛” and use `preview_part` with id `harbor-bells` and steps `["button",90]`. The analyser shows a rendered signal. To listen, call `use_part`, serve the game locally and open its returned example path in a normal browser. Click Dock, Risk, Lost and Mute. Compare timing against the picture at low volume.

```js
import {createHarborBells} from './part-harbor-bells/reuse/community/harbor-bells/index.mjs'
const audio = new AudioContext()
const bells = createHarborBells(audio, {volume: .45})
// Inside the first pointer or keyboard handler
await audio.resume()
if (previousMargin > 0 && margin <= 0) bells.play('risk', -.4)
```

Use one context across retries, call `bells.mute(true)` when muted and `bells.dispose()` on teardown. For a silent graph inspect context state, output routing and the envelope start time. Keep a text or shape cue in the same frame. The independent player receives screenshots and controls only. Compare muted play visually and record listening separately. Never attribute sound perception to a screenshot-only player.

## Further reading

Compare discrete cues with continuous sound *(not included)*

[accessibility](references/accessibility.md) · [adaptive music](references/adaptive-music.md) · [genre sfx](references/genre-sfx.md) · [mix and loudness](references/mix-and-loudness.md) · [recipes](references/recipes.md) · [web audio platform](references/web-audio-platform.md)

[Web Audio envelopes, voice limits, unlock and mixing](workflow.md#source-examples)

[Sound design, event maps and mix checks](workflow.md)
