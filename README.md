# Dotfiles

Personal configuration files for Omarchy (Arch Linux + Hyprland).

## Structure

Each directory represents a "stow package" that gets symlinked to the home directory:

- `hypr/` - Hyprland window manager configuration
- `bash/` - Bash shell configuration
- `git/` - Git configuration
- `alacritty/` - Alacritty terminal emulator
- `lazygit/` - LazyGit TUI configuration
- `starship/` - Starship prompt configuration
- `mise/` - Mise development tool configuration

## Setup

Install on a new system:

```bash
cd ~
git clone <your-repo-url> .dotfiles
cd .dotfiles
stow hypr bash git alacritty lazygit starship mise
```

## Managing Dotfiles

### Add a new config file

```bash
cd ~/.dotfiles/<package>
# Add your file in the appropriate path (e.g., .config/app/config.toml)
stow -R <package>  # Restow to update symlinks
```

### Edit configurations

Simply edit the files in `~/.dotfiles/` or through the symlinks - they're the same files.

### Update symlinks after changes

```bash
cd ~/.dotfiles
stow -R <package>  # Restow a specific package
```

### Remove a package

```bash
cd ~/.dotfiles
stow -D <package>  # Remove symlinks
```

## Notes

- Omarchy defaults are sourced from `~/.local/share/omarchy/default/`
- Custom overrides are in these dotfiles
- Never edit Omarchy defaults directly - override them here instead
