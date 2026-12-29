# TPfinal
TP final para curso de UTN 
Este proyecto analiza la evolución y el perfil demográfico y territorial de las concesiones de nacionalidad en España entre **2009 y 2025** a partir del dataset `Concesiones_nacionalidad.xlsx`.

La carga, limpieza inicial y exploración descriptiva se realizaron en Python (Google Colab y pandas).

#Objetivo del proyecto
Analizar la evolución anual de las concesiones de nacionalidad (`Periodo` 2009–2025).
Explorar la distribución geográfica por comunidad autónoma y provincia.
Caracterizar el perfil de las personas concesionarias según país/grupo de nacionalidad, sexo, grupo de edad y plazo de residencia exigido.
Documentar de forma reproducible el proceso de limpieza y verificación de calidad de los datos.

#Dataset utilizado
Archivo: `Concesiones_nacionalidad.xlsx` (alojado en Google Drive).
Período: 2009 – 2025.
Registros: 269.137 filas.
Variables: 9 columnas (7 de tipo categórico/texto y 2 numéricas enteras).
Tamaño en memoria: 18,5+ MB.
Valores no nulos (inspección inicial): 269.137 registros completos en las 9 columnas según `df.info()`.

#Variables principales

Variable | Tipo | Descripción 
`Comunidad_autonoma` | `object` | Comunidad autónoma registrada |
`Provincia` | `object` | Provincia registrada |
`Pais_nacionalidad` | `object` | País de nacionalidad de origen |
`Plazo_exigido` | `object` | Plazo legal de residencia exigido (ej. *Dos años - Iberoamérica plus*) |
`Sexo` | `object` | Sexo (Hombre / Mujer) |
`Grupo_nacionalidad` | `object` | Agrupación de nacionalidad de origen (ej. *Iberoamérica plus*) |
`Grupo_edad` | `object` | Rango etario (ej. *De 18 a 34 años*, *De 35 a 49 años*, *De 50 a 64 años*) |
`Periodo` | `int64` | Año de la concesión (2009–2025) |
`Personas` | `int64` | Cantidad de personas comprendidas en cada combinación de categorías 

#Metodología y primeros pasos

Acceso a datos: montaje de Google Drive y autenticación para integración con Google Sheets (`gspread`).
Normalización de encabezados: estandarización de nombres de columnas eliminando espacios en los extremos y aplicando formato capitalizado (`df.columns.str.strip().str.capitalize()`).
Exploración inicial: inspección de tipos de datos, conteo de no nulos (`df.info()`), visualización de primeros registros (`df.head()`), estadísticas descriptivas (`df.describe().round(2)`) y chequeo explícito de nulos (`df.isnull().sum()`).

#Herramientas utilizadas

Python (`pandas`, `gspread`) en Google Colab: carga, limpieza, análisis exploratorio y conexión con Google Sheets.
Google Drive / Google Sheets: almacenamiento de la fuente de datos.
GitHub: control de versiones y publicación.

#Estadísticas descriptivas iniciales

Estadístico | `Periodo` | `Personas` |

Cantidad de registros | 269.137 | 269.137 |
Media | 2018,08 | 8,67 |
Desvío estándar | 4,93 | 46,90 |
Mínimo | 2009,00 | 1,00 |
Percentil 25% | 2014,00 | 1,00 |
Mediana (50%) | 2019,00 | 2,00 |
Percentil 75% | 2023,00 | 4,00 |
Máximo | 2025,00 | 3.726,00 |

Lectura rápida: la variable `Personas` presenta una fuerte asimetría positiva (mediana de 2 personas por fila frente a una media de 8,67 y un máximo de 3.726), lo que indica que las métricas totales deben calcularse siempre sumando `Personas` y no contando filas.

#Observaciones de calidad de datos

Verificación geográfica pendiente: en los primeros registros del dataset original, la provincia de Albacete aparece asignada a Castilla y León (en lugar de Castilla-La Mancha). Conviene auditar la correspondencia completa entre `Provincia` y `Comunidad_autonoma` antes de agregar indicadores territoriales.
Análisis descriptivo: los datos permiten describir frecuencias y distribuciones agregadas, pero no establecer causalidad sobre los factores migratorios o administrativos.
