# Whisparr Matching Pipeline - Master Fix Plan

## Problem Statement

Whisparr's core function — automatically downloading content that matches a user's wanted list — is fundamentally broken. The matching pipeline fails at multiple stages: search query construction, release name parsing, movie/scene matching, and decision engine evaluation. This has been the #1 complaint across V2 and V3, confirmed by community reports ([#402](https://github.com/Whisparr/Whisparr/issues/402), [#913](https://github.com/Whisparr/Whisparr/issues/913), [#299](https://github.com/Whisparr/Whisparr/issues/299), [#556](https://github.com/Whisparr/Whisparr/issues/556)).

---

## Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    MATCHING PIPELINE FLOW                           │
│                                                                     │
│  1. SEARCH QUERY          2. RELEASE PARSING       3. MATCHING      │
│  CONSTRUCTION             (Parser.cs)              (MovieService)   │
│  (NewznabRequestGen)                                                │
│       │                        │                        │           │
│       ▼                        ▼                        ▼           │
│  ┌──────────┐            ┌──────────┐            ┌──────────┐      │
│  │ Build    │  ───────►  │ Parse    │  ───────►  │ Match    │      │
│  │ Query    │  Indexer   │ Release  │  Parsed    │ to DB    │      │
│  │ Params   │  Response  │ Name     │  Info      │ Movie    │      │
│  └──────────┘            └──────────┘            └──────────┘      │
│       │                        │                        │           │
│       ▼                        ▼                        ▼           │
│  4. DECISION ENGINE      5. DOWNLOAD              6. IMPORT        │
│  (Specifications)        (Client Send)            (File Match)     │
│       │                        │                        │           │
│       ▼                        ▼                        ▼           │
│  ┌──────────┐            ┌──────────┐            ┌──────────┐      │
│  │ Evaluate │  ───────►  │ Send to  │  ───────►  │ Import & │      │
│  │ 30 Specs │  Approved  │ Client   │  Complete  │ Rename   │      │
│  └──────────┘            └──────────┘            └──────────┘      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Master Bug Registry

### Category 1: Search Query Construction Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| SQ-1 | Title/scene code search sends `Limit: 0` and `Categories: []` to Prowlarr when ReleaseDate is null | [#913](https://github.com/Whisparr/Whisparr/issues/913) | **CRITICAL** | `NewznabRequestGenerator.cs` | ~115-126 |
| SQ-2 | Wrong date format sent to indexers (yy.MM.dd vs dd.MM.yyyy mismatch) | [#58](https://github.com/Whisparr/Whisparr/issues/58) | **HIGH** | `NewznabRequestGenerator.cs` | ~115-126 |
| SQ-3 | Studio names with spaces cause zero search results | Community/Discord | **HIGH** | `NewznabRequestGenerator.cs` | Title cleaning |
| SQ-4 | Search query doesn't include scene name as fallback | [#115](https://github.com/Whisparr/Whisparr/issues/115) | **MEDIUM** | `NewznabRequestGenerator.cs` | GetSearchRequests |
| SQ-5 | No results from torznab feeds (category mismatch) | [#275](https://github.com/Whisparr/Whisparr/issues/275) | **HIGH** | Indexer category config | - |
| SQ-6 | Search broken for many trackers (only works for some) | [#156](https://github.com/Whisparr/Whisparr/issues/156) | **HIGH** | Indexer search params | - |
| SQ-7 | Site search not working on V2 | [#492](https://github.com/Whisparr/Whisparr/issues/492) | **MEDIUM** | V2 search logic | - |

### Category 2: Release Name Parsing Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| RP-1 | Scenes with commas in names fail regex matching | [#590](https://github.com/Whisparr/Whisparr/issues/590) | **HIGH** | `Parser.cs` | Regex patterns |
| RP-2 | Special characters (dots, hyphens) prevent matching | [#177](https://github.com/Whisparr/Whisparr/issues/177) | **HIGH** | `Parser.cs` | Title extraction |
| RP-3 | Brackets in search strings cause failures | [#86](https://github.com/Whisparr/Whisparr/issues/86) | **HIGH** | `Parser.cs` | Regex patterns |
| RP-4 | JAV format (ABC-1234) not parsed correctly | [#403](https://github.com/Whisparr/Whisparr/issues/403) | **MEDIUM** | `Parser.cs` | No JAV patterns |
| RP-5 | VR releases parsed as 2160p Remux on import (but correct on grab) | [#110](https://github.com/Whisparr/Whisparr/issues/110) | **HIGH** | `QualityParser.cs` | VR detection |
| RP-6 | Hash detection false positives reject legitimate release names | Code review | **MEDIUM** | `Parser.cs` | 158-185 |
| RP-7 | Bulk import fails with ArgumentOutOfRangeException in ParseMovieTitle | [#510](https://github.com/Whisparr/Whisparr/issues/510) | **HIGH** | `Parser.cs` | ParseMovieTitle |
| RP-8 | 100+ files in import folder causes parsing skip | [#63](https://github.com/Whisparr/Whisparr/issues/63) | **MEDIUM** | Parser/Import | File limit |

### Category 3: Scene/Movie Matching Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| SM-1 | Wrong scene grabbed when multiple releases on same day (auto vs manual mismatch) | [#299](https://github.com/Whisparr/Whisparr/issues/299) | **CRITICAL** | `MovieService.cs` | FindByStudioAndReleaseDate |
| SM-2 | Fuzzy match threshold of 80% too strict for many valid releases | Code review | **CRITICAL** | `MovieService.cs` | ~798 |
| SM-3 | Multiple matches at same priority ALL cleared instead of disambiguated | Code review | **CRITICAL** | `MovieService.cs` | ~1100 |
| SM-4 | FuzzyMatchReleaseTokens returns (null, 0) when normalized strings empty | Code review | **HIGH** | `MovieService.cs` | ~1251-1253 |
| SM-5 | Date verification removes only match when movie ReleaseDate is null | Code review | **HIGH** | `MovieService.cs` | ~1131-1133 |
| SM-6 | Credits not loaded = performer/character matching silently fails | Code review | **HIGH** | `MovieService.cs` | ~907-928 |
| SM-7 | Cannot add scene when month/day missing from release date | [#285](https://github.com/Whisparr/Whisparr/issues/285) | **MEDIUM** | `MovieService.cs` | Date handling |
| SM-8 | Evil Angel scenes not pulling for year 2020 | [#61](https://github.com/Whisparr/Whisparr/issues/61) | **MEDIUM** | `MovieService.cs` | Year matching |
| SM-9 | Multiple studio matches returns null instead of best-match | Code review | **MEDIUM** | `MovieService.cs` | ~698-701 |
| SM-10 | Roman numeral conversion failures in title matching | Code review | **LOW** | `ParsingService.cs` | ~231-234 |
| SM-11 | Title cleaning too aggressive — removes essential characters | Code review | **MEDIUM** | `Parser.cs` | CleanMovieTitle |
| SM-12 | StashDB dependency blocks adding scenes not yet in StashDB | [#515](https://github.com/Whisparr/Whisparr/issues/515) | **MEDIUM** | Metadata logic | - |

### Category 4: Decision Engine Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| DE-1 | "Unknown Movie" rejection applied inconsistently between auto/manual search | [#299](https://github.com/Whisparr/Whisparr/issues/299) | **CRITICAL** | `DownloadDecisionMaker.cs` | ~86-88 |
| DE-2 | UpgradeSpecification null profile error rejects valid imports | [#431](https://github.com/Whisparr/Whisparr/issues/431) | **HIGH** | `UpgradeSpecification.cs` | profile null |
| DE-3 | IsScene validation boolean logic is error-prone | Code review | **MEDIUM** | `DownloadDecisionMaker.cs` | ~81-82 |
| DE-4 | Custom format score loop (grab→import mismatch→re-grab) | Servarr Wiki | **HIGH** | `CustomFormatService.cs` | Scoring |

### Category 5: Import & Post-Download Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| IM-1 | qBittorrent `stoppedUP` state not recognized (v5.0.0+) | [#260](https://github.com/Whisparr/Whisparr/issues/260) | **HIGH** | QBittorrent client | State mapping |
| IM-2 | V2 not automatically importing correctly matched episodes | [#594](https://github.com/Whisparr/Whisparr/issues/594) | **HIGH** | Import service | - |
| IM-3 | Crashing when importing V1/V2 libraries into V3 | [#340](https://github.com/Whisparr/Whisparr/issues/340) | **HIGH** | Import/migration | - |
| IM-4 | Blank screen while importing movies in V3 | [#984](https://github.com/Whisparr/Whisparr/issues/984) | **MEDIUM** | Frontend | - |
| IM-5 | Import list exclusions logged as error | [#1011](https://github.com/Whisparr/Whisparr/issues/1011) | **LOW** | Import list | - |
| IM-6 | Importing existing scenes fails with ArgumentNullException | [#1005](https://github.com/Whisparr/Whisparr/issues/1005) | **HIGH** | Import service | - |
| IM-7 | "{Original Title}" empty when "Preview Rename" | [#94](https://github.com/Whisparr/Whisparr/issues/94) | **LOW** | Rename service | - |
| IM-8 | Not creating folders (V2) | [#159](https://github.com/Whisparr/Whisparr/issues/159) | **MEDIUM** | Folder creation | - |

### Category 6: Metadata & Configuration Bugs

| ID | Bug | Upstream | Severity | File | Line |
|----|-----|----------|----------|------|------|
| MC-1 | Series haven't updated from metadata source | [#228](https://github.com/Whisparr/Whisparr/issues/228) | **MEDIUM** | Metadata refresh | - |
| MC-2 | Tags get out of whack randomly (V3) | [#265](https://github.com/Whisparr/Whisparr/issues/265) | **MEDIUM** | Tag service | - |
| MC-3 | NFO creation issues and inconsistencies | [#588](https://github.com/Whisparr/Whisparr/issues/588) | **LOW** | NFO writer | - |
| MC-4 | Links in Add New still point to TMDB instead of StashDB | [#231](https://github.com/Whisparr/Whisparr/issues/231) | **LOW** | Frontend | - |
| MC-5 | API load failure on V3 (3.3.219, 3.3.266) | [#1008](https://github.com/Whisparr/Whisparr/issues/1008) | **HIGH** | API/Host | - |
| MC-6 | Failed to Load Whisparr redirect (3.3.219) | [#999](https://github.com/Whisparr/Whisparr/issues/999) | **HIGH** | Frontend/Host | - |

---

## Implementation Plan

### Phase 1: Search Query Construction (CRITICAL - Fix First)

These bugs prevent Whisparr from even finding releases on indexers.

#### 1.1 Fix `Limit: 0` and empty `Categories` when ReleaseDate is null (SQ-1)
**Root Cause:** `NewznabRequestGenerator.GetSearchRequests()` depends on `ReleaseDate` to generate search requests. When `ReleaseDate` is null, `GetDateFormats()` returns empty, the primary search loop never executes.
**Fix:** Add fallback search with just the title/code when no date formats exist. Move external ID search outside the date format loop.
**Files:** `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`

#### 1.2 Fix date format mismatches (SQ-2)
**Root Cause:** Whisparr sends dates in `yy.MM.dd` format but some indexers expect `dd.MM.yyyy` or other formats.
**Fix:** Send multiple date format variants. Add configurable date format per indexer.
**Files:** `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`

#### 1.3 Fix studio names with spaces (SQ-3)
**Root Cause:** Studio names with spaces aren't URL-encoded or slug-ified properly in search queries.
**Fix:** Add title slug search alongside raw title. Normalize spaces to dots/hyphens as alternatives.
**Files:** `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`

#### 1.4 Add scene name as fallback search term (SQ-4)
**Root Cause:** Search only uses studio+date. Many indexers list by scene name.
**Fix:** Add additional search request with scene title when studio+date returns no results.
**Files:** `src/NzbDrone.Core/Indexers/Newznab/NewznabRequestGenerator.cs`

### Phase 2: Release Name Parsing (HIGH - Fix Second)

These bugs prevent valid releases from being parsed into structured data.

#### 2.1 Fix special character handling in regex patterns (RP-1, RP-2, RP-3)
**Root Cause:** Commas, dots, hyphens, and brackets break regex patterns or are stripped too aggressively.
**Fix:** Normalize special characters before regex matching. Add character-tolerant variants of key patterns.
**Files:** `src/NzbDrone.Core/Parser/Parser.cs`

#### 2.2 Add JAV parsing support (RP-4)
**Root Cause:** No regex patterns for JAV format (ABC-1234).
**Fix:** Add dedicated JAV title regex patterns that extract code, studio, and title.
**Files:** `src/NzbDrone.Core/Parser/Parser.cs`

#### 2.3 Fix VR quality parsing inconsistency (RP-5)
**Root Cause:** VR detection logic differs between grab-time and import-time parsing.
**Fix:** Unify VR detection logic to use same code path for both grab and import.
**Files:** `src/NzbDrone.Core/Parser/QualityParser.cs`

#### 2.4 Fix bulk import ArgumentOutOfRange crash (RP-7)
**Root Cause:** ParseMovieTitle hits array bounds issue on certain title formats.
**Fix:** Add bounds checking and defensive parsing for edge-case title formats.
**Files:** `src/NzbDrone.Core/Parser/Parser.cs`

### Phase 3: Scene/Movie Matching (CRITICAL - Core Fix)

These are the heart of the problem — where parsed releases fail to match wanted items.

#### 3.1 Fix multiple-releases-same-day grabbing wrong scene (SM-1)
**Root Cause:** Auto search doesn't apply same "Unknown Movie" rejection as manual search. When studio+date returns multiple scenes, disambiguation fails.
**Fix:** Apply consistent rejection logic between auto and manual search. Use fuzzy title matching to disambiguate when multiple scenes match same studio+date.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs`

#### 3.2 Tune fuzzy match threshold and add tiered matching (SM-2)
**Root Cause:** Hard 80% threshold rejects many valid matches where titles differ slightly.
**Fix:** Implement tiered matching: 90%+ = auto-accept, 70-89% = accept with lower priority, <70% = reject. Make threshold configurable.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs`

#### 3.3 Fix multiple-match clearing logic (SM-3)
**Root Cause:** When multiple matches exist at same priority level with a release date, ALL matches are removed instead of selecting the best one.
**Fix:** Instead of clearing, rank by fuzzy score and select highest. Only clear if scores are identical AND ambiguous.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs` ~line 1091-1109

#### 3.4 Fix empty normalized string crash in FuzzyMatch (SM-4)
**Root Cause:** `FuzzyMatchReleaseTokens` returns `(null, 0)` when either input string normalizes to empty.
**Fix:** Add null/empty guards. Return explicit "no match" result instead of null movie.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs` ~line 1251

#### 3.5 Fix date verification removing match when movie date is null (SM-5)
**Root Cause:** If `verifyDate=true` and movie has no ReleaseDate set, the match is cleared.
**Fix:** Skip date verification when movie ReleaseDate is null (don't penalize missing metadata).
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs` ~line 1131

#### 3.6 Ensure credits are always loaded for matching (SM-6)
**Root Cause:** Credits may not be loaded, causing performer/character matching to silently fail. (Note: we already batch-loaded credits in the earlier optimization commit, but the issue is whether they're loaded at ALL in some code paths.)
**Fix:** Add explicit check that credits are loaded before performer matching. Log warning when credits are missing.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs` ~line 907

#### 3.7 Handle missing month/day in release dates (SM-7)
**Root Cause:** Dates with only year (no month/day) cause scene addition to fail.
**Fix:** Allow year-only dates. Default to Jan 1 when month/day missing.
**Files:** `src/NzbDrone.Core/Movies/MovieService.cs`, date parsing logic

### Phase 4: Decision Engine Consistency (HIGH)

#### 4.1 Unify auto/manual search rejection logic (DE-1)
**Root Cause:** Auto search bypasses "Unknown Movie" rejection that manual search correctly applies.
**Fix:** Route both auto and manual search through same specification pipeline.
**Files:** `src/NzbDrone.Core/DecisionEngine/DownloadDecisionMaker.cs`

#### 4.2 Fix null profile crash in UpgradeSpecification (DE-2)
**Root Cause:** Movie's QualityProfile can be null during specification evaluation.
**Fix:** Add null check for profile. Skip upgrade evaluation when profile is missing.
**Files:** `src/NzbDrone.Core/DecisionEngine/Specifications/UpgradeSpecification.cs`

#### 4.3 Fix custom format score loop (DE-4)
**Root Cause:** Release name matches custom format on grab but file name doesn't on import, causing perpetual re-download.
**Fix:** Store matched custom format at grab time. Use stored format during import comparison.
**Files:** `src/NzbDrone.Core/CustomFormats/CustomFormatService.cs`

### Phase 5: Import & Post-Download (HIGH)

#### 5.1 Add qBittorrent v5.0.0+ state mapping (IM-1)
**Root Cause:** qBittorrent changed `pausedUP` to `stoppedUP` in v5.0.0.
**Fix:** Map `stoppedUP` and `stoppedDL` to appropriate download states.
**Files:** `src/NzbDrone.Core/Download/Clients/QBittorrent/`

#### 5.2 Fix V3 import crashes (IM-3, IM-6)
**Root Cause:** ArgumentNullException during scene import; browser crash during V1/V2 library import.
**Fix:** Add null guards in import pipeline. Handle legacy data formats gracefully.
**Files:** Import service files

### Phase 6: Metadata & Stability (MEDIUM)

#### 6.1 Fix metadata refresh staleness (MC-1)
#### 6.2 Fix tag corruption (MC-2)
#### 6.3 Fix API load failures (MC-5, MC-6)

---

## Execution Priority

```
WEEK 1: Phase 1 (Search Queries) + Phase 3.1-3.3 (Critical Matching)
         - Unblocks the entire pipeline end-to-end
         - Users should see immediate improvement in search results

WEEK 2: Phase 2 (Parsing) + Phase 3.4-3.7 (Remaining Matching)
         - Handles edge cases that Phase 1 misses
         - Special characters, JAV, VR, date formats

WEEK 3: Phase 4 (Decision Engine) + Phase 5 (Import)
         - Ensures correctly matched releases are actually downloaded
         - Fixes post-download import failures

WEEK 4: Phase 6 (Metadata/Stability) + Testing/Regression
         - Polish and edge cases
         - Comprehensive test coverage for all fixes
```

---

## Testing Strategy

Each fix should include:
1. **Unit tests** for the specific parsing/matching logic
2. **Integration tests** with real-world release name samples
3. **Regression tests** to ensure existing correct matches aren't broken

### Test Data Sources
- Release names from GitHub issue reports
- Common naming patterns from major studios
- Edge cases: special characters, multi-word studios, JAV, VR, multiple daily releases

---

## References

- [#402 - "It simply DOES NOT WORK"](https://github.com/Whisparr/Whisparr/issues/402)
- [#913 - Title search sends Limit: 0](https://github.com/Whisparr/Whisparr/issues/913)
- [#299 - Wrong scenes grabbed by auto search](https://github.com/Whisparr/Whisparr/issues/299)
- [#556 - Bypass parser for manual grabs](https://github.com/Whisparr/Whisparr/issues/556)
- [#58 - Wrong date queries](https://github.com/Whisparr/Whisparr/issues/58)
- [#60 - Multiple releases per day exception](https://github.com/Whisparr/Whisparr/issues/60)
- [#590 - Comma matching failure](https://github.com/Whisparr/Whisparr/issues/590)
- [#177 - Special character matching failure](https://github.com/Whisparr/Whisparr/issues/177)
- [#110 - VR quality parsing inconsistency](https://github.com/Whisparr/Whisparr/issues/110)
- [#403 - JAV parsing not supported](https://github.com/Whisparr/Whisparr/issues/403)
- [#510 - Bulk import crash](https://github.com/Whisparr/Whisparr/issues/510)
- [#515 - StashDB dependency blocks new scenes](https://github.com/Whisparr/Whisparr/issues/515)
- [#275 - Torznab category mismatch](https://github.com/Whisparr/Whisparr/issues/275)
- [#285 - Missing month/day in release date](https://github.com/Whisparr/Whisparr/issues/285)
- [#260 - qBittorrent v5 state mismatch](https://github.com/Whisparr/Whisparr/issues/260)
- [#431 - UpgradeSpecification null profile](https://github.com/Whisparr/Whisparr/issues/431)
- [Servarr Wiki - Troubleshooting](https://wiki.servarr.com/whisparr/troubleshooting)
