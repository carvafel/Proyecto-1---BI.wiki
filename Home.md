[Repositorio del proyecto](https://github.com/carvafel/Proyecto-1---BI)

# Etapa 2
## Entregables
* [Documento etapa 2](https://github.com/carvafel/Proyecto-1---BI/blob/main/documentoEtapa2.pdf)
* [Video de resultados](https://www.youtube.com/watch?v=o6Jp0NnVFKY)
* [Notebook etapa 2](https://github.com/carvafel/Proyecto-1---BI/blob/main/etapa2.ipynb)
* [Código fuente etapa2 y 1](https://github.com/carvafel/Proyecto-1---BI)

## Sección 5. (10%) Trabajo en equipo


### 5.1. Distribución de roles y tareas

El proyecto fue desarrollado por Manuel Felipe Carvajal, José David Martínez y Juanita Gil Arango, quienes asumieron responsabilidades diferenciadas según las fases técnicas y de documentación del trabajo.

- **Manuel Felipe Carvajal – Líder de proyecto e Ingeniero de datos**  
  Responsable de la gestión general del proyecto y de la construcción de la Sección 1 (Aumentación y reentrenamiento) y Sección 5 (Trabajo en equipo).  
  Implementó la conexión con la API de OpenAI, generó los datos sintéticos y reentrenó el modelo SVM final (model_v2.pkl), verificando su desempeño y documentando las métricas (baseline_metrics.json, aug_metrics.json, comparacion_macro.csv).  
  Además, estructuró el repositorio, verificó la reproducibilidad de los resultados y consolidó la documentación técnica.  
  

- **José David Martínez – Ingeniero de software responsable de la API y automatización**  
  Desarrolló la Sección 2, encargándose del pipeline de modelado y de la API con FastAPI.  
  Implementó los endpoints /predict y /retrain, gestionó la persistencia del modelo y automatizó el flujo de reentrenamiento del pipeline.  
  También realizó pruebas con Postman y validó la correcta comunicación entre los componentes.  
  

- **Juanita Gil Arango – Ingeniera de software responsable del diseño y desarrollo de la aplicación final**  
  Lideró la Sección 3 y 4, enfocadas en el diseño de la interfaz web y la visualización de resultados.  
  Construyó la aplicación web conectada a la API, integró gráficos comparativos de métricas y elaboró el video demostrativo con el funcionamiento completo del sistema.  
  Apoyó la documentación final y la organización de la wiki del proyecto.  
  
---

### 5.2. Distribución de puntaje

| Integrante | Rol principal | Puntos (%) |
|-------------|----------------|-------------|
| Manuel Felipe Carvajal | Líder de proyecto e Ingeniero de datos | 33% |
| José David Martínez | Ingeniero de software – API y automatización | 33% |
| Juanita Gil Arango | Ingeniera de software – aplicación y resultados | 34% |
| Total |  | 100% |

---

### 5.3. Retos y aprendizajes

Durante el desarrollo se enfrentaron varios desafíos técnicos:

- Integrar la API de OpenAI sin comprometer la seguridad de la llave (OPENAI_API_KEY), aplicando buenas prácticas de manejo de variables de entorno.  
- Garantizar la compatibilidad del pipeline TF-IDF + SVM en escenarios de reentrenamiento con lotes pequeños.  
- Automatizar el flujo entre el modelo persistido y la API FastAPI para soportar predicciones y reentrenamientos en tiempo real.  
- Coordinar la conexión entre el backend (API) y el frontend (aplicación web) manejando correctamente las políticas de CORS y las rutas para despliegue.

La colaboración fue equilibrada y constante; cada integrante cumplió con sus entregables y participó en revisiones cruzadas de código, redacción y pruebas.  
El equipo aprendió a mantener un flujo de desarrollo reproducible, con control de versiones limpio, gestión segura de credenciales y documentación estandarizada, consolidando así buenas prácticas de ingeniería de datos y software.

---

### 5.4. Uso de IA

Se usó IA para el entendimiento de los datos de las ODS con el cual el modelo de lenguaje convierte opiniones ciudadanas en señales cuantificables (clases 1, 3 y 4) y entrega métricas/probabilidades que ayudan a interpretar por qué un texto cae en cada categoría y a priorizar intervenciones. Tambien se usó IA para la conexión con el front y Docker con el clasificador que se publica como servicio FastAPI dentro de un contenedor. Y por ultimo se usó IA generativa para el reentrenamiento de la clase subrepresentada incorporando aprendizaje continuo con nuevos ejemplos y aumentación controlada (OpenAI) para balancear la clase minoritaria, elevando el recall sin perder precisión y manteniendo el modelo actualizado con datos reales.

---

### 5.5. Video de resultados

https://www.youtube.com/watch?v=o6Jp0NnVFKY

------------


[Notebook del proyecto](https://github.com/carvafel/Proyecto-1---BI/blob/main/analisis.ipynb)

[Datos de prueba etiquetados por el modelo seleccionado (SVM)](https://github.com/carvafel/Proyecto-1---BI/blob/main/predicciones_test_svm.xlsx)

# 1. Canvas de aprendizaje automático
[Canvas en formato pdf](https://github.com/carvafel/Proyecto-1---BI/blob/main/CanvasML.pdf)

## Tarea de aprendizaje

El modelo corresponde a un aprendizaje supervisado cuyo objetivo es predecir la clasificación de opiniones ciudadanas en una de tres categorías relacionadas con los ODS 1, ODS3 Y ODS4. Los posibles resultados son asignar automáticamente a cada opinión el ODS correspondiente. Estos resultados se observan de manera inmediata, ya sea cuando un ciudadano ingresa su opinión en la aplicación y el sistema responde en tiempo real, o cuando se procesan lotes de datos recolectados en ejercicios de participación ciudadana

## Decisiones 
Los resultados del modelo se convierten en decisiones procesables al permitir que entidades como el UNFPA y las administraciones locales identifiquen prioridades sociales de acuerdo con las opiniones de los ciudadanos. Esto facilita orientar la asignación de recursos hacia las problemáticas más relevantes, generar reportes automáticos de participación ciudadana y fundamentar las políticas públicas en información objetiva derivada de los datos analizados. 

## Propuesta de valor

El beneficiario final es el Fondo de Población de las Naciones Unidas (UNFPA), así como gobiernos locales, organizaciones sociales y la ciudadanía en general. El problema que se aborda es la dificultad y el costo de analizar manualmente un gran volumen de opiniones, lo que retrasa la toma de decisiones y puede dejar de lado información valiosa. El riesgo para los beneficiarios radica en que una clasificación incorrecta de las opiniones podría orientar de manera equivocada la definición de políticas públicas o generar desconfianza en el sistema. 

## Fuente de datos

Los datos provienen de opiniones recolectadas en procesos participativos territoriales y del conjunto de datos inicial entregado por el curso, que contiene opiniones previamente etiquetadas con los ODS correspondientes. También se pueden considerar fuentes complementarias como encuestas de participación ciudadana o repositorios abiertos de las Naciones Unidas. Estos datos son adecuados para cumplir el objetivo del análisis porque representan directamente la voz ciudadana en relación con los ODS. 

## Simulación de impacto
El modelo busca apoyar decisiones públicas correctas para ahorrar tiempo de análisis, alinear mejor las políticas con las necesidades ciudadanas y aumentar la legitimidad. Si se toman decisiones equivocadas, se corre el riesgo de políticas mal orientadas, sesgos y pérdida de credibilidad. El éxito se mide con un f1-score alto, especialmente en clases minoritarias, además de garantizar interpretabilidad, escalabilidad y equidad, evitando sesgos lingüísticos o sociodemográficos. 

## Aprendizaje 

El modelo puede usarse tanto en tiempo real como en procesamiento por lotes. En tiempo real, permite clasificar la opinión apenas es ingresada en la aplicación, mientras que en lotes facilita el análisis de grandes volúmenes de datos obtenidos en consultas ciudadanas. La frecuencia de uso será constante en la medida en que las instituciones realicen procesos de participación o reciban nuevos comentarios de los ciudadanos. 

## Construcción de modelos

Para la construcción se requieren al menos tres modelos distintos con el fin de comparar su desempeño y seleccionar el más adecuado. El modelo debe actualizarse cuando se incorporen nuevos datos significativos o cuando se observe un deterioro en su rendimiento. El tiempo disponible para entrenar y evaluar el modelo es aproximadamente una semana dentro de la etapa 1, incluyendo las fases de preparación de los datos, ingeniería de características y evaluación de resultados.

## Ingeniería de características

Las variables que se utilizan en el modelo corresponden principalmente al texto de las opiniones ciudadanas. Las transformaciones incluyen normalización de texto (conversión a minúsculas y eliminación de caracteres especiales), tokenización y lematización, eliminación de stopwords en español y representación vectorial mediante métodos como Bag of Words, TF-IDF o embeddings. De manera complementaria, pueden considerarse variables adicionales como la longitud del texto o el número de palabras relacionadas con pobreza, salud y educación, que aportan a la diferenciación de clases. 

***


# 2. Descripción del desarrollo del proyecto

## Introducción al problema

En procesos de planeación participativa se generan miles de opiniones en texto libre. Analizarlas manualmente es costoso y lento; además requiere expertos que puedan vincular cada opinión con los ODS. El objetivo de este proyecto es automatizar esa vinculación para los ODS 1 (pobreza), 3 (salud) y 4 (educación), de modo que organizaciones como UNFPA puedan tomar decisiones mejor informadas y priorizar acciones donde el impacto sea mayor. Esta necesidad y alcance están descritos en el documento de contexto del reto del curso.

## Objetivo y alcance (Etapa 1)

**Objetivo:** construir y evaluar un modelo de clasificación supervisada que asigne cada opinión a ODS 1, 3 o 4 y explique qué palabras influyen en la decisión del modelo.
**Alcance:** entendimiento y preparación de datos, construcción de modelos y evaluación de resultados.


## Datos disponibles 

Partimos de 2.424 opiniones en español, con dos columnas (textos, labels). El conjunto está completo y consistente: no hay valores nulos ni filas duplicadas, y las etiquetas contienen únicamente los ODS esperados (1, 3, 4). Esto nos da una base confiable para modelar sin tener que “arreglar” datos antes de tiempo.

La distribución por clase muestra un desbalance moderado (ODS1=505, ODS3=894, ODS4=1025). Esto es relevante porque, si solo miráramos el porcentaje global de aciertos, podríamos sobreestimar el rendimiento en las clases grandes e ignorar errores en la clase menor. Por eso, desde ya decidimos usar métricas equilibradas y mantener la estratificación en la partición de entrenamiento/prueba.

En longitud y variabilidad, las opiniones tienen en promedio 108 palabras y 683 caracteres (mín. 41 / 303; máx. 260 / 1492). Esta diversidad es buena noticia dado que hay textos lo bastante cortos como para ir al punto y otros con suficiente contexto. Por lo tanto, el corpus trae señal suficiente para que un algoritmo aprenda patrones distintos entre pobreza, salud y educación. 

*- Limpieza*

Para que el modelo se concentre en lo que sí diferencia a cada ODS, aplicamos un proceso de limpieza y normalización: pasamos todo a minúsculas, quitamos tildes, URLs, correos, menciones, números y signos, y unificamos espacios. Luego eliminamos stopwords en español (palabras muy frecuentes que no ayudan a distinguir clases, como “que”, “de”, “pero”). Finalmente, lematizamos/stemmeamos para consolidar formas de las palabras. Este pipeline reduce el “ruido” y hace los textos comparables entre sí.

Cuantificamos el impacto de estas transformaciones, resultó en la reducción del tamaño del vocabulario que va de 14.061 (texto normalizado) a 10.785 (tras stopwords + lemas), y la longitud media desciende de 107.92 a 56.34 palabras. En otras palabras, filtramos términos poco informativos y nos quedamos con el corazón semántico que mejor separa ODS 1/3/4, sin perder significado. Además, consolidamos un dataset preparado y lo guardamos para la siguiente fase de vectorización y modelado.

## ¿Cómo medimos el éxito?

- Dividimos el conjunto en 80% entrenamiento y 20% prueba manteniendo las proporciones por ODS (train=1939 / test=485). 
- Usamos F1-macro como métrica principal (da el mismo peso a cada ODS), para no favorecer a la clase más grande.

## Modelos evaluados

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


***


# 3. Trabajo en equipo 

### Roles, tareas y dedicación  

**Manuel Felipe Carvajal**  
- **Rol:** Líder de proyecto y de datos  
- **Tareas:** Gestión del proyecto, definición de fechas de reuniones y pre-entregables, verificación de cargas de trabajo, subida de la entrega del grupo. Gestión y preparación de datos, organización en el repositorio.
- **Horas dedicadas:** 20 horas  
- **Algoritmo trabajado:** SVM lineal 
- **Retos enfrentados:** Integrar datos de distintas fuentes y mantener consistencia en el repositorio.  
- **Soluciones planteadas:** Definir un pipeline de limpieza estandarizado y reuniones cortas de verificación.  
- **Uso de ChatGPT:** Apoyo para estructurar entregas, organizar argumentos y dar claridad a la redacción..  

**Juanita Gil**  
- **Rol:** Líder de analítica  
- **Tareas:** Coordinación del modelado, validación de métricas, comparación de algoritmos y selección del modelo final.  
- **Horas dedicadas:** 17 horas  
- **Algoritmo trabajado:** Naive Bayes
- **Retos enfrentados:** Alcanzar un f1-score alto en clases minoritarias.  
- **Soluciones planteadas:** Ajuste de hiperparámetros y balanceo de clases con técnicas de re-muestra.  
- **Uso de ChatGPT:** Apoyo para interpretar resultados, estructurar reportes y argumentar la elección del modelo.  

**José David Martínez**  
- **Rol:** Líder de negocio  
- **Tareas:** Asegurar alineación con los ODS, plantear narrativa de negocio y preparar la justificación del impacto del modelo.  
- **Horas dedicadas:** 17 horas  
- **Algoritmo trabajado:** Regresión logística  
- **Retos enfrentados:** Traducir métricas técnicas a implicaciones comprensibles para el negocio.  
- **Soluciones planteadas:** Construcción de ejemplos prácticos y visualizaciones claras.  
- **Uso de ChatGPT:** Apoyo para refinar la comunicación de resultados y estructurar los entregables escritos.  

---

#### Distribución de puntos (100 en total)  
- Manuel Felipe Carvajal: 34 puntos
- Juanita Gil: 33 puntos 
- José David Martínez: 33 puntos

---

#### Puntos a mejorar para la siguiente entrega  
- Consolidar un calendario más estricto para evitar acumulación de tareas al final.  
- Programar reuniones frecuentemente para validar los avances de cada uno.

***
# 4. Video explicativo del proyecto y resultados
[link del video](https://www.youtube.com/watch?v=EnfUo8AV6lc&feature=youtu.be)