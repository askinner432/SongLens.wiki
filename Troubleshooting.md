# Troubleshooting

## SongLens won’t launch

If Windows shows a SmartScreen warning:

- confirm you downloaded the app from the official release page
- choose `More info > Run anyway` only if you trust the source

If the app still fails to launch, check:

`%LocalAppData%\SongLens\startup-error.log`

## No songs are showing up

Check the following:

- did you select the correct songs root folder?
- does that folder actually contain `.song` files?
- are the files autosaved `.song` files that are being filtered out?

## I picked the wrong songs folder

Use the browse button in the app to select a different songs folder.

## Some metadata is missing

Some songs may not contain every internal file SongLens looks for.

Examples:
- no `notes.txt`
- no `notepad.xml`
- missing or unusual device XML

In those cases SongLens may show partial information rather than full details.

## Notes are empty

If the Notes tab is empty, the song may not contain a `notes.txt` file.

## History is empty

Not every song has a populated `History` folder.

## Settings are not being remembered

SongLens stores settings under:

`%LocalAppData%\SongLens`

Check whether:

- that folder exists
- your user account can write to it
- local security software is interfering

## Search is not finding what I expect

Remember that search checks these kinds of fields:

- filename
- title
- artist
- year
- tempo
- key
- comments
- notes

It searches beneath the current root songs folder, not only the selected folder.

## I expected SongLens to launch Studio One

That feature is not included in this release.
