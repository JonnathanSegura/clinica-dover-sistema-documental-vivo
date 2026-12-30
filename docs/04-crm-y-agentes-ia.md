# 04 · CRM (Kommo), bot, agentes de IA y QVET

*Corte: 30 de diciembre de 2026.*

## 1. Kommo: de CRM pausado a sistema de medición

| Fecha | Hito |
|---|---|
| May–ago | Auditoría: baja adopción, una sola línea integrada. Se pausa como sistema principal y sus conversaciones sirven de dataset para IA |
| 13/10 | Nueva auditoría: el problema es de proceso, no de plataforma (embudo mezclado, leads sin fuente, sin tareas) |
| 16–29/10 | **Reactivación:** WhatsApp del call center en coexistencia; embudo único "Dover - Atención" (Nuevo, En conversación, Cita agendada, Cita completada, Perdido); servicio y sede como campos y etiquetas; etiquetas de origen por un Salesbot silencioso; unificación del embudo viejo como archivo |
| 9/11 | El call center diligencia **directo en Kommo** (un lead por cita) |
| 24/11 | Cruce automático call center → Kommo funcionando (ver §2) |

**Diseño vigente:** etapas = avance del proceso; servicio, sede y canal = campos/etiquetas. Etiquetas únicas y autoexplicativas (Google por campaña, Meta por red, TikTok, directo). Un solo administrador de configuración. Una licencia Pro; los créditos de IA se reinician cada mes y no se acumulan. **HubSpot:** nunca se implementó (fue el plan de mayo); la demo con el proveedor fue el 3/12 y no hay decisión de cambio; Kommo está pagado por un año.

## 2. Cruce nocturno call center → Kommo (`scripts/`)

El call center registra resultados en una hoja; Kommo no los veía. El script cruza por **teléfono de 10 dígitos** y mueve etapas/carga precios, todo registrado en `Log_Cruce`. Reglas: simulación primero; solo avanza (un ganado nunca retrocede a perdido); no pisa precios existentes; regla de fecha para no atribuir ventas antiguas a leads nuevos; corre a las 22:00.
- **24/11:** la hoja leía la pestaña de octubre; ahora elige sola la del mes (requisito: pestañas con formato "MES AÑO"). Aplicó cambios de noviembre y una muestra de 11 leads coincidió con la hoja.
- **2/12:** corregida la falla conocida: ahora valida el canal de la fila antes de cargar una venta a un lead con origen Google.
- **21/12:** la auditoría encontró el cruce en "sin cambios" desde el 1/12. Causas: la hoja entregaba las fechas como número de serie y la regla de canal del 2/12 bloqueaba las filas de WhatsApp, que son casi todas. Se corrigieron ambas, se simuló primero y esa noche aplicó 266 cambios; el 22/12 aplicó 15 más, sin errores. *Lección: un proceso automático que no reporta cambios durante días es una alerta, no una buena noticia.*
- **29/12:** sigue aplicando (39 cambios esa noche).
- *Riesgos:* teléfonos mal digitados o no visibles (hay clientes de WhatsApp con nombre de usuario, que llegan sin número); la carga grande de ganados altera la medición por origen de noviembre; ≈ 130 ventas de la hoja sin lead en Kommo (no atribuibles a marketing).

## 3. Atención por Instagram y Facebook: agente de IA

**Cronología:** 13/11 piloto de bot y agente → 20/11 solo el agente → 25/11 agente apagado por créditos y bot v3 en su lugar → **21/12 el agente vuelve como piloto** en los mensajes privados de Instagram y Facebook, con autorización de gerencia. El bot v3 queda sin disparador, como reversa. Los comentarios se siguen atendiendo a mano. El paso siguiente es el WhatsApp del call center, donde está casi todo el volumen (2.632 mensajes entre el 21 y el 27/12; 382 fuera de horario).

**Dos agentes, un solo conocimiento (29/12):** el de redes está encendido. El del WhatsApp del call center está **preparado y apagado**; su salida está prevista para el 4/1, con autorización ese día y solo fuera del turno de la asesora. Toda corrección se aplica y se prueba en los dos.

**Cómo trabaja hoy:**
- **Primer mensaje:** responde la pregunta y al final agrega el aviso corto de tratamiento de datos. En el segundo pide nombre, mascota y celular. Tutea, con tono cercano y sin adular.
- **Precios:** los mismos que da la asesora. Agendar y todo lo que requiera una persona se remite al WhatsApp del call center.
- **Urgencias:** pide ir de inmediato a Santa Bárbara, con la dirección, y agrega el WhatsApp de la asesora. Recepción solo si no le responden. Un **bot de respaldo** detecta palabras clave (golpe, herida, veneno, convulsión…), espera 45 segundos y solo responde si el agente no lo hizo. Desde el 28/12, un aviso interviene si a los 3 minutos nadie contestó.
- **Conocimiento (22/12):** base única de diez fuentes por tema, armada con respuestas reales del call center, más perfiles de laboratorio y calendario de festivos. Las fuentes anteriores quedan apagadas, no borradas.

**Lecciones de configuración en Kommo:**
- Las **reglas y sus acciones mandan sobre las pautas**, y las fuentes también pesan más: si el agente insiste en un dato, buscarlo ahí primero.
- Un caso especial (por ejemplo, el orden de las sedes) necesita su propia regla con una condición precisa; con pautas solas acertaba 1 de 3 veces.
- En chats de prueba muy largos llegó a inventar teléfonos: los números exactos van escritos en el rol.
- Un disparador de cierre automático pensado para redes cerró 12 conversaciones de WhatsApp al guardarlo. Se retiró en un minuto: probar todo disparador sobre un lead de prueba.
- Al editar etiquetas por API, agregar o quitar de a una; reemplazar la lista borra las demás.

**Vigilancia (28/12):** un programa revisa cada 15 minutos los mensajes sin responder y avisa por correo; las menciones y los videos compartidos solo se anotan.

**Riesgos abiertos:** el filtro de contenido de Kommo bloquea algunos mensajes de urgencia ("atropellado", "se fracturó") y el agente no los contesta; el bot debería cubrirlos (falta probar ese caso) y tiene una pausa mínima de 5 minutos entre disparos. Falta validar varios casos con mensajes reales antes de pasar a WhatsApp.

**Alternativas evaluadas:** un asistente propio con la API de Claude (prototipo de 20 preguntas, 26/11; costo calculado menor, sin medir) y una plataforma externa de contact center con agentes de IA (diciembre). Ninguna tiene decisión.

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
**Hallazgo central: el cuello de botella no es el agente sino la operación humana** — traspasos sin respuesta, traspasos del domingo con 16–25 h de espera, saludo automático con horario viejo, un reclamo tratado como pregunta y promesas de gestiones que el agente no controla.
**Interrupción (26/11 al 21/12):** la línea dejó de sincronizar con la bandeja y el agente no recibió mensajes durante 25 días, aunque los paneles la mostraban conectada. Se reconectó el 21/12; lo que entró en ese lapso no se recuperó. Al 22/12, 40 conversaciones nuevas y mediana de 10 min entre el traspaso y la respuesta humana. *Lección: vigilar los mensajes entrantes por día, no el estado "conectado".*
**Publicado el 30/12:** el saludo fijo solo sale en la primera respuesta y se borró una sección que contradecía a otra; falta confirmarlo con un mensaje real.
**Correcciones pendientes del agente:** horario del call center, regla de urgencias por turno, no contestar "gracias" cuando ya atiende una persona, lista de números excluidos y qué hacer ante una imagen sin texto.
**Cruce con el agente de Kommo (24/11):** a Kommo falta llevar la pauta de quejas; a la tienda, no responder a "ok"/emojis, regla de proveedores y no prometer gestiones. Pendiente: criterio único de "nuestra asesora" frente a "asesora humana".

## 5. QVET (firma digital y WhatsApp API)

Avance técnico global estimado 75–80 %, sin despliegue organizacional completo. *Firma digital* (tablet, enlace, plantillas Word con campos combinables; un documento firmado no se elimina y queda ligado a cliente/mascota) y *WhatsApp API* (recordatorios y conversaciones multiusuario). **Regla:** una línea vinculada a QVET no se registra en WhatsApp Business tradicional, ni se conecta a Kommo o al agente hasta validación técnica formal (decisión del 13/8). **Pendientes:** arquitectura QVET–agente–WhatsApp–call center, piloto controlado, plantillas oficiales, responsables, capacitación y SOP.
