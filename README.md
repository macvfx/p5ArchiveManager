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
| **API** | **v4.6.13 build 116** | Archiware P5 **REST API** | **Primary development focus; latest API version — still beta, test carefully** |

- **v3.7.5 build 9 — CLI (`nsdchat`), beta.** The latest 3.x application. It remains separately installed and may continue where CLI-specific capabilities are useful. **New in 3.7.5:** file names with commas stay in their column in the archived report, names are listed exactly as they are, and checks are faster. **Since 3.7.4:** the folder is checked again after Delete, the deletion log and reports are kept together, a default server can be set, and results no longer run off the window. **Since 3.7.3:** better name matching for archived files, including names with special characters or spaces. We recommend updating before using Delete, and testing first with known archived and not-yet-archived files that are backed up and safe. **[⬇ Download CLI 3.7.5 build 9](https://github.com/macvfx/p5ArchiveManager/releases/tag/3.7.5%2B9)** · **[release notes](docs/SHIPPING-V3.7.5-RELEASE-NOTES.md)** · [3.7.4 notes](docs/SHIPPING-V3.7.4-RELEASE-NOTES.md) · [3.7.3 notes](docs/SHIPPING-V3.7.3-RELEASE-NOTES.md).
- **v4.6.13 build 116 — API.** The REST API application is the primary focus for new development and is more portable because it has no `nsdchat` dependency. Its workflow and behaviour differ from the CLI app, and both can remain installed. **New in 4.6.13: less noise from folders copied off a Synology** — with *Ignore known temporary files* on, `@eaDir`, `#recycle`, `…@SynoEAStream` and `…@SynoResource` files are left out of a check, listed with why and never deleted; and a possible match now needs the same extension, so `.CPF` and `.XML` sidecars are no longer offered for their `.MXF` clip. **New in 4.6.12: a different size says what it means** — P5's normal extra bytes no longer read as a mismatch; a file counts as archived when its date agrees and P5 is only slightly larger, or its attributes account for the difference; links, empty files and stand-ins never count as the original; every other difference says what to do; and P5 Server Info lists archive volumes by appendable and online. **New in 4.6.11 (with everything since 4.6.6): your plan and client are filled in** — the Archive sheet remembers the pair used last on each server, or a default you set; a plan that deletes at the source only as a default you chose with the delete block off, and Archive then asks first. A fallback search that is moving is no longer cut off by a time limit. Files it did not reach are *Not checked*, never *not archived*; the result says where each file was found and on which tape; tapes are looked up while the screen is locked; and names ending in `*` or holding a backslash archive normally. **New in 4.6.6: the Archive sheet waits for its jobs** — while the P5 jobs are still running it stays open as *Archive submitted* instead of re-checking the folder and resetting to an empty form, and it holds Archive while an earlier job for the folder runs. **New in 4.6.5: the anonymized log export leaves no names behind, and files only on unreadable tape are explained** — paths printed relative to the folder, the path inside a P5 handle and names with double spaces are now replaced (export again if you used 4.6.3 or 4.6.4); the Done line counts files only on unreadable tape apart, and *Archive only these N…* sends just them. **New in 4.6.4: Delete waits until P5 has finished with the files** — the Delete sheet asks P5 about the archive jobs this app started for the folder and holds Delete while one is still running (post-archive steps such as previews read the original files), and a Deep verify started from the sheet now shows its progress and result, with Delete waiting for it. **New in 4.6.3: a large archive is sent in parts, so P5 no longer refuses it with "Server Error", and logs for support are exported anonymized** — the Archive sheet sizes the request and sends a big folder as several P5 jobs, each with its own receipt; Tools ▸ Export Anonymized Logs for Support… replaces folder and file names, servers, users and addresses with tokens, can add the P5 server's own logs, and keeps the token map on your Mac. **New in 4.6.2: a check that loses P5 part-way keeps what it read and can be resumed, deleting from an SMB share no longer freezes the app and the Delete sheet shows live progress, a Clear button resets the window, Check Details lists where files were matched first, and size matching now follows how P5 reports sizes (a small per-file overhead is normal) with exact byte counts shown.** **New in 4.6.1: a folder archived from several storages is found whole, and tapes you can no longer read are offered to Archive again** — Check swaps each storage's root in and lists every location tried; per server you tick the LTO generations your drives cannot read, and files only on them stop counting as archived and join the Archive button; the entry-handles window says what to do about files P5 did not confirm; Check Details is a window per part; and known temporary files can optionally be ignored. **New in 4.5.0: import and export your server list, and a site settings file** — Settings reads and writes the `P5Servers.json` shared with P5 Health Check, Archive Search and Archive Overview, and an administrator's `P5SiteSettings.json` can supply the TSV inventory folder and path mappings for every Mac. **New in 4.4.0: Check falls back to Restore's search engine**, so folders P5 can't locate by path alone are still found. **New in 4.3.4: a folder that's entirely stub placeholders no longer reports "none of these files are archived"** — a matched `.p5c`/`.p5a` stub now counts toward the Archived total, the same as any other confirmed-archived file; Check Details and Deep Verify also gained quick filters (All/Not archived, and a name filter) for long file lists. **New in 4.3.3: Delete and Archive are now the two main actions** — a full redesign of the main window and Settings around them, each with its own confirmation sheet; a Roots menu in Browse Index; files with emoji in their name are now flagged and excluded from archiving instead of failing confusingly; and restoring directly from a P5 stub placeholder. **New in 4.2.1: What's New in the app** (Help ▸ What's New, with each release's headline feature highlighted). **New in 4.2: Restore from Project File** — drop an editor's XML, FCPXML, FCPXMLD or Resolve DRT, see which of its media P5 holds and whether it is still in its original location, and restore what is missing in one job; RED clips come back as their whole `.RDC` folder, and media moved before archiving or on imported volumes is found through P5 volume-inventory TSVs. Your servers, mappings, history and receipts carry over. **[⬇ Download — API 4.6.13 build 116 (beta)](https://github.com/macvfx/p5ArchiveManager/releases/tag/4.6.13%2B116)** · **[4.6.13 release notes](docs/API-V4.6.13-RELEASE-NOTES.md)** · **[4.6.12 release notes](docs/API-V4.6.12-RELEASE-NOTES.md)** · **[4.6.11 release notes](docs/API-V4.6.11-RELEASE-NOTES.md)** · **[4.6.6 release notes](docs/API-V4.6.6-RELEASE-NOTES.md)** · **[4.6.5 release notes](docs/API-V4.6.5-RELEASE-NOTES.md)** · **[4.6.4 release notes](docs/API-V4.6.4-RELEASE-NOTES.md)** · **[4.6.3 release notes](docs/API-V4.6.3-RELEASE-NOTES.md)** · **[4.6.2 release notes](docs/API-V4.6.2-RELEASE-NOTES.md)** · **[4.6.1 release notes](docs/API-V4.6.1-RELEASE-NOTES.md)** · **[4.5.0 release notes](docs/API-V4.5.0-RELEASE-NOTES.md)** · **[4.4.0 release notes](docs/API-V4.4.0-RELEASE-NOTES.md)** · **[4.3.4 release notes](docs/API-V4.3.4-RELEASE-NOTES.md)** · **[4.3.3 release notes](docs/API-V4.3.3-RELEASE-NOTES.md)** · **[4.3.0 release notes](docs/API-V4.3.0-RELEASE-NOTES.md)** · **[4.2 release notes](docs/API-V4.2-RELEASE-NOTES.md)** · **[4.1 release notes](docs/API-V4.1-RELEASE-NOTES.md)** · **[4.0 release notes](docs/API-V4.0-RELEASE-NOTES.md)** · **[what was wrong with colon filenames](docs/API-V4.0-COLON-FILENAME-FIX.md)** · **[product lineage and versioning](docs/PRODUCT-LINEAGE-AND-VERSIONING.md)** · **[API User Guide](docs/API-BETA-GUIDE.md)** · **[full API history](docs/API-BETA-RELEASE-NOTES.md)**.

For the complete path from the original shell and Platypus tools through the CLI and
REST generations, see **[P5 Archive Manager evolution](docs/P5-ARCHIVE-MANAGER-EVOLUTION.md)**.

> ⚠️ **The v4.6.12 API release remains a beta — test only.** **Back up your data before using it.** Look at *Archived, date differs* before deleting. Do not delete from a fallback search result until you have compared one with P5. Delete and Archive are real, destructive actions. Archive-to-P5 has been confirmed working against a live server, but test on a disposable plan first. Restore: test **Restore into a folder** on a P5 client before restoring to the original location, which has not yet been exercised against a live server. Provided **as-is, with no warranty of any kind** — test on disposable data and verify the receipts before trusting it with real projects.

### P5 Archive Manager API: version 4

Same job as the shipping app — confirm what's archived in P5, delete the proven-archived, **and** archive the rest — rebuilt on the **Archiware P5 REST API v8** instead of the `nsdchat` CLI bridge. Full details in the **[API Beta — User Guide](docs/API-BETA-GUIDE.md)**.

**What changed from nsdchat**

- **Transport:** P5 REST API over `URLSession` (HTTP or HTTPS, with certificate pinning) instead of shelling out to `nsdchat` per call — fewer moving parts, no `nsdchat` dependency, and no credentials ever passed to a subprocess.
- **Faster checks:** local-driven and batched — enumerates the disk folder and queries only the P5 directories that hold those files, rather than per-file lookups.
- **Multi-server & multi-index:** manage several P5 servers (per-server Keychain); optionally search every archive index, not just one.

**What's new (the API makes possible)**

- **Import and export your server list (new in 4.5.0)** — Settings ▸ P5 Servers reads and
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
- **Historical archived locations (new in 0.10)** — a per-server, ordered list of older P5 storage roots (Settings, under Path mapping). When a check finds **zero archived files** at the current or mapped path, the app automatically looks for the folder's **name** under each listed location in turn — and a location only wins when the check **actually finds archived files** there (a same-named folder with none of these files is noted and the search continues). The result names the winning location and everything tried, so "not archived" means "not archived anywhere the app knows about." Covers folders moved after archiving and folders that lived on different storage over the years.
- **Filenames and folders containing `:` are matched correctly (new in 4.0)** — previously these were reported as **not archived even when they were archived**, and nothing inside a colon-named *folder* could be found at all. P5 reports every name twice: the real bytes on disk, and a Finder-style display form in which macOS shows a `:` as `/`. The app was comparing against the display form. **Nothing was ever renamed or lost** — a restore returns colon-named files byte-identical, so archives made before this release are correct and need no repair. If a folder used to show unexplained "not archived" files, re-check it. **[Full explanation](docs/API-V4.0-COLON-FILENAME-FIX.md)**.
- **Possible-match suggestions (new in 4.0)** — a not-archived file whose name closely resembles something archived in the same folder is flagged with the candidate and a similarity score. This is a lead, not a verdict: the file stays counted as not archived, does not become deletable, and is never auto-linked. Catches renames since archiving, truncated names, and characters sanitised by other tools.
- **Version 4 transition (new in 0.10.1)** — the update checker follows API `4.x` releases (pre-releases included), while continuing to ignore CLI `3.x`. Nothing downloads automatically—the alert links to the release page.
- **Deep verify & Browse search the correct index (new in 0.9)** — Deep verify scans the configured index or **every** index (per-index file counts, entries labeled by index, live progress count while scanning), and Browse gains an **index picker** plus **Browse checked path** — one click to explore the index at the folder you just checked. Previously both tools could silently query an index left over from an earlier check and show "nothing archived" while the main check found the files. The all-indexes result note now also names the index where the files were actually found.
- **Storage-path mapping (new in 0.8)** — keep the current local folder and archived P5 path independent, and save per-server prefix substitutions for projects moved between storage volumes. Multiple rules are supported; the longest matching prefix wins. **Preview local path** is a temporary, unsaved mapping calculator: it shows the P5 path the draft rules would derive for a representative local path, but does not select or read a folder, contact P5, or affect main-window checks.
- **Review before checking (new in 0.8)** — automatic checking after a folder drop can be disabled in Settings so testers can review or edit the derived P5 path first.
- **Both roots in evidence (new in 0.8)** — History, proof reports, deletion receipts, and diagnostics distinguish the real local folder from the mapped P5 archive path.
- **Per-file proof** — disk size/date vs P5 size/archive-date/volume/barcode/location/media-type, with an `exact` / `close` / `mismatch` / `not-archived` verdict per file.
- **Proof before delete** — a CSV+TXT report is written *before* anything is removed; deletes only verified files, re-checks each just before removal, saves a receipt (+ optional NAS mirror & audit log).
- **Archive the not-archived** — submit straight to a P5 plan/client and monitor the job.
- **Source-path tagging (new in 0.7)** — when the app archives a file, it records that file's **full original path** in the P5 index's per-file `description` metadata, so you can later **search the archive by where a file came from** and see the origin right on the entry. On by default (Settings ▸ Archiving); only applied when the plan's index has a `description` key (a P5 default), so it never interferes with archiving.
- **Named archive jobs + manifest (new in 0.5)** — archive submissions now carry the **full source folder path** as the job title, so the P5 **job monitor shows the folder** instead of a generic "REST Archive job". The accepted files (`path → P5 handle`) are also logged and saved to the archive receipt as a durable record of what was archived.
- **Special-character filenames fixed (new in 0.6)** — files with a **backslash in the name** (which P5 stores internally as `^5c`) are now correctly recognised as archived instead of being wrongly reported as "not archived". Verified against a live server.
- **Browse handles backslash folders (new in 0.6.1)** — the Browse inspector (Advanced tools) can now navigate into folders whose names contain a backslash. Diagnostics-only; the Check/Delete/Archive workflow was already unaffected.
- **Clearer empty-result guidance (new in 0.6.3)** — the check is disk-driven (it compares files **on disk** to P5). When a check matches 0 files (e.g. the local copies were already deleted), an inline hint explains this and points you to **Deep verify** / **Browse** to see what P5 holds. A **Settings gear** is now in the main window, and **"Search all archive indexes"** has its own clearly-labelled section in Settings.
- **Session logging (new in 0.4)** — every API call, archive job step and error is written to a per-launch log. **Verbose logging is on by default**, so if anything misbehaves (e.g. an archive that doesn't archive) the log already captures the submit request, P5's raw response, the job ID and each status poll. Use **Tools ▸ Zip Logs to Desktop** to bundle it into a single `.zip` and send it in — no passwords are ever logged. Turn verbose off in **Settings ▸ Diagnostics & Logs** if logs get large.
- **One-shot actions + auto re-check**, plus onboarding (welcome guide, in-app Help/About).

**What to test**

- **v0.8 Phase 1 path mapping:** follow the focused **[tester checklist](docs/API-BETA-V0.8-TESTER-NOTES.md)**, especially review-before-check, current `storageA` → archived `storageB`, per-server persistence, and proof paths.
- Run the **same folders** through both apps and compare: archived vs not-archived counts should agree.
- The **full chain** on a throwaway folder: check → proof report → delete → receipt; confirm the receipt is accurate and P5 still holds the files.
- An **archive submit** on a disposable plan; confirm the job runs and a re-check shows the files archived. Then check the **P5 job monitor shows the folder path** (not "REST Archive job"), and the saved archive receipt lists each `path → handle`.
- **Multi-index** on a file in a non-default index; **size-mismatch** handling on a re-saved `.drp`/`.drt`.
- **Special characters:** archive files that have a **backslash in the name**, then Check — they should show **archived** (not falsely "not archived").
- **Disk-driven check:** check folders whose files are **still on disk**. Checking a folder whose files were already deleted correctly shows 0 archived (nothing local to compare) and points you to **Deep verify** — that's expected. Files in a non-default index need **Settings ▸ Search all archive indexes** on.
- **Logging:** after an archive, **Zip logs to Desktop** and confirm the log shows the submit, response, job ID and poll states.

![P5ArchiveManager-UI](https://github.com/user-attachments/assets/55d39389-f5ae-4026-8579-b1b1cfab8fab)


![macOS](https://img.shields.io/badge/macOS-14.0+-blue) ![Swift](https://img.shields.io/badge/Swift-5.9-orange) ![License](https://img.shields.io/badge/License-MIT-green)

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
