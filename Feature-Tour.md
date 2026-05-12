# Feature Tour

SongLens is built to help you inspect large `.song` libraries quickly without opening every project inside the DAW.

## Folder Browsing

SongLens displays a filtered folder tree based on your selected songs root.

What this means:
- folders with visible `.song` files appear in the tree
- folders can be expanded and collapsed
- selecting a folder loads the songs directly under that folder

## Search

SongLens supports search across:

- filename
- title
- artist
- year
- tempo
- key
- comments
- notes

Search runs beneath the current root songs folder, not just the currently selected folder.

## Summary View

The Summary tab shows key metadata such as:

- title
- artist
- year
- date created
- last modified
- tempo
- key signature
- time signature
- track count
- song length
- sample rate
- bit depth

## Raw Metadata View

The Attributes tab shows raw values read from `metainfo.xml`.

This is useful if you want to inspect the underlying song metadata directly instead of only the cleaned-up summary values.

## Track Details

The Tracks tab shows:

- track names
- mapped instrument names when available
- track notes when available

## Notes

The Notes tab displays song-level `notes.txt` content when present.

## History

The History viewer lets you inspect files stored in a song’s `History` folder.

## Theme Support

SongLens includes:

- dark theme
- light theme

Your selected theme is remembered between sessions.

## Quality-of-Life Features

SongLens also includes:

- autosaved `.song` filtering
- first-launch songs folder prompt
- saved grid column widths
- double-click to reveal a song in Windows Explorer
