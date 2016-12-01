Endpoint de búsqueda de referencias. Puede recibir cualquier número de referencias en texto plano; si es sólo una el endpoint trabaja de manera instantánea, y de otro modo se comporta de manera diferida.

###URL

`/api/v2/search`

###Métodos
`GET`

###Parámetros URL

####Obligatorios:

`q=[string]` La referencia en texto plano a buscar. La solicitud puede contener cualquier número de referencias, las cuales se agruparán internamente en una lista.

####Opcionales
\* notar que los parámetros opcionales sólo se toman en cuenta cuando la solicitud sólo contiene una referencia a resolver.

`cr_only=[boolean]` Indicador de que sólo se desea obtener el mejor resultado de CrossRef.
`md_only=[boolean]` Indicador de que sólo se desea obtener el mejor resultado de Mendeley.
`dont_choose=[boolean]` Indica al servicio que no debe seleccionar el mejor resultado entre los dos mejores de Crossref y Mendeley, sino que debe retornar ambos.

###Solicitud Exitosa

Dependiendo del número de referencias en la solicitud, el servidor retornará ya sea un código 200 junto con el resultado de la resolución (en el caso de una solicitud con sólo una referencia), o un código 202 junto con un identificador de un *job* a ser consultado por los resultados de la solicitud.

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

**Código:** 202 <br />
**Contenido:**

```json
{
    "job": "IjY4Zjc3NjRkLTY...",
    "submitted": "1970-01-01T00:00:00.000000+00:00"
}


```
###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:**
```json
{
    "message": {
        "length": "Missing required parameter in the JSON body"
    }
}
```
###Ejemplos

Solicitud Instantánea:
```bash
$ curl "http://0.0.0.0:5001/api/v2/search?q=gabriel%20olguin"
```

Respuesta:
```json
{
  "length": 1,
  "result": [
    {
      "abstract": "This dissertation ...",
      "authors": [
        {
          "family": "Olguin",
          "given": "Gabriel"
        }
      ],
      "ids": {
        "doi": null,
        "embase": null,
        "pubmed": null,
        "scopus": "2-s2.0-18844413055"
      },
      "language": null,
      "publication_type": {
        "cited_medium": null,
        "issn": "0346718X",
        "issue": null,
        "pagination": null,
        "title": "Doktorsavhandlingar vid Chalmers Tekniska Hogskola",
        "volume": null,
        "year": 2005
      },
      "rating": {
        "authors": 0.5,
        "title": 0.07142857142857142,
        "total": 0.17142857142857143,
        "year": 0
      },
      "source": "Mendeley",
      "title": "Voltage dip (Sag) estimation in power systems based on stochastic assessment and optimal monitoring",
      "type": "journal"
    }
  ]
}
```


Solicitud Diferida:
```bash
$ curl "http://0.0.0.0:5001/api/v2/search?q=jeremy%20barbay&q=gabriel%20olguin"
```

Respuesta:
```json
{
    "job": "IjY4Zjc3NjRkLTY5NDUtNDc3ZS04NDY3LWZjODI2NjliNDhkMSI.YBHo2c3CATDsz65SAzeNa_MhUIo",
    "submitted": "2016-11-09T20:55:15.584863+00:00"
}
```



###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen ambos servicios remotos.
