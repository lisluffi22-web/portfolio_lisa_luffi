# Lisa Luffi — Portfolio UX/UI

Sitio web de portfolio personal de **Lisa Luffi**, diseñadora UX/UI formada en Coderhouse. Presenta su perfil, habilidades, proyectos, proceso de diseño y datos de contacto en una página única, responsive y accesible.

![Vista previa del portfolio en una laptop](img/introduccion-ia.webp)

> **Demo en vivo:** _próximamente_ — `https://su-dominio.com`

---

## Contenido

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Cómo ejecutarlo en local](#cómo-ejecutarlo-en-local)
- [Cómo agregar o editar proyectos](#cómo-agregar-o-editar-proyectos)
- [Compilar Tailwind para producción](#compilar-tailwind-para-producción)
- [Publicación](#publicación)
- [Pendientes antes de publicar](#pendientes-antes-de-publicar)
- [Contacto](#contacto)
- [Licencia](#licencia)

---

## Características

- **Hero editorial** con el nombre a gran escala superpuesto al retrato (WebP con fondo transparente).
- **Secciones:** Inicio, Sobre mí, Proyectos, Proceso de diseño y Contacto.
- **Carrusel de proyectos** generado desde un bloque JSON: el contador, los indicadores, las etiquetas y el modal de cada caso se ajustan solos al agregar o quitar proyectos.
- **Modal de caso de estudio** con bloqueo de scroll, foco atrapado, cierre con `Esc` y retorno del foco al botón de origen.
- **Diseño responsive:** menú móvil desplegable y carrusel que muestra 1, 2 o 3 tarjetas según el ancho.
- **Accesibilidad:** enlace «Saltar al contenido», secciones con `aria-labelledby`, listas semánticas, contador con `aria-live`, estados `:focus-visible` y respeto de `prefers-reduced-motion`.
- **SEO y compartir en redes:** meta description, Open Graph y favicon.
- **Rendimiento:** fuentes limitadas a los pesos usados, Material Symbols reducido a los íconos necesarios, imágenes del carrusel con `loading="lazy"` y dimensiones declaradas para evitar saltos de diseño.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Maquetado | HTML5 semántico |
| Estilos | [Tailwind CSS](https://tailwindcss.com/) 3.4 |
| Interacción | JavaScript vanilla (sin dependencias) |
| Tipografías | Afacad Flux, Radio Canada Big, Red Hat Mono (Google Fonts) |
| Íconos | Material Symbols Outlined (subconjunto de 12 íconos) |
| Diseño inicial | [Stitch](https://stitch.withgoogle.com/) |

## Estructura del proyecto

```text
.
├── index.html          # Sitio completo (HTML, JS y datos de proyectos)
├── img/                # Imágenes optimizadas en WebP
│   └── introduccion-ia.webp
├── README.md
└── (opcional, tras compilar Tailwind)
    ├── input.css
    ├── tailwind.config.js
    ├── styles.css
    └── package.json
```

> El retrato del hero y la imagen del proyecto «Introducción a la IA» están incrustados en `index.html` (base64), por lo que se ven sin depender de archivos externos.

## Cómo ejecutarlo en local

No requiere instalación: es un sitio estático.

1. Cloná el repositorio:

   ```bash
   git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   cd TU-REPOSITORIO
   ```

2. Abrí `index.html` en el navegador, o usá un servidor local. En Visual Studio Code, la extensión **Live Server** (clic derecho en `index.html` → _Open with Live Server_) recarga la página al guardar.

> Mientras no se compile Tailwind, el sitio usa el CDN de Tailwind, por lo que necesita conexión a internet para verse correctamente.

## Cómo agregar o editar proyectos

Los proyectos viven en el bloque `<script id="projects-data" type="application/json">` al final de `index.html`. Para sumar uno, copiá un objeto y completá sus campos:

```json
{
  "id": "nuevo-proyecto",
  "archivo": "img/nuevo-proyecto.webp",
  "img": "img/nuevo-proyecto.webp",
  "alt": "Descripción de la imagen para lectores de pantalla",
  "label": "Curso o especialidad",
  "title": "Nombre del proyecto",
  "desc": "Descripción breve que aparece en la tarjeta.",
  "category": "Curso o especialidad · Coderhouse",
  "modalTitle": "Título del caso de estudio",
  "summary": "Resumen que aparece en el modal.",
  "skills": "Competencia 1 · Competencia 2 · Competencia 3",
  "outcome": "Solución y resultados."
}
```

- El `id` debe ser único.
- `img` acepta una ruta local (recomendado, por ejemplo `img/zara.webp`) o una URL.
- No hace falta tocar el JavaScript: el contador, los puntos, las etiquetas y el modal se generan a partir de este bloque.

### Recomendaciones para las imágenes

- Formato **WebP**, ancho máximo de **1000 px** para las tarjetas.
- Nombres en minúsculas y con guiones, por ejemplo `identidad-marca.webp`.

## Compilar Tailwind para producción

El CDN de Tailwind sirve para desarrollar, pero **no se recomienda en producción**. Para generar un CSS propio y minificado (requiere [Node.js](https://nodejs.org/)):

```bash
npm init -y
npm i -D tailwindcss@3.4
npx tailwindcss init
```

1. En `tailwind.config.js`, definí `content: ["./index.html"]` y pasá allí el objeto `theme.extend` que está en el `<head>` de `index.html`.
2. Creá `input.css` con:

   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;
   ```

3. Compilá:

   ```bash
   npx tailwindcss -i ./input.css -o ./styles.css --minify
   ```

4. En `index.html`, eliminá el `<script>` del CDN y el bloque `tailwind.config`, y agregá:

   ```html
   <link rel="stylesheet" href="styles.css">
   ```

5. Agregá un `.gitignore` con `node_modules/`.

## Publicación

Al ser un sitio estático, se puede alojar gratis en:

- **GitHub Pages:** _Settings → Pages → Deploy from a branch_ → rama `main`, carpeta `/ (root)`.
- **Netlify** o **Vercel:** importando el repositorio, sin comando de build (o con el de Tailwind si se compila).

## Pendientes antes de publicar

Buscá `TODO` en el proyecto (`Ctrl+Shift+F`) para ver todo lo que falta. Los principales:

- [ ] Reemplazar los marcadores `TU-USUARIO` por las URLs reales de **LinkedIn**, **Behance** y **Dribbble** (sección Contacto).
- [ ] Alojar en `img/` las imágenes de los proyectos que todavía apuntan a enlaces temporales de Stitch, y actualizar el campo `img` de cada una.
- [ ] Compilar Tailwind (ver sección anterior).
- [ ] Activar la etiqueta `og:image` con la URL absoluta final, y subir la imagen de vista previa a `img/`.
- [ ] Revisar las afirmaciones de los casos de estudio: que cada resultado descripto pueda respaldarse con evidencia o con lo que realmente se hizo.

## Contacto

**Lisa Luffi** — UX/UI Designer · Mendoza, Argentina

- Email: [lisluffi@hotmail.com](mailto:lisluffi@hotmail.com)
- LinkedIn: _agregar enlace_
- Behance: _agregar enlace_
- Dribbble: _agregar enlace_

## Licencia

© 2026 Lisa Luffi. Todos los derechos reservados.

El código, los textos y las imágenes de este repositorio son parte de un portfolio personal. No se permite su reutilización o redistribución sin autorización de la autora.
