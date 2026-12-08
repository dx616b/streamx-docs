# Contributing

## Issues

Use the issue forms for StreamX bugs, feature requests, questions, and documentation corrections. Search existing issues first. Access to the private application source is not required.

Include reproduction steps, client/platform versions, and expected vs actual behavior. A search bug should include the query and an example title/IMDb ID if possible. Do not attach full configuration files or logs without reviewing and redacting them.

## Documentation changes

1. Fork this public repository and create a branch.
2. Edit the relevant Markdown file under `docs/`.
3. Install `requirements.txt` in a virtual environment and run `mkdocs build --strict`.
4. Open a pull request describing the correction and how it was checked.

### Local preview and validation

Requires Python 3.12.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Validate with `.venv/bin/mkdocs build --strict`. GitHub Actions runs the same strict build on pushes and pull requests.

Keep examples accurate: distinguish supported hard filters from best-effort metadata/ranking signals. Do not imply optional AI/vector features are enabled everywhere or that catalog ratings always come from IMDb.

Never import the private application repository, its history, secrets, internal hostnames, or private-only links. Public documentation changes should be maintained here rather than automatically mirroring the private docs tree.

## Security

Do not post sensitive vulnerability details in public issues. Follow [SECURITY.md](SECURITY.md).

Contributions are provided under this repository's Apache-2.0 license.
