# A3 Problem Solving — Quality In Practice

A self-contained, responsive A3 worksheet for Squarespace and future static hosting. No dependencies, paid APIs, accounts, or server build are required.

Live app: https://jrw0116.github.io/A3-Problem-Solving/ . GitHub Pages publishes main at the repository root. The Squarespace Tools-page A3 tile links to this app until Netlify is available.

Open `index.html` to use it. Drafts are saved only in this browser when storage is available. Export JSON for a portable backup. Print / Save PDF creates an A3 landscape report; longer entries may continue onto extra pages rather than being clipped.

## Squarespace

Paste the contents of `squarespace.html` into an HTML Code block on the A3 page (JavaScript support must be included in the Squarespace plan). The isolated iframe keeps styling separate from the site. Link the existing A3 Tools-page button to that page. Test outside editing mode, where scripts can be disabled.

## Netlify — deferred until January 2027

Do not connect continuous deployment or deploy this repository during December 2026. When credits are available, deploy the repository as a static site: publish directory `.`; no build command. No Netlify project or deploy is required for the Squarespace version. This is a saved handoff, not a scheduled deployment.

## Data

All worksheet data stays on the visitor's device. No shared database, authentication or analytics is included. Exported files contain the entered information. Import accepts only version 1 A3 worksheet files and validates every field before replacing the draft.
