# TP1 - Aprendizaje Automático

TP de la materia Aprendizaje Automático. Entrenamiento y evaluación de modelos de clasificación sobre un dataset de solicitudes de préstamo (otorgado / rechazado).

## Contenido

- `TP1_A_A.ipynb`: notebook con el entrenamiento del modelo y la resolución de los ejercicios.
- `Préstamo.csv`: dataset con las solicitudes de préstamo (45000 registros) usado para entrenar y evaluar los modelos.
- `TP1.pdf` / `TP1 A_A.pdf`: consigna e informe del trabajo práctico.

## Resultado

El clasificador Naive Bayes (implementado desde cero) obtuvo **77.5% de accuracy** y **F1-score de 0.40** sobre el conjunto de prueba. El F1 bajo frente al accuracy refleja el desbalance de clases del dataset (bastantes más solicitudes rechazadas que otorgadas).

## Cómo correrlo

```bash
pip install pandas numpy scikit-learn matplotlib
jupyter notebook TP1_A_A.ipynb
```
