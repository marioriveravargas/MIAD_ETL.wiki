#ENTREGABLES SEMANA 1 Y 2

## ARQUITECTURA PLANTEADA

METODOLOGÍAS PARA PROYECTOS DE SOLUCIONES ANALÍTICAS DESCRIPTIVAS

La metodología que seguirá mi proyecto iniciará con base en una pregunta de negocio (que saldrá de las indicaciones y recomendaciones del equipo docente) asociada a los datos disponibles en la plataforma “Infraestructura Visible” de la Universidad de los Andes. 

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


![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2021.png)


Así como los Outputs: 

•	Inicialmente para el objetivo piloto (prioritario arriba definido) y luego escalable a los demás objetivos o “Cubes” o “Marts” requeridos. 
•	Incluyendo los formatos y métodos de visualización y “Storytelling”.


![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2022.png)


Una vez definidos conceptualmente los componentes del DWH, se procedería con la ejecución. 
siguiendo los 5 pasos recomendados por Linstedt & Olschimke (2015):


![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2023.png)


Esos pasos contienen a su vez actividades asociadas así:

1. Requirements engineering: Definición de los requerimientos empresariales, de negocio, de datos y de infraestructura conocido como “Data Warehouse Definitions”. Desarrollo que incluye interacción con los stakeholders (a partir de entrevistas, observación, Investigación documental y prototipado)
2. Design: Esta etapa requiere definir las columnas y datos que serán extraídos, transformados y cargados, así como los modelos de visualización y acceso a la información por parte del usuario.
3. Implementation and unit testing: Implementar una vez cumplidos los procesos Alfa, Beta y Gamma arriba mencionados
4. Integration and system testing: Fases de puesta en marcha 
5. Operation and maintenance: Operación, mantenimiento y mejoramiento continuo basado en la retroalimentación. 



Bibliografía:

1.	Linstedt D., Olschimke M. (2015). Building a Scalable Data Warehouse with Data Vault 2.0: Implementation Guide for Microsoft SQL Server 2014. Massachusetts, USA. Elsevier Science, 2016.


## PERFILAMIENTO DE FUENTES


#1.CONTENIDO DE LAS FUENTES DE DATOS

De acuerdo con los análisis cualitativos y cuantitativos de las matrices del archivo vuelos.csv y aeropuertos.csv del repositorio, a partir del paquete pandas_profiling, se pudo obtener una gran cantidad de información referente al contenido, completitud y correctitud de los datos así como de la caracterización estadística de los datos de los archivos. 

Dentro del análisis descriptivo estadístico se pueden generar algunas precisiones y observaciones tales como:

 ![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%201.png)

Los datos contenidos en el archivo vuelos.csv, tienen 67599 registros con información de los 12 meses correspondientes a los años 2010 a 2013. Describiendo información en 13 columnas acerca de parámetros de vuelos registrados, tales como: Origen, Destino, Tipo de Avión, Tipo de Vuelo, la empresa responsable del vuelo y de acuerdo con el tipo la cantidad de servicios ofrecidos en Sillas, Cargas o pasajeros, entre otros datos. 

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%202.png)

Por su parte el archivo aeropuertos.csv contenía datos en 33 columnas y para 292 registros en donde describe a partir de información geográfica y técnica del aeródromos, pasando por datos de posición, propietario, siglas IATA, longitud y ancho de la pista, elevación y un dato llamado “pbmo”, así como, nombre, fecha de construcción y cantidad de vuelos que recibe al año, entre otros datos. 

 ![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%203.png)

es posible observar que ambos paquetes cuentan con una gran cantidad de datos por corregir con el fin de mejorar el aspecto “completitud” necesario en el filtrado de las variables. 

Lo anterior se evidencia en la  siguientes imágenes tomadas del Profile Report, donde una vez contrastadas entre los histogramas de frecuencia y los informes del reporte existen 9976 datos incompletos, faltantes o erróneos en campos como vuelos, sillas, pasajeros y tráfico. 


![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%204.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%205.png)

Entre tanto para el archivo aeropuertos.csv los datos incompletos, faltantes o erróneos en campos suman 565 en campos como sigla IATA, nombre del propietario, el valor “pbmo”, su resolución de concesión su fecha de vigencia y los números de vuelos de orígen. 

 
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%206.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%207.png)


Por otro lado y usando la función describe()y dtypes() de pandas fue posible también observar los tipos de datos contenidos en cada columna con el fin de verificar si es posible su uso directo en modelamiento matemático, encontrando que varias de las columnas contenidas en ambos archivos corresponden a objects que no permiten su uso sin antes un procesamiento para el cambio de tipo para cada caso, ya sea para variables categóricas o discretas, como se observa a continuación:

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%208.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%209.png)
      

Por tanto será necesario cambiar su tipo con funciones “to_datetime” “to_string” Para que valores NaN sean leídos como tal y no como errores máxime en aplicaciones como PowerBi.


#2.	SON COMPLEMENTARIOS LOS ARCHIVOS?

Teniendo en cuenta que las columnas de varios de estos archivos son correspondientes es posible contrastarlas a partir de la función joint que permita relacionarlas en una sola fuente de datos. Estas columnas pueden ser la Sigla IATA ya sea en aeropuerto de origen o de destino, mientras los vuelos sean nacionales. Inclusive el tipo de vuelo y los servicios prestados en valores de sillas, pasajeros o carga en cada caso. 


#3.	DESCRIPCIÓN ESTADÍSTICA 

Variables Discretas
A continuación se relacionan las métricas estadísticas básicas para las variables discretas contenidas en los archivos “vuelos.csv” y “aeropuertos.csv” respectivamente.
 

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2010.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2011.png)


Variables Categóricas

A continuación se efectúa una retroalimentación de las estadísticas para algunas variables categóricas,  que de cualquier forma pueden ser observadas (completas) en el archivo notebook anexo a este entregable.
    

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2012.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2013.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2014.png)
![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2015.png)

#4. COMPLETITUD 

A continuación se efectúa el cálculo de los valores de completitud de las fuentes iniciando con aeropuertos.csv

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2016.png)

Y Finalmente el cálculo de completitud De la Fuente vuelos.csv

![](https://github.com/marioriveravargas/MIAD_ETL/blob/main/Imagen%2017.png)

El archivo que contiene el notebook de este desarrollo es el siguiente:

https://github.com/marioriveravargas/MIAD_ETL/blob/main/perfilamiento_datos.ipynb

##5. TABLEROS DE CONTROL

El siguiente es el cumplimiento del segundo entregable de la semana No.2 consistente en el tablero de control en PowerBI. 

https://github.com/marioriveravargas/MIAD_ETL/blob/main/Tablero1.pbix


# Video explicativo del tablero de control

https://www.youtube.com/watch?v=6ZE6ZEXi_AQ