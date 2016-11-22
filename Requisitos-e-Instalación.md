#Requisitos

* [Python 3.5+](https://www.python.org/)
* [Virtualenv](https://virtualenv.pypa.io/en/stable/)
* [Ruby 2.3.1+](https://www.ruby-lang.org/en/)
* [Redis](http://redis.io/)

![Powered by Python](https://www.python.org/static/community_logos/python-powered-w-200x80.png)

#Instalación local para desarrollo
0. Clonar el repositorio: `git clone git@github.com:epistemonikos/ReferenceLookupService.git`
1. Crear y activar el entorno virtual: 

    ```bash
    $ cd ReferenceLookupService
    $ virtualenv --python=python3.5 ./venv
    $ . venv/bin/activate
    ```

2. Instalar librerías de Python: `(venv)$ pip install -r requirements.txt`
