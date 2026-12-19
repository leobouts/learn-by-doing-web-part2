# ☕ Learn by Doing · Web Development Part 2

**Live demo:** https://leobouts.github.io/learn-by-doing-web-part2/

## Getting started

1. Download this repo (**Code > Download ZIP**) or clone it:
   ```sh
   git clone https://github.com/leobouts/learn-by-doing-web-part2.git
   ```
2. Open `index.html` in your browser (double-click it), or open the folder in
   [VS Code](https://code.visualstudio.com/) and keep the code and the browser side by side.
3. Open DevTools (F12 or Cmd+Option+I). We'll live in there today.

No installs, no build tools, no frameworks: just HTML and CSS.

## Steps

| Step | Topic | Part |
|---|---|---|
| [`00-start`](steps/00-start/) | The starting point: it works, but it's `div` soup | |
| [`01-semantic-html`](steps/01-semantic-html/) | `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, headings | HTML II |
| [`02-text-and-lists`](steps/02-text-and-lists/) | `strong`, `em`, `mark`, `abbr`, `time`, `code`, `blockquote`, `q`, `cite`, `del`/`ins`, `ol`, `dl` | HTML II |
| [`03-links-and-paths`](steps/03-links-and-paths/) | relative vs absolute paths, `download`, `mailto:`, `target` + `rel` | HTML II |
| [`04-accessibility`](steps/04-accessibility/) | `lang`, `alt`, labels, skip link, ARIA labels, link text | HTML II |
| [`05-tables`](steps/05-tables/) | `caption`, `thead`/`tbody`/`tfoot`, `scope`, `colspan` | HTML II |
| [`06-media-and-svg`](steps/06-media-and-svg/) | `picture`, `srcset`/`sizes`, lazy loading, `figure`, `video` + captions, `iframe`, inline SVG | HTML II |
| [`07-forms`](steps/07-forms/) | `fieldset`, input types, built-in validation, `datalist`, `autocomplete` | HTML II |
| [`08-interactive`](steps/08-interactive/) | `details`/`summary`, `popover`, `dialog` with `commandfor`: no JavaScript | HTML II |
| [`09-meta-seo`](steps/09-meta-seo/) | viewport, description, Open Graph, favicon, JSON-LD structured data | HTML II |
| [`10-units-variables`](steps/10-units-variables/) | `rem`, `em`, `%`, `vh`, `ch`, custom properties | CSS II |
| [`11-pseudo-classes`](steps/11-pseudo-classes/) | `:hover`, `:focus-visible`, `:nth-child`, `:user-invalid`, `::before`/`::after`, `::marker`, `::backdrop` | CSS II |
| [`12-flexbox`](steps/12-flexbox/) | Flexbox for header, nav, buttons, cards, footer | CSS II |
| [`13-positioning`](steps/13-positioning/) | `sticky`, `absolute`, `fixed`, `z-index`, `inset`, `object-fit` | CSS II |
| [`14-grid`](steps/14-grid/) | `grid-template-columns`, `fr`, spanning, `grid-template-areas` | CSS III |
| [`15-responsive`](steps/15-responsive/) | mobile first, media queries, `auto-fit` + `minmax`, dark mode, print | CSS III |
| [`16-animations`](steps/16-animations/) | transitions, transforms, `@keyframes`, `prefers-reduced-motion` | CSS III |
| [`17-modern-css`](steps/17-modern-css/) | `clamp()`, `:has()`, container queries, nesting, `aspect-ratio` | CSS III |
| [`ai-showcase`](ai-showcase/) | Build with AI, review like a pro (instructor demo) | AI |

Each step has a short `README.md` with what changed and what to try in DevTools.
`style.css` is cumulative and every block is labelled with the step that added it,
so the final stylesheet reads like the story of the course.

To see exactly what changed between two steps:

```sh
git diff --no-index steps/12-flexbox steps/13-positioning
```

## Slides

The deck is in [`slides/`](slides/).

## Credits

- Photos: [Unsplash](https://unsplash.com) (Unsplash License).
- Video: "flower.mp4" from [MDN interactive examples](https://github.com/mdn/interactive-examples) (CC0).
- Map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
- Bytes & Beans is a fictional café. Please don't show up at Plateia Mavili asking for a freddo. 🙂
