# [Pyiceberg](https://py.iceberg.apache.org/)

[(Py)Iceberg](https://py.iceberg.apache.org/) fundamentalmente utiliza el catálogo de Iceberg. Las operaciones de lectura y escritura se realizan mediante el catálogo. De ahí que el primer paso consiste en instanciar un catálogo para interactuar con este.

## Configuración  del catálogo

Pyiceberg permite definir los valores de configuración del catálogo de Iceberg de tres formas:

- Mediante un archivo de configuración `.pyiceberg.yaml`.
- Mediante variables de ambiente.
- Al pasar los argumentos directamente vía CLI o la API de Python.

El archivo de configuración `.pyiceberg.yaml` puede ser almacenado ya sea en el directorio especificado por la variable de ambiente `PYICEBERG_HOME` (directorio home), o en el directorio de trabajo del proyecto. Este archivo contiene las credenciales y argumentos específicos al proveedor de catálogo que se esté utilizando. 

!!! note "**NOTA:_**"
    Es posible definir múltiples catálogos en el mismo archivo de configuración `.pyiceberg.yaml`. Por ejemplo, en el caso de catálogos Hive y REST:
    ```yaml
    catalog:
    hive:
        uri: thrift://127.0.0.1:9083
        s3.endpoint: http://127.0.0.1:9000
        s3.access-key-id: admin
        s3.secret-access-key: password
    rest:
        uri: https://rest-server:8181/
        warehouse: my-warehouse
    lakekeeper:
        type: rest
        uri: <lakekeeper-catalog-uri>
        warehouse: <lakekeeper-warehouse-name>
        credential: <client-id>:<client-secret>
        oauth2-server-uri: http://localhost:30080/realms/<keycloak-realm-name>/protocol/openid-connect/token
        scope: lakekeeper
    ```
    Estos catálogos pueden ser cargados en Pyiceberg por su nombre : `load_catalog(name="hive")`, `load_catalog(name="rest")` y `load_catalog(name="lakekeeper_catalog")`.


Para cambiar la ruta buscada para el archivo de configuración `.pyiceberg.yaml`, podemos sobreescribir la variable de ambiente `PYICEBERG_HOME`.

El siguiente bloque de código carga la configuración definida en el archivo `.pyiceberg.yaml` que se encuentra en la ruta del proyecto para instanciar el catálogo REST de Iceberg. Se asume que el catálogo a utilizar es `lakekeeper_catalog`.

```python
from pyiceberg.catalog import load_catalog
import os 

os.environ["PYICEBERG_HOME"] = os.getcwd()

catalog = load_catalog(name="lakekeeper")
```
Para mayor información sobre la configuración del catálogo, visita el [sitio](https://py.iceberg.apache.org/configuration/).

## Creación de namespaces

Podemos crear un namespace con la instrucción:

```python
catalog.create_namespace("docs_example")
```

Listamos los namespaces del catálogo: 

```python
catalog.list_namespaces()
```

Una vez creado el namespace, podemos actualizar sus propiedades :
```python
# Load namespace properties
properties = catalog.load_namespace_properties("docs_example")

# Update namespace properties with additions and removals.
catalog.update_namespace_properties("docs_example", removals={"remove-meee!"}, updates={"owner": "iceberg"})
```

Podemos eliminar el namespace con la siguiente instrucción:
```python
# Drop a namespace
catalog.drop_namespace("docs_example")
```


```python
from pyiceberg.catalog.rest import RestCatalog
import pandas as pd
import pyarrow.parquet as pq
import pyarrow as pa
import polars as pl 

from dotenv import load_dotenv
import os
load_dotenv()  # reads variables from a .env file and sets them in os.environ

CATALOG_URL = "https://iceberg.cepcan.org/catalog"
DEMO_WAREHOUSE = "cepcan"
CLIENT_ID_SECRET = os.getenv("ICEBERGR_REST_CREDENTIAL")
OAUTH2_SERVER_URI = os.getenv("ICEBERGR_REST_OAUTH2_SERVER_URI")
SCOPE = os.getenv("ICEBERGR_REST_SCOPE")

catalog = RestCatalog(
    name="cepcan",
    warehouse=DEMO_WAREHOUSE,
    uri=CATALOG_URL,
    credential=CLIENT_ID_SECRET,
    **{"oauth2-server-uri": OAUTH2_SERVER_URI, "scope": SCOPE}
)
```

```python
catalog.load_table(
    "pyiceberg_namespace.cdata"
).scan(
    "Municipio == '001 Abalá'"
).to_polars()
```