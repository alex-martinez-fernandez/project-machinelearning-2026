# Registro de trabajo – Preparación de datos en Altair AI Studio
Proyecto final Machine Learning in Biomedicine – Alex Martínez
Fecha: 24/12/2026 · Dataset: Cirrhosis Patient Survival Prediction (UCI id 878, `cirrhosis.csv`, 418 pacientes)

Todo se hizo en Altair AI Studio 2026.1.1 siguiendo los pasos de las prácticas (documento PracticeAISTUDIO).
Repositorio usado: `AlexMLRepository` (carpeta `A.AUTOMATICO/AIStudio` en disco).
Las capturas están en `Proyecto/AIStudio/figuras` (ver `indice_figuras.txt`) y los procesos en `Proyecto/AIStudio/procesos`.

## Paso 1 – Importación (Import Data) → `cirrhosis_raw`
- Separador coma, fila de cabecera. Se marcó **Replace errors with missing values** (los "NA" de columnas numéricas pasan a missing).
- Cholesterol, Tryglicerides y Platelets se detectaban como polynominal por los "NA" → cambiados a **integer**.
- Resultado: 418 ejemplos, 20 atributos (figs. 01–05).
- Valores perdidos detectados: Drug, Ascites, Hepatomegaly, Spiders: 106 (aparecían como categoría "NA"); Cholesterol 134; Copper 108; Alk_Phos 106; SGOT 106; Tryglicerides 136; Platelets 11; Prothrombin 2; Stage 6.

## Paso 2 – Proceso `01_preparacion` → `cirrhosis_roles`
Retrieve → **Declare Missing Value** (modo nominal, valor `NA`) → **Generate Attributes** (`Age_years = Age/365.25`, `Dead = if(Status=="D","dead","alive")`) → **Select Attributes** (excluir `Age`) → **Set Role** → **Store**.
- Roles: `Dead` = label, `ID` = id, `Status` = metadata, `N_Days` = interpretation (roles no regulares → los modelos los ignoran; N_Days es información del futuro).
- Clase: 161 dead / 257 alive (≈39 % fallecidos) (figs. 06–10).

## Paso 3 – Exploración (Visualizations + proceso `02_exploracion`)
- Scatter Bilirubin vs Albumin/Edad/N_Days coloreados por Dead (figs. 11–13): los fallecidos tienen bilirrubina alta y albúmina baja.
- Histogramas (figs. 14–19): Albumin y Age_years ≈ normales; Bilirubin, Copper, Alk_Phos muy asimétricas (cola a la derecha).
- Boxplots por clase (figs. 20–24): mediana de Bilirubin, Copper y Prothrombin mayor en fallecidos; Albumin menor.
- Scatter matrix y coordenadas paralelas (figs. 25–26): sin normalizar, Copper domina la escala.
- Correlation Matrix (figs. 27–28): Bilirubin correlaciona ≈0.4 con Copper, SGOT, Tryglicerides y Cholesterol; Albumin negativa con Bilirubin y Stage.
- Outliers: muchos valores extremos en Bilirubin, Copper, Alk_Phos y SGOT; son pacientes graves (no errores) → **no se eliminan**, se usa logaritmo.

## Paso 4 – Proceso `03_transformacion` → `cirrhosis_log`, `cirrhosis_log_norm`
Retrieve `cirrhosis_roles` → **Replace Missing Values** (Drug → valor `NoTrial`) → **Replace Missing Values** (resto: media; moda en nominales) → **Generate Attributes** (`ln()` de Bilirubin, Copper, Alk_Phos, SGOT, Cholesterol, Tryglicerides) → **Select Attributes** (excluir las 6 originales, regex) → **Store** `cirrhosis_log` → **Normalize** (Z-transformation) → **Store** `cirrhosis_log_norm` → **Write CSV** (`Proyecto/data/cirrhosis_log_norm_aistudio.csv`).
- Resultado: 0 valores perdidos, variables log mucho más simétricas, todas en la misma escala (figs. 29–35).
- Ojo para el informe: imputar con la moda los 106 pacientes sin datos de Ascites/Hepatomegaly/Spiders aumenta artificialmente la categoría más frecuente (p. ej. Hepatomegaly Y pasa de 160 a 266).

## Paso 5 – Proceso `04_pesos_atributos` (sobre `cirrhosis_log_norm`)
Multiply → Weight by Information Gain, Gain Ratio, Chi Squared, Correlation y Relief (figs. 36–41).
| Método | Variables más informativas |
|---|---|
| Information Gain | log_Bilirubin, Prothrombin, log_Copper, Edema, Ascites |
| Gain Ratio | Ascites, log_Bilirubin, Prothrombin, log_Alk_Phos, Albumin |
| Chi Squared | log_Bilirubin, Prothrombin, log_Copper, Albumin, Stage |
| Correlation | log_Bilirubin, Prothrombin, log_Copper, Stage, Ascites |
| Relief | Hepatomegaly, log_Bilirubin, Sex, Drug, Stage (discrepa) |
Conclusión: 4 de 5 métodos coinciden en **log_Bilirubin, Prothrombin, log_Copper, Albumin, Stage, Ascites/Edema**. Drug y Sex son las menos útiles. Relief discrepa, probablemente por la imputación con la moda (como en el proyecto de ejemplo, son reglas prácticas y hay que compararlas).

## Paso 6 – Proceso `05_forward_selection`
Forward Selection → Cross Validation (10 folds) → Decision Tree / Apply Model / Performance (Classification) (figs. 42–45).
- Selecciona solo **Prothrombin y Spiders**; accuracy 75.61 % ± 5.56 % (sensibilidad clase dead 55.9 %).
- La búsqueda voraz con árbol se para pronto ("without increase"); por eso el conjunto reducido final se define con los rankings del paso 5.

## Pendiente (siguiente parte)
- Opcional en AI Studio: Backward Elimination y PCA para comparar.
- Modelos en Python partiendo de `cirrhosis.csv` (imputación y escalado dentro del Pipeline para evitar fuga de información).
