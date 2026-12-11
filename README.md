# FutbolWebApp

## Sprint final en preparación

La rama `feature/sprint6-final` incorpora filtros en Jugadores y la vista
**Documentos PDF**. El alcance y las comprobaciones pendientes están en
[`docs/sprint6-final.md`](docs/sprint6-final.md).

Practica de DAM: aplicacion web movil de futbol con DataFlex 2025 (25.0) y MySQL 8.

## Entrega del Sprint 5

Versión **v5.0.0**. La ficha de cada jugador muestra sus posiciones. Para modificarlas,
abre **Editar → Editar posiciones** y usa los botones o arrastra entre el catálogo
y la lista del jugador. Los cambios se guardan al momento y se comprueba que no
haya asignaciones duplicadas. El catálogo se carga aunque el jugador no tenga posiciones.

Para ejecutar esta versión, usa la base de datos preparada para el Sprint 4
y compila el proyecto.

## Entrega del 23/11/2026: Sprint 4

Versión **v4.0.0**. Incluye reglas de Data Dictionary, nacionalidades mediante CodeMast y CodeType,
botón Despedir y actualización del contador al cambiar un equipo de liga.
Antes de ejecutar esta versión, aplicar `sql/04_sprint4_diccionarios.sql`
y compilar el proyecto. Alcance y comprobaciones en
[`docs/sprint4-diccionarios.md`](docs/sprint4-diccionarios.md).

## Entrega del 17/11/2026: mejoras visuales y Data Dictionary

Versión **v3.0.0**. Incluye el nuevo diseño del inicio, los listados y las
fichas, y un botón en la cabecera para alternar entre tema claro y oscuro.
La preferencia de tema se conserva al recargar la página.
El diseño y los ejemplos de Data Dictionary se describen en
[`docs/diseno-visual.md`](docs/diseno-visual.md).

## Entrega anterior: Sprint 2

Version **v2.0.0**, preparada para la entrega del **11/11/2026**.
Incluye navegacion entre entidades, equipos filtrados por liga, lista de equipos
en la ficha de liga, consulta de posiciones desde un jugador y titulos contextuales.
Compilacion: 0 errores y 0 advertencias. Validacion funcional y alcance documentados
en [`docs/sprint2-navegacion.md`](docs/sprint2-navegacion.md).

Enlace de entrega: https://github.com/AlbertoPonsPou/FutbolWebApp

## Version anterior: Sprint 1

Version final: **v1.0.0**, validada el **30/10/2026**.
Esta entrega se conserva en la etiqueta `v1.0.0`.

Enlace de entrega: https://github.com/AlbertoPonsPou/FutbolWebApp

Incluye cinco vistas Select, cinco vistas Zoom y cinco tarjetas de navegacion en
el dashboard. Las pruebas de navegacion, altas, modificaciones, borrados,
seleccion de relaciones y ventana estrecha se han confirmado manualmente.
Los resultados se detallan en [`docs/pruebas-vistas.md`](docs/pruebas-vistas.md).

## Estado del proyecto

El Sprint 4 incluyó la gestión de contadores de equipos por
liga, con 42 comprobaciones de datos sin fallos y compilación DataFlex 25.0 x64
sin errores ni advertencias. La preparación de la base y el alcance de la
validación se detallan en [`docs/sprint4-diccionarios.md`](docs/sprint4-diccionarios.md).

La navegación del Sprint 2 se implementó y validó en `feature/sprint2-navegacion`. Incluye la
navegacion Liga -> Equipos, la lista de equipos dentro de la liga, la consulta de
posiciones desde un jugador y titulos/breadcrumbs segun el registro. La primera
compilacion termina con 0 errores y 0 advertencias. Alberto ha validado en navegador
los filtros por liga, la apertura de un equipo, el listado general sin filtro y la
consulta de posiciones con retorno al jugador, incluso con cambios sin guardar.
Tambien estan comprobadas la ficha nueva de liga, las vistas en ventana estrecha,
el guardado antes de navegar a Equipos y la actualizacion de la lista de la liga
tras crear un equipo. La base conserva los registros originales, sin datos de
prueba pendientes de limpiar. Resultados y alcance de la validacion en
[`docs/sprint2-navegacion.md`](docs/sprint2-navegacion.md). La entrega se identifica
con la etiqueta `v2.0.0`, siguiendo la integracion feature -> develop -> main.

Workspace y proyecto movil creados. La plantilla inicial se ha ejecutado en el navegador.
La base MySQL `futbol` esta creada y la conexion administrada `FutbolDB` se ha
probado y guardado en DataFlex. Las tablas utilizan `utf8mb4_general_ci`,
la intercalacion recomendada para las busquedas de DataFlex.
Las cinco tablas internas convertibles de DataFlex ya se han migrado a MySQL y
el login se ha comprobado con F5. `DFLastId` permanece como tabla especial local.
Las seis tablas del futbol ya estan incorporadas al Filelist, con sus archivos
`.int`, definiciones `.fd`, relaciones y clases DataDictionary generadas.
Estan implementadas las diez vistas Select/Zoom de liga, equipo, entrenador,
jugador y posicion. El menu y las cinco tarjetas del dashboard abren sus listados.
Las fichas de equipo permiten seleccionar liga; las de entrenador y jugador permiten
seleccionar equipo. Los identificadores de las fichas nuevas son automaticos y no editables.
Las relaciones opcionales con equipo conservan SQL NULL cuando no se elige un equipo.
Los resultados y el recorrido de pruebas estan en [`docs/pruebas-vistas.md`](docs/pruebas-vistas.md).

## Requisitos

- Windows con DataFlex Studio 25.0 y el entorno WebApp/IIS configurado.
- MySQL 8 y MySQL Connector/ODBC Unicode de 64 bits.
- Git.

## Abrir una copia del repositorio

1. Clonar el repositorio en una carpeta local.
2. Ejecutar `scripts/Initialize-Local.ps1` desde PowerShell. Si DataFlex esta en otra
   ruta, indicar `-DataFlexRoot 'C:\ruta\DataFlex 25.0'`.
3. En una base nueva, importar `sql/futbol.sql` y despues
   `sql/03_tablas_internas.sql` desde MySQL Workbench.
4. Abrir `FutbolWebApp.sws` y configurar `FutbolDB` en SQL Connection Manager,
   siguiendo `docs/conexion-mysql.md`.
5. Registrar la aplicacion web y el directorio virtual `FutbolWebApp` en el equipo.
6. Compilar y ejecutar `WebApp.src` con F5.

El script de inicializacion copia el motor y los temas incluidos con DataFlex,
restaura las tablas que aun sean embebidas y genera claves locales. Las tablas con
archivo `.int` ya utilizan MySQL. El script local solo crea archivos que faltan;
no sustituye las tablas ni las claves de un entorno ya configurado.
La plantilla inicial utiliza el usuario de desarrollo `admin` y la clave `admin`.

## Base de datos

El archivo `sql/futbol.sql` contiene el esquema y los datos de partida del profesor,
con el nombre de base unificado a `futbol`. Incluye `liga`, `equipo`, `entrenador`,
`jugador`, `posicion` y `jugadorposicion`.

Al importar el script se eliminan y recrean esas tablas en `futbol`; utilizarlo
como carga inicial, no sobre una base con cambios que se quieran conservar.
Las conexiones y credenciales de MySQL se configuran en cada equipo y no se publican.

Para configurar la conexion administrada `FutbolDB`, consultar
[`docs/conexion-mysql.md`](docs/conexion-mysql.md). Se incluye
`Data/DFConnId.ini.example` como referencia, con un usuario de ejemplo.

Si la base ya estaba importada con la intercalacion original, el script
`sql/02_compatibilidad_dataflex.sql` adapta las seis tablas conservando los
registros. En el equipo de desarrollo este ajuste ya se ha comprobado.

`sql/03_tablas_internas.sql` permite reconstruir las cinco tablas internas con
sus indices y un usuario inicial de desarrollo `admin` / `admin`. Utiliza un hash
de prueba nuevo; no exporta usuarios, sesiones ni valores del equipo de desarrollo.
El script conserva las tablas y los usuarios que ya existan. La migracion y sus
comprobaciones se describen en `docs/migracion-tablas.md`.

## Flujo Git de la practica

- `main`: base inicial y versiones terminadas del sprint.
- `develop`: integracion de funcionalidades comprobadas.
- `feature/...`: una rama por cada vista, con Select y Zoom por separado.
- Otra rama para las tarjetas del dashboard y, si procede, para las mejoras visuales.

Ejemplos: `feature/select-jugador`, `feature/zoom-jugador`, `feature/dashboard`.
Cada feature se prueba y se integra en `develop` con un merge que conserve la rama
en el historial. Al terminar el sprint se integra `develop` en `main` y se etiqueta
la version entregada. La entrega consiste en el enlace al repositorio.

No se versionan ejecutables, logs, datos de sesiones, claves ni credenciales locales.
Se conservan los fuentes, las definiciones de tablas, el Filelist y la configuracion
del workspace necesaria para reconstruir el proyecto.
