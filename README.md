# Forge TUI Windows packages

Package manifests maintained by Creature Studio for [Forge TUI](https://forge.runs-on.dev/en/). Downloads use the original tagged GitHub release and SHA-256 verification.

## Scoop (project-maintained bucket)

```powershell
scoop bucket add creature-studio https://github.com/creature-studio/forge-packages
scoop install creature-studio/forge-tui
forge --version
```

Install Git separately if you want Git functionality. Upgrade with `scoop update forge-tui`; uninstall with `scoop uninstall forge-tui`.

This is a project-maintained bucket, not an entry in Scoop Main or Extras. Windows package-manager integration is undergoing CI install testing.

## WinGet

The multi-file community manifest is in `winget/`. The package identifier is `CreatureStudio.Forge`. It has passed local manifest validation; availability in the public WinGet source depends on successful installation testing and Microsoft review. Do not assume it is in the public source yet.

## Links

- [Source and issues](https://github.com/creature-studio/forge)
- [Official releases](https://github.com/creature-studio/forge/releases)
