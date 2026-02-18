# DE-4: Custom format score loop (grab/import quality mismatch causes re-download)

**Status:** OPEN
**Priority:** HIGH
**Category:** Decision Engine
**Upstream:** Servarr Wiki documentation

## Description

A release name may match a custom format on grab, but the downloaded file name doesn't match the same format on import. This creates a perpetual loop: the system downloads the file, imports it without the custom format score, sees it as lower quality than expected, finds the same release again, downloads it again, and repeats.

## Fix
- Store the matched custom format at grab time alongside the download
- Use the stored format during import comparison instead of re-parsing the file name
- Break the loop by detecting repeated downloads of the same release
