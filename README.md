# TechVision - Agency Landing Page

> Dark-themed, responsive landing page for an IT services and web development agency, built with Next.js and Tailwind CSS.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

**Live demo:** https://agency-website-frontend-omega.vercel.app/

## About

A single-page marketing site for a software agency. It is a **front-end only** project: there is no backend, database or authentication.

The initial layout was generated with **v0 by Vercel** and then customised (see "How it was built" below).

## Page sections

| Section | What it shows |
| --- | --- |
| Navbar | Logo, smooth-scroll links, "Get a Quote" button, mobile menu |
| Hero | Headline, call to action, animated background |
| Services | What the agency offers |
| Why Choose Us | Key strengths |
| Work Process | Step-by-step process |
| Portfolio | Cards for sample projects with live links |
| CTA and Footer | Contact call to action, links, newsletter form (front-end only) |

Testimonials, client videos and careers sections are written but currently switched off in `app/page.tsx`.

## Tech stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS v4, shadcn/ui (Radix UI primitives), lucide-react icons
- **Fonts:** Inter, Poppins and JetBrains Mono through `next/font`
- **Hosting and analytics:** Vercel with Vercel Analytics

## Project structure

```text
app/
├── layout.tsx            # fonts, metadata, analytics
├── page.tsx              # composes all sections
└── globals.css
components/
├── navbar.tsx  hero.tsx  services.tsx  why-choose-us.tsx
├── work-process.tsx  portfolio.tsx  cta-section.tsx  footer.tsx
└── ui/                   # shadcn/ui components
```

## How it was built

<!-- EDIT THIS to say only what is true for you, e.g.:
- Layout generated with v0, then I edited the content, sections and project showcase
- Deployed on Vercel from GitHub, every push to main redeploys
-->
- Initial layout generated with v0 by Vercel
- Content and project showcase customised by me
- Deployed on Vercel from GitHub (each push to `main` triggers a new deployment)

## Run locally

```bash
git clone https://github.com/Pulkit7668/Agency-website-Frontend-.git
cd Agency-website-Frontend-
npm install
npm run dev
```

Open http://localhost:3000.

```bash
npm run build   # production build
npm start       # run the production build
```

## Performance

<!-- Run Lighthouse (Chrome DevTools > Lighthouse) on the live URL and write YOUR real scores here:
| Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- |
| ?? | ?? | ?? | ?? |
-->

## Author

**Pulkit Gautam** · [GitHub](https://github.com/Pulkit7668) · [LinkedIn](https://www.linkedin.com/in/pulkit-gautam-ab81a8267/) · pulkitpandit12345@gmail.com
