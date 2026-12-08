# Frequently asked questions

## Is this the StreamX application source repository?

No. This is the public documentation and support repository. It intentionally contains no application source, internal deployment guides, or private git history. You can report application issues here without access to the code.

## Where can I install StreamX?

Open the [StreamX configure page](https://streamx.electron.al/configure), or find [StreamX on Stremio Addons](https://stremio-addons.net/addons/streamx). Enter an install name and salt, choose your options, then install the generated link in Stremio. The [installation guide](getting-started.md) walks through the steps.

If you use another StreamX instance, use the configure page supplied by its operator.

## Do I need my own movie or series library?

No. Search uses **StreamX's shared library**. You do not need to create, import, or populate a personal library.

Your install name and salt keep your personalized install link stable. The optional **For you** catalog uses your searches and opens to recommend titles; it is not a separate user-owned library.

## Can I filter by genre, decade, and rating?

Yes. For example, `crime series 2015-2024 7.5+` combines those cues. See the [Search guide](search-guide.md) for syntax and the distinction between strict filters and soft ranking signals.

## Are ratings always from IMDb?

No. Ratings come from catalog metadata providers. Even the accepted `imdb 7+` query syntax sets a general minimum rating; it does not enforce an IMDb-only score.

## Can I get every movie starring an actor?

Actor names can match enriched cast metadata, but results are best-effort, not an exhaustive or strict filmography filter. Search the real name, for example `Michael Caine`.

## Does search need AI?

Basic titles, IDs, genres, years, and rating filters do not need an LLM. Similarity and vector search need optional server services. LLM interpretation requires a configured provider/key; the `AI: ` prefix alone does not enable it.

## Why can a title be found but not played?

Discovery metadata and playable streams are separate. Availability depends on configured providers, releases, peers/cache state, selected filters, and your setup.

## Where can I suggest a feature or ask a question?

[Open an issue](https://github.com/dx616b/streamx-docs/issues/new/choose). Choose a bug report, feature request, or question/documentation template. Keep credentials and personalized URLs private.
