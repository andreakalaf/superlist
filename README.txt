SUPERLIST — publicación para GitHub Pages

Contenido de esta carpeta:
- index.html: aplicación
- manifest.webmanifest: configuración instalable
- sw.js: caché para uso sin conexión
- apple-touch-icon.png: icono para pantalla de inicio de iPhone
- icon-192.png e icon-512.png: iconos PWA
- icon.svg: icono vectorial de respaldo

PUBLICAR
1. Crea un repositorio nuevo en GitHub llamado superlist (puede ser público).
2. En el repositorio, selecciona Add file > Upload files.
3. Sube TODOS los archivos de esta carpeta directamente a la raíz del repositorio (no subas la carpeta superlist como una subcarpeta).
4. Pulsa Commit changes.
5. En Settings > Pages, en Build and deployment, elige Deploy from a branch.
6. Selecciona la rama main y la carpeta /(root), y guarda.
7. Espera a que GitHub Pages publique la web. La dirección tendrá el formato https://TU-USUARIO.github.io/superlist/.
8. Abre esa dirección en Safari desde el iPhone.
9. Pulsa Compartir > Añadir a pantalla de inicio > Añadir.
10. Abre SuperList desde el nuevo icono.

DATOS Y PRIVACIDAD
La aplicación guarda las listas en el almacenamiento local del navegador/PWA del iPhone. GitHub Pages solo aloja los archivos de la aplicación; no recibe ni sincroniza los productos, categorías ni checks. No hay cuenta ni backend.

RESPALDO
En Administrar > Exportar respaldo, guarda periódicamente el archivo JSON. Si borras los datos de Safari/PWA o cambias de iPhone, usa Importar respaldo para restaurarlos.

NOTA
No borres los datos del sitio o de Safari sin antes exportar un respaldo. La aplicación puede abrirse sin conexión después de su primera carga completa.
