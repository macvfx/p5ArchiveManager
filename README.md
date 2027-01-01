# P5 Archive Manager

A macOS application that verifies whether files in a selected folder have been archived by Archiware P5, with support for local or remote P5 servers and custom Archive indexes.

[Support this project by optional donation](https://www.paypal.com/ncp/payment/MC6DRWQTYG4NY)

# WARNING
Use with caution, if you choose to delete files that are identified as archived by P5 then you will actually delete files. Use this app only with proper Archiware P5 tape backups or other full backups in place. Only delete files if you are confident you can restore files as needed. We are not responsible for the files you choose to delete. 

Note: to check local only servers and the Default-Index you can see the early version of [P5 Archive Check repo](https://github.com/macvfx/p5ArchiveCheck)

## Editions

P5 Archive Manager comes in two builds:

| Edition | Version | Engine | Status |
|---|---|---|---|
| **CLI** | **v3.7.5 build 9 — beta** | `nsdchat` (Archiware CLI) | **Latest CLI version** — separately installed 3.x line |
| **API** | **v4.10.2 build 145** | Archiware P5 **REST API** | **Primary development focus; latest API version — still beta, test carefully** |

- **v3.7.5 build 9 — CLI (`nsdchat`), beta.** The latest 3.x application. It remains separately installed and may continue where CLI-specific capabilities are useful. **New in 3.7.5:** file names with commas stay in their column in the archived report, names are listed exactly as they are, and checks are faster. **Since 3.7.4:** the folder is checked again after Delete, the deletion log and reports are kept together, a default server can be set, and results no longer run off the window. **Since 3.7.3:** better name matching for archived files, including names with special characters or spaces. We recommend updating before using Delete, and testing first with known archived and not-yet-archived files that are backed up and safe. **[⬇ Download CLI 3.7.5 build 9](https://github.com/macvfx/p5ArchiveManager/releases/tag/3.7.5%2B9)** · **[release notes](docs/SHIPPING-V3.7.5-RELEASE-NOTES.md)** · [3.7.4 notes](docs/SHIPPING-V3.7.4-RELEASE-NOTES.md) · [3.7.3 notes](docs/SHIPPING-V3.7.3-RELEASE-NOTES.md).
- **v4.10.2 build 145 — API (beta).** **New in 4.10.2:** previews and metadata no longer fail with "P5 returned HTTP 404", filling goes on by itself on network storage, and a saved queue can be cancelled. **Since 4.10.0:** click a file in *File provenance* to see its preview, metadata, handle and tapes in P5; the app now calls itself P5 Archive Manager; and the server menu and connection are in the title bar. The app file and downloads keep *API* in their names. **If your P5 server runs 8.0.7, update before using Delete:** with 4.8.2 or earlier, a file that was never archived could be marked safe to delete when an archived file had the same name with `+` in place of a space. **Since 4.8.3:** names with `+` are checked correctly on P5 8.0.7, and the proof report shows how each file was matched. **Since 4.8.2:** a cancelled restore ends as Cancelled. **Since 4.8.1:** ProRes and other 4:2:2 or 4:4:4 video gets a preview again, black frames are avoided, and *Previews & Metadata* has its own Settings tab. **Since 4.8.0:** choose the preview size (320, 640 or 1280 px; the default is now 640 instead of 1,024), small videos are no longer enlarged, and Help has a sidebar of topics. **Since 4.7.1:** the main window says what the app is for. **Since 4.7.0:** optional app-controlled previews/metadata after a non-deleting archive, fill missing enrichment on existing entries without rearchiving, read-only coverage, CT-compatible/generic/existing field mappings, resumable queues of up to 1,000 files and protected cache cleanup. Existing previews, populated values, schema definitions and CopyTrust hashes stay protected. Sources must be accessible on this Mac; P5 imports new JPEGs from paths staged beside them. **[⬇ Download API 4.10.2 build 145](https://github.com/macvfx/p5ArchiveManager/releases/tag/4.10.2%2B145)** · **[release notes](docs/API-V4.10.2-RELEASE-NOTES.md)** · **[preview/metadata workflow](docs/API-PREVIEWS-METADATA.md)** · **[API User Guide](docs/API-BETA-GUIDE.md)** · [4.10.0 notes](docs/API-V4.10.0-RELEASE-NOTES.md) · [4.8.3 notes](docs/API-V4.8.3-RELEASE-NOTES.md) · [4.8.2 notes](docs/API-V4.8.2-RELEASE-NOTES.md) · [4.8.1 notes](docs/API-V4.8.1-RELEASE-NOTES.md) · [4.8.0 notes](docs/API-V4.8.0-RELEASE-NOTES.md) · [4.7.1 notes](docs/API-V4.7.1-RELEASE-NOTES.md) · [4.7.0 notes](docs/API-V4.7.0-RELEASE-NOTES.md) · [4.6.13 notes](docs/API-V4.6.13-RELEASE-NOTES.md).

For the complete path from the original shell and Platypus tools through the CLI and
REST generations, see **[P5 Archive Manager evolution](docs/P5-ARCHIVE-MANAGER-EVOLUTION.md)**.

> ⚠️ **The v4.10.2 API release remains a beta — test only.** **Back up your data before using it.** Look at *Archived, date differs* before deleting. Do not delete from a fallback search result until you have compared one with P5. Delete and Archive are real, destructive actions. Archive-to-P5 has been confirmed working against a live server, but test on a disposable plan first. Restore: test **Restore into a folder** on a P5 client before restoring to the original location, which has not yet been exercised against a live server. Provided **as-is, with no warranty of any kind** — test on disposable data and verify the receipts before trusting it with real projects.

### P5 Archive Manager API: version 4

Same job as the shipping app — confirm what's archived in P5, delete the proven-archived, **and** archive the rest — rebuilt on the **Archiware P5 REST API v8** instead of the `nsdchat` CLI bridge. Full details in the **[API Beta — User Guide](docs/API-BETA-GUIDE.md)**.

**What changed from nsdchat**

- **Transport:** P5 REST API over `URLSession` (HTTP or HTTPS, with certificate pinning) instead of shelling out to `nsdchat` per call — fewer moving parts, no `nsdchat` dependency, and no credentials ever passed to a subprocess.
- **Faster checks:** local-driven and batched — enumerates the disk folder and queries only the P5 directories that hold those files, rather than per-file lookups.
- **Multi-server & multi-index:** manage several P5 servers (per-server Keychain); optionally search every archive index, not just one.

**What's new (the API makes possible)**

- **Preview and metadata of a file (new in 4.10.0)** — click a file in Check Details ▸ File provenance.
  A panel shows its preview, metadata, handle and tapes in P5, which helps when only a stub is left on
  disk. P5 is asked only about that file, and nothing in P5 is changed. Video previews are not played.
- **How each file was matched (new in 4.8.3)** — the proof CSV and the session log show the path
  in P5, the name P5 listed, and for a file that was not matched, why.
- **Previews and metadata (new in 4.7.0)** — after an archive, or for files already in P5, the
  app can make a preview of each video and still image and fill in missing metadata, using
  tools on this Mac. Existing previews and values are kept unless you
  choose to replace them, and nothing is archived again. A
  check shows which files still need them. Large folders run as a queue of up to 1,000 files
  that can be paused and resumed. Choose the preview size, 320, 640 or 1280 px (4.8.0). Black frames are avoided (4.8.1).
  **[How it works](docs/API-PREVIEWS-METADATA.md)**.
- **What a different size means (new in 4.6.12)** — a file P5 holds under the same name but
  with another size is put in a group that says why and what to do: changed since it was
  archived, only a link in P5, and so on. None of these files is deleted.
- **Plan and client remembered (new in 4.6.11)** — the Archive sheet fills in the pair you
  used last on each server, or one you set as the default.
- **Large archives sent in parts (new in 4.6.3)** — a folder of thousands of files is sent as
  several P5 jobs, because P5 refuses a request over about 1 MB.
- **Anonymized logs for support (new in 4.6.3)** — Tools ▸ Export Anonymized Logs for
  Support… replaces file, folder, server and user names before anything leaves your Mac.
- **A check that survives a slow P5 (new in 4.6.2)** — slow or dropped requests are retried,
  and Resume Check carries on from the folders already read.
- **Tapes you can no longer read (new in 4.6.1)** — tick the LTO generations your drives can't
  read. Files held only on those tapes don't count as archived, are never deleted, and are
  offered to Archive again.
- **Import and export your server list (new in 4.5.0)** — Settings ▸ Servers reads and
  writes the `P5Servers.json` file the other P5 apps use, so servers set up once are not
  typed in again. A file in `/Users/Shared` or Documents is offered when the app opens,
  showing which servers it would add before anything changes. Passwords, pinned
  certificates and path mappings are never in the file.
- **Site settings file (new in 4.5.0)** — an administrator's
  `/Users/Shared/P5SiteSettings.json` supplies the TSV inventory folder, path mappings and
  historical locations, site-wide or per server. Operators' own mappings stay editable and
  the site's are added beneath them; settings are suggestions by default and can be held
  with a configuration profile key. Settings ▸ General imports a file into place and
  exports one from a Mac that is already set up.
  [Example file](docs/examples/P5SiteSettings.example.json).
- **Check falls back to Restore's search engine (new in 4.4.0)** — when the current path
  and every historical location find nothing, Check tries Restore from Project File's
  engine (TSV inventories, P5 Archive Browser catalogue, imported-volume labels), so a
  label-rooted index such as Imported-Volumes is searched with nothing new to configure.
- **Stub-matched files now count as archived (new in 4.3.4)** — a folder whose local
  files are entirely `.p5c`/`.p5a` stub placeholders used to report 0 archived and
  "none of these files are archived," even when every stub was confirmed by name in P5.
  Matched stubs now count toward Archived. Check Details' file provenance list and Deep
  Verify's full file list both gained quick filters for long results.
- **Delete and Archive are now the two main actions (new in 4.3.2–4.3.3)** — a full
  redesign of the main window and Settings around them: equal-weight red/blue buttons,
  each with its own confirmation sheet instead of a plain system dialog; Settings is now
  a sidebar of tabs; Browse, Server Info, Check History and a new Check Details window
  each have their own window under a **Tools** menu. Browse Index gained a **Roots**
  menu (`Volumes`, `mnt`, or any imported-volume root configured for the server) instead
  of needing to already know the first path segment. A filename with an emoji or other
  character outside the Unicode Basic Multilingual Plane can't be archived through P5's
  REST connection at all — a confirmed P5 server limitation — so it's now flagged and
  excluded from the submission instead of failing the job or silently vanishing from
  one. **Restoring directly from a P5 stub placeholder** (`.p5c`/`.p5a` left behind after
  an archive-and-delete) — Check and Deep Verify recognize one by name, and "Restore N
  stub(s)…" restores the real file with one action, no project file needed.
- **Imported volumes without the TSVs (new in 4.3)** — Find imported volumes… lists the volumes of an Imported-Volumes index (P5 does not list them), and media moved before archiving is found by listing them, so a check works through the REST API alone. Prepare Restore and Restore into a folder work on the items it finds.
- **What's New in the app (new in 4.2.1)** — Help ▸ What's New… shows every release's notes, newest first, with each release's headline feature on a highlighted card (badged NEW for the current release line). It opens once by itself after an update.
- **Restore from Project File (new in 4.2)** — File ▸ Restore from Project File… (⇧⌘R). Drop a Resolve/Premiere XML, a Final Cut Pro FCPXML or `.fcpxmld`, a Resolve `.drt`, or a list of paths; the app lists the media (FCPXML proxies ignored), checks each item across every archive index — **Imported-Volumes** included — and says *Needs to be restored — not in its original location*, *In its original location*, or *Not in P5*. **Prepare Restore** shows versions, tapes and whether each tape is online; **Restore** submits one P5 job to the original location or into a folder on a P5 client and follows it to the end. RED clips are restored as the whole `.RDC` folder (a timeline names only the first of what can be dozens of segments). Media moved before archiving is found by name via P5 volume-inventory **TSVs** (Settings ▸ TSV inventories), **P5 Archive Browser's** catalogue, or one pasted P5 location. **[How it works](docs/API-BETA-GUIDE.md)**.
- **Historical archived locations (new in 0.10)** — a per-server, ordered list of older P5 storage roots (Settings, under Path mapping). When a check finds **none, or only some,** of the files at the current or mapped path, the app automatically looks for the folder under each listed location in turn, asking only about files not found yet (since 4.6.1) — and a location only wins when the check **actually finds archived files** there (a same-named folder with none of these files is noted and the search continues). The result names the winning location and everything tried, so "not archived" means "not archived anywhere the app knows about." Covers folders moved after archiving and folders that lived on different storage over the years.
- **Filenames and folders containing `:` are matched correctly (new in 4.0)** — previously these were reported as **not archived even when they were archived**, and nothing inside a colon-named *folder* could be found at all. P5 reports every name twice: the real bytes on disk, and a Finder-style display form in which macOS shows a `:` as `/`. The app was comparing against the display form. **Nothing was ever renamed or lost** — a restore returns colon-named files byte-identical, so archives made before this release are correct and need no repair. If a folder used to show unexplained "not archived" files, re-check it. **[Full explanation](docs/API-V4.0-COLON-FILENAME-FIX.md)**.
- **Possible-match suggestions (new in 4.0)** — a not-archived file whose name closely resembles something archived in the same folder is flagged with the candidate and a similarity score. This is a lead, not a verdict: the file stays counted as not archived, does not become deletable, and is never auto-linked. Catches renames since archiving, truncated names, and characters sanitised by other tools.
- **Version 4 transition (new in 0.10.1)** — the update checker follows API `4.x` releases (pre-releases included), while continuing to ignore CLI `3.x`. Nothing downloads automatically—the alert links to the release page.
- **Deep verify & Browse search the correct index (new in 0.9)** — Deep verify scans the configured index or **every** index (per-index file counts, entries labeled by index, live progress count while scanning), and Browse gains an **index picker** plus **Browse checked path** — one click to explore the index at the folder you just checked. Previously both tools could silently query an index left over from an earlier check and show "nothing archived" while the main check found the files. The all-indexes result note now also names the index where the files were actually found.
- **Storage-path mapping (new in 0.8)** — keep the current local folder and archived P5 path independent, and save per-server prefix substitutions for projects moved between storage volumes. Multiple rules are supported; the longest matching prefix wins. **Preview local path** is a temporary, unsaved mapping calculator: it shows the P5 path the draft rules would derive for a representative local path, but does not select or read a folder, contact P5, or affect main-window checks.
- **Review before checking (new in 0.8)** — automatic checking after a folder drop can be disabled in Settings so testers can review or edit the derived P5 path first.
- **Both roots in evidence (new in 0.8)** — History, proof reports, deletion receipts, and diagnostics distinguish the real local folder from the mapped P5 archive path.
- **Per-file proof** — disk size/date vs P5 size/archive-date/volume/barcode/location/media-type, with a verdict per file: `exact`, `matched` (P5's size is a little larger, which is normal), different from P5's copy, or `not archived`.
- **Proof before delete** — a CSV+TXT report is written *before* anything is removed; deletes only verified files, re-checks each just before removal, saves a receipt (+ optional NAS mirror & audit log).
- **Archive the not-archived** — submit straight to a P5 plan/client and monitor the job.
- **Source-path tagging (new in 0.7)** — when the app archives a file, it records that file's **full original path** in the P5 index's per-file `description` metadata, so you can later **search the archive by where a file came from** and see the origin right on the entry. On by default (Settings ▸ Archiving); only applied when the plan's index has a `description` key (a P5 default), so it never interferes with archiving.
- **Named archive jobs + manifest (new in 0.5)** — archive submissions now carry the **full source folder path** as the job title, so the P5 **job monitor shows the folder** instead of a generic "REST Archive job". The accepted files (`path → P5 handle`) are also logged and saved to the archive receipt as a durable record of what was archived.
- **Special-character filenames fixed (new in 0.6)** — files with a **backslash in the name** (which P5 stores internally as `^5c`) are now correctly recognised as archived instead of being wrongly reported as "not archived". Verified against a live server.
- **Browse handles backslash folders (new in 0.6.1)** — the Browse inspector (Advanced tools) can now navigate into folders whose names contain a backslash. Diagnostics-only; the Check/Delete/Archive workflow was already unaffected.
- **Clearer empty-result guidance (new in 0.6.3)** — the check is disk-driven (it compares files **on disk** to P5). When a check matches 0 files (e.g. the local copies were already deleted), an inline hint explains this and points you to **Deep verify** / **Browse** to see what P5 holds. A **Settings gear** is now in the main window, and **"Search all archive indexes"** has its own clearly-labelled section in Settings.
- **Session logging (new in 0.4)** — every API call, archive job step and error is written to a per-launch log. **Verbose logging is on by default**, so if anything misbehaves (e.g. an archive that doesn't archive) the log already captures the submit request, P5's raw response, the job ID and each status poll. To send it in, use **Tools ▸ Export Anonymized Logs for Support…**, which replaces file, folder, server and user names. **Zip Logs to Desktop (Not Anonymized)** keeps the real names and is for your own use. No passwords are ever logged. Turn verbose off in **Settings ▸ Diagnostics & Logs** if logs get large.
- **One-shot actions + auto re-check**, plus onboarding (welcome guide, in-app Help/About).

**What to test**

- **v0.8 Phase 1 path mapping:** follow the focused **[tester checklist](docs/API-BETA-V0.8-TESTER-NOTES.md)**, especially review-before-check, current `storageA` → archived `storageB`, per-server persistence, and proof paths.
- Run the **same folders** through both apps and compare: archived vs not-archived counts should agree.
- The **full chain** on a throwaway folder: check → proof report → delete → receipt; confirm the receipt is accurate and P5 still holds the files.
- An **archive submit** on a disposable plan; confirm the job runs and a re-check shows the files archived. Then check the **P5 job monitor shows the folder path** (not "REST Archive job"), and the saved archive receipt lists each `path → handle`.
- **Multi-index** on a file in a non-default index; **size-mismatch** handling on a re-saved `.drp`/`.drt`.
- **Special characters:** archive files that have a **backslash in the name**, then Check — they should show **archived** (not falsely "not archived").
- **Disk-driven check:** check folders whose files are **still on disk**. Checking a folder whose files were already deleted correctly shows 0 archived (nothing local to compare) and points you to **Deep verify** — that's expected. Files in a non-default index need **Settings ▸ Archiving ▸ Search other archive indexes** set to *All indexes* or the ones you choose.
- **Previews and metadata:** follow the [suggested first test](docs/API-PREVIEWS-METADATA.md#suggested-first-test) with two disposable files on a plan that keeps the originals.
- **Logging:** after an archive, open the session log (**Tools ▸ Reveal Logs**) and confirm it shows the submit, response, job ID and poll states. Use **Export Anonymized Logs for Support…** to send it.

![P5ArchiveManager-UI](https://github.com/user-attachments/assets/55d39389-f5ae-4026-8579-b1b1cfab8fab)


![macOS](https://img.shields.io/badge/macOS-14.6+-blue) ![Swift](https://img.shields.io/badge/Swift-5.9-orange) [![License](https://img.shields.io/badge/License-PolyForm%20Internal%20Use-green)](LICENSE)

## Features — CLI app (v3.7.5 build 9 beta, nsdchat)

> Looking for the REST API build? See the **[API User Guide](docs/API-BETA-GUIDE.md)**, the **[4.0 release notes](docs/API-V4.0-RELEASE-NOTES.md)**, and the **[version transition notes](docs/API-V0.10.1-TRANSITION-RELEASE-NOTES.md)**.

- **Drag & drop** any folder to check if its files are archived on P5
- **Multiple server support** -- configure and switch between P5 servers
- **Custom Archive Index** -- use the default "Default-Archive" or specify your own
- **Live progress** -- real-time status updates showing each step of the check
- **Detailed reports** -- CSV with full P5 metadata (handle, status, size, archive date, volume, label, location, barcode)
- **Delete archived files** (v3.0) -- permanently delete local copies of files confirmed archived on P5, with multiple safety layers
- **Partial delete** (v3.5) -- delete only the archived files even when some files are not yet archived
- **Delete diagnostics** (v3.5 build 3) -- the run log now records which output files were detected and whether the delete action was enabled or blocked
- **Broken symbolic link reporting** (v3.5 build 4) -- delete runs now flag broken symlinks, include them in the summary, and show the count in the app
- **Cancel check** (v3.5) -- stop an in-progress archive check at any time
- **Password status indicators** (v3.4) -- green/orange dots in the server dropdown and inline warnings when a server has no password saved
- **Server import port override** (v3.5) -- imported servers automatically use port 9001 (nsdchat) instead of the API port (8000)
- **Reviewed server discovery** (v3.7.1 build 5) -- standard server JSON files are shown for review before anything is added; accepted and ignored file revisions are remembered securely by SHA-256 fingerprint
- **Separate update channel** (v3.7.2 build 6) -- update checks follow only CLI 3.x releases, so the REST API app is never offered as an in-place update; the app is named *P5 Archive Manager CLI*
- **Better name matching** (v3.7.3 build 7, beta) -- archived files are matched more exactly, including names with special characters or spaces
- **Check again after Delete, deletion record and default server** (v3.7.4 build 8, beta) -- the folder is checked once more when Delete finishes, the log and reports are kept together, and a server can be chosen at launch
- **Exact names in the archived report, faster checks** (v3.7.5 build 9, beta) -- names with commas stay in one column, and each tape is looked up once

## How to Use

1. Open P5 Archive Manager.
2. Click **Manage Servers** to add a remote P5 server:
   - Server name (display label)
   - Host IP address
   - Port (default: 9001)
   - Username
   - Password (stored in macOS Keychain)
   - Archive Index (default: Default-Archive)
3. Select a server from the dropdown. A green dot means the password is saved; an orange dot means it's missing — open **Manage Servers** to add one.
4. Drag a folder onto the drop zone.
5. Click **Run Archive Check** to begin. You can click **Cancel** at any time to stop the check.
6. Watch the live progress updates as the app checks each file.
7. When complete, review the results:
   - **Results Summary** -- total files, archived count, not archived count
   - **Output Files** -- click any file to open it

> **Tip:** You can drop a folder first, then switch between servers to check the same folder against different P5 instances.

## Output Files

| File | Description |
|------|-------------|
| Archived Files Report (.csv) | All archived files with full P5 metadata |
| Not Archived List (.txt) | Files not found in the P5 archive (if any) |
| Archived File List (.txt) | List of archived file paths (used by delete feature) |
| Backup Archive (.bak.tar.gz) | Backup of all intermediate data fetched from P5 |
| Log File (.log) | Full timestamped log of the entire process, including app-side diagnostics and deletion summaries |

All output files are saved to `/Users/Shared/{timestamp}-{folder name}/`.

## Delete Archived Files (v3.0+)

After an archive check, you can delete the local copies of files confirmed archived on P5 to free up storage space. Since v3.5, this works even when only some files are archived — un-archived files are always kept.

### How It Works

1. Enable the **"Delete archived files after check"** checkbox (optional).
2. Run an archive check. When archived files are found, a red **Delete Archived Files** button appears.
   - If all files are archived: "All X files confirmed archived"
   - If some files are not archived: "X of Y files confirmed archived" with a note that un-archived files will be kept
3. A confirmation dialog shows:
   - The number of archived files to be deleted
   - A warning about un-archived files that will NOT be deleted (if any)
   - Links to open the CSV report and log file as **proof of archive**
   - You must type **DELETE** to confirm
4. Files are **permanently deleted immediately** (not moved to Trash). This ensures reliable batch deletion on all volume types, including network storage.
5. A full deletion audit log is appended to the log file.
6. If the delete candidates include broken symbolic links, the log calls them out explicitly and the completed summary shows a broken symlink count.

### Safety Layers

| Layer | Protection |
|-------|------------|
| Scope gate | Only archived files are deleted; un-archived files are always kept |
| Auto-prompt gate | Auto-prompt only triggers when 100% archived; partial delete requires manual click |
| Opt-in toggle | Off by default, persists across sessions |
| Visual warning | Red-themed confirmation dialog |
| Proof review | Open CSV and log to verify archive status before confirming |
| Type to confirm | Must type "DELETE" to enable the button |
| Audit trail | Every deleted file logged with timestamp, plus app-side diagnostics about output-file detection and delete eligibility |
| Broken link visibility | Broken symbolic links are counted and identified in the deletion log instead of appearing only as generic failures |

## Server List Import & Export

P5 Archive Manager can share server configurations with other P5 Archive apps using a common JSON file.

### Discovery and review at launch

Place a file named `P5Servers.json` in either location and the app offers any new connections for review on next launch:

- `/Users/Shared/P5Servers.json` — shared across all users
- `~/Documents/P5Servers.json` — current user only

### Import & Export buttons

In the **Manage Servers** panel (open via the **Manage Servers** button in the toolbar):

- **Import Servers JSON** — load servers from any `.json` file in the standard format
- **Export Servers JSON** — save the current server list to a `.json` file (passwords excluded)

Nothing is added until you choose **Add New Servers**. **Not Now** defers the decision, while **Ignore This File Version** remembers that exact SHA-256 file fingerprint. Existing connections are matched by host, effective nsdchat port, and username, so changing a local alias does not make the deployment entry appear new. Imported servers use port **9001** (nsdchat) regardless of the JSON value. After importing, edit each new server once to enter its password (stored in Keychain).

The JSON format matches the other P5 utility apps: `{ "servers": [{ "alias", "host", "port", "username", "apiVersion", "useHTTPS" }] }`.

## Requirements

- macOS 14.6 or later
- Archiware P5 server (local or remote)
- `nsdchat` available at `/usr/local/aw/bin/nsdchat`
- Files archived in your configured Archive Index or "Default-Archive"

## Known Issues
- KNOWN ISSUE -- UI window size needs to be manually re-sized occassionally depending on output files in the list 

## 2026 code.matx.ca - P5 Archive Tools for macOS & iOS
[For feedback, reach out via GitHub](https://github.com/macvfx) and [Support this project by optional donation](https://www.paypal.com/ncp/payment/MC6DRWQTYG4NY)

## License

Free to use for your own business or work, including on client jobs. You may not sell,
redistribute or sublicense the software. The terms are the
[PolyForm Internal Use License 1.0.0](LICENSE).
