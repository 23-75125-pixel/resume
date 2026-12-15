# Jhon Paulo B. Guevarra — Portfolio

This is a dependency-light static portfolio served directly by Vercel. It intentionally stays on the existing vanilla HTML/CSS/JavaScript stack: there is no application server, build step, or form endpoint to maintain. The page structure, design system, and behavior live in `index.html`, `styles.css`, and `app.js`; portfolio copy and genuine image assets remain data-driven in `app.js`.

## Deployment

The repository root is the static site root. Vercel can serve the files without a build command. `vercel.json` defines browser security headers; inline styles remain for generated project preview accents, and the CV generator uses the pinned jsPDF 2.5.1 CDN asset.

## Content updates

Update the `D` object in `app.js` for profile details, education, skills, and project metadata. Update the certificate labels and corresponding image data together. Only add verified contact and profile URLs.
