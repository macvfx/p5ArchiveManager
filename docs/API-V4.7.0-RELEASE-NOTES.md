# P5 Archive Manager API 4.7.0 (build 128) — beta

This update adds app-controlled previews and metadata to the REST API edition. It remains a beta: first test with disposable media, an appropriate plan and your own P5 environment. Requires macOS 14.6 or later; universal Intel and Apple silicon app.

## Archive and enrich in one action

Configure local tools and an enabled non-deleting plan in Settings › Archiving, confirm that no competing preview/metadata callbacks run in the plan, then enable Generate previews and add metadata after archiving. Manager follows the archive job, reads metadata and generates supported JPEGs on this Mac, fills missing values/previews and verifies the results. ImageIO/ffmpeg, ffprobe and optional ExifTool are used directly; vid2mos and mdscraper are not required for this app-controlled workflow.

## Fill missing on existing archives

After a folder check, Fill missing previews + metadata works on matching online originals already in P5. It validates the existing catalog entry and fills only missing supported enrichment, without submitting an archive job. Existing previews, populated values and CopyTrust hashes stay protected. It does not correct populated incorrect metadata.

Re-check also reports preview/available-metadata coverage using GET-only P5 reads and local metadata extraction with JPEG generation disabled. Current entries show Nothing needs adding. Audio previews can be Not applicable. Missing fields, unavailable tools and unknown entries are visible in details; this is not a claim that every possible source tag exists.

## Field setup and mappings

Settings › Archiving › Metadata fields and mappings offers CT-compatible media fields, editable generic media fields and mapping existing compatible fields. Read fields first and review reuse/missing/conflict results. Save mappings only changes local settings. Add missing fields explicitly creates only reviewed missing text fields; existing definitions and values are preserved. CT-compatible fields work without CopyTrust. Hash, verification and source-tracking fields are excluded. Profiles are shared by new archive/repair work and coverage; pending queues keep their saved mappings.

## Queues, storage and classification

Enrichment supports 1–1,000 matching originals in saved 25-file batches; fresh archive requests also stay below 800 KB. Pause after a batch and resume without repeating confirmed work. Unknown archive, entry or schema delivery is held for read-only verification rather than resent. Ordinary archive checks are not limited to 1,000 files by this feature.

New JPEGs stage beside their sources in unique hidden folders. This Mac needs write access there, and P5 must import that exact path. REST supplies a path, not image bytes. Confirmed consumed staging is removed. Completed preview caches can be cleared in Settings while compact receipts and unfinished recovery data are retained.

Classification distinguishes video, image, audio, proxy, receipt evidence, documents and references. Text/ANSI and aliases are not treated as video. Evidence classification does not verify contents or hashes.

## Validation and remaining limits

Fresh archive/enrichment and existing-entry repair were audited with local P5/NAS files. A repeat 30-file repair made zero writes; live read-only coverage reported 16 previews present, 14 audio previews not applicable and no missing values. Field detection was exercised in the operator's build-127 session with no schema writes. Field creation/recovery has automated mock coverage and should first be tested on a disposable index; keep other schema editors closed during additions. An atomic create-only/ETag API contract has not been demonstrated.

Large queues have 1,000-file simulated contract coverage, not live throughput evidence. Broader camera formats/environments, interactive Settings variations and the oldest supported macOS remain operator checks. Source files must be accessible on this Mac; remote/SSH execution is not included. Archive, enrichment, schema changes and deletion remain distinct actions with their own evidence.
