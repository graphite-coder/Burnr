# Burnr 3.0.2 — Interface layout correction

## UI changes
- Removed the legacy DPI multiplier from Burnr's custom shell. This prevents the custom cards, controls, and Settings panel from being enlarged a second time on scaled Windows desktops.
- Reduced the main window to a compact 860 px design width and shortened the three-step header.
- Reduced the Settings panel to 460 × 450 logical pixels and tightened its label/control columns, row spacing, checkboxes, and action buttons.
- Kept the original device, formatting, image-writing, and settings logic intact.

## Validation
- Source-level layout changes only. A Windows build and runtime/DPI validation are still required before calling this a tested release.

## Header layout fix (step circles)
- Step circles now sit fully inside their cards instead of straddling the card border and overlapping the "USB BOOT DRIVE CREATOR" caption.
- Circles are filled with the card colour; connectors are drawn only in the gutter between cards.
- Device picker, Settings button and the hidden combo box share one set of layout constants, so the dropdown opens exactly over the painted picker.
- Dropdown chevron is drawn with an explicit pen (it was black on the dark theme).
- Window height is computed with AdjustWindowRectEx, removing the empty strip below the header.
- Window client height is enforced to match the header (no empty strip under the cards).
- Focus rectangle hidden on the native Settings button.
- File name / captions are inset from the card border.

## Rebranding
- All project names, file names, resource names, identifiers, URLs and localization strings were renamed to Burnr.
- Store-packaging resources and test images from the previous project were removed.
- Generated build files (Makefile, config.status, objects) were removed: run `./bootstrap.sh && ./configure` again.
