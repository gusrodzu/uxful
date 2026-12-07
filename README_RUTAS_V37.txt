UXFUL v3.7 — corrección de rutas

Rutas públicas:
/              Home
/nosotros      sección UXFUL
/servicios     Así trabajamos
/diagnostico   Diagnóstico
/equipo        Nosotros
/partners      Partners
/contacto      CTA / builder
/skool         IA Skool

Correcciones:
- Eliminados .html y #anclas de los menús públicos.
- /servicios ya no debe verse como /index.html#servicios.
- Compatibilidad con enlaces antiguos: el navegador los canonicaliza.
- Navegación interna del Home usa History API + scroll.
- Acceso directo a /servicios, /diagnostico, etc. carga Home y baja a la sección.
- Skool enlaza de regreso a las rutas limpias del Home.
- Se añadió index.html en minúsculas para HostGator/Linux.
- .htaccess actualizado.

Subir TODO el contenido a public_html, incluyendo .htaccess.
Si ya existe un index.html viejo en el servidor, reemplazarlo.
