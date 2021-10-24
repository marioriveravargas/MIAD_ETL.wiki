#ENTREGABLES SEMANA 1 Y 2

## ARQUITECTURA PLANTEADA

## METODOLOGÍAS PARA PROYECTOS DE SOLUCIONES ANALÍTICAS DESCRIPTIVAS

### La metodología que seguirá mi proyecto iniciará con base en una pregunta de negocio (que saldrá de las indicaciones y recomendaciones del equipo docente) asociada a los datos disponibles en la plataforma “Infraestructura Visible” de la Universidad de los Andes. 

Una vez esta pregunta se haya planteado y siguiendo el proceso:

1.	Visionar la arquitectura conceptual
2.	Modelar detalles Just-in -time
3.	Pruebas previas de la arquitectura diseñada 
4.	Enfoque en el uso y el operador (generar valor a partir del uso efectivo)
5.	Evitar enfocarse en “la verdad única
6.	Organizar los requerimientos del trabajo
7.	Facilitar la participación de los involucrados en el proyecto.

será necesario la designación de los “stakeholders” o involucrados en cada uno de los roles necesarios en un proyecto de analítica de datos. Entre ellos los siguientes:

• Business Sponsor
• Technical Business Analyst
• Project Manager
• IT Manager
• ETL Developer
• Report Developer
• Data Architect / Information Architect
• Metadata Manager 
• Change Manager

Posteriormente, la organización nombrada deberá establecer una matriz de comunicaciones en la que se establece como organizar los flujos de información de Negocio y de IT de manera armónica para evitar confrontación entre las partes. 

Una vez esté definida la organización encargada y su interacción funcional, se definiría el objetivo piloto (prioritario) como primer entregable (que debe ser escalable hasta cumplir con todos los requerimientos presentes o futuros del usuario). Entregable que debe pasar por el ciclo de comunicación y surtir sus pruebas Alfa, Beta y Gamma de acuerdo con el proceso recomendado por Data Vault 2.0.

Posteriormente y con el objetivo de facilitar el proceso, se define qué tipo de arquitectura tendrá el DWH. En particular y manteniendo la simplicidad del proyecto, recomendaría un DWH con 3 capas fundacionales. A saber: Staging, DWH y Data Access. Capas que me permiten la escalabilidad del sistema sin afectar la simplicidad del mismo. 

Sin necesidad de materializar lo proyectado, ya es posible definir conceptualmente los inputs:
•	Fuentes (Incluyendo definición de cantidad, formatos, naturaleza, modo de acceso, frecuencia, velocidad, volumen y veracidad)
•	Procesamiento ETL (modelos, métodos de transformación, modos de integración-comparación y relación)
•	Almacenamiento (método, estructura, volumen)

Así como los Outputs: 

•	Inicialmente para el objetivo piloto (prioritario arriba definido) y luego escalable a los demás objetivos o “Cubes” o “Marts” requeridos. 
•	Incluyendo los formatos y métodos de visualización y “Storytelling”.

Una vez definidos conceptualmente los componentes del DWH, se procedería con la ejecución. 
siguiendo los 5 pasos recomendados por Linstedt & Olschimke (2015):

Esos pasos contienen a su vez actividades asociadas así:

1. Requirements engineering: Definición de los requerimientos empresariales, de negocio, de datos y de infraestructura conocido como “Data Warehouse Definitions”. Desarrollo que incluye interacción con los stakeholders (a partir de entrevistas, observación, Investigación documental y prototipado)
2. Design: Esta etapa requiere definir las columnas y datos que serán extraídos, transformados y cargados, así como los modelos de visualización y acceso a la información por parte del usuario.
3. Implementation and unit testing: Implementar una vez cumplidos los procesos Alfa, Beta y Gamma arriba mencionados
4. Integration and system testing: Fases de puesta en marcha 
5. Operation and maintenance: Operación, mantenimiento y mejoramiento continuo basado en la retroalimentación. 



Bibliografía:

1.	Linstedt D., Olschimke M. (2015). Building a Scalable Data Warehouse with Data Vault 2.0: Implementation Guide for Microsoft SQL Server 2014. Massachusetts, USA. Elsevier Science, 2016.

