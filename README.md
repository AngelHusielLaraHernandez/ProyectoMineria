# Observatorio de Videojuegos

Proyecto académico de minería de datos sobre un catálogo curado de videojuegos de Backloggd y Metacritic. Incluye inspección y limpieza, análisis exploratorio, agrupamiento, clasificación y una aplicación Streamlit para explorar resultados y estimaciones de popularidad relativa.

La implementación vigente está directamente en la raíz. El trabajo inicial se conserva en [Anteproyecto](Anteproyecto/) y los documentos, presentaciones, prácticas y variantes se reúnen en [Documentacion](Documentacion/).

El objetivo es estudiar interacciones relativas en Backloggd y diferencias entre recepción de usuarios y prensa. **Los resultados no miden ventas ni éxito comercial.**

## Estructura

```text
.
├── app.py                Entrada de la aplicación Streamlit
├── pages/                Exploración, predicción y explicación del modelo
├── src/                  Pipeline, análisis, entrenamiento e inferencia
├── data/                 Datos de entrada, datos limpios y exportaciones
├── models/               Modelos entrenados y metadatos
├── reports/              Resultados y evidencias que también consume la app
├── assets/               Estilos, fuentes y recursos de interfaz
├── tests/                Pruebas de datos, modelos, pipeline y aplicación
├── herramientas/         Utilidades de documentación y revisión
├── .streamlit/           Configuración de la aplicación
├── requirements.txt      Dependencias fijadas
├── requirements-lock.txt Entorno registrado
├── Anteproyecto/         Etapa inicial y sus fuentes
├── Documentacion/        Informe final, presentación, prácticas y variantes
└── README.md
```

`reports/` permanece junto al código porque la aplicación y las verificaciones utilizan sus resultados. Los entornos virtuales y las cachés se conservan en el respaldo privado y se excluyen de Git.

## Ejecución

El entorno documentado utiliza Python 3.14. Desde la raíz:

```sh
python3.14 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py
```

La aplicación abre normalmente en `http://localhost:8501`. Para verificar el proyecto:

```sh
.venv/bin/python -m pytest -q
```

## Flujo de datos

1. Inspección del catálogo y comprobación de procedencia.
2. Limpieza y creación de tablas reproducibles.
3. Análisis de correlaciones y agrupamientos, incluidos K-Means, DBSCAN y Ward.
4. Comparación de clasificadores y conservación de Random Forest como modelo activo.
5. Inferencia y consulta de juegos similares desde la aplicación.

```sh
# Regenera los artefactos; no hace falta para abrir la versión ya preparada.
.venv/bin/python -m src.pipeline
# Entrada equivalente:
.venv/bin/python src/run_all.py
```

Los modelos, datos y resultados deben corresponder al mismo manifiesto. No se cambió el código del pipeline ni se reentrenaron modelos como parte de la reorganización de carpetas.

## Datos, modelos y resultados

- [Maestro curado](data/raw/games_curated.csv).
- [Metadatos del modelo activo](models/metadata.json).
- [Evaluación y limitaciones](reports/evaluacion.md).
- [Comparación de modelos](reports/tables/comparativo_modelos.csv).
- [Métricas de prueba](reports/tables/metricas_prueba.csv).
- [Guía técnica de módulos, páginas y artefactos](Documentacion/GUIA_TECNICA.md).

Las predicciones son orientativas. La comparación con Weka y el estado de Orange se documentan en las evidencias; no se atribuyen corridas o resultados que no estén registrados.

## Documentación y variantes

- [Índice de documentación](Documentacion/README.md).
- [Informe final y fuente LaTeX](Documentacion/informe-final/).
- [PDF final](Documentacion/informe-final/main.pdf).
- [Presentación](Documentacion/presentacion/).
- [Anteproyecto](Anteproyecto/).
- [Prácticas](Documentacion/practicas/).
- [Paquete de entrega](Documentacion/entregable-final/).
- [Prototipos de interfaz](Documentacion/variantes/).

La publicación de este repositorio no inicia un servicio Streamlit ni despliega una aplicación. Las fuentes y los recursos conservan su procedencia y las limitaciones documentadas.

Validación de la reorganización: 144 pruebas aprobadas desde la nueva raíz, conservando el código del pipeline, los datos, los modelos y sus resultados.
