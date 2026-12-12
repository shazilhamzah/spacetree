# Changelog

All notable changes to SpaceTree releases. Versions follow [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-12

Faster cleanup review and recycling.

- Adding large folders to the review list is much faster: a 14,000-file build folder went from about 20 seconds to about 0.3 seconds. The check for files open in other programs no longer makes antivirus software scan every file, and folder checks run in parallel.
- Everything in the review list now goes to the Recycle Bin in one Windows operation, with one progress dialog and one Undo entry. Recycling 30 small files went from about 3.6 seconds to about 0.5 seconds.
- If one item fails its final check, the others are still recycled; that item stays in the list with the reason. Safety checks are unchanged, and SpaceTree still never deletes permanently.

## [1.0.0] - 2026-11-04

First public release.

- Fast parallel scans; whole-drive scans use the NTFS master file table when run as administrator.
- Space map, folder tree, largest files, file types and a Changes view (what grew or shrank since an earlier scan).
- Ranked, explained cleanup suggestions with a review-first queue that moves items to the Recycle Bin and never deletes automatically.
- Duplicate finder (BLAKE3) that always keeps one copy.
- Read-only command-line tool, `spacetree-cli.exe`.
- Local only: no telemetry, no account, no network use.
