# RP-7: Bulk import fails with ArgumentOutOfRangeException in ParseMovieTitle

**Status:** OPEN
**Priority:** HIGH
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#510](https://github.com/Whisparr/Whisparr/issues/510)

## Description

When importing files from a folder, `Parser.ParseMovieTitle` throws `System.ArgumentOutOfRangeException`, preventing all imports from that folder.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs` — `ParseMovieTitle` method

## Fix
- Add bounds checking in ParseMovieTitle for edge-case title formats
- Wrap parsing in try/catch and log the unparseable title instead of crashing the entire import
