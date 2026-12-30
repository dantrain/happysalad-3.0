# Happysalad

The site for a gaming podcast: a static Gatsby site (`apps/web`) with content from Contentful, plus two Contentful UI extensions, deployed on Netlify.

- Run the site with `pnpm -C apps/web dev -p 8010`. The default port, 8000, clashes with another project. Its package name is `happysalad-3.0`, not `web`, if you use `--filter`.
- There are no tests. Verify with `pnpm lint`, `pnpm typecheck` and `pnpm build`, then in the browser.
- Each extension builds to a single HTML file, which the web build copies into `apps/web/static/`. Don't edit the copies.
- The Netlify functions only accept local requests from `http://localhost:5173`, so run an extension on that port to test it with them.
- Netlify reserves the `AWS_*` variable names, so the S3 credentials use an `S3_` prefix.
- Merging to `main` deploys to production.
- `apps/web` stays on ESLint 9 until `eslint-plugin-react` supports 10. The extensions use ESLint 10.
- The root `pnpm.overrides` pin `@types/react` to 18 everywhere, so updating it in the extensions, which run React 19, rewrites their `^19` range to `^18`. Leave their range alone.
