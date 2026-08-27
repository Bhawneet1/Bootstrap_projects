# Bootstrap Projects Collection

A small collection of four example Bootstrap-based front-end projects demonstrating common landing/marketing layouts and component usage. Browse any project folder (project1, project2, project3, project4) for the source files and assets.

## Stack
- Language(s): HTML, CSS, JavaScript
- Framework / runtime: Bootstrap 5 (local distribution included: `bootstrap-5.3.8-dist`)
- Notable libraries: Bootstrap 5, Bootstrap Icons (used via CDN in some pages), Google Fonts

## Projects overview
- project1 — Multi-section landing (header, carousel, about, services, contact, footer). Uses local `css/bootstrap.min.css` and `js/bootstrap.min.js`.
- project2 — "Digital Business" landing page (hero, features, etc.). References Bootstrap via `package.json` (dependency).
- project3 — Another Bootstrap landing/demo (see folder for files and styles).
- project4 — Additional demo/landing with custom styles (`style.css`) and a SCSS folder.

Each project includes its own assets folders (css, img, js, scss where applicable) and an `index.html` you can open to view the page.

## Repository layout
```
.gitignore
bootstrap-5.3.8-dist/     # local Bootstrap distribution (CSS/JS/fonts)
project1/
  index.html
  style.css
  css/                    # includes bootstrap.min.css for project1
  js/                     # includes bootstrap.min.js for project1
  img/                    # images used by project1
project2/
  index.html
  css/
  scss/
  img/
  package.json            # lists bootstrap dependency
  package-lock.json
project3/
  index.html
  css/
  scss/
  img/
  package.json
  package-lock.json
project4/
  index.html
  style.css
  css/
  Scss/                   # SCSS sources (note folder name)
  img/
  package.json
  package-lock.json
```

## How to view each project (shortest paths)

Option A — Open directly (no install)
- From a fresh clone, simply open the HTML file in a browser:
  - Double-click or right-click → Open with Browser: `project1/index.html`, `project2/index.html`, etc.

Option B — Serve with a simple static server (recommended to avoid mixed-content or file path issues)
- From the repository root:
  - Python 3:
    ```
    python3 -m http.server 8000
    ```
    Then open: `http://localhost:8000/project1/` (or `/project2/`, etc.)
  - Or use any static server (Live Server in VS Code, `npx http-server`, etc.)

Option C — If you want to install npm dependencies (project2/project3/project4)
- For projects that include `package.json`:
  ```
  cd project2
  npm install
  ```
  This will install Bootstrap into `node_modules`. After install you can either:
  - Open `index.html` from the project folder (the pages already reference local CSS/JS in repo structure), or
  - Run a quick static server inside that project folder:
    ```
    npx http-server -c-1 .
    ```
    and open the indicated localhost URL.

Notes:
- Some pages use CDN resources (Google Fonts, Bootstrap Icons). An internet connection is needed to load those fonts/icons.
- If a project references `node_modules/bootstrap/...` in script tags, run `npm install` to populate `node_modules` before serving.

## Quick tips & suggestions
- Verify paths: If assets (CSS/JS/images) don't load, check that relative paths in `index.html` match the file layout.
- Use a single local Bootstrap source: the repo already contains a `bootstrap-5.3.8-dist/` folder — you can update `index.html` files to reference those files consistently if desired.
- Improve dev experience: add a small `serve` script or `README` inside each project showing how to run it, or add a root-level script that serves the chosen project.

## Possible improvements
- Add semantic titles, meta descriptions, and unique images per project.
- Replace placeholder text and images with real content.
- Add a small build step for SCSS -> CSS (e.g., via npm scripts) for projects that include SCSS.
- Add a CONTRIBUTING.md if you want contributions or guidance for others.

## License
You can add a license of your choice here (e.g., MIT). If you want, I can add a template LICENSE file.

## Contact
Maintainer: Bhawneet Singh (repo owner)

Enjoy — go through each folder to see the code, assets, and small differences between the four demo pages.
