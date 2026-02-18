# IM-6: Importing existing scenes fails with ArgumentNullException

**Status:** OPEN
**Priority:** HIGH
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#1005](https://github.com/Whisparr/Whisparr/issues/1005)

## Description

Importing existing scenes into V3 throws `System.ArgumentNullException`, preventing the import from completing.

## Fix
- Add null guards in the import pipeline
- Identify which parameter is null and add defensive handling
