# P5 Archive Manager API 4.10.2 (build 145) — beta

Fixes previews and metadata on P5 servers where the app got some metadata field names wrong. Requires macOS 14.6 or later; universal
Intel and Apple silicon app.

## Fixed

- **"P5 returned HTTP 404" when checking or making previews and metadata.** The app replaced a part of some
  field names with a placeholder, then asked P5 for names it does not have. This was a fault in the app, not in P5. It stopped the
  check, *Fill missing previews + metadata* and the field setup for the whole index. Names, paths, handles and values are now used
  exactly as P5 sends them, and a placeholder is never sent to P5.
- **One field that can't be read no longer stops the others.** The app skips it, leaves it unchanged in P5, and
  **Preview and metadata status…** names it.
- **Files that could not be checked are counted as not checked.** Before, the session log could say that no previews were missing
  when no file had been checked.
- **Fill missing previews + metadata no longer stops after each file** on network storage. The app checked an update once, right
  after sending it, when the Mac could still show a preview file that P5 had already taken. It now looks again for up to a minute and
  goes on with the next file meanwhile. No update is sent twice.
- **If P5 refuses a part of an update,** the file is marked *Partly saved*, *What P5 answered* shows the reason, and the rest goes on.

## New

- **Cancel queue…** gives up a saved queue, also one from an earlier version. It is in the queue window and in **Tools ▸ Archive
  previews + metadata**. P5 is not contacted: previews and metadata already there stay, and the app says how many. Receipts are kept,
  and the originals are no longer held.

## What to test

- Check a folder that is in P5, then open **Preview and metadata status…** under the results.
- Resume a queue that was stuck. It should finish by itself. Cancel one you don't want any more, and check in P5 any file the app
  calls *sent but not confirmed* before you delete its original.
- Use **Fill missing previews + metadata…** on one test file without a preview.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
