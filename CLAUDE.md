# Zoxta Website — Estado del Proyecto

## Descripción general
Sitio web de una página (single-page) para **Zoxta**, DJ de música electrónica basado en Barcelona. El sitio funciona como EPK (Electronic Press Kit) digital: bio, música, videos, galería de fotos, fechas, technical rider y contacto para bookings.

## Archivos del proyecto

```
ZOXTA_WEBSITE/
├── index.html          # Única página HTML
├── styles.css          # Todos los estilos (sin frameworks)
├── CLAUDE.md           # Este archivo
└── images/
    ├── hero.jpg        # Foto aérea B&W para la sección hero (lucasmondino.ph-57.jpg)
    └── gallery/
        ├── g1.jpg      # DJ solo en Pioneer DJ, neon azul (lucasmondino.ph-2.jpg)
        ├── g2.jpg      # Dos personas, luz naranja/roja (IMG_9821.jpeg)
        ├── g3.jpg      # DJ B&W con público de fondo (lucasmondino.ph-46.jpg)
        ├── g4.jpg      # Dos DJs en booth con stickers y neon (moonki 37 de 91.jpg)
        ├── g5.jpg      # Dos DJs con "ZOXTA" proyectado en pantalla (peak 83 de 128.jpg)
        └── g6.jpg      # DJ en COLO Equipos con pantallas LED (ZOXTA PRESSKIT(1).jpg)
```

Las fotos fuente originales están en:
`C:\Users\lauta\Desktop\ZOXTA_MEDIA\PRESSKIT CONTENIDO\`

## Arquitectura del HTML

Una sola página con scroll. La estructura de secciones es:

```
<nav>            — Sticky, z-index 100
<section#home>   — Hero: imagen full-width (310px alto)
<div.marquee>    — Marquee animado "Zoxta —"
<section#bio>    — Bio (placeholder de texto por completar)
<div.marquee>
<section#music>  — Dos iframes de SoundCloud embebidos
<div.marquee>
<section#videos> — Dos iframes de video (sin src aún)
<div.marquee>
<section#gallery>— Grilla 3×2 de fotos (aspect-ratio 1:1)
<div.marquee>
<section#events> — Próximas fechas (botón sin link real aún)
<div.marquee>
<section#rider>  — Technical rider + botón de descarga PDF
<div.marquee>
<section#contact>— Formulario de contacto + email directo
<footer>
```

## Sistema de diseño

### Paleta de colores
| Token | Valor | Uso |
|-------|-------|-----|
| Fondo principal | `#0a0a0a` | Body, nav, contacto |
| Fondo alt 1 | `#090909` | Secciones pares |
| Fondo alt 2 | `#111` / `#0e0e0e` / `#121212` | Tarjetas, grillas |
| Fondo footer | `#080808` | Footer |
| Texto principal | `#e8e4de` | Headings, body |
| Texto muted | `rgba(232,228,222,0.55)` | Cuerpo de texto |
| Texto muy muted | `rgba(232,228,222,0.3–0.45)` | Labels, subtextos |
| Acento | `#5bbec8` | Links de email hover, subtítulos de contacto/events |
| Bordes | `rgba(232,228,222,0.08–0.12)` | Separadores finos 0.5px |

### Tipografía
- **Cormorant Garamond** (300, 400, 600) — Headings, logo, títulos de sección
- **Inter** (300, 400, 500) — Cuerpo, navegación, labels

### Convenciones CSS
- Todos los estilos bajo `.night-root` con prefijo `.n-`
- Sin framework CSS — todo vanilla
- Box-sizing border-box en todo
- Bordes decorativos siempre de `0.5px`
- `letter-spacing` alto en textos en mayúscula (0.15em–0.3em)
- Transiciones suaves: `0.2s–0.4s`

## Secciones en detalle

### Hero (`#home`)
- Altura: **310px** desktop / **130px** mobile
- Imagen: `images/hero.jpg` — foto aérea B&W de sesión de DJ
- `object-fit: cover`, `object-position: center center`

### Marquees
- Texto animado "Zoxta —" en bucle infinito (18s)
- Hay 6 marquees, uno entre cada sección
- Clase `.accent` alterna la opacidad del texto

### Bio (`#bio`)
- Actualmente tiene texto placeholder (Lorem ipsum) — **pendiente de contenido real**

### Music (`#music`)
- Dos iframes de SoundCloud embebidos:
  - Playlist "Recreo": `soundcloud.com/zoxtamusic/sets/recreo`
  - Playlist "Lets Rise": `soundcloud.com/zoxtamusic/sets/lets-rise`
- Grid 2 columnas → 1 columna en mobile

### Videos (`#videos`)
- Dos iframes con `src=""` vacío — **pendiente de links de video**
- Aspect ratio 16:9 con `object-fit`

### Gallery (`#gallery`)
- Grid 3×2 → 2×3 en mobile (≤700px)
- `aspect-ratio: 1/1`, `object-fit: cover`
- Fade-in al cargar: `opacity: 0` por defecto, `opacity: 1` cuando `src` no está vacío
- 6 fotos cargadas de sesiones en vivo

### Events (`#events`)
- Botón "VER FECHAS & ENTRADAS" apunta a `href="#"` — **pendiente de link real**
- Texto duplicado "Próximas Fechas" (eyebrow + título)

### Rider (`#rider`)
- Equipamiento requerido: Pioneer CDJ-3000 (x2 o x3) + Pioneer DJM-V10
- Botón "DOWNLOAD RIDER (PDF)" apunta a `href="#"` — **pendiente del PDF real**

### Contact (`#contact`)
- Formulario: Nombre, Email, Mensaje + botón "Enviar Mensaje" (sin backend aún)
- Email directo: `Zoxtabooking@gmail.com`
- Ubicación: Based in Barcelona

### Footer
- 3 columnas → 1 columna en mobile
- Links de navegación secundaria
- Redes: Instagram (`instagram.com/zoxta_?`), Soundcloud
- Copyright: © 2026 Lautaro Ferrandi (`lautaroferrandi.com`)

## Navegación
- Desktop: links horizontales en nav sticky
- Mobile (≤768px): hamburger menu con overlay fullscreen
  - Animación de apertura/cierre en JS vanilla (classList toggle `is-open`)
  - Se cierra al hacer click en cualquier link

## Responsivo
| Breakpoint | Cambios |
|------------|---------|
| ≤768px | Nav → hamburger, hero 130px, secciones padding reducido, footer 1 col, rider 1 col |
| ≤700px | Gallery 2 col, music 1 col, videos 1 col, contact 1 col |

## Pendientes / TODOs
- [ ] Texto real de Bio
- [ ] Links reales de Videos (YouTube/Vimeo)
- [ ] Link real de Events (RA, Dice, etc.)
- [ ] PDF del Technical Rider para descargar
- [ ] Backend o servicio para el formulario de contacto (Formspree, EmailJS, etc.)
- [ ] El link de email en el footer apunta a `Zoxtabooking@gmail.com` sin `mailto:` — corregir
- [ ] Favicon: actualmente es un SVG inline de círculo negro (minimal)

## Links externos activos
- SoundCloud: `soundcloud.com/zoxtamusic`
- Instagram: `instagram.com/zoxta_?`
- SoundCloud directo: `on.soundcloud.com/kUHrWcp22cVeeVpt9c`
- Portfolio del desarrollador: `lautaroferrandi.com`
- Email booking: `Zoxtabooking@gmail.com`
