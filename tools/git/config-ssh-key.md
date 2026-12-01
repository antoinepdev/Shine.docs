# Configurar git para clonar un proyecto con `ssh`

1. Genera una nueva clave ssh:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
2. Ejecuta
```bash
systemctl --user enable ssh-agent.socket # activa el agente ssh cuando sea necesario
systemctl --user start ssh-agent.socket # activa el agente ssh durante esta sesion
```
3. Añade tu clave privada al agente ssh en '~/.ssh/config/' con:
```bash
Host github.com
  AddKeysToAgent yes
  IdentityFile ~/.ssh/<nombre-del-archivo>  # Asegurate de seleccionar el que no tiene la extension `.pub`.
  ```
4. Ve a las `settings` de tu perfil de github, especificamente al apartado de `SSH Keys`.
5. Añade una nueva clave de tipo `Autentication` y copia tu clave `.pub`
