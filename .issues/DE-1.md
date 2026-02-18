# DE-1: "Unknown Movie" rejection inconsistent between auto and manual search

**Status:** OPEN
**Priority:** CRITICAL
**Category:** Decision Engine
**Upstream:** [Whisparr/Whisparr#299](https://github.com/Whisparr/Whisparr/issues/299)

## Description

Manual search correctly rejects unmatched releases with "Unknown Movie" status. However, automatic search bypasses this rejection and grabs releases that manual search would reject. This causes wrong files to be downloaded.

## Root Cause

The decision engine applies different specification sets for auto vs manual search. The "Unknown Movie" rejection isn't consistently applied in the automatic search path.

## Affected File
- `src/NzbDrone.Core/DecisionEngine/DownloadDecisionMaker.cs` ~lines 86-88
- Specification pipeline for auto vs manual modes

## Fix
- Route both auto and manual search through the same specification pipeline
- Never allow auto search to grab something that manual search would reject
- If anything, auto search should be MORE strict than manual, not less
