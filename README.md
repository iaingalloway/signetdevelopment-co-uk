# Signet Development

My company website, built with Hugo.

## Prerequisites

- Docker
- Visual Studio Code with the Dev Containers extension

## Usage

Clone this repository, open it in Visual Studio Code, and when prompted reopen it in the development container.

Then serve the site locally with:

```bash
just dev
```

## Cloudflare Pages

Connect the repository to a Cloudflare Pages project and use these build settings:

| Setting | Value |
| --- | --- |
| Framework preset | None |
| Production branch | `main` |
| Root directory | Repository root |
| Build command | `sh site/scripts/build-pages.sh` |
| Build output directory | `site/public-cloudflare-pages` |
| Environment variable (production and preview) | `HUGO_VERSION=0.171.0` |

Builds on `main` use `https://signetdevelopment.co.uk/` as the base URL.
Other branches use the deployment URL supplied by Cloudflare Pages in `CF_PAGES_URL`.
