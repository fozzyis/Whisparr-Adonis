# RP-1: Scenes with commas in names fail regex matching

**Status:** OPEN
**Priority:** HIGH
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#590](https://github.com/Whisparr/Whisparr/issues/590)

## Description

When a scene title or file name contains a comma, the regex parsing breaks and fails to match. The comma breaks regex recognition of the title, causing the release to be unparseable.

## Root Cause

Parser regex patterns don't account for commas within title fields. Commas are likely being treated as field delimiters or are breaking group captures.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs` — title extraction regex patterns (lines 29-150)

## Fix
- Escape or normalize commas in title fields before regex matching
- Add comma-tolerant regex variants for title extraction
- Test with real-world scene names containing commas
