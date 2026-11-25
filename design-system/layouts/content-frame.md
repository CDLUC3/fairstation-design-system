---
sourcesHash: 4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945
id: content-frame
description: >-
  Align page content to the website’s responsive grid or centered reading bands.
status: discoverable
sources:
  - sass/fairstation.scss
  - css/fairstation.css
examples:
  - examples/index.html
---

# Content frame

Use `.fs-interior` for article copy (950px cap) or `.fs-inset` for media and wider sections (1060px cap). Both leave at least 1rem on each side. For column composition use `.fs-grid` on a full-width parent. It caps at 1280px with twelve equal tracks, switching to four with 24px side padding at 719px and below. Consumers set child spans at each size and preserve reading order.
