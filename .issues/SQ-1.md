# SQ-1: Title/scene code search sends Limit: 0 and empty Categories

**Status:** OPEN
**Priority:** CRITICAL
**Category:** Search Query Construction
**Upstream:** [Whisparr/Whisparr#913](https://github.com/Whisparr/Whisparr/issues/913)

## Description

When searching for a scene by title or scene code (e.g. "ABP-870"), Whisparr v3 sends a search request to Prowlarr with `Limit: 0` and `Categories: []`. This causes the indexer to return zero results despite having matching releases.

Studio+date searches work correctly with `Limit: 100` and proper categories. Only title/code searches are broken.

## Root Cause

`NewznabRequestGenerator.GetSearchRequests()` depends on `ReleaseDate` to generate search parameters. When `ReleaseDate` is null (as it is for title/code-only searches), the date formatting loop never executes, so the request is built with default empty values.

## Affected File
- `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs` ~lines 115-126

## Fix
Add fallback search path when no date formats are available. Ensure `Limit` and `Categories` are always populated regardless of whether date information exists.

## Reproduction
1. Add a scene with a known code (e.g. "ABP-870")
2. Trigger interactive search by title/code
3. Observe in Prowlarr logs: `Term: [ABP-870], Offset: 0, Limit: 0, Categories: []`
4. No results returned despite Prowlarr having matching releases
