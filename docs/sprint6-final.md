# Sprint final: filtros y PDFs

## Filtros de jugadores

`SelectJugador` permite combinar filtros opcionales por nacionalidad, ID de
equipo e ID de liga. Al aplicar un filtro, el Data Dictionary restringe el
listado; el botón **Limpiar** restablece los tres criterios.

## Documentos PDF

La vista **Documentos PDF**, disponible desde el menú, incluye:

- un botón para subir uno o varios PDF a `Data/Uploads/blanco`;
- dos grupos de destino, **Blanco** y **Negro**, para arrastrar archivos;
- validación de extensión `.pdf` y, cuando el navegador la comunica, MIME
  `application/pdf`.

Los directorios se crean también en tiempo de ejecución si faltan. Los ficheros
subidos no se versionan; los `.gitkeep` solo conservan la estructura requerida
por la práctica.

## Verificación pendiente

La compilación de fuente alcanza el enlazado sin errores de código. El enlace
no puede sustituir `Programs/WebApp.exe` mientras el servidor local lo mantiene
abierto. Tras reiniciar o detener únicamente la aplicación web, recompilar y
probar: filtros individuales/combinados, rechazo de un archivo no PDF, subida a
Blanco y arrastre a ambas zonas.
