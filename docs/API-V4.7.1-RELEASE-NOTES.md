# P5 Archive Manager API 4.7.1 (build 129) — beta

A small update to 4.7.0. Checking, archiving, restoring, deleting, previews and metadata work as they did.
Requires macOS 14.6 or later; universal Intel and Apple silicon app.

## Fixed

- **The main window says what the app is for.** The caption under the app's name described the app's technology. It
  now reads "Confirm what’s archived in P5, then safely delete, archive, or restore a project’s media." In a narrow
  window it wraps instead of being cut off.

## New in Help

- **JPEG validation before attachment.** How a generated preview is checked before it is sent to P5: it must decode
  fully and fit within 50 MiB and 20 megapixels, and a preview that changes after review is held. These are the checks
  4.7.0 already made. They do not prove that the original media is healthy or that P5 displays the preview.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
