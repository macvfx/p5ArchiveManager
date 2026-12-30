# P5 Archive Manager API 4.8.2 (build 136) — beta, pre-release

A cancelled restore now ends. Checking, archiving and deleting work as they did. Requires macOS 14.6 or later; universal
Intel and Apple silicon app.

This was a pre-release for testing. Its fix is included in [4.8.3](API-V4.8.3-RELEASE-NOTES.md).

**Don't use Delete with this version against P5 8.0.7.** Update to 4.8.3 first.

## Fixed

- **A cancelled restore ends as Cancelled.** After *Cancel Job*, the window could go on showing the last status for up to
  8 hours, and then record that the job was not cancelled. P5 stops listing a job once it is cancelled, and the app now
  recognises that. It usually takes a few seconds.
- **A job cancelled in P5's own interface is noticed too.** The window says *P5 no longer has this job*.

## Good to know

- Files that had arrived before the cancel stay where they are.
- The app asks P5 less often as a restore gets older, so a late cancel takes longer to show: up to about a minute after
  ten minutes.

## What to test

- Start a long restore and press *Cancel Job*. It ends as Cancelled.
- Start another and cancel it in P5. The window says *P5 no longer has this job*.
- Let a normal restore finish.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
