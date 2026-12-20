# PickMatch: notes for coding agents

PickMatch is a desktop app for photographers. The client sends back the photos they picked as WhatsApp copies,
screenshots or small JPGs; PickMatch finds the original RAW/JPG of each one, the user checks the pairs side by
side, and it copies the confirmed originals to a folder. `README.md` describes it from the user's side.

- Repository: https://github.com/MedTaha4Ever/PickMatch (branch `main`). The local folder is still called
  `TahaCull`, the app's old name.
- Microsoft Store: ID `9PF0BD9NSW5Z`, publisher display name TahaProd.
- Owner: MedTaha4Ever. `gh` is logged in on the development machine.

## Layout

| Path | What |
|---|---|
| `src/PickMatch` | Windows app: WinUI 3, Windows App SDK 2.7, .NET 10. Holds **all** the UI code. |
| `src/PickMatch.Desktop` | macOS / Linux app: Uno Platform 7 (Skia). Only a `.csproj` and `Program.cs`; it links the XAML and C# files of `src/PickMatch`. |
| `src/PickMatch.Core` | Reading photos, matching, copying. No UI. |
| `tests/MatchCheck` | Command-line checks, including the self-test that CI runs. |
| `installer/windows/PickMatch.iss` | Inno Setup script for the Windows setup program. |
| `installer/linux/build-deb.sh`, `packaging/linux` | `.deb` package and its desktop entry and icon. |
| `store/listing.md` | Text for the Microsoft Store listing (copied by hand into Partner Center). |
| `.github/workflows/build.yml` | The only workflow: test, build, package, release. |
| `Directory.Build.props` | The version number, and the SkiaSharp version. |
| `global.json` | Pins the .NET SDK (10.0.x) and the Uno SDK version. |

`src/TahaCull`, `src/TahaCull.Core` and `publish/` are leftovers with build output only. They are not in git.

### UI (`src/PickMatch`)

- `MainWindow.xaml` / `MainWindow.xaml.cs`: the whole app is this one window. Code-behind, no MVVM framework.
  Sections in the code-behind: settings, folders (pickers and drag and drop), matching, list and filter,
  choosing a candidate, copying, the large compare view.
- `ViewModels.cs`: `PairItem` (one client picture and its candidates) and `Candidate`.
- `Package.appxmanifest`: used only for the Store build (`-p:StoreBuild=true`). The normal build is unpackaged.
- Settings are saved to `%LOCALAPPDATA%\PickMatch\settings.json`.

### Core (`src/PickMatch.Core`)

- `Library.cs`: scans the photos folder (with subfolders) and groups RAW + JPG copies of one shot into a
  `SourcePhoto`, by file name and capture time.
- `PhotoReader.cs`, `Tiff.cs`: find the JPEG preview stored inside RAW files. RAW files are never developed.
- `Imaging.cs` + `Imaging.Windows.cs` (Windows Imaging) / `Imaging.Skia.cs` (SkiaSharp): decoding.
- `MatchEngine.cs`: matches one client picture. Order: name in the file name, then a name written on the
  picture (OCR), then image similarity. Image similarity always runs, to double-check a name and to give the
  alternatives. Also holds `FileCopier`, which never overwrites.
- `Matcher.cs`: the image similarity scoring.
- `NameReader.cs`, `TextRecognizer.cs`: OCR. Windows uses its built-in text recognition; macOS and Linux use
  Tesseract when it is installed.

## Rules that are easy to break

- **Every UI change must compile for both apps.** `MainWindow.xaml`, its code-behind, `App.xaml` and
  `ViewModels.cs` are shared. Windows-only code goes inside `#if !HAS_UNO`, Uno-only code inside `#if HAS_UNO`.
  Core uses `#if WINDOWS` and the `net10.0` / `net10.0-windows10.0.22621.0` target frameworks instead.
- **Build both apps before pushing** (commands below). The Uno build prints three nullable warnings
  (`Content.XamlRoot`, `Info.ActionButton`); they were there before and are harmless.
- **SkiaSharp must stay the version the Uno SDK uses.** Change `SkiaSharpVersion` in `Directory.Build.props`
  only together with `Uno.Sdk` in `global.json`.
- **Every user-visible change gets a `CHANGELOG.md` entry**, under `## [Unreleased]`, in plain words. CI takes
  the GitHub release notes from this file and fails the release if the version has no section.
- **User-facing text is plain, short English** (the owner and many users are not native speakers): "Choose
  folder", "Find originals", "To check". Follow the wording already in the app and README.
- **Nothing is ever overwritten or changed** in the user's photo folders. Keep it that way.
- The app must not need admin rights and must work offline (`PRIVACY.md` promises it collects nothing).

## Build and test

Needs the .NET 10 SDK. Run from the repository root.

```
dotnet build src/PickMatch -c Debug                                       # Windows app (Windows only)
dotnet build src/PickMatch.Desktop -c Debug -f net10.0-desktop            # macOS / Linux app (also builds on Windows)
dotnet run --project tests/MatchCheck -c Release -f net10.0 -- --selftest # matching self-test, any system
dotnet run --project tests/MatchCheck -c Release -f net10.0-windows10.0.22621.0 -- --selftest   # Windows code path
dotnet run --project src/PickMatch.Desktop -c Release -f net10.0-desktop  # run the Uno app
```

`PickMatch.exe "D:\Shoot" "D:\Shoot\client"` starts matching right away, which is handy for manual testing.
`MatchCheck <photos> <client> expected.tsv` checks matching against real photos (see the top of
`tests/MatchCheck/Program.cs`).

There are no UI tests. A UI change has to be tried by hand in the running app; say so when you could not.

## CI (`.github/workflows/build.yml`)

Runs on every push and pull request. Jobs: `test` (self-test on Windows, Linux, macOS), then `windows` (zip and
setup program, x64 and ARM64, installer tested), `store` (MSIX packages), `linux` (`.tar.gz` and `.deb`, tested),
`macos` (`.zip` and `.dmg`, tested). A full run takes about 5 minutes.

```
gh run list -L 5
gh run watch <run id> --exit-status
gh run view <run id> --log-failed
```

## Releasing

**Owner's standing rule (2026-12-20): every release goes to GitHub and to the Microsoft Store with the same
version number.** When the owner asks for a release, the agent does all of it without asking again: prepares
the version, publishes the GitHub release (the tag), builds the Store packages into the upload folder, and
gives the owner the "What's new" text to paste into the Store. The only step left to the owner is the upload
in Partner Center. Do not release one without the other.

1. Move the `## [Unreleased]` entries in `CHANGELOG.md` into a new `## [x.y.z] - yyyy-mm-dd` section and add
   the link line at the bottom of the file.
2. Set the version in **both** `Directory.Build.props` (`<Version>x.y.z</Version>`) and
   `src/PickMatch/Package.appxmanifest` (`Version="x.y.z.0"`).
3. Update "What's new in this version" in `store/listing.md`. It is the changelog section rewritten as plain
   text (the Store shows no Markdown, 1500 characters at most), and only what a Windows user sees.
4. Commit as `Version x.y.z`, push, and wait for CI to pass.
5. **GitHub release** (all systems): `git tag vx.y.z && git push origin vx.y.z`. CI builds everything again,
   attaches the installers to the release and writes the notes from `CHANGELOG.md`.
6. **Microsoft Store** (done by hand, there is no Store CLI or API key set up):
   - Get the packages: `gh run download <run id> -n PickMatch-store-packages -D <folder>`. This gives
     `PickMatch_x.y.z.0_x64.msixupload` and `PickMatch_x.y.z.0_arm64.msixupload`. On the owner's connection
     this download (128 MB) is very slow and looks hung; building the packages locally from the same commit
     (command below, about 2 minutes) is quicker. The 3.2.0 packages were built that way.
   - In Partner Center → PickMatch → start an update → **Packages**: upload both files and remove the old ones.
     **Store listings**: paste the new "What's new" text. Submit for certification.
   - The Store rejects a package whose version is not higher than the published one.
   - On the owner's machine the upload files are kept in `G:\Dev\PickMatch Store upload` (outside the
     repository). Put both new packages there and copy `store/listing.md` over `Store listing.md`.
7. Check the release: `gh release view vx.y.z` should show the title `PickMatch x.y.z`, the notes and 12 files
   (Windows 4, macOS 4, Linux 4).
8. Finish by giving the owner, in the chat: the link to the GitHub release, the names of the two package
   files, and the "What's new" text ready to paste.

To build the Store packages locally instead of in CI:
`dotnet build src/PickMatch/PickMatch.csproj -c Release -p:StoreBuild=true -p:Platform=x64` (and `ARM64`); the
result is in `src/PickMatch/AppPackages/`. The warning about `mspdbcmf.exe` only means no symbols package is
made; the Store does not need it.

## Things to know

- Drag and drop from Explorer does not reach a window that runs as administrator. This is a Windows rule, not
  a bug in the app.
- The Store package uses the `runFullTrust` capability; the certification note explaining why is in
  `store/listing.md`.
- The Windows setup program and the macOS app are not code-signed. The README explains the warnings to users.
- Commit messages are short and say what changed for the user, e.g. `Fix: clicking a close match did nothing`.

## Status (2026-12-20)

- 3.2.0 adds drag and drop of a folder onto the **Photos** and **Client picks** cards (`Folder_DragOver`,
  `Photos_Drop`, `Client_Drop`, `DroppedFolderAsync` in `MainWindow.xaml.cs`). It compiles for both apps; it has
  not been tried on macOS or Linux, where it depends on Uno's support for drops from the system file manager.
- The "Copy to" folder in the footer does not accept drops yet.
- 3.2.0 is released on GitHub (tag `v3.2.0`). The Store packages are built and waiting in the owner's upload
  folder; the owner uploads them in Partner Center.
