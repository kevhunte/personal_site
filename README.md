# personal-site

Kevin Hunte's personal site. Built with Vue 3, TypeScript and Vite, and deployed to GitHub Pages.

## Development

```sh
npm install
npm run dev      # start the dev server
npm run build    # type-check and build to dist/
npm run preview  # serve the production build locally
```

Pushing to `main` builds and deploys the site through `.github/workflows/publish-site.yml`.

Project cards are generated from `src/data/projects.json`.
