# 11. SEO

Aplícalo con el plugin SEO que use el sitio (Rank Math, Yoast o SEOPress); los campos son los mismos.

## Título SEO (≤60 caracteres)

```
Barberos: recibe clientes en Louisville | AL Bookings
```

## Meta descripción (≤155 caracteres)

```
¿Eres barbero? AL Bookings te envía clientes confirmados y gestiona tu agenda. Nosotros hacemos el marketing, tú haces los cortes. Regístrate gratis.
```

## Open Graph

- **OG Title:** `Barberos: te enviamos clientes y llenamos tu agenda — AL Bookings`
- **OG Description:** `Regístrate gratis. Nosotros hacemos el marketing y gestionamos tus reservas; tú solo te dedicas a cortar. Louisville, KY.`
- **OG Image:** subir una imagen 1200×630 con el logo de AL Bookings y el titular "Tú haces los cortes. Nosotros te llenamos la agenda." (crearla con la identidad de marca; sin ella, Meta usará una captura pobre al compartir el enlace).
- **OG Type:** `website` · **OG Locale:** `es_US`

## Slug recomendado

```
https://albookings.com/barberos
```

Corto, memorable y fácil de dictar en persona o poner en un anuncio. Alternativa si se quiere geolocalizar: `/barberos-louisville`.

## Keywords objetivo

- Primarias: `trabajo para barberos louisville` · `clientes para barberos` · `barbero recibir clientes`
- Secundarias: `plataforma para barberos` · `agenda para barberos` · `marketing para barberías` · `barberos a domicilio louisville` · `como conseguir clientes barbería`

Nota honesta: esta página convertirá sobre todo tráfico de pago (Meta Ads); el SEO orgánico es un complemento a medio plazo. El H1, los H2 y la FAQ ya integran estas keywords de forma natural — no forzar más densidad.

## Schema JSON-LD (Organization)

**Ya está incluido** al final del bloque HTML (`<script type="application/ld+json">`): tipo `Organization` con nombre, URL, logo, descripción, email, teléfono, dirección (Louisville, KY, US) y perfiles `sameAs` de Instagram y Facebook. No hay que añadir nada más; si el plugin SEO ya emite un schema de Organization global, desactiva uno de los dos para no duplicar.

## Indexación

- Dejar la página **indexable** (no noindex): puede captar búsquedas orgánicas de barberos.
- Añadirla al sitemap (automático con el plugin SEO).
- No añadir enlaces de navegación desde esta landing hacia el resto del sitio (ya está así): el objetivo es conversión, no descubrimiento.
