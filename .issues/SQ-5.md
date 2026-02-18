# SQ-5: No results from torznab feeds (category mismatch)

**Status:** OPEN
**Priority:** HIGH
**Category:** Search Query Construction
**Upstream:** [Whisparr/Whisparr#275](https://github.com/Whisparr/Whisparr/issues/275)

## Description

Configuring torznab feeds (e.g. 1337x via Jackett) as indexers in Whisparr v3 returns no results despite the same search working directly in Jackett. The log shows "Query successful, but no results in the conf..." suggesting a category mismatch between what Whisparr requests and what the indexer provides.

## Fix
- Review default category mappings for torznab indexers
- Add logging to show what categories are being requested vs available
- Consider allowing category override in indexer settings
