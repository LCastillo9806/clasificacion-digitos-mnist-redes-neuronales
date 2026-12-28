# Clasificación de dígitos manuscritos (MNIST) con redes neuronales

> **Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia**  
> Módulo 2 · Introducción a Machine Learning con Python · Proyecto aplicado del Módulo 2

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![tensorflow](https://img.shields.io/badge/tensorflow-informational?style=flat-square) ![keras](https://img.shields.io/badge/keras-informational?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-informational?style=flat-square) ![numpy](https://img.shields.io/badge/numpy-informational?style=flat-square) ![pandas](https://img.shields.io/badge/pandas-informational?style=flat-square) ![matplotlib](https://img.shields.io/badge/matplotlib-informational?style=flat-square)

Proyecto aplicado del Módulo 2. Se compara el desempeño de clasificadores de dígitos manuscritos sobre MNIST (60.000 imágenes de entrenamiento y 10.000 de prueba, 28 × 28 px). El núcleo del trabajo es un barrido experimental de perceptrones multicapa en Keras variando el número de capas ocultas, de neuronas y de épocas, midiendo accuracy y tiempo de entrenamiento. También se plantean una red convolucional y un SVM. **Extensión 2026:** se completó el proyecto implementando KNN y SVM, corrigiendo la red convolucional y normalizando las entradas del MLP; los cuatro enfoques se comparan sobre las mismas 10.000 imágenes de prueba.

![Flujo de trabajo](figuras/00_flujo.png)

**Equipo:** Luis Alberto Castillo Sanabria, Oscar Alberto Barbosa Bohórquez, Arnoldo Rincón.

## Contenido

| # | Notebook | Tipo | Descripción | Colab |
|---|---|---|---|---|
| 1 | [`proyecto_mnist_redes_neuronales.ipynb`](notebooks/proyecto_mnist_redes_neuronales.ipynb) | Proyecto | **Notebook del proyecto (metodología CRISP-DM).** Marco teórico (perceptrón, redes densas y convolucionales), entendimiento de MNIST, funciones propias de modelado y evaluación, preprocesamiento (aplanado y one-hot), barridos de arquitectura y evaluación. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales/blob/main/notebooks/proyecto_mnist_redes_neuronales.ipynb) |
| 2 | [`extension_2026_knn_svm_mlp_cnn.ipynb`](notebooks/extension_2026_knn_svm_mlp_cnn.ipynb) | Extensión 2026 | **Comparación completa: KNN, SVM, MLP y CNN.** Completa los pendientes de 2023: KNN (k elegido por validación) y SVM con kernel RBF sobre 50 componentes principales, MLP con entradas normalizadas y la CNN original corregida (softmax, pérdida categórica, normalización). Incluye tabla comparativa, curvas de aprendizaje, matriz de confusión y ejemplos mal clasificados. | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales/blob/main/notebooks/extension_2026_knn_svm_mlp_cnn.ipynb) |

## Resultados destacados

- Profundidad con 32 neuronas y 5 épocas: 1 capa **0,891** → 2 capas 0,809 → 3 capas 0,489 → 4 capas **0,113** (el modelo deja de aprender).
- Más épocas recuperan las redes profundas: 2 capas × 32 con 20 épocas llegan a 0,904.
- Ancho con 1 capa: 32 → 0,886 · 64 → 0,906 · 128 → 0,916 · 256 → **0,923** (11 s).
- **Mejor modelo: 1 capa × 128 neuronas, 10 épocas → accuracy 0,932 en 13,7 s.** 2 y 3 capas de 128 no mejoran (0,930 y 0,920) y tardan 3–4 veces más.
- En 2023 la red convolucional quedó mal configurada (accuracy 0,096) y la celda de SVM no terminó; ambos puntos se resolvieron en la extensión 2026.
- **SVM RBF (PCA-50): 98,68 %** de accuracy (18 s de entrenamiento) · **CNN corregida: 98,67 %** (28 s; en 2023: 9,6 %).
- MLP 1×128 con entradas normalizadas: **97,78 %** (en 2023: 93,2 %) · MLP 4×32: 96,19 % (en 2023: 11,3 %).
- KNN con k = 5 sobre PCA-50: **97,48 %**.
- La CNN se equivoca en 133 de 10.000 imágenes; la confusión más frecuente es el 5 leído como 3.

![Resultados](figuras/00_resultados.png)

## Galería

**Comparación de accuracy y tiempo de entrenamiento de los cinco modelos (2026).**

<img src="figuras/extension_2026_knn_svm_mlp_cnn_fig00.png" width="620">

**Curvas de aprendizaje de los MLP y de la CNN corregida.**

<img src="figuras/extension_2026_knn_svm_mlp_cnn_fig01.png" width="620">

**Matriz de confusión de la CNN sobre las 10.000 imágenes de prueba.**

<img src="figuras/extension_2026_knn_svm_mlp_cnn_fig02.png" width="620">

**Ejemplos de dígitos mal clasificados por la CNN.**

<img src="figuras/extension_2026_knn_svm_mlp_cnn_fig03.png" width="620">

**Muestra aleatoria de dígitos de MNIST.**

<img src="figuras/proyecto_mnist_redes_neuronales_fig00.png" width="620">

**Curvas de entrenamiento/validación al aumentar el número de capas (1 a 4).**

<img src="figuras/proyecto_mnist_redes_neuronales_fig01.png" width="620">

**Curvas al variar el número de neuronas (32 a 256).**

<img src="figuras/proyecto_mnist_redes_neuronales_fig03.png" width="620">

**Curvas para 128 neuronas con 1, 2 y 3 capas.**

<img src="figuras/proyecto_mnist_redes_neuronales_fig04.png" width="620">

## Conclusiones

- **Proyecto completado (2026):** KNN, SVM, MLP y CNN quedaron implementados y evaluados sobre el mismo conjunto de prueba.
- SVM con kernel RBF sobre 50 componentes principales (98,68 %) y la CNN corregida (98,67 %) son los mejores modelos; la CNN tiene más margen de mejora con más épocas y aumento de datos.
- Los problemas de 2023 eran de configuración, no de los algoritmos: normalizar los píxeles, usar softmax con una pérdida categórica y el optimizador Adam llevó la CNN de 9,6 % a 98,7 % y el MLP profundo de 11,3 % a 96,2 %.
- En 2023, una red densa de una capa con 128 neuronas fue el mejor modelo (93,2 %); con entradas normalizadas alcanza 97,8 %.
- KNN (97,5 %) no requiere entrenamiento, pero su costo de predicción y memoria crece con el tamaño del conjunto de datos.

## Documentación

| Documento | Markdown | PDF |
|---|---|---|
| Informe técnico (resultados, figuras y conclusiones) | [INFORME.md](docs/INFORME.md) | [INFORME.pdf](docs/INFORME.pdf) |
| Manual técnico (instalación, ejecución, datos, solución de problemas) | [MANUAL_TECNICO.md](docs/MANUAL_TECNICO.md) | [MANUAL_TECNICO.pdf](docs/MANUAL_TECNICO.pdf) |

## Ejecución rápida

**En Google Colab:** usa el botón *Abrir en Colab* de cada notebook en la tabla de contenido.

**En local:**

```bash
git clone https://github.com/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales.git
cd clasificacion-digitos-mnist-redes-neuronales
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

## Datos

| Conjunto | Fuente |
|---|---|
| MNIST | `keras.datasets.mnist` y `fetch_openml('mnist_784')` (descarga automática). |

## Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Coautores del proyecto:** Oscar Alberto Barbosa Bohórquez, Arnoldo Rincón.
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- **Extensión 2026** (`extension_2026_knn_svm_mlp_cnn.ipynb`): desarrollada por Luis Alberto Castillo Sanabria para completar el proyecto, a partir del trabajo original del equipo.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.

## Parte del diplomado

Índice general: [diplomado-ml-datascience-unal](https://github.com/LCastillo9806/diplomado-ml-datascience-unal). Otros repositorios del mismo módulo:

- [mlds-m2u1-introduccion-scikit-learn](https://github.com/LCastillo9806/mlds-m2u1-introduccion-scikit-learn) — Introducción al aprendizaje computacional con scikit-learn
- [mlds-m2u2-evaluacion-sobreajuste](https://github.com/LCastillo9806/mlds-m2u2-evaluacion-sobreajuste) — Evaluación del desempeño, complejidad y sobreajuste
- [mlds-m2u3-clasificacion-no-lineal-series-tiempo](https://github.com/LCastillo9806/mlds-m2u3-clasificacion-no-lineal-series-tiempo) — Clasificación no lineal y series de tiempo con redes neuronales
- [mlds-m2u4-clustering-no-supervisado](https://github.com/LCastillo9806/mlds-m2u4-clustering-no-supervisado) — Aprendizaje no supervisado: agrupamiento con K-Means y métodos jerárquicos
- [mlds-m2u5-pca-pipelines-eigenfaces](https://github.com/LCastillo9806/mlds-m2u5-pca-pipelines-eigenfaces) — Reducción de dimensionalidad (PCA), eigenfaces y pipelines de scikit-learn
