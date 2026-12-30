# 08 · Portafolio profesional — caso de estudio

*Separado de la documentación operativa; cifras agregadas, sin datos de clientes ni pacientes.*

## Reto y enfoque

**Reto:** un ecosistema digital con herramientas pero sin integración, trazabilidad ni disciplina de medición. El cuello de botella era operativo, no tecnológico.
**Enfoque:** auditar antes de implementar, ordenar antes de automatizar, y separar responsabilidades (marketing genera, comercial cierra, operación retiene) para medir cada frente con sus KPIs.

## Qué se construyó (mayo–diciembre 2026)

- **Sistema Documental Vivo** versionado en GitHub, con memoria histórica trazable.
- **Medición:** GA4 con eventos clave, Tag Manager, estándar de UTM y etiquetas de origen en Kommo.
- **CRM:** Kommo reactivado como sistema de medición; embudo único; **cruce nocturno con el call center** (Apps Script y Python, en `scripts/`) que mueve etapas y carga ventas para calcular costo por paciente.
- **Pauta con reglas de corte** declaradas de antemano, y diagnóstico de que las "conversiones" de plataforma no eran pacientes.
- **Agentes de IA:** agente de atención en producción para la Tienda de Mascotas (desde el 5/11), agente de IA en redes con bot de respaldo para urgencias (piloto desde el 21/12), evaluación de un asistente con la API de Claude, batería de pruebas.
- **Sistema autónomo (fase 1, 28/12):** vigilantes del sitio y de los mensajes, revisión de enlaces, lectura diaria de SEO y ronda diaria con propuestas; ninguna acción sin aprobación.
- **Reputación:** programa propio conectado a la API de Google, con aprobación humana en cada respuesta.
- **Documentación:** siete manuales de procedimiento, con pantallazos, para que otra persona pueda operar cada frente.
- **Web y SEO:** datos reales de GA4 y Search Console, rediseño de tres sedes, plan de velocidad.

## Caso: un agente de IA de atención por WhatsApp, de los datos a producción

1. **Datos:** 135 conversaciones reales anonimizadas (12.438 mensajes en la línea de la tienda, 2020–2026) → intenciones, reglas de negocio y objeciones.
2. **Alcance acotado:** solo atiende donde no hay personas; no confirma existencias, precios ni dosis; ante la duda traspasa con etiqueta.
3. **Reglas explícitas y probables:** reglas de oro, una única regla de urgencias, glosario, frases de prueba antes de publicar.
4. **Producción con observación:** lanzamiento el 5/11, lectura de conversaciones reales y KPIs desde el primer día.

**Mi participación (con precisión):** diseñé y curé la base de conocimiento y las reglas, analicé y anonimicé los datasets, definí alcance, etiquetas y KPIs, probé y leí conversaciones reales, gestioné riesgos y proveedor, y construí el cruce nocturno y la medición. **No** hice el motor del agente: HUBU es la plataforma de un proveedor; el trabajo es de ingeniería de conocimiento, evaluación y operación.

**Resultados:** 0 datos inventados y 0 dosis en 38 conversaciones de la revisión 18–24/11; mediana de primera respuesta humana en horario de 16 min; una urgencia real atendida con la dirección en el primer mensaje. **El cuello de botella era la cobertura humana, no el agente.**

## Aprendizajes para narrar

- Más herramientas no resuelven problemas de proceso; la trazabilidad vale más que el volumen (20 leads trazados > 100 sin seguimiento).
- Un CRM es un sistema de disciplina. Las "conversiones" de una plataforma no son pacientes: hay que cruzar con el sistema comercial.
- Un agente se evalúa con conversaciones reales y KPIs de negocio; los guardarraíles pesan más que la gracia de las respuestas. Todo error corregido pasa a la batería de pruebas.
- Declarar de antemano qué resultado justifica un gasto y cuándo se detiene.

**Pendiente:** seleccionar evidencias visuales anonimizadas y publicar una versión pública separada de la documentación interna.
