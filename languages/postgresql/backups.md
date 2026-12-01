# Crear un backup de la base de datos

## Crear un backup de una base de datos local
El siguiente comando crea un archivo de texto (archivo_backup.sql) que contiene todo lo necesario para reconstruir tu base de datos.

```bash
pg_dump nombre_de_la_db > archivo_backup.sql
```
## Restaurar un backup
```bash
psql -U tu_usuario NOMBRE_DE_LA_BASE_DATOS < archivo_backup.sql
```