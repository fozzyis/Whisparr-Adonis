# MC-6: Failed to Load Whisparr redirect (3.3.219)

**Status:** OPEN
**Priority:** HIGH
**Category:** Metadata & Configuration
**Upstream:** [Whisparr/Whisparr#999](https://github.com/Whisparr/Whisparr/issues/999)

## Description

V3 version 3.3.219 redirects to a "Failed to Load Whisparr" page instead of the normal UI.

## Fix
- Investigate frontend static file serving and routing for this version
- May be related to MC-5 (API load failure)
