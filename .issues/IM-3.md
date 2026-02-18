# IM-3: Crashing when importing V1/V2 libraries into V3

**Status:** OPEN
**Priority:** HIGH
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#340](https://github.com/Whisparr/Whisparr/issues/340)

## Description

Attempting to import a V1 or V2 library into V3 causes browser crashes across all browsers. This blocks migration from older versions.

## Fix
- Handle legacy data formats gracefully during import
- Add progress indication and chunked processing for large library imports
