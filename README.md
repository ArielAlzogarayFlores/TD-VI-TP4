# TD VI — Trabajo Práctico N°4

Este repositorio contiene todo el código fuente correspondiente al *Trabajo Práctico N°4* de la materia de *TD VI: Inteligencia Artificial*. El dataset usado es de elaboración propia: **TP4 Checkout Dataset**, con 131 imágenes y 14 clases de productos de supermercado, publicado en [Ultralytics Platform](https://platform.ultralytics.com/klaus-2/datasets/tp4-checkout-dataset).

El trabajo aborda el prototipo de una caja registradora automatizada mediante detección de objetos con **YOLO26n**. Se compara el modelo preentrenado en COCO (*zero-shot*) contra dos esquemas de *transfer learning*: *feature extraction* (con el *backbone* congelado) y *full fine-tuning*. El modelo final se evalúa con métricas espaciales (mAP50, mAP50-95) y de negocio (productos bien cobrados, tickets exactos), y se lo combina con los *trackers* BoT-SORT y ByteTrack para seguir productos en video.

## Estructura del repositorio

```text
.
├── datasets/
│   └── tp4-checkout-dataset-b42061d8/  # Copia del dataset en formato YOLO (train/val/test y data.yaml)
├── .gitignore
├── README.md
├── cinta.MP4                           # Video que simula la cinta transportadora (para tracking)
├── consigna.pdf
├── informe.pdf
├── desarrollo.ipynb                    # Jupyter Notebook (TP)
├── modelo_feature_extraction.pt        # Pesos de YOLO26n ajustado con el backbone congelado (modelo final)
├── modelo_full_finetuning.pt           # Pesos de YOLO26n ajustado con full fine-tuning
├── requirements.txt                    # Dependencias del proyecto
├── tracking_botsort_web.mp4            # Video anotado con BoT-SORT
└── tracking_bytetrack_web.mp4          # Video anotado con ByteTrack
```

## Replicabilidad del entorno

El proyecto utiliza **Python** y Jupyter Notebooks.

Para instalar las dependencias utilizando un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

El dataset está versionado en `datasets/`, por lo que no es necesario descargarlo por separado.

Para reproducir el entrenamiento se recomienda contar con GPU. Los pesos entrenados se incluyen en el repositorio (`modelo_feature_extraction.pt` y `modelo_full_finetuning.pt`), por lo que las secciones de evaluación y de tracking pueden ejecutarse sin reentrenar los modelos.

Las celdas que convierten los videos de tracking a H.264 para verlos dentro del notebook requieren tener instalado [`ffmpeg`](https://ffmpeg.org/). Los videos ya convertidos se incluyen en el repositorio (`tracking_botsort_web.mp4` y `tracking_bytetrack_web.mp4`).