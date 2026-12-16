# De la encuesta al censo: transferibilidad de modelos de aprendizaje automático para clasificar la pobreza por NBI en Ecuador (ENEMDU-CPV 2022)

**Autor:** Andrés Mideros-Mora · **Paralelo:** A, subgrupo A2 · **Fecha:** 18/12/2026  
Taller de tesina I — Especialización en IA y Analítica de Datos para las Ciencias Sociales, FLACSO Ecuador

**Pregunta de investigación:** ¿Con qué precisión los modelos de clasificación supervisada entrenados en la ENEMDU 2022, con predictores armonizados que excluyen los componentes del NBI, reproducen la pobreza por NBI observada en el CPV 2022 en hogares y territorios, y en qué territorios y grupos de población se concentra su error?

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amiderosfl/tesina-ia-nbi/blob/main/PoC_Mideros.ipynb)

| Archivo | Qué contiene |
|---|---|
| `PoC_Mideros.ipynb` | Prueba de concepto de principio a fin |
| `00_preparacion_datos.ipynb` | Construcción del NBI armonizado, los predictores y los extractos a partir de los microdatos del INEC (se ejecuta una vez, en local; los microdatos no se incluyen) |
| `README.md` | Esta portada |
| `requirements.txt` | Paquetes con versión exacta (lo genera el paso 13 de la PoC) |
| `datos/enemdu_hogares.parquet` | 66.434 hogares de la ENEMDU anual 2022 (entrenamiento) |
| `datos/cpv_quito_hogares.parquet` | 802.481 hogares del CPV 2022, cantón Quito (evaluación) |
| `datos/diccionario.csv` | Diccionario de variables: definición, rol y origen en cada fuente |
| `datos/matriz_armonizacion.csv` | Armonización de los componentes del NBI entre la ENEMDU y el CPV |
| `resultados/` | Métricas por hogar y territoriales, errores por grupo y figura |

**Entorno:** Python 3 · AutoGluon 1.6.3 (tabular) · paquetes en `requirements.txt` · Colab: botón "Abrir en Colab" · entorno de ejecución: CPU  
Local (VS Code): `python -m venv .venv` → activar el entorno → `pip install -r requirements.txt`

**Datos:** INEC, Encuesta Nacional de Empleo, Desempleo y Subempleo (ENEMDU) anual 2022 y Censo de Población y Vivienda (CPV) 2022, microdatos públicos · cobertura: ENEMDU nacional (24 provincias, 216 cantones); CPV, cantón Quito (34 parroquias, 751 zonas, 7.203 sectores) · unidad de análisis: hogar · N = 66.434 (entrenamiento) y 802.481 (evaluación).  
**Descarga de los microdatos:** ENEMDU anual 2022 (bases de personas y de vivienda-hogar, CSV, con sus diccionarios) en https://www.ecuadorencifras.gob.ec/enemdu-anual/; CPV 2022, base de datos por sector censal (tablas de vivienda, hogar y población, CSV, con su diccionario) en https://www.censoecuador.gob.ec/. Fecha de los archivos descargados: ENEMDU, 8 de febrero de 2023 (vivienda) y 16 de febrero de 2023 (personas); CPV, 17 de diciembre de 2024. Los microdatos no se incluyen en el repositorio: `00_preparacion_datos.ipynb` documenta cómo se construyeron los extractos a partir de ellos.  
Los extractos no contienen claves de vivienda ni de hogar del INEC: cada hogar tiene un identificador secuencial y códigos territoriales hasta sector censal. Ningún extracto contiene nombres ni datos que identifiquen personas (LOPDP).

**Orden de ejecución:** Entorno de ejecución → *Reiniciar y ejecutar todo*. Tiempo aproximado: 5-10 min en Colab (incluida la instalación de AutoGluon). Semilla: 593.

**Resultados que genera:** tabla de métricas por hogar de las referencias (probabilidad base y logística) frente al prototipo (ensamble de AutoGluon), en la validación interna y en Quito · métricas por parroquia y zona censal con figura · errores por sexo y etnia de la jefatura, por tipo de parroquia y por componente del NBI.

**Limitaciones conocidas:** la evaluación cubre solo el cantón Quito; los predictores del hogar disponibles en ambas fuentes son pocos; la ENEMDU y el censo miden distinto algunos componentes (recepción del agua, asistencia escolar) y algunos predictores (estado de la vivienda); el contexto parroquial es constante en la cabecera urbana de Quito; el umbral se fija con la prevalencia nacional.

**Uso de IA generativa en el código:** el código se escribió con asistencia de Claude (Anthropic). El autor revisó cada paso: ejecución completa del cuaderno, contraste de las tasas de NBI con las cifras oficiales del INEC (13,7% de las personas en Quito), verificaciones automáticas (`assert`) de columnas, predictores y métricas, y revisión de los resultados intermedios impresos en cada celda.
