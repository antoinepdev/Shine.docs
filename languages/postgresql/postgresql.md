# Postgresql

## Datatypes

- Numeric(total de digitos, digitos despues de la coma)
  ejemplo: Numeric(6, 2) => el numero en total tiene 6 digitos y los dos ultimos van despues de la coma, osea 1943,25


## Construir una bd a partir del init.sql

```bash
createdb sistema_gestion_dev
psql -d sistema_gestion_dev -f init.sql
```

## Backups

El siguiente comando crea un archivo de texto (archivo_backup.sql) que contiene todo lo necesario para reconstruir tu base de datos.

```bash
pg_dump nombre_de_la_db > archivo_backup.sql
```

Restaurar un backup:

```bash
psql -U tu_usuario NOMBRE_DE_LA_BASE_DATOS < archivo_backup.sql
```