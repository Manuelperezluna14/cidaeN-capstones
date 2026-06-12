# CIDaeN — Capstones (versión pública)

Notebooks del **Máster en Ciencias de Datos (CIDaeN, UCLM)** preparados para portfolio personal.

## Qué es esto

Versiones **depuradas y reescritas** de los proyectos prácticos del máster. No incluyen:

- Enunciados ni material evaluable de la universidad
- Logos o plantillas institucionales
- Datasets con restricciones de redistribución
- Outputs pesados ni rutas locales

Cada notebook tiene una introducción con contexto, dataset y enfoque. Los resultados se reproducen ejecutándolo localmente.

## Módulos

| Módulo | Carpeta | Tema |
|--------|---------|------|
| 1 | [m01](m01/) | Fórmula 1 — Pandas |
| 2 | [m02](m02/) | IMDb + TMDb |
| 3 | [m03](m03/) | EDA películas |
| 4 | [m04](m04/) | Churn telecomunicaciones |
| 5 | [m05](m05/) | Precios vivienda (2 partes) |
| 6 | [m06](m06/) | Clasificación de imágenes |
| 7 | [m07](m07/) | Demanda eléctrica (2 partes) |
| 8 | [m08](m08/) | Recomendación de libros |
| 9 | [m09](m09/) | Airbnb Valencia |
| 11 | [m11](m11/) | Cartelera cine en AWS |
| 12 | [m12](m12/) | Sentimiento Amazon Reviews |
| 13 | [m13](m13/) | ETL data lake |
| 14 | [m14](m14/) | Despliegue de modelos |

El módulo 10 (AWS Academy) no tiene notebook; fue evaluación teórica y laboratorio guiado.

## Portfolio web

Visor integrado y contexto de cada módulo:

**https://manuelperezluna14.github.io/personal-web/#master**

## Regenerar desde el portfolio

Los notebooks se generan desde el proyecto [personal-web](https://github.com/Manuelperezluna14/personal-web):

```bash
cd personal-web
python scripts/prepare_capstone_notebooks.py
python scripts/sync_capstones_repo.py
```

## Licencia

Código propio bajo MIT. Los datasets pertenecen a sus respectivas fuentes (Kaggle, APIs públicas, etc.).
