# Informe técnico — Clasificación de dígitos manuscritos (MNIST) con redes neuronales

| Campo | Detalle |
|---|---|
| Autor | Luis Alberto Castillo Sanabria (con Oscar Alberto Barbosa Bohórquez, Arnoldo Rincón) |
| Programa | Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia |
| Módulo | Módulo 2 · Introducción a Machine Learning con Python |
| Unidad | Proyecto aplicado del Módulo 2 |
| Periodo | 2023 (extensión 2026) |
| Repositorio | https://github.com/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales |

## 1. Resumen

Proyecto aplicado del Módulo 2. Se compara el desempeño de clasificadores de dígitos manuscritos sobre MNIST (60.000 imágenes de entrenamiento y 10.000 de prueba, 28 × 28 px). El núcleo del trabajo es un barrido experimental de perceptrones multicapa en Keras variando el número de capas ocultas, de neuronas y de épocas, midiendo accuracy y tiempo de entrenamiento. También se plantean una red convolucional y un SVM. **Extensión 2026:** se completó el proyecto implementando KNN y SVM, corrigiendo la red convolucional y normalizando las entradas del MLP; los cuatro enfoques se comparan sobre las mismas 10.000 imágenes de prueba.

## 2. Objetivos

- Objetivo de negocio: analizar pros y contras de cada algoritmo en precisión y eficiencia.
- Meta de ML: encontrar el modelo con mejor balance accuracy/tiempo para dígitos manuscritos.
- Medir el efecto de la profundidad, el ancho y las épocas de entrenamiento.

## 3. Metodología

El trabajo se desarrolló en notebooks de Jupyter ejecutados en Google Colab, siguiendo el flujo de la figura. Cada notebook combina explicación conceptual, código y salidas (tablas y gráficas), de modo que el análisis es reproducible.

![Figura 1](../figuras/00_flujo.png)

*Figura 1. Flujo de trabajo de la unidad (diagrama elaborado para este informe).*

Herramientas principales: `tensorflow`, `keras`, `scikit-learn`, `numpy`, `pandas`, `matplotlib`, `jinja2`.

## 4. Desarrollo y resultados

### 4.1 Notebook del proyecto (metodología CRISP-DM)

**Tipo:** Proyecto · **Notebook:** [`proyecto_mnist_redes_neuronales.ipynb`](../notebooks/proyecto_mnist_redes_neuronales.ipynb)

Marco teórico (perceptrón, redes densas y convolucionales), entendimiento de MNIST, funciones propias de modelado y evaluación, preprocesamiento (aplanado y one-hot), barridos de arquitectura y evaluación.

**Resultados:**

- Profundidad con 32 neuronas y 5 épocas: 1 capa **0,891** → 2 capas 0,809 → 3 capas 0,489 → 4 capas **0,113** (el modelo deja de aprender).
- Más épocas recuperan las redes profundas: 2 capas × 32 con 20 épocas llegan a 0,904.
- Ancho con 1 capa: 32 → 0,886 · 64 → 0,906 · 128 → 0,916 · 256 → **0,923** (11 s).
- **Mejor modelo: 1 capa × 128 neuronas, 10 épocas → accuracy 0,932 en 13,7 s.** 2 y 3 capas de 128 no mejoran (0,930 y 0,920) y tardan 3–4 veces más.
- En 2023 la red convolucional quedó mal configurada (accuracy 0,096) y la celda de SVM no terminó; ambos puntos se resolvieron en la extensión 2026.

![Figura 2](../figuras/proyecto_mnist_redes_neuronales_fig00.png)

*Figura 2. Muestra aleatoria de dígitos de MNIST.*

![Figura 3](../figuras/proyecto_mnist_redes_neuronales_fig01.png)

*Figura 3. Curvas de entrenamiento/validación al aumentar el número de capas (1 a 4).*

![Figura 4](../figuras/proyecto_mnist_redes_neuronales_fig03.png)

*Figura 4. Curvas al variar el número de neuronas (32 a 256).*

![Figura 5](../figuras/proyecto_mnist_redes_neuronales_fig04.png)

*Figura 5. Curvas para 128 neuronas con 1, 2 y 3 capas.*

### 4.2 Comparación completa: KNN, SVM, MLP y CNN

**Tipo:** Extensión 2026 · **Notebook:** [`extension_2026_knn_svm_mlp_cnn.ipynb`](../notebooks/extension_2026_knn_svm_mlp_cnn.ipynb)

Completa los pendientes de 2023: KNN (k elegido por validación) y SVM con kernel RBF sobre 50 componentes principales, MLP con entradas normalizadas y la CNN original corregida (softmax, pérdida categórica, normalización). Incluye tabla comparativa, curvas de aprendizaje, matriz de confusión y ejemplos mal clasificados.

**Resultados:**

- **SVM RBF (PCA-50): 98,68 %** de accuracy (18 s de entrenamiento) · **CNN corregida: 98,67 %** (28 s; en 2023: 9,6 %).
- MLP 1×128 con entradas normalizadas: **97,78 %** (en 2023: 93,2 %) · MLP 4×32: 96,19 % (en 2023: 11,3 %).
- KNN con k = 5 sobre PCA-50: **97,48 %**.
- La CNN se equivoca en 133 de 10.000 imágenes; la confusión más frecuente es el 5 leído como 3.

![Figura 6](../figuras/extension_2026_knn_svm_mlp_cnn_fig00.png)

*Figura 6. Comparación de accuracy y tiempo de entrenamiento de los cinco modelos (2026).*

![Figura 7](../figuras/extension_2026_knn_svm_mlp_cnn_fig01.png)

*Figura 7. Curvas de aprendizaje de los MLP y de la CNN corregida.*

![Figura 8](../figuras/extension_2026_knn_svm_mlp_cnn_fig02.png)

*Figura 8. Matriz de confusión de la CNN sobre las 10.000 imágenes de prueba.*

![Figura 9](../figuras/extension_2026_knn_svm_mlp_cnn_fig03.png)

*Figura 9. Ejemplos de dígitos mal clasificados por la CNN.*

## 5. Síntesis cuantitativa

![Figura 10](../figuras/00_resultados.png)

*Figura 10. Accuracy en prueba: 2023 vs proyecto completado 2026 (valores tomados de las salidas de los notebooks).*

## 6. Conclusiones

1. **Proyecto completado (2026):** KNN, SVM, MLP y CNN quedaron implementados y evaluados sobre el mismo conjunto de prueba.
2. SVM con kernel RBF sobre 50 componentes principales (98,68 %) y la CNN corregida (98,67 %) son los mejores modelos; la CNN tiene más margen de mejora con más épocas y aumento de datos.
3. Los problemas de 2023 eran de configuración, no de los algoritmos: normalizar los píxeles, usar softmax con una pérdida categórica y el optimizador Adam llevó la CNN de 9,6 % a 98,7 % y el MLP profundo de 11,3 % a 96,2 %.
4. En 2023, una red densa de una capa con 128 neuronas fue el mejor modelo (93,2 %); con entradas normalizadas alcanza 97,8 %.
5. KNN (97,5 %) no requiere entrenamiento, pero su costo de predicción y memoria crece con el tamaño del conjunto de datos.

## 7. Datos

| Conjunto | Fuente |
|---|---|
| MNIST | `keras.datasets.mnist` y `fetch_openml('mnist_784')` (descarga automática). |

## 8. Créditos

- **Autor:** Luis Alberto Castillo Sanabria ([@LCastillo9806](https://github.com/LCastillo9806)).
- **Coautores del proyecto:** Oscar Alberto Barbosa Bohórquez, Arnoldo Rincón.
- **Programa:** Diplomado en Machine Learning y Data Science (MLDS) — Universidad Nacional de Colombia, cohorte 2023.
- **Extensión 2026** (`extension_2026_knn_svm_mlp_cnn.ipynb`): desarrollada por Luis Alberto Castillo Sanabria para completar el proyecto, a partir del trabajo original del equipo.
- Los enunciados, plantillas y textos guía de los talleres son material del equipo docente del diplomado; los créditos originales se conservan al final de cada notebook. Las soluciones, análisis y conclusiones son del autor.
