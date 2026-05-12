# For Developers

SongLens is a Windows desktop app for browsing metadata from Studio One and Fender Studio `.song` files without opening each project in the DAW.

This page is a practical orientation for developers who want to understand, build, or modify the project.

## Project Purpose

SongLens exists to solve a simple workflow problem: quickly inspecting large `.song` libraries without launching Studio One or Fender Studio for every project.

That product goal explains most of the technical choices in the codebase:

- local-only operation
- direct filesystem access
- pragmatic archive parsing
- desktop UI focused on browsing and inspection

## Repository Layout

- `src/SongMetainfoBrowser.App/`
  Main WinForms application

- `installer/`
  Inno Setup installer script

- `tools/`
  PowerShell helper utilities and earlier prototypes

- `docs/`
  Contributor notes and architecture walkthroughs

Key reference files:

- `README.md`
- `docs/CODEBASE.md`
- `STABILIZATION.md`
- `Publish SongLens Release.bat`
- `Build SongLens Installer.bat`

## Recommended Reading Order

If you are new to the codebase, this is the best reading order:

1. `src/SongMetainfoBrowser.App/Program.cs`
2. `src/SongMetainfoBrowser.App/MainForm.cs`
3. `src/SongMetainfoBrowser.App/SongMetadataReader.cs`
4. `src/SongMetainfoBrowser.App/SongMetadata.cs`
5. `src/SongMetainfoBrowser.App/BrowserConfig.cs`
6. `src/SongMetainfoBrowser.App/HistoryForm.cs`

For a broader walkthrough, see:

- `docs/CODEBASE.md`

## Architecture Overview

SongLens has three main concerns:

1. UI layout and interaction
2. `.song` archive parsing
3. local configuration and packaging

### Runtime Flow

At a high level:

1. `Program.Main()` starts the app
2. `MainForm` restores config and opens the main UI
3. the user selects or confirms a songs root folder
4. the folder tree is built from directories containing visible `.song` files
5. selecting a folder loads songs from that folder
6. `SongMetadataReader.Read()` parses each `.song` file
7. `MainForm.ShowMetadataDetails()` populates the details views

## Main Components

### `Program.cs`

Responsibilities:
- set the Windows AppUserModelID
- write startup diagnostics
- initialize WinForms
- launch `MainForm`
- capture startup failures in `startup-error.log`

### `MainForm.cs`

The central coordinator for the app.

Responsibilities:
- root folder management
- folder tree population
- search mode and browse mode
- song grid population
- details display
- theme application
- status updates
- launching supporting dialogs

`MainForm.cs` is intentionally broad and is the main behavioral hub of the app.

### `SongMetadataReader.cs`

The parsing layer.

Responsibilities:
- open `.song` files as zip archives
- read `metainfo.xml`
- read `Song/song.xml`
- read device XML for instrument mapping
- read `notepad.xml`
- read `notes.txt`
- normalize selected values for display

The parser is intentionally pragmatic and built around the app’s current display needs.

### `SongMetadata.cs`

The main display-oriented data model.

It holds:
- summary metadata
- notes and comments
- track and instrument information
- music part information
- raw attribute data

### `BrowserConfig.cs`

Handles persisted user settings:

- selected root songs folder
- selected theme
- saved grid column widths

### `HistoryForm.cs`

A focused supporting dialog for browsing and deleting files in a song’s `History` folder.

## How `.song` Files Are Read

Studio One and Fender Studio `.song` files are zip archives.

SongLens reads these internal files:

- `metainfo.xml`
- `Song/song.xml`
- `Devices/musictrackdevice.xml`
- `Devices/audiosynthfolder.xml`
- `notepad.xml`
- `notes.txt`

SongLens is tolerant where possible. Some internal files may be missing or inconsistent, so the app often prefers partial useful data over total failure.

## Search Behavior

Search runs beneath the selected root songs folder.

It checks fields such as:
- filename
- title
- artist
- year
- tempo
- key
- comments
- notes

The current design favors fast practical discovery over complex query behavior.

## Configuration and Writable Data

Installed builds store writable data under:

`%LocalAppData%\SongLens`

This includes:
- `song-metainfo-browser.config.json`
- `startup.log`
- `startup-error.log`

A repo-local config can still be discovered during development for compatibility with earlier workflows.

## Themes and UI State

SongLens supports:
- dark theme
- light theme

The app also remembers:
- selected songs root folder
- theme choice
- custom grid column widths

Theme work is mainly centered in:
- `AppTheme.cs`
- `AppThemes.cs`
- `ThemeColorTable.cs`
- `ThemeMenuRenderer.cs`
- `MainForm.ApplyTheme()`
- `HistoryForm.ApplyTheme()`

## Build

Build from source:

```powershell
dotnet build .\src\SongMetainfoBrowser.App\SongMetainfoBrowser.App.csproj -o .\app

Run in development:
.\Start SongLens.bat

Release
Portable release build:
.\Publish SongLens Release.bat

Installer build:
.\Build SongLens Installer.bat

Installer definition:

installer/SongLens.iss
Release Validation
Before publishing, review:

STABILIZATION.md
That checklist covers:

first-run behavior
folder tree correctness
song loading
search behavior
detail views
persistence
installer behavior
final sanity checks
Known Structural Tradeoffs
Current tradeoffs include:

MainForm.cs is centralized
parsing is direct rather than highly abstracted
config naming still preserves the legacy song-metainfo-browser.config.json filename
These are reasonable choices for the current size of the app, but they are the most obvious areas for future refactoring if the project grows.

Good First Places To Modify
add or reformat metadata fields
SongMetadataReader.cs
MainForm.ShowMetadataDetails()

change search behavior
MainForm.SearchSongs()
SongMetadataReader.GetSearchMatch()

change theme colors
AppThemes.cs

adjust grid or toolbar behavior
MainForm.cs

change persisted settings
BrowserConfig.cs
AppPaths.cs

change installer behavior
installer/SongLens.iss

Maintenance Advice
Before making structural changes:

understand the current runtime flow
preserve the local inspection workflow
be careful with compatibility-sensitive config behavior
avoid making tolerant parsing overly strict without a strong reason
test both app behavior and release behavior
A good maintainer mindset for SongLens is:

clarify structure without breaking the user workflow

