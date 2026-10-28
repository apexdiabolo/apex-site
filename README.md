# apex-site

This is the source code for the official website of Apex Diabolo, based on [vertax-site](https://github.com/vertaxdiabolo/vertax-site).

The site is built with [Astro](https://astro.build) and deployed to GitHub Pages at [apexdiabolo.com](https://apexdiabolo.com).

## Development

Requires Node.js 22 or newer.

```sh
npm install
npm run dev
```

The dev server runs at <http://localhost:4321>.

## Build

```sh
npm run build
```

The static site is generated in `dist/`. Preview the production build with:

```sh
npm run preview
```

## Deployment

Pushing to `main` triggers the GitHub Actions workflow in `.github/workflows/deploy.yml`, which builds the site and publishes `dist/` to GitHub Pages.

## Project structure

```text
public/assets/     Static assets (images, fonts) served at /assets/
src/components/    Shared Astro components (head, nav, analytics, redirects)
src/layouts/       Page layouts
src/pages/         Pages and redirects
src/styles/        Sass styles
```

## Analytics

Google Analytics is enabled in production when the `PUBLIC_GA_ID` environment variable is set at build time.
