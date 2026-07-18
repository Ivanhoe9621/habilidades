# 10. Configuración completa de FluentSMTP

Objetivo: que **todos** los emails del sitio (avisos de registro y confirmaciones) salgan de forma fiable y lleguen a **ah5.5level@gmail.com** sin caer en spam.

## 10.1 Conexión SMTP con Gmail

Recomendado: conectar la propia cuenta `ah5.5level@gmail.com` como remitente vía Gmail.

1. **Crea una contraseña de aplicación de Google** (requisito de Gmail, la contraseña normal no funciona):
   - Entra en https://myaccount.google.com con `ah5.5level@gmail.com`.
   - Seguridad → activa **Verificación en 2 pasos** si no lo está.
   - Seguridad → **Contraseñas de aplicaciones** → app "Correo", dispositivo "Otro: WordPress" → copia la contraseña de 16 caracteres.
2. En WordPress: `FluentSMTP → Settings → Add Another Connection` y elige **Other SMTP** (o el conector "Gmail API" si prefieres OAuth; SMTP simple es suficiente):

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
| Force From Email | ON — evita que otros plugins cambien el remitente |

3. Guarda y ve a **FluentSMTP → Email Test**: envía una prueba a `ah5.5level@gmail.com` y confirma que llega a la bandeja de entrada.

> Alternativa más robusta a futuro (mejor entregabilidad y sin límites de Gmail ~500 emails/día): un dominio propio como remitente (`no-reply@albookings.com`) vía el SMTP del hosting o un servicio transaccional, con SPF/DKIM configurados en el DNS del dominio. Para el volumen actual, Gmail es suficiente.

## 10.2 Qué email envía qué (resumen del flujo)

| Email | De | Para | Reply-To | Asunto |
|---|---|---|---|---|
| Aviso interno | AL Bookings `ah5.5level@gmail.com` | `ah5.5level@gmail.com` | `{inputs.email}` (el barbero) | `💈 Nuevo barbero registrado: {inputs.nombre} — {inputs.zona}` |
| Confirmación al barbero | AL Bookings `ah5.5level@gmail.com` | `{inputs.email}` | `ah5.5level@gmail.com` | `Recibimos tu registro, {inputs.nombre} — AL Bookings` |

Los dos se configuran en Fluent Forms (ver `03-fluent-forms.md` §9.4–9.5); FluentSMTP solo se encarga del transporte. Las **variables dinámicas** (`{inputs.nombre}`, `{inputs.zona}`, `{inputs.email}`, `{all_data}`, `{date.d/m/Y}`) se insertan desde el selector de shortcodes del editor de notificaciones de Fluent Forms.

## 10.3 Comprobaciones anti-spam

- El **Reply-To** del aviso interno apunta al barbero: puedes responder desde Gmail sin copiar el email a mano.
- Al enviarte a ti mismo (Gmail → Gmail) la entregabilidad es prácticamente garantizada; aun así, marca el primer aviso como "No es spam" si cayera en Promociones y crea un filtro en Gmail: `Asunto contiene: Nuevo barbero registrado → Nunca enviar a spam + aplicar etiqueta "Barberos"`.
- En **FluentSMTP → Logs** activa el registro de emails (Log All Emails, retención 14–30 días): si un registro no llega, ahí verás el error SMTP exacto y podrás reenviarlo con un clic (botón Resend).
- La protección del formulario (honeypot + reCAPTCHA v3, ver doc 03 §9.6) evita que los bots te llenen la bandeja de registros falsos.

## 10.4 Prueba end-to-end obligatoria antes de lanzar

1. Abre la landing publicada en un móvil real.
2. Completa el formulario con datos de prueba y envía.
3. Verifica: (a) mensaje de éxito en pantalla, (b) aviso en `ah5.5level@gmail.com` con todos los campos, (c) confirmación en el email de prueba, (d) entrada en `Fluent Forms → Entries` y en `FluentSMTP → Logs`.
4. Responde al aviso interno y confirma que el "Para" es el email del barbero (Reply-To correcto).
