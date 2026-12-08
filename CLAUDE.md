# CLAUDE.md

Resume/portfolio site for husamuddin, deployed to husamuddin.github.io via GitHub Pages.

## Stack

- Astro 6 (static output)
- CSS custom properties design system (no framework)
- Tailwind v4, active. Utility classes in components, design tokens in `@theme`
- GitHub Actions deploys on push to `main`

## Dev

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output → dist/
```

## Design system

Terminal/hacker aesthetic. All tokens are CSS custom properties in `src/styles/global.css`:

- `--color-primary: #4edea3` — green accent
- `--color-bg: #131314` — near-black background
- `--font-mono: 'JetBrains Mono'` — the only family. Self-hosted from `public/fonts/`,
  because Google Fonts' *default* monospace subsets omit U+2500-259F (box drawing and
  block elements). Without those glyphs the diagrams fall back per-glyph to a font with
  a different advance width and the character grid breaks. Google's `&text=` parameter
  can serve them, but self-hosting avoids re-editing that URL for every new glyph.
- `--color-diagram: #3fa87d` — dimmer green for ASCII diagrams, 6.33:1 on the background
- `border-radius: 0 !important` everywhere — sharp corners only
- Three text sizes only: 30px headline, 14.5px body, 12px meta, plus 15.5px for
  diagrams. A TUI gets hierarchy from colour, weight and inverse video (`.inv`),
  not from a larger font. Adding a fourth text size is a regression.

## Content source of truth

Resume: `~/Documents/resume/` — check before updating experience, certs, or skills.
Homelab stack: `~/Documents/ObsidianVault/homelab/HOMELAB/00-START-HERE.md`

## Terminal rules

Every terminal element must be either a true statement or a working control.
Anything that is neither is costume, and costume is what makes a page read as
generated. A `running` label on a cluster that is running is fine. A `[RUNNING]`
badge on the concept "Observability" is not. The status bar carries a real git SHA
and build date. The keybindings in the hint bar are really bound.

- ASCII diagrams are authored at 40 columns maximum, so one variant works on a
  390px phone without scrolling. Verify with the width check before committing.
- Diagrams use `line-height: 1.15`. Box-drawing verticals only join into
  continuous lines near terminal leading.
- Every box in a diagram is a claim. Only draw components that are really there.
- No boot sequences, no fake shell prompts, no invented version numbers.

## Tone rules

- No em dashes. Use periods, colons, or restructure.
- No AI-sounding constructions. Write like a person.
- Employer-value-first: lead with what Sam brings to a team.
- Homelab is a credibility signal, not the pitch.

## Positioning

Platform & Infrastructure Engineer. Background in software dev. Strong on GitOps, service mesh, event-driven architecture, AI automation workflows.

## When to update content

- New significant project shipped
- New technology in active use
- Role or focus shifts
