# Diferencias conceptuales — mesa de discusión GoodApps

**Insumo:** **Juan** (`export-stakeholder-A-2026-11-28.md`, 28-11) y **Agustín** (`export-stakeholder-B-2026-11-27.md`, 27-11).

**Mensaje para la mesa:** en lo contestado por **ambos**, hay **alta alineación** con la spec recomendada (opción A del cartel). Las discusiones valen la pena donde **cambian la letra**, usan **OTRA con criterio distinto**, o donde **solo uno respondió** temas críticos de negocio.

---

## 1. Tensiones “duro-duro” (letra distinta, ambos respondieron)

| ID | Tema | Juan | Agustín | Por qué importa en la mesa |
|----|------|------|---------|----------------------------|
| **PA-CON-10** | Momento del asiento de cobros en caja | opción **B** | opción **A** | Contabilidad en tiempo real vs diferir al cierre: impacta conciliación caja–mayor y capacitación operativa. |
| **PA-TES-11** | Presentación automática de retenciones recibidas | opción **A** | opción **B** | Grado de automatización fiscal/tesorería vs control manual o semiautomático. |
| **PA-VEN-02** | Modelo fiscal de venta en cuotas | opción **A** | opción **C** | Riesgo alto: tratamiento de IVA / facturación en cuotas vs alternativa más conservadora o más simple. **Priorizar en mesa.** |
| **PA-CMP-07** | Compras sin orden de compra | opción **A** (ampliación ProCoop) | **OTRA** (“A + aprobación por importe ≥ $x”) | Mismo espíritu (permitir sin OC); Juan pide **circuito distinto para impuestos/tasas**; Agustín **aprobación por monto**. |

---

## 2. Misma carta “OTRA” o una OTRA y otra no — matiz operativo

| ID | Tema | Juan | Agustín | Divergencia conceptual |
|----|------|------|---------|------------------------|
| **PA-PER-04** | CUIL calculado desde DNI/sexo | OTRA: **“Sí”** | OTRA: **“No, carga manual”** | **Opuestos:** automatizar propuesta de CUIL vs carga manual (migración, 23/24, ARCA). |
| **PA-PER-08** | Efectos del fallecimiento | OTRA: fallecido + **cambio de titularidad** | OTRA: **“Idem ProCoop”** | Agustín replica legado; Juan empuja **sucesión/titularidad** explícita. |
| **PA-PER-05** | Cuándo consultar ARCA | OTRA: solo si ≠ CF / No categorizado | opción **A** | Juan acota llamadas al padrón; Agustín acepta el diseño recomendado. |
| **PA-PER-09** | Cuenta principal obligatoria | OTRA: **“No necesariamente”** | opción **A** | Flexibilidad del titular vs regla estricta. |
| **PA-FIS-26** | IVA 27 % según uso (DEC-102) | OTRA: más categorías en **servicios públicos** | opción **A** | Juan amplía criterio fiscal; Agustín se queda en recomendación cerrada. |
| **PA-INS-07** | Elegibilidad padrón electoral | OTRA: deuda, estatuto, planes | opción **A** | Reglas **por cooperativa** vs estándar del índice. |
| **PA-STK-01** | Método de costeo | OTRA: **promedio ponderado** por movimiento | opción **A** | Juan nombra método contable concreto. |
| **PA-CFG-P4-04** | Valorización de stock | opción **A** | OTRA: A + **toggle por tenant** en costo | Agustín pide parametrización cooperativa. |
| **PA-CON-09** | Control presupuestario | opción **B** | OTRA: B **solo si** hay presupuestos | Presupuesto opcional por tenant (Agustín matiza). |
| **PA-TES-09** | Fuente de cotizaciones | opción **B** | OTRA: **BCRA + manual** | Fallback manual explícito (Agustín). |
| **PA-MIG-09** | Profundidad contable en migración | opción **A** (histórico) | OTRA: ideal A, **saldos** si es inviable | Histórico completo vs costo de migración. |

---

## 3. Temas transversales (cómo piensa cada uno)

### Juan — más “legado ProCoop corregido”

- Ampliaciones largas ancladas en **cómo se hace hoy** (ej. CMP-07 impuestos como proveedores, IVA compras).
- Más uso de **OTRA** para excepciones de estatuto, costeo, padrón, fiscal.
- Prioriza **flujos de titularidad / sucesión** (PER-08) y **automatismos contables** donde Agustín prefiere más control (TES-11, CON-10).

### Agustín — más “recomendación del índice + switches por tenant”

- Mayor proporción de **opción A del cartel** donde contestó.
- Cuando desvía, suele pedir **opcional por tenant** o **aprobación por monto** (CMP-07, CON-09, CFG-P4-04).
- En personas/titulares: **PER-04 manual** y **PER-08 como ProCoop** = menor automación, menor cambio de proceso.

### Zona gris compartida

- Ambos aceptan en general el **diseño GoodApps / DEC** cuando responden (pocas B/C).
- Disputas no son “Mongo vs SQL” sino **automatización vs control**, **estándar SaaS vs estatuto cooperativo**, **migración completa vs saldos**.

---

## 4. Propuesta de agenda (orden sugerido)

1. **Fiscal y facturación:** PA-VEN-02 (A vs C), PA-FIS-26, PA-TES-11.  
2. **Personas y migración:** PA-PER-04, PA-PER-08, PA-PER-09, PA-MIG-09.  
3. **Operación diaria:** PA-CON-10, PA-CMP-07, PA-STK-01, PA-CFG-P4-04.  
4. **Gobernanza societaria:** PA-INS-07.  
5. **Cierre:** Agustín completa huecos de los **180 PA solo Juan**; Juan o el equipo revisa los **63 solo Agustín** antes de cerrar DEC / 02.

---

## 5. Preguntas disparadoras (para no discutir letras, sino criterio)

- ¿El producto debe **reproducir ProCoop** donde el estatuto lo exige, o **empujar un estándar** con parametrización?
- ¿La migración contable es **requisito de go-live** o se admite **saldos + período forward**?
- ¿CUIL/CUIT: **asistir al operador** (calcular/proponer) o **cero inferencia** (carga manual)?
- ¿Compras sin OC e impuestos: **mismo circuito que compras** o **circuito fiscal aparte** (matiz de Juan en CMP-07)?
- ¿Presupuesto y cotización BCRA: módulos **opt-in por tenant** desde el día 1?

---

## 6. Lo acordado sin mesa (105 ítems)

En el solape, **105 preguntas** tienen la misma opción de cartel (casi siempre A). No reabrir salvo que negocio descubra error en la pregunta. Listado completo vía diff de `compare-report.json` filtrando `disagreements` vacíos.

---

*Generado como insumo; no sustituye DEC ni `02-preguntas-abiertas.md`. Re-ejecutar `compare_responses.py` si actualizan exportes.*