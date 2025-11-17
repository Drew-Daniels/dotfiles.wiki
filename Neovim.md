# Neovim

## `NixOS`-specific notes

In order to compile some Tree Sitter parsers, you will need to be in a shell with `nodejs` accessible:

```bash
# 
nix-shell -p nodejs_22

# Open neovim, and nvim-treesitter will handle installing all required parsers
nvim
```
