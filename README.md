# Platos · demo con cuentas reales

Hecha por Nicolás Santorio.

App web para valorar platos y decidir dónde comer con amigos. Es un solo archivo `index.html`, sin librerías externas. Los datos se guardan en Supabase.

## Qué hay en esta carpeta

- `index.html`: la app.
- `base-de-datos.sql` (no se sube a GitHub): crea las tablas en Supabase, carga los bares y platos del Excel y las notas de Nico y Paula. Lleva vuestros correos, por eso se queda fuera del repositorio público.
- `manifest.webmanifest`, `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png`: icono y nombre al añadirla a la pantalla de inicio del iPhone.

## Puesta en marcha

1. **Supabase.** Crea un proyecto en supabase.com (región Europa).
2. **Correo sin confirmación.** En Authentication → Sign In / Providers → Email, desactiva «Confirm email».
3. **Base de datos.** Abre `base-de-datos.sql`, cambia en la sección 1 los dos correos (el de Nico y el de Paula) por los que vais a usar para registraros. Pega el archivo entero en SQL Editor y pulsa Run. Hazlo antes de que nadie se registre.
4. **Conectar la app.** En `index.html` busca `__SUPA_URL__` y `__SUPA_KEY__` y sustitúyelos por la Project URL y la clave pública (anon o publishable) de Supabase. En GitHub se puede hacer desde la web con el lápiz de editar.
   Nunca pongas aquí la clave `service_role` o `secret`.
5. **GitHub Pages.** Sube a un repositorio público todos los archivos menos `base-de-datos.sql`. En Settings → Pages elige la rama `main` y la carpeta raíz. En uno o dos minutos tendrás un enlace del tipo `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
6. **Probar.** Entra desde tu iPhone, crea tu cuenta con el correo que pusiste en el paso 3 y comprueba que salen tus notas.
7. **Pasar el enlace.** Mándalo a tus amigos. Si lo abren desde WhatsApp, mejor que pulsen «Abrir en Safari». En Safari: Compartir → «Añadir a pantalla de inicio».

## Si Nico o Paula se registraron antes de ejecutar el script

Sus notas no se cargan solas. En SQL Editor:

```sql
insert into public.ratings (user_id, place_id, dish, stars, created_at)
select u.id, s.place_id, s.dish, s.stars, now() - interval '30 days'
from auth.users u join public.seed_ratings s on s.tag = 'nico'
where lower(u.email) = lower('CORREO_DE_NICO@ejemplo.com');
```

Cambia `nico` por `paula` y el correo para hacer lo mismo con Paula.

## Qué se guarda y qué no (versión demo)

- Se guarda: cuentas, perfil, zona, alergias, valoraciones (con comentario y «¿repetirías?»), seguidores y solicitudes, guardados, menús y listas, «me gusta» y listas guardadas de otros, cambios en las cartas, horarios y sitios nuevos.
- No se guarda todavía: fotos (solo se ven en el móvil que las sube) y los avisos entre personas (cada uno ve los suyos al abrir la app: nuevos seguidores y solicitudes).
- Las tablas compartidas (horarios, propuestas, denuncias) las puede escribir cualquier usuario registrado. Para una demo entre amigos vale; para la app real habrá que cerrarlo más.
- Supabase puede pausar los proyectos gratuitos si pasan días sin uso. Se reactiva desde su web.

## Administración

1. En Supabase → Table Editor → `profiles`, busca tu fila y pon `is_admin = true`. Solo hace falta una vez.
2. En la app: Perfil → rueda dentada (Ajustes) → «Entrar en modo administrador».
3. Para volver a la app normal: pestaña Administración → rueda dentada → «Salir del modo administrador».

El permiso está en la base de datos, no en un código escrito en la web, porque el código de este repositorio es público y cualquiera podría leerlo.
