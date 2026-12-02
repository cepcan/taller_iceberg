# Catálogos de Apache Iceberg

Apache Iceberg aporta capacidades de gestión de tablas en data lakehouses, permitiendo realizar operaciones analíticas, transaccionales y escalables mediante funcionalidades como transacciones ACID, evolución de esquemas y time travel.

Para aprovechar plenamente el potencial de las tablas de Apache Iceberg, necesitamos una forma de gestionarlas y organizarlas a lo largo del vasto y diverso ecosistema de herramientas lakehouse.

Los **catálogos de Iceberg** actúan como una capa centralizada que realiza el seguimiento, organización y governanza de las tablas en un lakehouse. Hacen que las tablas sean detectables mediante diversas herramientas y frameworks, garantizando que las ingenieras de datos, analistas y otras usuarias puedan acceder fácilmente al estado más reciente de las tabla, independientemente de dónde residan los datos.

Sin catálogos, la gestión de conjuntos de datos a gran escala en distintos motores de consulta (*query engines*) y entornos se volvería caótica y propensa a errores, lo que daría lugar a la ausencia de una visión unificada de los metadatos de las tablas, sus versiones y los cambios en los esquemas.

Más que sólo un sistema de seguimiento del sistema, los catálogos de Iceberg proporcionan una capa de gobernanza que aplica controles de acceso y capacidad de auditoría en el Lakehouse. Los catálogos de Iceberg pueden garantizar que los usuarios adecuadamente autenticados y autorizados tengan acceso a los datos correctos, al tiempo que proporcionan la transparencia necesaria para el cumplimiento normativo y la seguridad operativa.

## ¿Qué es un Catálogo de Iceberg?

Los Catálogos de Iceberg proporcionan *machine-driven discoverability* de datos, permitiendo a los distintos motores de consulta como Spark, Dremio, DuckDB, Snowflake, Flink, etc, conocer qué conjuntos de datos existen en nuestro lakehouse. Sin los catálogos, estos motores sólo verían archivos no procesados o no estructurados en la capa de almacenamiento del sistema. Los catálogos ofrecen la información necesaria para que los motores puedan tratar estos datos como tablas, lo que facilita su acceso, consulta y gestión, tal como si estuvieran almacenados en un data warehouse tradicional.

La necesidad de catálogos proviene de la forma como Iceberg gestiona los datos. Cada tabla de Iceberg genera un nuevo archivo `metadata.json` cada vez que la tabla es actualizada. Este archivo contiene información esencial acerca del esquema de la tabla, las particiones, los snapshots, etc, convirtiéndolo en la fuente central de certeza sobre el estado actual de la tabla. Sin embargo, sin un catálogo que administre esos archivos no existiría ningún mecanismo para que las herramientas determinen qué versión del archivo `metadata.json` es la correcta a utilizar. Cada motor de consulta, herramienta de procesamiento, o usuario potencialmente vería diferentes versiones de las tablas, originando inconsistencias.


Aquí es donde los catálogos entran en juego. Los catálogos actúan como la fuente de verdad, proporcionando una forma coherente para que las herramientas descubran y accedan al archivo `metadata.json` correcto para una tabla determinada: 

![image](images/catalogos.png)


Al tener todas las tablas y vistas registradas en el catálogo del lakehouse, todas las herramientas que realizan consultas sobre dichas tablas trabajan con la versión actual y correcta de los datos. Esto evita problemas como que las herramientas accedan a archivos de metadatos obsoletos o lean datos que ya no están actualizados.

Además, el catálogo desempeña un papel fundamental a la hora de permitir **transacciones concurrentes seguras**. Cuando se inicia una operación de escritura, la herramienta comprueba el estado actual de la tabla, tal como figura en el catálogo. Una vez finalizada la operación, y antes de confirmar los nuevos datos, el catálogo verifica que no se hayan producido cambios conflictivos durante el proceso. Si, durante este intervalo, otra operación de escritura ha modificado la tabla, la transacción fallará —y probablemente se reintentará—, lo que garantiza la coherencia de los datos y evita conflictos.

## Tipos de Catálogos de Iceberg

Cuando Iceberg fue desarrollado inicialmente, este ofrecía varios métodos para administrar y dar seguimiento a los conjuntos de datos mediante varios tipos de catálogos. Estos catálogos pueden categorizarse en dos grandes grupos: catálogos en **sistemas de archivos** y **catálogos de servicio**. Cada tipo tiene sus fortalezas y debilidades, particularmente en lo que respecta a la escalabilidad, la consistencia y la facilidad de integración con diversos entornos.

### Catálogos en Sistemas de Archivos

Los catálogos en sistemas de archivos administran las tablas de Iceberg al almacenar los metadatos directamente en un sistema de archivos. Este mecanismo también se le conoce como el catálogo de Hadoop y mantiene los metadatos de cada tabla Iceberg dentro de una estructura de directorios en un sistema de archivos distribuido, como HDFS, Amazon S3 o Google Cloud Storage.

Estos catálogos funciona bien para entornos de prueba o de menor escala, pero introduce algunos desafíos importantes cuando se utiliza en entornos de producción. Uno de los problemas clave es la consistencia. No todos los sistemas de archivos ofrecen las mismas garantías en lo que respecta a la actualización y lectura de archivos. No se garantiza que las actualizaciones de archivos sean *atómicas*.

Por ejemplo, en algunos sistemas de almacenamiento en la nube, puede haber un retardo entre el momento en que se actualiza un archivo y aquel en que dicho cambio resulta visible para otros clientes (consistencia eventual). Esto puede dar lugar a situaciones en las que el motor de consulta lea la versión antigua del archivo, lo que provoca que haga referencia a un archivo de metadatos obsoleto y derive en inconsistencias en los datos a los que se accede.

Además, los catálogos de sistemas de archivos a menudo carecen de mecanismos de bloqueo necesarios para gestionar operaciones de lectura y escritura concurrentes. Como resultado, los entornos de producción que requieren altos niveles de coherencia, fiabilidad y escalabilidad pueden enfrentarse a que los catálogos basados ​​en sistema de archivos no son lo suficientemente robustos para satisfacer sus necesidades.

### Catálogos de Servicio
A diferencia de los catálogos de sistemas de archivos, los catálogos de servicios dependen de un servicio externo, habitualmente una base de datos o un servicio de catálogo especializado, para almacenar los metadatos y gestionar las transacciones. Estos servicios pueden aprovechar mecanismos de bloqueo y otras funcionalidades para garantizar la coherencia de los datos y gestionar operaciones concurrentes de forma segura, lo que los hace mucho más fiables para entornos de producción a gran escala.

![image](images/catalogos_servicio.png)


Entre algunos catálogos de servicio, encontramos : 

- Hive
- JDBC
- Nessie
- AWS Glue catalog

#### Desafíos de contar con una oferta variada en el catálogo

A medida que crecía la adopción de Apache Iceberg, también lo hacía el número de implementaciones de catálogo diseñadas para administrar tablas de Iceberg. Si bien existen múltiples opciones de catálogos, lo cual aportó flexibilidad, también introdujo un nuevo conjunto de desafíos. Cada catálogo tenía su propia forma de gestionar los metadatos y las transacciones, y la integración de estos catálogos con distintos motores de procesamiento de datos se volvió cada vez más compleja y propensa a errores.

Uno de los principales retos fue que cada catálogo requería una **clase cliente** dedicada a ser implementada en cada lenguaje de programación que usaba Iceberg. Si se estaba trabajando en Java, Python, Rust, Go o R, se necesitaba un cliente especializado para poder interactuar con el catálogo escogido.

![image](images/muchos_clientes.png)


Este requisito generó una carga de trabajo considerable para los responsables del mantenimiento de los catálogos y para los desarrolladores, ya que cada catálogo debía garantizar la compatibilidad entre diversos lenguajes de programación y entornos. La **falta de estandarización** entre estas implementaciones también implicaba que pudieran surgir fácilmente errores, inconsistencias o discrepancias entre las versiones del catálogo y las bibliotecas cliente.

Habían otros retos adicionales de la falta de estandarización entre implementaciones: 
- Client-Side Complexity
- Configuration Challenges
- Authorization Challenges
- The Need for a Unified Approach

## Especificación REST del catálogo de Apache Iceberg

La especificación del catálogo REST de Apache Iceberg fue creado para abordar las crecientes complejidades y desafíos asociados con la gestión de catálogos de Apache Iceberg. Esta especificación está diseñada para simplificar la interacción entre las tablas Iceberg y la diversa gama de catálogos, mediante el establecimiento de una **interfaz de cliente uniforme** que funcione de manera fluida en múltiples lenguajes de programación. Este esfuerzo se centra en una especificación OpenAPI (especificación estándar agnóstica a los lenguajes de programación) para contruir catálogos de servicio basadas en API RESTful. Al adherirse a esta especificación, cualquier catálogo puede implementar los endpoints necesarios, asegurando la compatibilidad con Iceberg y resolviendo muchos de los problemas que enfrentaban las implementaciones de catálogo anteriores.

Los privilegios de acceso a los metadatos y a los datos están regidos por el servicio de catálogo, lo que permite la integración con los proveedores de identidad (IdP) de la organización —como, por ejemplo, Keycloak, Authelia u Okta— y el aprovechamiento de políticas de gestión de identidades y accesos (IAM) para controlar el acceso a los datos a nivel de tabla.

![image](images/rest_iceberg_catalog.png)


### Beneficios de la especificación del catálogo REST de Apache Iceberg

Al ofrecer una forma uniforme de interactuar con los catálogos para realizar operaciones de lectura y escritura en tablas de Apache Iceberg, la interfaz de catálogo REST proporciona las siguientes ventajas clave:


#### Gestión de la lógica del servicio al servidor
Una de las mejoras más significativas que aporta la especificación de catálogo REST es que traslada gran parte de la lógica específica del catálogo del cliente al servidor. En lugar de que el cliente gestione detalles complejos de los metadatos, snapshot y transacciones, estas operaciones son ahora gestionadas directamente por el servidor, por el servicio del catálogo. Dado que el servicio de catálogo se encarga de la mayor parte de las operaciones, la implementación en el lado del cliente resulta mucho más sencilla.



#### Unificación del cliente entre catálogos
La especificación del catálogo REST estandariza la forma como los clientes interactúan con los catálogos. Una vez que un catálogo admite la especificación REST, es posible acceder a él utilizando el mismo cliente de catálogo REST. Los motores de procesamiento de datos, las herramientas de consulta o cualquier servicio que interactúe con el catálogo ya no requieren clientes personalizados específicos para dicho catálogo. En cambio, pueden utilizar un único cliente estandarizado, lo que facilita enormemente la conexión a múltiples catálogos sin necesidad de adaptarse a diferentes API o implementaciones.



#### Simplicidad entre lenguajes
Al introducir una interfaz común, la especificación REST del catálogo elimina la necesidad de contar con clientes independientes para cada catálogo en distintos lenguajes de programación. Ahora, es posible implementar un único cliente REST para cada lenguaje (Java, Python, Rust, Go, etc.), el cual funcionará con cualquier catálogo que implemente dicha especificación REST.


## Implementaciones Open Source 
A medida que fue quedando claro el valor de la especificación REST del catálogo, la comunidad Open Source comenzó a implementar dicha especificación. Actualmente varios catálogos de código abierto han adoptado la especificación REST, entre ellos:

- Nessie
- Apache Gravitino
- Apache Polaris
- Lakekeeper

## Polaris
Polaris es una implementación REST del catálogo para Iceberg que ofrece controles de acceso basados ​​en roles (RBAC), integración con los proveedores de identidad (IdP) de las organizaciones y la capacidad de conectar catálogos externos, unificando así el ecosistema de catálogos.

Polaris introdujo varias funcionalidades innovadoras que ayudaron a situarlo en el centro del ecosistema de catálogos de Iceberg: 

![image](images/polaris.png)

### Compatibilidad con múltiples catálogos
Una de las características más innovadoras de Polaris es su capacidad para crear y gestionar múltiples catálogos dentro de un mismo sistema. Cada catálogo en Polaris puede contar con su propio conjunto de roles, lo que permite un control preciso sobre el acceso a tablas, namespaces y vistas. Esto significa que las organizaciones ya no tienen que limitarse a un único catálogo para gestionar todo su lakehouse; en su lugar, Polaris ofrece una gestión de catálogos flexible, en la que distintos catálogos pueden cumplir diferentes funciones, cada uno con su propia estructura de seguridad y gobernanza.

### Conectividad externa
Quizás la característica más potente de Polaris sea su capacidad para conectarse a catálogos externos que admiten la especificación REST de Apache Iceberg. Esto permite que Polaris actúe como un punto central de descubrimiento para todas las tablas de Iceberg, incluso cuando estas son gestionadas por otros catálogos, como Nessie o Gravitino. Al integrar catálogos externos, Polaris permite a los usuarios aprovechar las funcionalidades específicas de otras implementaciones de catálogos, manteniendo al mismo tiempo la posibilidad de visualizar y gestionar todas sus tablas desde una interfaz única y unificada.


### RBAC (role-based access control)

Polaris también ofrece un control de acceso basado en roles (RBAC, por sus siglas en inglés), lo que garantiza que el acceso a los datos se gestione a nivel de catálogo. A los usuarios —denominados *entidades* (principals)— se les pueden asignar roles, que consisten en conjuntos de permisos específicos para cada catálogo. Estos roles determinan el nivel de acceso de cada usuario a los distintos catálogos dentro de Polaris, asegurando una seguridad coherente y centralizada en todo el entorno de datos. Gracias a que el RBAC está integrado en Polaris, el control de acceso ya no depende de herramientas o motores individuales, sino que resulta portátil y uniforme en todo el lakehouse.

## Lakekeeper

Lakekeeper es una implementación REST del catálogo de Apache Iceberg. Desarrollado en Rust, Lakekeeper es una solución para la gestión de metadatos de Iceberg que ofrece funcionalidades como control de acceso detallado (fine-grained access) y soporte integrado para protocolos de autenticación. Su enfoque en una gestión de metadatos segura y rápida lo convierte en una opción para organizaciones que operan en entornos distribuidos y multiinquilino.

La arquitectura y el conjunto de funcionalidades de Lakekeeper abordan muchos de los desafíos a los que se enfrentan las organizaciones al gestionar metadatos en data lakehouse a gran escala como:

### Diseño basado en Rust
Al ser una implementación basada en Rust, Lakekeeper ofrece un único binario ligero que elimina la necesidad de entornos de ejecución externos, así como la sobrecarga de rendimiento que conlleva la interpretación de código.

### Multitenencia y control de acceso basado en roles
Una única instancia de Lakekeeper puede dar servicio a múltiples proyectos, cada uno con sus propias configuraciones y controles de acceso. Los proyectos pueden contener diversos warehouses, namespaces y roles, lo que permite gestionar de manera eficiente configuraciones complejas Multitenencia. 

#### Arquitectura
Lakekeeper depende de las siguientes dependencias externas (algunas opcionales):

![image](images/arquitectura_lakekeeper.png)



