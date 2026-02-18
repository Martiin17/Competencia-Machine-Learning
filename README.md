# Consgina

En el repositorio se encuentan varios modelos para una competencia de Kaggle (https://www.kaggle.com/c/nlp-getting-started) de machine learning.

El dataset consta de una serie de tweets, para los cuales se informa:

* id - identificador único para cada tweet

* text - el texto del tweet

* location - ubicación desde donde fue enviado (podría no estar)

* keyword - un keyword para el tweet (podría faltar)

* target - en train.csv, indica si se trata de un desastre real (1) o no (0)

Los submits con el resultado deben tener el formato:

* Id: Un id numérico para identificar el tweet
* target: 1 / 0 según se crea que el tweet se trata sobre un desastre real, o no.

## Parte I

Se realizaron visualizaciones interesantes que ayuden a explicar el target.

## Parte II

Se construyo un modelo sencillo (Machine Learning Baseline) para saber qué es lo peor que se puede hacer (archvio MLB)

## Parte III

Se aplican otros modelos: CatBoost, XGBoost y se entrenó una GRU.

Los modelos cumplen las siguientes condiciones:

* Deben utilizar F1 score como métrica de validación.
* Deben medirse solo en validación, no contra la competencia.
* Deben ser reproducibles (correr el notebook varias veces no afecta al resultado).
