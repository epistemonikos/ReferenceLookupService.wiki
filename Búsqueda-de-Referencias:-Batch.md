Busca un conjunto de referencias utilizando la búsqueda integrada, y retorna el "mejor" resultado para cada una de ellas DE MANERA DIFERIDA. Es decir, los resultados no son inmediatos, sino que retorna un identificador de un *job* que luego puede ser consultado (ver [[Consultar trabajos diferidos|Consultar Trabajos Diferidos]])

###URL

`/api/v1/search/batch`

###Métodos
`POST`

###Parámetros JSON

Este endpoint recibe un JSON con un elemento "refs" con una lista de referencias a buscar, y un elemento "length" que indica el largo de dicha lista:

```json
{
    "length": 1,
    "refs":[
        "gabriel rada"
    ]
}
```

###Solicitud Exitosa

En caso de éxito, el servidor retornará un código 202 y un JSON con la información del *job* creado. El estado de éste puede ser consultado en el endpoint asignado.

El formato de los resultados en el *job* es el de una lista de JSON estándar.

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
###Ejemplo

Solicitud:
```bash
$ curl "http://0.0.0.0:5001/api/v1/search/batch" -X POST -d '{"length":1, "refs":["gabriel rada"]}' -H 'Content-Type: application/json'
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
