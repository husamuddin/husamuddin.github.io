# husamuddin.github.io

Portfolio site for Husamuddin Hamad, platform and infrastructure engineer.
Astro 6, static output, deployed to GitHub Pages by Actions on push to `main`.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # -> dist/
```

## Design

A TUI rendered in a browser. One monospace family, three type sizes, hierarchy
from colour, weight and inverse video rather than from scale.

The guiding rule, which is also in `CLAUDE.md`: **every terminal element is
either a true statement or a working control.** The status bar shows the real
git SHA and build date, and the advertised keybindings are really bound. There
are no boot sequences, fake shell prompts or invented version numbers, because
those are what make a page read as generated.

## Conventions worth knowing before editing

**`.term`, never `.container`.** Tailwind v4 ships a built-in `container`
utility. A `@layer components` rule of the same name loses to it, and the page
silently renders at the wrong width. The page wrapper is `.term`, the terminal window.
The same trap applies to every `@theme` token: `--color-grid` makes `bg-grid`
a real Tailwind utility (`background-color`), so a custom class by that name
paints solid. The background layer classes are `.void`, `.void-grid` and
`.void-trail` for that reason.

**Diagrams are authored at 40 columns maximum.** At 13px with a 0.600em advance
that is 312px, which fits inside the ~316px a 390px phone actually gives you.
One variant then works everywhere, with no scaled-down wide version and no
horizontal scrollbar hiding the overflow. Check before committing:

```bash
python3 -c "
import re,glob
for f in glob.glob('src/components/*.astro'):
    for m in re.finditer(r'\`([^\`]*[─│┌█][^\`]*)\`', open(f).read()):
        for ln in m.group(1).split(chr(10)):
            if len(ln) > 40: print(f, len(ln), ln)
"
```

**Diagrams use `line-height: 1.15`.** Box-drawing verticals (`│`, `├`) only join
into continuous lines near terminal leading. At the body's 1.5 they render as
dashed columns with visible gaps.

**Every box in a diagram is a claim.** Only draw components that are really in
that system. Each `<pre class="ascii">` carries `role="img"` and an `aria-label`
with the prose equivalent.

## Fonts

JetBrains Mono is self-hosted in `public/fonts/`, unsubsetted and deliberately
not loaded from Google Fonts. Google's subsetter strips U+2500-257F (box
drawing) and U+2580-259F (block elements) from every monospace family it serves
by default. Without those glyphs each box character falls back per-glyph to a
different font with a different advance width, and the diagrams drift apart
column by column. That failure is invisible on macOS, where the fallback is
close enough, and obvious on Windows.

Verified coverage for every glyph in use, at a uniform 600/1000 em advance.

## Structure

`src/components/Pane.astro` is the titled box every section is built from. The
frame is a 1px CSS border with the title notched into the top edge, not literal
box characters: a character frame is a fixed column count and cannot reflow.

| Pane | Component | What it is |
|---|---|---|
| 1 | `Hero.astro` | Name, headline, career span, focus, certs, delivery-path diagram |
| 2 | `TakeOn.astro` | Problems I solve: a capability label, the problem, the approach, the tools |
| 3 | `Industries.astro` | Fintech (highlighted), sports data, transportation, edtech |
| 4 | `Approach.astro` | Positions on how the work gets done |
| 5 | `Joining.astro` | How a start on a new team goes, plus the consulting line |
| 6 | `Projects.astro` | The lab: personal work, tradeoff notes first |
| 7 | `Contact.astro` | What is wanted, email, LinkedIn, GitHub |

The page is deliberately not a resume: no employers, no dates, no outcome
figures. LinkedIn carries the history. `Work`, `Experience`, `Stack` and
`Credentials` are no longer rendered.

`StatusBar.astro` is the fixed bottom bar, `Keys.astro` holds the keyboard
navigation and the help overlay.

## Accessibility

- Single-character shortcuts can be switched off from the status bar, as
  WCAG 2.1.4 requires. `/` is deliberately unbound so it does not shadow
  Firefox quick-find.
- Reveal animations clip rather than set width, and the clipped state exists
  only inside the keyframes, so content is fully visible without JavaScript and
  under `prefers-reduced-motion`.
- All text passes WCAG AA against the background.
