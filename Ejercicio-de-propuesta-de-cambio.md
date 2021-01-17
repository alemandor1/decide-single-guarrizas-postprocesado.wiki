El cambio que proponemos es el siguiente: 
Crear un nuevo tipo de votación en el módulo de **postprocesado**, _HAGENBACH_, repartiendo el número de escaños usando la cuota de **Hagenbach-Bischoff** _(total de votos válidos / (número de escaños a repartir + 1))_. Esta cuota consiste en establecer un número de votos requeridos para obtener un escaño. Para cada opción se divide los votos de esta entre la cuota, asignando como número de escaños el suelo del resultado obtenido.

Pasos a seguir para realizar el cambio:

1. Crear las incidencias (incremento y pruebas) en el tablero de ZenHub, introducir el título, una descripción (si procede) y asignarles las etiquetas, personas encargadas, estimación y milestone.

2. Pasar la incidencia de incremento a _IN PROGRESS_.

3. Arrancar la máquina virtual, entrar en el entorno virtual y acceder a la carpeta del repositorio. Existen dos casos posibles:

>  En caso de no tener la carpeta del repositorio, ejecutar dentro de la carpeta compartida: _git clone URL_REPOSITORIO_GIT_.

>  En caso de tenerla, hay que actualizarlo a la última versión ejecutando el comando: _git pull_.

4. Crear una rama y cambiar a ella a partir de la rama principal, ejecutando el comando: _git checkout -b RAMA_NUEVA master_.

5. Implementar el incremento definido anteriormente en _views.py_ del módulo _postproc_.

6. Realizar una subida a la rama creada con el cambio, usando los siguientes comandos: 

> _git add ._ 

> _git commit -am "MENSAJE"_

> _git push_ e introducir credenciales

7. Pasar la incidencia de incremento a _CLOSED_ y la incidencia de la prueba a _IN PROGRESS_.

8. Implementar una prueba del incremento definido anteriormente, en _tests.py_ del módulo _postproc_.

9. Ejecutar las pruebas del módulo postproc usando el siguiente comando dentro de la carpeta _decide_: _python3 ./manage.py test postproc --exe_

10. Realizar una subida a la rama creada con el cambio, usando los siguientes comandos: 

> _git add ._ 

> _git commit -am "MENSAJE"_

> _git push_ e introducir credenciales

11. Añadir la selección del tipo de votación en el archivo _models.py_ del módulo _voting_.

12. Añadir la llamada al método creado en el archivo _views.py_ del módulo _postproc_.

13. Realizar una subida a la rama creada con el cambio, usando los siguientes comandos: 

> _git add ._ 

> _git commit -am "MENSAJE"_

> _git push_ e introducir credenciales

14. Comprobar que _Travis_ se ha ejecutado correctamente (passed) en la rama creada anteriormente y los parámetros de _Codacy_ cumplen con los [estándares de calidad](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/wiki/Gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua#indicadores-de-calidad) definidos. Existen dos opciones:

> Se ejecuta correctamente y sigue los parámetros de calidad: Se pasa al siguiente paso.

> No se ejecuta correctamente o no sigue los parámetros de calidad: Se sigue la [gestión de incidencias](https://github.com/alemandor1/decide-single-guarrizas-postprocesado/wiki/Gesti%C3%B3n-de-incidencias) para solucionarlo.

15. Realizar un merge a la rama principal (master), usando los siguientes comandos:

> _git checkout master_      **->** Cambia a la rama principal (master)

>  _git merge --no-ff RAMA_NUEVA_       **->** Añade los cambios implementados a la rama principal desde la rama nueva.

> _git push_ e introducir credenciales

16. Comprobar que _Travis_ se ejecuta correctamente en la rama principal y la aplicación se despliega en _Heroku_ con el nuevo incremento.

17. Pasar la incidencia de la prueba a _CLOSED_.