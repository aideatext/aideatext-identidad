# Identidad gráfica de AIdeaText

Guía y recursos comunes para **todas** las páginas de AIdeaText. Cualquier
desarrollo nuevo (persona o agente de IA) debe leer este archivo antes de
diseñar una pantalla.

- **Fuente de verdad del diseño:** la portada https://aideatext.ai
  (repo `aideatext/aideatext-landing`, `web/public/css/portada.css`).
- **Esta guía en línea:** https://github.com/aideatext/aideatext-identidad/blob/main/IDENTIDAD.md
- **Recursos en línea (CDN):** `https://cdn.jsdelivr.net/gh/aideatext/aideatext-identidad@v1/<ruta>`

## 1. Reglas en una línea

1. Fondo **papel cálido** `#fbf8f3`, nunca blanco puro. Texto **tinta** `#16202b`, nunca negro puro.
2. Titulares en **Fraunces**, texto en **IBM Plex Sans**, código y datos en **IBM Plex Mono**. Ninguna otra letra: en el CSS se escribe siempre `var(--ait-serif)`, `var(--ait-sans)` o `var(--ait-mono)`, nunca el nombre de una fuente.
3. Cabecera: **logotipo AIdeaText + sello NVIDIA Inception**, a la misma altura, a la izquierda; después el nombre del producto.
4. Dos iconos, según el tamaño:
   - **Icono de pestaña** (favicon, 16–32 px): **la marca** (anillo + círculo rojo + dos azules) de `iconos/`. A ese tamaño las letras no se leen.
   - **Icono de producto** (directorios y tiendas de apps, plugins, avatares; 512 px o más): **el logotipo completo, con letras, tal cual**: `logos/logo-aideatext-512.png`. No se recorta ni se redibuja.
5. Colores de acción: **azul** `#0b7ec5` (principal) y **rojo** `#ae0025` (secundaria o destacada). Son los dos colores del logotipo.

## 2. Tipografía

| Uso | Letra | Pesos | Variable CSS |
|---|---|---|---|
| Titulares (h1, h2, h3, nombre del producto) | Fraunces Variable | 600 (rango 100–900) | `--ait-serif` |
| Texto, botones, menús | IBM Plex Sans | 400 y 600 | `--ait-sans` |
| Código, cifras, etiquetas en mayúsculas | IBM Plex Mono | 500 | `--ait-mono` |

- Titulares: `line-height: 1.12`, `letter-spacing: -0.012em`.
- Texto: `line-height: 1.6`, ancho máximo de párrafo `39rem` (`--ait-lectura`).
- Etiquetas: Mono 500, `0.72rem`, mayúsculas, `letter-spacing: 0.1em` (clase `.ait-etiqueta`).
- Las fuentes se sirven **desde nuestro dominio o este repo**, no desde Google Fonts. Licencias en `fuentes/` (SIL OFL).

## 3. Colores

| Nombre | Hex | Uso |
|---|---|---|
| papel | `#fbf8f3` | fondo de página |
| panel | `#f2eee6` | tarjetas, pie, campos |
| lienzo | `#101924` | bloques oscuros (héroe, figuras) |
| tinta | `#16202b` | texto principal (15,5:1) |
| tinta-suave | `#4e5a68` | texto secundario (6,6:1, AA) |
| azul | `#0b7ec5` | marca, botón principal |
| azul-hondo | `#0a5c92` | enlaces, hover |
| azul-claro | `#5aa9e6` | acentos sobre fondo oscuro |
| rojo | `#ae0025` | marca, botón destacado («Gracias») |
| borde | `#e5dfd4` | filetes y bordes |

Todas están como variables `--ait-*` en `css/aideatext.css`.

## 4. Logotipos e iconos

| Archivo | Para qué |
|---|---|
| `logos/logo-aideatext.png` (156 px) | cabecera de cualquier página |
| `logos/logo-aideatext-300.png` | impresos, presentaciones |
| `logos/logo-aideatext-512.png` | icono de producto: directorio de plugins de Claude, tiendas de apps, avatares (§1, regla 4) |
| `logos/nvidia-inception-color.svg` | sello NVIDIA Inception, siempre junto al logotipo |
| `iconos/favicon.svg` | icono de pestaña (declarar primero) |
| `iconos/favicon.ico` | en la raíz del sitio, declarado como `alternate icon` |
| `iconos/apple-touch-icon.png` (180 px) | iOS |
| `iconos/icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | manifest (Android, instalar como app) |
| `iconos/site.webmanifest.ejemplo` | plantilla del manifest |

Bloque `<head>` estándar:

```html
<meta name="theme-color" content="#fbf8f3" />
<link rel="icon" href="/favicon.svg" type="image/svg+xml" />
<link rel="alternate icon" href="/favicon.ico" sizes="any" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
<link rel="manifest" href="/site.webmanifest" />
```

**Sello NVIDIA:** debe acompañar siempre al logotipo de AIdeaText en la
cabecera, con el mismo alto. En el pie, el aviso: «NVIDIA, the NVIDIA logo
and NVIDIA Inception are trademarks and/or registered trademarks of NVIDIA
Corporation in the U.S. and other countries.» Va **después** del aviso legal
de AIdeaText (§9).

## 5. Cabecera

```
[logo AIdeaText] [sello NVIDIA] │ Nombre del producto          …idioma · acciones
                                │ lema corto en tinta-suave
```

- Fondo papel, filete inferior `--ait-borde`.
- Logotipo y sello al mismo alto (`--ait-logo`, de 44 a 52 px).
- El logotipo enlaza a https://aideatext.ai.
- Nombre del producto en Fraunces 600; el lema en Plex Sans 0,78 rem.
- En teléfono (< 640 px) se ocultan el sello y el lema; nunca el logotipo.
- Marcado y clases: ver `ejemplos/cabecera.html`.

## 6. Cómo usarlo en un proyecto

**A. En línea (lo más simple):**

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/aideatext/aideatext-identidad@v1/css/aideatext.css" />
```

y las imágenes desde `https://cdn.jsdelivr.net/gh/aideatext/aideatext-identidad@v1/logos/...`.

**B. Copiado al sitio** (obligatorio si la CSP es `default-src 'self'`, o para no depender de un tercero):

```bash
git clone https://github.com/aideatext/aideatext-identidad
aideatext-identidad/scripts/instalar.sh ruta/a/carpeta/publica
```

Deja iconos en la raíz, logos en `/img/`, fuentes en `/fonts/` y `/css/aideatext.css`.

**Tailwind:** mapea los colores a las variables (`papel: 'var(--ait-papel)'`, etc.) y
`fontFamily: { serif: 'var(--ait-serif)', sans: 'var(--ait-sans)', mono: 'var(--ait-mono)' }`.

## 7. Versiones

Las páginas cargan `@v1`. Un cambio que rompa algo (renombrar variables o
archivos) sube a `v2`; arreglos compatibles mueven la etiqueta `v1`.

## 8. Sitios que usan esta identidad

| Sitio | Repo |
|---|---|
| https://aideatext.ai | aideatext/aideatext-landing |
| https://context.aideatext.ai | aideatext/conText-HackTheAndes |
| https://aidesk.aideatext.ai | aideatext/aideatext-desk |
| https://ssa.aideatext.ai | aideatext/simulation-strategy-agents |
| https://cnpie-2027.aideatext.ai y https://concursa.aideatext.ai | aideatext/aideatext-con-curso |

## 9. Pie de página (obligatorio en toda página pública)

El pie lleva, en este orden y nada más:

1. **Aviso legal de AIdeaText**, literal:

   > AIdeaText es una marca registrada en Ciudad de México, México, y gestionada
   > por la empresa ETAITE SAS. Nicolás San Juan 806, Narvarte Poniente, Benito
   > Juárez, C.P. 03020. Contacto: first.contact@aideatext.ai. Teléfono: +52 55 9387 4260.

   El correo y el teléfono van como enlaces (`mailto:` y `tel:+525593874260`).
2. **Aviso de marca de NVIDIA** (§4), debajo.

Reglas:

- **Sin redundancias.** Lo que ya está en la cabecera («Quiénes somos»,
  «Gracias», el nombre del producto) no se repite en el pie.
- Fondo panel, filete superior `--ait-borde`, texto `--ait-tinta-suave` a
  0,78 rem. Contraste mínimo 4,5:1: no se atenúa con opacidad.
- Marcado y clases: `.ait-pie` en `css/aideatext.css`; ejemplo en
  `ejemplos/pie.html`.

## 10. Voz

- Se dice lo que el producto **hace**, en positivo. Se evita construir los
  mensajes con «no» («no guardamos» → «se borra al terminar»; «no es oficial»
  → «herramienta independiente»).
- Al docente se le habla de usted.

## 11. Logotipos en videos

Se aplica a reels, demostraciones y videotutoriales.

1. **Apertura y cierre.** El primer cuadro y el último llevan el logotipo de
   AIdeaText y el sello NVIDIA Inception juntos, en ese orden y con la misma altura.
2. **Aviso de NVIDIA.** Donde aparece el sello aparece el aviso del §4, legible y
   durante todo el tiempo que el sello esté en pantalla. Mínimo 3 segundos.
3. **Fondo papel** `#fbf8f3`. El sello se usa tal cual, sin recortar, recolorear
   ni animar sus partes. Los dos logotipos entran y salen juntos, con un fundido lento.
4. **Archivos:** `logos/logo-aideatext-512.png` y `logos/nvidia-inception-color.svg`.
5. **Dos formatos**, compuestos por separado; ninguno es un recorte del otro:

| | Vertical | Horizontal |
|---|---|---|
| Tamaño | 1080 × 1920 | 1920 × 1080 |
| Altura de los logotipos | 190 px | 170 px |
| Titular (Fraunces 650) | 92 px | 92 px |
| Aviso de NVIDIA (Plex Sans 400, tinta-suave) | 25 px, a 21 % del borde inferior | 24 px, a 4 % del borde inferior |

   En vertical el aviso va más arriba porque los botones y textos de las redes
   sociales tapan la parte baja de la pantalla.
6. **Idioma:** los textos en pantalla se hacen primero en inglés.
7. **Cierre:** termina con la invitación a escribir a first.contact@aideatext.ai.
8. **Datos de demostración:** si se ven cuentas o textos de ejemplo, no se
   presentan como estudiantes reales.

## 12. Ilustraciones e imagen para compartir

Desde el 1 de enero de 2027 la imagen principal muestra **a las personas**, no
la herramienta: la profesora escucha a su estudiante explicar su trabajo. El
porqué está en [GUIA_VOZ_AIDEATEXT.md](GUIA_VOZ_AIDEATEXT.md), apartado 0.

| Archivo | Para qué |
|---|---|
| `ilustraciones/conversacion-ancha.webp` (1920 × 1080) | fondos con texto a la izquierda |
| `ilustraciones/conversacion-centrada.webp` (1920 × 1080) | teléfonos, láminas, publicaciones |
| `ilustraciones/compartir-{en,es,fr,pt}.png` (1200 × 630) | la imagen que aparece al compartir un enlace |

1. Los grafos van en segundo plano o donde se explica el método.
2. Son personajes ilustrados: no se presentan como clientes ni como personas reales.
3. El texto no se escribe sobre la escena: va a un lado, o sobre un fundido a
   `lienzo`. Contraste mínimo 4,5:1.
4. No se reduce a 256 colores: cambia el verde del sello de NVIDIA.
5. La imagen para compartir lleva la promesa, la pregunta de 2027, los dos
   logotipos y la dirección, en ese orden de importancia.
