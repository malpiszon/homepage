# homepage
The static site at [malpiszon.net](https://malpiszon.net), served by a Cloudflare Worker with static assets and no code of its own.

- The site is in `public/`; only that folder is served.
- `npm ci`, then `npm run dev` serves it locally and `npm run check` validates the deploy without credentials.
- A push to `master` deploys it: [.github/workflows/deploy.yml](.github/workflows/deploy.yml). The `production` environment holds `CLOUDFLARE_API_TOKEN`, limited to this Worker, and `CLOUDFLARE_ACCOUNT_ID`.
