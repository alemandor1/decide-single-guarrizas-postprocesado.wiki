Para la gestión del código de nuestro proyecto usaremos Github, siguiendo la estrategia de metodología GitFlow, en el que tenemos creado un repositorio al que tienen acceso todos los miembros del equipo. El repositorio en cuestión es: 
https://github.com/alemandor1/decide-single-guarrizas-postprocesado
Este repositorio lo hemos obtenido realizando un clone sobre el repositorio original de EGCETSII/decide y subiéndolo al nuestro. En nuestro repositorio, hemos creado varias ramas para organizar el trabajo y evitar errores con las versiones, que son las siguientes:

* **Master**: Es la rama principal. Contiene el repositorio que se encuentra publicado en producción, por lo que debe estar siempre estable; sirve para subir las versiones de entrega oficiales. El código que hay en esta rama es el que se subirá a Heroku.
* **Develop**: Es una copia de la rama Master. Contiene el código de desarrollo de la siguiente versión planificada del proyecto. Es la rama de integración, todas las nuevas funcionalidades se deben integrar en esta rama.
* **Hotfix**: Estas ramas surgen de la rama Master. Sirve para corregir los errores de software que aparezcan en producción, por lo que se deben arreglar y publicar de forma urgente.
* **RamaMiembro**: Estas ramas tienen que surgir de la rama develop. Cada una de estas ramas almacenan código de desarrollo con nuevas características. Cada miembro tendrá su propia rama en la que implementará las tareas asignadas en ZenHub, indicando RamaMiembro  el UVUS de cada miembro del equipo. Una vez terminado su desarrollo, se incorporarán nuevamente a la rama develop, que contendrá la última versión de código en desarrollo.

En un principio, nos situaremos desde la ventana de comandos (Putty), habiendo iniciado la máquina virtual de Ubuntu, en la carpeta en la que situaremos el repositorio del proyecto y ejecutaremos el siguiente comando:

**git clone /path/to/repository**

Entrando en el directorio en el que tengamos ubicado el repositorio ya podemos trabajar sobre el proyecto de forma local e implementar cambios. Cada usuario tendrá asignada las tareas a realizar, por lo que no crearemos una rama por feature sino por miembro del equipo. Para crear la rama personal de cada miembro en la que efectuará sus cambios escribiremos el siguiente comando:

**git checkout -b <nombre-rama>**

Como está mencionado anteriormente, cada miembro dispondrá de su propia rama, 
en la que se sitúa con el comando ‘git checkout RamaMiembro’. En esta rama deberá realizar los incrementos funcionales que tenga asignados en ZenHub, así como las pruebas unitarias para testear dicho incremento. Una vez haya realizado el incremento y esté seguro de que no contiene errores, deberá realizar un commit.


Antes de explicar el proceso a seguir para realizar un commit, es importante realizar el comando ‘git pull’ para que nuestra rama quede completamente actualizada respecto al repositorio remoto, en el caso de que se hayan modificado algunos ficheros. Ahora pasaremos a hacer el commit, se realizará con tres simples comandos (dando por hecho que ha realizado antes ‘git checkout RamaMiembro’ y’ se encuentra en su RamaMiembro):

1. **git add .**
2. **git commit -am “Título-del-commit”**
3. **git push**

* El primer comando añade los ficheros que se han modificado o los nuevos ficheros que se han creado al Index. 
* El segundo, realiza un commit a tu rama, con el título que elijas tras -am; debe ir entre comillas. Este comando confirma los cambios que has realizado. Es útil para hacer un control de versiones. Es importante que el título del commit lleve implícito la funcionalidad que se añade ya que una vaga descripción de este nos puede llevar a problemas en un futuro en el caso de querer retornar a una versión pasada de nuestra rama.
* El tercer y último comando, sube los cambios del commit a tu rama, haciendo que cualquier miembro que descargue esa rama tenga los cambios implementados. Al ejecutar este comando hacemos que nuestros cambios se muestren ya no solo en local sino en remoto.

Los commits seguirán el formato de la siguiente plantilla:
_“Título del commit”_
_“Breve descripción del commit” _(En caso de hacer la pull request desde GitHub y solo de manera opcional)
De esta forma quedará más aclarado los cambios que se han realizado y a qué issue corresponde. Se recomienda que el título del commit se corresponda con la issue a la que se atiene.

Tras realizar el commit, haremos merge a la rama develop; para hacerlo debe realizar tres simples comandos:
1. **git checkout develop**
2. **git merge --no-ff RamaMiembro**
3. **git push origin develop**

* El primer comando te sitúa en la rama _develop_.
* El segundo comando integra los ficheros de RamaMiembro en develop, actualizando las líneas de código que se hayan modificado y añadiendo los nuevos ficheros. Al poner --no-ff, prevenimos errores en las versiones. Puede que al realizar el merge surjan conflictos entre las distintas ramas fusionadas. Para ello deberemos modificar la porción de código afectada desde la rama develop y una vez arreglado el conflicto realizar los pasos nombrados anteriormente para hacer un commit. El conflicto se puede reparar desde GitHub y subsanando el error desde la plataforma, o si lo hacemos desde la ventana de comandos, se nos mostrará el archivo en conflicto desde la plataforma de edición de código. Tras ello se ejecutará de nuevo el comando merge esperando haber resuelto la incidencia.
* El tercer comando sube los nuevos cambios a la rama develop, haciendo que cualquier miembro que descargue esa rama tenga los cambios implementados. 

Además, si ha realizado el incremento pero considera necesario mejorarlo, ampliarlo o realizar más pruebas unitarias, solamente tendrá que actualizar su rama con la rama develop.

1. **git checkout RamaMiembro**
2. **git pull**
3. **git merge origin/develop**

1. El primer comando te sitúa en la rama a la que quieres acceder.
2. El segundo comando extrae el contenido del repositorio remoto y actualiza el repositorio local para reflejar ese contenido.
3. El tercer comando integra los ficheros de develop en RamaMiembro, actualizando las líneas de código que se hayan modificado y añadiendo los nuevos ficheros.

Una vez unificadas las ramas individuales a la rama develop con los cambios del proyecto y funcionalidades nuevas añadidas, hacemos un merge a la rama _Master_ asegurándonos previamente de la inexistencia de errores en la rama _develop_.
Si surge algún problema a la hora de actualizar la rama _Master_, se usará la rama _Hotfix_. Una vez corregido el error, se debe hacer una unificación de la rama sobre _Master_. Es primordial nunca tocar la rama _master_ para añadir una pequeña funcionalidad o arreglar un error ya que cualquier modificación de la rama principal puede resultar fatal. Cuando tengamos certeza de que la rama está lista para ser integrada en la rama _Master_, realizamos una pull request. La versión final del proyecto deberá quedar unificada en la rama _Master_ tras comprobar su correcto funcionamiento y dar por finalizado el entregable. 