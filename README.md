# Davide Passariello — Personal Portfolio

Source code for [davidepassariello.github.io](https://davidepassariello.github.io/), a single-page portfolio by a Digital Humanities graduate, featuring six selected academic and research projects across software development, cybersecurity, AI, data analysis and interactive technologies.

## Structure

- `index.html` — page content, project descriptions and external links
- `styles.css` — main responsive design
- `portfolio-update.css` — additional styling for the GLAM Phishing Awareness Simulator card and screenshot gallery
- `script.js` — accessible project category filters and copyright year
- `assets/` — portrait and project images/screenshots
- `favicon.svg`, `favicon-32.png` — site icons

## Adding or updating projects

Duplicate a project card (`<article class="project-card">`) in `index.html`, update its text, categories and links, and place any new screenshots in `assets/`. Supported filter categories are `data`, `web`, `security` and `interactive`. Update the project count in the Projects section.

## Publication

In repository Settings → Pages, choose Deploy from a branch, `main`, `/(root)` and save. The site is hosted at `https://davidepassariello.github.io/`.

No build step or external JavaScript libraries are required.

## Notes

The GLAM Phishing Awareness Simulator is an academic, non-commercial research prototype. Its README documents local frontend setup, external backend dependencies and reproduction limitations. The public portfolio publishes the recruiter access password for the password-protected hosted demo (`test.prototipo`). The direct demo URL can be requested through the contact link on the [GLAM project card](https://davidepassariello.github.io/#glam-simulator). No API credentials, service-role keys or database secrets are published.