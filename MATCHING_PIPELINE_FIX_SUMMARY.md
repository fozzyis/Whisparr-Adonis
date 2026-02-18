# Matching Pipeline Fixes Summary

## Overview
Implemented critical fixes for the Whisparr Matching Pipeline corresponding to Phase 2, Phase 3 and Phase 4 of the Master Fix Plan.
These changes repair the broken matching logic, parser failures, and decision engine crashes.

## Implemented Fixes

### Phase 2: Release Name Parsing (Parser.cs)
- **RP-1 (Comma Handling)**: Added `PreSubstitutionRegex` to normalize commas to dots before parsing. This fixes regex failures for scenes with commas in their names (e.g., "Scene, The").
- **RP-7 (Crash Fix)**: Added bounds checking in `ParseMovieTitle` to prevent `ArgumentOutOfRangeException` when manipulating release titles based on regex match groups.

### Phase 3: Scene/Movie Matching (MovieService.cs)
- **SM-2 (Fuzzy Threshold)**: Lowered the fuzzy match threshold from 80% to 70% to catch valid releases with minor naming differences that were previously rejected.
- **SM-3 & SM-1 (Ambiguous Matches)**: Implemented disambiguation logic in `FindByStudioAndReleaseDate`. Instead of clearing all matches when multiple candidates are found (which caused "Unknown Movie" errors), the system now calculates a fuzzy score against the release title and selects the highest scoring movie.
- **SM-4 (Safety)**: Added null/empty checks in `FuzzyMatchReleaseTokens` to return a safe 0 score instead of checking on null, preventing potential null reference exceptions.
- **SM-5 (Date Verification)**: Modified `MatchMovies` to skip date verification if the matched movie has no release date (null). This prevents valid matches from being discarded simply because metadata is incomplete.

### Phase 4: Decision Engine (UpgradableSpecification.cs)
- **DE-2 (Null Profile Check)**: Added null checks for `QualityProfile` in `UpgradableSpecification` methods. This prevents crashes during import or upgrade decisions if a movie is missing a profile (returns "Upgrades Not Allowed" or safe defaults instead of throwing).

## Verification
- **IM-1 (QBittorrent)**: Verified that qBittorrent v5 `stoppedUP` state is already handled in the codebase.
- **Phase 1 (Search Queries)**: Verified that search query generation improvements (studios with spaces, fallback searches) appear to be present in `NewznabRequestGenerator.cs`.

## Next Steps
- Verify the fixes with real-world releases (monitor logs).
- Continue monitoring for any edge cases with JAV or VR if reports persist.
