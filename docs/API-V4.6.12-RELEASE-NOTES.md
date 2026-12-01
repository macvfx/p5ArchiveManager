# P5 Archive Manager API 4.6.12 — What a different size means

### Small size differences no longer look like a problem

P5 counts its own data and a file's attributes in the size it lists, so P5's size is nearly always a little larger. Until now a larger difference was reported as
*Size mismatch … do not delete without review*. A file now counts as archived when its modification date agrees and P5 is only slightly larger, or when its attributes
account for the difference. A symlink (common inside FCP libraries), an empty file or a small stand-in never counts as the original.

### Every other difference says what to do

Files P5 holds under the same name but with another size are grouped: *Changed since archived*, *P5 has only a link*, *Link on disk, real file in P5*, *Empty or
stand-in file on disk* and *Different size, reason not known*. Each group has an explanation and, where it makes sense, **Archive these…** or **Ignore**. All of them
stay on disk. After archiving a changed file again, P5 lists the new copy.

### Archived, date differs

A file whose size matches but whose date is not the one P5 recorded is listed under this heading. Copying can do that, and so can editing. These still count as a
size match and **Delete can include them**, so look at the list before deleting.

### Save Differences (no names)

A CSV of sizes, dates and results, with no file, folder or server names in it, to send when something looks wrong.

### Archive volumes in P5 Server Info

**Tools ▸ P5 Server Info** lists the archive tapes and disks P5 knows, filtered by appendable or full/read-only, by online or offline, and by text. It only
reads. Not yet tested on a tape library: *Online* is what P5 reports for the volume.

### Clearer windows and names

- Check Details, Check History, **Browse P5 Archive Index** (was Browse Index) and **P5 Server Info** (was Server Info) have clearer titles, coloured counts, and blue for
  buttons that start something. **Clear History…** asks first.
- The handles row in Check Details says how many files P5 confirmed.

### Fixed

- The proof CSV's last headings were one column off their values in a spreadsheet. Saved reports are not changed.
- P5 Server Info could show one server's clients and plans after another was picked.

### Delete

Which files Delete may remove has not changed: only those that match by size. Files that match by date or attributes stay on disk in this version.

### What to test

- Check folders you know are archived, with backups: does each group's wording fit its files, and is the next step clear?
- An edited file, an FCP library with linked media, a folder on a network share, and older Mac files with resource forks.
- If a file you know is archived is listed as different, or an edited one is not, send the **Save Differences (no names)** CSV.
- Archive volumes on a tape library: do *Appendable* and *Online* agree with P5's own volume list?

This is a beta. Test with known archived and not-yet-archived files that are backed up, and keep another verified copy of anything you delete.
