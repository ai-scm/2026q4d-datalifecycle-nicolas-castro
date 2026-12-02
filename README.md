# 2026q4d-datalifecycle-nicolas-castro

Resumen de las etapas 2 y 3 de la *Guía de referencia del ciclo de vida de los datos* de AWS.

## Etapa 2: Montaje de datos

El montaje consiste en reunir y organizar los datos antes de ponerlos a disposición de los usuarios. El principal reto es que los datos están dispersos en hojas de cálculo, bases de datos, archivos de texto y depósitos, y que crecen en volumen y variedad. A eso se suman los requisitos de seguridad y gobernanza. La solución que propone la guía es consolidarlos en un lago de datos: un repositorio central que guarda los datos tal como llegan, rompe los silos y separa el almacenamiento del cómputo.

En AWS, la base del lago de datos es **Amazon S3**. Allí se pueden agregar metadatos y etiquetas que, junto con **IAM**, sirven para clasificar los datos y controlar quién accede. **AWS Lake Formation** automatiza la creación del lago y la gestión de permisos. Para datos estructurados se usan **Aurora**, **RDS** y **DynamoDB**, y hay bases especializadas (Neptune, Timestream, ElastiCache, entre otras) que se eligen según el caso de uso.

## Etapa 3: Limpieza de datos

La limpieza prepara los datos para el análisis. Consiste en detectar, corregir y eliminar registros inexactos o corruptos y en transformar los datos mediante procesos ETL (extraer, transformar y cargar). Algunos ejemplos son estandarizar formatos de fecha, separar campos, convertir texto a números, fusionar fuentes y resumir información. Cuánta limpieza hace falta depende del usuario final: un analista de BI necesita datos más limpios que un científico de datos.

El servicio central de esta etapa es **AWS Glue**, un ETL administrado que genera código automáticamente y registra los esquemas en el **Glue Data Catalog**. Sus rastreadores (*crawlers*) mantienen ese catálogo al día. Para procesar grandes volúmenes está **Amazon EMR**, con Hadoop y Spark, y **Athena** y **Redshift Spectrum** permiten consultar directamente los datos catalogados. Para *machine learning*, **SageMaker Ground Truth** etiqueta los datos de entrenamiento.

## Mapa mental

![Mapa mental del ciclo de vida de los datos](mapa_mental/lifecycle_data.drawio.svg)
