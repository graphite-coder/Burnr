Burnr 0.0.2 - source fixes
==========================

Changes in this test source:

1. Declared BurnrSettingsAnimTimer before its first use, fixing the MinGW C error
   reported by the build log.
2. Replaced the placeholder Write Settings panel with controls backed by Burnr'
   existing file-system, cluster-size, volume-label, quick-format, extended-label,
   bad-block, pass-count and persistence controls. Apply copies selections back
   into the original controls and dispatches the corresponding notifications.
3. Fixed the language-menu anchor: the toolbar rectangle is now queried for
   IDC_LANG and mapped from hMultiToolbar to screen coordinates.
4. Fixed GDI brush restoration in BurnrPaintHeader so the original selected brush
   is restored rather than a temporary brush that has already been deleted.

Build/test:
- Open the project with the same MinGW/MSYS2 toolchain used previously.
- Run: make clean && make -j12
- Test Settings on an image with persistence support and on a normal Windows ISO.
- Verify language menu placement and that the main window no longer exposes the
  original controls behind the Burnr header.

This is a source test build, not a compiled or signed executable. The available
runtime does not contain the Windows MinGW toolchain, so a Windows cross-build
could not be run here.
