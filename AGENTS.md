# Portfolio repo guide

## Overview

This is a single-page developer portfolio. The comic-noir design uses a six-panel cover followed by About, Experience, Skills, Projects, and Contact sections. The portfolio showcases other applications through case studies, screenshots, and external links. The site itself uses plain HTML, CSS, and browser JavaScript modules. There is no backend, package manifest, build step, or automated test suite.

## Where to work

- `index.html` is the deployed entry point. It owns the masthead, section anchors, cover markup and inline artwork, DOM containers, and the project and résumé dialog shells. It loads Bangers and Comic Neue from Google Fonts.
- `js/data.js` is the starting point for portfolio content edits. It exports `projects`, `experiences`, `skills`, `about`, and `contact`. The README has examples of the expected data shapes.
- `js/main.js` renders the data into the page before wiring up dialogs and scroll reveals. It also handles active navigation based on the URL hash, cover motion, and project gallery state. Keep DOM IDs and selectors aligned with the HTML and CSS when changing markup. The renderers interpolate repository-authored data into HTML templates, so keep untrusted input out of those paths.
- `css/styles.css` contains the shared palette, comic panel and card styles, responsive layouts, and reduced-motion rules. Reuse its custom properties and visual patterns for additions.
- `assets/images/headshot.jpg` is the About portrait. `assets/documents/resume.pdf` is used by the résumé viewer, new-tab link, and download button. Project images live under `assets/images/projects/`.
- `source/` holds the original single-file mockup and résumé background material. Make live site edits in the root HTML, CSS, JavaScript, and assets. Use the résumé notes as reference when checking factual claims. The tracked `.git-workspace-backup/` directory contains Git metadata and is outside the app code.

## Content conventions

- Keep project IDs unique and stable. Full project and experience sections follow array order. A finite numeric `rank` puts a project or skill on the cover in ascending rank order. Use `null` to omit it from the cover.
- The first project image supplies the card preview. The modal gallery uses the full array in order and uses each image's `alt` text as its caption. Keep file names and case consistent with the actual assets. An empty image array uses fallback art and a “NO IMAGES YET” message.
- Skills group by `category` and use a `level` from 1 to 5. Contact links render in both the cover and the full Contact section. Set `external` for links that should open in a new tab.
- Keep site asset URLs document-relative so the site works under a GitHub Pages repository subpath.

## Preview and verify

From the repo root, run `npx serve .` as documented in the README and open the printed URL. Use HTTP because the entry script is a browser module. The documented deployment serves `/(root)` from a GitHub Pages branch.

For code or content changes, verify the affected section at desktop and narrow widths and check the browser console for errors or missing assets. When changing project content, check its cover listing if ranked, the full card, and the modal, including the gallery or fallback. For dialog changes, check keyboard activation, focus and return to the trigger, Escape, and backdrop dismissal. The project gallery also supports the left and right arrow keys. For résumé changes, check the PDF preview, new-tab link, and download.
