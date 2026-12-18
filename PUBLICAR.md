# Cómo publicarlo en GitHub (paso a paso, sin saber usar Git)

## 1. Crear el repositorio
1. Entra en <https://github.com> e inicia sesión (o crea una cuenta gratuita).
2. Pulsa **+ → New repository**.
3. Nombre sugerido: `karaoke-reader-primaria`. Descripción: *Karaoke de lectura en inglés para Primaria (CEIP La Ardila)*.
4. Marca **Public** (necesario para GitHub Pages gratuito) y pulsa **Create repository**.

## 2. Subir los archivos
1. En el repositorio pulsa **Add file → Upload files**.
2. Arrastra **todo el contenido de esta carpeta**: `index.html`, `README.md`, `.nojekyll` y la carpeta `docs`.
   - Si tu navegador no deja subir `.nojekyll` (empieza por punto), no pasa nada: la aplicación funciona igual.
3. Pulsa **Commit changes**.

## 3. Activar la página web (GitHub Pages)
1. **Settings → Pages**.
2. En *Build and deployment* elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
3. En 1-2 minutos aparecerá la dirección: `https://TU-USUARIO.github.io/karaoke-reader-primaria/`. Ya se puede usar desde cualquier dispositivo con Internet.

## 4. Antes de publicar, comprueba
- [ ] No hay **datos reales del alumnado** en los archivos (el `index.html` incluido solo trae un alumno de ejemplo).
- [ ] Has decidido la **licencia** (en el repositorio: *Add file → Create new file → `LICENSE`*; GitHub ofrece plantillas).
- [ ] Has leído la nota de **ARASAAC** del README si vas a usar sus pictogramas.

## 5. Cómo actualizar una nueva versión
Sube el nuevo `index.html` con *Add file → Upload files* (mismo nombre) y confirma. Pages se actualiza solo.

## 6. Datos de cada equipo
Cada navegador guarda sus propios datos (clases, progreso, grabaciones). GitHub **solo aloja la aplicación**, no los datos. Para pasar los datos de un equipo a otro usa **Copias y ajustes → Descargar copia / Paquete ZIP**.
Aviso: en las páginas `usuario.github.io` todos tus repositorios comparten el mismo origen del navegador; si publicas otras aplicaciones con datos locales en la misma cuenta, usa nombres de almacenamiento distintos.
