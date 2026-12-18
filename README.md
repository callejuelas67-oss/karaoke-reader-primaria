# 🎤 Karaoke Reader — From Las Callejuelas to the World 🌍🎤

**El Gran Karaoke de Primaria en La Ardila: Songs, Stories, Games & Fun.**
*Donde nuestra voz isleña canta en inglés y el compás lo ponemos juntos.*

Aplicación educativa de **lectura en inglés tipo karaoke** para los tres ciclos de Educación Primaria, con actividades, juegos, zona de calma y herramientas para el profesorado. Es **un único archivo HTML** (`index.html`): funciona **sin instalación y sin Internet**, en Windows, Linux, tablets y móviles, y se puede llevar en un pendrive.

> Autor: **Ramón López Rodríguez** · CEIP La Ardila · San Fernando (Cádiz)

![Portada](docs/img/portada.png)

## ✨ Qué incluye

- **175 lecturas originales** (más de 58 por ciclo) en 11 géneros —cuento, poema, fábula, diálogo/teatro, noticia, informativo, receta, adivinanza, cómic, descripción, carta/postal— ordenadas por tipo textual (LOMLOE) y con **buscador** y filtros por género y temática, con el número de lecturas entre paréntesis.
- **Karaoke con la voz del equipo**: resaltado palabra a palabra, velocidad regulable, pausa, frase anterior/siguiente, repetir frase, sílabas en color, regla, máscara de enfoque, zoom, pausas y entonación, palabras clave.
- **Modos de lectura**: karaoke, palabra, frase, párrafo, eco, eco prosódica, pirámide, escalera, sílabas, guiada, compartida, teatral, huecos, detective, autónoma y refuerzo.
- **Pictogramas** en todas las lecturas (con/sin), con un banco de ~460 palabras, dibujo propio, imágenes subidas y búsqueda en ARASAAC.
- **Letra en MAYÚSCULAS, minúsculas o normal** en cualquier lectura (pensado para empezar la lectoescritura en 1.º ciclo).
- **Más de 100 juegos por ciclo** (17 tipos): flashcards, sílabas, ortografía, abecedario, gramática y verbos, expresión oral y escrita, relacionar, dictado, ahorcado, clasificar, reloj, bingo, crucigrama, carrera, juego de la oca, supervivencia, revienta globos…
- **Reto de lectura de 1 minuto** (palabras por minuto frente a la meta del ciclo), **grabación de voz** y **portafolio** del alumno.
- **Zona de calma**: respiración, sonidos, mandalas, atención plena.
- **Portada con puertas por ciclo**: cada alumno solo entra en su ciclo.
- **Zona del profesorado** (PIN): crear lecturas y juegos a mano o **con ayuda de una IA** (prompt maestro + importación), plantillas con vista previa, aprobación de los juegos que crea el alumnado, clases, tareas, adaptaciones por alumno, rúbricas, informes en PDF, diccionario de sílabas y pronunciación, pictogramas propios.
- **PDF reales** (lectura y fichas con sopa de letras, huecos, preguntas y soluciones) generados sin librerías.
- **Copias de seguridad**, importar/exportar partes, paquete ZIP para otros equipos, archivo de datos en el pendrive (Chrome/Edge) y copias automáticas.
- **Accesibilidad**: uso completo con teclado, atajos (`?`), roles ARIA, modales con foco controlado, colores de buen contraste y respeto a «reducir movimiento».

| Inicio del alumno | Lectura en karaoke |
|---|---|
| ![Inicio](docs/img/inicio-alumno.png) | ![Lectura](docs/img/lectura-karaoke.png) |
| **Juegos** | **Crear juegos (profesorado)** |
| ![Juegos](docs/img/juegos.png) | ![Crear juegos](docs/img/profesor-crear-juegos.png) |

## 🚀 Cómo usarlo

1. **En línea (GitHub Pages)**: abre la dirección publicada de este repositorio.
2. **En local o en un pendrive**: descarga `index.html` y ábrelo con el navegador (doble clic). No necesita instalación ni Internet.
3. **Con tus datos**: en la zona del profesorado → *Copias y ajustes → 📦 Paquete* genera un ZIP con la aplicación, tus datos y un LEEME.

**Navegadores**: Chrome, Edge y Firefox recientes; Safari y Chrome en tablets y móviles. La voz de la narradora usa las voces en inglés instaladas en el sistema (en Linux puede hacer falta instalar `speech-dispatcher` y `espeak-ng`). La pantalla de inicio incluye una **🔧 Prueba del equipo**.

**Profesorado**: botón *Profesor/a* en la portada. **El PIN inicial es `1234` y el del alumno de ejemplo `1111`: cámbialos en cuanto empieces a usarlo** (Ajustes).

## 🔒 Privacidad y datos del alumnado

- **No hay servidor**: todo se guarda en el navegador del equipo (`localStorage` e IndexedDB para el audio). Este repositorio **no contiene datos de alumnado**.
- Las copias de seguridad y los paquetes que generes pueden contener nombres, PIN y progreso: **no los subas a un repositorio público**.
- Los PIN separan al alumnado entre sí, pero **no son un mecanismo de seguridad informática**.
- Las grabaciones de voz de menores se guardan solo en el equipo. Recomendamos informar a las familias y seguir la normativa de protección de datos de tu centro.

## 🧩 Créditos y licencias de terceros

- **Pictogramas**: la aplicación permite buscar e importar pictogramas de **ARASAAC** (Gobierno de Aragón, [arasaac.org](https://arasaac.org), licencia CC BY-NC-SA). No se incluyen en este repositorio. Si los usas, respeta su licencia y cita la fuente.
- **Emojis**: los del sistema operativo del dispositivo.
- Lecturas, preguntas y juegos: contenido original del autor, para uso educativo.

## 📄 Licencia

*Pendiente de elegir por el autor.* Mientras no haya un archivo `LICENSE`, el código y los contenidos quedan con **todos los derechos reservados** por defecto. Opciones habituales: MIT (uso libre, incluido comercial) o CC BY-NC-SA 4.0 (uso educativo no comercial con reconocimiento y misma licencia).

## 🗺️ Siguientes pasos posibles

Reconocimiento de voz opcional para corregir la lectura, voces en inglés de mayor calidad empaquetadas, cifrado de datos, sincronización entre equipos del centro, tipografía para dislexia incluida, más motores de juego y banco compartido de lecturas entre docentes.

## 🤝 Contribuir

Las sugerencias y errores se pueden comunicar con una *Issue*. Antes de proponer cambios, abre el archivo `index.html` en el navegador: todo el código (HTML, CSS y JavaScript) está en ese único archivo.
