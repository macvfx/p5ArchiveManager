# P5 Archive Manager API — release history

## 4.10.2 build 145 — previews and metadata fields work again

Previews and metadata work again on servers where the check, *Fill missing previews + metadata* or the field setup ended with "P5 returned HTTP 404". The app had got some field names wrong. Filling goes on by itself on network storage, and **Cancel queue…** gives up a saved queue. See [the full notes](API-V4.10.2-RELEASE-NOTES.md).

## 4.10.0 build 141 — see what a file is before you act

Click a file in File provenance to see its preview, metadata, handle and tapes in P5. The app now calls itself P5 Archive Manager, and the server menu and connection are in the title bar. Includes 4.9.0, which was not published separately. See [the full notes](API-V4.10.0-RELEASE-NOTES.md).

## 4.8.3 build 138 — safe checks against P5 8.0.7

P5 8.0.7 lists `+` in a name as a space, so a file that was never archived could be marked safe to delete. The app now reads the real name. The proof report also shows how each file was matched. Includes the 4.8.2 fix. See [the full notes](API-V4.8.3-RELEASE-NOTES.md).

## 4.8.2 build 136 — cancelled restores end (pre-release)

A restore cancelled in the app or in P5 now ends, instead of going on for up to 8 hours. See [the full notes](API-V4.8.2-RELEASE-NOTES.md).

## 4.8.1 build 134 — ProRes previews, no black frames, clearer settings

ProRes, DNxHD and other 4:2:2 or 4:4:4 video gets a preview again, and a black frame is not used when another has a picture. *Previews & Metadata* has its own Settings tab, and stopping for review says what is still to be sent. See [the full notes](API-V4.8.1-RELEASE-NOTES.md).

## 4.8.0 build 130 — preview size and a Help sidebar

Choose 320, 640 or 1280 px for new previews; the default is now 640 instead of 1,024. Small videos are no longer enlarged, and saving the archive default also applies to *Fill missing previews + metadata*. Help is sorted into topics in a sidebar. See [the full notes](API-V4.8.0-RELEASE-NOTES.md).

## 4.7.1 build 129 — the main window says what the app is for

The caption under the app's name now says what the app does, and wraps in a narrow window. Help explains how a generated preview is checked before it is sent to P5. Nothing else changes from 4.7.0. See [the full notes](API-V4.7.1-RELEASE-NOTES.md).

## 4.7.0 build 128 — previews, metadata and field setup

Optional local archive/enrichment, fill-missing for existing archives, read-only coverage, CT/generic/existing field setup, resumable 1,000-file queues, source-side JPEG staging and protected completed-cache cleanup. See [the full notes](API-V4.7.0-RELEASE-NOTES.md) and [workflow guide](API-PREVIEWS-METADATA.md). Existing definitions/values are preserved; field creation is an explicit Settings action and should first be tested on a disposable index.


Every release of the REST API edition of P5 Archive Manager, newest first: the current
**4.x** line, then the **0.x** betas it grew out of and the `0.10.1+24` bridge between
them. The app talks to the **Archiware P5 REST API v8** — no `nsdchat` dependency — and does
the same job as the CLI edition: confirm what's archived in P5, delete the proven-archived
files, and archive the rest.

> ⚠️ **Still a beta — test only.** Back up your data first. **Delete and Archive are real,
> destructive actions.** Archive-to-P5 has been confirmed working against a live server, but
> test on a disposable plan first. For Restore, use **Restore into a folder** on a P5 client
> before restoring to the original location, which has not yet been exercised against a live
> server. Provided **as-is, with no warranty**. Test on disposable data and verify the
> receipts before trusting it with real projects.

---

## 🆕 v4.6.13 build 116 — Less noise from copied folders

Includes builds 114 and 115, which were not published. With **Ignore known temporary files** on, a check now also leaves out a Synology's leftovers: everything inside `@eaDir` and `#recycle` folders, and files ending `@SynoEAStream` or `@SynoResource`. They are listed with why and never deleted. A possible match now needs the same extension, so `.CPF` and `.XML` sidecars are no longer offered for their `.MXF` clip; no file's archived result changes. Full **[4.6.13 release notes](API-V4.6.13-RELEASE-NOTES.md)**.

---

## v4.6.12 build 113 — What a different size means

Includes builds 110 to 112, which were not published. P5's normal extra bytes no longer read as a mismatch: a file counts as archived when its date agrees and P5 is only slightly larger, or its attributes account for the difference, and links, empty files and stand-ins never count as the original. Every other difference is grouped with what to do about it, and **Save Differences (no names)** makes a CSV to send. P5 Server Info lists archive volumes by appendable and online. Check Details and the Tools windows are clearer, and the proof CSV's headings line up. Which files Delete may remove has not changed. Full **[4.6.12 release notes](API-V4.6.12-RELEASE-NOTES.md)**.

---

## v4.6.11 build 109 — Your plan and client, filled in

Includes builds 103 to 108, which were not published. The Archive sheet remembers the plan and client per server; a plan that deletes is filled in only as a default you set with the delete block off, and Archive asks first. While *Tag archived files with their source path* is on, P5 skips the plan's metadata scripts for those files; the setting now says so. The fallback search stops by itself only when nothing moves, with a progress bar; files it did not reach are *Not checked*; the result names where each file was found and on which tape; barcodes are listed, and tapes are looked up while the screen is locked. Names ending in `*` or holding a backslash archive normally. Full **[4.6.11 release notes](API-V4.6.11-RELEASE-NOTES.md)**.

---

## v4.6.6 build 102 — The Archive sheet waits for its jobs

After submitting, the Archive sheet re-checked the folder while P5 was still writing to tape, and then reset to an empty form asking for a plan and client again. While the jobs are still running, the sheet now stays open as *Archive submitted*, with the jobs, their report and **Close**, and the folder is not re-checked; check it again when P5's job monitor shows the jobs finished. When the jobs finish within the half-minute the app watches, it re-checks as before. The Archive sheet also warns when an earlier archive job for the folder is still running and holds Archive until it ends (**Archive anyway** overrides), as Delete does. Full **[4.6.6 release notes](API-V4.6.6-RELEASE-NOTES.md)**.

---

## v4.6.5 build 101 — The anonymized log export leaves no names behind; unreadable-tape files explained

The first real anonymized log export, from 4.6.4, still had folder and file names in some lines: paths printed relative to the checked folder (the entry handle lines, ignored temporary files, files left out for a non-BMP name, stub restores), the path encoded inside a P5 handle (`Index#…`), and everything after two spaces in a row inside a name. All are replaced now; **if you exported logs with 4.6.3 or 4.6.4, export them again before sending.** Files only on unreadable tape: the *Done* line no longer counts them as archived, the orange box says they are already in the archive total, and **Archive only these N…** sends just those files. Full **[4.6.5 release notes](API-V4.6.5-RELEASE-NOTES.md)**.

---

## v4.6.4 build 100 — Delete waits for a running archive job and for Deep verify

P5 lists an archived file as soon as it is written, so the check could offer Delete while the archive job was still running its post-archive steps, such as preview generation, which read the original files. The Delete sheet now asks P5 about the archive jobs this app started for the folder and, while one is running, names it and keeps Delete disabled (**Check Again**, or **Delete anyway**). After archiving, the status names the jobs still running. A Deep verify started from the Delete sheet now shows its progress, **Stop Deep Verify** and its result, Delete waits for it, and a check can no longer run alongside a Deep verify. Full **[4.6.4 release notes](API-V4.6.4-RELEASE-NOTES.md)**.

---

## v4.6.3 build 99 — Large archives sent in parts; logs for support, anonymized

Archiving a folder of a few thousand files failed at once with *Archive submit failed*: P5's web server refuses a request over about 1 MB, and the whole file list went in one request, with each path sent twice when source-path tagging is on (6,933 files came to 4.2 MB). The Archive sheet now sizes the request and, when it is over **Largest request** (Settings ▸ Archiving, 800 KB), sends it in parts, each its own P5 job with its own receipt; a refused part stops the run and keeps the jobs already started. **Tools ▸ Export Anonymized Logs for Support…** replaces folder and file names, server, index, pool, user and host names, and addresses with tokens before anything leaves the Mac, can add the P5 server's own system and access logs for the days of your sessions, lists any word left that might be a name, and keeps the token map on your Mac. Full **[4.6.3 release notes](API-V4.6.3-RELEASE-NOTES.md)**.

---

## v4.6.2 build 97 — A check that survives a slow P5; Delete that shows progress; sizes that follow P5

A check that loses P5 part-way no longer throws its results away: slow requests are retried with back-off, a struggling server is eased off, and **Resume Check** reads only the folders not yet read (listings are kept for 30 minutes; Start Over reads everything again). Deleting from an SMB share no longer freezes the window, and the Delete sheet shows live progress (stage, bar, space freed, time left) and closes cleanly. Size matching follows how P5 reports sizes: P5 lists each file a few hundred bytes larger than on disk (its own per-file overhead, observed 178–710 bytes, normal), so a file matches when P5's size is equal or larger by up to 4,096 bytes; a file larger on disk than in P5, or a bigger gap, is a mismatch. A symlink matches a P5 link entry and rows show exact byte counts. Check Details ▸ How this was determined opens with how many files matched and where; the main window shows one grey "Matched at…" line with an info button. A Clear button (Stop & Clear during a check) resets the window. The Delete count says how many of the files are symlinks (pointers only), a folder emptied by Delete re-checks as empty at once, and a symlink to offline media is no longer skipped. A folder dropped from under a symlinked location no longer reads as entirely "not archived". Full **[4.6.2 release notes](API-V4.6.2-RELEASE-NOTES.md)**.

---

## v4.6.1 build 84 — Archived from several storages; tapes you can't read; big folders

A folder archived from several storages is now found whole: each storage's root is swapped in with
the rest of the path kept, and **How this was determined** lists every location tried. **Tapes you
can no longer read** (Settings ▸ Archiving, per server) are not counted as archived, never deleted,
and are offered to Archive again. The entry-handles window groups what P5 did not confirm by reason,
with a next step and a retry. Check Details is a window per part, folders of 26,000 files or more are
no longer cut off, and known temporary files can optionally be ignored. Full
**[4.6.1 release notes](API-V4.6.1-RELEASE-NOTES.md)**.

---

## v4.5.0 build 67 — Import your server list; site settings file

Settings reads and writes the **`P5Servers.json`** file that P5 Health Check, P5 Archive
Search and P5 Archive Overview use, so servers set up once are not typed in again. A file in
`/Users/Shared` or Documents is offered when the app opens, showing which servers it would
add before anything changes. For administrators, a **`P5SiteSettings.json`** supplies the TSV
inventory folder, path mappings and historical locations, site-wide or per server; operators'
own mappings stay editable, and Settings imports a site file into place or exports one from a
Mac that is already set up. Full **[4.5.0 release notes](API-V4.5.0-RELEASE-NOTES.md)**.

---

## v4.4.0 build 62 — Check falls back to Restore's search engine

When the current path and every historical location find nothing, Check now tries **Restore
from Project File's** engine — TSV inventories, P5 Archive Browser's catalogue and
imported-volume labels — so a folder P5 cannot locate by path alone is still found, with
nothing new to configure. **Tools ▸ Check Folder (via Restore Search)…** runs the same search
on demand. Full **[4.4.0 release notes](API-V4.4.0-RELEASE-NOTES.md)**.

---

## v4.3.4 build 59 — Stub-matched files now count as archived

A folder whose local files are all `.p5c`/`.p5a` stub placeholders no longer reports that none
of its files are archived: a stub P5 matches by name now counts toward the Archived total.
Check Details and Deep Verify gained quick filters for long file lists. Full
**[4.3.4 release notes](API-V4.3.4-RELEASE-NOTES.md)**.

---

## v4.3.3 build 58 — Delete and Archive are the two main actions

Everything since 4.3.0 in one release: the main window and Settings redesigned around
**Delete** and **Archive**, each with its own confirmation sheet; Browse, Server Info, Check
History and Check Details under a **Tools** menu; a **Roots** menu in Browse Index; restoring
directly from a P5 stub placeholder; and filenames containing emoji flagged and left out of
archiving. Full **[4.3.3 release notes](API-V4.3.3-RELEASE-NOTES.md)**.

---

## v4.3.0 build 45 — Find imported volumes

Media in an **Imported-Volumes** index is now found through the REST API alone, without the TSV
inventories or P5 Archive Browser's catalogue: 53 of 53 items of a real project were found that
way, and Prepare Restore and Restore into a folder worked on them. **Find imported volumes…**
lists the volumes, and media moved before archiving is found by listing them. Full
**[4.3.0 release notes](API-V4.3.0-RELEASE-NOTES.md)**. Build 45 also fixes the results row, which
no longer resizes as a check counts up.

---

## v4.2.1 build 43 — What's New in the app

**Help ▸ What's New…** shows the release notes for every version, newest first, with each
release's headline feature highlighted — for 4.2, **Restore from Project File**. It opens
once by itself after an update. Full **[4.2.1 release notes](API-V4.2.1-RELEASE-NOTES.md)**.

---

## v4.2.0 build 42 — restore from a project file

Drop an editor's timeline export — Resolve or Premiere **XML**, Final Cut Pro **FCPXML**
or **.fcpxmld**, a Resolve **.drt**, or a list of paths — and the app lists the media it
uses, finds each item in P5 (every index, including **Imported-Volumes**), says whether it
is still in its original location, and restores what is missing in one P5 job. **RED
clips come back whole**: the timeline names only `_001.R3D`, so the app restores the
clip's `.RDC` folder. Media moved before archiving is found by name through P5
volume-inventory **TSVs**, P5 Archive Browser's catalogue, or one location pasted from
the P5 web app. Full **[4.2.0 release notes](API-V4.2-RELEASE-NOTES.md)**.

---

## v4.1.0 build 30 — HTTPS, and archive plans that delete folders

HTTPS support on port 8443 with per-server protocol choice and certificates you inspect
and trust explicitly, with no silent fallback to HTTP. Fixes archive plans configured to
delete **files and folders** appearing completely unflagged, and adds a setting —
**on by default** — that blocks plans which delete at the source, because P5 performs
those deletions itself without this app's proof or receipt. Full
**[4.1.0 release notes](API-V4.1-RELEASE-NOTES.md)**.

---

## v4.0.0 build 25 — colon filenames matched correctly

The first release on the 4.x line. See the
**[4.0.0 release notes](API-V4.0-RELEASE-NOTES.md)** and the
**[colon filename write-up](API-V4.0-COLON-FILENAME-FIX.md)**.

---

## Final 0.x bridge — v0.10.1 build 24

The bridge changes the update channel to accept both the final API `0.x` release and
future API `4.x` releases while ignoring CLI `3.x`. It also explains that version 4
continues this separately installed API application. See the concise
**[transition release notes](API-V0.10.1-TRANSITION-RELEASE-NOTES.md)** and the adopted
**[product-line policy](PRODUCT-LINEAGE-AND-VERSIONING.md)**.

---

## 🆕 New in v0.10 — historical archived locations (automatic fallback search)

Concise build 22 handoff: **[v0.10 Release Notes](API-BETA-V0.10-RELEASE-NOTES.md)**.

Folders survive storage migrations — a project on `/Volumes/NAS1/Projects` today may
have been archived from `Volumes/ServerOld/Stuff` or `mnt/Primary/SharedNFS` years
ago, or simply moved after archiving. **Settings ▸ Historical archived locations** is a
per-server, ordered list of older P5 storage roots. When a check finds **zero archived
files** at the current (or mapped) path, the app automatically looks for the folder's
name under each location in order (case-insensitive, all indexes when index search is
on). **Hits decide, not existence** — a same-named folder holding none of these files is
noted and the search continues. The result names the winning location and everything
else tried, so "not archived" means "not archived anywhere the app knows about."

---

## New in v0.9.1 — check for updates

Concise build 19 handoff: **[v0.9.1 Release Notes](API-BETA-V0.9.1-RELEASE-NOTES.md)**.

The app now checks this repo's releases for a newer API-beta build — daily on launch
(silent unless an update exists) and via **app menu ▸ Check for Updates…**. It follows
only the API-beta release line (`0.x` tags, pre-releases included) and ignores the
shipping nsdchat app's `3.x` releases in this shared repo. Nothing is downloaded
automatically; the alert links to the release page.

---

## New in v0.9 — Deep verify & Browse search the correct archive index

Concise build 17 handoff: **[v0.9 Release Notes](API-BETA-V0.9-RELEASE-NOTES.md)**.

The main check looks files up in **every** index (with *Search all archive indexes* on),
but Deep verify and Browse silently reused whatever index the previous operation left
selected internally — so Deep verify could report **"0 files in P5 under this path"**
while the check above showed the same files as archived. Every tool now chooses its
index deliberately, and shows which one it used:

- **Deep verify** scans the configured index — or **every** index when the toggle is on —
  with a per-index file count in the summary (e.g. `Default-Archive: 736 ·
  Project-Archive: 0`), each entry labeled with its index, and a **live file count +
  running size** next to the spinner while it works.
- **Browse** gains an **index picker** (defaults to the configured index; switching
  re-lists the current folder) and **Browse checked path** — one click starts exploring
  at the P5 path from the check above. Long listings now scroll instead of overflowing
  the panel.
- The **all-indexes result note** reports where archived files were actually found
  (`Searched 4 indexes — archived files found in: Project-Archive (736)`), and
  **P5-only checks** walk the index where the path resolved, not whichever the server
  listed first.

---

## New in v0.8 — storage-path mapping

Concise build 13 handoff: **[v0.8 Release Notes](API-BETA-V0.8-RELEASE-NOTES.md)**.

- **Independent roots:** the dropped local folder and archived P5 path can now differ.
  Editing the P5 path no longer clears the local folder.
- **Per-server prefix mappings:** translate a current local prefix such as
  `/Volumes/storageA` to an archived P5 prefix such as `Volumes/storageB`. Longest match
  wins, with path-component boundary protection. **Preview local path** is a temporary,
  unsaved mapping calculator; it does not select or read a folder, contact P5, or affect
  main-window checks.
- **Review before checking:** automatic checking after a drop remains on by default but
  can be disabled under Settings ▸ General.
- **Clearer evidence:** History, proof CSV/TXT files, deletion receipts, and diagnostics
  identify both roots.
- **Safety preserved:** mapping affects only the P5 lookup. Enumeration, deletion, and
  archive submission still use the real local source path.

### Connection status and safe preflight — build 13

- The main server row shows **Connected**, **Authentication failed**, **Server
  unreachable**, or **Not tested**, plus response time and last-tested time.
- **Retest** checks the selected server on demand; server/settings changes trigger a new
  test automatically.
- Folder checks require a recent successful connection result. A timeout, rejected
  login, or invalid P5 response stops the check and cannot become a misleading “not
  archived” result.
- Path mappings now save on Settings close/server switch, and reopening Settings after
  editing a mapping no longer crashes.

Step-by-step validation: **[v0.8 Phase 1 tester notes](API-BETA-V0.8-TESTER-NOTES.md)**.

---

## New in v0.7 — source-path tagging

When the app archives a file, it now records that file's **full original path** in the P5
index's per-file **`description`** metadata. So every file archived through the app stays
**traceable to where it came from**: you can search the archive index by source path and
the origin is visible directly on the entry — independent of the job log.

Why it matters: P5's Archive Overview does not attribute REST-created archive jobs to a
plan, so this is how the app keeps archived files auditable by their source. It's **on by
default** (Settings ▸ Archiving), and only applied when the plan's index has a `description`
key (a P5 default), so it never interferes with archiving. Turn it off if you'd rather the
app not write metadata into your index.

---

## ✨ Features

- **Fast disk-vs-P5 check** — drop a folder; it enumerates the files on disk and queries
  only the P5 directories that hold them. Per-file verdict: `exact` / `close` (±64 KB) /
  `size mismatch` / `not archived`.
- **Storage-path mapping** *(new in 0.8)* — compare a current local storage root against
  the different path stored in P5, with saved mappings per server.
- **Per-file proof** — disk size & date vs P5 size, archive date, volume, barcode,
  location, media type, and the matching index.
- **Proof-first delete with receipt** — a CSV + TXT proof report is written **before**
  anything is removed; only verified files are deleted, each re-checked immediately before
  removal, and a receipt (+ optional NAS mirror & running audit log) is saved.
- **Archive the not-archived** — submit straight to a P5 plan/client and monitor the job.
- **Source-path tagging** *(new in 0.7)* — each archived file records its full original path
  in the index's per-file `description` metadata, so the archive is searchable by source
  path (ON by default; guarded so it never blocks archiving).
- **Named archive jobs + manifest** *(0.5)* — submissions carry the **full source folder
  path** as the job title, so the P5 **job monitor shows the folder** (not a generic
  "REST Archive job"). Accepted files (`path → P5 handle`) are logged and saved to the
  archive receipt.
- **Session logging** *(0.4)* — every API call, archive job step and error is written to a
  per-launch log. **Verbose logging is on by default**, so a failed archive is already
  captured (request, raw response, job ID, poll states). **Receipts, audit & logs ▸ Zip
  logs to Desktop** bundles it into one `.zip` to send in — no passwords are ever logged.
- **Multi-server & multi-index** — manage several P5 servers (per-server Keychain
  password); optionally **Search all archive indexes** so a file is found wherever it lives.
- **Deep verify** — full recursive walk of everything P5 holds under a path, with your
  on-disk files highlighted.
- **Browse + raw JSON**, **clients/plans** (named), **check history**, one-shot actions
  with auto re-check, welcome guide, in-app Help/About.
- **Settings gear** *(0.6.2)* in the main window, field guidance via hover tooltips
  *(0.6.4)*.

## 🐛 Fixes

- **Deep verify / Browse queried a stale index** *(0.9)* — both tools inherited leftover
  internal index state from the previous check, so after an all-indexes check they could
  query an arbitrary index and show nothing archived. They now select their index
  deliberately (and display it), and the check clears its state on every exit.
- **P5-only checks walked the wrong index** *(0.9)* — with all-indexes on and no dropped
  folder, the recursive walk ran against whichever index the server listed first, even
  when the path had just resolved in a different one. It now walks the resolved index
  and names it in the result.
- **Browse listing overflowed the panel** *(0.9)* — long listings drew over the header
  controls; they now scroll inside the box.
- **Backslash (and special-character) filenames** *(0.6)* — files with a `\` in the name
  (which P5 stores internally as `^5c`) were wrongly reported **"not archived"** even
  though they were on tape. The check now decodes P5's `^XX` encoding when matching, so
  they're correctly recognised. P5-side decode only, guarded by the size check.
  *Verified against a live server.*
- **Browse into backslash folders** *(0.6.1)* — the Browse inspector can now navigate into
  folders whose names contain a backslash. (Diagnostics-only; the main workflow was
  unaffected.)
- **Clearer empty results** *(0.6.3)* — when a check matches **0 files**, an inline hint
  explains the check is **disk-driven** and points to **Deep verify** / **Browse** to see
  what P5 holds. Prevents mistaking "files deleted locally" for "P5 lost them".
- **Surfaced the index-search toggle** *(0.6.2)* — **"Search all archive indexes"** now
  has its own clearly-labelled **Archive index search** section in Settings (was buried in
  the server form). Turn it on if your files live in a non-default index.

## 🔎 Good to know when testing

- **The check is disk-driven.** It compares files **on disk** to P5. A folder with no (or
  already-deleted) local files shows **0 archived** even though P5 still has them — use
  **Deep verify** or **Browse** to see the P5 side.
- **Non-default index?** Turn on **Settings ▸ Archive index search ▸ Search all archive
  indexes**, then re-check.
- **Hit a problem?** Reproduce it, then **Receipts, audit & logs ▸ Zip logs to Desktop**
  and send the `.zip`.

**Full user guide:** [`API-BETA-GUIDE.md`](API-BETA-GUIDE.md)
