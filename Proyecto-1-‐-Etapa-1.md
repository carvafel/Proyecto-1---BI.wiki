# Proyecto 1: Analítica de Textos 

## 1) Introducción al problema

En procesos de planeación participativa se generan miles de opiniones en texto libre. Analizarlas manualmente es costoso y lento; además requiere expertos que puedan vincular cada opinión con los ODS. El objetivo de este proyecto es automatizar esa vinculación para los ODS 1 (pobreza), 3 (salud) y 4 (educación), de modo que organizaciones como UNFPA puedan tomar decisiones mejor informadas y priorizar acciones donde el impacto sea mayor. Esta necesidad y alcance están descritos en el documento de contexto del reto del curso.

## 2) Objetivo y alcance (Etapa 1)

**Objetivo:** construir y evaluar un modelo de clasificación supervisada que asigne cada opinión a ODS 1, 3 o 4 y explique qué palabras influyen en la decisión del modelo.
**Alcance:** entendimiento y preparación de datos, construcción de modelos y evaluación de resultados.


## 3) Datos disponibles 

Partimos de 2.424 opiniones en español, con dos columnas (textos, labels). El conjunto está completo y consistente: no hay valores nulos ni filas duplicadas, y las etiquetas contienen únicamente los ODS esperados (1, 3, 4). Esto nos da una base confiable para modelar sin tener que “arreglar” datos antes de tiempo.

La distribución por clase muestra un desbalance moderado (ODS1=505, ODS3=894, ODS4=1025). Esto es relevante porque, si solo miráramos el porcentaje global de aciertos, podríamos sobreestimar el rendimiento en las clases grandes e ignorar errores en la clase menor. Por eso, desde ya decidimos usar métricas equilibradas y mantener la estratificación en la partición de entrenamiento/prueba.

En longitud y variabilidad, las opiniones tienen en promedio 108 palabras y 683 caracteres (mín. 41 / 303; máx. 260 / 1492). Esta diversidad es buena noticia dado que hay textos lo bastante cortos como para ir al punto y otros con suficiente contexto. Por lo tanto, el corpus trae señal suficiente para que un algoritmo aprenda patrones distintos entre pobreza, salud y educación. 

*- Limpieza*

Para que el modelo se concentre en lo que sí diferencia a cada ODS, aplicamos un proceso de limpieza y normalización: pasamos todo a minúsculas, quitamos tildes, URLs, correos, menciones, números y signos, y unificamos espacios. Luego eliminamos stopwords en español (palabras muy frecuentes que no ayudan a distinguir clases, como “que”, “de”, “pero”). Finalmente, lematizamos/stemmeamos para consolidar formas de las palabras. Este pipeline reduce el “ruido” y hace los textos comparables entre sí.

Cuantificamos el impacto de estas transformaciones, resultó en la reducción del tamaño del vocabulario que va de 14.061 (texto normalizado) a 10.785 (tras stopwords + lemas), y la longitud media desciende de 107.92 a 56.34 palabras. En otras palabras, filtramos términos poco informativos y nos quedamos con el corazón semántico que mejor separa ODS 1/3/4, sin perder significado. Además, consolidamos un dataset preparado y lo guardamos para la siguiente fase de vectorización y modelado.

## 4) ¿Cómo medimos el éxito?

- Dividimos el conjunto en 80% entrenamiento y 20% prueba manteniendo las proporciones por ODS (train=1939 / test=485). 
- Usamos F1-macro como métrica principal (da el mismo peso a cada ODS), para no favorecer a la clase más grande.

## 5) Modelos evaluados

Probamos tres enfoques clásicos de clasificación de texto:


### A) Regresión Logística (multiclase)

- Precisión global cercana al 97% en el conjunto de prueba (F1-macro ≈ 0.966). En términos simples: acierta ~97 de cada 100 opiniones. 

- En su matriz de confusión, por ejemplo, para ODS1 tuvo 97 aciertos y 4 errores; ODS3 172/7; ODS4 200/5. Esto muestra un rendimiento consistente en las tres etiquetas. 

Desempeño: este modelo tiene un gran desempeño y comportamiento uniforme por clase, es una alternativa sólida y fácil de interpretar (pesos por término). La usamos como respaldo, que rinde casi como el SVM y aporta trazabilidad cuando necesitemos justificar decisiones con lenguaje llano.

### B) Naïve Bayes Multinomial

- F1-macro ≈ 0.906; accuracy ≈ 0.922. Es rápido y sirve como línea base. 

- En ODS1 tuvo 74 aciertos y 27 errores (a veces confunde con pobreza vs. salud/educación), mientras que en ODS4 no falló en la muestra de prueba; ODS3 se comportó bien. 

Desempeño: aporta una línea base fuerte y muy veloz, sin embargo, suponer independencia entre palabras lo hace menos fino para distinguir matices de ODS 1 frente a 3/4. Es ideal para prototipar o cuando el tiempo de cómputo sea crítico, pero no es el mejor para el corte final.

### C) SVM lineal (entrenada con descenso estocástico)

- Mejor desempeño general: F1-macro ≈ 0.975; accuracy ≈ 0.977. Es decir, roza el 98% de acierto. 

- Este tipo de modelo brilla con texto porque maneja muy bien espacios con muchísimas palabras/expresiones y aprende fronteras claras entre categorías. 

Desempeño: es el mejor candidato porque combina alto acierto (98%) con buena generalización al maximizar el “margen” entre clases, tiende a cometer menos errores en textos nuevos. Además, los SVM lineales funcionan especialmente bien en texto, donde otras técnicas pueden sobreajustar; aquí se mantuvo estable en las tres etiquetas.

## 6) Canvas de aprendizaje automatico

### 6.1) Tarea de aprendizaje

- Tipo: Clasificación supervisada de texto (multiclase).

- Salida: etiqueta ODS 1/3/4 para cada opinión ciudadana.

- Resultado: etiqueta ODS por opinión, disponible tras procesar el texto.

### 6.2) Decisiones 

- Priorización: detectar rápidamente qué ODS concentra más menciones por territorio/actor para focalizar recursos.

- Señales tempranas: picos de términos asociados a pobreza/salud/educación que motivan mesas de trabajo o campañas.

- Seguimiento: comparar periodos (antes/después de intervenciones) para ver si cambian los patrones por ODS.

### 6.3) Propuesta de valor

- Beneficiario: UNFPA/entidades públicas que monitorean ODS y organizaciones que recogen participación ciudadana.

- Dolor actual: leer miles de opiniones es lento y costoso.

- Valor: clasificación automática con desempeño alto (≈97–98% en pruebas) que acelera análisis y facilita priorización; explicable por pesos de términos. 

- Riesgos: sesgos del corpus (algún ODS subrepresentado), cambios de lenguaje o dominio, clasificaciones incorrectas.

### 6.4) Fuente de datos

- Origen: archivo otorgado por el curso/encuestas ciudadanas proporcionados por el UNFPA llamado Datos_proyecto.xlsx con columnas textos y labels. solo etiquetas 1/3/4. 

- Adecuación al objetivo: distribución por clase ODS 505 / 894 / 1025. EDA de longitudes confirma que hay señal suficiente para aprender patrones.

### 6.5) Simulación de impacto

- Beneficio si acierta: menos horas de lectura manual (de días a minutos), priorización con evidencia y explicaciones por términos.

- Costo si se equivoca: priorizar un ODS equivocado en una zona/tema puede desviar recursos y perdida de credibilidad en la herramienta.

### 6.6) Aprendizaje 

- Modo: por lotes (carga periódica de nuevas opiniones) o bajo demanda.

- Frecuencia: al ritmo de llegada de datos. Se aconseja rutina de evaluación y reentrenamiento cuando el dominio cambie (nuevos temas/zonas) o baje el F1.

### 6.7) Contrucción de modelos

- Modelos evaluados: Para la construcción se requieren al menos tres modelos distintos con el fin de comparar su desempeño y seleccionar el más adecuado. En este caso usamos SVM lineal, Regresión Logística y Naïve Bayes Multinomial 

- Actualización: reentrenar cuando cambien temas/zonas o se degrade F1. Tiempo de ciclo razonable.

- Tiempo para generar modelo: el tiempo disponible para entrenar y evaluar el modelo es aproximadamente una semana, incluyendo las fases de preparación de los datos, ingeniería de características y evaluación de resultados.

### 6.8) Ingeniería de características

- Variables: texto en español + etiqueta ODS (1/3/4).

- Transformaciones clave: Normalización , tokenización, Stopwords ES, Lematización, Bag of Words y TF-IDF con unigramas+bigramas.
