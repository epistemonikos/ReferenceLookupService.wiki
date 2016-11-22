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
3. Descargar y activar RVM (Ruby Version Manager) para trabajar con múltiples entornos de Ruby:

    ```bash
    $ curl -sSL https://get.rvm.io | bash
    $ source "$HOME/.rvm/scripts/rvm"
    $ rvm reload
    $ rvm install ruby-2.3.1
    $ rvm use 2.3.1
    ```

4. Instalar la gema utilizada para la extracción de referencias desde archivos PDF:

    ```bash
    $ gem install pdf-reader -v 1.1.1
    $ gem install pdf-extract
    ```

5. Correr tests: `(venv)$ invoke test`

6. Ejecutar el servicio localmente:
    ```bash
    (venv)$ rq worker &
    (venv)$ python app_run.py
    ```

7. Para ejecutarlo de manera más robusta (no en modo de Testing), se puede utilizar `gunicorn`:
    ```bash
    (venv)$ rq worker &
    (venv)$ gunicorn --workers 3 --bind 0.0.0.0:5000 reflookup.wsgi:app --error-logfile errors.log --pid /tmp/gunicorn.pid
    ```

#Deploy

El deploy está configurado para ejecutarse automáticamente a través de [Travis CI](https://travis-ci.org/). Basta con hacer push a Master, y si los tests pasan, Travis automáticamente hará un deploy al servidor.