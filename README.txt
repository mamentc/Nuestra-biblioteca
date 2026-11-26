NUESTRA BIBLIOTECA
==================

ARCHIVOS INCLUIDOS
- index.html: aplicación principal.
- manifest.webmanifest: configuración para instalarla como aplicación web.
- sw.js: caché básica de la aplicación para facilitar su apertura posterior.
- icons/: iconos de la aplicación.
- plantilla_catalogo.csv: plantilla para importar libros en bloque.

PUBLICACIÓN EN GITHUB PAGES
1. Crea un repositorio nuevo llamado Nuestra-biblioteca.
2. Sube TODOS los archivos y carpetas de este paquete a la raíz del repositorio.
3. En Configuración > Pages, selecciona Deploy from a branch, rama main y carpeta /(root).
4. Guarda y espera a que GitHub Pages publique la web.

IMPORTANTE
- Los datos del catálogo se guardan en el almacenamiento local del navegador y dispositivo. No se sincronizan automáticamente entre dispositivos.
- Exporta periódicamente una copia de seguridad desde el botón de la aplicación.
- La consulta de ISBN necesita conexión a internet y depende de la disponibilidad de Google Books u Open Library.
- El escáner necesita HTTPS y permiso de cámara del navegador. La compatibilidad depende del dispositivo y navegador.
- La importación XLSX carga una biblioteca JavaScript desde CDN, por lo que requiere conexión a internet.
- No se incluyen resúmenes generados por IA ni servicios de pago.
