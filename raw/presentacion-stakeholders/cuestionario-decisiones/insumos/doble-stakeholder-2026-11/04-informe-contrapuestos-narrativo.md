# Informe de mesa — once decisiones contrapuestas (Juan y Agustín)

Documento para discusión entre stakeholders de GoodApps. Resume **tema**, **contexto**, **respuesta de cada uno** y **seguimiento sugerido**.

Las **43 definiciones con impacto en diseño** ya se volcaron a la especificación (**DEC-121…DEC-163**, 30-11-2026); ver `08-informe-aplicacion-43-definiciones.md`. **Este informe** cubre solo los **11 contrapuestos** aún sin DEC; cada cierre requiere nueva DEC o actualización de `02`.

**Origen:** exportes del cuestionario del 27–28 de noviembre de 2026.

**Revisión Juan (post-mesa, ~01-12-2026):** en cada ítem figura **Revisión Juan** (misma versión que `04-informe-contrapuestos-narrativo.docx`). No reemplaza la respuesta original del export; aclara matices.

**Validación temporal firme (Juan):** la revisión devuelta en el `.docx` se toma como **posición firme provisional** del stakeholder para cerrar spec y registrar DEC, hasta ratificación explícita posterior o corrección escrita. No hace falta una segunda ronda de “OK” ítem por ítem si la revisión ya matiza o confirma la postura. La propuesta de Agustín (`05-propuesta-acuerdo-contrapuestos-agustin.md`) es el **texto de acuerdo objetivo** donde encaja con esa revisión.

---

## 1. PA-CON-10 — Momento del asiento de cobros en caja

**Tema.** En qué instante contablemente se registran los cobros que entran por caja: al confirmar cada pago, al cerrar la caja, o al rendir a tesorería.

**Contexto.** La decisión afecta la conciliación entre caja operativa y contabilidad general, y la capacitación de cajeros y contadores. ProCoop históricamente asentaba al cerrar la caja (referencia P3100). La spec recomienda contabilizar al confirmar el pago y exigir cajas cerradas para el cierre de período. Bloquea RF-CON-064.

**Opciones de referencia.**  
A (recomendada): al confirmar el pago.  
B: al cerrar la caja (como ProCoop).  
C: al rendir a tesorería.

**Respuesta de Agustín.** Opción **A** — contabilizar al confirmar el pago.

**Respuesta de Juan.** Opción **B** — mantener el criterio de ProCoop, contabilizar al cierre de caja.

**Seguimiento sugerido.** Definir si la prioridad es **continuidad operativa** con cooperativas que vienen de ProCoop (cierre de caja) o **mayor granularidad contable** en tiempo real. Acordar un único evento contable estándar y, si hace falta, período de transición o parámetro por tenant. Validar impacto en cierre mensual y en reportes de caja del día.

**Revisión Juan.** Durante la caja abierta pueden anularse operaciones; contabilizar al confirmar el pago genera asiento y contraasiento por cada anulación y “ensucia” la contabilidad. Por eso mantiene registrar al **cierre de caja**. **Verificar con contador.**

---

## 2. PA-FIS-26 — IVA 27 % según uso del suministro (DEC-102)

**Tema.** Si y cómo se aplica la alícuota del 27 % a responsables inscriptos según el **uso** del inmueble (residencial, comercial, etc.) y qué servicios entran en la matriz.

**Contexto.** La matriz `vatRateMatrix` admite condiciones por clase de uso del inmueble; hoy el 27 % está acotado en la spec y la decisión DEC-102 fija el marco. Impacta facturación de servicios públicos y catálogo de usos (M01).

**Opciones de referencia.** La recomendada del índice formaliza reglas según matriz y uso; Juan amplía el alcance por texto libre.

**Respuesta de Agustín.** Opción **A** — alineada con la recomendación del cuestionario, sin ampliación adicional.

**Respuesta de Juan.** **Otra:** indica que el 27 % correspondería para **inscriptos, monotributistas y no categorizados** en servicios públicos (energía eléctrica, gas natural, agua y telefonía).

**Seguimiento sugerido.** Contador fiscal y responsable de facturación: listar **combinaciones titular × servicio × alícuota** que cada uno asume. Decidir si el producto implementa solo la matriz cerrada de la spec o la lista ampliada que propone Juan. Documentar en DEC si se extiende DEC-102.

**Revisión Juan.** Además del 27 % en servicios públicos, hay excepciones por **característica de cuenta** (ej. equipos de riego registrados y aceptados por ERSeP → IVA 10,5 %), no solo por responsabilidad tributaria. **Verificar con contador.**

---

## 3. PA-INS-07 — Criterios de elegibilidad del padrón (votación)

**Tema.** Qué deudas o condiciones **inhabilitan** a un socio para constar en el padrón electoral: deuda de capital, de servicios, ambas, o reglas del estatuto.

**Contexto.** En ProCoop el filtro depende del estatuto y de distintos tipos de deuda (capital vs facturas). Es un tema **societario** y sensible para cada cooperativa.

**Opciones de referencia.** El índice ofrece paquetes predefinidos; la realidad en terreno suele ser “según estatuto”.

**Respuesta de Agustín.** Opción **A** del cuestionario — regla estándar del índice.

**Respuesta de Juan.** **Otra:** depende del **estatuto**; en general no puede votar quien tiene **deuda vencida de cualquier índole**, sin considerar morosos con **plan de pago al día**.

**Revisión Juan.** **Configurable según estatuto.**

**Seguimiento sugerido.** Decidir si GoodApps entrega **reglas parametrizables por tenant** (estatuto + tipos de deuda + planes) o un **comportamiento fijo**. Involucrar legal / asambleas. Dejar escrito qué pasa con planes de pago y con deuda no vencida.

---

## 4. PA-PER-04 — CUIL calculado desde DNI y sexo

**Tema.** Si el sistema **propone o calcula** el CUIL a partir de DNI y sexo al cargar una persona.

**Contexto.** ProCoop generaba y guardaba el CUIL; puede no coincidir con el registral (prefijos 23/24, cambios de sexo). La opción recomendada es proponer como “no verificado” hasta validar con ARCA. Bloquea migración del CDI y RN-PER-006.

**Opciones de referencia.** A: proponer no verificado. B: no calcular. C: usar como válido (estilo ProCoop).

**Respuesta de Agustín.** **Otra:** **no**, carga **manual** del CUIL.

**Respuesta de Juan.** **Otra:** **sí** — que se proponga o calcule.

**Seguimiento sugerido.** Prioridad alta: son posturas **opuestas**. Definir política única de **alta de persona** (asistencia al operador vs cero inferencia). Afecta calidad de datos fiscales y migración desde ProCoop. Si se adopta propuesta, aclarar que no se use fiscalmente hasta verificación.

**Revisión Juan.** **Proponer hasta verificación** (alineado con opción A del índice, no con carga manual sin propuesta).

---

## 5. PA-PER-05 — Verificación en el padrón de ARCA

**Tema.** **Cuándo** el sistema consulta ARCA y con qué credenciales (alta, cambios, periódico, solo a pedido).

**Contexto.** ProCoop consultaba en contextos acotados; el servicio tiene límites y requiere certificado. La opción recomendada es verificación al alta, al cambio de CUIT y revalidación periódica configurable.

**Respuesta de Agustín.** Opción **A** — diseño recomendado del índice (verificación activa en altas/cambios y ciclo periódico).

**Respuesta de Juan.** **Otra:** consultar ARCA **solo cuando la condición fiscal es distinta de Consumidor Final o No categorizado** — menos llamadas y menor costo operativo.

**Seguimiento sugerido.** Equilibrar **cumplimiento fiscal** y **volumen de consultas**. Decidir si la regla de Juan se implementa como filtro sobre la opción A o reemplaza el diseño estándar. Acordar manejo de certificados (plataforma vs tenant).

**Revisión Juan.** Al alta, al cambio de CUIT y periódica, **solo si tiene CUIT y no es consumidor final** (filtro sobre opción A).

---

## 6. PA-PER-08 — Efectos del fallecimiento de un titular

**Tema.** Qué hace el sistema al registrar el fallecimiento: bajas de adhesiones, tareas, cortes de servicio, cambio de titularidad.

**Contexto.** ProCoop daba de baja adhesiones y beneficios, generaba tareas, y **no cortaba servicios** automáticamente. La opción recomendada incluye registro con evidencia, bajas selectivas y tareas de sucesión sin cambiar facturación de golpe.

**Respuesta de Agustín.** **Otra:** **“Idem ProCoop”** — replicar el comportamiento actual del legado.

**Respuesta de Juan.** **Otra:** marcar fallecido y **activar pedido de cambio de titularidad** (énfasis en sucesión explícita).

**Seguimiento sugerido.** Comparar paso a paso el flujo ProCoop vs lo que pide Juan. Decidir si GoodApps **mejora** el proceso (workflow de titularidad) o **paridad** con legado. Definir qué ven operadores y socios en portal y qué tareas quedan para backoffice.

**Revisión Juan.** INAES (1–10 ene.) cruza con entes oficiales y observa fallecidos; conviene **marcar** y canalizar **cambio de titularidad / transferencia de acciones** según resolución de depuración, sin asumir corte automático distinto del legado sin validar.

---

## 7. PA-PER-09 — Cuenta principal y titular sin cuentas

**Tema.** Si todo titular activo debe tener **exactamente una cuenta principal** o pueden existir excepciones (solicitante sin cuenta, normas V2).

**Contexto.** El relevamiento V2 dejó excepciones explícitas (2374, 3164, 3193, 2324). La opción A del índice ordena una principal si hay cuentas y estados “solicitante” sin cuenta.

**Respuesta de Agustín.** Opción **A** — regla recomendada del índice.

**Respuesta de Juan.** **Otra:** **no necesariamente** — mayor flexibilidad de estados del titular.

**Seguimiento sugerido.** Decidir rigidez del modelo de titular–cuenta para **CRM, facturación y socios**. Si se admite flexibilidad, documentar estados permitidos y reportes que no asuman “siempre una principal”.

**Revisión Juan.** Para cuenta corriente conviene **al menos una cuenta** (no necesariamente marcada principal) para ventas sin servicio conectado.

---

## 8. PA-STK-01 — Método de costeo de existencias

**Tema.** Método de costeo perpetuo (PPP, PEPS, promedio ponderado) y alcance por artículo, depósito o tenant.

**Contexto.** ProCoop usaba PEPS; el índice recomienda PPP móvil por artículo a nivel tenant. Juan nombra explícitamente **promedio ponderado** actualizado en cada movimiento — cercano contablemente a PPP pero redacción distinta.

**Respuesta de Agustín.** Opción **A** — PPP móvil por artículo (recomendada en spec).

**Respuesta de Juan.** **Otra:** costeo contable por **promedio ponderado** actualizable con cada compra, venta o uso.

**Seguimiento sugerido.** Que contabilidad y stock validen si “promedio ponderado” de Juan es **equivalente** a la opción A del producto o exige otro motor. Evitar implementar dos semantics. Afecta O3, O8 y conciliación con ProCoop en migración.

**Revisión Juan.** El **promedio ponderado es equivalente** a la opción A sugerida (PPP móvil por artículo).

---

## 9. PA-TES-09 — Fuente de cotizaciones de moneda extranjera

**Tema.** De dónde se toman las cotizaciones (BCRA, AFIP/ARCA, manual, tabla propia).

**Contexto.** ProCoop permitía cotizaciones manuales (`COT_DOL`). FIC 11.3 menciona fuentes oficiales.

**Opciones de referencia.** B en el cuestionario suele apuntar a fuente institucional con reglas definidas en el anexo.

**Respuesta de Agustín.** **Otra:** **BCRA**, con posibilidad de **carga manual** en tabla de cotizaciones y en operaciones.

**Respuesta de Juan.** Opción **B** del cartel (sin ampliación en el export).

**Seguimiento sugerido.** Unificar en un requisito: fuente primaria BCRA, **fallback manual obligatorio** (como pide Agustín) y confirmar que la letra B del índice lo cubre. Redactar regla para días sin cotización oficial.

**Revisión Juan.** Fuente **ARCA, BCRA o Banco Nación** (configurable por tenant), con **carga manual** de respaldo.

---

## 10. PA-TES-11 — Retenciones recibidas y cómputo fiscal

**Tema.** Si al aceptar una rendición las **retenciones recibidas** pasan **automáticamente** al cómputo fiscal o requieren verificación previa.

**Contexto.** RN-09 y CTR-TES-16. Riesgo de computar certificados no recibidos físicamente vs carga operativa.

**Opciones de referencia.** A: configurable por tenant, desactivado por defecto. B: siempre automática. C: siempre manual.

**Respuesta de Agustín.** Opción **B** — **siempre automática** al aceptar la rendición.

**Respuesta de Juan.** Opción **A** — **configurable**, desactivado por defecto (tesorería verifica antes).

**Seguimiento sugerido.** Mesa con tesorería y fiscal: decidir **default del producto** y si es parámetro por tenant. Si default es manual/configurable, documentar proceso de verificación de certificados.

**Revisión Juan.** **Sostiene opción A** (configurable, desactivado por defecto).

---

## 11. PA-VEN-02 — Modelo fiscal de la venta en cuotas

**Tema.** Si la venta financiada se **factura por el total al emitir la venta** (factura en cuotas + crédito fiscal) o **se factura cada cuota** por separado.

**Contexto.** ProCoop admitía ambos modos; impacta IVA, percepciones y libro IVA. Bloquea RF-VEN-058/059 y casos de uso de ventas.

**Opciones de referencia.** A (recomendada): configurable, default factura total al vender. B: siempre por cuota. C: siempre factura total.

**Respuesta de Agustín.** Opción **C** — **siempre** facturar por el **total** al vender.

**Respuesta de Juan.** Opción **A** — **configurable** por plan/concepto, con default “factura total al vender”.

**Seguimiento sugerido.** **Prioridad alta** junto con PER-04. Agustín fija un solo modelo; Juan pide flexibilidad con default. Contador y área comercial deben elegir: ¿solo total?, ¿solo cuota?, ¿parametrizable? Definición impacta implementación O8/O11 y migración de prácticas por cooperativa.

**Revisión Juan.** **Configurable; facturar por el total** (default como opción A del índice).

---

## Cierre con validación firme de Juan + propuesta Agustín (~01-12-2026)

| PA | Acuerdo de diseño (texto a DEC) | Juan (firme prov.) | Agustín | ¿DEC spec? |
|---|---|---|---|---|
| PER-04 | CUIL propuesto, no verificado hasta ARCA | Sí | Propuesta A | **Sí** — trámite |
| PER-05 | A + solo con CUIT y no CF/NC | Sí | Sí | **Sí** — matiz PRM |
| PER-08 | Fallecimiento: opción A + tarea transferencia / INAES | Sí | Sí | **Sí** — trámite |
| PER-09 | A + excepciones; cuenta para venta sin servicio | Matiz cuenta comercial | A + consulta caso | **Sí** — nota en DEC |
| STK-01 | PPP móvil; costeo opcional por tenant | Equivalente A | Sí | **Sí** — trámite |
| VEN-02 | Configurable; default factura total | Sí | Cede a A | **Sí** (+ contador opcional) |
| TES-09 | ARCA/BCRA/BNA + manual | Sí | Sí | **Sí** (+ contador elige fuente) |
| TES-11 | A; default verificación tesorería | Sostiene A | Cede a A | **Sí** — trámite |
| INS-07 | Padrón configurable por estatuto | Sí | Sí | **Sí** (+ defaults piloto) |
| FIS-26 | A desactivada; insumo Juan al contador | + riego 10,5 % por cuenta | Sí | **Condicional** contador |
| **CON-10** | Agustín: A default + resumen al cierre (`PRM-CON-025`) | **Firme: B** | A | **Único contrapuesto** |

**Resumen:** volcado a especificación **01-12-2026** como **DEC-164…174** (`07-aplicacion-oleada-15-contrapuestos.md`, `06-checklist-contrapuestos-11.md`). **PA-CON-10:** compromiso DEC-169 (default al confirmar pago; tenant puede cierre de caja). **PA-FIS-26 / PA-TES-09:** activación y fuente siguen pendientes de contador.

Documento de acuerdo: **`05-propuesta-acuerdo-contrapuestos-agustin.md`**.

---

## Cierre

Estos once ítems son los únicos donde **Juan y Agustín respondieron ambos** y el consolidador los marcó como **contrapuestos** (no se puede cerrar spec sin mesa). El resto de respuestas quedó en `consolidado-definiciones.json` como definido (solo uno de los dos, o acuerdo).

**Sugerencia de orden de reunión:** PA-VEN-02 → PA-PER-04 → PA-CON-10 → PA-TES-11 → demás por módulo (PER, FIS, INS, STK, TES).

*Generado 2026-11-30. Revisión Juan incorporada ~2026-12-01 (`.docx` en esta carpeta).*