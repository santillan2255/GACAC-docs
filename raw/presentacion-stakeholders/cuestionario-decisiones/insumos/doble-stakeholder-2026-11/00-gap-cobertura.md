# Gap de cobertura — Juan vs Agustín

Análisis automático sobre los dos `.md` guardados en esta carpeta (583 preguntas cada uno).

## Resumen numérico

| Métrica | **Juan** (28-11) | **Agustín** (27-11) |
|--------|------------------------|------------------------|
| Preguntas respondidas | **298** (51 %) | **181** (31 %) |
| Sin responder | 285 | 402 |
| Solo esta persona respondió | 180 ítems | 63 ítems |
| Ambos respondieron el mismo PA | **118** ítems | (mismo conjunto) |
| Misma letra (A/B/C/OTRA) en solape | **105** | |
| Letra distinta en solape | **13** | |
| OTRA en ambos, ampliación distinta | **2** (PER-04, PER-08) | |

## Lectura del gap

1. **No es un cuestionario “doble completo”**: casi la mitad de las respuestas de **Juan** no tienen contraparte en **Agustín**, y Agustín dejó muchos módulos sin tocar. Cualquier decisión global debe completar huecos o marcar “pendiente de segundo parecer”.
2. **Donde ambos hablaron, casi siempre coinciden** (105/118 ≈ 89 % en la misma opción de cartel). Las tensiones reales están concentradas en **~15 ítems** (13 cambio de letra + 2 OTRA con texto opuesto).
3. **Perfil de respuesta** (solo contando ítems con opción elegida):
   - Juan: 273× opción A, 22× OTRA, 3× opción B → usa **OTRA** para matizar ProCoop / operación (~7 %).
   - Agustín: 171× opción A, 7× OTRA, 2× opción B, 1× opción C → más alineado a la **recomendada** del índice (~4 % OTRA).

## Módulos con más ítems “solo A respondió” (muestra)

Áreas con mayor volumen **exclusivo de Juan** (Agustín no contestó esos PA en el export): concentración en módulos largos del relevamiento (varios anexos M/T). Antes de mesa conviene listar por `Área` en el cuestionario quién cubrió qué — o pedir a Agustín completar los mismos bloques que Juan ya cerró.

Detalle máquina: `compare-report.json` → claves `only_a`, `only_b`.

## Limitación

Respondientes: **Juan** (export 28-11), **Agustín** (export 27-11). Ver `README.md`.