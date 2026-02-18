# SM-9: Multiple studio matches returns null instead of best-match

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Scene/Movie Matching

## Description

When a studio title matches multiple studios in the database, `FindByStudioAndReleaseDate()` returns null instead of attempting to select the best match. This prevents any matching from occurring.

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~lines 698-701

## Fix
- When multiple studios match, score them and select the best
- Use slug comparison, exact match priority, then partial match
