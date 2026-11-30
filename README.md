# Delaware Creative Hardscaping — Propuesta de rediseño

URL esperada: https://techteamseolvit-cell.github.io/delaware-creative-hardscaping/

Sitio estático (HTML + CSS + JS, sin dependencias) con 15 páginas que rediseñan todas las del sitio actual:
`index` · 8 páginas `service-*` (Services es solo el desplegable `#`) · 3 páginas `area-*` (enlazadas desde About) · `about` · `gallery` · `contact`.

## Ver en local
`python3 -m http.server` y abrir http://localhost:8000 (o doble clic en `index.html`).

## Publicar en GitHub Pages
Settings → Pages → Deploy from a branch → rama `main`, carpeta `/ (root)`.

## Estructura
- `assets/css/styles.css`, `assets/js/main.js` — diseño e interacciones (animación mínima: aparición suave al hacer scroll, respeta *reduced motion*).
- `assets/img/` — fotos del sitio original optimizadas (WebP). `assets/fonts/` — Cormorant Garamond + Manrope (alojadas localmente).
- `build.py` + `content.json` — generan las 15 páginas (`python3 build.py`). `tools/parse_content.py` extrae el texto original.

Guía para reconstruir en Elementor: ver `ELEMENTOR-GUIDE.md`.

Notas de contenido e imágenes: ver `CONTENT-SOURCE.md`.
