# Blog Cristina Nitu · Pasión por el vóley playa

Blog personal de una sola página sobre vóley playa: cómo se juega, qué material hace falta, sus ventajas y desventajas, datos curiosos y dónde jugar en Castellón. Está escrito en primera persona y construido solo con HTML5 y CSS3, sin frameworks ni dependencias.

**Ver el blog en directo:** https://mcristinanitu-cloud.github.io/Blog-Cristina-Nitu---Pasi-n-por-el-v-ley/

## Contenido del blog

| Sección | Qué incluye |
| --- | --- |
| **Mi hobby** | Texto personal sobre qué significa el vóley playa y un reproductor de audio con el sonido de las olas. |
| **Cómo jugarlo** | Explicación de las reglas básicas, un vídeo con imagen de portada y la lista de material necesario. |
| **Ventajas y desventajas** | Tabla comparativa y un apartado de prevención de lesiones con enlace a una fuente externa. |
| **Datos curiosos** | Panel lateral con dos curiosidades sobre el origen del vóley playa y su llegada a los Juegos Olímpicos. |
| **Dónde jugar** | Mapa de Google Maps incrustado con la Playa del Gurugú (Castellón). |
| **Comentarios** | Formulario con nombre, correo y comentario (ver nota más abajo). |
| **Links de interés** | Enlaces a la FIVB, los Juegos Olímpicos y Volleyball World. |

## Tecnologías y aspectos técnicos

- **HTML5 semántico:** `header`, `nav`, `main`, `section`, `article`, `aside` y `footer`, con anclas de navegación entre secciones.
- **CSS3:** maquetación con CSS Grid (columna principal y lateral) y Flexbox (menú), tarjetas con sombras y transiciones, y tipografía propia con `@font-face`.
- **Multimedia nativa:** `<audio>` con formatos alternativos (MP3 y OGG) y `<video>` con póster, sin librerías externas.
- **SEO básico:** `lang="es"`, meta descripción, palabras clave, `robots` y autor.
- **Accesibilidad:** texto alternativo en las imágenes, etiquetas `label` asociadas a cada campo del formulario y títulos jerárquicos.
- **Despliegue:** publicado con GitHub Pages.

## Estructura del proyecto

```
.
├── index.html
├── favicon.ico
├── css/
│   └── estilo.css
├── img/
│   ├── dato-curioso.png
│   ├── lesiones.png
│   ├── nav_background.jpg
│   ├── portada-video.jpg
│   └── voley.png
├── audios/
│   └── playa.ogg
├── videos/
│   └── video.mp4
└── tipografia/
    └── Cocogoose-Pro-Light-trial.ttf
```

## Cómo ejecutarlo en local

No necesita instalación ni compilación.

```bash
git clone https://github.com/mcristinanitu-cloud/Blog-Cristina-Nitu---Pasi-n-por-el-v-ley.git
cd Blog-Cristina-Nitu---Pasi-n-por-el-v-ley
```

Después, abre `index.html` en el navegador. También puedes servirlo con la extensión *Live Server* de VS Code.

## Notas

- El formulario de comentarios es solo de demostración: no tiene backend, por lo que los datos no se envían ni se guardan.
- La tipografía **Cocogoose Pro** (versión *trial*, de ZetaFonts) se usa en los títulos de sección. Su licencia es de uso no comercial.

## Autoría y licencia

© 2026 Cristina Nitu · [GitHub](https://github.com/mcristinanitu-cloud)

Este trabajo está bajo la licencia [Creative Commons Atribución-NoComercial-SinDerivadas 4.0 (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).
