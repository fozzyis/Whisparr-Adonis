# RP-3: Brackets in search strings cause failures

**Status:** OPEN
**Priority:** HIGH
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#86](https://github.com/Whisparr/Whisparr/issues/86)

## Description

Files with brackets `[]` or parentheses `()` in their names fail to match during search/import. The brackets interfere with regex pattern matching.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs`

## Fix
- Escape or strip brackets before regex matching
- Add bracket-aware regex patterns
