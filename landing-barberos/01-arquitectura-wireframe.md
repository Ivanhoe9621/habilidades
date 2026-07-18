# 1. Arquitectura de la landing

## Estrategia de conversión

El visitante llega (normalmente desde un anuncio de Meta, en el móvil) con una sola pregunta en la cabeza: *"¿esto me consigue clientes de verdad y qué me cuesta?"*. Toda la página responde a eso y empuja hacia **un único objetivo: completar el formulario** (`#registro`).

Principios aplicados:

- **Un solo CTA repetido** ("Quiero recibir clientes") en 4 puntos: hero, fin de "Cómo funciona", CTA final y barra fija móvil. Todos anclan al mismo formulario. No hay menú de navegación ni enlaces de fuga (solo los legales del footer, obligatorios).
- **AIDA** como columna vertebral: Atención (hero), Interés (beneficios), Deseo (por qué elegirnos + testimonios), Acción (formulario + CTA final).
- **PAS** dentro de Beneficios: Problema (pierdes horas buscando clientes) → Agitación (citas fantasma, mensajes cruzados, silla vacía) → Solución (nosotros hacemos ese trabajo).
- **Manejo de objeciones** en dos capas: micro-respuestas junto a cada CTA ("Registro gratuito · Sin permanencia") y una FAQ de 12 preguntas que desactiva las dudas típicas (costo, local, zonas, control de agenda, baja).
- **Prueba social honesta:** cifra real de la marca (+500 reservas gestionadas) en la franja de confianza; los testimonios de barberos son plantillas marcadas como ejemplo hasta tener reales.

## Flujo de secciones (orden y función)

| Orden | Sección | ID | Función CRO |
|---|---|---|---|
| 1 | Hero | `#alb-top` | Promesa principal + CTA arriba del pliegue |
| 2 | Franja de confianza | — | Credibilidad inmediata (cifras/marca) |
| 3 | Beneficios | `#beneficios` | PAS: el reparto de trabajo "tú cortas, nosotros lo demás" |
| 4 | Cómo funciona | `#como-funciona` | Reduce el miedo a lo desconocido (4 pasos) + CTA |
| 5 | Por qué elegirnos | `#por-que` | Diferenciación (6 tarjetas) |
| 6 | Testimonios | `#testimonios` | Prueba social (ejemplo, a sustituir) |
| 7 | FAQ | `#faq` | Elimina objeciones justo antes del formulario |
| 8 | Formulario | `#registro` | Conversión (Fluent Forms) |
| 9 | CTA final | — | Última oportunidad, fondo azul, urgencia honesta |
| 10 | Footer | — | Legal mínimo |

# 2. Wireframe

## Desktop (≥960 px)

```
┌────────────────────────────────────────────────────────────┐
│ HERO (degradado claro, blobs decorativos)                  │
│ ┌────────────────────────┐  ┌───────────────────────────┐  │
│ │ ● Badge "aceptando..." │  │  Ilustración SVG:         │  │
│ │ H1 (2 líneas, acento)  │  │  tarjeta de solicitud de  │  │
│ │ Subtítulo              │  │  cita + chips flotantes   │  │
│ │ [CTA azul] [CTA ghost] │  │  "confirmada" "+12"       │  │
│ │ ✓ Gratis ✓ Sin perman. │  └───────────────────────────┘  │
│ └────────────────────────┘                                 │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ FRANJA CONFIANZA: 3 items con icono (grid 3 col)     │   │
│ └──────────────────────────────────────────────────────┘   │
├────────────────────────────────────────────────────────────┤
│ BENEFICIOS (fondo blanco)                                  │
│ ┌ Texto: eyebrow + H2 +  ┐  ┌ Grid 2×2 de tarjetas con ┐   │
│ │ lead + 3 bullets ✓     │  │ icono degradado           │   │
│ └────────────────────────┘  └──────────────────────────┘   │
├────────────────────────────────────────────────────────────┤
│ CÓMO FUNCIONA (fondo #f7f9fc) — 4 tarjetas numeradas       │
│ [1 Te registras][2 Revisamos][3 Alta][4 Solicitudes]       │
│                    [CTA Registrarme ahora]                 │
├────────────────────────────────────────────────────────────┤
│ POR QUÉ ELEGIRNOS (blanco) — grid 3×2 de tarjetas          │
├────────────────────────────────────────────────────────────┤
│ TESTIMONIOS (#f7f9fc) — 3 tarjetas: ★★★★★ + cita +         │
│ avatar + nombre + ciudad · nota "contenido de ejemplo"     │
├────────────────────────────────────────────────────────────┤
│ FAQ (blanco) — acordeón centrado (máx 760 px), 12 items    │
├────────────────────────────────────────────────────────────┤
│ FORMULARIO #registro (#f7f9fc)                             │
│ ┌ Texto persuasivo +   ┐  ┌ TARJETA BLANCA elevada:    ┐   │
│ │ 3 bullets de fricción│  │ título + [fluentform 123]  │   │
│ │ cero                 │  │ + nota candado 🔒          │   │
│ └──────────────────────┘  └────────────────────────────┘   │
├────────────────────────────────────────────────────────────┤
│ CTA FINAL (degradado azul #0b4f9c→#2f80ed, centrado)       │
│ H2 + párrafo + [botón blanco] + micro-línea de confianza   │
├────────────────────────────────────────────────────────────┤
│ FOOTER: AL Bookings LLC · © · Privacidad · Términos        │
└────────────────────────────────────────────────────────────┘
```

## Móvil (≤640 px) — diseño específico, no solo "adaptado"

```
┌──────────────────────┐
│ Badge                │
│ H1 grande            │
│ Subtítulo            │
│ [CTA ancho 100%]     │
│ [CTA ghost 100%]     │
│ ✓ ✓ ✓ (en columna)  │
│ Ilustración (480px)  │
│ Confianza (apilada)  │
│ ...secciones en 1 col│
│ Pasos: 1 columna     │
│ FAQ acordeón         │
│ FORMULARIO (tarjeta) │
│ CTA final            │
│ Footer centrado      │
├──────────────────────┤
│ ▓ BARRA FIJA INFERIOR│  ← solo móvil; se oculta sola
│ [Quiero recibir      │    cuando el formulario entra
│  clientes]           │    en pantalla (IntersectionObserver)
└──────────────────────┘
```

Decisiones específicas de móvil: botones a ancho completo, tipografía fluida con `clamp()`, padding de sección reducido (60px), tarjetas a 1 columna, barra CTA fija con `env(safe-area-inset-bottom)` para iPhone.
