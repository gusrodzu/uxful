# UXFUL Academy v3.1

## Cambios
Catálogo público conectado a cursos publicados en MySQL; detalle de curso con módulos; inscripciones gratuitas; panel de cursos inscritos; vista de lecciones con video/recurso externo y progreso persistente.

## Instalación
1. Respalda la base de datos.
2. Ejecuta las dos sentencias CREATE TABLE de `enrollments` y `lesson_progress` añadidas al final de `api/schema.sql` (o ejecuta el esquema completo en una instalación nueva).
3. Conserva `api/config.php` de tu instalación; no está incluido en este paquete.
4. En `cursos/`, ejecuta `npm install` y `npm run build`.
5. Publica `dist/` en `/cursos/` y el directorio `api/` en `/cursos/api/`.
6. Publica un curso gratuito con módulos y lecciones en el panel admin y prueba registro, inscripción, progreso y acceso restringido.

## Pendiente
No hay checkout ni inscripción a cursos de pago. Los videos se abren mediante enlaces HTTPS, sin alojamiento privado ni DRM. Requiere QA de navegador y conexión MySQL real antes de producción. La compilación de React no pudo completarse en este entorno por límite de tiempo.
