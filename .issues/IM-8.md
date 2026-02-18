# IM-8: Not creating folders (V2)

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#159](https://github.com/Whisparr/Whisparr/issues/159)

## Description

V2 fails to create destination folders during import, causing the import to fail silently.

## Fix
- Ensure folder creation logic runs before file move/copy
- Add proper error messages when folder creation fails
