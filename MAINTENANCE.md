# Profile README — maintenance notes

## Layout

```
README.md                 generated from scripts/README.tpl.md
assets/
  hero/                   animated hero + typewriter (SMIL, no JS)
  decorations/            section headers (02–07) and closing panel
  capabilities/           compact "What I build" strip (strip-*.svg); old card heads unused
  stack/                  three tech-stack rows (README_STACK in build_assets_2.py)
  process/                six-stage engineering workflow
  buttons/                LinkedIn and GitHub buttons
scripts/                  generator (Python) + font subsets source (OFL)
```

Every visual exists in `-dark.svg` and `-light.svg`; the README switches between them with
`<picture>` + `prefers-color-scheme`. Fonts (Inter, JetBrains Mono) are subset and embedded
inside each SVG, so nothing in the core design loads from an external host.

## Editing

1. Change text or data in `scripts/build_assets.py` / `scripts/build_assets_2.py`
   (hero phrases, section headers, stack) or copy in `scripts/README.tpl.md`.
   About and Featured projects are plain-text bullets in the template.
2. Regenerate:

   ```bash
   pip install fonttools brotli pillow
   python scripts/build_assets.py
   python scripts/build_readme.py
   ```

3. Commit `README.md` and `assets/`.

Template macros: `[[pic:path|alt|width]]`, `[[btn:name|url|label]]`, `[[ext:key|alt]]`.

## Not included (by request)

No GitHub Actions, no contribution snake, no GitHub analytics, no journey timeline,
no "Currently exploring" section and no project illustrations.

## Animation

All motion is SVG SMIL (no JS), so it plays on GitHub: the hero typewriter and graph pulse,
section headers (title slide-in, accent glow sweep), capability cards (staggered icon pulse),
tech-stack rows (highlight wave across tiles), the process diagram (stage-by-stage ripples),
the Let's connect panel (cursor and pulsing node) and the buttons (arrow nudge). Every element
also has a sensible static state for viewers that don't animate. Nothing in this repo needs secrets or extra
repository permissions.

## Licences

Inter and JetBrains Mono: SIL Open Font License (see `scripts/fonts/`).
Technology logos: Simple Icons (CC0); brand names belong to their owners.
