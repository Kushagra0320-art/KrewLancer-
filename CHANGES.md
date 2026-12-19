# Changes and assumptions
- Reference site could not be fetched from the build environment; layout, spacing, type scale and motion follow the brief's description, not a pixel comparison. Compare against the live reference and adjust styles/main.css.
- Brand, palette, fonts and copy replaced per brief; all copy is in scripts/content.js. Bracketed items ([Name], [date], [number], [X], [launch year]) are placeholders.
- Media: assets/contours.mp4 and assets/texture-paper-480.webp are referenced but not included (copy from the reference). Hero film = labelled slot (set data-src on the video); profile and guide photos = labelled dashed placeholders. No stock imagery.
- Contrast: emerald #1F8A5B on ivory is about 4:1, below AA for body text, so buttons are forest green with ivory text; emerald is used for the timeline line, focus rings and large type only. Gold is used for rules and badges only.
- Motion: the timeline line draws with transform: scaleY (not stroke-dashoffset) to keep to transform/opacity only. Reduced motion shows it fully drawn.
- Filter view: creator rows, project rows, pricing (base per level x crew size, +INR 8,000 rush) and the timeline steps are invented sample data. Replace in content.js.
- Typo in brief's empty state ("Nothing that match yet") kept verbatim; likely meant "matches".
- Not done: og.png, favicon, contours.mp4 background wiring, real payment/backend (forms validate client-side and show success states only).
