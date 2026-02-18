# RP-8: 100+ files in import folder causes parsing skip

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#63](https://github.com/Whisparr/Whisparr/issues/63)

## Description

When an import folder contains more than 100 files, Whisparr skips parsing entirely with the message "Unable to determine series from folder name and found more than 100 files. Skipping parsing." Reducing files below 100 fixes the issue.

## Fix
- Increase or remove the arbitrary 100-file limit
- Implement paginated parsing for large folders
- Or at minimum, make the limit configurable
