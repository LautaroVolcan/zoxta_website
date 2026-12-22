# Zoxta Website — Estado del Proyecto

## Descripción general
Landing page (single-page, HTML/CSS/JS vanilla, sin build) para **ZOXTA** (Iván Romero), DJ de techno argentino basado en Barcelona. Funciona como EPK: bio, lugares donde tocó, galería, música, technical rider y booking.

La versión actual (dic 2026) reemplaza a la anterior (Cormorant Garamond + marquees). La estética está tomada de **pertdj.netlify.app** pero invertida a fondo negro.

## Archivos

```
index.html                    # Única página
styles.css                    # Todos los estilos
ZOXTA_TechnicalRider_2026.pdf # Rider descargable (el botón apunta acá). ZOXTA_TechnicalRider_EN.pdf queda como copia para links viejos. Si se rehace el rider, cambiar el nombre del archivo para evitar caché.
assets/
  img/
    zoxta-logo.svg            # Logo original vectorizado (potrace desde la captura); usado en header y como título del hero
    zoxta-logo.png            # Versión bitmap vieja (sin uso)
    hero-h.jpg / hero-v.jpg   # Posters del video del hero (horizontal / vertical)
    portrait.jpg              # Retrato del About (Fotos Presskit/02)
    g01–g10.jpg               # Galería (1600px lado largo, JPEG q80)
  video/
    hero-h.mp4                # Desktop: clip 13 (sesión en Antrax), 16s, 1280px, sin audio
    hero-v.mp4                # Mobile/portrait: clip 04 (Detroit Club), 16s, 720px, sin audio
```

Material fuente: carpeta `ZOXTA - PRESSKIT` en el Escritorio del Mac (Biografia, Clips, Fotos Presskit, Mas fotos, Logo Zoxta).
Mapeo de galería: g01=FP/05, g02=MF/05, g03=FP/13, g04=MF/09, g05=MF/12, g06=MF/02, g07=FP/15, g08=MF/06, g09=FP/08, g10=MF/14.

## Estructura

```
header.header      — fijo; transparente sobre el hero, fondo blur al scrollear (.is-scrolled)
section#home       — hero 100svh, video de fondo (JS elige hero-h o hero-v según orientación)
section#about      — 01 / ABOUT: bio + retrato B/N con órbita SVG y 3 tags
section#live       — 02 / LIVE: "PLAYED IN." filas estilo tour dates + "BOOK ZOXTA"
section#gallery    — 03 / GALLERY: mosaico fijo de 10 fotos (.p1–.p10), B/N → color en hover
section#listen     — 04 / SOUND: 2 embeds SoundCloud (Dark Pleasures Session; Groove Movement – UNFOLD Promo de Martin Campos)
section#videos     — 05 / VIDEO: 2 embeds YouTube nocookie (Antrax 199; Rolo B2B Zoxta – Guest Sessions Vol. 37)
section#rider      — 06 / TECHNICAL: igual al PDF del rider (format, players, mixer, FX, monitoring + nota)
section#booking    — 07 / CONTACT: mail grande
footer             — © ZOXTA, redes, crédito "Designed by Croscat Studio" → lautarovolcan.github.io/croscatstudio, back to top
```

## Sistema de diseño

| Token | Valor |
|---|---|
| `--bg` | `#0b0b0c` |
| `--bg-2` | `#111113` |
| `--fg` | `#ecebe8` |
| `--muted` | `#8b8c92` |
| `--line` | `rgba(236,235,232,0.12)` |

- **Space Grotesk** (500/600/700): títulos, labels, botones. Tracking muy negativo en display (-0.075em a -0.09em).
- **DM Sans** (400/500): cuerpo.
- Labels: 10px, mayúsculas, letter-spacing 0.12em, formato "01 / SECCIÓN".
- Botones: borde 1px, invierten a blanco en hover, flecha `<svg class="arr">` (no usar el carácter ↗: iOS lo muestra como emoji). Al cambiar styles.css, subir el `?v=` del link en index.html.
- `.reveal` + IntersectionObserver para fade-in al scrollear. Respeta `prefers-reduced-motion`.

## Responsive
- ≤960px: About y Listen a 1 columna.
- ≤820px: menú hamburguesa fullscreen, filas en 2 líneas, galería en mosaico de 2 columnas.
- ≤520px: hero title 27vw, se oculta el label derecho del hero.

## Links
- Instagram: `instagram.com/zoxta_`
- SoundCloud: `soundcloud.com/zoxtamusic`
- YouTube: `youtube.com/@zoxtamusic`
- Booking: `Zoxtabooking@gmail.com`
- Dominio: `zoxtadj.com` (Squarespace Domains). Archivo `CNAME` en la raíz. DNS: 4 A en @ → 185.199.108-111.153, CNAME www → lautarovolcan.github.io

## Pendientes
- [ ] Sección de fechas (tour dates) cuando haya fechas confirmadas
- [ ] Revisar si se quiere selector EN/ES
- Bio: incluye ADE 2026 (presentó UNFOLD). Played in: Lobos = Timing Club, Buenos Aires = Vox Club.
- La fuente del rider es ZOXTA_TechnicalRider_EN.pdf (rediseñado con la estética de la web; HTML fuente en `_src/rider/rider.html`, render con Chrome a A4). Si cambia, actualizar web y press kit.
- Nota: la versión vieja tenía una bio larga en español (Lobos, Timing Club, Peak System). La actual usa la bio en inglés del docx; los venues de "Played in" salen de esa bio vieja.
