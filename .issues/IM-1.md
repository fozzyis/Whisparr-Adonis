# IM-1: qBittorrent v5.0.0+ stoppedUP state not recognized

**Status:** OPEN
**Priority:** HIGH
**Category:** Import & Post-Download
**Upstream:** [Whisparr/Whisparr#260](https://github.com/Whisparr/Whisparr/issues/260)

## Description

qBittorrent v5.0.0 changed the API state for completed downloads from `pausedUP` to `stoppedUP`. Whisparr logs show "Unknown download state: stoppedUP" and completed downloads remain stuck in `Downloading` status, preventing import.

## Fix
- Map `stoppedUP` to completed/paused state
- Map `stoppedDL` to paused/downloading state
- Maintain backward compatibility with older qBittorrent versions
