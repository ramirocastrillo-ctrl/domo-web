# Domo — sitio web

Sitio del estudio **Domo**: páginas web y tiendas online para comercios de Chacabuco y alrededores (Provincia de Buenos Aires).

**En producción:** https://domo.firemandeveloper.com/

## Qué es

La landing del estudio: servicios, demos de lo que se entrega y un asistente de chat propio que responde las consultas más frecuentes.

## Stack

- HTML, CSS y JavaScript, sin frameworks ni build step
- Asistente de chat propio en JavaScript (`bot/motor.js` + `bot/interfaz.js`), con la base de conocimiento en `bot/conocimientos/`
- SEO: `sitemap.xml`, `robots.txt` y verificación en Google Search Console

## Infraestructura

El sitio corre en un servidor propio que administro:

- nginx como servidor web
- Certificados TLS (HTTPS)
- Despliegue manual, sin plataformas de hosting administrado

## Estructura

    index.html          Página principal
    css/                Estilos
    img/                Imágenes y logos
    bot/                Asistente de chat
      motor.js          Lógica de respuestas
      interfaz.js       Widget de chat
      conocimientos/    Base de conocimiento
    demos/              Demos de entrega
      pagina/           Página institucional
      tienda/           Tienda online
      panel/            Panel de administración
    sitemap.xml         Mapa del sitio
    robots.txt          Reglas de indexación

## Autor

Ramiro Castrillo — [LinkedIn](https://www.linkedin.com/in/ramiro-castrillo/)
