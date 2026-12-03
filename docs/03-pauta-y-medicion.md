# 03 · Pauta (Google Ads y Meta), canal DiDi y medición

*Corte: 3 de diciembre de 2026. Las cifras de gasto por campaña viven en los informes internos del proyecto; aquí quedan decisiones, aprendizajes y estado.*

## 1. Reglas de la pauta

- **Tope mensual** de gerencia para Google + Meta (el crédito promocional de Google no cuenta como gasto propio). Subir presupuesto exige autorización de gerencia.
- **Google Ads:** nada automático ni programado sin autorización; los cambios se hacen uno a uno, con autorización previa, y se documentan el mismo día. Antes de proponer un cambio se revisa qué se hizo y qué se revirtió.
- **Un solo KPI de negocio:** consultas y citas atribuibles frente al costo (cruzando con Kommo y la factura). Las "conversiones" de plataforma no son pacientes.
- **Declarar antes de gastar** qué resultado justifica seguir y cuándo se detiene (regla de corte). Verificar tras publicar que Meta no haya cambiado presupuestos por su cuenta.
- Etiquetas de origen uniformes entre canales y Kommo (`G-URGENCIAS`, `G-DEMANDGEN`, `META-…`). Nunca usar la línea de QVET en anuncios.

## 2. Google Ads

| Periodo | Qué pasó | Aprendizaje |
|---|---|---|
| Jun–jul | Search "Urgencias 24/7" (lanzada el 9/6): CTR ≈ 12 %, conversión ≈ 42 %, costo por conversión ≈ COP 1.500; hasta ≈ 83 % de impresiones perdidas por presupuesto. Dirección aprobó subir el presupuesto (+67 %) | El límite era el presupuesto frente a la demanda, no el rendimiento; las "conversiones" eran acciones de bajo costo, no pacientes |
| Sep–oct | Se eliminan reglas automáticas de presupuesto; Customer Match con base propia y Política de Datos v2; Demand Gen "Laboratorio" (13/10); todo mensaje aterriza en el WhatsApp del call center (22/10) | Un solo canal medible; sin formularios que nadie devuelve |
| 3/11 | Se pausa Urgencias v1 y se publica **v2** (llamadas y WhatsApp, radio 12 km, sin landing nueva) | La v1 acumulaba gasto sin retorno; la v2 entrega estable y barata |
| 5–17/11 | Demand Gen "Reconocimiento" con el bono (vence 27/11) → pausada el 17/11 | El 98 % de impresiones fue a un video que decía "70 años"; las "conversiones" eran suscripciones a YouTube |
| 17/11 | El clic a WhatsApp pasa a **conversión principal** | La puja no tenía señal: Google mostraba cero conversiones mientras Kommo recibía leads |
| 24/11 | Cruce con Kommo: costo por lead etiquetado de Urgencias muy inferior al costo por "conversión" de Google; Demand Gen: 0 leads etiquetados | El respaldo real de una campaña son los leads en Kommo |
| 26/11 | Demand Gen se pausa al terminar el bono | Nada con fondos propios sin decisión de gerencia |
| 1/12 | Search Urgencias sigue encendida en diciembre con su presupuesto base; **revisión el 15/12: si no hay citas atribuibles, se pausa** | Los fondos de la cuenta (prepago) son limitados; recargar requiere gerencia |

**Hallazgos de calidad del tráfico (Urgencias v2):** cerca de dos tercios del gasto va a intención correcta; el resto, a zonas lejanas, marca, competidores y "a domicilio". Pendientes con autorización: negativas, texto de anuncio coherente con "ir a Santa Bárbara", no aplicar la recomendación automática de CPA ni "Máximo rendimiento".
**Cobertura humana:** 4 de cada 5 leads de Urgencias llegan fuera del horario de la asesora; por eso la respuesta automática y la regla de dos números (ver `04`) son parte de la pauta.

## 3. Meta Ads

- **Jun–jul (Tienda de Mascotas, Rappi, Semana del Perro):** costo por conversación ≈ COP 2.000–3.400; solo ≈ 27 % de las conversaciones llegaban a registrarse como lead. *El cuello de botella era la fuga entre conversación y seguimiento, no la demanda.*
- **Reconocimiento (28/10):** alcance muy superior al planeado, pero >90 % del gasto fue a Facebook (la red más pequeña) y casi no movió seguidores. Se corrigió con ubicaciones manuales y fecha de fin. *Declarar el éxito de antemano.*
- **Noviembre:** "Valoración" (leads, 17–20/11) → 37 clics, 2 conversaciones, 0 citas → pausada. "Seguidores" (desde 20/11) → pausada el 26/11 para liberar presupuesto. **"Gabrica 15 %"** (Tiendas de Mascotas, 27–28/11, dos conjuntos con destino al WhatsApp de cada tienda y texto precargado por tienda): 3 conversaciones, sin ventas confirmadas.
- **Estado 1/12:** ninguna campaña entrega. La cuenta publicitaria quedó **inhabilitada por un pago pendiente** (sin método de pago registrado); pagar requiere gerencia. Hay campañas antiguas con el interruptor encendido que podrían reactivarse al arreglar el pago: apagarlas antes.
- **Lecciones:** una conversación en WhatsApp no es una cita; la página puente de la tienda ya se probó y no funcionó; al conectar un número, Meta puede reasignar el conjunto y reiniciar fechas: revisar todo.

## 4. Canal DiDi (comercio electrónico de terceros)

Vía manual (se descartó la API el 4/11), arrancando con la Tienda de Mascotas de Santa Bárbara y luego Chicó. Catálogo propio de 782 productos con imagen; conciliar con la plataforma los ≈ 772 artículos cargados. Horario igual al de las asesoras de cada tienda; portadas con fachada Dover enviadas a revisión (26/11). **Pendientes:** festivos, contrato y datos de pago (Dirección Administrativa), stock y precios reales.

## 5. Medición

**Problema de origen:** hasta septiembre GA4 registraba 0 conversiones en 90 días y el sitio no podía probar qué canal generaba contactos.

**Implementado (5/11):** eventos clave `contact_link_click` (WhatsApp, teléfono, correo) y `form_submit`; dimensión "tipo de enlace de contacto"; etiqueta de "cómo llegar" en Tag Manager; vínculo GA4–Google Ads.
**Límites:** los eventos no son retroactivos; cuentan clics, no personas; medir clic no es medir cita; los enlaces a WhatsApp no conservan UTM (se usa el texto precargado y las etiquetas de Kommo).

**Estándar de UTM v1.0** (minúsculas, sin tildes; nunca en enlaces internos del sitio; Google Ads usa etiquetado automático): `utm_source` ∈ instagram, facebook, tiktok, linkedin, linktree, gbp, whatsapp_difusion, correo · `utm_medium` ∈ social, paid_social, referral, email · `utm_campaign` = `aamm_tema` (p. ej. `2611_urgencias`) · `utm_content` = formato/ubicación. Aplicación pendiente de aprobación.

**Cadena objetivo:** campaña o publicación → clic en el sitio → mensaje de WhatsApp con texto de origen → lead en Kommo con etiquetas → cita y venta cargadas por el call center (cruce nocturno, ver `scripts/`) → costo por paciente. El eslabón que falta es medir **citas por campaña**: depende de que el call center marque etapas en Kommo.

**Devolver ventas a Google Ads (evaluado 10/11):** desde el 15/6/2026 la importación offline pasó a la Data Manager API; se recomienda empezar con conversiones mejoradas para clientes potenciales (teléfono o correo con hash). No se instaló nada; prototipo pendiente.

## 6. Marco de KPIs

| Frente | Indicadores clave |
|---|---|
| Pauta | Gasto vs tope, CPL etiquetado, citas atribuibles, % impresiones perdidas por presupuesto |
| CRM | Leads por día y origen, % con etiqueta (meta 100 %), % Nuevo→En conversación < 1 h, ganados por origen |
| Agentes | Datos inventados (meta 0), urgencias con dirección en el primer mensaje (100 %), traspasos con motivo (≥ 90 %), primera respuesta humana < 30 min |
| Web y SEO | Sesiones, clics a WhatsApp, posiciones, LCP móvil < 2,5 s, TTFB < 0,8 s |
| Reputación | 4 reseñas nuevas/mes por sede, ≥ 90 % respondidas, respuesta < 48 h |

Pendiente: homologar la definición de "conversión" entre Google y Meta, anclada a citas reales en Kommo.
