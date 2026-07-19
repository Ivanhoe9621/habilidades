# 🚀 HANDOFF DE INSTALACIÓN — Landing de barberos (AL Bookings)

> **Para el Claude que ejecuta esto:** este documento es una orden de trabajo completa y autónoma. El diseño y los textos YA están aprobados por el dueño — no rediseñes ni reescribas nada, solo **instala** lo que aquí se describe en el WordPress de albookings.com usando la extensión de Claude en Chrome. Trabaja en **borrador**, muestra vista previa y **publica solo con el OK explícito del usuario**.

---

## 0. Contexto en 30 segundos

- **Empresa:** AL Bookings LLC (albookings.com) — WordPress + tema **Kadence** + **Gutenberg**.
- **Qué se instala:** una landing de **reclutamiento de barberos**. Objetivo único: que el barbero **rellene el formulario de registro**. Sin precios, sin venta, sin cobros.
- **Stack de la landing:** un único bloque **HTML personalizado** de Gutenberg (trae su propio CSS + JS) + un formulario de **Fluent Forms** + envío de correos con **FluentSMTP**. No se usa Elementor ni Divi.
- **Los registros deben llegar por email a:** `ah5.5level@gmail.com`.
- **Antes de empezar:** carga la skill `al-bookings-landing` (trae marca, tono y el flujo de wp-admin) y las herramientas `mcp__Claude_in_Chrome__*`. Si la extensión de Chrome no está conectada, pide al usuario que la active; no intentes otra vía. Nunca pidas contraseñas por chat: si wp-admin pide login, que inicie sesión el usuario.

## El código fuente (lo que hay que pegar)

Todo el marcado vive en el repositorio, rama `claude/al-bookings-barber-landing-y2bj7j`:

```
landing-barberos/landing-barberos-gutenberg.html   ← ESTE es el bloque a pegar (CSS+HTML+JS+shortcode)
landing-barberos/03-fluent-forms.md                ← spec del formulario (resumida abajo)
landing-barberos/04-fluentsmtp.md                  ← config SMTP (resumida abajo)
landing-barberos/05-seo.md                         ← SEO (resumido abajo)
```

Si tienes acceso al repo, abre `landing-barberos-gutenberg.html` y usa su contenido **íntegro**. Si NO tienes el repo, pídele al usuario que te pegue el contenido de ese archivo (empieza con un comentario `<!-- AL BOOKINGS LLC — LANDING DE RECLUTAMIENTO DE BARBEROS -->` y termina con un `<script>` de JS). No lo reescribas de memoria.

---

## ORDEN DE EJECUCIÓN

Haz los pasos **en este orden**. El formulario debe existir antes que la página, porque necesitas su **ID** para el bloque HTML.

---

## PASO 1 — Comprobar plugins

En `wp-admin → Plugins`, confirma que están **instalados y activos**:

- **Fluent Forms** (`Contact Form – Fluent Forms`)
- **FluentSMTP**

Si falta alguno, instálalo desde el repositorio oficial de WordPress.org y actívalo. (El usuario ya autorizó instalar/configurar estos dos plugins para este trabajo.)

---

## PASO 2 — Crear el formulario en Fluent Forms

`Fluent Forms → Nuevo formulario → Formulario en blanco`. Nombre: **"Registro de barberos — Landing"**.

Añade estos campos, **en este orden**. Marca como obligatorios (*) los indicados:

| # | Tipo de campo Fluent Forms | Etiqueta | Name | Oblig. | Placeholder / opciones |
|---|---|---|---|---|---|
| 1 | Name Fields (o Text Input) | Nombre completo | `nombre` | ✅ | `Ej.: Juan Pérez` |
| 2 | Phone/Mobile | Número de teléfono | `telefono` | ✅ | `(502) 555-0123` |
| 3 | Email | Correo electrónico | `email` | ✅ | `tucorreo@email.com` |
| 4 | Text Input | Zona donde trabajas | `zona` | ✅ | `Ej.: Louisville — South End` |
| 5 | Dropdown (Select) | Modalidad de trabajo | `modalidad` | ✅ | Opciones: `Local propio o alquilado` · `Desde casa` · `A domicilio` · `Mixto` |
| 6 | Text Input | Disponibilidad | `disponibilidad` | ✅ | `Ej.: Lunes a sábado, 9 AM – 7 PM` |
| 7 | Textarea (3 filas) | Servicios que ofreces | `servicios` | ✅ | `Corte clásico, fade, barba, diseño...` |
| 8 | Radio Field | ¿Deseas recibir clientes de inmediato? | `inmediato` | ✅ | Opciones: `Sí` · `No, más adelante` |
| 9 | URL / Text Input | Instagram o portafolio | `instagram` | ⬜ | `https://instagram.com/tu_usuario` |

- **Texto del botón de envío:** `Quiero recibir clientes`
- **Estilo del formulario:** déjalo en **Default**. NO añadas estilos en el plugin: el bloque HTML ya trae CSS que estiliza las clases nativas de Fluent Forms (`.ff-el-form-control`, `.ff-btn-submit`, etc.) para que herede el diseño premium.

### 2.1 Mensaje de éxito

`Settings & Integrations → Form Settings → Confirmation` → tipo **Same Page**. Mensaje:

```
✅ ¡Listo, {inputs.nombre}! Recibimos tu registro.
Nuestro equipo revisará tu perfil y te contactará en un plazo de 24 a 72 horas hábiles
por teléfono o WhatsApp. Revisa también tu correo: te enviamos una confirmación.
```

### 2.2 Notificación al equipo (aviso interno)

`Settings & Integrations → Email Notifications → Add Notification`:

- **Name:** `Aviso interno — nuevo barbero`
- **Send To:** `ah5.5level@gmail.com`
- **Subject:** `💈 Nuevo barbero registrado: {inputs.nombre} — {inputs.zona}`
- **Reply-To:** `{inputs.email}`
- **Email Body (HTML):**

```
<h2>Nuevo registro de barbero desde la landing</h2>
<p><strong>Nombre:</strong> {inputs.nombre}</p>
<p><strong>Teléfono:</strong> {inputs.telefono}</p>
<p><strong>Email:</strong> {inputs.email}</p>
<p><strong>Zona:</strong> {inputs.zona}</p>
<p><strong>Modalidad:</strong> {inputs.modalidad}</p>
<p><strong>Disponibilidad:</strong> {inputs.disponibilidad}</p>
<p><strong>Servicios:</strong> {inputs.servicios}</p>
<p><strong>¿Clientes de inmediato?:</strong> {inputs.inmediato}</p>
<p><strong>Instagram/Portafolio:</strong> {inputs.instagram}</p>
<hr>
<p>Enviado el {date.d/m/Y} — Landing /barberos</p>
```

### 2.3 Notificación al barbero (confirmación)

Añade una **segunda** notificación:

- **Name:** `Confirmación al barbero`
- **Send To:** `{inputs.email}`
- **Subject:** `Recibimos tu registro, {inputs.nombre} — AL Bookings`
- **Reply-To:** `ah5.5level@gmail.com`
- **Email Body (HTML):**

```
<p>Hola {inputs.nombre},</p>
<p>Gracias por registrarte como barbero en <strong>AL Bookings</strong>.</p>
<p>Nuestro equipo revisará tu perfil y te contactará en un plazo de 24 a 72 horas hábiles
para completar tu alta y resolver tus dudas.</p>
<p>Mientras tanto, si quieres adelantar, respóndenos a este correo o escríbenos por WhatsApp.</p>
<p>— Equipo AL Bookings LLC · Louisville, KY</p>
```

### 2.4 Antispam

- `Fluent Forms → Global Settings → Misc → Honeypot Security → Enable`.
- **reCAPTCHA v3 (invisible):** si el usuario tiene o puede crear claves en https://www.google.com/recaptcha/admin (tipo v3, dominio `albookings.com`), pégalas en `Global Settings → Security → reCAPTCHA` y actívalo en el formulario (Form Settings). Si no tiene claves a mano, deja el honeypot activado y anótale que añada reCAPTCHA después. No bloquees la instalación por esto.

### 2.5 ⚠️ Anota el ID del formulario

Guarda el formulario. **Anota su ID numérico** (aparece en la lista de Fluent Forms, columna ID, y en el shortcode que muestra el plugin, p. ej. `[fluentform id="7"]`). Lo necesitas en el Paso 4.

---

## PASO 3 — Configurar FluentSMTP

Objetivo: que los correos salgan fiables y lleguen a `ah5.5level@gmail.com` sin caer en spam. Conectaremos la propia cuenta de Gmail como remitente.

1. **Contraseña de aplicación de Google** (la contraseña normal de Gmail NO sirve). Guía al usuario:
   - En https://myaccount.google.com con `ah5.5level@gmail.com` → Seguridad → activar **Verificación en 2 pasos** si no lo está → **Contraseñas de aplicaciones** → app "Correo", dispositivo "WordPress" → copiar la clave de 16 caracteres.
2. `FluentSMTP → Settings → Add Connection` → **Other SMTP**:

| Campo | Valor |
|---|---|
| From Email | `ah5.5level@gmail.com` |
| From Name | `AL Bookings` |
| SMTP Host | `smtp.gmail.com` |
| SMTP Port | `587` |
| Encryption | `TLS` |
| Auto TLS | ON |
| Authentication | ON |
| SMTP Username | `ah5.5level@gmail.com` |
| SMTP Password | (la contraseña de aplicación de 16 caracteres) |
| Force From Email | ON |

3. `FluentSMTP → Email Test`: envía una prueba a `ah5.5level@gmail.com` y confirma que **llega a la bandeja de entrada**. Si falla, revisa que la contraseña de aplicación sea correcta y la verificación en 2 pasos esté activa.
4. Activa `FluentSMTP → Settings → Email Logs` (Log All Emails) para poder reenviar si algo no llega.

---

## PASO 4 — Crear la página y pegar el bloque

1. `Páginas → Añadir nueva página`. Título interno: **Barberos**.
2. Panel lateral → **Enlace permanente / URL** → slug: **`barberos`** (URL final: `albookings.com/barberos`).
3. **Kadence:** en la pestaña de la página del panel lateral, elige un **diseño sin cabecera y sin barra lateral** (Content style ancho completo). Como mínimo, desactiva el **título de página** (el H1 ya va dentro del bloque). Si Kadence no ofrece la opción, déjalo y avísale al usuario.
4. Menú **⋮ (arriba a la derecha) → Editor de código**.
5. Pega el **contenido íntegro** de `landing-barberos-gutenberg.html` (ver sección "El código fuente" arriba).
6. **IMPORTANTE:** dentro de lo pegado busca `[fluentform id="123"]` y **cambia `123` por el ID real** del Paso 2.5.
7. Vuelve al **editor visual**. Si WordPress avisa "contenido inesperado" en el bloque, pulsa "Intentar recuperación de bloques". El formulario debe verse ya renderizado dentro de la tarjeta blanca.

> **Plan B si el formulario aparece como texto plano `[fluentform id="X"]`** (poco habitual, depende del tema): borra esa línea del bloque HTML, parte el contenido en **dos bloques HTML** (lo de antes y lo de después del shortcode) y coloca entre ambos un bloque nativo **"Shortcode"** de Gutenberg con `[fluentform id="X"]`. En ese caso, mueve el `</div>` de cierre de la tarjeta (`alb-form-card`) y la nota del candado al segundo bloque HTML, para no dejar `<div>` sin cerrar.

8. **Guardar borrador** (NO publicar todavía).

---

## PASO 5 — SEO (en la misma página)

Con el plugin SEO del sitio (Rank Math / Yoast / SEOPress), en la propia página:

- **Título SEO:** `Barberos: recibe clientes en Louisville | AL Bookings`
- **Meta descripción:** `¿Eres barbero? AL Bookings te envía clientes confirmados y gestiona tu agenda. Nosotros hacemos el marketing, tú haces los cortes. Regístrate gratis.`
- **OG Title:** `Barberos: te enviamos clientes y llenamos tu agenda — AL Bookings`
- **OG Description:** `Regístrate gratis. Nosotros hacemos el marketing y gestionamos tus reservas; tú solo te dedicas a cortar. Louisville, KY.`
- **OG Image:** si el usuario tiene una imagen 1200×630 de marca, súbela; si no, anótale que la añada después.
- Dejar la página **indexable** (sin noindex).

> El bloque HTML ya incluye el **JSON-LD de Organization**. Si el plugin SEO también emite un schema de Organization global, no pasa nada grave, pero puedes mencionarle al usuario que evite duplicarlo.

---

## PASO 6 — Páginas legales (footer)

El footer de la landing enlaza a `/politica-de-privacidad` y `/terminos-y-condiciones`.

- Si esas páginas **existen**, no hagas nada.
- Si **no existen**, avísale al usuario para crearlas. Como alternativa provisional, puedes ajustar los dos `href` del footer en el bloque HTML a las URLs legales reales que ya tenga el sitio. No inventes contenido legal.

---

## PASO 7 — Vista previa y verificación (antes de publicar)

1. **Vista previa** en pestaña nueva. Revisa en **escritorio y móvil** (icono de vista previa → Móvil).
2. Comprueba:
   - [ ] Un solo H1 ("Tú haces los cortes. Nosotros te llenamos la agenda.").
   - [ ] Los 4 botones "Quiero recibir clientes" / "Registrarme ahora" hacen scroll suave hasta el formulario.
   - [ ] En móvil aparece la **barra CTA fija inferior** y se **oculta** al llegar al formulario.
   - [ ] El **FAQ** abre y cierra (al abrir una, se cierran las demás).
   - [ ] El **formulario** se ve estilizado (inputs redondeados, botón azul) y con los 9 campos.
   - [ ] Sin textos placeholder ni "lorem ipsum".
3. Enséñale al usuario la **URL de vista previa** (o capturas) y resume qué contiene.
4. **Publica SOLO cuando el usuario dé el OK explícito.**

---

## PASO 8 — Prueba end-to-end (obligatoria, tras publicar)

1. Abre `albookings.com/barberos` en un **móvil real**.
2. Rellena el formulario con datos de prueba y envía.
3. Verifica las 4 cosas:
   - [ ] Sale el **mensaje de éxito** en pantalla.
   - [ ] Llega el **aviso interno** a `ah5.5level@gmail.com` con todos los campos.
   - [ ] Llega la **confirmación** al email de prueba.
   - [ ] Aparece la entrada en `Fluent Forms → Entries` (y en `FluentSMTP → Email Logs`).
4. Responde al aviso interno y confirma que el "Para" es el email del barbero (Reply-To correcto).
5. (Opcional) Pasa la URL por https://pagespeed.web.dev en móvil; con esta estructura lo esperable es 90+.

---

## Qué NO hacer

- No rediseñar ni reescribir textos: el diseño está aprobado.
- No borrar páginas ni medios existentes.
- No tocar Apariencia → Editor de temas, ni usuarios, ni ajustes ajenos a esta tarea.
- No publicar sin el OK del usuario.
- No pedir contraseñas por chat.

## Al terminar, reporta al usuario

- URL final publicada (`albookings.com/barberos`).
- ID del formulario de Fluent Forms creado.
- Resultado de la prueba end-to-end (los 2 correos llegaron: sí/no).
- Cualquier pendiente que quedó (reCAPTCHA, imagen OG, páginas legales).
- Para medir registros como conversión en Meta Ads: sugerir usar una página `/gracias-barbero` como evento, o configurar el evento de envío del formulario en PixelYourSite (el píxel ya está en todo el sitio). Etiquetar las URLs de anuncios con UTM (`?utm_source=meta&utm_campaign=barberos`).
