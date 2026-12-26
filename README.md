# Pokedex: clasificador de Pokémon

Proyecto de Rafael Iván Sosa Arellano y Rubén Retortillo Candeleda.

Clasificación de imágenes de 150 Pokémon con redes neuronales en TensorFlow/Keras. Se comparan varios modelos, desde un baseline sin capas ocultas hasta MobileNetV2 con fine-tuning.

## Dataset

[Pokedex (v14)](https://universe.roboflow.com/robert-demo-qvail/pokedex/dataset/14), de Lance Zhang, vía Roboflow Universe.

- 6991 imágenes de 150 clases.
- Se unen las particiones originales y se vuelve a dividir por clase: 70 % train (4824), 15 % validación (1045) y 15 % test (1122).

## Técnicas utilizadas

- **Preprocesamiento:** redimensionado a 128x128 y normalización (CNN y MobileNetV2).
- **Escala de grises:** comparación entre color y blanco y negro.
- **Data augmentation:** volteo horizontal, zoom, traslación y rotación (esta solo en color).
- **Redes convolucionales (CNN):** arquitecturas propias.
- **Regularización:** Dropout y Early Stopping.
- **Transfer learning:** MobileNetV2 preentrenada con ImageNet.
- **Fine-tuning:** descongelado de MobileNetV2 a partir de la capa 100.
- **Seguimiento:** TensorBoard.

## Modelos

| Modelo | Entrada | Data augmentation | Dropout y Early Stopping |
|---|---|---|---|
| Baseline (una capa densa) | Color, 224x224 | No | No |
| CNN BN DA | Grises, 128x128 | Sí | No |
| CNN RGB DA | Color, 128x128 | Sí | No |
| CNN BN DA ES DO | Grises, 128x128 | Sí | Sí |
| CNN RGB DA ES DO | Color, 128x128 | Sí | Sí |
| MobileNetV2 Fine Tuning | Color, 128x128 | Sí | Sí |

## Resultados

Métricas finales sobre el conjunto de entrenamiento.

| Modelo | Loss | Accuracy |
|---|---|---|
| Baseline | 4142,83 | 0,885 |
| CNN BN DA | 1,493 | 0,610 |
| CNN RGB DA | 1,357 | 0,608 |
| CNN BN DA ES DO | 0,457 | 0,909 |
| CNN RGB DA ES DO | 0,194 | 0,952 |
| MobileNetV2 (Transfer) | 0,015 | 0,996 |
| MobileNetV2 (Fine-Tuning) | 0,021 | 0,993 |

## Conclusión

Consideramos que el mejor modelo es CNN RGB DA ES DO, por su buen desempeño en los gráficos. Descartamos los dos modelos de MobileNetV2 (Transfer y Fine-Tuning) por su overfitting, con una accuracy de 0,99 en entrenamiento.

## Configuración

Necesitas una clave de API de Roboflow. El notebook la pide al descargar los datos (no se muestra en pantalla). También puedes definirla antes en la variable de entorno `ROBOFLOW_API_KEY`.

## Uso

1. Abre `Pokedex.ipynb` en Google Colab (se recomienda GPU).
2. Ejecuta las celdas en orden.
3. Introduce tu clave de API cuando se te pida.

Los modelos entrenados se guardan en formato `.keras`.
