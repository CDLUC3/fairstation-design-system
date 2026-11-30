# FAIRStation design system

Use the FAIRStation website’s typography, colors, content grid, and editorial components in any project that renders HTML. The package ships plain CSS, self-hosted Source Sans 3, and SVG wordmarks. [Open the example](examples/index.html) or browse the [design guide](DESIGN.md).

## Use in a project

For Hugo or another static site, copy `css/` and `fonts/` side by side into your static asset directory. Link the stylesheet from the page head, adjusting the URL to your site's base path.

```html
<link rel="stylesheet" href="/css/fairstation.css">
```

For a bundler, run `npm pack` in this checkout, install the archive with `npm install /path/to/fairstation-design-system-0.2.0.tgz`, and import `@fairstation/design-system/css` once. Copy `assets/brand/` if you use the wordmarks or motifs.

```html
<section class="fs-theme">
  <div class="fs-interior">
    <h2 class="fs-section-title">Research data</h2>
    <p>Browse datasets contributed by field stations.</p>
    <a class="fs-cta" href="/datasets">Browse datasets</a>
  </div>
</section>
```

## Maintain the package

Edit [css/fairstation.css](css/fairstation.css) directly. Open [the demo](examples/index.html) locally to see changes at desktop and mobile widths. The stylesheet you edit is the file consumers load.

Version 0.2 removes the Sass token entry point. Projects using the CSS entry point or a stylesheet link can keep their existing imports.

The starting point is [CDLUC3/FAIRStation-website at df54f4d](https://github.com/CDLUC3/FAIRStation-website/tree/df54f4d4f398a03905d18dc6de97a75b32704575). The original design values and fonts come from `themes/fairstation-theme`. The prefixed components adapt its base, shared-practices, callout, accessibility, and motif-quarters partials. SVG assets come from `static/images/brand`. See the [project license](LICENSE) and [font license](fonts/source-sans-3/OFL.txt).
