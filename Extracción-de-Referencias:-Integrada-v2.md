Recibe un conjunto de identificadores (Pubmed ID, DOI, etc) y retorna las referencias asociadas a cada uno de esos IDs.

###URL

`/api/v2/extract`

###Métodos:
`GET`

###Parámetros URL

####Opcionales:

* `url=[string]` URL

* `doi=[string]` DOI.

* `pmids=[integer]` Pubmed ID.

Ejemplo:

`https://refsolver.epistemonikos.org/api/v2/extract?doi=32424.32344?doi=34234?doi=sdf.23123?pmids=26732156`

Esto trata los identificadores la búsqueda como una lista:

`dois = ['32424.32344', '34234', 'sdf.23123']
 pubmedids = [26732156]`


###Solicitud Exitosa

En caso de éxito, el servidor retornará un código 202 y un JSON con la información del *job* creado. El estado de éste puede ser consultado en el endpoint asignado.

**Código:** 202 <br />
**Contenido:**

```json
{
    "job": "IjY4Zjc3NjRkLTY...",
    "submitted": "1970-01-01T00:00:00.000000+00:00"
}
```

El formato del resultado en el *job* es el de un diccionario JSON con una lista de referencias obtenidas por cada uno de los identificadores proporcionados en la solicitud. Los valores asociados a dichas referencias dependerán del resultado de la búsqueda -- en caso de encontrar algún error, el valor será un error y una descripción del problema. Por otro lado, en caso de un resultado positivo, dicho valor será una lista de las referencias en formato JSON estándar.
Por ejemplo:

```json
{
        "<id_1>": [ "<list of references>" ],
        "<id_2>": [ "<list of references>" ],
        "..."
    }
```

Todo esto va dentro de la llave `result` del JSON de respuesta de [la consulta al estado del *job* diferido.](https://github.com/epistemonikos/ReferenceLookupService/wiki/Consultar-Trabajos-Diferidos#solicitud-exitosa)


###Solicitud Fallida

En caso de no incluir ningún parámetro, el servicio retornará un código 400 Bad Request con la información del error.

**Código:** 400 BAD REQUEST <br />
**Contenido:**
```json
{
    "message": "Please provide at least one identifier (DOI/PMID/URL) to extract references from."
}
```


###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v2/extract" -X POST -d "doi=32424.32344?doi=34234?doi=sdf.23123?pmids=26732156"
```

Respuesta:
```json
{
  "job": "ImRiZDYyNDExLTQzOWEtNDYxNy1hOGYxLWIxMDZiYmNkYjIwYyI.T8gkpANvFaiJd9kpCI1mSk4AD8w",
  "submitted": "2016-11-15T17:05:47.334962+00:00"
}
```

###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen los servicios remotos.