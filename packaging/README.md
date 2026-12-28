# Packaging

## Scoop

`bucket/sight.json` makes this repository a Scoop bucket. After each release the `scoop` job in
`release.yml` opens a PR `chore(scoop): update the manifest to vX.Y.Z`. Merge it: until then,
Scoop users stay on the previous version. CI on that PR waits for approval (**Approve workflows to
run**) unless a `RELEASE_TOKEN` secret is set.

## winget

`winget/` holds the manifests for the first submission. **Do not submit 0.3.0:** that `sight.exe` needs
`vcruntime140.dll` and does not start on a clean Windows. Wait for the first release that contains the
static CRT fix ([#18](https://github.com/sao-coding/sightline/pull/18)). The files still say 0.3.0 so they
can be validated now. Check them with:

```powershell
winget validate --manifest packaging\winget
winget install --manifest packaging\winget     # needs: winget settings --enable LocalManifestFiles
winget uninstall --manifest packaging\winget
```

One-time steps for the repository owner:

1. Fork [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs) under `sao-coding`.
2. After the release with #18, set `PackageVersion`, `InstallerUrl`, `InstallerSha256`, `ReleaseDate` and
   `ReleaseNotesUrl` to that release and check the files again. Copy them to
   `manifests/s/SaoCoding/Sightline/<version>/` in the fork and open a PR titled
   `New package: SaoCoding.Sightline version <version>`. Sign the Microsoft CLA when asked.
3. After it is merged, create a **classic** personal access token with the `public_repo` and
   `workflow` scopes (fine-grained tokens are not supported by the action) and add it to this
   repository as the secret `WINGET_TOKEN`.
4. Change "coming after the first submission" in the three READMEs to
   `winget install SaoCoding.Sightline`.

From then on the `winget` job submits each release. The files in `winget/` are not updated again.

## crates.io

The name `sightline` belongs to another project, so there is no crates.io package. Use
`cargo install --git https://github.com/sao-coding/sightline --locked`.
