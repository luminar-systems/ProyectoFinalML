# Proyecto Final - Clasificador Multi-Clase (HAR)

Clasificacion de 6 actividades humanas a partir de 561 senales de acelerometro y giroscopio (dataset HAR, UCI 240), comparando tres familias de modelos.

## Modelos
- Random Forest, XGBoost y una red neuronal (TensorFlow/Keras).
- 5 experimentos por familia (15 en total), registrados en `bitacora_experimentos.csv`.
- Seleccion del mejor por F1 macro en test, feature importance, ensamble por voto mayoritario con bootstrap, matriz de confusion y diagnostico de sobreajuste.

## Resultados
| Modelo | F1 test |
|---|---|
| XGBoost (mejor) | 0.9951 |
| Ensamble | 0.9904 |
| Random Forest | 0.9826 |
| Red neuronal | 0.9815 |

## Como ejecutar
1. Instalar dependencias: `pip install pandas numpy scikit-learn xgboost tensorflow seaborn matplotlib`.
2. Abrir `proyecto_har_clasificador.ipynb` y ejecutar de arriba a abajo. La primera celda de datos descarga el dataset una vez.

## Archivos
- `proyecto_har_clasificador.ipynb` - notebook completo.
- `bitacora_experimentos.csv` - registro de los 15 experimentos.
- `figuras/` - graficos de feature importance y matriz de confusion.
- `brief_presentacion_proyecto.html` - resumen ejecutivo del proyecto.
