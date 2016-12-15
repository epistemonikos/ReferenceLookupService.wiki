La versión 2 de la API (es decir, todos los endpoints con el prefijo `/api/v2`) utiliza un sistema simple de autentificación basado en tokens para acceder a los recursos.

## Crear usuarios:

La creación de usuarios sólo puede hacerse de manera manual en el servidor mismo.

1. Conectarse remotamente al servidor mediante SSH: `ssh <ip_servidor>`
2. Cambiar el directorio activo al del servidor y activar el entorno virtual de Python. Por defecto, Travis hace deploy a `/tmp/www_reflookup`:
   
   ```bash
   cd /tmp/www_reflookup
   source ./venv/bin/activate
   ```
3. Crear un usuario utilizando el script de manejo de la BDD (anotar el token en algún lugar seguro):
   
   ```bash
   python db_manage.py new_user --email "foo@bar.baz" --password "sam<3chechi" --scope 1  
   Done!
   Access token for foo@bar.baz: eyJjbGllbnQiOjEsInR5cGUiOiJhY2Nlc3NfdG9rZW4iLCJzY29wZSI6MX0.CzRakg.uXSDmGhkogL6JWyHTWd-OKvlk10
   ```
4. En caso de necesitarse, se puede crear un nuevo token para un usuario existente:
   
   ```bash
   python db_manage.py renew_access_token --email "foo@bar.baz" --password "sam<3chechi"
   Access token for foo@bar.baz: eyJzY29wZSI6MSwiY2xpZW50IjoxLCJ0eXBlIjoiYWNjZXNzX3Rva2VuIn0.CzRbBg.BxU4VeGDBmRW846zrxxhAcgFZqM
   ```
## Acceder a recursos protegidos:

Para acceder a los recursos protegidos, deberá incluirse el header `Authorization: Bearer <access_token>`. **OJO:** El header debe ir formateado tal cual se especifica, con el keyword 'Bearer', de lo contrario el servidor no aceptará la autentificación aunque el token esté correcto.