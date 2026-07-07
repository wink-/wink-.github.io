---
type: Notes
title: Notes
description: Decisions and context for wink-.github.io.
resource: wink-.github.io
tags: [notes, static-site]
timestamp: 2026-07-06T00:00:00Z
---

# Notes

- `index.html` embeds CSS and page data in one file, which keeps deployment simple but makes diffs larger.
- Avoid adding a build pipeline unless the site grows beyond simple manual maintenance.
- GitHub Pages deployment is inferred from the repository name; confirm settings in GitHub before changing deployment assumptions.
