# 9. Configuración completa de Fluent Forms

El bloque HTML ya contiene el shortcode `[fluentform id="123"]`. Crea el formulario tal como se describe aquí y **sustituye `123` por el ID real** que te asigne Fluent Forms.

## 9.1 Crear el formulario

`Fluent Forms → Nuevo formulario → Formulario en blanco`. Nómbralo **"Registro de barberos — Landing"**.

## 9.2 Campos (en este orden)

| # | Campo Fluent Forms | Etiqueta | Name attribute | Obligatorio | Notas |
|---|---|---|---|---|---|
| 1 | Name (simple) o Text Input | Nombre completo | `nombre` | ✅ | Placeholder: `Ej.: Juan Pérez` |
| 2 | Phone/Mobile | Número de teléfono | `telefono` | ✅ | Validación numérica activada. Placeholder: `(502) 555-0123` |
| 3 | Email | Correo electrónico | `email` | ✅ | Validación de email nativa |
| 4 | Text Input | Zona donde trabajas | `zona` | ✅ | Placeholder: `Ej.: Louisville — South End` |
| 5 | Select (desplegable) | Modalidad de trabajo | `modalidad` | ✅ | Opciones: `Local propio o alquilado` / `Desde casa` / `A domicilio` / `Mixto` |
| 6 | Text Input | Disponibilidad | `disponibilidad` | ✅ | Placeholder: `Ej.: Lunes a sábado, 9 AM – 7 PM` |
| 7 | Textarea (3 filas) | Servicios que ofreces | `servicios` | ✅ | Placeholder: `Corte clásico, fade, barba, diseño...` |
| 8 | Radio / Select | ¿Deseas recibir clientes de inmediato? | `inmediato` | ✅ | Opciones: `Sí` / `No, más adelante` |
| 9 | Website/URL o Text | Instagram o portafolio | `instagram` | ⬜ opcional | Placeholder: `https://instagram.com/tu_usuario` |

Texto del botón de envío: **"Quiero recibir clientes"** (Submit Button → Button Text). El CSS del bloque ya estiliza inputs y botón (clases `.ff-el-form-control`, `.ff-btn-submit`); no necesitas estilos en el plugin (deja el "Form Style" en Default).

## 9.3 Mensaje de éxito

`Settings & Integrations → Form Settings → Confirmation Type: Same Page`, "Hide Form after Submission" opcional (recomendado: mantener formulario visible y mostrar mensaje encima). Mensaje:

```
✅ ¡Listo, {inputs.nombre}! Recibimos tu registro.
Nuestro equipo revisará tu perfil y te contactará en un plazo de 24 a 72 horas hábiles
por teléfono o WhatsApp. Revisa también tu correo: te enviamos una confirmación.
```

### Redirección opcional

Si prefieres medir la conversión con una página de gracias (recomendado para el píxel de Meta): crea la página `/gracias-barbero` con un mensaje equivalente y en Confirmation Type elige **Redirect to Page** → esa página. Así puedes definir el evento de conversión del píxel (PixelYourSite) como visita a `/gracias-barbero`.

## 9.4 Notificación por email al equipo

`Settings & Integrations → Email Notifications → Add Notification`:

- **Name:** Aviso interno — nuevo barbero
- **Send To → Enter Email:** `ah5.5level@gmail.com`
- **Subject:** `💈 Nuevo barbero registrado: {inputs.nombre} — {inputs.zona}`
- **Reply-To:** `{inputs.email}` (así puedes responder al barbero directamente desde Gmail)
- **Body (HTML):**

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

(También puedes usar `{all_data}` para volcar todos los campos automáticamente.)

## 9.5 Email de confirmación al barbero (segunda notificación)

Añade otra notificación:

- **Send To:** `{inputs.email}` · **Subject:** `Recibimos tu registro, {inputs.nombre} — AL Bookings`
- **Reply-To:** `ah5.5level@gmail.com`
- **Body:**

```
<p>Hola {inputs.nombre},</p>
<p>Gracias por registrarte como barbero en <strong>AL Bookings</strong>.</p>
<p>Nuestro equipo revisará tu perfil y te contactará en un plazo de 24 a 72 horas hábiles
para completar tu alta y resolver tus dudas.</p>
<p>Mientras tanto, si quieres adelantar, respóndenos a este correo o escríbenos por WhatsApp.</p>
<p>— Equipo AL Bookings LLC · Louisville, KY</p>
```

## 9.6 Protección antispam

1. **Honeypot:** `Fluent Forms → Global Settings → Misc → Honeypot Security → Enable`. Invisible para humanos, frena bots. Sin fricción: actívalo siempre.
2. **reCAPTCHA v3 (invisible):** crea claves en https://www.google.com/recaptcha/admin (tipo v3, dominio albookings.com) → `Fluent Forms → Global Settings → Security → reCAPTCHA` → pega Site Key y Secret Key → dentro del formulario, en Form Settings, activa reCAPTCHA. v3 no muestra ningún desafío al usuario (mejor conversión que v2).
3. Opcional: en Form Settings → Restrictions, limita a 1 envío por email/IP ("Deny duplicate submissions") para evitar dobles registros.
