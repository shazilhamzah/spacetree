<p align="center"><img src="assets/logo.png" alt="SpaceTree" width="96"></p>

# SpaceTree

A small, local-first disk-usage explorer for Windows. See where your space went, get explained cleanup suggestions, and find duplicate files, without an account, a trial or telemetry.

**[Download the latest release](https://github.com/shazilhamzah/spacetree/releases/latest)** (`SpaceTree-<version>-win-x64.zip`)

> **SpaceTree is closed-source freeware.** This repository holds only the downloads, documentation and issue tracker. The application source code is not published. See [LICENSE.txt](LICENSE.txt).

## What it does

- **Fast scans.** Parallel scanning with live progress. Run as administrator for whole-drive scans that read the NTFS master file table directly (read-only), with automatic fallback to the normal scan.
- **Space map.** A nested treemap, a folder tree, the largest files and file-type statistics.
- **Changes.** Each scan is saved as a small local snapshot, so you can see what grew or shrank since an earlier scan.
- **Cleanup suggestions.** Ranked and explained, with a confidence level and the reason for each. Nothing is deleted automatically.
- **Reviewed cleanup.** Items go into a review list; you confirm the exact paths, and SpaceTree moves them to the **Windows Recycle Bin**. It never falls back to permanent deletion.
- **Duplicate finder.** Groups identical files by content (BLAKE3) and always keeps at least one copy.
- **Command line.** `spacetree-cli.exe` offers read-only `scan`, `suggest`, `dupes` and `changes`, with `--json` output.

## Download and run

1. Download `SpaceTree-<version>-win-x64.zip` from the [Releases page](https://github.com/shazilhamzah/spacetree/releases).
2. *(Recommended)* Check the download against `SHA256SUMS.txt` from the same release:
   ```powershell
   Get-FileHash .\SpaceTree-<version>-win-x64.zip -Algorithm SHA256
   ```
3. Extract the zip anywhere and run `SpaceTree.exe`. There is no installer. To uninstall, delete the folder (and optionally `%LocalAppData%\SpaceTree`).

The zip contains `SpaceTree.exe`, `spacetree-cli.exe`, `README.txt`, `LICENSE.txt` and `THIRD-PARTY-NOTICES.txt`.

### First run: Windows SmartScreen

The programs are **not code-signed**, so Windows may show *"Windows protected your PC"* the first time. Click **More info**, then **Run anyway**. Checking the SHA-256 above confirms your file is the one published here.

## Privacy

- SpaceTree works entirely on your computer. It has **no telemetry, no account and no network features**.
- It stores settings, cleanup history (local paths) and scan snapshots in `%LocalAppData%\SpaceTree`. Use *Forget this location's history* in the app, or delete that folder, to remove them.
- It is read-only except for the cleanup you explicitly confirm, which uses the Recycle Bin.

## About the "Source code" downloads on releases

GitHub automatically attaches **Source code (zip)** and **Source code (tar.gz)** to every release. Here they contain only this repository's files (this README, the licence and issue templates). They do **not** contain the application's source, which is not published. Download the `SpaceTree-<version>-win-x64.zip` file instead.

## An honest note on source privacy

Keeping the source private is not the same as keeping the program secret. Compiled programs can still be disassembled and analysed by anyone determined enough. Releases are built to avoid leaking build-machine details, but SpaceTree's logic can be reverse engineered. The licence prohibits that, but a licence cannot physically prevent it.

## Support and feedback

Open an [issue](https://github.com/shazilhamzah/spacetree/issues/new/choose) for bugs or ideas. Please do not include private file names in reports unless you are comfortable sharing them.

See the [changelog](CHANGELOG.md) for what changed in each release.
