# SI-PKL Landing Page Design

## Goal

Create a public, shareable page that introduces SI-PKL as a project and gives visitors a clear path to download the Android app. The page should make sense to someone discovering the project from a portfolio link, without requiring the SI-PKL backend to be running.

## Audience and language

- Indonesian-speaking students, school staff, industry partners, and project reviewers.
- Describe the student and school-admin workflows accurately and without unverified impact or usage claims.
- Show the project name only in credits; omit personal identity details.

## Approved visual direction

- Use the selected "Peta & eksplorasi" style: dark forest-green surfaces, restrained lime accents, and map-inspired details.
- Use the selected "Cerita + preview aplikasi" hero composition: headline and concise explanation on the left, with a phone preview over a subtle map visual on the right.
- Keep the page polished and readable rather than making it look like an admin dashboard.
- Use responsive layouts, semantic HTML, accessible contrast, descriptive image alternatives, keyboard-operable links, and respect reduced-motion preferences.

## Page structure

1. Navigation with the SI-PKL brand, section links, and a visible download action.
2. Hero introducing the app, its purpose, and the Android download action.
3. Value proposition explaining the problem SI-PKL addresses, without unsupported statistics.
4. Student workflow: find an industry, review fit and quota, submit an application, and track its status.
5. Student feature highlights: interactive map, search and major filters, industry details, quota, and application history.
6. School-admin feature highlights: dashboard, application verification, and management of student, major, and industry data.
7. A gallery using distinct, genuine screenshots of the corresponding application screens; do not reuse one screenshot as evidence for multiple features.
8. Technology summary: Flutter, Laravel, database, and OpenStreetMap, consistent with the repository documentation.
9. Closing download action and a minimal project-only footer.

## Download behavior

The primary download action points to the SI-PKL GitHub Releases page. A `v1.0.0` release and Android APK are currently published. Linking to the release page, rather than a version-specific asset path, keeps the action valid when a future release changes the APK filename.

## Implementation and publishing

- Build a static, single-page site in a dedicated `landing/` directory; do not add a runtime framework or backend dependency for the landing page.
- Publish the static directory using a dedicated GitHub Actions workflow and GitHub Pages deployment.
- Keep the landing-page deployment separate from the existing HelioHost backend deployment.
- Include only public project information; do not embed API keys, credentials, or environment configuration.

## Verification

- Check the page at desktop and mobile widths, including navigation, section links, and download destination.
- Verify that the gallery images are actual, distinct screens from the app and that their captions match the shown feature.
- Run the repository's available web checks and inspect the deployed/static output for broken asset paths.
- Confirm the site remains viewable when the SI-PKL backend is unavailable.

## Out of scope

- Replacing or redesigning the Flutter application.
- User accounts, API integration, analytics, testimonials, or fabricated usage metrics.
- Personal portfolio sections unrelated to SI-PKL.
