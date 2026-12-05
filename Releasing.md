# Releasing

For maintainers.

## Versions

`VERSION` in the repository root holds the version (semver, `1.2.3`). Running
`tools/set-version.sh` copies it into:

- the addon TOC (`## Version:`)
- the plugin's `LoupedeckPackage.yaml` (`version:`)
- the plugin's csproj (`<Version>`, the assembly version the plugin logs)

`/mxk version` shows it in the game.

## Cutting a release

1. Add a section for the new version to `CHANGELOG.md`.
2. Stamp the version and commit:

   ```bash
   tools/set-version.sh 1.2.3
   ```

3. Tag and push the tag:

   ```bash
   git tag v1.2.3 && git push origin v1.2.3
   ```

The **Release** GitHub Actions workflow (`.github/workflows/release.yml`) builds
everything with `tools/build-release.sh`. It then publishes a GitHub Release with
the addon zip, the `.lplug4` and `checksums.txt`. The release notes are the
version's CHANGELOG section, install notes and the generated commit list.

Pushing just the tag also works: the workflow stamps the tag's version into the
build. Running the workflow by hand from the Actions tab builds everything
without publishing and keeps the files as a run artifact.

## Building locally

Needs the .NET 10 SDK, `dotnet tool install --global LogiPluginTool` and `zip`:

```bash
tools/build-release.sh
```

The files go to `dist/`. The addon zip holds only the files git tracks in
`addon/MXKeypadForever` plus `LICENSE`.

## CurseForge

The workflow also runs the [BigWigsMods packager](https://github.com/BigWigsMods/packager)
with `.pkgmeta`. It uploads to CurseForge only on a version tag, and only when both
of these are set:

- the repository secret `CF_API_KEY` (a CurseForge API token)
- the CurseForge project ID in the addon TOC (`## X-Curse-Project-ID: 1853816`)

Otherwise it only packages, and checks that the CurseForge zip has the same files
as the GitHub zip. The packager reads `## Interface: 16001` as WoW Forever
(game version 1.60.1). The Options+ plugin isn't on CurseForge; it's only on
GitHub Releases.

## Art rules

No Blizzard art or Logitech logos in the repository or the packages. Icons are
fetched at runtime (see [[Spell Icons]]). Images in `docs/` are our own art.
