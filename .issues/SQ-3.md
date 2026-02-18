# SQ-3: Studio names with spaces cause zero search results

**Status:** OPEN
**Priority:** HIGH
**Category:** Search Query Construction
**Upstream:** Community/Discord reports

## Description

When searching for a scene from a studio whose name contains spaces (e.g. "Evil Angel", "Brazzers Exxtra"), the search query doesn't properly encode or slug-ify the studio name, causing the indexer to return zero results.

V2 partially fixed this by searching TitleSlug, but V3 uses a different code path that doesn't always include the slug variant.

## Affected File
- `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`

## Fix
- Add title slug (spaces replaced with dots/hyphens) as an additional search term
- Normalize studio names: search with both "Evil Angel" and "Evil.Angel" and "EvilAngel"
