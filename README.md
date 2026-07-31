# Ongear Studios

Web corporativa y portfolio de Ongear Studios, un estudio digital independiente ubicado en Leon, Espana.

Ongear Studios crea paginas web, aplicaciones, herramientas digitales y juegos con proposito. La web tambien funciona como punto de entrada comercial para clientes que necesitan una pagina profesional o una solucion digital a medida.

## Objetivos

- Presentar Ongear Studios como un estudio de productos digitales, no solo como un estudio de videojuegos.
- Atraer clientes que necesiten paginas web, landing pages, paneles o herramientas personalizadas.
- Mostrar productos propios y proyectos en desarrollo.
- Mantener una identidad tecnologica, sofisticada y reconocible.
- Enlazar cada producto a su web oficial sin duplicar sus landing pages.

## Direccion de marca aprobada

### Posicionamiento

> Tecnologia que convierte ideas en soluciones reales.

La marca combina productos propios y servicios para terceros. Su comunicacion debe transmitir capacidad tecnica, criterio de diseno y orientacion practica hacia problemas reales.

### Publico

- Usuarios finales.
- Autonomos.
- Pequenas empresas.
- Personas que buscan herramientas digitales.
- Clientes que necesitan una pagina web profesional.

### Estilo visual

- Tema oscuro, tecnologico y sofisticado.
- Fondo grafito con contrastes claros.
- Acentos naranja y rojo derivados del icono principal.
- Composiciones asimetricas y detalles tecnicos.
- Animaciones sutiles que aporten vida sin distraer.
- Diseno responsive para escritorio, tablet y movil.

La web utiliza las tipografias `Space Grotesk` y `DM Sans`, autoalojadas con `@fontsource`.

## Productos y proyectos

### Puntual

Producto prioritario y proximo lanzamiento. La aplicacion se encuentra en pruebas internas y el panel web ya funciona.

Puntual esta orientado a pequenas empresas de 13 paises europeos:

Espana, Alemania, Francia, Italia, Portugal, Polonia, Austria, Belgica, Dinamarca, Croacia, Finlandia, Paises Bajos y Suecia.

Funciones comunicadas:

- Fichaje de entrada y salida desde Android o web.
- Registro de pausas.
- Gestion de empleados.
- Informes de horas.
- Exportacion de registros.
- Registros con trazabilidad e integridad.
- Modo kiosco para tablets y ordenadores.
- Geolocalizacion puntual del fichaje, sin seguimiento continuo.
- Notificaciones para recordar el fichaje de salida.
- Funcionamiento offline en Android y sincronizacion posterior.
- Panel de administracion web.

Enlaces oficiales:

- Landing: <https://www.puntualpro.com/>
- Panel: <https://www.puntualpro.com/app/>

La web de Ongear Studios muestra una ficha resumida de Puntual y enlaza a estos destinos. No se crea una segunda landing.

### Farm CEO Tycoon

Juego publicado para Android.

Mensaje principal aprobado:

> Construye, gestiona y haz crecer tu propio imperio agricola.

Enlace oficial: <https://play.google.com/store/apps/details?id=com.OnGearStudio.FarmCEOTycoonIdleEmpire&utm_source=emea_Med>

### Cuanto Vale Mi PC

Herramienta web para estimar de forma sencilla el valor de un ordenador.

### Facturacion y control de gastos

Proyecto en desarrollo enfocado en facturacion legal y control de gastos para autonomos en Espana.

### Tramites de extranjeria

Proyecto en desarrollo para reunir tramites de extranjeria, guias, documentacion y una agenda de seguimiento paso a paso.

Dominio previsto: `TramitesEuropa.com`. El dominio esta disponible, pero todavia no se ha comprado ni publicado. No debe enlazarse como si fuera una web activa.

## Estado de implementacion

### Completado

- Proyecto Astro inicializado en la raiz.
- Portada corporativa creada en `src/pages/index.astro`.
- Hero con mensaje de marca, llamada a la accion e icono principal.
- Secciones de proyectos, servicios web, proximos productos, estudio y contacto.
- Tarjeta de Puntual integrada sin duplicar su landing.
- Enlaces oficiales de Puntual, Farm CEO Tycoon y Cuanto Vale Mi PC integrados.
- Capturas/miniaturas reales de productos en tarjetas de proyectos.
- Cinta animada de categorias `WEB`, `APPS`, `TOOLS` y `GAMES`.
- Movimiento suave del logo principal y de los anillos decorativos.
- Soporte responsive para movil y escritorio.
- Soporte para `prefers-reduced-motion`.
- SEO tecnico base implementado: `robots.txt`, `sitemap.xml` y datos estructurados JSON-LD.
- Archivos base de Cloudflare Pages listos: `_headers` y `_redirects`.
- Tipografias autoalojadas con `@fontsource` (sin peticiones a Google Fonts).
- Integracion opcional de Cloudflare Web Analytics via variable de entorno publica.
- Paginas legales minimas publicadas: `/aviso-legal` y `/privacidad`.
- Politica de cookies publicada en `/cookies`.
- Metadatos sociales reforzados (`og:locale` y textos alternativos para imagen social).
- Compilacion de produccion validada con `npm run build`.

### Pendiente

- Anadir paginas individuales o casos de estudio solo cuando sean necesarios.
- Anadir videos y/o microanimaciones de producto cuando haya material final.
- Revisar y completar la informacion legal de Puntual antes de publicar afirmaciones normativas.
- Definir redes sociales cuando corresponda.
- Configurar dominio y despliegue de produccion en Cloudflare Pages.
- Activar token real de analitica en Cloudflare Pages (`PUBLIC_CF_BEACON_TOKEN`).
- Incorporar formulario de contacto si el correo directo deja de ser suficiente.

## Recursos

Los recursos originales se conservan en `Recursos/`.

Los recursos utilizados por la web se sirven desde `public/recursos/`:

- `public/recursos/ongearstudios-icono.png`: icono corporativo.
- `public/recursos/ongear-hero.png`: version optimizada (transparente) para el hero principal.
- `public/recursos/puntual-graphic.png`: grafico de Puntual.
- `public/recursos/puntual-icono.png`: icono de la aplicacion Puntual.
- `public/recursos/farm-ceo-tycoon-cover.png`: miniatura de Farm CEO Tycoon.
- `public/recursos/cuantovalemipc.png`: captura para la tarjeta de Cuanto Vale Mi PC.
- `public/icono-grande.png`: icono corporativo usado para favicon.
- `public/robots.txt`: reglas de rastreo para buscadores.
- `public/sitemap.xml`: mapa del sitio para indexacion.
- `public/_headers`: cabeceras de seguridad y politica CSP para Cloudflare Pages.
- `public/_redirects`: redirecciones canonicas para Cloudflare Pages.
- `.env.example`: variables de entorno del proyecto (incluye `PUBLIC_CF_BEACON_TOKEN`).

## Estructura actual

```text
/
|- Recursos/
|  |- ongearstudios_icono.png
|  |- puntual_graphic.png
|  |- puntual_icono.png
|  `- cuantovalemipc.png
|- public/
|  |- recursos/
|  |  |- ongearstudios-icono.png
|  |  |- ongear-hero.png
|  |  |- puntual-graphic.png
|  |  |- puntual-icono.png
|  |  |- farm-ceo-tycoon-cover.png
|  |  `- cuantovalemipc.png
|  |- _headers
|  |- _redirects
|  |- robots.txt
|  |- sitemap.xml
|  `- icono-grande.png
|- src/
|  |- pages/
|  |  |- index.astro
|  |  |- aviso-legal.astro
|  |  |- cookies.astro
|  |  `- privacidad.astro
|  `- styles/
|     `- fonts.css
|- package.json
|- .env.example
`- README.md
```

## Despliegue en Cloudflare Pages (checklist rapido)

1. Crear proyecto en Cloudflare Pages conectado al repositorio de GitHub.
2. Configurar build:
	- Build command: `npm run build`
	- Build output directory: `dist`
3. En Variables de entorno (Production/Preview), definir si quieres analitica:
	- `PUBLIC_CF_BEACON_TOKEN=<tu_token_publico>`
4. Verificar en el deploy que se publican `robots.txt`, `sitemap.xml`, `_headers` y `_redirects`.
5. Apuntar el dominio y activar HTTPS.

Si `PUBLIC_CF_BEACON_TOKEN` queda vacio, la web no inyecta ningun script de analitica.

## Desarrollo local

Instalar dependencias:

```sh
npm install
```

Iniciar el servidor de desarrollo:

```sh
npm run dev
```

La web queda disponible en <http://localhost:4321>.

Crear una compilacion de produccion:

```sh
npm run build
```

Previsualizar la compilacion:

```sh
npm run preview
```

## Flujo de trabajo acordado

Antes de crear una nueva pagina o cambiar la direccion de un producto:

1. Definir el objetivo y la informacion necesaria.
2. Presentar la estructura y los textos propuestos.
3. Esperar la aprobacion explicita.
4. Implementar el cambio.
5. Ejecutar una validacion enfocada, normalmente `npm run build`.

No crear landing pages duplicadas cuando el producto ya tenga una web oficial.

## Contacto

- Correo: `studios.ongear@gmail.com`
- Ubicacion: Leon, Espana
- Estado legal: Ongear Studios aun no esta constituida legalmente.

La web no debe presentar la marca como una entidad legal constituida ni afirmar que un producto esta disponible comercialmente si todavia se encuentra en desarrollo o pruebas internas.

## Workspace multi-raiz

El workspace se llama **Ongear Studios** y esta definido en `Ongear Studios.code-workspace`. Incluye estos proyectos:

| Proyecto | Ruta | Tecnologia | Estado |
| --- | --- | --- | --- |
| Ongear Studios | `D:\WEB\Ongear_Studios` | Astro | Web corporativa en desarrollo |
| Puntual | `D:\APPS\CONTROL HORARIO` | Flutter, Dart, Supabase | App Android en pruebas internas; panel web activo |
| Farm CEO Tycoon | `D:\Proyectos\MYSTORE_v2` | Unity, C# | Juego Android publicado |
| Cuanto Vale Mi PC | `D:\WEB\Tasador Componentes` | Next.js, React | Herramienta web activa |
| Tramites de Extranjeria | `D:\WEB\Tramites_Extranjeria` | Astro, React, Supabase | Proyecto en desarrollo |

Cada proyecto mantiene su propio codigo, dependencias, comandos y documentacion. La web corporativa solo presenta y enlaza los productos; no comparte implementacion con ellos.
