# Test results: `Set-ADTEnvironmentVariable -Append` fix (#2405)

Results for the fix in [`src/PSADT/Utilities/EnvironmentUtilities.cs`](src/PSADT/Utilities/EnvironmentUtilities.cs),
on top of upstream tag `4.2.0-rc2` (`2ce3910`). Run on 2026-12-01.

## Environment

| | |
|---|---|
| OS | Windows 11 Enterprise 10.0.26300, x64 |
| .NET SDK | 10.0.401 (runtimes 10.0.12 and 8.0.34) |
| .NET Framework | 4.8.1 (runs the net472 test hosts) |
| PowerShell | 7.6.10 (build and Pester) |
| Pester | 6.2.0 (repo requires 6.1.0 or later) |
| Elevation | Not elevated, interactive user session |
| Build command | `Invoke-ADTModuleBuild -Steps DotNet` from `modules\PSAppDeployToolkit.Build` |

The `DotNet` step builds `PSADT.slnx` and `PSADT.Invoke.slnx` in Release and Debug, and runs every C# test project after
each build. The figures below are from the Debug pass. The Release pass gave identical totals.

## Summary

| Suite | rc2 (unfixed) | With fix |
|---|---|---|
| Full C# suite, `PSADT.slnx` (Release and Debug, net472 + net8.0) | not run | **7,377 total, 7,332 passed, 0 failed, 45 skipped** |
| `PSADT.Invoke.slnx` (Release and Debug, net472) | not run | **15/15 passed** |
| `EnvironmentUtilitiesTests` (xUnit, net472 + net8.0) | **14 of 94 failed** | **94/94 passed** |
| `Set-ADTEnvironmentVariable.Tests.ps1` (Pester) | not run | **18/18 passed** |

## C# suite by project (Debug pass)

| Test project | Framework | Total | Passed | Failed | Skipped |
|---|---|---:|---:|---:|---:|
| PSADT.Tests | net472 | 1,930 | 1,914 | 0 | 16 |
| PSADT.Tests | net8.0 | 1,930 | 1,910 | 0 | 20 |
| PSADT.Interop.Tests | net472 | 525 | 523 | 0 | 2 |
| PSADT.Interop.Tests | net8.0 | 523 | 521 | 0 | 2 |
| PSAppDeployToolkit.Tests | net472 | 475 | 475 | 0 | 0 |
| PSAppDeployToolkit.Tests | net8.0 | 475 | 475 | 0 | 0 |
| PSADT.UserInterface.Interfaces.Tests | net472 | 338 | 337 | 0 | 1 |
| PSADT.UserInterface.Tests | net472 | 307 | 307 | 0 | 0 |
| PSADT.UserInterface.Tests | net8.0 | 307 | 307 | 0 | 0 |
| PSADT.ClientServer.Server.Tests | net472 | 208 | 208 | 0 | 0 |
| PSADT.ClientServer.Server.Tests | net8.0 | 208 | 208 | 0 | 0 |
| PSADT.ClientServer.Client.Tests | net472 | 73 | 73 | 0 | 0 |
| PSADT.CodeAnalysis.Tests | net472 | 17 | 17 | 0 | 0 |
| PSADT.CodeAnalysis.Tests | net8.0 | 17 | 17 | 0 | 0 |
| PSADT.PowerShellTestFixture.Tests | net472 | 12 | 12 | 0 | 0 |
| PSADT.PowerShellTestFixture.Tests | net8.0 | 12 | 12 | 0 | 0 |
| PSADT.WindowsRuntime.Tests | net472 | 10 | 8 | 0 | 2 |
| PSADT.WindowsRuntime.Tests | net8.0-windows10.0.22621.0 | 10 | 8 | 0 | 2 |
| **PSADT.slnx total** | | **7,377** | **7,332** | **0** | **45** |
| PSADT.Invoke.Tests | net472 | 15 | 15 | 0 | 0 |

### Skipped tests

All 45 skips are the suite's own environment guards. None of them involve environment variables.

| Skip reason (from the test) | net472 | net8.0 |
|---|---:|---:|
| Requires the privilege to read another process's memory (`ProcessVersionInfoTests`, `RunningProcessInfoTests`) | 13 | 13 |
| Requires the net472 test host on 64-bit Windows / runs code in 32-bit Windows PowerShell (`CallerProcessInfoTests`, `ProcessUtilitiesTests`) | 0 | 4 |
| Requires the privilege to take ownership of a file or directory (`FileSystemUtilitiesTests.SetOwner_*`) | 2 | 2 |
| Requires an elevated interactive desktop (`ProcessTokenProviderTests`) | 1 | 1 |
| Requires an elevated caller (`NativeMethodsTests.OpenSCManager_IsGrantedWithElevation`) | 1 | 1 |
| Requires a live DirectWrite font face (`SafeFontTableHandleTests`) | 1 | 1 |
| Requires a Windows build older than 18362 (`NotificationsUtilitiesTests`, `ShellUtilitiesTests`) | 2 | 2 |
| Only LocalSystem drawing a dialog suppresses links (`FluentDialogTests`) | 1 | 0 |
| **Total** | **21** | **24** |

## The new tests on rc2 vs with the fix

The 7 new `EnvironmentUtilitiesTests` were also run against the unmodified rc2 `EnvironmentUtilities.cs`, to confirm they
catch the bug rather than passing either way.

| Test | rc2 net472 | rc2 net8.0 | Fixed net472 | Fixed net8.0 |
|---|---|---|---|---|
| `AppendLeavesTheListAloneWhenTheEntryIsAlreadyPresent(appended: "C:\\c")` | Failed | Failed | Passed | Passed |
| `AppendLeavesTheListAloneWhenTheEntryIsAlreadyPresent(appended: "c:\\C")` | Failed | Failed | Passed | Passed |
| `AppendLeavesTheListAloneWhenTheEntryIsAlreadyPresent(appended: " C:\\c ")` | Failed | Failed | Passed | Passed |
| `AppendComparesWholeEntriesRatherThanSubstrings` | Failed | Failed | Passed | Passed |
| `AppendAddsOnlyTheMissingEntriesOfAMultiEntryValue` | Failed | Failed | Passed | Passed |
| `AppendDoesNotDoubleATrailingSeparator` | Failed | Failed | Passed | Passed |
| `AppendLeavesAPersistedListAloneWhenTheEntryIsAlreadyPresent` (User hive, REG_EXPAND_SZ) | Failed | Failed | Passed | Passed |

On rc2 the other 40 `EnvironmentUtilitiesTests` per framework still passed (80 of 94). The pre-existing append tests
(`AppendsWithinTheProcessScope`, `AppendsToTheTargetScopeRatherThanTheProcess`, `AppendsWithoutExpandingWhatIsAlreadyThere`,
`AppendsAsExpandableWhenAskedEvenOntoAPlainValue`) pass both before and after the fix.

## Pester: `Set-ADTEnvironmentVariable.Tests.ps1`

Run against the development module built above, with Pester 6.2.0.

```
Describing Set-ADTEnvironmentVariable
 Context This process
   [+] Sets the variable
   [+] Replaces an existing value
   [+] Leaves the variable alone with -WhatIf
 Context A nominated target
   [+] Sets the variable for this process
   [+] Shows up on the Env drive
   [+] Appends to an existing list
   [+] Leaves a list alone when what was appended is already in it
   [+] Leaves a multi-entry list alone when what was appended is already in it      <- new
   [+] Appends an entry that only occurs inside a longer one                         <- new
   [+] Removes one entry from a list
   [+] Leaves the variable alone with -WhatIf
 Context A target that is not this process
   [+] Appends to what the target holds, not to what this process holds
   [+] Removes from what the target holds, not from what this process holds
   [+] Appends nothing to a target holding nothing, whatever this process holds
 Context Input Validation
   [+] Refuses a blank variable name
   [+] Refuses a blank value
   [+] Refuses appending and removing at once
   [+] Refuses a target it does not know
Tests Passed: 18, Failed: 0, Skipped: 0, Inconclusive: 0, NotRun: 0
```

The pre-existing "Leaves a list alone when what was appended is already in it" test uses a single-entry list (`first` +
`first`). Replacing the list with the appended value gives the same result there, so it couldn't catch this bug.

## GitHub Actions (`module-build.yml`)

Upstream's workflow came with the snapshot and runs `build.ps1` under Windows PowerShell 5.1 on every push.

| Run | Commit | Result | Cause |
|---|---|---|---|
| #1 | `ab25643` | Failed (C# build) | The analyzer errors described under Build notes, fixed in `6369c84`. |
| #2 | `293a041` | Failed (Pester): 4,664 passed, the **2 new** `Set-ADTEnvironmentVariable` tests failed | C# build, all C# tests and every Analyze check passed. The Pester tests ran against the **rc2 DLLs committed in `modules\PSAppDeployToolkit\lib`**, not the fixed source. |

Why run #2 used the old DLLs:

- Upstream commits the module's compiled DLLs together with C# source changes.
- `Invoke-ADTDotNetCompilation` only rebuilds them into the module when git shows source changes newer than the committed
  DLLs.
- The workflow checks out with `fetch-depth: 1`, so the DLLs and the source appear to share one commit date and the build
  logged "debug build not required".
- The failing output was exactly the rc2 behaviour: `'third'` and `'C:\Tools\bin'`.

The fix is to commit the rebuilt DLLs, as upstream does. With them, `Set-ADTEnvironmentVariable.Tests.ps1` passes 18/18 under
Windows PowerShell 5.1.26100 (net472 DLLs) as well as PowerShell 7.6 (net8.0 DLLs).

## Build notes

- The repo's analyzers run as errors. The first build of the fix failed on RCS1112 / MA0029 (two chained `Where()` calls)
  and RCS1141 (missing `<param>` on a `[Theory]` test). Both were fixed in commit `6369c84`, with the logic unchanged.
- Raw `.trx` files aren't included because they contain the test machine's name, user account and local paths.
