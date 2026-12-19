# Step 06 · Images, picture, video, iframes & SVG

*Part: HTML II* · previous step: [`05-tables`](../05-tables/)

## What changed

- Hero `<picture>`: a portrait photo on phones, WebP first, JPEG as fallback, `srcset` + `sizes`.
- `width`/`height` on every image (no layout jumps) and `loading="lazy"`.
- Gallery with `figure` + `figcaption`.
- `<video>` with controls and a captions `<track>`. A titled, lazy `<iframe>` map.
- Inline SVG icons (pin & clock) that take their colour from the text with `currentColor`.

## Try it

DevTools > Network > filter Img, throttle to "Fast 4G", resize the window and watch which hero file loads.
