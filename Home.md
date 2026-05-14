# SongLens Wiki

Welcome to the SongLens wiki.

SongLens is a Windows desktop app for browsing metadata from Studio One and Fender Studio `.song` files without opening each project inside the DAW.

This wiki is intended to help users get started quickly, understand the main features, and troubleshoot common issues. It also includes a small amount of developer-facing information for anyone interested in how the project is structured.

## Start Here

- [[Getting Started]]
- [[Feature Tour]]
- [[FAQ]]
- [[Troubleshooting]]
- [[Known Limitations]]
- [[Privacy and Safety]]
- [[For Developers]]

## What SongLens Does

SongLens is designed for fast local inspection of song libraries.

Core capabilities include:

- folder-based browsing for `.song` libraries
- search across title, artist, tempo, key, year, comments, and notes
- summary metadata display
- raw `metainfo.xml` attribute viewing
- track detail viewing
- notes viewing
- history viewing
- Song filtering based on number of +/- number of days
- Export to .CSV
- Single song metadata snapshots in Text or JSON 
- light and dark theme support

## Compatibility

- Primary supported target: `Windows 11 x64`
- Windows 11 ARM may work through x64 emulation, but is not the primary validated target
- Older Studio One / Fender Studio versions may work, but are not fully validated for this release

## Important Notes

- SongLens runs locally
- No network access is required
- SongLens is intended as a browsing and inspection tool
- SongLens does not currently launch Studio One or Fender Studio directly from a `.song` file
