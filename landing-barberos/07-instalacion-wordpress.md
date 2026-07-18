# 14. Instalación paso a paso en WordPress

Tiempo estimado total: 30–45 minutos. Orden recomendado: primero el formulario, luego la página.

## Paso 1 — Instalar los plugins (si no están)

`Plugins → Añadir nuevo`: instala y activa **Fluent Forms** y **FluentSMTP** (ambos gratuitos del repositorio oficial de WordPress.org).

## Paso 2 — Crear el formulario

Sigue `03-fluent-forms.md` al completo: campos, mensaje de éxito, las dos notificaciones de email, honeypot y reCAPTCHA v3. Al terminar, **anota el ID del formulario** (aparece en la lista de Fluent Forms, columna ID, o en el propio shortcode que te muestra el plugin).

## Paso 3 — Configurar FluentSMTP

Sigue `04-fluentsmtp.md`: conexión SMTP de Gmail con contraseña de aplicación, Force From Email, y **envía el email de prueba** antes de continuar.

## Paso 4 — Crear la página

1. `Páginas → Añadir nueva`. Título: **Barberos** (el H1 visible ya va dentro del bloque; este título es interno/SEO).
2. En el lateral, **Enlace permanente → barberos** (slug final: `albookings.com/barberos`).
3. Con el tema Kadence, en el panel lateral de la página: **Kadence → Diseño de página**: Content Style "Sin contenedor / ancho completo", y **desactiva Título de página, Cabecera y Pie** si quieres una landing 100% limpia (recomendado: desactivar al menos el título de página; mantener cabecera/pie del sitio es opcional — menos fugas si se ocultan).

## Paso 5 — Pegar el bloque HTML

1. En el editor, añade un bloque **"HTML personalizado"** (`/html`).
2. Abre `landing-barberos-gutenberg.html`, copia **todo** el archivo y pégalo dentro del bloque.
3. Dentro del texto pegado, busca `[fluentform id="123"]` y **cambia `123` por el ID real** del Paso 2.
4. Pulsa "Vista previa" del bloque o de la página: debes ver la landing completa con el formulario ya renderizado.

> Si el formulario apareciera como texto plano `[fluentform id="X"]` (según tema/configuración, poco habitual): borra esa línea del bloque HTML, divide el contenido en dos bloques HTML (antes y después del formulario) y coloca entre ambos un bloque **"Shortcode"** de Gutenberg con `[fluentform id="X"]`. El diseño no cambia: el CSS estiliza el formulario igual, pues la tarjeta blanca (`.alb-form-card`) queda en el bloque anterior — en ese caso mueve también el cierre `</div>` de la tarjeta al bloque posterior.

## Paso 6 — SEO

Con Rank Math/Yoast en la propia página: pega el Título SEO, la meta descripción y los datos Open Graph de `05-seo.md`. Sube la imagen OG 1200×630 cuando esté creada.

## Paso 7 — Páginas legales

Crea (o verifica que existen) `/politica-de-privacidad` y `/terminos-y-condiciones`; el footer de la landing enlaza a esas rutas. Si usan otro slug, edita los dos `href` del footer en el bloque HTML.

## Paso 8 — Publicar y probar (no saltarse)

1. Publica la página y ábrela en **móvil real**, tablet y desktop.
2. Prueba los 4 CTAs: todos deben hacer scroll suave hasta el formulario; en móvil, la barra inferior fija debe ocultarse al llegar al formulario.
3. Abre y cierra varias preguntas del FAQ (al abrir una se cierran las demás).
4. Haz el **test end-to-end del formulario** de `04-fluentsmtp.md` §10.4 (envío real + verificación de los 2 emails + entrada en Fluent Forms).
5. Pasa PageSpeed Insights y verifica 90+ móvil (ver doc 06).

## Paso 9 — Medición (para las campañas de Meta)

El píxel de Meta ya está en todo el sitio vía PixelYourSite. Para medir registros como conversión: usa la página de gracias `/gracias-barbero` (doc 03 §9.3) como evento de conversión, o configura en PixelYourSite un evento sobre el envío del formulario. Etiqueta las URLs de los anuncios con UTM (`?utm_source=meta&utm_campaign=barberos`) para distinguir campañas en las estadísticas.

## Mantenimiento

- Sustituir los testimonios de ejemplo por reales en cuanto existan (buscar "Testimonio de ejemplo" en el bloque).
- Revisar `Fluent Forms → Entries` a diario los primeros días: cada entrada es un barbero esperando llamada.
- Si se cambia el email de destino, solo hay que editarlo en la notificación de Fluent Forms (no en FluentSMTP).
