# P5 Archive Manager CLI 3.7.5 (Build 9) — beta

The latest version of the `nsdchat` edition, offered to CLI users (3.7.2 and later) by the update check. It is labelled beta
while it is tested. It is separate from P5 Archive Manager API, which does not offer it.

## File names in the archived report

A file name with a comma no longer shifts the columns of its row in the archived CSV, and every name is listed exactly as it is on disk.
Reports saved by earlier versions are not changed. The report is the same otherwise.

## Faster checks

Barcode, label and location are looked up once per tape instead of once per file, so a check asks P5 for less. On a 71-file test
folder a check took 22 seconds instead of 35.

## Also in the 3.7.3 and 3.7.4 betas

Better name matching for archived files, a check again after Delete, the Deletion Record and a default server. See the
[3.7.4 notes](SHIPPING-V3.7.4-RELEASE-NOTES.md) and the [3.7.3 notes](SHIPPING-V3.7.3-RELEASE-NOTES.md), including how to test with known
archived and not-yet-archived files that are backed up and safe. If you use 3.7.2 or earlier, we recommend updating before using Delete.
