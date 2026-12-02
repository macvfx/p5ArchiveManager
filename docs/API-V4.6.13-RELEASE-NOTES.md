# P5 Archive Manager API 4.6.13 — Less noise from copied folders

### Synology leftovers can be ignored

A folder copied off a Synology as plain files brings the NAS's index cache with it: an `@eaDir` folder inside each folder, holding a subfolder per media
file with thumbnails and a `SYNOINDEX_MEDIA_INFO` file. None of it is project content, but every file read as not archived, kept *Safe to delete* off and
could fill *Possible matches*. With **Settings ▸ Archiving ▸ Ignore known temporary files** on (off by default), a check now also leaves out:

- everything inside a folder named exactly `@eaDir` or `#recycle` (any case)
- files whose names end `@SynoEAStream` or `@SynoResource` (Synology's copies of a Mac file's extended attributes and resource fork)

Every ignored file is listed under the result with why, in the proof report and in the session log. Ignored files are counted nowhere and never deleted.
A folder merely containing `@eaDir` in its name is not caught.

### Fewer false possible matches

A camera card's `clip.CPF` and `clip.XML` scored about 90% against the archived `clip.MXF` and were offered as possible matches, burying the real leads.
A possible match now needs the same extension. A possible match was never proof, so no file's archived or not-archived result changes.

### Cleaning a copied folder by hand

The option only leaves these files out of a check. To remove them from a folder for good, list them first, then delete:

```bash
find "/path/to/folder" -name '@eaDir' -type d -prune -print
find "/path/to/folder" -name '@eaDir' -type d -prune -exec rm -rf {} +
```

On the Synology, turning off indexing for the shared folder stops new `@eaDir` folders; when copying off it, exclude them
(`rsync --exclude='@eaDir' --exclude='@Syno*' --exclude='#recycle'`).
