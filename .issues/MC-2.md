# MC-2: Tags get out of whack randomly (V3)

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Metadata & Configuration
**Upstream:** [Whisparr/Whisparr#265](https://github.com/Whisparr/Whisparr/issues/265)

## Description

Tags randomly become corrupted or misassigned in V3. The tag state becomes inconsistent between the database and UI.

## Fix
- Investigate tag persistence and update logic for race conditions
- Add tag integrity validation
