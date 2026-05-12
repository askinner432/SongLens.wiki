# Known Limitations

SongLens is useful right now, but there are some intentional limits and some areas that are not fully validated.

## Platform

- SongLens is currently a Windows desktop app
- Primary supported target is `Windows 11 x64`
- Windows 11 ARM may work through x64 emulation, but it is not the primary validated target

## File Compatibility

- Older Studio One and Fender Studio versions may work, but are not fully validated for this release
- Some unusual or malformed `.song` archives may show only partial data

## Launch Integration

- SongLens does not launch Studio One or Fender Studio directly from a `.song` file
- Reliable version-aware launch behavior was not included in this release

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
