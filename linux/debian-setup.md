# Debian Setup

Este setup está pensado para una instalación limpia de Debian 13 sin Desktop Environment

## Core

1. Instalar y configurar `sudo`
2. Actualizar lista de paquetes y paquetes instalados: `sudo apt update && sudo apt upgrade -y`
3. Instalar paquetes escenciales: `sudo apt install git wget curl build-essential unzip stow ripgrep`
4. Agregar `trixie-backports`: es un repositorio que contiene los paquetes de `Debian 14 (testing)`. Incluye paquetes más actualizados o que son inexistentes en Debian 13. Para agregarlo:

    ```bash
    echo "deb http://deb.debian.org/debian trixie-backports main contrib non-free-firmware" | sudo tee /etc/apt/sources.list.d/trixie-backports.list
    sudo apt update
    ```

5. Clona mis dotfiles para que no tengas que tocar config `cd && git clone https://github.com/antoinepdev/Shine.dots`

## Instalar y configurar Hyprland + Noctalia

### Instalar Noctalia

```bash
wget https://pkg.noctalia.dev/deb/nickh-archive-keyring.deb && sudo dpkg -i nickh-archive-keyring.deb
sudo wget -O /etc/apt/sources.list.d/noctalia-trixie.sources https://pkg.noctalia.dev/deb/noctalia-trixie.sources
sudo apt update
sudo apt install noctalia
```

### Instalar y configurar Hyprland

```bash
sudo apt install -t trixie-backports hyprland
sudo apt install hyprland-guiutils kitty brightnessctl
cd ~/Shine.dots && stow hyprland # hyprland dotfiles (recommended)
hyprland
```

Una vez ejecutado este comando sientete libre de configurar Noctalia a tu gusto.

### Instalar Noctalia Greeter

Abre una nueva terminal (SUPER + q) y ejecuta el siguiente comando:

```bash
sudo apt update
sudo apt install noctalia-greeter
```

Ejecuta `command -v noctalia-greeter-session` en tu terminal y copia el path que devuelve, generalmente `/usr/bin/noctalia-greeter-session`

Ejecuta `sudo nano /etc/greetd/config.toml` y asegurate que el archivo quede así:

```toml
[terminal]
# The VT to run the greeter on. Can be "next", "current" or a number
# designating the VT.
vt = 7

[default_session]
command = "/usr/bin/noctalia-greeter-session" # command = al path que copiaste anteriormente.
user = "greeter"
```

> El paquete `noctalia-greeter` instala `greetd` y `dbus` como dependencias, así que no hace falta instalarlos aparte.

Ahora habilita greetd para que se inicie al bootear:

```bash
sudo systemctl enable --now greetd
```

Como esta es una instalación limpia, no hay otro display manager (gdm, sddm, etc.) que debas deshabilitar. Si en algún momento coexiste otro display manager con greetd, ambos competirán por la pantalla de login en el próximo arranque.

Reinicia para comprobar que greetd arranque limpio:

```bash
sudo reboot
```

En el siguiente boot debería aparecer la pantalla de login de Noctalia Greeter. Va a listar las sesiones instaladas desde `/usr/share/wayland-sessions`, así que Hyprland ya debería estar disponible. Si no aparece o falla el login, inspecciona greetd desde una TTY:

```bash
systemctl status greetd
journalctl -u greetd -b
```

## Mejorar la UI de la terminal (Nerd Fonts, Themes, Starship)

Primero instalaremos las nerd fonts:

```bash
sudo apt install fonts-jetbrains-mono
sudo apt install fonts-noto-color-emoji # soporte para emojis
```

> Estos paquetes son las fuentes base. Para ver los íconos y símbolos de las `nerd fonts` (ligatures, iconos de archivos, etc.) necesitás además un bundle nerd font real, por ejemplo `JetBrainsMono Nerd Font` desde nerd-fonts.com o un paquete como `fonts-jetbrains-mono-nerd`.

Ahora ejecuta para instalar Starship (opcional):

```bash
# Starship mejora el prompt de tu shell
sudo apt install starship
cd ~/Shine.dots && stow starship
```

Por último clonaremos los dotfiles de `kitty shell`:
```bash
cd ~/Shine.dots && stow kitty
```

## Programming (lsps, languages, formatters, linters)

- Node Js + Nvm (node version manager)
- Bun
- postgresql + creación de usuario
- pipx
- rust
- ts language server (bun add -g @vtsls/language-server)
- ts formatter (bun add -g @biomejs/biome)

## Tools

- opencode
- zen browser
    + extensions:
        1. bitwarden: gestor de contraseñas
        2. surfing keys: movimientos de nvim en el browser
- lazygit
- helix editor
- sqlit
- nautilus (file explorer)
- ffmpegthumbnailer (para tener video thumbnail en nautilus)
- celluloid (video player)
- freetube
- telegram
