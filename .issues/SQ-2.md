# SQ-2: Wrong date format sent to indexers

**Status:** OPEN
**Priority:** HIGH
**Category:** Search Query Construction
**Upstream:** [Whisparr/Whisparr#58](https://github.com/Whisparr/Whisparr/issues/58)

## Description

Whisparr queries indexers with dates in `yy.MM.dd` format, but some trackers/indexers expect `dd.MM.yyyy` or other formats. This causes correct releases to never be found because the date in the search query doesn't match the date in the indexer's listings.

## Root Cause

`NewznabRequestGenerator` generates date formats in a fixed set (`yy.MM.dd` and `dd.MM.yyyy`), but doesn't account for all indexer-specific date formatting expectations. Some indexers use `YYYY-MM-DD`, some use `MM.DD.YY`, etc.

## Affected File
- `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs` ~lines 115-126

## Fix
- Send multiple date format variants as separate search requests
- Consider adding configurable date format per indexer in settings
- Add `YYYY-MM-DD` (ISO 8601) as an additional search variant

## Reproduction
1. Add a scene with a known release date
2. Trigger search
3. Compare the date format Whisparr sends (visible in logs) with the date format the indexer expects
4. If formats differ, zero results returned
