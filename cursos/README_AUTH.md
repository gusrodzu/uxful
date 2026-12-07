# UXFUL Academy — Autenticación real (v2)

1. Crea una base de datos MySQL y usuario desde HostGator.
2. Importa `api/schema.sql` en phpMyAdmin.
3. Copia `api/config.example.php` a `api/config.php` y escribe las credenciales. **Nunca compartas ni subas config.php a Git.**
4. En `cursos/`, ejecuta `npm install` y `npm run build`. Sube el **contenido de `dist/`** a `public_html/cursos/`.
5. Sube también `api/index.php`, `api/.htaccess` y tu `api/config.php` a `public_html/cursos/api/`.
6. Comprueba HTTPS, registro, inicio/cierre de sesión, progreso y restricciones de `/admin`.

El primer administrador se asigna manualmente en phpMyAdmin después de registrar su cuenta: `UPDATE users SET role='admin' WHERE email='correo-del-admin@ejemplo.com';`. No hay autorregistro de administradores.

**Limitaciones:** catálogo de cursos todavía está en React como demostración; no hay inscripción ni pagos, restablecimiento de contraseña, verificación de correo, rate limiting ni gestión completa de cursos. No publiques el sistema para usuarios reales sin reforzar protección contra intentos de acceso y probar la instalación. El modo `npm run dev` requiere el backend PHP desplegado; para desarrollo local hay que configurar proxy/API.
