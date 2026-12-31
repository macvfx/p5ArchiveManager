# P5 Archive Manager API 4.10.0 (build 141) — beta

See what an archived file is before you act on it, in an app with a shorter name and a simpler title bar. Requires macOS 14.6 or
later; universal Intel and Apple silicon app.

## New

- **Preview and metadata in File provenance.** After a check, open **Check Details ▸ File provenance** and click a file. A panel
  beside the list shows its preview, handle, copies, tapes, archive dates and filled metadata fields from P5. This helps most when
  only a stub is left on disk.
- **A sidebar button** above the list, or ⇧⌘I, shows and hides the panel, as in P5 Archive Search.
- **Right-click a file ▸ Copy Details** copies its path, sizes, dates and tape. The lines in this list are no longer selectable text.
- P5 is asked only about the file you click, and nothing in P5 is changed.
- **The app is now called P5 Archive Manager** and shows its name once, in the title bar. Servers, passwords, history and receipts
  stay as they are. The app file, the DMG and these releases keep *API* in their names.
- **The server menu, the connection and Settings are in the title bar.** Retest Connection is in the server menu.
- **If P5 can't be reached, rejects the login or has no saved password,** the reason is at the top of the window.

## Good to know

- The panel is for recognising a file. A preview or metadata never makes a file count as archived or safe to delete.
- *No preview in P5* is normal for audio, documents and files archived without one.
- Video previews are not played. The panel says when a preview is a video.
- This release includes the changes of 4.9.0, which was not published separately.

## What to test

- Click a video, an audio file and a file that is not archived. Each says what P5 has.
- Open the panel with the sidebar button before choosing a file. It asks you to choose one.
- Switch servers from the title bar. The connection and index under the name follow.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
