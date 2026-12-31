# Rugix Documentation

The website and documentation for [Rugix](https://rugix.org), built with
[Astro](https://astro.build) on top of the
[`@silitics/astro-theme`](https://www.npmjs.com/package/@silitics/astro-theme)
and [`@silitics/astro-docs`](https://www.npmjs.com/package/@silitics/astro-docs)
packages.

## Local Development

Install mise, then run:

```sh
mise install
mise run setup
mise run dev
```

The site runs at <http://localhost:4322>. Most edits to MDX, components, and
styles hot-reload without restarting.

## Build

```sh
mise run build
```

Produces a static site in `dist/`, including a Pagefind index of all documentation
sets and versions. Search is available from the main header with Ctrl/Cmd+K or
`/`. Use `mise run preview` to test search against the built index. Deployment is
handled by the GitHub Actions workflow in `.github/workflows/build.yml`.

## Link Checks

With Nix and flakes enabled, run `mise run check:links` to build the site and validate internal links,
page anchors, and GitHub edit links against their source files. The checker
uses production redirects from the infrastructure checkout at
`/workspace/silitics/infrastructure/hosts/production/silitics/core1/default.nix`.
Set `RUGIX_DOCS_REDIRECTS_FILE` to use a different checkout. External links
require a separate check.

## Rugix Bakery Reference Generation

The Rugix Bakery `next` reference is generated from the JSON catalogs emitted by
Rugix Bakery. Export catalogs from a Rugix Bakery project using the version being
documented:

```sh
./run-bakery rules list --repository core --json > /tmp/core-rules.json
./run-bakery recipes list --repository core --json > /tmp/core-recipes.json
./run-bakery layers list --repository core --json > /tmp/core-layers.json
```

Then, from this repository:

```sh
node scripts/generate-reference.mjs /tmp/core-rules.json /tmp/core-recipes.json /tmp/core-layers.json
node scripts/generate-reference.mjs --check /tmp/core-rules.json /tmp/core-recipes.json /tmp/core-layers.json
```

Edit the definitions and their adjacent Markdown in the Rugix Bakery repository.
The generator creates description lists for interfaces, settings, and catalog
indexes from configuration and includes the Markdown explanations. It removes
obsolete generated pages for the supplied catalog kinds and preserves authored
pages. The site build uses the committed pages and does not require a Rugix Bakery
installation.

The schema viewers use separate JSON files. Refresh the Bakery `next` schemas
from the same revision as the catalogs. With both repositories checked out
side by side, run the following command from this repository.

```sh
for schema in src/schemas/bakery-next/*.schema.json; do
  cp "../rugix-bakery/schemas/${schema##*/}" "$schema"
done
```

When a schema shared with an older release changes, copy the new version into
`src/schemas/bakery-next/` and update the imports in the `next` pages.

See the [catalog guide](src/content/docs-bakery/next/reference/definition-catalogs.md) for
metadata conventions and generation for other repositories.

## Site Announcements

Configure the site-wide announcement banner in `brand.banner` in `src/site.ts`.
Use a new `id` for each announcement so dismissing an earlier banner does not
hide a new notice. Banner-specific styling lives in `src/styles/site.css`.

## Content Layout

- `src/content/blog/` — blog posts (`YYYY-MM-DD-slug.md`).
- `src/content/docs-rugix/<version>/` — umbrella docs (`latest`, `0.8.14`, `0.7.5`, `0.6`).
- `src/content/docs-ctrl/<version>/` — Rugix Ctrl docs (`1.5`, `next`).
- `src/content/docs-bakery/<version>/` — Rugix Bakery docs (`0.9`, `next`).
- `src/schemas/*.schema.json` — JSON Schema sources rendered inline by
  `@silitics/astro-schema-viewer`.

Sidebar navigation per version is derived from the directory layout — see
`src/site.ts` for the per-book `DocsConfig` and version metadata.

## Support

This repository is covered by
[Tier 1: Core](https://rugix.org/support-commitment/#tier-core) of the Rugix
Support Commitment.

## Licensing

The documentation and blog posts in `src/content/` are licensed under the
[Creative Commons Attribution 4.0 International License](LICENSE-CC-BY-4.0)
(CC BY 4.0). When you reuse them, credit "Rugix documentation by Silitics GmbH"
with links to <https://rugix.org> and the license, and state whether you made
changes.

Code examples in the documentation, such as commands and configuration files,
are also available under either MIT or Apache 2.0 at your option, so you can
use them in your projects without attribution.

Everything else, including the source code of the site, is licensed under
either [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE) at your option.

The licenses do not cover these images:

- The Rugix logo files `public/img/logo.svg`, `public/img/og-logo.png`, and
  `public/favicon.svg`.
- The third-party logos in `public/img/logos/` and
  `public/img/third-party-logos/`, which are trademarks of their owners.
- The Font Awesome icon `public/img/icons/layer-group.svg`, which is licensed
  under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- The photos in `public/img/` and `public/img/authors/`, which belong to their
  owners.

Rugix is a registered trademark of Silitics GmbH. The Rugix logo is artwork of
Silitics GmbH, with all rights reserved. The licenses do not grant rights to use
either. The [Rugix Trademark Policy](https://rugix.org/legal/trademark-policy)
governs the use of the name and the logo.
