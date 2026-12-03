# Psilocibina_Encuesta
# Uso de hongos con psilocibina: historial, patrón de consumo y motivos

Análisis en Python de una **encuesta en línea en español** sobre la experiencia con hongos alucinógenos (psilocibina), realizada para mi **tesis de Licenciatura en Neurociencias**. El análisis se organiza en dos dimensiones:

1. **Historial y patrón de consumo:** cuándo empezaron, cuántas veces han usado y con qué frecuencia.
2. **Motivos e intenciones de uso:** por qué consumen y cómo se relacionan esos motivos con la valoración de su experiencia.

> 🚧 **Proyecto en desarrollo.** Los resultados son preliminares y pueden cambiar conforme avance la tesis.

## Muestra

- 199 respuestas a un cuestionario aplicado con KoboToolbox.
- **173** personas con uso previo de psilocibina, divididas en dos ramas según la pregunta de filtro:
  - **Rama B (n = 54):** usaron alguna vez, pero no en los últimos 12 meses.
  - **Rama C (n = 119):** uso actual o en los últimos 12 meses.

## Notebooks

| Notebook | Qué hace | Se puede ejecutar con los datos del repositorio |
|---|---|---|
| [`HistorialyPatronConsumo.ipynb`](Notebooks/HistorialyPatronConsumo.ipynb) | Limpia y codifica las variables de historial y patrón de consumo, genera `historial_patron_limpio2.csv` y hace el análisis descriptivo | **Parcialmente.** La limpieza requiere el Excel original. El análisis y las gráficas parten del CSV procesado, que sí está incluido. |
| [`Motivos.ipynb`](Notebooks/Motivos.ipynb) | Caracteriza las intenciones de consumo y su relación con la valoración, la edad y el sexo | **No.** Lee el Excel original, que no se publica. Las gráficas y tablas ya vienen ejecutadas en el notebook. |

## Métodos

**Historial y patrón de consumo**
- Los campos de la encuesta son texto libre, así que se **codificaron manualmente** a valores numéricos. Cada valor lleva una **bandera de calidad** (`exacto`, `estimado_rango`, `estimado_descripcion`, `censurado_inferior`, `ambiguo`) para poder decidir después si se incluyen, se excluyen o se ponderan los estimados. Las respuestas `ambiguo` quedan como dato faltante.
- Variables: edad de primer uso, número de veces en la vida, tiempo entre usos (variable ordinal) y frecuencia en los últimos 6, 3 y 1 meses, con una revisión de consistencia temporal (6 m ≥ 3 m ≥ 1 mes).
- Estadística descriptiva, comparación entre ramas (Mann-Whitney) y categorización de frecuencias.

**Motivos e intenciones**
- Frecuencias de cada intención con intervalos de confianza de Wilson al 95 %.
- Comparación entre ramas B y C con la prueba exacta de Fisher y corrección por comparaciones múltiples (Benjamini-Hochberg).
- Co-ocurrencia de intenciones (coeficiente phi), combinaciones más frecuentes y perfiles por dominios.
- Relación con la valoración de la experiencia: Mann-Whitney con tamaño de efecto (correlación biserial por rangos) y **modelos ordinales** con control por rama y edad (con revisión de multicolinealidad por VIF).
- Asociación con edad y sexo, y frecuencia de palabras en las respuestas de texto libre.

**Herramientas:** Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Jupyter.

## Resultados preliminares

- **Edad de primer uso:** mediana de 27.5 años (RIC 21–35). La rama B empezó más joven que la C (mediana de 23 vs. 30 años; Mann-Whitney, p < 0.001).
- **Intenciones más frecuentes (muestra total):** autoconocimiento (70 %), sanar (54 %), lúdico/recreativo (37 %) y vivir una experiencia (34 %).
- **Diferencias entre ramas:** la rama C marca más a menudo autoconocimiento, sanar y salud; la rama B, curiosidad, lúdico/recreativo, vivir una experiencia y "me invitaron". El número de intenciones por persona es similar (media ≈ 2.5).

## Datos y confidencialidad

El archivo original de la encuesta contiene información confidencial de los participantes y **no se publica**. Se incluye únicamente el archivo procesado `Datos/Procesados/historial_patron_limpio2.csv`, que no tiene identificadores, fechas ni texto libre. Consulta [`Datos/README.md`](Datos/README.md) para el diccionario de variables.

## Estructura del repositorio

```
├── Notebooks/
│   ├── HistorialyPatronConsumo.ipynb
│   └── Motivos.ipynb
├── Datos/
│   ├── README.md                      
│   └── Procesados/
│       └── historial_patron_limpio2.csv
├── Figures/                           
├── requirements.txt
└── .gitignore
```

Los notebooks usan rutas relativas (`../Datos/...`, `../Figures/...`), así que hay que mantener esta estructura de carpetas.

## Cómo reproducirlo

```bash
pip install -r requirements.txt
jupyter notebook Notebooks/HistorialyPatronConsumo.ipynb
```

## Autor

**Eder Raziel Sánchez Calderón** · [www.linkedin.com/in/eder-raziel-sánchez-calderon-832417186]
