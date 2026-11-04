# Changelog

All notable changes to SpaceTree releases. Versions follow [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-11-04

First public release.

- Fast parallel scans; whole-drive scans use the NTFS master file table when run as administrator.
- Space map, folder tree, largest files, file types and a Changes view (what grew or shrank since an earlier scan).
- Ranked, explained cleanup suggestions with a review-first queue that moves items to the Recycle Bin and never deletes automatically.
- Duplicate finder (BLAKE3) that always keeps one copy.
- Read-only command-line tool, `spacetree-cli.exe`.
- Local only: no telemetry, no account, no network use.
