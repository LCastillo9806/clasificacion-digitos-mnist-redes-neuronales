# Manual técnico — Clasificación de dígitos manuscritos (MNIST) con redes neuronales

Repositorio: https://github.com/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales · Módulo 2 · Introducción a Machine Learning con Python · Proyecto aplicado del Módulo 2

## 1. Propósito

Este manual explica cómo instalar el entorno, obtener los datos y ejecutar los notebooks del repositorio, y documenta su estructura técnica y los problemas conocidos.

## 2. Estructura del repositorio

```text
clasificacion-digitos-mnist-redes-neuronales/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── proyecto_mnist_redes_neuronales.ipynb
│   ├── extension_2026_knn_svm_mlp_cnn.ipynb
├── figuras/            # figuras extraídas de las salidas y diagramas
└── docs/
    ├── INFORME.md / INFORME.pdf
    └── MANUAL_TECNICO.md / MANUAL_TECNICO.pdf
```

## 3. Requisitos

- Python 3.10 o superior (los notebooks se ejecutaron originalmente en Google Colab con Python 3.10).
- Navegador web y cuenta de Google para ejecutar en Colab, o Jupyter Lab en local.

| Paquete | Uso |
|---|---|
| `tensorflow` | redes neuronales (backend de Keras) |
| `keras` | redes neuronales de alto nivel |
| `scikit-learn` | aprendizaje automático |
| `numpy` | cómputo numérico con arreglos |
| `pandas` | manipulación de datos tabulares |
| `matplotlib` | visualización 2D/3D |
| `jinja2` | formato de tablas de pandas |
| `jupyter` | entorno de notebooks |

## 4. Ejecución en Google Colab (recomendada)

1. Abre el notebook con el botón *Abrir en Colab* (tabla siguiente).
2. Ejecuta las celdas en orden (`Entorno de ejecución → Ejecutar todas`).
3. Si una celda instala paquetes con `!pip install`, reinicia el entorno cuando Colab lo solicite.
4. Las celdas de envío al calificador del curso (`session`, `rlxcrypt`, UNCode) solo funcionaban con credenciales del curso: puedes omitirlas.

| Notebook | Colab |
|---|---|
| proyecto_mnist_redes_neuronales.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales/blob/main/notebooks/proyecto_mnist_redes_neuronales.ipynb) |
| extension_2026_knn_svm_mlp_cnn.ipynb | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales/blob/main/notebooks/extension_2026_knn_svm_mlp_cnn.ipynb) |

## 5. Ejecución local

```bash
git clone https://github.com/LCastillo9806/clasificacion-digitos-mnist-redes-neuronales.git
cd clasificacion-digitos-mnist-redes-neuronales
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Las celdas propias de Colab (`google.colab.drive.mount`, `files.upload`) deben reemplazarse por rutas locales al ejecutar fuera de Colab.

## 6. Datos

| Conjunto | Fuente |
|---|---|
| MNIST | `keras.datasets.mnist` y `fetch_openml('mnist_784')` (descarga automática). |

Los datos no se versionan en el repositorio: se descargan desde las celdas de cada notebook o deben ubicarse junto a él.

## 7. Descripción técnica de los notebooks

### `proyecto_mnist_redes_neuronales.ipynb`

Notebook del proyecto (metodología CRISP-DM) — Marco teórico (perceptrón, redes densas y convolucionales), entendimiento de MNIST, funciones propias de modelado y evaluación, preprocesamiento (aplanado y one-hot), barridos de arquitectura y evaluación.

| Elemento | Valor |
|---|---|
| Celdas de código | 11 |
| Celdas de texto | 36 |
| Celdas ejecutadas | 0 |
| Figuras en las salidas | 7 |
| Librerías importadas | `keras`, `matplotlib`, `numpy`, `random`, `sklearn`, `tensorflow`, `time` |
| Funciones definidas | `secuencial`, `evaluate`, `convolucional`, `evaconv`, `preprocess`, `prinumbers`, `setsizes` |

### `extension_2026_knn_svm_mlp_cnn.ipynb`

Comparación completa: KNN, SVM, MLP y CNN — Completa los pendientes de 2023: KNN (k elegido por validación) y SVM con kernel RBF sobre 50 componentes principales, MLP con entradas normalizadas y la CNN original corregida (softmax, pérdida categórica, normalización). Incluye tabla comparativa, curvas de aprendizaje, matriz de confusión y ejemplos mal clasificados.

| Elemento | Valor |
|---|---|
| Celdas de código | 12 |
| Celdas de texto | 10 |
| Celdas ejecutadas | 12 |
| Figuras en las salidas | 4 |
| Librerías importadas | `matplotlib`, `numpy`, `os`, `sklearn`, `tensorflow` |
| Funciones definidas | `mlp` |

## 8. Problemas conocidos y solución

La ejecución guardada de los notebooks no contiene celdas con error.

- `ModuleNotFoundError`: instala el paquete indicado con `pip install <paquete>` o revisa `requirements.txt`.
- `FileNotFoundError`: ejecuta primero la celda de descarga de datos o ajusta la ruta del archivo.
- Versiones: los notebooks se escribieron en 2023; si una API cambió (p. ej. parámetros obsoletos de scikit-learn o pandas), consulta el aviso `FutureWarning` y ajusta el argumento.
