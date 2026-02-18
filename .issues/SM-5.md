# SM-5: Date verification removes match when movie ReleaseDate is null

**Status:** OPEN
**Priority:** HIGH
**Category:** Scene/Movie Matching

## Description

When `verifyDate=true` and the matched movie has no `ReleaseDate` set (null), the match is cleared. This penalizes movies with incomplete metadata — they can never be matched via date verification, even when the title match is strong.

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~line 1131-1133

## Fix
- Skip date verification when the movie's ReleaseDate is null
- Don't penalize missing metadata — a null date should be treated as "date unknown, don't disqualify"
