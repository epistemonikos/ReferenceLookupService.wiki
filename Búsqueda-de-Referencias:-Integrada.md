Busca una referencia bibliográfica en CrossRef y Mendeley. Por defecto, retorna aquella que sea la más "correcta", pero acepta parámetros para buscar la mejor de cada servicio, o retorna todas las referencias encontradas.

###URL

`/api/v1/search`

###Métodos:
`GET` | `POST`

###Parámetros URL

####Obligatorios:

* `ref=[string]` La referencia a buscar.

####Opcionales:

* `get_all=[boolean]` Retorna TODOS los resultados, sin filtrar.

* `get_both=[boolean]` Retorna el mejor resultado de cada uno de los servicios consultados.

###Solicitud Exitosa

En caso de éxito, el servidor retornará un código 200 y un JSON con el número de resultados y los resultados en el formato "estándar" de la API.

**Código:** 200 <br />
**Contenido:**

```json
{
    "length": 1,
    "result": [
        {
            "abstract": null,
            "authors": [{ ... }],
            ...
        }
    ]
}

```
###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:** `{"message": {"ref": "Missing required parameter in the post body or the query string"}}`


En caso de que la búsqueda sea infructuosa, retorna 404:

**Código:** 404 NOT FOUND <br />
**Contenido:** `{ "message": "No results found for query <query>."}`

###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/search?ref=rada%20gabriel"
```

Respuesta:
```json
{
    "length": 1,
    "result": [
        {
            "abstract": null,
            "authors": [
                {
                    "family": "Montenegro",
                    "given": "Constanza"
                },
                {
                    "family": "Soto",
                    "given": "Claudio"
                },
                {
                    "family": "Rada",
                    "given": "Gabriel"
                }
            ],
            "ids": {
                "doi": "10.1002/14651858.cd010892",
                "embase": null,
                "pubmed": null,
                "scopus": null
            },
            "language": null,
            "publication_type": {
                "cited_medium": null,
                "issn": null,
                "issue": null,
                "pagination": null,
                "title": "Protocols",
                "volume": null,
                "year": 2013
            },
            "rating": {
                "authors": 0.3333333333333333,
                "title": 0.0,
                "total": 0.08333333333333333,
                "year": 0
            },
            "source": "CrossRef",
            "title": "Antiresorptive agents for the prevention of fractures after spinal cord injury",
            "type": "reference-entry"
        }
    ]
}
```

###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen ambos servicios remotos.
