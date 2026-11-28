# turnip-xla

Turnip (Mesa's Vulkan driver for Adreno) packaged for [XIVLauncher-Android](https://github.com/ZeroTheScyther/XIVLauncher-Android).
A fork of [StevenMXZ/Adreno-Tools-Drivers](https://github.com/StevenMXZ/Adreno-Tools-Drivers): branch `xla` keeps
its build script and R3 patch set unchanged, and pins Mesa to the commit we tested, so a release can be rebuilt
exactly. Releases are tagged `v<turnip>-xla` (e.g. `v27.0.0-xla`).

## Differences from upstream

| Commit | What it does |
|---|---|
| Pin Mesa, package as -xla | `build_turnip.sh` fetches Mesa `db900862c6fb` (2026-11-26) instead of `main` (`MESA_COMMIT=main` restores that); the package is named Turnip v27.0.0-xla |

No Turnip patches of our own yet; when there are, they go here one commit each.

## Build

```sh
bash build_turnip.sh          # -> turnip_workdir/Turnip_v27.0.0-xla.zip (downloads NDK r29 and Mesa)
```

The zip is an AdrenoTools package: import it in the launcher (Settings > Graphics driver > Import).

## Credits and license

See CREDITS.md for the people behind the patch set. GPL-3.0 (see LICENSE); Mesa is MIT.
