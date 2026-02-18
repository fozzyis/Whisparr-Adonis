# SM-4: FuzzyMatchReleaseTokens returns (null, 0) when normalized strings empty

**Status:** OPEN
**Priority:** HIGH
**Category:** Scene/Movie Matching

## Description

`FuzzyMatchReleaseTokens()` returns `(null, 0)` when either the release tokens or the movie clean title normalizes to an empty string. The null movie is not caught by callers, potentially causing NullReferenceExceptions downstream.

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~line 1251-1253

## Fix
- Add null/empty guards at the start of `FuzzyMatchReleaseTokens`
- Return an explicit "no match" result instead of `(null, 0)`
- Add null checks at all call sites
