# 07 · Cronología y pendientes

*Corte: 3 de diciembre de 2026. Cuando un pendiente se completa se elimina de aquí y, si aporta valor, queda en la cronología.*

## 1. Cronología (hitos)

| Fecha | Área | Hito |
|---|---|---|
| May 2026 | Gobierno | Kickoff (8–15/5): rol de Marketing Digital y Growth, plan 30-60-90, RACI, HubSpot como CRM *planeado* (ver `archivo/`) |
| May | CRM | Auditoría de Kommo: baja adopción → se pausa y se prioriza pauta medible |
| Jun | Pauta | Google Ads Urgencias 24/7 (9/6) y Meta (Tienda de Mascotas y Rappi); dirección aprueba subir presupuestos |
| Jul | IA / SEO | Primer dataset (100 conversaciones en 25 categorías); auditoría SEO de Urgencias (22/7) y publicación (29/7) |
| Ago | Gobierno | Directiva de sede única (3/8, luego reemplazada); riesgo QVET–HUBU (13/8); Fase 0 técnica (14/8); histórico maestro y reorganización del repo (15/8) |
| Sep | Web / Medición | Limpieza de plugins (≈ 30 % más rápido); GA4 revela 0 conversiones (21/9); Customer Match y Política de Datos v2 (30/9) |
| Oct | CRM | Auditoría (13/10) y **reactivación de Kommo** (16–29/10): coexistencia, embudo único, etiquetas, cruce nocturno (26/10) |
| 27/10 | Gobierno | **Directiva de tres sedes**; abre Dover \| Bivett de la 116 (26/10) |
| 28/10 | Meta | Campaña de Reconocimiento con línea base |
| 3–5/11 | Pauta / IA | Search Urgencias v2 (3/11); canal DiDi por vía manual (4/11); **agente de la Tienda en producción** (5/11); eventos GA4 y estándar de UTM (5/11) |
| 9–13/11 | CRM | Call center diligencia en Kommo (9/11); nuevo horario de una asesora y piloto de bot+agente en redes (13/11) |
| 17–20/11 | Pauta / IA | Clic a WhatsApp como conversión principal; Demand Gen de Urgencias; Valoración y Seguidores en Meta; cargas 1–10 al agente; plan de salida de la herramienta de reseñas |
| 23/11 | IA | Carga 11 y primera revisión semanal del agente en redes |
| 24/11 | CRM / Pauta | Cruce call center → Kommo aplicado a noviembre; revisión del agente de la Tienda; auditoría cruzada de reglas de agentes |
| 25/11 | Operación / IA | Tríptico de hospitalización y regla de urgencias por turno; **se desactiva el agente y entra el bot v3** |
| 26/11 | Pauta / IA | Se pausan Demand Gen y Seguidores; campaña Gabrica 15 % (27–28/11); prototipo de asistente con la API de Claude |
| 1/12 | Pauta | Search Urgencias sigue en diciembre con presupuesto base y revisión el 15/12; la cuenta de Meta aparece inhabilitada por pago pendiente |
| 2/12 | CRM | Bot v3 con enrutador de palabras clave; cruce nocturno valida el canal; plan de cambio bot → agente con 20 pruebas críticas |
| 3/12 | CRM | Demo de HubSpot con el proveedor (SMK) |

## 2. Pendientes por prioridad

**Alta**
1. **Decisión de gerencia sobre la IA conversacional:** créditos del agente, asistente propio con la API de Claude (medir costo real con una clave de prueba) o cambio de CRM tras la demo. Mientras tanto opera el bot v3; el piloto debería apuntar al WhatsApp del call center.
2. **Pauta:** definir el tope de diciembre; recarga de fondos de Google y pago pendiente de Meta (gerencia); apagar campañas antiguas de Meta con interruptor encendido antes de arreglar el pago; revisión de Search Urgencias el 15/12.
3. **Medir pacientes:** que el call center marque etapas y citas en Kommo; revisar `Log_Cruce` tras la corrección del 2/12; vigilar el formato "MES AÑO" de la pestaña mensual.
4. **Agente de la Tienda:** responder traspasos sin respuesta, definir quién atiende los de domingo, corregir el saludo con horario viejo, quitar promesas de gestiones, reglas de reclamos y proveedores, números excluidos, batería de 20 frases antes de cada publicación.
5. **Bot v3:** pruebas en vivo (comentario de FB, pasantía, emoji solo), revisión semanal de `sin-entender`, ramas nuevas (pagos, resultados, certificado, médico específico, queja); en el agente: pauta de quejas y probar urgencias fuera de horario; corregir horarios viejos en fuentes de conocimiento.
6. **Reputación (antes de fin de diciembre):** exportar Insights, montar la hoja y el flujo semanal, aprobar borradores, reactivar publicaciones de Google, responder a mano las 5★ antiguas de Facebook.

**Media**
- Barrer el horario nuevo del call center en Google Business Profile, Meta, WhatsApp Business y plantillas; actualizar Google Business Profile, Linktree y redes con los servicios de Chicó.
- Sitio: línea base de velocidad y fases 1–3, ALT, Open Graph, unificar fichas de Google, páginas locales, vigilar posiciones tras el cambio de Chicó.
- DiDi: conciliar catálogo, festivos, contrato y pagos, stock real. Indexación de las tiendas en la plataforma de domicilios.
- Campaña de reseñas por QR/WhatsApp (falta base con consentimiento). Aplicar el estándar de UTM. Negativas en Urgencias. Prototipo de devolución de ventas a Google Ads (Data Manager API).
- Decisión legal de gerencia sobre la autorización de datos.

**Sin actualización reciente (verificar vigencia):** QVET (arquitectura, piloto, plantillas, capacitación), taxonomía de WooCommerce, permisos de backups, lectura de datos publicitarios con conector (pausada por límite de plan).
**Estratégica:** Centro de Inteligencia Digital, MVP de App Dover, Programa de Medicina Preventiva; portafolio público (ver `08`).
