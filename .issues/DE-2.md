# DE-2: UpgradeSpecification null profile error rejects valid imports

**Status:** OPEN
**Priority:** HIGH
**Category:** Decision Engine
**Upstream:** [Whisparr/Whisparr#431](https://github.com/Whisparr/Whisparr/issues/431)

## Description

Import fails with `[Permanent] UpgradeSpecification: Value can not be null. (Parameter 'profile')`. The movie's QualityProfile is null during specification evaluation, causing a crash instead of a graceful fallback.

## Fix
- Add null check for QualityProfile in UpgradeSpecification
- Skip upgrade evaluation when profile is missing rather than crashing
- Log warning about missing profile
