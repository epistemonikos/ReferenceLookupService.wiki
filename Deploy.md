El deploy del sistema está automatizado mediante Travis CI. Tan pronto pasan los tests en Master (sólo hace deploy de master!) Travis ejecuta (archivos `travis_deploy/deploy.sh` y `travis_deploy/remote_commands_deploy.sh`):

1. Empaqueta el estado actual del servicio en un .tar.gz
2. Mediante scp, copia el archivo a `/tmp` en el servidor.
3. Elimina la versión antigua.
4. Extrae el .tar.gz
5. Activa un virtualenv e instala todas las dependencias.
6. Activa las variables de entorno.
7. Si la base de datos no existe, la crea.
8. Reinicia el worker de RQ y reinicia Gunicorn.

Para hacer esto, Travis cuenta con una llave privada reconocida por el servidor, la cual se encuentra en un archivo cifrado `secure.tar.enc`, el cual es descifrado por Travis previo a ejecutar los tests. Este archivo además contiene las variables de entorno (archivo `.env`). Una copia de estos archivos existe en la carpeta del usuario `ubuntu` en el servidor.

**OJO:** En el caso de querer efectuar cualquier cambio a ya sea la llave privada o el archivo de variables de entorno, debe reempaquetarse todo en un archivo `secure.tar` nuevo, y cifrarse con el cliente de Travis (https://docs.travis-ci.com/user/encrypting-files/). SE DEBE TENER MUCHO CUIDADO DE NO INCLUIR LA LLAVE PRIVADA NI EL ARCHIVO `.env` EN NINGÚN COMMIT; sólo debe incluirse el archivo cifrado `secure.tar.enc`.