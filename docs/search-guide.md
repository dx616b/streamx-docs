# Search guide

This guide covers **StreamX Library search in Stremio**. You search **StreamX's shared library of movies and series**, not a personal library that you need to create or populate. Results depend on StreamX's catalog coverage, metadata, and search services.

The personalized **For you** catalog recommends titles based on your searches and opens; it does not create a separate user-owned library.

## Quick examples

| Goal | Query | Notes |
| --- | --- | --- |
| Exact title | `The Batman 2022` | A year helps disambiguate titles. |
| IMDb ID | `tt1375666` | Must match the movie or series catalog. |
| Genre | `horror movies` | Browse a recognized genre. |
| A decade | `mystery movies 1930s` | Release years 1930–1939. |
| Detective theme in a decade | `detective mystery movies 1930-1939` | Year filtering with best-effort theme matching. |
| An actor | `Michael Caine` | Cast metadata search, not a strict filmography filter. |
| Minimum rating | `series 4.5+` | At least 4.5/10 in catalog metadata, not exactly 4.5. |
| Combined filters | `crime series 2015-2024 7.5+` | Genre, release-year range, and rating floor. |
| Similar titles | `movies like The Third Man` | Requires the seed title and embedding service. |
| Theme or mood | `small town supernatural mystery` | Metadata matching; optional vectors improve retrieval. |
| Explicit AI request | `AI: a hopeful movie about starting over` | LLM interpretation requires configuration. |

## Titles and IDs

Search is case-insensitive and normalizes punctuation. Use distinctive title words, or add a year when several titles share a name.

```text
Inception
The Batman 2022
imdb tt1375666
```

An IMDb ID looks up a title; it does not select IMDb as the rating provider.

## Genres

Recognized genres include science fiction (`sci-fi`, `scifi`), fantasy, horror, comedy, thriller (`suspense`), action, romance, animation, documentary, western, crime, mystery, adventure, drama, family, music, history, and war. `Heist` maps to several related genres.

```text
horror movies
crime series
crime drama 2015-2024
comedy 2020- 7+
```

Multiple genre words broaden the Library search rather than requiring every genre label. For genre-only queries, genre is a filter. With descriptive text such as `korean thriller`, inferred genres can become soft ranking signals instead of strict exclusions. Discovery's separate structured filters may behave differently.

## Release years and decades

| Syntax | Meaning |
| --- | --- |
| `2020` | Release year 2020 |
| `2020-2024` | Inclusive release-year range |
| `2020-` | Open-ended range starting in 2020 |
| `1930s`, `1980s`, `90s` | Decade range |

These describe release dates, not the era in which a story is set. Runtime/duration filtering is not documented as supported.

## Ratings

The query syntax supports a **minimum rating**, on a **0–10 scale**:

```text
series 4.5+
crime series >=7
thriller rated 7.5
crime drama 7.5
```

`4.5+` means at least 4.5/10. If you mean the equivalent of 4.5 out of 5, use `9+`.

!!! important "Not an IMDb-only filter"
    Catalog ratings can come from metadata providers such as Trakt, TMDB, and Cinemeta. Even the accepted syntax `imdb 7+` sets the general catalog rating floor, not an IMDb-specific source. Exact-score filtering is not provided by this syntax.

## Actors and directors

Cast/director-enriched metadata participates in full-text and semantic retrieval. Try the actual name, for example `Michael Caine`, rather than the phonetic joke “My Cocaine.”

This is **best-effort search**, not a strict `actor=` filter, complete filmography lookup, or guaranteed exclusion of titles without that actor. Missing credits or enrichment can affect results.

## Similar titles, themes, and moods

```text
movies like Inception
shows like Breaking Bad
similar to The Wire
time travel mystery
dark gritty crime series
cozy christmas movies
```

Similarity requires the reference title to be available in StreamX's shared library and StreamX's similarity service to be available. You do not need to add the title to a personal library. Theme search uses available title, plot, keywords, genres, and credits. Mood and theme cues are ranking signals, not guaranteed factual filters.

Language/country cues such as `korean thriller` and `british crime` are soft signals, not hard exclusions.

## Natural language and AI

Short descriptions work through ordinary metadata search without an LLM. Two to six meaningful words usually work best.

For broader requests, a server or user configuration with an LLM provider and key can enable:

```text
AI: detective mysteries released in the 1930s
```

Use the colon and following space in `AI: `. Without an LLM configuration, that prefix is removed and normal deterministic search still runs. Adding the prefix alone does not enable AI capabilities. AI interpretation and recommendations are not guarantees that every result meets every constraint.

## Limits and troubleshooting

- Movies and series are separate catalogs. Check the right result row.
- Results depend on StreamX's shared library and connected providers; this is not an exhaustive catalog of all released titles.
- Metadata omissions and synonyms affect actor/theme matches.
- Full Boolean syntax and arbitrary factual constraints are not supported.
- If results are empty, remove filters one at a time or try an exact title/IMDb ID.

See [Troubleshooting](troubleshooting.md), or [open an issue](https://github.com/dx616b/streamx-docs/issues/new/choose) with your query and expected result. Never include a personalized manifest URL.
