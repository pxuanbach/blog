# AGENTS.md

This file provides guidance to AI agents (Claude Code, etc.) working in this repository.

**Immersed in Code** (https://immersedincode.io.vn) is a personal technical blog + portfolio: a static Docusaurus 3 site (TypeScript/React, MDX). See `PRODUCT.md` for audience, brand commitments, and accessibility requirements (contrast, keyboard focus, reduced motion) — do not invent testimonials, metrics, or projects; content must come from the repo.

## Commands

There is no test runner or linter; `yarn typecheck` and a successful `build` are the only checks. The lockfile is `package-lock.json` and the Dockerfile/CI use `npm`, so `npm install` / `npm run <script>` work equally well as the `yarn` forms below.

```bash
yarn                 # install
yarn start           # dev server with hot reload
yarn build           # production build into build/ (also catches broken links)
yarn serve           # serve the production build
yarn clear           # clear Docusaurus cache (.docusaurus) — try this on odd build/dev errors
yarn typecheck       # tsc
yarn deploy:ghpages  # gh-pages -d build (deploys to the gh-pages branch)
yarn build:docker    # docker build -t pxuanbach/immersedincode-blog .
yarn push:docker
```

`onBrokenLinks: 'throw'` in `docusaurus.config.ts` — a bad internal link fails `yarn build` (but not `yarn start`). Search (`docusaurus-lunr-search`) only works against a production build (`build` + `serve`), not in dev.

## Architecture

### Custom blog plugin drives the homepage (the non-obvious part)

- The classic preset has `blog: false`; the blog is instead registered as `./plugins/blog-plugin` (options in `docusaurus.config.ts`: `routeBasePath: 'blog'`, `path: './blog'`).
- `plugins/blog-plugin.js` wraps the stock `@docusaurus/plugin-content-blog`, and in `contentLoaded` it adds a route `/` rendering `src/components/Home/index.tsx`. It injects props via route `modules`: `recentPosts` (3 newest posts: metadata JSON + the MDX content above `<!--truncate-->` as a `Preview` component) and `topTags` (12 tags by post count), plus `homePageBlogMetadata`.
- There is deliberately no `src/pages/index.*`. To change what the homepage receives, edit the plugin; to change how it looks, edit `src/components/Home` and its children (`RecentBlogItems`, `TopTagItems`, `Timeline`). Do not remove or disable the plugin — the blog and homepage both depend on it.
- `Home` is typed loosely (`{recentPosts, topTags}` untyped) — props come from the plugin, not from Docusaurus page conventions.

### Content and data

- `blog/NN_slug-name/index.md` per post (numeric prefix is just folder ordering; gaps exist). `blog/authors.yml` (author id `pxuanbach`) and `blog/tags.yml` define authors/tags — add new tags to `tags.yml`.
- Frontmatter `slug` is relative to `routeBasePath`, e.g. `slug: my-post` → `/blog/my-post` (do not prefix with `/blog/`). Use `<!--truncate-->` to mark the excerpt shown on the homepage. Post `date` is a full timestamp (`2026-02-20T10:00`), which determines the "recent" ordering.
- Post-specific images referenced from frontmatter `image:` live in `static/img/<post-folder-name>/` (absolute `/img/...` paths); images used inline can sit beside `index.md`.
- Posts are written in English or Vietnamese.
- The engineering timeline on the homepage and the work/education/project list is data-driven from `src/data/timeline.ts` (`TimelineItem` with `type` of work | education | certification | achievement | personal_project); `src/components/Timeline` renders it. Edit the data file rather than the component for career updates.
- Styling: global tokens/overrides in `src/css/custom.css`; each component uses a co-located `index.module.css` (CSS modules). The editorial homepage redesign lives mostly in those module files.
- `docs/` + `sidebars.ts` hold only a stub intro; `src/pages/about.md` is the About page.

### Site config notes

- `docusaurus.config.ts`: plugins `docusaurus-plugin-image-zoom` (selector `.markdown img`) and `docusaurus-lunr-search`; `@docusaurus/plugin-ideal-image` is a dependency; Prism themes jettwaveLight/jettwaveDark; Gtag tracking ID `G-2VH0PJCNSH`.
- `.github/researchs/` holds research notes (e.g. timeline content) — reference material, not site code.

### Deployment

- GitHub Actions (`.github/workflows/docker-image.yml`) builds and pushes `pxuanbach/immersedincode-blog` (tags `latest` and the run number) to Docker Hub on pushes to `main`; PRs only build. The image is `npm run build` → static files served by nginx (`nginx.conf`).
- GitHub Pages is a manual alternative via `yarn deploy:ghpages` (`deploymentBranch: gh-pages`).
