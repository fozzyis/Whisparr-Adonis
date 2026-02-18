# SM-2: Fuzzy match threshold of 80% too strict for valid releases

**Status:** OPEN
**Priority:** CRITICAL
**Category:** Scene/Movie Matching

## Description

The fuzzy matching threshold is hardcoded at 80% (Levenshtein ratio). Many valid releases have titles that differ enough from the database title (due to abbreviations, rewordings, missing words, performer names in different order) to score below 80%, causing them to be rejected.

## Root Cause

`MovieService.cs` ~line 798 uses `if (fuzzyMatch.score >= 80)` as a hard cutoff. There is no tiered matching or configurable threshold.

## Affected File
- `src/NzbDrone.Core/Movies/MovieService.cs` ~line 798

## Fix
Implement tiered matching:
- 90%+ — Auto-accept (high confidence)
- 70-89% — Accept with lower priority (moderate confidence)
- <70% — Reject

Make the threshold configurable in settings. Log fuzzy match scores for debugging.
