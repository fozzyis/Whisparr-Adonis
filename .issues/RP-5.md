# RP-5: VR releases parsed as 2160p Remux on import (correct on grab)

**Status:** OPEN
**Priority:** HIGH
**Category:** Release Name Parsing
**Upstream:** [Whisparr/Whisparr#110](https://github.com/Whisparr/Whisparr/issues/110)

## Description

VR releases are correctly parsed as "VR v1" quality during grab and in the download queue, but at import time they are re-parsed as "2160p Remux". This quality mismatch causes a download loop — the system sees the imported file as lower quality than expected and re-downloads it perpetually.

## Root Cause

Different code paths are used for quality parsing at grab time vs import time. The import path doesn't recognize VR quality markers.

## Affected File
- `src/NzbDrone.Core/Parser/QualityParser.cs` — VR detection logic

## Fix
- Unify VR detection to use the same code path for both grab and import
- Ensure VR quality markers are checked before resolution-based quality assignment
