# GreenEnergy

Responsive solar energy website built with React, TypeScript, Vite, React Router and Lucide icons.

## Development

Use Node 22 or later. Run `npm ci`, then `npm run dev`. Run `npm run build` for a checked production build.

## GitHub Pages

The included workflow builds and deploys `main` to GitHub Pages. In repository Settings → Pages, select **GitHub Actions** as the source if not already enabled. Expected address: https://andrewmadume.github.io/green-energy/ . The Vite base is set to `/green-energy/` when `GITHUB_PAGES=true`. Hash routing keeps all application routes accessible on static hosting.

## Content and integrations to complete

- Add verified email, telephone, WhatsApp, physical address and social profiles; no fake contact details are used.
- Connect a secure enquiry backend with validation, spam protection, email notifications, rate limits and operational error handling. The current forms **only download a local enquiry file** and explicitly explain that no message is sent. The hidden honeypot is a preparation for integration, not production spam protection.
- Replace illustrative project concepts with verified projects and customer feedback with publication permission. No customer endorsements, certifications, engineering performance, product brands or stock availability are fabricated.
- Product categories require verified photography, datasheets, specifications, warranties and prices. Category icons are used where real product assets were not supplied.
- Review estimator assumptions and business-specific legal notices before customer use. Estimator results are indicative and require professional assessment.
- No analytics or marketing cookies are installed. Remote photos use Unsplash and fonts use Google Fonts.

GitHub Pages serves static files and cannot itself send email. A backend or external form service is required for actual delivery. Public SEO for distinct page content benefits from replacing hash routing with prerendered routes when the final production domain and content are confirmed.

## Verification

Production build includes TypeScript checking. Browser visual and interaction QA could not be completed in this environment because Windows Computer Use stopped after failing to reliably determine the current browser URL.
