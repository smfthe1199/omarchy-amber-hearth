# Amber Hearth

A cozy, earthy [Omarchy](https://omarchy.org/) theme: low amber lamplight,
worn leather, terracotta clay, and olive green. Parchment-colored text on deep
brown-charcoal surfaces, with amber highlights and muted secondary colors.

![Amber Hearth preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/smfthe1199/omarchy-amber-hearth.git
```

The install command clones the repo into `~/.config/omarchy/themes/amber-hearth`
and applies it automatically. To switch back later:

```bash
omarchy theme set "Amber Hearth"
```

Cycle the three bundled wallpapers with `omarchy theme bg next`. Your own extra
wallpapers go in `~/.config/omarchy/backgrounds/amber-hearth/`.

## Palette

| Role | Hex |
|---|---|
| Background | `#1b1815` |
| Darker background | `#100e0c` |
| Lighter background | `#2b2620` |
| Foreground | `#e9ddc7` |
| Accent (amber) | `#d9a05b` |
| Terracotta | `#c56f56` |
| Olive | `#8f9f6b` |
| Dusty teal | `#82a39a` |
| Dusty blue | `#8395a2` |

Icon theme: `Yaru-wartybrown`. The shell (bar, menus, popups, polkit, lock) is
styled in `shell.toml`; terminals and other apps are generated from
`colors.toml` by Omarchy.

## Wallpaper credits

The bundled photographs come from Wikimedia Commons and keep their original
Creative Commons licenses. They are credited in
[`backgrounds/CREDITS.md`](backgrounds/CREDITS.md); the resized preview image is
derived from the first wallpaper.

## License

The theme configuration files in this repository are MIT licensed; see
[`LICENSE`](LICENSE). The bundled photographs are not covered by that license
and retain the Creative Commons licenses noted in their credits.

## Disclaimer

This theme, its documentation, and the release materials were AI-generated
using **OpenCode CLI** with the **Big Pickle** model. The bundled wallpapers are
third-party Creative Commons photographs, credited in
[`backgrounds/CREDITS.md`](backgrounds/CREDITS.md); they were not AI-generated.
The theme was assembled and applied on an Omarchy system, but is provided
without warranty — refer to [`LICENSE`](LICENSE) for terms.
