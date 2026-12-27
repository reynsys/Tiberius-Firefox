# Tiberius for Firefox

A sci-fi HUD theme for Firefox in teal and orange, made to match the
[Tiberius theme for KDE Plasma](https://github.com/reynsys/Tiberius).

![Tiberius for Firefox](media/preview.png)

## What it changes

- A HUD panel across the top: a faint grid with crosshairs and scanlines behind the tabs and the toolbar
- A readout panel in the empty part of the tab row, next to the window buttons: the Tiberius logo, a ring gauge,
  readouts and a bar graph
- HUD rails along the very top and on the line between the tabs and the toolbar, with a centre marker that
  stays in the middle at any window width
- A console frame for the toolbar buttons, with one bay per button, fading out under the address bar
- Moving lights: lights run along the rails and around the button frame, a scan beam crosses the readout panel,
  the gauge, bars and power meter move, and the logo and name glow. Smooth, at 30 pictures a second
- The open tab is marked with an orange line and orange text
- Teal toolbar icons; the address bar gets a teal border, orange when you click into it
- Menus, right-click menus and address bar suggestions in teal, with an orange glow on the row under the mouse
- Dark sidebar and New Tab page; Settings and Firefox's other own pages follow dark mode
- The pictures are drawn at double size, so they stay sharp on scaled screens (150%, 200%);
  the moving lights are drawn at normal size

A theme only colours Firefox itself. Websites look the same as before.

## Install

Get it from addons.mozilla.org: https://addons.mozilla.org/firefox/addon/tiberius/
Firefox keeps it up to date by itself.

## Tip: the Tiberius window border

If you use the Tiberius theme for KDE Plasma, you can have its cut-corner window border around Firefox too:
Firefox menu (☰) > More tools > Customise toolbar... > tick **Title Bar** at the bottom left, then Done.

## Building it yourself

`theme/` holds the theme as Firefox reads it (the manifest and the HUD pictures).
`source/make-tiberius-mozilla.py` draws the pictures and writes the add-on files
(needs Python 3 with Pillow, and ImageMagick). It uses the Oxanium font (`source/Oxanium.ttf`, SIL Open Font
License, see `source/OFL-Oxanium.txt`) and the Tiberius logo (`source/tiberius-logo.svg`).

    python3 source/make-tiberius-mozilla.py out/

It also builds the matching Thunderbird theme. The version number is in `source/VERSION-mozilla`.
Add `--png` to write plain PNG pictures instead of the sharper SVG ones, `--still` to leave out the animation, or
`--fps=20` for fewer pictures a second. The animation used about 15% of one processor core on the laptop it was made
on; at 20 pictures a second about 11%, and about 1% without it.

### Changes

- **1.4** The HUD moves: lights along the rails, a scan beam, a working gauge, bars and power meter, and a glowing logo
  and name. The toolbar buttons sit in their own console frame; the old logo plate, which ended up behind the Reload and
  Home buttons, is gone, and so are the marks behind the extension icons.
- **1.3** A real HUD look instead of just colours: a grid across the whole top area, a readout panel with the
  Tiberius logo next to the window buttons, a logo plate beside the address bar, rails and a centre marker on the
  line between the tabs and the toolbar, and a see-through toolbar so the HUD shows behind it. Sharp on scaled screens.
- **1.2** New HUD strip at the top: one rail across the full width and the detail on the right, all kept
  above the tabs. In 1.1 the two header pictures overlapped in narrower windows and their lines ran behind the tabs.
- **1.1** First release.

## License

GPL-3.0-or-later. Made by Rey Osman. The artwork is original. The Oxanium font is under the SIL Open Font License.
On addons.mozilla.org, which only offers Creative Commons licences for themes, it is published under CC BY-SA 4.0.
