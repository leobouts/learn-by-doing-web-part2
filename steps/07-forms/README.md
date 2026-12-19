# Step 07 · Forms II & built-in validation

*Part: HTML II* · previous step: [`06-media-and-svg`](../06-media-and-svg/)

## What changed

- `fieldset` + `legend` to group fields, nested fieldset for radios.
- Proper types: `email`, `tel`, `date`, `time`, `number`. Phones show the right keyboard.
- Validation without JS: `required`, `minlength`, `min`/`max`/`step`, `pattern`.
- `autocomplete`, `datalist`, `aria-describedby` hints. Submits to httpbin.org to see what the server receives.

## Try it

Submit the form empty, then fill it and submit: httpbin shows exactly what was sent.
