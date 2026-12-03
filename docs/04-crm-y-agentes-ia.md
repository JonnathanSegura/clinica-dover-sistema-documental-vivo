# 04 · CRM (Kommo), bot, agentes de IA y QVET

*Corte: 3 de diciembre de 2026.*

## 1. Kommo: de CRM pausado a sistema de medición

| Fecha | Hito |
|---|---|
| May–ago | Auditoría: baja adopción, una sola línea integrada. Se pausa como sistema principal y sus conversaciones sirven de dataset para IA |
| 13/10 | Nueva auditoría: el problema es de proceso, no de plataforma (embudo mezclado, leads sin fuente, sin tareas) |
| 16–29/10 | **Reactivación:** WhatsApp del call center en coexistencia; embudo único "Dover - Atención" (Nuevo, En conversación, Cita agendada, Cita completada, Perdido); servicio y sede como campos y etiquetas; etiquetas de origen por un Salesbot silencioso; unificación del embudo viejo como archivo |
| 9/11 | El call center diligencia **directo en Kommo** (un lead por cita) |
| 24/11 | Cruce automático call center → Kommo funcionando (ver §2) |

**Diseño vigente:** etapas = avance del proceso; servicio, sede y canal = campos/etiquetas. Etiquetas únicas y autoexplicativas (Google por campaña, Meta por red, TikTok, directo). Un solo administrador de configuración. Una licencia Pro; los créditos de IA se reinician cada mes y no se acumulan. **HubSpot:** nunca se implementó (fue el plan de mayo); demo de evaluación con el proveedor el 3/12; Kommo está pagado por un año.

## 2. Cruce nocturno call center → Kommo (`scripts/`)

El call center registra resultados en una hoja; Kommo no los veía. El script cruza por **teléfono de 10 dígitos** y mueve etapas/carga precios, todo registrado en `Log_Cruce`. Reglas: simulación primero; solo avanza (un ganado nunca retrocede a perdido); no pisa precios existentes; regla de fecha para no atribuir ventas antiguas a leads nuevos; corre a las 22:00.
- **24/11:** la hoja leía la pestaña de octubre; ahora elige sola la del mes (requisito: pestañas con formato "MES AÑO"). Aplicó cambios de noviembre y una muestra de 11 leads coincidió con la hoja.
- **2/12:** corregida la falla conocida: ahora valida el canal de la fila antes de cargar una venta a un lead con origen Google.
- *Riesgos:* teléfonos mal digitados; la carga grande de ganados altera la medición por origen de noviembre; ≈ 130 ventas de la hoja sin lead en Kommo (no atribuibles a marketing).

## 3. Atención por Instagram y Facebook: agente de IA y bot v3

**Cronología:** 13/11 piloto de bot + agente → 18–20/11 solo el agente (bot v2 apagado, comentarios manuales) → 23/11 primera revisión semanal (funciona en lo básico; fallas de repetición, cierre de cita y transferencia silenciosa; corregido en la "carga 11": aviso al transferir, respuestas cortas, canal de Recursos Humanos, cierre de cita con enlace precargado) → **25/11 el agente se desactiva** por el congelamiento del pago de créditos y responde el **bot v3 (copia corregida del v2)**.

**Bot v3 (vigente, 2/12):**
- Dispara con mensajes privados de Instagram y Facebook Messenger (no WhatsApp; los comentarios quedan fuera y se atienden a mano). Pausa de un día.
- Un **enrutador de palabras clave** interpreta texto libre aun con un menú abierto. Sin coincidencia → etiqueta `sin-entender` + saludo con menú. "Hola/gracias" van al saludo; los emojis solos se ignoran. Revisión semanal de `sin-entender` para ampliar palabras clave.
- Menús con respuestas tomadas del entrenamiento del agente (citas y visita, pagos y precios, exámenes y cirugía), horarios de visita a hospitalizados, vacantes de Recursos Humanos y quejas (PQRSF). Solo da precio de valoración inicial y Plan Preventivo; agendar y todo lo que requiera una persona remite al WhatsApp del call center con su horario.
- **Urgencias:** dirección de Santa Bárbara + regla de dos números (turno de la asesora / recepción fuera de turno).
- Límites de Meta respetados (ver `01`). No ofrece médico a domicilio.

**Agente de IA (Kommo):** sigue desactivado por presupuesto de créditos; se entrena en paralelo (30 pautas) y hay plan de cambio y 20 pruebas críticas listos. Un bot en la conversación bloquea al agente: al aprobar créditos se apaga el v3 y se reactiva el agente. *Dato clave (2/12):* el tráfico real por mensajes privados de IG/FB es mínimo (114 mensajes en 6 días, 2 clientes reales) frente a ≈ 2.500 por WhatsApp → el argumento de presupuesto debe apuntar a un **piloto en el WhatsApp del call center**, no a redes.

**Alternativa evaluada (26/11): asistente con la API de Claude.** Prototipo de 20 preguntas con dos modelos: el mayor cumplió las 20 reglas; el menor falló ≈ 3. Costo calculado (no medido) muy inferior al del agente actual. Falta medir con clave de prueba, verificar la llamada externa desde Kommo y el silencio cuando atiende la asesora. Requiere autorización de gerencia (Ley 1581). Decisión entre créditos, asistente propio o cambio de CRM: gerencia.

## 4. Agente de la Tienda de Mascotas (HUBU), en producción desde el 5/11

Agente conversacional sobre el WhatsApp de la tienda, en la plataforma de un proveedor (HUBU) y la bandeja de atención de la línea. Atiende donde no hay personas (fuera del horario de las asesoras, domingos y festivos). **Alcance acotado:** no confirma existencias, precios ni dosis; no agenda citas; ante la duda, traspasa con etiqueta de motivo (`urgencia`, `medicamento`, `pedido`, `dato_por_confirmar`, `queja`…). Conectarlo o encenderlo exige orden expresa del responsable; todo cambio de reglas se prueba en borrador antes de publicar.

```mermaid
flowchart LR
    C[Cliente por WhatsApp] --> B[Bandeja de atención]
    B --> A[Agente: base de conocimiento + reglas de oro]
    A -->|dentro de alcance| C
    A -->|urgencia: dirección de Santa Bárbara + etiqueta| C
    A -->|fuera de alcance: traspaso con etiqueta| H[Equipo humano]
    H --> K[(Seguimiento)]
```

**Base de conocimiento:** 25 categorías de 100 conversaciones anonimizadas de Kommo + 35 conversaciones de la línea de la tienda (12.438 mensajes, 2020–2026). Hallazgo: el volumen más repetitivo no son las citas sino **magistrales, productos y domicilios**, atendidos 100 % por personas. Reglas de negocio: magistral = fórmula legible, cotización con laboratorio externo y pago anticipado; los descuentos del plan no cubren magistrales; domicilio requiere dirección y datos de facturación.

**Resultados:** primer corte (5–9/11): 37 conversaciones, agente respondió 62 %, pasó 65 % de las atendidas, 1 dato inventado (clínica inexistente → regla de oro). Revisión 18–24/11 (61 conversaciones): 0 datos inventados, 0 dosis, mediana de primera respuesta humana en horario 16 min.
**Hallazgo central: el cuello de botella no es el agente sino la operación humana** — traspasos sin respuesta, traspasos del domingo con 16–25 h de espera, saludo automático con horario viejo, un reclamo tratado como pregunta, promesas de gestiones que el agente no controla, afirmación errónea de atención 24/7, lista de números excluidos vacía.
**Cruce con el agente de Kommo (24/11):** a Kommo falta llevar la pauta de quejas; a la tienda, no responder a "ok"/emojis, regla de proveedores y no prometer gestiones. Pendiente: criterio único de "nuestra asesora" frente a "asesora humana".

## 5. QVET (firma digital y WhatsApp API)

Avance técnico global estimado 75–80 %, sin despliegue organizacional completo. *Firma digital* (tablet, enlace, plantillas Word con campos combinables; un documento firmado no se elimina y queda ligado a cliente/mascota) y *WhatsApp API* (recordatorios y conversaciones multiusuario). **Regla:** una línea vinculada a QVET no se registra en WhatsApp Business tradicional, ni se conecta a Kommo o al agente hasta validación técnica formal (decisión del 13/8). **Pendientes:** arquitectura QVET–agente–WhatsApp–call center, piloto controlado, plantillas oficiales, responsables, capacitación y SOP.
