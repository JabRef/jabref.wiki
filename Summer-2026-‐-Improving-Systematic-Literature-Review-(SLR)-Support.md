<html><body>
<!--StartFragment--><html><head></head><body><h1>Summer 2026 - Systematic Literature Review: Raw Query Routing &amp; Reproducible Search</h1>

| | |
|---|---|
| Contributors | [@faneeshh](https://github.com/faneeshh), [@LoayTarek5](https://github.com/LoayTarek5) |
| Organization | [JabRef e.V.](https://www.jabref.org) |
| Primary repository | [JabRef/jabref](https://github.com/JabRef/jabref) |
| Project name | Systematic Literature Review: Raw Query Routing & Reproducible Search |
| Project mentors | [@koppor](https://github.com/koppor), [@subhramit](https://github.com/subhramit), [@Siedlerchr](https://github.com/Siedlerchr), [@calixtus](https://github.com/calixtus) |
| Project page | [JabRef Project Page](https://jabref.github.io/GSoC/posts/slr) |
| Status | Complete |

## Project summary

JabRef has had support for Systematic Literature Reviews (SLRs) for a while which allows you to define a study once, and JabRef searches every enabled catalog for you. This project extended that feature in two directions: letting each catalog be queried with its own **native syntax** when JabRef's general query language can't express what a researcher needs, and making every search **fully reproducible and auditable** via a deterministic lock file.

The work spanned a v2 `study.yml` schema redesign, a routing layer that dispatches raw catalog-native queries alongside the standard translated path, raw-query migrations across every major catalog JabRef supports, a `study-lock.yml` lock file recording exactly what was searched, the removal of a defunct fetcher (CiteSeerX), and developer + user-facing documentation.

## Core features summarized

- Route a `catalog-specific` native query to a catalog, bypassing JabRef's query transformer entirely for that catalog, while every other enabled catalog still gets the standard translated query.
- Raw query support across paged and non-paged fetchers alike, via a shared `getURLForRawQuery` hook for simple GET-based fetchers and direct overrides for fetchers with non-standard request shapes (POST bodies, multi-phase search).
- A `study-lock.yml` file, written on every crawl, recording the exact resolved query sent to each active catalog.
- Per-catalog and per-study result limits, with a documented resolution order (catalog override -> study-wide default -> hardcoded fallback).
- A v1 -> v2 `study.yml` migration path, with golden-file regression tests guaranteeing byte-for-byte migration correctness.
- Removal of CiteSeerX (dead upstream service) following a dev-call decision, keeping the catalog list to services that actually work.
- Rate-limiting hardening on CrossRef and DOAJ fetchers to eliminate CI flakiness from 429 responses.
- A [developer how-to](https://github.com/JabRef/jabref/blob/main/docs/code-howtos/slr.md) covering the architecture, and a [blog post](https://github.com/JabRef/blog.jabref.org/pull/148) walking researchers through the feature end-to-end with GIFs.

<img width="651" height="762" alt="image" src="https://github.com/user-attachments/assets/58f10c6f-8fb3-4200-8397-bce559aeeaf4" />

## Pull requests

### Foundation

- [#15215](https://github.com/JabRef/jabref/pull/15215): SLR: Improved study.yml format (v2) and terminology alignment *(@faneeshh)*
- [#15373](https://github.com/JabRef/jabref/pull/15373): Integrate with SearchRxiv *(@LoayTarek5)*
- [#15429](https://github.com/JabRef/jabref/pull/15429): Create groups where paper from - SLR *(@LoayTarek5)*
- [#15768](https://github.com/JabRef/jabref/pull/15768): SLR: SEMVER schema version and test names *(@faneeshh)*
- [#15810](https://github.com/JabRef/jabref/pull/15810): Add SLR requirements *(@LoayTarek5)*
- [#15916](https://github.com/JabRef/jabref/pull/15916): SLR: Added performRawSearchQuery to SearchBasedFetcher interface *(@faneeshh)*

### Routing infrastructure

- [#16020](https://github.com/JabRef/jabref/pull/16020): SLR: carry catalogSpecific overrides to the fetch dispatch *(@LoayTarek5)*
- [#16021](https://github.com/JabRef/jabref/pull/16021): SLR: add performRawSearchQueryPaged to PagedSearchBasedFetcher *(@LoayTarek5)*
- [#16039](https://github.com/JabRef/jabref/pull/16039): Migrate IEEE to performRawSearchQueryPaged *(@faneeshh)*
- [#16098](https://github.com/JabRef/jabref/pull/16098): SLR: Adding Routing Dispatch to StudyFetcher *(@faneeshh)*

### Fetcher migrations

- [#16076](https://github.com/JabRef/jabref/pull/16076): SLR: result limit per catalog *(@LoayTarek5)*
- [#16103](https://github.com/JabRef/jabref/pull/16103): SLR: Scopus raw query support *(@LoayTarek5)*
- [#16116](https://github.com/JabRef/jabref/pull/16116): SLR: Springer raw query *(@LoayTarek5)*
- [#16118](https://github.com/JabRef/jabref/pull/16118): SLR: migrate ArXiv fetcher *(@faneeshh)*
- [#16139](https://github.com/JabRef/jabref/pull/16139): SLR: ACM raw query *(@LoayTarek5)*
- [#16223](https://github.com/JabRef/jabref/pull/16223): SLR: paged fetchers raw query (SemanticScholar, ISIDORE, LOBID, ScholarArchive) *(@LoayTarek5)*
- [#16248](https://github.com/JabRef/jabref/pull/16248): SLR: ADS raw query *(@LoayTarek5)*
- [#16283](https://github.com/JabRef/jabref/pull/16283): SLR: Medline/PubMed raw query *(@LoayTarek5)*
- [#16171](https://github.com/JabRef/jabref/pull/16171): SLR: migrate CiteSeer fetcher to implement performRawSearchQuery *(@faneeshh)*

### CiteSeerX removal

- [#16299](https://github.com/JabRef/jabref/issues/16299): Remove CiteSeer Fetcher (dev-call decision)
- [#16316](https://github.com/JabRef/jabref/pull/16316): Remove CiteSeerX fetcher

### Lock file & hardening

- [#16298](https://github.com/JabRef/jabref/pull/16298): SLR: study lock file *(@LoayTarek5)*
- [#16390](https://github.com/JabRef/jabref/pull/16390): Add rate limiting to CrossRef fetcher to prevent 429 errors in CI *(@faneeshh)*
- [#16444](https://github.com/JabRef/jabref/pull/16444): Add rate limiting to DOAJ fetcher *(@LoayTarek5)*

### Documentation

- [#16441](https://github.com/JabRef/jabref/pull/16441): Add SLR documentation (developer how-to) *(@faneeshh)*

### Blog Post
- You can check out the SLR blog post [here](https://blog.jabref.org/2026/08/01/systematic-literature-reviews-in-jabref/)
- [JabRef/blog.jabref.org#148](https://github.com/JabRef/blog.jabref.org/pull/148): PR for the SLR Blog Post *(@faneeshh, reviewed by @LoayTarek5)*

## Future work

- **Remaining long-tail catalogs**: roughly 16 fetchers (CrossRef, DBLP, zbMATH, GoogleScholar, ResearchGate, and others) haven't been migrated to raw-query support. Most are mechanical (`getURLForRawQuery` hook); a couple need a direct override like CiteSeer's did. Not started, and scope was intentionally left open.
- **Surfacing the transformed query**: `study-lock.yml` currently records the resolved query (native override, or the plain study query) but not the fully *transformed* query the standard path actually sends. That value is currently a local variable inside each fetcher with no accessor exposing it. Needs a design decision (`getTransformedQuery()` or similar) before the lock file can capture it.
- **`CompositeSearchBasedFetcher`**: an aggregator fetcher with no independent API of its own. Whether/how it should support raw queries (delegating to constituent fetchers) is an open design question, not yet discussed with maintainers.

## Things we learned

This project taught us a lot of valuable things which cannot be listed all at once, yet the most important lessons to be highlighted would include getting familiar with the process of Systematic Literature Review, getting proficient in the SLR component of the codebase, collaborating on a project and working as a team, reviewing Pull Requests, understanding fall backs of specific architectural decisions and choosing the best scenario possible, proficiency in writing JUnit tests and a lot more.

## Thanks

Thanks to [@koppor](https://github.com/koppor), [@subhramit](https://github.com/subhramit), [@Siedlerchr](https://github.com/Siedlerchr), and [@calixtus](https://github.com/calixtus) for reviewing this work throughout, catching issues at every stage, and for the guidance along the way.