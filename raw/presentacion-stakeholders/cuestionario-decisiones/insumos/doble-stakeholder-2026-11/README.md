# Insumo — dos exportes del cuestionario (nov 2026)

Material para análisis, mesa de decisión y cierre en especificación GoodApps (ronda nov 2026: **DEC-121…163** volcados a anexos).

| Archivo | Quién | Fecha export | Respondidas (de 583) |
|---------|--------|--------------|----------------------|
| `export-stakeholder-A-2026-11-28.md` | **Juan** (copia `copia-respuestas-stakeholder-2026-11-28.md`) | 28-11-2026 | 298 |
| `export-stakeholder-B-2026-11-27.md` | **Agustín** (`respuestas-cuestionario-27-11-2026.md`) | 27-11-2026 | 181 |

En los informes, **Juan** = columna A del análisis; **Agustín** = columna B (no confundir con la opción de cartel «A» del cuestionario).

## Artefactos

- `00-gap-cobertura.md` — estadísticas de solape y cobertura.
- `01-mesa-diferencias-conceptuales.md` — lectura cualitativa (legacy).
- **`02-consolidado-definiciones.md`** — qué queda definido vs pendiente (reglas de negocio).
- **`03-informe-contrapuestos.md`** — contrapuestos (formato corto).
- **`04-informe-contrapuestos-narrativo.md`** — mismo contenido en prosa para mesa / envío a stakeholders.
- **`04-informe-contrapuestos-narrativo.docx`** — versión Word para compartir (incl. revisión Juan ~12-2026).
- **`05-propuesta-acuerdo-contrapuestos-agustin.md`** — propuesta de Agustín (30-11-2026) para cerrar los 11 ítems; cruzar con revisión Juan (**validación temporal firme** ~12-2026). Pendientes contador / piloto en § Consultas; **PA-CON-10** sigue contrapuesto.
- **`08-informe-aplicacion-43-definiciones.md`** / **`.docx`** — informe ejecutivo para stakeholders: qué se aplicó en diseño (43 definiciones, DEC-121…163).
- `consolidado-definiciones.json` — detalle de las 350 definiciones + 11 contrapuestos.
- **`05-definiciones-impacto-diseno.md`** — solo las que **implican** cambio o matiz en diseño (no las 350).
- **`06-checklist-impacto-diseno-43.md`** — checklist Hecho / No hecho por **módulo** (oleada sugerida) para esos 43.
- **`06-checklist-contrapuestos-11.md`** — 11/11 contrapuestos volcados (DEC-164…174).
- **`07-aplicacion-oleada-15-contrapuestos.md`** — bitácora oleada contrapuestos.
- **`07-aplicacion-oleada-01-PA-PER.md`** — bitácora oleada PA-PER (DEC-121…127; **DEC-163** PA-PER-10 en oleada 14).
- **`07-aplicacion-oleada-02-PA-MED.md`** … **`07-aplicacion-oleada-13-PA-TES.md`**, **`07-aplicacion-oleada-14-PA-PER-10.md`** — oleadas 2–14 (DEC-128…163).
- **`06-checklist-impacto-diseno-43.md`** — **43/43 hecho** (2026-11-30); PA-PER-10 con DEC-163 pendiente de ratificación Juan si difiere de opción A.
- `definiciones-impacto-diseno.json` + `build_impacto_diseno.py` — regenerar ese subset.
- `compare_responses.py` + `compare-report.json` — diff bruto entre exportes.

## Uso

```bash
python compare_responses.py export-stakeholder-A-2026-11-28.md export-stakeholder-B-2026-11-27.md
python build_consolidado.py
python build_impacto_diseno.py
```

Fecha de archivo del insumo: 2026-11-30.