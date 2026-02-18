# RP-4: JAV format (ABC-1234) not parsed correctly

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#403](https://github.com/Whisparr/Whisparr/issues/403)

## Description

JAV (Japanese Adult Video) content uses a standardized naming format like `ABC-1234` which Whisparr cannot parse. When adding a JAV actress with a movie code, search finds results but cannot grab/download them. Results come back with "unknown" quality and language.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs` — needs dedicated JAV regex patterns

## Fix
- Add regex patterns for JAV format: `[A-Z]{2,6}-\d{3,5}`
- Extract code as primary identifier, studio from prefix
- Handle JAV-specific quality markers
