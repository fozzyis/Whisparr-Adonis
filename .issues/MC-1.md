# MC-1: Series haven't updated from metadata source

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Metadata & Configuration
**Upstream:** [Whisparr/Whisparr#228](https://github.com/Whisparr/Whisparr/issues/228)

## Description

Some studios/sites aren't pulling new scenes from TPDB while others work fine. No clear pattern for which sites fail.

## Fix
- Investigate metadata refresh logic for inconsistencies
- Add logging to identify why specific studios fail to update
