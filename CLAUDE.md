# CLAUDE.md

Jason Grant's AI-assisted web development portfolio, published with GitHub Pages from `main` at https://jasong3012.github.io/portfolio/. It was built (and its full change history lives) in `jasong3012/web-development-portfolio`, where it was "Version B" of an A/B experiment.

## Project
- Static site, no package manager. `index.html` is the homepage; `assets/site/site.css` (styles) and `assets/site/core.js` (project data in `PROJECTS`/`TABS`, card rendering, detail dialog, menu, theme) are shared with the project pages. Keep the two `url(#...)` gradient fill rules inline in each page; they break in an external stylesheet.
- Project landing pages live at `projects/<slug>.html` (served as `/portfolio/projects/<slug>`) and `projects/index.html` ("All projects"). They are generated: after changing the header, footer, dialog, analytics tags, `PROJECTS` or `TABS`, run `python3 scripts/build-project-pages.py` (needs Python 3 and Node) and commit the output. It renders the cards into the HTML by running `core.js` in Node (no layout shift) and copies the header, footer, dialog and analytics block from `index.html`.
- Pages load the shared CSS/JS as `site.css?v=<hash>` / `core.js?v=<hash>` so browsers never pair a new page with a stale cached file. After editing either file, re-run the build script to refresh the hashes in every page.
- Keep all paths relative (no leading `/`, no repo name), so the site works at `/portfolio/` and on a custom domain.
- Images live in `assets/images/` as WebP. Grids load `<name>-card.webp` covers (max 720px wide) and the detail dialog loads the full `<name>.webp`; create both when adding an image. Convert PNG/JPG to WebP before committing.
- Homepage sections 01, 02, 03 and 05 use the "sheet" layout (`// NN tag` label, header + description, dashed caption `.sheet-cap`, full-width `.sheet` box usually with ARIA tabs, summary bar `.sheet-sum`). About, 04 What I do and 06 Contact keep their classic layouts.
- The homepage FIG. 00 is a static 3×2 grid of discipline cards (`.disc-card`).
- The hero (`.hero-banner`) is an inline SVG animation (no image files): night sky with stars, and an isometric automation scene (cubes move via SVG `animateMotion`). Styles are the `.hs-*` rules; the `.hb-pause` button pauses CSS and SVG motion; reduced motion starts paused.
- `.reveal` sections are visible by default and only hidden for the fade-in once the scroll observer adds `html.reveal-on`; keep it that way so a script error can never blank the page.
- Analytics carried over from the previous site, in the `<!-- Analytics -->` block in `index.html` (copied to project pages by the build script): Google tag G-J8Z8YR09KZ, GTM-NPWXRSPM, Hotjar 5146657, Microsoft Clarity o89ov2yagn. Contact form: Formspree `mkndpgqe`.
- The old top-level pages (`web-development.html`, `seo-performance.html`, `data-and-analytics.html`, `ai-automation.html`, `ai-content-creation.html`, `creative-assets.html`, `certifications.html`) are redirect stubs so old links keep working.
- `.nojekyll` tells GitHub Pages to serve files as-is.
- Only state facts Jason has provided. Do not invent metrics, clients or testimonials.

## Before committing
- Open the changed page(s) in headless Chromium at 1440px and 390px widths. Check for no console errors and no horizontal scroll.
