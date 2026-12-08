# StreamX — documentation and support

Public user guides and issue tracker for **StreamX**, a Stremio addon. This repository contains documentation and site configuration only, not the application source or its private history.

## User guides

- [Install in Stremio](docs/getting-started.md)
- [Search: genres, years, actors, ratings, and recommendations](docs/search-guide.md)
- [Debrid settings](docs/debrid.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Frequently asked questions](docs/faq.md)

## Support and feedback

[Open an issue](https://github.com/dx616b/streamx-docs/issues/new/choose) to report a bug, suggest a feature, or ask a question. StreamX application issues are welcome here too.

**Never post API keys, debrid tokens, passwords, private server addresses, or complete personalized manifest/stream URLs.** See [SECURITY.md](SECURITY.md) for sensitive reports.

## Documentation website

This repository is ready for **Cloudflare Pages**, but a site URL is not assumed until the project is connected. The Markdown guides above are public and readable on GitHub immediately.

### Connect Cloudflare Pages

1. In Cloudflare, open **Workers & Pages → Create application → Pages → Connect to Git** (dashboard wording may vary).
2. Authorize GitHub access to **this repository only**, then select `dx616b/streamx-docs`.
3. Set production branch to `main` and framework preset to **None**.
4. Set build command to `python -m pip install -r requirements.txt && python -m mkdocs build --strict`.
5. Set build output directory to `site` and leave the root directory at the repository root.
6. Use the Pages v3 build system with `PYTHON_VERSION=3.12` (or an available Python 3.12 patch release). Do not configure a Workers deploy command.
7. Deploy, then use the assigned `*.pages.dev` URL or add a custom domain.

Git integration rebuilds on pushes and can provide preview deployments for pull requests. No Cloudflare API token needs to be stored in GitHub for this setup. Review fork preview settings before enabling builds for outside contributors.

### Local preview

Requires Python 3.12.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Validate with `.venv/bin/mkdocs build --strict`. GitHub Actions runs the same strict build on pushes and pull requests.

## Publishing boundary

Edit the public guides here. Do not mirror the private application repository or copy its git history. Any future imports must be individually reviewed for secrets, internal URLs, and private documentation links. Deployment, infrastructure, and developer documentation are intentionally not included.

See [CONTRIBUTING.md](CONTRIBUTING.md) for documentation and issue guidelines. Documentation is licensed under [Apache-2.0](LICENSE).
