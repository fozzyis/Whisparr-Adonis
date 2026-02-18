# IM-7: "{Original Title}" empty when "Preview Rename"

**Status:** OPEN
**Priority:** LOW
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#94](https://github.com/Whisparr/Whisparr/issues/94)

## Description

The `{Original Title}` token is empty when using "Preview Rename" in V2.

## Fix
- Ensure original title is populated from the source file name or metadata before rename preview
