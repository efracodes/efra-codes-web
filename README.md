# efra.codes

La página de [efra.codes](https://efra.codes/): las tools publicadas, el blog, quién las hace y dónde seguirlo.

| Clara | Oscura |
|---|---|
| ![La página en claro](docs/light.png) | ![La página en oscuro](docs/dark.png) |

Son páginas de HTML y CSS, sin JavaScript, sin dependencias y sin nada que compilar. Sigue el modo claro u oscuro de cada visitante.

## Cambiar algo

1. Edita el `index.html` de la página que quieras cambiar.
2. Mírala en tu computadora con `python3 -m http.server` y abre `http://localhost:8000`.
3. Súbela a `main`. GitHub Pages la publica en unos minutos.

Para añadir una tool, copia un bloque `<article class="tool">` en el inicio, haz su página en `tools/` y pon sus capturas, clara y oscura, de escritorio y de teléfono, en `img/`.

Para añadir un artículo, copia una carpeta de `blog/` y enlázala en `blog/index.html`. El menú y el pie se repiten en cada página, y el pie enlaza las tools y los artículos: si cambias uno, cámbialo en todas.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | El inicio |
| `tools/` | Una página por tool |
| `blog/` | La lista de artículos y una carpeta por artículo |
| `404.html` | Lo que sale cuando una página no existe |
| `style.css` | Los estilos de todas las páginas |
| `img/` | Capturas de las tools y la foto |
| `fonts/` | Outfit y DM Mono, con su licencia (`OFL.txt`) |
| `og-image.png` | Imagen al compartir el enlace |
| `favicon-*.png` | Icono de la pestaña |
| `CNAME` | El dominio, `efra.codes` |
