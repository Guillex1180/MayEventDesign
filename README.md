# May Event Design — sitio web publicable

Port fiel del espacio original de May Event Design (Miami): página bilingüe
EN (defecto) / ES con memoria de idioma, identidad azul noche `#07182C` y
dorado champaña `#D4AF70`, Cormorant Garamond + Manrope + Pinyon Script
(solo logotipo), hero fotográfico a pantalla completa y todas las secciones
del espacio: manifiesto, celebraciones destacadas (13, mosaico editorial),
bodas, arte floral, mobiliario y alquileres con selección para cotizar,
catering, equipo, portafolio editorial con favoritos, transformación,
diseñador de eventos en 10 pasos, redes oficiales, The May Journal,
contacto y pie con el logotipo grande.

## Contenido

- `index.html` — página completa (HTML + CSS + JS, sin build).
- `assets/*.jpg` — 23 fotografías editoriales de inspiración (máx. 1200 px,
  JPEG), identificadas en la página como “Inspiration / Inspiración” hasta
  publicar el portafolio oficial autorizado del estudio.

## Publicar

- **Render Static Site**: Build Command vacío, Publish Directory `.`
  (raíz del repositorio). Subir `index.html` **y** la carpeta `assets/`.
- **GitHub Pages**: publicar desde la rama `main`, raíz.
- **Dominio propio**: conectar el DNS al servicio elegido.

## Configurar WhatsApp oficial

En `index.html`, al inicio del script:

```js
var WHATSAPP_NUMBER = ''; // ej. '13055550123' (solo dígitos, con código de país)
```

Vacío: los botones abren WhatsApp para elegir contacto, con el mensaje y el
resumen del diseñador ya escritos. Con número: van directo al estudio.

## Notas honestas

- Sin precios, disponibilidad, testimonios ni nombres inventados; el equipo
  se presenta por roles hasta completar perfiles verificados.
- La versión pública no guarda solicitudes en servidor ni tiene panel
  privado: la cotización viaja por WhatsApp o copiando el resumen.
  Favoritos y selección de alquileres viven en el navegador del visitante.
- Sustituir las fotos de inspiración por fotografía oficial autorizada
  cuando esté disponible (mismos nombres en `assets/`).
