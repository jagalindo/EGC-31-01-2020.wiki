# Enunciado del ejercicio práctico de EGC para el turno de las 10:30. 
***
* Los alumnos que hayan decidido tener trabajar en la organización de las jornadas de peso solo deberán realizar las primeras 10 preguntas.
* Los alumnos que hayan decidido tener trabajar en la intermedio dentro de las jornadas de peso solo deberán realizar las primeras 20 preguntas.
* Los alumnos que hayan decidido tener exclusivamente asistir a las jornadas deberán realizar todas las preguntas.

## IMPORTANTE
* El(los) ejercicio(s) se podrá(n) realizar desde los ordenadores de los alumnos y desde los del aula de prácticas y se permite la consulta de contenidos externos. Realice los cambios en orden secuencial. 

* Cada pregunta incorrecta no solo no suma si no que resta una pregunta correcta. 

## Ejecicio A
1. "Se va a preparar un entorno de desarrollo y, entre otras cosas, se va a usar un entorno virtual de Python3 
para crear el entorno virtualizado de Python dentro de la carpeta decideDev, ¿cómo crea el entorno virtual asociado a ese directorio?"

|  Valor| Respuesta|
|--------|----|
| A  | virtualenv nombre_de_tu_entorno -p python3 |
| B  | virtualenv nombre_de_tu_entorno |
| C  | source nombre_entorno_virtual |
| D  | python3 -m venv nombre_entorno_virtual |

2. ¿Como crearía un fork desde la linea de comandos?

|  Valor| Respuesta|
|--------|----|
| A  | git fork |
| B  | git clone |
| C  | git reset --hard |
| D  | git push |
| E  | ninguna |

3. Dentro de la rama develop hay 1 solo commit (cb8d9a0) que deseamos traernos a la rama master, ¿qué orden de GIT ejecutaría para ello asumiendo que no vamos a encontrar conflictos?

|  Valor| Respuesta|
|--------|----|
| A  | git branch get 1cab297|
| B  | git fetch && git update |
| C  | git get from develop in 263cf29 |
| D  | git checkout master; git cherry-pick cb8d9a0|
| E  | git cherry-pick --continue|

4. Hay varias incidencias creadas. Indique cuales de ellas no siguen las buenas prácticas de una incidencia con mensaje bien formado. 

|  Valor| Respuesta|
|--------|----|
| A  | #1 |
| B  | #2 |
| C  | #3 |
| D  | #4 |

5. Identifique los commits que no siguen las buenas prácticas de entre los creados en el repositorio.

|  Valor| Respuesta|
|--------|----|
| A  | 3078fd3 |
| B  | 3080fd3 |
| C  | 18ba619 |
| D  | 302fc3c |

6. ¿Que linea deberíamos de cambiar para hacer que la imagen base de docker sea ubuntu 18.06? 

|  Valor| Respuesta|
|--------|----|
| A  | from python:alpine |
| B  | WORKDIR /app|
| C  | from ubuntu:alpine|

7. Hay 4 docker-compose*.yml, ¿cuáles mantienen el contenido de la base de datos aunque se cierre el contenedor?

|  Valor| Respuesta|
|--------|----|
| A  | docker-compose1.yml |
| B  | docker-compose2.yml|
| C  | docker-compose3.yml|
| D  | docker-compose4.yml|

8. Hay 4 ficheros .travis*.yml en la carpeta raíz, ¿cuáles de ellos permite lanzar las pruebas de decide en varias versiones de python?

|  Valor| Respuesta|
|--------|----|
| A  | .travis1.yml |
| B  | .travis2.yml|
| C  | .travis3.yml|
| D  | .travis4.yml|

9. Hay 4 ficheros .travis*.yml en la carpeta raíz, ¿cuál nos permite hacer análisis de cobertura de código?

|  Valor| Respuesta|
|--------|----|
| A  | .travis1.yml |
| B  | .travis2.yml|
| C  | .travis3.yml|
| D  | .travis4.yml|

10. ¿Cómo se puede lanzar un terminal (bash) en la aplicación desplegada en Heroku (especificando el nombre de la aplicación en la orden)?

|  Valor| Respuesta|
|--------|----|
| A  | heroku connect appname bash |
| B  | docker run -ti appname bash |
| C  | git:heroku appname bash |
| D  | git heroku appname bash|

11. En el repositorio hay 4 localsettings*.py en la carpeta decide, ¿cuáles son adecuados para ser usados en esta configuración local?

|  Valor| Respuesta|
|--------|----|
| A  | localsettings1.py |
| B  | localsettings2.py |
| C  | localsettings3.py |
| D  | localsettings4.py |


12. Como podemos eliminar todos los cambios en un repositorio local. 

|  Valor| Respuesta|
|--------|----|
| A  | git clone |
| B  | git reset |
| C  | git reset --hard |
| D  | git pick old |

13. ¿Como podemos actualizar las referencias de un repositorio git?

|  Valor| Respuesta|
|--------|----|
| A  | git clone |
| B  | git fetch |
| C  | git reset --hard |
| D  | git update-ref |

13. ¿Como podríamos implementar una plantilla para nuestro commits?

|  Valor| Respuesta|
|--------|----|
| A  | actualizando el fichero ~/.gitconfig |
| B  | actualizando ~/.gitignore |
| C  | con un fichero de texto plano |

14. ¿Cómo puede borrar todos los contenedores que ya hayan parado?

|  Valor| Respuesta|
|--------|----|
| A  | docker container rm -r all |
| B  | docker remove container -s |
| C  | docker container remove -s |
| D  | docker container prune |
| E  | ninguna |

15. Una vez levantado el docker-compose correctamente de decide, ¿cómo podemos lanzar las pruebas sobre el contenedor que  está corriendo?

|  Valor| Respuesta|
|--------|----|
| A  | docker-compose run test |
| B  | docker run -t test |
| C  | decide-docker test manage |
| D  | docker run -t ./manage.py test  |

17. Una vez dentro de la carpeta docker, ¿cómo podemos levantar decide sin bloquear el terminal?

|  Valor| Respuesta|
|--------|----|
| A  | docker-compose up |
| A  | docker-compose run |
| A  | docker-compose build |
| A  | ninguna |


18. Si estamos desarrollando nuevas vistas para decide. ¿Qué tecnología podemos usar?
19. Que fichero de travis permite executar las pruebas en las versiones 3.6 y 3.7 de python?
20. Qué orden permite lanzar un despliegue en Herku con el código actual de tu git local ya configurado para Heroku?
21. ¿Como podemos cambiar los permisos de acceso a un repositorio local?
22. Cambie ahora el Dockerfile eliminando la última línea (“ENTRYPOINT …”) y vuelva a construir la imagen, ¿cuál es la salida esperada al hace docker run dtmp echo “bye”?
23. ¿Como podemos montar el directorio $home/decide en la carpeta /opt del contenedor?
24. ¿Qué BASEURL es necesaria especificar para que decide funcione en Heroku?
24. Partiendo del docker-compose2.yml, ¿qué cambios hay que hacer para que los cambios que se hagan en la carpeta “decide” local tengan efecto en el contenedor sin tener que reiniciarlo?
25. ¿Cuál es el comportamiento esperado en Travis si se elimina el bloque “before_script” del los ficheros .travis.yml de decide?
27. Que cambios tendríamos que hacer en el docker compose para que decide usase MariaDB en vez de postgressql
28. ¿Que orden es necesaria para integrar travis y heroku?
29. Partiendo del fichero coverage.xml. Como podemos hacer que solo se de por buena una cobertura del 80% en travis
30. Que acciones podríamos seguir para evitar que decide de un error de timeout a la hora de votar en heroku

