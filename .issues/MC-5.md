# MC-5: API load failure on V3 (3.3.219, 3.3.266)

**Status:** OPEN
**Priority:** HIGH
**Category:** Metadata & Configuration
**Upstream:** [Whisparr/Whisparr#1008](https://github.com/Whisparr/Whisparr/issues/1008)

## Description

V3 versions 3.3.219 and 3.3.266 fail to load the API, showing "Failed to load API" error on startup.

## Fix
- Investigate API initialization in affected versions
- Check for breaking changes between 3.3.x releases
