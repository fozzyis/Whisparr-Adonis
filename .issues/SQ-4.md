# SQ-4: No fallback to scene name in search queries

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Search Query Construction

## Description

Search queries use studio+date as the primary search strategy. When this returns no results, there is no fallback to search by scene title/name. Many indexers list releases by scene name rather than studio+date.

## Fix
Add an additional search request using the scene title when studio+date returns no results.

## Affected File
- `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`
