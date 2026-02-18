# RP-2: Special characters (dots, hyphens) prevent matching

**Status:** OPEN
**Priority:** HIGH
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#177](https://github.com/Whisparr/Whisparr/issues/177)

## Description

If a release name contains dots or hyphens, manual import cannot match it unless the user knows the exact special character present. For example, a file named with `.` where Whisparr expects `-` (or vice versa) will fail to match.

## Root Cause

Title comparison doesn't normalize special characters before matching. The stored title and parsed title may use different separators.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs` — `CleanMovieTitle()` and title extraction

## Fix
- Normalize dots, hyphens, underscores, and spaces to a common separator before comparison
- Apply same normalization to both stored titles and parsed release names
