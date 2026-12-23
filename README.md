# Cofresito-De-H-ctor----

App web de planes de ahorro para adultos y niños. Un solo archivo `index.html`.

## Uso
Abra `index.html` en el navegador.

- Sin cuenta: los datos se guardan en ese navegador.
- Con cuenta: en Ajustes → Cuenta, entre con su correo. Sus planes y alcancías se guardan en Supabase y se ven desde otro dispositivo.

## Base de datos (Supabase)
Proyecto `hector-domino-rd`, tablas `cofrecito_planes` y `cofrecito_alcancias`. Cada fila pertenece a un usuario, y la seguridad a nivel de fila impide ver o cambiar datos de otros.

La clave que aparece en `index.html` es la clave pública (publishable). Es segura de publicar porque la seguridad la aplica la base de datos, no el código.
