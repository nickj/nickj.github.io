# nickj.github.io

Static Astro site for technical projects and posts. Use Node 26 (`nvm use`), then `npm ci` and `npm run dev`. `npm run build` type-checks and generates `dist/`; `npm run preview` serves that build.

Add Markdown files under `src/pages/posts/` using `contours.md` as the frontmatter example. Quote ISO dates for sorting. The homepage lists posts automatically. Add project pages under `src/pages/` and link them in `index.astro`.

TypeScript stays on 6 until @astrojs/check supports 7. The scoped SVGO overrides select patched CSS dependencies; revisit when updating Astro.
