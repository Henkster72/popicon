# Popicon repository instructions

## Purpose

Popicon is a lightweight hybrid CSS/WOFF2 icon library.

## Runtime constraints

- Keep WOFF2 strictly below 15,000 bytes; preferred target is 14,600 bytes or less.
- Measure CSS transfer size with gzip and Brotli. Raw CSS is not governed by the 15 KB font budget.
- Runtime uses only local CSS and WOFF2 assets. No CDN or runtime JavaScript.
- Keep stable filenames and integer versioning with `?v=N`; do not use content-hashed filenames.
- Git history and release tags provide version history. SHA256 is integrity data, not a filename.
- Consumers each host a local copy.

## Compatibility and rendering

- Preserve the manually normalized outlines, geometry, metrics, and uniform 1 EM advances.
- Preserve existing semantic CSS names, codepoints, aliases, CSS-only icons, animation, rotation, and composite behavior.
- Keep valid quoted CSS content declarations and verify all font-backed codepoints exist in the WOFF2 cmap.
- Icons inherit `currentColor`. Scale inline icons through `font-size`; align with text using inline-flex/`align-items:center` as needed and `line-height:1`.
- Nerd-style glyphs may need optical scaling in consumers; do not alter canonical font geometry to compensate.
- Keep icons accessible: decorative icons use `aria-hidden="true"`; meaningful standalone icons need an accessible name or adjacent text/title.

## Changes

Do not rebuild or subset the canonical font. Preserve licensing and provenance; do not infer a new license. Publish CSS and WOFF2 together with the same version query. Verify SHA256 and byte sizes before release.
