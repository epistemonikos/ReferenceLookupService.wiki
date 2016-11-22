#Librerías Utilizadas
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

En su base, el servicio está construído sobre Flask, utilizando Flask-Restful para abstraer los endpoints como Recursos REST; cada "recurso" está contenido en una subcarpeta propia, y sus endpoints en un archivo `views.py` contenido en dicha carpeta.