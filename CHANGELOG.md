# Changelog

All notable changes to SpaceTree releases. Versions follow [Semantic Versioning](https://semver.org/).

## [1.3.0] - 2026-12-12

Select several items at once, with checkboxes.

- Suggestions, Largest files and Duplicates have a **Select** button. In selection mode every row gets a checkbox, the column header's box selects everything shown, and a bar shows the count and size with **Add to review** and **Done**.
- Ctrl+A turns selection mode on with everything shown selected; Ctrl-click or Shift-click on a second row turns it on too. Esc or Done leaves it, and it closes by itself after adding to the review list.
- In Duplicates, selecting everything picks every copy except the newest in each group, so one copy always stays.

## [1.2.1] - 2026-12-12

Clear answers when an item is too big for the Recycle Bin.

- Items larger than the Recycle Bin's size limit, or on a drive with the Recycle Bin turned off, are now turned away when you add them, with the sizes and what to do. Before, they failed at the last step with "Windows cannot recycle this item".
- The recycle confirmation warns when a batch is bigger than the Recycle Bin, because Windows then permanently removes the oldest Recycle Bin items to make room.
- If Windows still refuses at the last step, the message names the likely cause and confirms nothing was removed.

## [1.2.0] - 2026-12-12

Clearer screens and labels.

- Map labels that don't fit end in "…" and drop their size, instead of being cut off mid-word or mid-number.
- Cleanup colouring shades everything inside a cleanup candidate as reclaimable (for example `deps` inside `target`).
- The folder tree marks only folders with guidance; the top bar's buttons say what they do ("Search · Ctrl+K", a dropdown mark on the location button).
- Duplicates, Changes and History explain themselves when empty, and Changes labels earlier scans by how long ago they were.
- Fixed plurals ("7 entries", "2 copies") and tiny file-type shares now read "<0.1%".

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
