# Entrega 1 — Fundamentos y riesgos (`UPA-CM`)

> **Estado:** ✅ **Lista para revisión y grabación** — Caso anonimizado: **Universidad Pública Amazónica — Caso Modelo (`UPA-CM`)** · Equipo TIC supuesto: **10 especialistas** 🟣 · Entrega exclusivamente documental (sin escaneos ni datos internos reales).
>
> **Integrantes:** Alexis Efrain Merino Moya · Lilia Lucely Maya Enriquez · Cristian Paul Calva Abad.
>
> **Tipo:** Entrega parcial e incremental (Bloque 1 de 4 — Actividades 1, 2 y 3).
>
> **Enlace al video (5–7 min):** `[PEGAR ENLACE]` *(verificar permisos de visualización habilitados antes de subir a Moodle)*.

---

## Convención de etiquetas de datos

| Etiqueta | Significado | Aplicación |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Datos confirmados en portales públicos oficiales o estándares internacionales vigentes. |
| 🟣 | **Generado** | Supuestos académicos creados para el modelado (personal TIC, segmentación interna, arquitectura simulada). |
| 🟢🟣 | **Mixto** | Elemento público real combinado con parámetros o supuestos internos modelados. |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidades, impactos, priorización y controles recomendados. |

---

## Índice de archivos de la Entrega 01

| Carpeta | Archivo | Descripción |
| --- | --- | --- |
| **`documento/`** | [`INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) | **Informe formal** en estructura oficial UEA (datos informativos, introducción con citas APA 7 ≤ 5 años, objetivos, desarrollo, resultados de Secciones 1–3, conclusiones, bibliografía y anexos). |
| **`documento/`** | [`informe-entrega-01-upa-cm.md`](./documento/informe-entrega-01-upa-cm.md) | Versión extensa de respaldo del informe (Actividades 1, 2 y 3). |
| **`documento/`** | [`seccion-02-fundamentos-estandares-controles.md`](./documento/seccion-02-fundamentos-estandares-controles.md) | Desarrollo detallado de la Sección 2 (8 conceptos, estándares `ISO 27001/27002`, `NIST CSF 2.0`, `CIS v8 IG1`, 10 medidas y justificación de controles prioritarios). |
| **`documento/`** | [`seccion-03-gestion-riesgos-amenazas.md`](./documento/seccion-03-gestion-riesgos-amenazas.md) | Desarrollo detallado de la Sección 3 (11 amenazas, 7 perfiles, matriz `5×5`, mapa de calor y hoja de ruta en 3 horizontes). |
| **`presentacion/`** | [`DIAPOSITIVAS_AVANCE_01.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) | **10 diapositivas Marp (16:9)** con portada, contexto, hallazgos, activos CID, arquitectura, estándares, matriz, mapa de calor, plan de tratamiento y conclusiones. |
| **`presentacion/`** | [`presentacion-entrega-01-upa-cm.md`](./presentacion/presentacion-entrega-01-upa-cm.md) | Versión extendida de 14 diapositivas de apoyo. |
| **`guion-video/`** | [`GUION_VIDEO_AVANCE_01.md`](./guion-video/GUION_VIDEO_AVANCE_01.md) | **Guion cronometrado de 6:00 min** (10 láminas × 36 s), enfocado en el caso `UPA-CM`, el riesgo prioritario **`R-01` (25)** y su tratamiento con MFA. |
| **`guion-video/`** | [`guion-video-entrega-01-upa-cm.md`](./guion-video/guion-video-entrega-01-upa-cm.md) | Versión extendida de 9:00 min (3:00 min por integrante). |
| **`evidencias/`** | [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | Registro auditable de datos públicos (🟢), datos generados (🟣) y reglas de generación. |
| **`evidencias/`** | [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) | Diagrama general inicial en Mermaid + tabla de controles existentes y controles que **NO existen**. |
| **`evidencias/`** | [`03_diagrama_general_entorno_inicial.drawio`](./evidencias/03_diagrama_general_entorno_inicial.drawio) | Versión editable en Draw.io del diagrama general inicial. |
| **`evidencias/`** | [`diagrama-entorno-upa-cm.mmd`](./evidencias/diagrama-entorno-upa-cm.mmd) | Fuente Mermaid del diagrama general propuesto. |
| **`evidencias/`** | [`diagrama-entorno-upa-cm.svg`](./evidencias/diagrama-entorno-upa-cm.svg) | Diagrama vectorial SVG (1200×760) usado en informe y diapositivas. |
| **`evidencias/`** | [`inventario-activos-cid.csv`](./evidencias/inventario-activos-cid.csv) | Inventario de 18 activos (`ACT-01` a `ACT-18`) en CSV UTF-8 BOM. |
| **`evidencias/`** | [`tabla-activo-amenaza-control.csv`](./evidencias/tabla-activo-amenaza-control.csv) | Tabla relacional activo–amenaza–control en CSV UTF-8 BOM. |
| **`evidencias/`** | [`matriz-riesgos-upa-cm.csv`](./evidencias/matriz-riesgos-upa-cm.csv) | Matriz de riesgos `5×5` (`R-01` a `R-12`) en CSV UTF-8 BOM. |
| **`evidencias/`** | [`contexto-base-uea.md`](./evidencias/contexto-base-uea.md) | Ficha de trazabilidad de las 21 URLs públicas oficiales consultadas. |
| **`evidencias/`** | [`README.md`](./evidencias/README.md) | Índice resumido de evidencias. |

---

## Tabla de cumplimiento — Rúbrica de 10 puntos

| # | Criterio | Puntaje | Estado | Dónde se cumple |
| :-: | --- | :---: | :---: | --- |
| 1 | Contexto organizacional completo (1.2) | 1.0 | ✅ | [`documento/INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) §5.1 · [`evidencias/05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) |
| 2 | Inventario de ≥ 12 activos en 9 categorías (1.3) | 1.0 | ✅ | [`documento/INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) §5.1 · [`evidencias/inventario-activos-cid.csv`](./evidencias/inventario-activos-cid.csv) (18 activos) |
| 3 | Clasificación CID con criticidad y justificación (1.4) | 1.0 | ✅ | [`documento/INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) §5.1 (escala 1–3, total y criticidad) |
| 4 | Diagrama general inicial con controles existentes/ausentes (1.5) | 1.0 | ✅ | [`evidencias/03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) y [`.drawio`](./evidencias/03_diagrama_general_entorno_inicial.drawio) |
| 5 | 8 conceptos básicos aplicados con ejemplo concreto (2.1) | 1.0 | ✅ | [`documento/seccion-02-fundamentos-estandares-controles.md`](./documento/seccion-02-fundamentos-estandares-controles.md) §2.1 |
| 6 | Estándares verificados (`ISO 27001/27002`, `NIST CSF 2.0`, `CIS v8 IG1`) y 10 medidas (2.2–2.3) | 1.0 | ✅ | [`documento/seccion-02-fundamentos-estandares-controles.md`](./documento/seccion-02-fundamentos-estandares-controles.md) §2.2 y §2.3 |
| 7 | Tabla relacional y justificación de controles prioritarios (2.4) | 1.0 | ✅ | [`documento/seccion-02-fundamentos-estandares-controles.md`](./documento/seccion-02-fundamentos-estandares-controles.md) §2.4 y §2.5 · [`evidencias/tabla-activo-amenaza-control.csv`](./evidencias/tabla-activo-amenaza-control.csv) |
| 8 | 11 amenazas, 7 perfiles, matriz `5×5` (12 riesgos), mapa de calor y hoja de ruta (3.1–3.4) | 1.0 | ✅ | [`documento/seccion-03-gestion-riesgos-amenazas.md`](./documento/seccion-03-gestion-riesgos-amenazas.md) · [`evidencias/matriz-riesgos-upa-cm.csv`](./evidencias/matriz-riesgos-upa-cm.csv) |
| 9 | Informe formal UEA con citas APA 7 ≤ 5 años y anexos trazables | 1.0 | ✅ | [`documento/INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) §2, §7 y §8 |
| 10 | Presentación 16:9 (10 láminas) y guion cronometrado (5–7 min) + enlace al video | 1.0 | 🟡 | [`presentacion/DIAPOSITIVAS_AVANCE_01.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) · [`guion-video/GUION_VIDEO_AVANCE_01.md`](./guion-video/GUION_VIDEO_AVANCE_01.md) *(falta pegar enlace del video grabado)* |

**Total documental listo:** `9/10` completo + `1/10` pendiente únicamente de grabar y pegar el enlace del video.

---

## Lista final de verificación antes de entregar

- [x] Todos los datos están etiquetados (🟢 / 🟣 / 🟢🟣 / ⚪) y existe [`evidencias/05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md).
- [x] No existen contraseñas, datos personales, información reservada ni escaneos/pruebas sobre sistemas reales.
- [x] El diagrama inicial existe en Mermaid y en `.drawio` editable, con la frase *«modelo académico, no representa la red real»*.
- [x] Los números de control en `ISO/IEC 27002:2022`, `NIST CSF 2.0` y `CIS Controls v8 IG1` son reales y verificables.
- [x] La matriz de riesgos `5×5` contiene 12 riesgos (`R-01` a `R-12`), mapa de calor y priorización en 3 horizontes.
- [x] La bibliografía sigue **APA 7ma. edición** con fuentes publicadas en los últimos 5 años (2022–2024).
- [ ] Grabar el video (5–7 min) siguiendo [`GUION_VIDEO_AVANCE_01.md`](./guion-video/GUION_VIDEO_AVANCE_01.md).
- [ ] Reemplazar `[PEGAR ENLACE]` en la parte superior con el enlace del video (permisos de visualización habilitados).
- [ ] Hacer `commit` y `push` final al repositorio y subir el archivo solicitado al Aula Virtual (Moodle).

---

## Enlaces

- [Volver al README principal](../../README.md)
- [Siguiente entrega: Seguridad web](../entrega-02-seguridad-web/README.md)
