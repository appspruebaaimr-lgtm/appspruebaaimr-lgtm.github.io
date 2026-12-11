# QuackTech Portfolio

Sitio estático bilingüe (español/inglés) para el portafolio de QuackTech.

## Archivos
- `index.html`: estructura y contenido.
- `styles.css`: identidad visual y diseño responsive.
- `script.js`: selector de idioma y menú móvil.

## Antes de publicar
1. En `index.html`, reemplaza `CONTACTO@QUACKTECH.COM` por el correo real de contacto.
2. Revisa los textos, tecnologías y estados de cada proyecto.
3. Sustituye las ilustraciones CSS de las tarjetas por capturas reales cuando estén disponibles.
4. Añade enlaces reales a Google Play, demos o repositorios solo cuando quieras hacerlos públicos.

## Publicar gratis con GitHub Pages
1. Crea un repositorio público llamado `quacktech.github.io` (si ese nombre está disponible para tu cuenta u organización).
2. Sube `index.html`, `styles.css` y `script.js` a la raíz del repositorio.
3. En GitHub, abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
5. Guarda. GitHub Pages publicará el sitio en `https://quacktech.github.io/` si el nombre del repositorio corresponde al usuario u organización.

También puedes usar cualquier otro repositorio y activar Pages; la URL tendrá el formato `https://USUARIO.github.io/REPOSITORIO/`.

## Notas
- No requiere servidor, base de datos ni build.
- Google Fonts requiere conexión a internet; el sitio conserva tipografía de respaldo si no carga.
- El formulario de contacto aún no está conectado: el botón abre el cliente de correo mediante `mailto:`.


## Imágenes de BlueYog y logotipo
El sitio espera estos archivos en `assets/images/` (respetar mayúsculas y minúsculas):
- `Blueyog1.jpg` — menú principal.
- `BlueYog2.jpg` — pestaña cashback.
- `BlueYog3.jpg` — pestaña beneficios.
- `BlueYog4.jpg` — pantalla de sucursales.
- `Logo QuackTech.png` — logotipo de cabecera y pie.

La galería de BlueYog ya está conectada a esas rutas. Sube o conserva las imágenes en esa ubicación exacta.


## Páginas de proyectos
- `blueyog.html`: caso de estudio de BlueYog con cuatro capturas desde `assets/images/`.
- `kosto.html`: presentación individual de Kosto.
- `pasaporte-mex-tizo.html`: presentación individual de Pasaporte Méx-tizo.
- `project.js`: navegación móvil y selector de idioma de las páginas de proyecto.

Al actualizar GitHub, sube los archivos HTML nuevos y `project.js`, además de reemplazar `index.html` y `styles.css`. Conserva `assets/images/` tal como está.
