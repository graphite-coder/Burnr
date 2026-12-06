# Burnr

**A simplified three-step USB boot drive creator for Windows.**

Burnr is an unofficial GPL v3 fork of [Rufus](https://github.com/pbatard/rufus).
It replaces the classic Rufus dialog with a minimal workflow:

1. **Choose image**: pick an ISO or disk image
2. **Choose device**: pick the destination USB drive
3. **Burn**: start writing (advanced options live under *Settings*)

The Rufus-derived backend for device detection, formatting and image writing is
kept intact. Only the interface is redesigned.

## Features
- Three-card interface with a step-by-step flow
- Dark and light theme support
- Compact Settings panel: file system, cluster size, volume label, quick format,
  bad-block check, persistence
- Same image support and write logic as upstream Rufus

## Build
Use the Visual Studio solution or the MinGW/MSYS2 flow described in the upstream
Rufus README:

    make clean && make -j12

## Status
Beta. The current source snapshot has not been fully validated: build it on
Windows and test image writing on **disposable USB media only**. Writing an image
erases the target drive.

## License
GPL v3, same as Rufus. Keep the full source tree and `LICENSE.txt` when
redistributing. Burnr is not affiliated with or endorsed by the Rufus authors.
