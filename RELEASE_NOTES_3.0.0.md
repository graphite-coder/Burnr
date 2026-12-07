Burnr 3.0.0
===========

Burnr is a GPL v3 USB boot drive creator. This release focuses on a larger,
cleaner three-stage front end while retaining Burnr' established image-writing
and formatting backend.

What's new
----------
- Reworked the main surface into three distinct cards with clearer spacing.
- Added a compact Burnr 3.0 product masthead and clearer step naming.
- Increased the interface scale to 130% and widened the main window to give
  device names and stage labels more room.
- Increased the USB picker and Settings hit surfaces for easier interaction.
- Kept the light/dark palette adaptive and used GDI resource restoration for
  the added drawing objects.
- Updated the application version, executable metadata and window caption to
  3.0.0.

Compatibility and scope
-----------------------
- The original backend remains responsible for device enumeration,
  partitioning, formatting, ISO processing and writing. Burnr's new UI does
  not replace or reimplement those safety-critical operations.
- Existing advanced options remain in the Settings panel.
- This source package has not yet been compiled or smoke-tested on Windows.
  Treat it as a development build until it passes the test checklist below.

Required Windows validation
---------------------------
1. Build with the project's supported Visual Studio or MinGW/MSYS2 toolchain.
2. Test Windows and Linux ISOs, raw images, persistence-capable images and a
   non-bootable image.
3. Test light/dark mode, 100%, 125%, 150% and 200% DPI, and moving between
   monitors with different scaling.
4. Test device refresh, multiple removable drives, drive labels, long device
   names, language selection and every Settings control.
5. Confirm that the warning identifies the correct target drive before
   writing. Perform write tests only on disposable USB media.
6. Verify the final executable metadata and run a clean release build.

No claim of Burnr superiority or performance improvement is made without
comparative testing. Burnr is independent and is not endorsed by Burnr.

License
-------
GPL v3. Keep LICENSE.txt and corresponding source availability with every
binary distribution.
