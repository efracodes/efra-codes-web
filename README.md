# efra.codes

La página de [efra.codes](https://efra.codes/): las tools publicadas, quién las hace y dónde seguirlo.

| Clara | Oscura |
|---|---|
| ![La página en claro](docs/light.png) | ![La página en oscuro](docs/dark.png) |

Es una sola página de HTML y CSS, sin JavaScript, sin dependencias y sin nada que compilar. Sigue el modo claro u oscuro de cada visitante.

## Cambiar algo

1. Edita `index.html`.
2. Mírala en tu computadora con `python3 -m http.server` y abre `http://localhost:8000`.
3. Súbela a `main`. GitHub Pages la publica en unos minutos.

Para añadir una tool, copia un bloque `<article class="tool">` y pon sus capturas, clara y oscura, en `img/`.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La página completa |
| `img/` | Capturas de las tools y la foto |
| `fonts/` | Outfit y DM Mono, con su licencia (`OFL.txt`) |
| `og-image.png` | Imagen al compartir el enlace |
| `favicon-*.png` | Icono de la pestaña |
| `CNAME` | El dominio, `efra.codes` |
