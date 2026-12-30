# P5 Archive Manager API 4.8.3 (build 138) — beta

Checks against P5 8.0.7 are safe again for file names with `+`. Requires macOS 14.6 or later; universal Intel and Apple
silicon app.

## Fixed

- **A file that was never archived could be marked safe to delete.** P5 8.0.7 lists `A+B.mov` as `A B.mov`. If a different
  file really called `A B.mov` sat beside it and had a similar size, the check took it for the archived one. Folders had the
  same problem. The app now reads the real name from another field in P5's answer.
- **Archived files with `+` in the name are found again** on 8.0.7.
- Names that contain a literal code such as `^2f` are no longer decoded on 8.0.7.

Servers up to 8.0.6 were not affected, and results there are the same.

## New

- **See how each file was matched.** The proof CSV has four more columns: the matched path in P5, the name P5 listed, which of
  the two the name was read from, and a note. For a file that was not matched, the note says why. The session log has a
  `[MATCH]` line per file while verbose logging is on. This changes no verdict.

## Also in this release

- **A cancelled restore ends as Cancelled**, from the 4.8.2 pre-release. See the [4.8.2 notes](API-V4.8.2-RELEASE-NOTES.md).

## Good to know

- **Don't use Delete against P5 8.0.7 with 4.8.2 or earlier.** Update first.
- P5 sends no full path for some folders above an archived selection. If such a folder has `+` in its name, 8.0.7 gives the app
  no way to open it, and it is reported as an error.

## What to test

- On P5 8.0.7, archive a file `A+B.txt` with a plan that keeps originals. Put a different file `A B.txt` beside it and check
  the folder. `A+B.txt` is archived and `A B.txt` is not.
- Check a folder you archived before. The result is the same as in 4.8.1.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
