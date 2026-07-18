# 12. Accesibilidad (aplicada en el código)

- **Estructura semántica:** `<header>` (hero), `<main>`, `<section>` con `aria-labelledby` apuntando a su encabezado, `<article>` para testimonios, `<footer>`, `<nav aria-label="Enlaces legales">`. Un único H1; jerarquía H1→H2→H3 sin saltos.
- **aria-label** en todos los CTAs de anclaje ("Ir al formulario de registro…"), en la navegación legal y en las calificaciones de estrellas (`role="img"` + "Calificación: 5 de 5 estrellas").
- **SVGs decorativos** con `aria-hidden="true"`; la ilustración del hero lleva `role="img"` + `aria-label` descriptivo. No hay `<img>` sin `alt` (no se usan imágenes rasterizadas).
- **FAQ accesible por teclado:** `<details>/<summary>` nativos — funcionan con Enter/Espacio y lectores de pantalla sin ARIA extra; `:focus-visible` estilizado.
- **Foco visible** en botones, enlaces y summary: anillo azul de 3px con `outline-offset`.
- **Contraste AA verificado:** texto `#222` sobre blanco (15.9:1), secundario `#666` sobre blanco (5.7:1) y sobre `#f7f9fc` (5.4:1), blanco sobre `#0b4f9c` (7.9:1) — todos ≥4.5:1. El verde `#10b981` y el ámbar de las estrellas se usan solo en iconos acompañados de texto.
- **prefers-reduced-motion:** desactiva el scroll suave y las animaciones de entrada.
- **Formulario:** las etiquetas las genera Fluent Forms como `<label>` asociados; el CSS mantiene tamaño de fuente ≥15.5px y área táctil ≥44px en inputs y botón.

# 13. Optimización de rendimiento (aplicada en el código)

- **Cero dependencias:** sin jQuery, sin librerías de animación, sin frameworks CSS, sin fuentes de iconos. Único recurso externo: Google Fonts con `preconnect` (dos orígenes) y `display=swap`.
- **LCP:** el elemento LCP es el H1 (texto) — no hay imagen hero que descargar; la "imagen" es SVG inline que llega en el propio HTML. Con el CSS inline en el bloque no hay hoja de estilos adicional que bloquee el renderizado.
- **CLS ≈ 0:** el SVG del hero tiene `viewBox` (relación de aspecto reservada), no se inyecta contenido sobre lo ya pintado, las animaciones usan solo `opacity`/`transform` (no reflow) y `font-display: swap` limita el salto tipográfico a un intercambio de fuente.
- **JS mínimo (~1 KB):** un solo script al final del documento, sin bloqueo de parseo relevante; IntersectionObserver nativo; todo funcional sin JS (los elementos son visibles por defecto, el acordeón es HTML nativo).
- **Peso total del bloque:** ~55 KB de HTML+CSS+SVG sin comprimir (≈12 KB con gzip/brotli, que el hosting aplica automáticamente).
- **Recomendaciones de servidor** (una vez, para todo el sitio): caché de página (LiteSpeed Cache/WP Rocket según hosting), compresión brotli/gzip activada, HTTP/2. No añadir plugins de optimización nuevos solo por esta landing.
- **Verificación:** tras publicar, pasar https://pagespeed.web.dev sobre `/barberos` en móvil. Con esta estructura lo esperable es 90+ en Performance; si baja, el culpable casi seguro es un plugin/tema cargando assets globales — usar "Perfmatters/Asset CleanUp" o el gestor del tema para excluirlos en esta página.
