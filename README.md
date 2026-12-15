# Jhon Paulo B. Guevarra — Portfolio

A dependency-light, static personal portfolio served from Vercel. It uses semantic HTML, a centralized CSS token system, and vanilla JavaScript; no application server or build step is required.

## Sections and behavior

- Overview, About, Education, Skills, Certifications, Projects, and Contact views share one responsive layout.
- The sidebar becomes a horizontally scrollable bottom navigation on small screens; URL fragments keep navigation shareable and browser history functional.
- Skill and project filters, theme preference, certificate preview, phone copy feedback, and a generated CV are implemented in `app.js`.
- The current content is positioned for the QA OJT opening at InspiringPG Inc.; functional testing, test-case writing, defect reporting, and regression checks are identified as learning focus, not claimed work experience.
- The contact section includes the application email address and subject format supplied in the hiring post, plus the existing phone contact.
- Portfolio content and verified assets are data-driven in `app.js`. Update the profile, education, skills, project, and certificate data there. Only add verified contact or profile URLs.

The portfolio intentionally does not display fabricated QA experience, testing-tool experience, testimonials, or proficiency ratings. Education uses a text timeline rather than stock imagery. Add tools such as Postman, Selenium, Playwright, or Jira only after confirming actual use.

## Local review

Open `index.html` directly or serve this directory with any static file server. Check `app.js` syntax with `node --check app.js`. The Vercel project is configured as a static site with no build command; `vercel.json` supplies security headers. The CV generator loads the pinned jsPDF 2.5.1 CDN asset, with the browser print dialog as its fallback.

## SEO and deployment

Canonical, Open Graph, Twitter card metadata, `robots.txt`, and `sitemap.xml` point to `https://jpguevarra.vercel.app/`. The repository root is the static site root on Vercel.
