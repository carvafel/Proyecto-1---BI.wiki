# Proyecto 1: Analítica de Textos 

## 1) Introducción al problema

En procesos de planeación participativa se generan miles de opiniones en texto libre. Analizarlas manualmente es costoso y lento; además requiere expertos que puedan vincular cada opinión con los ODS. El objetivo de este proyecto es automatizar esa vinculación para los ODS 1 (pobreza), 3 (salud) y 4 (educación), de modo que organizaciones como UNFPA puedan tomar decisiones mejor informadas y priorizar acciones donde el impacto sea mayor. Esta necesidad y alcance están descritos en el documento de contexto del reto del curso.

## 2) Objetivo y alcance (Etapa 1)

**Objetivo:** construir y evaluar un modelo de clasificación supervisada que asigne cada opinión a ODS 1, 3 o 4 y explique qué palabras influyen en la decisión del modelo.
**Alcance:** entendimiento y preparación de datos, construcción de modelos y evaluación de resultados.


## 3) Datos disponibles 

Partimos de 2.424 opiniones en español, con dos columnas (textos, labels). El conjunto está completo y consistente: no hay valores nulos ni filas duplicadas, y las etiquetas contienen únicamente los ODS esperados (1, 3, 4). Esto nos da una base confiable para modelar sin tener que “arreglar” datos antes de tiempo. 

vertopal.com_analisis

 

vertopal.com_analisis

 

vertopal.com_analisis

 

vertopal.com_analisis

La distribución por clase muestra un desbalance moderado (ODS1=505, ODS3=894, ODS4=1025). Esto es relevante porque, si solo miráramos el porcentaje global de aciertos, podríamos sobreestimar el rendimiento en las clases grandes e ignorar errores en la clase menor. Por eso, desde ya decidimos usar métricas equilibradas (como F1-macro) y mantener la estratificación en la partición de entrenamiento/prueba. 

vertopal.com_analisis

 

vertopal.com_analisis

En longitud y variabilidad, las opiniones tienen en promedio ~108 palabras y ~683 caracteres (mín. 41 / 303; máx. 260 / 1492). Esta diversidad es buena noticia: hay textos lo bastante cortos como para ir al punto y otros con suficiente contexto; en conjunto, el corpus trae señal suficiente para que un algoritmo aprenda patrones distintos entre pobreza, salud y educación. 

vertopal.com_analisis

Para que el modelo se concentre en lo que sí diferencia a cada ODS, aplicamos un proceso de limpieza y normalización: pasamos todo a minúsculas, quitamos tildes, URLs, correos, menciones, números y signos, y unificamos espacios. Luego eliminamos stopwords en español (palabras muy frecuentes que no ayudan a distinguir clases, como “que”, “de”, “pero”). Finalmente, lematizamos/stemmeamos para consolidar formas de las palabras. Este pipeline reduce el “ruido” y hace los textos comparables entre sí. 

vertopal.com_analisis

 

vertopal.com_analisis
Partimos de 2.424 opiniones en español, con dos columnas (textos, labels). El conjunto está completo y consistente: no hay valores nulos ni filas duplicadas, y las etiquetas contienen únicamente los ODS esperados (1, 3, 4). Esto nos da una base confiable para modelar sin tener que “arreglar” datos antes de tiempo. 

vertopal.com_analisis

 

vertopal.com_analisis

 

vertopal.com_analisis

 

vertopal.com_analisis

La distribución por clase muestra un desbalance moderado (ODS1=505, ODS3=894, ODS4=1025). Esto es relevante porque, si solo miráramos el porcentaje global de aciertos, podríamos sobreestimar el rendimiento en las clases grandes e ignorar errores en la clase menor. Por eso, desde ya decidimos usar métricas equilibradas (como F1-macro) y mantener la estratificación en la partición de entrenamiento/prueba. 

vertopal.com_analisis

 

vertopal.com_analisis

En longitud y variabilidad, las opiniones tienen en promedio ~108 palabras y ~683 caracteres (mín. 41 / 303; máx. 260 / 1492). Esta diversidad es buena noticia: hay textos lo bastante cortos como para ir al punto y otros con suficiente contexto; en conjunto, el corpus trae señal suficiente para que un algoritmo aprenda patrones distintos entre pobreza, salud y educación. 

vertopal.com_analisis

Para que el modelo se concentre en lo que sí diferencia a cada ODS, aplicamos un proceso de limpieza y normalización: pasamos todo a minúsculas, quitamos tildes, URLs, correos, menciones, números y signos, y unificamos espacios. Luego eliminamos stopwords en español (palabras muy frecuentes que no ayudan a distinguir clases, como “que”, “de”, “pero”). Finalmente, lematizamos/stemmeamos para consolidar formas de las palabras. Este pipeline reduce el “ruido” y hace los textos comparables entre sí. 

vertopal.com_analisis

 

vertopal.com_analisis

Partimos de 2.424 opiniones en español, con dos columnas (textos, labels). El conjunto está completo y consistente: no hay valores nulos ni filas duplicadas, y las etiquetas contienen únicamente los ODS esperados (1, 3, 4). Esto nos da una base confiable para modelar sin tener que “arreglar” datos antes de tiempo.

La distribución por clase muestra un desbalance moderado (ODS1=505, ODS3=894, ODS4=1025). Esto es relevante porque, si solo miráramos el porcentaje global de aciertos, podríamos sobreestimar el rendimiento en las clases grandes e ignorar errores en la clase menor. Por eso, desde ya decidimos usar métricas equilibradas y mantener la estratificación en la partición de entrenamiento/prueba.

En longitud y variabilidad, las opiniones tienen en promedio 108 palabras y 683 caracteres (mín. 41 / 303; máx. 260 / 1492). Esta diversidad es buena noticia dado que hay textos lo bastante cortos como para ir al punto y otros con suficiente contexto. Por lo tanto, el corpus trae señal suficiente para que un algoritmo aprenda patrones distintos entre pobreza, salud y educación. 

*- Limpieza*

Para que el modelo se concentre en lo que sí diferencia a cada ODS, aplicamos un proceso de limpieza y normalización: pasamos todo a minúsculas, quitamos tildes, URLs, correos, menciones, números y signos, y unificamos espacios. Luego eliminamos stopwords en español (palabras muy frecuentes que no ayudan a distinguir clases, como “que”, “de”, “pero”). Finalmente, lematizamos/stemmeamos para consolidar formas de las palabras. Este pipeline reduce el “ruido” y hace los textos comparables entre sí.

Cuantificamos el impacto de estas transformaciones, resultó en la reducción del tamaño del vocabulario que va de 14.061 (texto normalizado) a 10.785 (tras stopwords + lemas), y la longitud media desciende de 107.92 a 56.34 palabras. En otras palabras, filtramos términos poco informativos y nos quedamos con el corazón semántico que mejor separa ODS 1/3/4, sin perder significado. Además, consolidamos un dataset preparado y lo guardamos para la siguiente fase de vectorización y modelado.