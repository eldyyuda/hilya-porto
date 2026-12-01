# Hilya Mumtaza F Portfolio

Static Astro portfolio site.

## Local development

```sh
npm install
npm run dev
npm run build
npm run preview
```

The production build is written to `dist/`. `npm run preview` serves that build locally; it does not create a Cloudflare deployment.

## Cloudflare Pages

Configure the Pages project with:

- Framework preset: **Astro**
- Root directory: `/`
- Build command: `npm run build`
- Build output directory: `dist`

The `.nvmrc` file pins Node.js to `22.23.4`, matching the minimum version required by this project. If the build environment does not read `.nvmrc`, set `NODE_VERSION=22.23.4` under **Settings → Variables and Secrets** for both production and preview builds.

Connect the repository to Pages, select the production branch, and enable preview deployments for other branches. Pushing a commit to a non-production branch then creates a preview deployment.

This site uses Astro's static output, so a Cloudflare adapter or Wrangler configuration is not required for Pages.
