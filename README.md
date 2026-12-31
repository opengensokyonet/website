# opengensokyo.net

Source of [opengensokyo.net](https://opengensokyo.net/), the website of Open Gensokyo Network. It is built with [Hugo](https://gohugo.io/) and the [Hextra](https://github.com/imfing/hextra) theme, and is served by Cloudflare Workers static assets.

## Development

Requirements: Hugo 0.168.0 or later and Go 1.24 or later. Go is needed because the theme is a Hugo module pinned in `go.mod`.

From the repository root:

```sh
hugo server
```

The site is then available at <http://localhost:1313/>. To produce the deployable output in `public/`:

```sh
hugo --gc --minify
```

Blog posts go in `content/blog/`, one Markdown file per post with `title` and `date` in the front matter.

## Versioning & Archiving Docs

Documentation lives in versioned snapshot directories under `content/docs/<version>/` (for example `content/docs/0.1-alpha/`), driven by the single source of truth in `data/docs_versions.yaml`. `/docs/` automatically redirects to `/docs/<latest>/`.

To cut a new documentation snapshot (for example `0.1`) and archive the previous one:

1. **Create the new snapshot directory:** Copy the latest snapshot to `content/docs/<new-version>/`, set `cascade.params.docsVersion: "<new-version>"` and `linkTitle: "<new-version>"` in `content/docs/<new-version>/_index.md`, move the unversioned `/docs/<path>/` `aliases` to the new snapshot's pages, update internal `/docs/<old>/...` links inside the new snapshot, and point `menu.main` (`Docs`) in `hugo.yaml` plus links in `content/_index.md` and `content/about.md` to `/docs/<new-version>/`.
2. **Exclude archived snapshots from FlexSearch:** In the archived snapshot's `content/docs/<old-version>/_index.md`, add `excludeSearch: true` under `cascade.params` so search only indexes the latest release and does not return duplicate hits from archived versions.
3. **Update `data/docs_versions.yaml`:** Append the new version entry (with `id`, `label`, `status`, `status_label`, `verified_date`, `toolchain`, and `crates`), set `latest: "<new-version>"`, and change the previous entry's `status` to `"archived"` (and `status_label`, e.g. `"Archived"`). The sidebar version switcher, `/docs/` redirect, and archived-version warning banner update automatically.

## Deployment

Pushes to `main` are built and deployed by Cloudflare Workers Builds with the build command `hugo --gc --minify` and the deploy command `npx wrangler deploy`. The build pins Hugo through the `HUGO_VERSION` build variable. `wrangler.jsonc` binds the output to `opengensokyo.net`.

## License

Text content is licensed under [CC BY 4.0](LICENSE-CC-BY). Code, including code snippets in posts and the site templates, is dual-licensed under the [MIT](LICENSE-MIT) and [Apache 2.0](LICENSE-APACHE) licenses.
