# P5 Archive Manager API 4.8.1 (build 134) — beta

ProRes and similar video gets its preview again, black previews are avoided, and the preview settings are easier to find. Checking, restoring and
deleting work as they did. Requires macOS 14.6 or later; universal Intel and Apple silicon app.

## Fixed

- **ProRes, DNxHD and other 4:2:2 or 4:4:4 video gets a preview.** The app refused its own good previews with *ffmpeg
  could not generate a valid video JPEG*. Previews that really are damaged are still refused. Files archived without a
  preview can get one with *Fill missing previews + metadata*; nothing is archived again.
- **The progress window keeps its buttons in view.** Opening *Current batch details* pushed the title and buttons out of
  the window.
- **The TSV inventory folder is under Settings ▸ Sources.** Three texts said General.

## New

- **Black previews are avoided.** When the chosen frame of a video is black, the app tries the middle, then other positions.
  A video with only black frames still gets a preview, and its details say so. Previews already in P5 are not changed.
- **Previews & Metadata has its own tab in Settings.** The preview tools, metadata fields and preview cache moved there
  from Archiving. *Previews and metadata settings…* in the Archive sheet opens it.
- **Stopping for review is clear.** With *Pause to review results before adding previews and metadata* on, the window says
  that the files are archived and the previews and metadata are not sent yet, and offers *Review and send…*.

## Limits

The limits listed in the [4.7.0 notes](API-V4.7.0-RELEASE-NOTES.md) still apply. It remains a beta: test first with
disposable media and a plan that does not delete at the source.
