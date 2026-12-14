# May Event Design — sitio web independiente

Página web bilingüe (EN/ES) de May Event Design, Miami: bodas y eventos de
lujo, diseño floral, mobiliario y alquileres, catering, portafolio,
diseñador de eventos y contacto por WhatsApp.

## Contenido

- `index.html` — sitio completo y autocontenido (HTML + CSS + JS en un solo
  archivo, sin dependencias externas bloqueantes). El arte visual es
  CSS/SVG original identificado como inspiración hasta publicar el
  portafolio autorizado del estudio.

## Cómo publicar

Es un sitio estático: sube `index.html` a cualquier hosting estático.

- **Render (Static Site):** New → Static Site → conecta este repositorio,
  Build Command vacío, Publish Directory `.`
- **GitHub Pages:** Settings → Pages → Deploy from branch `main`, carpeta `/ (root)`.
- **Dominio propio:** conecta el dominio en el panel del hosting y apunta
  el DNS según sus instrucciones.

## Configuración

- **WhatsApp oficial:** en `index.html`, busca `WHATSAPP_NUMBER` al inicio
  del script y pon el número con código de país, solo dígitos
  (formato: código de país + número, sin espacios ni signos). Si queda vacío, WhatsApp se abre
  para que el visitante elija el contacto.
- **Idioma:** EN por defecto; el selector EN/ES recuerda la elección en
  el navegador del visitante (`localStorage`).

## Limitaciones de esta versión estática

- No guarda solicitudes en un servidor ni tiene panel administrativo
  privado: la solicitud de cotización se envía por WhatsApp (o se copia
  el resumen) y la selección de alquileres/favoritos vive solo en el
  navegador del visitante.
- Sin precios ni disponibilidad automáticos: el estudio confirma todo
  personalmente.
- Las imágenes son arte de inspiración; sustituir por fotografía oficial
  autorizada cuando esté disponible.
