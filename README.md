# SugaCoded

The official website for SugaCoded LLC, an independent software development company focused on building practical, maintainable software for real-world problems.

**Live site:** https://sugacoded.app

## About

SugaCoded builds custom software, web applications, mobile applications, and SaaS products, with experience spanning new product development, existing systems, integrations, and infrastructure.

This repository contains the source code for the SugaCoded company website.

## Featured projects

- [LangLife](https://langlife.sugacoded.app/) is a Japanese study product in development. The preview shows how a photo taken on Android becomes material for vocabulary and grammar review.
- [VimCode](https://vimcode.sugacoded.app/) is a Neovim practice tool in development. Its public site includes [read-only challenge examples](https://vimcode.sugacoded.app/challenges). Developers edit and check their solutions in the private plugin.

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

## License

Copyright © SugaCoded LLC. All rights reserved.
