# Theme

## Light Mode

```fish
toggle-theme light
```

## Dark Mode

```fish
toggle-theme dark
```

## Toggle

```fish
toggle-theme switch
```

## Linux Notes

Will need to manually change Alacritty theme configuration by commenting out the previous theme, and enabling the new theme:

#### Changing from Light to Dark theme

```bash
nvim ~/.config/alacritty/theme.toml
```

Before:

```toml
[general]
# https://github.com/alacritty/alacritty/issues/5999
import = [
  "themes/themes/catppuccin_latte.toml",
  # "themes/themes/gruvbox_dark.toml"
]
```

After:

```toml
[general]
# https://github.com/alacritty/alacritty/issues/5999
import = [
  # "themes/themes/catppuccin_latte.toml",
  "themes/themes/gruvbox_dark.toml",
]
```
