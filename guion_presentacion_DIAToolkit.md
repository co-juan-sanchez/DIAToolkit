# Guion de presentación – DIAToolkit

> **Propósito de este documento:** Este guion sirve de apoyo para la presentación oral de DIAToolkit, un simulador de impacto presupuestal desarrollado por el equipo 244 para el reto 7 de innovación y tecnología (categoría de gobernanza y transparencia). Recoge, diapositiva por diapositiva, lo que se va a decir durante la exposición: el problema que se aborda, el pipeline de datos, la arquitectura de IA, la demo del simulador, los resultados del modelo, el hallazgo principal y el cierre. Así el discurso se mantiene ordenado, coherente y dentro del tiempo disponible.

---

## Diapositiva 1: Portada

Bienvenidos a la presentación de DIAToolkit, un simulador de impacto presupuestal.
Somos un equipo comprometido con la transformación digital de la administración de Medellín.
Nuestro proyecto utiliza inteligencia artificial para analizar la transparencia en el gasto público.
Respondemos al reto 7 de innovación y tecnología y a la categoría de gobernanza y transparencia.
Somos el equipo 244: Sonia Luz González Pardo, Juan Felipe Jurado y Juan Sebastián Sánchez.
Buscamos contribuir a la forma de gestionar recursos.
Esta herramienta permite una visión clara y objetiva de cómo se distribuye el dinero.

## Diapositiva 2: El Problema

Nos enfrentamos a una pregunta fundamental: ¿la ciudad invierte realmente donde más se necesita?
La información pública actual es valiosa pero se encuentra dispersa y totalmente fragmentada hoy.
Existen formatos inconsistentes que impiden realizar comparaciones temporales precisas entre periodos.
Los análisis actuales son lentos, manuales y carecen de la precisión necesaria para gobernar bien.
DIAToolkit nace para resolver este caos mediante la integración masiva de datos abiertos municipales.
Queremos convertir la opacidad de los datos dispersos en una plataforma unificada de consulta.
Nuestro objetivo es clasificar la vulnerabilidad para optimizar cada peso invertido en el territorio.
Es momento de que la tecnología responda a las necesidades más urgentes de nuestra población.
Nuestro objetivo es identificar, con evidencia estadística verificable, si existe una brecha entre inversión pública y vulnerabilidad social en las 21 comunas de Medellín y sus corregimientos, usando los datos disponibles.

## Diapositiva 3: Pipeline de Datos

Nuestra solución comienza con un robusto pipeline que integra siete datasets de datos abiertos publicados en el portal oficial en datos.gov.co, donde
cruzamos datos de inversión pública, salud, inclusión social, discapacidad, becas y créditos educativos en un flujo; además,
añadimos variables críticas como los subsidios de EPM y aseo para tener una visión completa, donde
este proceso garantiza la trazabilidad y la transparencia de cada registro procesado, con consumo de datos de inversión territorial, además de que
realizamos una limpieza profunda, normalización y depuración para eliminar inconsistencias analizadas, además de que
homologamos los formatos anuales para permitir comparaciones longitudinales que eran imposibles hoy.
Incluso los datos que no tienen comuna asociada son documentados automáticamente para auditorías; por lo tanto,
estamos construyendo una base de datos presupuestal limpia y confiable que aporte a la ciudad.

## Diapositiva 4: Arquitectura de IA

El núcleo de DIAToolkit es una arquitectura de inteligencia artificial multicapa de alto rendimiento, donde
utilizamos modelos analíticos avanzados como K-Means para la segmentación y Random Forest predictivo, donde
estos algoritmos transforman los datos crudos en insights accionables para la toma de decisiones, donde
el sistema procesa variables complejas para clasificar el nivel de necesidad de cada comuna analizada,
buscando reducir la subjetividad en la planeación del presupuesto, aportando evidencia basada en datos históricos verificables, donde
cada capa de nuestra arquitectura añade valor, desde la integración hasta la visualización final.
Es un cerebro digital que entiende la dinámica socioeconómica de Medellín de una forma objetiva.

## Diapositiva 5: Demo del Simulador

La experiencia de usuario en nuestro simulador es intuitiva y está diseñada para la transparencia, donde
cualquier ciudadano puede explorar escenarios de inversión mediante una interfaz web moderna; además de que
implementamos un asistente conversacional que permite consultar en lenguaje natural sobre inversión, subsidios y estrato, y advierte cuando no está seguro de haber entendido la pregunta; además de que
el sistema proyecta el impacto de diferentes niveles de inversión por comuna y por cada año.
Además, el modelo estima la inversión esperada basándose en las variables de vulnerabilidad social.
Además de que no es necesario ser un experto en finanzas para entender cómo se distribuye el dinero público; por lo tanto,
esta democratización de la información facilita el control social y fortalece la confianza institucional.
Entonces, DIAToolkit es una herramienta que permite que el ciudadano vea el corazón del presupuesto municipal.

## Diapositiva 6: Resultados del Modelo

Los resultados del modelo confirman la implementación técnica y la capacidad predictiva de la plataforma.
Alcanzamos un R cuadrado de cero coma sesenta y cuatro mediante validación cruzada por territorio.
Esto indica que el modelo explica gran parte de la variabilidad del gasto en comunas nuevas.
Validamos los hallazgos con GroupKFold para asegurar que el sistema sea estable y confiable.
Detectamos que la tendencia temporal y el estrato socioeconómico son variables determinantes hoy.
Aunque trabajamos con una muestra territorial pequeña, el desempeño se mantiene sólido en la mayoría de los territorios evaluados, con variación esperable dado el tamaño de la muestra.

## Diapositiva 7: El Hallazgo Crítico

Uno de los hallazgos más impactantes en nuestro análisis revela una brecha crítica en la equidad territorial.
Existe una correlación negativa entre la vulnerabilidad social y la inversión pública histórica real.
Las comunas con mayor necesidad en salud e inclusión social reciben menos recursos económicos.
Esto es evidencia empírica de una posible desalineación entre las prioridades sociales y el gasto.
Nuestro modelo pone luz sobre estas disparidades que antes estaban ocultas en tablas de datos.
Identificar este desajuste es el primer paso necesario para corregir la asignación de los recursos.

## Diapositiva 8: Cierre y Tecnologías

Finalmente, DIAToolkit es una solución escalable construida con un stack tecnológico que incluye herramientas como Pandas, Scikit-Learn y Flask, comprobable con un contenedor Docker.
Todo el proyecto es accesible en GitHub.
Estamos convencidos de que la inteligencia artificial es la aliada perfecta para la decisión pública.
Nuestra visión es clara: la tecnología proporciona evidencia objetiva para decisiones transparentes.
Agradecemos profundamente su atención y el interés mostrado en esta herramienta.
Quedamos a su entera disposición para resolver cualquier duda.
Gracias por acompañarnos en esta presentación.
