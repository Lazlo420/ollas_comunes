# Ollas Comunes — Asignación espacial justicia-sensible (Lima Metropolitana)

Repositorio de soporte para el paper *"Justice-Sensitive Spatial Allocation in Informal Urban Food Systems (Ollas Comunes, Lima Metropolitana)"*, en preparación para envío a *Cities*. Identifica desajustes territoriales entre zonas de vulnerabilidad alimentaria estructural y la distribución actual de ollas comunes en tres distritos de Lima (Independencia, Villa El Salvador, Carabayllo), y usa un modelo de cobertura óptima (MCLP) ponderado por vulnerabilidad para priorizar dónde ubicar nuevas ollas.

## Estructura del repo

```
data/
  raw/                        # Insumos originales, sin tocar
    Mankachay 16_01_2024_original.xlsx   # Registro MIDIS de ollas comunes
    ollas_lima.csv                        # Ollas filtradas para Lima
    Manzanas/                             # Shapefile de manzanas (NSE por manzana)
    zonas_vivienda_lima_metropolitana/    # Shapefile de acceso a agua/luz
  processed/                  # Generado por los notebooks (no versionar en git, ver .gitignore)
    Producto/                 # Hexágonos con variables, clusters oficiales, ollas
    Apoyo_Mapa/                # Límites distritales descargados de OSM

notebooks/
  01_datos_vulnerabilidad_clustering.ipynb   # Stages 1-3: datos, índice de vulnerabilidad, clustering
  02_cobertura_mclp.ipynb                    # Stages 4-5: cobertura existente + MCLP
```

## Cómo correr

1. `01_datos_vulnerabilidad_clustering.ipynb` de principio a fin (requiere internet: descarga límites distritales de Nominatim y datos poblacionales de HDX). Exporta a `data/processed/Producto/`.
2. `02_cobertura_mclp.ipynb`, que lee lo que exportó el paso 1.

Ambos notebooks asumen que se ejecutan con `notebooks/` como directorio de trabajo (rutas relativas `../data/...`).

## Metodología (resumen)

1. **Datos y agregación** — Registro Mankachay (MIDIS), Censo INEI 2017 (agua, luz, NSE por manzana), población por grupo etario (CIESIN/Meta), límites distritales (OSM vía UrbanPy).
2. **Estandarización espacial** — grilla hexagonal H3 resolución 9.
3. **Perfil de vulnerabilidad territorial** — k-means (k=3: low/moderate/high) sobre 4 variables normalizadas (z-score): % población vulnerable, % sin agua, % sin luz, % NSE bajo. Los hexágonos sin datos de manzana/población se excluyen **antes** de clusterizar (regla determinística), no se dejan como un cluster más a descubrir.
4. **Simulación de cobertura** — actualmente un chequeo de radio fijo (`d_max`) contra ollas existentes. *(La metodología de anillos H3 jerárquicos descrita en el borrador del paper nunca se implementó — ver pendientes.)*
5. **Optimización MCLP** — Maximal Covering Location Problem (Church & ReVelle, 1974), ponderado por un índice continuo de vulnerabilidad por hexágono (w_i), resuelto con OR-Tools/CBC.

## Estado actual / pendientes

### Resuelto en el código
- Circularidad en el clustering: se sacó el conteo de ollas (`Código`) como variable de entrada del k-means.
- k=3 (low/moderate/high), con exclusión determinística de hexágonos vacíos antes de clusterizar (evita que el k-means tenga que separar, en el mismo paso, el hexágono vacío de la vulnerabilidad baja real — eso distorsionaba el silhouette).
- Silhouette scores (k=3,4,5) y tabla de centroides (Tabla 2 del paper) automatizados.
- w_i: índice de vulnerabilidad continuo por hexágono (no promedio por cluster) usado como peso en el MCLP.
- Distancias vectorizadas en el MCLP (antes: doble for-loop en Python).
- Código para curva de cobertura marginal (p=1...15) y para el experimento clave ponderado vs. no ponderado — listo, falta correrlo con datos reales.
- % de ollas georreferenciadas por distrito: Independencia 90.7%, Carabayllo 88.5%, Villa El Salvador 100%.

### Pendiente — bugs conocidos, no resueltos todavía
- **Los clusters de `01_...` y `02_...` no son la misma clusterización.** `02_cobertura_mclp.ipynb` vuelve a correr su propio k-means dentro de `preprocesado()` sobre los datos ya exportados a shapefile, en vez de reusar la clusterización oficial (`Clusters_{nombre}.shp`) de `01_...`. Confirmado visualmente (los mapas de cluster no coinciden). Hay que hacer que `02_...` cargue los clusters oficiales en vez de recalcularlos.
- **Penalización por oferta existente en el MCLP:** por decidir el diseño exacto (penalización continua en el objetivo vs. distancia mínima dura vs. descuento sobre w_i) antes de implementarlo.

### Pendiente — requiere una decisión o dato del equipo (no es código)
- Fuente exacta de la clasificación SES por manzana (columna `NSE16`, probable APEIM, sin confirmar).
- Justificación del rango etario 15-24 como población vulnerable (no se encontró un estándar MIDIS/WFP con ese corte exacto).
- Validación de capacidad vs. raciones reales por olla.
- Radio de servicio (`d_max=200m`): justificar el valor; nota de limitación pendiente sobre distancia euclidiana vs. pendiente/red en Independencia (laderas).
- Simulación jerárquica de cobertura con anillos H3 (Stage 4 del borrador): nunca se implementó — decidir si se construye o se reescribe el texto para reflejar el radio fijo simple que sí existe.
- Definición exacta de "demanda" por hexágono.
- Sensibilidad del esquema de pesos iguales en el índice compuesto (o mover a limitaciones si no se hace).

### Bibliografía a revisar antes de citar
- **Regal et al., citado como 2023** en el borrador — la publicación de UrbanPy que coincide (Lima, COVID-19, hexágonos H3, accesibilidad alimentaria) parece ser de **2022**, no 2023.
- **Rousseeuw (1987)** — falta agregarla, ahora que se reportan silhouette scores. *Silhouettes: A graphical aid to the interpretation and validation of cluster analysis.* J. Computational and Applied Mathematics, 20, 53-65.
- **Church & ReVelle (1974)** — confirmada, ya citada correctamente.
- Opcional: **Blanco & Gázquez**, *Fairness in Maximal Covering Location Problems* (arXiv:2204.06446) como antecedente de MCLP con criterios de equidad.
- Revisar respaldo bibliográfico para: (a) limitación de distancia euclidiana en laderas informales, (b) fuente APEIM vs. INEI para NSE por manzana, (c) criterio etario 15-24 como vulnerable.

## Dependencias

`geopandas`, `pandas`, `numpy`, `scikit-learn`, `ortools`, `urbanpy`, `h3`, `matplotlib`, `scipy`, `requests`.
