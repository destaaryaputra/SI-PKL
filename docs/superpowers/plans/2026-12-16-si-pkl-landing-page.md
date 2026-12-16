# SI-PKL Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish a public, shareable SI-PKL landing page with genuine app screenshots and a working Android-download destination.

**Architecture:** A semantic, responsive static page lives in `landing/` and is published as a GitHub Pages artifact by a dedicated Actions workflow. The page has no runtime API dependency; screenshots come from the existing app running against local seeded data, and the download CTA links to GitHub Releases.

**Tech Stack:** HTML, CSS, GitHub Actions Pages deployment, Flutter/Laravel for local screenshot capture, Python's built-in HTTP server for static preview.

## Global Constraints

- Indonesian-speaking students, school staff, industry partners, and project reviewers.
- Describe the student and school-admin workflows accurately and without unverified impact or usage claims.
- Show the project name; omit personal identity details.
- Use the selected "Peta & eksplorasi" style: dark forest-green surfaces, restrained lime accents, and map-inspired details.
- Use the selected "Cerita + preview aplikasi" hero composition: headline and concise explanation on the left, with a phone preview over a subtle map visual on the right.
- Use responsive layouts, semantic HTML, accessible contrast, descriptive image alternatives, keyboard-operable links, and respect reduced-motion preferences.
- The primary download action points to the SI-PKL GitHub Releases page.
- Build a static, single-page site in a dedicated `landing/` directory; do not add a runtime framework or backend dependency for the landing page.
- Publish the static directory using a dedicated GitHub Actions workflow and GitHub Pages deployment.
- Keep the landing-page deployment separate from the existing HelioHost backend deployment.
- Include only public project information; do not embed API keys, credentials, or environment configuration.

---

## File Map

- Create `landing/index.html`: single-page copy, semantic sections, accessible navigation, screenshot gallery, and download links.
- Create `landing/assets/css/site.css`: page theme, layout, responsive rules, and reduced-motion behavior.
- Create `landing/assets/brand/logo_pin.png`: copied app pin-mark asset for the site brand and favicon.
- Create `landing/assets/screenshots/student-map.png`: genuine student map screen.
- Create `landing/assets/screenshots/industry-detail.png`: genuine industry detail screen.
- Create `landing/assets/screenshots/student-applications.png`: genuine student application-status screen, reviewed/cropped to avoid personal information.
- Create `landing/assets/screenshots/admin-dashboard.png`: genuine admin dashboard screen.
- Modify `.gitignore`: unignore `landing/` so GitHub Pages can publish the static files.
- Create `.github/workflows/pages.yml`: deploy only `landing/` to GitHub Pages; do not change the existing HelioHost workflow.
- Modify `README.md`: document the landing-page source and, after deployment has been verified, link to the returned GitHub Pages URL.

## Task 1: Build the static landing page

**Files:**
- Create: `landing/index.html`
- Create: `landing/assets/css/site.css`
- Create: `landing/assets/brand/logo_pin.png`

**Interfaces:**
- `index.html` consumes `assets/css/site.css` and `assets/brand/logo_pin.png` by relative paths so the page works under the repository subpath on GitHub Pages.
- The header and hero download actions both link to `https://github.com/destaaryaputra/SI-PKL/releases`.
- In-page navigation targets the exact section IDs `fitur`, `cara-kerja`, `screenshot`, `teknologi`, and `download`.

- [x] **Step 1: Create semantic page structure and Indonesian copy.** Add a skip link, header/navigation, one `main`, and sections with the IDs above. Use the approved hero headline “Langkah awal karier dimulai di sini.” and explain that students can find industry partners, check fit/quota, submit PKL applications, and track status. Add separate student and school-admin feature content, a four-image screenshot gallery, a technology strip for Flutter/Laravel/database/OpenStreetMap, a closing download action, and a project-only footer. Use `button`/`a` elements according to behavior; all section and release actions must be links.

- [x] **Step 2: Add the static brand asset and stylesheet link.** Copy `mobile/assets/brand/logo_pin.png` to `landing/assets/brand/logo_pin.png`; reference it as a decorative image beside the visible `SI-PKL` wordmark. Link the stylesheet as `assets/css/site.css` and give every section a matching anchor ID.

- [x] **Step 3: Style the approved visual direction.** In `site.css`, define forest-green `#101c19`, map-green `#1b3d31`, lime `#b6e36a`, warm light text, and muted supporting text as CSS custom properties. Style the hero as a two-column text/phone preview composition, add a CSS-drawn map texture and location-pin accents, and use reusable feature cards instead of repeating the same visual block.

- [x] **Step 4: Add mobile and accessibility behavior.** At narrow widths, stack the hero and sections, make the nav usable without JavaScript (use a native disclosure element if a collapsed menu is needed), provide visible focus styles, keep text/background contrast readable, and disable nonessential transitions under `prefers-reduced-motion: reduce`.

- [x] **Step 5: Check the static page and commit.** Run `git diff --check`; confirm every internal link has a matching ID, both download actions use the GitHub Releases URL, and all image paths resolve. Commit the page, stylesheet, and logo as `feat: add SI-PKL landing page`.

## Task 2: Capture and integrate genuine app screenshots

**Files:**
- Create: `landing/assets/screenshots/student-map.png`
- Create: `landing/assets/screenshots/industry-detail.png`
- Create: `landing/assets/screenshots/student-applications.png`
- Create: `landing/assets/screenshots/admin-dashboard.png`
- Modify: `landing/index.html`
- Modify: `landing/assets/css/site.css`

**Interfaces:**
- The gallery uses the four screenshot paths above with distinct `alt` text and captions that identify the exact screen.
- Screenshots are image assets only; the landing page does not load data from the SI-PKL API.

- [x] **Step 1: Start a disposable local backend using repository setup instructions.** In `backend/`, create a local `.env` from `.env.example`, configure the local SQLite database, generate the local app key, then run `php artisan migrate --seed` and `php artisan serve --host=127.0.0.1 --port=8000`. Do not point the app at the HelioHost database or use production accounts/data.

- [x] **Step 2: Run the app against the local API.** In `mobile/`, run `flutter pub get`, then `flutter run -d chrome --dart-define=API_URL=http://127.0.0.1:8000/api`. Sign in with a repository-documented seeded demo account only.

- [x] **Step 3: Capture four different screens.** Use the browser screenshot tool to save the student map, one industry detail, the student application-status list, and the admin dashboard to the exact paths above. Do not reuse one image for multiple features; do not capture login credentials, tokens, student identifiers, or visible personal names. Crop only irrelevant browser chrome, not app content that changes the meaning of the screen.

- [x] **Step 4: Add informative captions and image alternatives.** Update each gallery figure with a unique caption and alt text, for example “Peta industri dengan marker lokasi” and “Dashboard admin dengan ringkasan pengajuan”. Ensure the caption describes what is actually visible.

- [x] **Step 5: Review gallery output and commit.** Open each image and verify its screen, privacy, and caption before committing. Run `git diff --check`; commit the images and gallery as `feat: add SI-PKL app screenshots`.

## Task 3: Publish the static directory through GitHub Pages

**Files:**
- Modify: `.gitignore`
- Create: `.github/workflows/pages.yml`
- Modify: `README.md`

**Interfaces:**
- The workflow publishes exactly the `landing/` directory as a Pages artifact.
- The workflow runs on pushes to `main` that change `landing/**` or `.github/workflows/pages.yml`, and supports manual dispatch.
- The Pages workflow does not invoke or alter the HelioHost deployment job.

- [x] **Step 1: Unignore the landing directory.** Add `!landing/` after the root ignore rule in `.gitignore`; verify that `git check-ignore -q landing/index.html` returns exit code 1, meaning the page is not ignored.

- [x] **Step 2: Add a dedicated Pages workflow.** Create `.github/workflows/pages.yml` with read-only `contents`, `pages: write`, and `id-token: write` permissions; a `github-pages` concurrency group; checkout; `actions/configure-pages@v5`; `actions/upload-pages-artifact@v3` with `path: landing`; and `actions/deploy-pages@v4`. Trigger on `push` to `main` with path filters for `landing/**` and the workflow file, plus `workflow_dispatch`.

- [x] **Step 3: Document Pages setup and download behavior.** Add a short README section stating that `landing/` is the static site source, GitHub Pages must use the GitHub Actions source, and the download action leads to GitHub Releases. Do not claim a public Pages URL until a successful deployment supplies it.

- [x] **Step 4: Review workflow separation and commit.** Verify that `.github/workflows/ci-cd.yml` is unchanged and that the new workflow artifact path is exactly `landing`. Run `git diff --check`; commit as `ci: deploy landing page to GitHub Pages`.

## Task 4: Verify the page and deployment readiness

**Files:**
- Modify only files that fail a check from Tasks 1–3.

**Interfaces:**
- The static preview serves `landing/` as the web root, matching the published Pages artifact.
- The downloaded APK entry point is the verified GitHub Releases page.

- [x] **Step 1: Serve the page locally.** From the repository root, run `python -m http.server 4173 --directory landing` and open `http://127.0.0.1:4173/`.

- [x] **Step 2: Verify desktop and mobile layouts.** At desktop width and 390 px width, check the navigation, hero, feature sections, four screenshots, footer, and absence of horizontal overflow. Verify keyboard focus and that reduced-motion mode disables nonessential animation.

- [x] **Step 3: Verify links and offline independence.** Confirm all section links navigate to their matching IDs, every local image loads, and the download link opens the SI-PKL Releases page. Confirm the page still renders when the Laravel backend is stopped.

- [ ] **Step 4: Check the Pages run after merge/deployment.** Once the workflow runs on `main`, inspect its GitHub Actions result and open the workflow's returned `page_url`. Fix any broken subpath asset URLs before adding the verified URL to `README.md`.

- [x] **Step 5: Run final repository checks.** Run `git diff --check` and inspect `git status --short`; ensure no local `.env`, browser profile, or other temporary files are included. Run `flutter analyze` and `php artisan test` only if a change touched the mobile or backend source; the landing-page change itself must not alter those applications.
