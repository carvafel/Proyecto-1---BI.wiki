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