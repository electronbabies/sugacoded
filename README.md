# SugaCoded

The official website for SugaCoded LLC, an independent software development company focused on building practical, maintainable software for real-world problems.

**Live site:** https://sugacoded.app

## About

SugaCoded builds custom software, web applications, mobile applications, and SaaS products, with experience spanning new product development, existing systems, integrations, and infrastructure.

This repository contains the source code for the SugaCoded company website.

## Tech Stack

- Nuxt
- Vue
- TypeScript
- Sass
- pnpm

## Development

Install dependencies:

```bash
pnpm install
```

Start the development server:

```bash
pnpm dev
```

Run linting:

```bash
pnpm lint
```

Run type checking:

```bash
pnpm typecheck
```

Create a production build:

```bash
pnpm build
```

## Deployment

The site is deployed automatically through GitHub Actions.

Pushes are validated with linting, type checking, and a production build before deployment.

## Engineering portfolio

The homepage introduces the individual engineer behind SugaCoded and links to
selected projects. The LangLife article at `/work/langlife` follows a lost Android upload
acknowledgement. The VimCode article at `/work/vimcode` covers submission identity,
persistence and account-scoped writes. Both articles and the homepage are prerendered.
Deployment retains the complete Nuxt `.output`.

For future case studies:

- Add a page under `app/pages/work/` and use `EngineeringCaseStudy` for the shared
  heading, status, stack, section navigation, and contact footer. Keep the narrative
  in the page's ordinary Vue template; no CMS or generalized content schema is needed.
- Follow problem/purpose → working scope → architecture → decisions/tradeoffs →
  security/data → verification → engineering takeaways → remaining work.
- Keep the component's section IDs synchronized with the page sections. Use an
  explicit development/release status, dated verification, and clear planned labels.
- Set `title` and `description` through `definePageMeta`. `app/app.vue` supplies
  reactive document/social metadata and a canonical URL from the route path,
  excluding query strings, fragments, and a trailing slash.
- Add a route rule for prerendering. Shared header/footer links use homepage-qualified
  anchors so they also work from case-study routes.
- Add an accessible homepage link only when the case study exists. Keep product-site,
  product-preview, sign-in, and case-study destinations distinctly labeled.

### VimCode screenshot provenance

`public/vimcode-recorded-practice.webp` is a 1440 × 950 top crop of the actual
VimCode web companion from the 23 November 2026 Laravel/browser integration run.
It retains the visible **Synthetic Web Account A** label and original recorded
outcomes. Only synthetic uploaded summaries are shown; these are not production
usage or learner-performance metrics. No source code, real account details,
credentials, or infrastructure locations appear in the crop.

The PNG capture was cropped, metadata-stripped, and encoded as WebP at quality 86.
Its visible UI values were not altered. Keep the demonstration-data caption when
reusing it. Verify visibility and publication permission before linking product source.

## License

Copyright © SugaCoded LLC. All rights reserved.
