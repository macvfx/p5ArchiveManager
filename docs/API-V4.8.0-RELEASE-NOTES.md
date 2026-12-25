# P5 Archive Manager API 4.8.0 (build 130) — beta

Choose how large previews are, and find things in Help. Checking, archiving, restoring and deleting work as they did.
Requires macOS 14.6 or later; universal Intel and Apple silicon app.

## New

- **Preview size.** Settings ▸ Archiving ▸ Preview size sets the long side of each generated JPEG: 320, 640 or
  1280 px, the same choices as CopyTrust. 1280 is sharper in P5's single-entry view and has four times the pixels
  of 640. Click *Check plan and save as archive default* to keep the choice.
- **Help has a sidebar.** Help is sorted into 11 topics in four groups, including What's New, in a window you can
  resize. It reopens on the topic you read last.

## Changed

- **New previews are 640 px by default.** They were 1,024 px. Choose 1280 for larger ones. Previews already in P5 are
  not changed. A queue left unfinished by an earlier version finishes at 640.

## Fixed

- **Small videos are no longer enlarged.** A 480×270 clip got a 1024×576 preview; it now stays 480×270.
- **Saving the archive default now applies to *Fill missing previews + metadata* too.** That action could keep using
  older tool choices.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
