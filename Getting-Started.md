# Getting Started

SongLens is a Windows desktop app for browsing metadata from Studio One and Fender Studio `.song` files.

## Requirements

- Windows 11 x64
- Access to a valid Studio One or Fender Studio songs folder

## Install Or Run

You can use either:

- the portable build from the Releases page
- the Windows installer from the Releases page

## First Launch

1. Download SongLens from the official GitHub Releases page.
2. Launch the app.
3. If Windows shows a SmartScreen warning, choose `More info > Run anyway` only if you trust the official release source.
4. On first launch, SongLens will prompt you to choose your songs folder.
5. Once selected, the folder tree and song list will load automatically.

## What Gets Saved

SongLens stores these settings locally:

- selected songs folder
- theme choice
- custom grid column widths

Stored location:

`%LocalAppData%\SongLens`

## If Nothing Appears

If the app opens but no songs are shown:

- confirm you selected the correct root folder
- confirm the folder contains `.song` files
- remember that autosaved `.song` files are filtered out of the normal browsing view
