# FAIRStation design guide

Apply `.fs-theme` to the document body or a project region to establish the light surface, black body text, and Source Sans 3 typography. Body copy is 17px at a 16px root. Use `.fs-section-title` on the appropriate heading level for the website’s 51px desktop and 34px mobile scale. Pair the dark wordmark with light surfaces and the light wordmark with dark surfaces. Preserve the SVG aspect ratio and provide the organization name as alt text when the wordmark identifies it.

## Foundations

The [stylesheet entry point](sass/fairstation.scss) defines the public CSS custom properties. Teal (`--fs-primary`) identifies text links, olive (`--fs-accent`) identifies pill actions, sand (`--fs-warm`) fills callouts, and cyan (`--fs-highlight`) supplies a decorative accent. Surface, panel, border, text, muted text and on-dark roles are available for other project UI. When overriding a token on a region, check contrast for both resting and focused controls.

The [Sass token module](sass/tokens/_index.scss) forwards color, type, spacing, radius, link and layout definitions from the website. With Dart Sass’s Node package importer, load it with `@use "pkg:@fairstation/design-system/tokens" as fs;`. It emits font-face rules with paths relative to the resulting CSS file. Place the supplied fonts at `../fonts/source-sans-3/` relative to that file or configure your asset pipeline to resolve them.

## Public catalogue

- [Components](design-system/COMPONENTS.md)
- [Layouts](design-system/LAYOUTS.md)
- [Patterns](design-system/PATTERNS.md)

Use native HTML semantics for links, controls and headings. Verify that long labels wrap, focus is visible on the chosen surface, and content fits both sides of the 720px layout breakpoint. The [example](examples/index.html) combines the interior frame, wordmark, typography, link, pill, motif and callout.
