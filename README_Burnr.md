# Burnr

Burnr is an unofficial GPL v3 fork of Rufus. It uses a simplified three-stage
workflow for selecting an image, choosing a destination device and starting a
bootable-media write.

## Build

Use the Visual Studio solution or the MinGW/MSYS2 build flow documented in the
upstream README. Keep the complete source tree and license when redistributing.

## Important

This is a source snapshot. It has not been compiled or hardware-tested in this
environment. Before release, build it on Windows and validate image writing on
disposable USB media. Never test destructive write operations on a drive that
contains data you need.

See `RELEASE_NOTES_3.0.0.md` for the changes and validation checklist.
