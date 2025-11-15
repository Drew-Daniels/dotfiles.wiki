# Theme

Create `~/.config/alacritty/theme.toml` with the following content:

```toml
[general]
# https://github.com/alacritty/alacritty/issues/5999
import = [
  # "themes/themes/catppuccin_latte.toml"
  "themes/themes/gruvbox_dark.toml",
]
```

> NOTE: This is done so that I can easily modify my Alacritty theme frequently without this causing git to see this file has been updated.
