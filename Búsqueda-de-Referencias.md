**Búsqueda Integrada (CrossRef + Mendeley)**
----

Busca una referencia bibliográfica en CrossRef y Mendeley. Por defecto, retorna aquella que sea la más "correcta", pero acepta parámetros para buscar la mejor de cada servicio, o retorna todas las referencias encontradas.

* **URL**

  /api/v1/search

* **Métodos:**
  `GET` | `POST`

*  **Parámetros URL**

   **Obligatorios:**

   `ref=[string]` La referencia a buscar.

   **Opcionales:**

   `get_all=[boolean]` Retorna TODOS los resultados, sin filtrar.
   
   `get_both=[boolean]` Retorna el mejor resultado de cada uno de los servicios consultados.

* **Solicitud Exitosa:**

    En caso de éxito, el servidor retornará un código 200 y un JSON con el número de resultados y los resultados en el formato "estándar" de la API.

  * **Código:** 200 <br />
    **Contenido:**

    ```json
    {
        length: 1,
        result: [
            {
                abstract: "The purpose of this study ...",
                authors:
                [
                    ...
                ],
                type: "journal",
                publication_type:
                {
                    ...
                },
                source: "Mendeley",
                title: "Effects of whole-body cryotherapy (-110??C) on proprioception and indices of muscle damage",
                ids: {
                    ...
                }
            }
        ]
}
    ```
* **Solicitud Fallida**

    En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

  * **Código:** 400 BAD REQUEST <br />
    **Contenido:** `{"message": {"ref": "Missing required parameter in the post body or the query string"}}`

    En caso de que la búsqueda sea infructuosa, retorna 404:

  * **Código:** 404 NOT FOUND <br />
    **Contenido:** `{ "message": "No results found for query <query>."}`

* **Ejemplo:**
    ```bash
    $ curl "http://0.0.0.0:5001/api/v1/search?ref=rada%20gabriel" -v
    * Trying 0.0.0.0...
    * TCP_NODELAY set
    * Connected to 0.0.0.0 (127.0.0.1) port 5001 (#0)
    > GET /api/v1/search?ref=rada%20gabriel HTTP/1.1
    > Host: 0.0.0.0:5001
    > User-Agent: curl/7.51.0
    > Accept: */*
    >
    * HTTP 1.0, assume close after body
    < HTTP/1.0 200 OK
    < Content-Type: application/json
    < Content-Length: 1341
    < Server: Werkzeug/0.11.11 Python/3.5.2
    < Date: Wed, 09 Nov 2016 19:31:54 GMT
    <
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
    * Curl_http_done: called premature == 0
    * Closing connection 0
    ```

* **Notas:**
    -
