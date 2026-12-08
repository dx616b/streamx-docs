# Troubleshooting

## Cannot install the addon

- Confirm you are using the manifest URL supplied by your StreamX server or its configure page.
- Check that the server is reachable from your Stremio device, not just from another computer.
- Do not use `localhost` for a server running on a different device.
- If using HTTPS, confirm the certificate is trusted and the hostname is correct.
- Check that your Stremio client supports custom-addon installation.

## No search results

1. Confirm the StreamX addon is installed and look at the right movie/series result row.
2. Try a known exact title or IMDb ID.
3. Remove year, genre, and rating filters one at a time.
4. Check the [Search guide](search-guide.md) for supported syntax.
5. The title may be missing from StreamX's shared library or connected providers. You do not need to populate a personal library. If a known title is missing, report its name/year or IMDb ID through the [issue tracker](https://github.com/dx616b/streamx-docs/issues/new/choose).

Actor, language, theme, and mood search depend on metadata coverage. They are not strict database filters.

## AI or similarity search does not work

- `AI: ` needs a configured LLM provider/key for LLM interpretation. Without it, normal search still runs.
- Similarity queries such as `movies like Inception` need the reference title in StreamX's shared library and StreamX's similarity service to be available. You do not need a personal library.
- If ordinary search works but similarity repeatedly fails, report the query through the [issue tracker](https://github.com/dx616b/streamx-docs/issues/new/choose).

## A title appears, but there are no playable streams

Catalog discovery and stream availability are separate. A title can be searchable without an available playable release.

- Try another release if one is offered.
- Check your debrid account and selected filters, if applicable.
- Ask the server operator to check indexer/provider availability.
- Verify the issue on another supported Stremio client if possible.

## Report an issue safely

Use the [issue forms](https://github.com/dx616b/streamx-docs/issues/new/choose). Include:

- StreamX version if known; otherwise state that it is unknown.
- Stremio version, device, and operating system.
- Exact reproduction steps and expected vs actual behavior.
- Search query and title/year/IMDb ID when relevant.
- Whether ordinary search works and whether optional AI/vector search is enabled, if known.
- Small, **redacted** error excerpts or screenshots where useful.

**Never include** full personalized manifest or stream URLs, API keys, debrid tokens, passwords, private server addresses, or unredacted configuration/log dumps. Public issues can be indexed and copied.

For security-sensitive reports, follow the [security policy](https://github.com/dx616b/streamx-docs/security/policy) instead of posting details publicly.
