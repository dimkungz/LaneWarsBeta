# LaneWars Launcher

Friends install the game once through a small launcher. After that, each new test build only downloads
the files that changed. Builds are hosted as **GitHub Releases on a public repo**, so no account or
token is needed.

```
Tools\Launcher\
  launcher.json            config template (repo owner/name, optional empty token)
  Build-Launcher.ps1       builds dist\LaneWarsLauncher.exe (54 KB, .NET Framework 4.8 = built into Windows 10/11)
  Publish-Build.ps1/.bat   after packaging: hash, diff, write manifest, fill the upload folder
  PACKAGING_SUGGESTIONS.md chunked paks + Project Version in the menu (not applied)
  src\                     launcher source (C# WinForms)
  Test\Run-LocalTest.ps1   automated test with simulated builds + local HTTP stub
  Test\Run-RealBuildTest.ps1  same with the real Packaged\LaneWars build
  Test\Serve-Folder.ps1    the HTTP stub (stands in for GitHub during tests)
  dist\                    build output (what friends get)
  Releases\<tag>\          prepared releases (upload\ folder + UPLOAD_STEPS.txt)
```

## How it works

- Every release has a `manifest.json` that lists **every** file of the build:
  `path, size, sha256, tag`, plus `parts` (asset name, release tag, size, sha256).
  A file that didn't change keeps pointing at the **older release** that already holds it. So a new
  release only contains the changed files + the manifest.
- Files over 2 GB (today `LaneWars-Windows.ucas`, 5.6 GB) are split into ≤1900 MB parts. The launcher
  downloads the parts, checks each one, joins them and checks the whole file. Parts that didn't change
  are copied from the friend's existing copy instead of downloaded.
- The launcher reads `https://github.com/<owner>/<repo>/releases/latest/download/manifest.json`. That's
  the plain public download URL: it doesn't use the API, so there's no rate limit and no token.
- On the friend's PC: the game goes in `Game\` next to the launcher. `Game\.launcher\` holds a hash
  cache (so starting the launcher doesn't re-hash 7 GB), the installed manifest, the log and unfinished
  downloads (these resume).
- It never touches `%LOCALAPPDATA%` / saves. It refuses any manifest path containing `Saved`, `..`, or an
  absolute path. It only deletes files that the previous manifest installed and the new one dropped
  (an old `.pak` would otherwise still be mounted). Files it didn't install are left alone.

## Publish a new build

1. `PackageLaneWars.bat` (as now) → `Packaged\LaneWars`.
2. Optional: bump `ProjectVersion` in `Config\DefaultGame.ini` (see PACKAGING_SUGGESTIONS.md §3).
   Otherwise pass `-Version 0.4.1`.
3. `Tools\Launcher\Publish-Build.bat`
   - Baseline = the manifest of the **latest GitHub release** (read from `launcher.json`). If that can't
     be read, it uses the newest local `Releases\*\upload\manifest.json` and prints a warning.
   - The **first** release: `Publish-Build.bat -PreviousManifest none`.
   - Dry run that writes nothing: `-HashOnly`. Stop shipping debug symbols: `-Exclude '*.pdb'`.
   - Tag defaults to `build-yyyyMMdd-HHmm`. Override with `-Tag`.
4. Upload `Releases\<tag>\upload\*` exactly as `Releases\<tag>\UPLOAD_STEPS.txt` says (gh CLI):
   create the release as a **draft**, upload, then publish it as **Latest**. That way friends never see a
   half-uploaded release.
5. **Never delete an old release** that a manifest still references. The script prints
   "Releases this manifest needs".

## Give the launcher to friends (once)

1. `Tools\Launcher\Build-Launcher.ps1`
2. Edit `dist\launcher.json`: `repoOwner`, `repoName` (keep `accessToken` empty for a public repo).
3. Zip `LaneWarsLauncher.exe` + `launcher.json` and send it. Friends unzip it into a folder they can
   write to (not Program Files), then run the exe. It installs/updates automatically and Play starts
   `Game\LaneWars.exe`.

Command line (used by the tests): `LaneWarsLauncher.exe --headless [--play] [--repair] [--config file]`.
Log: `Game\.launcher\launcher.log`.

## Testing locally (no GitHub)

```
powershell -ExecutionPolicy Bypass -File Tools\Launcher\Test\Run-LocalTest.ps1        # ~20 s, 22 checks
powershell -ExecutionPolicy Bypass -File Tools\Launcher\Test\Run-RealBuildTest.ps1    # real 6.4 GB build, starts the game
```

## Not done yet / limits

- The launcher doesn't update itself. If `launcher.json` or the exe changes, send it again (rare).
- `accessToken` is sent as a Bearer header, but a **private** repo would need the GitHub API asset
  endpoint instead of the public download URL. That isn't implemented: the repo must be public.
- Downloads run one file at a time. Resume and retries (5 attempts, 60 s stall timeout) are built in.
