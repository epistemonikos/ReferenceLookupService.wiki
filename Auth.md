La versión 2 de la API (es decir, todos los endpoints con el prefijo `/api/v2`) utiliza un sistema simple de autentificación basado en tokens para acceder a los recursos.

## Crear usuarios:

La creación de usuarios sólo puede hacerse de manera manual en el servidor mismo.

1. Conectarse remotamente al servidor mediante SSH: `ssh <ip_servidor>`
2. Cambiar el directorio activo al del servidor y activar el entorno virtual de Python. Por defecto, Travis hace deploy a `/tmp/www_reflookup`:
```bash
cd /tmp/www_reflookup
source ./venv/bin/activate
```
3. Ejecutar el script interactivo de manejo de la base de datos y seleccionar la opción `(A)dd a new client.` (también se puede ejecutar directamente la rutina de creación de usuario mediante `python db_manage.py new_user`):
```bash
python db_manage.py interactive

Choose an option:
- (C)reate database.
- (D)elete database.
- (A)dd a new client.
- (E)xit

Enter your choice: [E]: a
```
4. Ingresar los datos solicitados:
```bash
Email: foo@bar.baz
Password: FooBar
```

## Proceso de autentificación:

Cada cliente debe manejar siempre dos tokens, un token de acceso y uno de renovación de credenciales. Ambos tienen cierto tiempo de validez antes de caducar:
1. El token de acceso tiene por defecto un tiempo de vida de 300 segundos. Al caducar, debe utilizarse junto con el token de renovación para obtener un par nuevo.
2. El token de renovación tienen por defecto un tiempo de vida de 24 horas. Al caducar, el cliente deberá iniciar sesión nuevamente y obtener un par nuevo.

## Acceder a recursos protegidos:

Para acceder a los recursos protegidos, deberá incluirse el header `Authorization: Bearer <access_token>`. **OJO:** El header debe ir formateado tal cual se especifica, con el keyword 'Bearer', de lo contrario el servidor no aceptará la autentificación aunque el token esté correcto.

##  Inicio de sesión:

###URL

`/api/v2/login`

###Métodos
`POST`

###Parámetros URL/JSON
####Obligatorios
`email=[string]` Email

`password=[string]` Contraseña

###Solicitud Exitosa

La respuesta a una solicitud exitosa incluye ambos tokens y la información de tiempo de vida del token de acceso.

**Código:** 200 <br />
**Contenido:**

```json
{

    "access_token": "lorenipsumdolor...",
    "refresh_token": "lorenipsumdolor...",
    "token_ttl": 300
}
```

###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:**
```json
{
    "message": {
        "password": "Missing required parameter in the JSON body"
    }
}
```

Por otro lado, en caso de fallar la autentificación, se retorna un código 401 UNAUTHORIZED.

**Código:** 401 UNAUTHORIZED <br />
**Contenido:** -

###Ejemplo:

```bash
curl -X POST "http://0.0.0.0:5001/api/v2/login?email=foo@bar.baz&password=FooBar"
```

Respuesta:
```json
{
    "access_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MzE2ODY1MjI5MSwic2NvcGUiOjEsInR5cGUiOiJhY2Nlc3NfdG9rZW4ifQ.CzHR1A.VvpHrwusCfGi1t7T71bu5yP24jc",
    "refresh_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MzE2ODY1MjI5MSwidHlwZSI6InJlZnJlc2hfdG9rZW4ifQ.CzHR1A.SIX43dFRJk_gAj7VV5dy2rAb6i4",
    "token_ttl": 300
}
```

## Renovación de tokens

###URL

`/api/v2/renew_access`

###Métodos
`POST`

###Parámetros URL/JSON
####Obligatorios
`access_token=[string]` El token de acceso caducado.

`refresh_token=[string]` El token de renovación respectivo.

###Solicitud Exitosa

La respuesta a una solicitud exitosa incluye ambos tokens y la información de tiempo de vida del token de acceso.

**Código:** 200 <br />
**Contenido:**

```json
{

    "access_token": "lorenipsumdolor...",
    "refresh_token": "lorenipsumdolor...",
    "token_ttl": 300
}
```

###Solicitud Fallida

En caso de no incluir un parámetro obligatorio, el servidor responde con un mensaje de error:

**Código:** 400 BAD REQUEST <br />
**Contenido:**
```json
{
    "message": {
        "access_token": "Missing required parameter in the JSON body"
    }
}
```

Por otro lado, en caso de fallar la autentificación, se retorna un código 401 UNAUTHORIZED.

**Código:** 401 UNAUTHORIZED <br />
**Contenido:** -

###Ejemplo:

```bash
curl -X POST "http://0.0.0.0:5001/api/v2/renew_access" -d '{"access_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MzE2ODY1MjI5MSwic2NvcGUiOjEsInR5cGUiOiJhY2Nlc3NfdG9rZW4ifQ.CzHR1A.VvpHrwusCfGi1t7T71bu5yP24jc","refresh_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MzE2ODY1MjI5MSwidHlwZSI6InJlZnJlc2hfdG9rZW4ifQ.CzHR1A.SIX43dFRJk_gAj7VV5dy2rAb6i4"}' -H 'Content-Type: application/json'
```

Respuesta:
```json
{
    "access_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MTczMTE2NTAxNCwic2NvcGUiOjEsInR5cGUiOiJhY2Nlc3NfdG9rZW4ifQ.CzHT3A.Wli8c9nuL9ExFlqwvG4JrTtP2XE",
    "refresh_token": "eyJjbGllbnQiOjEsInNlcmlhbCI6MTczMTE2NTAxNCwidHlwZSI6InJlZnJlc2hfdG9rZW4ifQ.CzHT3A.Bo2Tg_1_GUT3Cb4wWSD3pex7MA0",
    "token_ttl": 300
}
```
