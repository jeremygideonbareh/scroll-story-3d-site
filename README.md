# scroll-story-3d-site

A self-improving skill for building "3D scroll story" websites. One object, made in Blender, carries the whole story: a cake, a bouquet or a product turns, opens, comes apart into labelled parts and re-forms as the visitor scrolls. Around it is a max-motion GSAP, Lenis and Three.js site built from the client's real photos. The site is reviewed to a pass mark and published on GitHub Pages.

- **The skill:** [`SKILL.md`](SKILL.md). It holds everything in one file: the pipeline, the Blender modelling and export rules, web build patterns, the motion inventory, mobile and performance rules, known bugs and their fixes, the review loop, publishing, and a Lessons log.
- **Self-improving:** after every build or review round, the agent adds an entry to the Lessons log at the bottom of `SKILL.md`. A lesson that comes up twice becomes a rule.

## Companion skills

SKILL.md points to expert skills for the craft:
- Official GSAP: [greensock/gsap-skills](https://github.com/greensock/gsap-skills)
- Blender Studio practice: [scenario-labs/skills](https://github.com/scenario-labs/skills), under `skills/dcc/blender`
- SVG: [supermemoryai/skills](https://github.com/supermemoryai/skills) `svg-animations` and [shaom/svg-hand-drawn-skill](https://github.com/shaom/svg-hand-drawn-skill)
- Disney's 12 principles for motion: [dylantarre/animation-principles](https://github.com/dylantarre/animation-principles)

## Install

**Claude Code**
```bash
git clone https://github.com/jeremygideonbareh/scroll-story-3d-site ~/.claude/skills/scroll-story-3d-site
```

**ChatGPT**
1. Download `SKILL.md`: https://raw.githubusercontent.com/jeremygideonbareh/scroll-story-3d-site/main/SKILL.md
2. If your ChatGPT has Skills, add it there. Otherwise, add it to a Project's files or custom instructions.
3. Ask ChatGPT to follow it.

Each time ChatGPT outputs an updated `SKILL.md`, commit it here so the next build starts with the new lessons.
