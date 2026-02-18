# SM-6: Credits not loaded causes performer/character matching to silently fail

**Status:** OPEN
**Priority:** HIGH
**Category:** Scene/Movie Matching

## Description

The `MatchMovies()` method has 8 different matching strategies based on performer and character names (steps 5-12 in the hierarchy). If credits are not loaded for a movie, ALL of these strategies silently fail — they simply don't match, with no log warning.

This means a release that would match based on performer names is rejected because the credit data wasn't fetched.

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~lines 907-928

## Fix
- Add explicit check that credits are loaded before entering performer-matching stages
- Log a warning when credits are missing for a movie in the matching pipeline
- Ensure all code paths that call MatchMovies have credits pre-loaded

## Notes
The earlier optimization commit batch-loads credits, but the underlying issue is that some code paths may still reach matching without credits loaded.
