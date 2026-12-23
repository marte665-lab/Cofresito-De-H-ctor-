# Cofresito-De-H-ctor----

App web de planes de ahorro para adultos y niños. Se instala en el teléfono como app.

## Abrir e instalar
- Abra la dirección de GitHub Pages del repositorio en el teléfono.
- Android (Chrome): menú ⋮ → "Instalar aplicación" o "Añadir a pantalla principal".
- iPhone (Safari): botón Compartir → "Añadir a pantalla de inicio".

## Uso
- Sin cuenta: los datos se guardan en ese navegador.
- Con cuenta: en Ajustes → Cuenta, entre con su correo. Sus planes y alcancías se guardan en Supabase y se ven desde otro dispositivo. También puede recuperar su contraseña por correo.

## Archivos
- `index.html`: la app completa.
- `manifest.json`, `icon-192.png`, `icon-512.png`: datos para instalarla como app.
- `sw.js`: permite abrirla aunque no haya conexión.

## Base de datos (Supabase)
Proyecto `hector-domino-rd`, tablas `cofrecito_planes` y `cofrecito_alcancias`. Cada fila pertenece a un usuario, y la seguridad a nivel de fila impide ver o cambiar datos de otros.

La clave que aparece en `index.html` es la clave pública (publishable). Es segura de publicar porque la seguridad la aplica la base de datos, no el código.
