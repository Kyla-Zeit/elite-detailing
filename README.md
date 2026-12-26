# Elite Detailing

A marketing website for a premium mobile car detailing service, built with Next.js, React, TypeScript, and Tailwind CSS, and deployed as a static site to GitHub Pages.

## Visit the site

Live site: **https://kyla-zeit.github.io/elite-detailing/**

The page presents the services, gallery, testimonials, and contact details in a single scrolling page. No account or sign-up is required.

## Honest scope

- This is a static marketing site. There is no booking system, payment processing, or customer database behind it.
- The contact form is a front-end demo only: submitting it does not send a message anywhere, and the form says so after submission.
- The phone number, `(555) 123-4567`, and the email address, `info@elitedetailing.com`, are placeholders that must be replaced with the business's real contact details before this site is used commercially.

## Run locally

Requirements: Node.js 18.18 or newer, and pnpm 9 (declared in `package.json`).

```bash
pnpm install
pnpm dev
```

Open http://localhost:3000. To produce the static export that GitHub Pages serves, run `pnpm build`; the output is written to `out/`.

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which installs dependencies with pnpm, builds the static export, and deploys it to GitHub Pages. Pull requests run `.github/workflows/ci.yml`, which verifies the same build without deploying.

## Licence

No licence file is included, so no licence to reuse this code or content is granted. It is published as a portfolio project for review.
