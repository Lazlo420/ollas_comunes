# Ollas Comunes — Asignación espacial justicia-sensible (Lima Metropolitana)

Repositorio de soporte para el paper *"Justice-Sensitive Spatial Allocation in Informal Urban Food Systems (Ollas Comunes, Lima Metropolitana)"*, en preparación para envío a *Cities*. Identifica desajustes territoriales entre zonas de vulnerabilidad alimentaria estructural y la distribución actual de ollas comunes en tres distritos de Lima (Independencia, Villa El Salvador, Carabayllo), y usa un modelo de cobertura óptima (MCLP) ponderado por vulnerabilidad para priorizar dónde ubicar nuevas ollas.

## Estructura del repo

```
data/
  raw/                        # Insumos originales, sin tocar
    Mankachay 16_01_2024_original.xlsx   # Registro MIDIS de ollas comunes
    ollas_lima.csv                        # Ollas filtradas para Lima
    Manzanas/                             # Shapefile de manzanas (NSE por manzana) -- NO incluido en el repo:
                                           # dato comprado a NaviSystems, licencia no permite redistribución.
                                           # Solicitar acceso directamente si se necesita re-correr desde cero.
    zonas_vivienda_lima_metropolitana/    # Shapefile de acceso a agua/luz
  processed/                  # Generado por los notebooks (no versionar en git, ver .gitignore)
    Producto/                 # Hexágonos con variables, clusters oficiales, ollas
    Apoyo_Mapa/                # Límites distritales descargados de OSM

notebooks/
  01_datos_vulnerabilidad_clustering.ipynb        # Stages 1-3: datos, índice de vulnerabilidad, clustering
  02_cobertura_mclp.ipynb                         # Stages 4-5: cobertura existente + MCLP
  03_experimento_ponderado_vs_no_ponderado.ipynb  # Pregunta #16 (experimento clave): tabla + mapas, standalone
  04_sensibilidad_robustez.ipynb                  # Checks de robustez: sensibilidad de d_max, de pesos de w_i, y k=5 en Villa
```

## Cómo correr

```
pip install -r requirements.txt   # Python: ver python_version.txt
```

1. `01_datos_vulnerabilidad_clustering.ipynb` de principio a fin (requiere internet: descarga límites distritales de Nominatim y datos poblacionales de HDX). Exporta a `data/processed/Producto/`.
2. `02_cobertura_mclp.ipynb`, que lee lo que exportó el paso 1. Al final exporta `gdf_filtered`/`ollas_in` por distrito a `data/processed/Experimento/`.
3. `03_experimento_ponderado_vs_no_ponderado.ipynb` (opcional, standalone) — solo necesita lo que exportó el paso 2, no repite el pipeline completo.
4. `04_sensibilidad_robustez.ipynb` (opcional, standalone) — igual que el paso 3, solo lee lo que exportó el paso 2.

Todos los notebooks asumen que se ejecutan con `notebooks/` como directorio de trabajo (rutas relativas `../data/...`).

## Metodología (resumen)

1. **Datos y agregación** — Registro Mankachay (MIDIS), Censo INEI 2017 (agua, luz, NSE por manzana), población por grupo etario (CIESIN/Meta), límites distritales (OSM vía UrbanPy).
2. **Estandarización espacial** — grilla hexagonal H3 resolución 9.
3. **Perfil de vulnerabilidad territorial** — k-means (k=3: low/moderate/high) sobre 4 variables normalizadas (z-score): % población vulnerable, % sin agua, % sin luz, % NSE bajo. Los hexágonos sin datos de manzana/población se excluyen **antes** de clusterizar (regla determinística), no se dejan como un cluster más a descubrir.
4. **Simulación de cobertura** — actualmente un chequeo de radio fijo (`d_max`) contra ollas existentes. *(La metodología de anillos H3 jerárquicos descrita en el borrador del paper nunca se implementó — ver pendientes.)*
5. **Optimización MCLP** — Maximal Covering Location Problem (Church & ReVelle, 1974), ponderado por un índice continuo de vulnerabilidad por hexágono (w_i), resuelto con OR-Tools/CBC.

## Estado actual / pendientes

### Resuelto en el código
- k=3 (low/moderate/high), con exclusión determinística de hexágonos vacíos antes de clusterizar (evita que el k-means tenga que separar, en el mismo paso, el hexágono vacío de la vulnerabilidad baja real — eso distorsionaba el silhouette).
- Silhouette scores (k=3,4,5) y tabla de centroides (Tabla 2 del paper) automatizados.
- w_i: índice de vulnerabilidad continuo por hexágono (no promedio por cluster) usado como peso en el MCLP.
- Distancias vectorizadas en el MCLP (antes: doble for-loop en Python).
- Código para curva de cobertura marginal (p=1...15) y para el experimento clave ponderado vs. no ponderado — listo, falta correrlo con datos reales.
- % de ollas georreferenciadas por distrito: Independencia 90.7%, Carabayllo 88.5%, Villa El Salvador 100%.
- Checks de robustez (`04_sensibilidad_robustez.ipynb`): sensibilidad de `d_max` (200/400/600m) — el patrón central (ponderado cubre más del cluster extremo que no ponderado) se sostiene en los 3 distritos y los 3 radios; k=5 en Villa — el cluster High se mantiene agrupado (Jaccard 0.938 contra k=3), no se dispersa. Ambos quedan como robustez confirmada.

### Pendiente — requiere validacion teorica
- Fuente exacta de la clasificación SES por manzana (columna `NSE16`, probable APEIM, sin confirmar).
- Validación de capacidad vs. raciones reales por olla.
- Radio de servicio (`d_max=200m`): justificar el valor; nota de limitación pendiente sobre distancia euclidiana vs. pendiente/red en Independencia (laderas).
- Simulación jerárquica de cobertura con anillos H3 (Stage 4 del borrador): nunca se implementó — decidir si se construye o se reescribe el texto para reflejar el radio fijo simple que sí existe.
- Definición exacta de "demanda" por hexágono.
- **Sensibilidad de pesos del índice w_i (`04_sensibilidad_robustez.ipynb`): resultado mixto, no reportar como "estable" sin matiz.** El índice continuo w_i es robusto a excluir cualquier componente (correlación 0.82–1.0 con el original), así que el MCLP no se mueve mucho. Pero la clusterización discreta de 3 niveles (Tabla 2) sí es sensible a qué componente se excluye, sobre todo en Carabayllo (ARI hasta 0.116 contra el cluster oficial). Falta decidir cómo se redacta esto en Limitaciones.

## Dependencias

`geopandas`, `pandas`, `numpy`, `scikit-learn`, `ortools`, `urbanpy`, `h3`, `matplotlib`, `scipy`, `requests`.

Versiones exactas congeladas del entorno que produjo las corridas del paper: ver `requirements.txt` y `python_version.txt` (generados con `pip freeze` desde el entorno `UP_mich`).
