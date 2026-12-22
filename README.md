# Misprint

A complete GNOME theme that looks like a risograph print: two inks, fluorescent
pink and riso blue, laid down a hair out of register. The light look is warm
uncoated paper. The dark look is the same inks on black stock, where the pink
glows and the blue turns aqua.

There are no soft shadows. Where something floats, the second ink shows at a
hard offset, as if the sheet slipped in the press.

![The dark and light wallpapers](docs/wallpapers.jpg)

![Folder icons on dark and light backgrounds](docs/folders.png)

| | Dark (`Misprint`) | Light (`Misprint-Light`) |
|---|---|---|
| Top bar | black stock with a pink rule along its edge | paper with the same pink rule |
| Quick settings | pink slabs for toggles that are on, with a blue offset | the same, in deeper inks |
| Apps (GTK 4 and GTK 3) | pink accent, blue offset on main buttons, two ink bars on selected sidebar rows | the same on paper |
| Wallpaper | halftone sun and hills, printed in light | the same print on paper, the inks overprinting to violet |

It also covers menus, the calendar and notifications, dialogs, the volume and
brightness popups, Alt+Tab, the overview and app grid, scrollbars and the
folder icons. Each folder is misregistered differently. If you use the Magnify
Dock extension, the dock gets the offset too.

Fonts are not touched.

Tested on Fedora 45 with GNOME 51.

## Install

```bash
./install.sh
```

No sudo needed: everything goes into your home folder. The top bar needs the
*User Themes* extension (`gnome-shell-extension-user-theme` on Fedora).

The installer sets the GTK theme, shell theme, icons, cursor (Adwaita), accent
color (pink) and wallpaper. It saves your previous settings first.

Switching Dark Style in Settings or Quick Settings swaps the whole desktop
between the two looks. GTK 4 apps follow by themselves; a small user service
(`misprint-follow`) switches GTK 3 apps and the top bar.

## Remove

```bash
./uninstall.sh
```

This puts back the theme, icons, cursor, accent color and wallpaper you had
before the first install.

## Rebuild

```bash
python3 build.py && ./install.sh
```

Needs Python 3, PyGObject and Pillow. The shell theme is made from your
installed GNOME's own stylesheet, so rebuild after a GNOME upgrade. The colors
live in `src/palette.py`, and the hand-written styling in `src/*.css`.

## Flatpak apps

Flatpak apps don't read your home folder's themes by default. To theme them
too:

```bash
flatpak override --user --filesystem=xdg-config/gtk-4.0:ro --filesystem=xdg-data/themes:ro
```

## License

MIT for this repository's own files; see [LICENSE](LICENSE).

The GTK 3 layer is built on [adw-gtk3](https://github.com/lassekongo83/adw-gtk3)
6.5 (LGPL-2.1), vendored in `vendor/adw-gtk3` with its license. The built shell
theme includes GNOME Shell's own stylesheet (GPL-2.0-or-later), read from your
system at build time.
