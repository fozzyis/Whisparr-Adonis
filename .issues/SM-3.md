# SM-3: Multiple matches at same priority ALL cleared instead of disambiguated

**Status:** OPEN
**Priority:** CRITICAL
**Category:** Scene/Movie Matching

## Description

When multiple movies match a release at the same priority level and a release date is present, the `MatchMovies()` method clears ALL matches instead of selecting the best one. This means a release that should match one of several candidates matches nothing.

## Root Cause

`MovieService.cs` ~line 1091-1109:
```csharp
if (matches.Count > 1) {
    // Filters to keep only matches with lowest match type number
    // If releaseDate exists AND match type < 2, clears all matches
}
```

The logic is: "if ambiguous, discard everything" rather than "if ambiguous, pick the best."

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~lines 1091-1109

## Fix
Instead of clearing all matches:
1. Rank by fuzzy match score and select highest
2. Only clear if scores are truly identical AND ambiguous (same studio, same date, same score)
3. Log when disambiguation occurs for debugging
