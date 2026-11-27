# Caso 3: Auditoría de calidad y análisis operativo — TransCarga Atlántico

Análisis en Python (pandas) de las entregas de una empresa de transporte de carga simulada, con base en Limón. Primero se audita y limpia la información, y luego se responde a las preguntas del jefe de operaciones: puntualidad, retrasos, margen después de combustible, mejores choferes y relación entre kilómetros y combustible.

> **Nota:** los datos son **simulados**, creados para practicar. Ninguna cifra corresponde a una empresa real.

## Herramientas

Python, pandas, matplotlib y seaborn, en Google Colab.

## Contenido de la carpeta

| Archivo | Descripción |
| --- | --- |
| `Caso3_TransCarga_Analisis.ipynb` | Cuaderno con la limpieza, las respuestas y las conclusiones |
| `entregas.csv` y `choferes.csv` | Datos originales con errores (810 entregas y 13 choferes) |
| `transcarga_atlantico_datos_limpios.csv` | Datos limpios (800 entregas) |
| `margen_ruta_carga.png` | Gráfico del margen por ruta y por tipo de carga |

Para ejecutar el cuaderno en Google Colab, sube los CSV a la sesión (carpeta `/content/`).

## Qué problemas tenía la información

- 10 entregas duplicadas y 1 chofer repetido en la tabla de choferes (si no se corrige antes de unir las tablas, se multiplican las entregas).
- El estado y las rutas escritos de varias formas (`ENTREGADO`, `limon-moin`, etc.).
- Fechas en dos formatos (`2026-07-07` y `09/01/2026`).
- Costo de combustible con el símbolo ₡ dentro del texto (36 casos).
- Pesos vacíos (25), negativos (4) y mayores de 100.000 kg (3).
- Clientes vacíos (15) y el código de chofer 99, que no existe en la tabla de choferes (8 casos).

En lugar de borrar las filas dudosas, se crearon columnas bandera (`peso_valido`, `tarifa_valida`, `chofer_registrado`) para filtrar en cada análisis y dejar claro cuántas filas se incluyen.

## Resultados principales

| Pregunta | Resultado |
| --- | --- |
| Entregas por estado | 664 entregadas, 75 en tránsito y 61 canceladas (800 en total) |
| Puntualidad | 65.81% de las 664 entregas llegó a tiempo (437) |
| Retraso | 227 llegaron tarde, con 1.90 días de retraso en promedio (entre 1 y 4) |
| Margen después de combustible | ₡30.29 millones sobre 658 entregas (₡43.76 millones de ingreso menos ₡13.47 millones de combustible) |
| Mejores choferes (mínimo 20 entregas) | José Mora 83.67%, Henry Powell 75.41% y Marvin Castro 74.51% |
| Kilómetros y combustible | Relación lineal muy fuerte (r = 0.984) |

### Margen por ruta

| Ruta | Entregas | Margen total (₡) | Margen por entrega (₡) |
| --- | --- | --- | --- |
| Limón–San José | 100 | 10,509,500 | 105,095 |
| Limón–Guápiles | 100 | 7,189,000 | 71,890 |
| Limón–Puerto Viejo | 129 | 4,921,500 | 38,151 |
| Limón–Siquirres | 101 | 3,954,000 | 39,149 |
| Limón–Cahuita | 95 | 2,736,000 | 28,800 |
| Limón–Moín | 133 | 982,500 | 7,387 |

![Margen por ruta y por tipo de carga](margen_ruta_carga.png)

## Conclusiones para el jefe

1. **Limón–San José** deja el mayor margen total. **Limón–Moín** es la ruta con más viajes pero con el menor margen por entrega (₡7,387), por lo que conviene revisar sus tarifas.
2. La carga **refrigerada** es la más rentable (₡10.73 millones). La **paletizada** deja el menor margen.
3. **Puntualidad:** solo 2 de cada 3 entregas llegan a tiempo. Los retrasos son cortos (de 1 a 4 días), pero frecuentes.
4. Conviene tratar con cuidado el combustible faltante y las tarifas en cero: están registrados, pero afectan el margen si no se filtran.

## Limitaciones

- El margen se calcula solo **después de combustible**. No incluye salarios, mantenimiento ni otros costos.
- La correlación alta entre kilómetros y combustible se debe en gran parte a que cada ruta tiene una distancia distinta. Dentro de una misma ruta, los puntos están mucho más dispersos.
- Las entregas por mes se calcularon según la fecha de entrega; las 136 sin fecha (en tránsito y canceladas) se muestran aparte.

## Qué aprendí

- Unir tablas sin revisar duplicados multiplica filas. Primero se limpia y luego se une.
- Marcar filas con banderas es mejor que borrarlas, porque cada análisis puede explicar lo que excluye.
- Un número solo no basta: el margen total de una ruta y el margen por entrega cuentan historias distintas.
