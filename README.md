# Portfolio profesional — Rafael Jesús Fernández Sánchez

Portfolio audiovisual estático, preparado para GitHub Pages. No necesita instalar nada.

## Personalizarlo

1. Edita `index.html` para actualizar la biografía, ubicación y correo de contacto.
2. Crea una carpeta llamada `media` junto a `index.html` y añade tus fotos, videos y portadas optimizados para web.
3. En `index.html`, busca `const projects = [` y añade un objeto por proyecto. Ejemplos:

```js
{ title: 'Retratos en movimiento', type: 'Video', year: '2026', src: 'media/retratos.mp4', poster: 'media/retratos-portada.jpg' },
{ title: 'Luz de invierno', type: 'Fotografía', year: '2025', src: 'media/luz-invierno.jpg' },
```

Admite `Video`, `Fotografía` y cualquier categoría propia. El filtro “Otros” muestra las categorías que no sean Video o Fotografía. Los formatos habituales de imagen y video del navegador funcionan; para videos grandes, considera enlazarlos desde un servicio de video y usar su portada como `poster`.

## Paleta de colores

El diseño usa los tonos `#288780`, `#24755E`, `#135A40`, `#18542D` y `#0D3F1B` en fondos, acentos y degradados.

## Publicarlo en GitHub Pages

Sube `index.html`, `README.md` y la carpeta `media` a un repositorio. En el repositorio, abre **Settings → Pages**, elige la rama principal y la carpeta raíz, y guarda. GitHub publicará la web en unos minutos.


## Cortos publicados

Los tres cortos están añadidos como MP4 H.264 optimizados para web dentro de `media/`. Los archivos originales permanecen intactos en la carpeta local `Cortos Acle`.
