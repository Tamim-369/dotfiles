# Themes / System Customization

Small configs are included where noted. Full theme packages are **not** vendored; install them separately.

## LightDM (lightdm-gtk-greeter)
- Greeter: `lightdm-gtk-greeter`
- GTK theme: `Nordic-darker`
- Icon theme: `Papirus-Dark`
- Font: `JetBrainsMono Nerd Font 12`
- Wallpaper: `Walpapers/Wallpapers/walpaper4.jpg` (installed as `/usr/share/backgrounds/walpaper4.jpg`)
- Config: `system/lightdm/lightdm-gtk-greeter.conf`

Apply:
```bash
sudo cp Walpapers/Wallpapers/walpaper4.jpg /usr/share/backgrounds/walpaper4.jpg
sudo cp system/lightdm/lightdm-gtk-greeter.conf /etc/lightdm/lightdm-gtk-greeter.conf
```

## GRUB
- Theme: **CyberRe 1.0.0** (not vendored; source used: `~/Downloads/Grub2-theme CyberRe 1.0.0.tar.gz`)
- Install: run the theme's `install.sh` as root from its extracted directory
- Revert: remove `/boot/grub/themes/CyberRe`, remove `GRUB_THEME` from `/etc/default/grub`, run `sudo update-grub`

## Desktop
- i3: `i3/`
- EWW bar: `eww/` (build eww 0.6.0 with `cargo build --release --no-default-features --features x11`)
- Picom: `picom/`
- Rofi: `rofi/`
- Starship: `starship.toml`
- Wallpaper (desktop): `~/Wallpapers/walpaper4.jpg` via `feh --bg-fill`
