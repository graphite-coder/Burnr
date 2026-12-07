Burnr 1.0.0 Release Candidate 4
===============================

Burnr is a GPL v3 USB boot drive creator with a simplified
three-step UI: **Choose image -> Choose device -> Burn!**

Source release candidate. RC1 compiled cleanly on MSYS2/MinGW (tested by the maintainer).
RC2 changes have NOT been compiled or run by the person preparing them.

Changes in RC4
--------------
- Fix Cancel/Apply buttons clipped at the bottom of Write Settings.
- Dark theme for push buttons (Settings, Cancel, Apply) in dark mode.

Changes in RC3 (Settings confirmed opening in RC2)
------------------------------------------------
- Fix garbled "Write Settings" window title (ANSI window used DefWindowProc, now DefWindowProcA).
- Fix closed combo boxes being drawn in the highlighted "selected" colour.
- Fix "Bad block passes" row overlapping "Persistent storage".

Changes in RC2
--------------
- Fix: the language toolbar was sized from an uninitialised `SIZE` (TB_GETIDEALSIZE only fills
  `cx`), so it could cover the header and swallow clicks. Now zero-initialised and clamped via
  `BurnrPlaceToolbar()`.
- Settings is a native BUTTON (`IDC_BURNR_SETTINGS`) that sends WM_COMMAND; the old painted
  hit-area still works as a fallback and is padded.
- Log lines prefixed `Burnr:` trace Settings clicks and window-creation failures.
- Build warnings removed.
- Settings opening confirmed working by the maintainer.

What's in RC1
-------------
- Version bumped from 0.0.x to **1.0.0-rc4** (window caption, VERSIONINFO, OriginalFilename
  `burnr-1.0.0-rc4.exe`). The title bar shows "Burnr 1.0.0 RC1".
- Pre-release tag is controlled by `BURNR_PRERELEASE` in `src/burnr.h`. Delete that line
  for the final 1.0.0 build.
- Three-step header UI, dark-mode support, Write Settings panel (file system, cluster size,
  volume label, quick format, extended label, bad blocks + passes, persistence).
- Online update check stays disabled (Burnr has no update server of its own, and comparing
  1.0.0 against burnr.example would wrongly offer Burnr 4.x downloads).

Fixes since 0.0.6 (found by source review)
------------------------------------------
1. `BurnrDrawSettingsCombo` (src/ui.c) had literal `\t` text in place of tab characters on
   30 lines, so the function body contained stray backslashes and would not compile.
2. `BurnrDisableNativeTheme` was called before it was declared. It is `static`, so this is a
   hard error on modern GCC/MinGW. Added a forward declaration.
3. Removed dead code: the unused acrylic-blur helpers, the overlay window procedure and the
   no-op fade timer. They produced unused-function warnings and duplicated types already in
   `darkmode.h`.
4. Cleaned the tree: removed `burnr.c.bak`, `configure~` and a stray file named
   `tatus --short`; moved the audit/fix notes into `docs/`.

Before you ship (needs a Windows/MSYS2 machine)
-----------------------------------------------
1. `make clean && make -j12` with the MinGW toolchain you used for 0.0.x. Fix anything the
   compiler reports - this RC was reviewed by reading, not by building.
2. Smoke test: Windows ISO, a Linux ISO with persistence, a raw .img, dark and light mode,
   language menu, Settings -> Apply, Burn! on a spare USB stick.
3. Code-sign the exe if you distribute it.

Known limitations
-----------------
- Several Settings captions ("FILE SYSTEM", "Write Settings", header step names) are
  hard-coded in English and are not localised.
- The header/timer layout assumes a fixed 920 px (DPI-scaled) window width.
- The legacy controls still exist (hidden) and keep doing the real work.

License
-------
GPL v3. See NOTICE.md for copyright and attribution. Burnr is not affiliated with or endorsed by the
Burnr project. Keep LICENSE.txt and source availability with every binary you distribute.
