# Previews, metadata and field setup

For P5 Archive Manager API 4.7.0 and later (beta). Requires macOS 14.6 or later on Intel or Apple silicon. Test on disposable media and verify the result in your P5 environment.

## Which files get a preview

| File | Preview | How it is made |
|---|---|---|
| Video | Yes | One frame, taken 10% of the way in or at 30 seconds, whichever comes first. If that fails, the first frame. If it is black, the app tries the middle, a quarter and three quarters of the way in, then the first frame (since 4.8.1). A video with only black frames still gets a preview, and its details say so. Needs ffmpeg, and a format it can read. |
| Still image | Yes | A smaller JPEG copy, for formats macOS can open. Does not need ffmpeg. |
| Audio | No | Shown as *Not applicable*. Its metadata is still read. |
| Documents, logs, checksum lists, archives, links | No | Not treated as media. |

A file whose format the tools can't read gets no preview and shows a warning. Its metadata can still be used if it could be read. Your original files are not changed.

## One-time setup

In Settings ▸ Previews & Metadata (Settings ▸ Archiving before 4.8.1), select a non-deleting plan/client for optional fresh archive enrichment. Check in P5 that preview/metadata callbacks are absent; the app reads retention flags but the tested REST response does not expose callback configuration. Configure ffmpeg/ffprobe and optional ExifTool on this Mac. Missing tools are reported and useful results remain available.

For metadata fields, open Metadata fields and mappings, select an index and Read fields / verify outcome. Choose CT-compatible, Generic media or Map existing fields. CT-compatible media fields do not require CopyTrust. Generic names/labels are editable before creation. Existing fields can be reused without creating anything. Review the comparison, then Save mappings only or explicitly Add missing fields and save mappings. Existing IDs, labels, types and entry values are kept. Protected CopyTrust tracking/hash fields and incompatible definitions cannot be overwritten.

Profiles are server/account/index scoped and shared by new archive enrichment, fill-missing and coverage. Pending queues keep their original mappings. Keep other P5 field editors closed while adding fields. If an add is uncertain, Read fields / verify outcome before any new action; explicit acceptance of the current P5 field list is available for manual reconciliation. No add is automatically retried.

## Fresh and existing media

For new files, enable Generate previews and add metadata after archiving in the normal Archive sheet. For matching existing archives, use Fill missing previews + metadata after checking the folder; select the index and originating P5 client. The existing-entry action never rearchives and preserves previews/populated values. Neither route invents unavailable facts or overwrites a CopyTrust hash.

If *Pause to review results before adding previews and metadata* is on, the app archives the files and then stops. Click **Review and send…**, check the results, then **Apply previews + metadata…**. If more batches are waiting, click **Resume queue**. Turn the setting off to send without stopping; it is off by default.

Wait for green Completed and inspect aggregate outcomes/receipts. Close and refresh folder re-checks archive state. Read-only preview/metadata status then shows present, missing, not applicable or unknown coverage. Nothing needs adding disables fill-missing when supported previews and available mapped values are current. Preview and metadata status opens per-file details. WAV/audio previews may be Not applicable. A reported existing clip path is not a download/decode test of the preview bytes.

## Batches and temporary storage

Enrichment queues accept 1–1,000 matching files and process 25-file children; fresh archive requests also stay below 800 KB. Pause after a batch and reopen/resume from Tools › Archive previews + metadata. Uncertain delivery requires read-only verification, never a blind resend; since 4.10.2 *Resume queue* does that by itself. **Cancel queue…** (4.10.2+) gives up an unfinished queue without contacting P5, and the originals are no longer held. Ordinary checks are not capped at 1,000 by this feature.

JPEGs stage in unique hidden folders beside the originals. This Mac must be able to write there; P5 must be able to import the exact staged path. REST sends the path, not the JPEG bytes. Confirmed consumed staging is removed. Settings storage usage/cleanup reclaims only completed preview caches, retaining compact receipts and unfinished/uncertain recovery data. Schema receipts are retained too.

**Preview size** (since 4.8.0) in Settings ▸ Previews & Metadata sets the long side of each generated JPEG: 320, 640 (default) or 1280 px. Click *Check plan and save as archive default* to keep the choice. Smaller media keeps its own size. Previews already in P5 are not changed, and a saved queue keeps the size it started with.

A generated JPEG must decode fully and fit within 50 MiB and 20 megapixels. Manager reads it again before staging and checks the staged copy too. If a reviewed preview is damaged, missing or changed, its update is held: use Read and compare again to make a new one. This does not prove that the original media is healthy or that P5 displays the preview.

Text receipts, MHL/CSV/log artifacts and aliases are not video. Evidence classification is a role, not proof of hash verification. Proxies require supporting receipt context to be classified as proxies. Source files/paths are unchanged, and populated incorrect old metadata is not automatically corrected.

## Suggested first test

Use two disposable online originals on a plan that keeps sources. Archive without enrichment, re-check, fill missing, then verify the same entry handles/archive times plus the new preview/metadata in P5 Archive Search. Re-check again: expect Nothing needs adding and no new archive job or update. Separately test field creation on a disposable index; the existing CT fields can be tested by reuse/Save mappings only without schema mutation.

See the [4.10.2](API-V4.10.2-RELEASE-NOTES.md), [4.10.0](API-V4.10.0-RELEASE-NOTES.md), [4.8.3](API-V4.8.3-RELEASE-NOTES.md), [4.8.1](API-V4.8.1-RELEASE-NOTES.md), [4.8.0](API-V4.8.0-RELEASE-NOTES.md), [4.7.1](API-V4.7.1-RELEASE-NOTES.md) and [4.7.0](API-V4.7.0-RELEASE-NOTES.md) release notes and [the complete API guide](API-BETA-GUIDE.md). This app remains beta. Verify sources, P5 results and receipts before any destructive action.
