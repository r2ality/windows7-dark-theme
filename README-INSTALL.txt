Windows 7 Dark + AeroExperimental theme bundle
===============================================

This archive contains TWO application/desktop themes and one shared icon set.

1) Windows-7-Dark/
   The previous working dark Aero-glass build. Keep this installed as the
   fallback. Do not delete it while testing AeroExperimental.

2) AeroExperimental/
   The experimental GTKAerofork-inspired Cinnamon layout, modernized and
   restyled with the same black palette, light fonts, transparent titlebars,
   Windows 7 colored controls, Aero taskbar states and Nemo selection effect.

3) Windows-7/
   Shared Windows 7 icon theme used by both variants.

INSTALL
-------
1. Extract this archive.
2. Copy both Windows-7-Dark and AeroExperimental to ~/.themes (or ~/.local/share/themes).
3. Copy Windows-7 to ~/.icons (or ~/.local/share/icons).
4. Open Cinnamon System Settings -> Themes.
5. Set Applications and Desktop to AeroExperimental.
6. Set Window borders to AeroExperimental as well.
7. Set Icons to Windows-7.
8. Log out and back in if titlebars or shell elements do not refresh.

ROLLBACK
--------
If the experimental theme has layout glitches, choose Windows-7-Dark again
for Applications, Desktop and Window borders. The fallback copy is included
unchanged from the previous Windows-7-Dark-Cinnamon-Aero-Glass-Clear build.

BLUR
----
For live frosted blur, the optional Blur Cinnamon extension can be used as
described in BLUR-CINNAMON-SETUP.txt. No compositor is installed or changed
by this theme. Do not run Picom as a second compositor alongside Muffin.

CREDITS AND LICENSE
-------------------
AeroExperimental incorporates layout/styling ideas from Milli189's
GTKAerofork (https://github.com/Milli189/GTKAerofork), itself a fork of
User738git/GTKAero and the B00MERANG Windows 7 GTK theme. The upstream
repository declares GPL-3.0; see LICENSE in AeroExperimental.

The legacy upstream GTK4 stylesheet contains unresolved merge-conflict
markers, so this build intentionally retains the cleaned modern GTK4
stylesheet from the previous working dark theme rather than copying that
file verbatim. The Cinnamon-specific legacy layout hooks are ported into the
modernized Cinnamon stylesheet.
