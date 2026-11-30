# Informe de aplicación — 43 definiciones con impacto en diseño

**Proyecto:** CoopApps / GoodApps · **Audiencia:** stakeholders (Juan, Agustín, mesa técnica, GoodApps)  
**Fecha de cierre en especificación:** 30 de noviembre de 2026  
**Origen:** exportes del cuestionario del 27–28 de noviembre de 2026 y consolidado doble stakeholder.

---

## 1. Propósito de este documento

Este informe resume **qué se acordó implementar en diseño** a partir de las respuestas del cuestionario, no el detalle técnico de pantallas ni de código. Cada punto sensible quedó registrado como decisión formal (**DEC-121 a DEC-163**) en `docs/especificacion/01-registro-decisiones.md` y volcado en los anexos de especificación (módulos M01…M18, transversales T04/T07, etc.).

**Mensaje clave para la mesa:** el proyecto **no cambió de rumbo**. Se **afinó** la especificación con la práctica cooperativa que plantearon, respetando obligaciones legales donde aplican (conexión en servicios regulados, baja pública sin trámites obstructivos, liquidaciones de servicios públicos, etc.).

---

## 2. Alcance en cifras

| Concepto | Valor |
|----------|------:|
| Respuestas consolidadas (Juan + Agustín) | 350 definiciones |
| Con **impacto en diseño** (matiz, opción distinta o texto propio) | **43** |
| Resto del cuestionario (misma opción recomendada, sin matiz) | 307 — **ratificación** del diseño ya asumido |
| Decisiones nuevas registradas en esta ronda | **DEC-121 … DEC-163** (43 ítems) |
| Estado del checklist interno | **43/43 aplicado** en especificación |

**Fuentes de trabajo (carpeta de este informe):**

- `05-definiciones-impacto-diseno.md` — listado de las 43 con texto de stakeholder.
- `06-checklist-impacto-diseno-43.md` — seguimiento por módulo.
- `07-aplicacion-oleada-01` … `07-aplicacion-oleada-14` — bitácoras por bloque.

---

## 3. Cómo leer el informe

- **“Qué queda”** = comportamiento previsto del sistema una vez construido según la spec actualizada.
- **DEC-xxx** = referencia para trazabilidad con el equipo técnico y con GoodApps.
- Donde Juan y Agustín coincidieron o el matiz no contradice la ley, se aplicó **una sola línea** de diseño.
- Temas con **respuestas distintas** entre ambos y **sin** cierre en esta ronda siguen en `04-informe-contrapuestos-narrativo.md` (11 contrapuestos).

---

## 4. Síntesis por área de negocio

### 4.1 Personas, titulares y cuentas (DEC-121 … 127, 163)

| Tema | Qué queda en diseño |
|------|---------------------|
| Documentos duplicados en migración | Duplicados y personas sin documento **tolerados solo en migración y saneamiento**; después, **un tipo+número por persona**, salvo excepción auditada. |
| Deuda en domicilio o catastro | **Aviso** sin datos de terceros; si el titular **exige conectar**, la operación **puede continuar** (coherente con decisión en catálogo para EE y gas). |
| Cambio de titular | La deuda **permanece en el titular saliente**; el cambio **exige cuenta al día** por defecto, con excepción del supervisor. |
| Contrato al transferir | Siempre **contrato nuevo** en la cuenta destino; el anterior queda **no vigente**. |
| Datos mínimos al alta | Conjunto ampliado: identificación, CUIT, domicilio, contactos, fecha de nacimiento y sexo en persona humana, tipo física/jurídica. |
| Georeferencia | En eléctrico, gas por red, agua, internet y TV cable: domicilio **normalizado o confirmado** antes del alta del contrato. |
| Numeración de titular | **Una** serie por cooperativa (número de asociado sigue en institucional). |
| Fusión de personas duplicadas | **Doble control** (solicita un usuario, aprueba otro) y **reversión hasta 30 días**. **Atención:** Juan respondió «??»; se adoptó la opción recomendada (**DEC-163**) — **solicitamos ratificación explícita**. |

### 4.2 Medición y lecturas (DEC-128 … 134)

- Regularización de estimados: política configurable; práctica preferida **crédito por el total estimado** y **refacturación** con lectura real (servicios regulados medidos).
- Gas natural: cadena de estimación según **antigüedad del usuario** (reglamento); tope de **3** estimaciones consecutivas en gas.
- Prepago y conectores prioritarios en olas iniciales: **CashPower** (tokens CTS y STS) y **Discar**.
- Autolectura: complementa la visita; en **rural**, lectura del socio más control de campo **semestral**.
- Generación distribuida: compensación en **pesos** según **tarifa homologada**, crédito solo por **componente tarifario** (sin impuestos en el crédito).

### 4.3 Configuración de la cooperativa (DEC-135 … 139)

- Calles y pasajes rurales: alta local con marca **no registrado en catálogo nacional**.
- Recargo por mora en pago online: si se cobra en el acto, **nota de débito por recargos + IVA**.
- Beneficio jubilados: número de beneficiario; beneficio en **una cuenta residencial** por persona.
- Cierres de período: toda operación valida la **fecha contable** en un período **habilitado** del ejercicio.
- Valorización de stock: contable FIFO o PPP; el tenant elige **contabilización automática del costo** o reportes + asiento manual.

### 4.4 Catálogo de servicios (DEC-140 … 143)

- Deuda en el domicilio: herramienta de **cobranza** (advertencia/autorización); en **electricidad y gas por red**, **no bloquear conexión** por deuda ajena en el punto (entes reguladores).
- Gas: envasado como **venta de productos** (stock), no servicio medido; opción de venta en cuenta por remito.
- Suspensión voluntaria en EE, gas red y agua: en modo **conexión** sigue el **cargo fijo**; **baja total** implica cumplir de nuevo requisitos de alta.

### 4.5 Contabilidad (DEC-144 … 147)

- Modo de contabilización (**respuesta de Agustín, opción B**): tiempo real en compras, tesorería, stock, sueldos y capital; **resumen diario** por servicio/concepto en facturación y cobranza masiva, con trazabilidad al detalle.
- Movimientos sin cuenta configurada: **cuenta puente** para evaluar y reimputar; saldo **cero al cierre** del período.
- Presupuesto: control tipo advertencia/autorización **solo si** la cooperativa activa presupuesto (opcional por tenant).
- Provisiones automáticas (SAC, vacaciones, incobrables): criterio ligado a **utilidades del ejercicio menos amortizaciones**.

### 4.6 Institucional / cooperativa (DEC-148 … 151)

- Suscripción de capital: según estatuto — capital **por conexión** o **monto único inicial** por cuenta, configurable.
- Cuota social: **documento propio**; puede agruparse con otros cargos **no regulados**; **no** integra la liquidación de servicios públicos.
- Asambleas por distrito: **desactivado** por defecto; **recomendado** si la cooperativa supera **5.000** socios (umbral configurable).
- Retorno de excedentes: lo define la **asamblea** en cada oportunidad (capitalizar por uso de servicios, crédito en cuenta, pago o combinación).

### 4.7 Fiscal y liquidaciones (DEC-152 … 153)

- CESP para liquidación de servicios públicos: incluye **energía eléctrica, agua y gas natural** por red.
- Conceptos en LQSP: solo los **autorizados por norma** (ej. Ley provincial 10545 en EE, resoluciones de gas) y en el **orden** que indiquen.

### 4.8 Compras (DEC-154 … 155)

- Compras sin orden de compra: pagos de **impuestos y tasas** con **orden de pago tipo obligación impositiva** (sin volcar como comprobante de compra en libro IVA); aprobación según importe.
- Gastos compartidos entre servicios: **reparto obligatorio** con **modelos de imputación** (% por servicio que suman 100 %), por ejemplo seguros.

### 4.9 Servicios sociales (DEC-156 … 157)

- Adherentes / olas: **precio fijo por grupo familiar** por período.
- Ambulancias: **activas en el piloto**; planes de vivienda con especificación completa y **habilitación por tenant** (fecha objetivo ej. 2027).

### 4.10 Tarifas (DEC-158 … 159)

- Actualización de demanda contratada: **solo** donde el contrato tiene tarifa por demanda.
- Energía inyectada: en la **misma factura de consumo** del período, valorada con tarifas homologadas (componente tarifario).

### 4.11 Migración de datos (DEC-160)

- Contabilidad en migración: por defecto **apertura del ejercicio en curso + asientos del ejercicio en curso**; si el volumen es muy alto, alternativa **solo saldos a la fecha de migración** (parámetro por cooperativa).

### 4.12 Atención al socio — baja pública (DEC-161, complementa DEC-057)

- Recepción del pedido de baja y **código en 24 h** sin exigir pago ni registro previo (marco Ley 24.240 / Res. 316).
- **Antes de ejecutar** la baja en el sistema: consultar e **informar deuda**; en servicios no obligatorios la cooperativa puede **solo advertir** o **bloquear la ejecución** (no la recepción pública).

### 4.13 Tesorería (DEC-162)

- Pagar proveedores con efectivo de **caja de cobranza**: **desactivado** por defecto; si se habilita, **topes** por caja; si el proveedor es también **usuario de servicio**, **compensación de saldos** en cuenta antes de entregar efectivo.

---

## 5. Lo que no entró en esta ronda

- Las **307** definiciones sin matiz **confirman** el diseño ya recomendado en el índice del cuestionario; no generaron DEC nueva en este cierre.
- Los **11 contrapuestos** Juan vs Agustín (ej. momento del asiento de cobros en caja, IVA 27 % ampliado, padrón electoral) **siguen abiertos** para mesa; ver `04-informe-contrapuestos-narrativo.md`.

---

## 6. Acción solicitada a stakeholders

| Prioridad | Acción | Responsable sugerido |
|-----------|--------|----------------------|
| Alta | Confirmar o corregir **fusión de personas** (doble control + 30 días de reversión) | Juan |
| Media | Revisar este informe y señalar **errores de interpretación** antes del build | Juan, Agustín |
| Media | Agendar mesa sobre los **11 contrapuestos** no cerrados | Mesa GoodApps + cooperativa piloto |

---

## 7. Referencias técnicas (equipo)

| Documento | Ubicación |
|-----------|-----------|
| Registro de decisiones DEC-121…163 | `docs/especificacion/01-registro-decisiones.md` |
| Preguntas abiertas actualizadas | `docs/especificacion/02-preguntas-abiertas.md` |
| Checklist 43/43 | Esta carpeta, `06-checklist-impacto-diseno-43.md` |
| Contrapuestos pendientes | `04-informe-contrapuestos-narrativo.md` |

---

*Elaborado a partir del consolidado doble stakeholder 2026-11. Versión Word: `08-informe-aplicacion-43-definiciones.docx`.*