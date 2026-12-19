# Step 04 · Accessibility basics

*Part: HTML II* · previous step: [`03-links-and-paths`](../03-links-and-paths/)

## What changed

- `lang="en"` on `<html>` so screen readers pronounce words correctly.
- A *skip link* as the very first element.
- `alt=""` on the logo (the text next to it already says "Bytes & Beans").
- `aria-label` on the nav, real `<label for>` on every input, a real `<button>`.
- "Read more" became a link that makes sense on its own.

## Try it

Press Tab from the address bar: the skip link is first. DevTools > Lighthouse > Accessibility, compare with step 00.
