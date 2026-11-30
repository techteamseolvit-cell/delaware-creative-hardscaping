# Guía de reconstrucción en Elementor (Pro)

Regla del proyecto: **todo se arma con widgets nativos de Elementor. Cero widget HTML.** El CSS va en *Custom CSS* del
widget/contenedor (usa `selector { … }`) o, si se repite, en una clase (`Avanzado → Clases CSS`) y el CSS en
*Ajustes del sitio → CSS personalizado*. Todo el CSS de esta propuesta está en `assets/css/styles.css` (ahí están los valores exactos).

## 0. Ajustes globales (una sola vez)
| Ajuste | Valor |
|---|---|
| Colores globales | Primary `#131313` · Secondary `#1B1B1B` · Text `#7A7A7A` (para texto corrido usar `#5C5C5C`) · Accent `#D8A60F` · Blanco `#FFFFFF` · Fondo suave `#F3F3F1` |
| Tipografías | Títulos: Cormorant Garamond 500 · Texto: Manrope 400/500/700 (Google Fonts o subir `assets/fonts/*.woff2` en Fuentes personalizadas) |
| Botón (global) | Fondo `#D8A60F`, texto `#131313`, peso 700, radio 4 px, relleno 15/26 px. Hover: `#ECC04A` |
| Contenedor | Ancho de contenido 1200 px · relleno de sección 120 px (arriba/abajo), 72 px en móvil |
| Animación de entrada | Efectos de movimiento → Entrada: **Fade In Up**, velocidad lenta. Escalonar 0.08 s entre tarjetas |

## 1. Plantillas reutilizables (para duplicar páginas)
Crea estos como **Plantillas guardadas / Secciones** y reutilízalas; las 8 páginas de servicio se hacen **duplicando una** y cambiando textos e imágenes:
`Hero interior` · `Intro + foto` · `Tarjetas de beneficios` · `Por qué nos escogen` · `Proceso (dorado)` · `Galería mini` · `Servicios relacionados` · `CTA final`.
Servicios = **solo el desplegable** del menú (enlace `#`); no hay página "Services".

## 2. Componentes → widgets
| Componente | Widgets de Elementor | Notas / CSS |
|---|---|---|
| **Header** (Theme Builder) | Contenedor sticky + Imagen (logo) + **Menú de navegación** + Botón | Sticky con efecto: transparente → `#131313` al 94 % al bajar. En el menú, "Services" es *Enlace personalizado* `#` con submenú de los 8 servicios. Teléfono: Lista de iconos |
| **Hero Home** | Contenedor (100vh) → fondo **Slideshow + Ken Burns** (Pro) | 5 imágenes (patio con muro y pilares, fogata circular, fogata con muro de asiento, patio con medallón, camino con muro) · Ken Burns *Zoom in* · 4 s por imagen · transición *Fade* 1200 ms · superposición degradado `#131313` 62 %→25 %→96 %. Dentro: Encabezado (eyebrow), Encabezado H1, Editor de texto, 2 Botones |
| **Barra de cifras** (oro) | Contenedor `#D8A60F`, 4 columnas, cada una: **Contador** o Encabezado + Texto | "25 years · 114 Google reviews · 3 counties · Financing" |
| **Eyebrow** (texto pequeño con línea) | Encabezado | Clase `eyebrow`: `selector{font:700 .78rem Manrope;letter-spacing:.2em;text-transform:uppercase;color:#7A5A00;display:inline-flex;gap:12px;align-items:center}` `selector::before{content:"";width:34px;height:1px;background:currentColor}` (en fondos oscuros: color `#ECC04A`) |
| **Palabras en dorado cursiva** | Dentro del título del Encabezado, envolver la frase en cursiva (`<em>`) | `selector em{font-style:italic;color:#7A5A00}` (sobre oscuro `#ECC04A`) |
| **Intro + foto** | Contenedor 2 col: Encabezado + Editor de texto + **Lista de iconos** (ticks) · **Imagen** | Imagen: radio 22 px, `aspect-ratio:4/3` y `object-fit:cover` (`selector img{...}`) |
| **Tarjetas de servicio (Home)** | **Call to Action** (Pro) con imagen de fondo, o Contenedor con fondo + superposición | Hover: descripción visible (`selector .elementor-cta__description{max-height:0;opacity:0;transition:.4s}` `selector:hover .elementor-cta__description{max-height:150px;opacity:1}`). Grid de 12 col: 2 grandes + 6 pequeñas |
| **Tarjetas de beneficios** | Contenedor Grid 5 col con 3 estilos: **foto** (fondo imagen + superposición), **negro** `#131313`, **blanco** con borde superior dorado 3 px | Cada una: Encabezado + Editor de texto |
| **Por qué nos escogen** | Contenedor con fondo imagen + superposición (degradado 88 %→30 %). Izq: Encabezado + Texto. Der: Contenedor Grid 2×2 con 4 **Cuadro de icono** | Tarjeta de vidrio: `selector{background:rgba(19,19,19,.5);backdrop-filter:blur(10px);border:1px solid rgba(255,255,255,.2);border-top:3px solid #D8A60F;border-radius:14px;padding:26px}`. Icono ✓ en círculo dorado |
| **Proceso** (dorado solo en About; en servicios fondo gris `#F3F3F1`) | Contenedor fondo `#D8A60F` / `#F3F3F1` + 4 columnas: Encabezado "01…04" + Encabezado + Texto | En servicios el único dorado es el CTA final. Texto en `#131313` |
| **Galería** (página Gallery) | **Galería** (Pro) — *Masonry*, lightbox activado, filtros por etiqueta: All / Paver Patios / Hardscaping / Outdoor Fire Pits | Reemplaza mi JS de filtros y visor |
| **Galería mini** | Galería (Grid, 5 imágenes) | Primera imagen grande: `selector .e-gallery-item:first-child{grid-column:span 2;grid-row:span 2}` |
| **Proyectos (Home, About, Contact y condados)** — misma estructura en todo el sitio, solo cambia el color de fondo (blanco / gris `#F3F3F1`) | Encabezado + Editor de texto, **Galería** o 4 widgets **Imagen** en 4 columnas (**2 columnas en móvil**), Botón "View more projects" → Gallery | Sin video: el video solo está en la página Gallery |
| **Video** | **Vídeo** (alojado, `assets/video/our-work.mp4`) con *Image overlay* (póster) + icono de play | Lightbox activado |
| **Reseñas** (solo Home y About) | **Trustindex** (ya lo usan en el sitio actual) o widget **Reseñas / Carrusel de testimonios** | Mostrar "Excellent · 114 reviews". Cita destacada: widget Testimonio en contenedor `#131313` |
| **Áreas de servicio** (solo About) | 3 **Cuadro de imagen** / Cuadro de icono con enlace a cada condado | No van en el menú |
| **CTA final** | Contenedor con fondo imagen + superposición 88 %→80 %: Encabezado, Editor de texto, 2 Botones (negro + contorno negro) | Franja compacta dorada `#D8A60F`, **sin formulario**: el botón lleva a Contact |
| **Formulario** (solo Contact) | Widget **Formulario** (Pro): Name, Phone, Email, Service (select), Message · acción *Email* | Botón dorado |
| **Contacto** | 4 **Cuadros de icono** (teléfono, correo, dirección, financiamiento) + widget **Google Maps** a ancho completo (contenedor *Full width*, alto 300 px), último elemento antes del footer | Dirección: 2201 Ogletown Road, Newark, DE 19711 |
| **Footer** (Theme Builder) | Contenedor con fondo imagen (pool-dusk) + superposición `#131313` 93 %→86 %: Imagen logo, Texto, 2 Menús de navegación, **Iconos sociales** | |
| **Barra móvil Llamar / Estimado** | Contenedor con 2 Botones, posición *fija* abajo, visible solo en móvil | `selector{position:fixed;bottom:0;left:0;right:0;z-index:90}` |
| **Migas de pan** | Widget **Migas de pan** (Rank Math / Yoast) | |

## 3. Qué NO se replica tal cual
Mi `main.js` (menú móvil, filtros, visor, video, formulario por correo) **se sustituye por los widgets** de la tabla: Menú de navegación, Galería, Vídeo y Formulario. El efecto *reveal* equivale a la animación de entrada de Elementor.
