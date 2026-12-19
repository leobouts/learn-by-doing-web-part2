## Task

Add an **"Upcoming events"** section to Bytes & Beans with three events:

| Event | When |
|---|---|
| Latte art workshop | Saturday 13 March, 11:00 |
| Coffee cupping session | Saturday 20 March, 10:00 |
| Coffee & Code meetup | Friday 26 March, 18:30 |

## Prompts

A weak prompt:

```text
make an events section for my cafe website
```

A strong prompt gives **context, constraints and a definition of done**:

```text
I'm adding a section to a static website (plain HTML + CSS, no frameworks, no JavaScript).

Context:
- Here is one existing card from my page: <paste one <article class="card"> ... </article>>
- My CSS has these custom properties: <paste your :root { ... } block>
- Cards are already laid out by my existing `.cards` grid class.

Task: write an "Upcoming events" <section id="events"> with these 3 events: <paste the table>.

Requirements:
- Semantic HTML: one h2, one h3 per event, dates inside <time datetime="...">
- Accessible: meaningful alt text, real links/buttons, link text that makes sense out of context
- Reuse my classes and custom properties. Add as little new CSS as possible
- Mobile first, no fixed widths in px
- After the code, explain every new CSS property in one line
```

Then make the AI review itself (it's often better at reviewing than at writing):

```text
Review the code above for accessibility, semantic HTML and responsive problems.
List the problems with line numbers. Don't rewrite the code yet.
```

## Review checklist

- [ ] **Semantics**: real headings in the right order? `section`, `article`, `ul`/`li`, `time`?
- [ ] **Images**: `alt` that describes the image (or `alt=""` if decorative), `width`/`height`, `loading="lazy"`
- [ ] **Interactive elements**: links go somewhere, buttons do something. No `div` with `onclick`
- [ ] **Link text**: no "click here" / "read more" without context
- [ ] **Keyboard**: can you reach and use everything with Tab and Enter?
- [ ] **Contrast**: DevTools colour picker shows the ratio. Normal text needs at least 4.5:1
- [ ] **Responsive**: no fixed `px` widths, test at 360px wide in device mode
- [ ] **Our design system**: uses our custom properties? Does dark mode still work?
- [ ] **Does every property exist?** Check anything unfamiliar on MDN. AIs invent properties
- [ ] **Do you understand every line?** If not, ask the AI *why*, then verify the answer

## Tools to verify (not vibes)

- HTML validator: https://validator.w3.org/nu/
- Lighthouse: DevTools > Lighthouse > Accessibility
- MDN Web Docs: https://developer.mozilla.org
- Baseline / Can I use: https://caniuse.com

## Ground rules for using AI

- Never paste passwords, API keys or other people's personal data into a chatbot.
- You are responsible for every line you ship, no matter who (or what) wrote it.
- Use it to *learn*: ask "why?" and "what's the alternative?", not just "fix it".

---

<details>
<summary>Spoiler: the 10 problems in <code>ai-draft.html</code></summary>

1. `width: 1200px` and `width: 380px`: horizontal scrolling on every phone.
2. Hard-coded colours (`#ffffff`, `#8B4513`) ignore our custom properties: dark mode breaks, and the brown isn't even ours.
3. `text-align: middle` is not a valid value (it's `center`). The browser silently ignores it.
4. `flex-align: center` doesn't exist. It's an AI hallucination (you want `align-items`).
5. The title is a `div`, the event names are `div` + `<b>`: no headings, screen reader users can't navigate.
6. Images without `alt`, `width`/`height` or `loading="lazy"`.
7. "Register" is a `div` with `onclick`: you can't reach it with the keyboard and screen readers don't know it's clickable.
8. Dates as plain text like `13/03` (is that 13 March or 3 December?). Use `<time datetime="2027-03-13T11:00">`.
9. `12px` text in `#bbbbbb` on white: contrast 1.9:1 (needs 4.5:1), and `px` ignores the user's font size.
10. `<br><br>` for spacing and a "click here" link.

The fixed version is in [`ai-reviewed.html`](ai-reviewed.html).
</details>
