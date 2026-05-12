# For Developers

SongLens is a Windows Forms desktop app for browsing metadata from Studio One and Fender Studio `.song` files.

## Repository Layout

- `src/SongMetainfoBrowser.App/`
  Main WinForms application

- `installer/`
  Inno Setup installer script

- `tools/`
  PowerShell helper utilities

- `docs/`
  Contributor notes and codebase walkthroughs

## Recommended Reading Order

If you are new to the codebase, this is the easiest order:

1. `src/SongMetainfoBrowser.App/Program.cs`
2. `src/SongMetainfoBrowser.App/MainForm.cs`
3. `src/SongMetainfoBrowser.App/SongMetadataReader.cs`
4. `src/SongMetainfoBrowser.App/SongMetadata.cs`
5. `src/SongMetainfoBrowser.App/BrowserConfig.cs`
6. `src/SongMetainfoBrowser.App/HistoryForm.cs`

For a broader walkthrough, see:

- `docs/CODEBASE.md`

## Build

From the repo root:

```powershell
dotnet build .\src\SongMetainfoBrowser.App\SongMetainfoBrowser.App.csproj -o .\app
