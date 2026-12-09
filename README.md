# ghostty

My personal [Ghostty](https://ghostty.org) configuration.

## Contents

- `config` — main configuration (theme, font, keybinds, etc.).
- `themes/dankcolors` — custom color theme.

## Usage

Copy the config to your Ghostty folder:

```sh
git clone https://github.com/fonta81/.BackGhostty.git ~/.config/ghostty
```

Or, if the folder already exists, copy just what you need:

```sh
cp config ~/.config/ghostty/
cp -r themes ~/.config/ghostty/
```

Ghostty picks up the `dankcolors` theme automatically from `~/.config/ghostty/themes/`.
