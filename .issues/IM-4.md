# IM-4: Blank screen while importing movies

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#984](https://github.com/Whisparr/Whisparr/issues/984)

## Description

V3 shows a blank screen during movie import process. No error message, just an empty page.

## Fix
- Add error boundary to import UI components
- Ensure import errors are caught and displayed to the user
