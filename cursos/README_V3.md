# UXFUL Academy v3
1. Importa `api/schema.sql` en MySQL (las tablas anteriores se conservan).
2. Configura `api/config.php` según `config.example.php`.
3. Para acceder al administrador, asigna manualmente `role=admin` a tu usuario autorizado en MySQL. Nunca se concede admin desde registro público.
4. En `cursos/`, ejecuta `npm install` y `npm run build`; publica `dist/` como `/cursos/`, manteniendo `api/` separado.
5. En desarrollo, el API PHP debe servirse desde el mismo origen o mediante proxy; Vite solo no ejecuta PHP.
6. Esta versión administra cursos, módulos y lecciones en MySQL. El catálogo y panel del alumno todavía contienen contenido de demostración; no hay inscripciones ni pagos reales.
7. Antes de producción: limitar intentos de acceso, controles de origen, pruebas de roles y CSRF, auditoría de permisos y recuperación de contraseña.
