La construcción e integración continua tiene el objetivo principal de comprobar el funcionamiento de nuestro aplicación desarrollada mediante la simulación en el entorno de Travis. Para la integración continua, usamos herramientas vistas en las prácticas de la asignaturas. Las herramientas usadas son las siguientes:

* **GitHub**: principalmente para control de versiones de proyectos. La documentación de la herramienta se encuentra en el siguiente enlace: [https://docs.github.com/en/free-pro-team@latest/github](https://docs.github.com/en/free-pro-team@latest/github) 
* **Travis**: herramienta de integración continua para comprobar el funcionamiento de la aplicación. La documentación de la herramienta se encuentra en el siguiente enlace: https://docs.travis-ci.com/ 
* **Heroku**: herramienta de despliegue de aplicaciones PaaS gratuita. La documentación de la herramienta se encuentra en el siguiente enlace: https://devcenter.heroku.com/ 
* **Codacy**: de gran utilidad para el índice de calidad del código, cobertura de pruebas en el código, etc. La documentación de la herramienta se encuentra en el siguiente enlace: https://docs.codacy.com/ 

A continuación explicaremos con más detalle cómo funcionan estas herramientas y la utilidad que se les ha dado en nuestro proyecto. 



## TRAVIS

Para la implementación y sincronización con Travis, hay que tener implementado y subido en GitHub una serie de archivos. Estos archivos indicarán a Travis los pasos a seguir para comprobar el funcionamiento de nuestro sistema del proyecto. Los pasos se almacenan en .travis.yml. Este archivo es el siguiente:

language: python 
python: 
- "3.6"
env: 
- DJANGO=2.0 DB=test_guarrizas_db
dist: xenial
services:
  - postgresql
addons:
  postgresql: "9.6"
global:
  - PGPORT=5432
before_install:
- cd decide
install:
  - pip install -r ../requirements.txt
  - pip install codacy-coverage
before_script:
  - cp travis_local_settings.py local_settings.py
  - psql -U postgres -c "create user guarrizas password 'guarrizas'"
  - psql -U postgres -c "create database test guarrizas db owner guarrizas"
  - psql -U postgres -c "ALTER USER guarrizas CREATEDB"
  - python manage.py migrate
script:
  - coverage run --branch --source=. ./manage.py test --keepdb
  - coverage xml
  - python-codacy-coverage -r coverage.xml
deploy:
  provider: heroku
  app: guarrizas-postproc
  strategy: git
  api_key: $HEROKU_AUTH_TOKEN

Para ellos definimos varios indicadores o parámetros, como por ejemplo el primero es **language**, que define qué tipo de lenguaje va a ser usado en el proyecto, que en este caso es python. También se define la versión a ser usada para este lenguaje, en el parámetro **python**.
Seguido, se define el tipo de entorno que va ser usado, en este caso **Django**. La base de datos es un aspecto muy importante, ya que en ella se trata el almacenamiento de todos los datos de manera temporal durante la construcción, la cual, en este caso usaremos **postgres**, para la que también se define la versión y el puerto.

Para terminar con la configuración, antes de realizar la instalación, hay que apuntar a la carpeta decide, sobre todo porque es donde se encuentra el archivo manage.py, el cual es el encargado de cualquier lanzamiento, ya sea de migración, despliegue o ejecución de tests. Para seguir, hay que instalar varias dependencias, como por ejemplo todas las contenidas en el archivo requirements.txt y también, pero no menos importante la de **codacy**. 

Para Codacy, ha sido necesario agregar el parámetro CODACY_PROJECT_TOKEN en las variables de entorno de Travis. Todas estas dependencias sirven para el funcionamiento del proyecto, ya que sin ella muchos de los comandos o ejecuciones que se realizan no serían posibles.

Antes de lanzar los tests, se deben realizar unos comandos, los cuales configuran el archivo travis_local_settings.py, crean el usuario, crean la base de datos y migran los datos a la base de datos. Cuando todo lo anterior está finalizado, con los tres comandos del campo script se lanzan los tests, y a su vez se genera un reporte coverage.xml que será redirigido a **codacy**, que mostrará el porcentaje de cobertura de código.

Por último, se comprueba que la aplicación Heroku se despliega correctamente. Para Heroku, también ha sido necesario definir $HEROKU_AUTH_TOKEN como variable de entorno en la configuración de Travis. Es una buena práctica para no dejar la api key personal al público y en vista en el archivo.

Al finalizar el despliegue, existen dos tipos de resultado, el correcto que se representa con un tic verde o el erróneo que se representa con una cruz roja. Ambos de ellos, son mostrados en la rama en la cual se ha desplegado de GitHub, indicando al usuario dicho resultado. También tiene la vista de la consola, donde se ha desplegado, para poder comprobar el fallo o verificar el buen funcionamiento.

Cada vez que se realiza una actualización a alguna rama en GitHub, Travis se lanza automáticamente, es decir, comienza una nueva construcción y ejecución de las pruebas automáticamente, mostrando y enviando un mensaje tanto en la interfaz de usuario como en el propio correo de los integrantes del proyecto sobre el resultado de la construcción. 




## GITHUB

Empezamos a trabajar con una copia del proyecto del repositorio principal EGCETSII. Tras realizarse la copia, se intentó implementar lo antes posible herramientas de gestión de construcción e integración continua.

Usamos Github como servicio para la gestión del código y control de versiones. Dentro de este gestionamos las incidencias con un tablero KanBan mediante la extensión de ZenHub en el tablero ZenHub, controlando su estado, tipo, milestone, complejidad, etc. 

Al comenzar la implementación, cada uno creó una rama propia, en la que subiría sus cambios. También se creó una rama develop para no realizar los cambios directamente sobre la rama principal master. En la rama principal sólo se suben las implementaciones revisadas y que funcionan correctamente.

Una vez terminada una incidencia, se integra en la rama propia. Antes de realizar el merge a  la rama develop, se debe esperar al resultado de Travis. Si al verificar el resultado el resultado es failed se deberá arreglar el error. Si el resultado es passed se realiza una pull request a la rama develop donde se volverá a comprobar que el resultado esperado vuelve a ser passed.

## CODACY

El uso de la herramienta Codacy tiene como objetivo tener en todo momento el control de código fuente y así que exista un código limpio, con pocos problemas y complejidad y cubierto, en la medida de lo posible, por pruebas. 

Codacy se ejecuta cuando se realiza la construcción de Travis, llegando el reporte de cobertura de pruebas a Codacy cuando finalice la construcción. Este analiza además las ramas del repositorio mostrándonos en el panel principal ciertos valores de importancia de código como los problemas, complejidad, duplicidad, cobertura de pruebas, etc.

También, Codacy entra en juego cuando se realiza un pull-request o merge en cualquier rama del repositorio del proyecto, actualizando los atributos de calidad respecto a la rama actualizada debido al pull-request o merge. 




## HEROKU

Trabajar con Heroku nos permite el despliegue de nuestra aplicación de manera gratuita y sencilla. Para la integración de Heroku en nuestro proyecto, fue necesario la creación y edición de algunos archivos: 

* **Procfile**: como se indica en los comentarios, se prepara el repositorio para el despliegue con la ayuda del archivo manage.py que se encuentra en la carpeta decide y se lanza Decide con ayuda de gunicorn, definido como dependencia en el archivo requirements.txt. 

% prepara el repositorio para su despliegue. 
release: sh -c 'cd decide && python manage.py migrate'
% especifica el comando para lanzar Decide 
web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'

* **settings.py**: se modificó la url base en el atributo BASEURL, se añadió el atributo APIS = {} y se añadió las dependencias de django-heroku. 
* **requirements.txt**: se añadió las dependencias gunicorn y django_heroku. 
* **runtime.txt**: se especifica la versión de python con la que desplegar la aplicación en Heroku. 

La aplicación se desplegó por primera vez cuando todos los miembros del equipo realizaron sus incrementos funcionales y que además estos estuvieran reflejados en los subsistemas Voting y Visualizer. Sin embargo, se han corregido algunos errores en los incrementos funcionales y otros archivos de configuración, teniéndose que volver a desplegar una nueva versión de Decide. 


## INDICADORES DE CALIDAD
Los indicadores de calidad usados en el proyecto son los siguientes:
* Para Travis, comprobaremos en cuál de los estados ha concluido la construcción del proyecto. Estos estados nos indica si se ha realizado de forma correcta o, si ha fallado, qué fallos tiene. Los estados son los siguientes: 
  - **Passed**: Es el estado que adquiere el resultado del despliegue y lanzamiento de test cuando ha funcionado todo correctamente. Se representa con un tic verde en la rama en la cual se ha realizado el despliegue.
  - **Failed**: Es el estado que adquiere el resultado del despliegue y lanzamiento de test cuando no ha funcionado correctamente. Se representa con una cruz roja en la rama en la cual se ha realizado el despliegue.
 
* Para Codacy, existe un umbral de calidad que se determina por los porcentajes de ciertos atributos. Estos porcentajes se han decidido teniendo en cuenta que el proyecto inicial tenía unos porcentajes similares. Los atributos son los siguientes: 
  - **Issues**: Indica el porcentaje de problemas que se encuentran en el código. Para que se considere apto, este porcentaje debe ser menor al 55%.
  - **Duplicación**: Indica el porcentaje de archivos complejos contenidos en el proyecto. Para que se considere apto, este porcentaje debe ser menor al 10%.
  - **Complejidad**: Indica el porcentaje de código duplicado contenido en el proyecto. Para que se considere apto, este porcentaje debe ser menor al 5%.
  - **Cobertura de pruebas**: Indica el porcentaje de cobertura de líneas de código que cubren las pruebas realizadas en el proyecto. Para que se considere apto, este porcentaje debe ser mayor al 80%.
