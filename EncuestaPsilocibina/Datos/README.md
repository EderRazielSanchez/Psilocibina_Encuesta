# Datos

## Qué hay aquí

| Ruta | Contenido | ¿Está en el repositorio? |
|---|---|---|
| `Originales/` | Exportación de KoboToolbox con las respuestas completas de la encuesta | **No.** Contiene información confidencial. |
| `Procesados/historial_patron_limpio2.csv` | Variables de historial y patrón de consumo, limpias y codificadas | Sí |

## `historial_patron_limpio2.csv`

Una fila por respuesta de la encuesta (199). Las 26 respuestas que no pertenecen a ninguna rama (B o C) tienen la rama vacía y no aportan datos en el resto de columnas. El archivo no incluye identificadores, fechas ni texto libre.

| Columna | Descripción |
|---|---|
| `rama` | `B` = usó alguna vez, pero no en los últimos 12 meses; `C` = uso actual o en los últimos 12 meses |
| `edad_primer_uso` | Edad de primer uso, en años (preguntas B1 / C1 unificadas) |
| `edad_primer_uso_calidad` | Calidad de la codificación (ver abajo) |
| `b6_veces_vida` | Número de veces que ha usado en su vida (solo rama B) |
| `b6_veces_vida_calidad` | Calidad de la codificación |
| `b6a_tiempo_entre_usos` | Tiempo entre un uso y otro, categorizado: uso único, días/semanas, 1-6 meses, 6-12 meses, 1-2 años, 2-5 años, más de 5 años, variable/no determinado (solo rama B) |
| `c9_ultimos_6m` | Veces de uso en los últimos 6 meses (solo rama C) |
| `c10_ultimos_3m` | Veces de uso en los últimos 3 meses (solo rama C) |
| `c11_ultimo_mes` | Veces de uso en el último mes (solo rama C) |
| `c9_..._calidad`, `c10_..._calidad`, `c11_..._calidad` | Calidad de la codificación de cada conteo |
| `c_consistente_temporal` | `True` si 6 m ≥ 3 m ≥ 1 mes; `False` si hay inconsistencia; vacío si falta alguna ventana |

### Banderas de calidad

Los campos originales son de texto libre. Cada respuesta se mapeó a mano a un número y se etiquetó así:

| Bandera | Significado |
|---|---|
| `exacto` | La respuesta daba un número claro |
| `estimado_rango` | La respuesta era un rango ("30 o 31"); se tomó un valor representativo |
| `estimado_descripcion` | La respuesta era una descripción ("creo que 20 casi llegando a los 21") |
| `censurado_inferior` | La respuesta era "más de N"; el valor es un mínimo |
| `ambiguo` | No se pudo recuperar un número; el valor queda vacío |

Valores faltantes: celdas vacías. Codificación del archivo: UTF-8 con BOM.
