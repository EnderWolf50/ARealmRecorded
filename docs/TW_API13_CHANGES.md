# ARealmRecorded Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/UnknownX7/ARealmRecorded> (remote `upstream`, default branch `master`). The fork is remote `origin`.
- Base: `24636e093cbac0ad8b68e9f674143dc0ce8468a5` ("Fix solution", 2025-08-10, tag `v1.0.1.5`), the last API 13 revision. The project uses `Dalamud.NET.Sdk/13.0.0` and `Version` `1.0.1.5`. Until 2026-11-27 the branch sat one commit earlier, at `04820b0` ("Update for 7.3 (#40)"); `24636e0` adds only `AppendPlatformToOutputPath=false` to `ARealmRecorded.csproj` and drops the `Any CPU` configurations from `ARealmRecorded.sln`.
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `c7a6ca8ff524840d4abd6a6ac2d5306cdbdab92e` ("Initial 7.4 update + search functions for replay selector (#42)", 2025-12-19), first parent `24636e0`. It moves the SDK from `13.0.0` to `14.0.1` and the target framework to `net10.0-windows7.0`. `master` now targets `Dalamud.NET.Sdk/15.0.0`.
- Submodule: `Hypostasis` pinned at `8cd758e77253311500a98950b2a567eee9673346`, unmodified.
- Other remotes compared: none.
- Local commits on `api13`: none.

## Changes

- Traditional Chinese (Taiwan) interface localization: added `Loc.cs`, embedded `Localization/zh-TW.json` (42 catalog entries) in `ARealmRecorded.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and wrapped player-facing UI, tooltip, settings, and error strings in `ARealmRecorded.cs`, `Game.cs`, `PlaybackControlsUI.cs`, `ReplayListUI.cs`, and `ReplayManager.cs` with `Loc.T`/`Loc.F` (active only when Dalamud's `UiLanguage == "tw"`, falling back to English otherwise). Hard-coded the two manifest fields the catalog cannot reach: `Punchline` and `Description` in `ARealmRecorded.json`.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory (.NET 9). The SDK's `Sdk.props` (`Dalamud.NET.Sdk/13.0.0`) derives `DalamudLibPath` from `DALAMUD_HOME`; the commands also pass it explicitly. Target `net9.0-windows`, locked restore against `packages.lock.json` (`DalamudPackager` 13.0.0, `DotNet.ReproducibleBuilds` 1.2.25).

Build command, run from the repository root:

```bash
dotnet restore ARealmRecorded.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build ARealmRecorded.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `035958125`:

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.0.1.5.
- Package: `bin/Release/ARealmRecorded/latest.zip`.
- `latest.zip` SHA-256: `ad0e468947b8b70338d29e0e1c34868eecf65e2b66c8933a3b58dfa8d89282da`.

This build supersedes the earlier `latest.zip` SHA-256 `e8ac7263…`. An earlier build reported 0 errors and 18 upstream warnings (CS0649 on unassigned fields in `Game.cs`).

Deployed on 2026-11-27 to `<deployRoot>/ARealmRecorded`, every file verified by SHA-256 against the Release output, with the package subfolder excluded. The Release root (`ARealmRecorded.deps.json`, `ARealmRecorded.dll`, `ARealmRecorded.json`) was copied, so there is no nested `ARealmRecorded/ARealmRecorded`. `<deployRoot>` is the machine's plugin collection folder, recorded in the home repo's gitignored `.local/dalamud.json`.

Upstream has no CI workflow (`.github/` holds only `FUNDING.yml`), so `ARealmRecorded.csproj` and `ARealmRecorded.json` are the authoritative build definition.

## Runtime verification

Confirmed in game: none.

Pending:
- Plugin load and duty-recorder behavior in the Taiwan client.
- With Dalamud language set to `tw`, open Duty Recorder and verify the expanded replay list (columns, tooltips, context menu, settings) and playback controls overlay (tooltips, settings) display in Traditional Chinese; then switch Dalamud to English and verify the interface reverts to English.

## Rebase policy

Upstream revisions up to `24636e0` (tag `v1.0.1.5`) stay on API 13; `c7a6ca8` and later target API 14 or newer. Advance the base only within that range, then re-initialize `Hypostasis` at the commit the new base pins. Take any later upstream fix as an individual cherry-pick, and only after it builds against `$DALAMUD_HOME`.
