# 3. Diseño visual

## Paleta (variables CSS en `.alb-landing`)

| Token | Valor | Uso |
|---|---|---|
| `--alb-primary` | `#0b4f9c` | Botones, acentos, iconos, CTA final |
| `--alb-primary-dark` | `#083c77` | Extremo oscuro de degradados |
| `--alb-secondary` | `#2f80ed` | Hover, eyebrows, degradados |
| `--alb-bg` | `#ffffff` | Fondo principal |
| `--alb-bg-alt` | `#f7f9fc` | Secciones alternas |
| `--alb-text` | `#222222` | Texto principal |
| `--alb-text-soft` | `#666666` | Texto secundario |
| `--alb-border` | `#e5e7eb` | Bordes de tarjetas e inputs |
| `--alb-success` | `#10b981` | Checks, confirmaciones, candado |

## Tipografía

- **Inter** (Google Fonts) en pesos 400 / 500 / 600 / 700 / 800, `display=swap`.
- Jerarquía: H1 `clamp(34px, 5vw, 54px)` peso 800 y tracking −0.02em · H2 `clamp(28px, 4vw, 40px)` · H3 18–22px peso 700 · cuerpo 15.5–19px · eyebrows 13px mayúsculas con tracking +0.08em.

## Lenguaje visual (inspiración Stripe/Calendly/Linear, sin copiar)

- Tarjetas blancas, borde `#e5e7eb`, radio 16px, sombra suave en dos capas; al hover se elevan (`translateY(-5px)`) y el borde se tiñe de azul.
- Iconos SVG inline de trazo 2px (estilo Lucide/Feather), dentro de contenedores redondeados: degradado azul para beneficios, azul translúcido para pasos y confianza.
- Hero con degradado vertical `#f2f7fd → #fff` y dos blobs radiales decorativos; ilustración SVG propia (tarjeta de solicitud de cita con chips flotantes) — cero imágenes externas.
- Botones radio 12px con sombra azul; flecha que se desplaza al hover; estados `:focus-visible` visibles.
- Animación de entrada discreta (fade + 22px de subida) con IntersectionObserver; desactivada con `prefers-reduced-motion` y sin efecto si no hay JS.

# 4. Copywriting completo (texto final de producción)

> Técnicas: AIDA (estructura global), PAS (beneficios), storytelling ("tu silla vacía"), beneficios sobre características, prueba social honesta, manejo de objeciones (micro-copy + FAQ), CTAs en primera persona.

## Hero

- **Badge:** Estamos aceptando barberos en Louisville, KY
- **H1:** Tú haces los cortes. **Nosotros te llenamos la agenda.**
- **Subtítulo:** AL Bookings conecta tu talento con clientes que ya están buscando barbero. Nosotros invertimos en el marketing y gestionamos tus reservas. Tú solo te dedicas a lo que mejor sabes hacer.
- **CTA primario:** Quiero recibir clientes → · **CTA secundario:** Ver cómo funciona
- **Micro-confianza:** ✓ Registro gratuito · ✓ Sin permanencia · ✓ Clientes confirmados

## Franja de confianza

+500 reservas gestionadas (en nuestra plataforma) · Marketing profesional (campañas activas todos los días) · Soporte cercano (te acompañamos en todo el proceso)

## Beneficios (PAS)

- **H2:** Deja de buscar clientes. Empieza a recibirlos.
- **Lead:** La mayoría de los barberos pierde horas cada semana publicando, respondiendo mensajes y persiguiendo citas que al final no llegan. Ese es exactamente el trabajo que nosotros hacemos por ti.
- **Bullets:** Nosotros conseguimos los clientes. Tú haces los cortes. / Nosotros hacemos el marketing. Campañas digitales activas para que te encuentren. / Nosotros gestionamos las reservas. Tu agenda, organizada y sin mensajes cruzados.
- **Tarjetas:** Clientes confirmados (nada de citas fantasma) · Agenda organizada (recordatorios; tú decides cuándo trabajas) · Más ingresos (sillas ocupadas = ingresos estables) · Menos tiempo perdido (publicar y perseguir mensajes lo hacemos nosotros).

## Cómo funciona

- **H2:** Empezar es más simple de lo que imaginas — **Lead:** Cuatro pasos. Sin papeleo complicado y sin ningún pago por registrarte.
- **1. Te registras** — Completa el formulario en menos de 2 minutos. Solo datos básicos de tu trabajo.
- **2. Revisamos tu perfil** — Nuestro equipo revisa tu información y se pone en contacto contigo.
- **3. Te damos de alta** — Te agregamos a la plataforma como barbero disponible en tu zona.
- **4. Recibes solicitudes** — Los clientes empiezan a llegar a tu agenda. Tú aceptas las citas que te convienen.
- **CTA:** Registrarme ahora →

## Por qué elegirnos

- **H2:** Una plataforma pensada para que tú crezcas
- **Lead:** No somos una barbería ni competimos contigo. Somos el equipo de marketing y gestión que trabaja para que tu silla nunca esté vacía.
- **Tarjetas:** Clientes reales · Marketing continuo · Reservas organizadas · Soporte real · Sin complicaciones · Mayor visibilidad (textos completos en el HTML).

## Testimonios (EJEMPLO — sustituir por reales)

Tres testimonios ficticios, 5★, con nombre + "Testimonio de ejemplo", modalidad y ciudad, más nota al pie: *"Testimonios ilustrativos de ejemplo. Serán sustituidos por opiniones reales de barberos de la plataforma."* No usarlos en anuncios.

## FAQ (12 preguntas)

Costo · cómo llegan los clientes · local propio · casa/domicilio · aceptar/rechazar · zonas (Louisville, KY y alrededores; si es otra zona, registrarse igual) · qué pasa después · tiempo de revisión (24–72 h hábiles) · requisitos · horarios propios · cómo pagan los clientes (directo al barbero; condiciones se explican en la llamada de alta) · baja sin permanencia. Textos completos en el HTML.

## Formulario

- **Eyebrow:** Registro de barberos — **H2:** Da el primer paso hoy. Es gratis y sin compromiso.
- **Lead:** Completa el formulario y nuestro equipo te contactará para activar tu perfil. Mientras más completo, más rápido empezamos.
- **Bullets:** Menos de 2 minutos · Respuesta en 24–72 horas hábiles · Tus datos solo se usan para contactarte
- **Tarjeta:** Regístrate como barbero / Cuéntanos cómo trabajas y empieza a recibir solicitudes de clientes. · Nota 🔒: Información protegida. Nunca compartimos tus datos con terceros.
- **Botón de envío (en Fluent Forms):** Quiero recibir clientes

## CTA final (fondo azul)

- **H2:** Tu silla no debería estar vacía nunca
- **Texto:** Cada semana hay clientes en Louisville buscando un barbero como tú. La única pregunta es si esas citas llegarán a tu agenda o a la de otro.
- **Botón blanco:** Quiero recibir clientes → · **Micro-línea:** Registro gratuito · Sin permanencia · Tú controlas tu agenda

## Footer

AL Bookings LLC · © 2026 AL Bookings LLC. Todos los derechos reservados. · Política de privacidad · Términos y condiciones
