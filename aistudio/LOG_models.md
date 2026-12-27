# Registro – Modelos en Altair AI Studio (procesos 06 y 07)

Fecha: 27/12/2026 · AI Studio 2026.1.1 · Repositorio `AlexMLRepository`

## 1. Qué se ha hecho

- **Datos:** `cirrhosis_log_norm` (418 pacientes; 161 dead / 257 alive). Es el resultado del proceso 03, con imputación, logaritmo y Z-transformation.
- **Proceso 06_modelos_completo.rmp:** los 17 atributos predictivos.
- **Proceso 07_modelos_reducido.rmp:** Select Attributes (include, regular expression) con `log_Bilirubin|Prothrombin|log_Copper|Albumin|Stage|Ascites`, que es el conjunto reducido de la selección de atributos.
- **Estructura de los dos procesos:**
  1. Retrieve.
  2. (Select Attributes, solo en el 07.)
  3. Nominal to Binominal sobre la etiqueta Dead, porque la SVM necesita una etiqueta binominal.
  4. Multiply.
  5. Una Cross Validation de **10 folds** por modelo, con el modelo dentro (training) y Apply Model + Performance (Classification) con accuracy y kappa (testing).
- **Neural Net y SVM:** solo aceptan atributos numéricos. Antes pasan por **Nominal to Numerical** (dummy coding) y un segundo Multiply.
- **Semilla:** todas las Cross Validation usan la misma semilla local (1992), así que **todos los modelos se evalúan con los mismos 10 folds**. Hace la comparación más justa y los resultados no cambian si se mueven los operadores.
- **T-Test:** al final, con alpha = 0.05, recibe los 9 vectores de rendimiento y los compara de dos en dos (accuracy).
- **Modelo de árbol:** la salida *mod* de la CV del árbol (modelo entrenado con todos los datos) va a resultados para ver el árbol y valorar su interpretabilidad.

**Modelos (todos vistos en la práctica):**
- Decision Tree (gain ratio, profundidad máx. 10, poda)
- Naive Bayes (con corrección de Laplace)
- Naive Bayes Kernel
- k-NN (k = 5)
- Bagging (10 árboles)
- AdaBoost (10 iteraciones con árbol)
- Vote (árbol + Naive Bayes + k-NN)
- Neural Net (200 ciclos)
- SVM (kernel lineal por defecto)

La sensibilidad de "dead" es el *class recall* de la clase dead en la matriz de confusión de AI Studio. La especificidad es el *class recall* de alive.

## 2. Resultados (10-fold cross-validation)

### Proceso 06 (17 atributos)

| Modelo | Accuracy (media ± sd, 10 folds) | Kappa | Sensitivity "dead" | Specificity | Matriz (pred.dead: TD/TA · pred.alive: TD/TA) |
|---|---|---|---|---|---|
| Vote | 78.25 % ± 5.00 | 0.525 ± 0.111 | 63.35 % | 87.55 % | 102/32 · 59/225 |
| SVM | 77.75 % ± 3.76 | 0.506 ± 0.090 | 59.01 % | 89.49 % | 95/27 · 66/230 |
| Naive Bayes | 77.51 % ± 2.99 | 0.517 ± 0.068 | 67.08 % | 84.05 % | 108/41 · 53/216 |
| k-NN | 75.61 % ± 5.65 | 0.461 ± 0.126 | 57.14 % | 87.16 % | 92/33 · 69/224 |
| Neural Net | 75.15 % ± 4.40 | 0.472 ± 0.093 | 65.84 % | 80.93 % | 106/49 · 55/208 |
| AdaBoost | 72.53 % ± 7.44 | 0.406 ± 0.143 | 57.76 % | 81.71 % | 93/47 · 68/210 |
| Bagging | 71.53 % ± 3.23 | 0.340 ± 0.075 | 39.13 % | 91.83 % | 63/21 · 98/236 |
| Naive Bayes Kernel | 71.05 % ± 4.86 | 0.384 ± 0.093 | 60.25 % | 77.82 % | 97/57 · 64/200 |
| Decision Tree | 70.12 % ± 7.09 | 0.337 ± 0.148 | 48.45 % | 83.66 % | 78/42 · 83/215 |

### Proceso 07 (6 atributos)

| Modelo | Accuracy (media ± sd, 10 folds) | Kappa | Sensitivity "dead" | Specificity | Matriz (pred.dead: TD/TA · pred.alive: TD/TA) |
|---|---|---|---|---|---|
| SVM | 77.03 % ± 3.76 | 0.488 ± 0.084 | 56.52 % | 89.88 % | 91/26 · 70/231 |
| k-NN | 76.57 % ± 6.84 | 0.480 ± 0.156 | 57.14 % | 88.72 % | 92/29 · 69/228 |
| Neural Net | 76.55 % ± 4.35 | 0.482 ± 0.095 | 58.39 % | 87.94 % | 94/31 · 67/226 |
| Naive Bayes Kernel | 76.31 % ± 6.53 | 0.489 ± 0.137 | 63.35 % | 84.44 % | 102/40 · 59/217 |
| Vote | 76.08 % ± 5.70 | 0.480 ± 0.123 | 61.49 % | 85.21 % | 99/38 · 62/219 |
| Naive Bayes | 76.06 % ± 5.34 | 0.480 ± 0.117 | 62.11 % | 84.82 % | 100/39 · 61/218 |
| Bagging | 72.96 % ± 2.39 | 0.404 ± 0.066 | 55.28 % | 84.05 % | 89/41 · 72/216 |
| Decision Tree | 71.77 % ± 4.87 | 0.397 ± 0.083 | 60.25 % | 78.99 % | 97/54 · 64/203 |
| AdaBoost | 71.77 % ± 4.87 | 0.387 ± 0.085 | 56.52 % | 81.32 % | 91/48 · 70/209 |

### T-Test (p-valores de las comparaciones relevantes)

**Proceso 06** (figura 56). Orden de las filas en AI Studio: DT, NB, NBK, kNN, Bagging, AdaBoost, Vote, NN, SVM.
- Naive Bayes vs Vote: p = 0.694. NB vs SVM: p = 0.880. Vote vs SVM: p = 0.801. **No hay diferencia significativa entre los tres mejores.**
- NB, Vote y SVM son significativamente mejores que el árbol de decisión (p = 0.007 / 0.008 / 0.008), que Naive Bayes Kernel (p = 0.002 / 0.004 / 0.003) y que Bagging (p = 0.000 / 0.002 / 0.001).
- Neural Net y k-NN no se diferencian significativamente de los tres mejores (p > 0.15).

**Proceso 07** (figura 68). Mismo orden de filas.
- No hay diferencia significativa entre NB, NBK, k-NN, Vote, NN y SVM (todos los p > 0.6).
- Solo NN y SVM son significativamente mejores que el árbol, Bagging y AdaBoost (p entre 0.010 y 0.034).

### Árboles de decisión (figuras 57 y 69)

- **17 atributos:** 10 hojas. Primera división: **Ascites = Y → dead** (23 de 24 pacientes). Después usa log_Bilirubin, log_Alk_Phos, Albumin, Platelets, log_Copper y Prothrombin. Varias hojas tienen solo 2–4 pacientes, lo que apunta a sobreajuste.
- **6 atributos:** 14 hojas, más profundo. Empieza igual (Ascites, log_Bilirubin, Albumin) y usa varias veces log_Bilirubin y log_Copper.

## 3. Evaluación con los 5 criterios del enunciado

| Modelo | Interpretabilidad | Interés | Novedad | Precisión | Coste de aplicarlo |
|---|---|---|---|---|---|
| **Naive Bayes (17 atr.)** | Media-alta: se puede ver la distribución de cada atributo por clase | Alto: la mejor sensibilidad (67 %) y la menor variabilidad (sd 3 %) | Baja: confirma las variables conocidas | 77.5 %, kappa 0.52 | Alto: 17 atributos, incluida la biopsia (Stage) y el cobre en orina |
| **Vote (17 atr.)** | Baja: combina tres modelos | Medio: la mejor accuracy, pero no significativamente mejor que NB | Baja | 78.3 %, kappa 0.53, sens. 63 % | Alto (17 atributos) y tres modelos que mantener |
| **SVM (17 atr.)** | Baja: hiperplano sobre variables dummy | Medio: muy buena especificidad (89 %) pero sensibilidad 59 % | Baja | 77.8 %, kappa 0.51 | Alto (17 atributos) |
| **Naive Bayes (6 atr.)** | Media-alta, y con solo 6 atributos | Alto: casi la misma precisión con un tercio de las pruebas | Media: con 6 atributos casi no se pierde rendimiento | 76.1 %, kappa 0.48, sens. 62 % | Medio: análisis de sangre y orina, exploración (ascitis) y biopsia (Stage) |
| **SVM (6 atr.)** | Baja | Medio | Media | 77.0 %, kappa 0.49, sens. 57 % | Medio |
| **Árbol de decisión (17 atr.)** | La más alta: reglas legibles; Ascites = Y es casi siempre dead | Medio: útil para explicar, pero falla la mitad de las muertes (sens. 48 %) | Baja: la ascitis es un signo clínico conocido de mal pronóstico | 70.1 %, kappa 0.34, significativamente peor | Variable: cada paciente solo necesita los atributos de su rama |

**Comparación 17 vs 6 atributos:**
- Quitar 11 atributos baja entre 0.7 y 2.2 puntos la accuracy de los mejores modelos: NB 77.5 → 76.1, Vote 78.3 → 76.1, SVM 77.8 → 77.0.
- Otros modelos mejoran: NBK +5.3, DT +1.7, NN +1.4, Bagging +1.4, k-NN +1.0.
- Ojo: estas diferencias no se han comprobado con un T-Test entre procesos.

**Conclusiones para el informe:**
1. Ningún modelo destaca de forma significativa sobre el resto de los buenos (NB, Vote, SVM, NN, k-NN). Sí son significativamente mejores que el árbol, Bagging y Naive Bayes Kernel con 17 atributos.
2. En este problema el error más caro es el falso negativo. Por eso el mejor equilibrio lo da **Naive Bayes**: la sensibilidad más alta (67 %), la variabilidad más baja entre folds y un modelo más interpretable que SVM o Vote.
3. Si se quiere un modelo más barato, **Naive Bayes con el conjunto reducido** mantiene un 76 % de accuracy y un 62 % de sensibilidad con solo 6 atributos. El conjunto reducido sigue necesitando Stage, que viene de una biopsia.
4. Todos los modelos dejan escapar entre un tercio y la mitad de los pacientes que mueren (sensibilidad 39–67 %). Es lo primero que conviene intentar mejorar en Python, por ejemplo con pesos de clase o cambiando el umbral de decisión.

## 4. Archivos

- **Procesos:** `AIStudio/06_modelos_completo.rmp` y `AIStudio/07_modelos_reducido.rmp`, con copia en `Proyecto/AIStudio/procesos/`.
- **Figuras 46–69:** en `Proyecto/AIStudio/figuras/`. Son el diseño de cada proceso, el rendimiento de cada modelo, los T-Test y los árboles.
- **Kappa:** las capturas de kappa de cada modelo están en `figuras/kappa/`.
