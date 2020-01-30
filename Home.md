# Enunciado del ejercicio práctico de EGC. 
***
* Los alumnos que hayan decidido trabajar en la organización de las jornadas solo deberán realizar las primeras 10 preguntas.
* Los alumnos que hayan decidido tener trabajar en la intermedio dentro de las jornadas solo deberán realizar las primeras 20 preguntas.
* Los alumnos que hayan decidido tener exclusivamente asistir a las jornadas deberán realizar todas las preguntas.

## IMPORTANTE
* El(los) ejercicio(s) se podrá(n) realizar desde los ordenadores de los alumnos y desde los del aula de prácticas y se permite la consulta de contenidos externos. Realice los cambios en orden secuencial. 

* Cada pregunta incorrecta no solo no suma si no que resta una pregunta correcta. 

* Cada pregunta puede tener de 1 a n respuestas correctas. Si no se desea contestar una pregunta, déjese en blanco. 

## Ejercicio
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
| D  | heroku run -a $(HerokuAppName) bash|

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

14. ¿Como podríamos implementar una plantilla para nuestro commits?

|  Valor| Respuesta|
|--------|----|
| A  | actualizando el fichero ~/.gitconfig |
| B  | actualizando ~/.gitignore |
| C  | con un fichero de texto plano |

15. ¿Cómo puede borrar todos los contenedores que ya hayan parado?

|  Valor| Respuesta|
|--------|----|
| A  | docker container rm -r all |
| B  | docker remove container -s |
| C  | docker container remove -s |
| D  | docker container prune |
| E  | ninguna |

16. Una vez levantado el docker-compose correctamente de decide, ¿cómo podemos lanzar las pruebas sobre el contenedor que  está corriendo?

|  Valor| Respuesta|
|--------|----|
| A  | docker-compose run test |
| B  | docker run -t test |
| C  | decide-docker test manage |
| D  | docker exec ./manage.py test  |

17. Una vez dentro de la carpeta docker, ¿cómo podemos levantar decide sin bloquear el terminal?

|  Valor| Respuesta|
|--------|----|
| A  | docker-compose up |
| B  | docker-compose run |
| C  | docker-compose build |
| D  | ninguna |

18. Si estamos desarrollando nuevas vistas para decide. ¿Qué tecnología podemos usar?

|  Valor| Respuesta|
|--------|----|
| A  | selenium |
| B  | flask |
| C  | coverage.xml |
| D  | unittest |

19. Que fichero de travis permite ejecutar las pruebas en las versiones 3.6 y 3.3 de python?

|  Valor| Respuesta|
|--------|----|
| A  | .travis1.yml |
| B  | .travis2.yml  |
| C  | .travis3.yml  |
| D  | .travis4.yml  |

20. Qué orden permite lanzar un despliegue en Heroku con el código actual de tu git local ya configurado para Heroku?

|  Valor| Respuesta|
|--------|----|
| A  | git push heroku master|
| B  | heroku run|
| C  | heroku run git|
| D | ninguna |

21. ¿Como podemos cambiar los permisos de acceso a un repositorio local?

|  Valor| Respuesta|
|--------|----|
| A  | git chmod |
| B  | chmod XYZ ruta_al_repo  |
| C  | forkeandolo  |
| D  | depende del sistema de archivos  |


22. Cambie ahora el Dockerfile1 eliminando la última línea (“ENTRYPOINT …”) y vuelva a construir la imagen usandolo, ¿cuál es la salida esperada al hace docker run dtmp echo “bye”?

|  Valor| Respuesta|
|--------|----|
| A  |hello bye |
| B  |hello|
| C  | bye|
| D  | ninguna|

23. ¿Como podemos montar el directorio $home/decide en la carpeta /opt del contenedor?

|  Valor| Respuesta|
|--------|----|
| A  |docker -v $home/decide:/opt|
| B  |docker -v /opt:$home/decide|
| C  |docker -p $home/decide:/opt|
| D  |docker -p /opt:$home/decide|

24. ¿Qué BASEURL es necesaria especificar en el localsettgins para que decide funcione en Heroku?

|  Valor| Respuesta|
|--------|----|
| A  |ninguna|
| B  |la de la app que he creado con heroku create|
| C  |localhost|

25. Partiendo del docker-compose2.yml, ¿qué cambios hay que hacer para que los cambios que se hagan en la carpeta “decide” local tengan efecto en el contenedor sin tener que reiniciarlo?

|  Valor| Respuesta|
|--------|----|
| A  |En el servicio “web”, añadir un volumen “$PWD/..:/app”|
| B  |En el servicio “web”, cambiar el “build” a “../”|
| C  |En los volúmenes, añadir un volumen “código” con “name: decide_code”|
| D  |En el servicio “web”, cambiar la imagen a “../decide”|

26. ¿Cuál es el comportamiento esperado en Travis si se elimina el bloque “before_script” del los ficheros .travis.yml de decide?

|  Valor| Respuesta|
|--------|----|
| A  |Fallará al instalar requisitos |
| B  |Fallará al correr las pruebas |
| C  |Ninguna diferencia |
| D  |Falla al no entender el .travis.yml |
 
27. Que cambios tendríamos que hacer en el docker compose para que decide usase MariaDB en vez de postgressql

|  Valor| Respuesta|
|--------|----|
| A  | especificar la imagen de la base de datos |
| B  | modificar el localsettings para que usara MariaDB|
| C  | no se puede, ya que no hay drivers de Mariadb para django |

28. ¿Cómo podemos integrar travis y heroku?

|  Valor| Respuesta|
|--------|----|
| A  | añadiendo la api key de heroku en travis |
| B  | travis encrypt $(heroku auth:token) --add deploy.api_key |
| C  | añadiento la api key de travis a heroku |
| D  | ninguna |

29. Partiendo del fichero coverage.xml. Como podemos hacer que solo se de por buena una cobertura del 80% en travis

|  Valor| Respuesta|
|--------|----|
| A  | directamente en codacy podemos configurar la cobertura que aceptamos |
| B  | ninguna |
| C  | analizando el fichero coverage.xml  |
| D  | con la herramienta sed de unix sobre el coverage.xml |


30. Que acciones podríamos seguir para evitar que decide de un error de timeout a la hora de votar en heroku

|  Valor| Respuesta|
|--------|----|
| A  | aumentar la potencia de la máquina remota |
| B  | implementar elgamal con 64 bits |
| C  | implementar otro sistema de cifrado menos costoso computacionalmente  |
| D  | aumentar el tiempo de espera de la cabecera http  |
