# OPINIONES GRAU

Sitio web responsive en español, portugués e inglés. Incluye registro con nombre de usuario y contraseña, perfil editable, opiniones públicas y chat global en tiempo real.

## 1. Crear el backend
1. Crea un proyecto en https://supabase.com/.
2. En **Authentication > Providers > Email**, deja Email habilitado.
3. En **Authentication > Settings**, desactiva **Confirm email**. Esta versión usa un correo interno derivado del nombre de usuario para que la interfaz solo solicite usuario y contraseña. No se envían correos a ese alias.
4. Abre **SQL Editor**, pega y ejecuta todo `schema.sql`.
5. En **Project Settings > API**, copia Project URL y la clave `anon` / `publishable` (nunca la `service_role`).

## 2. Configurar el sitio
Edita `config.js`:
```js
export const SUPABASE_URL = "https://TU-PROYECTO.supabase.co";
export const SUPABASE_ANON_KEY = "TU_CLAVE_ANON_PUBLICA";
```

## 3. Publicar
Sube todos los archivos y la carpeta `assets` a la raíz de un repositorio GitHub. Puedes publicarlo con GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)). También funciona en Netlify o Vercel.

Importante: abre la web mediante un servidor HTTPS (GitHub Pages, Netlify, etc.). No abras `index.html` como archivo local `file://`, porque los módulos JavaScript pueden ser bloqueados por el navegador.

## 4. Seguridad y moderación
- La clave `anon` es pública y está diseñada para usarse en el navegador; las políticas RLS limitan qué puede hacer cada cuenta.
- Nunca publiques `service_role` ni contraseñas.
- Cada cuenta necesita un nombre único y contraseña de al menos 8 caracteres.
- La comunidad es pública: cualquier visitante puede leer opiniones, perfiles públicos y mensajes.
- Los usuarios solo pueden borrar sus propias opiniones. El chat no incluye borrado desde la interfaz.
- Antes de abrirlo a todo el público, añade moderación (bloqueo de usuarios, reporte de contenido, límites anti-spam y reglas de comunidad). El chat debe vigilarse para evitar abuso.

## Notas
- El contador de miembros es un indicador de conexión básico, no un recuento exacto de usuarios registrados.
- La traducción cubre los textos principales de la interfaz; el contenido escrito por usuarios no se traduce automáticamente.
- El widget usa la tercera imagen de referencia como recurso visual. `assets/hero.jpg` usa la primera imagen enviada como fondo.
