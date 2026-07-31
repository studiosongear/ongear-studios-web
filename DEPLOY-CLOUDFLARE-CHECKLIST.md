# Deploy Cloudflare Checklist

Checklist rapido para publicar `ongearstudios.com` en Cloudflare Pages.

## 1. Proyecto en Cloudflare Pages

- Crear proyecto nuevo conectado al repositorio de GitHub.
- Framework preset: `Astro` (o `None`, con comandos manuales).
- Build command: `npm run build`
- Build output directory: `dist`
- Node.js: 22.x

## 2. Variables de entorno

Definir en **Production** y **Preview**:

- `PUBLIC_CF_BEACON_TOKEN` (opcional)

Si se deja vacio, la web no inyecta analitica.

## 3. Verificaciones de archivos tecnicos

Comprobar que en el deploy aparecen:

- `/_headers`
- `/_redirects`
- `/robots.txt`
- `/sitemap.xml`

## 4. Dominio y HTTPS

- Conectar `www.ongearstudios.com` al proyecto.
- Redirigir apex a `www` con **Redirect Rules** de Cloudflare (en `_redirects` solo se permiten destinos relativos en este flujo de deploy).
- Verificar certificado TLS activo.

## 5. Pruebas finales

- Home carga sin errores.
- Rutas legales accesibles:
  - `/aviso-legal`
  - `/privacidad`
  - `/cookies`
- Metadatos sociales correctos (OG/Twitter).
- Build local en verde: `npm run build`.

## 6. Publicacion

- Aprobar deploy a production desde Cloudflare Pages.
- Comprobar analitica (solo si hay token configurado).
