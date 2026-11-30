# P5 Archive Manager API 4.6.11 — Your plan and client, filled in

It includes everything since 4.6.6: names ending in `*` or holding a backslash archive (build 103), barcodes and unreadable tapes after the
fallback search (4.6.7), not searched is not *not archived* (4.6.8), where each file was found (4.6.9) and lookups while the screen is locked
(4.6.10).

### The plan and client are remembered, per server

The Archive sheet opened with both pickers empty every time. It now loads the server's plans and clients and fills in the pair used last on that server.
**Set as Default** keeps a pair that is always filled in; **Clear Default** goes back to the last used.

- A plan that **deletes at the source** is never filled in for having been used last. It can be the default while *Block archive plans that
  delete at the source* is off; Archive then asks first, unless you picked it yourself. It is not filled in with the block on, or when the plan
  has been changed on the server to delete more than when you set it.
- A plan whose details could not be read is never filled in.
- A plan or client that is no longer on the server is said, and left empty.

### Tagging stops the plan's metadata scripts

P5 8.0.6 does not run a plan's metadata script (such as `exiftool.sh`) on a file that arrives with metadata of its own. **Tag archived files with their
source path**, on by default, sends some, so the script never ran for files archived with this app. Previews are not affected. For a plan
with a metadata script, turn the setting off (Settings ▸ Archiving). Nothing about the setting itself changed.

### A search that is moving is never stopped

The fallback search ended after a fixed time, however well it was going. **Stop if nothing moves for** (10 minutes by default) now ends it only when P5 has
not answered and nothing was read further for that long. The files it did not get to are *Not checked*.

A progress bar shows each counted step: it only moves forward, with one rounded time left. Entry handles have it too.

### Copies on readable tape

- *Check the other copies* answers with how many files have a copy on a readable tape and how many do not.
- A copy that needs several volumes is no longer read as several copies when P5's lists do not say which belong together.

### What to test

- Archive twice on the same server: the second time the pair is filled in. Then Set as Default, and a plan that deletes.
- With a plan that has a metadata script: tagging off, and the job report says the metadata was loaded.
- A long fallback search: it goes on past the minutes set, and the bar never goes back.
- **Do not delete from a fallback search result** until it has been compared with P5 for a project you know.

This is a beta. Keep another verified copy of anything you delete.
