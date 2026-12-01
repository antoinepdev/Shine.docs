# Manage your dotfiles with Gnu Stow
Gnu Stow permite almacenar nuestros dotfiles en una sola carpeta. Además, crea enlaces simbólicos desde esa carpeta hacia las rutas donde cada programa espera encontrar su archivo de configuración.

## Get started
1. Crear en `$HOME` la carpeta que almacenará los dotfiles: `mkdir ~/Shine.dots`
2. Estructura de carpetas:
```
    ~/Shine.dots/                   # <-- Carpeta que almacena los dotfiles
    ├── nvim/                       # <-- Un "paquete" (package) de Stow
    │   └── .config/                # <-- La ruta desde $HOME
    │       └── nvim/               # <-- Dentro va toda tu config de Neovim
    │           ├── init.lua
    │           ├── lua/
    │           └── ...
    └── zsh/                        # <-- Otro paquete
        └── .zshrc                  # <-- El archivo real
    ```

Los paquetes de Stow pueden tener cualquier nombre pero es recomendable usar el nombre del programa al cual pertenecen los archivos de configuración.

3. Crear enlaces simbólicos
Al ejecutar `stow <paquete-de-stow>` se creará un enlace simbólico en la ruta especificada previamente en la estructura de carpetas. Dicho enlace apunta a los archivos almacenados dentro del paquete de stow. Por ejemplo, según la estructura de carpetas definida anteriormente si ejecutamos `stow zsh` se creará un enlace simbólico en `~/.zshrc`.

4. Compartir dotfiles con git
```bash
cd ~/Shine.dots/
git init
git add .
git commit -m "init: init dotfiles"
# Añadir tu repositorio remoto en GitHub, por ejemplo
git remote add origin git@github.com:tu-usuario/dotfiles.git
git push -u origin main
```
