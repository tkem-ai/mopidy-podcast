# Code Review — Mopidy-Podcast 4.0.1

**Date:** 2026-12-25
**Reviewed:** `develop` at `b24cb7b` ("Prepare v4.0.1.", not yet tagged) plus this
review commit; `__version__` 4.0.1.

**CI status:** All default `tox` environments pass locally on CPython 3.13.12 (`py`:
38 passed, also on 3.14.4) with Mopidy 4.0.5, cachetools 8.0.5, uritools 7.0.3 and
Pykka 4.5.0; not run locally on 3.15. GitHub Actions is green on 3.13, 3.14 and 3.15
for `b24cb7b`; not run yet for this review commit. `tox -e pyright` fails with 46
errors (Code #4). **Coverage:** 89 % with branches; gaps in `library.py` (80 %: config
dir errors, `root_directory` fallbacks) and `feeds.py` (89 %).

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | Medium | `library.py` `browse`, `feeds.py` `OpmlFeed.items` | An OPML outline of type `link`, `include` or `rss` without its URL attribute raises `AttributeError` or `TypeError`. Items are generated outside the `try`, so the error propagates and one bad entry hides the whole directory. |
| 2 | Low | `playback.py` `translate_uri` | A URI that refers to an OPML file raises `NotImplementedError` from `getstreamuri()`, which is called outside the `try`, instead of returning `None`. |
| 3 | Low | `feeds.py` `RssFeed.images` | A single `<itunes:image>` without `href` fails `Image` validation; `get_images()` logs it, but returns no images for the whole feed. |
| 4 | Low | whole package, `tests/` | pyright `standard` reports 46 errors: Mopidy 4's typed models (`Uri`, `ReleaseDate`, `DurationMs`, `frozenset` artists, `tuple` results) reject plain `str`, `int` and `list` arguments, `self.backend.feeds` is unknown on `backend.Backend`, and the `root_directory` property overrides a class attribute. Blocks adding `pyright` to the envlist. |
| 5 | Info | `library.py` `get_images` | `get_images(None)` raises `TypeError` instead of returning `{}`, unlike the other provider methods (asserted by `test_get_images_error`). |

## Tests — Gaps

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | The malformed feeds and URIs in Code #1–#3 are untested. |
| 2 | Low | The TTL and size limits of `PodcastFeedCache` and the HTTP opener set up by `get_url_opener()` (timeout, proxy) are untested. |
| 3 | Low | `root_directory` is tested only for a relative `browse_root`; absolute paths, URLs, an empty setting and an unavailable config directory (`get_config_dir` errors) are not. |
| 4 | Info | `itunes:duration` values with hours or only seconds, missing or malformed `pubDate`, and items without `<guid>` but with an enclosure are covered only partly by `tests/rssfeed.xml`. |
| 5 | Info | Two `DeprecationWarning`s ("Use ReleaseDate instead") come from `mopidy.types` at import time, not from this package. |
