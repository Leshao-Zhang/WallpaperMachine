# Verification log

Append-only history of what was actually verified, when, and with what result.
The newest entry goes on top; never rewrite an older entry to match today's
tree. Every entry is evidence about the tree it was taken on, not about the
current one — re-run the relevant checks after integration and add a new entry
instead of reusing an old result. Durable guidance belongs in the sibling docs:
test layers and policy in [README.md](README.md), renderer commands and
regression areas in [renderer.md](renderer.md), manual checks in
[manual-smoke.md](manual-smoke.md). Result bundles and probe output are local
and disposable, so entries state counts and commands rather than artifact
paths.

Entry format, so the log stays skimmable: a one-line summary heading, one short
paragraph of context only when the result needs it, then a bullet per command
with its exit status, counts and any skip. Keep an entry around ten lines. A
fact that will still matter next week is not an entry — promote it to the doc
that owns it (renderer behaviour and known-failing tests to
[renderer.md](renderer.md), build and signing traps to
[../build.md](../build.md)) and cite it from there.

Retention: this file keeps the ten newest entries. Add an entry with
`python3 scripts/log_verification.py --title "…" --line "…"`, which prepends it
and moves whatever falls past ten verbatim into a monthly file under
[archive/](archive/); promote anything durable before it goes. Editing an
entry's recorded result is not allowed.

## 2026-11-29 — Linked-folder moves, source case aliases and removal confirmations

- The case-only source rename failed before the fix on case-insensitive APFS: an incomplete project was eligible and a readable replacement could not retire its old copy. The panel regression passes with temporary source and library directories.
- The five focused scanner, planner, coordinator, panel removal and watcher suites passed all 113 tests. Real bookmarks cover moving a parent during enumeration; deleted, replaced and trashed roots stay unavailable.
- The full macOS gate (`python3 scripts/test.py`) passed all 37 Python modules and 5,572 native tests; 0 failed, 70 skipped, 2 runtime warnings. No live iCloud, physical remount, UI run or Release build.

## 2026-11-29 — Wallpaper usage tracking, Most used sort, and Inspector Usage row (#269)

Added WallpaperUsageStore (UsageStats.json), Installed library Most used sort, and the Inspector Usage row with 6-language localizations and docs.

- `python3 scripts/build.py --renderer-only` — exit 0 (built libwallpaper_bridge.a for worktree tests; no bridge diff)
- `python3 scripts/test.py` (Homebrew Python 3.15) — exit 0; all 37 Python suites passed; XcodeGen regenerated project; native suite 5455 passed, 0 failed, 70 skipped of 5525 in 198s (including 148 tests across WallpaperUsageStoreTests, LibrarySortTests, InstalledBrowserModelTests, InspectorWordingTests, InspectorRenderTests, WallpaperHistoryStoreTests, WallpaperReapplyTests)
- Gaps: live desktop UI inspection and Release app build were not run (not requested); visual layout verified via InspectorRenderTests across all 6 shipped languages.

## 2026-11-29 — Linked-folder removal and transient scan recovery

- Two regression tests reproduced a queued Workshop replacement being authorized for Trash while its original project name was back but unreadable. Tests now cover persisted ownership, a missing/partial manifest, evicted content, and recovery without blocking unrelated known replacements.
- The scanner recovers from a file added during enumeration without a second watcher event; an offline root waits for an event. Preset fallback is covered beside a regular file, directory symlink and temporary cloud placeholder.
- Focused run: 184 passed in ImportTests, LinkedFolderScannerTests, LinkedFolderPlannerTests, LinkedFolderCoordinatorTests and PanelLibraryRemovalTests.
- Full gate: `python3 scripts/test.py` passed 37 Python modules and 5,564 native tests, 0 failed, 70 skipped; two runtime warnings. No live iCloud, desktop UI or Release build.

## 2026-11-29 — Linked presets and renamed sources

- Three preset regression tests failed before the fix: a changing sibling base could be copied, a late sibling could replace the installed fallback, and base-only edits did not settle the preset again.
- Planner regressions reproduced missed departures after deleting a renamed backup and blocked updates beside a differently cased library sibling.
- The focused run of ImportTests, LinkedFolderScannerTests, LinkedFolderPlannerTests and LinkedFolderCoordinatorTests passed all 165 tests.
- Full gate: `python3 scripts/test.py` passed 37 Python modules and 5,558 native tests, 0 failed, 70 skipped; one runtime warning.
- The tests used temporary files and a simulated case-sensitive installed-ID set; no live iCloud, physical remount, desktop UI or Release build.

## 2026-11-29 — Linked updates across renames, cloud eviction and in-place edits

- 178 targeted native tests passed across the scanner, planner, coordinator, importer, FSEvents watcher and panel removal suites.
- python3 scripts/test.py — all 37 Python test modules passed; 5,553 native tests passed, 0 failed, 70 skipped. A previous run on the case-only change spanned system sleep; its four failures passed in isolation and on an unchanged full rerun.
- The real FSEvents regression moved a temporary parent and observed a subsequent file edit. Cloud placeholder cases used temporary APFS files, not a live iCloud service. No physical remount, desktop UI test or Release build.

## 2026-11-29 — Linked-folder identity checks and collision-safe library moves

- Reproduced a source directory replaced after scanning: the old importer overwrote the installed project with unrelated bytes. After the fix the installed directory and its contents survive; source replacement during staging also defers publication.
- Targeted macOS tests: 165 passed for import, planner, scanner, coordinator and cleanup; 38 passed for the final scanner, storage copier and move suites.
- python3 scripts/test.py — 37 Python test modules passed; 5,544 native tests passed, 0 failed, 70 skipped.
- Filesystem regressions used temporary directories on APFS. No physical disk remount, desktop UI test or Release build was performed.

## 2026-11-29 — Linked-folder recovery across storage moves and removals

- The linked-folder, import, storage and panel suites passed 182 focused tests; the final coordinator, move and panel run passed 53 after the last retry changes.
- python3 scripts/test.py: all 37 Python test modules passed. The native suite passed 5,517 tests, failed none and skipped 70.
- The storage tests simulate a volume change with temporary directories and injected volume identities. No physical drive move or desktop/UI run was performed; no Release app was rebuilt.

## 2026-11-28 — Update handover and lock-screen poster recovery

- Local focused run: `python3 scripts/test.py --only DesktopWallpaperTests --only LockScreenWallpaperTests --only QuitReasonTests --only QuitSupervisorTests --only QuitRequestAnswerTests --only PixivDeepBrowsingTests` — exit 0; 274 passed.
- Local full run on `d2ccb327` (Apple silicon, macOS 27.0.1, Xcode 27.2): `python3 scripts/test.py` — exit 0; all 37 Python modules passed. XCTest reported 5,444 passed, 0 failed and 70 skipped out of 5,514 in 123 seconds, with one runtime warning. These are not hosted CI results.
- Regression coverage includes archive replay with poster writing off, already-pruned records, same-size atomic journal replacement, damaged baselines, bounded poster writes and installer requests during an existing quit.
- Not exercised: a real Sparkle install, live desktop/lock-screen handback, or the opt-in asset and network cases. No Release app was built.

## 2026-11-28 — Linked folders (#274)

Settings → Library & Steam → Linked folders: import what a folder gains, optionally mirror deletions. Verified on a Mac with Command Line Tools only (no Xcode).

- `swiftc` harness (LinkedFolder*.swift, DirectoryWatcher, WallpaperImportService + small stubs, an XCTest shim) running the real LinkedFolderPlannerTests and LinkedFolderCoordinatorTests plus a scanner check on a temporary folder — 24/24 passed; a mutated planner (no mass guard, no size-stability wait) failed 7
- `swiftc -typecheck` of every App/ and Shared/ source with an empty Sparkle module — only SoftwareUpdateController's Sparkle symbols unresolved; no error or warning in the files this change touched
- `GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1 python3 scripts/test.py --python-only` — exit 0, 37 modules OK (catalogs, panel localization, doc links)
- Not run: the XCTest suite (`python3 scripts/test.py`), XcodeGen, an app build and the Settings page drawn; no folder was linked in a running app

## 2026-11-27 — Christmas seasonal look and Liquid Glass window appearance (#267)

- Command: python3 scripts/brand.py --seasonal
- Result: regenerated AppIconHalloween.imageset/halloween.png and AppIconChristmas.imageset/christmas.png
- Command: python3 scripts/test.py
- Result: all 37 Python test modules (748 tests, including brand, design tokens, localization catalogs, doc links) passed; XcodeGen regenerated project; native suite 5434 passed, 0 failed, 70 skipped of 5504 in 167s
- Coverage added: AppThemeTests (Christmas dates, mutual exclusivity, Liquid Glass preview/commit/validation), AppIconImageTests, SurfacePaletteTests (Christmas WCAG contrast & miniatures), PanelThemeTests (Liquid Glass opacity curve & window style), AppearanceSettingsTests, LibraryTileRulesTests, ShellRenderTests, SettingsSectionsLocalizationTests, WallpaperBackupTests, test_brand.py
- Not run: Release build (not requested) and live desktop visual check of Liquid Glass translucency, Reduce Transparency toggle, and Christmas Dock icon/horizon on screen
