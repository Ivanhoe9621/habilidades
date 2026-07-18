# AL Bookings LLC — Landing de reclutamiento de barberos

Entrega completa de la landing page de captación de barberos para albookings.com.
Objetivo único de la página: **que el barbero complete el formulario de registro** (sin precios, sin venta, sin cobros).

## Contenido de la entrega

| # | Apartado | Archivo |
|---|----------|---------|
| 1–2 | Arquitectura y wireframe | [`01-arquitectura-wireframe.md`](01-arquitectura-wireframe.md) |
| 3–4 | Diseño visual y copywriting completo | [`02-diseno-copywriting.md`](02-diseno-copywriting.md) |
| 5–8 | HTML + CSS + JS + shortcode Fluent Forms | [`landing-barberos-gutenberg.html`](landing-barberos-gutenberg.html) |
| — | Vista previa local (abrir en navegador) | [`preview.html`](preview.html) |
| 9 | Configuración completa de Fluent Forms | [`03-fluent-forms.md`](03-fluent-forms.md) |
| 10 | Configuración completa de FluentSMTP | [`04-fluentsmtp.md`](04-fluentsmtp.md) |
| 11 | SEO (title, meta, OG, slug, keywords, JSON-LD) | [`05-seo.md`](05-seo.md) |
| 12–13 | Accesibilidad y rendimiento | [`06-accesibilidad-rendimiento.md`](06-accesibilidad-rendimiento.md) |
| 14 | Instalación paso a paso en WordPress | [`07-instalacion-wordpress.md`](07-instalacion-wordpress.md) |

## Resumen técnico

- **Un solo bloque de HTML personalizado** de Gutenberg: `landing-barberos-gutenberg.html` contiene CSS, HTML semántico, JS mínimo y el shortcode `[fluentform id="123"]` inline. Sin Elementor, sin Divi, sin frameworks.
- **Única dependencia externa:** Google Fonts (Inter), con `preconnect` y `display=swap`.
- Todos los estilos van con prefijo `alb-` y las variables CSS están scoped a `.alb-landing` para no chocar con el tema Kadence.
- El CSS ya incluye estilos para el markup nativo de Fluent Forms (`.ff-el-form-control`, `.ff-btn-submit`, etc.), así que el formulario hereda el diseño premium sin tocar el plugin.
- Los testimonios están **claramente marcados como contenido de ejemplo** (en el HTML y en la propia página) y deben sustituirse por reales.
- Los registros llegan por email a **ah5.5level@gmail.com** vía Fluent Forms + FluentSMTP (ver docs 03 y 04).

## Antes de publicar (checklist rápido)

1. Crear el formulario en Fluent Forms según `03-fluent-forms.md` y **sustituir `123` por el ID real** en el bloque HTML.
2. Configurar FluentSMTP según `04-fluentsmtp.md` y enviar un registro de prueba.
3. Crear las páginas `/politica-de-privacidad` y `/terminos-y-condiciones` (el footer enlaza a ellas).
4. Aplicar el SEO de `05-seo.md` (slug `/barberos`).
5. Sustituir los testimonios de ejemplo cuando existan reales.
