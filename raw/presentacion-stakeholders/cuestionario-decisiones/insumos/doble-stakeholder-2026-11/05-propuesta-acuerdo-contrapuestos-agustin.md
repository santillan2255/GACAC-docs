# Propuesta para resolver las respuestas contrapuestas del cuestionario

Nov 30, 2026 · @Agustín

En el cuestionario de decisiones, Juan y Agustín respondieron distinto once preguntas. Este documento explica qué se propone en cada una, por qué y qué implica para el sistema y para la operación de la cooperativa. Es una propuesta para Juan: nada de lo que sigue está decidido hasta registrar DEC.

**Nota de proceso (01-12-2026):** la **Revisión Juan** en `04-informe-contrapuestos-narrativo.docx` cuenta como **validación temporal firme** para integrar spec en los ítems donde coincide con esta propuesta. **PA-CON-10** sigue excepcionado (Juan mantiene B; Agustín propone compromiso con A + resumen al cierre).

## Cómo leer este documento

Cada punto tiene la misma estructura: **de qué se trata**, **qué respondió cada uno**, **qué se propone**, **por qué** y **qué implica**. Cuando queda algo por confirmar, se indica al final del punto y se reúne en la última sección.

Si Juan está de acuerdo con una propuesta, se registra como respuesta conjunta en el cuestionario y Ramiro la integra a la especificación. Si no, el punto se discute en la mesa con los stakeholders.

## Resumen

| Pregunta | Tema | Propuesta | Pendiente |
| --- | --- | --- | --- |
| PA-PER-04 | CUIL calculado | Se propone como «no verificado» | — |
| PA-PER-05 | Verificación en ARCA | Al alta, al cambio de CUIT y periódica, solo si tiene CUIT y no es consumidor final | — |
| PA-PER-08 | Fallecimiento del titular | Registro con evidencia y tareas, incluida la transferencia de titularidad | — |
| PA-PER-09 | Cuenta principal | Una principal si tiene cuentas; sin cuentas solo como solicitante | Consulta a Juan |
| PA-FIS-26 | IVA del 27 % por uso | Regla desactivada hasta que la confirme el contador | Contador |
| PA-CON-10 | Asiento de cobros en caja | Al confirmar el pago, con opción de resumir al cierre | — |
| PA-VEN-02 | Venta en cuotas | Configurable; por defecto, factura por el total | Contador |
| PA-TES-09 | Fuente de cotizaciones | ARCA, BCRA o Banco Nación, con carga manual de respaldo | Contador |
| PA-TES-11 | Retenciones recibidas | Configurable; por defecto, tesorería verifica antes de computar | — |
| PA-STK-01 | Método de costeo | Promedio ponderado móvil; correr el costeo es opcional | — |
| PA-INS-07 | Quién puede votar | Configurable según el estatuto | Cooperativa piloto |

De las once, cinco parecen diferencias aparentes, en tres hay una opción que cubre ambas posturas y tres requieren una decisión.

## Personas

### PA-PER-04 — CUIL calculado

**De qué se trata.** Si al dar de alta una persona el sistema calcula su CUIL a partir del DNI y el sexo. Procoop lo calculaba y lo guardaba como válido, aunque puede no coincidir con el registrado en ARCA (por ejemplo, por los prefijos 23 o 24, o por cambios registrales).

**Qué respondió cada uno.** Agustín: carga manual, sin cálculo. Juan: que el sistema lo calcule.

**Qué se propone.** Opción A: el sistema propone el CUIL calculado, marcado como «no verificado», y no se usa con fines fiscales hasta validarlo en ARCA o con un documento.

**Por qué.** Ayuda al operador en el alta, como pedía Juan, sin dar por bueno un dato inferido, que era la preocupación de Agustín.

**Qué implica.**

- El CUIL tiene un estado de verificación visible para el operador.
- Ningún comprobante ni informe fiscal usa un CUIL no verificado.
- En la migración, los CUIL calculados por Procoop entran como «no verificados» hasta validarse.

### PA-PER-05 — Verificación en el padrón de ARCA

**De qué se trata.** Cuándo el sistema consulta a ARCA los datos fiscales de una persona.

**Qué respondió cada uno.** Agustín: opción A (al alta, al cambio de CUIT y en forma periódica). Juan: consultar solo cuando la condición fiscal no es consumidor final ni no categorizado, para reducir consultas.

**Qué se propone.** Opción A, con el filtro de Juan: se consulta al alta, al cambio de CUIT y en la revalidación periódica configurable, solo cuando la persona tiene CUIT y su condición no es consumidor final ni no categorizado.

**Por qué.** Las dos respuestas son compatibles: la de Juan es un filtro sobre la A. Además, a un consumidor final sin CUIT no hay nada que verificar.

**Qué implica.**

- Menos consultas a ARCA y menor costo de operación.
- Los responsables inscriptos y monotributistas quedan siempre verificados, que es donde importa para facturar.
- Si la consulta muestra una diferencia, el sistema advierte; no bloquea el alta.

### PA-PER-08 — Fallecimiento del titular

**De qué se trata.** Qué hace el sistema al registrar el fallecimiento de un titular.

**Qué respondió cada uno.** Agustín: igual que Procoop. Juan: marcarlo fallecido y activar el pedido de cambio de titularidad.

**Qué se propone.** Opción A: registrar el fallecimiento con evidencia, dar de baja las adhesiones y beneficios de la persona, revocar sus relaciones y crear tareas de sucesión, sin cortar servicios ni cambiar la facturación. Una de las tareas es la solicitud de transferencia de titularidad.

**Por qué.** La opción A coincide con lo que hace hoy Procoop, y el pedido de Juan entra entre las tareas de sucesión que la A ya prevé.

**Qué implica.**

- El servicio sigue prestándose y facturándose mientras se resuelve la sucesión.
- La transferencia de titularidad queda como tarea pendiente, visible para la administración.
- Los adherentes y beneficios que dependían de la persona se cierran con fecha.

### PA-PER-09 — Cuenta principal y titular sin cuentas

**De qué se trata.** Si todo titular activo tiene que tener exactamente una cuenta principal. La cuenta principal lleva los datos institucionales del titular, como el distrito y la sección para las asambleas.

**Qué respondió cada uno.** Agustín: opción A. Juan: no necesariamente, con más flexibilidad.

**Qué se propone.** Opción A: si el titular tiene cuentas, exactamente una es la principal. Un titular sin cuentas solo puede existir en estado «solicitante». Las excepciones que hoy permite Procoop quedan como políticas configurables.

**Por qué.** La A ya contempla la flexibilidad que plantea Juan: titulares sin cuenta mientras son solicitantes y excepciones configurables.

**Qué implica.**

- Siempre se sabe cuál es la cuenta de referencia del titular, lo que mantiene consistente el padrón institucional.
- No se puede dar de alta un titular sin cuentas, salvo como solicitante.

**Pendiente.** Consultar a Juan si tiene un caso concreto que la opción A no cubre.

## Fiscal y contable

### PA-FIS-26 — IVA del 27 % según el uso del suministro

**De qué se trata.** Si el sistema aplica el 27 % de IVA según el uso del inmueble (residencial, comercial, industrial) y para qué servicios. La matriz de alícuotas ya admite condiciones por uso (DEC-102).

**Qué respondió cada uno.** Agustín: opción A (la regla por uso queda desactivada hasta que la confirme el contador). Juan: el 27 % corresponde a inscriptos, monotributistas y no categorizados en energía eléctrica, gas, agua y telefonía.

**Qué se propone.** Opción A. La versión de Juan queda como insumo para el contador, con dos correcciones según el artículo 28 de la Ley de IVA: el 27 % aplica cuando la prestación se hace fuera de domicilios destinados exclusivamente a vivienda, y alcanza a responsables inscriptos y monotributistas, no a no categorizados.

**Por qué.** Las respuestas no se contradicen: la pregunta es si el sistema activa la regla de entrada, y Juan describe a quién debe alcanzar, que es lo que tiene que confirmar el contador.

**Qué implica.**

- Hasta que el contador lo confirme, el sistema no aplica el 27 % por uso.
- Cuando se active, depende de que el uso del inmueble esté bien cargado: un error de uso es un error fiscal.
- La regla se activa por cooperativa y por servicio.

**Pendiente.** Confirmación del contador sobre los sujetos, los servicios y la condición de uso.

### PA-CON-10 — Momento del asiento de los cobros en caja

**De qué se trata.** En qué momento se contabilizan los cobros en caja: al confirmar cada pago, al cerrar la caja o al rendir a tesorería.

**Qué respondió cada uno.** Agustín: opción A, al confirmar el pago. Juan: opción B, al cerrar la caja, como ProCoop.

**Qué se propone.** Opción A por defecto, con la posibilidad de que cada cooperativa resuma los asientos al cierre de caja. El cierre de período exige que todas las cajas estén cerradas.

**Por qué.** Coincide con DD-02, que hace configurable la contabilización por tipo de comprobante, en línea o por lote. Así quedan contemplados el registro en tiempo real y la continuidad con ProCoop.

**Qué implica.**

- Con la configuración por defecto, la contabilidad refleja los cobros en el momento.
- Una cooperativa que prefiera seguir como en ProCoop puede asentar un resumen por caja al cerrarla.
- No se puede cerrar un período contable con cajas abiertas.

### PA-VEN-02 — Modelo fiscal de la venta en cuotas

**De qué se trata.** Si una venta financiada se factura por el total al vender, con las cuotas como cronograma de cobro, o si se factura cada cuota por separado. Afecta IVA, percepciones y libro IVA.

**Qué respondió cada uno.** Agustín: opción C, siempre por el total. Juan: opción A, configurable, con el total como comportamiento por defecto.

**Qué se propone.** Opción A: configurable por plan o concepto, con «factura por el total al vender» por defecto.

**Por qué.** La A incluye la respuesta de Agustín como comportamiento por defecto y mantiene la facturación por cuota, que Procoop permitía y alguna cooperativa puede usar.

**Qué implica.**

- Por defecto, el IVA de la venta se liquida en el período en que se vende.
- Si una cooperativa elige facturar por cuota, el IVA se reparte en los períodos de cada cuota.
- Hay que definir, por plan o concepto, qué modalidad corresponde.

**Pendiente.** Que el contador indique si la facturación por cuota debe prohibirse.

## Tesorería, stock e institucional

### PA-TES-09 — Fuente de cotizaciones de moneda extranjera

**De qué se trata.** De dónde toma el sistema la cotización de las monedas extranjeras para facturar y registrar operaciones. Procoop permitía cargarla a mano.

**Qué respondió cada uno.** Agustín: BCRA, con posibilidad de carga manual. Juan: opción B, Banco Nación tipo vendedor. La opción recomendada (A) es la cotización de ARCA, con carga manual aprobada como respaldo.

**Qué se propone.** Que la fuente la elija el contador entre ARCA, BCRA y Banco Nación, y que en todos los casos quede disponible la carga manual de respaldo.

**Por qué.** Hay tres fuentes posibles y no hay una diferencia de criterio funcional sino contable. El pedido de Agustín (carga manual) ya está contemplado. La opción de ARCA tiene la ventaja de usar la misma cotización con la que se valida la factura electrónica.

**Qué implica.**

- Si la fuente elegida no publica cotización un día (feriados, fallas), se usa la carga manual, con aprobación.
- La cotización usada queda guardada en cada comprobante, para poder explicarla después.
- Si se elige BCRA o Banco Nación, hace falta una integración adicional; la de ARCA ya existe por la factura electrónica.

**Pendiente.** Elección del contador.

### PA-TES-11 — Retenciones recibidas y cómputo fiscal

**De qué se trata.** Cuando un ente recaudador rinde cobranzas, informa las retenciones que practicó. La pregunta es si esas retenciones pasan automáticamente al cómputo fiscal o si tesorería las verifica antes.

**Qué respondió cada uno.** Agustín: opción B, siempre automático. Juan: opción A, configurable por cooperativa y desactivado por defecto.

**Qué se propone.** Opción A: configurable por cooperativa, desactivado por defecto. Tesorería verifica los certificados de retención y los presenta por lote. Para la piloto, el cómputo automático se puede activar en su configuración.

**Por qué.** Con el cómputo automático, una retención informada en la rendición se computa aunque el certificado nunca haya llegado, lo que es un riesgo ante ARCA. Con la A, quien prefiera el automático lo activa.

**Qué implica.**

- Por defecto, tesorería tiene una tarea de verificación de certificados antes de computar.
- Hace falta un circuito de control: retenciones informadas, certificados recibidos y diferencias.
- La cooperativa que active el automático asume el riesgo de computar retenciones sin certificado.

### PA-STK-01 — Método de costeo de existencias

**De qué se trata.** Con qué método se valúan las existencias del stock. Procoop usaba PEPS (primero entrado, primero salido).

**Qué respondió cada uno.** Agustín: opción A, promedio ponderado móvil por artículo. Juan: promedio ponderado actualizado con cada compra, venta o uso.

**Qué se propone.** Opción A: promedio ponderado móvil por artículo, para toda la cooperativa, y costo real (identificación específica) para los artículos con número de serie. Correr el proceso de costeo es opcional: cada cooperativa decide si lo ejecuta.

**Por qué.** Las dos respuestas describen el mismo método con distintas palabras.

**Qué implica.**

- El costo de cada artículo se recalcula con cada movimiento y es el mismo en todos los depósitos; una transferencia entre depósitos no cambia el costo.
- Los equipos con número de serie (medidores, módems) se valúan por su costo real.
- El cambio respecto de PEPS hace que, en la migración, el valor del stock pueda diferir del de Procoop; esas diferencias se explican en la conciliación.
- Una cooperativa que no ejecute el costeo no tendrá valuación de stock ni costo de lo vendido calculados por el sistema.

### PA-INS-07 — Quién puede votar en las asambleas

**De qué se trata.** Qué deudas impiden a un asociado figurar en el padrón para votar: deuda de capital, de servicios, ambas o ninguna.

**Qué respondió cada uno.** Agustín: opción A, solo deuda de capital vencida por encima de un umbral, y deuda de servicios solo si el estatuto lo prevé. Juan: depende del estatuto; en general no vota quien tiene deuda vencida de cualquier tipo, sin contar a quienes tienen un plan de pago al día.

**Qué se propone.** Hacerlo configurable: qué tipos de deuda inhabilitan, desde qué umbral, si los planes de pago al día habilitan a votar y la fecha de corte. Los valores por defecto se toman del estatuto de la cooperativa piloto.

**Por qué.** Es una cuestión societaria que fija el estatuto de cada cooperativa, no el sistema.

**Qué implica.**

- Cada cooperativa configura las reglas según su estatuto antes de armar el padrón.
- El padrón se arma con la deuda a la fecha de corte, y queda registrado por qué cada asociado quedó habilitado o no.
- Un cambio de estatuto se traduce en un cambio de configuración, no del sistema.

**Pendiente.** Las reglas del estatuto de la cooperativa piloto.

## Consultas pendientes

Además de la conformidad de Juan, cinco propuestas necesitan la respuesta de estos interlocutores:

| Interlocutor | Qué hay que confirmar | Pregunta |
| --- | --- | --- |
| Contador | Sujetos, servicios y condición de uso del IVA del 27 % | PA-FIS-26 |
| Contador | Si la facturación por cuota debe prohibirse | PA-VEN-02 |
| Contador | Fuente de las cotizaciones: ARCA, BCRA o Banco Nación | PA-TES-09 |
| Cooperativa piloto | Reglas del estatuto para votar: tipos de deuda, umbral, planes de pago al día, fecha de corte | PA-INS-07 |
| Juan | Si tiene un caso concreto de titular que la opción A no cubre | PA-PER-09 |

Las propuestas en las que haya acuerdo se cargan como respuesta conjunta en el cuestionario; las demás pasan a la mesa con los stakeholders.