# HelpRV (helprv.com)

A Hugo site that serves as a knowledge base of information on RVs and the RV lifestyle. Owned by Richards Ventures, Inc.

**Audience:** RV owners. Write for people who already own an RV or are getting one, and who want practical answers they can use on their own rig. Readers use the site as a reference: they look up one topic, so each page should stand on its own, and pages should link to related pages instead of repeating them.

## Stack

- Hugo **extended**, version 0.140 or later (developed on 0.166). Hugo Modules come from `go.mod`.
- Theme: `github.com/colinwilson/lotusdocs` plus `hugo-mod-bootstrap-scss/v5`, imported in `config/_default/hugo.toml`.
- Search: FlexSearch (`params.flexsearch`). Icons are Material Symbols names.

## Commands

- `hugo server` (or `npm start`) runs the local preview at <http://localhost:1313/>
- `npm run build:dev` / `build:si` / `build:prd` builds that environment into `public/`
- `npm run deploy:dev` / `deploy:si` / `deploy:prd` builds and deploys it with Wrangler
- `hugo mod get -u && hugo mod tidy` updates the theme modules

The repo lives on a network share (`H:` = `\\MEDIA01\helprv.com`), where `npm install` takes hours. Don't add npm dependencies. Run Wrangler through `npx -y wrangler@4`, which keeps it in the local npm cache on `C:`.

After changing content or layouts, run `hugo` and check that it builds with no errors or warnings. Never run `deploy:prd` unless the user asks for a production deploy.

## Environments and hosting

Hosted on **Cloudflare Workers static assets**, configured in `wrangler.jsonc`. Each environment is a separate Worker serving `public/`:

| Env | Hugo `--environment` | Wrangler | Worker | URL |
| --- | --- | --- | --- | --- |
| dev | `dev` | `--env dev` | `helprv-dev` | <https://dev.helprv.com> |
| si (system integration) | `si` | `--env si` | `helprv-si` | <https://si.helprv.com> |
| prd | `production` | (top level) | `helprv` | <https://helprv.com> |

- **Deploys run from GitHub Actions** (`.github/workflows/deploy.yml`, repo `Darin-RVI/HelpRV`): a push to branch `development` deploys dev, `test` deploys si, and `release` deploys prd. Promote changes by merging `development` → `test` → `release`. Never push or merge to `release` unless the user asks. The `npm run deploy:*` scripts are only for manual deploys.
- The workflow needs the secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. Keep the Hugo version in the workflow (`HUGO_VERSION`) in step with the one used locally.
- Hugo config is split by environment: shared settings live in `config/_default/hugo.toml`, and each `config/<env>/hugo.toml` sets only `baseURL` and other values specific to that environment. Put new shared settings in `_default`.
- `prd.helprv.com` and `www.helprv.com` should 301 to `https://helprv.com` through Cloudflare Redirect Rules, not by serving a second copy of the site.
- Every environment except `production` emits `<meta name="robots" content="noindex">` (theme `hugo.IsProduction` check) and a `Disallow: /` robots.txt (`layouts/robots.txt`). Keep it that way so dev and si stay out of search results.
- Domain: registered at Dynu. DNS should be managed by Cloudflare (nameservers changed at Dynu). Claude has no access to Dynu.
- Keep the site fully static. Don't add anything that needs a server unless a Cloudflare feature is chosen for it on purpose.

## Layout

- `content/docs/` holds all help content. Each section folder has an `_index.md`. Sections: getting-started, living-the-rv-life, rv-maintenance, rv-travel, tips-and-tricks.
- `layouts/` overrides theme templates. Before editing one, check whether it shadows a Lotus Docs file. Keep overrides small.
- `data/landing.yaml` holds the home page sections (hero, feature grid and so on), rendered by `layouts/partials/landing/*`.
- `assets/css/custom.css` and `assets/css/docs.css` contain the site styling. `static/images/` holds page images.
- `public/`, `resources/` and `.hugo_build.lock` are generated. Never edit them.

## Content conventions

- Front matter is **TOML** (`+++`). Fields in use:
  ```toml
  title = 'Page Title'
  description = 'One-sentence summary (shown on cards).'
  icon = 'material_symbol_name'
  weight = 10          # order within section, in steps of 10
  toc = true
  card_image = '/images/...'   # optional: image on the parent list card
  card_center = true           # optional: center the card image
  ```
- Headings start at `##`. Use sentence case for headings and title case for `title`.
- Inline images use `<img ... class="img-fluid rounded mb-3">` with meaningful `alt` text. Raw HTML is allowed (`unsafe = true`).
- Credit third-party images (e.g. Wikimedia) right below the image: author, source link and license.
- Tone: practical, neutral and accurate. No hype. Avoid stating specs or prices as universal facts. Tell readers to check the actual unit or the manufacturer's numbers.
- A new page goes into its section's `_index.md` flow through `weight`. It doesn't need a menu edit.
