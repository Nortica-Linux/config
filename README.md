# Nortica config

User configuration shared by the live image and installed desktop.
The [main repository](https://github.com/Nortica-Linux/nortica) pins this
repository as its `config` submodule and installs it at `~/.local/nortica-config`.
Keep that checkout: dotfiles link into it.

| Path | Purpose |
| --- | --- |
| `dotfiles/` | Hyprland, Zsh, Alacritty, GTK and Neovim configuration |
| `dotfiles/hypr/profiles/` | GPU and VM overrides |
| `noctalia/` | Default Noctalia settings; existing user settings are preserved |
| `wallpapers/` | Wallpapers bundled into the image |
| `scripts/` | User-only setup for dotfiles, Noctalia, fonts and shortcuts |

Use `nortica --update` for system fixes. The following manual desktop refresh changes active settings through linked files. Review your changes and back up your checkout before running it as your normal user.

```sh
cd ~/.local/nortica-config
git pull --ff-only
./deploy.sh
```

Replaced files are backed up under `~/.local/state/nortica-config/backups/`.
Set `NORTICA_SKIP_OPTIONAL_ASSETS=true` to skip font and Zsh-plugin downloads.
System packages and services are managed by the main repository, not here.

The wallpaper is the supplied Nortica wallpaper; the Help and Ticket launchers use original
icons in `scripts/help-shortcuts/pngs/` with editable SVG sources alongside. See
[wallpaper details](wallpapers/README.md).

The selected graphics profile is linked at `~/.config/nortica/graphics.lua`.
Edit `~/.config/hypr/hyprland.lua` for desktop settings.
