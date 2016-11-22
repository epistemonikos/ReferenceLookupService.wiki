Endpoint designado a la extracción de referencias contenidos en el cuerpo de un documento PDF.

###URL

`/api/v1/refs/pdf`

###Métodos:
`GET\POST`

###Parámetros

* `pdf_file=[file]` Archivo pdf a extraer referencias.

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

El formato del resultado en el *job* es el de un diccionario JSON con una llave por cada uno de los identificadores proporcionados en la solicitud. Los valores asociados a dichas llaves dependerán del resultado de la búsqueda -- en caso de encontrar algún error, el valor será un diccionario con una llave `error` y una descripción del problema. Por otro lado, en caso de un resultado positivo, dicho valor será una lista de las referencias en formato JSON estándar.
Por ejemplo:

```json
{
      "doi": {
        "error": "404 - No references found for DOI 10.1053/Fj.gastro.2008.09.013"
      },
      "pubmed": [
        {
          "abstract": null,
          "authors": [],
          ...
        }
      ]
}
```

Todo esto va dentro de la llave `result` del JSON de respuesta de [la consulta al estado del *job* diferido.](https://github.com/epistemonikos/ReferenceLookupService/wiki/Consultar-Trabajos-Diferidos#solicitud-exitosa)

###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/refs/pdf" -X POST -F "pdf_file=@/path_to_file/example.pdf"
```

Respuesta:
```json
{
  "job": "ImRiZDYyNDExLTQzOWEtNDYxNy1hOGYxLWIxMDZiYmNkYjIwYyI.T8gkpANvFaiJd9kpCI1mSk4AD8w",
  "submitted": "2016-11-15T17:05:47.334962+00:00"
}
```

###Notas

El servicio puede retornar más mensajes de error que los detallados, sin embargo éstos sólo aparecerán en el caso de que fallen ambos servicios remotos.