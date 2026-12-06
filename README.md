# Tiberius for Firefox

A sci-fi HUD theme for Firefox in teal and orange, made to match the
[Tiberius theme for KDE Plasma](https://github.com/reynsys/Tiberius).

## What it changes

- Dark tab strip with a thin HUD rail along the very top: a double-rail section, an orange bar, a segment
  meter and an orange corner, kept above the tabs at any window width
- The open tab is marked with an orange line and orange text
- Dark toolbar with teal icons; the address bar gets a teal border, orange when you click into it
- Menus, right-click menus and address bar suggestions in teal, with an orange glow on the row under the mouse
- Dark sidebar and New Tab page; Settings and Firefox's other own pages follow dark mode

A theme only colours Firefox itself. Websites look the same as before.

## Install

Get it from addons.mozilla.org: https://addons.mozilla.org/firefox/addon/tiberius/
Firefox keeps it up to date by itself.

## Tip: the Tiberius window border

If you use the Tiberius theme for KDE Plasma, you can have its cut-corner window border around Firefox too:
Firefox menu (☰) > More tools > Customise toolbar... > tick **Title Bar** at the bottom left, then Done.

## Building it yourself

`theme/` holds the theme as Firefox reads it (manifest, the header picture and the rail tile).
`source/make-tiberius-mozilla.py` draws the pictures and writes the add-on files
(needs Python 3 and ImageMagick):

    python3 source/make-tiberius-mozilla.py out/

It also builds the matching Thunderbird theme. The version number is in `source/VERSION-mozilla`.

### Changes

- **1.2** New HUD strip at the top: one rail across the full width and the detail on the right, all kept
  above the tabs. In 1.1 the two header pictures overlapped in narrower windows and their lines ran behind the tabs.
- **1.1** First release.

## License

GPL-3.0-or-later. Made by Rey Osman. The artwork is original.
On addons.mozilla.org, which only offers Creative Commons licences for themes, it is published under CC BY-SA 4.0.
