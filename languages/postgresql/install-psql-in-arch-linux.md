# Instalar y configurar PostgreSql en Arch Linux
1. Instalar posgresql con `sudo pacman -S postgresql`
2. Establece donde y como posgresql guardará los datos (base de datos, usuarios, etc...) con:
  ```bash
  sudo -iu postgres initdb -D /var/lib/postgres/data --locale=C.UTF-8 --encoding=UTF8 --auth-local=peer --auth-host=scram-sha-256
  ```
3. Inicializar el servicio
  - `sudo systemctl start postgresql` incializa psql durante este arranque (recomendado para ordenadores personales), tendras que ejecutar el comando manualmente cada vez que arranque el sistema.
  - `sudo systemctl enable postgresq` incializa psql en `CADA ARRANQUE` automaticamente (solo para servidores), osea te ahorras hacer `sudo systemctl start postgresql` pero consumes inecesariamente recursos.

  1. Puedes verificar el estado del servicio con `sudo systemctl status postgresql`

> **Nota**: si eliges iniciar manualmente con `sudo systemctl start postgresql` puedes detener el servicio con `sudo systemctl stop postgresql`.
4. Crear un usuario
  1. Inicializa el servicio
  2. Accede a la consola `psql` con `sudo -iu postgres psql`
  3. Crea un nuevo rol (usuario) con `CREATE ROLE mi_usuario WITH LOGIN PASSWORD 'tu_contraseña_segura' CREATEDB;`
