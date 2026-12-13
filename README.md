# Estimación de grados Brix con aprendizaje automático

Proyecto de la Maestría en Ciencias e Ingeniería de Datos de la Universidad Autónoma de Tamaulipas, 2026. Estima los grados Brix de soluciones acuosas de sacarosa a partir de seis canales de un sensor multiespectral AS7262 acoplado a una fibra óptica plástica en U.

El prototipo registra lecturas con un ESP32 y una aplicación de escritorio. El refractómetro digital aporta el valor de referencia. El flujo de modelado estandariza las entradas con el conjunto de entrenamiento, compara diez arquitecturas MLP y exporta el modelo seleccionado a TensorFlow Lite.

## Resultados del experimento original

La campaña experimental reunió **229 muestras y 7 099 lecturas**. Las métricas siguientes corresponden a **23 muestras reservadas de la misma campaña**.

| Modelo | RMSE de prueba |
| --- | ---: |
| Regresión lineal múltiple | 0,2454 °Bx |
| MLP de 65 parámetros | 0,2629 °Bx |

El archivo TensorFlow Lite de la MLP ocupó **1 764 bytes**. La equivalencia con Keras se comprobó en el entorno de cómputo. La validación en nuevas preparaciones y la ejecución de este artefacto en el ESP32 quedan pendientes.

## Notebook

| Archivo | Contenido |
| --- | --- |
| [regresion_brix.ipynb](regresion_brix.ipynb) | Exploración, partición por registro, entrenamiento y exportación de las redes MLP |

Para probar el flujo, abre el notebook desde la raíz del repositorio y ejecuta sus celdas en orden. La primera celda genera señales sintéticas cuando se usa la configuración de demostración. Los errores calculados con esa entrada ilustran el flujo y son independientes de las métricas de la campaña.

```bash
python -m pip install notebook tensorflow numpy pandas scikit-learn matplotlib
python -m notebook
```

Para usar mediciones propias en formato CSV, configura `BRIX_DATASET` con la ruta del archivo antes de iniciar Jupyter. Columnas requeridas: `V`, `B`, `G`, `Y`, `O`, `R` y `brix_refractometro`. La base experimental y el manuscrito se conservan como materiales de la investigación.
