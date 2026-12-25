# Third-party skills

Skills in `.claude/skills/` and `.claude/commands/` that came from other public
repositories. Everything else in those folders is Claude Code Game Studios' own.
Each licence is kept in `.claude/third-party/<pack>/LICENSE`.

| Pack | Upstream, commit | Licence | Installed here |
|---|---|---|---|
| `threejs-game-skills` | [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) `def2d5b` | MIT, © 2026 Majid Manzarpour | `threejs-game-director`, `threejs-gameplay-systems`, `threejs-aaa-graphics-builder`, `threejs-aaa-vfx-builder`, `threejs-game-ui-designer`, `threejs-debug-profiler`, `threejs-qa-release` |
| `game-anything` | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) `fa16c02` | MIT, © 2026 Game-Anything contributors | `ga-game-design`, `ga-domain`, `ga-level-design`, `ga-playtest-research`, `ga-camera-feel`, `ga-input-controls`, `ga-physics-tuning`, `ga-narrative`, `ga-audio` |
| `interface-design` | [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design) `2f9be32` | MIT, © 2026 Damola Akinleye | `interface-design`, `/interface-design:design-review`, `/interface-design:design-deslop` |
| `knowledge-spaces` | [vanderbilt-data-science/knowledge-spaces](https://github.com/vanderbilt-data-science/knowledge-spaces) `08e7aef` | MIT, © 2025 Vanderbilt Data Science Institute | `extracting-knowledge-items`, `decomposing-learning-objectives`, `mapping-concepts-and-competences`, `building-surmise-relations`, `constructing-knowledge-space`, `validating-knowledge-structure`, `updating-knowledge-domain` |
| `learning-map` | [ai-for-edu/LearningMAP](https://github.com/ai-for-edu/LearningMAP) `68f6e38` | Apache-2.0 | `teach-feynman`, `teach-scaffolding`, `teach-socratic` (upstream: `feynman`, `scaffolding`, `socratic`) |

## Where to start

| Work | Skill |
|---|---|
| Any broad change to a 3D browser game | `threejs-game-director`, which names the next skill |
| A game that feels like a quiz or a study site | `ga-game-design`, then `ga-domain` to turn a real rule into a decision |
| A cluttered screen | `interface-design`, then `/interface-design:design-review` |
| What to learn first and next | `extracting-knowledge-items`, then steps 2 to 4 and `validating-knowledge-structure` |
| Writing a lesson or quiz | one `teach-*` skill |

## What was changed

These files are modified copies, not the originals.

- Every `SKILL.md` has a shorter `description` (the skill listing has a size limit) and an
  "In this repository" note under the frontmatter. The instructions below it are upstream's,
  apart from the paths and links listed here.
- `knowledge-spaces`: the shared references, `kst_utils.py`, the JSON schema and the
  bibliography live in `.claude/third-party/knowledge-spaces/`, and the skills point there.
- `game-anything`: links to files that were not copied are marked *(not included)*. Its `ga`
  command line, host tools, example games, sound packs, JSON structure templates, and the
  bundled Tone.js and inkjs are not here. `ga-audio/kit/compose-score.mjs` needs Tone.js (`npm install tone`).
- `threejs-game-skills` and `interface-design`: the `agents/openai.yaml` files, for another
  tool, were left out.

## What was left out, and why

| Upstream | Reason |
|---|---|
| `threejs-3d-generator`, `threejs-image-generator`, `threejs-audio-generator` | Each needs a paid API key (Tripo, Gemini, ElevenLabs) |
| `assessing-knowledge-state`, `generating-learning-materials`, `planning-adaptive-instruction` | For a teacher following students in chat |
| The other 32 Game-Anything skills | Need its command line, target Godot, Unity, Blender or mods, or repeat skills already here |
| [Motionsites-AI/claude-skill](https://github.com/Motionsites-AI/claude-skill) | For business landing pages; part of it may not be redistributed as a collection |
| [lfnovo/open-cognition](https://github.com/lfnovo/open-cognition) | No licence file, and needs its own server |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Needs a separate program |
| [kiencang/skill-luka-loop](https://github.com/kiencang/skill-luka-loop) | Written for Gemini |

## Notes

- The canvas inspector in `threejs-qa-release` uses the project's own Playwright. Where a
  browser is already installed, install the Playwright version that matches it.
- To update a pack, copy the skill again from upstream, repeat the changes above, and update
  the commit in the table.
- Syncing this fork with Claude Code Game Studios does not touch these files: none of them
  exists upstream.
