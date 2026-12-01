# Conventional Commits

Es una convención la cual establece un conjunto de reglas que deben seguir los usuarios al commitear y brinda una estructura concisa a dichos commits con el objetivo de facilitar la comprensión del historial de cambios de un proyecto y el uso de herramientas automatizadas como linters.

## Estructura de los commits

```md
<tipo>(ámbito opcional): <descripción>
<LINEA_EN_BLANCO>
[cuerpo opcional]
<LINEA_EN_BLANCO>
[nota(s) al pie opcional(es)]
```
### Tipo

Si un commit genera un problema de compatibilidad se debe poner un `!`  después del tipo correspondiente, ejemplo ( `feat!: ` ) y/o un **BREAKING CHANGE** en el [[#Pie (Footer)]]

1. **feat**: cuando se añade una nueva funcionalidad (feature).
2. **fix**: cuando se arregla un error.
3. **chore**: tareas que no agregan nuevas caracteristicas ni corrigen un error
	* añadir contenido al fichero `.gitignore`
	* actualizar una dependencia
	* configurar herramientas de desarrollo ( `linters` o `formateadores`)
	* mantenimiento en general: cualquier otra tarea administrativa que no encaje en ninguna de las otras categorías (types)
4. **test**: si añadimos o arreglamos tests
5. **docs**: cuando solo se modifica documentación
6. **build**: cuando el cambio afecta al compilado del proyecto o al proceso de construcción.
7. **ci**: el cambio afecta a ficheros de configuración y scripts relacionados con la integración continua.
	- configurar herramientas como Github Actions
8. **style**: cambios que solo afectan la apariencia o estilo del código y **NO** afectan la funcionalidad
	- formatear código
	- estilos css que modifican la presentación visual sin afectar la lógica (cambiar color, fuente o tamaños)
	- añadir comentarios
9. **refactor**: cambio de código existente que no corrige errores ni añade funcionalidad, pero mejora la legibilidad.
	- cambiar nombres de variables o funciones
	- eliminar código inutilizado o redundante
	- dividir funciones largas en varias funciones
	- mover funciones a archivos separados
10. **perf**: usado para mejoras de rendimiento
	- optimizar algoritmos
	- mejorar tiempo de carga de imágenes
	- optimizar consultas a la base de datos
	- reducir el uso de memoria
	- mejorar renderizado de componentes
	- cualquier mejora de rendimiento
11. **revert**: si el commit revierte un commit anterior. Debería indicarse el hash del commit que se revierte

### Ámbito (Scope)
Es opcional. Se utiliza para indicar la parte del código o el componente del sistema que se ve afectado al realizar el commit, proporcionado así contexto adicional sobre donde se aplica el cambio.

**Ejemplos de ámbitos**
```md
auth        # Cambios relacionados con la autenticación y autorización de usuarios.
ui          # Modificaciones en la interfaz de usuario y diseño visual.
api         # Cambios en la api del proyecto.
database    # Actualizaciones o cambios en la estructura de la base de datos.
config      # Modificaciones en la configuración del proyecto o sus entornos.
network     # Cambios relacionados con la conectividad y comunicación en red.
build       # Actualizaciones en el proceso de construcción y empaquetado del proyecto.
test        # Adiciones o modificaciones en pruebas automatizadas y su configuración.
docs        # Cambios en la documentación del proyecto, como guías y manuales.
styles      # Modificaciones en estilos CSS o preprocesadores de estilos.
components  # Cambios en componentes reutilizables dentro del proyecto.
```
### Descripción
Es una breve y precisa descripción sobre el commit que debe cumplir con lo siguiente:
- usar imperativos en tiempo presente (add, fix, improve)
- la primera letra siempre irá en minúscula
- no escribir un punto al final

### Cuerpo (body)
- Es opcional
- Debería aportar más información que la descripción y usar su mismo tono imperativo
- Se permite añadir imágenes en caso de ser necesario


### Pie (Footer)
-  Es opcional
- Se utiliza para indicar cambios que rompan la compatibilidad de la versión actual (Breaking Changes) y/o referenciar tickets o issues

#### Ejemplo
Reviewed-by: Z
Refs: #133
BREAKING CHANGE: `extends` key in config file is now used

## Versionar proyecto con Conventional Commits y Semantic Versioning
Utilizando [[semantic versioning]] dependiendo del [[#Tipo]] se actualizará la versión del proyecto:
- fix: está relacionado con la versión `PATCH` del proyecto
- feat: está relacionado con la versión `MINOR` del proyecto
- BREAKING CHANGE: está relacionado con la versión `MAJOR` del proyecto
- tipos restantes: no actualizan el versionado del proyecto
## Ejemplos

#### Mensaje de commit con descripción y BREAKING CHANGE en el footer

feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files

#### Mensaje de commit con `!` para alertar sobre BREAKING CHANGES

refactor!: drop support for Node 6
```

#### Mensaje de commit con ambos `!` y BREAKING CHANGE en el footer

```
refactor!: drop support for Node 6

BREAKING CHANGE: refactor to use JavaScript features not available in Node 6.
```

#### Mensaje de commit sin cuerpo

```
docs: correct spelling of CHANGELOG
```

#### Mensaje de commit con ámbito

```
feat(lang): added polish language
```

#### Mensaje de commit con cuerpo multi-párrafo y múltiples notas en el footer

```
fix: correct minor typos in code

see the issue for details

on typos fixed.

Reviewed-by: Z
Refs #133
```