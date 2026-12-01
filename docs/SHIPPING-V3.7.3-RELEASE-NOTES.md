# P5 Archive Manager CLI 3.7.3 (Build 7) — beta

The latest version of the `nsdchat` edition, offered to CLI 3.7.2 users by the update check. It is labelled beta while it is tested. It is
separate from P5 Archive Manager API, which does not offer it.

## Better name matching for archived files

Files are matched to the P5 archive more exactly, including names with special characters or spaces. This applies to
the archived and not-archived lists, the CSV report, the counts, and the files offered for Delete. We recommend updating before using Delete.

## Please test

Use files that are **backed up and safe**, not your only copy:

1. Make a folder with some files you know are archived and some you know are not yet archived. Include names with spaces,
   brackets and other special characters.
2. Check the folder. Confirm each file is on the right list, and that the counts are right.
3. In the CSV, confirm each row's size, date and barcode belong to that file.
4. If you use Delete, confirm that only the archived files were removed.

Please report any file on the wrong list, with its name if you can share it.
