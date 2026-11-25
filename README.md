# FAIRStation design system

Use the FAIRStation website’s typography, colors, content grid, and editorial components in any project that renders HTML. The package ships compiled CSS, self-hosted Source Sans 3, Sass tokens, and SVG wordmarks. [Open the example](examples/index.html) or browse the [design guide](DESIGN.md).

## Use in a project

From this checkout, run `npm pack` and install the resulting archive in the consuming project with `npm install /path/to/fairstation-design-system-0.1.0.tgz`. In a bundler that handles CSS and font URLs, import the stylesheet once.

```js
import "@fairstation/design-system/css";
```

For a static site, copy the package’s `css/` and `fonts/` directories side by side under the same public directory and link to `css/fairstation.css`. Copy `assets/brand/` if using the wordmarks or motifs.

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

Run `npm ci` and `npm run build` after changing Sass. Commit the resulting CSS alongside its source so static consumers receive the same styles. Open `examples/index.html` locally to exercise the styles. For upstream updates, compare the pinned theme’s tokens and partials with the new revision, rebuild, and check the example at desktop and mobile widths.

The starting point is [CDLUC3/FAIRStation-website at df54f4d](https://github.com/CDLUC3/FAIRStation-website/tree/df54f4d4f398a03905d18dc6de97a75b32704575). Sass tokens and fonts come from `themes/fairstation-theme`. The prefixed components adapt its base, shared-practices, callout, accessibility, and motif-quarters partials. SVG assets come from `static/images/brand`. See the [project license](LICENSE) and [font license](fonts/source-sans-3/OFL.txt).
