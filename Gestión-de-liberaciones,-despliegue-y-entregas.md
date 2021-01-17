**GESTIÓN DE LIBERACIONES**

* Proceso para las liberaciones.

Para las liberaciones usamos el sistema de integración continua. Cada vez que se detecta un cambio en cualquier rama, Travis realiza los test para verificar que funcionan correctamente.

Se realizará una liberación con todos los incrementos realizados, a partir de la rama master unos días antes a la entrega del milestone M3, con el objetivo de corregir posibles errores que pudiéramos encontrar en el proyecto.

En el caso de que no se supere la entrega M3 o optemos por mejorar el proyecto, sería necesario presentarnos a la entrega M4, por lo que volveríamos a realizar una liberación de la misma manera que se hará en el M3.

**LICENCIA DE SOFTWARE**

Nuestro proyecto tiene la licencia **GNU Affero General Public License v3.0**

Esta licencia, es gratuita, y es una licencia copyleft para software y otros tipos de trabajo, especialmente diseñada para asegurar la cooperación con la comunidad.[1]

Esta licencia hace que las modificaciones que se realicen al código fuente y al trabajo licenciado deba estar disponible. Además,  permite su uso comercial, su modificación, distribución, uso privado y una concesión de los derechos de la patente de los contribuidores. [2] 

Nuestra aplicación tiene esta licencia debido a que es un fork de otra aplicación, que nosotros hemos realizado como objetivo de una asignatura,y, esta licencia, hace que las copias que se realicen del proyecto sigan teniendo la misma licencia, haciéndolo disponible a terceros. El hecho de que hayamos podido realizar un fork e implementar cambios recalca los permisos que ofrece esta licencia, ya que con otro tipo de licencia no habría sido posible.

Además, al usar un repositorio público en GitHub, permite que otros interesados tengan acceso a la aplicación, pudiendo realizar una copia y estudiar su funcionamiento, así como modificarla.

[1] https://www.gnu.org/licenses/agpl-3.0.en.html 

[2] https://choosealicense.com/licenses/gpl-3.0/ .

**GESTIÓN DE DESPLIEGUE**

* **Proceso para el despliegue**

Para el despliegue en local, utilizamos un entorno virtual para cumplir con los requisitos necesarios para ejecutar e implementar los cambios realizados en el proyecto.

Para el despliegue remoto, utilizamos la plataforma Heroku, que es una plataforma como servicio que nos va a permitir desplegar nuestra aplicación en la nube, aportándonos una URL que podremos visitar y acceder a nuestra página, sin necesidad de tener que realizar el despliegue en local cada vez que se quiera acceder a la aplicación.

Heroku soporta Python y es gratuita, por lo que es ideal para nuestro proyecto.

El despliegue en Heroku es muy sencillo, solamente es necesario que un miembro del equipo siga estos pasos:

*  1 - Tener la aplicación con la versión que se quiera desplegar en la rama master.
*  2 - **curl https://cli-assets.heroku.com/install.sh | sh**
 Este comando instalará Heroku Cli en su máquina de desarrollo.
*  3 - **heroku login -i**
 Con este comando iniciaremos sesión desde la terminal, sin necesidad de usar el navegador web. Tras ejecutar el comando, se le pedirá el email y la contraseña.
*  4 - **heroku create "app name"**
 Con este comando crearemos nuestra aplicación en Heroku, siendo app name el nombre que le queramos poner.
*  5 - Entraremos en nuestro repositorio de decide.
*  6 - **heroku git:remote -a "app name"**
 Con este  comando creamos un remote en nuestro repositorio local con la aplicación que hemos creado anteriormente en Heroku.
*  7 - Creamos un archivo llamado Procfile en la raíz de nuestro repositorio. este archivo se ejecutará en el arranque del sistema. En el archivo, meteremos las dos siguientes líneas:

**release: sh -c 'cd decide && python manage.py migrate'**

 **web: sh -c 'cd decide && gunicorn decide.wsgi --log-file -'**

 La primera línea prepara el repositorio para su despliegue, mientras que la segunda, especifica el comando para lanzar Decide.

*  8- En el archivo settings.py, que se encuentra en la ruta: decide/decide/settings.py, añadiremos las siguientes líneas:

 **import django_heroku**
 **django_heroku.settings(locals())**

 Estas dos líneas importarán Heroku.

 APIS = {}
 Esta línea define la propiedad APIS, que hace que Heroku permita acceder a todos los subsistemas de Decide.

 BASEURL = 'https://TU URL'
 Esta línea nos es necesario añadirla, simplemente modificarla; donde pone https:// TU URL habrá que poner la URL de  nuestra aplicación en Heroku.

* 9 - Modificar el archivo requirements.txt de Decide. Hay que añadir las dos siguientes líneas:

 django-heroku

 gunicorn

 Que harán que se instalen para el correcto funcionamiento de Decide.

* 10 - Creamos un archivo llamado runtime.txt y dentro ponemos la siguiente línea:
**python-3.7.5**

Con esto, le diremos a la aplicación qué versión de Python queremos que utilice. Este paso no es totalmente necesario, ya que, si no se creara este archivo, el mismo Heroku elegiría una versión de Python adecuada para nuestra aplicación.

* 11 - **heroku run  -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"**
 Con este comando, creamos un superusuario para nuestra aplicación, necesario para poder usar Decide al completo. Donde pone YOUR APP NAME, habrá que poner el nombre de nuestra aplicación.
* 12 - **git push heroku master**
Con este comando subiremos a Heroku todos los archivos que tengamos en nuestra rama master. Tras ejecutar este comando, ya podremos acceder a nuestra aplicación de Decide remotamente, visitando la URL que nos ha proporcionado Heroku.

Nuestra última versión de la aplicación Decide se encuentra desplegada en Heroku en el siguiente enlace: https://guarrizas-postproc.herokuapp.com, donde se puede entrar con la identificación de administrador con usuario "guarrizas" y contraseña "egc202021" para poder acceder a funcionalidades como crear censos, votaciones con distintos postprocesados, etc. 

La información anteriormente redactada así como los comandos a ejecutar sobre cómo desplegar Decide en Heroku ha sido extraída de Despliegue de aplicaciones: PaaS - Wiki de EGC 

**GESTIÓN DE ENTREGAS**

* **Proceso para las entregas**

La fecha de las entregas vienen definidas por el calendario de la asignatura. Se desarrollará el contenido de cada entrega dentro del tiempo estimado para cada milestone, para que el día de la entrega esté todo correctamente realizado. Todos los cambios que estén realizados estarán en la rama develop con OK en todos los indicadores de calidad. De esta manera, garantizamos que no haya conflictos en los días cercanos a la entrega del milestone.

El código completo y correcto estará listo en la rama master; esta rama contiene todo el código potencialmente desplegable que ha superado las pruebas tanto específicas, como de integración.

Uno días antes de la entrega, ya con todas las issues realizadas, se hará una reunión de revisión donde se comprobará que todo funciona y está listo, procediendo así a la entrega del milestone.

Se realizarán 5 entregas:

* M0: la fecha es el 30 de octubre de 2020. En esta entrega el equipo se debía suscribir en la plataforma para elegir la parte del proyecto en la que vamos a trabajar y el tutor que se nos asignó.

* M1: la fecha es el 6 de noviembre de 2020. En esta entrega se decidió el tipo de proyecto que se abordaría, se desarrolló el “Acta fundacional” y se creó un vídeo en el que se mostraba como se habían hecho las prácticas 1 y 2, se mostraba el proyecto Decide desplegado y pasando las distintas pruebas.

* M2: la fecha es el 7 de enero de 2021.

* M3: la fecha es entre el 18 y el 29 de enero de 2021. En esta entrega se realizó un seguimiento con nuestro profesor donde enseñamos el proyecto realizado al 80%, estando el sistema instalado y funcionando los incrementos que correspondan.

* M4: la fecha es el 5 de febrero de 2021. Corresponde a proyectos los cuales necesitan mejoras o no complen con los requisitos mínimos. Solo se realizará esta entrega si es necesario.

* **Política de nombramiento e identificación de los entregables**

Como se puede ver en nuestro tablero de ZenHub y en consenso de todo el equipo de trabajo, cada issue tiene una etiqueta donde se ve el milestone al que pertenece cada una de ellas, para así facilitar la identificación de los entregables y llevar un control de las versiones.

Para la identificación de los entregables usaremos el siguiente formato:

- Milestone-nombreDelEquipo-Versión

Por ejemplo: M3-DecideSingleGuarrizasPostProcesado-1.0

De esta manera podremos distinguir el milestone al que pertenece.

La versión se inicia por defecto en la versión 1.0. Para cada cambio en las funcionalidades se irá incrementando el segundo dígito de la forma: 1.1.

Para cambios más grandes se incrementará el primer dígito de la forma: 2.0.
