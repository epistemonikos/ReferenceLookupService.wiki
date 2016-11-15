Recibe un conjunto de identificadores (Pubmed ID, DOI, etc) y retorna las referencias asociadas a dicho ID.

###URL

`/api/v1/refs`

###Métodos:
`POST`

###Parámetros URL

####Opcionales:

* `doi=[string]` DOI.

* `pubmed=[integer]` Pubmed ID.

###Parámetros JSON

####Opcionales:

* `doi=[string]` DOI.

* `pubmed=[integer]` Pubmed ID.

Ejemplo:
```json
{
    "doi": "10.1053/Fj.gastro.2008.09.013",
    "pubmed": 20634481
}
```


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

###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/refs" -X POST -d '{"doi": "10.1053/Fj.gastro.2008.09.013","pubmed": 20634481}' -H 'Content-Type: application/json'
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
