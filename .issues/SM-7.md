# SM-7: Cannot add scene when month/day missing from release date

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Scene/Movie Matching
**Upstream:** [Whisparr/Whisparr#285](https://github.com/Whisparr/Whisparr/issues/285)

## Description

A scene cannot be added to Whisparr v3 if its release date only contains the year (no month/day). This blocks adding older content where only the year is known.

## Fix
- Allow year-only dates
- Default to January 1 when month/day are missing
- Handle partial dates gracefully throughout the pipeline
