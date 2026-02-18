# RP-6: Hash detection false positives reject legitimate release names

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Release Name Parsing

## Description

Parser rejects release names that match hash-like patterns (32-char alphanumeric, 24-char lowercase, etc.) before attempting any parsing. Some legitimate release names may trigger these patterns.

## Affected File
- `src/NzbDrone.Core/Parser/Parser.cs` lines 158-185

## Fix
- Review hash detection regex patterns for false positive rate
- Consider moving hash detection after title extraction as a fallback rejection
