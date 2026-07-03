# Known Limitations

SongLens is useful right now, but there are some intentional limits and some areas that are not fully validated.

## Platform

- SongLens is currently a Windows desktop app
- Primary supported target is `Windows 11 x64`
- Windows 11 ARM may work through x64 emulation, but it is not the primary validated target

## File Compatibility

- Studio One 4 and up
- Unusual or malformed `.song` archives may show only partial data

## Launch Integration

- SongLens includes launch integration for compatible installed versions of Studio One or Fender Studio directly from a `.song` file
- Currently tested only with Studio One 7.x and Fender Studio Pro 8.x 

## Data Coverage

- Not every song contains every internal file SongLens can read
- Some songs may not include:
  - `notes.txt`
  - `notepad.xml`
  - device mapping data
  - usable History data

When those files are missing, SongLens may still show partial information.

## Windows Security Prompts

- New or unsigned builds may trigger Microsoft Defender SmartScreen warnings until reputation is established
