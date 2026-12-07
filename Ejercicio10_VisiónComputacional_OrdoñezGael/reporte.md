# Reporte: Comparación de detección de objetos con YOLOv8.

## 1. Clases detectadas en las imágenes originales vs. la imagen seleccionnada.

### Imágenes originales
* **`zidane.jpg` (3 cajas):** Detectó 2 personas (`person` con `0.84` y `0.82` de confianza) y 1 corbata (`tie` con `0.29`).
* **`bus.jpg` (5 cajas):** Detectó 1 autobús (`bus` con `0.80`) y 4 personas (`person` con confianzas de `0.84`, `0.79`, `0.76` y `0.27`).

### Imagen elegida.
Esta imagen representa una calle urbana con presencias de diferentes objetos cotidianos y perosnas.

* **Predicción por CLI (`yolov8n.pt` base — 11 cajas):** Detectó 7 personas (`person` con `0.90`, `0.86`, `0.66` y `0.52`, a su vez detecto otras 3 en las cuales la imagen no permite ver con exactitud la confianza de la detección), 3 automóviles (`car` con `0.91`, `0.71` y uno oculto detrás en el cual mismamente no se aprecia la detección) y 1 camión (`truck` con `0.43`).
* **Predicción en Python (`model(...)` tras 3 épocas — 14 cajas):** Detectó a las mismas personas y autos con ligera baja en confianza, añadió otra persona aparte de las que mismas detectadas por CLI (`person` `0.89`, `0.81`, `0.64`, `0.48`, otras 4 `person` en las cuales no se distingue la confianza; `car` `0.89`, `0.57` y el mismo caso oculto que CLI), dividió la detección del vehículo de carga en dos cajas de `truck` (`0.29` y `0.26`) y añadió una detección de bolso (`handbag` con `0.25`) sobre la bolsa plástica negra colgada a la izquierda.

## 2. Objetos visibles no etiquetados y causas

En la imagen elegida quedaron sin etiquetar elementos evidentes como la carreta manual, las cajas de cartón apiladas, la bolsa verde y la gorra del trabajador. Esto se da por 2 motivos principales:

* **Ausencia en el vocabulario de COCO:** El dataset COCO contiene 80 categorías predefinidas; clases específicas como carreta, caja de cartón, costal/bolsa de basura o gorra no existen en el modelo, debido a esto, YOLO asimila la carreta a la clase más cercana (`truck`) o confunde la bolsa negra con un `handbag` al rozar el umbral mínimo (`conf=0.25`).
* **Oclusión y escala:** Algunas personas al fondo y los detalles como los edificios son demasiado pequeños o se ven de forma parcial, quedando por debajo del umbral de confianza.

## 3. Comparación entre la celda CLI y `model(...)`

Las predicciones no son idénticas, aunque coinciden en los objetos principales. 
La celda CLI invoca directamente los pesos preentrenados originales de `yolov8n.pt`, logrando mayor precisión y cajas más limpias. 
En cambio, la llamada `model` en Python somete a un entrenamiento de 3 épocas sobre `coco128` utilizando al objeto seleccionado. 
Ese ajuste provocó una leve caída en los puntajes de confianza y generó dos falsos positivos adicionales (`truck 0.26` y `handbag 0.25`).
