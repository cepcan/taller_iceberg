# Componentes de la implementación 

La implementación de un Lakehouse de Apache Iceberg es modular. Las organizaciones pueden elegir las mejores herramientas para cada componente. En combinación con el amplio ecosistema de Iceberg, este diseño ofrece un alto nivel de interoperabilidad y apertura.

Los data warehouses monolíticos tradicionales a frecuentemente confinan a las organizaciones dentro del ecosistema de un único proveedor. Por el contrario, una arquitectura modular de tipo lakehouse permite a las empresas escalar independientemente cada componente basándose en sus necesidades, reducir la dependencia de proveedores mediante el uso de estándares abiertos, así como optimizar el desempeño y costo al escoger las herramientas adecuadas para la ingesta, gobernanza y consumo de datos.

Al estructurar el Data Lakehouse en cinco componentes nos permite elegir las mejores herramientas para cubrir necesidades específicas y evitar la dependencia de un único proveedor:

- *Storage layer* : Almacena datos de forma rentable en un almacenamiento de objetos. 
- *Ingestion layer* : Ingesta de datos a tablas de Iceberg, ya sea mediante streaming o por lotes.
- *Catalog layer* : Realiza el seguimiento y gestiona todos los metadatos de Iceberg.
- *Federation layer* : Motor de cómputo que modela y acelera el procesamiento de datos para su análisis.
- *Consumption layer* : Inteligencia de negocios, modelación de IA y ML, aplicaciones en tiemp real, APIs, etc.

![image](images/componentes.png)

## Configuración del Data Lakehouse de Apache Iceberg del CEPCAN

Para trabajar con tablas de Apache Iceberg en el CEPCAN, se configuró un entorno de lakehouse local y exponiendo los servicios de forma segura con el servicio [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) el cual conecta el servidor local donde se encuentra el lakehouse con Cloudflare mediante un túnel con cifrado postcuántico. En lugar de exponer una IP pública, se instala un demonio ligero llamado `cloudflared` en el servidor. Este proceso crea un túnel persistente a la red global de Cloudflare, de modo que todo el tráfico hacia el servidor fluye a través de Cloudflare, donde se aplican automáticamente el almacenamiento en caché de CDN, el WAF, la gestión de bots y la protección contra ataques DDoS.

![image](images/cloudflare_tunnels.png)

### Stack de tecnologías-componentes:

El stack de tecnologías-componentes para el Data Lake del CEPCAN es el siguiente:

- *Data lake storage layer*: [RustFS](https://rustfs.com/) (S3-compatible object store).
- *Ingestion and processing layer* : [PyIceberg](https://py.iceberg.apache.org/) y [`icebergr`](https://cran.r-project.org/web/packages/icebergr/index.html).
- *Catalog layer* : [Lakekeeper](https://docs.lakekeeper.io/)-[Keycloak](https://www.keycloak.org/)-[OpenFGA](https://openfga.dev/).
- *Query engine* : Clientes de [DuckDB](https://duckdb.org/) y [Polars](https://pola.rs/) mediante PyIceberg y `icebergr`.
- *BI and visualization*


![image](images/iceberg-stack-cepcan.png)

