Consulta el estado de algún trabajo diferido creado por algún endpoint.

###URL

`/api/v1/job`

###Métodos:
`GET`

###Parámetros URL

####Obligatorios:

* `id=[string]` Job a consultar.

###Solicitud Exitosa

En caso de que el job esté listo, el servidor retornará un código 200 junto a los resultados del job. En caso de que el job exista, pero no esté completado, retornará un código 202. El formato del resultado dependerá del job específico (consultar la página de la Wiki asociada al endpoint que creó el job).

**Código:** 200 <br />
**Contenido:**

```json
{
    "done": true,
    "length": 1,
    "result": [
        {
            "abstract": "...",
            "authors": [],
            ...
        }
    ],
    "result_ttl": 300,
    "timestamp": "1970-01-01T00:00:00"
}
```

**Código:** 202 <br />
**Contenido:**

```json
{
    "done": false,
    "length": 0,
    "result": [],
    "result_ttl": 300,
    "timestamp": null
}
```
###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, o que la id proporcionada no sea correcta, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:** `{"message": {"id": "Missing required parameter in the post body or the query string"}}`


En caso de que la id sea correcta pero el job no se encuentre, retorna 404:

**Código:** 404 NOT FOUND <br />
**Contenido:** `{ "message": "No such job, or job discarded on TTL timeout."}`

###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/job?id=IjY4Zjc3NjRkLTY5NDUtNDc3ZS04NDY3LWZjODI2NjliNDhkMSI.YBHo2c3CATDsz65SAzeNa_MhUIo"
```

Respuesta:
```json
{
    "done": true,
    "length": 1,
    "result": [
        {
            "abstract": "Rada G. Medidas de frecuencia en Epidemiolog\u00eda. Chile: 2007. [en l\u00ednea] Accesado el 08 de septiembre de 2013. Disponible en: http://escuela.med.puc.cl/Recursos/recepidem/insIntrod9b.htm",
            "authors": [
                {
                    "family": "Rada",
                    "given": "Gabriel"
                }
            ],
            "ids": {
                "doi": null,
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
                "title": "El Epicentro",
                "volume": null,
                "year": 2007
            },
            "rating": {
                "authors": 0.5,
                "title": 0.0,
                "total": 0.125,
                "year": 0
            },
            "source": "Mendeley",
            "title": "Medidas de frecuencia en Epidemiolog\u00eda",
            "type": "journal"
        }
    ],
    "result_ttl": 300,
    "timestamp": "2016-11-09T20:55:18"
}
```

###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen ambos servicios remotos.
