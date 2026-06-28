# Despliegue a producción - Docker compose
Universidad Europea\
Despliegue a producción\
Quinto ejercicio entregable\
Gonzalo Martínez Iáñez

Para ver el README.md de la entrega anterior consultar el commmit e9ffac954d862485cb253e26c15b6fe3dd3ddfe1 https://github.com/GonzaloMartinezIanez/unidad5-clinica-django/blob/e9ffac954d862485cb253e26c15b6fe3dd3ddfe1/README.md

## Memoria
En este ejercicio se pide crear un docker-compose.yml que encapsule una base de datos MySQL y que escuche en el puerto 3366. De esta forma, no habrá que hacer una instalación completa en la máquina y la configuración es mucho más simple. Asímismo, se pueden instalar múltiples contenedores de MySQL y que estos no compartan nada de información, lo que puede ayudar a la seguridad.

En primer lugar hay que elegir qué imagen descargar de docker, en este caso se ha elegidor mysql:8.0 (https://hub.docker.com/_/mysql) siguiendo el ejemplo de la presentación de teoría. Se podría haber escogido otra versión distintas. A continuación hay que elegir el nombre del contendor y la política de reinicio. Para el puerto hay que definir el de la máquina y el puerto interno del contenedor. En este caso 3366 para la máquina y el contenedor escucha en el 3306 que es el predeterminado de MySQL. Adicionalmente, se puede crear una contraseña de admnistrador que se carga a partir de un fichero .env. También se puede dar nombre a la base de datos (compose-db). Hay otros atributos que se pueden definir en este paso como crear nuevos usuarios.

Para que la información se conserve entre reinicios hay que crear un volumen. Esto será un directorio que comparten tanto la máquina local como el contendor y que guardará la información con la configuración y datos de la base de datos. En este caso, se creará una carpeta llamada "mysql-data" en la raíz del proyecto y el contenedor lo montará como un volumen externo y lo usará.

Finalmente se hace test lanzando "pings" a la base de datos para comprobar que funciona correctamente. Si los pings no llegan quiere decir que ha sucedido un error en la instalación.

### Instalación y prueba
En primer lugar hay que descargar los ficheros docker-compose.yml y .env-example. A este último hay que cambiarle el nombre a .env y elegir una nueva contraseña para el usuario root. Para crear y lanzar la base de datos hay que usar el comando:

```cmd
docker compose up --build -d
```


![Crear y lanzar el contendor con MySQL](./img/build.png)

Si no se ha producido ningún error, la base de datos estará funcionando y escuchando en el puerto 3366. Para probar la base de datos he usado MySQL Workbench. Primero hay que crear una nueva conexión, dar un nombre, asignar la ip 127.0.0.1 en "hostname", el puerto 3366, usuario "root" porque no se ha creado otro distintos y la contraseña que se ha elegido en el fichero .env.

![Prueba de la base de datos](./img/workbench.png)

Una vez dentro de la conexión, se puede usar la base de datos de forma normal. Para probar he creado una tabla de ejemplo y cargado algunos valores.

![Acceder a la base de datos del contenedor](./img/Datos.png)

Para comprobar que la información persiste entre reinicios, he apagado el contenedor desde Docker Desktop y al iniciar de nuevo siguen los mismos datos. La información persistirá incluso si se elimina el conteneder o la imagen y se vuelve a instalar en el futuro, ya que la información reside en el fichero ./mysql-data.

## Conclusión
Docker compose es una herramienta muy potente que permite desplegar sistemas complejos mucho más rápido y eficazmente. Este ejercicio es un ejemplo muy simple, pero para el ejemplo de la aplicación de django con MySQL, lo ideal sería crear distintos servicios para levantar una base de datos, cargar los esquemas de Django y luego levantar la API de Django. Además, se pueden crear comprobaciones que determinen si se está creando correctamente cada apartado individualmente y la comunicación entre todos es correcta.