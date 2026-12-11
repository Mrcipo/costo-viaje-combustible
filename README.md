# ¿Cuánto me sale el viaje en combustible? — Costo por ruta, provincia y velocidad

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

**App online:** https://costo-viaje-combustible.streamlit.app

## Resumen ejecutivo

Una flota, una empresa de fletes o cualquier persona que sale a la ruta necesita presupuestar el combustible antes de viajar, con el precio del litro de **cada provincia que cruza** y para **la fecha del viaje**. La app calcula el costo de una ruta real en Argentina, compara manejar a ~100 km/h contra ~130 km/h y muestra las estaciones más baratas sobre el recorrido. El dato clave para decidir: a 130 km/h se gasta **~32% más** combustible por km, a cambio de ~23% menos tiempo de manejo.

## Arquitectura y flujo de datos

```mermaid
flowchart LR
    A[APIs públicas<br/>Secretaría de Energía · ArgentinaDatos<br/>Georef · Ministerio de Ambiente] --> B[Descarga reanudable<br/>src/descargar.py → CSV]
    B --> C[Calidad + normalización<br/>src/procesar.py · src/etiqueta.py]
    C --> D[(Parquet procesado<br/>data/processed)]
    D --> E[Anomalías + pronóstico 1-3 meses<br/>src/analisis.py]
    D --> F[Modelo físico 100 vs 130 km/h<br/>src/consumos.py]
    G[En vivo: OSRM rutas · Open-Meteo clima] --> H[Costo del viaje<br/>src/viaje.py]
    E --> H
    F --> H
    H --> I[App Streamlit<br/>app/app.py]
    E --> R[Reportes de calidad y validación<br/>reportes/]
```

`src/pipeline.py` encadena descarga → procesamiento → análisis → ejecución del notebook, y deja los resultados en `reportes/`.

## Decisiones técnicas clave

- **Calidad de datos antes que modelo.** Sobre 3.383.105 registros de precios (2016–2026) se descartan 325 fechas imposibles (años 1572, 0008…) y 235 precios inválidos, y se excluyen 40.324 estación-mes con precio fuera de rango contra su provincia (z robusto con mediana/MAD). Todo queda documentado en `reportes/calidad_*.md` y `reportes/resumen_limpieza.json`.
- **Tratamiento explícito de un quiebre regulatorio.** Desde la Res. 717/2025 informan muchas menos estaciones (~3.576 → ~817 por mes en nafta súper). Se arrastra el precio como máximo 3 meses y se excluyen los provincia-mes con menos de 3 estaciones (551 de 13.388).
- **Validación temporal sin *data leakage*.** El pronóstico a 1, 2 y 3 meses (Gradient Boosting y Ridge) se valida *walk-forward*, sin mezclar fechas al azar, y siempre contra dos líneas base: "último precio" e "último precio + inflación".
- **Tres métodos de anomalías** (z-score móvil, STL, Isolation Forest): solo se marca un provincia-mes cuando coinciden 2 o más. Los errores de carga se eliminan; los saltos reales se conservan.
- **Modelo físico calibrado con mediciones reales** (consumo = c100 · [(1−f) + f·(v/100)²]) y validado dejando uno afuera, en lugar de un porcentaje fijo.
- **Reproducible con Docker.** Una sola imagen para el pipeline y la app; los datos procesados vienen en el repo para que la app funcione sin descargar ~770 MB. 10 tests con pytest corren sobre datos sintéticos, sin internet.

## Resultados / insights de negocio

Todos los números salen de la corrida del 06/11/2026 (`reportes/` y `presentacion/resumen.md`).

**Pronóstico del precio del litro (MAPE, validación walk-forward):**

| Horizonte | Gradient Boosting | Último precio + inflación | Último precio | Mejora vs último precio |
|---|---|---|---|---|
| 1 mes | 3,2% | 3,5% | 4,3% | 25% |
| 2 meses | 4,2% | 5,1% | 5,8% | 28% |
| 3 meses | 6,3% | 6,8% | 8,8% | 29% |

Lectura honesta: el modelo reduce el error típico, pero ningún modelo anticipa saltos bruscos (R² del cambio de precio ≈ 0; en RMSE empata o pierde contra "último precio + inflación" a 1 y 3 meses). Por eso la app muestra un rango y no un único valor.

- **Velocidad:** a 130 km/h se gasta ~32% más por km que a 100 km/h (rango 27–38%); error mediano de validación de 5% a 130 km/h.
- **Ejemplo real:** Córdoba → Mendoza (689 km): $85.839 a 100 km/h contra $113.443 a 130 km/h (+$27.604), 6,9 h contra 5,3 h de manejo.
- **Anomalías:** 465 provincia-mes detectados por 2 o más métodos; los más grandes coinciden con eventos reales en las 24 provincias a la vez (sep-2018, congelamiento de sep-2023, dic-2023).
- **Uso de negocio:** presupuesto de combustible por viaje para flotas y fletes, política de velocidad como decisión de costos, y dónde cargar sobre la ruta.

## Cómo ejecutarlo localmente

Requisito: Docker Desktop (no hace falta tener Python instalado).

```bash
git clone https://github.com/Mrcipo/costo-viaje-combustible.git
cd costo-viaje-combustible
docker compose build                 # la primera vez ~20 min

docker compose up app                # app: http://localhost:8501 · Jupyter: http://localhost:8888
```

Volver a generar todo desde las fuentes:

```bash
docker compose run --rm datos python -m src.descargar todo            # descarga
docker compose run --rm datos python -m src.pipeline --sin-descarga   # procesa, analiza y ejecuta el notebook
docker compose run --rm datos python -m pytest -q tests               # 10 tests
```

Sin instalar nada: abrí `reportes/TP_costo_viaje_combustible.html` (notebook ejecutado). Detalle paso a paso en [`LEEME.md`](LEEME.md).

## Visualización

[INSERTAR CAPTURA/GIF DEL DASHBOARD AQUÍ]

## Limitaciones

- La base oficial de consumos no informa el año del modelo; las pruebas a velocidad constante son 16.
- La ruta no considera pendientes ni tránsito; los ajustes por clima usan supuestos simples.
- En provincias chicas, desde jul-2025 el precio puede salir de 1–2 estaciones (la app lo avisa).

## Contexto

Desarrollado como trabajo final de la materia *Infraestructura para la ciencia de datos*.

## Fuentes y licencias

Precios: Secretaría de Energía (CC-BY 4.0). Rutas: © colaboradores de OpenStreetMap (ODbL), vía OSRM. Clima: Open-Meteo (CC-BY 4.0). Provincias y localidades: API Georef. Inflación y dólar: ArgentinaDatos. Consumos: Ministerio de Ambiente, Licencias de Configuración Ambiental. Detalle en [`LEEME.md`](LEEME.md).
