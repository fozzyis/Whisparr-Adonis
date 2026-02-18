# SQ-6: Search broken for many trackers

**Status:** OPEN
**Priority:** HIGH
**Category:** Search Query Construction
**Upstream:** [Whisparr/Whisparr#156](https://github.com/Whisparr/Whisparr/issues/156)

## Description

Search only works for some trackers while others consistently return 0 results despite having the desired content. Users report that some private trackers work while public trackers fail, and vice versa.

## Fix
- Audit search query construction for different tracker types
- Add tracker-specific search parameter support
- Improve error messaging to indicate WHY a tracker returned no results
