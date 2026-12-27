# Local fixes in this fork

Changes this fork carries on top of upstream [iAPS](https://github.com/Artificial-Pancreas/iAPS).
Check each one is still present after every upstream merge.

Baseline when this note was written (2026-12-26): upstream 8.3.8 (`6cb69e77a`), fork `286c412a2`.

## 1. Stuck loop recovery (iAPS)

**Problem:** if a loop never finished (for example iOS suspended the app during a pump command),
`isLooping` stayed true. The spinner stuck and no new loop ran until the app was force-quit.

**Fix:**
- The loop pipeline fails with "Loop timed out" after 9 minutes, which resets `isLooping`.
- When the app returns to the foreground, a loop in progress for more than 9 minutes is reset.
- Recovery only resets the flag. It never starts a loop, so it makes no dosing decision before
  pump history has been reconciled. Keep it that way.

**Known side effect:** a pump command that finishes after the timeout still delivers, but its record
is only picked up by the next pump history sync.

**Files:** `FreeAPS/Sources/APS/APSManager.swift` (`recoverStuckLoopIfNeeded`, `.timeout` in `loop()`),
`FreeAPS/Sources/Config/Config.swift` (`loopTimeout`)

**Commits:** `aaf084450`, `b74d099d4`, `81e01c671`, `07a41801f`, `3afd34d45`

**Status:** built in GitHub Actions on 2026-09-28, on branch `claude/lucid-wozniak-ntmq34`.

## 2. Dana prime counted as insulin (DanaKit submodule)

**Problem:** the Reservoir/Cannula refill screen primes by sending an ordinary bolus. The pump logs it
as a bolus, and the history sync could import it as delivered insulin (7 U by default).

**Fix:** each prime started from the app is saved in the pump state. The history sync skips a bolus
record only if the amount matches exactly and the time falls inside that prime's window. Each prime
matches one record. An interrupted prime that delivered less is still counted as insulin, on purpose.

**Files:** in `DanaKit/`: `DanaKit/PumpManager/PrimeRecord.swift` (new), `DanaKitPumpManager.swift`,
`DanaKitPumpManager+History.swift`, `DanaKitPumpManagerState.swift`, `DanaKitTests/PrimeRecordTests.swift`

**Commit:** DanaKit `0184fd80f`, on top of upstream's pinned `5872e4452`
(branch `fix/prime-not-counted-as-bolus`)

**Status:** never compiled, not tested on a pump, and **not included in the 8.3.92 build**. The fix
exists only in the local DanaKit checkout, so app-started primes can still be counted as insulin.

**To do:** create our own DanaKit fork and branch, push the commit above to it, point `.gitmodules` and
the DanaKit submodule at it, then rebuild and check a prime on the pump.

## 3. Upstream sync workflow

`1726a5b8f` re-enabled the scheduled upstream sync. It leaves no file difference from upstream today.

## 4. fastlane 2.241 (temporary)

Cherry-picked from upstream `dev` (`b3d1c251d`). With the older fastlane, the build workflow reports a
failure after a successful TestFlight upload. Drop this once it reaches upstream `main`.

**File:** `Gemfile`

## 5. Helper jobs on standard Macs

GitHub had too few `xcode-27` runners, so builds were cancelled while queued. The secrets and certificate
jobs run on `macos-latest` again, as they did before 8.3.9. Only the build job needs `xcode-27`.

**Files:** `.github/workflows/validate_secrets.yml`, `.github/workflows/create_certs.yml`

## 6. Option to skip the pre-checks

A manual run of "4. Build iAPS" has a `skip_checks` option, off by default. It goes straight to the build,
so it needs one Mac instead of five. If signing fails, run "3. Create Certificates" and build again.

**File:** `.github/workflows/build_iAPS.yml`

## Merge log

- 2026-12-26: merged upstream 8.3.9 (`486f85b27`, app version 8.3.92) on `merge/upstream-8.3.9`.
  No conflicts. Upstream did not change its DanaKit version, so fix 2 needed no rework. Newer DanaKit
  (`dev` and `loop-3-dev`) still imports primes as boluses, so fix 2 is still needed.

## Known issue, not fixed

Deleting a bolus from treatment history can silently do nothing. With Nightscout upload on, the local
delete only runs if the Nightscout delete succeeds (`NightscoutManager.deleteInsulin`).
