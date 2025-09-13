# Canvas de aprendizaje automático
[Canvas en formato pdf](https://github.com/carvafel/Proyecto-1---BI/blob/main/CanvasML.pdf)

## 1.1) Tarea de aprendizaje

- Tipo: Clasificación supervisada de texto (multiclase).

- Salida: etiqueta ODS 1/3/4 para cada opinión ciudadana.

- Resultado: etiqueta ODS por opinión, disponible tras procesar el texto.

## 1.2) Decisiones 

- Priorización: detectar rápidamente qué ODS concentra más menciones por territorio/actor para focalizar recursos.

- Señales tempranas: picos de términos asociados a pobreza/salud/educación que motivan mesas de trabajo o campañas.

- Seguimiento: comparar periodos (antes/después de intervenciones) para ver si cambian los patrones por ODS.

## 1.3) Propuesta de valor

- Beneficiario: UNFPA/entidades públicas que monitorean ODS y organizaciones que recogen participación ciudadana.

- Dolor actual: leer miles de opiniones es lento y costoso.

- Valor: clasificación automática con desempeño alto (≈97–98% en pruebas) que acelera análisis y facilita priorización; explicable por pesos de términos. 

- Riesgos: sesgos del corpus (algún ODS subrepresentado), cambios de lenguaje o dominio, clasificaciones incorrectas.

## 1.4) Fuente de datos

- Origen: archivo otorgado por el curso/encuestas ciudadanas proporcionados por el UNFPA llamado Datos_proyecto.xlsx con columnas textos y labels. solo etiquetas 1/3/4. 

- Adecuación al objetivo: distribución por clase ODS 505 / 894 / 1025. EDA de longitudes confirma que hay señal suficiente para aprender patrones.

## 1.5) Simulación de impacto

- Beneficio si acierta: menos horas de lectura manual (de días a minutos), priorización con evidencia y explicaciones por términos.

- Costo si se equivoca: priorizar un ODS equivocado en una zona/tema puede desviar recursos y perdida de credibilidad en la herramienta.

## 1.6) Aprendizaje 

- Modo: por lotes (carga periódica de nuevas opiniones) o bajo demanda.

- Frecuencia: al ritmo de llegada de datos. Se aconseja rutina de evaluación y reentrenamiento cuando el dominio cambie (nuevos temas/zonas) o baje el F1.

## 1.7) Contrucción de modelos

- Modelos evaluados: Para la construcción se requieren al menos tres modelos distintos con el fin de comparar su desempeño y seleccionar el más adecuado. En este caso usamos SVM lineal, Regresión Logística y Naïve Bayes Multinomial 

- Actualización: reentrenar cuando cambien temas/zonas o se degrade F1. Tiempo de ciclo razonable.

- Tiempo para generar modelo: el tiempo disponible para entrenar y evaluar el modelo es aproximadamente una semana, incluyendo las fases de preparación de los datos, ingeniería de características y evaluación de resultados.

## 1.8) Ingeniería de características

- Variables: texto en español + etiqueta ODS (1/3/4).

- Transformaciones clave: Normalización, tokenización, Stopwords ES, Lematización, Bag of Words y TF-IDF con unigramas+bigramas.