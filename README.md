# Burnr

**A simplified three-step USB boot drive creator for Windows.**

1. **Choose image**: pick an ISO or disk image
2. **Choose device**: pick the destination USB drive
3. **Burn**: start writing (advanced options are under *Settings*)

## Build

MinGW/MSYS2:

    ./bootstrap.sh
    ./configure --host=x86_64-w64-mingw32   # or the host you used before
    make -j12

or open `burnr.sln` in Visual Studio.

## Status

Beta. Build it on Windows and test image writing on **disposable USB media
only**: writing an image erases the target drive.

## License

GPL v3. See `LICENSE.txt` and `NOTICE.md`.
