# Popicon

Popicon is a lightweight hybrid CSS/WOFF2 icon library for locally hosted websites and interfaces. This repository contains the canonical manually normalized WOFF2 and its semantic CSS layer.

## Runtime

Serve `dist/popicon.css` and `dist/popicon.woff2` from the same local directory. These are the only runtime assets; there is no CDN, JavaScript runtime dependency, or remote font request. Import with a version query, for example:

```html
<link rel="stylesheet" href="/assets/popicon.css?v=2">
<span class="pi pi-calendar" aria-hidden="true"></span>
```

The stylesheet references `popicon.woff2?v=2`. Keep the CSS and WOFF2 together and publish them as one pair. Use semantic class names for compatibility; direct Unicode use is less portable.

## Canonical files and metrics

- `dist/popicon.woff2` is the provided canonical geometric source. Do not rebuild, subset, renumber, scale, align, or alter it.
- The font has 108 Unicode mappings, 109 physical glyphs and horizontal metric entries, unitsPerEm 512, and uniform 512-unit (1 EM) advances.
- Preserve all manually normalized outline geometry and metrics.
- `dist/popicon.css` preserves the supplied CSS functionality, including CSS-only icons, aliases, rotations, masks, hover effects, animations, composites, positioning, and duration utilities. Only obsolete `.pi-floppydisk` and `.pi-sackcoins` declarations are removed.
- `dist/version.json` records version 2 and integrity hashes. SHA256 is for verification only, never filenames.
- `dist/preview.html` searches and renders the real stylesheet catalog, including font-backed and CSS-drawn icons.

## Versioning and budgets

Runtime filenames are stable. Increment `version.json` and change `?v=N` on both CSS and font only when runtime asset contents change. Git history and release tags provide history; do not retain historical copies inside `dist/`.

The WOFF2 must remain strictly below 15,000 bytes; the preferred target is 14,600 bytes or less. CSS transfer size is measured with gzip and Brotli; the raw CSS size is not subject to the font's 15 KB budget. Consumers host their own local copies. Each consumer needs only two runtime requests: CSS and WOFF2.

## Updating

There is intentionally no generator: the supplied WOFF2 is the source and distribution file. Make CSS-only changes carefully and preserve normalized geometry. Verify cmap references, advances, side bearings, and WOFF2 SHA256 before release. Copy the pair together, update version query strings and `version.json`, then commit and tag the release.

## Provenance and licensing

The WOFF2 embeds the name-table attribution `Copyright (c) Henk Leerssen` and the homepage `https://www.allroundwebsite.com`. This project does not assert a new blanket license for the font or its glyphs. Preserve any applicable upstream license and attribution associated with individual glyph provenance. The stylesheet is retained from the supplied Popicon distribution with the two requested obsolete definitions removed. No unrelated font-source license is represented as Popicon's license.
