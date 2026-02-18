# SM-1: Wrong scene grabbed when multiple releases on same day

**Status:** OPEN
**Priority:** CRITICAL
**Category:** Scene/Movie Matching
**Upstream:** [Whisparr/Whisparr#299](https://github.com/Whisparr/Whisparr/issues/299)

## Description

For studios that release multiple scenes per day (e.g. BrazzersExxtra), automatic search sometimes grabs the wrong scene. Manual search correctly rejects the wrong scenes as "Unknown Movie", but automatic search bypasses this check and downloads an incorrect match.

## Root Cause

`FindByStudioAndReleaseDate()` returns multiple movies for the same studio+date combination. The disambiguation logic in `MatchMovies()` fails to select the correct one, or the auto search path doesn't apply the same "Unknown Movie" rejection that manual search does.

## Affected Files
- `src/NzbDrone.Core/Movies/MovieService.cs` — `FindByStudioAndReleaseDate()`, `MatchMovies()` ~line 1091-1109
- `src/NzbDrone.Core/DecisionEngine/DownloadDecisionMaker.cs` — auto vs manual path

## Fix
1. Apply consistent rejection logic between auto and manual search
2. When multiple scenes match studio+date, use fuzzy title matching to disambiguate
3. If disambiguation fails (scores too close), reject rather than grab randomly
