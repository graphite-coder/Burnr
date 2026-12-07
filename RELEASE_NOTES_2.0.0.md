Burnr 2.0.0
===========

Burnr is a GPL v3 USB boot drive creator with a simplified
three-step UI: **Choose image -> Choose device -> Burn!**

This is the first non-release-candidate version. It consolidates RC1-RC4 and fixes the
remaining defects found by reviewing the Burnr-specific code (`src/ui.c`).

**Build status: NOT compiled or run.** The changes were reviewed by reading and the new code was
syntax-checked against stubbed Windows headers (`gcc -fsyntax-only -Wall -Wshadow -Wunused`, no
warnings), but there was no MinGW toolchain available. See "Before you ship".

Changes since 1.0.0-rc4
-----------------------
Write Settings panel
- Layout now scales with DPI. Control positions were hard-coded pixels while the window itself was
  scaled, so at 125%+ the controls bunched up in the top-left corner.
- Window is sized from the wanted *client* area (`AdjustWindowRectEx`), so borders and the title bar
  can no longer clip the Cancel/Apply buttons, and it is clamped to the monitor's work area.
- Tab, Enter (= Apply) and Esc (= Cancel) now work. The panel is not a dialog and was never given
  to `IsDialogMessage()` by the main message loop.
- The panel is fully Unicode now (it was an ANSI window). Combo entries, the volume label and the
  persistence size are copied with the wide-character APIs, so non-ASCII text (e.g. Ukrainian volume
  labels, localised cluster-size names) is no longer mangled on systems with another ANSI code page.
- Captions are taken from the (already localised) legacy controls and messages (file system,
  cluster size, volume label, quick format, extended label, bad blocks, number of passes, persistent
  partition size, Cancel). English remains the fallback.
- Closing the panel re-enables the main window *before* destroying the panel (prevents another
  application from grabbing focus), and releases the cached brushes/font so the next opening
  follows the current light/dark theme. Removed the always-on-top flag and the extra taskbar button.
- Removed dead overlay/alpha/animation leftovers.

Header
- Painting and hit-testing used different widths for the step columns (they disagreed on the
  toolbar width), so clicks near column borders could hit the wrong step. Both now use one helper.
- The header is double-buffered and repainted only when its content changes (image, device,
  theme, DPI) instead of unconditionally every 400 ms. This removes the flicker.
- Removed the per-click log line (Settings opening is still logged).

Size and layout
- The whole Burnr UI (window, header, Settings panel) is 25% larger: one constant, `BURNR_ZOOM` in
  `src/ui.c` (1.25f). Set it to 1.0f for the old size.
- The three steps are centered on the full window width (the language toolbar no longer pushes them
  to the left) and the header content is vertically centered.

Version
- 2.0.0 everywhere: window caption, VERSIONINFO (`FILEVERSION`, `ProductVersion`, ...),
  `OriginalFilename` = `burnr-2.0.0.exe`, log line. `BURNR_PRERELEASE` is no longer defined, so no
  "RC" tag appears in the title. A single `BURNR_VERSION_STR` in `src/burnr.h` feeds the log.

Before you ship (needs a Windows/MSYS2 machine)
-----------------------------------------------
1. `make clean && make -j12`. Fix anything the compiler reports.
2. Smoke test: Windows ISO, a Linux ISO with persistence, a raw .img, dark and light mode, 100% /
   150% / 200% DPI, language menu (check Settings captions in a non-English language),
   Settings -> Tab/Enter/Esc/Apply/Cancel, Burn! on a spare USB stick.
3. Code-sign the exe if you distribute it.

Known limitations
-----------------
- Header step names/captions ("Choose image", "Burn!", "Settings", ...), the "WRITE SETTINGS" title
  and the "Apply" button are still English only; Burnr has no matching strings to reuse.
- The header assumes a fixed 1150 px (920 x BURNR_ZOOM, DPI-scaled) window width and is sized once at start-up; moving
  the window between monitors with different DPI is not handled (WM_DPICHANGED).
- The legacy controls still exist (hidden) and keep doing the real work.
- `PositionMainControls()` still contains the old, unreachable classic-layout code after its early
  `return` (kept for reference; not compiled into any behaviour).
- Online update check stays disabled (Burnr has no update server of its own).

License
-------
GPL v3. See NOTICE.md for copyright and attribution. Burnr is not affiliated with or endorsed by the
Burnr project. Keep LICENSE.txt and source availability with every binary you distribute.
