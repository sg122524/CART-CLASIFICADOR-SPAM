# Clasificación SPAM/HAM con CART

## Descripción
Este proyecto implementa un clasificador basado en árboles de decisión (CART) para diferenciar correos electrónicos entre **SPAM** y **HAM**.  
Se evaluó el desempeño del modelo utilizando las métricas **Accuracy**, **F1-score** y **Z-score Accuracy**.

## Procedimiento
1. Preparación de datos con variables representativas de los correos.
2. Creación y entrenamiento de un modelo CART con diferentes configuraciones.
3. Predicción sobre el conjunto de prueba.
4. Medición de las métricas: Accuracy, F1-score y Z-score.
5. Repetición del proceso 50 veces con distintas configuraciones de `train_size` y `max_depth`.
6. Gráfica de los resultados.

## Resultados
- **Accuracy y F1-score = 1.0** en todas las ejecuciones.  
- **Z-score = 0** en todas las ejecuciones.  
- El modelo logró un rendimiento perfecto debido a la simplicidad del dataset.  

## Conclusiones
- El modelo CART clasifica sin errores el dataset de SPAM/HAM utilizado.  
- No se observaron variaciones entre ejecuciones.  
- Los resultados sugieren que el dataset es altamente separable por reglas simples.  

## Integrantes
- SARA SOFIA MARIN CASTRO  
- GEORGE STEVEN RUBIO GAITAN

---
