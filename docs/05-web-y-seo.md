# 05 · Sitio web (dover.com.co) y SEO

*Corte: 30 de diciembre de 2026. Stack: WordPress, Elementor, WooCommerce, LiteSpeed (purgar tras guardar un fragmento de WPCode), Redirection, Yoast.*

## 1. Reglas del sitio

- **Rendimiento primero.** Todo cambio se revisa en escritorio, tablet y móvil (la mayoría del tráfico es móvil) y se purga la caché. Ante un "no veo el cambio", la primera hipótesis es caché.
- Ninguna imagen subida pesa más de **5 MB** (regla del 16/10).
- Botones amarillo con letra azul que se invierten al pasar el cursor, como **una sola regla CSS global** (no página por página).
- Sin servicios inexistentes (baño, peluquería, spa) ni médicos que salieron de la sede; al retirarlos, revisar Google Business Profile, Linktree, bot, agente y redes.

## 2. SEO: lo que dicen los datos

Hasta agosto las decisiones se tomaban sin datos; desde septiembre se conectaron GA4 y Search Console.
- **Orgánico creciente:** de 20–40 sesiones/día (fin de junio) a 40–85 (mediados de septiembre). Clics +14 % en 28 días (5/10), posición media 8,5.
- **Visibilidad casi solo de marca:** CTR de marca ≈ 18,5 % frente a ≈ 0,27 % en no-marca. En urgencias sin marca hay visibilidad en primera página pero casi nadie hace clic (el mapa y los anuncios ocupan la parte alta): es un problema de snippet, no de ranking. La demanda de urgencias se captura casi toda por pauta; el SEO no la sustituye.
- **Canibalización:** para "oncología veterinaria" posicionaba un blog de 2023 y no la página de servicio; se ajustó el enlazado interno.
- **Página de Urgencias (publicada el 29/7):** H1 con keyword, ≈ 1.360 palabras y schema FAQPage. **Fase 0 técnica (14/8):** 301 de `/home/`, `noindex` en la página de gracias, regla rota de sedes desactivada, 13 URLs fuera del sitemap (de 29 a 16).
- **Calendario editorial (22/7):** 10 artículos en 5 meses (Urgencias por zona, intoxicación, golpe de calor, convulsiones, dilatación gástrica…), con enlace interno a Urgencias y CTA. *No ejecutar el ítem "Urgencias Chicó"*: Chicó no presta urgencias.

## 3. Rendimiento

| Fecha | Hecho |
|---|---|
| 3–4/9 | Limpieza de plugins: ≈ 30 % más rápido |
| 21/9 | Causa raíz del LCP: scripts de WooCommerce cargados en todo el sitio; una prueba global de limpieza se revirtió |
| 5–6/10–11 | Medición sin caché: TTFB 4,8–5,8 s, LCP de campo 3,7 s (meta < 2,5 s). La home pesaba ≈ 940 KB de HTML, 96 scripts y ≈ 250 solicitudes, muy por encima de dos competidores |

**Plan por fases (medir antes de cambiar):** 0 línea base · 1 caché de página/objeto, compresión, CDN y revisión de hosting (TTFB < 0,8 s) · 2 imágenes WebP y LCP < 2,5 s móvil · 3 plugins duplicados y scripts por página · 4 indexación (231 páginas no indexadas) · 5 landings ligeras para pauta. Condición: no romper diseño, formularios ni SEO.

## 4. Rediseño y contenido (octubre–diciembre)

- **Tres sedes (27/10):** menú "Nuestras sedes"; urgencias y hospitalización solo en Santa Bárbara; sede de la alianza con su landing.
- **Chicó (13/11):** servicios alineados con la operación real (se quitan cirugía, profilaxis e imágenes; se agregan nutrición, ortopedia y odontología). Riesgo: esos servicios dejaron de verse en la página general → vigilar posiciones 2–4 semanas y evaluar páginas propias.
- **Tienda de Mascotas web:** un solo inventario (≈ 638 productos) con botón que abre WhatsApp con doble opción de sede; sin carrito ni pago en la web.
- **Botones contextuales (5/11):** un botón por sección con texto según el contexto, en lugar de dos flotantes; 0 botones fuera de regla en las páginas clave.
- **Identidad en buscadores:** favicon de 512 px, logo en datos estructurados, imagen social de la fachada (12/11). **Detalle de marca (20/11):** el perro del logo camina hacia el buscador al cargar (una vez por visita, respeta "reducir movimiento"). **Diciembre:** ambiente navideño preparado en modo de prueba (2/12), con apagado automático el 7/1; retirar el código después de esa fecha. Logo corregido en las páginas internas (3/12).
- **Certificados de viaje (21/12):** la página se ajustó como destino de la campaña de viajes, con información general (los requisitos los da la asesora), foto y botón propios. Los enlaces de WhatsApp cambian su texto según la campaña de origen; revisado en escritorio, tablet y móvil.
- **Vigilancia (28/12):** ocho páginas se revisan cada 15 minutos, con aviso por correo.
- **SEO diario (30/12):** un programa propio trae los datos de Search Console cada mañana. Del 1 al 28/12: 895 clics, 64.034 impresiones y posición media 9,4 (del 3 al 30/11: 1.034, 61.340 y 8,8). Diciembre tiene festivos: la baja de clics no prueba un problema.
- Staging fallido en el hosting (28/10): se trabaja con borradores privados en producción y respaldo previo.

## 5. Pendientes técnicos

Línea base de velocidad y fases 1–3 · ALT en imágenes (557 de 1.389 sin texto alternativo) · actualizar plugins con respaldo previo · guardar las copias fuera del servidor · imagen Open Graph · unificar las dos fichas de Google Business Profile (**mayor palanca local**) · páginas locales por zona · checkpoint de posiciones a 60 y 90 días · taxonomías duplicadas de WooCommerce · bug "Cargando" del editor Elementor en la página Medical Center · permisos de backups · confirmar el perro del logo en teléfonos reales.
