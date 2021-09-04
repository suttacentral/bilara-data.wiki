We should aim to minimize or eliminate inline HTML in bilara-data segments. Markdown makes the work of the translator easier. However markdown does not cover all our uses. The following remain as HTML.

- custom tags, especially for text-critical markup
- `<cite>`
- `<span class='subject'>` and similar
    - could use custom tag instead: `<subject>`
- links, which have a richer semantic than markdown allows.