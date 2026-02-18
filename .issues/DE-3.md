# DE-3: IsScene validation boolean logic is error-prone

**Status:** OPEN
**Priority:** MEDIUM
**Category:** Decision Engine

## Description

The IsScene validation check in `DownloadDecisionMaker.cs` uses a complex boolean expression that's difficult to reason about:

```csharp
if (parsedMovieInfo != null && (
    (!parsedMovieInfo.PrimaryMovieTitle.IsNullOrWhiteSpace() && !parsedMovieInfo.IsScene) ||
    (!parsedMovieInfo.StudioTitle.IsNullOrWhiteSpace() && parsedMovieInfo.IsScene) ||
    (!parsedMovieInfo.Code.IsNullOrWhiteSpace() && parsedMovieInfo.IsScene)
))
```

This is fragile and may incorrectly reject releases at the boundary between scene and movie classification.

## Affected File
- `src/NzbDrone.Core/DecisionEngine/DownloadDecisionMaker.cs` ~lines 81-82

## Fix
- Refactor into named methods with clear intent (e.g. `HasValidSceneInfo()`, `HasValidMovieInfo()`)
- Add unit tests for all classification edge cases
