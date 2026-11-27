# ARealmRecorded Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/UnknownX7/ARealmRecorded> (remote `origin`, default branch `master`).
- Base: `04820b0da6c34dd20505cfec03b41305cd16ae77` ("Update for 7.3 (#40)", authored 2025-08-11). No tag; `git describe` gives `v1.0.1.4-1-g04820b0`. At this commit the project uses `Dalamud.NET.Sdk/13.0.0` and `Version` `1.0.1.5`.
- Last API 13 revision: `24636e093cbac0ad8b68e9f674143dc0ce8468a5` ("Fix solution", 2025-08-10, tag `v1.0.1.5`), the base's child. It changes build configuration only: adds `AppendPlatformToOutputPath=false` to `ARealmRecorded.csproj` and drops the `Any CPU` configurations from `ARealmRecorded.sln`. The branch does not include it.
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `c7a6ca8ff524840d4abd6a6ac2d5306cdbdab92e` ("Initial 7.4 update + search functions for replay selector (#42)", 2025-12-19), first parent `24636e0`. It moves the SDK from `13.0.0` to `14.0.1` and the target framework to `net10.0-windows7.0`. `master` now targets `Dalamud.NET.Sdk/15.0.0`.
- Submodule: `Hypostasis` pinned at `8cd758e77253311500a98950b2a567eee9673346`, unmodified.
- Other remotes compared: none.
- Local commits on `api13`: none.

## Changes

None. The branch is the upstream base unchanged.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory (.NET 9). The SDK's `Sdk.props` (`Dalamud.NET.Sdk/13.0.0`) derives `DalamudLibPath` from `DALAMUD_HOME`; the commands also pass it explicitly. Target `net9.0-windows`, locked restore against `packages.lock.json` (`DalamudPackager` 13.0.0, `DotNet.ReproducibleBuilds` 1.2.25).

```bash
dotnet restore ARealmRecorded.csproj --locked-mode "-p:DalamudLibPath=${DALAMUD_HOME}\\" --nologo
dotnet build ARealmRecorded.csproj -c Release --no-restore "-p:DalamudLibPath=${DALAMUD_HOME}\\" --nologo
```

Last verified (date: Not recorded):

- Build: 0 errors, 18 upstream warnings (CS0649 on unassigned fields in `Game.cs`).
- Package: `bin/Release/ARealmRecorded/latest.zip`.
- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.0.1.5.
- `latest.zip` SHA-256: `e8ac7263a2f015ebd68ef4a1ce11e222f754e95d269c363387798f995773a39e`.
- Deployment: the Release root (`ARealmRecorded.deps.json`, `ARealmRecorded.dll`, `ARealmRecorded.json`) copied to the local plugin directory and matched by SHA-256. The package directory `bin/Release/ARealmRecorded` is excluded, so no nested `ARealmRecorded/ARealmRecorded`.

Upstream has no CI workflow (`.github/` holds only `FUNDING.yml`), so `ARealmRecorded.csproj` and `ARealmRecorded.json` are the authoritative build definition.

## Runtime verification

Confirmed in game: none.

Pending: plugin load and duty-recorder behavior in the Taiwan client.

## Rebase policy

Upstream revisions up to `24636e0` (tag `v1.0.1.5`) stay on API 13; `c7a6ca8` and later target API 14 or newer. Advance the base only within that range, then re-initialize `Hypostasis` at the commit the new base pins. Take any later upstream fix as an individual cherry-pick, and only after it builds against `$DALAMUD_HOME`.
