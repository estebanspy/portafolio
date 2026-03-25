# Portafolio — Esteban Ospina

> Actividad UD02 — Módulo: **Diseño de Interfaces Web** | Ciclo DAW

---

## Descripción

Página de portafolio personal desarrollada con HTML5 semántico y CSS3 puro.
Presenta el perfil del desarrollador, dos proyectos realizados y un formulario de contacto.
Estética dark minimalista inspirada en terminales de desarrollo.

---

## Estructura de archivos

```
portafolio/
├── index.html   → Estructura semántica HTML5
├── styles.css   → Hoja de estilos externa enlazada
└── README.md    → Este archivo
```

---

## Criterios cubiertos

### Parte 1 — Estructura HTML

| Elemento                                            | Dónde                                      |
| --------------------------------------------------- | ------------------------------------------ |
| Encabezado con nombre y eslogan                     | `<header class="site-header">`             |
| Imagen representativa                               | `<div class="avatar">` — SVG con iniciales |
| Dos proyectos con título, descripción y tecnologías | `<section id="proyectos">` — 2 `<article>` |
| Formulario con nombre, correo y mensaje             | `<section id="contacto">` — `<form>`       |

### Parte 2 — Estilos CSS

| Criterio                             | Solución aplicada                                                           |
| ------------------------------------ | --------------------------------------------------------------------------- |
| Color de fondo del encabezado        | Gradiente radial con acento verde en `.site-header`                         |
| Tipografía diferente para el eslogan | `.header-slogan` usa **Outfit 300 italic** frente a **Syne 800** del nombre |
| Color en títulos de proyecto         | `.project-title` → `color: var(--clr-accent)` (#64ffda)                     |
| Formulario estilizado                | Bordes, fondo, padding y focus state con `box-shadow`                       |
| Efectos hover                        | Nav, tarjetas, inputs, enlace de proyecto y botón de envío                  |

---

## Tipografías

| Fuente                | Uso             | Por qué                                   |
| --------------------- | --------------- | ----------------------------------------- |
| **Syne 800**          | Nombre, títulos | Display llamativo, peso fuerte            |
| **Outfit 300 italic** | Eslogan         | Contraste ligero y elegante con el nombre |
| **Outfit 400/500**    | Cuerpo, labels  | Legible y limpio                          |

---

## Paleta de colores

| Variable         | Color     | Uso                               |
| ---------------- | --------- | --------------------------------- |
| `--clr-bg`       | `#0f1117` | Fondo general                     |
| `--clr-bg-alt`   | `#161b27` | Fondo header y formulario         |
| `--clr-surface`  | `#1e2535` | Tarjetas e inputs                 |
| `--clr-accent`   | `#64ffda` | Acento principal — verde terminal |
| `--clr-heading`  | `#e2e8f0` | Títulos principales               |
| `--clr-text-mid` | `#7f8fb5` | Texto secundario                  |

---

## Efectos interactivos (hover / focus)

| Elemento              | Efecto                                               |
| --------------------- | ---------------------------------------------------- |
| Links de navegación   | Color acento + borde inferior verde                  |
| Tags del header       | Borde y texto en color acento                        |
| Tarjetas de proyecto  | `translateY(-4px)` + sombra + línea superior animada |
| Enlace "Ver proyecto" | Color acento + icono se desplaza                     |
| Inputs y textarea     | Borde acento + `box-shadow` de focus suave           |
| Botón de envío        | `translateY(-2px)` + sombra verde + icono se separa  |

---

## Accesibilidad

- `aria-label` en elementos sin texto visible
- `aria-hidden="true"` en SVG decorativos
- `role="banner"`, `role="main"`, `role="contentinfo"`
- `aria-labelledby` en secciones vinculado a su `<h2>`
- `aria-required="true"` en campos obligatorios del formulario
- `novalidate` en el form para control manual de validación

---

## Cómo visualizar

1. Abre VS Code → **File → Open Folder** → selecciona la carpeta `portafolio`
2. Clic derecho en `index.html` → **Open with Live Server**
3. URL: `http://127.0.0.1:5500/index.html`

---

## Autor

**Esteban Ospina** — DAW · Diseño de Interfaces Web · Madrid
