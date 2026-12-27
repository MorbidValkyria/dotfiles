# Hyprland Kath on Fedora Sway

SDDM plays the animated Kath preset. Swaylock uses the matching PNG from
the same [Astronaut installation](https://github.com/Keyitdev/sddm-astronaut-theme#manual-installation).
Install the theme, its fonts and Qt dependencies first. Skip the upstream
step that overwrites /etc/sddm.conf.

From the dotfiles root, select the preset and preview it for 20 seconds.

```sh
theme=/usr/share/sddm/themes/sddm-astronaut-theme
test -r "$theme/Themes/hyprland_kath.conf" &&
  sudo sed -i 's|^ConfigFile=.*|ConfigFile=Themes/hyprland_kath.conf|' "$theme/metadata.desktop" &&
  timeout 20s sddm-greeter-qt6 --test-mode --theme "$theme"
```

Test mode cannot log in. If playback looks good, install both configs.
Back up any existing copies first.

```sh
sudo install -Dm644 sddm/99-astronaut.conf /etc/sddm.conf.d/99-astronaut.conf
install -Dm644 swaylock/config "${XDG_CONFIG_HOME:-$HOME/.config}/swaylock/config"
```

The existing Fedora swayidle rules pick up the Swaylock config automatically.
