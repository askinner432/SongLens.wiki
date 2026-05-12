# FAQ

## Does SongLens require Studio One or Fender Studio to be installed?

No. SongLens reads `.song` files directly.

## Does SongLens modify my songs?

No. SongLens is intended as a browser and inspection tool.

## Does SongLens upload anything?

No. SongLens runs locally and does not require network access.

## Why doesn’t SongLens launch Studio One or Fender Studio directly from a `.song` file?

That behavior was not included because there are too many versioning, install-path, and reliability variables to make it trustworthy right now.

## Why am I seeing a SmartScreen warning?

New or unsigned Windows applications may trigger SmartScreen warnings until reputation is established.

If you downloaded SongLens from the official release page, you can use `More info > Run anyway` to continue.

## Will SongLens work with older Studio One versions?

It may, but older versions are not fully validated for this release.

## Does SongLens support Mac?

This release is a Windows desktop app.

## What metadata does SongLens read?

SongLens reads data from internal files such as:

- `metainfo.xml`
- `Song/song.xml`
- `notepad.xml`
- device-related XML files
- `notes.txt`

## Can SongLens open autosaved songs?

Autosaved `.song` files are filtered out of the normal browsing experience by default.
