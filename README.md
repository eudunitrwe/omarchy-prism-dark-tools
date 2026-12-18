# Prism Dark tools

The tools that recolor the [Prism Dark](https://github.com/eudunitrwe/omarchy-prism-dark-theme)
Omarchy theme to match the wallpaper. The theme itself ships only its colors,
palettes and wallpapers; this repo holds the code that builds the palettes and
switches them when the wallpaper changes.

## Install

```bash
omarchy theme install https://github.com/eudunitrwe/omarchy-prism-dark-theme
git clone https://github.com/eudunitrwe/omarchy-prism-dark-tools ~/.local/share/prism-dark-tools
~/.local/share/prism-dark-tools/bin/setup
```

`setup` copies the wallpapers from the themes in `/usr/share/omarchy/themes`
into the theme's `backgrounds/` (the theme repo doesn't include them because
other artists made them), builds any missing palettes, and installs and starts
`prism-dark.service`, pointed at this checkout. It needs `inotify-tools`, and
ImageMagick and ffmpeg to build palettes. Clone it somewhere it will stay: the
service runs `bin/watch` from here. Run `setup` again after moving it.

When you change the wallpaper with the keyboard shortcut or the picker, the
service applies the new wallpaper's palette. Terminals, window borders, the bar
and the other apps change color with it. The intros play the same way as in the
original themes, and the looping animations show up as separate wallpapers
whose names end in `-live`.

## Your own wallpapers

Put them in `~/.config/omarchy/backgrounds/prism-dark/`. A wallpaper without a
palette gets one the first time you switch to it. To build them all ahead of
time, run `bin/build-palettes`.

## Files

- `bin/palette <image-or-video> [out.toml]` builds one palette.
- `bin/build-palettes [--force]` builds the palettes for every wallpaper.
- `bin/watch` and `bin/apply` are run by the service.
- `systemd/prism-dark.service` is the service; `setup` fills in its path.
