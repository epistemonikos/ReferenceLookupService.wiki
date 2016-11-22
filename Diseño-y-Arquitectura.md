Comentarios y guías generales sobre el diseño del código.

##Librerías Utilizadas
El servicio utiliza una serie de librerías de python:

```
flask
flask-wtf
requests
flask-restful
gunicorn
stop-words
unidecode
bs4
rq
redis
invoke
```

## Estructura general del código

En su base, el servicio está construído sobre Flask, utilizando Flask-Restful para abstraer los endpoints como Recursos REST; cada "recurso" está contenido en una subcarpeta propia, y sus endpoints en un archivo `views.py` contenido en dicha carpeta. Cabe destacar que tratamos de no extender directamente de `flask_restful.Resource`, sino de alguna de las tres extensiones de dicha clase declaradas en `reflookup.utils.restful.utils`:

1. `EncodingResource`: simple extensión que agrega la funcionalidad de codificar la respuesta del servidor en Base64 al recibir el header `Accept-Encoding: base64` en la solicitud.
2. `ExtResource`: utilizado para los endpoints de búsqueda, agrega PubMedID's a las respuestas.
3. `DeferredResource`: Utilizado para crear endpoints con resultados diferidos. Contiene métodos para facilitar la creación y verificación de jobs.