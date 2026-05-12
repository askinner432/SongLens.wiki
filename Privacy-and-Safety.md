# Privacy and Safety

SongLens is a local Windows desktop application for browsing metadata from Studio One and Fender Studio `.song` files.

## Local-Only Operation

SongLens is designed to run locally on your machine.

- no network access is required
- no cloud connection is needed
- no account sign-in is required

## Data Handling

SongLens reads `.song` files directly from folders you choose.

It may read internal files such as:

- `metainfo.xml`
- `Song/song.xml`
- `Devices/musictrackdevice.xml`
- `Devices/audiosynthfolder.xml`
- `notepad.xml`
- `notes.txt`

This data is used only to display information inside the app.

## File Modification

SongLens is intended as a browsing and inspection tool.

It does not exist to modify your `.song` files.

## Local Settings and Logs

SongLens stores local settings under:

`%LocalAppData%\SongLens`

This may include:

- `song-metainfo-browser.config.json`
- `startup.log`
- `startup-error.log`

These files are stored locally on your system and are used for settings and startup diagnostics.

## Windows Security Prompts

Because SongLens is a Windows desktop application and newly published builds may be unsigned or have limited reputation, Windows may show a Microsoft Defender SmartScreen warning on first launch.

Only run SongLens if you downloaded it from a source you trust.

## Scope of the Tool

SongLens is intended to help users inspect and organize song libraries more easily.

It is not intended to:
- upload your song data
- sync your files
- replace your DAW
- make automatic changes to your project archives
